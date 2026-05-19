# Branch A · 驻极体话筒（原厂 ECM 或同类）

> 适用：[Lab 02 S1](../04-lab/02-measure-handset-components.md#s1-拆下话筒-capsule-单独测试) 判定为驻极体。
> 90s 末–00s 中国大陆民用座机最可能落在这一支。

## 1 · 关键事实

- 驻极体内部已含 JFET 缓冲，**必须直流偏置才工作**。典型 V_bias ≈ 1.5–10 V、I ≈ 0.1–0.5 mA、R_load ≈ 1–10 kΩ [R-CUI-MEMS][R-W-ECM]。
- 偏置极性反了不工作但通常不烧。
- 输出阻抗在 R_load 量级，需 AC 耦合取信号。
- **不能直接接 48 V 幻象**：JFET 漏极标称耐压通常 ≤ 30 V。

## 2 · 偏置参数（以 Lab 02 S2 实测为准）

| 参数 | 推荐起点 | 你的实测 |
|---|---|---|
| V_bias | 3.3 V | TODO(实测) |
| R_load | 2.2 kΩ | TODO(实测) |
| 工作点 V_AB | ~1.5 V | TODO(实测) |
| 工作点电流 | ~0.5 mA | TODO(实测) |
| 耦合电容 | 1 µF MLCC X7R 或 1 µF 无极性电解 | — |

## 3 · 接口电路（接到 [Lab 04](../04-lab/04-handset-to-module-electrical-interface.md)）

```
+3.3V (LDO from V_cc) ─── R_load ───┬─── 1µF ───> MIC_IN of BT module
                                     │
                                    [A] ECM capsule
                                    [B] ─── GND
```

- 大多数蓝牙模组的 MIC_IN 自带偏置（2.0 V 经 2.2 kΩ）。若你打算复用模组自带偏置：**直接把 capsule 接到 MIC_IN，不要额外加 R_load**——重复加会让工作点跑偏。
- 若模组偏置不可关、电压又不合适：加一级 AC 耦合（1 µF），让 capsule 用自己的偏置工作，AC 信号送到 MIC_IN。

## 4 · XLR 模式（接到 [Lab 07](../04-lab/07-xlr-output-mode.md)）

- 由本机锂电 / USB 供电的小前级取 capsule AC 信号；
- 经 DRV134 / THAT 1646 差分输出到 XLR；
- 输出端 AC 耦合电容（10 µF 无极性）阻断外部 48 V 幻象的直流；
- pin1 通过 100 Ω 与本机模拟地相接，避免地环路噪声 [R-AES48]。

## 5 · 风险提示

- 模组自带 MIC bias 与你额外加的偏置叠加 → 失真。每次接线前用万用表测 MIC_IN 节点对地电压。
- ECM 引脚极性反 → 信号为零但不烧。
- 焊接温度过高 / 时间过长会损坏内部 FET：烙铁 ≤ 350 °C、单次焊接 ≤ 3 s。
