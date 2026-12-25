# Sovol SV08 Max Liftbar for A4T-C

A liftbar for the A4T-C hotend changer on the **Sovol SV08 Max**. A separate 2020 frame stands in front of the printer. A bar carrying up to **7 docks** (T0–T6) runs up and down on two MGN12 rails, driven by two NEMA17 motors and GT2 belts. When the bar is up, the bed is free for printing. When it is down, the toolhead can park and pick up hotends.

Liftbar design by z3c0. A4T-C by Slimohan & cdanisor.

**Status:** designed and checked in CAD. Not yet printed and tested on a real SV08 Max.

## Files
- `STL/Liftbar/`: the printed liftbar parts, already laid flat for printing.
- `BOM.md`: everything you need to buy.

## Main sizes
- Room for 7 docks at a 72.5 mm pitch on a 565.5 mm 2020 bar. Docks are not included: use an A4T-C liftbar dock (single extrusion).
- Front frame: verticals 797.3 mm, horizontals 625 mm.
- MGN12 rails: 620.4 mm (cut from 650 mm).
- Liftbar travel: ~555 mm.
- The bottom mount sits 12 mm higher than on the SV08, so the docks keep the same distance to the bed (~18 mm).

## Printing
No supports are needed. Rounded outer edges; edges on the bed stay sharp for adhesion.

| Part | Face on the bed | Notes |
|---|---|---|
| Top Corner Mount | outer side face | |
| Top Motor Mount | back face (printer side) | |
| Spacer 3mm | flat face (key up) | |
| Liftbar Carriage Mount | top face | short bridges |
| Belt Tensioner Slider | flat side face | |
| Belt Clamp Top | large side face | |
| Bottom Mount (Idler + Endstop) | front face | has bridges (~40 mm and ~20 mm): enable bridges in the slicer |

## Use
- Before the liftbar moves, retract the toolhead out of the docks by at least 65 mm.
- Cables and PTFE tubes are not checked in CAD: route them so they clear the bar over the full travel.
