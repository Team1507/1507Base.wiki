# Swerve Drive

This page explains how the swerve drivetrain works and what you need to configure when setting up a new robot.

---

## What is swerve?

A swerve drive has four independently steerable and driveable wheel modules. Each module can rotate its wheel to point in any direction, so the robot can move in any direction without rotating first. This is called **holonomic** or **omni-directional** drive.

Each module has three components:
- **Drive motor (TalonFX)** — spins the wheel to move the robot
- **Steer motor (TalonFX)** — rotates the module to point the wheel in the right direction
- **CANcoder** — an absolute encoder that tells the steer motor exactly where it's pointing

---

## The four modules

| Module | Drive ID | Steer ID | CANcoder ID |
|--------|----------|----------|-------------|
| Front Left (FL) | 7 | 8 | 9 |
| Front Right (FR) | 1 | 2 | 3 |
| Back Left (BL) | 4 | 5 | 6 |
| Back Right (BR) | 10 | 11 | 12 |
| Pigeon 2 (gyro) | 30 | — | — |

All swerve motors and the gyro run on a dedicated **CANivore** bus for higher bandwidth. Regular mechanism motors run on the RIO bus.

---

## What to configure each season

If the physical robot changes (new chassis, new modules, new gyro), update `Constants.java`:

### CAN IDs (`RobotMap`)
Make sure the CAN IDs in `Constants.RobotMap` match what you programmed in Phoenix Tuner X.

### Encoder offsets (`RobotMap`)
Each CANcoder has an **offset** — a rotation value that makes the module read 0.0 when the wheel is pointing straight forward.

To find the correct offset:
1. Manually rotate each module so its wheel points straight forward (toward the front of the robot)
2. Open Phoenix Tuner X
3. Read the "Absolute Position" value from each CANcoder
4. That value (in rotations) is the encoder offset — enter it in `Constants.RobotMap`

```java
public static final double FL_ENCODER_OFFSET =  0.129150390625;
public static final double FR_ENCODER_OFFSET = -0.28515625;
public static final double BL_ENCODER_OFFSET = -0.436767578125;
public static final double BR_ENCODER_OFFSET =  0.138671875;
```

### Module positions (`kSwerve`)
The wheel positions are measured from the robot's center. The current values assume a square chassis with wheels at ±10.7375 inches from center. If the chassis size changes, update:

```java
public static final Translation2d FRONT_LEFT_LOCATION  = new Translation2d(Inches.of( 10.7375), Inches.of( 10.7375));
public static final Translation2d FRONT_RIGHT_LOCATION = new Translation2d(Inches.of( 10.7375), Inches.of(-10.7375));
public static final Translation2d BACK_LEFT_LOCATION   = new Translation2d(Inches.of(-10.7375), Inches.of( 10.7375));
public static final Translation2d BACK_RIGHT_LOCATION  = new Translation2d(Inches.of(-10.7375), Inches.of(-10.7375));
```

WPILib convention: **+X is forward**, **+Y is left**.

### Maximum speed (`kSwerve`)
`SPEED_AT_12_VOLTS` is the free-speed of the modules at full battery voltage. This comes from the motor data sheets combined with your gear ratio. The current value of 5.04 m/s is typical for SDS MK4i modules with Falcon 500 motors in the L2 ratio.

---

## How driving works

The driver's joystick values are converted to a `ChassisSpeeds` object (vX, vY, ωRad/s) and passed to `swerve.driveCommand()`. The swerve subsystem:

1. Converts chassis speeds to individual module states (speed + angle per module)
2. Sends velocity commands to each drive motor
3. Sends position commands to each steer motor
4. Reads back actual wheel positions for odometry

### Field-relative vs robot-relative

The default drive mode is **field-relative**: pushing the left joystick forward always moves the robot away from the driver, regardless of which direction the robot is facing. This is achieved by rotating the ChassisSpeeds vector by the robot's current gyro heading.

---

## Commands exposed by Swerve.java

| Command | What it does |
|---------|-------------|
| `driveCommand(speedsSupplier)` | Standard teleop driving, takes a lambda that returns ChassisSpeeds |
| `brakeCommand()` | Locks all wheels in an X pattern — the robot resists being pushed |
| `zeroHeadingCommand()` | Resets the gyro so the current direction becomes "forward" |
| `resetPoseCommand(pose)` | Teleports the robot's known position to a given Pose2d |
| `driveForwardMeters(distance, velocity, stop)` | Auto: drives straight forward a fixed distance |
| `driveToPoint(target, velocity, stop)` | Auto: drives to a field coordinate |
| `changeHeading(degrees)` | Auto: rotates to face a new heading |
| `stopCommand()` | Cuts all motor output |

---

## Odometry and pose estimation

The robot tracks its own position on the field using **pose estimation** — a combination of:

- **Wheel odometry**: integrating how far each wheel has traveled
- **Vision measurements** from QuestNav (when the Quest has a good lock)

The pose estimate is available via `swerve.getPose()` and is used by all autonomous drive commands to know where the robot is.

Standard deviations control how much the estimator trusts each source:

```java
// Constants.kSwerve:
public static final Matrix<N3, N1> ODOMETRY_STD_DEV = VecBuilder.fill(0.02, 0.02, 0.05);
public static final Matrix<N3, N1> VISION_STD_DEV   = VecBuilder.fill(0.02, 0.02, 0.05);
```

Lower values = more trust. Increase vision standard deviations if the Quest is giving noisy readings.

---

## Gyro zeroing

The robot's heading is measured by a **Pigeon 2** IMU (gyro). It drifts slightly over time. Before every match:

1. Place the robot facing **away from the driver station** (this is 0° in field-relative coordinates)
2. Enable the robot in disabled mode
3. If needed, press the zero-heading button (driver.a() by default) to reset the gyro

If you skip this step, field-relative driving will be wrong — the robot will think "forward" means something else.

---

## Tuning the drive motors

If the robot doesn't hold a straight line or oscillates when changing direction, you may need to re-tune the drive PID/feedforward in `Constants.kSwerve`:

```java
public static final MotorConfig FRONT_LEFT_DRIVE_CONFIG =
    MotorConfig.builder(ControlMode.VELOCITY)
        .withPID(2.0, 0.0, 0.0)
        .withFeedforward(0.12, 2.75, 0.32)
        .build();
```

**kS (feedforward static)** — if the module doesn't start moving at low commands, increase this.  
**kV (feedforward velocity)** — if the module runs faster or slower than commanded, adjust this.  
**kP (proportional)** — if the module responds sluggishly to speed changes, increase this.
