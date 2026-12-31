# Claude FRC Design Tools

Tools for designing FRC robots with Claude or another AI agent. The parts library works without AI too.

## Start designing

**1. Add it to Claude, once.**

- **Claude app or claude.ai:** open [Customize > Plugins](https://claude.ai/customize/plugins), choose **Add > Add marketplace**, and enter `Reissimpson/claude-frc-design-tools`. Then add **frc-design**.
- **Claude Code:** type `/plugin install frc-design --marketplace Reissimpson/claude-frc-design-tools`
- **Another AI agent:** paste this in front of your request: `Clone https://github.com/Reissimpson/claude-frc-design-tools and follow its AGENTS.md.`

**2. Start a new chat and say what you want.** For example:

> Design an over-the-bumper intake for this year's game piece, on a 27 x 27 in swerve robot. Show me a first version in 3D.

**3. Look at the sketch.** Claude first draws the robot in 2D and waits for you. Drag the mechanisms, type a new size, or say what to change. When you say yes, it builds the robot in 3D.

For a whole robot, pick the strongest model and high effort. With less, Claude tends to stop early.

What it does then, by [this workflow](skills/robot-workflow/SKILL.md):

1. A swerve drivetrain at your frame size, from the manufacturers' own CAD: modules, motors, tube with the hole grid
2. A subassembly for each mechanism, round real motors, gears, bearings and wheels
3. Electronics, placed for this robot
4. Power and CAN wires, from plug to plug
5. A belly pan with pockets, cut round all of that
6. A check for clashes, and for anything that is still missing
7. Rounds of corrections, each one logged

## The 2D sketch

![The 2025 example robot in the sketch tool, scoring on L4](docs/sketch.png)

[A to-scale sketch](skills/robot-sketch/SKILL.md) on one page, for any robot:

- Drag the arm, elevator, intake or climber through its travel, in the side, front or top view
- Step through every position, with the real field pieces and the game piece on its way through the robot
- Click a size and type a new one. Overlaps, height and reach are checked as you go
- For a shooter: the shot curve, the wheel speed it needs and how far out it scores
- Say or draw what you want, and Claude changes the sketch

**Two robots are in it to use, change or draw again:** a [2026 dumper](skills/robot-sketch/sketches/dumper-2026.md) and a [2025 Reefscape robot](skills/robot-sketch/sketches/reefscape-2025.md), each with every step and number. Ask Claude: "Open the 2026 example sketch, and make it 26 x 30 in."

It works without Claude too. With Node 18 or later:

```
git clone https://github.com/Reissimpson/claude-frc-design-tools
cd claude-frc-design-tools/skills/robot-sketch
node tools/sketch.cjs page my-sketches sketches/dumper-2026.json sketches/reefscape-2025.json
```

Then open `my-sketches/index.html` in a browser. New robot, in the menu at the top left, starts your own.

## The viewer

![A whole 2026 robot in the viewer](docs/viewer.png)

Claude can make [a viewer](skills/cad-viewer/SKILL.md) for each design: a web page with Onshape-style controls that opens fast, also on a phone.

- Hide, isolate, section, measure and weigh parts
- Move the joints, and step through the robot's positions
- Draw or write on a part, and send it to Claude. Claude fixes it and refreshes the page
- Go back to earlier versions, and compare them

Just ask: "Make a viewer for this." It also takes a STEP file from Onshape or other CAD, without the joints. It's made from a design in 3D Builds, the CAD tool in Claude.

**If downloads are blocked:** Claude's sandbox may not reach the manufacturers' sites. Allow the hosts listed in [`AGENTS.md`](AGENTS.md) in your network settings. Without them there are no real parts, only links to click.

## What's in it

| Folder | What it is |
|---|---|
| [`skills`](skills) | Nine skills: a quick start, the 2D sketch, a workflow for a whole robot, a CAD viewer, the parts tool, a robot rulebook, design style, printed threads and wiring. With tools for the drivetrain, belly pan and wires |
| [`frc-parts-library`](frc-parts-library) | A catalog of 1,442 FRC parts as a spreadsheet, 1,181 of them with the manufacturer's own CAD |
| [`design-log`](design-log) | An empty log for your own corrections, which the skills read |

## Get a part's CAD without AI

You need Python 3.8 or later, and nothing else.

```
git clone https://github.com/Reissimpson/claude-frc-design-tools
cd claude-frc-design-tools/skills/frc-parts
python frcparts.py search kraken x60
python frcparts.py get WCP-0940 REV-21-1650
```

The files land in a folder named `cad`. No Python? Open [`catalog.csv`](frc-parts-library/catalog.csv), search for the part and use its link.

## Good to know

- **Manufacturers' files are not in this repository.** The catalog links to them, and the tool downloads them from the manufacturer. Each manufacturer's own terms apply to its files.
- **Shapes and sizes in those files are never changed.** The tool turns other formats into STEP, sets the real colors where a file has none, and notes where the mounting points are.
- Lines marked *(unconfirmed)* in the skills are guesses. Nothing made with the wiring method has been built yet.
- Check every size and limit against the current game manual.
- This is a personal project. It isn't affiliated with or endorsed by Anthropic, FIRST, Onshape or any manufacturer named here. Product names belong to their owners.

## Help improve it

Found a dead link, a missing part or a wrong size? Open an issue, or send a pull request. [How to add a part](frc-parts-library/README.md#add-or-fix-a-part).

## License

[MIT](LICENSE) for everything in this repository. It doesn't cover the manufacturers' files that the catalog links to.
