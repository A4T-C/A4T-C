# Changelog

All notable changes to the A4T-C hardware are listed here, newest first.

## Unreleased

### Added

- **Main module and carriage adapter for a Voron Tap** (HGX Lite), in [`STL/Main Body/Tap/`](<STL/Main Body/Tap>). The top pair of screws goes in from the front, through the adapter and into the Tap. The screws are in the [BOM](BOM.md#alternative-voron-tap).
- **Hotend mounts with a hole for a wire support**, for all three hotends: `Hotend_Mount_Nylon.stl` (Rapido, TZ v6 / Dragon HF) and `Hotend_Mount_X1C_Tight_Nylon.stl`. A piece of 2.85 mm nylon filament pushed into the top holds the tool's wires up. The normal mounts are unchanged.

## BETA v5

> [!IMPORTANT]
> The coupling changed on both sides. Reprint the main module **and** all hotend mounts together. Do not mix them with BETA v4 or older parts.

### Added

- **Multicolor covers for the TZ v6 / Dragon HF and X1C hotends.** Covers for tools T0–T7, in the same style as the Rapido ones, are in [`STL/Hotends/TZv6 and Dragon HF/Multicolor Covers/`](<STL/Hotends/TZv6 and Dragon HF/Multicolor Covers>) and [`STL/Hotends/X1C/Multicolor Covers/`](<STL/Hotends/X1C/Multicolor Covers>), as 3MF files. The cover uses filament 1 and the inlays use filament 2.
- **Multicolor Rapido covers T5–T7**, next to the existing T0–T4 in [`STL/Hotends/Rapido/Multicolor Covers/`](<STL/Hotends/Rapido/Multicolor Covers>).
- **Dock for a single extrusion.** A dock that mounts on one extrusion instead of two, in [`STL/Dock/Single Extrusion/`](<STL/Dock/Single Extrusion>): docking mount top, docking mount adjuster, docking mount spacer, nozzle blocker mount, arm and cable arm. The cable arm is the same part as in the two-extrusion dock. Its parts are in the [BOM](BOM.md#alternative-single-extrusion-dock). Discord user **barracuda_aaa** reworked the docking mount to make it easier to print, and split out the spacer. Thank you!

### Changed

- **Coupling magnets are now D8x3** instead of D6x3: 4 in the main module and 4 in each hotend mount. The dock magnets are unchanged. See [BOM.md](BOM.md).
- **Angled coupling.** The two lower coupling seats are now tilted by 15°.
- **More forgiving assembly.** Small adjustments across the main body and hotend mounts increase the assembly tolerances.
- **BOM:** the magnets and the coupling balls need a drop of CA glue (super glue).
- **STLs are oriented for printing.** Each STL now lies on its largest flat face, centred on the origin and resting on the bed, so it can be sliced as is.
- **CAD is one full assembly again**, with all hotend variants: [`CAD/A4T-C_Assembly_v5.step.zip`](CAD/A4T-C_Assembly_v5.step.zip). It is zipped because the STEP file is larger than GitHub's 100 MB limit. It also contains the single-extrusion dock and the multicolor covers.

### Removed

- The separate STEP files for the main body and the hotends. The full assembly replaces them.
- `STL/Hotends/X1C/Hotend_Mount_X1C_Loose.stl`. Use `Hotend_Mount_X1C_Tight.stl`.

### Tested

- Rapido 2 HF hotend with N44SH coupling magnets.

## BETA v4

### Added

- **Printable parts.** STL files are now published in the repository, in [`STL/`](STL).
- **Dragon HF hotend support.** The TZ v6 hotend mount and cover now also fit the Dragon HF.
- **LGX / HGX v1: main gear on a 3 mm pin.** Besides the 4 mm pin version, there is now a main module and left cover for a main gear on a 3 mm pin, in [`STL/Main Body/LGX-HGX v1/Main gear 3mm pin/`](<STL/Main Body/LGX-HGX v1/Main gear 3mm pin>).
- **HGX Lite extruder kit support.** Bearing versions of the main module and left cover are in [`STL/Main Body/HGX Lite/`](<STL/Main Body/HGX Lite>).
- **Multicolor Rapido covers.** Covers for tools T0–T4 are in [`STL/Hotends/Rapido/Multicolor Covers/`](<STL/Hotends/Rapido/Multicolor Covers>), as 3MF files.
- **BOM in the repository.** [BOM.md](BOM.md) is based on the initial community BOM created by Discord user **kral_pivex**. Thank you! Changes from that sheet:
  - The main toolhead list now states that it includes one complete hotend tool.
  - Added Dragon HF as a hotend option. It uses the same mount and screws as the TZ V6.
  - Added 2× M3x8 BHCS and 2× M3 T-nut to each hotend tool, including the one in the main toolhead.
  - Dock magnets: 2× D6x6 **or** 4× D6x3.
  - The dock screws changed from 2× M3x20 BHCS to 2× **M3x16 BHCS**. They must be **steel**, so the dock magnets attract them.
  - The heat inserts are now specified as **M3x4x5**.
  - The main gear shaft depends on the main body: D4x18 for the LGX / HGX v1 4 mm pin version, D3x18 for the LGX / HGX v1 3 mm pin and HGX Lite versions.

### Changed

- **Tolerances revised** across the printed parts.
- **CAD split into separate STEP files.** Instead of one full assembly, the CAD is now:
  - `CAD/A4T-C Main Body.step`: the main body
  - `CAD/Rapido_Hotend.step`: Rapido hotend variant
  - `CAD/TZ v6 Dragon HF Hotend.step`: TZ v6 / Dragon HF hotend variant
  - `CAD/X1C Hotend.step`: X1C hotend variant

### Removed

- `CAD/A4T-C_BETA_Release_v3.step`. It is replaced by the STEP files above.

### Choosing the main body parts

Print every part in [`STL/Main Body/Common/`](<STL/Main Body/Common>). Then print **one** of these pairs:

| Extruder | Main module | Left cover |
| --- | --- | --- |
| LGX / HGX v1, main gear on a 4 mm pin | `LGX-HGX v1/Main gear 4mm pin/Main module.stl` | `LGX-HGX v1/Main gear 4mm pin/Left Cover.stl` |
| LGX / HGX v1, main gear on a 3 mm pin | `LGX-HGX v1/Main gear 3mm pin/Main module.stl` | `LGX-HGX v1/Main gear 3mm pin/Left Cover.stl` |
| HGX Lite kit | `HGX Lite/Main module Bearing.stl` | `HGX Lite/Left Cover Bearing.stl` |

Each pair replaces only these two parts. All other parts are shared.

## BETA v3

- Gear and coupling realignment.
- Full assembly published as `CAD/A4T-C_BETA_Release_v3.step`.
