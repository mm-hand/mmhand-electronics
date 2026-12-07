# 3D 查看模型

STEP 从各板对应的最终 KiCad PCB 导出（详见 [验收记录](../production/README.md)）。这些是查看件，不是机械干涉验收数据。刚性板用原版或等名的标准 KiCad STEP 模型；未用其他版本的装配文件填补缺件。

| 板卡 | STEP | 限制 |
|---|---|---|
| 编码器 1 | [STEP](encoder1/encoder1.step) | 按原版模型导出 |
| 编码器 2 | [STEP](encoder2/encoder2.step) | 按原版模型导出 |
| 编码器 3 | [STEP](encoder3/encoder3.step) | 按原版模型导出，原 DNP 跨接位不装 |
| 手掌主控板 | [STEP](palm_board/palm_board.step) | 8 个已装位号缺模型，其中 R10/R11、U4 的源引用缺文件 |
| 电机控制板 | [STEP](motor_control_board/motor_control_board.step) | 55 个已装位号缺模型，其中 U6 的源引用缺文件 |
| 12 V 电源板 | [STEP](power_board/power_board.step) | C1、J6、Q1、R6、R7 缺模型；C3/C4/C16 使用 V9 约 16 mm 高占位模型，实装型号为 15 mm 高 |
| 编码器 1 → 2 FPC | [STEP](fpc_encoder1_to_encoder2/fpc_encoder1_to_encoder2.step) | 名义平面外形，不表示真实叠构、补强或弯折姿态 |
| 编码器 2 → 3 FPC | [STEP](fpc_encoder2_to_encoder3/fpc_encoder2_to_encoder3.step) | 名义平面外形，不表示真实叠构、补强或弯折姿态 |

主要模型缺口按位号记录于对应的 [生产验收子目录](../production/)。`model_refs_unassigned` 是 PCB 未指定模型的位号；表中另外列出的源引用缺文件不会出现在该字段。
