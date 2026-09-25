# Motor Configuration

Every motor on the robot is configured with a `MotorConfig`, defined in `Constants.java`. This page explains how to write one.

> **Applies to the `SystemCore` branch** (WPILib 2027). It becomes `main` at kickoff.

---

## Start from a preset

A **preset** fills in everything that's the same for every mechanism of that kind: control mode, brake or coast, current limits, gravity type, and "close enough" tolerance. You add only what's specific to **your** mechanism.

```java
// In Constants.java:
public static final class kArm {
    public static final MotorConfig CONFIG = MotorConfig.arm()
        .gearRatio(50.0)            // motor turns per arm turn
        .withPID(0.5, 0.0, 0.0)
        .withGravity(0.1)
        .build();
}
```

| Preset | Use for | Control | Neutral | Stator / supply limit | Also sets |
|--------|---------|---------|---------|-----------------------|-----------|
| `MotorConfig.roller()` | Intake and feeder rollers where **force** matters (keeps pushing as the hopper fills) | torque | coast | 80 A / 35 A, drops to 15 A after 4 s | stall detection. Needs Phoenix Pro. |
| `MotorConfig.flywheel()` | Shooters, and anything that should hold a **speed** | velocity | coast | 80 A / 40 A | 50 RPM tolerance |
| `MotorConfig.arm()` | Arms and pivots (gravity pulls hardest when horizontal) | position | brake | 60 A / 30 A | cosine gravity, 2° tolerance |
| `MotorConfig.elevator()` | Elevators and straight-line mechanisms | position | brake | 80 A / 30 A | constant gravity, 1 cm tolerance. **Needs a drum diameter.** |
| `MotorConfig.position()` | Turrets, hoods, hoppers (no gravity to fight) | position | brake | 60 A / 30 A | 2° tolerance |

Where these numbers come from: CTRE's current-limit guide (elevator 80 A / 30 A) and Team 340's 2026 robot (flywheel 80 A / 40 A, coast; rollers with a low sustained supply limit). They're **starting points**; tune them on your robot.

### Change anything you need

Anything you write after the preset wins. Leave it out, and you get the preset's value.

```java
MotorConfig.arm()           // brake, not inverted...
    .inverted(true)         // ...except this arm is inverted
    .withCoast()            // ...and coasts
    .gearRatio(50.0)
    .withPID(0.5, 0.0, 0.0)
    .withGravity(0.1)
    .build();
```

### Left and right: copy a config

Two motors that match except for direction? Write one config and copy it:

```java
public static final MotorConfig RIGHT_SHOOTER = MotorConfig.flywheel()
    .withPID(0.3, 0.0, 0.0)
    .withFeedforward(0.0, 0.12, 0.0)
    .build();

public static final MotorConfig LEFT_SHOOTER = MotorConfig.copy(RIGHT_SHOOTER)
    .inverted(true)
    .build();
```

`copy()` keeps every value, so tuning the right side updates the left side too. You can change anything on the copy, not just inversion.

---

## Why every preset has a supply limit

In 2026 we lost matches to **brownouts**: the battery voltage dropped so low that the robot shut its motors off.

- **Stator limit** (motor side): limits torque and heat.
- **Supply limit** (battery side): limits how hard each motor can pull on the battery. **This is the brownout protection.**

Strong teams use a high stator limit (plenty of torque) with a low supply limit (a protected battery). Our 2026 flywheels and arms had no supply limit at all. Every preset now has one, and the build checks that it's there.

```java
.withSupplyCurrentLimit(40)          // amps
.withSupplyLowerLimit(15, 4)         // drop to 15 A after 4 s of limiting (jammed or stalled mechanisms)
.withStatorCurrentLimit(80)          // amps
```

> Don't use voltage limits or ramp rates to tame a mechanism; use the stator limit instead. (CTRE's advice: ramp rates are "almost certainly not what you want" for closed-loop control.)

---

## Mechanism units

Set the gear ratio so the motor works in **mechanism** units (arm degrees, flywheel RPM) instead of motor turns:

```java
.gearRatio(50.0)                     // 50 motor turns = 1 arm turn
```

> **The gains change units too.** `gearRatio` sets CTRE's own gear ratio (SensorToMechanismRatio), so the motor controller measures its error in **mechanism** turns. Gains that were tuned *without* a gear ratio (in motor turns, like most 2026 code) must be **multiplied by the ratio**: kP, kI, kD, kV and kA. kS and kG stay the same (they're volts). Example: the 2026 hopper's kP of 0.11 per motor turn becomes 0.11 × 1389 = 153 with `.gearRatio(1389)`. Skip this and the mechanism is ~1,400× too weak. It won't show up in the simulator, only on the robot.

For elevators, also give the drum or sprocket diameter, so the motor can work in meters and inches:

```java
MotorConfig.elevator()
    .gearRatio(9.0)
    .withDrumDiameterMeters(0.05)    // or .withDrumDiameterInches(2.0)
    .withPID(5.0, 0.0, 0.0)
    .withGravity(0.3)
    .build();
```

### Smooth moves: Motion Magic

Plain position control drives at the target as hard as the gains allow. **Motion Magic** speeds up, cruises, and slows down in time to stop on target, which is gentler on the mechanism and on the battery:

```java
MotorConfig.arm()
    .gearRatio(50.0)
    .withPID(40, 0, 0.5)
    .withGravity(0.1)
    .withMotionMagicDegrees(180, 360)     // max 180°/s, speeding up at 360°/s²
    .build();

MotorConfig.elevator()
    .gearRatio(9.0)
    .withDrumDiameterMeters(0.05)
    .withMotionMagicMeters(1.5, 4.0)      // max 1.5 m/s, 4 m/s²
    .build();
```

Setting these switches the config to Motion Magic; `setPosition(...)` and `setMeters(...)` then use it automatically. The build fails if Motion Magic has no speed limits, because CTRE's defaults are 0 and the mechanism would never move.

"Close enough" tolerances (used to decide when a mechanism has reached its target):

```java
.withToleranceDegrees(2.0)           // arms, turrets
.withToleranceMeters(0.01)           // elevators (or .withToleranceInches(0.5))
.withToleranceRPM(50)                // flywheels
```

---

## Gains

```java
.withPID(kP, kI, kD)                 // how hard it corrects error
.withFeedforward(kS, kV, kA)         // kS: volts to start moving; kV: volts per rps; kA: usually 0
.withGravity(kG)                     // volts to hold against gravity (arm and elevator presets)
```

- **kP** — start small and increase until it responds quickly without oscillating. For flywheels, CTRE suggests roughly 0.1–0.4.
- **kI** — usually 0.
- **kD** — dampens oscillation. For velocity control (flywheels), keep it 0.
- **kV** — for a flywheel geared 1:1 on a Kraken, about 0.12. If you calculated it in meters per second, it's in the wrong units.

Rollers use torque control, which doesn't use gains. The build will tell you if you add some by mistake.

---

## Other options

| Option | What it does |
|--------|--------------|
| `.inverted(true)` | Reverse the motor's direction |
| `.withBrake()` / `.withCoast()` | Resist motion when stopped / spin freely |
| `.withFOC()` | ~15% more power; needs Phoenix Pro on that motor |
| `.withForwardLimit(enable, resetPosition, value)` | Hardware limit switch (also `.withReverseLimit`) |
| `.withStallCurrentThreshold(amps)`, `.withStallVelocityThreshold(rps)`, `.withStallTime(s)` | When the motor counts as stalled (see below) |
| `.withSimVelocityRps(rps)` | How fast the motor moves in simulation only |
| `.slot(1)` | Fill a second PID slot (pass several configs to one motor) |

### Stall detection

A motor counts as **stalled** when it's drawing more than the stall current, moving slower than the stall velocity, for longer than the stall time. For example: an arm pushing against a hard stop, or a jammed roller.

Stall detection **doesn't stop the motor by itself**. Your code checks `motor.isStalled()` and decides what to do, for example ending a command:

```java
coroutine.waitUntil(() -> isAtTarget() || motor.isStalled());
```

Stall start and end are recorded in the logs.

---

## Advanced: anything CTRE has

`MotorConfig` covers what we normally need. For anything else, `withCtreConfig` gives direct access to CTRE's own configuration. It runs **last**, so it overrides everything above it, and you can paste CTRE examples in unchanged:

```java
MotorConfig.flywheel()
    .withPID(0.3, 0.0, 0.0)
    .withCtreConfig(cfg -> {
        // straight from CTRE's docs
        cfg.MotorOutput.PeakForwardDutyCycle = 0.8;
    })
    .build();
```

For TalonFXS (Minion) motors, use `.withCtreFxsConfig(cfg -> ...)`.

---

## The build checks your configs

`MotorConfigConstantsTest` finds **every** `MotorConfig` in `Constants.java` and checks it on every build, the same way `NodeBoundsTest` checks field positions. The build fails with a plain-English message for mistakes that would otherwise compile and then misbehave on the robot:

| Mistake | Message tells you |
|---------|-------------------|
| No or zero supply limit | It's the brownout protection |
| Sustained supply limit higher than the supply limit | Lower it |
| Elevator without a drum diameter | Add `.withDrumDiameterMeters(...)` |
| PID gains on a roller (torque control) | They'd be silently ignored |
| Torque control without FOC | Needs `.withFOC()` / Phoenix Pro |
| Gravity compensation on a flywheel | Only works with position control |
| Motion Magic with no speed limits | The mechanism would never move |

To add a check, add it to `MotorConfig.problems()`.

---

## Without a preset

`MotorConfig.builder(ControlMode.X)` still works for anything that doesn't fit a preset. It starts from CTRE's defaults (120 A stator / 70 A supply). Prefer a preset when one fits.
