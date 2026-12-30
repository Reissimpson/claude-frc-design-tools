---
name: "robot-wiring"
description: "How to lay power and CAN wires in a robot CAD model. Load before drawing, moving or checking any wire, plug, zip tie or belly pan cable opening."
---

# Robot wiring

Wires are laid the way a careful person wires a real robot: real plugs first, then a few shared straight lanes, then ties. A wire never gets its own free route through the air.

Load `frc-robot-rulebook` and `cad-design-style` too, and read the CAD design log (`design-log/design-log.md`). Wires belong in every robot, but off at first: a setting `show_wires` that stays 0 in the saved 3D model, and a Wires button in the viewer.

## Where things are

- **Scripts:** this file names a few scripts (`ring.py`, `cross.py`, `clash.py`, `tiecheck.py`). They aren't in this repository, so do those checks by hand or with your CAD tool's own checks, and say how each was done.
- **Plugs and boards:** light models of WCP's Powerpole boards for the Kraken X60 and X44, with a point at each port. WCP's own files are in the parts library's catalog: WCP-1380, WCP-1903 and WCP-1904. Take each port's place from them.

## Order of work

1. **Connection list.** One row for each cable: from, to, wire gauge, breaker, plug at each end. Add up the breaker slots and CAN order here.
2. **Real plugs and boards first.** Put the Powerpole and CAN boards on the motors, and the battery plug, breaker, hub and controller in place. Every wire ends in a plug that is pushed into something. A plug that hangs beside a motor is a fault.
3. **Ports from the boards.** Take each port's place and direction from the board's own frame, never by eye.
4. **Lanes.** First list what is there to tie to: rows of holes in the tubes, standoffs, plate ribs, edges and windows (see Holding). Then draw a few straight lanes along X, Y or Z past those spots, flat on the pan, the rails or a plate. On a pre-drilled tube, run the lane between two rows of holes. After one cable crosses over another, bring it back down onto the surface. A wire that floats can't be tied without a filler block. Power and CAN share lanes. Keep lanes out of the way of mechanisms, cameras, the battery's path and screw heads.
5. **Cables into lanes.** Each cable goes port, lane, lane, port. Each gets one slot per lane, in an order that avoids crossings. Where two have to cross, one goes over the other on a second layer.
6. **Openings, guards, ties and tie slots last,** from where the wires ended up. Then the pan's lightening pockets round them.
7. **Build and check** (below), then look at pictures from above, from below and at each corner.

## Rules

**Sizes**

| Wire | Use | Usual bend radius | Least bend radius |
|---|---|---|---|
| 6 AWG | Battery, main breaker, hub | 28 mm | 24 mm |
| 12 AWG | 40 A breaker | 12 mm | 7.8 mm |
| 14 AWG | 30 A breaker | 10 mm | 6.6 mm |
| 18 AWG | 20 A breaker | 8 mm | 4.2 mm |
| CAN pair | Signal | 7 mm | 3 mm |

Check breaker sizes against that season's manual. If a bend is too tight, move the lane or the port. Don't lower the limit.

**Holding**
- A tie at least every 100 mm, and never more than 150 mm of wire without a hold.
- A tie or clamp close to every plug and on both sides of every joint.
- **Tie straight to what is there. No added printed part just to hold a wire.** The rule came after two robots had dozens of printed clips, blocks and brackets. Take the first that fits:
  1. Through two holes that a tube already has, such as the 1/2 in grid of the pre-drilled 2x1.
  2. Round a standoff, a plate's rib, or a plate's edge and its nearest window.
  3. Through two slots cut in a pan or plate that is already there.
  4. Round another cable that is itself tied down close by.
  5. A printed holder, only where none of these is within reach. Write the reason beside it.
- If a tie doesn't fit, move the cable before adding a part.
- Soft linings where wires pass through cut metal are not holders. They stay.
- Look for spots of the first two kinds first. Skip a spot where the cable climbs or drops, because the tie won't hold there.
- Battery leads are the exception to the 150 mm limit, because they have to come off with the battery. Say how long the free piece is.

**Tie slots and routed plates**
- Tie holes are rounded, to be cut with a 1/8 in bit. No square tie holes.
- Each slot is 1/8 x 3/16 in with round ends, its long way along the wires, so one straight pass of the bit cuts it. Printed holders use the same slot.
- No slot in a routed plate is narrower than 1/8 in, and no inside corner has a radius under 1/16 in. That goes for wire openings, windows and pockets too.
- Leave at least 3 mm of metal between a slot and any other slot, hole or opening. If there is less, move the tie, not the opening. List the openings and holes in the tool's `cuts`, so that it does this by itself.
- Put each pair of slots in a solid pad, clear of the lightening pockets.

**Openings and edges**
- Every opening is big enough for the largest plug that passes through it.
- Every edge that a wire crosses gets a grommet or an edge guard, drawn in the model.

**Swerve corners (MK5n)**
- Motor power runs under the pan, comes up through a lined opening at 45 degrees, runs along the top, over the pan's edge in a guard, and down into the plug. CAN stays under the pan.
- Modules come in two hands, and the motors of the second hand are not a mirror image. Fit the manufacturer's motor file to each one.
- Kraken X60 board: in the model, WCP-1903 runs about 1 mm into the frame rail at two of the four drive motors, and WCP-1380 about 0.4 mm. Have the user check that corner on real parts before choosing.

**Plus and minus**
- Red goes to plus at both ends of every cable. Set each port's direction, and let `cross.py` stop on a swapped pair.
- REV hub, checked against REV's own CAD and product photos: seen from the front with the battery input at the bottom, the right column (0 to 9) is red above black, the left column (10 to 19) black above red, and 20 to 23 red then black. For any other device take the order from the manufacturer's photo.

**Moving joints**
- At a pivot, the cable runs along the pivot's own axis through a hollow tube, with a clamp on each side, so that it twists and doesn't stretch. Where the axis is taken, use a loop of extra flexible wire between two ties, one on each side of the joint, through slots in the plates that are there. Its length stays the same at every angle.
- Step the joint through its full travel, and check the wires at every step.
- A lift or slide gets a small cable chain. So far it has only been drawn as a stand-in, and nothing has been built, so say so.

**Drawing**
- Red and black for power, yellow and green for CAN. One part file per conductor, named after its cable.
- Wires go in their own assembly, so that they can be hidden in one click. A group that moves gets its own wire assembly.
- Plugs, ring terminals, ferrules, guards and ties are drawn at real size. Name any stand-in.

## Checks before showing it

Report each as pass, fail or not checked, with the figure.

1. Every row of the connection list is drawn, and both ends sit in a plug that is pushed in.
2. Plus and minus match at both ends.
3. No wire, plug or tie runs into another part, in every position of the robot. Run `clash.py FOLDER all` on the viewer's export, because the 3D tool's own list is cut short. No two cables run into each other.
4. No bend is under the least radius for its gauge.
5. No stretch over 150 mm without a hold. Run `tiecheck.py` on the viewer's export: every tie goes round a wire and round something solid. Only ties meant to go round cables alone may show up as loose.
6. Every tie slot is 1/8 in wide with round ends, no inside corner of a routed plate has a radius under 1/16 in, and at least 3 mm of metal is left round each slot.
7. Every joint moves through its full travel without pulling, pinching or hitting a wire.
8. The battery, any motor and any cover come out without cutting a tie that holds another mechanism's wires.
9. The largest plug fits through every opening, and every edge that a wire crosses is guarded.
10. Wire weight is in the robot's total.
11. Count the printed parts that only hold wires, and give the number to the user. The target is zero, and each one left has its reason.

Nothing from this method has been built on a real robot yet, so call the results model checks.

## When the user corrects something

Fix it everywhere it occurs, change the tool so that it can't happen again, make the check that should have caught it stricter, and add a row to the CAD design log. Then propose a change to this skill.
