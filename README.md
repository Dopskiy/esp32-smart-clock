
# ESP32 Smart Clock

![Firmware](https://img.shields.io/badge/FIRMWARE-COMPLETED-00BCD4?style=for-the-badge)
![Assembly](https://img.shields.io/badge/ASSEMBLY-PENDING-FFD700?style=for-the-badge)
![ESP32](https://img.shields.io/badge/ESP32--S3-071D35?style=for-the-badge)
![C++](https://img.shields.io/badge/C++-071D35?style=for-the-badge&logo=cplusplus)
![Arduino](https://img.shields.io/badge/ARDUINO-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![LVGL](https://img.shields.io/badge/LVGL-071D35?style=for-the-badge)

## Project Overview

The ESP32 Smart Clock is a custom engineering project combining embedded systems, electronics, IoT connectivity, firmware development and 3D enclosure design.

The project features an interactive desktop device powered by an ESP32-S3 microcontroller with a touchscreen interface.

The firmware and enclosure design have been completed. The remaining stage is physical enclosure assembly.

## Prototype photographs

## Prototype Photographs

| Touchscreen Interface | Hardware Components |
|---|---|
| ![Front view](./prototype-front.webp) | ![Rear view](./prototype-back.webp) |


Physical prototype demonstrating the touchscreen
interface, ESP32-S3 development board and LiPo
battery integration before final enclosure assembly.


## Hardware Specifications

| Component | Specification |
|---|---|
| Development Board | Waveshare ESP32-S3-Touch-LCD-2.8B |
| Microcontroller | ESP32-S3 |
| Display | 2.8-inch Touchscreen LCD |
| Flash Memory | 16 MB |
| Battery | 1200 mAh LiPo |
| Connectivity | Wi-Fi |
| Power Supply | USB / LiPo Battery |
| Enclosure | Custom 3D Design |
| Form Factor | Vertical Desktop Device |

## System Architecture

```mermaid
flowchart TD
    A[Wi-Fi and Internet] --> B[ESP32-S3 Microcontroller]
    B --> C[Embedded Firmware]
    C --> D[LVGL Graphical Interface]
    D <--> E[Touchscreen Display]
    C --> F[Clock and Alarm Logic]
    C --> G[Time Synchronisation]
    H[Power Supply] --> B
```

## Technologies Used

### Software and Firmware

- C++
- Arduino Framework
- Arduino IDE
- LVGL Graphics Library
- Embedded Programming

### Networking and IoT

- Wi-Fi Connectivity
- Network Time Protocol (NTP)
- Internet-Based Data Retrieval
- IoT Device Integration

### Hardware and Mechanical Design

- ESP32-S3 Microcontroller
- Touchscreen Integration
- LiPo Battery Integration
- Custom 3D Modelling
- STL File Preparation
- Rapid Prototyping

## Project Features

- Interactive touchscreen interface
- Digital clock and calendar
- Alarm functionality
- Automatic time synchronisation
- Multiple time zones
- Weather information
- Custom graphical interface
- Idle screen and photo slideshow
- Custom desktop enclosure

## Custom 3D Enclosure Design

A custom enclosure was designed specifically for the ESP32-S3 development board, touchscreen display and LiPo battery.

The design provides a compact vertical desktop form factor, with dedicated positioning for the electronic components.

### Enclosure Components

| Component | Purpose |
|---|---|
| Front Shell | Display mounting and front protection |
| Board and Battery Carrier | Internal component mounting |
| Rear Cover | Rear protection |
| Desk Stand | Vertical desktop positioning |
| Fit Test | Dimensional compatibility testing |

All enclosure components have been prepared in STL format for 3D printing.

## Engineering Challenges

- Embedded firmware development
- Touchscreen and display integration
- Graphical interface development
- Hardware compatibility
- Memory management
- Network connectivity
- Hardware troubleshooting
- Mechanical component integration

## Project Progress

- [x] Hardware selection
- [x] Firmware development
- [x] Display integration
- [x] Touchscreen functionality
- [x] Graphical interface development
- [x] Custom enclosure design
- [x] STL model preparation
- [ ] Final enclosure assembly
- [ ] Final assembled device validation

```text
esp32-smart-clock/
├── firmware/
│   └── Bunny_Clock/
│       ├── Bunny_Clock.ino
│       └── Supporting source files
├── enclosure/
│   ├── STL models
│   ├── STEP models
│   ├── Python design script
│   └── Printing documentation
├── prototype-front.webp
├── prototype-back.webp
├── PUBLICATION_NOTES.md
└── README.md
```

The repository includes embedded firmware, hardware
prototype photographs, 3D-printable enclosure models,
editable STEP models and mechanical design resources.

Personal content has been removed from the public
firmware version. The modified version has not yet
been revalidated on physical hardware.
```

## Technical Skills

- Embedded Systems Development
- Microcontroller Programming
- C++ Programming
- IoT Device Integration
- Graphical Interface Development
- Electronic Hardware Integration
- 3D Modelling
- Mechanical Prototyping
- Technical Troubleshooting
- Engineering Documentation

## Development Approach

AI tools were used to assist with technical research,
code refinement, debugging and documentation throughout
the development process.

The project combines practical hardware integration,
embedded programming, 3D design and device testing.


## Project Status

**Firmware Completed — Final Assembly Pending**

The software and mechanical design stages are complete. The remaining step is assembling the device within its custom 3D enclosure and validating the final physical prototype.
