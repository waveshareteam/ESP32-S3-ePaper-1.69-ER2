# 05_SD_Test

[English](README.md) | [简体中文](README_ZH.md)

## 功能

在墨水屏上浏览 Micro SD 卡中的 BMP 图片。

## 硬件需求

ESP32-S3-ePaper-1.69-ER2 开发板，以及一张存有图片的 Micro SD 卡。

## 怎么运行

安装 Arduino-ESP32 3.2.0，把 [Arduino 目录](../../)设为草图本位置。选择 **ESP32S3 Dev Module**，设置 **32MB Flash**、**OPI PSRAM**、**Huge APP** 和 **USB CDC On Boot: Enabled**，打开 `.ino` 并上传。

## 预期现象

开机显示第一张有效图片，单击 BOOT 或 KEY 切换下一张。

## 常见问题

请将 400 × 400、24 位未压缩 BMP 放进存储卡的 `/img` 目录。
