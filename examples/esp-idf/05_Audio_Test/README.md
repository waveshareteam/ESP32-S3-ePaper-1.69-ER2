# 05_Audio_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Play the built-in music and record from the onboard microphone.

## Hardware Required

ESP32-S3-ePaper-1.69-ER2 development board.

## How to Run

From this directory with ESP-IDF 6.0.2, run:

```bash
idf.py set-target esp32s3 build flash monitor
```

## Expected Result

Press KEY to toggle music. Hold BOOT to record, then release to replay the recording.

## Troubleshooting

None yet.
