# Weather Radar Providers

**ESP-MeteoPlaneRadar** supports three distinct meteorological radar providers. You can choose your preferred provider depending on your geographical location and weather observation needs, or switch between them on the fly directly from the touchscreen.

---

## ⛅ Supported Providers Comparison

| Provider | Geographic Scope | Resolution & Details | Best For |
| :--- | :--- | :--- | :--- |
| **SHMÚ** | Slovakia & Central European borders | Very high resolution, calibrated dBZ reflectivity, 5-minute radar updates | Users in Slovakia, Eastern Czechia, Northern Hungary, and Southern Poland |
| **RainViewer** | Global (Worldwide coverage) | Multi-layer composite with smooth temporal interpolation, satellite cloud option | General international use, pan-European storms, long-distance monitoring |
| **ČHMÚ** | Czech Republic & border areas | Very high resolution, calibrated radar reflectivity from Brdy and Skalky radars | Users in the Czech Republic, Western Slovakia, and bordering Germany/Austria/Poland |

---

## 🔄 In-Screen Provider Switching

Switching providers does not require visiting the Web settings:
* On the **Meteoradar** screen, simply **tap the provider name badge** in the center of the display.
* The badge will immediately cycle through:
  ```text
  SHMÚ  ➡️  RainViewer  ➡️  ČHMÚ  ➡️  SHMÚ ...
  ```
* The device fetches the newly selected provider's radar tiles immediately.
* Your selection is saved to non-volatile storage (NVS) so it persists across reboots.

---

## 🛡️ Automatic Fallback Resilience

National meteorological institutes occasionally perform scheduled maintenance on their API servers or experience radar blackout periods during antenna recalibration.

To prevent blank screens or device lockups:
- If **SHMÚ** or **ČHMÚ** returns an HTTP error code (e.g. `503 Service Unavailable`, `404 Not Found`, or a network timeout), the radar engine detects the failure.
- It logs a diagnostic warning to the Serial monitor and automatically falls back to **RainViewer** to retrieve global composite imagery.
- Once the primary provider's servers recover, normal operation resumes seamlessly.

---

## 🎨 Precipitation Reflectivity Scale (dBZ)

The bottom of the screen features an interactive color bar representing radar reflectivity measured in **dBZ** (decibels of Z):

| dBZ Range | Color | Expected Precipitation |
| :---: | :---: | :--- |
| **< 15 dBZ** | *Transparent / Dark Blue* | Mist, very light sprinkles, or non-precipitating cloud echoes |
| **15 – 25 dBZ** | **Light Blue / Cyan** | Light rain or drizzle |
| **25 – 35 dBZ** | **Green** | Moderate steady rain |
| **35 – 45 dBZ** | **Yellow / Orange** | Heavy downpour, shower clusters |
| **45 – 55 dBZ** | **Red** | Intense rain, thunderstorm cores |
| **> 55 dBZ** | **Magenta / White / Purple** | Severe convective storm, torrential downpour, hail risk |

---

## ⚡ Technical Data Pipeline & Memory Safety

1. **Tile Fetching**: Radar imagery is requested via chunked HTTPS requests using connection pooling.
2. **Zero-Fragmentation Row Downsampling**: Rather than allocating enormous intermediate image canvases, the decoder dynamically downsamples image rows on the fly, capping the PSRAM working buffer to **307 KB per frame**. This completely eliminates PSRAM heap fragmentation and crashes during extended radar playback loops.
3. **Double-Buffered Rendering (LVGL 9.1)**: Double-buffered framebuffers in PSRAM with DMA transfers provide temporal cross-dissolve transitions between animation frames with isotropic circular masking.
4. **Coordinate Projection**: Mercator or national azimuthal coordinate projections are mapped onto the 480×480 circular display buffer with geographic cropping centered on your home coordinates.
5. **Vector Overlays**: National borders and major city landmarks (`SkCitiesData.h` / `CzCitiesData.h`) are rendered on top of the weather layer for instant geographic orientation.

---

## 🌧️ Approaching Precipitation Detection & Nowcasting (TREC)

The weather engine includes an autonomous **Tracking Radar Echoes by Correlation (TREC)** algorithm:

### 1. Vector Motion Analysis
- Downsamples sequential radar frames to a $32 \times 32$ reflectivity grid.
- Computes 2D spatial cross-correlation across a $\pm 5$ cell search displacement window ($<2\text{ ms}$ processing time on ESP32-S3).
- Calculates the front velocity vector $(v_x, v_y)$, speed in km/h, and true compass bearing.

### 2. Strict Impact Geometry (Zero False Alarms)
To eliminate nuisance alerts from storms passing harmlessly in the distance:
- **Radial Approach Velocity**: Must be strictly positive ($v_{radial} > 0$). Storms moving away or drifting parallel are immediately ignored.
- **Cross-Track Miss Distance**: The projected path must pass within $d_\perp \le 6\text{ km}$ of your home coordinates.
- **Time to Arrival (ETA)**: Must be within **35 minutes** ($1 \le \text{ETA} \le 35\text{ min}$).

### 3. Precipitation Classification
Using local outdoor temperature from Open-Meteo and radar reflectivity:
- **Hail / Severe Storm**: Peak reflectivity exceeds $50\text{ dBZ}$ (or raw intensity $\ge 235$).
- **Snow**: Precipitation detected at temperature $T \le 1.0^\circ\text{C}$.
- **Sleet / Freezing Rain**: Temperature between $1.0^\circ\text{C}$ and $3.0^\circ\text{C}$.
- **Rain**: Standard liquid precipitation.

### 4. Alert Displays
- **Clock Face**: Warning widget showing precipitation type icon, distance, bearing, and live ETA countdown. Tapping jumps to Meteoradar.
- **Meteoradar Screen**: Top warning banner and directional motion arrow indicating storm speed and heading.
- **Active Buzzer**: Distinctive acoustic chime on new approaching alert.
