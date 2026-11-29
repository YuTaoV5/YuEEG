# YuEEG Rev H 可穿戴电极附件设计

基线为 YuEEG `77f3a03` 与 OpenEMG `ac3a4a088102b794021170175038ea88257a282c`。首版采用现有 8 通道湿电极采集电路，参考 OpenEMG F04 的分段载体、柔性连接桥和尾端抗拉。先在 48 × 60 mm Rev H 板框上验证电极附件，板框缩小和降低叠层高度留到完成装配测量后决定。使用既有 ESP32-S3、SPI2 和 EEG 数据协议。

## 电极接口

以下为 AFE J1301 的项目逻辑针号，来自 AFE 的 `review/expected_connections.json`。Rev B 采用侧插 FPC，目标是与同步改版后的 AFE J1301 配合。附件应提供八个可独立定位的采集电极、一个共享参考和一个独立偏置电极。左右位置和通道名在装配时按实际 EEG 导联布局标记。

| J1301 | AFE 网络 | 附件端 |
|---:|---|---|
| 1 | REF_RAW | 共享 REF |
| 2 | BIAS_ELECTRODE | 独立 BIAS |
| 3 | E8P | CH8 |
| 4 | E7P | CH7 |
| 5 | E6P | CH6 |
| 6 | E5P | CH5 |
| 7 | E4P | CH4 |
| 8 | E3P | CH3 |
| 9 | E2P | CH2 |
| 10 | E1P | CH1 |

OpenEMG F04 的 J18 为每通道独立 P/N（1–16）加 RLD（17），其腕带阵列和尾端针序用于肌电。YuEEG 采用上表接口。REF、BIAS 和 GND 分别走各自网络。线束图须同时标插合面、线端视图和针 1，逐根测通断与相邻短路。

## 模拟板与数字板接口

对照 AFE 和数字板各自的预期连接表，JH1 的 20 个逻辑针号及网络一致。保留现有 0.8 mm BTB 及 8.5 mm 名义合高。

| 逻辑针号 | 网络 |
|---|---|
| 1、19 | SYS_5V |
| 2、4、6、8、10、12、14、18、20 | GND |
| 3 | +3V3 |
| 5、7、9、11 | ADS_SCLK、ADS_MOSI、ADS_CS、ADS_MISO |
| 13、15、16、17 | ADS_DRDY、ADS_RESET、ADS_PWDN、ADS_START |

触点号码取自项目逻辑封装。改连接器或折转走线时，以供应商配对图和装配坐标复核触点；线束沿电极侧出壳，尾端由壳体或载体承力，出口避开既有侧键、电池线和屏幕 FPC。先做单点载体、短线束和出线口试片。柔性桥尺寸根据实际安装跨度、弯曲半径和头戴固定方式确定。

## KiCad 电路交付

[电极线束原理图](../hardware/YuEEG_8CH_RevH_Stack/wearable_electrodes/YuEEG_H_ELECTRODE_HARNESS.kicad_sch)为首版可编辑电路。J1 经 10 芯 FPC 对接改版后的 AFE J1301，J2–J9 依次为 CH1–CH8，J10 为 REF，J11 为 BIAS。十路端到端直连，保护与滤波由现有 AFE 提供。J2–J11 为独立湿电极导线的板端焊孔，实际端接形式由所用电极确定。打样时按项目逻辑针号验线，并在实物接口上标注针 1。当前 AFE 仍使用旧排针，需要完成 AFE 端改版才能用 FPC 直连。

KiCad 9.0.5 对附件、AFE 和数字板原理图执行 ERC，均为 0 项违规。导出的附件网表恰有 10 个独立两端网络，且与 J1301 针表逐针一致。另由 AFE 与数字板原理图重新导出网表，核对 J1301 的 10 针与两端 JH1 各 20 针。表带／头戴件、端接样品及实物性能按下列条件验证。

## 转接 PCB 与渲染

[KiCad PCB](../hardware/YuEEG_8CH_RevH_Stack/wearable_electrodes/YuEEG_H_ELECTRODE_HARNESS.kicad_pcb) 采用 33 × 24.6 mm 双层板框，十路从 0.5 mm 间距连接器用 0.14 mm F.Cu 扇出。J1 为 Hirose FH12-10S-0.5SH(55) 的 2 mm 高侧插底接触连接器，电极导线的焊孔交错排列。两个 Ø2.2 mm 非电镀固定孔用于承力。FPC 以同逻辑针直通为目标，实际触点面、装配朝向和排线必须一起校验。

KiCad 9.0.5 的 PCB DRC、未连接、原理图一致性问题均为 0。另从成品板读回十组独立的双端焊盘网络，并对照 J1301 与 J2–J11 全部核对。

渲染使用 KiCad 导出板体、焊盘、丝印、阻焊和 J1 STEP 模型，再用 product-render 的 Blender 影棚生成俯视及斜视。电极导线按未装配状态显示为裸焊孔。图片用于工程预览，颜色和表面外观以试制样品为准。 [俯视图](../hardware/YuEEG_8CH_RevH_Stack/wearable_electrodes/renders/YuEEG_H_Electrode-top-light.png) · [斜视图](../hardware/YuEEG_8CH_RevH_Stack/wearable_electrodes/renders/YuEEG_H_Electrode-iso-light.png)

## 主板与副板的接口改版

OpenEMG D20N 在采集板及主控连接位置均采用板边 Hirose 0.5 mm 侧插座。YuEEG 采用这种板边出线和压低厚度的思路，以现有 ADS1299 输入电路、USB 隔离边界与电源拓扑为电气基线。

| 板 | 现状 | 改版目标 |
|---|---|---|
| ADS1299 模拟板 | J1301 位于左边，(2,26.86) mm，旧件为 10P 2.54 mm 卧式排针 | 换为 10P 0.5 mm 侧插，原针序直通，重布十路保护器件外侧走线，核对装配方向到转接板的针号。 |
| ESP32-S3 数字板 | JH2 位于 (32.4,38.5) mm，为卧式通孔 PH4。JH1 是 8.5 mm 合高 SMT 板间接口 | 优先将 JH2 改成朝同侧出线的低矮锁扣 SMT 电源连接。保留隔离 USB 区及屏线走廊。若降低 JH1 合高，先解除当前 C220 与 IMU 电源器件的重叠，现状局部要求 ≥8.3 mm。 |
| NP-BX1 电源条板 | JP2 已是侧向 SMT PH4；JP1 为两根电池接触探针 | 与数字板 JH2 联合确定更薄的线束与连接器。1=SYS_5V、2=BAT_PROTECTED_SENSE、3/4=GND，按负载和线材核对电流与压降。探针以电池触点位置和工作压缩量为约束。 |

除附件 Rev B 外，上述主板与副板改动尚待 KiCad 布局实现与整机复核。电源与 EEG 使用独立接口，以便保留现有保护和电流裕量。

## 验收条件

1. 台架上逐针验线，再用 ADS1299 内部测试源检查 SPI 采样和帧完整性。随后从 J1301 侧用模拟信号逐通道注入，核对 CH1–CH8 的物理顺序。
2. 对照原 Rev H 测底噪、串扰及 50 Hz 共模干扰。比较无线与显示开关状态，检查线束弯折、轻拉和接触变化对波形的影响。
3. 用实际连接器、屏幕和电池核对出线、拉力路径、拔插空间和板间净距。将试片结果用于确定下一版板框和外壳尺寸。
4. 当前阶段为台架工程验证。人体连接前仍需完成整机电气安全评估，包括电极端漏电及故障条件。

## 来源

- [Rev H 叠层基线](../hardware/YuEEG_8CH_RevH_Stack/README.md)
- [Rev H BTB](REVH_SMT_BTB.md)
- [OpenEMG D20N-8CH](https://github.com/makoshan/OpenEMG/tree/ac3a4a088102b794021170175038ea88257a282c/hardware/8ch-ads1298/afe-d20n-8ch)
- [OpenEMG F04 电极附件及接线](https://github.com/makoshan/OpenEMG/tree/ac3a4a088102b794021170175038ea88257a282c/hardware/8ch-ads1298/f04-strap-fpc)
