# Web Interface & Settings

**ESP-MeteoPlaneRadar** embeds a high-craft **Tactile Field Instrument** web management portal accessible from any smartphone, tablet, or PC on your local network.

In **v3.4.0**, the web interface was completely redesigned according to the aesthetic principles of **Braun, Teenage Engineering, and Swiss Architectural Grids**:
- **Matte Industrial Palette**: Grounded in deep matte carbon (`#121211`), milled chassis plate (`#171716`), structural hairlines (`#2A2A28`), and off-white primary ink (`#F4F3EF`), with strictly rationed functional accents: International Signal Orange (`#FF4F00`) and Phosphor Green (`#00D062`).
- **Exposed Swiss Grid**: `1px solid` visible dividing hairlines with `gap: 0` and corner crosshairs (`+`) at junctions.
- **Strict Tabular Monospace Readouts**: Tabular typography (`JetBrains Mono`, `tabular-nums`) with extreme scale contrast (`10px` uppercase tracked labels vs raw `42px` hero numbers).
- **Tactile Laboratory Controls**: Segmented mechanical rocker switches, rotary SVG arc gauges with calibrated tick marks, and phosphor LED matrix status diodes.
- **Standalone Instrument Simulator (`portal.html`)**: Interactive real-time 480×480 CRT radar scope with sweeping beam, phosphor decay, and aircraft telemetry blips.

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
- **Home Latitude & Longitude**: Your home or observation point coordinates (e.g. `48.1486`, `17.1077`). All range circles, tactical maps, and radar tiles are centered on this point.
- **Auto GeoIP Lookup**: Tap the *Locate Me* button to automatically detect your approximate coordinates based on your public IP.
- **Geocoding Search**: Search cities or addresses by name to populate coordinates.
- **Location Name**: An optional custom label displayed on the status bar (e.g., *Bratislava*, *Prague*, *Košice*).

### 2. ✈️ Aircraft Radar Settings
- **ADS-B Data Provider**: Select between **adsb.fi** and **adsb.lol**.
- **Default Range / Zoom**: Choose the initial radius on boot (e.g., 14 km, 25 km, 50 km, 100 km, 200 km).
- **Target Blip Styling**: Choose between **Glass Cockpit Aerodynamic Vector Chevrons** (with combat jet double-chevrons) and classic **Aircraft Silhouettes**.
- **Map Provider**: Switch between offline Vector European borders & cities (**EuBorder**), **Esri World Dark Gray Canvas**, or **OpenStreetMap Standard**.
- **Minimum & Maximum Altitude Filter**: Filter out high-altitude overflights if you only wish to track local airport traffic, or vice versa.
- **Units of Measurement**:
  - **Metric**: Altitude in meters, speed in km/h.
  - **Aviation / Imperial**: Altitude in feet (`ft`), speed in knots (`kts`).
- **Planespotting Photo Modal**:
  - Enable/disable automatic photo fetching from Planespotters.net.
  - **Auto-Close Timer**: Configure how many seconds (e.g. 5–60 seconds, default 10s) the photo modal stays on screen before closing automatically.

### 3. 🌧️ Weather Radar Settings
- **Primary Radar Provider**: Select between **SHMÚ** (Slovakia), **RainViewer** (Global composite), or **ČHMÚ** (Czechia).
- **Radar Animation Speed**: Set frame loop delay (100 ms to 1000 ms).
- **RainViewer Layer Type**: Choose between Radar precipitation or Infrared Satellite cloud imagery.

### 4. 🖥️ Screen Manager & Sequence Order
- **Custom Screen Sequence & Rotation Order Manager (v3.5.0)**:
  - Full drag-and-drop & mechanical `▲`/`▼` step button reordering matrix (`#scrOrderList`) located in Common Settings (`tCommon`).
  - Seamless desktop drag-and-drop with real-time drop guides paired with single-tap precision mechanical step buttons for mobile/tablet browsers.
  - Custom sequence `s_scrOrder[SCREEN_N]` persisted in ESP32 non-volatile storage (NVS key `scrOrd`).
  - Controls physical touchscreen swipe sequence (`UI_SwitchScreenStep`), auto-rotation cycle order (`UI_AutoRotate_Tick`), and web quick control buttons (`#scrBtns`).
  - Instant debounced auto-save via `POST /api/config` and one-click factory sequence reset button.
- **Enabled Screen Toggles**: You can enable or disable any of the 12 main screens in the rotation sequence:
  - `0`: Clock & Astro (Luxury Astronomical Chronograph)
  - `1`: Planes Radar (Glass Cockpit ADS-B)
  - `2`: Meteoradar (Precipitation Composite)
  - `3`: Tactical Radar (Combined Weather + Flights)
  - `4`: Tactical Sonar (CRT Phosphor Sweep & Waterfall)
  - `5`: Weather Forecast (Hourly & 3-Day Outlook)
  - `6`: Financial Markets & Crypto (Tickers & Candlesticks)
  - `7`: ISS Orbit Tracker (3D Space Command)
  - `8`: YouTube Channel Analytics
  - `9`: Klipper 3D Printer (Live Telemetry HUD)
  - `10`: Info & Daily Airspace Statistics
  - `11`: Settings & Diagnostics
- **Backlight Brightness**: Set daytime display brightness (10% to 100%) and nighttime brightness (5% to 100%).
- **Astronomical Solar Day/Night Mode**:
  - **Automatic Solar Switching**: Automatically transitions between Day and Night brightness according to real-time sun position (NOAA astronomical equation based on station latitude and longitude). Operates completely offline.
  - **Offset Control**: Fine-tune solar sunrise/sunset transition time by ±120 minutes.
  - **Ultra Night Mode**: Deep-red sleep monochrome rendering at minimum brightness (2%) with temporary 15-second wake on screen touch or IMU double-tap.
  - **Night Clock Only**: When enabled, the display remains exclusively locked to the Clock face during nighttime hours.

### 4b. ⏱️ Clock & Dial Complications Configuration (v3.6.0)
- **Upper Complication (Top Sub-Dial Aperture, $r=48$, $y=96$)**: Choose from 7 modular complication engines:
  - `0`: 🌕 **3D Photorealistic Moon Phase**
  - `1`: 📈 **Temperature Trend (24h Sparkline)**
  - `2`: ⛅ **Current Weather & Condition Icon**
  - `3`: ✈️ **Aircraft Count within 10 km**
  - `4`: ▶️ **YouTube Subscribers Count**
  - `5`: 📊 **Primary Market Ticker**
  - `6`: 🖨️ **Klipper 3D Printer Progress**
- **Lower Complication (Bottom Sub-Dial Aperture, $r=56$, $y=356$)**: Independently configurable across all 7 complication engines.
- **Interactive Touch Routing**: Tapping any complication on the physical screen instantly jumps directly to its corresponding full screen.
- **Show Date Toggle**: Enable or disable the date text banner between the top subdial and central time digits.

### 5. 📈 Markets & Crypto Configuration
- **Up to 8 Custom Asset Slots**: Define up to 8 custom tickers with real-time price parsing from Yahoo Finance v8.
- **Preset Buttons**: Quick 1-click presets for European ETFs (Amundi MSCI World `CW8.PA`, Stoxx Europe 600 `EXSA.DE`), Global indices (`^GSPC`, `^IXIC`), Commodities (Gold `GC=F`, Crude Oil `CL=F`), Cryptocurrencies (`BTC-USD`, `ETH-USD`), and Tech Equities.
- **Chart Modes**: Sparkline price curves and candlestick charts.
- **Live Display Trigger**: Instantly switch the active physical screen to the Markets screen.

### 6. ▶️ YouTube Channel Configuration
- **API Key**: Enter your free Google Cloud YouTube Data API v3 key (`AIzaSy...`).
- **Channel Identifier**: Specify either your channel handle (e.g., `@CuriousCatFPV`) or 24-character Channel ID (`UC...`).
- **Live Display Trigger**: Jump directly to the YouTube screen with one click.

### 7. 🛰️ ISS Orbit Tracker Telemetry
- **Live SSA Telemetry**: Lat/Lon sub-satellite point, altitude, ground speed, distance from station to observer, azimuth bearing, and elevation angle.
- **Pass ETA & Peak Elevation**: Countdown timer to next visible line-of-sight pass and maximum predicted elevation angle.
- **Overhead Acoustic Alert Switch**: Toggle sonar ping alert when ISS passes into visible range.
- **Live Display Trigger**: Instantly switch the active physical screen to the ISS screen.

### 8. 🖨️ Klipper 3D Printer Settings
- **Host / IP**: Hostname or IP address of your Klipper/Moonraker host (e.g., `192.168.1.150` or `voron.local`). Automatic mDNS hostname resolution supported.
- **Port**: HTTP API port for Moonraker (default: `7125` or `80`).
- **Printer Name**: Custom friendly name displayed on the HUD header (e.g., `VORON 2.4`, `Ender 3 V3`).
- **API Key**: Optional Moonraker authorization key if API key authentication is enabled.
- **Live Display Trigger**: One-click button to jump directly to Screen 9 on the physical device (`POST /api/screen {"index": 9}`).

### 9. 🌋 Disaster Warning & Earthquake Settings
- **Minimum Magnitude Threshold**: Select minimum triggering magnitude (e.g. M 4.0+, 5.0+, 6.0+) to suppress minor tremors.
- **Geofenced Range Perimeter**: Restrict alerts to a chosen geographic radius (Worldwide, 100 km, 250 km, 500 km, 1000 km, 2500 km, 5000 km) to prevent alerts for irrelevant distant seismic events.
- **Hardware Onboard Seismometer**: Enable or disable local physical ground tremor detection via the onboard QMI8658 6-axis IMU accelerometer.
- **Adaptive Test Alert Button**: Instantly trigger a simulated emergency alert with acoustic siren and HUD banner on the device. Automatically scales simulated event distance to match your configured perimeter.

### 10. 🔊 Acoustic Alerts & Buzzer
- **Master Switch**: Enable or disable onboard active buzzer globally.
- **Alert Types**: Individual switches for Emergency squawks (`7500`/`7600`/`7700`), Watchlist flight entry, Overhead aircraft, ISS pass alert, Approaching precipitation alerts, Sonar ping on target contact, Hourly chime, and Touch clicks.
- **Night Mute**: Automatically silences all buzzer sounds during configured night hours.
- **Test Buttons**: Audition standard alert beep or tactical sonar ping directly from the web interface.

### 11. 📸 Screen Capture & Virtual Mirror
- **Instant Live Snapshot**: Reads the active physical framebuffer directly from the ST7701 display controller.
- **One-Click BMP Download**: Converts RGB565 memory into a standardized, uncompressed 24-bit BMP image (`screenshot.bmp`) without restarting or interrupting operation.
- **Virtual Device Mirror**: Interactive on-screen mirror of the physical round display with mouse touch emulation and remote button controls.

### 12. 🐾 DigiCat Companion & Gemini Live Configuration
- **Dedicated Companion**: DigiCat is the dedicated virtual companion and tactical airfield co-pilot, featuring 247 frames across 38 animation sequences and Aero-Cat co-pilot mode.
- **Google Gemini API Key**: Enter your free Google AI Studio Gemini API key to enable dynamic, context-aware AI thoughts reacting to live airspace and weather.
- **Dynamic Flash Discovery**: Automatic model discovery and fallback across Google Gemini Flash API endpoints (`gemini-2.5-flash`, `gemini-3-flash-preview`).
- **Remote Display Trigger**: Pull up or dismiss the DigiCat Drawer on the physical screen remotely (`POST /api/pet/toggle`).

### 13. 🔄 System, Wi-Fi & OTA Firmware Update
- **Wi-Fi Manager**: Scan for nearby Wi-Fi networks and modify credentials without opening SoftAP mode.
- **Live Serial Monitor**: 64 KB PSRAM ring buffer streaming live firmware serial logs directly in your browser.
- **Firmware Update (GitHub OTA)**: Check for new GitHub releases and flash automatically over Wi-Fi, or upload custom binaries manually.
- **Settings Backup & Restore**: Export settings to JSON (`meteoplaneradar.json`) and import backups with one click.
- **Reboot & Factory Reset**: Safely restart the ESP32-S3 or wipe settings back to factory defaults.

---

## 🔌 REST API Reference

The device exposes an open JSON REST API for home automation integration (e.g., Home Assistant, Node-RED, or custom scripts):

### 1. `GET /api/status`
Returns real-time operational diagnostics, radar state, and nowcasting telemetry.

**Sample Response**:
```json
{
  "version": "3.0.0",
  "ip": "192.168.1.145",
  "ssid": "MyHomeNetwork",
  "rssi": -58,
  "uptime": "2d 04:12:30",
  "heap": 97668,
  "psram": 6841200,
  "screen": 0,
  "range": "50 km",
  "precip": "Rain in ~24m (18 km @ 45 km/h)",
  "precipStatus": 2,
  "precipType": 0,
  "precipEta": 24,
  "precipDist": 18,
  "precipSpeed": 45,
  "precipBearing": "SW"
}
```

### 2. `GET /api/screenshot.bmp`
Captures and streams the current physical display content as an uncompressed 24-bit Windows BMP image.

### 3. `POST /api/display/resync`
Forces an immediate hardware ST7701 display resynchronization (VSYNC restart), instantly clearing any raster drift without rebooting.

### 4. `POST /api/screen`
Directly jumps to or steps the displayed screen:
- Jump to specific screen index: `{"index": 4}`
- Step forward/backward: `{"step": 1}` or `{"step": -1}`

Disabled screens are safely rejected with HTTP 409 Conflict.

### 5. `POST /api/range`
Steps the active radar detection radius: `{"step": 1}` (zoom out) or `{"step": -1}` (zoom in).

### 6. `POST /api/pet/toggle`
Toggles (shows or hides) the full-screen DigiCat Pet Companion drawer on the physical display remotely.

### 7. `POST /api/stats/reset`
Resets the daily flight traffic counters and records in PSRAM.

### 8. `POST /api/buzzer/test`
Triggers an immediate test beep on the active buzzer.

### 9. `POST /api/buzzer/test_sonar`
Triggers an immediate tactical sonar ping chime (`BEEP_SONAR_PING`).

### 10. `GET /api/config`
Retrieves current device configuration in JSON format.

### 11. `POST /api/config`
Updates configuration parameters. Body format: `application/json`.

### 12. `GET /api/export`
Downloads complete device configuration as `meteoplaneradar.json`.

### 13. `POST /api/import`
Restores device configuration from uploaded JSON.

### 14. `POST /api/rtc/sync_ntp`
Forces immediate RTC synchronization with network time via NTP.

### 15. `POST /api/rtc/sync_browser`
Synchronizes the hardware RTC with browser timestamp.

### 16. `POST /api/reboot`
Triggers a safe software reboot with clean display shutdown.

### 17. `GET /api/serial/read?since=<offset>`
Streams serial logs from the 64 KB PSRAM ring buffer.
