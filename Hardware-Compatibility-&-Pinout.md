# 🔌 Hardware Compatibility & Pinout

This project is tailored specifically for the **Hosyond 3.5" ESP32-32E Touchscreen Display** module (QDtech / LCDWiki `E32R35T` Resistive Touch / `E32N35T` CYD).

---

### 📐 Pin Assignment Table

| Function | ESP32 GPIO | Description |
| :--- | :--- | :--- |
| **TFT_MISO** | GPIO 12 | ILI9488 Master In Slave Out |
| **TFT_MOSI** | GPIO 13 | ILI9488 Master Out Slave In |
| **TFT_SCLK** | GPIO 14 | ILI9488 Clock Line |
| **TFT_CS** | GPIO 15 | ILI9488 Chip Select (Active Low) |
| **TFT_DC** | GPIO 2 | ILI9488 Data/Command Select |
| **TFT_RST** | GPIO -1 | Hardware Reset (Tied to EN) |
| **TFT_BL** | GPIO 27 | Backlight PWM control |
| **TOUCH_CS** | GPIO 33 | XPT2046 Touch Chip Select |
| **TOUCH_IRQ** | GPIO 36 | Touch Interrupt (Sensor VP) |
| **SD_CS** | GPIO 5 | MicroSD SPI Chip Select |
| **SD_MOSI** | GPIO 23 | MicroSD SPI MOSI |
| **SD_MISO** | GPIO 19 | MicroSD SPI MISO |
| **SD_SCK** | GPIO 18 | MicroSD SPI Clock |

---

### ⚠️ Power Requirements
- **Operating Voltage**: 5.0V via USB-C or 5V/GND headers.
- **Operating Current**: Peak draw is ~250mA–380mA with Wi-Fi AP active and backlight at 100%.
- **Battery Operation**: Can be powered via any standard USB-C power bank or a 3.7V LiPo with a 5V boost step-up converter.
