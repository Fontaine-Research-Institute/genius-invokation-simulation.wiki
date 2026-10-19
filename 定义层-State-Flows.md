# 定义层-State-Flows

> 中文 · [[定义层-State-Flows-EN|English]]

*本页范围：`state/flows/*` 区流程纯函数（开局 / 切换 / 击倒 / 复苏 / 结束阶段 / 回合开始 / 下落标记清除）。*

---

## 1. 职责

`state/flows/*` 是**区流程纯函数层**：把「开局 / 切换 / 击倒 / 复苏 / 结束阶段 / 回合开始 / 下落标记清除」这些**区域级操作**写成「`&DefState` -> 新 `DefState` + 派发出来的待执行」。本层只改区、只派发（D186），**不执行**触发效果、不判终局。

## 2. 关键概念与类型

| 文件 | 职责 | 关键类型 |
|---|---|---|
| `crates/definitions/src/state/flows/opening.rs` | 游戏准备：起手抓 5、换牌、选首发 | `PregameHooks`、`PregameChoices` |
| `state/flows/switch.rs` | 切换角色 / 击倒后补位 + 出战状态转移 | `SwitchOutcome` |
| `state/flows/defeat.rs` | 击倒清理（移出角色区、弃装备、清状态 / 充能、重置生命上限、记入击倒区） | `DefeatHpReset`、`DefeatOutcome` |
| `state/flows/revive.rs` | 复苏：击倒区 -> 角色区、生命复位 | `ReviveOutcome` |
| `state/flows/end_phase.rs` | 结束阶段 tick：出战状态 / 召唤物持续回合与可用次数、解除饱腹 | `EndPhasePending`、`EndPhaseOutcome` |
| `state/flows/round_begin.rs` | 回合开始：回合 +1、每回合计数清零、下落标记清除 | — |
| `state/flows/plunging.rs` | 战斗行动结束：清除该方下落攻击标记 | — |

共同口径：纯函数（入参不变，内部克隆后改私有区）；只派发不执行（D186）；成对入口 `*_me` / `*_opp`，不传 Side 参数（D34）。

## 3. 公开入口

| 入口 | 文件 | 说明 |
|---|---|---|
| `draw_opening_hands` / `mulligan` / `choose_first_characters` / `pregame` | `state/flows/opening.rs` | 起手（秘传优先）-> 换牌 -> 选首发；展开分支 + 精确概率（D190） |
| `switch_me` / `switch_opp` / `choose_active_after_defeat_me/opp` | `state/flows/switch.rs` | 角色区切换 -> 出战状态转移；不付骰子；补位只派发 `SwitchIn + ActiveChanged` |
| `defeat_me` / `defeat_opp` | `state/flows/defeat.rs` | 击倒清理；需要按角色给 `DefeatHpReset{definition, growth}` |
| `revive_me` / `revive_opp` | `state/flows/revive.rs` | 击倒区 -> 角色区；生命复位；`Entered` 派发 |
| `end_phase_me_first` / `end_phase_opp_first` | `state/flows/end_phase.rs` | 出战状态 / 召唤物 tick；解除饱腹；只派发 |
| `begin_round` / `battle_action_end_me/opp` | `state/flows/round_begin.rs`、`plunging.rs` | 回合推进 / 清除下落标记 |

```rust
pub struct PregameHooks<'a> {
    pub arcane: &'a dyn Fn(CardId) -> bool,        // 是否「秘传」（起手第 1 步优先抓）
    pub base_cost: &'a dyn Fn(CardId) -> Vec<CostComponent>, // 基础费用
}
pub fn pregame(state: &DefState, choices: &PregameChoices,
               hooks: &PregameHooks) -> Vec<(DefState, Fraction)>
```

```rust
pub fn switch_me(state: &DefState, to: EntityId,
                 characters: &CharacterZoneTriggers,
                 combat_status: &CombatStatusTriggers) -> Option<SwitchOutcome>
pub fn defeat_me(state: &DefState, character: EntityId, hp: &DefeatHpReset,
                 characters: &CharacterZoneTriggers,
                 equipment: &EquipmentTriggers) -> Option<DefeatOutcome>
pub fn revive_me(state: &DefState, character: EntityId, hp: Nat,
                 characters: &CharacterZoneTriggers) -> Option<ReviveOutcome>
```

**顺序**：`switch_*` 先角色区（`SwitchOut` -> `SwitchIn` -> `ActiveChanged`）再出战状态转移（`Transferred`）；`defeat_*` 移出角色区（`Left`）-> 弃装备（`Discarded`）-> 清状态 / 附着 / 充能（饱腹 `clear_on_defeat`）-> 重置生命上限（D238）-> 记入击倒区；`revive_*` 生命复位 -> `add_with_triggers`（`Entered`）-> 从击倒区移除。

`end_phase_*` 只做 tick：出战状态 / 召唤物持续回合与可用次数 -1、耗尽弃置、解除双方饱腹；`me_first` / `opp_first` 只影响派发顺序。支援牌持续回合 tick 在 `flow::turn::tick_support_side`（Z6）。

## 4. 不变量与禁止

> [!IMPORTANT]
> 入参 `&DefState` 一个字节不改；所有失败都是 `None` / `Err` 且状态不变。
> 区流程不执行 `*Pending`（D186）；调用方必须在步边界执行 / 插入，顺序见 `flow::pending`。
> 击倒清理必须发生在结算完成之后（S7.3）；HP 归 0 未清理时 `terminal` 仍判 `Ongoing`。

> [!WARNING]
> 切换流程不付骰子、击倒流程不选补位、复苏流程不判次数 / 不加饱腹。
> 这些分别由 `flow::switch_character` / `flow::turn::choose_*` / `flow::revive` / `flow::play_card_*_food` 负责。
> 击倒 / 复苏不改击倒区规则语义：`defeated` 是内部记录、不派发时机（留空 #75）。

## 5. 依据（规则书与 D 编号）

| 规则 / 决策 | 落点 |
|---|---|
| 规则书·游戏准备（起手 5、换牌、选首发） | `opening.rs` |
| S8.1 / S2.4 结束阶段（持续回合 -1、耗尽弃置） | `end_phase.rs` + `flow::turn` |
| S7.3 击倒（装备 / 状态弃置、充能清空） | `defeat.rs` |
| 游戏区域 I(5) 出战角色被击倒后补位 | `switch::choose_active_after_defeat_*` |
| 特殊词条「料理」饱腹：回合结束或击倒解除 | `end_phase.rs` + `defeat.rs` |
| S8.10 切换后下落攻击标记 | `switch.rs` + `plunging.rs` |
| D34 / D35 成对入口 | 全部 `*_me/*_opp` |
| D121 / D133 支付归被花的东西 | 切换不付骰 |
| D186 派发只排序 / 不执行 | 全部 `*Pending` |
| D190 分支 + 精确概率 | `opening` 的抓牌 / 换牌 |
| D193 击倒清理归角色块 | `defeat.rs` |
| D238 生命上限定义值 / 实际值 | `DefeatHpReset` / `DefeatOutcome::reset_growth` |
| D255 清理顺序（结算 -> 清理 -> 判终局） | `revive/defeat` 供 flow 注入使用 |
| D261 切换置位下落标记 | `flow::switch_character` 返回 `plunging` |
| D262 结束阶段先效果再抓牌 | `flow::turn::turn_end` |

## 6. 常见误用

> [!WARNING]
> 在 `switch_me` 里顺便扣 1 个骰；骰子支付在 `flow::switch_character`。
> 击倒后忘记补位：`defeat_*` 只把角色移走并置空出战指针，补位要调 `choose_active_after_defeat_*`。
> 在 `end_phase.rs` 里找支援牌持续回合递减；它在 flow::turn 的 support tick 里（Z6）。

- 用 `revive_*` 前自己判「角色区是否满」还复用结果：区层已返回 `None`；次数判定用 `rules::ops::food::can_revive`。
- 期望复苏恢复装备 / 状态 / 充能 / 生命上限成长：现不恢复（留空 #73/#74）。
- 在 `opening` 里写 `first_player`：第一回合先手必须由外部裁定（留空 #33/#59）。

## 7. 测试

- `state/flows/opening.rs`：`pregame_draws_five_and_chooses_first_character`、`opening_hand_prefers_arcane_card_on_top`、`mulligan_swaps_cards_and_returns_them_to_the_pile`、`mulligan_with_nothing_to_swap_changes_nothing`、`choose_first_accepts_current_active_but_rejects_unknown_character`、`pregame_fails_as_a_whole_when_first_character_is_illegal`、`opening_keeps_both_sides_independent`。
- `state/flows/switch.rs`：`switch_changes_active_transfers_status_and_keeps_slot_order`、`switch_without_combat_status_dispatches_nothing`、`switch_rejects_unknown_or_same_or_no_active`、`opp_switch_does_not_touch_me`、`choose_active_after_defeat_dispatches_in_and_changed_only`。
- `state/flows/defeat.rs`：`defeat_removes_character_discards_equipment_and_clears_energy`、`defeat_rejects_character_not_in_zone`、`defeat_opp_does_not_touch_me`、`defeat_resets_actual_max_hp_to_definition_and_keeps_other_growth`、`defeat_clamps_current_hp_to_the_reset_max_hp`、`defeat_clears_satiated_of_the_defeated_character_and_keeps_others`。
- `state/flows/revive.rs`：`revive_returns_the_character_and_terminal_stops_judging_loss`、`revive_rejects_a_character_that_is_not_in_the_defeat_zone`、`revive_does_not_restore_discarded_equipment_or_cleared_state`、`revive_opp_does_not_touch_me`。
- `state/flows/end_phase.rs`：`end_phase_ticks_durations_and_usages_and_discards_when_depleted`、`end_phase_without_statuses_or_summons_dispatches_nothing`、`first_player_order_changes_only_the_dispatch_order_not_the_state`、`end_phase_clears_satiated_on_both_sides_and_keeps_other_character_states`。
- `state/flows/round_begin.rs`：`begin_round_clears_usage_and_keeps_limits_and_other_zones`、`begin_round_advances_the_round_counter`、`begin_round_stops_at_the_round_limit_and_terminal_judges_it`、`begin_round_clears_the_plunging_marks_on_both_sides`、`begin_round_resets_both_sides_independently`。
- `state/flows/plunging.rs`：`battle_action_end_clears_only_the_side_that_acted`、`battle_action_end_is_a_noop_without_a_mark`。

## 8. 待接入与待实测

> [!NOTE]
> 旧条目 留空 #76（复苏接线未做）与 #77（下落标记 flow 端到端未做）已完成，口径见 [[定义层-Flow]]。

- 第一回合先手裁定：留空 #33 / #59；`opening.rs` 不写 `first_player`。
- 结束阶段「先手」是本回合先手还是刚宣布先手：留空 #34（现分开存）。
- 支援牌持续回合的递减时机：留空 #67 / #93（现按结束阶段；已接线）。
- 击倒补位算不算一次「切换角色」行动：`switch.rs` 待复核。
- 出战状态在角色被击倒时是否弃置：`defeat.rs` 按「不弃置、补位时转移」实现，待实测。
- 复苏后是否成为出战 / 是否派发 Entered / 是否恢复生命上限成长：留空 #73 / #74。
- 击倒区不是规则书可见区域：留空 #75。
- 料理饱腹的正式 `StatusDef`、石化 / 眩晕去重：留空 #79。

---

最后核对：2026-10-19（代码：`crates/definitions/src/state/flows/` 各文件；`crates/definitions/src/state/player.rs`:PlayerDefs）
