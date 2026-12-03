# 04_SD_Card

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Mount a Micro SD card and read back the example's test data.

## Hardware Required

ESP32-S3-ePaper-1.69-ER2 development board and a formatted Micro SD card.

## How to Run

From this directory with ESP-IDF 6.0.2, run:

```bash
idf.py set-target esp32s3 build flash monitor
```

## Expected Result

The serial monitor shows the card capacity and data read back.

## Troubleshooting

The example does not format the card if mounting fails.
