# For AI agents

Asked to design a robot or mechanism? Read `skills/start-frc-robot/SKILL.md` first and follow it.

## Get CAD for an FRC part

Run these in `skills/frc-parts`. Python 3.8 or later, no packages.

```
python frcparts.py search bearing 1/2 hex --brand rev --json   # find parts; every word must match
python frcparts.py show WCP-0940 --json                        # links and notes for one part
python frcparts.py get WCP-0940 REV-21-1650 -o cad --json      # download; accepts part numbers or ids
python frcparts.py list --groups                               # what the catalog covers
```

- Exit code 1 means that something wasn't found or gave no file. The `note` field says why.
- `get` takes the manufacturer's own file first. If there is none, it copies our drawing and says so in `from` and `note`. `--official-only` turns that off, and `--drawn` always takes the drawing.
- Most files are STEP. A few are Parasolid (`.x_t`) or SolidWorks, or come from a zip, which is unpacked.
- `"cad_kind": "folder"` is a shared Google Drive folder. The tool can't download it: give the user the link.
- Tell the user when a part is our drawing. Never call it the manufacturer's file.
- Don't download the whole catalog. Get only the parts that the robot uses, and keep the files.
- Never guess a part number or a link. If a part isn't here, say so and point to the manufacturer's site.

## Hosts the tool uses

If your sandbox blocks these, ask the user to allow them:

`wcproducts.info`, `www.revrobotics.com`, `documents.andymark.com`, `drive.google.com`, `drive.usercontent.google.com`, `raw.githubusercontent.com`, `cdn.shopify.com`, `www.dropbox.com`

## Design work

Read the skill that fits before you design: `skills/<name>/SKILL.md`.

| Skill | Read it before |
|---|---|
| `start-frc-robot` | A new design that starts from nothing |
| `robot-workflow` | A robot with more than one mechanism |
| `cad-viewer` | Showing a design, or changing one that has a viewer |
| `frc-parts` | Any bought part, or a blocked download |
| `cad-design-style` | Any CAD change |
| `frc-robot-rulebook` | Anything on an FRC robot |
| `printed-part-threads` | Any screw that holds in a 3D print |
| `robot-wiring` | Any wire, plug or zip tie |
