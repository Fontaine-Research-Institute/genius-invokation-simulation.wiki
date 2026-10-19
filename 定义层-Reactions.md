# 定义层-Reactions

## ① 一句话职责

14 个元素反应身份 + 效果表 + 纯函数效果：输入反应事件与最小局面摘要，输出「本伤害 +N」和带精确概率的底层操作清单；不自己结算、不采样、不碰附着（附着消耗由伤害入口按 D167 处理）。见 [[定义层-Timeline]] 的插入式结算与 [[定义层-Records]] 的记录契约。

## ② 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| `ReactionIdentity` | `crates/definitions/src/families/character/attachment.rs` | 反应身份的 trait；身份比较用 `identity_address()`（指向身份数据地址，D57 / D58），**不能比 `&dyn` 地址**（ZST 地址可重合）。 |
| 14 个反应身份 | `crates/definitions/src/reactions/*.rs` | 每个文件一个零大小类型 + 静态实例：`MELT`、`VAPORIZE`、`OVERLOADED`、`SUPERCONDUCT`、`ELECTRO_CHARGED`、`FROZEN`、`SWIRL`、`CRYSTALLIZE`、`BURNING`、`BLOOM`、`QUICKEN`、`LUNAR_CHARGED`、`LUNAR_BLOOM`、`LUNAR_CRYSTALLIZE`（规则书 17 条基础 + 3 条月反应；扩散 / 结晶各折叠成一个身份）。 |
| `CONDITIONS` | 各反应文件 | `[ReactionCondition; N]`：同一对元素的两种先后各一条（扩散 / 结晶为 8 条）。 |
| `table` | `reactions/table.rs` | `base_rules()`（11 条基础）、`rules(LunarOverrides)`（月反应覆写在前）、`EFFECTS: [EffectEntry; 14]`、`effect_of`、`resolve`、`is_lunar`、`rule_matches`。 |
| 效果类型 | `reactions/effect.rs` | `ReactionEffectFn`、`ReactionEffectResult { damage_bonus, branches }`、`ReactionBranch { ops, probability: Fraction }`、`EffectContext`、`Side`（触发方 / 承载方相对侧）。 |
| `EffectOp` | 同上 | 底层操作请求：`Damage` / `Status` / `Summon` / `ForceSwitch` / `AddCardToHand` / `HandCardStatus`；每个变体对应一个已有底层入口，效果函数只产出请求。 |
| `entities` | `reactions/entities.rs` | 反应生成 / 附属的实体 id（冻结 106、护盾 203、草原核 116、激化领域 117、燃烧烈焰 115、雷暴云 205、月笼 212、月笼协奏 211）。 |

## ③ 公开入口

```rust
// reactions/mod.rs re-exports
pub use effect::{uniform_hand_branches, EffectContext, EffectOp, HandCardStatus,
                 ReactionBranch, ReactionEffectFn, ReactionEffectResult, Side, StatusTarget, TargetScope};
pub use table::{base_rules, effect_of, effect_table, is_lunar, resolve, rule_matches, rules,
                EffectEntry, LunarOverrides, BASE_RULE_COUNT, EFFECTS, EFFECT_COUNT, LUNAR_RULE_COUNT};

// table.rs
pub fn base_rules() -> Vec<ReactionRule>;                         // 11 条基础反应
pub fn rules(overrides: LunarOverrides) -> Vec<ReactionRule>;     // 启用的月反应在前
pub fn effect_table() -> &'static [EffectEntry];                  // 14 条
pub fn effect_of(reaction: &'static dyn ReactionIdentity) -> Option<ReactionEffectFn>;
pub fn resolve(event: &ReactionEvent, context: &EffectContext) -> Option<ReactionEffectResult>;
pub fn is_lunar(reaction: &'static dyn ReactionIdentity) -> bool;
pub fn rule_matches(rule: &ReactionRule, attachment: &Attachment, attack: Element) -> Option<Element>;
```

## ④ 不变量与禁止事项

- **效果函数是纯函数**：吃事件 + 摘要，返回结果；不执行、不采样、不持有状态。
- **不采样**：随机效果（月感电 / 月绽放 / 月结晶）在观测点展开成「具体分支 + `Fraction` 精确概率」（D190），展开临时、不写进状态（D191）。
- **不碰附着**：反应对已覆盖元素 / 本次攻击元素的消耗由伤害入口按 D167 完成；本模块只判定 / 产出效果。
- **不加伤**：`ReactionEffectResult::damage_bonus` 只是「本伤害 +N」，由调用方在 `damage()` 前加到本次伤害；`damage()` 本身不执行本表效果（D184 缺口）。
- 月反应覆写是**反应部分级替换**：启用时月反应规则排在基础规则前，同元素对先命中 -> 原效果完全不执行（D14 / D128 / D129）；不要加「角色级启用字段」。
- 身份比较一律 `same_reaction_identity` / `identity_address`；不要用 `&dyn` 指针。

## ⑤ 与规则书 / D 编号的对应

| 反应 | 元素对（已覆盖 / 本次攻击） | 效果摘要 |
|---|---|---|
| 融化 | 冰/火（任一先后） | 本伤害 +2 |
| 蒸发 | 水/火 | 本伤害 +2 |
| 超载 | 雷/火 | 本伤害 +2；目标为出战角色时强制切换下一个角色 |
| 超导 | 雷/冰 | 本伤害 +1；目标以外所有敌方角色 1 点穿透伤害 |
| 感电 | 雷/水 | 本伤害 +1；目标以外所有敌方角色 1 点穿透伤害 |
| 冻结 | 冰/水 | 本伤害 +1；附属[冻结]（无法使用技能，持续到回合结束；受火/物理 +2 并移除） |
| 扩散 | 风 + 冰/水/火/雷 | 目标以外所有敌方角色 1 点**该元素**伤害 |
| 结晶 | 岩 + 冰/水/火/雷 | 本伤害 +1；我方出战角色 1 点护盾（可叠加，最多 2 点） |
| 燃烧 | 火/草 | 本伤害 +1；生成[燃烧烈焰]（结束阶段 1 火伤，可用 1，最多叠 2） |
| 绽放 | 水/草 | 本伤害 +1；生成[草原核]（火/雷对敌方出战 +2，可用 1） |
| 原激化 | 雷/草 | 本伤害 +1；生成[激化领域]（雷/草对敌方出战 +1，可用 2） |
| 月感电 | 水/雷 | 生成[雷暴云]（结束阶段 2 雷伤，可用 1，无限叠）；入场 / 可用增加时赋予敌方随机 1 张手牌[电击] |
| 月绽放 | 水/草 | 本伤害 +1；赋予我方随机 1 张手牌[费用降低] |
| 月结晶 | 水/岩 | 本伤害 +1；生成 1 张[月笼协奏]加入手牌 |

- 规则书·元素反应·规则：① 对已有元素附着的目标造成特定元素伤害 -> 引发反应；② 非伤害形式附着也会引发反应，结算时**忽略所有伤害类效果**（`ReactionEffectResult::without_damage`）。
- D132：反应触发条件（同对元素两种先后）；D167：附着消耗；D184：伤害修正链 / 反应效果执行仍是调用方接的缺口；D190 / D191：展开 + 临时性。
- 月反应覆写：D14 / D128 / D129；关键字 K3001 / K3009 / K3010。

## ⑥ 常见误用

1. 在反应效果函数里直接扣血 / 加状态 —— 应产出 `EffectOp`，由执行器转调已有底层入口。
2. 期望 `damage()` 自动加 `damage_bonus` 或自动执行 `branches` —— 当前调用方必须在伤害前加值、伤害后执行分支。
3. 对随机效果做采样再返回单个结果 —— 违反 D190；应返回所有分支 + 精确概率。
4. 把月反应当成独立元素对的新反应 —— 月反应与基础反应同元素对，靠规则表顺序覆写。
5. 用 `std::ptr` 比反应身份 —— ZST 地址可重合；用 `same_reaction_identity`。

## ⑦ 测试在哪

- 每个反应文件：如 `melt.rs::melt_adds_two_damage_with_no_extra_ops`、`overloaded.rs`、`crystallize.rs::crystallize_adds_one_and_shields_the_source_active_character`、`frozen.rs::frozen_adds_one_and_applies_frozen_status_to_the_reacted_character`、`lunar_charged.rs::lunar_charged_expands_random_hand_into_uniform_branches`、`lunar_bloom.rs::lunar_bloom_with_empty_hand_only_adds_damage`；
- `reactions/mod.rs::melt_rule_plugs_into_the_existing_damage_entry`、`damage_entry_does_not_apply_the_bonus_yet`；
- `reactions/table.rs` 的 `EXPECTED_BONUS` 清单测试（14 身份 + 加伤值）；`entities.rs::entity_ids_are_the_rulebook_entities`。

## ⑧ 待接入 / 待实测

- `留空.md#52`：反应效果执行时机 = 步边界（D204），规则书「附着 -> 反应 -> 继续原步骤」在同一步还有后续 op 时顺序可能不同（D259）；
- `留空.md#53`：反应效果不再递归引发第二层反应，是否应递归未定；
- `留空.md#54` / `#55`：非伤害附着的消耗口径、风/岩不可附着形态是否判反应；
- `留空.md#56` / `#57` / `#58`：trace / record 路径不结算反应、反应子结算 pending 与步 pending 先后、写回时手牌费用表未同步；
- `留空.md#16`：反应身份目前用名字字符串数据地址当身份，计划改成每反应一份静态定义数据；
- 结晶护盾「最多 2 点」与状态 203「没有上限」的冲突暂按封顶 2 点（`crystallize::SHIELD_STACK_CAP`）——待实测。
