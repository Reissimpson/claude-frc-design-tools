# Claude FRC Design Tools

Tools for designing FRC robots with Claude or another AI agent. They work without AI too.

| Folder | What it is |
|---|---|
| [`frc-parts-library`](frc-parts-library) | A catalog of about 1,500 FRC parts with links to each manufacturer's own CAD, a tool that downloads them, and 426 parts drawn by Claude as STEP files |
| [`skills`](skills) | Four skills that teach Claude how to design robots, printed parts, threads and wiring |
| [`design-log`](design-log) | An empty log for your own corrections, which the skills read |

## Get a part's CAD

You need Python 3.8 or later, and nothing else.

```
git clone https://github.com/Reissimpson/claude-frc-design-tools
cd claude-frc-design-tools/frc-parts-library
python frcparts.py search kraken x60
python frcparts.py get WCP-0940 REV-21-1650
```

The files land in a folder named `cad`. No Python? Open [`catalog.csv`](frc-parts-library/catalog.csv), search for the part and use its link.

## Use it with an AI agent

Give the agent this repository. [`AGENTS.md`](AGENTS.md) tells it how to find and download parts. For example:

> Clone https://github.com/Reissimpson/claude-frc-design-tools, read AGENTS.md, then get the CAD for an SDS MK5n and a Kraken X60.

The agent needs internet access to the manufacturers' sites. If its sandbox blocks them, allow the hosts listed in `AGENTS.md`.

## Add the skills to Claude

- **Claude Code:** copy the folders in `skills` to `~/.claude/skills`.
- **Claude app:** zip one skill's folder and upload it under your skill settings.

## Good to know

- **Manufacturers' files are not in this repository.** The catalog links to them, and the tool downloads them from the manufacturer. Each manufacturer's own terms apply to its files.
- **Parts drawn by Claude are not the manufacturers' files.** They follow listed dimensions and measurements. Check one against the real part before you cut anything that depends on it.
- Lines marked *(unconfirmed)* in the skills are guesses. Nothing made with the wiring method has been built yet.
- Check every size and limit against the current game manual.
- This is a personal project. It isn't affiliated with or endorsed by Anthropic, FIRST or any manufacturer named here. Product names belong to their owners.

## Help improve it

Found a dead link, a missing part or a wrong size? Open an issue, or send a pull request. [How to add a part](frc-parts-library/README.md#add-or-fix-a-part).

## License

[MIT](LICENSE) for everything in this repository. It doesn't cover the manufacturers' files that the catalog links to.
