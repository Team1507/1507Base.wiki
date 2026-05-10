# Autonomous

This page explains how to write autonomous routines using the `AutoSequence` fluent builder.

---

## How it works

`AutoSequence` is a step-by-step builder. You chain method calls — each one adds a command to a list. When you call `.build()` at the end, all the steps are assembled into a single sequential command that runs during auto.

```java
public static Command build() {
    return new AutoSequence()
        .startTimer()
        .resetPose(Nodes.Robot.Start.CENTER)
        .driveForwardMeters(5.0, true)
        .stop()
        .build();
}
```

---

## Creating a routine

Create a file in `robot/auto/routines/`. Each routine has a single static `build()` method that returns a `Command`.

```java
package org.team1507.robot.auto.routines;

import org.team1507.robot.auto.AutoSequence;
import org.team1507.robot.auto.nodes.Nodes;
import org.team1507.robot.Constants.kSwerve;
import edu.wpi.first.wpilibj2.command.Command;

public final class MyRoutine {

    public static Command build() {
        return new AutoSequence()
            .startTimer()
            .resetPose(Nodes.Robot.Start.LEFT)
            .slow().driveToPoint(Nodes.Robot.Score.LEFT, true)
            // add your steps here
            .stop()
            .build();
    }

    private MyRoutine() {}
}
```

Then register it in `Robot.java`:

```java
autoChooser.addOption("My Routine", MyRoutine.build());
```

---

## AutoBuilder

`AutoBuilder` is a static registry of all subsystems. Auto routines access subsystems through it — they never create their own references.

`AutoBuilder.init(swerve, ...)` is called once in `Robot.java` during construction, before any routines are built.

If you add a new subsystem that auto routines need to use, add it to `AutoBuilder` following the instructions in [[Adding a Subsystem]].

---

## Drive commands

| Method | What it does |
|--------|-------------|
| `resetPose(pose)` | Sets the robot's known position on the field. Call this first in every routine. |
| `driveForwardMeters(distance, stopAtEnd)` | Drives straight forward a fixed distance. Speed from the preceding modifier, or full speed if none. |
| `driveToPoint(pose, stopAtEnd)` | Drives to a field coordinate using APF deceleration. Speed from the preceding modifier, or full speed if none. |
| `changeHeading(degrees)` | Rotates to face a new direction (0° = away from driver station). |
| `stop()` | Stops all drive motors. |

### The `stopAtEnd` parameter
- `true` — the robot decelerates and stops at the target. Use at the end of a path or before a precise action.
- `false` — the robot passes through the target at speed. Use for waypoints in the middle of a path.

---

## Speed modifiers

Speed modifiers change how fast the next motion step runs. They must appear **immediately before** the motion step they apply to, and reset automatically after that step.

```java
.slow().driveToPoint(Nodes.Robot.Score.LEFT, true)     // 50% speed, precise approach
.creep().driveToPoint(Nodes.Robot.Pickup.STATION, true) // 30% speed, final alignment
```

| Method | Speed | Angular rate | When to use |
|--------|-------|-------------|-------------|
| *(none)* | 100% | 100% | Normal driving |
| `.slow()` | 50% | 75% | Approach paths, near obstacles |
| `.creep()` | 30% | 50% | Final alignment, very precise positioning |
| `.withSpeed(m/s)` | Custom | 100% | Specific speed requirement |
| `.withSpeed(m/s, rad/s)` | Custom | Custom | Full speed control |

---

## Groups: running steps in parallel

Sometimes you want two things to happen at the same time — like driving and spinning up a flywheel. Groups let you do this.

Each branch inside a group is written as a lambda `seq -> seq.step1().step2()`. The `seq` is a fresh AutoSequence for that branch only.

### parallel — ends when ALL branches finish

```java
.parallel(
    seq -> seq.slow().driveToPoint(Nodes.Robot.Score.RIGHT, true),
    seq -> seq.shooterSpinUp()
)
// Both driving and spinning up the shooter happen at the same time.
// The sequence continues after the robot arrives AND the shooter is spun up.
```

### race — ends when the FIRST branch finishes

```java
.race(
    seq -> seq.driveToPoint(Nodes.Robot.Pickup.APPROACH, true),
    seq -> seq.waitSeconds(2.0)
)
// The robot drives toward the pickup, but stops after 2 seconds
// even if it hasn't arrived (in case of a stall or obstacle).
```

### deadline — ends when the FIRST argument finishes

```java
.deadline(
    seq -> seq.creep().driveToPoint(Nodes.Robot.Pickup.STATION, true),  // this drives
    seq -> seq.intakeRun()                                               // this runs alongside
)
// Intake runs the entire time the robot is driving to the pickup station.
// When the robot arrives, the intake stops too.
```

---

## Timer utilities

If you need to gate actions on match time:

```java
new AutoSequence()
    .startTimer()                    // start counting from 0
    .resetPose(Nodes.Robot.Start.CENTER)
    .slow().driveToPoint(Nodes.Robot.Score.CENTER, true)
    .waitUntilTime(3.0)              // wait until 3 seconds into auto
    .shoot()
    .build();
```

| Method | What it does |
|--------|-------------|
| `.startTimer()` | Resets and starts the auto timer. Call this first. |
| `.waitUntilTime(seconds)` | Pauses the sequence until the timer reaches this time. |
| `.waitSeconds(seconds)` | Pauses the sequence for a fixed duration. |
| `.endAtTime(seconds)` | Returns a Command that finishes when the timer reaches a time. Used inside `.addCommand()` with `Commands.race()`. |

---

## Nodes — named field positions

`Nodes.java` contains named `Pose2d` positions for every important location on the field: starting poses, scoring spots, pickup stations, etc.

```java
// Starting positions
Nodes.Robot.Start.LEFT
Nodes.Robot.Start.CENTER
Nodes.Robot.Start.RIGHT

// Update Nodes.java each year with positions from the game manual
```

When you set up these positions, the robot can navigate to them by name, which makes routines much easier to read.

---

## Full example routine

```java
public static Command build() {
    return new AutoSequence()
        .startTimer()
        .resetPose(Nodes.Robot.Start.RIGHT)

        // Drive to scoring position while spinning up
        .parallel(
            seq -> seq.slow().driveToPoint(Nodes.Robot.Score.RIGHT, true),
            seq -> seq.shooterSpinUp()
        )

        // Score at 4 seconds
        .waitUntilTime(4.0)
        .shoot()

        // Drive to pickup with intake running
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
```

---

## Tips

- **Always call `resetPose()` first.** Without it, the robot thinks it's at field origin (0, 0) and all `driveToPoint` targets will be wrong.
- **Use `startTimer()` if you use any timer methods.** Without it, `waitUntilTime()` will never trigger.
- **Test with the simulator first.** You can run auto routines in the WPILib sim and watch the field visualization before touching a real robot.
- **Name your routines clearly.** `ScoreAndPickup` is better than `Auto2`.
