# Autonomous

This page explains how to write autonomous routines with `AutoSequence`: one line per thing that happens, top to bottom.

> **Applies to the `SystemCore` branch** (WPILib 2027, Commands v3). It becomes `main` at kickoff.

---

## How it works

A routine is a list of steps. There are two kinds:

- **Path steps** say where the robot drives: `checkpoint`, `waypoint`, `endpoint`.
- **Everything else** (deploy the intake, shoot, wait) happens in order.

```java
new AutoSequence()
    .resetPose(Nodes.Robot.Start.RIGHT)
    .checkpoint(OVER_BUMP, Accuracy.TIGHT)
    .intakeDeploy()                                  // happens while the robot drives on
    .slow().checkpoint(SUBWAY_ENTRY)
    .intakeRetract()                                 // happens while the robot drives on
    .endpoint(SHOOT_SPOT).facing(Nodes.FieldElements.Hub.CENTER)
    .shootUntil(19.99)                               // happens while stopped
    .build();
```

### Path steps

| Step | Meaning | Does the list wait? | Robot |
|---|---|---|---|
| `.checkpoint(node)` | Drive **through** this node | Until the robot reaches it | **Keeps moving** |
| `.waypoint(node)` | A shaping point: keeps the route where you want it | No; it isn't a step | Keeps moving |
| `.endpoint(node)` | Drive to this node and **stop** | Until the robot has stopped there | Stops |

> **The one rule:** after a checkpoint, the robot **keeps driving** toward the next endpoint while the steps after the checkpoint run. To stop and then do something, use an endpoint.

When the list reaches a path step, the robot starts driving the whole route up to the next endpoint **in the background**. Path steps just wait for "reached". If an action takes long enough that the robot passes the next checkpoint first, that checkpoint's wait finishes immediately; nothing is missed.

This replaces the 2026 `parallel(seq -> seq.moveThrough(...), seq -> seq.intakeDeploy())` groups: every one of those was "do X while driving to Y", which is now just a checkpoint followed by X.

---

## Creating a routine

Each routine is its own class in `robot/auto/routines/`, with an `@Autonomous` annotation, extending `AutoOpMode`. **There's no list to register it in:** WPILib finds every `@Autonomous` class and shows it in the Driver Station's autonomous drop-down.

Start by **copying `ExampleRouteAuto.java`** (a route with each kind of path step), then rename the class and the `@Autonomous` name.

```java
@Autonomous(name = "Sweep")
public final class SweepAuto extends AutoOpMode {

    @Override
    protected Command build() {
        return new AutoSequence()
            .maxSpeed(0.8)
            .resetPose(Nodes.Robot.Start.RIGHT)
            // your steps here
            .build();
    }
}
```

### When does it run?

| Moment | What happens |
|--------|--------------|
| Routine **selected** on the Driver Station | WPILib creates the class. While the robot is disabled, the routine is built once as a **warm-up**: the first build loads a lot of code, and doing it now means the robot doesn't sit still at the start of auto. A routine with mistakes shows an error on the Driver Station now, not at enable. |
| Robot **enabled** | The routine is built again (the alliance and side are known now) and starts. |
| Robot **disabled** | The routine stops, including any route it was driving. |
| A different OpMode selected | Everything from this routine is removed. |

---

## Accuracy: how close is "reached"?

Checkpoints and waypoints count as reached when the robot is close enough in **position and heading**. Pick a preset:

| Preset | Distance | Heading | Use |
|---|---|---|---|
| `Accuracy.PRECISE` | 0.1 m | 5° | Lining up before a bump or a narrow gap |
| `Accuracy.TIGHT` | 0.2 m | 15° | Most checkpoints |
| `Accuracy.NORMAL` | 0.4 m | 30° | The default, when no preset is given |
| `Accuracy.LOOSE` | 0.7 m | 45° | Roughly there; fastest |

```java
.checkpoint(Nodes.SUBWAY_ENTRY)                       // NORMAL
.checkpoint(Nodes.OVER_BUMP, Accuracy.PRECISE)        // square up before the bump
.checkpoint(Nodes.MIDFIELD, 0.3, 20)                  // exact numbers, for rare cases
```

The presets live in `Constants.kAuto.Accuracy`. **Change a preset there and every auto that uses it changes.** Typing `Accuracy.` in VS Code lists them, so you don't have to memorize the names.

If the robot is in position but its heading is behind (say it needs 45° for the bump but is at 70°), it slows at the checkpoint until the heading catches up, then continues. It won't wait more than a second.

Endpoints have their own tighter tolerance: **5 cm**.

---

## Heading

Every node has a heading: `Node.at(x, y, degrees)`. While driving to a node, the robot **always turns toward that node's heading**. Whether an endpoint also **waits** for it is up to you, because turning costs time:

| You write | Robot turns toward | Endpoint waits for heading? |
|---|---|---|
| `.endpoint(NODE_A)` | NODE_A's heading | No: finishes on position. Fastest |
| `.endpoint(NODE_A).heading()` | NODE_A's heading | **Yes** (within 3°) |
| `.endpoint(NODE_A).heading(90)` | 90° (overrides the node) | **Yes** |
| `.endpoint(NODE_A).facing(Nodes.FieldElements.Hub.CENTER)` | The angle that points at the hub **from NODE_A's position** | **Yes** |

- Use `.facing(...)` before shooting. The angle is worked out from where the robot will be, not from where it is now, so it doesn't wobble while driving.
- A plain `.endpoint(node)` behaves like 2026's `driveTo`: it turns on the way but can finish mid-turn. That's why 2026 autos needed a `pointToTarget` after every drive. Now `.facing(...)` does it in one step.
- On a checkpoint, `.heading(deg)` and `.facing(...)` change which heading the robot turns to; the checkpoint's accuracy decides how close it must be.

---

## Waiting on a node: `.holdUntil(condition)`

Sometimes the robot must not leave a node until something is done, like the intake being fully down before sweeping:

```java
.checkpoint(OVER_BUMP)
.intakeDeploy()                                              // starts deploying while driving
.slow().checkpoint(SUBWAY_ENTRY).holdUntil(AutoBuilder.robot.intakeArm::isDeployed)
.slow().checkpoint(SUBWAY_EXIT)                              // only once the intake is down
```

The robot drives to the node, **stays on it** until the condition is true, then continues **without a full stop**. If the condition is already true when it arrives, it doesn't slow down at all. (2026 did this with `parallel(seq -> seq.moveThrough(X), seq -> seq.intakeDeploy())`.)

It gives up after `kAuto.HOLD_TIMEOUT_SECONDS` (3 s), so a jammed mechanism can't stop the whole auto. For a tighter limit, add `.by(...)` too.

> The condition must be something that finishes **on its own**, such as an action started *before* the node (like `intakeDeploy()` above). Steps written after the checkpoint don't run until the checkpoint is done, so they can't release the hold.

Tip: in a routine that holds often, a local variable keeps the lines short: `var arm = AutoBuilder.robot.intakeArm;` then `.holdUntil(arm::isDeployed)`.

---

## Time cutoffs: `.by(seconds)`

```java
.checkpoint(Nodes.SUBWAY_ENTRY).by(2.7)    // if not reached 2.7 s into auto, count it as reached and move on
```

Use it when match time is tight and a node mustn't hold up the rest of the auto. (This replaces 2026's `moveThroughBy` and `driveToBy`.)

---

## Speed

```java
new AutoSequence().maxSpeed(0.8)        // the whole auto at 80% of top speed
.slow().checkpoint(node)                // this leg at half the auto's speed
.creep().checkpoint(node)               // this leg at 30% of the auto's speed (lining up)
.speed(0.7).checkpoint(node)            // this leg at 70% of the auto's speed
.withSpeed(2.0).checkpoint(node)        // this leg at 2.0 m/s
```

A speed modifier goes **right before** a path step (or `driveForwardMeters`) and applies to that one leg. Put anywhere else, it does nothing, so the build refuses it.

The drivetrain's acceleration limits (see [Swerve Drive](Swerve-Drive#acceleration-limits)) still apply on top, so a full-speed leg ramps up smoothly.

---

## Left and right: mirroring

**Write routines for the right side of the field** (as seen from your driver station). When the auto is enabled, it checks where the robot is:

| The robot's position comes from | |
|---|---|
| QuestNav (AprilTags) | Automatic |
| The dashboard seed buttons: **Seed Left / Center / Right** | Press the one for where the robot was placed |
| Nothing | The routine runs **as written** (right side) |

On the left side, every node, heading and facing target is mirrored, so one routine covers both sides. You only need separate Left and Right routines when a side needs its own tuning.

```java
.side(Side.LEFT)      // always run mirrored
.noMirror()           // never mirror: routines written for one specific side, or center starts
```

The seed buttons are the booleans under `/Tunables/Auto/` (`SeedLeft`, `SeedCenter`, `SeedRight`). Add them to Elastic as toggle buttons. Each resets itself after seeding.

**The auto never stops itself** because it isn't sure where it is. `resetPose` puts the pose close, and QuestNav corrects it once it's tracking.

### Red alliance

Write every position for the **Blue** alliance. On Red, positions are flipped automatically, on top of mirroring. The flip assumes 180° rotational symmetry, and mirroring assumes the field's left and right halves match (both true for 2026). Check the game manual each season; the formulas are in `FieldFlip`.

---

## Drivers: classic and policy

```java
new AutoSequence()                 // classic (the default)
new AutoSequence(Driver.POLICY)    // the trained policy network
```

| | Classic | Policy |
|---|---|---|
| How it drives | Straight lines between nodes | Steers around obstacles itself |
| Nodes | Add nodes to go around the hub, bump, etc. | Fewer nodes; at most **5 m apart** |
| Build check | Fails if a straight leg passes too close to a field element | Fails if nodes are more than 5 m apart |

Policy and classic autos are **separate routines** ("Sweep" and "Sweep - Policy"), because they use different nodes. **If the policy acts strangely at an event, pick the classic version on the Driver Station.**

The policy driver is being developed in 1507Labs. Until it's installed, a policy auto shows an error and doesn't drive.

---

## Drivetrain steps

| Step | What it does |
|---|---|
| `.resetPose(node)` | Sets where the robot is. **Put it first.** Mirrored and flipped like every node. |
| `.driveForwardMeters(m)` | Drives straight forward along the current heading and stops (e.g. creeping into the human player station). |
| `.pointToTarget(location)` | Turns in place to face a field location. |
| `.changeHeading(degrees)` | Turns in place to a heading. |
| `.stop()` | Stops the drivetrain. |

These use the drivetrain themselves, so they **can't go between a checkpoint and its endpoint**: they would cancel the route. Put them after an endpoint. For turning at the end of a route, `.facing(...)` / `.heading(...)` on the endpoint is faster anyway.

---

## Robot actions

Actions are one-line wrappers in `AutoSequence`'s **ROBOT ACTIONS** section, around your subsystems' commands. Subsystems are reachable as `AutoBuilder.robot.<name>`, and every subsystem in `Robot.java` is available automatically.

```java
// An action that FINISHES (deploy an arm, shoot until a time):
public AutoSequence intakeDeploy() {
    return add("intakeDeploy", place -> AutoBuilder.robot.intake.deployCommand());
}

// An action that KEEPS RUNNING (rollers): starts in the background, and the list moves on at once.
public AutoSequence intakeRollersOn() {
    return runInBackground("intakeRollersOn", AutoBuilder.robot.intake.runRollersCommand());
}
```

A keep-running action stops when a later step uses the same subsystem (like `.intakeRollersOff()`), or when the auto ends.

**Why keep-running needs special handling:** when a command finishes, the subsystem's default command (`idle()`) takes over and stops the motor. So "rollers on" must keep running, and in a step list a step that never finishes would block everything after it. (In 2026, `intakeHigh()` set the speed and finished; that no longer works with idle default commands.)

---

## Waiting and time

The auto timer **starts automatically** when the routine starts.

| Step | What it does |
|---|---|
| `.waitSeconds(s)` | Waits a fixed time |
| `.waitUntilTime(s)` | Waits until `s` seconds into auto |
| `.waitUntil(condition)` | Waits until a condition is true, e.g. `.waitUntil(AutoBuilder.robot.intake::hasPiece)` |
| `.endAtTime(s)` | A command that finishes at `s` seconds, for wrappers like `shootUntil` |
| `.addCommand(command)` | Adds any command as a step |
| `.withName("label")` | Renames the step just added; the name shows in the command log |

---

## Mistakes caught before the robot moves

`build()` refuses a routine with a mistake, with a message saying what to fix:

- a speed modifier that isn't right before a path step;
- `.heading()`, `.facing()` or `.by()` that isn't right after a path step;
- a drivetrain step between a checkpoint and its endpoint;
- a waypoint after the last checkpoint/endpoint (the robot would never drive to it);
- `.holdUntil()` that isn't right after a path step;
- a policy auto when the policy isn't installed.

**`AutoRoutinesTest` builds every routine on every build.** A routine with a mistake, or with a route warning (a classic leg through the hub, policy nodes too far apart), fails the build, so it never reaches the robot.

---

## Groups (rarely needed)

Checkpoints cover "do X while driving", and `.holdUntil` covers "wait here until X is done". For running several **actions** together, groups still exist. Each branch is written as a lambda, `seq -> seq.step1().step2()`:

```java
.parallel(seq -> seq.spinUpShooter(), seq -> seq.raiseHood())    // ends when ALL finish
.race(seq -> seq.shoot(), seq -> seq.waitSeconds(2.0))           // ends when the FIRST finishes
.deadline(seq -> seq.shoot(), seq -> seq.agitate())              // ends when the first branch finishes
```

Branches can't contain path steps.

---

## Nodes: named field positions

`Nodes.java` holds named positions: `Node.at(x, y, degrees)` for where the robot drives (starts, scoring spots, waypoints), and `Node.location(x, y)` for where field structures are (like `Nodes.FieldElements.Hub.CENTER`, used with `.facing`). Update it each season from the game manual. `NodeBoundsTest` fails the build if a node is off the field or would put the robot inside a structure.

---

## Reading an auto in the log

| Log entry | Shows |
|---|---|
| `Commands/Events` | Every step's start and end (`START Swerve.resetPose`, `START Auto.route to node 2`, ...) |
| `Auto/Route/Events` | Every node: `REACHED node 0 CHECKPOINT`, `CUT OFF (time)`, `GAVE UP (stuck)` |
| `Auto/Route/Target`, `Auto/Route/Node` | The node being driven to, every loop (AdvantageScope can draw the target on the field) |
| `Auto/Route/Holding` | True while the robot is waiting on a node for `.holdUntil` |
| `Auto/Mirrored`, `Auto/Driver` | Whether the routine ran mirrored, and which driver |

If the robot gets stuck (pushed against something) or takes too long on one node, the route gives up, logs why, and the auto continues instead of hanging.

---

## From 2026 routines

| 2026 | 2027 |
|---|---|
| `moveThrough(node, 0.2)` | `checkpoint(node, Accuracy.TIGHT)` |
| `driveTo(node)` | `endpoint(node)` |
| `driveTo(node)` + `pointToTarget(Hub.CENTER)` | `endpoint(node).facing(Hub.CENTER)` |
| `parallel(seq -> seq.moveThrough(A, r), seq -> seq.intakeDeploy())` | `.intakeDeploy()` right after the **previous** checkpoint, then `.checkpoint(A).holdUntil(...deployed)`: the deploy happens while driving to A, and the robot waits at A until it's done (like 2026) |
| `moveThroughBy(node, r, 2.7)` / `driveToBy(node, 5.9)` | `checkpoint(node).by(2.7)` / `endpoint(node).by(5.9)` |
| `withSpeed(MaxSpeed * 0.5)` | `slow()` (or `speed(0.5)`) |
| `withSpeed(MaxSpeed * 0.7)` | `speed(0.7)` |
| Speed in the chooser (`MAX_SPEED * 0.8`) | `.maxSpeed(0.8)` |
| `driveDistance(0.25)` | `driveForwardMeters(0.25)` |
| Separate Left and Right copies | One routine, mirrored |
| `withDebug()` | Removed: `Commands/Events` and `Auto/Route/Events` log every step already |

---

## Tips

- **Always call `resetPose()` first**, so the robot starts from a known position (and mirroring knows the side).
- **Test in the simulator first.** Watch the field view and `Auto/Route/Events` before a real robot.
- **Name routines clearly.** `@Autonomous(name = "Sweep - Policy")` beats `"Auto2"`. The drivers pick from this list at a match.
