# Game Design Document: DroneRacer

**3D Cyber-Arcade Mobile Drone Flight & Ring-Navigation Game**

| Project Field | Specification |
| :--- | :--- |
| **Game Title** | DroneRacer |
| **Developer / Author** | Mateo Fabbri (TopoFabbri) |
| **Repository** | `TopoFabbri/Moviles-TP2` |
| **Target Platform** | Android (Google Play Store distribution) |
| **Engine & Language** | Unity (C#) with Custom Android AAR Plugin (Java/Kotlin Gradle module) |
| **Genre** | 3D Cyber-Arcade Flight / Precision Ring Racer |
| **Camera & Orientation** | Third-Person Chase Perspective • Landscape Mobile Orientation with SafeArea support |

---

## 01. High Concept & Game Overview

**DroneRacer** is a 3D cyber-arcade mobile racing and precision flight game built for Android. Players pilot an agile quadcopter drone through aerial courses populated with target rings and environmental obstacles, leveraging native mobile motion sensors (accelerometer/gyroscope) alongside responsive touch controls. The experience blends immediate arcade pick-up-and-play responsiveness with progressive upgrade stats, level-based progression, and full Google Play Games Services integration.

### Core Design Pillars
* **Tactile Mobile Flight:** Dual-input support combining calibrated device tilt (accelerometer/gyroscope) with on-screen touch controls and haptic vibration feedback.
* **Cyber-Arcade Visual Identity:** Stylized 3D drone model with animated rotors, procedural tilt/hover motion, pooled VFX bursts, and distinct level skyboxes.
* **Session-Based Progression & Live Services:** Structured multi-level progression backed by upgradeable drone stats, Google Play Leaderboards, Cloud Save, Unity Analytics, and non-intrusive monetization.

---

## 02. Core Gameplay Loop & Mechanics

### 2.1 Gameplay Loop
1. **Pre-Flight & Setup:** Player selects an unlocked stage from the Level Selector, reviews target objectives, or spends earned currency in the Store to upgrade drone handling and performance stats.
2. **Active Flight & Ring Navigation:** Player pilots the drone forward through an aerial course, steering through target rings (`Targets`) to accumulate score while avoiding terrain, floors, and static/dynamic obstacles.
3. **Collision & Risk Management:** Precise collider tuning (scaled to 60% of visual mesh bounds for fair arcade forgiveness) rewards tight maneuvers, while hard impacts trigger collision states and haptic feedback.
4. **Stage Completion & Rewards:** Clearing the course transitions into the Level Finished state, recording completion time/score, submitting results to Google Play Leaderboards, syncing save data, and unlocking subsequent levels.

### 2.2 Modular Flight Physics & Drone Systems
Drone movement is decoupled into specialized flight modules coordinated by `DroneController`, allowing independent tuning of responsiveness and upgrade modifiers:

| Module / Controller | Responsibility in Gameplay |
| :--- | :--- |
| **`DroneController`** | Central coordinator linking input state, active stat upgrades, and modular physics components. |
| **`MoveModule` & `VelocityModule`** | Handles forward thrust, directional acceleration, speed clamping, and `Control`-stat responsiveness scaling. |
| **`RotationModule`** | Manages pitch, yaw, and roll angular interpolation aligned with player steering inputs. |
| **`GravityModule`** | Applies customizable downward force and lift compensation to maintain arcade flight feel. |
| **`DroneProceduralMotion`** | Drives visual banking, subtle hover oscillation, and rotor spin animations independent of physics colliders. |
| **`DroneCollisionController`** | Detects obstacle and boundary impacts, prevents high-speed physics tunneling, and triggers Game Over or feedback events. |

### 2.3 Controls & Mobile Hardware Integration
* **Accelerometer & Gyroscope Input (`AccelerometerHandler` & `UIGyroController`):** Reads device tilt vectors with calibration support and visual gyro alignment feedback on the HUD.
* **Touch & Action Input (Unity Input System & `InputListener`):** Supports touch-based steering, boost/throttle inputs, and global UI button listeners via `InputSystem_Actions`.
* **Haptic Feedback (`AndroidVibrator`):** Triggers native Android vibration pulses upon ring collection, UI interactions, and obstacle collisions.

---

## 03. Levels, Scenes & Progression

The game features a dedicated Main Menu scene, an onboarding tutorial stage, and four main playable levels with distinct lighting and skybox themes.

| Scene Name | Role & Gameplay Focus | Key Systems Active |
| :--- | :--- | :--- |
| **`MainMenu`** | Entry hub featuring Play, Level Selector, Store, Graphics Settings, Play Services, and Diagnostic Logger access. | `MainMenu`, `StoreMenuController`, `GraphicsMenuController`, `PlayServicesMenuController` |
| **`Level Tutorial`** | Guided onboarding introducing tilt/touch steering, altitude management, and ring traversal. | `TriggerPopup`, `HUDController`, `DroneController` |
| **`Level 1`** | Introductory course with wide ring spacing, baked lighting, and baseline obstacle layouts. | `TargetSpawner`, `LevelManager`, `LevelAnalyticsTracker` |
| **`Level 2`** | Intermediate course introducing tighter elevation transitions and denser obstacle placement. | `TargetCullingController`, `GameFeelDirector`, `VfxPoolService` |
| **`Level 3`** | Advanced course requiring sustained speed control and rapid lateral corrections. | `GOPool`, `ObstacleScore`, `AndroidVibrator` |
| **`Level 4`** | Capstone challenge combining high-speed ring sequences, narrow gates, and peak obstacle density. | Full gameplay suite + Leaderboard score submission |

### 3.1 Store & Drone Upgrades
Through `StoreMenuController` and persistent `GameSave` data, players can invest earned progression currency into upgrading their drone. Notably, the upgrade model includes a dedicated **Control** stat that directly interfaces with `VelocityModule` to tighten handling and lateral responsiveness during high-speed runs.

---

## 04. User Interface, Visuals & Audio

### 4.1 UI Flow & Adaptive Screen Layout
* **Safe Area Compliance (`SafeAreaHandler`):** Dynamically adjusts UI anchors symmetrically around device notches, camera cutouts, and rounded corners using `Screen.safeArea`.
* **State-Driven Menus:** Dedicated controllers for `HUDController`, `PauseMenuController` (with clean `Time.timeScale` restoration on exit), `GameOverMenuController`, `LevelFinishedMenuController`, and `PopupManager`.
* **Graphics & Thermal Management:** `GraphicsMenuController` backed by `GraphicsSettingsService` and Unity Adaptive Performance dynamically scales rendering resolution to prevent thermal throttling on mobile chipsets.

### 4.2 Visuals, Game Feel & Audio
* **Cyber-Arcade Aesthetic:** Custom cyber-arcade 3D drone chassis with spinning rotors, glowing race rings, crafted floor assets, and per-level skyboxes initialized via `SceneLookInitializer` and `Palette`.
* **Game Feel & VFX (`GameFeelDirector` & `VfxPoolService`):** Uses easing curves (`Ease.cs`) and pooled particle effects to punctuate ring passes and boosts without runtime garbage collection spikes.
* **Audio Architecture (`GameAudioService`):** Centralized audio service handling SFX playback for ring pickups, motor/rotor ambience, UI clicks, and collision cues.

---

## 05. Live Services, Monetization & Analytics

| Service / Integration | Implementation Details | Gameplay & Business Purpose |
| :--- | :--- | :--- |
| **Google Play Games Services (GPGS)** | `PlayServicesMenuController`, `LeaderboardManager`, `GPGSIds` | Player authentication, social leaderboards per level, and achievement/score tracking. |
| **Cloud Save System** | `CloudSaveService`, `GooglePlayCloudSaveProvider`, `CloudSavePopupController` | Synchronizes local `GameSave` progress with Google Play Cloud Save, including account-switch conflict resolution. |
| **Advertising (Unity LevelPlay)** | `AdService`, `LevelPlayAdProvider`, `AdUIOverlay` | Displays interstitial/rewarded mobile ads between sessions with clean UI overlay handling. |
| **In-App Purchases (No-Ads)** | `IAPService`, `IIAPService` (Unity Purchasing) | Offers a permanent **No Ads** entitlement that disables interstitial ad placements upon purchase or restore. |
| **Telemetry & Analytics** | `AnalyticsServiceManager`, `CompositeAnalyticsProvider`, `UnityAnalyticsProvider`, `LevelAnalyticsTracker` | Tracks level starts, completions, failures, and player progression funnels across Unity Analytics and GPGS. |
| **Native Android Plugin** | `PluginApp` (`TopoLogger` AAR) + `DiagnosticLogService` & `LoggerMenuController` | Custom Android library providing native diagnostic logging, file export, and an in-app debug console. |

---

## 06. Technical Architecture & Design Patterns

The Unity project is structured into decoupled assembly definitions (`Game.asmdef`, `Tools.asmdef`, and Editor assemblies) to enforce clean dependency boundaries and fast compilation.

| Pattern / System | Implementation in Codebase | Architectural Benefit |
| :--- | :--- | :--- |
| **Service Locator** | `ServiceProvider` (`Tools/ServiceProvider`) | Decouples core services (Audio, Ads, IAP, Analytics, Graphics, CloudSave, Diagnostics) without rigid singletons. |
| **Finite State Machine (FSM)** | `Tools/FSM` & `GameManager/GameStates` | Manages clean lifecycle transitions across `Menu`, `Playing`, `Paused`, `LevelFinished`, and `GameOver` states. |
| **Event-Driven Messaging** | `Tools/EventSystem` & `Game/Events` | Enables loose coupling between gameplay triggers, score counters, HUD updates, and analytics trackers. |
| **Object Pooling + Weighted Factory** | `GOPool`, `Tools/Pool`, `TargetSpawner`, `SpawnPoint` | Reuses rings, obstacles, and VFX from pre-warmed pools; supports weighted random prefab selection, spawn limits, intervals, and randomized axial rotation. |
| **Provider / Strategy Pattern** | `IAdService`, `ICloudSaveProvider`, `IAnalyticsProvider`, `IGraphicsStorage` | Allows seamless swapping between production SDKs (LevelPlay, GPGS) and mock/test providers. |
| **Performance Optimization** | `TargetCullingController` & `OcclusionCullingSetup` | Culls distant targets and configures static occlusion culling to sustain stable mobile frame rates. |
