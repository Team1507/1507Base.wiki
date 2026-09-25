# Season Setup Checklist

1507Base is copied at the start of every season. Some settings are facts about **one specific robot**: CAN IDs, encoder offsets, gear ratios, wheel size. They must be checked on every new robot, even when the hardware "looks the same as last year." This page lists every one of them.

> **Applies to the `SystemCore` branch** (WPILib 2027). It becomes `main` at kickoff.

---

## How to use this page

1. **Copy the checklist into a GitHub issue** in the season's repo (for example `2027Robot`), titled "Season setup checklist." Check items off in the issue, not on this page. This page is the template for every year.
2. **Every item has an ID** like `SWERVE-3`. The code has a matching comment:
   ```java
   // TODO(SEASON SWERVE-3): every value from here down ...
   ```
   In VS Code, press `Ctrl+Shift+F` and search for **`TODO(SEASON`** to find every spot.
3. **When an item is done**, delete its `TODO(SEASON ...)` comment in the season repo (never in 1507Base), and check it off in the issue.
4. **Leave the TODOs in 1507Base.** They're what reminds next year's team.

A few items (marked 🤖) are also checked automatically by `SwerveConfigTest`, which runs on every build. If a value is wrong in a way the test can detect, the build fails with a message saying what's wrong.

---

## Swerve

Most swerve settings come from the **Tuner X swerve project generator**. They go into the **paste zone** at the top of `robot/subsystems/SwerveConfig.java`. That paste zone uses the same names and units as CTRE's generated `TunerConstants.java`, so values copy straight across. See [Swerve Drive](Swerve-Drive#the-tuner-x-paste-zone) for exactly which lines to copy.

> Pasting replaces the `TODO(SEASON SWERVE-...)` lines inside the paste zone. That's expected: the paste is how those items get done. The full item list also sits in the comment right above the paste zone, which pasting doesn't touch.

**Do the items in order.** Several depend on the one before them.

### SWERVE-1 · Confirm the hardware

| | |
|---|---|
| **What** | Module type, drive motor, steer motor, and whether they are Phoenix Pro licensed |
| **Where** | `SwerveConfig.java`: `TunerConstants` header comment, `kSteerFeedbackType`, `USE_FOC`, `KRAKEN_X60_FOC_FREE_RPS` |
| **How** | Look at the robot. In Tuner X, check the license status of every drive and steer motor. |
| **Done when** | The header comment names the right hardware. `USE_FOC` is `true` only if **all 8** motors are Pro-licensed. `kSteerFeedbackType` is `FusedCANcoder` only with Pro. |

Current hardware (2027): SDS MK5n, Kraken X60 drive, Kraken X44 steer, Phoenix Pro.

> 🤖 The robot refuses to start if the paste picks TalonFXS motors or `TorqueCurrentFOC` output. Our swerve code supports TalonFX-integrated motors (Krakens) with Voltage output only.

### SWERVE-2 · CAN bus port

| | |
|---|---|
| **What** | Which SystemCore CAN port (`CAN_S0` to `CAN_S4`) the drivetrain is wired to |
| **Where** | `Constants.java`: `CAN_BUS` |
| **How** | Follow the CAN wire from the first swerve device back to SystemCore. |
| **Done when** | `CAN_BUS` names that port. Every swerve device shows up in Tuner X on that bus. |

### SWERVE-3 · Run the Tuner X swerve generator and paste

| | |
|---|---|
| **What** | CAN IDs, CANcoder offsets, motor/encoder inversions, module positions, Pigeon 2 ID |
| **Where** | `SwerveConfig.java`: the paste zone (`TunerConstants` class) |
| **How** | In Tuner X, open **Mechanisms → Swerve Project Generator** and follow the wizard on the real robot. It sets CAN IDs, measures encoder offsets (with the bevel gears all facing the same way), and checks directions. Generate the project, open its `TunerConstants.java`, and paste the constants block as described in [Swerve Drive](Swerve-Drive#the-tuner-x-paste-zone). |
| **Done when** | The build passes and the robot drives (see SWERVE-6). |

> ⚠️ **Don't paste over tuned gains.** If `driveGains`/`steerGains` were already tuned with SysId (SWERVE-7), keep those lines instead of the generator's defaults.

> 🤖 The test fails on duplicate CAN IDs, encoder offsets outside −1 to 1 rotations (offsets typed in degrees), and modules in the wrong corner.

### SWERVE-4 · Drive gear ratio and coupling ratio

| | |
|---|---|
| **What** | Which drive ratio is installed, and the matching coupling ratio |
| **Where** | `SwerveConfig.java`: `kDriveGearRatio`, `kCoupleRatio` |
| **How** | MK5n kits ship with three drive ratios. Ask whoever built the modules which one is installed. Pick the matching module preset in the Tuner X generator; it fills in both values. |
| **Done when** | Both values match the installed gears. |

> ⚠️ The coupling ratio (how far the drive motor turns when the module steers) is **different for every module type**. Our current 3.57 is the MK4i value. A wrong coupling ratio makes odometry drift whenever the wheels turn.

### SWERVE-5 · Wheel radius and top speed

| | |
|---|---|
| **What** | Wheel radius, and the theoretical top speed that follows from it |
| **Where** | `SwerveConfig.java`: `kWheelRadius`, `kSpeedAt12Volts` |
| **How** | Measure the wheel diameter with calipers and divide by 2. Top speed = motor free speed (rps) ÷ drive ratio × 2π × wheel radius. |
| **Done when** | Both are updated. |

Current wheels (2027): 4" × 2.25" molded spike grip, so a 2.0" radius when new.

> 🤖 The test fails if the radius is outside 1.5–2.5" (catches typing the diameter) or if `kSpeedAt12Volts` is more than 10% off from what the ratio and wheel size give.

### SWERVE-6 · Verify on blocks

Put the robot on blocks, deploy, open AdvantageScope, and enable in teleop.

| Check | Expected | If wrong |
|---|---|---|
| Wheels after enabling | All four point straight forward | Encoder offsets are wrong: redo SWERVE-3 |
| Push the left stick forward | All wheels spin so the robot would move **forward** | Flip `kInvertLeftSide` / `kInvertRightSide` |
| Push the left stick left | All wheels point left, and `Swerve/ModuleStates` shows about +90° | Steer inversion or encoder direction is wrong: redo SWERVE-3 |
| Turn the robot counter-clockwise by hand (disabled) | `Swerve/Pose` rotation **increases** | Pigeon 2 mount orientation |
| On the floor, push the robot forward 1 m | `Swerve/Pose` X increases by about 1.00 m | Wheel radius (SWERVE-5) or drive ratio (SWERVE-4) |

**Done when:** every row passes.

### SWERVE-7 · Tune the drive and steer gains

| | |
|---|---|
| **What** | Drive and steer PID and feedforward |
| **Where** | `SwerveConfig.java`: `driveGains`, `steerGains` |
| **How** | Run SysId on the drive motors. Enter gains in **volts per motor rotation per second**, not per meter per second. |
| **Done when** | The robot tracks commanded speed within a few percent in AdvantageScope (`Swerve/<Module>/Drive/TargetRPM` vs. `Swerve/<Module>/Drive/RPM`). Steering settles without oscillating (`Steer/TargetPositionDeg` vs. `Steer/PositionDeg`). |

Starting values (from Team 340's MK5n robot): drive kP 0.25, kV 0.125; steer kP 100, kD 0.2.

> 🤖 The test fails if drive kV is outside 0.05–0.25. In 2026, kV was 2.75 (volts per m/s typed into a field that expects motor rps), which ran the drive motors at full power almost constantly.

### SWERVE-8 · Current limits and slip current

| | |
|---|---|
| **What** | Drive stator limit (slip current) and supply limits for drive and steer |
| **Where** | `SwerveConfig.java`: `kSlipCurrent`, `DRIVE_SUPPLY_LIMIT`, `STEER_SUPPLY_LIMIT` |
| **How** | Slip current: push the robot against a wall on carpet, slowly raise drive output, and note the stator current when the wheels start to spin. Supply limits: look at match or practice logs for battery voltage and brownouts. |
| **Done when** | `kSlipCurrent` is just below the measured slip current, and practice logs show no brownouts. |

Starting values: drive 80 A stator / 28 A supply, steer 60 A stator / 40 A supply. **Supply limits are our main brownout protection.** Raise them only with logs showing the battery voltage stays healthy.

> 🤖 The test fails if a supply limit is zero or the drive supply limit is above `kSlipCurrent`.

### SWERVE-9 · Driving and auto tuning knobs

| | |
|---|---|
| **What** | Heading control gains, auto arrival thresholds, checkpoint accuracy presets, pose-estimator trust, wheel-wear scale |
| **Where** | `Constants.java`: `kSwerve.kTuning` and `kAuto` (the `Accuracy` presets) |
| **How** | Tune once the robot drives well. Revisit `DRIVE_METERS_SCALE` during the season as the tread wears. |
| **Done when** | Autos arrive where they should, and heading snaps are quick without overshoot. |

### SWERVE-10 · Acceleration limits

| | |
|---|---|
| **What** | How fast the drivetrain may speed up, slow down and start turning |
| **Where** | `SwerveConfig.java`: `SLIP_ACCEL_MPS2`, `TORQUE_ACCEL_MPS2`, `ANGULAR_ACCEL_DEG_PER_S2` |
| **How** | Start with the values given (Team 340's MK5n robot). Drive hard on carpet: full stick from a stop, sudden reverses, quick spins. Watch for wheel slip, and in the log check `Swerve/AccelLimited`, `Swerve/TotalSupplyCurrent` and `Robot/BatteryVoltage`. Raise a limit if the robot feels sluggish with no slip and healthy voltage. Lower it if the wheels slip or the voltage dips. |
| **Done when** | The robot responds quickly without wheel slip, and hard driving doesn't pull the battery down toward brownout. |

> 🤖 The test fails if a limit is zero or negative (the robot couldn't move).

---

## Logging

The robot logs everything needed to diagnose a brownout (see [Telemetry and Logging](Telemetry-and-Logging)). These items make sure the log is complete and that you can get it off the robot.

### LOGGING-1 · PDH CAN port

| | |
|---|---|
| **What** | Which SystemCore CAN port the power distribution hub (PDH) is wired to |
| **Where** | `Constants.java`: `PDH_CAN_PORT` |
| **How** | Follow the PDH's CAN wire back to SystemCore. The PDH must keep its default CAN ID, **1** (check in the REV Hardware Client). |
| **Done when** | In AdvantageScope, `PDH/Voltage` matches the battery and `PDH/Current` changes when a mechanism runs. |

### LOGGING-2 · Logs reach a USB drive

| | |
|---|---|
| **What** | A USB drive in SystemCore, so every match log is easy to collect |
| **Where** | On the robot (no code) |
| **How** | Plug a USB drive into SystemCore, enable the robot for a few seconds, and disable. |
| **Done when** | The drive has a `logs/` folder with a new `.wpilog` file that opens in AdvantageScope and shows `Robot/BatteryVoltage`. |

### LOGGING-3 · Loop time and CAN load on the real robot

| | |
|---|---|
| **What** | Whether the code keeps up with the 20 ms loop, and how full each CAN bus is, once all mechanisms are on the robot |
| **Where** | In the log: `Robot/LoopPeriodMs`, `Robot/RobotPeriodicMs`, each `<Subsystem>/PeriodicMs`, `Robot/CAN/<port>/Utilization` |
| **How** | Drive and run every mechanism for a minute, then open the log. |
| **Done when** | `LoopPeriodMs` stays near 20 and `RobotPeriodicMs` well under 20. Each bus stays below about 0.8 (80% full). If one is higher, move mechanisms to another CAN port. |

---

## Other areas

To be added as each area is reviewed for 2027: field and autonomous (field dimensions, nodes, alliance flip), vision (QuestNav mount position), and project setup (team number, WPILib year, vendor libraries).
