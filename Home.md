# 1507Base — Team Warlocks Robot Code Base

Welcome to the 1507Base wiki. This is the skeleton robot project that Team 1507 copies at the start of each season and builds on top of. It contains only the code that stays the same year-to-year: the drivetrain (Swerve), vision (QuestNav), and the core library that powers both.

---

## What's in this project?

| Layer | What it is | Do you edit it? |
|-------|-----------|-----------------|
| `lib/core/` | Reusable library — motors, logging, swerve math, QuestNav | Rarely. Only if the library itself needs to change. |
| `robot/subsystems/Swerve.java` | The swerve drivetrain | Only to retune constants in `Constants.java`. |
| `robot/` (Robot.java, Constants.java, etc.) | The robot brain — bindings, behaviors, auto | Yes — this is where your season's code lives. |

Every year you clone this repo, add your new subsystems under `robot/subsystems/`, and wire them up.

---

## Pages

| Page | What you'll learn |
|------|-------------------|
| [[Getting Started]] | How to clone, open in VSCode, and build |
| [[Season Setup Checklist]] | Everything to check on each new robot before writing season code |
| [[Code Architecture]] | Why the code is split into `lib/core/` and `robot/` |
| [[Adding a Subsystem]] | Step-by-step: add a new mechanism to the robot |
| [[Motor Configuration]] | How to set PID, current limits, and control mode |
| [[Button Bindings and Behaviors]] | How driver controls and multi-subsystem behaviors work |
| [[Autonomous]] | How to write auto routines using AutoSequence |
| [[Swerve Drive]] | How the drivetrain works and what to tune |
| [[QuestNav]] | How the Meta Quest headset gives the robot its position |
| [[Telemetry and Logging]] | How to read robot data on your laptop |

---

## Quick orientation

```
src/main/java/org/team1507/
├── lib/core/          ← season-independent library (don't touch unless you know why)
│   ├── framework/     ← base robot and subsystem classes
│   ├── impl/ctre/     ← TalonFX motor abstraction
│   ├── logging/       ← NetworkTables telemetry
│   ├── swerve/        ← swerve module math
│   ├── util/          ← MotorConfig builder, command helpers
│   └── vision/        ← QuestNav pose estimation
└── robot/             ← your season's code (edit this)
    ├── subsystems/    ← Swerve.java (+ add yours here each year)
    ├── auto/          ← autonomous routines and builder
    ├── Robot.java     ← subsystem setup, button bindings
    ├── Constants.java ← all hardware IDs and tuning numbers
    └── RobotBehaviors.java ← coordinated multi-subsystem actions
```
