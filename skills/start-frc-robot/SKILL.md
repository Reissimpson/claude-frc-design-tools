---
name: "start-frc-robot"
description: "Quick start for a new FRC robot or mechanism: from one sentence to a first 3D design the user can look at. Use when someone wants to start designing a robot, drivetrain, intake, shooter, arm, elevator or climber and has no design yet."
---

# Start an FRC design

The goal is a first design on the screen fast, that the user can react to. It's a starting point, not a finished robot.

1. **Take what they said and go.** If they haven't said what to build, ask that one question. For the rest, use these defaults and say them in one line: MK5n swerve, Kraken motors, 2x1 tube, 1/4 in plate, a 27 x 27 in frame. They can change any of them later.
2. **Load `frc-robot-rulebook` and `cad-design-style`.** Use the rulebook's sections 2, 3 and 5 to 7 now. Leave its full checks and hand-off for later rounds.
3. **Check the limits.** Look up the season's manual for the size, weight and extension limits. If you can't reach it, call the limits provisional.
4. **Pick one layout** and say in two lines why it suits the job. Name one alternative.
5. **Get the bought parts** in one go with `frc-parts`: motors, swerve modules, bearings, gears and wheels.
6. **Split it from the start.** Set up a shared layout and one subassembly for each mechanism, as in `robot-workflow`. In 3D Builds, start from its `starter` files.
7. **Build it and show it.** Use the CAD tool that is here. In Claude, that's 3D Builds. Show the frame and main mechanism as soon as they build, with joints that move, then add detail. Give the user a viewer page for it with `cad-viewer`, and refresh that page from then on.
8. **End with three lines:** what it does, what is still a guess, and the one choice that would change it most.

From then on, follow `robot-workflow` one subassembly at a time, in rounds: the user says what's wrong, Claude fixes it everywhere it occurs. Keep those corrections in `design-log/design-log.md` in the user's project, and create it if it isn't there. Load `printed-part-threads` when a print needs a screw, and `robot-wiring` when wires go in.

Never call this first design ready to cut or order. The checks in the rulebook's section 9 come first.
