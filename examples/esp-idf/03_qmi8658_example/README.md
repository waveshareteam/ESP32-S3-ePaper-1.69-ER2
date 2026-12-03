# 03_qmi8658_example

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Read the onboard QMI8658 accelerometer and gyroscope.

## Hardware Required

ESP32-S3-ePaper-1.69-ER2 development board.

## How to Run

From this directory with ESP-IDF 6.0.2, run:

```bash
idf.py set-target esp32s3 build flash monitor
```

## Expected Result

The serial monitor prints three-axis motion readings.

## Troubleshooting

None yet.
