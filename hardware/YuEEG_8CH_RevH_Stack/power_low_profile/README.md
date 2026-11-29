# Rev H 低矮电源副板候选版

此工程将 NP-BX1 电源副板的 JP2 改为 JST **SM04B-GHS-TB**，1.25 mm 间距、侧插、带锁扣。JP2 中心 (6.0, 11.4) mm，沿原电池侧方向出线。电池接触探针、升压及保护元件沿用 Rev H 基线。数字板 JH2 必须同步更换，配对线束使用 GHR-04V-S 并按逻辑针号逐根检查。

| 针号 | 电源副板 JP2 | 数字板 JH2 目标 |
|---:|---|---|
| 1 | SYS_5V | SYS_5V |
| 2 | BAT_PROTECTED_SENSE | BAT_PROTECTED_SENSE |
| 3 | GND | GND |
| 4 | GND | GND |

KiCad 9.0.5 检查结果为 ERC 0、DRC 0、未连接 0、原理图与 PCB 一致性问题 0。本目录为工程候选，待数字板版图通过及线束电流、压降、锁扣操作空间、线缆弯曲空间复核后再合入整机工程。原 PH 线束与 GH 座的配对件不同，样机两端应统一切换。

[JST GH 原厂规格](https://www.jst-mfg.com/product/pdf/eng/eGH.pdf)
