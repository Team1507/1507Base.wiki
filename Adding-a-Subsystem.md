# Adding a Subsystem

This is the most important page for students working on a new season. Follow these steps every time you add a new mechanism to the robot.

The example throughout this page is an **Intake** — a single spinning roller that pulls in game pieces.

---

## Overview: the 5 files you touch

| File | What you add |
|------|-------------|
| `Constants.java` | CAN ID for the motor + a motor config class |
| `robot/subsystems/Intake.java` | New file — the subsystem itself |
| `AutoBuilder.java` | A field for the subsystem reference |
| `Robot.java` | Instantiate it and wire button bindings |
| `AutoSequence.java` | Wrapper methods so auto routines can use it |

---

## Step 1: Add the CAN ID to Constants.java

In `Constants.RobotMap`, add the motor's CAN ID. Match it to what you programmed in Phoenix Tuner X.

```java
public static final class RobotMap {
    // ... existing swerve IDs ...

    // ADD YOUR NEW MOTOR HERE:
    public static final int INTAKE = 43;
}
```

---

## Step 2: Add a motor config to Constants.java

Below `kSwerve` and `kQuest`, add a new inner class for your mechanism's settings.

```java
public static final class kIntake {

    // Most settings come from MotorConfig.builder() — see the Motor Configuration page
    public static final MotorConfig CONFIG =
        MotorConfig.builder(ControlMode.DUTY_CYCLE)
            .inverted(false)
            .withStatorCurrentLimit(Amps.of(40.0))
            .build();

    public static final double RUN_DUTY  =  0.6;  // 60% power forward
    public static final double REV_DUTY  = -0.4;  // 40% power reverse
}
```

> **Tip:** Start with `DUTY_CYCLE` control and a moderate current limit. You can switch to velocity or torque control later once you've tested on the real robot.

---

## Step 3: Create the subsystem file

Create `src/main/java/org/team1507/robot/subsystems/Intake.java`:

```java
package org.team1507.robot.subsystems;

import edu.wpi.first.wpilibj2.command.Command;
import org.team1507.lib.core.impl.ctre.Motor1507;
import org.team1507.lib.core.impl.ctre.Motor1507.Type;
import org.team1507.lib.core.framework.Subsystem1507;
import org.team1507.lib.core.util.CommandBuilder;
import org.team1507.robot.Constants.RobotMap;
import org.team1507.robot.Constants.kIntake;

public class Intake extends Subsystem1507 {

    private final Motor1507 roller;

    public Intake() {
        roller = new Motor1507("Intake/Roller", Motor1507.Type.FX, RobotMap.INTAKE, kIntake.CONFIG);
    }

    // ── Commands ─────────────────────────────────────────────────────────

    /** Runs the intake roller forward. Runs until the button is released. */
    public Command runCommand() {
        return new CommandBuilder(this)
            .named("Intake.run")
            .onExecute(() -> roller.runDuty(kIntake.RUN_DUTY))
            .onEnd(roller::stop)
            .runsUntilInterrupted();
    }

    /** Runs the intake roller in reverse to eject a piece. */
    public Command reverseCommand() {
        return new CommandBuilder(this)
            .named("Intake.reverse")
            .onExecute(() -> roller.runDuty(kIntake.REV_DUTY))
            .onEnd(roller::stop)
            .runsUntilInterrupted();
    }

    /** Stops the intake. */
    public Command stopCommand() {
        return new CommandBuilder(this)
            .named("Intake.stop")
            .onInitialize(roller::stop)
            .isFinished(true);
    }

    // ── Periodic ──────────────────────────────────────────────────────────

    @Override
    public void periodic() {
        log("velocity", roller.getRotorVelocity());
        log("current",  roller.getStatorCurrent());
    }
}
```

**CommandBuilder reference:**
- `.onInitialize(runnable)` — runs once when the command starts
- `.onExecute(runnable)` — runs every loop tick while the command is active
- `.onEnd(runnable)` — runs once when the command ends (interrupted or finished)
- `.runsUntilInterrupted()` — command never self-finishes; ends only when interrupted (good for "hold button to run")
- `.isFinished(true)` — command finishes immediately after `onInitialize` runs (good for "press to stop")
- `.named("Subsystem.action")` — sets the command name shown in AdvantageScope / Driver Station

---

## Step 4: Register it in AutoBuilder.java

`AutoBuilder` is a static registry that gives autonomous routines access to every subsystem. The `init()` method also configures PathPlanner internally — that configuration call is already there, you just add your new subsystem field and assignment alongside the existing ones.

```java
public final class AutoBuilder {

    public static Swerve  swerve;
    public static Intake  intake;   // ADD THIS LINE

    // ADD "Intake intake" to the init() parameters:
    public static void init(Swerve swerve, Intake intake) {
        AutoBuilder.swerve  = swerve;
        // PathPlanner configure() call is here — don't remove it
        AutoBuilder.intake  = intake;   // ADD THIS LINE
    }

    private AutoBuilder() {}
}
```

---

## Step 5: Wire it up in Robot.java

In `Robot.java`, add the subsystem field, instantiate it, update the `AutoBuilder.init()` call, and add button bindings.

```java
public final class Robot extends LoggedRobot {

    public final Swerve  swerve;
    public final QuestNavSubsystem questNav;
    public final Intake  intake;    // ADD THIS

    private final CommandXboxController driver;
    private final CommandXboxController operator;   // ADD if you need an operator

    public Robot() {
        swerve   = new Swerve();
        questNav = new QuestNavSubsystem(...);
        intake   = new Intake();    // ADD THIS

        AutoBuilder.init(swerve, intake);   // UPDATE this call

        driver   = new CommandXboxController(RobotMap.DRIVER_CONTROLLER);
        operator = new CommandXboxController(RobotMap.OPERATOR_CONTROLLER);  // ADD if needed
        configureBindings();
        configureDefaultBindings();
    }

    private void configureBindings() {
        // Existing driver bindings ...
        driver.start().whileTrue(swerve.brakeCommand());
        driver.back().onTrue(RobotBehaviors.failsafe());
        driver.a().onTrue(swerve.zeroHeadingCommand());

        // ADD your new bindings:
        operator.rightBumper().whileTrue(intake.runCommand());
        operator.rightTrigger().whileTrue(intake.reverseCommand());
    }
}
```

**Binding types:**
| Method | When to use |
|--------|-------------|
| `.whileTrue(cmd)` | Run while button is held, stop when released |
| `.onTrue(cmd)` | Run once when button is first pressed |
| `.toggleOnTrue(cmd)` | Start on first press, stop on second press |

---

## Step 6: Add AutoSequence wrappers (optional)

If you want auto routines to use the intake, add wrapper methods in `AutoSequence.java`:

```java
// In the ROBOT BEHAVIORS section of AutoSequence.java:

public AutoSequence intakeRun() {
    steps.add(AutoBuilder.intake.runCommand());
    return this;
}

public AutoSequence intakeStop() {
    steps.add(AutoBuilder.intake.stopCommand());
    return this;
}
```

Now you can write:
```java
new AutoSequence()
    .resetPose(Nodes.Robot.Start.CENTER)
    .parallel(
        seq -> seq.driveForwardMeters(2.0, 1.5, true),
        seq -> seq.intakeRun()
    )
    .intakeStop()
    .build();
```

---

## Step 7: Test it

1. Build the code (`Ctrl+Shift+P → WPILib: Build Robot Code`).
2. Fix any compile errors — they'll point exactly to what's missing.
3. Deploy to the robot and enable in teleop.
4. Press the button you bound and verify the motor spins.
5. Open AdvantageScope and check `Intake/velocity` is reporting correctly.

---

## Common mistakes

| Mistake | Fix |
|---------|-----|
| Motor doesn't move | Check the CAN ID matches Phoenix Tuner X. Make sure the motor is on the right bus (`CAN_BUS` vs `SWERVE_BUS`). |
| Motor moves wrong direction | Add `.inverted(true)` to the `MotorConfig` in Constants. |
| Command runs forever | Make sure you used `this.run()` (not `this.runOnce()`) and bound it with `.whileTrue()`. |
| `NullPointerException` at startup | You forgot to add the subsystem to `AutoBuilder.init()` or forgot to instantiate it in `Robot()`. |
| Current limit tripping | Lower the duty cycle value in `kIntake.RUN_DUTY`, or raise the stator current limit in the config. |
