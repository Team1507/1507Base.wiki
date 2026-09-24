# Getting Started

This page walks you through setting up the project for the first time.

> **Applies to the `SystemCore` branch** (WPILib 2027). It becomes `main` at kickoff. Until then, clone with `git clone -b SystemCore ...`.

---

## Prerequisites

Install these before anything else:

1. **WPILib 2027** — until the full release, install the alpha from [SystemcoreTesting](https://github.com/wpilibsuite/SystemcoreTesting). This installs VS Code, Java, and all the FRC tools in one step, into `C:\Users\Public\wpilib\2027_alpha7`.

> ⚠️ **Use the 2027 tools for 2027 code.** WPILib 2027 renamed some data types. The 2026 AdvantageScope and Elastic can't show them (for example, swerve module states show up empty). Open them from the 2027 install folder, or from 2027 VS Code with `WPILib: Start Tool`.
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
2. When asked which extensions to use, check **Sim GUI** only.
3. The WPILib Simulation GUI opens. Use its Driver Station panel to pick an OpMode (like **Driver** or **Drive Forward**) and enable.
4. You can connect a joystick and test driving without a real robot.

> If the console says **"Multiple user programs detected"**, you checked **Use Real DriverStation** while a Driver Station app was running. Use the sim GUI's Driver Station panel instead, or close the Driver Station app first.

---

## Deploying to the robot

1. Connect to the robot's radio (Wi-Fi or USB tether).
2. Press `Ctrl+Shift+P` → `WPILib: Deploy Robot Code`.
3. The code compiles and uploads to the **SystemCore** automatically.

---

## Project structure overview

After cloning you'll see:

```
1507Base/
├── src/main/java/org/team1507/   ← all Java source code
├── vendordeps/                    ← vendor library configs (CTRE Phoenix 6, Commands v3)
├── build.gradle                   ← build settings (Java version, main class, etc.)
└── .wpilib/wpilib_preferences.json ← team number, year
```

The included vendor libraries are:

| Library | Purpose |
|---------|---------|
| Phoenix6 (CTRE) | TalonFX motor controllers, CANcoder, Pigeon 2 |
| Commands v3 (WPILib) | The command framework: commands, triggers, scheduler |

Waiting on a 2027 build: **QuestNavLib** (Meta Quest pose tracking; the code is parked in `parked/`). Removed for 2027: **PathPlanner** and **AdvantageKit**.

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
