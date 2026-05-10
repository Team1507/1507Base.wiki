# QuestNav

QuestNav uses a Meta Quest VR headset mounted on the robot to give the robot an accurate position on the field. The headset's inside-out tracking sees the field walls and structures as landmarks, then feeds pose measurements into the swerve drive's pose estimator.

---

## Why QuestNav instead of cameras?

Traditional FRC vision uses cameras pointed at AprilTag targets on the field. This works well but has weaknesses — you need direct line-of-sight to a tag, and you can only update when a tag is visible.

QuestNav uses the headset's built-in tracking (the same technology used in VR games). It sees the whole field environment as a continuous map, so it works even when there's no tag directly in view. The Quest sends its 3D pose to the robot over NetworkTables.

---

## How it's set up

QuestNav runs as a subsystem in `lib/core/vision/QuestNavSubsystem.java`. It's created in `Robot.java`:

```java
questNav = new QuestNavSubsystem(
    swerve::addVisionMeasurement,   // where to send pose updates
    swerve::resetPose,              // how to snap pose if Quest is far off
    kQuest.ROBOT_TO_QUEST           // physical offset from robot center to headset
);
```

The subsystem reads the Quest's pose from NetworkTables each loop and calls `swerve.addVisionMeasurement()` to blend it with wheel odometry. The swerve pose estimator weighs both sources based on the standard deviations set in `Constants.kSwerve`.

---

## The ROBOT_TO_QUEST transform

The Quest reports its own position — the center of the headset. But the robot's reference point is its geometric center. The `ROBOT_TO_QUEST` transform corrects for this offset.

It's defined in `Constants.kQuest`:

```java
public static final Transform3d ROBOT_TO_QUEST = new Transform3d(
    -0.202, 0.304, 0.39,
    new Rotation3d(0, 0, Math.toRadians(90))
);
```

**When to update this:**
- If the headset mount position changes (different location on the robot)
- If the headset is rotated differently on its mount

**How to measure:**
1. Measure from the **robot's center** (center of the four wheel modules) to the center of the headset lens
2. Use WPILib coordinates: X = forward, Y = left, Z = up (all in meters)
3. The rotation is the yaw angle of the headset face relative to the robot's forward direction
4. Update the values in `Constants.kQuest.ROBOT_TO_QUEST`

---

## Pre-match pose setup

Before a match, the robot needs to know exactly where it's starting on the field. QuestNav handles this with a dashboard workflow:

In `Robot.java`, three pose preset commands are published to the dashboard:

```java
questNav.setKnownPoseCommand(Nodes.Robot.Start.LEFT)
    .named("Set Pose Left")
    .publishToDashboard();
questNav.setKnownPoseCommand(Nodes.Robot.Start.CENTER)
    .named("Set Pose Start")
    .publishToDashboard();
questNav.setKnownPoseCommand(Nodes.Robot.Start.RIGHT)
    .named("Set Pose Right")
    .publishToDashboard();
```

**Pre-match procedure:**
1. Place the robot at its starting position on the field
2. Open Elastic (or Shuffleboard) on the driver station laptop
3. Press the button matching the starting position ("Set Pose Left", "Set Pose Start", or "Set Pose Right")
4. The command waits for the Quest to confirm a good tracking lock, then snaps odometry to the known field position

If you skip this step, the robot's odometry starts at (0, 0) and auto paths will be wrong.

---

## Updating Nodes for starting positions

`Nodes.java` contains the field coordinates for all three starting positions. These change every year with the new game field layout. Update them from the game manual's field drawing:

```java
public static final class Start {
    public static final Pose2d LEFT   = new Pose2d(/* x, y, rotation */);
    public static final Pose2d CENTER = new Pose2d(/* x, y, rotation */);
    public static final Pose2d RIGHT  = new Pose2d(/* x, y, rotation */);
}
```

Use WPILib coordinates (origin = corner nearest blue alliance, +X toward red alliance, +Y toward top of field).

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| Robot drifts in auto even with vision | Quest tracking is noisy | Increase `VISION_STD_DEV` values in Constants.kSwerve |
| Robot teleports at match start | Pose preset wasn't run | Run the "Set Pose" button before enabling |
| Vision measurements not updating | Quest not connected or NetworkTables path mismatch | Check Quest is powered on and connected to robot network |
| Robot pose jumps around | Quest lost tracking (fast motion, poor lighting) | Mount headset more rigidly; ensure field lighting is adequate |
| Pose is consistently offset | `ROBOT_TO_QUEST` transform is wrong | Re-measure the physical offset and update Constants |

---

## NetworkTables structure

QuestNav communicates over NetworkTables. The data arrives on the `/QuestNav/` table. The subsystem reads:

- `/QuestNav/pose` — the 3D pose of the headset
- `/QuestNav/connected` — whether the Quest is online
- `/QuestNav/timestamp` — the time the measurement was taken

You can monitor these values in AdvantageScope to verify the Quest is working correctly.
