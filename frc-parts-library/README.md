# FRC parts library

1,518 parts in 22 categories, from motors and swerve modules to spacers and connectors.

| CAD you can get | Parts |
|---|---|
| The manufacturer's own file, downloaded from the manufacturer | 1,116 |
| The manufacturer's file, in a shared folder that you open in a browser | 57 |
| Only our drawing | 153 |
| No file: name, part number and sometimes a product page | 192 |

426 parts have a drawing by Claude, 273 of them next to a manufacturer's file.

## Commands

Run these in [`skills/frc-parts`](../skills/frc-parts).

| Command | What it does |
|---|---|
| `python frcparts.py search spacer 1/2 hex` | Find parts. Every word must match |
| `python frcparts.py search --brand rev --category gears --has-cad` | Filter by manufacturer and category |
| `python frcparts.py show WCP-0940` | Links and notes for one part |
| `python frcparts.py get WCP-0940 am-0028 -o cad` | Download CAD |
| `python frcparts.py get WCP-0700 --drawn` | Take our drawing instead |
| `python frcparts.py list --groups` | Everything it covers |
| `python frcparts.py check --brand andymark` | Test the links |

Put `#` in quotes, as in `search "#25" sprocket`, or your shell drops it.

## Files

| File | What it is |
|---|---|
| [`../skills/frc-parts/catalog.json`](../skills/frc-parts/catalog.json) | The catalog, for programs and AI agents |
| `catalog.csv` | The same as a spreadsheet, one row for each part number |
| `drawn-parts/step` | Our drawings as STEP, one for each size that is sold |
| `drawn-parts/partdown` | The adjustable originals, in the text format of 3D Builds, the CAD tool in Claude. Change the tooth count or length and export again |

## Where the links go

| Manufacturer | Part numbers | With a download | In a shared folder |
|---|---|---|---|
| West Coast Products | 605 | 587 | |
| REV Robotics | 319 | 292 | |
| AndyMark | 283 | 257 | |
| The Thrifty Bot | 147 | 67 | 60 |
| Swyft Robotics | 109 | 1 | |
| McMaster-Carr | 48 | 0 | |
| Cross The Road Electronics | 20 | 18 | |
| Swerve Drive Specialties | 5 | 5 | |
| Others | 45 | 0 | |

- Swyft, Last Anvil and Redux have no direct link here. Look on their sites.
- On December 30, 2026, 1,157 of the 1,175 links answered. Not tested: 16 shared folders and 2 single files.

## Our drawings

- They follow manufacturers' listed dimensions, and measurements of manufacturers' parts. They are not the manufacturers' files.
- They are simplified: screws have no threads, for example. Take weights from the manufacturer.
- All 426 STEP files open as valid solids in OpenCASCADE, the kernel that FreeCAD uses. None was compared with a part in hand.
- The groups, and some of the listed sizes, follow [FRCDesignLib](https://frcdesign.org), a great Onshape library. If you use Onshape, start there.

## Add or fix a part

Edit `skills/frc-parts/catalog.json`, then open a pull request. A part looks like this:

```json
{
 "id": "wcp-0940",
 "name": "Kraken X60",
 "category": "Motors & Servos",
 "group": "Motors",
 "sources": [
  {
   "manufacturer": "West Coast Products",
   "part_number": "WCP-0940",
   "cad_url": "https://wcproducts.info/files/frc/cad/WCP-0940.STEP",
   "cad_kind": "step",
   "cad_checked": true
  }
 ]
}
```

- Link to the manufacturer's own site. Don't add a manufacturer's file.
- `cad_kind` is `step` or `file` for one file, `zip`, or `folder`.
- Run `python frcparts.py get <id>` before you send it.
