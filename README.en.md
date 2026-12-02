# Beihuan Racing

[简体中文](README.md) · [Play online](https://fanhuawuhen.github.io/beihuan-racing/)

Beihuan Racing is a browser-based time trial on the 20.832 km Nürburgring Nordschleife T13 layout. The car is based on the Xiaomi SU7 Ultra Prototype.

## Playing

- Open the online game or download `index.html` from this repository and open it offline. A browser with WebGL 2 support is required.
- On a keyboard, use `W / S` for throttle and braking, `A / D` for steering, Space for the handbrake, `C` for the camera, and Esc to pause. On a compatible gamepad, steer with the left stick and use the right and left triggers for throttle and braking.
- On a phone, enable tilt steering in landscape. Raise the right edge to turn left or the left edge to turn right. Touch the left side to brake or reverse and the right side to accelerate. Portrait mode offers touch steering. Rotating the screen keeps the lap timer running.
- Use the feedback test in Phone Controls to check road feedback. Browsers with the Web Vibration API use the phone's motor. iPhone Safari and other browsers without that API use a brief sound and a screen-edge cue.
- Cockpit is the default camera. After finishing, select the current-lap replay. The leaderboard can replay the latest lap and any top-three entries with archived data. Scores and player replays are stored in the current browser.
- Ghost Replay includes a dry-weather AI lap and a real-car reference. The orange marker on the overview map identifies the bridge carrying Xiaomi branding between Aremberg and Fuchsröhre.

## Updating GitHub Pages

Run these commands from the development workspace that contains both `开发/` and `beihuan-racing/`. The first command installs the locked dependencies before the first build. Publishing requires write access to the GitHub repository.

```sh
npm --prefix 开发 ci
npm --prefix 开发 run deploy
```

For subsequent updates, run the second command. It synchronizes the release branch, rebuilds the standalone page, and pushes the updated `index.html` to `main` for GitHub Pages to deploy. The release checkout needs a clean `main` branch. To check authentication, run `git -C beihuan-racing push --dry-run origin main`.

Track geometry is based on OpenStreetMap data (ODbL 1.0). Elevation data comes from Mapzen Terrain Tiles. Car model credit goes to MattDoesBlender (CC BY 4.0).
