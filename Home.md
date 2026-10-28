# Welcome to the ESP-MeteoPlaneRadar Wiki

**ESP-MeteoPlaneRadar** is an open-source, touch-operated tactical flight tracking and meteorological radar station designed specifically for the **ESP32-S3** paired with a **round 2.1-inch 480x480 IPS capacitive touch display** (Waveshare ESP32-S3-Touch-LCD-2.1 / ST7701 / CST820).

Powered by a double-buffered **LVGL 9.1 rendering pipeline** running in 8 MB Octal PSRAM, the station tracks live aircraft overhead via ADS-B networks (`adsb.fi` / `adsb.lol`), streams animated precipitation radar composites (**SHMÚ**, **RainViewer**, **ČHMÚ**), provides tactical acoustic sonar sweeps, tracks the ISS in 3D, monitors financial markets and YouTube analytics, and features an interactive **DigiCat** virtual pet flight co-pilot.

---

## 🚀 Key Highlights (v3.9.0)

| Feature | Description |
| :--- | :--- |
| **Full-System Audit Remediation, Concurrency & Bezel Geometry (v3.9.0)** | Comprehensive stability, thread-safety, and UI geometry release across 43 modules. Fixes `SerialLog` fallback heap buffer overflow, enforces `portMAX_DELAY` across all Core 0/1 mutexes (`Forecast`, `AirQuality`, `Route`, `PlaneTrail`, `PlanePhoto`, `MapTiles`, `CHMU`/`SHMU`, `PetBrain`, `DisasterAlert`), eliminates `AsyncCore` YouTube Step 1 starvation loop and interleaves `MapTiles` bursts, applies `SO_LINGER` before socket close to prevent lwIP `TIME_WAIT` exhaustion, protects `TCA9554` I2C writes and activates `DISPLAY_WD` / `FlightStats_Tick` / AP STA-retry watchdogs, restores distinct 10/14/20pt font hierarchy, adds 60ms touch release debounce, repositions `QuickControl`, Asset Picker, and Emergency HUD cards strictly within the $R=240\text{ px}$ round bezel, and hardens Web Portal authentication and OTA memory safety. |
| **YouTube Polling Throttle & Anti-Quota Hardening (v3.8.1)** | Extends YouTube active and background polling intervals to 30 minutes, preventing Google Cloud API quota exhaustion (10,000 units/day limit). Eliminates 15-second retry storms on uninitialized/failed data and 4-second complication polling loops. Adds smart cache validation on carousel screen swipes to prevent redundant API queries. |
| **DigiCat Interactive Companion Upgrades & Network Hardening (v3.8.0)** | Major interactive expansion of DigiCat: Interactive Laser Pointer Chase mode with realistic feline pounce and tracking kinematics; Fish Treat Toss mini-game with parabolic ballistic trajectory and floor bouncing physics; context-sensitive multi-zone touch petting (chin, ears, belly, tail) with custom mood reactions and purring audio; procedural ambient ecosystem with animated butterflies, birds, falling autumn leaves, and floating dust motes; typewriter animated dialogue bubble engine; and Clock screen peek-in cameo widget on the bottom bezel. In parallel, comprehensive network engine hardening: non-blocking 3-stage YouTube client with PSRAM buffering, recursive mutex cross-core sync, live background telemetry refresh for Clock complications (Klipper, YouTube, Markets, Aircraft, Weather) without requiring screen switches, active complication dispatcher prioritization, and complete elimination of mbedTLS `-76` EOF socket reset errors. |
| **Audit & Performance Optimizations (v3.7.0)** | Repository-wide concurrency hardening and algorithmic performance overhaul. Upgrades ADS-B parsing to $O(N)$ bounded min-heap top-$K$ sorting with streaming PSRAM buffers; configures `Arduino_ESP32RGBPanel` bounce buffering (`480 * 10` px) to eliminate PSRAM bus contention and screen tearing during network transfers; integrates `stb_image.h` with PSRAM custom box-filtering to properly decode Planespotters CDN progressive JPEGs without crashes; optimizes Tactical/Sonar trigonometric lookups and frame caching; downsamples ISS orbit path with bounding box culling; and introduces `WebServerPrint` chunked streaming and line-by-line `/api/screenshot.bmp` streaming to drastically reduce heap and PSRAM consumption. |
| **Configurable Dual Circular Complications & Astronomical Moon Correction (v3.6.0)** | Dual circular subdial apertures (Top: $r=48$, $y=96$; Bottom: $r=56$, $y=356$) on the Luxury Astronomical Chronograph are independently configurable across 7 modules (3D Moon Phase, 24h Temperature Trend Sparkline, Weather & Icon, ADS-B Aircraft within 10 km, YouTube Subscribers, Primary Market Ticker, and Klipper 3D Printer Progress). Dynamic luxury dial rendering in PSRAM with engraved subdial floors, ambient occlusion, and 12 gold tick marks. Direct touch jumping from each complication to its full telemetry screen. Corrected physical Moon phase lighting vector orientation for northern hemisphere waxing illumination on the right hemisphere. Automatic telemetry supervision refreshes complications on the clock screen without carousel rotation. Strict Klipper network isolation confines 3D printer queries to `SCREEN_KLIPPER_I`, completely preventing background connection attempts and network stalls on offline printers. |
| **Custom Screen Sequence & Rotation Order Manager (v3.5.0)** | Intuitive Tactile Field Instrument drag-and-drop & mechanical `▲`/`▼` step button reordering matrix (`#scrOrderList`) in Common Settings (`tCommon`). Seamless desktop drag-and-drop with real-time drop guides paired with single-tap precision mechanical step buttons for mobile/tablet browsers. Sequence array `s_scrOrder[SCREEN_N]` persisted in ESP32 non-volatile storage (NVS key `scrOrd`). Physical touchscreen swiping (`UI_SwitchScreenStep`), auto-rotation cycling (`UI_AutoRotate_Tick`), and web quick control buttons (`#scrBtns`) all traverse the exact user-configured order. Includes instant debounced auto-save and one-click factory reset button. |
| **Klipper & Moonraker 3D Printer Overhaul (v3.5.0)** | Fixed print ETA calculations using Moonraker `print_duration` vs `total_duration` vs `estimated_time` with layer progress estimation fallbacks. Fixed 3D printer screen persistence in NVS and config sync so it stays active across reboots. Added Live Current Layer / Total Layers indicator (`L X/Y`, e.g. `L 142/350`) on LCD and web portal. Enlarged XYZ coordinate readouts and homing indicators for high visibility on the round 480×480 screen. |
| **Tactile Field Instrument Industrial UI (v3.4.0)** | Overhauled embedded web portal and management dashboard based on Braun, Teenage Engineering, and Swiss Architectural Grid design language. Enforces strict Anti-Slop Ban List (zero slate blues, zero neon glow blurs, zero glassmorphic blurs, zero rounded bento cards, zero pill badges, zero generic sans fonts for numbers). Features matte carbon (`#121211`), exposed hairlines (`#2A2A28`), off-white ink (`#F4F3EF`), International Signal Orange (`#FF4F00`) and Phosphor Green (`#00D062`) functional accents, rotary SVG arc gauges, segmented mechanical rockers, phosphor LED diodes, and a standalone 480×480 CRT radar instrument simulator (`portal.html`). |
| **Klipper & Moonraker 3D Printer HUD** | Live circular 3D printer telemetry screen inspired by KNOMI and modern cyberpunk HUDs, polling Moonraker over local Wi-Fi. Features hardware-drawn vector micro-icons (isometric 3D shaded calibration cube, hotend nozzle with heater block, heated bed plate with rising heat waves, homing crosshairs, bed mesh grid, G-code document), dynamic state detection across 16 operational states (`STANDBY`, `HOMING`, `PROBING / MESH`, `HEATING`, `HEAT SOAKING`, `PRINTING`, `PAUSED`, `FILAMENT RUNOUT`, `PURGING / CLEAN`, `COOLING DOWN`, `COMPLETED`, `CANCELLED`, `ERROR`, `MCU SHUTDOWN`, `STARTING UP`, `DISCONNECTED`), intelligent macro lifecycle gating with `idle_timeout` and `live_velocity`, dual glassmorphism thermal cards, and full web management. |
| **Disaster Warning System** | Real-time global seismic and tsunami threat monitoring via USGS GeoJSON feeds ( ll_hour, significant_week), onboard QMI8658 hardware seismometer (physical ground vibration detection), geofenced alert perimeter filtering (100–5000 km), circular HUD emergency overlay, and acoustic siren. |
| **LVGL 9 Double-Buffered Engine** | Hardware-accelerated UI pipeline running dual 480×480 framebuffers in PSRAM with DMA transfers, achieving smooth 30+ FPS animations, zero flicker, and native anti-aliasing. |
| **Luxury Astronomical Chronograph** | Handcrafted Swiss watchface featuring a 24-hour solar twilight perimeter arc with orbiting Sun glyph and golden hour bands, photorealistic 3D raymarched lunar sphere with embedded NASA LROC albedo texture, outdoor temperature trend sparkline subdial, and an orbiting 30 FPS electric-blue seconds bead with Gaussian bloom arc. |
| **Glass Cockpit ADS-B Radar** | Real-time live aircraft tracking up to **250 simultaneous targets** with 360° aviation compass rose bezel, forward 1-minute velocity vector leader lines, selectable target styles (aerodynamic vector chevrons vs. silhouettes), floating stacked avionics callouts, and metric/aviation unit scaling. |
| **Aero Glass Flight Deck HUD** | Tap any aircraft on screen for full telemetry card and live airframe photo from Planespotters.net; tap the photo for an aspect-fit, edge-to-edge Aero Glass HUD with zero truncation and live avionics overlay. |
| **Multi-Provider Map Underlays** | Seamlessly toggle between offline high-speed Natural Earth global vector borders & cities (`EuBorder`) and online raster map tiles (Esri World Dark Gray Canvas, OpenStreetMap Standard). |
| **Tactical Sonar Screen** | Cold War tactical phosphor green CRT radar sweep (25 FPS) with analog phosphor persistence decay, Doppler velocity color encoding (Closing cyan, Opening amber, Cross-track green), acoustic contact ping, and 3 view modes (Classic PPI sweep, Split view with BTR waterfall spectrogram, Full-height Waterfall). |
| **Combined Tactical Radar** | Real-time precipitation radar composite fused with live ADS-B flight telemetry on a single tactical screen with glass cockpit avionics. |
| **Precipitation Nowcasting (TREC)** | 2D spatial cross-correlation vector analysis tracks precipitation cells between radar frames, alerting strictly when precipitation is moving towards your location ($v_{radial} > 0$, miss distance $d_\perp \le 6\text{ km}$, $\text{ETA} \le 35\text{ min}$). |
| **Precipitation Classification** | Automatically classifies approaching fronts into **Rain**, **Sleet**, **Snow**, or severe **Hail** ($>50\text{ dBZ}$) using radar reflectivity and local temperature telemetry. |
| **3D Orbital Space Command (ISS)** | Real-time 3D orthographic spherical Earth projection with Rayleigh atmospheric limb scattering halo, real-time Day/Night solar terminator shading, orbital ground track, radio footprint circle, and 3 view modes (3D ISS, 3D Home, 2D Map). |
| **DigiCat Virtual Pet Companion** | Full-screen interactive companion drawer (Swipe Up or Control Center) powered by 64×64 RGBA ginger cat sprites (**247 frames across 38 animation sequences**, rendered at 3× scale / 192×192 px). Includes Top Gun **Aero-Cat flight deck co-pilot mode** with aviator sunglasses, mini radar scope, real-time 6-axis IMU attitude telemetry (pitch, roll, gyro heading), weather-reactive accessories, overhead flight tracking with paw swatting & evasion hops, treat feeding, and Google Gemini Live AI thoughts. |
| **Financial Markets & Crypto** | Real-time tracking of up to 8 customizable market tickers (ETFs, Stocks, Commodities, Crypto, Forex) via Yahoo Finance v8 with interactive sparkline and candlestick charts. |
| **YouTube Channel Analytics** | Live channel telemetry powered by YouTube Data API v3: subscriber count in bold 32px `FONT_HERO` typography, total views with video count chip, and latest uploaded video stats with NEW badge. |
| **Daily Flight Traffic Statistics** | Dedicated display screen tracking 24-hour airspace records in PSRAM across 6 detection scopes: unique aircraft count, peak speed, maximum distance, altitude envelope, and total ADS-B messages. |
| **Overhead Aircraft Alert** | Cylindrical proximity detection for aircraft flying directly overhead (customizable 1–50 km radius) with Clock face badges and acoustic chimes. |
| **Active Buzzer System** | Onboard acoustic alerts for emergency squawks (`7500`/`7600`/`7700`), watched flights, overhead passes, approaching storms, sonar sweeps, hourly chimes, and touch clicks with automatic night-time mute. |
| **Astronomical Solar Day/Night & Ultra Night** | Real-time NOAA solar sunrise/sunset calculation with dynamic day/night brightness transitions, deep-red sleep monochrome mode (2% backlight), 15-second touch/IMU wake triggers, and night clock auto-lock. |
| **Quick Control Center** | Top pull-down panel with direct toggles for brightness, night mode, buzzer, flight trails, target blip styles, map underlays, sonar ping, and DigiCat launcher. |
| **Floating Translucent Zoom Controls** | Circular glass `+` and `-` buttons that appear on right-edge touch on radar screens and auto-hide after 3.5s, eliminating accidental zoom during swipes. |
| **Remote Screen Capture** | One-click uncompressed 24-bit BMP screenshot capture directly from the display framebuffer over the web interface. |
| **Responsive Web Dashboard** | Modern web interface for live map visualization, coordinate configuration, provider selection, metric/imperial unit toggling, live serial monitor, and firmware updates. |
| **Wi-Fi Captive Portal & OTA** | Seamless first-time Wi-Fi setup via built-in SoftAP with auto-redirecting captive portal and one-click GitHub OTA updates. |

---

## 📖 Wiki Navigation

Use the sidebar navigation or explore the following sections:

### 🛠️ Hardware & Setup
* **[Hardware & Pinout](Hardware-&-Pinout)** – Technical specifications of the Waveshare ESP32-S3-Touch-LCD-2.1 board, ST7701 RGB LCD, CST820 touch, and wiring pinout.
* **[Installation & Flashing](Installation-&-Flashing)** – Flashing via Web Flasher, PlatformIO CLI, partition layouts, and factory vs OTA images.
* **[Initial Setup & Wi-Fi](Initial-Setup-&-WiFi)** – Captive portal Wi-Fi configuration, mDNS network discovery, and connection verification.

### 📱 Features & Operation
* **[Screens & Navigation](Screens-&-Navigation)** – Complete guide to the 12 operational screens, touch gestures, Quick Control Center, and zoom controls.
* **[Virtual Pet (DigiCat)](Virtual-Pet-DigiCat)** – Comprehensive guide to DigiCat v3.0.0, Aero-Cat co-pilot mode, IMU attitude telemetry, animations, weather reactivity, and Gemini AI.
* **[Disaster Warning System](Disaster-Warning-System)** – Real-time USGS earthquake feeds, hardware seismometer, geofenced range perimeters, and emergency HUD.
* **[Aircraft Radar (ADS-B)](Aircraft-Radar-\(ADS-B\))** – In-depth explanation of ADS-B data parsing, capacity management, proximity retention, glass cockpit styling, and altitude scales.
* **[Weather Radar Providers](Weather-Radar-Providers)** – Technical details on SHMÚ, RainViewer, and ČHMÚ radar layers, color dBZ scales, TREC nowcasting, and automatic fallback.
* **[Web Interface & Settings](Web-Interface-&-Settings)** – Complete guide to the integrated Web GUI, parameters, and REST API endpoints.

### ❓ Troubleshooting & Reference
* **[Troubleshooting & FAQ](Troubleshooting-&-FAQ)** – Common pitfalls, Wi-Fi reconnection, display issues, serial log analysis, and frequently asked questions.

---

## ⚡ Quick Specs

- **Microcontroller**: Espressif ESP32-S3-WROOM-1 (Dual-core Xtensa LX7 @ 240 MHz)
- **Flash & Memory**: 16 MB Quad-SPI Flash (dual 6 MB OTA partitions), 8 MB Octal-SPI PSRAM
- **Display**: Round 2.1" 480x480 IPS RGB LCD (ST7701 controller, 16-bit parallel RGB interface with 8 MHz pixel clock)
- **Graphics Pipeline**: LVGL 9.1 double-buffered in PSRAM with DMA transfers
- **Touch**: Capacitive touch controller (CST820, I2C interface)
- **Peripherals**: TCA9554 GPIO expander, QMI8658 6-axis IMU, PCF85063 RTC, Active Buzzer
- **Power**: 5V DC via USB Type-C (~250–380 mA typical)
- **Framework**: PlatformIO / Arduino-ESP32

