---
name: "frc-parts"
description: "Find real FRC parts and download their CAD: motors, swerve modules, gearboxes, gears, wheels, bearings, shafts, tube, screws and electronics from WCP, REV, AndyMark, ThriftyBot, SDS and CTRE. Use whenever a robot design needs a bought part, a part number or a STEP file."
---

# FRC parts

`frcparts.py` beside this file searches a catalog of about 1,500 parts and downloads the manufacturer's own CAD. It needs Python 3.8 or later, and no packages. Run it by its full path, and save files in the user's project.

```
python frcparts.py search bearing 1/2 hex --brand rev --json   # every word must match
python frcparts.py show WCP-0940 --json                        # links and notes for one part
python frcparts.py get WCP-0940 REV-21-1650 -o cad --json      # takes part numbers or ids
python frcparts.py list --groups                               # what it covers
```

- Get all the parts a design needs in one `get`. Don't download the whole catalog.
- `get` takes the manufacturer's file first, then our drawing. `from` says which one it was. Tell the user when a part is our drawing.
- `"cad_kind": "folder"` is a shared folder. Give the user the link.
- Never guess a part number or a link. If a part isn't in the catalog, say so.

## If a download is blocked

Don't stop. Do these in order, and carry on designing:

1. Add `--drawn`. Our drawings come from GitHub, which most sandboxes allow. If that fails too, run `git clone --depth 1 https://github.com/Reissimpson/claude-frc-design-tools` and use the files in `frc-parts-library/drawn-parts/step`.
2. For a part with no drawing, give the user its `cad_url` to click and attach. List every such part once, in one message.
3. Until the file is there, use a stand-in at real size, named `STAND-IN - part name`.

To unblock it for good, the user can allow these hosts in their network settings: `wcproducts.info`, `www.revrobotics.com`, `documents.andymark.com`, `drive.google.com`, `drive.usercontent.google.com`, `raw.githubusercontent.com`, `cdn.shopify.com`, `www.dropbox.com`.
