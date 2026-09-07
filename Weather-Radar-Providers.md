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

## ⚡ Technical Data Pipeline

1. **Tile Fetching**: Radar imagery is requested via chunked HTTPS requests using connection pooling.
2. **PNG / RGB Decoding**: PNG tiles are decompressed on the fly using the hardware-accelerated `PNGdec` library directly into a PSRAM canvas.
3. **Coordinate Projection**: Mercator or national azimuthal coordinate projections are mapped onto the 480x480 circular display buffer with geographic cropping centered on your home coordinates.
4. **Vector Overlay**: National borders and city labels (`SkCitiesData.h` / `CzCitiesData.h`) are rendered on top of the weather layer for instant geographic orientation.
