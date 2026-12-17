# python/ — 命令行工具

依赖：`pip install pyserial matplotlib`

| 文件 | 作用 |
|---|---|
| `ld19_viewer.py` | 串口启动 / 解析 / 实时极坐标窗口 / CSV 导出 |
| `plot_csv.py` | 点云 CSV → 极坐标图 + 直角坐标图 |
| `probe_all.py` | 多波特率扫描 + 启动命令测试 |
| `selftest.py` | 协议自检（造帧 → CRC → 解码 → 跨 0° → 流式同步） |

## 常用

```bash
# 透传板（ESP32 bridge，921600）：固件自己发启动命令，这里不用再发
python ld19_viewer.py --port COM5 --baud 921600 --no-send-start

# USB-TTL 直连雷达（230400）：脚本会自己发启动命令
python ld19_viewer.py --port COM5

# 不开窗口，抓 6 秒存 CSV
python ld19_viewer.py --port COM5 --baud 921600 --no-send-start --no-plot --csv out.csv --seconds 6

# 画图
python plot_csv.py --csv out.csv --range 4000 --min-conf 20

# 链路体检：扫波特率 + 发启动命令看有没有 54 2C 帧头
python probe_all.py --port COM5

# 协议自检（不需要硬件）
python selftest.py
```

## 注意

- 脚本打开串口后都会做 `setDTR(False); setRTS(False)`：
  ESP32 DevKit 上 RTS→EN、DTR→GPIO0，pyserial 默认拉高等于按住复位，
  必须显式释放，否则读串口只会得到 0 字节。
- `ld19_viewer.py` 打开后会调用 `set_buffer_size` 放大驱动接收缓冲，
  避免 19 kB/s 的流在默认 4 KB 缓冲上溢出。
