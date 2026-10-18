# 📶 Captive Portal & Mobile Access

The ESP32 CYD Survival Wiki acts as an autonomous off-grid server, allowing nearby smartphones, tablets, and computers to access the full knowledge base over Wi-Fi.

---

### 📱 Connecting to the Hotspot
1. Ensure the CYD board is powered on with the microSD card inserted.
2. Open the Wi-Fi settings on your phone, tablet, or laptop.
3. Connect to the open Wi-Fi network:
   - **SSID**: `SurvivalWiki`
   - **Password**: *(None / Open)*
4. The captive portal detection will automatically trigger the login prompt:
   - On **iOS / iPadOS**: A portal screen pops up instantly with the Wiki interface.
   - On **Android**: A notification saying *"Sign in to Wi-Fi network"* appears; tap to open.
   - On **Windows / macOS**: The browser will automatically open to `http://192.168.4.1/`.

---

### 🔍 Mobile Web App Features
- **Instant Search**: Client-side indexed search returns instantaneous article recommendations as you type.
- **Responsive Layout**: Reads comfortably on small smartphone displays or large tablet screens.
- **Zero Internet Requirement**: 100% self-hosted from the ESP32 internal web server and MicroSD card.
