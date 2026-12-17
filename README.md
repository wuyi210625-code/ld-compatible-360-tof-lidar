# LD 协议兼容 360° ToF 激光雷达

**230400 · 5 芯带 RX · 启动命令 `54 A0 04 00 00 00 00 5E` · 420 rpm · 实测 3.2 m**

一套完整可复现的 360° 激光雷达采集方案：ESP32 透传桥 + 浏览器上位机 + Python 工具链 + 诊断固件。

> **只想用，不想翻源码？** 直接下载压缩包：
> **[LD360-TOF-Lidar-Package.zip](https://github.com/wuyi210625-code/ld-compatible-360-tof-lidar/releases/download/v1.0.0/LD360-TOF-Lidar-Package.zip)**
> （或进 [Releases](https://github.com/wuyi210625-code/ld-compatible-360-tof-lidar/releases) 页面点 Assets 下载）
> 解压 → 烧固件 → 双击 `启动上位机.bat`，文件全在里面。

![点云示例](docs/images/cloud_polar.png)

---

## 这是什么

LDROBOT（乐动）LD/STL 协议族的 360° ToF 激光雷达（扫地机拆机 OEM 版）：

- 47 字节帧，`0x54 0x2C` 开头，12 点/帧，CRC8 多项式 `0x4D`
- 波特率 230400，8N1；5V 供电，峰值约 300 mA
- **上电不会自转**，必须先收到启动命令 `54 A0 04 00 00 00 00 5E`
- 实测 420 rpm、约 0.8°/点、356 帧/s、16.7 kB/s

> 该批次为 OEM 定制，外壳无零售型号丝印。
> LD19 / STL-27L 是 4 针单向自动发数、750 rpm，与本批次（5 芯带 RX、需启动命令、420 rpm）不同，
> 不要直接套用它们的驱动。详见 [docs/接入机器人.md](docs/接入机器人.md)。

## 特性

| 组件 | 作用 |
|---|---|
| `firmware/lidar_bridge` | ESP32 纯透传桥：雷达 230400 → USB 921600，不丢点 |
| `firmware/lidar_debug` | 诊断固件：引脚电平 + 裸采样，定位「0 字节」故障 |
| `web/index.html` | 浏览器上位机（Web Serial、端口可切换、实时点云、CSV/PNG 导出） |
| `python/ld19_viewer.py` | 命令行上位机（解析 / 实时窗口 / CSV） |
| `python/plot_csv.py` | CSV → 极坐标 + 直角坐标图 |
| `python/probe_all.py` | 多波特率扫描 + 启动命令测试 |

## 快速开始

### 1. 烧固件

Arduino IDE（装 esp32 开发板支持包）打开 `firmware/lidar_bridge/lidar_bridge.ino`，
开发板选 **ESP32 Dev Module**，上传。详见 [firmware/README.md](firmware/README.md)。

### 2. 接线

| 雷达 | ESP32 | 说明 |
|---|---|---|
| 5V | 5V / VIN | 峰值 ~300 mA，别接 3.3V |
| GND | GND | **必须共地** |
| TX | **GPIO21** | 雷达发 → 单片机收 |
| RX | **GPIO23** | 单片机发 → 雷达收 |
| PWM / TIME | 不接 | 单机使用不需要 |

**TX/RX 必须交叉**（雷达 TX 接 GPIO21，不是 GPIO23）。

### 3. 打开上位机

双击 `web/启动上位机.bat` → 浏览器里点「添加 / 选择端口」→ 波特率 **921600** → 连接。

> 也可以直接用 Chrome / Edge 打开 `web/index.html`；用 bat 是为了走 `localhost`
> 以启用 Web Serial（部分浏览器在 `file://` 下不开放串口权限）。

## 协议速查

| 偏移 | 长度 | 含义 |
|---|---|---|
| 0 | 1 | `0x54` |
| 1 | 1 | `0x2C`（Ver=2, Len=44） |
| 2 | 2 | 转速 °/s，小端 |
| 4 | 2 | 起始角 ×0.01°，小端 |
| 6 | 36 | 12 点 ×（距离低字节, 距离高字节, 置信度） |
| 42 | 2 | 结束角 ×0.01° |
| 44 | 2 | 时间戳 ms |
| 46 | 1 | CRC8（poly 0x4D，init 0） |

单点角度 = `start + (end - start) × k / 11`（k = 0..11）；
`end < start` 时先 `+360`，最后 `%360`。

启动命令 `54 A0 04 00 00 00 00 5E` 的末字节 `0x5E` 就是前 7 字节按同一套 CRC8 算出来的。

## 实测参数

| 项 | 值 |
|---|---|
| 转速 | 2518 °/s = **420 rpm** |
| 帧率 | ≈ 356 帧/s |
| 角分辨率 | ≈ 0.8°/点，≈ 447 点/圈 |
| 距离 | 实测 68 ~ 3184 mm |
| 置信度 | 0 ~ 210 |
| 码率 | ≈ 16.7 kB/s（167 kbps） |

## 目录结构

```
.
├── firmware/
│   ├── lidar_bridge/          ESP32 透传固件（Arduino IDE）
│   ├── lidar_debug/           诊断固件
│   └── README.md              烧录步骤
├── web/
│   ├── index.html             浏览器上位机（单文件）
│   ├── 启动上位机.bat
│   └── README.md
├── python/
│   ├── ld19_viewer.py
│   ├── plot_csv.py
│   ├── probe_all.py
│   ├── selftest.py
│   └── README.md
├── docs/
│   ├── 使用手册.md
│   ├── 故障排查.md
│   ├── 接入机器人.md
│   └── images/
└── README.md
```

## 文档

- [docs/使用手册.md](docs/使用手册.md) —— 完整使用手册
- [docs/故障排查.md](docs/故障排查.md) —— 「串口 0 字节」排查法 + 四个坑
- [docs/接入机器人.md](docs/接入机器人.md) —— 接 ESP32-S3 主控的引脚禁区
- [firmware/README.md](firmware/README.md) —— 烧录步骤
- [web/README.md](web/README.md) —— 上位机说明
- [python/README.md](python/README.md) —— Python 工具说明

## 许可

MIT —— 见 [LICENSE](LICENSE)
