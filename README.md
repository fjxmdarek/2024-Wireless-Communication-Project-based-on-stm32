# 基于 STM32 的简易无线通信 / Simple Wireless Communication on STM32

## 中文

本科大四《嵌入式系统课程设计》项目。板子是 **STM32F746G-Discovery**，用板载音频编解码器（WM8994，经 SAI + DMA）播放几个接近超声频段的正弦信号，以此传输数据：

| 用途 | 频率（kHz） |
| --- | --- |
| 起始标志 | 18.75 |
| 比特 0 | 19.22 |
| 间隔 | 19.69 |
| 比特 1 | 20.16 |

接收端用 CMSIS-DSP 做 FFT 识别频率并解码。界面基于 STemWin，通过触摸屏操作；工程里还包含 SD 卡（FatFs）和定时器 PWM 蜂鸣器播放旋律的功能。

### 目录结构

```
├── Src/            应用代码（main.c 为主要逻辑）
├── Inc/            头文件
├── STemWin/App/    GUI 界面（WindowDLG.c）
├── Drivers/        STM32F7 HAL 与 CMSIS（含 DSP 库）
├── Middlewares/    STemWin、FatFs 等中间件
├── EWARM/          IAR Embedded Workbench 工程（Project.eww）
└── fa_she.ioc      STM32CubeMX 配置文件
```

### 编译

用 IAR Embedded Workbench for ARM 打开 `EWARM/Project.eww` 编译即可；也可以用 STM32CubeMX 打开 `fa_she.ioc` 重新生成工程。

> 注意：源码中的中文注释是 GBK 编码，在 GitHub 网页上可能显示为乱码，在 IAR 中正常。

## English

This is an undergraduate embedded-systems course project on the **STM32F746G-Discovery** board. The board's audio codec (WM8994, driven through SAI with DMA) plays near-ultrasonic tones, and these tones carry the data:

| Symbol | Frequency (kHz) |
| --- | --- |
| Start marker | 18.75 |
| Bit 0 | 19.22 |
| Gap | 19.69 |
| Bit 1 | 20.16 |

On the receiving side, an FFT (CMSIS-DSP) finds the dominant tone and decodes the bit stream. The touchscreen GUI is built with STemWin. The project also includes SD-card storage (FatFs) and a timer-PWM buzzer that plays a melody.

### Layout

- `Src/`, `Inc/` – application code (main logic is in `main.c`)
- `STemWin/App/` – GUI (`WindowDLG.c`)
- `Drivers/`, `Middlewares/` – STM32F7 HAL, CMSIS (with DSP), STemWin, FatFs
- `EWARM/` – IAR Embedded Workbench project (`Project.eww`)
- `fa_she.ioc` – STM32CubeMX configuration

### Build

Open `EWARM/Project.eww` in IAR Embedded Workbench for ARM and build. You can also regenerate the project from `fa_she.ioc` with STM32CubeMX.

> Note: The Chinese comments in the source are GBK-encoded, so they may look garbled on GitHub but display correctly in IAR.
