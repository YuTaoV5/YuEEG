# Rev G 嘉立创 SMT 匹配复核稿

三个文件组分别对应 order_gerbers 下的 MAIN、DISPLAY、POWER。BOM 与 CPL 由同版冻结资料按位号对齐。CPL 保留 KiCad 导出的原点和角度，导入后的元件方向、板面和原点仍需在嘉立创预览校对。BOM Footprint 保留工程封装名称，缺少 C 号的行必须按实物规格、封装和厂商料号匹配。

| 板 | CPL 位号 | BOM 行 | 已填 C 号 |
|---|---:|---:|---:|
| MAIN | 298 | 116 | 3 |
| DISPLAY | 11 | 8 | 0 |
| POWER | 47 | 34 | 1 |

| 板 / 位号 | 订货型号 | LCSC |
|---|---|---|
| MAIN U1 | ADS1299IPAGR，ADS1299 的卷带订货型号 | [C476817](https://www.lcsc.com/product-detail/C476817.html) |
| MAIN U2 | ESP32-S3-WROOM-1-N16R8 | [C2913202](https://www.lcsc.com/product-detail/C2913202.html) |
| MAIN U1004 | SN74AXC8T245PWR | [C882718](https://www.lcsc.com/product-detail/C882718.html) |
| POWER U601 | BQ25886RGER | [C2765094](https://www.lcsc.com/product-detail/C2765094.html) |

优先核对 MAIN U701 的宽体 ADuM4160BRIZ、输入的 4.99 kΩ 0.1% 与 C0G 电容，以及 DISPLAY 的 OCN 母座。保留原误差、介质、封装及连接器脚序。C 号来自立创商城目录，嘉立创贴片库存、基础／扩展库分类及可贴装性尚未确认。

MAIN 的 J1301、J401、J602 和 POWER 的 U706 不在原 SMT CPL 中，需单独确认采购和后焊。主板 68 处、电源板 12 处焊盘内过孔按现有制造说明做填孔封帽。本目录是匹配复核稿，补料号和平台预览核对完成前暂不提交生产。
