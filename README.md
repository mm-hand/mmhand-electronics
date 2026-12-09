# MMHand Electronics v1.6 — pre-revision V10 snapshot

This local branch records the existing V10 deliverables before the FPC connector, flex and routing revision. It is not the revised production release. The `v1.5` branch is unchanged.

| Board | KiCad project |
|---|---|
| encoder1 | [encoder1](kicad/encoder1/encoder1.kicad_pro) |
| encoder1_2_3 | [encoder1_2_3](kicad/encoder1_2_3/encoder1_2_3.kicad_pro) |
| encoder2 | [encoder2](kicad/encoder2/encoder2.kicad_pro) |
| encoder3 | [encoder3](kicad/encoder3/encoder3.kicad_pro) |
| fpc_encoder1_to_encoder2 | [fpc_encoder1_to_encoder2](kicad/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.kicad_pro) |
| fpc_encoder2_to_encoder3 | [fpc_encoder2_to_encoder3](kicad/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.kicad_pro) |
| motor control board | [motor_control_board](kicad/motor%20control%20board/motor_control_board.kicad_pro) |
| palm board | [palm_board](kicad/palm%20board/palm_board.kicad_pro) |
| power board | [power_board](kicad/power%20board/power_board.kicad_pro) |

## Deliverables

- [KiCad](kicad/) — V10 projects only, with no intermediate version directory. The baseline uses KiCad 10.0.8.
- [STEP](3d/) — archived board-level models. The FPC models show the flat geometry.
- [Production](production/) — existing machine files and vendor documents. Do not use this pre-revision snapshot as the new order release.
  - [MM-Hand_V10_元器件位号图](production/MM-Hand_V10_%E5%85%83%E5%99%A8%E4%BB%B6%E4%BD%8D%E5%8F%B7%E5%9B%BE.pdf)
  - [MM-Hand_V10_生产工单与工艺图](production/MM-Hand_V10_%E7%94%9F%E4%BA%A7%E5%B7%A5%E5%8D%95%E4%B8%8E%E5%B7%A5%E8%89%BA%E5%9B%BE.pdf)
  - [MM-Hand_V10_首批询价与余额](production/MM-Hand_V10_%E9%A6%96%E6%89%B9%E8%AF%A2%E4%BB%B7%E4%B8%8E%E4%BD%99%E9%A2%9D.pdf)

The archived project files are byte-for-byte copies. References to component models outside the original output tree have not been rebased; use the archived complete-board STEP when those external libraries are unavailable.

This repository does not currently specify an open-source license. Confirm redistribution rights for designs, third-party libraries and models before publication.
