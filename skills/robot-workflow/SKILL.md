---
name: "robot-workflow"
description: "How to build a whole FRC robot in CAD: one shared layout, then a subassembly for each mechanism, then merge, wire and correct in rounds. Use when a design has more than one mechanism, when a robot model is one long list of parts, or when several people or chats work on one robot."
---

# Robot workflow

Don't model a robot as one big unit. Agree on one layout, build each subassembly by itself against it, then merge. A change then stays in one place, and a clash shows up where two subassemblies meet.

`frc-robot-rulebook` has the engineering rules, `cad-design-style` the looks and checks. This file is the order of work. Show something at the end of every step, in the design's viewer (`cad-viewer`), and carry on with the next without waiting, unless the user asked to approve steps.

## 1. Rules and robot sheet

One page: the job, this season's limits with rule numbers, the motor list, and open guesses.

## 2. Side-view sketch

Draw the robot from the side in 2D, at real size: frame, bumpers, game piece, field element, and every mechanism in both end positions. Settle pivots, lengths and travel here, where a change takes seconds. The user's own sketch counts as exact.

## 3. Layout file

Put every number that two subassemblies share in one file, with no solid in it: limits, tubes and plates that others bolt to, pivots, travels, shared holes, and the space that each subassembly may use. Parts read their positions from it. Never type a shared number a second time.

## 4. Split into subassemblies

Take only the ones that the robot has.

| Subassembly | Holds | Gets from the layout |
|---|---|---|
| Drivebase | Frame, swerve, bumpers, belly pan, battery, electronics | Frame size, mounting holes of all the others |
| Intake | Pivot, arms, rollers, their motors | Pivot, travel, handoff point |
| Hopper or indexer | Floor, walls, feed rollers | Handoff points in and out |
| Shooter | Side plates, wheels, hood, feed, motors | Exit point and angle, side plates |
| Elevator and arm | Uprights, stage, carriage, arm, gripper | Uprights, travel, scoring heights |
| Climber | Hooks or wheels, winch, its load path | Frame points that carry the load |
| Wires | All cables, off by default | Connector positions |

- Give each one its own assembly file, and break large ones down once more, such as drivebase into chassis and electronics.
- Each has to come off the robot as a unit. Mechanisms share the frame, not each other's plates.
- The main file only puts subassemblies together. No parts or numbers of its own.

In 3D Builds, copy the files in `starter/` next to this file. It is a frame and a simple intake, split this way, that builds and moves. **It shows the file structure, and is not a robot to make:** it has no motors, bearings, screws or bumpers, and its limits are examples.

```
layout.part.txt      shared numbers, no solid
main.asm.txt         only puts the subassemblies together, with the robot's positions
drivebase.asm.txt    rail.part.txt
intake.asm.txt       intake_mount.part.txt, intake_arm.part.txt, intake_roller.part.txt
```

In Onshape or another CAD tool, use a layout sketch or variables, one document or folder for each subassembly, and a top assembly.

## 5. Build them, one at a time

Drivebase first, since everything bolts to it. Then the mechanism that decides the robot, and then the others along the game piece's path. For each one:

1. Place the bought parts first, from `frc-parts`.
2. Draw the plates, shafts and spacers around them.
3. Build it alone. Move every joint through its full travel, and fix clashes.
4. Trace every motor to the part it turns, and name what holds each part.
5. Run the ten checks in `cad-design-style`, and show it.

If several chats or people work at once, each owns one subassembly. Only one of them changes the layout, and tells the others.

## 6. Merge

- Put all of them together, and check in every position that a match uses: start, intake down, scoring, climbing. Then move the joints that can move together.
- Follow a real-size game piece from the floor to the goal.
- Add up motors, power and weight. Leave about 6 lb for wires and connectors.
- Fix a clash in the subassembly or the layout that caused it, never in the main file. Then build that one alone again.

## 7. Wires

Last, with `robot-wiring`, and as an assembly that can be hidden. Keep their paths and openings free from the start.

## 8. Rounds of corrections

Expect several rounds. The first full version is never the last.

1. The user looks at it in the viewer, moves it, and draws or writes on the parts that are wrong. Read those notes first, at the start of every round.
2. Fix each point everywhere it occurs, also on the other subassemblies.
3. Write it in the design log: what was wrong, the rule it gives, and the check that would have caught it.
4. Rebuild that subassembly, merge, and check again. Refresh the viewer, answer each note there, and say what still fails.

The viewer's history keeps every version, so any round can be undone.

## An existing robot that is one long list

Convert it with no design changes first: layout file, then subassemblies, then main. The part count, weight and positions must match the old model exactly. Only then go on designing.
