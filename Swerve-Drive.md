# Swerve Drive

This page explains how the swerve drivetrain works, where its settings live, and how to set it up on a new robot.

> **Applies to the `SystemCore` branch** (WPILib 2027). It becomes `main` at kickoff.

> **Setting up a new robot?** Work through the Swerve section of the [[Season Setup Checklist]]. This page explains the *why*; the checklist is the step-by-step.

---

## What is swerve?

A swerve drive has four independently steerable and driveable wheel modules. Each module can rotate its wheel to point in any direction, so the robot can move in any direction without rotating first. This is called **holonomic** or **omni-directional** drive.

Each module has three components:
- **Drive motor** — spins the wheel to move the robot
- **Steer motor** — rotates the module to point the wheel in the right direction
- **CANcoder** — an absolute encoder that knows which way the wheel points, even right after power-on

### 2027 hardware

| Part | What we use |
|------|-------------|
| Modules | SDS MK5n (steering ratio 287:11) |
| Drive motor | Kraken X60 (TalonFX built in) |
| Steer motor | Kraken X44 (TalonFX built in) |
| Wheels | 4" × 2.25" molded spike grip |
| Gyro | Pigeon 2 |
| License | Phoenix Pro: FOC on all motors, FusedCANcoder steering |

---

## Where the settings live

| What | File | Why there |
|------|------|-----------|
| CAN IDs, encoder offsets, gear ratios, wheel size, gains, module positions | `SwerveConfig.java`: **paste zone** (`TunerConstants`) | Copied straight from Tuner X's generated code |
| Supply current limits, FOC on/off | `SwerveConfig.java`: **1507 additions** | Tuner X doesn't generate these; pasting never overwrites them |
| Which CAN port the drivetrain is on | `Constants.java`: `CAN_BUS` | Part of the robot's wiring map |
| Driving and auto tuning knobs | `Constants.java`: `kSwerve.kTuning` | Adjusted while tuning and at events |

The rule of thumb: **`Constants.java` is the robot's map plus the knobs you turn at events.** Facts about the swerve hardware live in `SwerveConfig.java`, because they only change when the hardware changes. How the drivetrain drives (odometry and commands) lives in `Swerve.java`.

---

## The Tuner X paste zone

CTRE's **Phoenix Tuner X** has a swerve project generator. It walks you through the real robot (CAN IDs, encoder offsets, directions) and produces a `TunerConstants.java` file. We don't use CTRE's generated drivetrain, because we run our own swerve code for more control over the data. But we *do* use its numbers.

The top of `SwerveConfig.java` has a nested class named `TunerConstants`. Its fields have **the same names, types and units** as the generated file, so values copy straight across:

1. Run the generator in Tuner X and open the generated `TunerConstants.java`.
2. Copy from `private static final Slot0Configs steerGains` down to the last module's `kBackRightYPos` line.
3. Paste it over the matching lines in `SwerveConfig.java`.
4. **Don't paste** these generator lines (we don't use them): `kCANBus`, `DrivetrainConstants`, `ConstantCreator`, the `FrontLeft`/`FrontRight`/… `SwerveModuleConstants` objects, `createDrivetrain()`, and the `TunerSwerveDrivetrain` class.
5. **Keep tuned gains.** If `steerGains`/`driveGains` were already tuned with SysId, don't paste the generator's defaults over them.
6. Build (`Ctrl+Shift+P → WPILib: Build Robot Code`).

### Safety checks

Two layers catch a bad paste:

- **The robot refuses to start** if the paste picked a setting our code can't run: non-Kraken motors (TalonFXS), or `TorqueCurrentFOC` output (gains in amps instead of volts).
- **`SwerveConfigTest` fails the build** on mistakes that compile fine but break the robot. The robot also prints these as Driver Station warnings at startup:

| Check | Catches |
|-------|---------|
| Drive kV is 0.05–0.25 | Gains in the wrong units (the 2026 bug: kV = 2.75) |
| Wheel radius is 1.5–2.5" | Diameter typed where radius belongs |
| `kSpeedAt12Volts` matches ratio and wheel size | Ratio or wheel changed without updating top speed |
| No duplicate CAN IDs | Typos |
| Encoder offsets within ±1 rotation | Offsets typed in degrees |
| Each module in the right corner | Modules in the wrong order (kinematics expects FL, FR, BL, BR) |
| Supply limits positive and below slip current | Missing brownout protection |

To add a check, add it to `SwerveConfig.configProblems()`.

### Units (these must match CTRE's)

| Setting | Unit |
|---------|------|
| `driveGains` | volts per **drive motor** rotation per second |
| `steerGains` | volts per **module** rotation (measured by the CANcoder) |
| `kEncoderOffset` | rotations. Written to the CANcoder as its `MagnetOffset`, so the CANcoder itself reads 0 when the wheel points forward |
| Module positions | distance from the robot center. **+X is forward, +Y is left** |

---

## The four modules (2026 robot values)

These IDs are from the 2026 robot and will be replaced by the Tuner X generator on the 2027 robot ([[Season Setup Checklist]] SWERVE-3).

| Module | Drive ID | Steer ID | CANcoder ID |
|--------|----------|----------|-------------|
| Front Left (FL) | 7 | 8 | 9 |
| Front Right (FR) | 1 | 2 | 3 |
| Back Left (BL) | 4 | 5 | 6 |
| Back Right (BR) | 10 | 11 | 12 |
| Pigeon 2 (gyro) | 30 | — | — |

All swerve devices are on one SystemCore CAN port, set by `Constants.CAN_BUS`. SystemCore has five CAN ports (`CAN_S0`–`CAN_S4`). Plan on putting mechanisms on a different port from the drivetrain.

---

## Current limits and brownouts

In 2026 we lost matches to brownouts. The swerve code limits current in two ways:

| Limit | What it protects | Where | Starting value |
|-------|------------------|-------|----------------|
| **Stator** limit | The wheels from slipping (torque) | `kSlipCurrent` (drive), `steerInitialConfigs` (steer) | 80 A drive, 60 A steer |
| **Supply** limit | The **battery** | `DRIVE_SUPPLY_LIMIT`, `STEER_SUPPLY_LIMIT` | 28 A drive, 40 A steer |

The supply limits are the main brownout protection. Four drive motors × 28 A = 112 A for driving. Raise them only when match logs show battery voltage staying healthy.

### Acceleration limits

Driving hardest (full stick from a stop, sudden reverses) is when the drive motors pull the most current, and it spins the wheels. So **every** drive command, teleop and auto, goes through three limits first:

| Limit | What it caps | Starting value (Team 340) |
|-------|--------------|---------------------------|
| **Slip** | Any change in velocity (speeding up, braking, changing direction), so the wheels keep grip | 15 m/s² |
| **Torque** | Speeding up, by what the motors can deliver. It shrinks as the robot goes faster. | 10 m/s² from a stop |
| **Angular** | Change in turning speed | 1830 °/s² |

A full-stick start reaches top speed in about 1.5 s instead of instantly spinning the wheels. The limits work in field directions, so spinning while driving straight isn't slowed down. `stop()` and the X-brake are not limited. `Swerve/AccelLimited` in the log is true when a limit is holding the robot back. The values are in the 1507 additions block of `SwerveConfig.java`, and are tuned in checklist item SWERVE-10.

---

## How driving works

The driver's joystick values are converted to a `ChassisVelocities` object (vx, vy, omega) and passed to `swerve.driveCommand()`. The swerve subsystem:

1. Applies the acceleration limits (above)
2. Converts the chassis velocities to a speed and angle for each module
3. Sends a velocity command to each drive motor (with FOC)
4. Sends a position command to each steer motor. The steer motor uses **FusedCANcoder**, blending the CANcoder with the motor's own fast encoder.
5. Reads back wheel positions and the gyro for odometry

### Field-relative vs robot-relative

The default drive mode is **driver-relative** (often called field-oriented): pushing the left joystick forward always moves the robot away from the driver, no matter which way the robot faces, on either alliance. `DriverTeleop` does this with `toRobotRelative(swerve.getDriverRelativeHeading())`. See "Heading and the driver's point of view" below.

---

## Commands exposed by Swerve.java

### Teleop drive

| Command | What it does |
|---------|-------------|
| `driveCommand(velocitiesSupplier)` | Standard teleop driving — takes a lambda that returns ChassisVelocities every loop |
| `driveCommand(velocities)` | Drives at fixed ChassisVelocities. Used by auto commands. |
| `driveForTime(velocities, seconds)` | Drives at fixed velocities for a set number of seconds, then stops |
| `brakeCommand()` | Locks all wheels in an X pattern — the robot resists being pushed |
| `zeroHeadingCommand()` | Tells the robot it's facing straight away from the driver (see "Heading and the driver's point of view") |
| `resetPoseCommand(pose)` | Snaps the robot's known position to a given Pose2d |
| `stopCommand()` | Cuts all motor output |

### Heading control

| Command | What it does |
|---------|-------------|
| `pointToTarget(pose)` | Rotates in place to face a fixed field position. Finishes within `HEADING_TOLERANCE_DEG` (3°). |
| `pointToTarget(poseSupplier)` | Same, but re-reads the target every loop — for tracking a moving target. |
| `changeHeading(degrees)` | Rotates in place to face a specific angle (0° = away from the Blue driver station). |
| `changeHeading(rotation)` | Same, but takes a `Rotation2d` instead of degrees. |
| `changeHeading(pose)` | Snaps to the heading stored in a pose's rotation component, ignoring its XY. |
| `maintainHeadingToTarget(targetSupplier, xSupplier, ySupplier)` | Drives with driver translation while continuously aiming at a target. Includes motion compensation — see below. |

### Autonomous movement

| Command | What it does |
|---------|-------------|
| `driveToPoint(target, velocity, stopAtEnd)` | Drives to a field pose using APF deceleration, with stall detection. |
| `moveThroughPose(target, maxSpeed, maxAngular, passRadius)` | Passes through a waypoint at constant speed. Finishes when within `passRadius` meters. |
| `moveThroughPose(target, maxSpeed, maxAngular)` | Same, using the default pass radius (`MOVE_THROUGH_DEFAULT_RADIUS` in `kTuning`). |
| `driveForwardMeters(distance, velocity, stopAtEnd)` | Drives straight forward a fixed distance along the robot's current heading, with the same stall detection as `driveToPoint`. |

---

## Shoot-on-the-move: maintainHeadingToTarget

`maintainHeadingToTarget` lets the driver translate freely while the robot automatically rotates to aim at a target. It includes **motion compensation**: the aim point is shifted opposite to the robot's velocity, so projectiles arc correctly to the target even when the robot is moving.

The single tuning constant is `AIM_LEAD_TIME` in `Constants.kSwerve.kTuning` (default 0.25 s):

- If shots land **behind** the direction of travel → **increase** `AIM_LEAD_TIME`
- If shots land **ahead** of the direction of travel → **decrease** `AIM_LEAD_TIME`

Bind it with `.whileTrue()` so it cancels when the button is released and control returns to the default drive command:

```java
driver.rightStick()
    .whileTrue(swerve.maintainHeadingToTarget(
        () -> new Pose2d(4.0, 4.1, Rotation2d.ZERO),   // the target's field position
        () -> MathUtil.applyDeadband(-driver.getLeftY(), DRIVER_DEADBAND) * SwerveConfig.MAX_SPEED,
        () -> MathUtil.applyDeadband(-driver.getLeftX(), DRIVER_DEADBAND) * SwerveConfig.MAX_SPEED
    ));
```

The x/y inputs are **driver-relative**, like normal teleop driving: pushing forward moves away from the driver on either alliance.

---

## Odometry and pose estimation

The robot tracks its own position on the field using **pose estimation**, a combination of:

- **Wheel odometry**: how far each wheel has traveled, corrected for **coupling** (on swerve modules, steering the wheel also turns the drive gears a little; `kCoupleRatio` removes that from the distance)
- **Gyro heading**: read at 100 Hz and corrected for signal delay
- **Vision measurements** from QuestNav, when the Quest has a good lock. QuestNav is getting AprilTag support, which will make it our main source of field position. (It's parked until it ships a 2027 build.)

The pose estimate is available via `swerve.getPose()` and is used by all autonomous drive commands.

Standard deviations control how much the estimator trusts each source. They're in `Constants.kSwerve.kTuning`:

```java
public static final Matrix<N3, N1> ODOMETRY_STD_DEV = VecBuilder.fill(0.02, 0.02, 0.05);
public static final Matrix<N3, N1> VISION_STD_DEV   = VecBuilder.fill(0.02, 0.02, 0.05);
```

Lower values = more trust. Increase the vision standard deviations if the Quest gives noisy readings.

---

## Heading and the driver's point of view

There are three different "headings." Using the wrong one is a classic bug:

| Method | What it means | Use it for |
|--------|---------------|------------|
| `getPose().getRotation()` | **Field heading.** Field coordinates are always measured from the **Blue** driver station: 0° points toward the Red alliance wall. | Auto, aiming, vision, anything about field positions |
| `getDriverRelativeHeading()` | **Driver heading.** 0° = facing straight away from the driver, on either alliance. On Blue it equals the field heading; on Red it's the field heading − 180°. | Teleop driving |
| `getGyroHeading()` | **Raw gyro.** 0° is wherever the robot pointed at power-on. The pose estimator turns this into the field heading. | Almost nothing directly |

All three come from the same place: the pose estimator combines the gyro, the wheels and (soon) QuestNav vision. When vision corrects the pose, driving corrects with it.

### The zero-heading button

If the heading is ever wrong (for example, no vision and the robot was placed crooked):

1. Point the robot **straight away from the driver**.
2. Press the **bottom face button** (`driver.faceDown()`, **A** on an Xbox controller).

This sets the field heading to the driver's forward direction: 0° on Blue, 180° on Red. It keeps the robot's position and doesn't touch the raw gyro. It works while disabled, too.

> Until 2027, this button set the heading to 0° on **both** alliances. On Red, that made the field pose 180° wrong, which confused auto commands and vision.

---

## Tuning the drive and steer motors

Gains live in the paste zone as CTRE `Slot0Configs`:

```java
private static final Slot0Configs driveGains = new Slot0Configs()
    .withKP(0.25).withKI(0).withKD(0)
    .withKS(0).withKV(0.125);
```

These starting values come from Team 340, who run the same MK5n + Kraken X60 setup. Tune ours with **SysId** ([[Season Setup Checklist]] SWERVE-7).

**kV (velocity feedforward)** — volts needed per motor rotation per second. It should be close to 12 V ÷ motor free speed ≈ **0.12**. If the module runs faster or slower than commanded, adjust this first.
**kS (static feedforward)** — if the module doesn't start moving at low commands, increase this.
**kP (proportional)** — if the module responds sluggishly to speed changes, increase this.

> ⚠️ **Units matter.** SysId can report kV in volts per *meter per second*. That number is about 20× bigger and will run the motors at full power. Convert it to motor rps, or let `SwerveConfigTest` catch it.
