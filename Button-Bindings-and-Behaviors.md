# Button Bindings and Behaviors

This page explains how driver controls are wired up and how multi-subsystem behaviors are written in `RobotBehaviors.java`.

> **Applies to the `SystemCore` branch** (WPILib 2027, Commands v3). It becomes `main` at kickoff.

---

## Where bindings live: in the OpMode

A button binding connects a controller button to a command. In 2027, bindings go **in the constructor of the OpMode that uses them**. For match driving, that's `robot/teleop/DriverTeleop.java`.

Commands v3 ties each binding to the OpMode that created it:
- WPILib runs an OpMode's constructor when that OpMode is **selected** on the Driver Station.
- Its bindings work while it's selected, whether the robot is enabled or disabled.
- When a different OpMode is selected, they're **removed automatically**. There's nothing to clean up.

That means you could have a second teleop, say a "Pit Test" mode with different buttons, without the two interfering.

### The basic pattern

```java
robot.driver.button().bindingType(command);
```

### Binding types

| Method | Behavior |
|--------|----------|
| `.whileTrue(cmd)` | Starts the command when the button is pressed, interrupts it when released |
| `.onTrue(cmd)` | Starts the command once when the button is first pressed |
| `.toggleOnTrue(cmd)` | Starts on first press, interrupts on second press |
| `.onFalse(cmd)` | Starts the command when the button is *released* |

### Button names

2027 uses a generic `CommandGamepad`, so face buttons are named by **position**, not by letter. That way the same code works with Xbox, PlayStation and other controllers.

```java
driver.faceDown()      // bottom face button  (A on Xbox)
driver.faceRight()     // right face button   (B on Xbox)
driver.faceLeft()      // left face button    (X on Xbox)
driver.faceUp()        // top face button     (Y on Xbox)
driver.start()         // Start (☰)
driver.back()          // Back (⧉)
driver.leftBumper()    // LB
driver.rightBumper()   // RB
driver.leftTrigger()   // LT — counts as pressed past about halfway
driver.rightTrigger()  // RT
driver.leftStick()     // press the left stick in
driver.rightStick()    // press the right stick in
driver.dpadUp()        // D-pad up (also dpadDown, dpadLeft, dpadRight)
```

### The current driver bindings

```java
public DriverTeleop(Robot robot) {

    // Joystick driving (see Default commands below)
    robot.swerve.setDefaultCommand(robot.swerve.driveCommand(() -> ...));

    // Hold Start to brake (lock wheels in X pattern)
    robot.driver.start().whileTrue(robot.swerve.brakeCommand());

    // Press Back to interrupt everything (failsafe)
    robot.driver.back().onTrue(RobotBehaviors.failsafe());

    // Point the robot away from the driver, then press the bottom face button (A)
    // to reset its heading (see Swerve Drive: "Heading and the driver's point of view")
    robot.driver.faceDown().onTrue(robot.swerve.zeroHeadingCommand());
}
```

---

## Default commands

A **default command** runs whenever nothing else is using a subsystem. There are two layers:

1. **In `Robot.java`:** every subsystem gets a safe default, normally its `idle()` command (stop the motors). This is what it does in every OpMode unless something overrides it.
2. **In an OpMode:** set a different default for as long as that OpMode is selected. `DriverTeleop` replaces swerve's idle with joystick driving:

```java
robot.swerve.setDefaultCommand(
    robot.swerve.driveCommand(() -> {
        double x   = MathUtil.applyDeadband(-robot.driver.getLeftY(),  DRIVER_DEADBAND);
        double y   = MathUtil.applyDeadband(-robot.driver.getLeftX(),  DRIVER_DEADBAND);
        double rot = MathUtil.applyDeadband(-robot.driver.getRightX(), DRIVER_DEADBAND);

        // Sticks are driver-relative: pushing forward always moves the robot
        // away from the driver, on either alliance.
        return new ChassisVelocities(
            x   * SwerveConfig.MAX_SPEED,
            y   * SwerveConfig.MAX_SPEED,
            rot * DRIVER_MAX_ROTATION
        ).toRobotRelative(robot.swerve.getDriverRelativeHeading());
    })
);
```

When a different OpMode is selected, swerve goes back to its idle default automatically.

`MathUtil.applyDeadband` filters out small joystick drift near the center. `DRIVER_DEADBAND` (0.12, in `Constants.kSwerve.kTuning`) means any input below 12% counts as zero. `DRIVER_MAX_ROTATION` sets how fast full right stick spins the robot.

---

## The failsafe

`RobotBehaviors.failsafe()` (bound to **Back**) interrupts every command that's using a subsystem. It requires *every* subsystem at the highest priority, so starting it knocks everything else off. Then it finishes immediately, and each subsystem's default command (such as joystick driving) comes back on the next loop.

Use it when a mechanism seems stuck. Commands that don't use any subsystem, such as a plain wait, aren't affected.

---

## RobotBehaviors — coordinating multiple subsystems

Some actions need more than one subsystem working together. For example, shooting needs the flywheel spun up *and then* the feeder running once the flywheel is at speed.

These coordinated actions belong in `RobotBehaviors.java`, not inside any single subsystem.

### Why a separate file?

The key rule: **one definition used everywhere.** A behavior written in `RobotBehaviors` is the same command whether a driver button triggers it or an auto routine uses it. You never write the same logic twice.

### How to add a behavior

The easiest way to write one reads top to bottom, like a script:

```java
// In RobotBehaviors.java

public static Command shoot(Shooter shooter, Feeder feeder) {
    return Command.noRequirements(coroutine -> {
        coroutine.fork(shooter.spinUpCommand(DEFAULT_RPM));  // start spinning, don't wait
        coroutine.waitUntil(shooter::isAtRPM);               // wait until it's at speed
        coroutine.await(feeder.feedCommand());               // feed, and wait until done
    }).named("RobotBehaviors.shoot");
}
```

When the behavior ends (or is interrupted), anything it started with `fork` is stopped too.

### Ways to combine commands

| Inside `coroutine -> { ... }` | What it does |
|--------|-------------|
| `coroutine.await(cmd)` | Run a command and wait for it to finish |
| `coroutine.awaitAll(a, b)` | Run both at the same time, wait until both finish |
| `coroutine.awaitAny(a, b)` | Run both, continue when the first one finishes (the other is stopped) |
| `coroutine.fork(cmd)` | Start a command and keep going without waiting |
| `coroutine.waitUntil(() -> ...)` | Wait until a condition is true |
| `coroutine.wait(Seconds.of(1))` | Wait a fixed time |

Or build groups directly. Each needs a name:

| Group | What it does |
|--------|-------------|
| `Command.sequence(a, b, c).named("...")` | a, then b, then c |
| `Command.parallel(a, b).named("...")` | Both at once, ends when both finish |
| `Command.race(a, b).named("...")` | Both at once, ends when the first finishes |
| `Command.parallel(main).optional(others).named("...")` | All at once, ends when `main` finishes (a "deadline") |

### Binding a behavior to a button

```java
// In DriverTeleop's constructor:
robot.driver.rightTrigger().whileTrue(RobotBehaviors.shoot(robot.shooter, robot.feeder));
```

### Using a behavior in auto

```java
// In AutoSequence.java (ROBOT ACTIONS section), add a one-line wrapper:
public AutoSequence shoot() {
    return add("shoot", place -> RobotBehaviors.shoot(AutoBuilder.robot.shooter, AutoBuilder.robot.feeder));
}

// Then in a routine:
new AutoSequence()
    .endpoint(Nodes.Robot.Score.RIGHT).facing(Nodes.FieldElements.Hub.CENTER)
    .shoot()
    .build();
```

---

## Naming convention

Name behaviors by **what the robot does**, not by which mechanisms move.

| Good | Bad |
|------|-----|
| `shoot()` | `spinFlywheelAndFeed()` |
| `scoreHigh()` | `raiseElevatorAndExtendArm()` |
| `intakePiece()` | `runIntakeAndFeeder()` |
| `stow()` | `retractArmAndLowerElevator()` |

The names in `RobotBehaviors` should read like a script of what the robot is doing, not a list of which motors are spinning. The same goes for the `.named(...)` text: it's what shows up in the match logs.
