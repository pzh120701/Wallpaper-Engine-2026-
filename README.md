# 音频响应壁纸合集 · Audio-Reactive Wallpapers

收录 4 款 **Wallpaper Engine** 音频响应 / 音乐可视化壁纸的完整工程目录，按 Steam 创意工坊 ID 组织。每款都自带 `project.json`、`preview.gif` 及全部本地资源（字体、着色器、脚本、多语言文件等），可直接导入 Wallpaper Engine 使用。

> 说明：本仓库为原作工程的备份与收录，**版权归各原作者所有**，详见文末「版权与来源」。

---

## 壁纸一览

| 预览 | 名称 | 类型 | 核心特性 | 创意工坊 |
| :---: | --- | --- | --- | --- |
| <img src="3768505802/preview.gif" width="220" alt="Liquid Glass 预览"/> | **Liquid Glass {Color Customizable}** | Scene | 液态玻璃 / 毛玻璃质感，支持自定义配色与预设；音频可视化、数字时钟、专辑封面 | [3768505802](https://steamcommunity.com/sharedfiles/filedetails/?id=3768505802) |
| <img src="3829782620/preview.gif" width="220" alt="Still 预览"/> | **Still - Minimal Wallpaper for Your Focus** | Web | 极简专注玻璃壁纸：随音乐取色的缓动光晕、低频脉冲、胶片颗粒、时钟、今日待办、灵动岛式音乐胶囊；右上角玻璃按钮进入设置 | [3829782620](https://steamcommunity.com/sharedfiles/filedetails/?id=3829782620) |
| <img src="3837239839/preview.gif" width="220" alt="Kinetic Lyrics 预览"/> | **Kinetic Lyrics** | Web | 动态歌词排版：自动从 LRCLIB / 网易云拉取同步歌词，逐词飞入；38 种布局、22 种转场，跟随 Spotify 或任意 Wallpaper Engine 可识别的播放器 | [3837239839](https://steamcommunity.com/sharedfiles/filedetails/?id=3837239839) |
| <img src="3853088521/preview.gif" width="220" alt="Math Live Graph 预览"/> | **Math Live Graph – Audio Visualizer with Lyrics** | Web | 单色数学曲线实时由音乐生成公式（Desmos 风格），识别 build-up / drop / breakdown 并触发 Voronoi 碎屏等效果；同步歌词、3D 数学物体、傅里叶专辑封面绘制 | [3853088521](https://steamcommunity.com/sharedfiles/filedetails/?id=3853088521) |

---

## 各壁纸简介

### 1. Liquid Glass {Color Customizable}（`3768505802`）

Wallpaper Engine **Scene** 类型工程，由 `scene.pkg` 与 `shaders/blobsSM40/*.dxs` 着色器构成，主打 iOS 26 风格的液态玻璃 / 磨砂透明质感，内置音频响应、时钟、音乐播放信息，并可通过取色器与预设自定义颜色。

- 入口文件：`project.json`（`file: scene.json`）、`scene.pkg`、`shaders/`
- 作者：Kigorepo

### 2. Still - Minimal Wallpaper for Your Focus（`3829782620`）

**Web** 类型极简壁纸。柔和光晕会取专辑封面颜色，低音带动光 pulses；桌面右上角悬浮玻璃按钮展开完整设置面板（外观、背景、字体、时钟、天气、计时器、闹钟、待办等），所有设置即时保存。内置多语言文案（`locales/`，含简体中文 `zh.js`）与离线字体（`fonts/`，附字体授权文本）。

- 入口文件：`index.html`，主逻辑 `app.js`、`panel.js`、`layout.js`、`soundscape.js` 等
- 目录内附完整英文说明：`3829782620/README.md`

### 3. Kinetic Lyrics（`3837239839`）

**Web** 类型动态歌词壁纸。自动获取当前播放歌曲的同步歌词（LRCLIB、网易云），按句与逐词动画排版，提供 38 种布局、22 种转场及 Follow / Stream / Auto 相机模式，可随歌曲段落自动切换风格。

- 入口文件：`index.html`（单文件 Web 实现，约 250 KB）、`project.json`（含多语言设置项）
- 作者：Il-Kikkinu

### 4. Math Live Graph – Audio Visualizer with Lyrics（`3853088521`）

**Web** 类型数学可视化壁纸。约每 14 秒依据音乐情绪生成一条实时公式并键入 Desmos 风格输入框；`bass` / `mid` / `high` / `energy` / `beat` / `t` 均为实时变量。能识别递进、Drop、Breakdown，在强 Drop 时触发 Voronoi 碎屏；还包含同步歌词、3D 数学物体（gyroid、Menger sponge、tesseract、Mandelbulb）、傅里叶 epicycles 绘制专辑封面、BPM/调性查询等。

- 入口文件：`index.html`，本地桥接脚本 `live-graph-bridge.py`
- 目录内附完整说明：`3853088521/README.md`
- ⚠️ **光敏性癫痫警告**：原作者已标注 Epilepsy Warning，部分强闪 / 反色效果对光敏感人群不友好，请按需关闭高强度模式。

---

## 安装与使用

### 方式一：放入 Wallpaper Engine 项目目录

1. 通过 Steam 安装并启动 **Wallpaper Engine**。
2. 将本仓库中任意一个或多个编号目录（例如 `3829782620/`）整体复制到：

   ```text
   <Steam 安装目录>\steamapps\common\wallpaper_engine\projects\myprojects\
   ```

   每个编号目录即一款独立壁纸，请保持目录内部文件结构不变。
3. 回到 Wallpaper Engine，在「已安装 → 我的项目」中即可选中对应壁纸。
4. 在 Wallpaper Engine 设置中开启**音频捕捉 / 音频响应**，播放音乐即可看到壁纸随声音变化；歌词与歌曲信息类壁纸还需要 Wallpaper Engine 能读取到当前播放器（如 Spotify、网易云等）。

### 方式二：使用打包归档

根目录的 `wallpapers.7z` 是上述 4 款壁纸的压缩包，可用于 Wallpaper Engine 的「导入项目」或整体分发。

### 方式三：浏览器中预览（仅 Web 类）

`3829782620`、`3837239839`、`3853088521` 均为 Web 项目，可在其目录内启动本地静态服务器预览：

```bash
cd 3829782620
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

> 浏览器中没有 Wallpaper Engine 的音频 / 媒体 API，因此音频响应与实时歌词需要 Wallpaper Engine 环境（或使用 `3853088521/live-graph-bridge.py` 在 Linux + `linux-wallpaperengine` 下通过 PulseAudio/PipeWire 与 playerctl 提供音频和歌曲数据）。

---

## 目录结构

```text
.
├── README.md                       # 本说明
├── wallpapers.7z                   # 4 款壁纸的打包归档
├── 3768505802/                     # Liquid Glass（Scene）
│   ├── project.json
│   ├── preview.gif
│   ├── scene.pkg
│   └── shaders/blobsSM40/*.dxs
├── 3829782620/                     # Still（Web）
│   ├── project.json / preview.gif / README.md
│   ├── index.html + *.js + style.css
│   ├── fonts/（含 licenses/）
│   ├── locales/、thumbs/
├── 3837239839/                     # Kinetic Lyrics（Web）
│   └── index.html / project.json / preview.gif
└── 3853088521/                     # Math Live Graph（Web）
    ├── project.json / preview.gif / README.md
    ├── index.html / live-graph-bridge.py
    ├── fonts/（含 licenses/）
    ├── katex/（含 LICENSE.txt）
    └── three/（含 LICENSE.txt）
```

---

## 环境与依赖

- **运行平台**：Windows + Steam Wallpaper Engine（Scene 与 Web 类型均支持）；`3853088521/live-graph-bridge.py` 面向 Linux + `linux-wallpaperengine`，需要 `python3`、`parec`（PulseAudio/PipeWire），可选 `playerctl`、`numpy`。
- **离线资源**：各壁纸使用的字体与前端库已在各自目录内随包提供，授权文本见 `fonts/licenses/`、`katex/LICENSE.txt`、`three/LICENSE.txt`。
- **网络功能**：歌词拉取、BPM/曲风查询、天气等特性需要联网；断网时部分壁纸会退化为离线估算或占位内容。

---

## 版权与来源

这些壁纸均为 Steam 创意工坊上的第三方作品，此处仅作个人备份、收录与学习用途，**不主张任何著作权**。各项目版权与许可归原作者所有，字体与第三方库遵循其随附的原始许可证（多为 SIL Open Font License / MIT / Apache-2.0）。

- [Liquid Glass {Color Customizable} · Workshop 3768505802](https://steamcommunity.com/sharedfiles/filedetails/?id=3768505802)（作者 Kigorepo）
- [Still - Minimal Wallpaper for Your Focus · Workshop 3829782620](https://steamcommunity.com/sharedfiles/filedetails/?id=3829782620)
- [Kinetic Lyrics · Workshop 3837239839](https://steamcommunity.com/sharedfiles/filedetails/?id=3837239839)（作者 Il-Kikkinu）
- [Math Live Graph – Audio Visualizer with Lyrics · Workshop 3853088521](https://steamcommunity.com/sharedfiles/filedetails/?id=3853088521)

如你是原作者且不希望作品被收录，请提出移除请求，将立即删除对应目录。请勿将本仓库内容用于商业分发。
