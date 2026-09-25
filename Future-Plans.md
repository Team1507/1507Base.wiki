# Future Plans

Ideas and improvements we want to work on later, so they don't get forgotten. **Add to this page whenever an idea comes up.** When work on one starts, move it to the right repo's issues or docs and note it here.

Each idea says where it would live:
- **1507Base:** the skeleton that goes on every year's robot. Only what's needed to get a robot on the field.
- **1507Labs:** experiments and examples. Ideas get proven here before anything moves into 1507Base.

---

## Ideas

### Auto path tester
**Where:** 1507Labs (move to 1507Base once it's proven)
**Added:** 2026-09-25

A test that actually **runs** every auto routine in the simulator, watches the robot's path, and **fails** if anything could cause problems:
- the robot's bumpers hit a field element (hub, trench, bump, ...);
- the robot leaves the field;
- anything else that would be a problem on a real field (to be decided: e.g. a node it never reaches, a route that gives up, the auto running past 20 s).

Pieces that already exist and could be built on:
- `AutoRoutinesTest` already finds and builds every routine on every build.
- `AutoSequenceTest` already runs routes on the simulated robot, loop by loop.
- `NodeBoundsTest` and `RouteGeometry` already have the field-boundary and field-element geometry (with the robot's size).
- The `Auto/Route/Events` log shows reached / gave up / cut off for every node.

Today's build checks only look at straight lines between nodes. This would check the path the robot **really** drives, including overshoot, corners and the policy driver's curves.

### Policy driver
**Where:** 1507Labs, then 1507Base once it has driven a real robot

Runs the trained path policy (Swerve-Policy-Playground) on SystemCore in Java, for autos written with `new AutoSequence(Driver.POLICY)`. See [docs/2027-auto-plan.md](https://github.com/Team1507/1507Base/blob/SystemCore/docs/2027-auto-plan.md), sections 5 and 7. Needs the weight export script and the training updates listed there (endpoint and checkpoint accuracy as inputs, speed as an input, the real acceleration limits, the 8.069 m field width).

### Better simulation (Phase 3)
**Where:** 1507Labs

CTRE's motor simulation plus a simulated battery, so the simulator shows real current draw, voltage sag and the robot's actual control behavior (today's sim motors report no current).

### "Run from anywhere" autos
**Where:** 1507Labs (policy only)

With QuestNav giving the robot's position, an auto like "go to the center, come back and shoot" works from wherever the robot starts: the policy drives to the first node without hitting anything.

### `.depart()` auto step
**Where:** 1507Base, only if a real need comes up

"Start driving now; the next steps happen on the way," for doing something while leaving a stop. No 2026 auto needed it.

---

## Waiting on something

| What | Waiting on |
|---|---|
| Restore QuestNav (code and the [[QuestNav]] wiki page) | QuestNav's 2027 release, probably at kickoff |
| 2026 robot test of the auto framework (re-port the 2026 code, run on last year's robot) | A SystemCore |
| Season Setup Checklist SWERVE and LOGGING items | The 2027 robot |
| CAN port layout for 2027 (which devices on which SystemCore port) | The 2027 robot design |
| Season Setup Checklist sections for field/auto, vision and project setup | Nothing: can be written anytime |
