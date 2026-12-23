# 3D 交互圣诞树

在线预览（链接由 GitHub Actions 自动更新）：
<!-- PAGES_LINKS_START -->
- [index.html](https://blakeli6.github.io/3D-Christmas-Tree/)
<!-- PAGES_LINKS_END -->

基于纯 HTML5 Canvas、CSS 和原生 JavaScript 实现的轻量级 3D 交互圣诞树——零依赖，无需构建工具，双击即可打开预览。

## 功能特点

- **开屏文字动画**：飘雪背景下文字从左到右柔和浮现（英文版为花体字 *"A 3D Christmas Tree"*）。
- **逐层出场效果**：点击屏幕任意位置后，金色丝带带着光头从树底螺旋绕至树顶并点亮五角星，随后绿色松针与闪烁彩灯依次浮现。
- **3D 交互操作**：
  - 鼠标拖拽旋转视角，滚轮缩放远近
  - **散开 / 聚成树（Disperse / Assemble）**：在随机球体粒子与圣诞树形态之间平滑切换
  - **暂停旋转 / 继续旋转（Pause / Resume）**：控制自动旋转
  - **重播（Replay）**：重新播放开场文字与出场动画（不打断当前音乐播放）
- **左上角迷你黑胶唱片**：内置封面图（`cover.jpg`）与循环背景音乐（`music.mp3`），点击唱片可随时播放或暂停，音乐默认无限循环。

## 文件说明

- `index.html` — 英文版页面
- `cover.jpg` — 黑胶唱片封面图
- `music.mp3` — 背景音乐文件

## 使用方式

直接用浏览器打开 `index.html`，或者通过 **GitHub Pages** 部署（`Settings → Pages → Deploy from a branch → main / (root)`）。

> 提示：大多数浏览器会默认拦截页面加载时的有声自动播放；如果打开时音乐没有立即响起，在页面任意位置点击或轻触一次即可自动开始播放。

---

# A 3D Christmas Tree

Live preview (auto-updated by GitHub Actions):
<!-- PAGES_LINKS_START -->
- [index.html](https://blakeli6.github.io/3D-Christmas-Tree/)
<!-- PAGES_LINKS_END -->

A lightweight, interactive 3D Christmas tree built with pure HTML5 Canvas, CSS, and vanilla JavaScript — zero dependencies, no build step required.

## Features

- **Cursive Intro Reveal**: *"A 3D Christmas Tree"* fades in softly from left to right over falling snow.
- **Sequential Opening Animation**: Click anywhere to begin — a golden ribbon spirals upward to light the top star, followed by emerald foliage and twinkling fairy lights.
- **Interactive 3D View**:
  - Drag to rotate, scroll to zoom
  - **Disperse / Assemble**: Switch between a floating sphere of particles and the tree shape
  - **Pause / Resume**: Toggle auto-rotation
  - **Replay**: Watch the opening animation again
- **Mini Vinyl Player**: Top-left spinning vinyl record featuring album art (`cover.jpg`) and background music (`music.mp3`). Click the record to play or pause.

## Files

- `index.html` — The full 3D scene, animations, and UI
- `cover.jpg` — Album cover for the vinyl record
- `music.mp3` — Background music track

## Usage

Open `index.html` directly in a browser, or deploy the folder with **GitHub Pages** (`Settings → Pages → Deploy from a branch → main / (root)`).

> Note: Most browsers block unmuted autoplay before interaction; if music doesn't start immediately on load, it begins automatically on the first click or tap anywhere on the page.
