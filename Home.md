# 1507Base — Team Warlocks Robot Code Base

Welcome to the 1507Base wiki. **1507Base** is the skeleton robot project Team 1507 copies at the start of every season. It holds only what stays the same year to year: the swerve drivetrain, the base classes every subsystem builds on, and the tools for autos, logging, and motor setup. Each season's robot code starts from here.

> **2027 (SystemCore):** these pages describe the `SystemCore` branch, built on WPILib 2027 for the new NI SystemCore controller. It becomes `main` at kickoff. The full story of what changed from 2026 is in [docs/2027-migration.md](https://github.com/Team1507/1507Base/blob/SystemCore/docs/2027-migration.md).

---

## Where you work

| Folder | What it is | Who edits it |
|--------|-----------|--------------|
| `robot/` | The season's robot: subsystems, OpModes (auto and teleop), `Constants.java` | **Everyone.** This is where season code lives. |
| `lib/` | The library everything is built on: motor setup, base classes, logging, swerve math | **Leave it alone**, unless you're working on the base code itself. |

The rule behind it: the library can be complicated, so that the code **you** write in `robot/` stays simple.

---

## New to the code? Start here

1. **[[Getting Started]]** — install WPILib 2027, clone, build, and run the simulator.
2. **[[Code Architecture]]** — how the pieces fit together.
3. **[[Adding a Subsystem]]** — your first mechanism, start to finish.
4. **[[Motor Configuration]]** — set up a motor from a preset (`arm()`, `flywheel()`, ...).
5. **[[Button Bindings and Behaviors]]** — hook commands to controller buttons.
6. **[[Autonomous]]** — write an auto routine.

**Setting up a new season's robot?** Work through the **[[Season Setup Checklist]]** first.

---

## All pages

| Page | What you'll learn |
|------|-------------------|
| [[Getting Started]] | Install, clone, build, simulate, deploy |
| [[Season Setup Checklist]] | Everything to check on each new robot before writing season code |
| [[Code Architecture]] | How the code is organized and why |
| [[Adding a Subsystem]] | Step by step: add a new mechanism (Commands v3) |
| [[Motor Configuration]] | Presets, current limits, gear ratios, and the build-time checks |
| [[Button Bindings and Behaviors]] | Driver controls, default commands, and multi-subsystem behaviors |
| [[Autonomous]] | Auto routines with `AutoSequence` |
| [[Swerve Drive]] | How the drivetrain works, the Tuner X paste zone, and headings |
| [[QuestNav]] | The Meta Quest headset for field position *(still describes 2026; QuestNav is waiting on a 2027 build)* |
| [[Telemetry and Logging]] | What the match log records, and how to track down a brownout or loop overrun |
| [[Future Plans]] | Ideas and improvements for later (add to it anytime) |

---

## What's new in 2027

- **SystemCore** replaces the roboRIO, with five CAN ports.
- **OpModes:** each auto routine and teleop mode is its own class, picked from Driver Station drop-downs.
- **Commands v3:** commands read top to bottom, and every command has a name.
- **Motor presets:** `MotorConfig.arm()`, `flywheel()`, `roller()`, `elevator()`, `position()`, with supply limits built in to fight brownouts.
- **Swerve:** SDS MK5n modules, settings pasted straight from Phoenix Tuner X, and driving relative to the driver's side of the field.
- **Logging for brownouts:** every motor, battery voltage, PDH currents, CAN load and every command start/end are logged automatically. See [[Telemetry and Logging]].
- **The build checks your work:** tests catch bad motor configs, swerve settings, and field positions before you can deploy.

---

## Quick orientation

```
src/main/java/org/team1507/
├── robot/                  ← season code (everyone works here)
│   ├── Constants.java      ← CAN IDs, motor configs, tuning numbers
│   ├── Robot.java          ← creates subsystems and their default commands
│   ├── RobotBehaviors.java ← actions that use several subsystems
│   ├── subsystems/         ← Swerve.java + SwerveConfig.java (+ add yours here each year)
│   ├── teleop/             ← teleop OpModes and their button bindings
│   └── auto/               ← auto routines, AutoSequence, field positions (Nodes)
└── lib/core/               ← the library (leave alone unless working on base code)
    ├── framework/          ← LoggedRobot, Subsystem1507, AutoOpMode
    ├── impl/ctre/          ← Motor1507 and CTRE motor setup
    ├── logging/            ← robot health and command logs
    ├── swerve/             ← swerve module math
    ├── util/               ← MotorConfig, Alliance
    └── vision/             ← vision interfaces (QuestNav returns in 2027)
```
