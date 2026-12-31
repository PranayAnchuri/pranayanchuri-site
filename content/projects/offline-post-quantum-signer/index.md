---
title: 'Offline Post-Quantum Signer'
summary: >
  Experimental ESP32-S3 prototype that scans a QR code, displays the payload on an
  OLED for review, and signs it locally with ML-DSA-44 after a physical button press.
date: '2026-12-31'
tags:
  - Post-quantum cryptography
  - ML-DSA
  - Hardware
  - ESP32
  - Cryptography
---

I built this project to explore a simple offline signing flow. A small device scans a QR code, displays the payload for review, and signs it locally with ML-DSA-44 after a physical button press. The signed message and signature leave the board over USB serial, so the signing flow itself needs no network connection.

This is an experimental prototype, not a secure wallet. Its key seed is stored in ordinary, unencrypted flash, and the board has no secure element.

## Hardware

- GOOUUU ESP32-S3-CAM V1.5 with an OV3660 camera
- 8 MB of PSRAM and 16 MB of flash
- 0.96-inch SSD1306 OLED connected over I²C
- External confirmation button on GPIO 14

![GOOUUU ESP32-S3-CAM V1.5 board with OV3660 camera module and USB-C connected to the TTL port](esp32-s3-cam.jpg "GOOUUU ESP32-S3-CAM V1.5 board with OV3660 camera")

## How it works

The firmware is written in C with ESP-IDF 5.5.3. On startup, it loads a persistent seed from NVS and derives the ML-DSA-44 keypair using `mldsa-native`. It prints a public-key fingerprint so the key can be checked across boots.

The camera captures JPEG frames, which the firmware converts for QR decoding with `quirc`. If a decode fails, it retries with a contrast-normalized image. The OLED shows the decoded payload, and the user confirms it with the external button.

![SSD1306 OLED on breadboard displaying QR signer ready with scanning distance instructions next to the confirmation button](oled-display.jpg "SSD1306 OLED and external confirmation button on breadboard")

After signing, the board sends the message, public key, and signature as Base64 records over USB serial. A small Python tool uses `pyserial` and `dilithium-py` to verify the signature and confirm that changing the message makes verification fail.
