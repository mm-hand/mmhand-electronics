# MM-Hand Electronics v1.6

KiCad 10.0.8 designs for the MM-Hand dexterous hand. For one hand, fabricate **one of each rigid panel and five of each custom flex**. The five standalone rigid boards are for reference or individual replacements, not additional orders.

## Power board R2 · combined motor controller and distribution board

`palm_power` yields one unchanged palm board and one 96 × 80 mm power board. Use the [main panel BOM](production/palm_power/BOM-palm_power.csv), [placement file](production/palm_power/CPL-palm_power.csv) and [through-hole list](production/palm_power/manual_assembly.csv) together. The [module assembly](3d/power%20board/power_board_with_Pico.step) is a mechanical reference, not a separate PCB to order.

[Full schematic](production/power%20board/power_board.pdf) · [Annotated schematic](production/power%20board/power_board_sections.pdf) · [1:1 check print and planes](production/power%20board/fit_and_planes.pdf) · [Top view](production/power%20board/top.png) · [Panel view](production/palm_power/assembly.png)

[All seven schematics, indexed](production/MM-Hand_v1.6_R2_全套原理图.pdf) · [Fitted module](production/power%20board/power_board_with_Pico.png) · [Bus mapping](production/power%20board/service_pinout.csv) · [Electrical and bench checks](production/power%20board/electrical.md)

**Before fitting the module:** confirm that external 3.3 V on H2.5 is supported, check reverse current and verify source-side fault protection. H2.1, H2.2 and H2.4 are not driven. The Pico USB faces down and must stay unplugged. Only the upper USB-C is used for data; it cannot power the board. Never hot-plug the controller. H1.8 detects a seated Pico and is **not** a ground point on the base.

| Controller fitted at power-on | Servo routing |
|---|---|
| Local Pico | 3/3/3/9 sockets; only DATA4, 5 and 6 share UART4. J8 is disconnected. |
| No Pico, independent host | J8 pins 7 through 2 independently reach DATA1 through DATA6. Pins 1 and 8 are ground. Use six 5 V-tolerant, single-wire half-duplex interfaces with idle bias. Never apply 12 V. |
| No Pico, legacy P4 | J9 powers J11; J8 pin n to J12 pin 9−n. The legacy board groups 3/5 and 4/6, giving 3/3/6/6 sockets. Move the hand cable to the active J10. |

**First-article hold:** check the [domestic stock list](production/六套备料摘要.md), verify the XT60 spring fit and finished holes with CAM, retain the 14 × 6.25 mm relief at J9, and confirm U40–42 [pick-and-place orientation](production/palm_power/orientation.csv). The three XT connectors on the power board protrude 0.50 mm nominally. Check the [mechanical report](production/power%20board/Pico装配核对.md) against the enclosure and real cable ends.

## Assembly and fit

- **Power:** all 18 servo headers use [Molex 22035035 / C293315](https://jlcpcb.com/partdetail/MOLEX-22035035/C293315) in the V9 mating orientation. Viewed from the component side with XT60 at the top, the high wall faces right. From top to bottom: 1 GND, 2 +12 V, 3 DATA. Check the [channel map](production/power%20board/servo_pinout.csv) before powering up. Do not apply a second 180° rotation.
- **Palm:** look at the component side with USB-C up. Insert the P1 tactile harness, XT30 power/CAN plug and P1 encoder flex from the **left**. The three bodies are centered 14.50, 27.50 and 40.50 mm down from the top edge. P2–P5 enter from the right. Fit screws at J1, J2 and J4. See the [insertion diagram](production/palm%20board/palm_access.svg), [clearances](production/palm%20board/palm_clearances.csv) and [plug envelope assumptions](production/palm%20board/palm_mechanics.md). Check the finished XT30 plug, including ears and sleeving, against the 15.50 mm design width. The [6-pin, 0.5 mm cable](https://jlcpcb.com/partdetail/hanxia-HX_FFC_0_5_6P100mm/C7543490) is a dimensional reference, not a substitute for either custom flex.
- **Encoders:** the 14 holes use rear copper keepouts for Ø2.8 and Ø1.8 mm heads. All vias and 13 of 14 trace clearances meet the 3 mm center-to-edge target. At encoder3 LOC1, two short U4 escapes (CS and CLK) come closer; the nearest trace is 2.215 mm from the hole center and 1.315 mm from the head. [Per-hole measurements](production/screw_clearance_mm.csv)
- **Flexes:** [FPC1](production/fpc_encoder1_to_encoder2/FPC_制造说明.md) has a 51 mm span and front contacts at both ends. [FPC2](production/fpc_encoder2_to_encoder3/FPC_制造说明.md) has a 46.5 mm horizontal span, one continuous copper layer and no plated holes. Expose the front at encoder2 and the back at encoder3. Each flex needs **three laminated PI stiffeners**, not tape. The 0.10 mm rear center pieces measure 22 × 3.5 and 12 × 3.5 mm respectively. The finished contact thickness is 0.30 ± 0.03 mm.

## Design and manufacturing files

| Board | KiCad 10.0.8 | Fabrication | 3D |
|---|---|---|---|
| encoder1_2_3 · 5/5/6 | [Project](kicad/encoder_1_2_3/encoder1_2_3.kicad_pro) | [Gerber and drill](production/encoder1_2_3/GERBER-encoder1_2_3.zip) | [STEP](3d/encoder1_2_3/encoder1_2_3.step) |
| palm_power · 1/1 | [Project](kicad/palm_power/palm_power.kicad_pro) | [Gerber and drill](production/palm_power/GERBER-palm_power.zip) | [STEP](3d/palm_power/palm_power.step) |
| encoder1 | [Project](kicad/encoder1/encoder1.kicad_pro) | [Gerber and drill](production/encoder1/GERBER-encoder1.zip) | [STEP](3d/encoder1/encoder1.step) |
| encoder2 | [Project](kicad/encoder2/encoder2.kicad_pro) | [Gerber and drill](production/encoder2/GERBER-encoder2.zip) | [STEP](3d/encoder2/encoder2.step) |
| encoder3 | [Project](kicad/encoder3/encoder3.kicad_pro) | [Gerber and drill](production/encoder3/GERBER-encoder3.zip) | [STEP](3d/encoder3/encoder3.step) |
| fpc_encoder1_to_encoder2 | [Project](kicad/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.kicad_pro) | [Gerber and drill](production/fpc_encoder1_to_encoder2/GERBER-fpc_encoder1_to_encoder2.zip) | [STEP](3d/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.step) |
| fpc_encoder2_to_encoder3 | [Project](kicad/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.kicad_pro) | [Gerber and drill](production/fpc_encoder2_to_encoder3/GERBER-fpc_encoder2_to_encoder3.zip) | [STEP](3d/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.step) |
| palm board | [Project](kicad/palm_board/palm_board.kicad_pro) | [Gerber and drill](production/palm%20board/GERBER-palm_board.zip) | [STEP](3d/palm%20board/palm_board.step) |
| power board | [Project](kicad/power_board/power_board.kicad_pro) | [Gerber and drill](production/power%20board/GERBER-power_board.zip) | [STEP](3d/power%20board/power_board.step) |

- [Fabrication and assembly instructions (Chinese)](production/MM-Hand_V10_%E7%94%9F%E4%BA%A7%E5%B7%A5%E5%8D%95%E4%B8%8E%E5%B7%A5%E8%89%BA%E5%9B%BE.pdf)
- [Assembly reference designator drawings](production/MM-Hand_V10_%E5%85%83%E5%99%A8%E4%BB%B6%E4%BD%8D%E5%8F%B7%E5%9B%BE.pdf)
- [Reference designators, LCSC codes and manufacturer part numbers (CSV)](production/%E5%85%A8%E6%9D%BF%E4%BD%8D%E5%8F%B7%E6%A0%B8%E5%AF%B9.csv)
- [Assembly stock snapshot (CSV)](production/%E5%98%89%E7%AB%8B%E5%88%9B%E5%BA%93%E5%AD%98%E6%A0%B8%E5%AF%B9.csv)

The encoder array is 110 × 100 mm, 2 layers, 0.80 mm, with routed slots and through V-scores. The main array is 161.5 × 80 mm, 4 layers, 1.60 mm, **1 oz on every layer**, with routed slots and perforated tabs. Match each panel's own BOM/CPL and instance map. For the main array, solder the four overhanging connectors marked `post-depanel THT` [after separation](production/palm_power/manual_assembly.csv). The encoder array requires 21 customer-supplied AS5047P devices (15 top, 6 bottom).

All seven standalone projects passed ERC, DRC, connectivity and schematic parity checks. The two PCB-only panel projects passed DRC, connectivity and instance checks. Fabrication files were exported with Bouni JLCPCB Tools 2026.04.03. The [3D directory](3d/) contains board assemblies, flat flex models and shared parts; install the KiCad 10 standard model libraries for the remaining library references.

## Checking part assignments in JLCPCB Tools

Open the PCB and choose **Hide excluded BOM**. The encoder panel should show 101 fitted parts and the main panel 185, all with LCSC numbers. Mounting holes (including power J1–J4), tooling, fiducials and bare flex contacts do not require parts. A bare flex has no assembly rows.

The plugin's full list includes through-hole and customer-supplied parts. `C962063` identifies the AS5047P-ATSM; its supply remains `USER_STOCK`. Use the separate SMT, customer and manual-assembly lists in [production](production/) to avoid ordering customer stock twice.

## Before ordering or assembling

- Request CAM confirmation of [FPC2 reverse contacts](https://www.jlc.com/portal/server_guide_43385.html), [PI layers](https://jlcpcb.com/help/article/fpc-stiffener-emi-guide) and finished thickness including coverlay steps. The 14 December 2026 reference geometry retains a 0.175 mm axial offset at all four [mating ends](production/FPC_registration.csv), leaving about 1.125 mm nominal insertion. Test the bottom-contact C5361242 sockets, lock travel, engagement and continuity through full motion on a first article.
- Inspect mounting clearance, connector orientation and temperature rise under load. At 30 A split equally across 18 branches the estimated hot-copper drop is 45.2–45.6 mV (0.15–0.12 mm grids) at CN19, excluding MOSFET, joints, connectors and cables. This is not a continuous current rating.
- Use the [updated power-board assembly notes](production/power%20board/装配核对.md) and matching fabrication files. The seven Murata KRM capacitors require 6.7 mm plus assembly clearance. Check polarity of the three 1,500 µF polymer capacitors (2,000 h at 105 °C) and pin 1 of the new SO-8FL MOSFET before assembly.
- Do not substitute Hirose DF53-8S-0.6H (`C36131486`). For six hands, check the [stock and spare allowance](production/嘉立创库存核对.csv) against the actual assembly order. Every other purchased SKU must have **more than 200** units available and cover the lot with losses. The public inventory and presale counts are not allocations or reservations. Customer-supplied AS5047P devices and any parts left over from a previous build must be counted separately.
- The [capacitor list](production/电容换料核对.md) specifies `C1872` for C2113 and `C1591` for C1012, C1013 and C1021. C2123 still takes `C778721`. Check [fabrication results and hashes](production/release_checks.csv) before sending the matched set to the assembler.

## License

See the [licensing guide](LICENSING.md) and the [CC BY-NC-SA 4.0 license text](LICENSE-CC-BY-NC-SA-4.0). Third-party parts and libraries retain their respective licenses.
