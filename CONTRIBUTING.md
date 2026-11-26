# 贡献与二次开发指南 (Contributing)

欢迎为《回声公寓：四楼守则》贡献新的房间、规则怪谈剧本、音效或移动端体验优化！

## 快速上手

1. Fork 本仓库并克隆到本地。
2. 安装依赖并启动开发服务器：
   ```bash
   npm install
   npm run dev
   ```
3. 提交代码前请确保所有单元测试与类型检查通过：
   ```bash
   npm run test && npm run build
   ```

## 如何扩展游戏内容

- **新增或修改规则与剧情文档**：编辑 `src/data/rulesAndLore.ts`，为每条规则同时提供正常文本（`realText`）与低 SAN 篡改文本（`corruptedText`）。
- **新增房间、家具、躲藏点或交互物件**：编辑 `src/data/floor4Map.ts`，注意墙体坐标对齐门洞宽度（推荐 `80px`）并在 `patrolWaypoints` 中保持巡逻路径畅通。
- **调整怪物 AI 或恐怖事件节奏**：编辑 `src/game/AnomalyAI.ts` 中的巡逻速度、红灯冷却与 404 敲门间隔。
- **新增程序化音效**：在 `src/engine/audio.ts` 中通过 Web Audio API 节点合成，保持零外部音频文件依赖。
