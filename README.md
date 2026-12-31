# OpenIPC 可刷摄像头大全

[![215 cameras](https://img.shields.io/badge/cameras-215-blue)](https://xz1r0-coder.github.io/openipc-camera-catalog/)
[![done](https://img.shields.io/badge/OpenIPC%20done-59-green)](https://xz1r0-coder.github.io/openipc-camera-catalog/)
[![testing](https://img.shields.io/badge/testing-35-orange)](https://xz1r0-coder.github.io/openipc-camera-catalog/)

OpenIPC 可刷摄像头全量图鉴：**215 台**（官方 builder 清单 165 + 官方漏收 2 + 社区方案 48）摄像头，含照片、SoC、传感器、像素、Wi-Fi 芯片、Flash、形态、OpenIPC 支持状态，以及闲鱼二手价格（部分型号）。

## 👉 在线图鉴（点图进入）

[![OpenIPC 摄像头图鉴预览](preview.png)](https://xz1r0-coder.github.io/openipc-camera-catalog/)

**https://xz1r0-coder.github.io/openipc-camera-catalog/**

> 首次开启：仓库 Settings → Pages → Source 选 `main` 分支 / `(root)`，等一两分钟即可访问。也可以直接下载 `index.html` 用浏览器打开，照片已嵌入文件，离线可看。

图鉴页可按状态（done / testing / 其他 / 社区方案）、品牌筛选，搜索型号 / SoC / 传感器，按闲鱼价排序。

## 闲鱼有售的 done 型号（2027-01-01 实查）

| 照片 | 型号 | 像素 | SoC | 闲鱼二手价 |
|---|---|---|---|---|
| <img src="images/28.jpg" width="120"> | Foscam X5 | 整机标称500万（2560x1920，GC4653） | SSC337DE | ¥100 |
| <img src="images/33.jpg" width="120"> | H3C TC2101 | 300万（JXQ03） | SSC337 | ¥40-55 |
| <img src="images/58.jpg" width="120"> | Mercury MS200C | 200万/1080p | SSC325 | ¥38-70 |
| <img src="images/81.jpg" width="120"> | Tiandy TC-C321N | 200万/1080p | GK7205V200 | ¥69.99 |
| <img src="images/89.jpg" width="120"> | TP-Link Tapo C210 v2 | 300万/2304x1296 | SSC333 | ¥106-168 |
| <img src="images/126.jpg" width="120"> | Wyze V3 (WYZEC3B) | 200万/1080p | T31X | ¥128-199 |
| <img src="images/129.jpg" width="120"> | Xiaomi MJSXJ03HL | 300万/2K(2304×1296) | T31N | ¥80-130 |
| <img src="images/138.jpg" width="120"> | ZTE K540 | 400万/2.5K | T31X | ¥40-66 |
| <img src="images/139.jpg" width="120"> | ZTE K543 | 400万 | SSC337DE | ¥35-49 |
| <img src="images/140.jpg" width="120"> | ZTE K545 | 400万/2.5K | T31X | ¥42-55 |

其余实查无在售：移动 HDC-51、大华 IPC-HFW1230SP、乐橙 C22、Tapo C110 / TC70、宇视 C1L-2WN、捷诺 JN-107AR 等 15 款。价格为整机标价区间，随成色配件浮动，仅供参考。

## 仓库内容

| 文件 | 说明 |
|---|---|
| `index.html` | 可筛选图鉴页（照片嵌入，离线可看） |
| `preview.png` | 图鉴预览拼图 |
| `images/` | README 表格用缩略图 |
| `cameras.csv` | 215 台结构化数据表（Excel 可直接打开） |
| `data.json` | 同一份数据的 JSON 版 |

## 数据说明

- 清单来源：[OpenIPC/builder](https://github.com/OpenIPC/builder) 支持设备列表 165 台 + builder devices 漏收 2 台（393-2M-4G、Aceline AIP-O4）+ 社区方案 48 台（OpenIPC wiki 支持列表、GitHub 第三方仓库如 licensetob/homeguard、博客实机；卡片标注来源，未跑通/未核实的不收）
- 状态统计：done 59 台、testing 35 台、其他 73 台、社区方案 48 台
- 照片：182 台有图（厂商 / OpenIPC / 零售商产品图，同系列共用与模组图已在卡片注明），33 台无可靠照片标「无图」
- 闲鱼二手价：2027-01-01 登录实查 38 款国内型号，新增有价：CMCC-V2 守护版 ¥29-40、华为 G55MI-A ¥35-55、和家亲 CM3Y ¥29.8-45、TP-Link CT3CY ¥28.8-45、小米 MJSXJ09CM ¥68-90 / MJSXJ05CM ¥65-75 / MJSXJ08CM ¥48-60、360 AP6PCM03 ¥35-59、H3C C2041 ¥39-58、海尔 HCC-18B30-U1 ¥56-100；其余未实查
- 参数不确定的标「未知」，未编造

## 免责声明

本项目为个人整理，照片版权归原厂商 / 商家所有，仅作型号识别参考；刷机有风险，`testing` / `in progress` 状态的型号刷 OpenIPC 前请先查 OpenIPC 官方文档确认。
