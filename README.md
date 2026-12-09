# MM-Hand Electronics v1.6

This branch contains the V10 electronics revision for the MM-Hand dexterous robotic hand. The pre-revision snapshot remains in commit `7ddbd55`.

## What changed

- The six-position FPC sockets are [YXT-ZF70-06B-00(LC), JLCPCB C5361242](https://jlcpcb.com/partdetail/C5361242): 0.50 mm pitch, bottom contact only, front insertion and back flip.
- FPC1 (encoder1 to encoder2): 51 mm main span, both ends exposed on the front. FPC2 (encoder2 to encoder3): 46.5 mm horizontal span, exposed on the front at encoder2 and the back at encoder3, with one continuous copper layer and no plated through-holes.
- Both flexes use laminated PI stiffeners instead of external adhesive tape. The encoder panel retains the 5/5/6 layout with through V-scores and routed slots.

## Design and manufacturing files

| Board | KiCad 10.0.8 | Fabrication | 3D |
|---|---|---|---|
| encoder1 | [Project](kicad/encoder1/encoder1.kicad_pro) | [Gerber and drill](production/encoder1/GERBER-encoder1.zip) | [STEP](3d/encoder1/encoder1.step) |
| encoder1_2_3 | [Project](kicad/encoder1_2_3/encoder1_2_3.kicad_pro) | [Gerber and drill](production/encoder1_2_3/GERBER-encoder1_2_3.zip) | [STEP](3d/encoder1_2_3/encoder1_2_3.step) |
| encoder2 | [Project](kicad/encoder2/encoder2.kicad_pro) | [Gerber and drill](production/encoder2/GERBER-encoder2.zip) | [STEP](3d/encoder2/encoder2.step) |
| encoder3 | [Project](kicad/encoder3/encoder3.kicad_pro) | [Gerber and drill](production/encoder3/GERBER-encoder3.zip) | [STEP](3d/encoder3/encoder3.step) |
| fpc_encoder1_to_encoder2 | [Project](kicad/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.kicad_pro) | [Gerber and drill](production/fpc_encoder1_to_encoder2/GERBER-fpc_encoder1_to_encoder2.zip) | [STEP](3d/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.step) |
| fpc_encoder2_to_encoder3 | [Project](kicad/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.kicad_pro) | [Gerber and drill](production/fpc_encoder2_to_encoder3/GERBER-fpc_encoder2_to_encoder3.zip) | [STEP](3d/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.step) |
| motor control board | [Project](kicad/motor%20control%20board/motor_control_board.kicad_pro) | [Gerber and drill](production/motor%20control%20board/GERBER-motor_control_board.zip) | [STEP](3d/motor%20control%20board/motor_control_board.step) |
| palm board | [Project](kicad/palm%20board/palm_board.kicad_pro) | [Gerber and drill](production/palm%20board/GERBER-palm_board.zip) | [STEP](3d/palm%20board/palm_board.step) |
| power board | [Project](kicad/power%20board/power_board.kicad_pro) | [Gerber and drill](production/power%20board/GERBER-power_board.zip) | [STEP](3d/power%20board/power_board.step) |

- [Fabrication and assembly instructions (Chinese)](production/MM-Hand_V10_%E7%94%9F%E4%BA%A7%E5%B7%A5%E5%8D%95%E4%B8%8E%E5%B7%A5%E8%89%BA%E5%9B%BE.pdf)
- [Assembly reference designator drawings](production/MM-Hand_V10_%E5%85%83%E5%99%A8%E4%BB%B6%E4%BD%8D%E5%8F%B7%E5%9B%BE.pdf)
- [All reference designators (CSV)](production/%E5%85%A8%E6%9D%BF%E4%BD%8D%E5%8F%B7%E6%A0%B8%E5%AF%B9.csv)
- [Assembly stock snapshot (CSV)](production/%E5%98%89%E7%AB%8B%E5%88%9B%E5%BA%93%E5%AD%98%E6%A0%B8%E5%AF%B9.csv)

KiCad ERC, DRC, connectivity and schematic parity passed for the eight standalone projects. The panel passed DRC and connectivity checks, and all sixteen copies were checked against their source board. Fabrication exports were regenerated with Bouni JLCPCB Tools 2026.04.03. Consult the BOM/CPL and any supplied-parts or manual-assembly lists in the corresponding [production directory](production/).

Both flexes are bare circuits and have no BOM, CPL or stencil. Board-level STEP exports are included. The KiCad sources match the validated production release byte for byte; individual component models referenced outside the released source tree are not bundled. Use the included board-level STEP files for an assembled view.

## Before ordering or assembling

- The existing structure interferes with encoder1 J4, encoder2 J1/J4 and encoder3 J4. Use the [interference drawing](3d/structure-clearance/encoder-socket-interference.pdf) and [clearance reference STEP package](3d/structure-clearance/encoder-socket-clearance-step.zip) to update and verify the structure. The STEP package is a conservative reference, not a modified structure.
- Obtain [JLCPCB CAM confirmation](https://www.jlc.com/portal/server_guide_43385.html) of the FPC2 single-copper-layer open-window construction and both exposed contact faces. Do not substitute a normal single-sided flex or a two-layer flex. Verify mating depth, thickness, pin order, retention and continuity through the full motion range on the first article.
- Inventory is a point-in-time snapshot, not reserved stock. Recheck it before assembly. The second-batch power-board capacitor `C17702241` was short by five pieces against the net requirement.

## License

See the [licensing guide](LICENSING.md) and the [CC BY-NC-SA 4.0 license text](LICENSE-CC-BY-NC-SA-4.0). Third-party parts and libraries retain their respective licenses.
