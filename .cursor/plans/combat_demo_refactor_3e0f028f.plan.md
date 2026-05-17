---
name: combat demo refactor
overview: 把 docs/design_modules/01_combat/demo.html 升级为独立的 Vite + React + TypeScript demo，画面/节奏对标《我叫MT》强化版（横版战场、左右两队 Q 版立绘对撞、头顶 HP/能量条、伤害飘字分级、大招全屏 Cut-in、屏幕震动、指挥官技能 CD 蒙版）。战斗内核与渲染层完全解耦：内核为纯 TS 事件驱动引擎、Zustand 做 UI store；CharacterDef / Ability / CommanderSkill / FactionBuff 全部走数据驱动注册表，本轮仅注册 3v3 + 2 个指挥官技能，预留后续扩展位。素材全部用 GenerateImage 新产出。
todos:
  - id: scaffold
    content: 创建 demo/ 目录的 Vite + React + TS 项目骨架（含 package.json / vite.config.ts / 双 tsconfig / ESLint / index.html / README）
    status: in_progress
  - id: types
    content: 完成 src/game/types.ts 与 src/game/registry.ts，定义 CharacterDef / Ability / CommanderSkill / FactionBuff 接口与注册表
    status: pending
  - id: data
    content: 在 src/game/content/ 注册 6 个角色定义 + 2 个指挥官技能 + 通用 Ability（普攻、Ult）
    status: pending
  - id: engine-core
    content: 实现 src/game/engine.ts 的 BattleEngine（tick / formula / targeting / event bus / commander dispatch）严格遵循 _index.md 公式
    status: pending
  - id: test-infra
    content: 搭建 vitest 测试基础设施（vitest.config.ts、@vitest/coverage-v8、覆盖率门槛、固定 rng 工厂、引擎 builder helper）
    status: pending
  - id: test-formula
    content: 写 formula.test.ts，覆盖 4 个纯公式的边界（破防/不破防/命中下限/能量缩放）
    status: pending
  - id: test-targeting
    content: 写 targeting.test.ts，覆盖 frontRowFirst 与 lowestHpFirst 在不同存活组合下的选择
    status: pending
  - id: test-registry
    content: 写 registry.test.ts，覆盖注册/查询/重复注册/缺失 id 抛错
    status: pending
  - id: test-engine
    content: 写 engine.test.ts，覆盖 tick 节奏、命中/MISS、暴击、能量、击杀、自动放大招事件序、CD 拦截 7 类场景
    status: pending
  - id: test-store
    content: 写 battleStore.test.ts，覆盖事件转飘字队列、cutIn 生命周期、cooldown 倒计时、速度乘 dt、reset 干净性
    status: pending
  - id: store
    content: 实现 src/state/battleStore.ts（zustand），订阅引擎事件，对外暴露 entities / events / commanderCDs / runStatus 与 actions
    status: pending
  - id: gen-assets
    content: 用 GenerateImage 生成 7 张素材（3 己方 Q 版 + 3 敌方 Q 版 + 1 战场背景），存入 demo/public/assets/，失败保底用纯色占位
    status: pending
  - id: ui-shell
    content: 实现 App / Battlefield / Controls / BattleLog 容器层 + RAF 主循环，跑通空战场渲染
    status: pending
  - id: ui-units
    content: 实现 CharacterCard（立绘 + HP/MP 条 + 攻击/受击/死亡动画）与 DamageText（普通/暴击/MISS/治疗 4 级飘字）
    status: pending
  - id: ui-ult
    content: 实现 UltCutIn 全屏演出（暗化背景 + 放射线 + 斜切立绘 + 金色技能名 + 200ms 屏幕震动）
    status: pending
  - id: ui-commander
    content: 实现 CommanderBar，conic-gradient CD 蒙版、置灰、显示剩余秒数；按钮点击派发到 store→engine
    status: pending
  - id: docs
    content: 更新 _index.md 顶部交互演示区与 GDD §2 提示行，加入新版 demo 启动说明
    status: pending
  - id: smoke
    content: 本地 npm install / npm run typecheck / npm run lint / npm run test / npm run dev / npm run build 全绿，对照验收清单逐条勾选
    status: pending
isProject: false
---

## 0. 目标与边界

- **目标产物**：[docs/design_modules/01_combat/demo/](docs/design_modules/01_combat/demo/)，独立 Vite + React + TS 项目，`npm install && npm run dev` 一键运行。
- **保留** 原 [docs/design_modules/01_combat/demo.html](docs/design_modules/01_combat/demo.html) 作为旧版静态参考。
- **不在本轮范围**：阵营羁绊"凑颜色"加成（仅留接口）、BGM/音效（仅留 hook 点）、战前布阵 UI（硬编码 3v3）、装备/Buff 系统（仅留 modifier 接口）。

## 1. 顶层架构

```mermaid
flowchart LR
  subgraph Core["src/game/ (纯 TS, 零 React 依赖)"]
    Registry[CharacterDef / Ability / CommanderSkill / FactionBuff 注册表]
    Engine[BattleEngine]
    Bus[EventBus]
    Registry --> Engine
    Engine --> Bus
  end

  subgraph State["src/state/"]
    Store[Zustand battleStore]
  end

  subgraph View["src/components/ (React 展示层)"]
    Battlefield --> CharacterCard
    Battlefield --> DamageText
    Battlefield --> UltCutIn
    Shell[App + Controls + CommanderBar + BattleLog]
  end

  Bus -->|events| Store
  Store -->|snapshot| View
  View -->|actions| Store
  Store -->|commands| Engine
  RAF[RAF loop] -->|dt * speed| Engine
```

**关键解耦原则**：
1. `src/game/` 不 import 任何 React/zustand/DOM API；只暴露纯类与函数，便于单测与未来跨端复用（如接入 Godot/Unity 时仅替换渲染层）。
2. UI 不直接访问 engine 实例，全部通过 store；store 是 engine 的"翻译层"，把可变内部状态转成 React 友好的不可变快照。
3. 内容（角色、技能、羁绊）走"注册表 + JSON-like 配置"，不是写死在 engine 里。

## 2. 目录结构

```
docs/design_modules/01_combat/demo/
├── package.json
├── vite.config.ts
├── tsconfig.json
├── tsconfig.node.json
├── .eslintrc.cjs
├── index.html
├── README.md
├── public/
│   └── assets/
│       ├── ally_tank.png
│       ├── ally_dps.png
│       ├── ally_supp.png
│       ├── enemy_tank.png
│       ├── enemy_dps.png
│       ├── enemy_supp.png
│       └── battlefield_bg.png
└── src/
    ├── main.tsx
    ├── App.tsx
    ├── styles/
    │   ├── globals.css
    │   └── animations.css
    ├── game/                       # 纯 TS 战斗内核
    │   ├── types.ts                # 全部公共类型
    │   ├── formula.ts              # 伤害/命中/能量等无副作用公式
    │   ├── rng.ts                  # 可注入随机源（便于测试）
    │   ├── eventBus.ts             # 极简发布订阅
    │   ├── engine.ts               # BattleEngine
    │   ├── registry.ts             # 各类 def 的注册/查询
    │   ├── targeting.ts            # 选目标策略（可插拔）
    │   └── content/                # 数据驱动内容
    │       ├── characters.ts       # 6 个角色 def
    │       ├── abilities.ts        # 普攻 / 大招的通用 ability 实现
    │       ├── commanderSkills.ts  # 2 个指挥官技能
    │       └── factions.ts         # 阵营定义（光环留空实现）
    ├── state/
    │   └── battleStore.ts          # zustand store + engine 适配
    ├── __tests__/                  # 测试统一根目录（与被测代码并行）
    │   ├── helpers/
    │   │   ├── rng.ts              # makeSeededRng(seed) / makeFixedRng([0.1, 0.9, ...])
    │   │   ├── engineBuilder.ts    # 链式 API 快速构造 BattleEngine 测试夹具
    │   │   └── ticker.ts           # advance(engine, ms) 同步推进若干 tick
    │   ├── game/
    │   │   ├── formula.test.ts
    │   │   ├── targeting.test.ts
    │   │   ├── registry.test.ts
    │   │   └── engine.test.ts
    │   └── state/
    │       └── battleStore.test.ts
    ├── hooks/
    │   ├── useRafLoop.ts           # 通用 RAF 调度
    │   └── useShake.ts             # 屏幕震动 hook
    ├── components/
    │   ├── App.shell.tsx           # 整体布局与 RAF 接线
    │   ├── Battlefield.tsx
    │   ├── CharacterCard.tsx
    │   ├── DamageText.tsx
    │   ├── DamageLayer.tsx         # 飘字队列渲染
    │   ├── UltCutIn.tsx
    │   ├── CommanderBar.tsx
    │   ├── BattleLog.tsx
    │   ├── Controls.tsx
    │   └── icons/                  # 职业小图标（SVG inline）
    └── vite-env.d.ts
```

## 3. 数据驱动注册表（核心扩展点）

[src/game/types.ts](docs/design_modules/01_combat/demo/src/game/types.ts) 暴露：

```ts
export type Side = 'ally' | 'enemy';
export type Role = 'tank' | 'dps' | 'supp';
export type FactionId = 'holy' | 'orc' | 'elf' | 'demon';

export interface CharacterStats {
  hp: number; atk: number; def: number;
  aspd: number;        // 倍率：1.0 = 100%
  critRate: number;    // 0~1
  critDmg: number;     // 1.5 = 150%
  eva: number; acc: number;  // 0~1
  ultSpd: number;      // 0 = 0%
}

export interface CharacterDef {
  id: string;
  name: string;
  role: Role;
  faction: FactionId;
  portrait: string;             // /assets/xxx.png
  baseStats: CharacterStats;
  basicAttackId: string;        // 指向 abilityRegistry
  ultimateId: string;
  ultName: string;
  passives?: PassiveHook[];     // 仅接口，留空
}

export interface AbilityContext {
  caster: Unit; targets: Unit[]; engine: BattleEngine; rng: Rng;
}
export interface Ability {
  id: string;
  kind: 'basic' | 'ultimate' | 'commander';
  baseIntervalMs?: number;      // 仅 basic 用
  cast: (ctx: AbilityContext) => void; // 产生事件并改 unit 状态
}

export interface CommanderSkill {
  id: string; name: string; icon: string;
  cooldownMs: number;
  select: (snapshot: BattleSnapshot) => Unit[]; // 选目标
  cast: (ctx: AbilityContext) => void;
}

export interface FactionBuff {                  // 仅接口，本轮 stub 返回 stats 原样
  apply: (units: Unit[]) => void;
}

export interface PassiveHook {
  on: 'attack' | 'hit' | 'kill' | 'ult' | 'turnStart';
  run: (ctx: AbilityContext) => void;
}
```

[src/game/registry.ts](docs/design_modules/01_combat/demo/src/game/registry.ts)：

```ts
class Registry<T extends { id: string }> {
  private m = new Map<string, T>();
  register(item: T) { this.m.set(item.id, item); }
  get(id: string): T { /* 抛错 if missing */ }
  all(): T[] { return [...this.m.values()]; }
}
export const characterRegistry = new Registry<CharacterDef>();
export const abilityRegistry   = new Registry<Ability>();
export const commanderRegistry = new Registry<CommanderSkill>();
export const factionRegistry   = new Registry<FactionBuff & { id: FactionId }>();
```

[src/game/content/](docs/design_modules/01_combat/demo/src/game/content/) 各模块在 import 时自注册：

- `characters.ts`：6 个 def（己方圣光骑士/精灵射手/神官；敌方兽人战士/魔王军法师/亡灵祭司），数值取自下表。
- `abilities.ts`：注册 2 个通用 ability —— `basic.melee`（近战普攻）、`ult.singleTarget`（单体大招 2.5×）。CharacterDef 直接引用。
- `commanderSkills.ts`：
  - `cmd.groupHeal`（CD 5s，全员回 max HP 25%）
  - `cmd.emergencyCharge`（CD 8s，给 ATK 最高且未满能量者 +50）
- `factions.ts`：4 个 FactionBuff，本轮 `apply` 为空实现，UI 标签会显示对应配色但不加成。

### 3.1 本轮角色面板（写进 characters.ts）

| id | name | role | faction | HP | ATK | DEF | ASPD | CRIT | CRIT_DMG | EVA | ACC | ULT_SPD | basic interval |
| - | - | - | - | - | - | - | - | - | - | - | - | - | - |
| ally.knight | 圣光骑士 | tank | holy | 1200 | 60 | 40 | 1.0 | 0.05 | 1.5 | 0.0 | 0.05 | 0.0 | 1100ms |
| ally.archer | 精灵射手 | dps | elf | 600 | 140 | 15 | 1.4 | 0.30 | 1.7 | 0.10 | 0.05 | 0.10 | 900ms |
| ally.priest | 神官辅助 | supp | holy | 700 | 80 | 20 | 1.1 | 0.10 | 1.5 | 0.05 | 0.05 | 0.20 | 1000ms |
| enemy.orc | 兽人战士 | tank | orc | 1400 | 70 | 35 | 0.9 | 0.05 | 1.5 | 0.0 | 0.05 | 0.0 | 1200ms |
| enemy.mage | 魔王军法师 | dps | demon | 550 | 150 | 10 | 1.2 | 0.25 | 1.8 | 0.05 | 0.05 | 0.05 | 950ms |
| enemy.necro | 亡灵祭司 | supp | demon | 750 | 70 | 18 | 1.0 | 0.10 | 1.5 | 0.05 | 0.05 | 0.15 | 1050ms |

> 上表为初始平衡 v0，目标是单局 30~50 秒、双方都能至少看到 1 次 Cut-in；smoke 测试若一边碾压再微调 HP/ATK。

## 4. 战斗内核细节

### 4.1 公式（`src/game/formula.ts`，纯函数）

严格匹配 [_index.md §1](docs/design_modules/01_combat/_index.md)：

```ts
export const attackIntervalMs = (base: number, aspd: number) => base / (1 + aspd);
export const hitChance = (acc: number, eva: number) =>
  Math.max(0, 1 - Math.max(0, eva - acc));
export const baseDamage = (atk: number, def: number) => Math.max(1, atk - def);
export const critDamage = (dmg: number, critDmg: number) => Math.floor(dmg * critDmg);
export const energyGain = (base: number, ultSpd: number) =>
  Math.floor(base * (1 + ultSpd));
```

### 4.2 引擎（`src/game/engine.ts`）

```ts
export class BattleEngine {
  units: Unit[];                       // 双方 6 个 Unit 实例（包含 def + 当前 hp/mp/timers）
  private bus = new EventBus<BattleEvent>();
  private commanderState: Record<string, { lastCastAt: number }>;
  private now = 0;
  status: 'idle' | 'running' | 'paused' | 'victory' | 'defeat' = 'idle';

  constructor(setup: { ally: string[]; enemy: string[]; commanders: string[]; rng?: Rng })
  start() / pause() / resume() / reset()
  tick(dtMs: number): void                    // 主循环
  castCommander(id: string): boolean          // 含 CD 校验，返回是否成功
  on<E extends BattleEvent['type']>(type: E, fn): Unsub
  snapshot(): BattleSnapshot                  // UI 读取用
}
```

`tick` 内部步骤（每帧）：
1. `now += dt`
2. 对每个存活 Unit：
   - **大招优先**：若 `mp >= 100`，扣 100，发 `ult.start` 事件 → 选目标 → 执行 `ult.singleTarget`（含 2.5×、命中、暴击判定）→ 发 `ult.end`；reset `nextAttackAt = now + interval/2`（给 Cut-in 留缓冲）。
   - **普攻**：若 `now >= nextAttackAt`，选目标，执行 `basic.melee`，事件流见 4.3。
3. 双方存活计数判定 `victory` / `defeat`，状态变更触发事件。

`castCommander`：检查 CD、调 `skill.select` 拿目标、调 `skill.cast`、记录 `lastCastAt`，发 `commander.cast` 事件。

### 4.3 事件类型（`BattleEvent` union）

```ts
type BattleEvent =
  | { type: 'damage'; sourceId: string; targetId: string; amount: number; crit: boolean }
  | { type: 'miss';   sourceId: string; targetId: string }
  | { type: 'heal';   sourceId: string; targetId: string; amount: number }
  | { type: 'energy'; targetId: string; delta: number }
  | { type: 'death';  targetId: string }
  | { type: 'attack'; sourceId: string; targetId: string }   // 触发 lunge 动画
  | { type: 'ult.start'; sourceId: string; ultName: string }
  | { type: 'ult.end';   sourceId: string }
  | { type: 'commander.cast'; skillId: string }
  | { type: 'status'; status: BattleEngine['status'] };
```

UI 层用事件驱动飘字/震动/Cut-in；快照（`snapshot()`）驱动 HP 条与能量条的稳态渲染。

### 4.4 目标选择（`targeting.ts`，可插拔）

```ts
export type TargetingStrategy = (self: Unit, enemies: Unit[]) => Unit | null;
export const frontRowFirst: TargetingStrategy = ...   // 默认：col 最大优先
export const lowestHpFirst: TargetingStrategy = ...   // 留给指挥官「集火」用
```

Ability 在 cast 时调对应策略，便于后续 Boss AI / 不同职业有不同选择规则。

## 5. 测试策略（质量保障 + 扩展回归网）

### 5.1 总览与目标

- **测试金字塔**：底层重 —— 纯公式 100% 覆盖，引擎逻辑 ≥85%，状态层 ≥75%；UI 层本轮**不写**自动化测试，靠验收清单人工 smoke。
- **测试框架**：`vitest`（Vite 原生、与生产同一个 esbuild 管线，速度快）+ `@vitest/coverage-v8`。
- **运行方式**：本地 `npm run test`；CI（如 GitHub Actions，后续可加）跑 `npm run test:ci` 包含覆盖率门槛。
- **CI 覆盖率门槛**（写在 `vitest.config.ts`）：

  ```ts
  coverage: {
    provider: 'v8',
    reporter: ['text', 'html', 'lcov'],
    include: ['src/game/**', 'src/state/**'],
    exclude: ['src/game/content/**', '**/*.d.ts'],
    thresholds: { lines: 75, functions: 80, branches: 75, statements: 75 }
  }
  ```

  > content/ 是数据声明，行覆盖意义不大，单独排除；通过 registry/engine 的集成测试间接覆盖。

### 5.2 测试基础设施（`__tests__/helpers/`）

避免每个测试重复构造引擎/随机数：

- **`rng.ts`** — 可控随机源：
  ```ts
  export const makeFixedRng = (seq: number[]) => { /* 轮询返回序列里的数 */ };
  export const makeSeededRng = (seed: number) => { /* mulberry32 */ };
  ```
  引擎构造时通过 `setup.rng` 注入，保证测试可重现。

- **`engineBuilder.ts`** — 流式 API 构造夹具：
  ```ts
  const engine = builder()
    .ally('ally.knight', { atk: 999 })          // 覆写部分字段
    .enemy('enemy.orc',  { def: 0, hp: 100 })
    .commanders(['cmd.groupHeal'])
    .rng(makeFixedRng([0.0]))                   // 总是暴击 / 总是命中
    .build();
  ```
  让测试可读性接近 BDD。

- **`ticker.ts`** — `advance(engine, ms, dtMs = 16)` 同步推进若干帧并收集事件。

### 5.3 必测用例清单（最小集）

**A. `formula.test.ts`（公式纯函数）**

| # | 用例 | 期望 |
| - | - | - |
| F1 | `attackIntervalMs(1000, 0.5)` | 666.67 |
| F2 | `hitChance(acc=0.1, eva=0.3)` | 0.8 |
| F3 | `hitChance(acc=0.5, eva=0.1)` | 1.0（上限） |
| F4 | `hitChance(acc=0, eva=2)` | 0（下限） |
| F5 | `baseDamage(atk=10, def=50)` | 1（破防下限） |
| F6 | `baseDamage(atk=100, def=20)` | 80 |
| F7 | `critDamage(80, 1.5)` | 120 |
| F8 | `energyGain(10, 0)` | 10 |
| F9 | `energyGain(10, 0.5)` | 15 |

**B. `targeting.test.ts`（选目标策略）**

| # | 场景 | 期望 |
| - | - | - |
| T1 | 三个敌人都存活，col 分别为 0/1/2 | frontRowFirst 选 col=2 |
| T2 | 前排死亡 | frontRowFirst 退到 col=1 |
| T3 | 全部死亡 | 返回 null |
| T4 | HP 比例 30%/80%/10% | lowestHpFirst 选 10% 那个 |
| T5 | 仅 1 个存活 | 两种策略都选同一个 |

**C. `registry.test.ts`（注册表）**

| # | 场景 | 期望 |
| - | - | - |
| R1 | `register` 后 `get(id)` 返回原对象 |  |
| R2 | `get` 不存在 id | 抛 Error 含 id 名 |
| R3 | 同 id 重复 `register` | 抛 Error 拒绝覆盖（防内容冲突） |
| R4 | `all()` 顺序与 `register` 顺序一致 |  |

**D. `engine.test.ts`（核心战斗内核）**

| # | 场景 | 期望事件序 / 状态 |
| - | - | - |
| E1 | atk=200/def=10, hp=100，固定命中固定不暴击，advance 5s | 至少触发 1 次 `attack` + `damage`，target.hp ≤ 0，发 `death` |
| E2 | eva=2, acc=0，rng 全 0.9，advance 3s | 全部 `miss`，target.hp 不变 |
| E3 | critRate=1.0, critDmg=2.0 | `damage.crit === true`，伤害值 = base × 2 |
| E4 | 普攻 10 次后 mp 应满 100 触发大招 | 事件序包含 `ult.start → damage → ult.end`，触发前 mp=100，触发后 mp=0 |
| E5 | 一击致死 | 事件序 `attack → damage → death`，攻击者 mp 额外 +20（受击 +5 不计入死者） |
| E6 | EVA 完全闪避一击 | target mp 仍 +5（受击算入账），attacker mp 仍 +10（普攻算入账），无 damage 事件 |
| E7 | castCommander('cmd.groupHeal') 后立即再调一次 | 第二次返回 false，无第二条 `commander.cast` |
| E8 | 推到 `victory` | engine.status === 'victory'，主循环停止接受新 attack 事件 |
| E9 | reset() | units 还原，mp/hp 满，status='idle'，事件历史清空 |
| E10 | ULT_SPD=0.5 时同样次数普攻，mp 增长比 ULT_SPD=0 快 50% | 同步对比两实例 |

**E. `battleStore.test.ts`（zustand 适配）**

vitest 中 zustand store 可用 `act` + `renderHook` 测试，但为了不引 RTL，本轮直接调用 `useBattleStore.getState()` 风格的 vanilla 操作。

| # | 场景 | 期望 |
| - | - | - |
| S1 | engine 发 `damage` 事件 | store.floatingTexts 多 1 条，TTL > 0；log 多 1 行 |
| S2 | engine 发 `ult.start` | store.cutIn 被填充，shakeUntil > now |
| S3 | 等待 1500ms (用 vi.useFakeTimers) | store.cutIn 在 1400ms 后被清空 |
| S4 | 调 `setSpeed(2)` 后 RAF 喂 16ms | engine.tick 被传入 32ms（用 spy 验证） |
| S5 | 调 `castCommander('cmd.groupHeal')` CD 期间 | store.cooldowns[id].remainingMs 在 5000→0 平滑下降 |
| S6 | reset() | floatingTexts/cutIn/log/cooldowns 全清零，speed 不变 |

### 5.4 npm scripts

```json
"scripts": {
  "test":         "vitest run",
  "test:watch":   "vitest",
  "test:cov":     "vitest run --coverage",
  "test:ci":      "vitest run --coverage --reporter=default --reporter=junit --outputFile=./test-report.junit.xml"
}
```

### 5.5 测试质量自检（写进 README "贡献指引"）

后续添加内容时的规则：
- **新增角色** → 在 `engine.test.ts` 加一条 dryRun 用例验证它能正常被 setup 并能至少发 1 次 `attack` 事件。
- **新增指挥官技能** → 必须配套 1 条单测覆盖：CD 拦截 + 至少 1 条效果断言。
- **改公式** → 同步更新 `formula.test.ts`，禁止公式改动 PR 不动测试合并。
- **新增 ability/passive hook** → 用 `engineBuilder` 写一个最小复现场景的测试。

### 5.6 不在本轮测试范围

- React 组件渲染测试（验收清单人工覆盖；二期再加 RTL）
- Cut-in / 飘字 / 震动等视觉效果（CSS 动画测试 ROI 低）
- 端到端测试（无 CI 环境收益不大）

## 6. 状态层（`src/state/battleStore.ts`，zustand）

```ts
interface BattleState {
  // 快照
  units: UnitView[];
  status: BattleEngine['status'];
  speed: 1 | 2 | 3;
  // 瞬时
  floatingTexts: FloatingText[];   // 队列，TTL 1s
  cutIn: { sourceId: string; ultName: string } | null;
  shakeUntil: number;
  log: string[];                   // 最近 50 条
  cooldowns: Record<string, { remainingMs: number }>;
  // actions
  setSpeed(s: 1|2|3): void;
  start(): void; pause(): void; reset(): void;
  castCommander(id: string): void;
}
```

`battleStore.ts` 在创建时：
1. `new BattleEngine(setup)` 持久存在 closure 里，**不**进 store（不可序列化）。
2. 订阅引擎事件：
   - `attack` / `damage` / `miss` / `heal` → 推 `floatingTexts` + 写 `log`
   - `ult.start` → 设 `cutIn` 并 `shakeUntil = Date.now() + 200`
   - `ult.end` → 清 `cutIn`
   - `status` → 同步状态
3. 暴露 `tickFromRaf(dt)` 给 RAF hook 调用（按 `speed` 缩放 dt）；每帧调用后做 `set({ units: engine.snapshot().units, cooldowns: ... })`。

[useRafLoop.ts](docs/design_modules/01_combat/demo/src/hooks/useRafLoop.ts) 是通用 hook：接收一个 `(dtMs) => void` 回调，处理暂停/可见性切换。

## 7. UI 表现层细节

### 7.1 布局

```
┌─────────────────────────────────────────────────────────────┐
│  Controls (start/pause/reset/speed)         status: running │
├─────────────────────────────────────────────────────────────┤
│  [battlefield_bg.png 全屏铺底]                              │
│                                                             │
│  [ally.priest]   [ally.archer]   [ally.knight] | [enemy.orc]   [enemy.mage]   [enemy.necro] │
│   后排              中排            前排       VS    前排         中排          后排        │
│                                                             │
│  [UltCutIn overlay  当大招触发时]                            │
├─────────────────────────────────────────────────────────────┤
│  CommanderBar: [群体治疗 CD 3s] [紧急充能 CD 0s]             │
├─────────────────────────────────────────────────────────────┤
│  BattleLog (可折叠)                                          │
└─────────────────────────────────────────────────────────────┘
```

### 7.2 关键动画清单（写进 `animations.css`）

| 动画 | 触发事件 | 时长 | 实现 |
| - | - | - | - |
| `attack-lunge-right` | `attack` 自 ally | 220ms | translateX 0→18→0 |
| `attack-lunge-left`  | `attack` 自 enemy | 220ms | translateX 0→-18→0 |
| `hit-shake` | `damage` 命中 | 250ms | translateX ±6 + filter brightness(2) flash 100ms |
| `death-fade` | `death` | 600ms | opacity 1→0, rotate 0→25deg, grayscale 0→1 |
| `mp-full-glow` | `mp == 100` 稳态 | 持续 | box-shadow 金色脉冲 |
| `float-up` | 飘字 | 1000ms | translateY 0→-40 + opacity 1→0 |
| `cut-in-slide` | `ult.start` | 1400ms | 立绘从屏外斜切滑入 + scale 0.8→1.0；底层 radial-gradient 旋转 |
| `screen-shake` | `ult.start` / 暴击 | 200ms | 根容器 translate 随机 ±4 |

### 7.3 飘字分级（`DamageText.tsx`）

| 类型 | 颜色 | 字号 | 修饰 |
| - | - | - | - |
| normal | #fff | 18px | 微小阴影 |
| crit | #FFC83D | 32px | 抖动 + 黄色描边 + 前缀 "CRIT!" |
| miss | #aaa | 18px | 显示 "MISS" |
| heal | #5ED36A | 22px | "+N" 前缀 + 微光 |

### 7.4 Cut-in 视觉（`UltCutIn.tsx`）

- 全屏 `position: fixed`，z-index 1000。
- 底层：`backdrop-filter: brightness(0.4)` + 放射状 conic-gradient 慢转。
- 中层：从屏幕一侧滑入的大立绘（同 portrait 放大 1.8x，`clip-path: polygon(...)` 斜切）。
- 上层：技能名（金色 60px italic + text-shadow），右下角小字"ULTIMATE SKILL"。
- 1400ms 后自动卸载。

### 7.5 CommanderBar（`CommanderBar.tsx`）

按钮结构：

```tsx
<button disabled={cd > 0} onClick={...}>
  <span className="icon">{skill.icon}</span>
  <span className="name">{skill.name}</span>
  {cd > 0 && (
    <div className="cd-mask"
         style={{ background: `conic-gradient(rgba(0,0,0,.65) ${pct}%, transparent 0)` }}>
      <span className="cd-text">{Math.ceil(cd/1000)}s</span>
    </div>
  )}
</button>
```

`pct = (cd / cooldownMs) * 100`，每帧由 store 更新。

## 8. 构建/工具链具体配置

`package.json` 关键字段：

```json
{
  "name": "combat-demo",
  "private": true,
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc -b --noEmit",
    "lint": "eslint . --ext .ts,.tsx",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:cov": "vitest run --coverage",
    "test:ci": "vitest run --coverage --reporter=default --reporter=junit --outputFile=./test-report.junit.xml"
  },
  "dependencies": {
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "zustand": "^4.5.5"
  },
  "devDependencies": {
    "@types/react": "^18.3.12",
    "@types/react-dom": "^18.3.1",
    "@typescript-eslint/eslint-plugin": "^7.18.0",
    "@typescript-eslint/parser": "^7.18.0",
    "@vitejs/plugin-react": "^4.3.3",
    "eslint": "^8.57.0",
    "eslint-plugin-react-hooks": "^4.6.2",
    "eslint-plugin-react-refresh": "^0.4.14",
    "typescript": "~5.5.4",
    "vite": "^5.4.10",
    "vitest": "^2.1.4",
    "@vitest/coverage-v8": "^2.1.4"
  }
}
```

`vite.config.ts` 设 `base: './'`，便于 `dist/index.html` 双击打开。

## 9. 资源生成清单（GenerateImage，串行执行）

| 文件 | prompt 大意 | 尺寸 |
| - | - | - |
| ally_tank.png | 西方奇幻圣光骑士女半身像，金色板甲，光环，Q 版头身比 2.5，扁平赛璐璐，正面，纯色蓝紫渐变背景 | 768×768 |
| ally_dps.png | 精灵射手女半身像，绿色短披风，长弓，尖耳，Q 版，扁平赛璐璐，纯色森绿渐变背景 | 768×768 |
| ally_supp.png | 神官少女半身像，白袍金边，手捧法典，Q 版，纯色奶白渐变背景 | 768×768 |
| enemy_tank.png | 兽人战士半身像，獠牙肌肉，破甲与战斧，Q 版，纯色暗红渐变背景 | 768×768 |
| enemy_dps.png | 魔王军女法师半身像，暗紫长袍，悬浮符文，Q 版，纯色紫黑渐变背景 | 768×768 |
| enemy_supp.png | 亡灵祭司半身像，骷髅面，黑袍持骨杖，Q 版，纯色青灰渐变背景 | 768×768 |
| battlefield_bg.png | 横版战场远景：废墟石阶 + 远处天空城轮廓 + 两侧火把 + 中央留空，16:9，赛璐璐风格 | 1920×1080 |

执行规则：失败重试 1 次；最终仍失败则在 `assets/` 写一个同名 1×1 透明 PNG 作为占位，UI 用 fallback 纯色块兜底，不阻塞 smoke。

## 10. 文档更新

- [docs/design_modules/01_combat/_index.md](docs/design_modules/01_combat/_index.md) 顶部插入：

  ```md
  ## 0. 交互演示

  - 旧版静态 demo：[demo.html](./demo.html)（保留作参考）
  - 新版 React + TS demo：[demo/](./demo/) — `cd demo && npm install && npm run dev`
  ```

- [docs/01_游戏设计主文档_GDD.md](docs/01_游戏设计主文档_GDD.md) §2 引用行同步指向 `./design_modules/01_combat/demo/`。
- `demo/README.md`：含目录说明、扩展点指引（"如何新增一个角色 / 新增一个指挥官技能 / 新增一个阵营羁绊"三个 how-to）。

## 11. 验收清单（执行最后一步逐条勾选）

**A. 工程基础**
- [ ] `npm install` 无报错
- [ ] `npm run typecheck` 0 错
- [ ] `npm run lint` 0 错
- [ ] `npm run test` 全部用例通过（≥ §5.3 的 9+5+4+10+6 = 34 条）
- [ ] `npm run test:cov` 满足覆盖率门槛（lines ≥75%, branches ≥75%, functions ≥80%）
- [ ] `npm run build` 成功输出 `dist/`
- [ ] `npm run dev` 启动后浏览器无 console error/warning（除 React StrictMode 已知）

**B. 视觉**
- [ ] 战场背景为 AI 生成图，左右两队各 3 张 AI 生成立绘可见
- [ ] HP 条颜色随血量绿→黄→红渐变；能量条满时金色发光描边
- [ ] 飘字 4 种类型分别能在战斗中至少出现 1 次（普通、暴击、MISS、治疗）
- [ ] 大招触发时全屏 Cut-in + 屏幕震动 200ms + 背景暗化

**C. 玩法**
- [ ] 普攻按 `baseInterval / (1 + ASPD)` 频率发生（凭眼测大致差异即可）
- [ ] 满 100 能量自动放大招，能量清零
- [ ] 群体治疗按钮释放后我方全员 +25% max HP，CD 5s 期间按钮置灰显示倒计时
- [ ] 紧急充能按钮释放后 ATK 最高的己方单位 +50 能量，CD 8s
- [ ] 速度切换 1x/2x/3x 战斗节奏成倍变化
- [ ] 一方全灭显示 VICTORY 或 DEFEAT，重置按钮可重新开始

**D. 扩展性自检**
- [ ] 新增一个角色只需在 `characters.ts` push 一条 def + 把 id 加到 setup（无需改 engine）
- [ ] 新增一个指挥官技能只需在 `commanderSkills.ts` 注册 + 加到 setup（无需改 UI）

## 12. 风险与决策

- **图像生成时间**：7 张 768×768 + 1 张 1920×1080，估计 5~8 分钟。若生成时阻塞过久，可先用占位色块跑通 smoke，再补图。
- **依赖版本**：固定 React 18 + Vite 5 + Vitest 2 + Zustand 4 当前稳定主线，避免 React 19 RC 带来的不确定性。
- **保留旧 demo.html**：作为不依赖 Node 环境的最低保真参考，给非技术读者直接双击查看。
