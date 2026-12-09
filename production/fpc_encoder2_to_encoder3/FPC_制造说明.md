# FPC2 推荐制造条件

参考图 2026-12-08；图面数值以 mm 计。 单层镂空异面金手指，不是普通单层 PI 基材排线，也不是双层。CuTop 是唯一连续铜层；encoder2 端正面露铜，encoder3 端从背面露出同一铜箔。encoder2 端背面 PI、encoder3 端正面 PI；12 × 3.5 mm 中段背面压合 PI。分别查看 `MaskTop`、`MaskBottom`、`JLC_STIFFENER_FRONT`、`JLC_STIFFENER_BACK`。四个定位孔，零金属化孔。平展图几何顺序与插合针序不等同，用本册针序表逐针核对。嘉立创 CAM 必须确认镂空异面工艺。

金手指 ENIG，铜退成品边 0.20 mm，开窗端点离舌端 0.14–1.65 mm。CAM 若把六个细窗口合成通窗，须保持入深和铜根覆盖，核对最低线宽／线距 0.15／0.15 mm。四个 Ø1.20 mm NPTH、耳 Ø2.80 mm。名义插接厚度 0.30 ±0.03 mm，压合 PI 厚度按开窗截面整定；中段模型 PI 0.10 mm。无外贴背胶。STEP 仅作名义尺寸核对。

[嘉立创反向金手指工艺](https://www.jlc.com/portal/server_guide_43385.html)。首件请用 YXT-ZF70-06B-00(LC)（C5361242）插合；逐针导通、邻脚绝缘后二次核对锁盖、保持力、全行程弯折和摆动瞬断。
