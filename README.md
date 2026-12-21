# NE555 最小系统

## 项目简介

基于 NE555 定时器的最小系统电路板，使用 **嘉立创EDA专业版（EasyEDA Pro）** 设计，采用文件夹化的 `.eprj3` 工程格式，原理图、PCB、面板、BOM 和 Gerber 文件全部开源在仓库中。

- **电路功能**：NE555 定时器 + RC 网络（10kΩ / 10µF）+ 电源接口 + 状态指示灯，构成 555 基础应用电路，可用于无稳态（方波振荡、LED 闪烁）或单稳态延时等入门实验
- **板子尺寸**：40.64 × 27.94 mm（约 11.36 cm²）
- **层数与工艺**：双面板，1.6 mm 板厚，双面阻焊 + 双面丝印，10 个金属化过孔
- **元件数量**：9 种 / 共 9 颗。贴片 7 颗（0805 / 0603 阻容、LED），插件 2 颗（2P 排针、NE555 DIP-8）

## 主要元件

| 位号 | 名称 | 规格 | 封装 |
|---|---|---|---|
| U1 | NE555PE4 | NE555 定时器（TI） | PDIP-8 |
| J1 | 电源接口 | 5V，2P 排针 | HDR-TH_2P-P2.54-V |
| C1 | 电解/陶瓷电容 | 10µF / 25V | C0805 |
| C2 | 陶瓷电容 | 10nF | C0603 |
| C3 | 陶瓷电容 | 100nF | C0603 |
| R1 | 电阻 | 1kΩ | R0603 |
| R2 | 电阻 | 10kΩ | R0603 |
| R3 | 电阻 | 330Ω | R0603 |
| LED1 | 红色 LED | RED | LED0603 |

## 目录结构

```
NE555最小系统/
├── NE555最小系统.eprj3              # 嘉立创EDA专业版工程入口文件
├── sch/                             # 原理图
│   └── Schematic1_1/
│       ├── P1.esch2                 # 原理图图页
│       └── Schematic1_1.ecfg        # 原理图设计规则与配置
├── pcb/
│   └── PCB1.epcb2                   # PCB 版图源文件
├── panel/
│   └── Panel1.epan2                 # 面板（拼板）文件
├── Gerber_PCB1_2026-12-21/          # 可直接下单打样的生产文件
│   ├── Gerber_TopLayer.GTL          # 顶层铜箔
│   ├── Gerber_BottomLayer.GBL       # 底层铜箔
│   ├── Gerber_TopSolderMaskLayer.GTS    # 顶层阻焊
│   ├── Gerber_BottomSolderMaskLayer.GBS # 底层阻焊
│   ├── Gerber_TopSilkscreenLayer.GTO    # 顶层丝印
│   ├── Gerber_BottomSilkscreenLayer.GBO # 底层丝印
│   ├── Gerber_TopPasteMaskLayer.GTP     # 顶层钢网
│   ├── Gerber_BoardOutlineLayer.GKO     # 板框
│   ├── Gerber_DocumentLayer.GDL         # 文档层
│   ├── Gerber_DrillDrawingLayer.GDD     # 钻孔图
│   ├── Drill_PTH_Through.DRL        # 金属化钻孔数据
│   ├── FlyingProbeTesting.json      # 飞针测试数据
│   └── PCB下单必读.txt              # 下单入口说明
├── BOM_Board1_Schematic1_1_2026-12-21.csv  # 物料清单（BOM）
├── PCB打样成本测算_10-100-1000片.md        # 10/100/1000 片打样成本测算
├── eprj3-intro.md                   # `.eprj3` 工程格式说明
└── README.md                        # 本文件
```

## 文件说明

| 文件 / 目录 | 说明 |
|---|---|
| `NE555最小系统.eprj3` | 嘉立创EDA专业版工程索引文件，用 EDA 打开即可加载整个工程 |
| `sch/` | 原理图源文件（`.esch2` 为 JSON 记录格式的图页，`.ecfg` 为规则配置） |
| `pcb/` | PCB 源文件，包含板框、布局布线、丝印等全部版图数据 |
| `panel/` | 面板/拼板配置，用于把单板拼成更大的生产板 |
| `Gerber_PCB1_2026-12-21/` | 导出好的 Gerber、钻孔和飞针数据，可直接上传到 PCB 厂下单 |
| `BOM_*.csv` | 物料清单，含位号、型号、封装、立创商城编号，可用于 SMT 配单 |
| `PCB打样成本测算_*.md` | 按嘉立创打板 + SMT + 立创商城器件的 10/100/1000 片成本估算 |
| `eprj3-intro.md` | `.eprj3` 文件夹化工程格式的中英文说明 |

## 打样与生产

- PCB 下单：将 `Gerber_PCB1_2026-12-21/` 目录打包为 zip 上传到嘉立创（或其它 PCB 厂）即可，详见 [PCB下单必读.txt](Gerber_PCB1_2026-12-21/PCB下单必读.txt)
- SMT 贴片 / BOM 配单：使用 `BOM_Board1_Schematic1_1_2026-12-21.csv`，其中 7 颗贴片件走 SMT，2 颗插件件（J1、U1）需手工焊接或插件工序
- 成本评估：详见 [PCB打样成本测算_10-100-1000片.md](PCB打样成本测算_10-100-1000片.md)
