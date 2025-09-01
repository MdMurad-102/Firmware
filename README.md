# Firmware Repository

This repository hosts firmware files for IoT devices.

## Features
- Automatic firmware uploads via backend API
- GitHub Releases for version management
- Direct download URLs for ESP32 OTA updates
- Global CDN distribution

## How it works
1. Firmware is uploaded via the web interface
2. Files are automatically released on GitHub
3. ESP32 devices receive download URLs via MQTT
4. Devices download firmware directly from GitHub CDN

## Repository Structure
```
Firmware/
├── README.md
└── releases/
    ├── v1.0.0/
    │   └── firmware_v1.0.0.bin
    ├── v1.0.1/
    │   └── firmware_v1.0.1.bin
    └── ...
```

Generated automatically by IoT Backend System.
