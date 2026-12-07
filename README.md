# MMHand Electronics v1.5

MMHand 灵巧手电路。此分支以原 `电路设计v9` 为基准；不包含 V10 改版或拼板。

| 板卡 | 原设计 | KiCad 工程 |
|---|---|---|
| 编码器 1 | KiCad · v8d5 | [AS5047_encoder](kicad/encoder1/AS5047_encoder.kicad_pro) |
| 编码器 2 | KiCad · v8d5 | [AS5047_encoder](kicad/encoder2/AS5047_encoder.kicad_pro) |
| 编码器 3 | KiCad · v8d5 | [AS5047_encoder](kicad/encoder3/AS5047_encoder.kicad_pro) |
| 手掌主控板 | KiCad · single-11 | [single-11](kicad/palm_board/single-11.kicad_pro) |
| 电机控制板 | KiCad · motor1 | [motor1](kicad/motor_control_board/motor1.kicad_pro) |
| 12 V 电机电源板 | KiCad · MOTOR-12V | [MOTOR-12V](kicad/power_board/MOTOR-12V.kicad_pro) |
| 编码器 1 → 2 FPC | PADS / Altium Designer · V12 | [fpc_encoder1_to_encoder2](kicad/fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.kicad_pro) |
| 编码器 2 → 3 FPC | PADS / Altium Designer · V13 | [fpc_encoder2_to_encoder3](kicad/fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.kicad_pro) |

## 目录

- [kicad](kicad/) — 设计源工程，建议使用 KiCad 10.0.8。
- [3d](3d/) — 对应版图的 STEP 查看件；FPC 为展开几何，并非弯折后的装配模型。
- [production](production/) — 插件导出、物料核对和检查记录。以该目录的状态说明判断制造和装配是否适用。

FPC 是裸柔性板，端部触点由铜箔制成，不需要 BOM、CPL 或钢网。未核实的装配物料不能凭目录中的候选编号下单。软件 ERC/DRC 通过不等于试产或认证，厂商 CAM 审查和样品验证仍需另行完成。

仓库尚未指定开源许可证；对外发布前应确认设计、第三方库和模型的再分发权限。
