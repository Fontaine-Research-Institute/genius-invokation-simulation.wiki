# 定义层-Flow

> 中文 · [[定义层-Flow-EN|English]]

*本页范围：`flow/*` 端到端流程（使用技能 / 打牌 / 回合 / 终局 / 注入点 / 复苏 / 特技 / 幻变），含顺序、分支与待执行语义。*

---

## 1. 职责

`flow/*` 是**端到端流程层**：把入口请求（用技能 / 打牌 / 回合阶段 / 复苏 / 特技等）在一个 `&DefState` 上跑完「校验 -> 支付 -> 派发 / 执行 -> 一步效果 -> 步末 flush -> 步边界插入 -> 击倒清理 -> 终局判定」，返回**分支 + 精确概率 + 待执行 + 终局结果**。本层不拥有持久记录器，也不替调用方推进行动权。

## 2. 关键概念与类型

| 文件 | 职责 |
|---|---|
| `crates/definitions/src/flow/skill_use.rs` | 使用技能（`use_skill_me/opp`；旧 `SkillEffectPlan` / 新 `Step` 两条效果体路径） |
| `flow/play_card.rs` | 打出行事牌（普通 / 带时机 / 料理 / 秘传） |
| `flow/turn.rs` | 回合流程：回合开始、投掷 / 重投、阶段广播、宣布结束、结束阶段、下一回合 |
| `flow/game_end.rs` | 终局判定薄入口（`settlement_outcome` / `is_terminal`） |
| `flow/hooks.rs` | 注入点：`DefeatCleanup`（D255）与 `DrawHooks`（F10 / D188） |
| `flow/revive.rs` | L2 复苏端到端（次数判定 + 复苏 + 计数更新） |
| `flow/technique.rs` | L4 特技端到端（判定 / 支付卡面费用 / 战斗行动 / 恒空 SkillUsed） |
| `flow/elemental_transmutation.rs` | L9 元素幻变：投掷阶段 2+2 转换、首次生成转换 |
| `flow/pending.rs` | 统一待执行 `FlowPending` / `PendingSet` + 分派执行器 |
| `flow/recorded.rs` / `record.rs` | 记录器路径（`use_skill_*_recorded`、`play_card_*_recorded`；`FlowRecord`） |
| `flow/switch_character.rs` / `tuning.rs` | 切换角色 / 元素调和（支付在 flow；区操作在 state/flows） |

### 2.1 分支与待执行

| 概念 | 口径 |
|---|---|
| 分支（D190） | 每个入口返回 `Vec<Branch>`；每支带 `state` + `probability: Fraction`（精确分数，不采样）；确定性入口用 `single()` |
| 待执行（D186） | 派发只排序、不执行；各区 `*Pending` 归一成 `FlowPending` / `PendingSet`（`me` / `opp`） |
| 执行器 | `execute_pending(&DefState, &PendingSet) -> DefState` / `execute_pending_mut`，只按类型送到对应 `execute_*` |
| 谁执行 | 入口内部已执行的在结果里标「已执行，保留供观测」；返回的 `pending` 才需调用方在步边界执行 / 插入（D196 / D204） |

### 2.2 注入点 `flow/hooks.rs`

| 类型 / 函数 | 文件 | 说明 |
|---|---|---|
| `DefeatCleanup = fn(&DefState, Perspective) -> (DefState, PendingSet)` | `flow/hooks.rs` | D255「结算 -> 清理 -> 判终局」的清理回调；上层注入真实实现，默认 `NO_DEFEAT_CLEANUP` 不改任何东西 |
| `apply_defeat_cleanup(state, cleanup, &mut pending)` | `flow/hooks.rs` | 先 me 后 opp；清理派发的待执行并入 `pending` |
| `DrawHooks { base_cost: Option<&dyn Fn(CardId) -> Vec<CostComponent>> }` | `flow/hooks.rs` | F10 手牌费用表 + D188 `drawn_marks` 物化 |
| `apply_draw_branch(player, &DrawBranch, hooks)` | `flow/hooks.rs` | 手牌 / 牌库落地 -> 费用表同步（有 `base_cost`）-> `drawn_marks` 物化进手牌卡状态表（空注册表，不派发状态触发） |

### 2.3 主要 Env（只借不拥有）

| Env | 文件 | 关键字段 |
|---|---|---|
| `SkillFlowEnv` | `flow/skill_use.rs` | `triggers: SkillTriggerBook`、`keyword_triggers: TriggerBook`、`defeat_cleanup`、`allow`、`rules`、`reaction_registry`、`reaction_triggers`、`mastery`、`increases`、`effect_context`、`alloc`、`policy`、`energy_gain_bonus`、`same_color` |
| `PlayCardEnv` | `flow/play_card.rs` | `triggers: PlayTriggerBook`、`support_triggers`、`equipment_triggers`、`keywords: Option<KeywordEnv>`、`defeat_cleanup` |
| `TurnEnv` | `flow/turn.rs` | `triggers`（阶段广播单表）、`combat_status`、`summons`、`supports`、`draw: DrawHooks` |

## 3. 公开入口

### 3.1 使用技能 `flow/skill_use.rs`

| 入口 | 说明 |
|---|---|
| `use_skill_me` / `use_skill_opp` | 读使用方根状态 `PlayerDefs::plunging`；传 `settlement: &mut SkillFrames`（= `families::character::skill_flow::timing::CharacterFrames` 别名） |
| `use_skill_me_with_plunging` / `use_skill_opp_with_plunging` | 显式传 `PlungingMark`（D256） |
| `SkillUseRequest { skill, prepared, effect }` | `effect: SkillEffectBody::Plan(...)` 旧路径 / `Step(&Step)` 新路径 |

**内部顺序**：取双方出战角色（旧路径伤害计划要求对方有出战，否则 `NoTargetCharacter`）-> `skill_flow::use_skill_with_plunging` 内 `can_use` -> 派发 before -> 支付（骰 / 能量）-> 充能 -> 派发 after -> 记使用次数 -> 效果体（旧 `Plan` 走 damage_chain；新 `Step` 走 `execute_step_*`）-> 新路径步末 flush -> 每支：`battle_action_end_*` 清除使用方下落标记 -> `apply_defeat_cleanup` -> `settlement_outcome` -> 「使用后」只派发不执行（旧路径反应派发进分支 `pending`；新路径步末已 flush、恒空）。

### 3.2 打牌 `flow/play_card.rs`

| 入口 | 说明 |
|---|---|
| `play_card_me` / `play_card_opp` | 普通入口；默认快速行动 |
| `play_card_me_with_timing` / `play_card_opp_with_timing` | 按 `has_combat_action_tag` 判行动时机（D263 / S8.8） |
| `play_card_me_food` / `play_card_opp_food`（+`_with_timing`） | 料理：普通料理（角色区）或复苏料理（击破区）；返回 `FoodPlayOutcome { play, revived_this_round }` |
| `play_card_me_arcane` / `play_card_opp_arcane`（+`_with_timing`） | 秘传：前置 `ArcaneEdict::can_play`，成功后 `record_play`；返回 `ArcanePlayOutcome { play, edict }` |

**普通打牌顺序**：行动时机（`timing_of_card_play`）-> 手牌检查 -> 打出条件 `play_condition`（D217，在付费与「打出前」之前）-> 「打出前」派发并执行 -> 支付 + 离开手牌 + 落位（支援 / 装备 / 事件）-> 事件牌一步效果体 -> 步末 flush -> 饱腹（料理）-> `apply_defeat_cleanup` -> `settlement_outcome` -> 「打出后」只派发（`PlayCardOutcome::after`，调用方执行）。

**落位**：`CardPlacement::Support { value, duration }`（Z6）/ `Equipment { character, slot, required_weapon, character_equip }` / `Event { effect: Option<&Step> }`。失败一律保证入参不变，错误见 `PlayCardError`（`NotInHand` / `NotEnoughDice` / `CannotEquip` / `PlacementMismatch` / `MissingKeywordEnv` / `ConditionNotMet` / `ArcaneNotPlayable` / `FoodTargetNotAllowed` / `FoodReviveNotAllowed`）。

### 3.3 回合流程 `flow/turn.rs`

| 入口 | 说明 |
|---|---|
| `round_begin` / `begin_next_round` | 回合开始：回合 +1、计数清零、派发 RoundBegin、终局判定 |
| `roll_phase` / `roll_me/opp` / `reroll_me/opp` | 投掷 / 重投：观测展开为分支 + 精确概率（D190） |
| `roll_me/opp_with_transmutation` | 元素幻变开关：`None` 与旧行为一致；`Some` = 8 颗里固定 2+2 |
| `action_phase_start` / `action_phase_end` | 阶段广播（只派发） |
| `declare_round_end_me/opp` / `RoundEndState` | 宣布回合结束；双方都宣布后写 `first_player`、进入结束阶段（S3.6） |
| `end_phase_me_first/opp_first` / `end_phase_by_first_player` / `round_end` | 结束阶段（S2.4 / D262） |

`TurnEndOutcome { branches, end_phase, pending, support_me, support_opp }`；每支 `TurnEndBranch { state, probability, outcome }`。

**`end_phase_*` 内部顺序（D262）**：出战状态 / 召唤物 tick -> 执行结束阶段触发的效果（先手方全部 -> 另一方；同侧按 S7.5 来源类别 -> 进场先后；`end_phase` / `pending` 已执行、保留供观测）-> 支援区持续回合 tick（Z6；`support_me/opp` 未执行）-> 双方各抓 2 张（分支交叉相乘 + `fold_states` 折叠；走 `apply_draw_branch`）-> 每支带终局判定。

### 3.4 终局 / 复苏 / 特技 / 幻变

| 入口 | 文件 | 说明 |
|---|---|---|
| `settlement_outcome(state)` / `is_terminal(state)` | `flow/game_end.rs` | = `state::terminal::terminal` 的薄入口；调用时点 = 结算 + 清理之后 |
| `revive_me/opp(state, env, card, character, hp)` | `flow/revive.rs` | `ReviveEnv { characters, revived_this_round }`；错误 `NoReviveLeft` / `NotRevivable` / `CharacterZoneFull` |
| `use_technique_me/opp(state, env, request)` | `flow/technique.rs` | `TechniqueEnv { skill_triggers }`、`TechniqueRequest { who, cost, same_color, target }`；返回战斗行动 + 恒空 `skill_used` |
| `transmute_roll_phase_me/opp` / `transmute_opening_me/opp` | `flow/elemental_transmutation.rs` | 投掷阶段 2+2 / 第 1 轮首次生成转换；直投钩子只转骰池里的 4 颗 |
| `fold_states(branches)` | `flow/mod.rs` | 折叠相同局面、概率相加（D191） |

## 4. 不变量与禁止

> [!IMPORTANT]
> 纯函数：入参 `&DefState` 不变；失败 `Err` / 无分支时状态不变。
> 所有随机点展开为分支 + 精确 `Fraction`，不采样；分支概率之和应为 1。
> 步是原子单位（D204）：步内不插入；flow 只在步末 / 步边界 flush / 插入。

> [!WARNING]
> `before`（技能 / 打出前）已由 flow 执行；`PlayCardOutcome::after`、`support_me/opp` 与分支 `pending` 未执行。
> `TurnEndOutcome::end_phase` / `pending` 已按序执行，调用方不要再执行。
> 行动权推进不在 flow：`timing` 只报告时机，不切换行动方。

## 5. 依据（规则书与 D 编号）

| 规则 / 决策 | 落点 |
|---|---|
| S3.1 行动（快速 / 战斗）+ S8.8 战斗行动（行动牌） | `play_card_*_with_timing` / `timing_of_card_play`（D263） |
| S2.4 结束阶段「1 效果 -> 2 抓牌」 | `turn::turn_end`（D262） |
| S7.5 结算顺序（当前牌手 -> 来源类别 -> 进场先后） | `skill_use` / `play_card` / `turn` 的派发排序 |
| S8.10 下落攻击 | `use_skill_*_with_plunging` + `battle_action_end_*`（D256 / D261） |
| S8.1 料理（饱腹 / 每回合复苏 1 次） | `play_card_*_food` + `flow::revive`（L1 / L2） |
| K58 特技（战斗行动、不派发 SkillUsed、伤害不算角色造成） | `flow::technique`（L4） |
| Z12 / K311 秘传（每位牌手 1 张 / 揭令消耗） | `play_card_*_arcane`（D264） |
| Z6 支援牌持续回合 | `CardPlacement::Support{duration}` + support tick |
| L9 元素幻变 | `roll_*_with_transmutation` + `flow::elemental_transmutation` |
| D186 派发只排序、不执行 | `pending.rs` + 各入口字段口径 |
| D190 / D191 观测展开 + 折叠 | 各分支 + `fold_states` |
| D196 插入式结算（不是栈） | `timeline::Resolution` / `SkillFrames` / `ReactionFrames` |
| D204 / D208 一步原子、Repeat 同属一步 | `execute_step_*` / `execute_steps_*` |
| D225 / D227 流程记录 | `FlowRecord` + `flow/recorded.rs` |
| D255 结算 -> 清理 -> 终局 | `DefeatCleanup` 注入 |
| D267 / D268 双负 | `settlement_outcome` -> `Outcome::BothLose` |
| D270 第七轮收口 | 本页对应 1130 tests 基线 |

## 6. 常见误用

> [!WARNING]
> 把 `SkillOutcome::before` / `PlayCardOutcome::before` 再执行一次；它们已执行，仅供观测 / 记录。
> 在一步执行器内手动 insert / execute_pending；插入只能在步边界（D204）。
> 打秘传牌走普通 `play_card_me`；普通入口不做揭令判定 / 记账（Z12 专门入口）。

> [!TIP]
> 终结前要清理击倒：通过 `SkillFlowEnv::defeat_cleanup` / `PlayCardEnv::defeat_cleanup` 注入真实实现（默认 no-op）。
> 抓牌后要费用表正确：结束阶段注入 `TurnEnv::draw = DrawHooks::with_base_cost(...)`；开局抓牌在 `state/flows/opening` 自带 `base_cost`。

- 打料理牌不传 `FoodReviveEnv` 却期望目标在击破区：会得到 `FoodTargetNotAllowed`。
- 把 `TechniqueOutcome::skill_used` 当成会派发：它恒空（K58）。
- 用 `transmute_roll_phase_*` 代替 `roll_*_with_transmutation`：直投钩子只转 4 颗骰，不生成 8 颗骰分支。

## 7. 测试

- `flow/skill_use.rs`：`skill_end_to_end_pays_damages_and_runs_reaction`、`skill_fails_without_enough_dice_and_changes_nothing`、`skill_pays_energy_for_burst_style_effects`、`skill_damage_goes_through_shield_and_reduction`、`after_skill_pending_is_inserted_at_the_current_settlement_position`、`before_skill_pending_is_dispatched_and_executed_before_the_effect_body`、`passive_skill_cannot_be_used_and_changes_nothing`、`damage_plan_without_enemy_active_character_is_rejected`、`opp_entry_uses_the_same_pipeline_and_binds_sides_correctly`、`step_effect_body_matches_the_plan_path_on_the_same_damage`、`step_pending_is_flushed_at_the_step_boundary_before_the_after_insertion`、`after_skill_triggers_follow_current_player_first_*`、`plunging_mark_turns_the_next_normal_attack_into_plunging_and_is_cleared`、`use_skill_reads_the_plunging_mark_from_state_and_clears_it_after_the_action`、`defeat_cleanup_runs_before_the_terminal_judgement`、`skill_branch_outcome_waits_for_defeat_cleanup`。
- `flow/play_card.rs`：`support_card_goes_to_the_support_zone_and_pays_dice`、`full_support_zone_returns_one_branch_per_discard_choice`、`equipment_card_goes_to_the_equipment_zone_of_the_target_character`、`event_card_step_effect_runs_at_the_step_boundary`、`before_play_pending_is_executed_and_after_pending_is_returned`、`condition_is_checked_before_the_cost_check`、`play_card_triggers_follow_current_player_first_with_two_registries`、`card_play_timing_is_fast_unless_the_card_has_the_combat_action_rule`、`arcane_play_consumes_the_edict_and_rejects_the_second_play`、`food_play_marks_the_target_satiated`、`revive_food_puts_the_target_back_and_marks_it_satiated`、`defeat_cleanup_runs_before_the_terminal_judgement`。
- `flow/turn.rs`：`round_begin_resets_skill_uses_and_dispatches_the_broadcast`、`roll_me_returns_eight_dice_branches_with_probability_one`、`reroll_keeps_dice_count_and_replaces_the_selected_ones`、`end_phase_ticks_combat_status_and_summons`、`end_phase_ticks_support_durations_and_returns_pending_to_callers`、`end_phase_draws_two_cards_for_each_side`、`end_phase_draw_branches_combine_with_exact_probabilities`、`end_phase_branch_carries_the_terminal_outcome`、`declare_round_end_records_first_declarer_and_opens_the_end_phase`、`first_declarer_becomes_the_next_round_first_player`、`ordered_end_phase_follows_the_first_player`、`end_phase_effects_execute_before_the_draw`、`roll_with_transmutation_guarantees_two_plus_two_among_eight_dice`、`opening_transmutation_applies_in_round_one`、`end_phase_draw_syncs_costs_and_materializes_drawn_marks`。
- `flow/game_end.rs`：`settlement_outcome_reads_the_state_without_changing_it`、`unstarted_or_ongoing_games_are_not_terminal`。
- `flow/hooks.rs`：`draw_hooks_sync_the_cost_table_for_new_hand_cards`、`draw_branch_materializes_drawn_marks_into_hand_card_states`、`apply_defeat_cleanup_cleans_both_sides_and_merges_pending`、`default_cleanup_is_a_noop`。
- `flow/revive.rs`：`revive_puts_the_character_back_and_counts_once`、`revive_is_rejected_when_the_round_count_is_used_up`、`revive_rejects_characters_that_are_not_defeated`、`revive_rejects_a_full_character_zone`、`revive_opp_does_not_touch_me`。
- `flow/technique.rs`：`technique_is_a_combat_action_and_dispatches_no_skill_used`、`technique_without_a_card_cost_does_not_pay`、`technique_rejection_reasons_are_surfaced`、`technique_rejects_when_the_card_cost_cannot_be_paid`、`use_technique_opp_binds_the_other_side`。
- `flow/elemental_transmutation.rs`：`roll_phase_hook_turns_four_dice_into_two_plus_two`、`roll_phase_hook_rejects_fewer_than_four_dice_without_changing_state`、`opening_hook_only_applies_in_round_one`、`hook_is_additive_and_does_not_change_existing_flow_results`。

## 8. 待接入与待实测

> [!NOTE]
> 旧留空 #66 / #67 / #68 / #89 / #90 / #97 / #105 / #108 / #110 / #122 多条已被第七轮实现覆盖，
> 只更新了 §二十二 汇总；正文措辞待统一（详见交付消息与留空正文）。

- `DefeatCleanup` 现为整侧纯函数（非逐角色 + `DefeatHpReset` 形式）；只注入 `use_skill_*` / `play_card_*`，结束阶段分支未注入（留空 §二十二 #122）。
- `drawn_marks` 物化不派发「手牌卡状态加上」触发（留空 §二十二 #122）。
- 结束阶段阶段广播只有一张 `TurnTriggers`（对方侧待接入，留空 #91）。
- 支援牌持续回合递减时机（留空 #67/#93）与「支援效果 vs 抓牌」顺序偏差（留空 #94）。
- L9 幻变时序与触发条件由卡牌层给（留空 #108/#118/#122）。
- 秘传揭令容器由调用方持有（`ArcaneEdict`，D264）；判定与 D217 条件先后规则书未写（留空 #99）。
- 复活与料理生效先后 / 复苏后生命值 / 目标阵营限制：留空 #109/#119。
- 特技是否占每回合使用次数 / 费用规则 / 目标合法性：留空 #85/#86/#101。
- 记录器路径：`play_card_*_recorded_with_timing` 已有；`use_skill_*_recorded` 无 `_with_plunging` 变体（待确认）。
- 行动权推进不归 flow（`DefRules::to_move` 仍是占位，见 [[定义层-State]]）。

---

最后核对：2026-10-19（代码：`crates/definitions/src/flow/` 各文件；`flow/hooks.rs`:DefeatCleanup / DrawHooks）
