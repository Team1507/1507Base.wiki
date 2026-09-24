# Code Architecture

Understanding how the code is organized will save you a lot of time. This page explains the two-layer design and why it works the way it does.

---

## The two-layer design

```
org.team1507/
├── lib/core/    ← The library layer — reusable, changes rarely
└── robot/       ← The robot layer — changes every season
```

**`lib/core/`** is the engine room. It contains:
- The motor abstraction (`Motor1507`) that wraps CTRE TalonFX hardware
- The swerve module math (`SwerveModule1507`)
- The telemetry/logging system
- The base classes (`LoggedRobot`, `Subsystem1507`) everything inherits from
- QuestNav vision integration

You almost never edit `lib/core/`. It was written once and works across any robot the team builds.

**`robot/`** is where your season's code lives. It contains:
- `Robot.java` — which subsystems exist, how they're wired together
- `Constants.java` — all the hardware IDs and tuning numbers
- `subsystems/` — your mechanism code (Swerve is the only one in the base)
- `auto/` — your autonomous routines

**The key rule:** if a piece of code could be used on next year's robot unchanged, it belongs in `lib/core/`. If it's specific to this year's robot, it belongs in `robot/`.

---

## Package layout in detail

```
lib/core/
├── framework/
│   ├── LoggedRobot.java       ← base robot class (extends TimedRobot)
│   └── Subsystem1507.java     ← base subsystem class (extends SubsystemBase)
├── impl/ctre/
│   ├── Motor1507.java         ← unified TalonFX/TalonFXS motor wrapper
│   ├── CtreMotorConfigurator.java  ← applies MotorConfig to real hardware
│   └── CtreMotorSignals.java  ← bundles CAN signals for efficient reading
├── logging/
│   ├── Telemetry.java         ← central NT publisher
│   ├── InputField.java        ← rate-limited sensor field
│   └── TelemetryRate.java     ← FAST / NORMAL / SLOW enums
├── swerve/
│   └── SwerveModule1507.java  ← one swerve module (drive + steer + encoder)
├── util/
│   ├── MotorConfig.java       ← declarative motor configuration builder
│   ├── CommandBuilder.java    ← helpers for creating WPILib commands
│   └── Alliance.java          ← helper: is the robot Red or Blue this match?
└── vision/
    ├── QuestNavSubsystem.java ← reads pose from Meta Quest over NetworkTables
    └── VisionConsumer.java    ← interface for feeding pose measurements to swerve

robot/
├── Main.java                  ← entry point (don't touch this)
├── Robot.java                 ← subsystem setup + button bindings
├── Constants.java             ← ALL hardware IDs and tuning numbers
├── RobotBehaviors.java        ← multi-subsystem coordinated actions
├── subsystems/
│   └── Swerve.java            ← drivetrain subsystem
└── auto/
    ├── AutoBuilder.java       ← static registry of subsystem references
    ├── AutoSequence.java      ← fluent builder for auto routines
    ├── nodes/
    │   ├── Node.java          ← a named field position
    │   ├── Nodes.java         ← all named positions (starting poses, scoring spots)
    │   └── FieldFlip.java     ← mirrors Blue-alliance poses to Red using 180° rotational symmetry
    └── routines/
        └── DriveForwardAuto.java  ← example: drive 5 meters and stop
```

---

## How a subsystem is structured

Every mechanism (arm, elevator, intake, etc.) follows the same pattern:

```java
import org.team1507.lib.core.util.CommandBuilder;

public class MyMechanism extends Subsystem1507 {

    private final Motor1507 motor;

    public MyMechanism() {
        // Create motors using Constants for CAN IDs and MotorConfig for settings
        motor = new Motor1507("MyMechanism/Motor", Motor1507.Type.FX, Constants.RobotMap.MY_MOTOR, kMyMechanism.CONFIG);
    }

    // One command per "thing the robot can do" with this mechanism
    public Command runCommand() {
        return new CommandBuilder(this)
            .named("MyMechanism.run")
            .onExecute(() -> motor.runDuty(0.5))
            .onEnd(motor::stop)
            .runsUntilInterrupted();
    }

    public Command stopCommand() {
        return new CommandBuilder(this)
            .named("MyMechanism.stop")
            .onInitialize(motor::stop)
            .isFinished(true);
    }

    @Override
    public void periodic() {
        // Optional: log values for debugging
        log("velocity", motor.getRotorVelocity());
    }
}
```

The key ideas:
- `extends Subsystem1507` gives you `key()` and `log()` for telemetry
- Motors are created using `Motor1507` (not raw CTRE classes)
- Motor settings live in `Constants.java`, not inside the subsystem
- Public methods return `Command` objects built with `CommandBuilder` — they describe *what to do*, not *do it right now*
- Composition (running multiple commands in sequence or parallel) happens in `RobotBehaviors` using WPILib `Commands.*`, not inside the subsystem

---

## How data flows through the robot

```
Physical hardware (motors, encoders, IMU)
        ↓
   Motor1507 / SwerveModule1507   ← reads signals from CAN bus
        ↓
   Subsystem (Swerve, Elevator, etc.)   ← processes data, exposes commands
        ↓
   Robot.java   ← creates subsystems, binds commands to buttons
        ↓
   AutoBuilder / RobotBehaviors   ← coordinate multiple subsystems together
        ↓
   Driver controllers / auto routines   ← trigger commands
```

---

## Why Constants.java matters

All hardware IDs (CAN IDs, USB ports) and tuning numbers (PID gains, setpoints, speeds) live in `Constants.java`. Nothing is hardcoded inside a subsystem.

This means:
- You can change a CAN ID in one place without hunting through ten files
- You can tune a PID gain without touching the subsystem logic
- When a student reads a subsystem, they see behavior — not magic numbers

```java
// Good — reads clearly, easy to change
motor = new Motor1507("Elevator/Motor", Motor1507.Type.FX, RobotMap.ELEVATOR, kElevator.CONFIG);

// Bad — CAN ID buried in constructor, PID hardcoded inside subsystem
motor = new TalonFX(40);
motor.getConfigurator().apply(new Slot0Configs().withKP(5.0));
```

---

## The command-based pattern

This robot uses WPILib's command-based framework. The short version:

- A **subsystem** owns hardware and exposes what it *can* do as commands
- A **command** describes a sequence of actions on a subsystem
- The **CommandScheduler** runs all active commands each loop (every 20 ms)
- **Button bindings** trigger commands when a button is pressed, held, or released

You never call `motor.run()` directly from `Robot.java`. You call `subsystem.runCommand()` and bind it to a button. The scheduler handles the rest.
