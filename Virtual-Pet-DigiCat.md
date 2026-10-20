# Virtual Pet Companion: DigiCat 🐱 (v3.0.0)

**DigiCat** is a full-body animated virtual companion and tactical airfield co-pilot built directly into **ESP-MeteoPlaneRadar**. Designed as an homage to classic retro virtual pets, DigiCat lives on your 2.1" round touchscreen display — powered by a professional **64×64 RGBA ginger cat sprite engine** with **247 frames across 38 animation sequences**, rendered at **3× integer scale (192×192 px)**.

---

## 📸 Animated Sprite Showcase

<p align="center">
  <img src="media/digicat_walk.gif" width="13%" alt="DigiCat Walk" />
  <img src="media/digicat_jump.gif" width="13%" alt="DigiCat Jump" />
  <img src="media/digicat_groom.gif" width="13%" alt="DigiCat Lick Paw" />
  <img src="media/digicat_stretch.gif" width="13%" alt="DigiCat Going to Sleep / Stretch" />
  <img src="media/digicat_happy.gif" width="13%" alt="DigiCat Happy Tail Wag" />
  <img src="media/digicat_eat.gif" width="13%" alt="DigiCat Eat Snack" />
  <img src="media/digicat_sleep.gif" width="13%" alt="DigiCat Sleeping" />
</p>

---

## 🌟 Key Features

### 1. Hi-Res 64×64 Sprite Engine (v3.0.0)
* **247 frames across 38 animation sequences** sourced from a professional ginger tabby sprite sheet, stored as RGB565 PROGMEM arrays.
* **3× Integer Scaled Rendering (192×192 px):** The hi-res span blitter renders each 64×64 sprite cell at 192×192 px on the 480×480 screen with zero distortion, crisp anti-aliasing, and ultra-fast rendering on the ESP32-S3.
* **Direction-Aware Locomotion & Flipping:** Authentic horizontal mirroring (`flipX`) and dedicated left/right animations (`cat_run_left`, `cat_slide_left`) allow DigiCat to traverse the runway deck naturally in either direction.
* **Rich Idle Personality (9 Sub-Animations):** Every 4–10 seconds, DigiCat randomly selects an idle activity:
  - Tail-wag sit front (primary idle)
  - Lick paw sitting front & lick paw lying
  - Meow sitting, lying, and standing
  - Scratch left ear & scratch right ear
  - Drowsy yawn
* **Happy Afar Reactions (3 Variants):** Sitting, standing-front, and standing-right tail-wags cycling every 1.5–4 seconds when happy or petted.
* **Aircraft Swat Routines (3 Variants):** Standing two-paw swipe, sitting right paw swat, and sitting left paw swat — rolled dynamically upon each aircraft encounter.
* **5 Randomised Sleep Poses:** Sleeping curl variant and left/right orientation locked for the night for natural sleeping variety.

### 2. 🛩️ Aero-Cat Flight Deck Co-Pilot Mode
* **Top Gun Military Intercept Mode:** When radar targets enter airspace, DigiCat dons gold aviator sunglasses and activates an animated mini radar scope complication.
* **Real-Time 6-Axis IMU Attitude Telemetry:**
  - Reads onboard QMI8658 IMU sensor data in real-time.
  - Live avionics readouts for **PITCH**, **ROLL**, and **GYRO HEADING**.
  - Tilting the physical hardware causes DigiCat to lean and slide dynamically along the runway surface.

### 3. Live Overhead Aircraft Tracking & Paw Swatting
* **Gliding Twin-Engine Jet:** When an aircraft is detected flying overhead in close proximity ($\le 10\text{ km}$) via ADS-B/radar, a custom pixel art jet glides across the sky band ($Y = 175..205$).
* **Dual Contrails & Strobe Beacons:** Dual aerodynamic vapor contrails trail the aircraft across the sky with blinking red/green wingtip navigation strobes and a pill badge showing the flight's callsign and distance (`DLH123 · 8km`).
* **Runway Sprinting & Pursuit:** DigiCat tracks the plane's flight path, turning and sprinting along the runway deck to stay directly beneath it.
* **Paw Swipes & Claw Sparks:** DigiCat rears up and swats up at the jet. At the swipe apex, claw scratch sparks appear beneath the plane, accompanied by an avionics chirp as the aircraft performs an evasive altitude hop!
* **Touch Interaction:** Tapping directly on the overhead jet triggers an evasive jet dash and prompts DigiCat to perform a high leaping pounce to catch it.

### 4. Airfield Runway Deck & 3D Cast Shadow
* **Physical Runway Platform:** Asphalt deck between $Y = 342..382$ with dashed yellow centerline markings and perimeter beacon lights (amber on left, cyan on right).
* **Dynamic Cast Shadow:** Soft feathered oval drop shadow directly under DigiCat's paws. During leaps and jumps, the shadow remains on the runway surface, shrinking and fading with altitude for realistic 3D depth.
* **Surface Weather Reactivity:** The runway dynamically reflects weather conditions: dark slate asphalt in fair weather, glossy reflective wet surface with raindrop splash ripples during rain, and soft snow dust along the curb during snowfall.

### 5. Live Environmental Weather & Adaptive Accessories
* **Real-Time Weather Synchronization:** Directly reads live precipitation alerts from radar nowcasting (`PrecipTracker`) and Open-Meteo current condition codes:
  * **Night Sky Stars:** 18 glittering stars twinkling across the perimeter sky when night mode is active.
  * **Rain:** Slanted rain streaks with angle reacting to device IMU tilt + ground splash ripples.
  * **Thunderstorms:** Fast heavy rain combined with periodic 70ms atmospheric lightning flashes and branching discharge bolts.
  * **Snowfall:** Soft snowflakes with sinusoidal wind drift and IMU tilt responsiveness.
* **Non-Destructive Weather Accessories:**
  * **Rain & Thunderstorms:** Clean scanline-rendered umbrella held upright in front paw during calm ground states, plus pitched beach parasol shelter beside the sleeping cat loaf.
  * **Snow & Freezing Weather ($\le 2^\circ\text{C}$):** Cozy red & cream knit winter scarf with a fluttering tassel tail around DigiCat's neck.
  * **Clear Skies:** Gold aviator goggles / sunglasses during tactical airspace alerts.

### 6. Extended Night Wake & Natural Gradual Sleep
* **2-Minute Night Wake Window:** Interacting with DigiCat during night hours (tapping, stroking, feeding, or calling him back) keeps him active and playful for 2 full minutes with full daytime autonomy (patrolling, jumping, stretching, grooming, tracking flights).
* **Gradual Sleep Wind-Down:** During the last 20 seconds of the wake window without user interaction, DigiCat yawns, stretches, and slows down idle blinking before gently curling into a sleeping loaf with a quiet goodnight purr.
* **Morning Wake-Up Stretch:** Tapping a sleeping cat triggers a wake-up stretch, chirping purr, and friendly greeting.

### 7. Autonomous AI Cat Brain with Free Will
Unlike static digital pets, DigiCat has autonomous decision-making:
* **Multi-Side Entrance:** Whenever you swipe up to open the Pet Drawer while awake, DigiCat runs in from either the left or right edge with a fast, energetic trot.
* **Active Life on Screen:** Every 6–12 seconds, DigiCat chooses an activity on his own:
  * Strolling to a new spot across the airfield deck (`X = 140..340`).
  * Pouncing and leaping into the air after imaginary moths.
  * Sitting and washing his face with his paw.
  * Stretching his spine and claws with big cat yoga.
* **Airfield Excursions:** DigiCat can decide to leave the screen to explore the airfield hangar or chase dragonflies outside. He leaves behind an animated radar pulse and a humorous status note in his speech bubble.
* **Return When Called:** Tapping anywhere on the screen, clicking Feed/Pet, or tapping the chassis immediately summons DigiCat back! He rushes in at high speed, chirps happily (`BEEP_PET_CHIRP`), and greets you.

### 8. Interactive Mini-Games & Multi-Zone Petting (v3.8.0)
* **🔴 Laser Pointer Chase Mode**: Tap the laser tool or drag your finger across the display to beam an active laser pointer dot. DigiCat stalks the dot with inverse kinematics, crouches, and pounces when in range!
* **🐟 Fish Treat Toss Mini-Game**: Toss crunchy fish treats across the runway. The treats follow realistic parabolic ballistic trajectories, bounce against the floor deck, and trigger delightful munching sequences.
* **🐾 Multi-Zone Tactile Petting**: Context-sensitive touch zones across DigiCat's body:
  - **Chin Scratching**: Triggers blissful closed-eye purring and chirps.
  - **Ear Rubs**: Prompts ear wiggles and affectionate body leans.
  - **Belly Tickling**: Playful kicks or rolling paws.
  - **Tail Swish**: Dynamic swishing and playful reactions.
* **🍃 Living Ambient Ecosystem**: Dynamic procedural environment populated by meandering butterflies, fluttering birds across the horizon, falling autumn leaves, and floating atmospheric dust motes.
* **📜 Typewriter Dialogue Engine**: Retro word-wrapped dialogue bubble engine rendering AI thoughts and banter character-by-character with typewriter sound ticks.
* **🕒 Clock Screen Peek Cameo**: An ambient DigiCat cameo resting softly on the lower bezel of the Astronomical Clock dial, complete with rhythmic breathing and responsive eye-tracking.

### 9. Virtual Pet Mechanics & Aviation XP
* **Live HUD Status:** Displays real-time **Happiness (0–100%)**, **Hunger (0–100%)**, and **XP** (flights tracked).
* **Treat Feeding:** Double-tap or tap the `[ 🍖 FEED TREAT ]` button to feed a crispy fish cracker snack, restoring hunger and happiness.
* **Aviation Rank Progression:** Tracking overhead aircraft awards XP, promoting DigiCat through ranks:
  * **Kitten Cadet** (*Mačací kadet / Kočičí kadet*)
  * **Radar Navigator** (*Radarový navigátor*)
  * **Airspace Ace** (*Letecké eso*)

### 10. Google Gemini Live AI & Offline Fallback
* **Google Gemini AI Integration:** Connect an optional free Google Gemini Flash API key to generate witty, live contextual remarks in Slovak, Czech, or English tailored to current overhead flights, weather conditions, and hunger levels.
* **Dynamic Model Discovery:** Automatically handles fallback across Google Gemini Flash API endpoints (`gemini-2.5-flash`, `gemini-3-flash-preview`).
* **100% Offline Intelligence:** Operates fully without internet using a rich built-in library of localized multilingual dialogues.

### 11. Web Dashboard Remote Control
* Toggle button in the Remote Control card on the web dashboard (`POST /api/pet/toggle`) to show or hide the DigiCat companion drawer directly from any web browser over Wi-Fi.

---

## 🖐️ Gesture & Control Guide

| Action | Result |
| :--- | :--- |
| **Swipe Up from Bottom Edge** | Opens the full-screen DigiCat Pet Companion Drawer. |
| **Drag Finger across Floor** | Activates red Laser Pointer; DigiCat stalks and pounces! |
| **Tap Fish Bowl / Treat Button** | Flings a ballistic fish treat with bounce physics! |
| **Touch Specific Body Parts** | Pets chin, ears, belly, or tail with custom animations. |
| **Tap on Overhead Aircraft** | Triggers evasive jet dash & cat jump/swat reaction! |
| **Tap anywhere on screen (when away)** | Calls DigiCat back from his airfield excursion! |
| **Swipe Down from Top Rim** | Closes the Pet Drawer. |

---

## 📜 Attribution & License
DigiCat visual styling and virtual pet game mechanics are inspired by and credited to [aquascape123/digicat](https://github.com/aquascape123/digicat) under the **MIT License**.
