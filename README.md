<div align="center">
  <h1>ESP32-S3-ePaper-1.69-ER2</h1>
  <p><strong>ESP32-S3 development board with a 1.69-inch 400 × 400 six-color e-paper display</strong></p>
  <p><strong>English</strong> | <a href="README_ZH.md">简体中文</a></p>
  <p>
    <a href="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/actions/workflows/build.yml"><img alt="Build" src="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/actions/workflows/build.yml/badge.svg"></a>
    <a href="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/releases/latest"><img alt="Latest Release" src="https://img.shields.io/github/v/release/waveshareteam/ESP32-S3-ePaper-1.69-ER2"></a>
    <a href="LICENSE"><img alt="License" src="https://img.shields.io/github/license/waveshareteam/ESP32-S3-ePaper-1.69-ER2"></a>
  </p>
  <p>
    <a href="https://www.waveshare.com/ESP32-S3-ePaper-1.69-ER2.htm">🛒 Product</a> &middot;
    <a href="https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/releases/latest">📦 Firmware</a> &middot;
    <a href="examples/esp-idf/">🧩 ESP-IDF</a> &middot;
    <a href="examples/arduino/examples/">🔧 Arduino</a> &middot;
    <a href="https://docs.waveshare.com/ESP32-S3-ePaper-1.69-ER2/">📖 Documentation</a>
  </p>
  <p><img src="docs/images/ESP32-S3-ePaper-1.69-ER2-1.webp" alt="ESP32-S3-ePaper-1.69-ER2 development board" width="500"></p>
</div>

---

## ✨ Overview

This repository provides peripheral examples, a XiaoZhi voice application, and hardware resources for the ESP32-S3-ePaper-1.69-ER2.

| Feature | Device / interface |
| --- | --- |
| MCU | ESP32-S3 with 2.4 GHz Wi-Fi and Bluetooth 5 LE |
| Memory | 32 MB Flash, 8 MB PSRAM |
| Display | 1.69-inch 400 × 400 SPI six-color e-paper display |
| Sensors | QMI8658 six-axis motion sensor and PCF85063 RTC |
| Audio | ES8311, ES7210, onboard microphone and speaker |
| Other interfaces | USB Type-C, Micro SD, AXP2101 and 3.7 V battery connector |

## 📦 Quick Start

If a ready-to-flash example package is listed in the
[latest release](https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/releases/latest), follow these steps.

1. Download the `*-combined.zip` package for the example and framework version you need.
2. Extract the archive and install esptool with `python -m pip install esptool`.
3. Connect the board over USB.
4. Run `flash_combined.bat COMx` on Windows or `./flash_combined.sh /dev/ttyACM0` on Linux.
5. Reset the board if it does not restart automatically.

Factory firmware (restores the out-of-box XiaoZhi demo): download the file whose name contains `FactoryOnly` from the [firmware directory](firmware/).

## 🧪 Examples

### ESP-IDF

| Example | Main feature |
| --- | --- |
| [01_axp2101_getVoltage](examples/esp-idf/01_axp2101_getVoltage/) | Read battery and input power information from the AXP2101 PMIC. |
| [02_I2C_PCF85063](examples/esp-idf/02_I2C_PCF85063/) | Read the onboard PCF85063 real-time clock. |
| [03_qmi8658_example](examples/esp-idf/03_qmi8658_example/) | Read the onboard QMI8658 accelerometer and gyroscope. |
| [04_SD_Card](examples/esp-idf/04_SD_Card/) | Mount a Micro SD card and read back the example's test data. |
| [05_Audio_Test](examples/esp-idf/05_Audio_Test/) | Play the built-in music and record from the onboard microphone. |
| [06_E-Paper_Test](examples/esp-idf/06_E-Paper_Test/) | Refresh the onboard six-color e-paper display with an image, text and graphics. |

### Arduino

| Example | Main feature |
| --- | --- |
| [01_I2C_PCF85063](examples/arduino/examples/01_I2C_PCF85063/) | Read the onboard PCF85063 real-time clock. |
| [02_qmi8658_example](examples/arduino/examples/02_qmi8658_example/) | Read the onboard QMI8658 accelerometer and gyroscope. |
| [03_Audio_Test](examples/arduino/examples/03_Audio_Test/) | Play the built-in music and record from the onboard microphone. |
| [04_ePaper_Test](examples/arduino/examples/04_ePaper_Test/) | Refresh the onboard six-color e-paper display with an image, text and graphics. |
| [05_SD_Test](examples/arduino/examples/05_SD_Test/) | Browse BMP images from the Micro SD card on the e-paper display. |

The [XiaoZhi AI voice example](examples/xiaozhi/) includes its Micro SD assets.

## 🛠️ Development Environment

| Framework | Version | Examples |
| --- | --- | ---: |
| ESP-IDF | `v6.0.2` | 6 |
| Arduino-ESP32 | `3.2.0` | 5 |

## 📚 Resources

- [Schematic](hardware/schematic/)
- [1.69-inch e-Paper (E) datasheet](hardware/datasheet/1.69inch-e-Paper-E-Datasheet.pdf)
- [Mechanical drawings and 3D model](hardware/mechanical/)
- [Product page](https://www.waveshare.com/ESP32-S3-ePaper-1.69-ER2.htm)
- [Wiki](https://docs.waveshare.com/ESP32-S3-ePaper-1.69-ER2/)

## 🤝 Support

- Example or repository problem: [open an issue](https://github.com/waveshareteam/ESP32-S3-ePaper-1.69-ER2/issues/new/choose).
- Product usage, hardware or order questions: [Waveshare support](https://service.waveshare.com/).

## 📄 License

Apache License 2.0. See [LICENSE](LICENSE).
