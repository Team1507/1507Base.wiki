# Adding a Subsystem

This is the most important page for students working on a new season. Follow these steps every time you add a new mechanism to the robot.

> **Applies to the `SystemCore` branch** (WPILib 2027, Commands v3). It becomes `main` at kickoff.

The example throughout this page is an **Intake**: a single spinning roller that pulls in game pieces.

---

## Overview: the files you touch

| File | What you add |
|------|-------------|
| `Constants.java` | The motor's CAN ID and its motor config |
| `robot/subsystems/Intake.java` | New file: the subsystem itself |
| `Robot.java` | Create it and set its default command |
| `robot/teleop/DriverTeleop.java` | Button bindings |
| `AutoSequence.java` | Only if auto routines need it: a one-line wrapper per action |

> **Shortcut:** In VS Code, right-click the `subsystems` folder → **Create a new class/command** → **Subsystem1507**. You get a file with the structure from Step 3 already filled in.

---

## Step 1: Add the CAN ID to Constants.java

In `Constants.RobotMap`, add the motor's CAN ID. Match it to what you set in Phoenix Tuner X.

```java
public static final class RobotMap {

    // ADD YOUR NEW MOTOR HERE:
    public static final int INTAKE = 43;
}
```

> Drivetrain IDs (1–12) and the Pigeon 2 (30) live in `SwerveConfig.java`. Don't reuse them.

---

## Step 2: Add a motor config to Constants.java

Add a new inner class for your mechanism's settings, next to `kSwerve` and `kQuest`:

```java
public static final class kIntake {

    // The roller preset: torque control, coast, and current limits that
    // protect the battery. See the Motor Configuration page for every option.
    public static final MotorConfig CONFIG = MotorConfig.roller().build();

    public static final double INTAKE_AMPS =  20.0;  // push pieces in with 20 A of torque
    public static final double EJECT_AMPS  = -15.0;  // push them back out
}
```

> **Why torque for a roller?** Torque control pushes with the same force no matter how loaded the roller gets, like when the hopper fills up. Percent output slows down under load. See [[Motor Configuration]] for the other presets (`flywheel()`, `arm()`, `elevator()`, `position()`).

---

## Step 3: Create the subsystem file

Create `src/main/java/org/team1507/robot/subsystems/Intake.java`:

```java
package org.team1507.robot.subsystems;

import org.wpilib.command3.Command;
import org.team1507.lib.core.framework.Subsystem1507;
import org.team1507.lib.core.impl.ctre.Motor1507;
import org.team1507.robot.Constants.RobotMap;
import org.team1507.robot.Constants.kIntake;

public class Intake extends Subsystem1507 {

    private final Motor1507 roller;

    public Intake() {
        super("Intake");
        roller = motor("Roller", Motor1507.Type.FX, RobotMap.INTAKE, kIntake.CONFIG);
    }

    // ── Commands ─────────────────────────────────────────────────────────

    /** Runs the roller forward until interrupted (bind with whileTrue). */
    public Command runCommand() {
        return runRepeatedly(() -> roller.runCurrent(kIntake.INTAKE_AMPS))
            .whenCanceled(roller::stop)
            .named("Intake.run");
    }

    /** Runs the roller in reverse to eject a piece, until interrupted. */
    public Command reverseCommand() {
        return runRepeatedly(() -> roller.runCurrent(kIntake.EJECT_AMPS))
            .whenCanceled(roller::stop)
            .named("Intake.reverse");
    }

    /** What the intake does when no command is using it: stop the roller. */
    @Override
    public Command idle() {
        return run(coroutine -> {
            roller.stop();
            coroutine.park();   // stay stopped until another command needs the intake
        })
        .withPriority(Command.LOWEST_PRIORITY)
        .named("Intake.idle");
    }

    // ── Periodic ──────────────────────────────────────────────────────────

    @Override
    public void periodic() {
        // The roller was already refreshed; its values are fresh.
        log("RPM", roller.getRPM());
        warnIf(roller.isStalled(), "Intake roller stalled");
    }
}
```

### What `motor(...)` does for you

`motor("Roller", ...)` creates the motor, names its data `Intake/Roller/...`, and registers it with the subsystem. From then on, **every loop, automatically**:

- the motor's latest values are read from CAN before `periodic()` runs, so every getter is fresh;
- in the simulator, the motor moves toward whatever you told it to do;
- every motor signal is logged (`Intake/Roller/SupplyCurrent`, `.../RPM`, `.../Stalled`, and more), plus the subsystem's total battery current as `Intake/TotalSupplyCurrent` and the command using it as `Intake/Command`. See [Telemetry and Logging](Telemetry-and-Logging).

You don't write any of that. (In 2026, every subsystem had to do it by hand, and forgetting the refresh meant the motor's values never changed.)

### How commands work (Commands v3)

Every command is built from the subsystem and **must have a name**:

| You want | Write | Bind with |
|----------|-------|-----------|
| Do something every loop until interrupted | `runRepeatedly(() -> ...)` | `whileTrue` |
| Do one thing and finish | `run(coroutine -> ...)` with no loop | `onTrue` |
| Do steps in order, waiting in between | `run(coroutine -> { ... })` with `coroutine.yield()` in loops | `onTrue` |
| Clean up if interrupted | `.whenCanceled(...)` | |
| Give it a name (**required**) | `.named("Subsystem.action")` | |

A command with steps reads top to bottom:

```java
public Command pulseCommand() {
    return run(coroutine -> {
        roller.runCurrent(kIntake.INTAKE_AMPS);   // start
        coroutine.wait(Seconds.of(0.5));    // wait half a second
        roller.stop();                      // stop, and the command finishes
    })
    .whenCanceled(roller::stop)
    .named("Intake.pulse");
}
```

> ⚠️ **The one rule:** a `while` or `for` loop inside `run(coroutine -> ...)` must call **`coroutine.yield()`** every time around. Without it, the loop never lets the rest of the robot run, and the **whole robot program freezes**. If you just want "do this every loop," use `runRepeatedly`, which handles it for you.

Useful `coroutine` methods:

| Method | What it does |
|--------|-------------|
| `coroutine.yield()` | Pause until the next loop (20 ms). Required in every loop. |
| `coroutine.wait(Seconds.of(1))` | Pause for a time |
| `coroutine.waitUntil(() -> condition)` | Pause until something is true |
| `coroutine.await(otherCommand)` | Run another command and wait for it to finish |
| `coroutine.park()` | Stay running forever (until interrupted) |

**Subsystem helpers** (from `Subsystem1507`):
- `motor("Name", type, canId, config)` creates and registers a motor (see above).
- `log("Field", value)` records a value under `Intake/Field`.
- `warnIf(condition, "message")` shows a yellow alert on the dashboard **while** the condition is true, and clears it when it's fixed. `faultIf(...)` is the same, in red. Call them in `periodic()`.
- `warn("message")` / `fault("message")` report a one-time problem.
- `periodic()` runs every loop, before commands. Read sensors, log values, and flag problems here.

---

## Step 4: Create it in Robot.java

Add the field, create it, and set its **default command**, which is what it does when nothing else is using it:

```java
public final class Robot extends LoggedRobot {

    public final Swerve swerve;
    public final Intake intake;    // ADD THIS

    public Robot() {
        swerve = new Swerve();
        intake = new Intake();     // ADD THIS

        swerve.setDefaultCommand(swerve.idle());
        intake.setDefaultCommand(intake.idle());   // ADD THIS


        driver = new CommandGamepad(RobotMap.DRIVER_CONTROLLER);
    }
}
```

---

## Step 5: Bind buttons in DriverTeleop.java

Button bindings go in the **OpMode** that uses them, inside its constructor. For match driving, that's `robot/teleop/DriverTeleop.java`:

```java
public DriverTeleop(Robot robot) {
    // ... existing driving and swerve bindings ...

    // ADD your new bindings:
    robot.driver.rightBumper().whileTrue(robot.intake.runCommand());
    robot.driver.leftBumper().whileTrue(robot.intake.reverseCommand());
}
```

Bindings made in an OpMode only work while that OpMode is selected on the Driver Station, and they're removed automatically when another one is selected. See [[Button Bindings and Behaviors]] for button names and binding types.

---

## Step 6: Use it in autonomous (optional)

There's nothing to register: every subsystem in `Robot.java` is available to autos as `AutoBuilder.robot.intake`.

1. Add wrapper methods in `AutoSequence.java`, in the **ROBOT ACTIONS** section. `runCommand()` never finishes on its own, so it starts in the background, and a second wrapper stops it:

```java
public AutoSequence intakeRollersOn() {
    return runInBackground("intakeRollersOn", AutoBuilder.robot.intake.runCommand());
}

public AutoSequence intakeRollersOff() {
    return add("intakeRollersOff", place -> AutoBuilder.robot.intake.stopCommand());
}
```

   An action that finishes on its own (deploying an arm) uses `add(...)` like `intakeRollersOff`.

2. Use it in a routine. After a checkpoint, it happens while the robot keeps driving:

```java
.checkpoint(Nodes.Robot.Waypoint.MIDFIELD_RIGHT)
.intakeRollersOn()                 // rollers on, robot still driving
.endpoint(Nodes.Robot.Score.RIGHT)
.intakeRollersOff()                // robot stopped
```

See [[Autonomous]] for more.

---

## Step 7: Test it

1. Build the code (`Ctrl+Shift+P → WPILib: Build Robot Code`). The build also runs the unit tests.
2. Fix any compile errors. They point exactly to what's missing.
3. Deploy to the robot, select the **Driver** teleop OpMode, and enable.
4. Press the button you bound and check that the motor spins.
5. Open AdvantageScope and check that `Intake/RPM` and `Intake/TotalSupplyCurrent` are reporting.

---

## Common mistakes

| Mistake | Fix |
|---------|-----|
| **The whole robot freezes** when a command runs | A loop inside `run(coroutine -> ...)` is missing `coroutine.yield()`. Add it, or use `runRepeatedly`. |
| Build error: command has no name | Every command needs `.named("Subsystem.action")` at the end. |
| Motor doesn't move | Check the CAN ID matches Phoenix Tuner X. Motors made with `motor(...)` go on `Constants.CAN_BUS`; for another bus, pass it: `motor("Name", type, id, bus, config)`. |
| Motor moves the wrong direction | Change `.inverted(...)` in the `MotorConfig` in Constants. |
| Button does nothing | Is the binding in the OpMode that's selected on the Driver Station? |
| Motor keeps running after the button is released | Use `.whileTrue` (not `.onTrue`) for `runRepeatedly` commands, and add `.whenCanceled(motor::stop)`. |
| `NullPointerException` at startup | You forgot to create the subsystem in `Robot()`. |
| Robot browns out when the mechanism runs | Lower the supply current limit in the config, or the current you ask for. |
