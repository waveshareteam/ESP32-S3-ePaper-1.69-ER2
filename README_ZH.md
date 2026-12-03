<div align="center">
  <h1>ESP32-S3-ePaper-1.69-ER2</h1>
  <p><strong>ESP32-S3 1.69 英寸 400 × 400 六色墨水屏开发板</strong></p>
  <p><a href="README.md">English</a> | <strong>简体中文</strong></p>
  <p>
    <a href="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/actions/workflows/build.yml"><img alt="构建" src="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/actions/workflows/build.yml/badge.svg"></a>
    <a href="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/waveshareteam/ESP32-S3-ePaper-1.69-ER2"></a>
    <a href="LICENSE"><img alt="许可证" src="https://img.shields.io/github/license/waveshareteam/ESP32-S3-ePaper-1.69-ER2"></a>
  </p>
  <p>
    <a href="https://www.waveshare.com/ESP32-S3-ePaper-1.69-ER2.htm">🛒 产品</a> &middot;
    <a href="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/releases/latest">📦 固件</a> &middot;
    <a href="examples/esp-idf/">🧩 ESP-IDF</a> &middot;
    <a href="examples/arduino/examples/">🔧 Arduino</a> &middot;
    <a href="https://docs.waveshare.net/ESP32-S3-ePaper-1.69-ER2/">📖 文档</a>
  </p>
  <p><img src="docs/images/ESP32-S3-ePaper-1.69-ER2-1.webp" alt="ESP32-S3-ePaper-1.69-ER2 开发板" width="500"></p>
</div>

---

## ✨ 概述

本仓库提供 ESP32-S3-ePaper-1.69-ER2 的外设示例、小智语音应用和硬件资料。

| 功能 | 器件或接口 |
| --- | --- |
| MCU | ESP32-S3，2.4 GHz Wi-Fi、蓝牙 5 LE |
| 存储器 | 32 MB Flash，8 MB PSRAM |
| 显示 | 1.69 英寸 400 × 400 SPI 六色墨水屏 |
| 传感器 | QMI8658 六轴传感器，PCF85063 实时时钟 |
| 音频 | ES8311、ES7210、板载麦克风和扬声器 |
| 其他接口 | USB Type-C、Micro SD、AXP2101 和 3.7 V 锂电池接口 |

## 📦 快速开始

如果[最新版本](https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/releases/latest)中提供示例固件包，可按以下步骤烧录。

1. 下载所需示例和框架版本对应的 `*-combined.zip`。
2. 解压后通过 `python -m pip install esptool` 安装 esptool。
3. 通过 USB 连接开发板。
4. Windows 运行 `flash_combined.bat COMx`，Linux 运行 `./flash_combined.sh /dev/ttyACM0`。
5. 如果开发板未自动重启，请手动复位。

出厂固件（恢复开箱小智语音功能）：从[固件目录](firmware/README_ZH.md)下载文件名带 `FactoryOnly` 的 BIN。

## 🧪 示例

### ESP-IDF

| 示例 | 主要功能 |
| --- | --- |
| [01_axp2101_getVoltage](examples/esp-idf/01_axp2101_getVoltage/README_ZH.md) | 读取 AXP2101 电源管理芯片的电池和输入电源信息。 |
| [02_I2C_PCF85063](examples/esp-idf/02_I2C_PCF85063/README_ZH.md) | 读取板载 PCF85063 实时时钟。 |
| [03_qmi8658_example](examples/esp-idf/03_qmi8658_example/README_ZH.md) | 读取板载 QMI8658 加速度计和陀螺仪。 |
| [04_SD_Card](examples/esp-idf/04_SD_Card/README_ZH.md) | 挂载 Micro SD 卡并读回例程写入的测试数据。 |
| [05_Audio_Test](examples/esp-idf/05_Audio_Test/README_ZH.md) | 播放内置音乐并通过板载麦克风录音。 |
| [06_E-Paper_Test](examples/esp-idf/06_E-Paper_Test/README_ZH.md) | 在板载六色墨水屏上显示图片、文字和图形。 |

### Arduino

| 示例 | 主要功能 |
| --- | --- |
| [01_I2C_PCF85063](examples/arduino/examples/01_I2C_PCF85063/README_ZH.md) | 读取板载 PCF85063 实时时钟。 |
| [02_qmi8658_example](examples/arduino/examples/02_qmi8658_example/README_ZH.md) | 读取板载 QMI8658 加速度计和陀螺仪。 |
| [03_Audio_Test](examples/arduino/examples/03_Audio_Test/README_ZH.md) | 播放内置音乐并通过板载麦克风录音。 |
| [04_ePaper_Test](examples/arduino/examples/04_ePaper_Test/README_ZH.md) | 在板载六色墨水屏上显示图片、文字和图形。 |
| [05_SD_Test](examples/arduino/examples/05_SD_Test/README_ZH.md) | 在墨水屏上浏览 Micro SD 卡中的 BMP 图片。 |

[小智 AI 语音示例](examples/xiaozhi/README_ZH.md)及其 Micro SD 卡资源单独提供。

## 🛠️ 开发环境

| 开发框架 | 版本 | 示例数 |
| --- | --- | ---: |
| ESP-IDF | `v6.0.2` | 6 |
| Arduino-ESP32 | `3.2.0` | 5 |

## 📚 资料

- [原理图](hardware/schematic/)
- [1.69 英寸 e-Paper (E) 数据手册](hardware/datasheet/1.69inch-e-Paper-E-Datasheet.pdf)
- [机械资料（尺寸图和 3D 模型）](hardware/mechanical/)
- [产品页](https://www.waveshare.com/ESP32-S3-ePaper-1.69-ER2.htm)
- [Wiki](https://docs.waveshare.net/ESP32-S3-ePaper-1.69-ER2/)

## 🤝 支持

- 产品使用、硬件或订单问题：[微雪技术支持](https://docs.waveshare.net/ESP32-S3-ePaper-1.69-ER2/Technical-Support/)。

## 📄 许可证

Apache License 2.0，详见 [LICENSE](LICENSE)。
