# MMHand Electronics v1.5

MMHand 灵巧手电路。此分支以原 `电路设计v9` 为基准；编码器单板统一为 0.80 mm，拼板参考 V10 的分板方式，电路仍来自 V9。

| 板卡 | 原设计 | KiCad 工程 |
|---|---|---|
| 编码器 1 | KiCad · v8d5 | [encoder1](kicad/encoder1/encoder1.kicad_pro) |
| 编码器 2 | KiCad · v8d5 | [encoder2](kicad/encoder2/encoder2.kicad_pro) |
| 编码器 3 | KiCad · v8d5 | [encoder3](kicad/encoder3/encoder3.kicad_pro) |
| 手掌主控板 | KiCad · single-11 | [palm_board](kicad/palm_board/palm_board.kicad_pro) |
| 电机控制板 | KiCad · motor1 | [motor_control_board](kicad/motor_control_board/motor_control_board.kicad_pro) |
| 12 V 电机电源板 | KiCad · MOTOR-12V | [power_board](kicad/power_board/power_board.kicad_pro) |
| 编码器 1 → 2 FPC | PADS / Altium Designer · V12 | [fpc_encoder1_to_encoder2](kicad/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.kicad_pro) |
| 编码器 2 → 3 FPC | PADS / Altium Designer · V13 | [fpc_encoder2_to_encoder3](kicad/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.kicad_pro) |
| 编码器 1／2／3 合拼 | V9 单板，V10 的贯穿 V-Cut＋锣槽方式 | [encoder_1_2_3](kicad/encoder_1_2_3/encoder_1_2_3.kicad_pro) · [拼板说明](kicad/encoder_1_2_3/README.md) |

## 目录

- [kicad](kicad/) — 设计源工程，建议使用 KiCad 10.0.8。
- [3d](3d/) — 对应版图的 STEP 查看件；FPC 为展开几何，并非弯折后的装配模型。
- [production](production/) — 插件导出、物料核对和检查记录。以该目录的状态说明判断制造和装配是否适用。

FPC 是裸柔性板，端部触点由铜箔制成，不需要 BOM、CPL 或钢网。未核实的装配物料不能凭目录中的候选编号下单。软件 ERC/DRC 通过不等于试产或认证，厂商 CAM 审查和样品验证仍需另行完成。

仓库尚未指定开源许可证；对外发布前应确认设计、第三方库和模型的再分发权限。
