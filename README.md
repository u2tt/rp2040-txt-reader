<div align="center">

<h1>RP2040 Mini TXT Reader</h1>

<p>将 UTF-8 文本复制到 CIRCUITPY 盘，在 1.8 英寸 TFT 上离线翻阅。</p>

<p><a href="docs/BUILD_GUIDE.zh-CN.md">查看制作指南</a> · <a href="https://github.com/u2tt/rp2040-txt-reader/releases/tag/v1.0">查看 v1.0 实机演示</a></p>

<p>
  <a href="https://github.com/u2tt/rp2040-txt-reader/releases/latest"><img src="https://img.shields.io/github/v/release/u2tt/rp2040-txt-reader?display_name=tag&amp;style=flat-square" alt="最新 Release"></a>
  <a href="https://github.com/u2tt/rp2040-txt-reader/stargazers"><img src="https://img.shields.io/github/stars/u2tt/rp2040-txt-reader?style=flat-square" alt="GitHub Stars"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License"></a>
  <a href="https://circuitpython.org/"><img src="https://img.shields.io/badge/CircuitPython-9.x-4d2d8f?style=flat-square" alt="CircuitPython 9.x"></a>
  <a href="hardware/PINOUT.md"><img src="https://img.shields.io/badge/Board-YD--RP2040-00979D?style=flat-square" alt="YD-RP2040"></a>
  <a href="docs/BUILD_GUIDE.zh-CN.md"><img src="https://img.shields.io/badge/Display-ST7735%20128x160-4B5563?style=flat-square" alt="ST7735 128×160"></a>
</p>

<p>CircuitPython 9.x 是当前代码目标版本；项目采用 MIT License。</p>

</div>

## 项目简介

这是一个基于 **YD-RP2040（16MB）**、**1.8 英寸 ST7735 TFT（128×160）** 和 **CircuitPython 9.x** 的中文文本阅读器硬件实践。设备启动后读取 CIRCUITPY 盘根目录中的 UTF-8 `book.txt`，通过屏幕显示，并用两个实体按键翻页。

主控刷入 CircuitPython 后可作为 USB 磁盘使用；传入文本或更新程序不需要 Wi-Fi，也不需要每次重新编译固件。硬件选型、制作步骤和完整接线见[中文制作指南](docs/BUILD_GUIDE.zh-CN.md)与[引脚接线表](hardware/PINOUT.md)。

## 实机照片与演示

<p align="center"><img src="assets/01-pi-demo-wiring.jpg" width="480" alt="YD-RP2040、ST7735 屏幕、电池与 TP4056 的实机接线和圆周率演示"></p>

*实机接线与运行效果；`examples/pi_2000.py` 用屏幕滚动输出圆周率。*

<p align="center"><img src="assets/02-repl-startup.jpg" width="380" alt="CircuitPython REPL 启动信息"></p>

*CircuitPython 启动信息与 REPL 状态。*

<p align="center"><img src="assets/03-image-viewer.jpg" width="480" alt="ST7735 屏幕显示 BMP 示例图片的实机效果"></p>

*`examples/image_viewer.py` 的图片显示示例。*

[打开仓库中的实机演示视频](assets/demo.mp4)

## 功能

- **本地文本阅读**：显示 UTF-8 编码的 `book.txt`，无需联网。
- **中文点阵字体**：通过 BDF 字体渲染；程序从 CIRCUITPY 根目录加载 `font.bdf`。
- **实体按键翻页**：GP16 下一页、GP17 上一页，按键接地触发。
- **免重烧录传文件**：通过 USB 将文本复制到 CIRCUITPY 盘；保存 `code.py` 后由 CircuitPython 自动重载。
- **附带硬件示例**：屏幕颜色测试、BMP 图片显示与圆周率输出脚本见 `examples/`。

## 隐私与联网

当前主程序不使用 Wi-Fi、云服务或 API，也没有网络传输功能。`book.txt` 和 `font.bdf` 保存在设备的 CIRCUITPY 盘中；设备通过 USB 连接电脑时，该盘上的文件可由连接的电脑访问。

## 安装与使用

### 准备依赖

本项目按 **CircuitPython 9.x** 编写。先为目标 YD-RP2040 刷入对应的 CircuitPython `.uf2` 固件，然后在出现的 `CIRCUITPY` 盘中创建 `lib/`，放入与 CircuitPython 版本匹配的以下库：

- `adafruit_st7735r.mpy` — [ST7735R 驱动](https://github.com/adafruit/Adafruit_CircuitPython_ST7735R)
- `adafruit_display_text/` — [文本显示库目录](https://github.com/adafruit/Adafruit_CircuitPython_Display_Text)
- `adafruit_bitmap_font/` — [BDF 位图字体加载库目录](https://github.com/adafruit/Adafruit_CircuitPython_Bitmap_Font)

也可从 Adafruit 的 [CircuitPython Library Bundle 仓库](https://github.com/adafruit/Adafruit_CircuitPython_Bundle)获取对应版本的库。注意：`adafruit_bitmap_font` 虽未出现在制作指南的示例目录树中，但 `code.py` 会导入它，因此不能漏装。

### 放入文件并开机

将下列文件放在 `CIRCUITPY/` 根目录：

```text
CIRCUITPY/
├── code.py       # 本仓库主程序
├── book.txt      # 自行准备的 UTF-8 文本
├── font.bdf      # 支持所需中文字形的 BDF 字体
└── lib/
    ├── adafruit_st7735r.mpy
    ├── adafruit_display_text/
    └── adafruit_bitmap_font/
```

保存或复制 `code.py` 后，CircuitPython 会自动重载程序。接通电源后，程序读取文本并显示首屏；按 GP16 翻到下一页，按 GP17 返回上一页。[文泉驿点阵宋体项目](https://github.com/AmusementClub/WenQuanYi-Bitmap-Song-TTF)提供的是 TTF/PCF 字体，不是可直接复制到设备上的 `font.bdf`；需要先转换为兼容的 BDF，并确认包含所需中文字形。

### 本项目接线要点

- 屏幕：VCC、BLK 接 3V3，GND 接 GND；SCL/SCK→GP10，SDA/MOSI→GP11，RES→GP12，DC→GP13，CS→GP14。
- 按键：下一页 GP16 与 GND，上一页 GP17 与 GND。
- 本项目的锂电池红线接 TP4056 `B+`、黑线接 `B−`；`OUT+` 经可选电源开关接 YD-RP2040 的 `Vin`，`OUT−` 接 `GND`。接线前确认正负极，避免短路并为裸露焊点做好绝缘。给电池充电时将 USB-C 接到 TP4056 充电板，不要把主控板 USB 口当作电池充电口。请按具体板子的引脚标识操作，不要把此接法套用到所有 RP2040 板。

详细接线、装配和安全检查见 [hardware/PINOUT.md](hardware/PINOUT.md) 与[制作指南](docs/BUILD_GUIDE.zh-CN.md)。

## 开发与示例

这是运行在 CircuitPython 设备上的脚本项目，不需要桌面端构建步骤。修改根目录 `code.py` 后复制到 CIRCUITPY 盘即可在设备上运行。

- `code.py`：文本显示与按键翻页主程序。
- `examples/color_test.py`：屏幕纯色测试。
- `examples/image_viewer.py`：从设备根目录读取 `image.bmp` 的图片示例。
- `examples/pi_2000.py`：圆周率输出演示。

## 已知限制

- 当前接线和程序以 **YD-RP2040 + ST7735R** 为目标；其他主控板或 ST7789 屏幕可能需要调整引脚、驱动或初始化方式。
- `book.txt` 与 `font.bdf` 需要自行准备，仓库不包含这两个设备端文件。缺少 `font.bdf` 时程序会报错并停止运行。
- 主程序使用固定的每屏读取字符数（`CHARS_PER_SCREEN = 110`），并提供按键前后翻页；没有搜索、书签或目录功能。
- 图片示例要求 128×160 的 24 位 BMP 文件；它不是主文本阅读器的必需依赖。

## 许可证

本项目采用 [MIT License](LICENSE)。
