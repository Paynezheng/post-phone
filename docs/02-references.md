# 02 · 参考文献库

所有引用以 `[Rxx]` 形式在其他文档中出现。优先级：国际标准 > 厂商技术文档 > 学术 / 历史维基条目 > 业内权威博客。

## 标准（最高权威）

| 编号 | 来源 | 主题 |
|---|---|---|
| **R-ITU-G711** | ITU‑T Recommendation G.711 (1972, 多次修订) | PCM 编码、电话窄带语音 |
| **R-ITU-G712** | ITU‑T Recommendation G.712 | 数字电话信道的传输性能特性（定义典型 300–3400 Hz 窄带通带） |
| **R-ITU-G722** | ITU‑T Recommendation G.722 | 7 kHz 宽带语音编码（50–7000 Hz） |
| **R-ITU-P48**  | ITU‑T Recommendation P.48 | IRS（Intermediate Reference System）—模拟电话发送/接收特性的参考曲线，用于「电话音色」量化复现 |
| **R-ITU-P830** | ITU‑T Recommendation P.830 | 电话语音质量主观评测方法 |
| **R-IEC-61938** | IEC 61938:2018《Multimedia systems – Guide to the recommended characteristics of analogue interfaces》 | 定义 P12 / P24 / **P48 幻象电源**、T‑power、plug‑in power |
| **R-IEC-61076-2-103** | IEC 61076‑2‑103 | XLR 圆形连接器尺寸标准 |
| **R-DIN-45596** | DIN 45596 | 幻象电源原始规范（48 V，源于 1966 NRK / Neumann KM 84） |
| **R-DIN-45595** | DIN 45595 | T‑power（A‑B powering）原始规范 |
| **R-AES14** | AES14‑1992 (r2014) | XLR 极性与极性约定（pin2 hot, pin3 cold, pin1 shield/ground） |
| **R-AES48** | AES48‑2005 (r2015) | 含有源电路的音频设备中屏蔽接地实践 |
| **R-EIA-RS297** | EIA RS‑297‑A | 三针 XLR 平衡音频应用规范 |
| **R-BT-HFP** | Bluetooth SIG, *Hands‑Free Profile (HFP)* Specification | 蓝牙免提配置，定义 SCO 同步语音通道、CVSD/mSBC |
| **R-BT-A2DP** | Bluetooth SIG, *Advanced Audio Distribution Profile (A2DP)* | 立体声音乐流（高质量，单向，不适合通话麦克风） |
| **R-RTCA-DO214** | RTCA DO‑214 | 航空电子话筒供电（8–16 V 经 470 Ω） |

> 编解码说明：HFP 使用 CVSD（8 kHz 采样窄带，1990 年代起）和 mSBC（16 kHz 采样宽带，HFP 1.6+ 的 WBS / Wideband Speech）。见 [R-BT-HFP] §A.3 与 Bluetooth Core Spec Vol 3 Part B。

## 厂商技术文档

| 编号 | 来源 | 主题 |
|---|---|---|
| **R-PAN-TS500** | Panasonic *KX‑TS500* Operating Instructions（公开下载） | 你的 donor 整机使用说明 |
| **R-PAN-T2375** | Panasonic *KX‑T2375* / *KX‑TS2375* 系列说明书 | 替换手柄所属机型 |
| *(待补)* | Panasonic Service Manual (KX‑TS500 / KX‑TS2375)，若能取得 | 电路图与零件号；公开渠道不一定全 |
| **R-CUI-MEMS** | CUI Devices, *Comparing MEMS and Electret Condenser (ECM) Microphones* (2019) | 驻极体 / MEMS 偏置与负载示例电路 |
| **R-NEUTRIK-XLR** | Neutrik NC3 系列规格书 | XLR 物理实现参考 |

## 维基百科条目（用作概念入门，已与上述标准交叉验证）

| 编号 | 条目 |
|---|---|
| **R-W-MIC** | en.wikipedia.org/wiki/Microphone |
| **R-W-CARBON** | en.wikipedia.org/wiki/Carbon_microphone |
| **R-W-DYN** | en.wikipedia.org/wiki/Dynamic_microphone |
| **R-W-ECM** | en.wikipedia.org/wiki/Electret_microphone |
| **R-W-PHANTOM** | en.wikipedia.org/wiki/Phantom_power |
| **R-W-XLR** | en.wikipedia.org/wiki/XLR_connector |
| **R-W-SIDETONE** | en.wikipedia.org/wiki/Sidetone |
| **R-W-TEL** | en.wikipedia.org/wiki/Telephone |
| **R-W-HFP** | en.wikipedia.org/wiki/List_of_Bluetooth_profiles#Hands-Free_Profile_(HFP) |
| **R-W-CVSD** | en.wikipedia.org/wiki/Continuously_variable_slope_delta_modulation |

## 二级文献 / 业内权威

| 编号 | 来源 |
|---|---|
| **R-EARGLE** | Ray A. Rayburn (rev.), *Eargle's The Microphone Book*, Focal Press, 3rd ed. ISBN 978‑1136118135 |
| **R-AT&T-1932** | AT&T Bell System Practices, Sec. C30.001 (1932) *Common Battery Anti‑Sidetone Stations* |
| **R-BELL-1939** | J. W. Foley, *The Anti‑Sidetone Station Circuit*, Bell Laboratories Record 17(11), July 1939 |
| **R-SOS-XLR** | Sound on Sound, *Q: How should I wire XLR cables?* |
| **R-EPANO** | Tomi Engdahl, *Powering microphones*, epanorama.net |

## 实测数据占位（在 Lab 02 完成后回填）

- **R-MEASURED-MIC-Z** : KX‑TS500 / T2375 话筒元件实测直流阻抗、AC 阻抗、需要的偏置电流/电压
- **R-MEASURED-REC-Z** : 听筒直流阻抗 / 阻抗‑频率曲线
- **R-MEASURED-HOOK** : hook switch 触点对应关系
- **R-MEASURED-RJ22** : RJ22 4 芯在你这台机上的实际分配（不同年代不同批次会变）

> **重要**：不要把别处看到的"KX‑TS500 通常是 xx Ω"当作既成事实。Lab 02 的存在就是为了消除这种臆测。
