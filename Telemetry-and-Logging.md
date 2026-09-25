# Telemetry and Logging

The robot records almost everything to a **match log** automatically. After a match you can open that log and see what happened: what every motor was doing, how the battery held up, and which commands were running. This page explains what's logged, how to add your own values, and how to read a log.

> **Applies to the `SystemCore` branch** (WPILib 2027). It becomes `main` at kickoff.

---

## Why this matters

In 2026 we lost matches to **brownouts**: the battery voltage dropped so low that the robot shut its motors off. Our logs couldn't tell us why. They had no battery voltage, no per-mechanism current, and no record of which commands were running.

The 2027 base logs all of that every loop, with **no logging code in your subsystem**.

---

## What's logged automatically

| Where in the log | What | How often |
|---|---|---|
| `Robot/BatteryVoltage`, `Robot/BrownedOut` | Battery voltage, and whether the robot is browning out | every loop |
| `Robot/MotorSupplyCurrent` | Every motor's battery current, added up | every loop |
| `Robot/LoopPeriodMs` | Time between loops. 20 is on time; more means a **loop overrun** | every loop |
| `Robot/RobotPeriodicMs` | How long our code took this loop | every loop |
| `Robot/CAN/CAN_S0/Utilization` (S0–S4) | How full each CAN bus is (0 to 1), plus error counts | 10 Hz |
| `Robot/CPUTempC`, `Robot/CommsDisableCount` | SystemCore temperature; times the robot lost the Driver Station | 1 Hz |
| `PDH/Current`, `PDH/TotalCurrent`, `PDH/Voltage` | Current on **every PDH channel** | every loop |
| `<Subsystem>/TotalSupplyCurrent` | That subsystem's motors, added up | every loop |
| `<Subsystem>/Command` | The command using the subsystem right now | when it changes |
| `<Subsystem>/PeriodicMs` | How long that subsystem's `periodic()` took | every loop |
| `<Subsystem>/<Motor>/...` | Every motor signal (below) | every loop |
| `Commands/Events` | Every command start and end (below) | when it happens |
| `Auto/Route/Events`, `Auto/Route/Target` | Each auto route node reached, cut off or given up; the node being driven to (see [Autonomous](Autonomous#reading-an-auto-in-the-log)) | when it happens / every loop |
| `DS:...` | Joysticks, enabled/disabled, auto/teleop, match number | when it changes |
| `console` | Everything the robot program printed (on the robot only) | when it happens |

### Every motor

A motor created with `motor(...)` logs all of this under its name, for example `Intake/Roller/SupplyCurrent`:

| Name | What | Units |
|---|---|---|
| `PositionDeg`, `RPM` | Output-shaft position and speed (after the gear ratio) | degrees, RPM |
| `SupplyCurrent` | Current from the **battery**. Brownouts come from this. | A |
| `StatorCurrent`, `TorqueCurrent` | Current in the motor (roughly torque) | A |
| `SupplyVoltage` | Battery voltage **at this motor**. It sags when the battery is working hard. | V |
| `MotorVoltage`, `DutyCycle` | What the motor controller is applying | V, −1 to 1 |
| `RotorPositionRot`, `RotorRPM` | The motor itself, before the gearbox | rotations, RPM |
| `TargetPositionDeg`, `TargetRPM` | What the motor was told to do (empty when it has no target) | degrees, RPM |
| `ClosedLoopTarget`, `ClosedLoopError` | The motor controller's own view of target and error | CTRE units |
| `Stalled` | Stall detection (see [Motor Configuration](Motor-Configuration#stall-detection)) | true/false |
| `TemperatureC` | Motor controller temperature | °C |
| `Faults`, `StickyFaults` | Fault bits; 0 means no faults | bits |

Swerve logs its 8 motors the same way, under `Swerve/FrontLeft/Drive/...`, `Swerve/FrontLeft/Steer/...`, and so on. Swerve also logs `Swerve/Pose`, `Swerve/ModuleStates`, and `Swerve/AccelLimited` (true when the acceleration limits are holding the robot back; see [Swerve Drive](Swerve-Drive#acceleration-limits)).

### Every command

`Commands/Events` gets one line each time a command starts or stops:

```
START DriverTeleop.drive
START Intake.run
INTERRUPTED Intake.run by Intake.eject
END Arm.moveTo
CANCELED Auto
ERROR Arm.moveTo: java.lang.NullPointerException ...
```

This is why every command needs a clear `.named("Subsystem.action")`. The name is how you find it in the log.

---

## Logging your own values

Every subsystem has `log(...)`. Call it in `periodic()`:

```java
@Override
public void periodic() {
    log("AngleDegrees", getAngle());           // a number
    log("HasPiece",     hasPiece());           // true/false
    log("State",        state.name());         // text, e.g. "INTAKING"
    log("TargetPose",   targetPose);           // a Pose2d: AdvantageScope draws it on the field
}
```

Each value lands under the subsystem's name: `Intake/AngleDegrees`. **Don't** log motor values yourself; they're already logged.

A value that hasn't changed since the last loop isn't written again, so logging something that rarely changes costs almost nothing.

---

## Where the log file goes

| Where the code runs | Log location |
|---|---|
| Robot, **USB drive plugged into SystemCore** | `logs/` on the USB drive |
| Robot, no USB drive | `/home/systemcore/logs/` on SystemCore |
| Simulator | `logs/` in the project folder |

**Use a USB drive at competition.** It's the easiest way to get logs off the robot, and it keeps SystemCore's storage from filling up. Files are named with the date and, at an event, the match number.

The same values are also live on NetworkTables under `/Telemetry/...` while the robot runs.

---

## Reading a log in AdvantageScope

Use the **2027** version of AdvantageScope. The 2026 version can't read some 2027 data (swerve module states, for example).

**Live:** set the team number (1507) in AdvantageScope's preferences, then **File → Connect to Robot**. Values are under `Telemetry`.

**After a match:** **File → Open Log** and pick the `.wpilog` file.

### Investigating a brownout

1. Graph `Robot/BatteryVoltage`, and look for where it dips. `Robot/BrownedOut` turns true at the worst point.
2. At that moment, graph each `<Subsystem>/TotalSupplyCurrent`. The biggest one is your suspect. (`PDH/Current` shows every channel, if you need more detail.)
3. Look at `<Subsystem>/Command` and `Commands/Events` to see **what the robot was doing**: which command was running, and whether the driver had just pressed something.
4. Graph that subsystem's motors' `SupplyCurrent` and `Stalled`. A stalled mechanism pulling full current for seconds is the classic cause.

The fix is usually a lower supply current limit on that mechanism (see [Motor Configuration](Motor-Configuration#why-every-preset-has-a-supply-limit)).

### Investigating a loop overrun

Graph `Robot/LoopPeriodMs`. Anything well above 20 is an overrun. Then graph each `<Subsystem>/PeriodicMs` to find which subsystem was slow.

### Sharing a log with Claude (or anyone)

In AdvantageScope, **File → Export Data** saves the log as a CSV. You can choose which fields to include. A CSV can be read by Claude, a spreadsheet, or a script.

---

## At competition

On the field, every robot shares limited network bandwidth. The robot only sends a value to a dashboard that **asks** for it, so what matters is what the dashboards ask for:

- **Elastic:** only the values on its layout are sent. Keep the match layout to what the drivers need.
- **AdvantageScope live:** set **Preferences → Live Mode → Low Bandwidth** (the default). It then asks only for the fields on screen. For matches, use a saved layout with just a field view of `Swerve/Pose` (and `Robot/BatteryVoltage` if you like), so nobody builds one in the queue.
- **Never use Live Mode → Logging on the field.** It asks for every value the robot logs. Use it in the pits and on the practice field only.

Everything is still in the match log on the USB drive, so nothing is lost by not watching it live.

---

## Warnings and faults

`Subsystem1507` can show a problem on the dashboard and in the Driver Station:

```java
warnIf(!sensorConnected(), "Beam break unplugged");   // yellow while it's true, clears itself
faultIf(motor.isStalled(), "Arm stalled");             // red while it's true
warn("Pose reset failed");                              // one-time, yellow
```

Messages include the subsystem name, for example `[Arm] Arm stalled`. Alerts are also recorded in the log.

---

## Practical tips

**Log what you're tuning.** When you adjust gains, compare the motor's `TargetPositionDeg` or `TargetRPM` against `PositionDeg` or `RPM`. They're already logged, so there's nothing to add.

**Log state machine states.** `log("State", state.name())` lets you check the state changes in AdvantageScope.

**Check `Stalled` and `StatorCurrent` for mechanism health.** A current spike that doesn't match a command usually means the mechanism is binding or hitting a hard stop.
