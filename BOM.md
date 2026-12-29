# A4T-C Bill of Materials (BETA v5)

The initial BOM was created by Discord user **kral_pivex** as a [Google Sheet](https://docs.google.com/spreadsheets/d/1BpOGoed5-w5looXP_i0q-_DWB_vuSzNozRO246CXfhI/edit?gid=0#gid=0). Thank you!
This file is the BOM for BETA v5. It is based on that sheet, with the BETA v5 changes applied.

There are two lists:

- **[Main toolhead](#main-toolhead):** the main body (extruder, motor, gears) **plus one complete hotend tool**. Build this once.
- **[Additional toolhead](#additional-toolhead):** one more hotend tool. Build one for each extra tool.

Both lists use the dock for two extrusions. For the dock on a single extrusion, see [Alternative: single-extrusion dock](#alternative-single-extrusion-dock).

Supported hotends: **Phaetus Rapido**, **Phaetus TZ V6**, **Dragon HF** (same mount as the TZ V6) and **X1C**.

> [!IMPORTANT]
> The 2× **M3x16 BHCS** for the dock must be **steel**, because the dock magnets have to attract them. Stainless steel (A2/A4) is not magnetic enough. Do not use it.

## Main toolhead

Includes **one hotend**.

### Electrical components

| Qty | Part | Notes |
| ---: | --- | --- |
| 1 | EBB36 CAN v1.1 | 1× hotend output |
| 1 | NEMA 14 stepper | |
| 2 | 4010 fan | |
| 1 | 2510 fan | Hotend fan |
| 2 | D2F-L microswitch | |
| 1 | Cartographer Beacon H | |
| 1 | Hotend: Phaetus Rapido / TZ V6 / Dragon HF / X1C | |
| 1 | BTT Octopus v1.1 | 4× hotend outputs. See note 1 |
| 1 | Pulsar 3D Hydra | 8× hotend outputs. See note 1 |

### Magnets

| Qty | Part | Notes |
| ---: | --- | --- |
| 2 | D6x6 magnet **or** 4× D6x3 | Dock magnets |
| 8 | D8x3 magnet | Coupling. Tested with grade N44SH. Glue in with a drop of CA glue, see note 3 |

### Bearings

| Qty | Part | Notes |
| ---: | --- | --- |
| 1 | 623 bearing | |
| 2 | MR63 2Z bearing | |
| 3 | D4 ball bearing | Coupling. Glue in with a drop of CA glue, see note 3 |

### Gears, shafts, spring

| Qty | Part | Notes |
| ---: | --- | --- |
| 2 | Extruder gear 36T | |
| 1 | Gear 44T / 17T | |
| 2 | Shaft D3x16 | |
| 1 | Shaft D4x18 **or** D3x18 | Main gear shaft. D4x18 for the LGX / HGX v1 4 mm pin main body; D3x18 for the LGX / HGX v1 3 mm pin and HGX Lite main bodies |
| 1 | Spring | |
| 6 | Shaft D2x6 | |
| 1 | Shaft D3x21 | |

### Heat inserts

| Qty | Part | Notes |
| ---: | --- | --- |
| 12 | M3x4x5 heat insert | |

### Consumables

| Qty | Part | Notes |
| ---: | --- | --- |
| 1 | CA glue (super glue) | For the magnets and the coupling balls. See note 3 |

### Screws and nuts

| Qty | Part | Notes |
| ---: | --- | --- |
| 4 | M2.5x8 | Hotend screws for Rapido |
| 4 | M2.5x10 | Hotend screws for TZ V6 / Dragon HF |
| 2 | M3x16 SHCS | Hotend screws for X1C |
| 2 | M3 DIN562 nut | Hotend nuts for X1C |
| 1 | M3x10 SHCS | |
| 4 | M3x5 SHCS | |
| 4 | M3x8 SHCS | Main module to the carriage |
| 3 | M3x15 SHCS | |
| 3 | M3x25 SHCS | Extruder |
| 2 | M3x16 SHCS | Extruder |
| 1 | M3x16 SHCS + 2× M3 washer (ISO 7089) | Lever: axle of the 623 bearing, one washer on each side of the bearing |
| 2 | M5x10 SHCS | Dock: docking mount to the extrusion |
| 3 | M3x8 BHCS | |
| 2 | M3x16 BHCS, **steel** | Dock. Must be magnetic |
| 1 | M3x25 BHCS | |
| 1 | M3x16 BHCS | Hotend cover for Rapido / TZ V6 / Dragon HF |
| 1 | M3x12 BHCS | Hotend cover for X1C, instead of the M3x16 BHCS. Add 1× M3x4x5 heat insert in the X1C hotend mount |
| 4 | ST D2.5x8 | 2510 hotend fan to the hotend cover |
| 4 | M2x8 SHCS | Lever back to the lever body, threaded straight into the plastic |
| 4 | M2x8 | 2 per D2F-L microswitch, threaded straight into the plastic |
| 4 | M5x10 FHCS | Dock: docking mount (1), arm (2), cable arm (1) |
| 6 | M5 T-nut | Dock |
| 2 | M3 T-nut | |
| 2 | M3 hex nut | |
| 2 | M3x20 hex standoff, brass, female-female | Between the EBB36 mount and the motor: each one threads onto the end of a motor screw, and an M3x12 through the top hole of the EBB36 mount goes into it |
| 1 | M3x8 SHCS + 2× M3 washer (ISO 7089) | Lower ear of the EBB36 mount into the carriage insert; the washers fill the ~1.15 mm gap between them |

## Additional toolhead

One more hotend tool.

### Electrical components

| Qty | Part | Notes |
| ---: | --- | --- |
| 1 | 2510 fan | Hotend fan |
| 1 | D2F-L microswitch | |
| 1 | Hotend: Phaetus Rapido / TZ V6 / Dragon HF / X1C | |

### Magnets

| Qty | Part | Notes |
| ---: | --- | --- |
| 4 | D8x3 magnet | Coupling. Tested with grade N44SH. Glue in with a drop of CA glue, see note 3 |
| 2 | D6x6 magnet **or** 4× D6x3 | Dock magnets |

### Bearings

| Qty | Part | Notes |
| ---: | --- | --- |
| 3 | D4 ball bearing | Coupling. Glue in with a drop of CA glue, see note 3 |

### Consumables

| Qty | Part | Notes |
| ---: | --- | --- |
| 1 | CA glue (super glue) | For the magnets and the coupling balls. See note 3 |

### Screws and nuts

| Qty | Part | Notes |
| ---: | --- | --- |
| 4 | M2.5x8 | Hotend screws for Rapido |
| 4 | M2.5x10 | Hotend screws for TZ V6 / Dragon HF |
| 2 | M3x16 SHCS | Hotend screws for X1C |
| 2 | M3 DIN562 nut | Hotend nuts for X1C |
| 4 | M5x10 FHCS | Dock: docking mount (1), arm (2), cable arm (1) |
| 2 | M5x10 SHCS | Dock: docking mount to the extrusion |
| 3 | M3x8 BHCS | |
| 2 | M3x16 BHCS, **steel** | Dock. Must be magnetic |
| 1 | M3x16 BHCS | Hotend cover for Rapido / TZ V6 / Dragon HF |
| 1 | M3x12 BHCS | Hotend cover for X1C, instead of the M3x16 BHCS. Add 1× M3x4x5 heat insert in the X1C hotend mount |
| 4 | ST D2.5x8 | 2510 hotend fan to the hotend cover |
| 2 | M2x8 | D2F-L microswitch (dock endstop), threaded straight into the plastic |
| 6 | M5 T-nut | Dock |
| 2 | M3 T-nut | |

## Alternative: single-extrusion dock

The dock in [`STL/Dock/Single Extrusion/`](<STL/Dock/Single Extrusion>) mounts on one 2020 extrusion instead of two. If you use it, change these rows in each list above, once per tool:

| Instead of | Use | Notes |
| --- | --- | --- |
| 2× D6x6 magnet **or** 4× D6x3 (dock magnets) | 2× D6x3 magnet | Dock magnets, one on each side |
| Nozzle blocker | 1× silicone plug 1/4" | Example: [Silicone Plugs 1/4"](https://www.amazon.com/dp/B0D573DQP7). It sits in the nozzle blocker mount of the single-extrusion dock |
| D2F-L microswitch (dock endstop) | D2F-L microswitch **or** A4T-C dock PCB endstop switch | Either one fits the single-extrusion dock |
| M5x10 FHCS, M5x10 SHCS, M5 T-nuts and M3 T-nuts | The screws, nuts and heat inserts below | These are the fasteners of the two-extrusion dock |

### Single-extrusion dock fasteners

Per tool:

| Qty | Part | Where |
| ---: | --- | --- |
| 2 | M5x8 SHCS | Docking mount top to the front face of the extrusion. An M5x10 can bottom out in the extrusion slot |
| 1 | M5x10 SHCS | Docking mount top to the bottom face of the extrusion |
| 2 | M5x10 SHCS | Arm to the extrusion, one in the bottom face and one in the back face |
| 1 | M5x10 FHCS | Cable arm to the back face of the extrusion. Same as in the two-extrusion dock |
| 6 | M5 T-nut | For the six M5 screws above |
| 3 | M3x12 SHCS | Docking mount adjuster to the docking mount top, through the side slots. The slots set the dock position |
| 3 | M3 hex nut | In the adjuster's nut traps, for the three screws above |
| 2 | M3x12 SHCS | Docking mount spacer to the adjuster, from the top of the adjuster |
| 2 | M3 hex nut | In the spacer's nut traps, from below |
| 2 | M3x10 SHCS | Nozzle blocker mount to the adjuster, through the slots at the front of the adjuster |
| 2 | M3x4x5 heat insert | In the nozzle blocker mount, for the two screws above |
| 2 | M3x6 SHCS | Dock PCB endstop switch to the adjuster. Only with the PCB |
| 2 | M3x4x5 heat insert | In the adjuster, for the dock PCB. Only with the PCB |
| 2 | M2x10 | D2F-L microswitch to the adjuster, threaded straight into the plastic. Only with the D2F-L, and instead of the 2× M2x8 for the dock D2F-L in the lists above |

## Alternative: Voron Tap

The parts in [`STL/Main Body/Tap/`](<STL/Main Body/Tap>) mount the HGX Lite main body on a Voron Tap instead of a XOL carriage. If you use them, replace the row "4× M3x8 SHCS, main module to the carriage" and the two heat inserts in the top holes of the main module with:

| Qty | Part | Where |
| ---: | --- | --- |
| 2 | M3x16 SHCS | Top pair: from the front, through the main module and the Tap carriage adapter, into the Tap. Fit them before the lever, which covers them |
| 2 | M3x8 SHCS | Lower pair: main module to the Tap |
| 2 | M3x16 SHCS | Upper pair: main module to the Tap. Only if your Tap has threads in these two holes |

## Optional: wire support

For the hotend mounts ending in `_Nylon`, per tool:

| Qty | Part | Where |
| ---: | --- | --- |
| 1 | Nylon filament 2.85 mm, length to suit | Push fit in the 15 mm deep hole in the top of the hotend mount. Tie the hotend and fan wires to it |

## Notes

1. Which controller you need depends on how your printer is already equipped and on the parts you already have. Each hotend needs its **own** heater output: two or more hotends cannot share one output. See [Before you build](README.md#before-you-build).
2. Example controller setups:
   - BTT Octopus + 4× EBB36 = 8 hotends
   - Any main board + Pulsar 3D Hydra = 8 hotends
3. Secure every magnet and every D4 ball with **a drop of CA glue** (super glue). Check the polarity of the magnets before you glue them: the magnets in the hotend mount must attract the ones in the main module.
   

Some of the gears and shafts are included in the LGX gear set.

The hotend screw rows depend on the hotend you choose. Buy only the screws for your hotend.
