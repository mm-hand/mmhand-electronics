# 制造与装配资料

生产文件以对应 [KiCad 工程](../kicad/) 的板图为准。CRC、铜层/板框、钻孔、检查计数及文件 SHA-256 见各板的 `verification.json`。这些是桌面核对，不替代厂商 CAM、装配方向确认或首件测试。

## FPC · 裸板，不贴装

- 编码器 1 → 2（V12）：[Gerber 和钻孔](fpc_encoder1_to_encoder2/GERBER-fpc_encoder1_to_encoder2.zip)、[检查记录](fpc_encoder1_to_encoder2/verification.json)。
- 编码器 2 → 3（V13）：[Gerber 和钻孔](fpc_encoder2_to_encoder3/GERBER-fpc_encoder2_to_encoder3.zip)、[检查记录](fpc_encoder2_to_encoder3/verification.json)。
- 先阅读 [FPC 工艺说明](FPC_V9_fabrication.md)。两板各保留两层铜，`JLC_FAB_FRONT` / `JLC_FAB_BACK` 仅是工艺参考图。Gerber 压缩包来自 JLCPCB Tools，去除无正片图元的钢网/丝印及无孔的非镀孔输出，未修改保留的层文件。

## 验收与发布限制

| 板卡 | ERC 错误 / 警告 | DRC 错误 / 警告 | 实装料号数 | 输出 |
|---|---:|---:|---:|---|
| 编码器 1 | 0 / 0 | 0 / 0 | 7 | [生产文件](encoder1/) |
| 编码器 2 | 0 / 2 | 0 / 0 | 6 | [生产文件](encoder2/) |
| 编码器 3 | 0 / 2 | 0 / 1 | 6 | [生产文件](encoder3/) |
| 手掌主控板 | 0 / 0 | 0 / 0 | 45 | [生产文件](palm_board/) · CAM 待确认 |
| 电机控制板 | 0 / 0 | 0 / 15 | 91 | [生产文件](motor_control_board/) · CAM 待确认 |
| 12 V 电源板 | 0 / 0 | 0 / 0 | 51 | [生产文件](power_board/) · CAM 待确认 |
| Encoder 1 → 2 FPC | 0 / 0 | 0 / 0 | 不适用 | [生产文件](fpc_encoder1_to_encoder2/) |
| Encoder 2 → 3 FPC | 0 / 0 | 0 / 0 | 不适用 | [生产文件](fpc_encoder2_to_encoder3/) |

八套工程在**交付工程的规则设置**下均为 0 未连接、0 原理图/PCB 一致性差异。编码器 2/3 的警告是符号库版本差异；编码器 3 另有一个原 DNP 跨接位 R2 的库存封装对照警告。电机板 15 项是丝印与阻焊开口间距。迁移没有降低任何原有检查级别或加入豁免；部分 V9 原先就关闭的检查仍然保留，手掌板、电机板和电源板的生产文件须先交厂商审查，不是无条件放行件：

- 手掌主控板 J1–J4 为**不接电路**的 2.50 mm 安装孔，铜环相对铣孔边的间距仅 0–0.05 mm（规则为 0.30 mm）。J3 铣孔圆与镀通孔中心相差约 0.10 mm。正常装配时不预期影响电气功能，但 CAM 需确认钻铣先后、是否保留孔铜及孔壁/紧固件装配，不应擅自同时加工两个不一致孔位。
- 电机控制板 J2–J5、电源板 J1–J4 为 2.50 mm 镀通安装孔，铜环径向仅 0.05 mm（项目核对值 0.1016 mm）。扩大铜环的试验会与现有铺铜触发间距冲突，未改原设计。请 CAM 复核孔铜完整性、孔径和紧固方式；若工厂要求修改，需机械和电气复核。

## 编码器单板厚度

[编码器 1](encoder1/)、[编码器 2](encoder2/)、[编码器 3](encoder3/) 的生产资料均已从 0.80 mm 工程重新导出。成品名义为双层 FR-4、双面 1 oz、0.80 mm；实际叠构及厚度公差由厂家确认。板框、孔位、布线、磁中心和器件安装面未改。首件请复核安装高度、磁铁与编码器气隙、FPC 锁扣和壳体净空。

## 重新检查和导出

1. 使用 KiCad 10.0.8 打开工程，运行原理图 ERC 和 PCB DRC；DRC 启用原理图一致性检查。也可在项目目录运行：

   ```text
   kicad-cli sch erc --severity-all --format json -o erc.json <board>.kicad_sch
   kicad-cli pcb drc --severity-all --schematic-parity --format json -o drc.json <board>.kicad_pcb
   ```

2. 在 PCB 编辑器中打开 [Bouni JLCPCB Tools](https://github.com/Bouni/kicad-jlcpcb-tools)（验证版本 2026.04.03）。让插件优先读取 PCB 的 `LCSC` 字段，不复用旧工程的 `project.db`。使用工程层数、钻孔原点，以及已保存的铺铜。运行 **Generate Fabrication Data**，临时结果默认位于该工程的 `jlcpcb/production_files/`；不要把插件的本地数据库、缓存或其重复导出目录提交到 Git。
3. 裸 FPC 不需要 BOM、CPL 和钢网；对照工艺说明，检查附加工艺图层、两面开窗及 PTH/NPTH 实际孔位。刚性板的装配文件只有在实物料号、极性及厂商所需坐标方向核实后才可用于下单；厂商不承接的通孔件按手装处理。

## 料号核对口径

`verified-parts.csv` 使用原 V9 工程 BOM、原理图/版图字段、嘉立创料库快照（2026-04-02）及匹配板型的 V9 SMT 历史订单核对；不是实时库存报告。六块刚性板合计 **206 个实装位号**，两套 FPC 无贴装件。`verified` 为已经匹配；`mechanical` 为不是独立物料的孔；`undefined_dnp` 表示原本不装且未定义可装料件。没有保存账户、订单编号或交易信息。

- 电机板 U3、H1/H2、Q1–Q4 和 L1/L2 采用已核实的实装编号；R22 表内的 1 mΩ 错码改为实际装配的 [C105578（1 MΩ）](https://jlcpcb.com/partdetail/C105578)。U1/U2/U8/U9 使用 DCKR 的 C88039。U3 的历史用料是 [C393939](https://jlcpcb.com/partdetail/C393939)，其供应商推荐板厚与 1.6 mm 实板不同，新制订单须让厂商复核安装和外壳脚位。
- 手掌板 L2 采用已核实实装 C53462989。历史订单曾把额定 25 V 的 C19/C20 换为 16 V 料，此处保留 V9 的 25 V 料号 C90142，不默认降低额定值。R16 和电机板 R20 的其他历史替料未作为默认采购件。
- 电源板 U1 按已核实的 [C129184（XT60U-M 公头）](https://jlcpcb.com/partdetail/C129184)，以 PCB 1=GND、2=VIN+ 为准；旧库文字可能仍含 `XT60U-F`。C3/C4/C16 按实装 [C27983449](https://jlcpcb.com/partdetail/C27983449)（1500 µF、25 V、Ø10 × 15 mm），PCB 1=+12V、2=GND。连接器配对、极性和装配净空仍需按实物复核。

手掌板、电机板和电源板的 CPL 已应用对应的 `placement-corrections.csv`，用位号匹配，保持 V9 原生产坐标和旋转。复现时在插件的 **Corrections** 中使用项目级修正并导入该表；不要叠加另一套全局修正。`verified-parts.csv` 的 `mount` 列区分 SMT 与 THT，不能把通孔件按同一贴装工序处理。
