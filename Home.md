# 🛡️ ESP32 CYD Survival Wiki Documentation

Welcome to the official technical documentation for the **ESP32 CYD Survival Wiki** — an offline emergency knowledge base, autonomous Wi-Fi captive portal, 1-click web flasher, and precision 3D snap-fit enclosure designed for the **Hosyond 3.5" ESP32-32E Touch Display** (`E32R35T` / `E32N35T` CYD).

---

### 📚 Documentation Index

- **[[Quick Start & 1-Click Flasher]]** — Flash firmware in 60 seconds with zero software installation.
- **[[Hardware Compatibility & Pinout]]** — Full board specifications, SPI buses, and pin mapping.
- **[[MicroSD Setup & Article Library]]** — FAT32 formatting, directory structure, and adding custom articles.
- **[[Captive Portal & Mobile Access]]** — Connecting devices to the standalone off-grid Wi-Fi hotspot.
- **[[3D Printed Case & Assembly]]** — Slicer settings, support-free printing, and snap-fit case installation.
- **[[Firmware Architecture & PlatformIO]]** — Compiling from source, memory partitioning, and debug flags.
- **[[US Army FM 21-76 Field Manual]]** — Integrating the 233-page survival manual.

---

### ⚡ At a Glance
| Feature | Specification |
| :--- | :--- |
| **Target Board** | Hosyond 3.5" ESP32-32E Touchscreen (Amazon ASIN `B0D93MBWC2`) |
| **Display Controller** | ILI9488 480×320 16-bit SPI |
| **Touch Controller** | XPT2046 SPI Resistive Touch (FT6336U compatible) |
| **Storage** | MicroSD SPI (FAT32, supports 4GB–32GB) |
| **Wireless AP** | Autonomous 802.11b/g/n SoftAP (`SurvivalWiki`, IP `192.168.4.1`) |
| **Firmware Tool** | Web Serial 1-Click Flasher on GitHub Pages |
