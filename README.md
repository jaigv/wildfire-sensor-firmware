# Wildfire sensor firmware

## Overview

FIrmware for each sensor node.

## Required hardware

| Component                        | Purpose                                                     | Datasheet                                                                                                                                                                               |
| -------------------------------- | ----------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| XIAO ESP32S3 & Wio-SX1262 Kit    | MCU and LoRA                                                | [wiki.seeedstudio.com/wio_sx1262_with_xiao_esp32s3_kit](https://wiki.seeedstudio.com/wio_sx1262_with_xiao_esp32s3_kit/)                                                                  |
| BM688 breakout board             | VOC, temperature, humidity and pressure sensor              | [www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme688-ds000.pdf](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme688-ds000.pdf) |
| JOY-IT MICRO-SD BREAKOUT BOARD   | Read and write to the SDcard                                | [www.joy-it.net/files/files/Produkte/COM-MSD/COM-MSD_Datasheet-EN_2026-12-04.pdf](https://www.joy-it.net/files/files/Produkte/COM-MSD/COM-MSD_Datasheet-EN_2026-12-04.pdf)               |
| MicroSD card                     | Local storage of readings, doesn't require a lot of storage |                                                                                                                                                                                         |
| 3.7V LiPO<br />(TODO: capacity) | Power storage                                               |                                                                                                                                                                                         |
| Photovoltaic panel               | Power generation                                            |                                                                                                                                                                                         |
| 2 x 100kOhm resitors             | voltage divider to measure battery level                    |                                                                                                                                                                                         |

## Wiring diagram

## Pin assignments

| Peripheral       | Signal    | XIAO pin | ESP32 GPIO |
| ---------------- | --------- | -------- | ---------- |
| Battery charge   | ADC       | D0       | 1          |
| MicroSD          | CS        | D3       | 4          |
| BME688           | SDA       | D4       | 5          |
| BME688           | SCL       | D5       | 6          |
| SD reader/SX1262 | SCK       | D8       | 7          |
| SD reader/SX1262 | MISO      | D9       | 8          |
| SD reader/SX1262 | MOSI      | D10      | 9          |
| SX1262           | RX enable |          | 38         |
| SX1262           | DIO1      |          | 39         |
| SX1262           | BUSY      |          | 40         |
| SX1262           | NSS       |          | 41         |
| SX1262           | RESET     |          | 42         |
| SD reader/BME688 | VCC       | 3V3      |            |
| SD reader/BME688 | GND       | GND      |            |

## References

- [BME68x Sensor API](https://github.com/boschsensortec/BME68x_SensorAPI/tree/80ea120a8b8ac987d7d79eb68a9ed796736be845)
- [SX126X driver](https://github.com/Lora-net/sx126x_driver/tree/master)
-
