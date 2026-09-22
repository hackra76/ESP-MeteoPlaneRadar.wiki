# Virtual Pet Companion: DigiCat 🐱

**DigiCat** is a full-body animated virtual companion and tactical airfield co-pilot built directly into the **ESP-MeteoPlaneRadar**. Designed as an homage to classic retro virtual pets, DigiCat lives on your 2.1" round touchscreen display — powered by a professional **64×64 RGBA ginger cat sprite sheet** with **17 animation sequences and 113 frames**.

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

### 1. Professional Hi-Res 64×64 Sprite Engine (v2.0.7+)
* **113 frames across 17 animation sequences** sourced from a professional ginger tabby PACK sprite sheet, stored as RGB565 PROGMEM arrays (~904 KB, 14.7% of 6 MB app slot).
* **3× Integer Scaled Rendering (192×192 px):** The hi-res span blitter scales each 64×64 sprite cell to 192×192 px on screen using pixel-perfect 3× integer scaling — crisp, artifact-free, < 0.5 ms render time on the ESP32-S3.
* **Frame Interpolation (PIL + NumPy):** Walk cycle (6→12 frames), Happy tail wag (5→10 frames), and Sleep breathing (2→10 frames) are interpolated for smooth, fluid motion.
* **Direction-Aware Horizontal Flipping (`flipX`):** The sprite engine mirrors sprites horizontally in real time, allowing DigiCat to face left or right without doubling memory footprint.
* **17 Complete Animation Sequences:**

| Array | Row | Description |
| :--- | :---: | :--- |
| `cat_idle` | 20 | Tail wag sit front — primary idle |
| `cat_idle_lick` | 13 | Lick paw sitting front — groom sub-anim |
| `cat_idle_meow` | 15 | Meow sit front — idle sub-anim |
| `cat_idle_scratch` | 18 | Scratch sit left paw — idle fidget |
| `cat_yawn` | 44 | Yawn sit front — drowsy / pre-sleep |
| `cat_happy` | 20 | Tail wag sit front — happy / petted |
| `cat_watch_plane` | 23 | Tail wag sit right — watching sky |
| `cat_hiss` | 62 | Hiss front right — scared / defensive |
| `cat_walk` | 6 | Walk right — patrol / leaving |
| `cat_run` | 11 | Running right — entering fast |
| `cat_going_to_sleep` | 7 | Going to sleep — transition / stretch |
| `cat_sleep` | 46 | Sleep 1 right front — sleep loop |
| `cat_eat` | 60 | Eat food stand right — eating |
| `cat_swat` | 36 | Right paw swipe stand right — swat at plane |
| `cat_jump` | 65 | Jump right — jump state |
| `cat_cling` | 66 | On hind legs — cling to bezel rim |
| `cat_slide` | 29 | Tail wag lie right — slide / surf |

* **Idle Personality Cycling:** Every 4–10 seconds DigiCat randomly switches between tail-wag sitting (63%), licking paw (20%), meowing (10%), or scratching ear (7%) for a lively, unpredictable personality.
* **Sleep Transition:** `cat_going_to_sleep` plays the full lying-down sequence before looping the `cat_sleep` breathing animation.

### 2. Live Overhead Aircraft Tracking & Paw Swatting
* **Gliding Twin-Engine Jet:** When an aircraft is detected flying overhead in close proximity ($\le 10\text{ km}$) via ADS-B/radar, a custom $28\times14$ pixel art jet (rendered $2\times$ scale at $56\times28$ px) glides across the sky band ($Y = 175..205$).
* **Dual Contrails & Strobe Beacons:** Dual aerodynamic vapor contrails trail the aircraft across the sky with blinking red/green wingtip navigation strobes and a pill badge showing the flight's callsign and distance (`DLH123 · 8km`).
* **Runway Flight Chasing & Natural Cooldown:** DigiCat tracks the plane's flight path, turning and sprinting along the runway deck to stay directly beneath it. After an active swatting routine, a natural cooldown timer allows DigiCat to rest and resume independent activities.
* **Paw Swipes & Claw Sparks (`CAT_STATE_SWAT`):** DigiCat rears up on hind paws and swats up at the jet. At the swipe apex, bright claw scratch sparks appear beneath the plane, accompanied by an avionics chirp as the aircraft performs an evasive altitude hop!
* **Touch Interaction:** Tapping directly on the overhead jet triggers an evasive jet altitude dash and prompts DigiCat to perform a high leaping pounce (`CAT_STATE_JUMP`) to catch it.
* **Perfect Speech Bubble Centering:** Speech bubble typography calculates exact vertical and horizontal bounding boxes, centering dialogues cleanly.

### 3. Airfield Runway Deck & 3D Cast Shadow
* **Physical Runway Platform:** Asphalt deck between $Y = 342..382$ with dashed yellow centerline markings and perimeter beacon lights (amber on left, cyan on right).
* **Dynamic Cast Shadow:** Soft feathered oval drop shadow directly under DigiCat's paws without any hollow cutouts. During leaps and jumps (`CAT_STATE_JUMP`), the shadow remains on the runway surface, shrinking and fading with altitude for realistic 3D depth.
* **Surface Weather Reactivity:** The runway dynamically reflects weather conditions: dark slate asphalt in fair weather, glossy reflective wet surface with raindrop splash rings during rain, and soft snow dust along the curb during snowfall.

### 4. Live Environmental Weather & Adaptive Accessories
* **Real-Time Weather Synchronization:** Directly reads live precipitation alerts from radar nowcasting (`PrecipTracker`) and Open-Meteo current condition codes:
  * **Night Sky Stars:** 18 glittering stars twinkling across the perimeter sky when night mode is active.
  * **Rain:** 22 slanted rain streaks with angle reacting to device IMU tilt + ground splash ripples.
  * **Thunderstorms:** Fast heavy rain combined with periodic 70ms atmospheric lightning flashes and branching discharge bolts.
  * **Snowfall:** 22 soft snowflakes with sinusoidal wind drift and IMU tilt responsiveness.
* **Non-Destructive Weather Accessories:**
  * **Rain & Thunderstorms:** Clean scanline-rendered yellow & red umbrella (`drawUmbrellaCanopy`) with zero destructive masks; pitched beach parasol shelter stands beside and above the sleeping cat loaf; handheld umbrella held upright in front paw during calm ground states (temporarily stowed during jumps, swats, and meals).
  * **Snow & Freezing Weather ($\le 2^\circ\text{C}$):** Cozy red & cream knit winter scarf with a fluttering tassel tail around DigiCat's neck.

### 5. Extended Night Wake & Natural Gradual Sleep
* **2-Minute Night Wake Window:** Interacting with DigiCat during night hours (tapping, stroking, feeding, or calling him back) keeps him active and playful for 2 full minutes with full daytime autonomy (patrolling, jumping, stretching, grooming, tracking flights).
* **Gradual Sleep Wind-Down:** During the last 20 seconds of the wake window without user interaction, DigiCat yawns, stretches, and slows down idle blinking before gently curling into a sleeping loaf with a quiet goodnight purr.
* **Morning Wake-Up Stretch:** Tapping a sleeping cat triggers a wake-up stretch, chirping purr, and friendly greeting.
* **Side-Entrance Animation:** Activating the pet screen while awake triggers the smooth side-entrance trot from offscreen.

### 6. Autonomous AI Cat Brain with Free Will
Unlike static digital pets, DigiCat has autonomous decision-making:
* **Multi-Side Entrance:** Whenever you swipe up to open the Pet Drawer while awake, DigiCat runs in from either the left or right edge with a fast, energetic trot.
* **Active Life on Screen:** Every 6–12 seconds, DigiCat chooses an activity on his own:
  * Strolling to a new spot across the airfield deck (`X = 140..340`).
  * Pouncing and leaping into the air after imaginary moths.
  * Sitting and washing his face with his paw.
  * Stretching his spine and claws with big cat yoga.
* **Airfield Excursions:** DigiCat can decide to leave the screen to explore the airfield hangar or chase dragonflies outside. He leaves behind an animated radar pulse and a humorous status note in his speech bubble.
* **Return When Called:** Tapping anywhere on the screen, clicking Feed/Pet, or tapping the chassis immediately summons DigiCat back! He rushes in at high speed, chirps happily (`BEEP_PET_CHIRP`), and greets you.

### 7. Virtual Pet Mechanics & Aviation XP
* **Live HUD Status:** Displays real-time **Happiness (0–100%)**, **Hunger (0–100%)**, and **XP** (flights tracked).
* **Interactive Petting:** Continuous touch / drag petting creates a springy physical lean towards your finger with floating hearts and gentle purring vibration pulses.
* **Treat Feeding:** Double-tap or tap the `[ 🍖 FEED TREAT ]` button to feed a crispy fish cracker snack, restoring hunger and happiness.
* **Aviation Rank Progression:** Tracking overhead aircraft awards XP, promoting DigiCat through ranks:
  * **Kitten Cadet** (*Mačací kadet / Kočičí kadet*)
  * **Radar Navigator** (*Radarový navigátor*)
  * **Airspace Ace** (*Letecké eso*)

### 8. Web Dashboard Remote Control
* Toggle button in the Remote Control card on the web dashboard to show or hide the DigiCat companion drawer directly from any web browser over Wi-Fi.

### 9. Google Gemini Live AI & Offline Fallback
* **Google Gemini AI Integration:** Connect your free Gemini API key to generate witty, live contextual remarks in Slovak, Czech, or English tailored to current overhead flights, weather conditions, and hunger levels.
* **100% Offline Intelligence:** Operates fully without internet using a rich built-in library of localized multilingual dialogues.

---

## 🖐️ Gesture & Control Guide

| Action | Result |
| :--- | :--- |
| **Swipe Up from Bottom Edge** | Opens the full-screen DigiCat Pet Companion Drawer. |
| **Tap on Overhead Aircraft** | Triggers evasive jet dash & cat jump/swat reaction! |
| **Tap anywhere on screen (when away)** | Calls DigiCat back from his airfield excursion! |
| **Tap on DigiCat / [👋 PET / TALK]** | Pets DigiCat (triggers happy jump, blush, hearts, purring chirp). |
| **Tap on [🍖 FEED TREAT]** | Drops a golden fish cracker for DigiCat to eat. |
| **Swipe Down from Top Rim** | Closes the Pet Drawer. |

---

## 📜 Attribution & License
DigiCat visual styling and virtual pet game mechanics are inspired by and credited to [aquascape123/digicat](https://github.com/aquascape123/digicat) under the **MIT License**.
