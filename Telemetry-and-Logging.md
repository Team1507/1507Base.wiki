# Telemetry and Logging

Telemetry means sending data from the robot to your laptop so you can see what's happening in real time. This page explains how to log values from your subsystems and how to view them.

---

## The two tools

| Tool | What it is | Use it for |
|------|-----------|------------|
| **AdvantageScope** | Desktop app that reads robot log files and live NetworkTables | Graphing sensor data, replaying matches, debugging |
| **Elastic** | Dashboard app (replacement for Shuffleboard) | Displaying robot status, running commands from the DS |

Download AdvantageScope from [github.com/Mechanical-Advantage/AdvantageScope](https://github.com/Mechanical-Advantage/AdvantageScope/releases).

---

## Logging values from a subsystem

Every subsystem extends `Subsystem1507`, which gives you the `log()` method. Call it inside `periodic()` to publish data every loop.

```java
@Override
public void periodic() {
    log("velocity",      motor.getRotorVelocity());
    log("current",       motor.getStatorCurrent());
    log("targetVelocity", targetRpm / 60.0);
    log("atRPM",         isAtRPM());
}
```

The `key()` method builds the full NetworkTables path for you. A subsystem named `"Shooter"` with a field called `"velocity"` publishes to `/Shooter/velocity`.

### Log types supported

```java
log("myDouble",  3.14);           // double
log("myBool",    true);           // boolean
log("myString",  "hello");        // String
log("myPose",    swerve.getPose()); // Pose2d — shows up on field visualization
```

---

## Motor telemetry (automatic)

`Motor1507` automatically logs six fields for every motor, so you don't need to add them manually:

| Field | What it is |
|-------|-----------|
| `Position` | Motor shaft rotations |
| `Velocity` | Rotations per second |
| `SupplyCurrent` | Current drawn from the battery (amps) |
| `StatorCurrent` | Current in the motor windings (amps) |
| `Voltage` | Voltage applied to the motor |
| `Temperature` | Motor temperature (°C) |

These are published under the motor's name. For a motor created as:

```java
new Motor1507("Shooter/Flywheel", RobotMap.SHOOTER, Constants.CAN_BUS, CONFIG)
```

The telemetry paths are:
- `/Shooter/Flywheel/Position`
- `/Shooter/Flywheel/Velocity`
- `/Shooter/Flywheel/StatorCurrent`
- etc.

---

## Telemetry update rates

Fields are published at three rates to keep CAN bus and NetworkTables traffic manageable:

| Rate | Frequency | Use for |
|------|-----------|---------|
| `FAST` | 50 Hz (every 20 ms) | Time-critical feedback: position, velocity, current |
| `NORMAL` | 10 Hz (every 100 ms) | General status: setpoints, state machine values |
| `SLOW` | 2 Hz (every 500 ms) | Slowly-changing values: temperature, mode |

Motor1507 publishes position and velocity at FAST, current and voltage at NORMAL, and temperature at SLOW.

---

## Viewing data in AdvantageScope

### Live (connected to robot)

1. Open AdvantageScope
2. Click `File → Connect to Robot`
3. Enter your robot's IP address (usually `10.15.7.2` for Team 1507)
4. In the left panel, you'll see all published NetworkTables fields
5. Drag a field onto the graph to plot it over time

### From a log file (after a match)

The robot automatically saves `.wpilog` files to `/home/lvuser/logs/` on the roboRIO.

1. Connect to the robot over USB or Wi-Fi
2. Open AdvantageScope → `File → Open Log`
3. Navigate to the log file from the session you want to replay
4. All logged values are available to graph and replay

---

## Warning and fault messages

`Subsystem1507` provides `warn()` and `fault()` for reporting problems to the Driver Station console:

```java
// Shows yellow warning in Driver Station
warn("Elevator motor temperature is high: " + motor.getDeviceTemp());

// Shows red error in Driver Station
fault("Elevator stall detected — check mechanism");
```

These messages include the subsystem name automatically, so you'll see `[Elevator] Elevator stall detected — check mechanism` in the console.

---

## Practical tips

**Log everything you tune.** If you're adjusting PID gains or setpoints, log the error (`target - actual`) so you can see whether your changes are helping.

```java
log("positionError", targetRotations - motor.getRotorPosition());
```

**Log state machine states.** If your subsystem has multiple states (STOW, MID, HIGH), log which state it's in so you can verify transitions in AdvantageScope.

```java
log("state", currentState.name());
```

**Use the field visualization.** If you log any `Pose2d` values, AdvantageScope can show them on a field diagram. This makes autonomous tuning much easier.

```java
// In Swerve.java periodic():
log("pose", getPose());   // shows robot on field in AdvantageScope
```

**Check stator current for mechanism health.** If a motor's stator current spikes unexpectedly, the mechanism may be binding or hitting a hard stop. Logging current is cheap and very useful for diagnosing mechanical problems.
