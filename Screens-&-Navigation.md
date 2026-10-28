# Screens & Touch Navigation

**ESP-MeteoPlaneRadar** provides a fluid, touch-optimized user interface designed specifically for the round 480×480 screen. Powered by the double-buffered **LVGL 9.1 rendering pipeline**, the firmware features twelve main operational screens, quick control overlays, auto-hiding zoom controls, and an interactive virtual companion drawer.

---

## 👆 Touch Gestures & Navigation Overview

| Gesture / Zone | Action |
| :--- | :--- |
| **Swipe Left / Right** | Switch sequentially between enabled screens (`Clock` ↔ `Planes` ↔ `Meteoradar` ↔ `Tactical` ↔ `Sonar` ↔ `Forecast` ↔ `Markets` ↔ `ISS` ↔ `YouTube` ↔ `Klipper` ↔ `Info` ↔ `Settings`). |
| **Pull Down from Top Edge** | Open the on-screen **Quick Control Center** drawer (brightness slider, night mode, buzzer, flight trails, target blip styles, map underlays, sonar ping, DigiCat launcher). |
| **Swipe Up from Bottom Edge** | Open the full-screen **DigiCat Virtual Pet Companion Drawer** (Aero-Cat flight deck co-pilot). |
| **Within DigiCat Drawer** | **Tap Pet:** Affection / petting (instant happy dialogue, blush, bounce, audio chirp).<br>**Double-Tap / Feed Button:** Feed golden fish cracker treat (restores hunger & happiness).<br>**Swipe Down / Tap Header:** Closes the drawer. |
| **Tap Right Flank Zone (Radars)** | Reveal floating translucent `+` / `-` zoom buttons (auto-hide after 3.5s). |
| **Tap `+` / `-` Zoom Buttons** | Zoom in / zoom out radar range (14 km → 25 km → 50 km → 100 km → 200 km). |
| **Tap Radar Provider Badge (Weather)** | Directly cycle between active weather radar providers (**SHMÚ** ↔ **RainViewer** ↔ **ČHMÚ**). |
| **Tap Complication Subdials (Clock)** | Jump directly to corresponding screen: Moon/Weather/Sparkline → Forecast; Aircraft → Planes; YouTube → YouTube; Market → Markets; Klipper → 3D Printer. |
| **Tap Alert Banner (Clock)** | Jump directly to Planes (overhead flight alert) or Weather Radar (approaching storm alert). |
| **Tap Aircraft Target** | Open the interactive **Aircraft Detail & Planespotting Photo card**. |
| **Tap Aircraft Photo** | Expand to full-screen **Aero Glass Flight Deck HUD** (aspect-fit, zero truncation, live avionics telemetry overlay). |
| **Tap Anywhere Outside Modal / HUD** | Immediately dismiss photo card or HUD and return to radar view. |
| **Tap Screen (Klipper)** | Instantly queries Moonraker for updated printer telemetry over Wi-Fi. |
| **Tap Disaster Alert Banner** | Immediately dismisses active emergency earthquake / tsunami HUD banner and mutes siren. |
| **Double-Tap Board (Ultra Night)** | Temporarily restores display brightness for 15 seconds via QMI8658 IMU. |

---

## 🖥️ The Main Screens

### 0. 🕒 Luxury Astronomical Chronograph (`SCREEN_CLOCK_I`)
Handcrafted Swiss luxury watchface designed for bedside or ambient desktop display:
- **24-Hour Solar Twilight Perimeter Arc**: Outer ring displaying real-time solar progression (Noon at 12 o'clock, Midnight at 6 o'clock), astronomical sunrise and sunset markers, 24K gold morning/evening golden hour bands, and a dynamic Sun glyph orbiting in real-time according to local solar time.
- **Configurable Dual Circular Complication Apertures**: Both Top ($r=48$, $y=96$) and Bottom ($r=56$, $y=356$) subdial apertures are fully configurable independently across 7 complication modules:
  - `0: Moon Phase`: Photorealistic 3D raymarched lunar sphere with embedded NASA LROC albedo texture, analytical Lambertian lighting, limb darkening, and real-time illumination percentage. Corrected physical lighting normal casts waxing illumination on the right hemisphere.
  - `1: Sparkline`: 24-hour outdoor temperature trend curve with illuminated endpoint and min/max markers.
  - `2: Weather`: Real-time outdoor temperature (°C), condition icon, and wind speed (km/h).
  - `3: Aircraft`: Live count of aircraft detected within a 10 km radius with aviation jet icon.
  - `4: YouTube`: Real-time YouTube subscriber counter with branded badge.
  - `5: Markets`: Primary financial market symbol ticker, price, and daily % change.
  - `6: Klipper`: 3D printer print progress (%), extruder/bed temperatures, and layer count.
- **Continuous Live Complication Refresh (v3.8.0)**: All active complication modules (Klipper, YouTube, Markets, Aircraft, Weather) automatically fetch and update live telemetry in the background on Core 0 while remaining on the Clock screen—no screen cycling needed.
- **DigiCat Ambient Cameo**: When virtual pet companion is enabled, DigiCat softly peeks in and rests on the bottom bezel with gentle breathing and responsive eye tracking.
- **Interactive Complication Touch Navigation**: Tapping either subdial aperture immediately navigates directly to its full telemetry screen (Forecast, Planes, YouTube, Finance, or Klipper).
- **Dynamic Seconds Orbit & Bloom**: Concentric electric-blue ring with smooth orbiting luminous seconds bead (~30 FPS) leaving an active Gaussian bloom arc trailing from 12 o'clock to the current second.
- **Approaching Precipitation Widget**: When precipitation moves towards your location, displays a warning badge with precipitation type (Rain, Sleet, Snow, Hail), distance, bearing, and live ETA countdown in minutes. Tapping navigates directly to Weather Radar.
- **Overhead Aircraft Widget**: Displays callsign, altitude, and distance badge when an aircraft enters the configurable overhead cylinder (1–50 km). Tapping navigates directly to Planes radar.

### 1. 🧭 Glass Cockpit ADS-B Radar (`SCREEN_PLANES_I`)
A polar 360° radar view centered on your exact geographic location:
- **360° Aviation Compass Rose Bezel**: High-contrast compass bezel with degree ticks and cardinal points.
- **Range Rings & Distance Scaling**: Concentric distance rings radiating from your home station with configurable ranges (14 km to 200 km).
- **Target Blip Styling**: Choose between Glass Cockpit aerodynamic vector chevrons (with combat jet double-chevrons) and classic aircraft silhouettes.
- **Forward Velocity Vectors**: 1-minute forward ground track leader lines with speed indicator pip showing future position.
- **Stacked Avionics Callouts**: Uncluttered 3-line floating data tags (Callsign or ORIG>DEST, Altitude & vertical rate trend, Ground speed & route) with metric/aviation unit scaling.
- **Special Flight Detection**: Glowing target rings and top alert banners for Rescue flights (green), VIP/Government (gold), Heavy jets (cyan), and Military aircraft (red).
- **Multi-Provider Map Underlays**: Toggle between high-speed vector Natural Earth global borders & cities (`EuBorder`) and online raster map tiles (Esri World Dark Gray Canvas, OpenStreetMap Standard).

### 1b. ✈️ Aircraft Detail Card & Aero Glass HUD
Tapping any aircraft target on Planes, Tactical, or Sonar opens the flight inspection interface:
- **Aircraft Detail Modal**:
  - Displays callsign, registration (`OM-ABC`), ICAO hex, aircraft type code and full model name (e.g., *B738 – Boeing 737-800*), airline operator, departure/arrival airports (`BTS → LHR`), altitude, ground speed, and vertical speed.
  - Asynchronously fetches real-time spotter photos from **Planespotters.net**.
  - Smart 10-second auto-close timer ensures radar is never blocked indefinitely.
- **Aero Glass Flight Deck HUD**:
  - Tapping the aircraft photo opens an aspect-fit, edge-to-edge full-screen glass cockpit HUD with zero truncation.
  - Overlays live avionics telemetry across the photo: callsign badge, altitude, ground speed, vertical speed indicator, and route.
  - Tap anywhere to dismiss instantly.

### 2. 🌧️ Meteoradar / Weather Screen (`SCREEN_METEO_I`)
Real-time high-resolution precipitation radar composite:
- **Dynamic Provider Badges**: Tap the center badge to switch between **SHMÚ** (Slovakia), **RainViewer** (Global composite), and **ČHMÚ** (Czech Republic).
- **Rock-Solid Zoom & PSRAM Memory Pipeline**: Smooth range switching (25 km to 200 km) with zero memory fragmentation and asynchronous frame buffers preventing tearing and display crashes.
- **Nowcasting Motion Vector Arrow**: When storm cells are detected, an animated vector arrow displays storm motion speed and direction.
- **Approaching Storm Banner**: Displays speed, bearing, and estimated time of arrival (ETA $\le 35\text{ min}$, miss distance $d_\perp \le 6\text{ km}$).
- **Reflectivity Legend**: Bottom-screen scale showing precipitation intensity in **dBZ** (from light drizzle in cyan to severe storm/hail in magenta/white).
- **Radar Animation Loop**: Cycles through the latest radar frames with temporal cross-dissolve and isotropic circular masking.

### 3. 🗺️ Combined Tactical Airspace Radar (`SCREEN_TACTICAL_I`)
Fuses real-time meteorological radar with live ADS-B flight tracking on a single screen:
- **Fused Situational Awareness**: Displays precipitation radar reflectivity layers directly beneath live ADS-B aircraft markers.
- **250 Aircraft Tracking**: Capable of tracking up to 250 simultaneous aircraft with distance-based dynamic priority sorting.
- **Emergency Squawk Auto-Focus**: Automatically switches to Tactical view when transponder codes `7500` (hijack), `7600` (radio loss), or `7700` (emergency) are detected, centers the camera on the target, and draws pulsating red/white warning halos.
- **Floating Zoom Controls**: Tap right flank zone to reveal translucent zoom buttons.

### 4. 📟 Tactical Acoustic Sonar Screen (`SCREEN_SONAR_I`)
Cold War tactical naval/air CRT phosphor sonar radar:
- **25 FPS Phosphor Sweep**: Authentic phosphor green CRT radar sweep with analog persistence decay.
- **Doppler Velocity Color Encoding**: Targets encoded by Doppler motion: **Closing** targets in cyan, **Opening** targets in amber, and **Cross-track** targets in phosphor green.
- **Acoustic Contact Ping**: Distinctive acoustic sonar chime on target acquisition (`BEEP_SONAR_PING`).
- **3 View Modes**:
  1. *Classic PPI Sweep*: Full-screen 360° circular plan position indicator.
  2. *Split View*: Top PPI sweep paired with bottom BTR waterfall spectrogram.
  3. *Full-Height Waterfall*: Time-bearing acoustic history recording target tracks over time.

### 5. 📅 Weather Forecast Screen (`SCREEN_FORECAST_I`)
Detailed multi-day meteorological forecast powered by Open-Meteo:
- **Hourly Curves**: Smooth curves for temperature, wind speed, and precipitation probability over the next 24 to 48 hours.
- **3-Day Outlook**: Daily minimum/maximum temperatures, weather condition icons, and precipitation totals.
- **Air Quality & Health**: Real-time European AQI, PM2.5, PM10, and pollen forecasts (birch, grass, ragweed).

### 6. 📈 Financial Markets & Crypto Screen (`SCREEN_FINANCE_I`)
Real-time financial telemetry powered by Yahoo Finance v8:
- **Up to 8 Configurable Tickers**: Supports European ETFs (e.g., Amundi MSCI World, Stoxx Europe 600), US indices (`^GSPC`, `^IXIC`), Commodities (Gold, Crude Oil), Crypto (`BTC-USD`, `ETH-USD`), and equities.
- **Sparkline & Candlestick Charts**: Displays recent historical price curves and candlestick bars.
- **Color-Coded Trends**: Real-time price changes, gain/loss indicators, and asset category badges.
- **Touch Interaction**: Tap any ticker row to switch the active sparkline; double-tap to force an immediate live price refresh.

### 7. 🛰️ 3D Orbital Space Command ISS Tracker (`SCREEN_ISS_I`)
Real-time Space Situational Awareness (SSA) tracking the International Space Station:
- **3D Orthographic Spherical Earth**: Raymarched 3D globe projection with Rayleigh atmospheric limb scattering halo and real-time Day/Night solar terminator shading.
- **Ground Track & Radio Footprint**: Past and predicted orbital ground tracks with ~2,200 km line-of-sight visual/radio communication footprint.
- **Live Orbital Telemetry**: Altitude (km), orbital velocity (km/h), slant distance to observer, azimuth bearing, and elevation angle.
- **Pass Prediction & Status**: `IN RANGE` / `OUT OF RANGE` status, solar illumination state (`Sunlit` / `In Eclipse`), countdown to next pass, and peak elevation.
- **3 View Modes**: Toggle between **3D ISS Centered**, **3D Home Centered**, and **2D World Map**.
- **Acoustic Warning**: Sonar ping alert (`BEEP_SONAR_PING`) when ISS enters visible line-of-sight range.

### 8. ▶️ YouTube Channel Analytics Screen (`SCREEN_YOUTUBE_I`)
Live social media metrics and channel performance powered by YouTube Data API v3:
- **Hero Subscriber Counter**: Large, bold typography rendered using custom 32 px vector font (`FONT_HERO`) showing the exact current subscriber count.
- **Total Views & Video Count**: Cumulative channel view count in cyan with total uploaded video count badge.
- **Latest Upload Telemetry**: Latest published video statistics in gold, featuring a `NEW` badge, view count, and word-wrapped video title.
- **30-Minute Polling Cadence (v3.8.1)**: Throttled to a 30-minute query cycle across active view, Clock screen complications, and background carousel to protect daily Google YouTube Data API v3 quotas (10,000 units/day) with smart error backoff.
- **On-Demand Refresh**: Tap anywhere on screen to trigger an immediate live API update accompanied by an acoustic feedback tone.

### 9. 🖨️ Klipper & Moonraker 3D Printer Telemetry Screen (`SCREEN_KLIPPER_I`)
Live, circular 3D printer telemetry HUD querying the Moonraker REST API over local Wi-Fi:
- **Custom Hardware Vector Micro-Icons**:
  - *Isometric 3D Shaded Calibration Cube*: Shaded faces with cyan neon wireframe edges for printing progress.
  - *Extruder Hotend Nozzle*: Angular brass nozzle with horizontal heater block.
  - *Heated Bed Plate*: Isometric build surface with rising thermal wave curves.
  - *Homing Crosshair*: Aviation-style bullseye reticle with 4 cardinal hash ticks.
  - *Bed Mesh Grid*: 3D tilted calibration mesh grid.
  - *G-Code Document*: File sheet with folded corner and simulated G-code lines.
- **Dynamic State Badge & Status LED**: Color-coded illuminated indicator tracking 16 printer states (`STANDBY`, `HOMING`, `PROBING / MESH`, `HEATING`, `HEAT SOAKING`, `PRINTING`, `PAUSED`, `FILAMENT RUNOUT`, `PURGING / CLEAN`, `COOLING DOWN`, `COMPLETED`, `CANCELLED`, `ERROR`, `MCU SHUTDOWN`, `STARTING UP`, `DISCONNECTED`).
- **Intelligent Macro Lifecycle Gating**: Binds transient status messages (like leveling or bed mesh) to Moonraker's `idle_timeout` and active motion velocity, preventing HUD from getting stuck when Klipper macros leave residual LCD status messages.
- **Glassmorphism Thermal Cards**: Side-by-side cards for Extruder Nozzle and Heated Bed with real-time temperature, target pills (`OFF` / `TGT XX°C`), and heating/cooling state styling.
- **Toolhead & Motion Telemetry**:
  - Axis homing status chips (X / Y / Z) highlighted when axes are homed with enlarged, high-contrast coordinate readouts.
  - Live Current Layer / Total Layers indicator (`L X/Y`, e.g. `L 142/350`) showing real-time slicer progress.
  - Accurate print ETA countdown computed from active print duration, total job duration, and layer progress fallbacks.
  - Real-time Z-axis elevation display with mm precision.
  - Volumetric extrusion flow rate ($mm^3/s$) or cumulative filament consumption.
- **Interactive Refresh**: Tap anywhere on the screen to trigger an immediate live status fetch.

---

## 📐 Custom Screen Ordering & Rotation Sequence Manager

In **v3.5.0**, the order in which screens cycle and respond to gestures is completely user-configurable:
- **Web Order Matrix**: Under Common Settings (`tCommon`) in the web interface, the **Screen Sequence & Rotation Order** matrix allows full rearrangement of all 12 operational screens.
- **Dual Reordering Modes**:
  - **Drag & Drop**: Effortlessly drag items on desktop browsers with real-time orange drop insertion guides.
  - **Tactile Step Buttons (`▲`/`▼`)**: Single-tap precision step buttons optimized for mobile and tablet touchscreens.
- **Non-Volatile Storage (NVS)**: Custom sequence is stored in ESP32 flash memory (`"scrOrd"` key) and persists across reboots.
- **Unified Navigation**:
  - **Touch Swiping (`UI_SwitchScreenStep`)**: Swiping left or right traverses the exact user-defined sequence.
  - **Auto-Rotation (`UI_AutoRotate_Tick`)**: Automatic cycling advances through enabled screens in the user's custom sequence, skipping disabled screens and the on-device Settings screen.
  - **Quick Screen Buttons (`#scrBtns`)**: The web portal's remote control buttons immediately mirror the custom sequence in real time.
- **One-Click Factory Reset**: A dedicated reset button restores the default chronological sequence instantly.

### 10. ℹ️ Daily Flight Statistics & Device Diagnostics Screen (`SCREEN_INFO_I`)
Airspace telemetry and daily traffic statistics recorded in high-speed PSRAM across **6 independent zoom scopes** (ALL, $\le 10\text{ km}$, $\le 25\text{ km}$, $\le 50\text{ km}$, $\le 100\text{ km}$, $\le 200\text{ km}$):
- **On-The-Fly Scope Cycling**: Tap the traffic card header to cycle between detection scopes with zero data loss or reset.
- **Daily Records**: Unique aircraft today, peak speed record (with callsign), maximum distance record (with callsign), and altitude flight level span (FL min / max).
- **ADS-B Messages**: Total volume of valid transponder packets processed.
- **System Telemetry**: Internal SRAM, free PSRAM, heap fragmentation, uptime, and Wi-Fi RSSI.
- **Automatic Midnight Reset**: Daily statistics reset at 00:00 midnight or via the web interface.

### 11. ⚙️ Settings & System Diagnostics Screen (`SCREEN_SETTINGS_I`)
Comprehensive on-device settings and telemetry hub:
- **Backlight Slider**: Drag-to-adjust display brightness from 10% to 100%.
- **Network Telemetry**: Real-time Wi-Fi status, connected SSID, signal strength (RSSI), local IP address, and mDNS hostname (`http://meteoplaneradar.local`).
- **Map Provider Selection**: Switch between Vector European borders (`EuBorder`), Esri World Dark Gray Canvas, and OpenStreetMap Standard.
- **Target Style Selector**: Toggle between Glass Cockpit vector chevrons and aircraft silhouettes.
- **System Action Buttons**: Metric/Imperial units toggle, radar bilinear smoothing toggle, Language selector (EN / SK / CZ), and Wi-Fi network reset.
- **Firmware & OTA Status**: Displays current version (`v3.9.0`), check for updates button, and device uptime.

---

## ⚡ Quick Control Center (Top Drawer)

Pulling down from the top edge of the bezel opens the translucent **Quick Control Center** drawer from any active screen:
- **Brightness Slider**: Fast direct backlight adjustment.
- **Night Mode Toggle**: Instant switch to Ultra Night Mode.
- **Audio / Buzzer Master Toggle**: Enable or silence all acoustic alerts.
- **Flight Trails Toggle**: Turn forward velocity vectors and history trails on/off.
- **Target Style Toggle**: Switch between vector chevrons and aircraft silhouettes.
- **Map Provider Toggle**: Cycle between Vector EuBorder, Esri Dark Canvas, and OSM.
- **Sonar Ping Toggle**: Enable or disable acoustic sonar ping on target contact.
- **DigiCat Launcher**: Quick button to open the virtual pet companion drawer.

---

## 🔍 Floating Translucent Zoom Controls

To prevent accidental zooming while performing horizontal swipe gestures:
- Tapping the **right flank zone** ($X \ge 370$, $Y = 130..350$) on any radar screen (**Planes**, **Meteoradar**, **Tactical**, **Sonar**) reveals circular glass `+` and `-` buttons.
- Tapping `+` zooms in (e.g. 200 km → 100 km → 50 km → 25 km → 14 km).
- Tapping `-` zooms out.
- The controls automatically fade and hide after **3.5 seconds** of inactivity.

---

## 🐾 DigiCat Virtual Pet Flight Co-Pilot (Bottom Drawer)

Swiping up from the bottom edge of the display (or tapping the paw icon in the Quick Control Center) opens the full-screen **DigiCat Companion Drawer**:

- **Dedicated Virtual Companion**: DigiCat is the dedicated virtual companion of ESP-MeteoPlaneRadar, featuring **247 frames across 38 animation sequences** rendered from professional 64×64 RGBA ginger cat sprites at **3× integer scale (192×192 px)**.
- **Top Gun Aero-Cat Flight Deck Co-Pilot**:
  - Gold aviator sunglasses and mini animated radar scope.
  - Real-time 6-axis IMU attitude telemetry (**PITCH**, **ROLL**, **GYRO HEADING**) responding to physical device tilt.
- **Live Aircraft Tracking & Paw Swats**:
  - Overflying aircraft trigger custom jet contrails and strobe beacons across the sky band.
  - DigiCat sprints along the runway deck, tracking the jet and performing animated paw swats (3 variants) and leaping pounces.
  - The jet performs evasive altitude hops with claw sparks and avionics audio chirps.
- **Rich Idle Personality & Sleep Behavior**:
  - 9 idle sub-animations (tail-wag sit, lick paw sitting/lying, meows, scratch ears, yawn).
  - 5 randomised sleep poses locked for the night.
  - 2-minute night wake window with gradual yawns, stretches, and loaf sleep wind-down.
- **Weather-Adaptive Runway & Accessories**:
  - Real-time weather accessories: handheld umbrella and parasol shelter in rain, cozy knit winter scarf in snow/cold ($\le 2^\circ\text{C}$).
  - Runway deck responds to weather: dry slate asphalt, reflective wet surface with raindrop ripples, or snow dusting.
- **Pet Mechanics**:
  - HUD stat badges for **Happiness (0–100%)**, **Hunger (0–100%)**, and **XP**.
  - Affection petting via touch/drag and snack treat feeding (golden fish crackers).
  - Aviation rank progression: *Kitten Cadet* → *Radar Navigator* → *Airspace Ace*.
- **Google Gemini Live AI**: Connect an optional Gemini Flash API key for dynamic live AI air traffic commentary and witty reactions in English, Slovak, or Czech (with 100% offline fallback).

---

## 🌙 Ultra Night Mode

A dedicated sleep-safe display mode designed for bedside placement:
- Renders all screen content in **deep monochrome red** against a pure black background.
- Hardware backlight dims to an ultra-low **0.5% duty cycle** via hardware PWM.
- Completely eliminates blue-wavelength emissions, preserving rhodopsin (dark-adapted night vision) and preventing sleep disturbance.
- Optionally configure `nightClockOnly` to lock the display exclusively to the Clock face during sleep hours.
