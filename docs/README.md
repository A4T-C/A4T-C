# A4T-C manual: 3D assembly guide and configurator

**[Open the configurator](https://a4t-c.github.io/A4T-C/)**

An interactive 3D assembly guide and configurator, by z3c0, in English and Romanian. It is one file ([`index.html`](index.html)) and also works offline.

**To use it offline:** open [`index.html`](index.html) on GitHub, click **Download raw file**, then double-click the downloaded file.

What it does:

- choose the printer, hotends, main body, number of tools (1–8), dock and controller, and see the result in 3D;
- step-by-step animated assembly guide;
- BOM and print list for your configuration, with links to the STL and 3MF files;
- power supply calculator, following the formula in the main [README](../README.md#before-you-build).

The step order comes from the 3D model and the A4T / Xol documentation. Where the sources give no detail, the guide says "check the model".

The 3D model, BOM and power values are stored inside the HTML file. They match the repository as of 20 December 2026 (BETA v5). Later CAD or BOM changes need a new version of the file.

## Credits and licenses

A4T-C by Slimohan and cdanisor. A4T by DW-Tas / Armchair Heavy Industries. Sovol SV08-XOL carriage by GcodeGearHead ([Printables 1382811](https://www.printables.com/model/1382811), CC BY-NC-SA). three.js is MIT licensed.
