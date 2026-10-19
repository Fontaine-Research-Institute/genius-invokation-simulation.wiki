# 定义层-Families

## ① 一句话职责

`crates/definitions/src/families/` 按**五个牌族（L1 `CardFamily`）**组织「类型定义 + 区域状态 + 区域操作」；**具体卡牌不在本 crate**（D240：具体卡在 `gi-genius-invokation-cards`，见 `new/crates/cards/`）。

## ② 关键概念与类型

### 三级模型（D51 / D53–D55）

| 层级 | 中文 | 定义位置 | 说明 |
|---|---|---|---|
| L1 | 牌族 | `src/base/family.rs` 的 `CardFamily` | `ActionCard` / `Summon` / `Character` / `Enemy` / `Status`；**牌族决定 id 区域**，跨牌族 id 不保证唯一 |
| L2 | 类型 | **只有行动牌与状态有**：`src/families/action_card/mod.rs` 的 `ActionCardType`、`src/families/status/mod.rs` 的 `StatusType` | 角色 / 召唤物 / 敌人没有类型（`src/families/mod.rs` 用穷尽 match 钉死这条） |
| L3 | 标签 | 顶层 `src/tags/`（与 families 同级，D53） | 每个标签 = **一个零大小类型 + 一份静态 `TagText`**（D54 / D57 / D58 / D64）；没有「标签总枚举」、没有编号 |

### 五个牌族一览

| 牌族 | 定义载体 | 本族拥有的「区 / 容器」 | 主要操作与扩展点 | 文件 |
|---|---|---|---|---|
| **ActionCard** 行动牌 | `ActionCardDef`（类型 / 文案 / 基础费用 / **打出条件** D217） | 手牌 `HandState`、牌库 `PileState`、支援区 `SupportZone`、手牌卡状态 `HandCardStates`、当前费用 `CurrentCost` | 抓牌 / 弃牌 / 置底 / 均匀置入 / 折叠（牌库）；支援区满 4 选择弃置；查询按类型 + 标签 | `src/families/action_card/{def.rs, zones/, areas/}` |
| **Character** 角色牌 | `CharacterDef` + `SkillDef` + `SkillKind` | 角色区 `CharacterZone`（固定 3 槽 + **出战角色指针**）、每个角色的装备栏 `EquipmentZone`、出战状态区 `CombatStatusZone`、角色自身 `CharacterState`（生命 / 充能 / 状态列表 / 元素附着） | 伤害链、技能流程、时机注册（`CharacterTiming`）、反应注册（`ReactionRegistry`）、形态 / 成长 | `src/families/character/` |
| **Summon** 召唤物 | `SummonDef` + `SummonEffectKind` | 召唤物区 `SummonZone`（上限 4 / 同名合并 / 可用次数递减 D12） | 生成 / 合并 / 触发递减 / 耗尽弃置 | `src/families/summon/{def.rs, zones/mod.rs}` |
| **Enemy** 敌人牌 | `EnemyDef`（生命 / 技能列表，复用 `SkillDef`） | **暂无区 / 无操作** | 只提供定义数据；敌人实体运行期承载**尚未设计**（`enemy/def.rs` 文件内标 `待接入`；留空.md 尚无专条，建议补登） | `src/families/enemy/def.rs` |
| **Status** 状态 | `StatusDef` + 5 个正式身份（`known.rs`）+ 秘传揭令容器 `ArcaneEdict` | **状态没有自己的区**：角色状态在 `CharacterState.states`（公共 `StateList`，D105），出战状态在 `CombatStatusZone` | 状态定义数据 / 身份指针 / 秘传揭令记账 | `src/families/status/{def.rs, known.rs, arcane_edict.rs}` |

> 三个「没有区的牌族」不是遗漏：敌人牌本轮只做定义；状态牌的承载按规则书分到角色区（角色状态）与出战状态区（出战状态）；召唤物的区在 `summon/zones/`。

### 区的口径（D40 / D42 / D182 / D183）

- **区 = 状态结构里的一个字段（变量）**：没有 `AreaId`、没有区登记表、没有「实体 → 所属区」映射；
- 敌我 = **同一套容器类型建两个具名实例**（`DefState.me` / `DefState.opp`），**不传 side 参数、不用 0/1 编码**（D29 / D34）；
- 区对外只给**只读指针**（`entries()` / `len()` / `stats()` 等），更新一律走**纯函数**（吃 `&self` 返回新值）；
- 时机：每个区自己的时机键（如 `SupportTiming` / `SummonTiming` / `CharacterZoneTiming` / `CombatStatusTiming`）→ `timeline::dispatch` **只排序、不执行**（D185 / D186）。

## ③ 公开入口（总览）

各牌族 `mod.rs` 只做导出；详细签名见各牌族专页：[[定义层-Character]]、[[定义层-Action-Card]]、[[定义层-Summon-Enemy-Status]]。

```text
定义层入口（示例）
- families::action_card::ActionCardType                 // 支援 / 装备 / 事件
- families::action_card::def::ActionCardDef             // 卡定义 + PlayConditionFn
- families::action_card::zones::{HandState, PileState, query}
- families::action_card::areas::{SupportZone, SupportDuration, HandCardStates, CurrentCost}
- families::character::{CharacterDef, SkillDef, SkillKind, CharacterState}
- families::character::zones::{CharacterZone, EquipmentZone, CombatStatusZone}
- families::character::damage_chain::{settle, DamageChainEnv, DamageModifiers, chain::ChainOutcome}
- families::character::skill_flow::{can_use, use_skill, use_skill_with_plunging, SkillUseContext}
- families::character::skill_flow::{AttackForm, PlungingMark, ForbiddenState, TechniqueUse}
- families::summon::{SummonDef, SummonEffectKind}; families::summon::zones::SummonZone
- families::enemy::def::EnemyDef
- families::status::{StatusType, StatusDef, known::FROZEN, arcane_edict::ArcaneEdict}
```

## ④ 不变量与禁止事项

- **不给区编号**：需要「区」就写成结构体字段（D42）；引擎只认实体号与实体容器。
- **容器不解释语义**：`StateList` / `SupportZone` 等只存数据；语义在各自定义与效果里（D108 / D112）。
- **数据只有一份**：名字 / 描述在 `generated`（D61 / D64）；定义里只存 `Localized` 或指向静态数据的指针，禁止第二份文案表。
- **纯函数优先**：所有游戏操作吃 `&self` 返回新值，失败 = 不改状态 + `None` / `false` / 空分支，不 panic（除零除外，D44）。
- **数值**一律 `Nat`（饱和）或 `ExactNat128`（概率）；`definitions/` 禁止裸 `+ - * /` 与裸整型（§8.3 / `#![deny(clippy::arithmetic_side_effects)]`），禁止 `f64`（D159）、禁止 `HashMap`（遍历序必须稳定）。
- **不建集中注册表**：框架只给注册接口，具体卡自己注册（D20 / D22）；`families/` 里没有「全部卡牌的表」。
- **具体卡不进 definitions**：本 crate 只给「形状与资源」（D240 / D241）；`cards` crate 默认不接入 simulation（D243）。

## ⑤ 与规则书 / D 编号的对应

| 主题 | 依据 |
|---|---|
| 三个区域（角色 / 支援 / 召唤物）+ 手牌 / 牌库 / 装备附属 | 规则书「游戏区域 I–VI」；`families/*/zones/` |
| 牌族 = id 区域；类型 / 标签分层 | D51 / D53 / D54 / D55 |
| 敌我不进引擎、两个具名实例 | D29 / D30 / D34 |
| 区 = 字段、无区号/区表 | D40 / D42 |
| 统计下沉 `stats/`、只读指针、可裁剪 | D181 / D182 / D183 / D187 |
| 时机由牌族自己定义并主动派发 | D184 / D185 / D186 |
| 记录 API / 内容类型单独文件 | D221 / D223 / D224 / D225 |
| 框架 / 具体卡分 crate | D240 / D241 / D242 / D243 |

## ⑥ 常见误用

1. **把 tag 当编号**：标签是零大小类型 + 静态元数据指针（D54 / D57），不能 `as u32`、不能按字符串比较；要比较用指针身份（`std::ptr::addr_eq`，D199 / D200）。
2. **给区加编号 / 建「实体 → 区」表**：违反 D42；区就是字段，实体在哪由代码自己知道。
3. **在 `families/` 里建注册表或统计中枢**：框架只给接口（D20）；具体卡会违反 D240。
4. **同一 id 不带牌族就引用**：不同牌族 id 可重复（D51），必须 `(CardFamily, CardId)`。
5. **把 stats 算进局面等价**：各区 `PartialEq` 明确排除统计（D187）。
6. **在定义里抄文案**：卡牌 / 状态 / 召唤物文本从 `generated` 取，不许手写第二份（D61 / D64 / D120）。
7. **把「持续回合」当作「可用次数」**：可用次数按**触发次数**递减（D12），持续回合按结束阶段递减（D13）。

## ⑦ 测试在哪

- `src/families/mod.rs :: tests::only_action_card_and_status_have_types`、`::type_enums_belong_to_their_own_family`（层级口径）；
- `src/families/action_card/mod.rs :: tests::action_card_has_exactly_three_types`（类型枚举）；
- `src/families/status/mod.rs :: tests::status_types_share_one_id_region`（两个状态类型共用 id 区域）；
- 各牌族专页列出的模块测试（例如 `families/character/types.rs :: tests::four_skill_kinds_are_covered`、`families/summon/zones/mod.rs :: tests::cap_is_four_and_fifth_is_rejected_without_state_change`）。

## ⑧ 待接入 / 待实测（引用 留空.md）

- **敌人牌没有区 / 运行期承载**：代码标 `待接入`；留空.md 目前**没有专条**（建议补登）；
- **具体卡牌只有 1 张样板**（`cards/src/cards/character`）：属于「卡牌实现」阶段的工作，留空 #12 记的是角色牌实现结构待问用户；多版本加载见 #24（D248 / D249 / D251）；
- **卡牌版本区间加载**未实现：留空 #24（D248 / D249 / D251）；
- **行动牌 / 状态里没有建的 type 子目录**：见下方「文档与代码不一致」；
- 各区自己的待实测（持续回合时机、支援区顺序、召唤物合并口径等）在对应牌族专页列出并引用 #67 / #93 / #94。

## 附：文档与代码不一致（本轮复核发现，供 Lead 核对）

1. `结构.md` §4.3 仍把标签画在 `families/<族>/types/<类型>/tags/` 下；**代码与 D53 / D55 一致地放在顶层 `src/tags/`** —— 以 D53 为准，结构图待更新。
2. `结构.md` §4.3 计划了 `families/action_card/types/`（support / equipment / event）与 `families/character/skills/`、`zones/status.rs`、`zones/skill.rs`；**实际代码**：行动牌没有 `types/` 目录（类型级行为在 `rules/` 的规则行与 `flow/` 里），角色的技能流程在 `families/character/skill_flow/`，角色状态用 `CharacterState::states` + `satiated.rs`。
3. `结构.md` 把装备栏写在 `character/zones/equipment.rs`（一致），但把「出战状态」写成 `zones/status.rs`；实际文件是 `zones/combat_status.rs`。
