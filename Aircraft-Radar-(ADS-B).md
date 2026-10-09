# Aircraft Radar (ADS-B) Engine

The aircraft tracking engine in **ESP-MeteoPlaneRadar** streams live transponder telemetry from global ADS-B networks, processes situational airspace data in real time, and renders high-precision vector avionics graphics on the round 480×480 display via the **LVGL 9.1** double-buffered pipeline.

---

## 📡 ADS-B Telemetry Data Sources

The device fetches live flight records from open ADS-B networks (**adsb.fi** or **adsb.lol**):
```text
https://opendata.adsb.fi/api/v3/lat/{latitude}/lon/{longitude}/dist/{nautical_miles}
```
* **Supported Providers**: Configurable between **adsb.fi** and **adsb.lol**.
* **Update Interval**: Configurable (default: 5–10 seconds).
* **Network Protocol**: Secure TLS with HTTP/1.1 keep-alive connection reuse to minimize handshake latency and prevent heap fragmentation.
* **Fields Processed**: ICAO 24-bit address (`hex`), callsign (`flight`), aircraft registration (`r`), ICAO type (`t`), latitude/longitude coordinates, altitude (`alt_baro` / `alt_geom`), ground speed (`gs`), track heading (`track`), vertical speed (`baro_rate`), and squawk code (`squawk`).

---

## 🚀 Airspace Capacity: 250 Aircraft Tracking

The tracking engine monitors up to **250 simultaneous targets** within a coverage radius of up to 200 km:

### 1. PSRAM Memory Allocation
Because the ESP32-S3 module features **8 MB of Octal PSRAM**, aircraft track structures (~76 bytes per track) are allocated in external PSRAM. Tracking 250 aircraft takes less than **20 KB** of memory, leaving ample space for dual 480×480 framebuffers and radar tile caches.

### 2. Intelligent Distance-Based Retention
Upstream ADS-B APIs return aircraft sorted by longitude (west to east). A naive linear parser would fill up with western targets and terminate before parsing eastern aircraft. 

**ESP-MeteoPlaneRadar** solves this with a **dynamic distance-sorted insertion algorithm**:
* As aircraft records stream into the JSON parser, the geometric distance to your home coordinates is calculated in real time.
* If the buffer reaches 250 aircraft and a new target is closer than the most distant target currently tracked, the distant target is swapped out.
* This guarantees 100% full 360-degree coverage without geographic bias.

---

## ✈️ Glass Cockpit Avionics & Blip Styling

### 1. Target Blip Styles
Configurable on the fly via the Quick Control Center or Web Interface:
- **Glass Cockpit Aerodynamic Chevrons**: Sleek vector chevrons aligned with aircraft track. Combat military jets display distinctive double-chevrons.
- **Aircraft Silhouettes**: Classic detailed top-down aircraft silhouettes.

### 2. Forward Velocity Vectors
- Displays a 1-minute forward ground track leader line projecting where the aircraft will be in 60 seconds based on its current ground speed.
- Equipped with a speed indicator pip at the terminus of the vector.

### 3. Stacked Avionics Callouts
Uncluttered floating 3-line data tags:
- **Line 1**: Callsign or smart route substitution (`ORIG → DEST`, e.g., `BTS → STN`).
- **Line 2**: Altitude flight level (e.g., `FL340` or `10,360 m`) and vertical climb/descent trend indicator.
- **Line 3**: Ground speed (e.g., `460 kts` or `850 km/h`).
- Scalable between **Metric** and **Aviation / Imperial** units.

### 4. Special Flight Detection
The engine highlights critical flights with glowing target rings and top alert banners:
- 🟢 **Rescue / Medevac Flights**: Emphasized in glowing aviation green.
- 🟡 **VIP / Government Flights**: Emphasized in gold.
- 🔵 **Heavy Commercial Jets**: Emphasized in cyan.
- 🔴 **Military Flights**: Emphasized in tactical red.

---

## 🎨 Altitude Color Scale

Aircraft markers, flight tags, and trajectory vectors are color-coded based on barometric flight levels:

| Altitude Range (Meters) | Flight Level (FL / Feet) | Color | Visual Indicator |
| :---: | :---: | :---: | :--- |
| **Ground / Taxi** | Surface (`0 ft`) | **Gray** | Ground traffic / parked at gates |
| **0 – 1,000 m** | Surface to `FL030` (`~3,300 ft`) | **Green** | Approach / departure low altitude |
| **1,000 – 3,000 m** | `FL030` to `FL100` (`~10,000 ft`) | **Cyan** | Initial climb / descent vector |
| **3,000 – 6,000 m** | `FL100` to `FL200` (`~20,000 ft`) | **Blue** | Mid-altitude regional transit |
| **6,000 – 10,000 m** | `FL200` to `FL330` (`~33,000 ft`) | **Magenta** | High-altitude cruise / jet airways |
| **10,000 m+** | `FL330+` (`> 33,000 ft`) | **Orange / Red** | Commercial long-haul jet cruise |

---

## 📈 Climb & Descent Dynamics

Each aircraft vector displays directional vertical status:
* **Climb Indicator**: A prominent **green upward arrow (▲)** when vertical speed exceeds `+300 ft/min`.
* **Descent Indicator**: A **red downward arrow (▼)** when vertical speed drops below `-300 ft/min`.
* **Level Flight**: A horizontal bar or level indicator is shown during steady cruise.

---

## 🗺️ Multi-Provider Map Underlays

Switch seamlessly between offline vector maps and online raster map tiles:
1. **Vector European Borders (`EuBorder`)**: Stored locally in flash memory; zero network overhead and instant zero-latency rendering.
2. **Esri World Dark Gray Canvas**: High-contrast, dark-mode topographic online map tiles cached to flash memory.
3. **OpenStreetMap Standard**: Traditional street and terrain online map tiles.

---

## 📸 Aero Glass Flight Deck HUD & Planespotting Photos

Tapping any aircraft target on screen opens the flight inspection modal:
1. **Flight Info Card**: Displays callsign, registration (`OM-ABC`), aircraft type, airline operator, origin/destination airports, altitude, speed, and heading.
2. **Planespotters.net Live Photo**: Asynchronously streams and decodes high-resolution spotter photos of the exact airframe using high-speed PSRAM buffers.
3. **Aero Glass HUD**: Tapping the photo opens an aspect-fit, edge-to-edge full-screen Aero Glass HUD with zero truncation, displaying a live avionics overlay across the photo.
4. **Auto-Dismiss Timer**: Closes automatically after 10 seconds of inactivity or immediately upon touching outside.

---

## 🚨 Emergency Squawk Detection & Auto-Focus

The engine actively monitors secondary surveillance radar transponder squawk codes:
* **Monitored Emergency Codes**:
  - **`7700`**: General Emergency (Mayday / in-flight technical distress)
  - **`7600`**: Radio Communication Failure (NORDO)
  - **`7500`**: Unlawful Interference (Hijacking)
* **Automatic Action**:
  - **Screen Auto-Switch**: If an emergency flight is detected while viewing other screens, the device immediately auto-switches to the **Tactical Airspace Map**.
  - **Auto-Centering & Warning Halos**: Centers camera on the emergency flight, dims all other traffic, and highlights it with pulsating concentric **red and white warning halos**.
  - **Rotation Pause**: Auto-cycling between screens is paused for 60 seconds to allow uninterrupted tracking.
  - **Acoustic Alert**: Triggers distinctive emergency beeps on the onboard buzzer.

---

## 📟 Tactical Acoustic Sonar (`Screen 4`)

Cold War tactical CRT phosphor sonar radar tracking:
- **25 FPS Phosphor Sweep**: Phosphor green CRT radar sweep with analog decay persistence.
- **Doppler Velocity Color Encoding**: Targets encoded by Doppler motion: **Closing** targets in cyan, **Opening** targets in amber, and **Cross-track** targets in phosphor green.
- **Acoustic Contact Ping**: Audible sonar ping chime (`BEEP_SONAR_PING`) upon target acquisition.
- **3 View Modes**: Classic PPI sweep, Split view with BTR waterfall spectrogram, and Full-height Waterfall history.

---

## 📊 Daily Flight Traffic Statistics (`FlightStats`)

High-performance statistics recorder stored in 8 MB Octal PSRAM across **6 independent zoom scopes** (ALL, $\le 10\text{ km}$, $\le 25\text{ km}$, $\le 50\text{ km}$, $\le 100\text{ km}$, $\le 200\text{ km}$):
* **Unique Aircraft Counter**: Hash set of ICAO 24-bit transponder addresses tracking distinct airframes detected since midnight.
* **Speed Record**: Peak ground speed recorded today with aircraft callsign (e.g. `1042 km/h · DLH458`).
* **Distance Record**: Maximum detection distance achieved with callsign (e.g. `248 km · UAE152`).
* **Flight Level Span**: Minimum and maximum cruising altitudes (e.g. `FL025 - FL410`).
* **Total ADS-B Packets**: Cumulative transponder packets processed.
* **Lifecycle**: Resets automatically at 00:00 midnight local time or on demand via the Web Dashboard.

---

## ✈️ Overhead Aircraft Tracking (Overhead Widget & Chime)

* **Cylindrical Detection Zone**: Monitors airspace cylinder directly above home station with configurable radius (1 to 50 km, default 10 km).
* **Clock Complication Badge**: Displays callsign, altitude, and distance badge on the Clock face.
* **Acoustic Chime**: Rings alert tone on active buzzer when a new flight enters overhead airspace.
