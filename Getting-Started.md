# Getting Started

This page walks you through setting up the project for the first time.

---

## Prerequisites

Install these before anything else:

1. **WPILib 2026** — download the installer from [wpilib.org](https://wpilib.org). This installs VS Code, Java, and all the FRC tools in one step.
2. **CTRE Phoenix Tuner X** — install from the Microsoft Store. Used to configure and tune motors.
3. **Git** — download from [git-scm.com](https://git-scm.com). Required to clone the repo.

---

## Cloning the repository

> If you're starting a new season, clone 1507Base into a **new repo** named for that season (e.g. `2027Robot`). Don't just rename folders — use GitHub to create a fresh repo and push the base into it.

```bash
git clone https://github.com/Team1507/1507Base.git
```

Then open the folder in VS Code (the WPILib-installed version, not a regular VS Code install).

---

## Building the project

1. Open VS Code.
2. Open the cloned folder (`File → Open Folder`).
3. Press `Ctrl+Shift+P`, type `WPILib: Build Robot Code`, press Enter.

The first build downloads dependencies from the internet and takes a few minutes. Subsequent builds are fast.

If the build succeeds with no errors, you're ready to go.

---

## Running the simulator

1. Press `Ctrl+Shift+P` → `WPILib: Simulate Robot Code`.
2. The WPILib Simulation GUI opens.
3. You can connect a joystick and test basic driving without a real robot.

---

## Deploying to the robot

1. Connect to the robot's radio (Wi-Fi or USB tether).
2. Press `Ctrl+Shift+P` → `WPILib: Deploy Robot Code`.
3. The code compiles and uploads to the roboRIO automatically.

---

## Project structure overview

After cloning you'll see:

```
1507Base/
├── src/main/java/org/team1507/   ← all Java source code
├── vendordeps/                    ← vendor library configs (CTRE, QuestNav, AdvantageKit, PathPlanner)
├── build.gradle                   ← build settings (Java version, main class, etc.)
└── .wpilib/wpilib_preferences.json ← team number, year
```

The included vendor libraries are:

| Library | Purpose |
|---------|---------|
| Phoenix6 (CTRE) | TalonFX motor controllers, CANcoder, Pigeon2 |
| AdvantageKit | Logging and simulation infrastructure |
| QuestNavLib | Meta Quest headset pose tracking |
| PathPlannerLib | GUI-drawn autonomous path following |

See [[Code Architecture]] for a full breakdown of what each folder does.

---

## First things to update each season

Some settings are facts about one specific robot (CAN IDs, encoder offsets, gear ratios, wheel size). They must be checked on every new robot before you write any mechanism code.

**Work through the [[Season Setup Checklist]].** Copy it into a GitHub issue in the season's repo and check items off there. Every item has a matching `TODO(SEASON ...)` comment in the code. Press `Ctrl+Shift+F` and search for `TODO(SEASON` to find them all.

| Area | Checklist section |
|------|-------------------|
| Swerve drivetrain | [Season Setup Checklist](Season-Setup-Checklist#swerve): SWERVE-1 to SWERVE-9 |
| Field, auto, vision, project setup | Coming as each area is reviewed for 2027 |

Then see [[Adding a Subsystem]] to start on the season's mechanisms.
