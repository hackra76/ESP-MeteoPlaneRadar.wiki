# 📱 Android Companion App: Ulanzi TC001 Companion

The **[Ulanzi TC001 Companion](https://github.com/hackra76/Ulanzi-TC001-Companion)** is an official companion Android app developed for desktop smart instrument setups pairing **ESP-MeteoPlaneRadar** with the **Ulanzi TC001 Smart Pixel Clock** (running [Ulanzi-TC001-Evolved](https://github.com/hackra76/Ulanzi-TC001-Evolved) firmware).

Designed following modern **Material 3 / Tactile Field Instrument** aesthetics with **Jetpack Compose** and **Kotlin 2.3.20** (targeting **Android 16 / API 36**).

---

## 🌟 Key Features

### 🎨 Live 32×8 LED Matrix Mirror & Pixel Studio
- **Real-Time Stream**: Live sub-second canvas mirroring of the clock's 256-pixel WS2812B matrix over Wi-Fi.
- **Interactive Pixel Canvas Studio**: Draw directly with touch tap or finger drag strokes across all 32×8 pixels.
- **Precision Drawing Tools**: Pen tool, Eraser, and Flood-Fill Bucket algorithm with 13 vibrant neon and retro colors.
- **7 Built-in Retro Presets**: Love Heart, Pac-Man & Ghost, Space Invaders, VU Equalizer, Rainbow, Fire Flame, and Sunglasses Smiley.
- **Instant Hardware Push**: 1-tap transmission to the clock with configurable durations (15s, 30s, 60s, 180s).

### 🎵 Now Playing & Spotify Live Broadcaster
- Automatically detects active audio playback (Spotify, YouTube Music, local players).
- Extracts track title, artist name, and playback timeline progress (0–100%).
- Brand-adaptive theming (Spotify Green `#1ED760`, YouTube Red, Cyan).
- Broadcasts metadata to the clock via `/api/custom` with marquee scrolling and in-app remote controls (Play, Pause, Skip, Prev).

### 🔔 Intelligent System Notification Forwarding
- Background Android `NotificationListenerService` intercepts incoming phone calls, SMS/messages, calendar alerts, and third-party apps.
- Contextual 8×8 pixel micro-icons: bell, mail, clock, spotify, warning, heart.
- Thread-safe deduplication engine suppresses duplicate alerts within a 2.5s window.
- Configurable alert duration (2–20s) and acoustic buzzer chimes (0–3).

### ⏱️ Hardware Timers & Ambient Screensavers
- **Stopwatch & Countdown Timer**: Digital HUD readout with rapid presets (1m, 3m, 5m, 10m, 15m, 25m Pomodoro) via `/api/timer`.
- **Screensaver Selector**: Remote activation of ambient visualizers (Matrix Rain, Starfield, Fire Flames, Retro Clock, Plasma Flow) with configurable idle timeouts (1–30m).

### ⚙️ Deep Hardware Configuration Deck
- **NVS/EEPROM Flash Writer**: Commit settings directly to clock flash via `/save`.
- **LDR Auto-Brightness**: Configurable daytime and nighttime brightness thresholds (0–100%).
- **Multi-Profile Wi-Fi Memory**: Store and manage up to 4 Wi-Fi network credentials with integrated RF signal scanning.
- **Carousel Sequence Manager**: Manage auto-rotation dwell time and screen ordering.

---

## 📥 Download & Installation

The app is fully open-source with prebuilt release APKs available on GitHub:

* **GitHub Repository**: [hackra76/Ulanzi-TC001-Companion](https://github.com/hackra76/Ulanzi-TC001-Companion)
* **Releases & APK Downloads**: [Ulanzi-TC001-Companion Releases](https://github.com/hackra76/Ulanzi-TC001-Companion/releases)

---

## 🔗 Related Ecosystem Projects

| Project | Description | Link |
| :--- | :--- | :--- |
| **ESP-MeteoPlaneRadar** | Tactical flight radar, animated weather radar, Klipper HUD, ISS tracker, and virtual pet station on round 2.1" IPS display | [hackra76/ESP-MeteoPlaneRadar](https://github.com/hackra76/ESP-MeteoPlaneRadar) |
| **Ulanzi-TC001-Evolved** | High-performance modular ESP32 firmware for Ulanzi TC001 8×32 WS2812B pixel clock | [hackra76/Ulanzi-TC001-Evolved](https://github.com/hackra76/Ulanzi-TC001-Evolved) |
| **Ulanzi-TC001-Companion** | Official Android companion app with Material 3, live matrix mirror, Spotify broadcaster, and notification relay | [hackra76/Ulanzi-TC001-Companion](https://github.com/hackra76/Ulanzi-TC001-Companion) |
