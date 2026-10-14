# Disaster Warning & Earthquake Monitoring System

**ESP-MeteoPlaneRadar v3.2.1** features a built-in Early Warning & Disaster Alert System combining worldwide seismic feeds with an on-device hardware seismometer.

---

## 🌋 System Architecture

The Disaster Warning System operates concurrently on **Core 0** (background network telemetry & sensor sampling) without interrupting display rendering on **Core 1**.

```mermaid
flowchart TD
    subgraph Data Sources
        USGS[USGS GeoJSON Feeds<br/>all_hour & significant_week] -->|TLS HTTPS| Engine[DisasterAlert Engine<br/>Core 0]
        IMU[QMI8658 6-Axis IMU<br/>Hardware Accelerometer] -->|Physical Tremor| Engine
    end

    subgraph Geofence & Filtering
        Engine --> GeoCheck{Distance <= Perimeter?<br/>Mag >= Min Threshold?}
        GeoCheck -- Yes --> ActiveAlert[Active Emergency State]
        GeoCheck -- No --> Discard[Silent Ignore]
    end

    subgraph Alert Output
        ActiveAlert --> HUD[Circular HUD Emergency Banner<br/>Rendered on Screen 0..10]
        ActiveAlert --> Audio[High-Decibel Siren<br/>Buzzer BEEP_EMERGENCY]
        ActiveAlert --> Web[Web UI Real-Time Status]
    end
```

---

## 📡 Seismic Feeds & USGS Integration

- **USGS Real-Time Feeds**:
  - `all_hour.geojson`: Monitors all recorded seismic activity globally from the past hour.
  - `significant_week.geojson`: Tracks major significant earthquakes and tsunami warnings from the past 7 days.
- **Geographic Distance & Bearing**: The engine mathematically calculates the great-circle distance (in kilometers) and compass bearing from your configured home coordinates (`lat`, `lon`) to the earthquake epicenter.
- **Depth & Magnitude Tracking**: Displays seismic magnitude ($M_w$) and focal depth in kilometers.

---

## 🔬 Hardware Onboard Seismometer

The onboard **QST QMI8658 6-axis IMU** serves as a local physical seismometer:
- Continuous high-frequency accelerometer sampling directly on the device.
- Dynamic high-pass baseline filtering isolates high-frequency ground vibrations from slow ambient tilt or device handling.
- Detects immediate local tremors and physical shockwaves before remote network feeds update.
- Configurable toggle in the Web UI allows enabling or disabling local hardware detection independently from USGS network feeds.

---

## 🎯 Geofenced Alert Perimeter Filter

To avoid nuisance alerts from distant minor events across the globe, users can restrict warnings to a specific geographic perimeter:

| Setting | Range | Behavior |
| :--- | :---: | :--- |
| **Worldwide** | No limit | Alerts for any qualifying earthquake on Earth meeting the magnitude threshold. |
| **100 km** | 100 km | Local emergency warnings strictly within immediate metropolitan radius. |
| **250 km** | 250 km | Regional coverage (e.g., across regional territory). |
| **500 km** | 500 km | National and border territory radius. |
| **1000 km** | 1000 km | Continental sub-region radius. |
| **2500 km** | 2500 km | Continental wide-area radius. |
| **5000 km** | 5000 km | Hemispheric alert radius. |

*Dynamic Perimeter Enforcement*: If the user reduces the perimeter filter in the Web UI while an alert is active, and the active epicenter is farther than the new perimeter, the alert banner is automatically dismissed immediately.

---

## 🚨 Circular HUD Alert Banner & Emergency Siren

When an alert triggers:
1. **Circular HUD Banner**: An emergency overlay banner drops into view across whatever screen is currently active:
   - Displays event magnitude (e.g. `M 5.8`), depth, epicenter description, distance from station (e.g. `142 km`), and elapsed time.
   - Distinct color themes: **Red** for high-magnitude earthquakes/tsunami threats, **Orange** for moderate tremors.
2. **Acoustic Siren**: The onboard buzzer activates with a dual-tone emergency pattern (`BEEP_EMERGENCY`).
3. **Tap-to-Dismiss**: Tapping the banner immediately mutes the siren and dismisses the overlay.

---

## ⚙️ Web Configuration & Multilingual Support

The Web Management Dashboard includes a dedicated **Disaster Warning** card fully localized in **English**, **Slovak**, and **Czech**:
- **Minimum Magnitude Threshold**: Set minimum triggering magnitude (e.g. 4.0, 5.0, 6.0).
- **Alert Range Perimeter**: Dropdown selector (`0` for Worldwide up to `5000 km`).
- **Hardware Seismometer Switch**: Enable/disable IMU ground tremor detection.
- **Test Alert Button**: One-click test button that simulates an alert. The test alert automatically scales its simulated epicenter distance to fit neatly within the user's active perimeter setting.
