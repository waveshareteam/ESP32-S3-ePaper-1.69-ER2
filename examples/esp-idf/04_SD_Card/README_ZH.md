# 04_SD_Card

[English](README.md) | [简体中文](README_ZH.md)

## 功能

挂载 Micro SD 卡并读回例程写入的测试数据。

## 硬件需求

ESP32-S3-ePaper-1.69-ER2 开发板，以及一张已格式化的 Micro SD 卡。

## 怎么运行

在本目录使用 ESP-IDF 6.0.2 运行：

```bash
idf.py set-target esp32s3 build flash monitor
```

## 预期现象

串口监视器显示存储卡容量和读回的数据。

## 常见问题

挂载失败时，例程不会自动格式化卡。
