# Firmware

[English](README.md) | [简体中文](README_ZH.md)

| File | Purpose |
| --- | --- |
| [ESP32-S3-ePaper-1.69-ER2_FactoryOnly_20261118.bin](ESP32-S3-ePaper-1.69-ER2_FactoryOnly_20261118.bin) | Factory firmware that restores the XiaoZhi AI voice demo (application version 2.0.1). |

Flash the merged image at `0x0`. Replace `PORT` with your board's serial port.

```bash
python -m pip install esptool
python -m esptool --chip esp32s3 --port PORT write-flash 0x0 ESP32-S3-ePaper-1.69-ER2_FactoryOnly_20261118.bin
```

See the [product documentation](https://docs.waveshare.com/ESP32-S3-ePaper-1.69-ER2/) for flashing and setup details.
