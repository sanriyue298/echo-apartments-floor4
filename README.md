<div align="center">

# 🔦 回声公寓：四楼守则 (Echo Apartments: Floor 4)

**一款可在手机浏览器与桌面端即点即玩的 2D 俯视角都市规则怪谈恐怖探索游戏**

实时射线手电筒阴影 · 5 条真实生效守则 · 声音潜行与躲藏 · 猫眼窥视 & 收音机听频 · 低 SAN 篡字幻觉 · 3 条多结局分支

[![Play Now](https://img.shields.io/badge/🎮_立即在线游玩-GitHub_Pages-d9b56c?style=for-the-badge)](https://sanriyue298.github.io/echo-apartments-floor4/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-3178c6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6.x-646cff?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas_2D_+_Web_Audio-e34f26?style=for-the-badge&logo=html5&logoColor=white)](#技术架构与核心算法)
[![License: MIT](https://img.shields.io/badge/License-MIT-67d5b5?style=for-the-badge)](./LICENSE)

---

### 👉 [点击直接游玩（支持手机横屏触控 / 电脑键鼠）](https://sanriyue298.github.io/echo-apartments-floor4/)

</div>

---

## 📸 实机画面预览

| 401 安全屋门前：实时射线墙体遮挡 & 猫眼交互 | 四楼长廊：应急红灯闪烁、手电光束 & FM 104.4 收音机 |
| :---: | :---: |
| ![401 室门前实机截图](./screenshot-room401.png) | ![四楼长廊实机截图](./screenshot-corridor.png) |

---

## 📖 背景故事

> 凌晨 **1:17**，老旧的回声公寓突然断电，手机彻底失去信号，楼梯间铁门被从外部焊死。
>
> 你被困在死寂的四楼。401 房门背后贴着一张泛黄的《四楼夜间住户守则》，走廊声控日光灯忽明忽暗，阴影深处回荡着没有影子的沉重脚步声。
>
> 想要逃出四楼，你必须修复配电室供电、遵守每一条诡异守则——并且当你的理智（SAN）开始下降、眼前的守则字迹开始发红蠕动时，**千万不要相信被篡改的文字**。

---

## ✨ 核心特色

- **🔦 2D 实时射线手电筒动态光影**：基于端点射线可见光多边形算法，墙体与闭合房门严格遮挡光线，手电光柱、走廊闪烁日光灯、应急红灯与 405 雪花电视在离屏光照层实时合成。
- **📜 5 条真正驱动玩法的《四楼夜间住户守则》**：不是装饰性文案——红灯熄明、404 慢敲门忌窥视、收音机听频与暴露博弈、低 SAN 篡改文字、暖白/紫红梯灯辨真均直接绑定游戏引擎逻辑。
- **🧠 理智值（SAN）与动态篡字幻觉**：SAN 低于 `45%` 时，随身《守则本》与部分文档会实时变红抖动并翻转为致命误导指令，同时触发耳鸣低语与假门幻象。
- **👁️ 猫眼实时窥视 & 📻 FM 104.4 便携收音机**：靠近紧闭房门可透过鱼眼猫眼实时观察走廊外巡逻异常；收音机可探测黑暗中的无影管理员与隐藏密码电波，但外放声也会扩大自身噪音圈。
- **🔊 零外链纯 Web Audio 恐怖音效合成**：无需加载任何 `.mp3/.wav`，全部由 Web Audio API 实时合成 50Hz 日光灯嗡鸣、材质脚步、随距离加速的立体心跳、404 三连慢敲门、收音机啸叫与低频压迫音。
- **📱 移动端深度适配（H5 / PWA）**：左半屏动态浮动虚拟摇杆（轻推静步潜行、推满快走）+ 右半屏无遮挡滑屏精准控手电；单文件压缩体积小、秒级加载，支持手机浏览器“添加到主屏幕”全屏畅玩。
- **🚪 3 条可重玩多结局路线**：内置结局收集徽章系统（`侥幸逃生` / `打破回声·真结局` / `405 号新住户`）。

---

## 📜 《四楼夜间住户守则》速览

| 编号 | 守则名称 | 核心机制提示 |
| :--- | :--- | :--- |
| **守则一** | **红灯熄明** | 走廊应急红灯闪烁时，立刻关闭手电并静止或躲入衣柜/床底，否则会立刻招来巡逻者追击。 |
| **守则二** | **勿视敲门** | 听见 404 室传出三声慢敲门时立刻远离门前，切勿贴门或使用猫眼窥视。 |
| **守则三** | **听频辨影** | 收音机在异常或隐藏频段附近会发出高频啸叫，但外放声也会吸引巡逻者注意。 |
| **守则四** | **勿信篡字** | SAN 偏低时守则字迹会变红并给出相反指令；请使用镇静剂或回到 401 台灯暖光下恢复清醒。 |
| **守则五** | **梯灯辨真** | 装入 2 枚保险丝恢复电力后，仅在电梯灯呈**暖白色**时进入；呈诡异**紫红色**请等待刷新。 |

---

## 🗺️ 四楼平面探索结构

```mermaid
flowchart LR
    Office["物业值班室\n密码保险箱 / 监控日志 / 广播主控台"] --- WestHall["西走廊\n公告栏 / 应急红灯"]
    WestHall --- R401["401 室（安全屋）\n台灯回 SAN / 床底 / 猫眼"]
    WestHall --- Laundry["洗衣房\n铁储物柜 / 镇静剂"]
    WestHall --- MidHall["中段走廊\n闪烁日光灯"]
    MidHall --- R402["402 室（张叔旧屋）\n保险丝 A / 403 钥匙 / 日记"]
    MidHall --- R403["403 室（画师房）\n墙面涂鸦 / 收音机异常频段"]
    Laundry -. "通风管道捷径" .-> R403
    MidHall --- EastHall["东走廊\n应急红灯 / 巡逻区"]
    EastHall --- R404["404 室（封条禁闭室）\n慢敲门事件 / 实验档案 / 主控卡"]
    EastHall --- Elevator["电梯厅（逃生出口）\n需 2 枚保险丝 / 暖白梯灯"]
    MidHall --- Breaker["配电与储藏室\n主配电箱 / 备用电池"]
    EastHall --- R405["405 室（空置房）\n雪花电视 / 镇静剂"]
```

---

## 🎮 操作指南

| 操作 | 📱 手机触控（推荐横屏） | 💻 电脑键鼠 |
| :--- | :--- | :--- |
| **移动 / 静步潜行** | 左半屏拖动浮动摇杆（内圈轻推为静步，外圈快走） | `W A S D` / 方向键移动，`Shift` 静步 |
| **控制手电方向** | 右半屏任意滑动平滑转动手电光束 | 鼠标指针实时瞄准 |
| **交互 / 开门 / 躲藏** | 右下角 `✋ 交互/开门` 按钮 | `E` / `Space`（`H` 快捷躲藏） |
| **猫眼窥视** | 靠近关闭房门时点击 `👁️ 猫眼` | `Q` |
| **开关手电 / 收音机** | 点击右下角 `🔦 手电` / `📻 收音机` | `F` 手电 / `R` 收音机 |
| **查看守则与背包** | 点击右上角 `📖 守则` | `N` / `Tab` |
| **暂停与帮助** | 点击右上角 `⏸` | `Esc` |

---

## 🛠️ 技术架构与核心算法

项目采用零引擎臃肿依赖的轻量前端架构：**`TypeScript + Vite + HTML5 Canvas 2D + Web Audio API + Vitest`**。

### 目录结构

```text
echo-apartments-floor4/
├── index.html                  # GitHub Pages 可直接运行的单文件生产产物
├── package.json                # 依赖与构建/测试脚本
├── tsconfig.json               # TypeScript 严格模式配置
├── vite.config.ts              # Vite 开发与构建配置
├── screenshot-room401.png      # 实机预览截图（401 室）
├── screenshot-corridor.png     # 实机预览截图（四楼长廊与红灯）
├── README.md                   # 项目总览与玩法说明
├── CHANGELOG.md                # 版本更新记录
├── CONTRIBUTING.md             # 二次开发与扩展指南
├── LICENSE                     # MIT 开源协议
└── src/
    ├── main.ts                 # 入口、高分屏 DPR 适配与主循环
    ├── types/game.ts           # 地图、实体、规则、SAN 与结局类型定义
    ├── data/
    │   ├── floor4Map.ts        # 四楼完整坐标、墙体、门、躲藏点与互动数据
    │   └── rulesAndLore.ts     # 5 条守则（真/篡改双版本）、文档线索与 3 结局剧本
    ├── engine/
    │   ├── lighting.ts         # 2D 射线可见光多边形计算与离屏光照合成
    │   ├── textures.ts         # 程序化暗调地板材质与胶片噪点生成
    │   ├── audio.ts            # 纯 Web Audio API 恐怖音效合成器
    │   ├── collision.ts        # 圆形滑动碰撞、门扇遮挡与视线（LOS）判定
    │   └── input.ts            # 手机多点触控摇杆 + 桌面键鼠双模输入
    ├── game/
    │   ├── GameEngine.ts       # 核心状态机、道具/机关交互与多结局判定
    │   ├── AnomalyAI.ts        # 无影管理员状态机与红灯/404/梯灯导演
    │   ├── SanitySystem.ts     # SAN 演进与低理智规则篡改引擎
    │   └── Renderer.ts         # 主场景渲染、声波扩散圈与猫眼鱼眼子画面
    ├── ui/                     # 移动端 HUD、守则本/密码箱/猫眼弹窗、标题与结局界面
    ├── styles/main.css         # 暗黑诡异 UI 与安全区适配样式
    └── __tests__/              # Vitest 自动化单元测试（光影/碰撞/守则/3 结局）
```

### 开源思想致谢
本项目在核心算法设计上参考并致谢以下优秀开源项目与技术文章：
- 2D 射线可见光阴影：[Red Blob Games: 2D Visibility](https://www.redblobgames.com/articles/visibility/) · [`byronknoll/visibility-polygon-js`](https://github.com/byronknoll/visibility-polygon-js) · [`SubsonicNick/sight-and-light`](https://github.com/SubsonicNick/sight-and-light)
- 俯视角动态黑暗探索架构：[`AlexanderHeffernan/TheLastLight`](https://github.com/AlexanderHeffernan/TheLastLight)
- 零素材 Web Audio 程序化恐怖音效思路：[`marcusandrew75/pt-sans`](https://github.com/marcusandrew75/pt-sans) · [`bridge-mind/bridge-horror-house`](https://github.com/bridge-mind/bridge-horror-house)

---

## 💻 本地开发与测试

```bash
# 1. 安装依赖
npm install

# 2. 启动本地开发服务（支持同 Wi-Fi 手机局域网直连）
npm run dev

# 3. 运行 Vitest 自动化测试（光影遮挡、碰撞、守则与 3 结局校验）
npm run test

# 4. 类型检查与生产构建
npm run build
```

---

## 📄 开源协议

本项目基于 [MIT License](./LICENSE) 开源，欢迎 Star、Fork 或基于本框架扩展更多楼层与规则怪谈剧本！
