# 05_SD_Test

[English](README.md) | [简体中文](README_ZH.md)

## What It Does

Browse BMP images from the Micro SD card on the e-paper display.

## Hardware Required

ESP32-S3-ePaper-1.69-ER2 development board and a Micro SD card containing pictures.

## How to Run

Install Arduino-ESP32 3.2.0 and set the sketchbook to the [Arduino directory](../../). Select **ESP32S3 Dev Module** with **32MB Flash**, **OPI PSRAM**, **Huge APP**, and **USB CDC On Boot: Enabled**, then open the `.ino` and upload.

## Expected Result

The first valid picture appears at startup. A click on BOOT or KEY advances to the next image.

## Troubleshooting

Place 400 × 400 uncompressed 24-bit BMP files in the card's `/img` directory.
