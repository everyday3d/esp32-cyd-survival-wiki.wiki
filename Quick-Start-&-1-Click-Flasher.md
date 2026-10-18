# 🚀 Quick Start & 1-Click Web Flasher

Get your ESP32 CYD Survival Wiki running in under 5 minutes without compiling code or installing command-line tools.

---

### Step 1: Flash Firmware via Web Browser
1. Connect your Hosyond 3.5" ESP32 display to your computer using a data-capable **USB-C cable**.
2. Open **Chrome**, **Edge**, or **Opera** (browsers supporting Web Serial).
3. Navigate to **[everyday3d.github.io/esp32-cyd-survival-wiki](https://everyday3d.github.io/esp32-cyd-survival-wiki/)**.
4. Click **Connect** under **Survival Wiki (Full Firmware)**.
5. Select your board's serial port (e.g. `USB Single Serial`, `CP2102`, or `CH340`) and click **Connect**.
6. Click **Install Survival Wiki**. Flashing takes approximately 60–90 seconds.

---

### Step 2: Prepare the MicroSD Card
1. Format a microSD card (4GB to 32GB) as **FAT32** (or `MS-DOS FAT` on macOS).
2. Download the pre-built knowledge base archive **`MicroSD_Survival_Wiki_Pack_v1.0.0.zip`** from the [GitHub v1.0.0 Release](https://github.com/everyday3d/esp32-cyd-survival-wiki/releases/tag/v1.0.0).
3. Extract the contents directly to the root of the microSD card:
   ```text
   E:\ (MicroSD Root)
   ├── config.txt
   ├── data/
   │   └── search.json.gz
   ├── library/
   │   ├── field-guide/
   │   └── fm21-76/
   └── wiki/
       └── articles/
   ```
4. Safely eject the card and insert it into the CYD board's microSD slot.

---

### Step 3: Power On & Verify
1. Power the board via USB-C (5V 1A minimum recommended).
2. The TFT screen boots into the **Survival Wiki Dashboard**, displaying:
   - System status & MicroSD mount confirmation.
   - Quick Category Navigation cards.
   - Live Wi-Fi AP broadcast indicator (`SurvivalWiki`).
