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
├── vendordeps/                    ← vendor library configs (CTRE, QuestNav, AdvantageKit)
├── build.gradle                   ← build settings (Java version, main class, etc.)
└── .wpilib/wpilib_preferences.json ← team number, year
```

See [[Code Architecture]] for a full breakdown of what each folder does.

---

## First things to update each season

When you clone this base for a new season, update these before writing any mechanism code:

| File | What to change |
|------|---------------|
| `Constants.java → RobotMap` | CAN IDs for your new motors and encoders |
| `Constants.java → kSwerve` | Swerve module encoder offsets after physical setup |
| `Constants.java → kQuest` | `ROBOT_TO_QUEST` transform if the headset mount position changes |
| `Robot.java` | Add new subsystem fields and wire button bindings |

See [[Adding a Subsystem]] for the full step-by-step.
