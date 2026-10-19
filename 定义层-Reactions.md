# 定义层-Reactions

> 中文 · [[定义层-Reactions-EN|English]]

*本页范围：14 个元素反应身份、规则 / 效果表、`table::resolve`，以及纯函数反应效果与 `EffectOp` 请求。*

---

## 1. 职责

14 个元素反应身份 + 效果表 + 纯函数效果：输入反应事件与最小局面摘要，输出「本伤害 +N」与带精确概率的底层操作清单；不自己结算、不采样、不碰附着（附着消耗由伤害入口按 D167 处理）。插入式结算见 [[定义层-Timeline]]，记录契约见 [[定义层-Records]]。

## 2. 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| `ReactionIdentity` | `crates/definitions/src/families/character/attachment.rs` | 反应身份 trait；比较用 `identity_address()`，不能比 `&dyn` 地址 |
| 14 个身份 | `crates/definitions/src/reactions/*.rs` | 每文件一个 ZST + 静态实例：融化 / 蒸发 / 超载 / 超导 / 感电 / 冻结 / 扩散 / 结晶 / 燃烧 / 绽放 / 原激化 / 月感电 / 月绽放 / 月结晶 |
| `CONDITIONS` | 各反应文件 | `[ReactionCondition; N]`：同一对元素的两种先后各一条（扩散 / 结晶 8 条） |
| `table` | `reactions/table.rs` | `base_rules` / `rules` / `EFFECTS` / `effect_of` / `resolve` / `is_lunar` / `rule_matches` |
| 效果类型 | `reactions/effect.rs` | `ReactionEffectResult { damage_bonus, branches }`、`ReactionBranch { ops, probability: Fraction }`、`EffectContext`、`Side` |
| `EffectOp` | 同上 | 底层操作请求：`Damage` / `Status` / `Summon` / `ForceSwitch` / `AddCardToHand` / `HandCardStatus` |
| `entities` | `reactions/entities.rs` | 反应生成 / 附属的实体 id（冻结 106、护盾 203、草原核 116、激化领域 117、燃烧烈焰 115、雷暴云 205、月笼 212、月笼协奏 211） |

## 3. 公开入口

| 入口 | 文件 | 说明 |
|---|---|---|
| `base_rules() -> Vec<ReactionRule>` | `reactions/table.rs` | 11 条基础反应规则 |
| `rules(overrides: LunarOverrides) -> Vec<ReactionRule>` | 同上 | 启用的月反应规则在前（覆写基础反应） |
| `effect_table() -> &'static [EffectEntry]` | 同上 | 14 条效果登记项 |
| `effect_of(reaction)` | 同上 | 按身份数据地址查效果函数指针 |
| `resolve(event, context) -> Option<ReactionEffectResult>` | 同上 | 对一次已判定反应求效果 |
| `is_lunar(reaction)` / `rule_matches(rule, attachment, attack)` | 同上 | 是否月反应；规则条件是否命中 |

## 4. 不变量与禁止

> [!IMPORTANT]
> 效果函数是纯函数：不执行、不采样、不持有状态；随机效果在观测点展开成「具体分支 + 精确概率」（D190）。
> 本模块不碰附着（消耗按 D167 由伤害入口完成），也不把 `damage_bonus` 加进 `damage()`（D184 缺口）。

- 随机效果展开是临时的，不写进状态（D191）。
- 月反应覆写是反应部分级替换：启用时月反应规则排在基础规则前，原效果完全不执行（D14 / D128 / D129）；不要加角色级启用字段。
- 身份比较一律 `same_reaction_identity` / `identity_address`。

## 5. 依据（规则书与 D 编号）

> [!NOTE]
> 行为依据只读规则书（元素反应·规则 / 效果）+ 卡面 + 权威关键字；顺序依据 `结算顺序.md` §三。

| 反应 | 元素对（已覆盖 / 本次攻击） | 效果摘要 |
|---|---|---|
| 融化 | 冰/火（任一先后） | 本伤害 +2 |
| 蒸发 | 水/火 | 本伤害 +2 |
| 超载 | 雷/火 | 本伤害 +2；目标为出战角色时强制切换下一个角色 |
| 超导 | 雷/冰 | 本伤害 +1；目标以外所有敌方角色 1 点穿透伤害 |
| 感电 | 雷/水 | 本伤害 +1；目标以外所有敌方角色 1 点穿透伤害 |
| 冻结 | 冰/水 | 本伤害 +1；附属[冻结]（无法使用技能，持续到回合结束；受火/物理 +2 并移除） |
| 扩散 | 风 + 冰/水/火/雷 | 目标以外所有敌方角色 1 点该元素伤害 |
| 结晶 | 岩 + 冰/水/火/雷 | 本伤害 +1；我方出战角色 1 点护盾（可叠加，最多 2 点） |
| 燃烧 / 绽放 / 原激化 | 火/草、水/草、雷/草 | 本伤害 +1；分别生成燃烧烈焰 / 草原核 / 激化领域 |
| 月感电 / 月绽放 / 月结晶 | 水/雷、水/草、水/岩 | 月反应（见 `reactions/lunar_*.rs`） |

- D132：反应触发条件（同对元素两种先后）；D167：附着消耗；D184：伤害修正链 / 反应效果执行仍由调用方接。
- D190 / D191：观测展开 + 临时性；D14 / D128 / D129：月反应覆写；关键字 K3001 / K3009 / K3010。

## 6. 常见误用

> [!WARNING]
> 在反应效果里直接扣血 / 加状态会绕过统一执行器，并让记录与结算不一致。

1. 在效果函数里直接扣血 / 加状态：应产出 `EffectOp`，由执行器转调已有底层入口。
2. 期望 `damage()` 自动加 `damage_bonus` 或执行 `branches`：当前调用方必须在伤害前加值、伤害后执行分支。
3. 随机效果采样后返回单结果：违反 D190，应返回所有分支 + 精确概率。
4. 把月反应当独立元素对的新反应：它们与基础反应同元素对，靠规则表顺序覆写。
5. 用 `std::ptr` 比反应身份：ZST 地址可重合，应用 `same_reaction_identity`。

## 7. 测试

| 文件 | 测试 |
|---|---|
| 各反应文件 | `melt.rs::melt_adds_two_damage_with_no_extra_ops`、`crystallize.rs::crystallize_adds_one_and_shields_the_source_active_character`、`frozen.rs::frozen_adds_one_and_applies_frozen_status_to_the_reacted_character`、`lunar_charged.rs::lunar_charged_expands_random_hand_into_uniform_branches` |
| `reactions/mod.rs` | `melt_rule_plugs_into_the_existing_damage_entry`、`damage_entry_does_not_apply_the_bonus_yet` |
| `reactions/table.rs` / `entities.rs` | `EXPECTED_BONUS` 清单（14 身份 + 加伤值）；`entity_ids_are_the_rulebook_entities` |

## 8. 待接入与待实测

- `留空.md#52`：反应效果执行时机 = 步边界（D204），规则书顺序在同一步有后续 op 时可能不同（D259）。
- `留空.md#53`：反应效果是否应递归引发第二层反应未定。
- `留空.md#54` / `#55`：非伤害附着的消耗口径、风/岩不可附着形态是否判反应。
- `留空.md#56` / `#57` / `#58`：trace / record 路径不结算反应、pending 先后、写回时手牌费用表同步。
- `留空.md#16`：反应身份目前用名字字符串数据地址，计划改成每反应一份静态定义数据。
- 结晶护盾「最多 2 点」与状态 203「没有上限」冲突暂按封顶 2 点（`crystallize::SHIELD_STACK_CAP`），待实测。

---

最后核对：2026-10-19（代码：crates/definitions/src/reactions/table.rs:resolve）
