# 7HA.02 combustion model

Independent teaching model of the 7HA.02 combustion system: the DLN 2.6+ head end and its four gas circuits, axial fuel staging, ignition and monitoring, and a failure-mode library that shows what each problem does to dynamics, exhaust spread and emissions.

**[Open the model](https://pfn2111.github.io/7ha02-combustion-model/)**

The model is `index.html`. It is one file. Double-click it, or open the link above. It does not need a server or an internet connection: three.js and the fonts are embedded, and only the links in the Sources list point outside. It also runs inside a Confluence Data Center or Server **HTML** macro, if your administrator has that macro enabled.

## What is in it

- A 3D teardown of the combustion section. Click a part for its facts and the failure modes that involve it.
- A failure-mode library: mechanism, drivers, signals, where it is found, typical actions, and published field experience.
- A combustion lab: the fuel mode table, nozzle fuel splits, and a Modified Wobbe Index calculator.
- Cycle analysis, rating basis numbers, and a guided walkthrough.

## Sources

Ratings and hardware facts carry a badge:

- **V**: checked against the GE Vernova 7HA product page on 29 Sep 2026
- **P**: published by a named source, not re-checked against the OEM
- **S**: schematic, or an assumption made for this model

The published sources are the GE Vernova 7HA product page, GE's DLN 2.6+ paper (ASME GT2011-45373), GE patents US7210297 and US20140277789, Combined Cycle Journal's 7HA Users Group reports (2018 and 2019), Allied Power Group, GE GEI 41040, GPA 2145, Gas Turbine World, and POWER. The full list with links is in the Sources panel.

## Changing the words

Open `index.html` in a text editor and search for `TEXT CONFIGURATION`. Every word on the page is in that block, with the editing rules at the top. Nothing below it needs to change.

## License

7HA, DLN, and the other product names are trademarks of their owners. Geometry, fuel splits, dynamics amplitudes and spread signatures are schematic teaching patterns, not unit data. This page is not an OEM drawing, a procedure, a tuning guide, or a control specification.

The 3D view uses [Three.js](https://github.com/mrdoob/three.js) r170, included in the file under the MIT license.

This project is released under the MIT License. See [LICENSE](LICENSE). Notices for the bundled Three.js build and the embedded fonts are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
