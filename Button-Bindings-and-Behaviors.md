# Button Bindings and Behaviors

This page explains how driver controls are wired up in `Robot.java` and how multi-subsystem behaviors are written in `RobotBehaviors.java`.

---

## Button bindings in Robot.java

Button bindings connect a physical controller button to a command. They live in `configureBindings()` inside `Robot.java`.

### The basic pattern

```java
controller.button().bindingType(command);
```

### Binding types

| Method | Behavior |
|--------|----------|
| `.whileTrue(cmd)` | Starts the command when the button is pressed, cancels it when released |
| `.onTrue(cmd)` | Starts the command once when the button is first pressed |
| `.toggleOnTrue(cmd)` | Starts on first press, cancels on second press |
| `.onFalse(cmd)` | Starts the command when the button is *released* |

### Button names on an Xbox controller

```java
driver.a()             // A button
driver.b()             // B button
driver.x()             // X button
driver.y()             // Y button
driver.start()         // Start (☰) button
driver.back()          // Back (⧉) button
driver.leftBumper()    // Left bumper (LB)
driver.rightBumper()   // Right bumper (RB)
driver.leftTrigger()   // Left trigger (LT) — treated as a button when pulled past ~50%
driver.rightTrigger()  // Right trigger (RT)
driver.povUp()         // D-pad up
driver.povDown()       // D-pad down
driver.povLeft()       // D-pad left
driver.povRight()      // D-pad right
```

### Example bindings

```java
private void configureBindings() {

    // Hold Start to brake (lock wheels in X pattern)
    driver.start().whileTrue(swerve.brakeCommand());

    // Press Back to cancel everything (emergency stop)
    driver.back().onTrue(RobotBehaviors.failsafe());

    // Press A to zero the gyro heading
    driver.a().onTrue(swerve.zeroHeadingCommand());

    // Operator controls for a new mechanism
    operator.rightBumper().whileTrue(intake.runCommand());
    operator.rightTrigger().whileTrue(intake.reverseCommand());
    operator.x().onTrue(arm.deployCommand());
    operator.y().onTrue(arm.retractCommand());
}
```

---

## Default commands

A **default command** runs whenever the subsystem has nothing else scheduled. The swerve drive command is the classic example — it runs whenever the driver isn't pressing a specific button.

```java
private void configureDefaultBindings() {

    swerve.setDefaultCommand(
        swerve.driveCommand(() -> {
            double x   = MathUtil.applyDeadband(-driver.getLeftY(),  0.12);
            double y   = MathUtil.applyDeadband(-driver.getLeftX(),  0.12);
            double rot = MathUtil.applyDeadband(-driver.getRightX(), 0.12);

            return ChassisSpeeds.fromFieldRelativeSpeeds(
                x   * kSwerve.MAX_SPEED,
                y   * kSwerve.MAX_SPEED,
                rot * Math.PI,
                swerve.getHeading()
            );
        })
    );
}
```

`MathUtil.applyDeadband` filters out small joystick drift near the center. The value `0.12` means any input below 12% is treated as zero.

---

## RobotBehaviors — coordinating multiple subsystems

Some actions require more than one subsystem working together. For example, shooting requires spinning up the flywheel *and then* running the feeder once the flywheel is at speed.

These coordinated actions belong in `RobotBehaviors.java`, not inside any individual subsystem.

### Why a separate file?

The key rule: **one definition used everywhere.** A behavior written in `RobotBehaviors` is the same command whether it's triggered by a driver button or used inside an auto routine. You never write the same logic twice.

### How to add a behavior

```java
// In RobotBehaviors.java

public static Command shoot() {
    return Commands.parallel(
        // Shooter: spin up and hold speed for the full duration
        AutoBuilder.shooter.spinUpCommand(DEFAULT_RPM),

        // Feeder: wait until shooter is ready, then feed
        Commands.sequence(
            Commands.waitUntil(AutoBuilder.shooter::isAtRPM),
            AutoBuilder.feeder.feedCommand()
        )
    ).withName("RobotBehaviors.shoot");
}
```

### Composing commands

WPILib gives you several tools for combining commands:

| Method | What it does |
|--------|-------------|
| `Commands.sequence(a, b, c)` | Runs a, then b, then c — one at a time |
| `Commands.parallel(a, b)` | Runs a and b simultaneously, ends when both finish |
| `Commands.race(a, b)` | Runs a and b simultaneously, ends when the first one finishes |
| `Commands.deadline(main, others...)` | Runs all simultaneously, ends when `main` finishes |
| `Commands.waitUntil(condition)` | Waits until a boolean condition becomes true |
| `Commands.waitSeconds(seconds)` | Waits a fixed amount of time |
| `Commands.runOnce(action)` | Runs one action and immediately finishes |

### Binding a behavior to a button

```java
// In Robot.java configureBindings():
driver.rightTrigger().whileTrue(RobotBehaviors.shoot());
operator.back().onTrue(RobotBehaviors.stow());
```

### Using a behavior in auto

```java
// In AutoSequence.java, add a one-line wrapper:
public AutoSequence shoot() {
    steps.add(RobotBehaviors.shoot());
    return this;
}

// Then in a routine:
new AutoSequence()
    .driveToPoint(Nodes.Robot.Score.RIGHT, 1.5, true)
    .shoot()
    .build();
```

---

## Naming convention

Name behaviors by **what the robot does**, not what mechanisms move.

| Good | Bad |
|------|-----|
| `shoot()` | `spinFlywheelAndFeed()` |
| `scoreHigh()` | `raiseElevatorAndExtendArm()` |
| `intakePiece()` | `runIntakeAndFeeder()` |
| `stow()` | `retractArmAndLowerElevator()` |

The names in `RobotBehaviors` should read like a script of what the robot is doing, not a description of which motors are spinning.
