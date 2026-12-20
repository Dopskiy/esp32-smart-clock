
<div align="center">

# ESP32 SMART CLOCK

### Embedded Systems · IoT · Hardware Engineering

![ESP32](https://img.shields.io/badge/ESP32--S3-071D35?style=for-the-badge&logo=espressif&logoColor=white)
![C++](https://img.shields.io/badge/C++-071D35?style=for-the-badge&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00BCD4?style=for-the-badge&logo=arduino&logoColor=white)
![LVGL](https://img.shields.io/badge/LVGL-00BCD4?style=for-the-badge)
![IoT](https://img.shields.io/badge/IoT-FFD700?style=for-the-badge)
![3D Design](https://img.shields.io/badge/3D_DESIGN-FFD700?style=for-the-badge)

![Firmware](https://img.shields.io/badge/FIRMWARE-COMPLETED-00BCD4?style=flat-square)
![Assembly](https://img.shields.io/badge/ASSEMBLY-PENDING-FFD700?style=flat-square)

An embedded engineering project combining firmware development,
electronics, wireless connectivity and custom mechanical design.

</div>

---

## Project Overview

ESP32 Smart Clock is an independent engineering project
developed around the Waveshare ESP32-S3-Touch-LCD-2.8B
development board.

The project combines embedded C++ programming, touchscreen
interface development, wireless communication, hardware
integration and custom 3D enclosure design.

The device provides clock, calendar, alarm, weather,
multiple time zone and photo gallery functionality
through an interactive graphical interface.

The original firmware development is completed.
Final enclosure assembly and hardware validation remain pending.

---

## Project Objectives

- Develop a functional embedded touchscreen device.
- Implement an interactive graphical user interface.
- Integrate wireless connectivity and time synchronisation.
- Develop multiple applications within a single firmware.
- Integrate display, touchscreen and storage components.
- Design a custom 3D-printable enclosure.
- Develop practical hardware troubleshooting skills.
- Document the firmware and mechanical design resources.

---

## Prototype Photographs

| Touchscreen Interface | Hardware Components |
|---|---|
| ![Front view](./prototype-front.webp) | ![Rear view](./prototype-back.webp) |

The photographs show the physical development prototype
before final enclosure assembly.

---

## Hardware Specifications

| Component | Specification |
|---|---|
| Development Board | Waveshare ESP32-S3-Touch-LCD-2.8B |
| Microcontroller | ESP32-S3 |
| Display | 2.8-inch touchscreen |
| Flash Memory | 16 MB |
| Connectivity | Wi-Fi |
| Battery | 1200 mAh LiPo |
| Programming Interface | USB |
| External Storage | Optional microSD card |
| Enclosure | Custom 3D-printable design |

---

## Technologies

### Embedded Programming

![C++](https://img.shields.io/badge/C++-071D35?style=flat-square&logo=cplusplus&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-071D35?style=flat-square&logo=arduino&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32--S3-071D35?style=flat-square)

### Graphical Interface

![LVGL](https://img.shields.io/badge/LVGL-00BCD4?style=flat-square)
![Touchscreen](https://img.shields.io/badge/Touchscreen-00BCD4?style=flat-square)
![GUI](https://img.shields.io/badge/GUI_Development-00BCD4?style=flat-square)

### Connectivity

![WiFi](https://img.shields.io/badge/Wi--Fi-071D35?style=flat-square)
![NTP](https://img.shields.io/badge/NTP-071D35?style=flat-square)
![IoT](https://img.shields.io/badge/IoT-071D35?style=flat-square)
![HTTP](https://img.shields.io/badge/HTTP-071D35?style=flat-square)

### Mechanical Design

![Python](https://img.shields.io/badge/Python-FFD700?style=flat-square&logo=python&logoColor=black)
![STL](https://img.shields.io/badge/STL-FFD700?style=flat-square)
![STEP](https://img.shields.io/badge/STEP-FFD700?style=flat-square)
![3D Printing](https://img.shields.io/badge/3D_Printing-FFD700?style=flat-square)

---

## Key Features

| Feature | Description |
|---|---|
| Digital Clock | Interactive time display |
| Calendar | Date and calendar information |
| Alarm | Configurable alarm functionality |
| Timer | Integrated timer functionality |
| World Clock | Multiple time zone support |
| NTP | Automatic network-based time synchronisation |
| Weather | Weather information through browser-assisted updates |
| Photo Gallery | Image display using external storage |
| Touchscreen | Interactive graphical navigation |
| Settings | Device configuration and preferences |
| Custom Enclosure | Dedicated 3D-printable mechanical design |

---

## System Architecture

The following diagram represents the intended logical
architecture of the device.

```mermaid
flowchart TD

    A[Touchscreen Interface] --> B[LVGL Graphical Interface]

    B --> C[C++ Application Firmware]

    C --> D[ESP32-S3 Microcontroller]

    D --> E[Wi-Fi Connectivity]
    D --> F[Display Driver]
    D --> G[Touchscreen Driver]
    D --> H[RTC]
    D --> I[MicroSD Storage]

    E --> J[NTP Time Synchronisation]
    E --> K[Local Browser Interface]

    K --> L[Browser-Assisted Weather Updates]

    M[USB / LiPo Power] --> D

    style A fill:#071D35,color:#ffffff,stroke:#00BCD4
    style B fill:#071D35,color:#ffffff,stroke:#00BCD4
    style C fill:#071D35,color:#ffffff,stroke:#00BCD4
    style D fill:#071D35,color:#ffffff,stroke:#FFD700
```

---

## Firmware Development

The device firmware is developed using C++ and the
Arduino framework.

LVGL provides the graphical interface and interactive
application screens.

### Firmware Components

- Graphical user interface.
- Touchscreen input handling.
- Display initialisation.
- Wi-Fi connectivity.
- NTP time synchronisation.
- Clock and calendar functionality.
- Alarm and timer functionality.
- Multiple time zone support.
- Weather information handling.
- Photo gallery functionality.
- Device configuration.

The firmware directory contains the Arduino sketch
and supporting hardware driver source files.

---

## Network Connectivity

The ESP32 uses Wi-Fi connectivity to support
network-dependent device functionality.

### Network Features

- Wireless network connection.
- NTP-based time synchronisation.
- Local browser-based device interaction.
- Browser-assisted weather information updates.

### Security Considerations

The local browser interface uses HTTP rather than HTTPS.

The device should therefore be operated on a trusted
private network and should not be directly exposed
to the public internet.

Personal network credentials, private images and
other sensitive information should not be included
in publicly distributed firmware.

The project is an embedded prototype rather than
a production-hardened IoT device.

---

## Custom 3D Enclosure

A dedicated mechanical enclosure was designed
for the development board and battery.

The enclosure is intended to provide component
protection, internal organisation and desktop
placement.

### Enclosure Components

| Component | Purpose |
|---|---|
| Front Shell | Display and front panel housing |
| Board Battery Carrier | Internal component support |
| Rear Cover | Rear enclosure protection |
| Desk Stand | Vertical desktop placement |
| Optional Fit Test | Mechanical fit verification |

### Mechanical Design Resources

- Five STL models for 3D printing.
- Six editable STEP models.
- Python-based design resources.
- Printing and assembly documentation.

The enclosure models are available in the
`enclosure/` directory.

Final physical assembly remains pending.

---

## Engineering Challenges

### Hardware Integration

Integrating the display, touchscreen, microcontroller,
storage and power components into a single device.

### Graphical Interface

Developing multiple application screens and
maintaining consistent touchscreen navigation.

### Wireless Connectivity

Integrating Wi-Fi connectivity and network-based
time synchronisation within the embedded firmware.

### Memory Management

Managing graphical resources, application functionality
and firmware configuration within the available
embedded system resources.

### Mechanical Design

Designing an enclosure that accommodates the development
board, battery, display and required connections.

### Hardware Troubleshooting

Investigating power delivery, device behaviour,
component compatibility and firmware configuration.

---

## Repository Structure

```text
esp32-smart-clock/
├── firmware/
│   └── Bunny_Clock/
│       ├── Bunny_Clock.ino
│       └── Supporting source files
├── enclosure/
│   ├── STL models
│   ├── STEP models
│   ├── Python design resources
│   └── Printing documentation
├── prototype-front.webp
├── prototype-back.webp
├── PUBLICATION_NOTES.md
└── README.md
```

The repository contains embedded firmware, hardware
prototype photographs, mechanical design models
and supporting documentation.

Personal content has been removed from the public
firmware version.

---

## Build & Installation

### Hardware Requirements

| Component | Specification |
|---|---|
| Development Board | Waveshare ESP32-S3-Touch-LCD-2.8B |
| Microcontroller | ESP32-S3 |
| Display | 2.8-inch touchscreen |
| Flash Memory | 16 MB |
| Battery | 1200 mAh LiPo |
| USB Cable | Data transfer and programming |
| MicroSD Card | Optional, FAT32 formatted |

### Software Requirements

- Arduino IDE.
- ESP32 Arduino Board Support Package.
- LVGL version 8.3.10.
- Compatible `lv_conf.h` configuration file.
- Integrated ESP32 Wi-Fi and system libraries.

The firmware directory contains supporting display,
touchscreen, RTC and storage driver source files.

### Arduino IDE Configuration

| Setting | Configuration |
|---|---|
| Board | Compatible ESP32-S3 target |
| Flash Size | 16 MB |
| PSRAM | OPI PSRAM |
| Application Partition | 3 MB |
| LVGL Version | 8.3.10 |
| LV_COLOR_DEPTH | 16 |
| Erase All Flash | Disabled |

The original ESP32 Arduino Core version and complete
board configuration have not been recorded.

These settings are a starting configuration and
must be checked against the installed board package
and official Waveshare documentation.

### Installation Instructions

1. Download or clone this repository.

2. Open the Arduino sketch:

   `firmware/Bunny_Clock/Bunny_Clock.ino`

3. Install the ESP32 board support package
   through Arduino IDE.

4. Install LVGL version 8.3.10.

5. Configure a compatible `lv_conf.h` file
   with a colour depth of 16 bits.

6. Apply the appropriate ESP32-S3 board settings.

7. Connect the development board using
   a USB data cable.

8. Select the appropriate serial port.

9. Click Verify to compile the firmware.

10. Resolve any dependency or configuration errors.

11. Click Upload to flash the firmware.

12. Restart the device and verify its functionality.

### Initial Device Setup

After successfully uploading the firmware:

- Configure Wi-Fi through the device settings.
- Synchronise the device clock.
- Select the preferred time zone.
- Configure alarms and display preferences.
- Insert a FAT32-formatted microSD card if the
  photo gallery functionality is required.

Weather information is retrieved through the
connected phone or computer browser rather than
directly by the ESP32.

Use the local browser interface only on a trusted
private network.

### Hardware Validation Checklist

The following checklist is intended for validation
of the public firmware and final assembled device.

- [ ] Firmware compiles successfully.
- [ ] Firmware uploads successfully.
- [ ] Display initialises correctly.
- [ ] Touchscreen responds accurately.
- [ ] Wi-Fi connectivity works.
- [ ] NTP time synchronisation works.
- [ ] London and Beijing clocks display correctly.
- [ ] Alarm and timer functionality works.
- [ ] Weather information updates correctly.
- [ ] MicroSD photo gallery works.
- [ ] RTC time retention is verified.
- [ ] Independent battery operation is verified.
- [ ] Custom enclosure assembly is completed.

### Build Validation Status

The original firmware development is completed.

Personal content has been removed from the public
repository version. This modified version has not
yet been compiled or revalidated on physical hardware.

The external Arduino ESP32 Core, LVGL library and
compatible `lv_conf.h` configuration must be provided
by the development environment.

### Official Hardware Documentation

[Waveshare ESP32-S3-Touch-LCD-2.8B](https://docs.waveshare.com/ESP32-S3-Touch-LCD-2.8B)

---

## Development Approach

AI tools were used to assist with technical research,
code refinement, debugging and documentation throughout
the development process.

The project combines practical hardware integration,
embedded programming, 3D design and device testing.

---

## Technical Skills Demonstrated

- Embedded systems development.
- C++ programming.
- Arduino firmware development.
- Graphical user interface development.
- Touchscreen integration.
- Wireless network connectivity.
- IoT fundamentals.
- Network-based time synchronisation.
- Hardware integration.
- Technical troubleshooting.
- Mechanical design.
- 3D-printable enclosure development.
- Technical documentation.
- GitHub project management.

---

## Project Progress

| Development Stage | Status |
|---|---|
| Hardware selection | Completed |
| Original firmware development | Completed |
| Graphical interface implementation | Completed |
| Clock and calendar implementation | Completed |
| Wireless connectivity implementation | Completed |
| Mechanical enclosure design | Completed |
| STL and STEP model preparation | Completed |
| Physical development prototype | Completed |
| Public repository preparation | Completed |
| Technical documentation | Completed |
| Public firmware compilation | Pending |
| Independent battery validation | Pending |
| Final enclosure assembly | Pending |
| Final integrated hardware validation | Pending |

---

## Current Project Status

![Firmware](https://img.shields.io/badge/FIRMWARE-COMPLETED-00BCD4?style=for-the-badge)
![Assembly](https://img.shields.io/badge/ASSEMBLY-PENDING-FFD700?style=for-the-badge)

The original firmware and mechanical enclosure design
have been completed.

The remaining development work focuses on final physical
assembly, battery operation and validation of the
public firmware version.

---

<div align="center">

### Embedded Systems · IoT · Engineering

[![Portfolio](https://img.shields.io/badge/PORTFOLIO-071D35?style=for-the-badge&logo=googlechrome&logoColor=white)](https://dopskiy.github.io/)
[![GitHub](https://img.shields.io/badge/GITHUB-071D35?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dopskiy)
[![LinkedIn](https://img.shields.io/badge/LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/pavlo-voropaiev/)

*Building practical engineering skills through real projects.*

</div>
