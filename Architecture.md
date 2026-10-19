# 架构总览

> 一句话：**六个 crate、一条单向依赖链、一套「状态 → 流程 → 效果组合 → 调度 → 记录」的数据流**；
> 框架只提供接口与原语，具体语义（卡牌、牌族、标签操作）由定义层与卡牌层自己实现。

## 1. crate 与依赖方向

```text
                 ┌──────────────┐
                 │   richtext   │  （零依赖、零游戏语义：只解析文本）
                 └──────┬───────┘
                        │
cards ──────────► definitions ──────────► engine
  │                   │
  │                   └──────► engine（机制原语；默认零依赖）
  │
simulation（门面）  ──► engine / definitions / richtext（+ cards，可选 feature）
compute（算力 bin） ──► 默认无依赖；某个计算需要时自己加
```

| crate（package 名） | 目录 | 依赖 | 一句话 | 页面 |
|---|---|---|---|---|
| `gi-genius-invokation-engine` | `new/crates/engine` | 无（`dll` feature 时才引 `libloading`） | 机制原语：数值 / 标识 / 实体 / 区 / 随机与选择 / 精确分数 / 统计 | [[Crate-Engine]] |
| `gi-genius-invokation-richtext` | `new/crates/richtext` | 无 | 富文本解析：原始标记文本 → 中性片段序列（不认识语言与名字表） | [[Crate-Richtext]] |
| `gi-genius-invokation-definitions` | `new/crates/definitions` | engine、richtext | 游戏定义层：牌族 / 类型 / 标签 / 资源 / 规则操作 / 状态 / 流程 / 关键字 / 调度 / 记录（不含具体卡牌） | [[Crate-Definitions]] |
| `gi-genius-invokation-cards` | `new/crates/cards` | definitions、engine | 具体卡牌：每张卡的数据 + 效果逻辑（目前只有爱诺样板） | [[Crate-Cards]] |
| `gi-genius-invokation-simulation` | `new/crates/simulation` | engine、definitions、richtext（+ 可选 cards） | 对外**唯一门面**：只有 re-export，没有逻辑 | [[Crate-Simulation]] |
| `gi-genius-invokation-compute` | `new/crates/compute` | 默认无 | 算力工具链：一个计算 = 一个 bin 文件夹（不承载游戏逻辑） | [[Crate-Compute]] |

**方向由 Cargo 强制**（见各 `Cargo.toml`）：

- `definitions` **不依赖** `cards`（反向依赖会被 `cards` 的守卫测试抓到：`new/crates/cards/src/source/mod.rs` 里 `dependency_direction_is_cards_to_definitions`）。
- `cards` 单向依赖 `definitions` / `engine`；卡牌的资源与形状定义（`CardId` / `CardFamily` / 类型 / 标签 / `CharacterDef` 等）留在 `definitions`（D241）。
- `richtext` 不依赖任何业务 crate（D75 / D76）——所以「裸整型 / 裸算术扫描」不覆盖它（它内部按 `usize` 位置切 `&str` 是允许的）。
- `engine` 不含任何上层语义：只认实体、区、数值、随机与选择；**没有 `Side`、没有区编号 / 区表**（D29 / D34 / D42）。
- 外部使用者**只应依赖 `simulation`**（门面），不直接依赖内部 crate（D79 的命名与门面包名口径）。

## 2. 仓库目录（new/）

```text
new/
├─ Cargo.toml                 # workspace（members = crates/*）
├─ rust-toolchain.toml        # stable（离线：不写具体版本号）
├─ docs/wiki/                 # 本 Wiki（GitHub Wiki 页面源文件）
├─ crates/
│  ├─ engine/                 # 机制原语（零游戏语义）
│  ├─ richtext/               # 富文本解析
│  ├─ definitions/            # 游戏定义层（见下表）
│  ├─ cards/                  # 具体卡牌（结构平移自原 definitions/src/cards）
│  ├─ simulation/             # 对外门面
│  └─ compute/                # 算力 bin 集合（src/bin/<计算名>/）
├─ tools/                     # 脚本：run-compute.py、三个扫描脚本、COMPUTE.md
└─ .github/workflows/         # ci.yml（编译/测试/扫描）、compute.yml（按计算名跑 CI）
```

`definitions` 内部按「基础设施 → 运行时 → 牌族」分层：

| 目录 | 内容 | 页面 |
|---|---|---|
| `src/base/` | L1 牌族枚举 `CardFamily`（id 区域）、`CardId` / `SkillId` / `Element`、`Perspective` | [[定义层-Base]] |
| `src/families/` | 每个牌族**自己的 L2 类型枚举**（`ActionCardType` / `StatusType`；其余牌族没有类型） | [[定义层-Families]] |
| `src/tags/` | L3 标签：与 `families` 同级的顶层目录，**一个标签一个零大小类型一个文件**（D53 / D54） | [[定义层-Tags]] |
| `src/resources/` | 被花的东西：骰池（纯计数）、秘传揭令 | [[定义层-Resources]] |
| `src/rules/` | 三级（牌族 / 类型 / 标签）**统一基础操作**：静态规则表 + `ops/` 纯函数 | [[定义层-Rules]] |
| `src/timeline/` | 触发注册 + 有序派发 + 结算帧（插入式结算） | [[定义层-Timeline]] |
| `src/reactions/` | 具体元素反应效果（14 个反应身份） | [[定义层-Reactions]] |
| `src/records/` | 统一记录 API（极薄泛型容器） | [[定义层-Records]] |
| `src/state/` | `DefState` / `PlayerDefs` + 串联子流程（开局 / 切换 / 击倒 / 复苏 / 结束阶段…） | [[定义层-State]] / [[定义层-State-Flows]] |
| `src/flow/` | 端到端动作入口（使用技能 / 打牌 / 切人 / 调和 / 回合骨架 / pending 执行器） | [[定义层-Flow]] |
| `src/keywords/` | 关键字函数 + 一步（原子结算单位）+ 目标选择器 | [[定义层-Keywords]] |
| `src/generated/` | build.rs 生成的数据与访问器 + 本地化 + 渲染 | [[定义层-Source-Version-Generated]] |
| `src/source/` | 编译期源码嵌入（`card_source!` / `module_source!`） | [[定义层-Source-Version-Generated]] |
| `src/version/` | 游戏版本同步宏（`card_game_version!`，D244–D246） | [[定义层-Source-Version-Generated]] |

## 3. 一局对局的数据流

### 3.1 静态形状：一局对局 = 一个 `DefState`

`DefState`（`definitions/src/state/def_state.rs`）：

- `me` / `opp`：同一套 `PlayerDefs` 的**两个具名实例**（不是编号、不是 `[T; 2]` + 下标、没有 `Side` 枚举，D29 / D34）；
- `round`：回合数（0 = 未开始第一回合）；
- `first_player`：本回合先手（`None` = 未裁定；D260）。

`PlayerDefs` 的每个区都是**自己持有状态的普通值**（D42 / D182）：手牌、牌库、骰池、支援区、召唤物区、角色区、状态、装备栏……
对外只有 `&self` 只读指针，可变入口只有 `pub(crate)` 的 `parts_mut`（D183）。

### 3.2 动态流程：动作入口 → 一步 → 调度 → 记录

```text
              ┌───────────────────────────── 纯函数：吃 &DefState，返回新 DefState ─────────────────────────────┐
              │                                                                                               │
  DefState ──► flow（动作入口：skill_use / play_card / switch_character / tuning / turn）                     │
              │        │                                                                                      │
              │        ├─► families/*（各区 with_* 构造器 / 查询 / 支付判定）                                  │
              │        ├─► keywords（Step = 一次可观察效果；关键字函数调用底层操作）                           │
              │        ├─► timeline（注册表 / dispatch 只排序；Resolution 帧负责插入式结算）                    │
              │        ├─► reactions（反应身份 → 效果函数指针；伤害修正链在 damage_chain）                     │
              │        ├─► rules/ops（三级统一基础操作：槽位 / 上限 / 开局 / 查询…）                          │
              │        └─► state（组合层：只串流程，不重写区逻辑）                                            │
              ▼                                                                                               │
        新 DefState（+ 待执行 pending；失败返回 Err，入参一个字节不动） ◄───────────────────────────────────────┘
              │
              └─► records（可选：调用 *_recorded 入口时把过程写进 Recorder；D223 / D224）
```

**以「使用技能」为例**（`definitions/src/flow/skill_use.rs`）：

1. `use_skill_me(&DefState, SkillUseRequest, SkillFlowEnv)`（成对入口 `use_skill_opp` 共用一份实现，D29 / D34）；
2. 判定能否使用（`families/character/skill_flow`：被动 / 准备技能 / 状态禁用…）；
3. 支付（骰子 `resources/dice`、充能 `families/character/energy`）；
4. 派发「使用技能前」（`timeline`：注册表 + 条件函数指针 + 执行函数指针，只排序不执行，D186）；
5. 执行**效果体**：默认走 `keywords::Step` —— 步内按书写顺序调用关键字函数（伤害 / 治疗 / 附着 / 召唤 / 抽牌 / 获得骰…），**步内禁止插入**（D204）；
6. **步末 flush**：把各区派发出来的待执行（函数指针 + 事件）交给调用方执行（`flow/pending.rs` 统一分派）；反应子结算在**步边界**插入（`keywords::reaction`）；
7. 派发「使用技能后」，用 `timeline::Resolution::insert` 插到调用方当前结算位置（插入式结算，不是栈，D196）；
8. 分支终局判定（`state/terminal.rs`；双负 = `Outcome::BothLose` / `GameResult::BothLose`，D267 / D268）；击倒清理由上层注入回调（`DefeatCleanup`，见 [[定义层-Flow]]）。

「打牌 / 切人 / 元素调和 / 回合骨架」同形状：入口吃 `&DefState`、返回新状态 + pending（+ 精确概率分支）；失败 `Err`。

### 3.3 文本数据流

```text
new/crates/definitions/generated/data/*.json   （入库的原文数据：terms / keywords / descriptions）
        │  build.rs（编译期读取，生成静态表到 OUT_DIR）
        ▼
generated/mod.rs（include! 生成表 + 访问器：keyword() / TAGS / TYPE_* …）
        │
        ├─► richtext::parse（只认结构；严格；不认名字表，D62 / D63 / D76）
        ▼
generated::text::render（片段 + 很小的取值来源 → 最终字符串；颜色 / 图标按规则删除）
```

卡牌定义里的文案字段是 `Localized`（四语槽位；缺语言显式`Resolved::Fallback / Missing`，不静默，D56）；取用一律经过渲染器，不把带标记的原文漏出去。

## 4. 「框架只给接口不给业务计算器」怎么落地

这条是最高原则（D20；`new/README.md` 的「项目理念」；`分工计划.md` §8.5），压过一切具体设计。
落地方式：**每个块只给「机制 / 接口 / 原语」，业务判断与具体效果归调用方**。

| 功能 | 框架给的（机制） | 业务归谁 | 依据 |
|---|---|---|---|
| 随机 / 选择 | `enumerate_random` / `enumerate_random_weighted` / `enumerate_select` + 精确分数 | 各块自己的 `parse.rs` 定义选择列表与去重函数 | D25 / D26 / D158 |
| 触发调度 | `timeline::TriggerRegistry` + `dispatch`（只排序、**不执行**） | 各牌族 / 类型定义**时机键**并主动派发；卡牌登记效果函数指针 | D185 / D186 |
| 结算插入 | `timeline::Resolution` 的帧 + `cursor` 机制 | 效果层决定「在哪插入什么」 | D196 / D197 |
| 区 / 状态 | 各区自己持有状态 + `with_*` 纯函数；`state` 只组合 | 各区自己（角色 / 手牌 / 牌库 / 骰池…） | D42 / D182 / D183 |
| 三级基础操作 | `rules/` 的静态规则表 + `rules::ops` 纯函数 | 具体卡牌在需要时调用；**不建中枢表** | D176–D179；§8.5 |
| 支付 | 骰池 / 充能 / 秘传各自 `can_afford` / `pay` | 卡牌只声明费用数据 | D121 / D133 / D144 |
| 文案 | `generated` 访问器 + `richtext` 解析 + `render` | 卡牌只写 `Localized` / 引用生成数据 | D56 / D62 / D75 |
| 记录 | `records::Recorder`（极薄泛型容器） | 各模块定义自己的记录内容类型并 `push` | D222–D225 |
| 引擎 | 数值 / 实体 / 区容器 / 随机与选择 / 统计 | 其余**全部**在定义层与卡牌层 | D34 / D42 / D181 |

**反例（一律不许；D20 / §8.5）**：中枢统计器、中枢收集器、内建行为表、统一的「减费计算器」、属性统计表、行为开关表、内建 buff / debuff 效果表。
**正例（框架该做的）**：枚举接口、实体与区、权重与去重钩子、注册接口、加载与校验、富文本渲染、阶段广播、结算顺序登记。

## 5. 时间与不确定性

- **顺序**：同一时机内的结算顺序以工作区根 `结算顺序.md` 为唯一权威（暂定）；`timeline::dispatch` 复用 `rules::ops::order` 的同一份顺序常量，**不设第二份顺序表**。
- **插入式结算**：当前结算 = 待执行步骤 + `cursor`；效果可在当前位置插入子结算，做完回到插入点继续；**不是 LIFO 触发栈**（D196；`timeline/suspend.rs`）。
- **一步是原子单位**：步内按书写顺序执行、**禁止插入**；插入只能发生在步与步之间（D204；`keywords/step.rs`）。
- **不确定性**：不确定的先不物化；被观测时才展开成「确定分支 + 精确概率」，不再影响别处后折叠回（D190 / D191；`flow::fold_states`）。
- **零浮点**：全仓概率 / 权重 / 随机都是整数（`Fraction` = `ExactNat128` 分子分母；`Rng` 对外只给 `u128`；D158–D160）。

## 6. 已知文档偏差（代码 + 决策日志为准）

以下**旧文档**与当前代码 / 决策不一致（本 Wiki 已按代码写；旧文档待维护者更新）：

1. `new/README.md` / `README.en.md`：仍写「每颗骰子 = 独立实体，骰池是实体区」——当前骰池是**纯计数**（D47、`resources/dice`）；「结算顺序编译期解出唯一全序」——当前是运行时注册 + 派发排序（D185 / D186）；「类型树 = 文件夹树 + 父级标签继承」——当前标签是顶层 `tags/` 的零大小类型、无继承（D51 / D53 / D54）；「卡牌 dll 动态加载 / 两阶段加载」——尚未实现（`engine` 的 `load.rs` 不存在，CI 明确不开 `dll` feature）；「core / engine / definitions 三个 crate」——当前 6 个 crate、无 `core`；「`Rc` 结构共享」——`crates/` 下无 `Rc` 使用。
2. `结构.md` / `分工计划.md`：目录树与部分接口仍是旧版（写在拆分 cards crate、tags 提为顶层目录之前）；个别已经作废的条款（如骰子实体化、`AreaId`）以决策日志为准。
3. `definitions/src/lib.rs` 模块文档仍写「本块只包含 base / families / tags，resources / timeline 等后续加入」——这些模块实际已存在（以 `lib.rs` 的 `pub mod` 列表为准）。
4. `definitions/src/records/mod.rs` 文档仍写「其它模块将来各自定义内容类型（damage_chain / 各区的记录待接入）」——实际 `damage_chain/record.rs`、`zones/record.rs` 等已存在（D225 规范）。
5. 决策与实现的一处老冲突：D74 说「build.rs 的 JSON 改用 JSON 库」——实际 `build.rs` 因**离线构建不能加 build-dependencies**，自带了一个够用的 JSON 解析器（文件头注释写明）；属「D74 被离线约束回退」，待维护者确认是否补一条新决策。

## 7. 相关页面

- 约定速查：[[Conventions]]
- 引擎：[[Crate-Engine]]；文本：[[Crate-Richtext]]；定义层总览：[[Crate-Definitions]]；卡牌：[[Crate-Cards]]；门面：[[Crate-Simulation]]；算力：[[Crate-Compute]]
- 运行时：[[定义层-State]] · [[定义层-State-Flows]] · [[定义层-Flow]] · [[定义层-Keywords]]
- 基础设施：[[定义层-Timeline]] · [[定义层-Reactions]] · [[定义层-Records]] · [[定义层-Rules]]
