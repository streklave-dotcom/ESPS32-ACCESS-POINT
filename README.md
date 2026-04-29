# ESPS32-ACCESS-POINT
 ESP32-CAM: WiFi Access Point Implementation
## 📝 Project Overview
The goal of this project was to convert the standard **ESP32-CAM Video Streaming Server** from a Station (STA) client—which requires a home router—into a standalone **Access Point (AP)**. This allows the camera to broadcast its own WiFi network, enabling direct connection in remote areas or for mobile setups.
## 🌐 Network Architecture Shift
In this project, I moved away from the standard infrastructure mode to a localized setup:
 * **Before (Station Mode):** ESP32 ➔ Router ➔ Smartphone.
 * **After (Access Point Mode):** ESP32 (as Router) ➔ Smartphone.
## 🛠️ Implementation Details
### Code Modification
I replaced the standard connection logic with the softAP method. This change ensures the ESP32 doesn't wait for a router to assign it an IP address.
```cpp
// Defined at the top of the sketch
const char* ssid = "ESP32-CAM-AP";
const char* password = "password123";

void setup() {
  // Initializing the Access Point
  WiFi.softAP(ssid, password);
  
  // Displaying the internal IP for the web server
  Serial.print("AP IP Address: ");
  Serial.println(WiFi.softAPIP()); 
}

```
## ⚠️ Challenges & Resolutions
### 1. The "Invisible" Network
**Issue:** After uploading, no WiFi network appeared on my phone.
**Problem:** The code was still waiting for a router connection because I hadn't removed the while (WiFi.status() != WL_CONNECTED) loop.
**Solution:** Removed the connection-check loop, allowing the code to proceed immediately to starting the Access Point.
### 2. Camera Probe Failure (Error 0x106)
**Issue:** Serial Monitor reported Camera init failed with error 0x106.
**Problem:** The pin definitions in the software did not match the physical AI-Thinker hardware. It was incorrectly set to ESP_EYE.
**Solution:** I navigated to board_config.h and swapped the #define statements to activate the **AI_THINKER** profile, correctly mapping the camera pins.
### 3. I2C Hardware Timeout (0xffffffff)
**Issue:** Even with the correct code, the camera wouldn't start.
**Problem:** Physical communication failure between the ESP32 chip and the camera sensor.
**Solution:** Hard-resetting the board and physically reseating the **FPC ribbon cable**. These modules are sensitive to vibration and often require the cable to be re-locked to ensure a solid data connection.
## 🚀 How to Connect
 1. **Search:** Open WiFi settings on your device and find **"ESP32-CAM-AP"**.
 2. **IP Address:** Open a browser and go to **http://192.168.4.1**.
 3. **Stream:** Press **"Start Stream"** to begin the live feed.

