# For AI agents

Asked to design a robot or mechanism? Read `skills/start-frc-robot/SKILL.md` first and follow it: a 2D sketch that the user approves, then the whole robot from the manufacturers' own CAD.

## The tools

Python 3.8 or later, no packages. The sketch tool needs Node 18 or later instead. Each file explains itself at the top.

| Command, in `skills/` | What it does |
|---|---|
| `node robot-sketch/tools/sketch.cjs new robot/my-robot.json` | The 2D sketch, for the user to approve: moves, has every position, and can be changed on the page. Also `edit`, `check`, `recipe` and `page` |
| `robot-workflow/tools/sketch.py sketch.json robot/sketch.html` | A plain side and top view, if there is no Node |
| `frc-parts/frcparts.py add @drivebase @electronics WCP-1302 --into robot/project` | Real parts into a 3D Builds design: colored, with named mounting points |
| `robot-workflow/tools/chassis.py robot/project --width 27 --length 27` | Swerve drivetrain at any size, from those parts |
| `robot-wiring/wires.py wires.json robot/project` | Power and CAN wires, plug to plug, with ties |
| `robot-workflow/tools/pan.py pan.json robot/project/belly_pan.part.txt` | Belly pan with a hexagon grid, round what is mounted on it |
| `robot-workflow/tools/finished.py robot/project --wires wires.json` | What the robot still lacks |

## Parts

```
python frcparts.py search bearing 1/2 hex --brand rev --json   # find parts; every word must match
python frcparts.py show WCP-0940 --json                        # links and notes for one part
python frcparts.py get WCP-0940 REV-21-1650 -o cad --json      # the file, colored, for any CAD tool
python frcparts.py list --groups                               # what the catalog covers
```

- Every bought part in a design is the manufacturer's own file. Never redraw one.
- Exit code 1 means that something wasn't found or gave no file. The `note` field says why.
- Most files are STEP. A few are Parasolid (`.x_t`) or come from a zip. Both commands turn Parasolid into STEP.
- Import only files that `add` or `get` wrote. Many of the manufacturers' files have no color or a placeholder, and these commands set the real one.
- Don't download the whole catalog. Get only the parts that the robot uses, and keep the files.
- Never guess a part number or a link. If a part isn't here, say so and point to the manufacturer's site.

## Hosts the tool uses

If your sandbox blocks these, ask the user to allow them:

`wcproducts.info`, `www.revrobotics.com`, `documents.andymark.com`, `drive.google.com`, `drive.usercontent.google.com`, `downloads.limelightvision.io`, `cdn.shopify.com`, `www.dropbox.com`

## Design work

Read the skill that fits before you design: `skills/<name>/SKILL.md`.

| Skill | Read it before |
|---|---|
| `start-frc-robot` | A new design that starts from nothing |
| `robot-sketch` | A 2D sketch, or notes left on one |
| `robot-workflow` | A robot with more than one mechanism |
| `cad-viewer` | Showing a design, or changing one that has a viewer |
| `frc-parts` | Any bought part, or a blocked download |
| `cad-design-style` | Any CAD change |
| `frc-robot-rulebook` | Anything on an FRC robot |
| `printed-part-threads` | Any screw that holds in a 3D print |
| `robot-wiring` | Any wire, plug or zip tie |
