# Claude FRC Design Tools

Tools for designing FRC robots with Claude or another AI agent. The parts library works without AI too.

## Start designing

**1. Add it to Claude, once.**

- **Claude app or claude.ai:** open [Customize > Plugins](https://claude.ai/customize/plugins), choose **Add > Add marketplace**, and enter `Reissimpson/claude-frc-design-tools`. Then add **frc-design**.
- **Claude Code:** type `/plugin install frc-design --marketplace Reissimpson/claude-frc-design-tools`
- **Another AI agent:** paste this in front of your request: `Clone https://github.com/Reissimpson/claude-frc-design-tools and follow its AGENTS.md.`

**2. Start a new chat and say what you want.** For example:

> Design an over-the-bumper intake for this year's game piece, on a 27 x 27 in swerve robot. Show me a first version in 3D.

Claude picks a layout, gets the CAD for the real parts and builds a first version. Then tell it what's wrong, and go again.

**For a whole robot**, Claude follows [this workflow](skills/robot-workflow/SKILL.md):

1. Rules, and a 2D side view for the motion
2. One layout file with every shared number
3. A subassembly for each mechanism, built and checked alone
4. Merge, and check for clashes in every position
5. Wires
6. Rounds of corrections, each one logged

## The viewer

![A robot frame and intake in the viewer](docs/viewer.png)

Claude can make [a viewer](skills/cad-viewer/SKILL.md) for each design: a web page with Onshape-style controls that opens fast, also on a phone.

- Hide, isolate, section, measure and weigh parts
- Move the joints, and step through the robot's positions
- Draw or write on a part, and send it to Claude. Claude fixes it and refreshes the page
- Go back to earlier versions, and compare them

There are two pages: an editor for you, and a viewer for sharing that has no notes, drawings or history.

Just ask: "Make a viewer for this." It also takes a STEP file from Onshape or other CAD, without the joints. It's made from a design in 3D Builds, the CAD tool in Claude.

**If downloads are blocked:** Claude's sandbox may not reach the manufacturers' sites. It then uses the drawings from this repository, or gives you links to click. To fix that, allow the hosts listed in [`AGENTS.md`](AGENTS.md) in your network settings.

## What's in it

| Folder | What it is |
|---|---|
| [`skills`](skills) | Eight skills: a quick start, a workflow for a whole robot, a CAD viewer, the parts tool, a robot rulebook, design style, printed threads and wiring |
| [`frc-parts-library`](frc-parts-library) | A catalog of about 1,500 FRC parts as a spreadsheet, and 426 parts drawn by Claude as STEP files |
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
- **Parts drawn by Claude are not the manufacturers' files.** They follow listed dimensions and measurements. Check one against the real part before you cut anything that depends on it.
- Lines marked *(unconfirmed)* in the skills are guesses. Nothing made with the wiring method has been built yet.
- Check every size and limit against the current game manual.
- This is a personal project. It isn't affiliated with or endorsed by Anthropic, FIRST, Onshape or any manufacturer named here. Product names belong to their owners.

## Help improve it

Found a dead link, a missing part or a wrong size? Open an issue, or send a pull request. [How to add a part](frc-parts-library/README.md#add-or-fix-a-part).

## License

[MIT](LICENSE) for everything in this repository. It doesn't cover the manufacturers' files that the catalog links to.
