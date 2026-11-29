# YuEEG · 八通道 ADS1299 脑电采集

YuEEG 使用 ADS1299 和 ESP32-S3 采集八通道湿电极信号，支持隔离 USB CDC 和 Wi-Fi UDP。**首次打样验证 ADS1299 和 ESP32-S3，选 Rev G 主板即可。** 它是 70 × 80 mm、四层、1.6 mm 的独立采集主板。屏幕和充电副板可以在核心采集通过后再做。

![Rev G 主板斜视渲染](hardware/YuEEG_8CH_RevG/jlc_smt_review/RevG_MAIN_70x80_render.png)

## 嘉立创打板和贴片

| PCB | 用途 | Gerber | SMT 上传文件 |
|---|---|---|---|
| **Rev G 主板 · 70 × 80 mm · 四层** | ADS1299、ESP32-S3、隔离数据 USB、microSD | [MAIN Gerber ZIP](hardware/YuEEG_8CH_RevG/order_gerbers/YuEEG_RevG_MAIN_70x80_Gerber.zip) | [BOM](hardware/YuEEG_8CH_RevG/jlc_smt_review/MAIN_BOM_REVIEW.csv) · [CPL 坐标](hardware/YuEEG_8CH_RevG/jlc_smt_review/MAIN_CPL_REVIEW.csv) |
| AM178 载板 · 35 × 67 mm · 两层 | 主板 20 针接口转到 AM178 / CO5300 的 24 针屏幕母座 | [DISPLAY Gerber ZIP](hardware/YuEEG_8CH_RevG/order_gerbers/YuEEG_RevG_DISPLAY_35x67_Gerber.zip) | [BOM](hardware/YuEEG_8CH_RevG/jlc_smt_review/DISPLAY_BOM_REVIEW.csv) · [CPL 坐标](hardware/YuEEG_8CH_RevG/jlc_smt_review/DISPLAY_CPL_REVIEW.csv) |
| 隔离充电副板 · 44 × 48 mm · 四层 | 为 2S 电池充电，沿用 Rev F | [POWER Gerber ZIP](hardware/YuEEG_8CH_RevG/order_gerbers/YuEEG_RevG_POWER_44x48_RevF_Gerber.zip) | [BOM](hardware/YuEEG_8CH_RevG/jlc_smt_review/POWER_BOM_REVIEW.csv) · [CPL 坐标](hardware/YuEEG_8CH_RevG/jlc_smt_review/POWER_CPL_REVIEW.csv) |

1. **每块板单独下单。** 首批只测采集时，上传 MAIN Gerber ZIP，并在板厂预览确认 70 × 80 mm、四层、1.6 mm，以及板框和隔离槽。主板有 **68 处**焊盘内过孔需填孔封帽，充电副板有 **12 处**。按对应板的制造说明确认工艺。 [制造与装配说明](hardware/YuEEG_8CH_RevG/fabrication_review/ASSEMBLY_NOTES.md)
2. **开启 SMT 后，上传同一行的 BOM 和 CPL。** 主板两份文件已核对 298 个位号一致。BOM 是匹配复核稿，主板 116 行中已填 3 个 LCSC C 号。生产前逐项锁定料号、检查库存与贴装状态，并用贴片预览确认原点、顶面、旋转与极性。重点检查 ADS1299、宽体 ADuM4160BRIZ、4.99 kΩ 0.1% 输入电阻、C0G 电容和连接器。 [贴片匹配说明](hardware/YuEEG_8CH_RevG/jlc_smt_review/README.md)
3. **安排通孔件后焊。** 主板 J1301、J401、J602 在 SMT 坐标表之外。若同时做显示，先确认屏为 AM178Q368448LK / CO5300，断电核对 OCN 母座方向及 3.3 V、1.8 V 和 GND 后再插屏。 [AM178 接线与装配](hardware/YuEEG_8CH_RevG/DISPLAY_INTEGRATION.md)

## 首板怎么测试

1. **先测供电。** 电极、屏幕、SD 卡和充电副板先保持断开。断电查短路和极性。Rev G 通过电池口接匹配的 2S 电池，接口有 B+、MID 和 B−。单路可调电源不能直接模拟带中点的 2S 电池。DATA/FLASH USB 只负责隔离数据与烧录。上电测 GND、+3V3、+2V5A、−2V5A，并记录电流。 [供电、充电与接口指南](docs/GETTING_STARTED.md)
2. **烧录 Rev G 固件。** 使用归档的 Rev G 源码或二进制。主板上电后接 DATA/FLASH，检查 USB CDC 和 ADS1299 ID。固件默认 500 SPS、增益 12，可用内部测试源确认八路数据和 DRDY 节拍。 [Rev G 固件与命令](hardware/YuEEG_8CH_RevG/firmware/ads1299_driver/README.md)
3. **从外部逐路验证。** J1301 的 1 脚为 REF、2 脚为 BIAS、3 到 10 脚依次为 CH8 到 CH1。用模拟信号源或电极等效网络核对通道顺序、极性、幅值，记录输入短接底噪、50 Hz 共模干扰、丢帧和漏采计数。
4. **逐项打开外围。** 先验证 USB 采集，再开 Wi-Fi，之后再加入 SD、屏幕。每次只改变一项，比较底噪和采样连续性。首板为离体台架验证。人体连接和隔离性能需单独验收，充电前关闭采集并拔掉整个电极线束。

从仓库根目录执行以下命令。将 COM8 换成实际端口，串口采集需要安装 pyserial。

```powershell
python scripts/verify_review.py
python Firmware/tools/test_protocol.py
python Firmware/tools/receive_eeg.py --serial COM8 --command start > samples.csv
# 无线输出启用后可改用 UDP 9000 接收
python Firmware/tools/receive_eeg.py --udp 9000 > samples_udp.csv
```

## 硬件和版本

- **Rev G** 是首板复核基线。三块板已通过静态 ERC、DRC 与原理图一致性检查，冻结文件和制造包由校验脚本绑定。实物采集和装配仍待验证。 [KiCad 工程与检查记录](hardware/YuEEG_8CH_RevG/README.md)
- **Rev H** 是开发中的模拟板、数字板和 NP-BX1 电源条板方案。根目录的 ESP32 固件为 Rev H 开发版。低矮 FPC 电极转接板和 JST GH 电源副板是工程候选，整机接口和装配尚未完成验证。 [Rev H 工程](hardware/YuEEG_8CH_RevH_Stack/README.md) · [电极接口改版](docs/REVH_WEARABLE_ELECTRODES.md) · [电源副板候选](hardware/YuEEG_8CH_RevH_Stack/power_low_profile/README.md)
- Rev A 至 Rev E 的历史版本，包括带测试点的 Rev E 一体板，见 [硬件归档](hardware/archive/README.md)。
