# Project Waifu - 游戏设计与需求文档库

欢迎来到《AI放置抽卡模拟器》(暂定代号: Project Waifu) 的文档库。
经过前期的多轮市场调研、玩法迭代与商业化推演，我们已经将所有零散的讨论整合为核心主文档与各个细分模块。

## 核心文档目录

*   👉 **[01_游戏设计主文档_GDD.md](./01_游戏设计主文档_GDD.md)**
    *   **定位**：全局视角的框架文档，包含核心玩法循环与各系统的宏观规则。
    *   **内容**：极简自动战斗框架、关卡与探索逻辑、角色养成机制、长线与基地建设概览。

*   👉 **[02_产品需求主文档_PRD.md](./02_产品需求主文档_PRD.md)** （*规划中/待补充*）
    *   包含：UI 架构与 5 大主界面流转、手机聊天式剧情包装、商业化付费点设计、AI 美术资产规格与 JSON 数据驱动架构。

## 设计模块库 (Design Modules)

细分的系统规则与交互原型（HTML Demo）存放于 `design_modules/` 目录下，作为主文档的深入补充：

*   ⚔️ **[战斗系统 (01_combat)](./design_modules/01_combat/_index.md)**：包含详细的属性公式、大招逻辑、指挥官技能设计及 [战斗原型演示](./design_modules/01_combat/demo.html)。
*   🗺️ **[探索与关卡 (02_exploration)](./design_modules/02_exploration/_index.md)**：包含节点生成逻辑、战损机制、随机事件库及 [探索原型演示](./design_modules/02_exploration/demo.html)。
*   ⬆️ **[角色养成 (03_progression)](./design_modules/03_progression/_index.md)**：包含卡牌合成公式、经验成长、抽卡概率机制及 [养成原型演示](./design_modules/03_progression/demo.html)。
*   🏰 **[基地建设 (04_base_building)](./design_modules/04_base_building/_index.md)**：包含基地经济循环、各类设施升级效果、长线试炼及 [基地原型演示](./design_modules/04_base_building/demo.html)。

## 归档文档 (Archive)
早期的头脑风暴、市场竞品调研、引擎选型对比以及废弃的初版草案，均已移动至 `archive/` 文件夹中。如需追溯早期的设计思路，可前往该目录查看。

---
*注：本项目采用 Godot 4 引擎开发，全面依托 AI 生成美术与文本资产，主打“低成本、高擦边、极爽抽卡”的下沉市场策略。*
