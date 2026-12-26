# Beihuan Racing 2.1.11

[Play in China](https://beihuan.rth1.xyz/) · [Play on GitHub Pages](https://fanhuawuhen.github.io/beihuan-racing/) · [Open the workshop](https://fanhuawuhen.github.io/beihuan-racing/%E8%B5%9B%E8%BD%A6%E5%B7%A5%E5%9D%8A.html) · [简体中文](README.md)

[Shared car packs](https://pan.quark.cn/s/285f3537064a) · [Workshop video in Chinese](https://v.douyin.com/_wX_k5OdCM8/) · [Request a car](https://f.kdocs.cn/g/y8NHZKBh/) · [View the wishlist](https://www.kdocs.cn/l/clVtrKTSk9Sr)

Take the Xiaomi SU7 Ultra prototype, the production SU7 Ultra with the Track Package, or your own car around the Nürburgring Nordschleife. The **20.832 km** T13 lap has four timed sectors. Play with a keyboard, a gamepad, touch controls or tilt steering.

![SU7 Ultra approaching a right-hand bend](screenshots/nordschleife.jpg)

## Your first lap

- **Drive.** Select 开始计时赛. After the countdown, press `W` to accelerate, `A` / `D` to steer, `S` to brake, `C` to change views and `Esc` to pause.
- **Switch cars.** Download a ZIP from the [car library](https://pan.quark.cn/s/285f3537064a) and select 导入车包 on the home screen. Leave the ZIP intact. You can [request a car](https://f.kdocs.cn/g/y8NHZKBh/) or [check the wishlist](https://www.kdocs.cn/l/clVtrKTSk9Sr).
- **Explore the handling.** Open 物理手册 to see how the game calculates speed, drag, downforce, steering, tyre grip and weather. Choose adaptive, sport or simulation steering in 驾驶设置.
- **Chase a ghost.** From a standing start on dry asphalt, the AI scored 100 points in both the SU7 Ultra prototype (**06:09.932**) and the production car with the Track Package (**07:04.204**). The two cars share a 3D model and have separate physics and records. For an imported car, the AI practises difficult turns in the selected weather and makes five independent timed attempts. In fixed dry conditions it compares two driving styles. Choose 选用幽灵 to chase its fastest valid lap.

![Home screen with car, weather, ghost and physics guide controls](screenshots/menu.jpg)

## Make and share a car pack

After inspection in the [workshop](https://fanhuawuhen.github.io/beihuan-racing/%E8%B5%9B%E8%BD%A6%E5%B7%A5%E5%9D%8A.html), select 导出车包 and send the complete ZIP to a friend. Only distribute models you have permission to share and keep their credits. The recipient can load the file with 导入车包. For a local test, select 导入游戏并前往赛道.

The workshop accepts GLB, FBX, OBJ, glTF 2.0 and some USDZ models. You can browse [car models on Aigei](https://www.aigei.com/3d/model/qi_che_1/). Unpack downloaded source archives first. Select one model along with its textures and any `.mtl` or `.bin` files, or use **导入模型文件夹** to preserve subfolders.

1. Open **赛车工坊** from the home screen. For a new model, choose **新建车辆** → **导入原始车模** → **预览与准备配置**. To adjust an existing workshop ZIP, choose **导入车包微调**.
2. For optional AI assistance, copy the workshop prompt and attach a model you have permission to share in an external tool such as Doubao. Load the resulting `car.glb` and `car.json` separately with **导入优化车模** and **导入 car.json**. The workshop does not upload your model for you.
3. Check wheel alignment from the side and inspect the cockpit. Tune the chassis, powertrain, brakes and suspension, then preview the sound. Check the model credits, run inspection (验车) and export the car (导出车包).
4. Select **返回赛道**, import the **final ZIP exported by the workshop** and check the selected car before starting a lap.

The race-ready GLB limit is 9 MB (9,000,000 bytes). The configuration limit is 128 KiB. The workshop and game have separate local libraries. Keep a copy of your ZIP in case browser storage is restricted or cleared.

## The circuit

The T13 Test & Performance Center sits next to the timing line. Both Karussell turns have inner banked concrete lanes, and the larger turn blends into the outer asphalt. The overview map marks the advertising bridges, and the HUD names notable sections as you approach.

## Start a time trial

1. Open the game in a browser with WebGL 2. For offline use, save `index.html` and `赛车工坊.html` in the same folder and open each file directly. Use the online game for tilt steering.
2. On the main menu, choose a season, weather and time of day. Dynamic weather varies along the lap and can include snow in winter. The wet track has less grip, so leave more braking distance before a corner.
3. Leave Braking Guide (刹车引导) and Ghost (跟跑幽灵) enabled for your first lap. Choose the AI lap or a ghost reconstructed from onboard telemetry under Reference Lap (参考圈).
4. Select Start Time Trial (开始计时赛) and wait for the countdown. The default camera is Cockpit. You can also use Near Chase, Far Chase, or Hood.

The route preview shows the direction and distance to the next turn. The braking guide recommends a line, braking points and speeds for your car and the weather. The lower instrument cluster shows speed and powertrain data. Under Driving Settings (驾驶设置), adjust the preview distance, starting camera, car detail and track detail.

During a timed lap, the **FPS** counter in the upper-right corner updates every half second. Select FPS to hide or show the number. The browser remembers your choice.

For compatible cars, select manual shifting before the start and use `E` to shift up or `Q` to shift down. On touchscreens, use `＋ / −`. Enable regenerative braking under Driving Settings if the car supports it. To change the suspension of an imported car, tune it in the workshop and import the new ZIP.

### Spoken pace notes

1. Open Driving Settings (驾驶设置) → Pace Notes (领航路书), enable voice calls (语音播报) and choose a language and voice. Distance mode calls out metres and turn names. In rally mode, lower numbers indicate tighter turns.
2. Select Preview (试听) to hear a sample. Available voices depend on your browser. Voices marked 联网 require an internet connection.
3. Your speed determines when calls play. The game lowers other audio during each call.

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

Keep holding the brake after stopping to reverse. Driving Settings lets you adjust keyboard throttle and brake response separately. Hold `Shift` to cap pedal input at 35%. Analog triggers provide continuous control. Press a controller button, then open the Gamepad panel to check mappings and vibration support.

### Phone controls and tilt steering

- **Pedals.** Choose button or linear mode under Phone Controls (手机控制). Button mode applies full input. In linear mode, slide up or down to adjust the pressure. Release to return to zero. Braking takes priority when both pedals are held.
- **Touch steering.** Use the arrow buttons while pressing a pedal. Under **调整触控布局**, drag a button to move it or pull its lower-right corner to resize it.
- **Tilt steering.** Hold your phone in landscape, open Phone Controls, enable motion input (启用重力感应), and grant permission when prompted. Calibrate with the phone in your normal grip. Raise the right edge to turn left, or the left edge to turn right. The left pedal brakes and the right pedal accelerates.
- Portrait mode offers touch steering. The lap timer keeps running when the screen rotates. Select Fullscreen to use the mode available in your browser. On iPhone Safari, follow the in-game prompt to hide the toolbar or open the game from the Home Screen as a web app.
- Use Test Feedback under Phone Controls to check road feedback. Browsers that support web vibration can use the phone's motor. iPhone Safari uses screen-edge cues and short sounds. On iPhone Safari with Audio Session support, starting a race or replay routes game audio through media volume. The in-game Audio toggle still controls sound.

## Scoring and leaderboard

Each lap starts at **100.0 points**. Each local leaderboard view shows the top ten finishers by score, with lap time breaking ties. Open Standings (开放总榜) includes different cars. Choose 同车、调校与天气 to compare matching cars, setups and weather, or 历史规则 for earlier rules.

| Penalty | Points per event | Trigger |
| --- | ---: | --- |
| Guardrail contact | 0.10 / 0.50 / 1.00 | Three levels based on impact speed toward the guardrail. A single contact counts at its highest level |
| Reset | 5.00 | Resetting after the start returns the car to the latest checkpoint while the timer keeps running |
| Prolonged kerb contact | 0.30 | After 20 m, then every additional 50 m. Driving 6 m clear of the kerb resets the count |
| Leaving the track | 0.80 | After 0.45 seconds in the runoff area while moving, then every 1.5 seconds |
| Driving the wrong way | 1.00 | After 2 seconds above 9 km/h in the wrong direction, then every 3 seconds |
| Sustained drift | 0.01 | Above 24 km/h with at least 12° between the car's heading and travel direction for 0.45 seconds, once per loss of grip |

The finish screen shows your lap time, sector times, top and average speeds, and penalty breakdown. Scores and player replays are saved in the current browser.

## Ghosts and replays

![Cockpit replay with route, pedal inputs and G meter](screenshots/cockpit.jpg)

- **Reference laps.** Open Ghost Replay (幽灵实况) from the main menu. Choose either built-in AI run, Xiaomi's first **06:46.874** lap (October 28, 2024), or its second **06:22.091** lap (April 1, 2025). Each real-car ghost uses telemetry from its own onboard video, with position estimated along the track. [Official Nürburgring laps](https://www.nuerburgring.de/info/nuerburgring/records?locale=en) use a flying start. The production car ran **07:04.957** with the Track Package.
- **Race your own ghost.** Select a saved lap under 参考圈, enable 跟跑幽灵 and start a time trial. The HUD shows the time difference at your current position.
- **Watch a lap.** Select 回看本圈 at the finish or 回看最近一圈 on the leaderboard. Select 回放 for entries with a saved trajectory. If you remove the car, the default model can still follow its recorded path.
- **Playback.** Drag the timeline, pause, adjust playback speed or switch cameras. `←` and `→` skip five seconds. AI and player replays show driving inputs. Real-car references show available telemetry.
- **Compare onboard footage.** Get the first or second lap video from its official Weibo page, then open Compare Footage (对比原片…) in Ghost Replay and select the matching MP4 on your device. Sync by estimated track position or lap time, or switch to live driving for a side-by-side comparison. [Official first lap, 06:46.874](https://weibo.com/tv/show/1034:5094793886236718?from=old_pc_videoshow) · [Official second lap, 06:22.091](https://weibo.com/7871239944/PymfOgSdM)

## 3D garage

Open 3D Garage (3D 车库) to see the selected car. Drag to rotate and use the wheel or `+ / −` buttons to zoom. You can open the driver’s door and enter the built-in car. Available controls vary for imported models.

## Credits and licenses

- [Xiaomi Su7 Ultra](https://sketchfab.com/3d-models/xiaomi-su7-ultra-3aaba113ebfa4075b4be397a90f0fac6) by MattDoesBlender, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The game uses selected parts, converted coordinates and a new paint scheme. Imported models retain their own licenses and credits.
- Track geometry via [Racetrack Atlas](https://racetrackatlas.com/assets/circuits/geometry.json), © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), licensed under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Elevation comes from [Mapzen Terrain Tiles](https://registry.opendata.aws/terrain-tiles/). See [terrain data credits](https://github.com/tilezen/joerd/blob/master/docs/attribution.md).
- Both pages use Three.js. The game uses meshoptimizer for vehicle detail levels. The workshop uses fflate for ZIP export. Each HTML file includes the applicable MIT notices.
