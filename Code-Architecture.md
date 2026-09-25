# Code Architecture

Understanding how the code is organized will save you a lot of time. This page explains the two-layer design and why it works the way it does.

> **Applies to the `SystemCore` branch** (WPILib 2027, Commands v3). It becomes `main` at kickoff.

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
- The base classes (`LoggedRobot`, `Subsystem1507`, `AutoOpMode`) everything inherits from
- Vision integration (QuestNav is parked until it ships a 2027 build)

You almost never edit `lib/core/`. It was written once and works across any robot the team builds.

**`robot/`** is where your season's code lives. It contains:
- `Robot.java` — which subsystems exist and their default commands
- `Constants.java` — hardware IDs and tuning numbers
- `subsystems/` — your mechanism code (Swerve is the only one in the base)
- `teleop/` — teleop OpModes, including the driver button bindings
- `auto/` — your autonomous routines

**The key rule:** if a piece of code could be used on next year's robot unchanged, it belongs in `lib/core/`. If it's specific to this year's robot, it belongs in `robot/`.

---

## Package layout in detail

```
lib/core/
├── auto/
│   ├── RouteRunner.java       ← drives an auto route: checkpoints, cutoffs, giving up, heading
│   ├── RouteDriver.java       ← the plug-in that picks direction and speed (classic or policy)
│   ├── ClassicRouteDriver.java  ← straight lines between nodes
│   ├── RouteDrivetrain.java   ← what a route needs from the drivetrain (Swerve implements it)
│   └── RouteNode, RouteProgress, RouteConfig, RouteGeometry  ← route data and checks
├── framework/
│   ├── LoggedRobot.java       ← base robot class (extends OpModeRobot, runs the scheduler)
│   ├── Subsystem1507.java     ← base subsystem class (a Commands v3 Mechanism)
│   └── AutoOpMode.java        ← base class for @Autonomous routines
├── impl/ctre/
│   ├── Motor1507.java         ← unified TalonFX/TalonFXS motor wrapper
│   └── CtreMotorConfigurator.java  ← applies MotorConfig to real hardware
├── logging/
│   ├── RobotHealthLog.java    ← battery, brownout, loop time, CAN buses, PDH
│   └── CommandLog.java        ← every command start/end, and each subsystem's current command
├── swerve/
│   ├── SwerveModule1507.java  ← one swerve module (drive + steer + encoder)
│   └── SwerveAccelLimiter.java  ← acceleration limits applied to every drive command
├── util/
│   ├── MotorConfig.java       ← declarative motor configuration builder
│   └── Alliance.java          ← helper: is the robot Red or Blue this match?
└── vision/
    └── VisionConsumer.java    ← interface for feeding pose measurements to swerve
                                  (QuestNavSubsystem is parked in parked/ until QuestNav ships for 2027)

robot/
├── Main.java                  ← entry point (don't touch this)
├── Robot.java                 ← subsystems, controllers, default commands
├── Constants.java             ← hardware IDs and tuning numbers
├── RobotBehaviors.java        ← multi-subsystem coordinated actions
├── subsystems/
│   ├── Swerve.java            ← drivetrain: odometry, driving, swerve commands
│   └── SwerveConfig.java      ← drivetrain hardware: the Tuner X paste zone, motor configs, build checks
├── teleop/
│   └── DriverTeleop.java      ← @Teleop OpMode: joystick driving + button bindings
└── auto/
    ├── AutoBuilder.java       ← gives autos the Robot (AutoBuilder.robot.<subsystem>)
    ├── AutoSequence.java      ← builds auto routines: checkpoint / waypoint / endpoint + actions
    ├── Driver.java            ← CLASSIC (default) or POLICY
    ├── Side.java              ← LEFT / RIGHT, for mirroring
    ├── PoseSeeds.java         ← Seed Left / Center / Right dashboard buttons
    ├── nodes/
    │   ├── Node.java          ← a named field position
    │   ├── Nodes.java         ← all named positions (starting poses, scoring spots)
    │   └── FieldFlip.java     ← flips Blue poses to Red, and mirrors right-side routines to the left
    └── routines/
        ├── DriveForwardAuto.java  ← simplest routine: drive 5 meters and stop
        └── ExampleRouteAuto.java  ← a route with each kind of path step: copy this one
```

---

## How a subsystem is structured

Every mechanism (arm, elevator, intake, etc.) follows the same pattern:

```java
import org.wpilib.command3.Command;

public class MyMechanism extends Subsystem1507 {

    private final Motor1507 motor;

    public MyMechanism() {
        super("MyMechanism");
        // Create motors using Constants for CAN IDs and MotorConfig for settings
        motor = motor("Motor", Motor1507.Type.FX, Constants.RobotMap.MY_MOTOR, kMyMechanism.CONFIG);
    }

    // One command per "thing the robot can do" with this mechanism
    public Command runCommand() {
        return runRepeatedly(() -> motor.runPercent(0.5))
            .whenCanceled(motor::stop)
            .named("MyMechanism.run");
    }

    // What it does when no command is using it
    @Override
    public Command idle() {
        return run(coroutine -> {
            motor.stop();
            coroutine.park();
        })
        .withPriority(Command.LOWEST_PRIORITY)
        .named("MyMechanism.idle");
    }

    @Override
    public void periodic() {
        // Runs every loop, before commands. Log values for debugging.
        log("RPM", motor.getRPM());
    }
}
```

The key ideas:
- `extends Subsystem1507` gives you `motor(...)` (motors that refresh, simulate and log their current automatically), `log()` and `warnIf()`, and a `periodic()` that runs every loop
- Motors are created using `Motor1507` (not raw CTRE classes)
- Motor settings live in `Constants.java`, not inside the subsystem
- Public methods return `Command` objects — they describe *what to do*, not *do it right now*. Every command needs a `.named(...)`.
- Composition (running multiple commands in sequence or parallel) happens in `RobotBehaviors`, not inside the subsystem

The full walkthrough is on [[Adding a Subsystem]].

---

## How data flows through the robot

```
Physical hardware (motors, encoders, IMU)
        ↓
   Motor1507 / SwerveModule1507   ← reads signals from CAN bus
        ↓
   Subsystem (Swerve, Elevator, etc.)   ← processes data, exposes commands
        ↓
   Robot.java / OpModes   ← create subsystems; OpModes bind commands to buttons
        ↓
   AutoSequence / RobotBehaviors   ← coordinate multiple subsystems together
        ↓
   Driver controllers / auto routines   ← trigger commands
```

---

## Why Constants.java matters

Hardware IDs (CAN IDs, USB ports) and tuning numbers (PID gains, setpoints, speeds) live in `Constants.java`. Nothing is hardcoded inside a subsystem.

The one exception is the swerve drivetrain: its hardware settings live in the Tuner X paste zone at the top of `SwerveConfig.java`, so they can be pasted straight from Phoenix Tuner X. See [[Swerve Drive]].

This means:
- You can change a CAN ID in one place without hunting through ten files
- You can tune a PID gain without touching the subsystem logic
- When a student reads a subsystem, they see behavior — not magic numbers

```java
// Good — reads clearly, easy to change
motor = motor("Motor", Motor1507.Type.FX, RobotMap.ELEVATOR, kElevator.CONFIG);

// Bad — CAN ID buried in constructor, PID hardcoded inside subsystem
motor = new TalonFX(40);
motor.getConfigurator().apply(new Slot0Configs().withKP(5.0));
```

---

## The command-based pattern

This robot uses WPILib's command-based framework, **Commands v3** (new for 2027). The short version:

- A **subsystem** (a v3 "mechanism") owns hardware and exposes what it *can* do as commands
- A **command** describes what to do, reading top to bottom. Every command has a name.
- The **Scheduler** runs all active commands each loop (every 20 ms). `LoggedRobot` runs it for you.
- **OpModes** are what the drivers pick on the Driver Station: `@Autonomous` routines and `@Teleop` modes
- **Button bindings** trigger commands when a button is pressed, held, or released. They live in the OpMode that uses them.

You never call `motor.run()` directly from an OpMode. You call `subsystem.runCommand()` and bind it to a button. The scheduler handles the rest.

> ⚠️ The one v3 rule: a loop inside a command must call `coroutine.yield()`, or the whole robot program freezes. See [[Adding a Subsystem]].
