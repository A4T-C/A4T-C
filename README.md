# A4T-C

An open-source 8-toolhead toolchanger for 3D printers, built around the [A4T toolhead](https://github.com/Armchair-Heavy-Industries/A4T).

This is currently in active development, so all files are likely to change. The current version is tested and working but is still considered BETA. 

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

## Before you build

> [!IMPORTANT]
> A toolchanger needs more control electronics and much more power than a single-toolhead printer. Read both sections below before you buy parts.

### 1. You need additional MCU outputs

Every tool needs its **own dedicated** pins on a controller:

- a heater output
- a thermistor input
- fan outputs (hotend fan)

These **cannot be shared** between tools. Most printer main boards have only a few heater outputs, and that number caps how many tools you can run. To run A4T-C, or any other toolchanger, plan on a **separate MCU** to control the tools, such as a spare main board with extra heater outputs.

### 2. You need a much larger power supply

A toolchanger's power demand is substantial. A typical 200 W power supply **will be overloaded quickly**, which can cause it to shut down, fail, or worse. You need one of these:

- **Replace** your power supply with one rated for the number of tools you plan to run, or
- **Add a second** power supply dedicated to the tools.

### Reference power calculation

> [!WARNING]
> **This calculation is for reference only.** You are responsible for calculating your own printer's power requirements using the actual ratings of your parts, and you build and operate your printer **at your own risk**.

A heater's rated wattage is its **maximum**. It draws that much only while it heats up, or while it melts plastic at high flow. A parked tool that is already at temperature only replaces the heat it loses to the air, which is a small part of its rating. So in a multi-tool printer, the tools do not all draw full power at the same time, as long as they don't all heat up at the same time.

While printing, the peak load is:

- the **active tool**: full heater power plus its fans;
- the **next tool**, heating up for the coming tool change: full heater power plus its hotend fan;
- every other **parked tool**: only its holding power plus its hotend fan.

```
Printing load = active tool (heater W + fan W)
              + next tool (heater W + hotend fan W)
              + (number of tools − 2) × (holding W + hotend fan W)
              + base printer load
Minimum PSU   = printing load × 1.25        (25% safety margin)
```

- **Heater W:** the wattage printed on your heater cartridge. 24 V hotend heaters are commonly 40–60 W, and high-flow heaters can be higher.
- **Holding W:** what a hot, parked tool draws to stay at temperature. It is typically 10–15 W at printing temperature, and less at a lower standby temperature. To measure your own, read the heater's `power` in Klipper (0–1) while the tool is parked and hot, and multiply it by the heater W.
- **Fan W:** volts × amps from the fan's label. The hotend fan runs whenever the tool is hot, typically 1–2 W. The part-cooling fan runs only on the active tool, and high-output blowers can draw 10 W or more.
- **Base printer load:** stepper motors, main board(s), host computer, and lights. Use your own figure. 75 W is used below as a placeholder.
- **Heated bed:** if your bed is a DC bed on the same supply, add its full rated wattage. An AC (mains) bed does not draw from the DC supply.

> [!IMPORTANT]
> This calculation assumes the tools **heat up one or two at a time**, for example at the start of a print. If all tools heat up together, they all draw their full rating at once, which can be more than double the printing load. A supply sized only for printing then overloads, shuts down or resets the boards. Either stagger the preheat in your start macro, or size the supply for all heaters at full power.

**Example: 8 tools, 24 V, 60 W heaters, 2 W hotend fan, 10 W part-cooling fan, AC bed**

| | Calculation | Result |
| --- | --- | --- |
| Active tool | 60 W + 2 W + 10 W | 72 W |
| Next tool heating up | 60 W + 2 W | 62 W |
| 6 parked tools at temperature | 6 × (15 W + 2 W) | 102 W |
| Base printer load | placeholder | 75 W |
| Printing load | 72 W + 62 W + 102 W + 75 W | 311 W |
| Minimum PSU rating | 311 W × 1.25 | **~400 W** |
| Current at 24 V | 311 W ÷ 24 V | ~13 A |

For comparison, all 8 tools heating up together would draw 8 × 62 W + 75 W = 571 W, about 24 A at 24 V. That needs a ~750 W supply.

The current is why supply size alone isn't enough. Your wiring, connectors, and fuses must also be rated for the current they will carry.

## Scope

This repository covers the **hardware** side of A4T-C: CAD, printable parts, PCBs, and the bill of materials.

Klipper macros, printer configs, and the Mosaic tools will live in a separate repository, which will be linked here once it has a name.

## Files

Current version: **BETA v5**. See [CHANGELOG.md](CHANGELOG.md) for what changed.

### CAD (STEP AP214)

| Path | Contents |
| --- | --- |
| [`CAD/A4T-C_Assembly_v5.step.zip`](CAD/A4T-C_Assembly_v5.step.zip) | Full assembly: main body plus the Rapido, TZ v6 / Dragon HF and X1C hotend variants. Zipped because the STEP file is larger than GitHub's 100 MB limit |

### Printable parts

| Path | Contents |
| --- | --- |
| [`STL/Main Body/Common/`](<STL/Main Body/Common>) | Parts every build needs: right cover, lever, gear mount, EBB36 mount, XOL carriage adapter |
| [`STL/Main Body/LGX-HGX v1/Main gear 4mm pin/`](<STL/Main Body/LGX-HGX v1/Main gear 4mm pin>) | Main module and left cover for LGX / HGX v1, main gear on a 4 mm pin |
| [`STL/Main Body/LGX-HGX v1/Main gear 3mm pin/`](<STL/Main Body/LGX-HGX v1/Main gear 3mm pin>) | Main module and left cover for LGX / HGX v1, main gear on a 3 mm pin |
| [`STL/Main Body/HGX Lite/`](<STL/Main Body/HGX Lite>) | Main module and left cover with bearing, for the HGX Lite kit |
| [`STL/Main Body/Tap/`](<STL/Main Body/Tap>) | Main module (HGX Lite) and carriage adapter for a Voron Tap. See [BOM.md](BOM.md#alternative-voron-tap) |
| [`STL/Dock/`](STL/Dock) | Dock for two extrusions: arm, cable arm, docking mount, nozzle blocker mount |
| [`STL/Dock/Single Extrusion/`](<STL/Dock/Single Extrusion>) | Dock for a single extrusion: arm, cable arm, docking mount top, docking mount adjuster, docking mount spacer, nozzle blocker mount |
| [`STL/Hotends/Rapido/`](STL/Hotends/Rapido) | Rapido hotend mount and cover |
| [`STL/Hotends/Rapido/Multicolor Covers/`](<STL/Hotends/Rapido/Multicolor Covers>) | Multicolor Rapido covers T0–T7 (3MF) |
| [`STL/Hotends/TZv6 and Dragon HF/`](<STL/Hotends/TZv6 and Dragon HF>) | TZ v6 / Dragon HF hotend mount and cover |
| [`STL/Hotends/TZv6 and Dragon HF/Multicolor Covers/`](<STL/Hotends/TZv6 and Dragon HF/Multicolor Covers>) | Multicolor TZ v6 / Dragon HF covers T0–T7 (3MF) |
| [`STL/Hotends/X1C/`](STL/Hotends/X1C) | X1C hotend mount and cover |
| [`STL/Hotends/X1C/Multicolor Covers/`](<STL/Hotends/X1C/Multicolor Covers>) | Multicolor X1C covers T0–T7 (3MF) |

**Main body:** print everything in `Common/`, plus **one** main module / left cover pair: `LGX-HGX v1/Main gear 4mm pin/`, `LGX-HGX v1/Main gear 3mm pin/` (pick the one that matches your main gear's pin), or `HGX Lite/`. The HGX Lite parts replace only the main module and the left cover.

**Voron Tap (HGX Lite only):** print the main module and the carriage adapter from `Tap/` instead of `HGX Lite/Main module Bearing.stl` and `Common/XOL Carriage Adapter v1.stl`.

**Wire support (optional):** the hotend mounts ending in `_Nylon` are the normal mounts with one extra 3 mm hole in the top, for a piece of 2.85 mm nylon filament that holds the tool's wires up.

## Bill of materials

The BOM for BETA v5 is in **[BOM.md](BOM.md)**. It has two lists:

- **Main toolhead:** the main body **plus one complete hotend tool**.
- **Additional toolhead:** one more hotend tool. Repeat it for each extra tool.

Thanks to Discord user **kral_pivex**, who created the initial BOM as a [community Google Sheet](https://docs.google.com/spreadsheets/d/1BpOGoed5-w5looXP_i0q-_DWB_vuSzNozRO246CXfhI/edit?gid=0#gid=0). BOM.md is based on that sheet.

## Project creators

- **[@Slimohan](https://github.com/Slimohan)**
- **[@cdanisor](https://github.com/cdanisor)**

The full list of credits is in [AUTHORS.md](AUTHORS.md).

## Based on A4T

A4T-C is a derivative of **A4T**, a toolhead designed by [DW-Tas](https://github.com/DW-Tas) and published by [Armchair Heavy Industries](https://github.com/Armchair-Heavy-Industries/A4T).
The original A4T project also credits:

- The Crew and Contributors at Voron Design
- [yellowfish543](https://github.com/yellowfish543/StdToolheadOpenfoam/) for CFD insights
- weaslus, for the name "backflow inhibitors"
- [Corunir](https://github.com/Corunir) for the configurator wizard

If A4T is useful to you, consider supporting DW-Tas through [Ko-fi](https://ko-fi.com/O5O5OCC0K).

A4T-C is an independent derivative. The original A4T creators do not endorse it.

## License

This work is licensed under the same license as A4T:
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].
The full text is in [LICENSE](LICENSE).

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

The A4T project clarifies its non-commercial term as follows. The term covers cases where the design itself is the product: selling it as a product requires a commercial license from the original creators. Using it in a printer that provides commercial services, such as a print farm, is allowed.

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg
