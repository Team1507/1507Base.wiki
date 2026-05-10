# Motor Configuration

Every motor on the robot is configured through a `MotorConfig` object defined in `Constants.java`. This page explains what each option does and when to use it.

---

## What is MotorConfig?

`MotorConfig` is a declarative way to describe how a motor should behave. Instead of writing dozens of individual CTRE API calls, you build one configuration object and pass it to `Motor1507`. The library takes care of applying it to the hardware.

```java
// Define in Constants.java:
public static final MotorConfig CONFIG =
    MotorConfig.builder(ControlMode.VELOCITY)
        .inverted(false)
        .withPID(0.5, 0.0, 0.0)
        .withFeedforward(0.0, 0.12, 0.0)
        .withStatorCurrentLimit(Amps.of(40.0))
        .build();

// Use in your subsystem:
motor = new Motor1507("Shooter/Flywheel", RobotMap.SHOOTER, Constants.CAN_BUS, CONFIG);
```

---

## Control modes

The first argument to `builder()` sets the control mode — how the motor interprets commands.

| Mode | Use for | Command method |
|------|---------|----------------|
| `DUTY_CYCLE` | Simple rollers, feeders — just "spin at X% power" | `motor.runDuty(0.6)` |
| `TORQUE` | Intake rollers — constant gripping force regardless of load | `motor.runTorqueCurrent(15.0)` |
| `VELOCITY` | Flywheels — hold a precise RPM | `motor.setVelocityRPS(50.0)` |
| `POSITION` | Arms, elevators — go to a specific angle or height | `motor.setPositionVoltage(rotations)` |
| `MOTION_MAGIC` | Same as POSITION but with a smooth velocity profile | `motor.setPositionVoltage(rotations)` |

> **Start simple.** Use `DUTY_CYCLE` first when prototyping a new mechanism. Switch to a closed-loop mode once the mechanism is physically built and you can measure its response.

---

## All builder options

### `.inverted(boolean)`
Flips the direction the motor spins. Set to `true` if the motor runs backwards.

```java
.inverted(true)
```

### `.withPID(kP, kI, kD)`
Sets the PID gains for closed-loop control modes (VELOCITY, POSITION, MOTION_MAGIC).

- **kP** — how aggressively the motor corrects error. Start here and increase until the motor responds quickly without oscillating.
- **kI** — corrects for steady-state error that kP alone can't eliminate. Usually 0.
- **kD** — dampens oscillation. Often 0.

```java
.withPID(5.0, 0.0, 0.0)
```

### `.withFeedforward(kS, kV, kA)`
Adds a feedforward term that predicts how much voltage is needed before feedback kicks in.

- **kS** — static friction: minimum voltage to overcome friction (volts)
- **kV** — velocity gain: volts per rotation-per-second of target speed
- **kA** — acceleration gain: usually 0

```java
.withFeedforward(0.12, 2.75, 0.32)   // typical drive motor values
```

### `.withStatorCurrentLimit(Amps.of(X))`
Limits how much current the motor draws from its own windings (stator). Prevents motor damage.

Set to 40–60 A for most mechanisms. Swerve steer motors use a lower limit (~60 A) to prevent brownouts.

```java
.withStatorCurrentLimit(Amps.of(40.0))
```

### `.withSupplyCurrentLimit(Amps.of(X))`
Limits the current drawn from the battery. Use this when you're concerned about brownouts.

```java
.withSupplyCurrentLimit(Amps.of(20.0))
```

### `.withVoltageLimits(forwardVolts, reverseVolts)`
Caps the output voltage. Useful for mechanisms where full voltage would be dangerous.

```java
.withVoltageLimits(8, -8)   // limit to ±8 V for an arm
```

### `.withBrake()`
Enables brake mode — the motor actively resists movement when stopped. Default is coast mode.

Always use brake mode for arms and elevators so they hold position when disabled.

```java
.withBrake()
```

### `.withGravity(kG, GravityType.COSINE)` or `.withGravity(kG, GravityType.CONSTANT)`
Adds a gravity compensation feedforward. The motor applies extra voltage to hold against gravity.

- `COSINE` — for rotating arms. The compensation varies with arm angle (strongest when horizontal).
- `CONSTANT` — for elevators. The compensation is the same at every height.

```java
.withGravity(0.1, GravityType.COSINE)    // rotating arm
.withGravity(0.3, GravityType.CONSTANT)  // elevator
```

### `.withFeedbackSensor(FeedbackSensorSourceValue.RemoteCANcoder)` + `.withRemoteSensorId(id)`
Uses a CANcoder as the position sensor instead of the motor's internal encoder. Required for swerve steer motors.

```java
.withFeedbackSensor(FeedbackSensorSourceValue.RemoteCANcoder)
.withRemoteSensorId(RobotMap.FL_ENCODER)
```

### `.withContinuousWrap()`
Enables continuous wrap-around for position control. Required for swerve steer motors so they can take the shortest path to any angle.

```java
.withContinuousWrap()
```

### `.withSensorToMechanismRatio(ratio)`
Scales sensor readings by a gear ratio. Set to 1.0 when using a CANcoder directly on the output shaft.

```java
.withSensorToMechanismRatio(1.0)
```

### `.withSimVelocityRps(rps)`
Sets how fast the motor moves in simulation (rotations per second). Doesn't affect real hardware. Used so the simulator doesn't show an instantaneous jump to target.

```java
.withSimVelocityRps(50.0)   // flywheel — spins up fast in sim
.withSimVelocityRps(0.1)    // arm — moves slowly in sim
```

---

## Stall detection

Stall detection cuts motor power if the motor is trying to move but can't (e.g., mechanism hit a hard stop). It requires three thresholds to all be true at the same time:

```java
.withStallCurrentThreshold(80.0)         // stator current above this (amps)
.withStallVelocityThreshold(0.05)        // velocity below this (rotations/sec)
.withStallTime(0.015)                    // both true for this long (seconds)
```

Check `motor.isStalled()` in your subsystem to detect and respond to a stall.

---

## Example configs

### Simple roller (duty cycle)
```java
public static final MotorConfig CONFIG =
    MotorConfig.builder(ControlMode.DUTY_CYCLE)
        .inverted(false)
        .withStatorCurrentLimit(Amps.of(40.0))
        .build();
```

### Flywheel (velocity control)
```java
public static final MotorConfig CONFIG =
    MotorConfig.builder(ControlMode.VELOCITY)
        .inverted(false)
        .withPID(0.5, 0.0, 0.0)
        .withFeedforward(0.0, 0.12, 0.0)
        .withStatorCurrentLimit(Amps.of(80.0))
        .withSimVelocityRps(50.0)
        .build();
```

### Elevator (position control)
```java
public static final MotorConfig CONFIG =
    MotorConfig.builder(ControlMode.POSITION)
        .inverted(false)
        .withPID(5.0, 0.0, 0.0)
        .withGravity(0.3, GravityType.CONSTANT)
        .withVoltageLimits(8, -8)
        .withStatorCurrentLimit(Amps.of(60.0))
        .withSimVelocityRps(2.0)
        .withBrake()
        .build();
```

### Rotating arm (position with cosine gravity comp)
```java
public static final MotorConfig CONFIG =
    MotorConfig.builder(ControlMode.POSITION)
        .inverted(false)
        .withPID(0.5, 0.0, 0.0)
        .withGravity(0.1, GravityType.COSINE)
        .withVoltageLimits(8, -8)
        .withStatorCurrentLimit(Amps.of(60.0))
        .withSimVelocityRps(0.1)
        .withBrake()
        .build();
```
