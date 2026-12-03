# Beihuan Racing

[简体中文](README.md) · [Play online](https://fanhuawuhen.github.io/beihuan-racing/)

Drive a triple-motor, all-wheel-drive race car based on the Xiaomi SU7 Ultra Prototype in a single-lap time trial on the 20.832 km Nürburgring Nordschleife T13 layout. The course has four timed sectors, and the current dry-weather AI reference lap is **06:11.548**. Open the quick guide (玩法说明) on the main menu for a summary of the controls and replay options.

The T13 Test & Performance Center sits next to the timing line. Both Karussell turns have inner banked concrete lanes, and the larger turn blends into the outer asphalt. The overview map marks the advertising bridges, and the HUD names notable sections as you approach.

## Start a time trial

1. Open the online game or download `index.html` from this repository and open it offline in a browser with WebGL 2 support. Use the online version to enable tilt steering on a phone.
2. On the main menu, choose dry or rainy weather and daytime, dusk, or night. The wet track has less grip, so leave more braking distance before a corner.
3. Leave Braking Guide (刹车引导) and Ghost (跟跑幽灵) enabled for your first lap. The reference selector (参考) switches between the in-game AI lap and a ghost reconstructed from real-car telemetry.
4. Select Start Time Trial (开始计时赛) and wait for the countdown. The default camera is Cockpit. You can also use Near Chase, Far Chase, or Hood.

The driving HUD shows lap time, sector times, speed, driving score, and your gap to the ghost. The translucent route preview covers the next 320 metres and shows the direction and distance to the next turn. The braking guide adds braking cues and target speeds. The overview map shows lap distance, sector markers, and the advertising bridges.

During a timed lap, the **FPS** counter in the upper-right corner updates every half second. Select FPS to hide or show the number. The browser remembers your choice.

In Cockpit view, the dashboard screen shows live throttle and brake input percentages and the steering wheel angle in degrees, to the left or right. In Near Chase, Far Chase, and Hood views, the same readings appear next to the speedometer in the lower-right corner.

### Spoken pace notes

1. Enable Spoken Pace Notes (语音路书) on the main menu and choose Chinese or English. If the browser offers one voice for that language, the game selects it automatically. If it offers several, choose one under Voice (音色). The game remembers your choice for each language.
2. Select Preview (试听) to hear a sample. Available voices depend on your browser. Voices marked 联网 require an internet connection.
3. On a timed lap, the game uses your speed to time calls for sharp corners and hairpins. It aims to finish each call about 150 metres before the first corner. Nearby corners are grouped into one call that gives their directions and the distances between them. Game audio briefly drops during each call.

## Driving controls

| Action | Keyboard | Standard-mapped gamepad |
| --- | --- | --- |
| Accelerate | `W` / `↑` | `RT` / `R2` / `ZR` |
| Brake / reverse | `S` / `↓` | `LT` / `L2` / `ZL` |
| Steer | `A` / `D` or `←` / `→` | Left stick or D-pad left / right |
| Handbrake | Space | `LB` / `L1` / `L` |
| Reset car | `R` | Top face button |
| Change camera | `C` | `RB` / `R1` / `R` |
| Start / pause | Enter / Esc | Menu / Options / Plus |
| Toggle audio, braking guide, and ghost | `M`, `B`, `G` | Corresponding on-screen controls |

Keep holding the brake after the car stops to reverse. Keyboard throttle and brake inputs are 100% while held and 0% when released. Analog triggers give continuous control of throttle and braking beyond the initial dead zone. You can also use D-pad up and down for throttle and braking. After connecting a controller, press any button on the game page and open the Gamepad panel to see the mapping and rumble support.

### Phone controls and tilt steering

- **Pedal modes.** Choose a mode on the main menu or under Phone Controls (手机控制). The default button mode applies 100% while held. In linear mode, touching anywhere on a pedal applies input immediately, from about 10% at the bottom to 100% at the top. Drag to adjust and release to return to zero. The brake takes priority when both pedals are held. To reverse in linear mode, stop and hold the brake near the top. Your mode is saved in the browser.
- **Touch steering.** Use the direction buttons on the left and the two pedals on the right. The top toolbar contains Pause, Reset, Audio, and the camera selector.
- **Tilt steering.** Hold your phone in landscape, open Phone Controls, enable motion input (启用重力感应), and grant permission when prompted. Calibrate with the phone in your normal grip. Raise the right edge to turn left, or the left edge to turn right. The left pedal brakes and the right pedal accelerates.
- Portrait mode offers touch steering. The lap timer keeps running when the screen rotates. Select Fullscreen to use the mode available in your browser. On iPhone Safari, follow the in-game prompt to hide the toolbar or open the game from the Home Screen as a web app.
- Use Test Feedback under Phone Controls to check road feedback. Browsers that support web vibration can use the phone's motor. iPhone Safari uses screen-edge cues and short sounds. On iPhone Safari with Audio Session support, starting a race or replay routes game audio through media volume. The in-game Audio toggle still controls sound.

## Scoring and leaderboard

Each lap starts at **100.0 points**. Drive through every checkpoint, then work on improving your time. The leaderboard keeps the ten highest-ranked completed laps. A higher driving score ranks first, with faster lap times breaking ties.

| Penalty | Points per event | Trigger |
| --- | ---: | --- |
| Guardrail contact | 0.10 / 0.50 / 1.00 | Three levels based on impact speed toward the guardrail. A single contact counts at its highest level |
| Reset | 5.00 | Resetting after the start returns the car to the latest checkpoint while the timer keeps running |
| Prolonged kerb contact | 0.30 | After 0.8 seconds along the edge while moving, then every 2 seconds |
| Leaving the track | 0.80 | After 0.45 seconds in the runoff area while moving, then every 1.5 seconds |
| Driving the wrong way | 1.00 | After 2 seconds above 9 km/h in the wrong direction, then every 3 seconds |
| Sustained drift | 0.01 | Above 24 km/h with at least 12° between the car's heading and travel direction for 0.45 seconds, once per loss of grip |

The finish screen shows your lap time, sector times, top and average speeds, and penalty breakdown. Scores and player replays are saved in the current browser.

## Ghosts and replays

- **Reference laps.** Open Ghost Replay (幽灵实况) from the main menu. Choose the dry-weather **06:11.548** AI run, Xiaomi's first **06:46.874** lap (October 28, 2024), or its second **06:22.091** lap (April 1, 2025). Each real-car ghost uses telemetry from its own onboard video, with position estimated along the track.
- **Race your own ghost.** After completing a lap, return to the main menu. In Reference (参考), select My Latest Lap (我的最近一圈) or a leaderboard entry with a saved replay. Enable Ghost (跟跑幽灵) and start a time trial. The blue ghost follows the recorded line, and the HUD shows the time gap at your current track position.
- **Your laps.** Select Replay This Lap (回看本圈) at the finish or Replay Latest Lap (回看最近一圈) on the leaderboard (积分榜). A top-three entry with saved replay data also offers a player replay from its lap details.
- **Playback.** Drag the timeline, pause or resume, select a speed from 0.5× to 4×, or switch cameras. On a keyboard, `←` / `→` skip five seconds. AI and player replays show steering, throttle, brake, and handbrake inputs. The real-car reference shows the available telemetry. In the AI replay, seek to around **01:14–01:16** to watch the car approach and pass under the Xiaomi bridge.
- **Compare onboard footage.** Get the first or second lap video from its official Weibo page, then open Compare Footage (对比原片…) in Ghost Replay and select the matching MP4 on your device. Sync by estimated track position or lap time, or switch to live driving for a side-by-side comparison. [Official first lap, 06:46.874](https://weibo.com/tv/show/1034:5094793886236718?from=old_pc_videoshow) · [Official second lap, 06:22.091](https://weibo.com/7871239944/PymfOgSdM)

## 3D garage

Open 3D Garage (3D 车库) from the main menu to see the bright yellow paint, black lightning graphics, and white wheels. Drag to rotate and use the mouse wheel or `+ / −` buttons to zoom. You can choose a front, side, or rear view, open the driver's door, or enter the cabin to inspect the driving position, instruments, seat, and roll cage.

Track data comes from [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL 1.0), with elevation from Mapzen Terrain Tiles. The recolored car model is by [MattDoesBlender](https://sketchfab.com/3d-models/xiaomi-su7-ultra-3aaba113ebfa4075b4be397a90f0fac6) under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
