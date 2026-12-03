# 固件

[English](README.md) | [简体中文](README_ZH.md)

| 文件 | 用途 |
| --- | --- |
| [ESP32-S3-ePaper-1.69-ER2_FactoryOnly_20261118.bin](ESP32-S3-ePaper-1.69-ER2_FactoryOnly_20261118.bin) | 恢复开箱小智 AI 语音功能的出厂固件（应用版本 2.0.1）。 |

合并镜像从 `0x0` 烧录。请将 `PORT` 替换为开发板的串口。

```bash
python -m pip install esptool
python -m esptool --chip esp32s3 --port PORT write-flash 0x0 ESP32-S3-ePaper-1.69-ER2_FactoryOnly_20261118.bin
```

烧录和配置详情见[产品文档](https://docs.waveshare.net/ESP32-S3-ePaper-1.69-ER2/)。
