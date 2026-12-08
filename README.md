# MMHand Electronics v1.5

Electronics for the MMHand dexterous robotic hand. This branch is based on the original V9 electronics design. All three encoder boards are 0.80 mm thick. The combined panel uses V9 circuitry and follows the V10 depanelization approach.

| Board | Original design | KiCad project |
|---|---|---|
| Encoder 1 | KiCad · v8d5 | [encoder1](kicad/encoder1/encoder1.kicad_pro) |
| Encoder 2 | KiCad · v8d5 | [encoder2](kicad/encoder2/encoder2.kicad_pro) |
| Encoder 3 | KiCad · v8d5 | [encoder3](kicad/encoder3/encoder3.kicad_pro) |
| Palm controller board | KiCad · single-11 | [palm_board](kicad/palm_board/palm_board.kicad_pro) |
| Motor control board | KiCad · motor1 | [motor_control_board](kicad/motor_control_board/motor_control_board.kicad_pro) |
| 12 V motor power board | KiCad · MOTOR-12V | [power_board](kicad/power_board/power_board.kicad_pro) |
| Encoder 1 → 2 FPC | PADS / Altium Designer · V12 | [fpc_encoder1_to_encoder2](kicad/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.kicad_pro) |
| Encoder 2 → 3 FPC | PADS / Altium Designer · V13 | [fpc_encoder2_to_encoder3](kicad/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.kicad_pro) |
| Combined panel for encoders 1, 2, and 3 | V9 boards with V10-style full-length V-scores and routed slots | [encoder_1_2_3](kicad/encoder_1_2_3/encoder_1_2_3.kicad_pro) · [Panelization notes](kicad/encoder_1_2_3/README.md) |

## Repository layout

- [kicad](kicad/) — KiCad source projects. KiCad 10.0.8 is recommended.
- [3d](3d/) — STEP models for viewing the board layouts. The FPC models show the flat geometry, not the folded assembly.
- [production](production/) — Plugin exports, parts verification, and check records. See the [manufacturing and assembly notes](production/README.md) before using these files for production.

The FPCs are bare flex circuits with copper contacts at their ends. They do not require a BOM, a component placement list (CPL), or a stencil. Do not order unverified assembly parts based solely on candidate part numbers listed in the production files. Passing ERC and DRC does not establish pilot-build readiness or certification. Manufacturer CAM review and sample validation are still required.

This repository does not currently specify an open-source license. Before publishing, confirm redistribution rights for the designs, third-party libraries, and models.
