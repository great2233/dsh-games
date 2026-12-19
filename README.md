# 暖阳小农场 · Sunny Hollow Farm

> 一款从暖烘烘的小屋开始的 2D 像素种田生活小游戏。**在线玩：https://great2233.github.io/dsh-games/sunny-farm/**

[![在线游玩](https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E7%8E%A9-%E6%9A%96%E9%98%B3%E5%B0%8F%E5%86%9C%E5%9C%BA-e9a83a)](https://great2233.github.io/dsh-games/sunny-farm/)
[![单文件](https://img.shields.io/badge/%E5%8D%95%E6%96%87%E4%BB%B6-9.78%20MB-6f8f5a)](https://great2233.github.io/dsh-games/sunny-farm/)
[![更新](https://img.shields.io/badge/%E7%AC%AC%E5%8D%81%E8%BD%AE-%E5%A4%A7%E5%B1%8F%E6%B8%85%E6%99%B0%20%C2%B7%20%E6%89%8B%E6%9F%84%20%C2%B7%20%E6%89%8B%E6%9C%BA%E6%A8%AA%E5%B1%8F-b8731f)](https://great2233.github.io/dsh-games/)

![暖阳小农场](https://great2233.github.io/dsh-games/assets/cover.jpg)

## 直接玩

- **在线版（推荐）**：<https://great2233.github.io/dsh-games/sunny-farm/> — 点击「开始游戏」后按 `Enter` 或点标题画面即可（浏览器需一次用户手势才允许出声）。
- **单文件下载**：本仓库内 [`sunny-farm/index.html`](sunny-farm/index.html) 就是完整游戏（约 9.78 MB，图片/书稿/13 首音乐全部内嵌），保存后双击可离线游玩；只有网络收音机需要联网。
- 如果打开后看不到最新内容，按 `Ctrl+F5` 强制刷新一次（GitHub Pages 有短暂缓存）。

## 第十轮（本轮）更新

| 更新 | 内容 |
|---|---|
| **大屏字体不再糊** | 主画布按屏幕原生分辨率渲染（1:1 CSS×DPR：1280→1188×668、1920→1828×1028、960→868×488），canvas 内飘字/路牌/数值变锐利，像素画保持清晰颗粒；`P` 切省电可降到 1280×720。 |
| **海风 / 冲浪 / 驾船 HUD 真文字** | 从 2× 缓存位图改为 DOM 文本面板（Microsoft YaHei UI + SVG 风玫瑰/罗盘）；1920 下主字 27px、风玫瑰 62px；数值约 10Hz 更新；开地图/潜水/音乐界面时自动隐藏。 |
| **手柄操作** | 标准布局手柄（Xbox / PS / Switch Pro 等）：左摇杆/十字键移动；A 互动；B 返回；X 使用/跳；Y 背包；LB/RB 切工具/切栏；LT 冲/刹；RT 使用/跳；Start 地图；Back 帮助；钢琴里 A/X/Y/LB/RB/RT = C4/E4/G4/C5/D5/F4。 |
| **手机横屏触控** | 横屏后左下虚拟摇杆（支持斜向、多指）+ 右下 A/B/Shift/返回/工具/背包/地图/切页；竖屏提示「请把手机横过来」；打开界面时用界面自己的触控。 |
| **帮助第 11 章** | 「手柄操作与手机横屏」4 卡；帮助共 11 章 24 卡。 |

> 手柄与手机触控的完整映射、已验证行为与已知边界见游戏内帮助（`H`）及项目源码仓库的 `README.md`。手柄仅支持 `standard` 映射，地图「出发」与商店点选/购买仍建议鼠标或触摸；手机版仅在触屏横屏显示世界控件。

## 前几轮已有内容（都在）

- **种植与生活**：农舍/菜地/水井/邮箱/池塘钓鱼；暖阳集市 5 店 + 2 民居；7 间可进建筑；暖阳书屋 9 本书；工坊 6 配方 + 2 个预置木箱；24 格背包 + 3 页工具栏。
- **世界**：海风湾（乘船出海、种子化海岛、冲浪、潜水器水下观察 16 物种、海钓）、原始森林（9 地形、溪/桥/踏石、360+ 植物、15 动物 7 种、生态链）、雪山滑雪（2048×2304 种子长赛道、9 段、14 门、4 种路面、跳跃/刹车/旗门计时）、四季与温度（每月 28 天、一年 112 天、昼夜与季节粒子）。
- **R8 性能**：静止主画布 24fps、操作 60fps、全屏界面主场景 0 绘制；`P` 循环 自动/流畅/省电。
- **R9 音乐与报纸**：房间音乐角——**钢琴**（36 键 C4–B6、7 首曲目、自动演奏亮键、触摸多点、键盘映射）、**留声机**（5 张原创唱片、关闭后继续播 + 迷你条）、**网络收音机**（7 个真实 HTTPS 电台：SomaFM 6 台 + Radio Paradise，断网降级/重试）、**8 个场景不同风格的原创 BGM**（0.135 柔和音量、场景切换交叉淡入、播放音乐时自动 duck）；**《暖阳镇日报》**（农舍旁报架，4 季 16 篇头条 + 天气/菜价/来信/广告，纸内滚动，阅读记录）。

## 操作速查

**键盘**：`WASD`/方向键 移动 · `E` 互动 · `空格`/鼠标左键 使用工具 · `1`–`4` 换工具 · `Tab` 切工具栏页 · `B` 背包 · `F` 家居 · `M` 地图 · `H` 帮助 · `N` 静音 · `P` 性能模式（自动/流畅/省电）· `Esc` 关闭/返回。
**手柄**：左摇杆/十字键 移动 · A 互动/标题开始 · B 返回/关闭 · X 使用/跳 · Y 背包 · LB 切工具 · RB 切栏 · LT 按住=Shift（冲浪/刹车/加速）· RT 使用/跳 · Start 地图 · Back 帮助。
**手机横屏**：左下摇杆 · A 互动 · B 使用/跳 · Shift 按住冲/刹 · 返回 · 工具 · 背包 · 地图 · 切页（雪地多「重开」）。

## 音频与版权

- 13 首音乐（8 场景 BGM + 5 张留声机唱片）均为本项目**原创合成/编曲**，无外部采样。
- 收音机为真实第三方公开网络流：**SomaFM**（Groove Salad / Lush / Secret Agent / Drone Zone / Fluid / Indie Pop Rocks!）与 **Radio Paradise**；版权归各电台，本项目仅在线收听，不下载、不录制、不转播。电台可用性取决于你的网络与所在地区；连不上时游戏内会显示「信号没接上」并可重试。
- 视觉：Kenney CC0 基础素材（Tiny Farm/Town/Dungeon）+ 大量项目自绘像素素材（atlas 167 sprites / 508×1504）；书柜读物来自 Project Gutenberg 等公有领域来源并随项目附来源说明。

## 发布信息

- 托管：GitHub Pages（`main` 分支根目录，`.nojekyll`）。
- 游戏构建：`buildId 8ba61b7c0573`（Game Studio）；产物 `sunny-farm/index.html` 为 9,776,782 B、SHA-256 `D2588D48EEF693B087D6F60F48EC48C962B3F8EE3689FE0BDCE27C8359CA0A54`；CSP 仅对 `media-src` 放宽 `https:` 供网络电台，`connect-src` 仍为 `'none'`。
- 游戏墙入口：<https://great2233.github.io/dsh-games/>；Game Studio 在线源：`great2233/dsh-games`（含 `games.json` 与 `.dsh-game-studio.json` 标记）。
- 由 **DSH Game Studio** 构建；第十轮由 render-dev / sea-dev / gamepad-dev / mobile-dev / ui-dev / arch-dev 与 lead 协作完成。
