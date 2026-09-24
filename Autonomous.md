# Autonomous

This page explains how to write autonomous routines using the `AutoSequence` fluent builder.

> **Applies to the `SystemCore` branch** (WPILib 2027, Commands v3). It becomes `main` at kickoff.

---

## How it works

`AutoSequence` is a step-by-step builder. You chain method calls, and each one adds a step. When you call `.build()` at the end, all the steps are put together into one command that runs them in order.

```java
new AutoSequence()
    .resetPose(Nodes.Robot.Start.CENTER)
    .driveForwardMeters(5.0, true)
    .stop()
    .build();
```

---

## Creating a routine

Each routine is its own class in `robot/auto/routines/`. It carries an `@Autonomous` annotation and extends `AutoOpMode`. **There's no list to register it in:** WPILib finds every `@Autonomous` class automatically and shows it in the Driver Station's autonomous drop-down.

The easiest way to start: **copy `DriveForwardAuto.java`**, then rename the class and the `@Autonomous` name.

```java
package org.team1507.robot.auto.routines;

import org.wpilib.command3.Command;
import org.wpilib.opmode.Autonomous;

import org.team1507.lib.core.framework.AutoOpMode;
import org.team1507.robot.auto.AutoSequence;
import org.team1507.robot.auto.nodes.Nodes;

@Autonomous(name = "Score Left")
public final class ScoreLeftAuto extends AutoOpMode {

    @Override
    protected Command build() {
        return new AutoSequence()
            .resetPose(Nodes.Robot.Start.LEFT)
            .slow().driveToPoint(Nodes.Robot.Score.LEFT, true)
            // add your steps here
            .stop()
            .build();
    }
}
```

### When does it run?

| Moment | What happens |
|--------|--------------|
| Routine **selected** on the Driver Station | WPILib creates the class |
| Robot **enabled** | `build()` runs and the routine starts. Building at enable means the alliance color is known, so Red flipping is correct. |
| Robot **disabled** | The routine is stopped |
| A different OpMode selected | Everything from this routine is removed |

---

## AutoBuilder

`AutoBuilder` is a static registry of all subsystems. Auto routines reach subsystems through it; they never create their own.

`AutoBuilder.init(swerve, ...)` is called once in `Robot.java` during construction.

If you add a new subsystem that auto routines need, add it to `AutoBuilder` following [[Adding a Subsystem]].

---

## Drive commands

| Method | What it does |
|--------|-------------|
| `resetPose(pose)` | Sets the robot's known position on the field. Call this first in every routine. Auto-flips for Red alliance. |
| `driveForwardMeters(distance, stopAtEnd)` | Drives straight forward a fixed distance. Speed from the preceding modifier, or full speed if none. Gives up if the robot stalls. |
| `driveToPoint(pose, stopAtEnd)` | Drives to a field position, slowing down near it. Gives up if the robot stalls. Auto-flips for Red alliance. |
| `driveTo(pose)` | Shortcut for `driveToPoint(pose, true)`: drives to a pose and always stops. |
| `moveThrough(waypoint, passRadius)` | Passes through a waypoint at full speed without stopping. Finishes when within `passRadius` meters. Auto-flips for Red alliance. |
| `driveToBy(pose, cutoffSeconds)` | Drives to a pose, but gives up when the auto timer passes `cutoffSeconds`. |
| `moveThroughBy(waypoint, passRadius, cutoffSeconds)` | Passes through a waypoint, but gives up when the auto timer passes `cutoffSeconds`. |
| `pointToTarget(target)` | Rotates in place to face a field position. Does not move. Auto-flips for Red alliance. |
| `changeHeading(degrees)` | Rotates to face a direction in degrees. Adds 180° automatically for Red alliance. |
| `changeHeading(pose)` | Rotates to match the heading stored in a pose. Auto-flips for Red alliance. |
| `stop()` | Stops all drive motors. |

> PathPlanner was removed for 2027 (it has no 2027 build, and we're building our own path approach). The `drivePath` steps from 2026 are gone.

### The `stopAtEnd` parameter
- `true` — the robot slows down and stops at the target. Use at the end of a path or before a precise action.
- `false` — the robot keeps its speed through the target. Use for waypoints in the middle of a path.

### `driveToBy` and `moveThroughBy` — time-budgeted steps

When match time is tight and you can't afford for a drive step to hang, use the `By` versions. They race the drive step against the auto timer, and whichever finishes first moves the sequence on.

```java
.moveThroughBy(Nodes.Robot.Pickup.APPROACH_RIGHT, 0.3, 5.0)   // give up if still driving at 5 s
.driveToBy(Nodes.Robot.Score.RIGHT, 8.0)                       // give up if still driving at 8 s
```

---

## Speed modifiers

Speed modifiers change how fast the next motion step runs. They must come **immediately before** the motion step they apply to, and they reset automatically after that step.

```java
.slow().driveToPoint(Nodes.Robot.Score.LEFT, true)            // 50% speed, careful approach
.creep().driveToPoint(Nodes.Robot.Pickup.STATION_RIGHT, true)  // 30% speed, final alignment
```

| Method | Speed | Angular rate | When to use |
|--------|-------|-------------|-------------|
| *(none)* | 100% | 100% | Normal driving |
| `.slow()` | 50% | 0.75 rotations/s | Approach paths, near obstacles |
| `.creep()` | 30% | 0.5 rotations/s | Final alignment, very precise positioning |
| `.withSpeed(m/s)` | Custom | 100% | A specific speed |
| `.withSpeed(m/s, rad/s)` | Custom | Custom | Full speed control |

---

## Red alliance — automatic field flip

All drive steps in `AutoSequence` automatically flip positions for the Red alliance using `FieldFlip`. You write positions for the **Blue** alliance only; when the robot is Red, they're flipped before they reach the drivetrain.

Your routines work on both sides of the field with no changes. `FieldFlip` assumes 180° rotational symmetry (like the 2026 field). Check the game manual each season: a mirrored field needs different formulas.

---

## Groups: running steps at the same time

Sometimes you want two things at once, like driving while spinning up a flywheel. Groups do this.

Each branch inside a group is written as a lambda, `seq -> seq.step1().step2()`. The `seq` is a fresh AutoSequence for that branch only.

### parallel — ends when ALL branches finish

```java
.parallel(
    seq -> seq.slow().driveToPoint(Nodes.Robot.Score.RIGHT, true),
    seq -> seq.shooterSpinUp()
)
// Driving and spinning up happen at the same time.
// The sequence continues once the robot has arrived AND the shooter is spun up.
```

### race — ends when the FIRST branch finishes

```java
.race(
    seq -> seq.driveToPoint(Nodes.Robot.Pickup.APPROACH_RIGHT, true),
    seq -> seq.waitSeconds(2.0)
)
// The robot drives toward the pickup, but gives up after 2 seconds
// even if it hasn't arrived.
```

### deadline — ends when the FIRST branch finishes, and stops the others

```java
.deadline(
    seq -> seq.creep().driveToPoint(Nodes.Robot.Pickup.STATION_RIGHT, true),  // this sets the length
    seq -> seq.intakeRun()                                                     // runs alongside
)
// The intake runs the whole time the robot drives to the pickup station.
// When the robot arrives, the intake stops too.
```

---

## Timer utilities

The auto timer **starts automatically** when the routine starts, so time-based steps always work.

```java
new AutoSequence()
    .resetPose(Nodes.Robot.Start.CENTER)
    .slow().driveToPoint(Nodes.Robot.Score.CENTER, true)
    .waitUntilTime(3.0)              // wait until 3 seconds into auto
    .shoot()
    .build();
```

| Method | What it does |
|--------|-------------|
| `.waitUntilTime(seconds)` | Pauses until the auto timer reaches this time. |
| `.waitSeconds(seconds)` | Pauses for a fixed time. |
| `.waitUntil(condition)` | Pauses until a condition becomes true, e.g. `.waitUntil(AutoBuilder.shooter::isReady)`. |
| `.startTimer()` | Restarts the timer from 0. Only needed if you want to restart it partway through. |
| `.endAtTime(seconds)` | Returns a command that finishes when the timer reaches a time. For use with `.addCommand()`. |
| `.addCommand(command)` | Inserts any command directly into the sequence. The escape hatch for things that don't have a named step yet. |

---

## Naming steps and debug telemetry

Every command has a name, and the names show up in the match logs. Give a step a clearer name with `.withName("label")` right after it:

```java
.moveThrough(Nodes.Robot.Pickup.APPROACH_RIGHT, 0.4).withName("ApproachPickup")
.driveTo(Nodes.Robot.Pickup.STATION_RIGHT).withName("DockPickup")
```

Add `.withDebug()` anywhere in the chain to also publish each step's start time, duration, and whether it was interrupted, under `Auto/Step00_...`:

```java
new AutoSequence()
    .withDebug()
    .resetPose(Nodes.Robot.Start.RIGHT)
    .driveTo(Nodes.Robot.Score.RIGHT)
    .build();
```

---

## Nodes — named field positions

`Nodes.java` has named `Pose2d` positions for important spots on the field: starting positions, scoring spots, pickup stations, and so on.

```java
// Starting positions
Nodes.Robot.Start.LEFT
Nodes.Robot.Start.CENTER
Nodes.Robot.Start.RIGHT

// Update Nodes.java each year with positions from the game manual
```

Navigating to positions by name makes routines much easier to read. `NodeBoundsTest` checks every node on each build: it fails if a node is outside the field or would put the robot inside a field structure.

---

## Full example routine

```java
@Autonomous(name = "Score, Pickup, Score")
public final class ScorePickupScoreAuto extends AutoOpMode {

    @Override
    protected Command build() {
        return new AutoSequence()
            .resetPose(Nodes.Robot.Start.RIGHT)

            // Drive to the scoring position while spinning up
            .parallel(
                seq -> seq.slow().driveToPoint(Nodes.Robot.Score.RIGHT, true),
                seq -> seq.shooterSpinUp()
            )

            // Score at 4 seconds
            .waitUntilTime(4.0)
            .shoot()

            // Drive to pickup with the intake running
            .deadline(
                seq -> seq.creep().driveToPoint(Nodes.Robot.Pickup.STATION_RIGHT, true),
                seq -> seq.intakeRun()
            )

            // Drive back and score again
            .driveToPoint(Nodes.Robot.Score.RIGHT, true)
            .shoot()

            .stop()
            .build();
    }
}
```

(`shooterSpinUp`, `shoot` and `intakeRun` are examples. Add wrappers like them for your season's mechanisms; see [[Adding a Subsystem]].)

---

## Tips

- **Always call `resetPose()` first.** Without it, the robot thinks it's at the field origin (0, 0), and every `driveToPoint` target is wrong.
- **Test in the simulator first.** Run the routine in the WPILib sim and watch the field view before touching a real robot.
- **Name routines clearly.** `@Autonomous(name = "Score Left")` is better than `"Auto2"`. The drivers pick from this list at a match.
