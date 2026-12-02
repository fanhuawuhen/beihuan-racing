# 北环竞速

[English](README.en.md) · [在线游玩](https://fanhuawuhen.github.io/beihuan-racing/)

《北环竞速》是一款浏览器单圈计时游戏。赛道为 20.832 公里的纽博格林北环 T13 布局，车辆以小米 SU7 Ultra 原型车为参考。

## 游玩

- 在浏览器打开在线版，或下载本仓库的 `index.html` 直接离线运行。需要支持 WebGL 2 的浏览器。
- 键盘使用 `W / S` 加速或刹车，`A / D` 转向，空格手刹，`C` 切换视角，`Esc` 暂停。兼容手柄使用右扳机加速，左扳机制动，左摇杆转向。
- 手机横握时可开启重力转向。抬高右边左转，抬高左边右转，屏幕左侧刹车或倒车，右侧加速。竖屏可用触屏转向，旋转屏幕时比赛计时继续。
- 「手机控制 → 测试反馈」可检查路感。支持网页震动的浏览器使用手机马达，iPhone Safari 等浏览器使用屏幕边缘和短音效。
- 驾驶舱是默认视角。完赛后点「回看本圈」。积分榜可回看最近一圈和已保存轨迹的前三名成绩。成绩与玩家轨迹保存在当前浏览器。
- 「幽灵实况」内置晴天 AI 圈和实车参考。全圈地图的橙色标记是 Aremberg 与 Fuchsröhre 之间的小米广告桥。

## 更新 GitHub Pages

在同时包含 `开发/` 和 `beihuan-racing/` 的开发工作区根目录运行以下命令。首次构建前在 `开发/` 安装锁定的依赖，发布需要该 GitHub 仓库的推送权限。

```sh
npm --prefix 开发 ci
npm --prefix 开发 run deploy
```

日常只需运行第二条命令。脚本会同步发布分支、重新构建单文件，并把更新后的 `index.html` 推送到 `main`。GitHub Pages 会自动部署。发布目录应处于干净的 `main` 分支。可以用 `git -C beihuan-racing push --dry-run origin main` 检查认证。

赛道几何来自 OpenStreetMap（ODbL 1.0），地形高程来自 Mapzen Terrain Tiles。车模署名 MattDoesBlender（CC BY 4.0）。
