<h1 align="center">Fervo Box</h1>

<p align="center"><b>fer·vo</b> · pt-BR · <i>n.</i> heat, a boil; also, a party that's really going.</p>

<p align="center"><b>A temperature controller for bending guitar sides (or anything else).</b></p>

<p align="center">
  <img src="docs/images/fervo-box.png" alt="Fervo Box, isometric view with every part labelled" width="100%">
</p>

<p align="center">
  <b>Build guide (PDF):</b> <a href="docs/fervo_box_build_guide_en.pdf"><b>English</b></a> · <a href="docs/fervo_box_build_guide_pt_BR.pdf"><b>Português (Brasil)</b></a> ·
  <a href="https://github.com/carve-tools/fervo-box/releases/latest"><b>Download the kit</b></a> ·
  <a href="#make-one"><b>Files</b></a> ·
  <a href="https://github.com/carve-tools/fervo-box/issues/new"><b>Open an issue</b></a>
</p>

Plug in a 1200 W silicone blanket, set a temperature, and a PID holds it there through a solid-state relay. Folded aluminium and the hardwood of your choice outside; parts you can buy off the shelf inside. Every drawing and CNC file is free to download.

> [!WARNING]
> Fervo Box switches **120 V mains** and a **10 A** heater. A wiring mistake can kill you, start a fire, or leave the heater stuck on. Build it only if you have wired mains equipment before.
>
> It is a personal open-source project, shared as is, without warranty of any kind. It is not a certified product and has not been tested to UL, CSA or any other standard. You build and use it at your own risk. Follow your local electrical code, and if you are not qualified to wire mains equipment, have a licensed electrician build or inspect it before first use.

## One box, one blanket, one loop.

<img src="docs/images/fervo-box-in-use.webp" alt="Fervo Box on the bench, cabled to the silicone blanket on the bending machine: power on, the PID climbs to its 180 °C setpoint" width="340" align="right">

Fervo Box is the brain of a side bender. The silicone blanket drapes over your bending form with the side underneath. Its built-in thermocouple reports back up the same leads, and the controller switches the heat on and off many times a second to hold the setpoint.

Inside, a **Novus N1030** PID reads the type K thermocouple of a **Keenovo** blanket (36 × 6 in, 120 V, 1200 W) and pulses a **solid-state relay** that switches it. A 2-pole breaker is the main switch; a lit rocker arms the heater circuit.

- **Supply** · 120 V
- **Heater output** · 1200 W, IEC C19 locking outlet
- **Sensor** · type K thermocouple
- **Control** · PID + SSR
- **Size** · 318 × 120 × 149 mm (W × D × H)

<br clear="right">

## Make one

The build guide (A4, 20 pages), in **[English](docs/fervo_box_build_guide_en.pdf)** or **[Português (Brasil)](docs/fervo_box_build_guide_pt_BR.pdf)**, walks through every step. These are the files each step needs; every [release](https://github.com/carve-tools/fervo-box/releases) carries them too, plus `fervo-box.zip` with all of them.

| Step | Files | Guide |
|---|---|---|
| **1 · Order the sheet metal.** Two pieces in 5052-H32 aluminium, 1.6 mm, laser cut and press-brake formed. | [`enclosure_front_piece.step`](hardware/enclosure/enclosure_front_piece.step)<br>[`enclosure_back_bottom_piece.step`](hardware/enclosure/enclosure_back_bottom_piece.step)<br>[`enclosure_drawings.pdf`](hardware/enclosure/enclosure_drawings.pdf) | ch.&nbsp;06 |
| **2 · Cut the cheeks.** Two 18 mm hardwood sides on a CNC router, one ¼″ upcut bit. | [`cheeks_nest_380x205.dxf`](hardware/cheeks/cheeks_nest_380x205.dxf)<br>[`cheeks_A4_1to1.svg`](hardware/cheeks/cheeks_A4_1to1.svg) | ch.&nbsp;07 |
| **3 · Buy the parts.** Ten electrical parts, all off the shelf. | Bill of materials in the guide | ch.&nbsp;02‑03 |
| **4 · Cut the panels and wire it.** Line and neutral on Wago buses, 14 AWG at mains voltage. | [`wiring.svg`](hardware/electrical/wiring.svg) | ch.&nbsp;08‑10 |
| **5 · Close it, set up the PID, power up.** Test with a small load before the blanket goes in. | Settings in the guide | ch.&nbsp;11‑13 |

No CNC or press brake? Both machine jobs can be sent out: any CNC shop or makerspace cuts the cheeks from the DXF, and a sheet-metal shop cuts and bends the sheets from the STEP files.

<details>
<summary><b>Main parts</b></summary>
<br>

| Tag | Part |
|---|---|
| J1 | Schurter 4798, IEC C20 inlet |
| CB1 | E-T-A 3120-N321-P7T1-W01D-15A, 2-pole breaker |
| D1 | TE 2-2489541-5, 110 V ac pilot lamp |
| U1 | Novus N1030-PR, PID controller |
| SW1 | Bulgin C5503AABR2, lit rocker |
| K1 | Panasonic AQA411VL, solid-state relay |
| J2 | IEC Lock PA195015BK, locking C19 outlet |
| J3 | Omega SPJ-K-F, type K panel jack |
| — | Wago 221-415 lever connectors × 5 |

The full bill of materials, with the enclosure, hardware and supplies, is in chapter 03 of the guide.

</details>

<details>
<summary><b>The enclosure</b></summary>
<br>

- **Sheets:** 5052-H32 aluminium, 1.6 mm, R1.6 inside bend, 306 mm wide. Front sheet B has two bends (50.3° and 39.7°); back + bottom sheet C has one at 90°.
- **Cheeks:** 18 mm hardwood of your choice. A rabbet 2 mm wide and 12 mm deep holds the sheets; the left cheek carries the C20 inlet.
- **Assembly:** no glue. The sheets sit in the rabbets and take 20 wood screws.

</details>

## Repository

```
docs/
  fervo_box_build_guide_en.pdf      the build guide, English
  fervo_box_build_guide_pt_BR.pdf   the build guide, Portuguese (Brazil)
hardware/
  enclosure/                        sheet metal: STEP files and drawings
  cheeks/                           hardwood sides: DXF and 1:1 SVG for CAM
  electrical/                       wiring schematic
```

## Contributing

Built one and hit a snag, or found a mistake in the guide? [Open an issue](https://github.com/carve-tools/fervo-box/issues/new). Improvements to the files and the guide are welcome as pull requests. Star the repository to follow new releases.

## License

Hardware files and the build guide are licensed under [Creative Commons Attribution-ShareAlike 4.0 International](LICENSE) (CC BY-SA 4.0). You may make, change and sell Fervo Box, as long as you credit the project and share your changes under the same licence.

The open source hardware logo in the guide is by OSHWA, CC BY-SA 4.0.

<sub>© 2026 Beraldo Leal · <a href="https://github.com/beraldoleal">@beraldoleal</a></sub>
