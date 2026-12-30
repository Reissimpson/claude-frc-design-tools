# FRC parts library

1,442 parts in 22 categories, from motors and swerve modules to spacers and connectors. Every CAD file is the manufacturer's own, downloaded from the manufacturer.

| CAD you can get | Parts |
|---|---|
| The manufacturer's own file | 1,181 |
| No file: name, part number and sometimes a product page | 261 |

## Commands

Run these in [`skills/frc-parts`](../skills/frc-parts).

| Command | What it does |
|---|---|
| `python frcparts.py search spacer 1/2 hex` | Find parts. Every word must match |
| `python frcparts.py search --brand rev --category gears --has-cad` | Filter by manufacturer and category |
| `python frcparts.py show WCP-0940` | Links and notes for one part |
| `python frcparts.py get WCP-0940 am-0028 -o cad` | Download CAD |
| `python frcparts.py add WCP-0940 @electronics --into robot/project` | Put parts into a 3D Builds design: as STEP, colored, with named mounting points |
| `python frcparts.py list --groups` | Everything it covers |
| `python frcparts.py check --brand andymark` | Test the links |

Put `#` in quotes, as in `search "#25" sprocket`, or your shell drops it.

## Files

| File | What it is |
|---|---|
| [`../skills/frc-parts/catalog.json`](../skills/frc-parts/catalog.json) | The catalog, for programs and AI agents |
| `catalog.csv` | The same as a spreadsheet, one row for each part number |
| [`../skills/frc-parts/fits.json`](../skills/frc-parts/fits.json) | Measured from each file: size, axis, holes, mounting points and missing colors |

## Where the links go

| Manufacturer | Part numbers | With a file |
|---|---|---|
| West Coast Products | 608 | 590 |
| REV Robotics | 319 | 292 |
| AndyMark | 283 | 257 |
| The Thrifty Bot | 147 | 129 |
| Swyft Robotics | 109 | 1 |
| McMaster-Carr | 48 | 0 |
| Cross The Road Electronics | 20 | 19 |
| Swerve Drive Specialties | 5 | 5 |
| Limelight | 2 | 2 |
| Others | 44 | 0 |

- Swyft, Last Anvil, Redux and McMaster-Carr have no direct link here. Download from their sites, and `add` takes the file from there.
- On December 30, 2026, we downloaded 1,222 of the 1,224 files, measured them all and opened them all in 3D Builds. Two show an error there: WCP-0158, and one body of the REV MAXSwerve. Not tested: 2 files, from Swyft and SDS.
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
- `cad_kind` is `step` or `file` for one file, or `zip`.
- Run `python frcparts.py get <id>` before you send it.
