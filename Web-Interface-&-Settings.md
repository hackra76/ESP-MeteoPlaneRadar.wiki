# Web Interface & Settings

**ESP-MeteoPlaneRadar** embeds a responsive web server (`ESPAsyncWebServer` / asynchronous HTTP engine) accessible from any smartphone, tablet, or PC on your local network.

---

## 🌐 Accessing the Web Dashboard

Open any web browser on a device connected to the same Wi-Fi network and navigate to:
```text
http://meteoplaneradar.local
```
*(Or navigate to the device's IP address directly, e.g. `http://192.168.1.145`)*

---

## 🎛️ Dashboard Sections

### 1. 📍 Location & Coordinates
- **Home Latitude & Longitude**: Your home or observation point coordinates (e.g. `49.1234`, `21.5678`). All range circles, tactical maps, and radar tiles are centered on this point.
- **Auto GeoIP Lookup**: Tap the *Locate Me* button to automatically detect your approximate coordinates based on your public IP.
- **Location Name**: An optional custom label displayed on the status bar (e.g., *Bratislava*, *Prague*, *Hertník*).

### 2. ✈️ Aircraft Radar Settings
- **Default Range / Zoom**: Choose the initial radius on boot (e.g., 25 km, 50 km, 100 km, 250 km).
- **Minimum & Maximum Altitude Filter**: Filter out high-altitude overflights (e.g. above 10,000 m) if you only wish to track local airport traffic, or vice versa.
- **Units of Measurement**:
  - **Metric**: Altitude in meters, speed in km/h.
  - **Aviation / Imperial**: Altitude in feet (`ft`), speed in knots (`kts`).
- **Planespotting Photo Modal**:
  - Enable/disable automatic photo fetching from Planespotters.net.
  - **Auto-Close Timer**: Configure how many seconds (e.g. 5–60 seconds, default 10s) the photo modal stays on screen before closing automatically.

### 3. 🌧️ Weather Radar Settings
- **Primary Radar Provider**: Select between **SHMÚ** (Slovakia), **RainViewer** (Global), or **ČHMÚ** (Czechia).
- **Radar Animation Speed**: Set frame loop delay (100 ms to 1000 ms).
- **RainViewer Layer Type**: Choose between Radar precipitation or Infrared Satellite cloud imagery.

### 4. 🖥️ Screen Manager & Display
- **Enabled Screen Toggles**: You can enable or disable any of the 5 screens:
  - `Clock & Astro`
  - `Planes Compass`
  - `Meteoradar`
  - `Tactical Map`
  - `Weather Forecast`
- **Backlight Brightness**: Set daytime display brightness (10% to 100%).
- **Night Mode**: Automatically dim the screen between specified hours (e.g., 23:00 to 06:00) to a gentle low-light level.

### 5. 🔄 System, Wi-Fi & OTA Firmware Update
- **Wi-Fi Manager**: Scan for nearby Wi-Fi networks and change credentials without opening SoftAP mode.
- **Firmware Update (OTA)**: Upload pre-compiled `MeteoPlaneRadar-vX.Y.Z-ota.bin` directly through the web browser.
- **Reboot & Factory Reset**: Safely restart the ESP32-S3 or wipe settings back to factory defaults.

---

## 🔌 REST API Reference

The device exposes an open JSON REST API for home automation integration (e.g., Home Assistant, Node-RED, or custom scripts):

### 1. `GET /api/status`
Returns real-time operational diagnostics and telemetry.

**Sample Response**:
```json
{
  "version": "1.5.8",
  "uptime_sec": 3840,
  "wifi": {
    "connected": true,
    "ssid": "MyHomeNetwork",
    "ip": "192.168.1.145",
    "rssi": -58
  },
  "memory": {
    "free_heap": 218430,
    "free_psram": 6841200
  },
  "radar": {
    "tracked_aircraft": 142,
    "provider": "SHMU",
    "active_screen": "tactical",
    "range_km": 250
  }
}
```

### 2. `GET /api/config`
Retrieves current device configuration in JSON format.

### 3. `POST /api/config`
Updates configuration parameters. Body format: `application/json`.

### 4. `POST /api/restart`
Triggers an immediate software reboot.
