# 定义层-State-Flows

## ① 一句话职责

`state/flows/*` 是**区流程纯函数层**：把「开局 / 切换 / 击倒 / 复苏 / 结束阶段 / 回合开始 / 下落标记清除」这些**区域级操作**写成「`&DefState` -> 新 `DefState` + 派发出来的待执行」；本层只改区、只派发（D186），**不执行**触发效果、不判终局。

## ② 关键概念与类型

| 文件 | 职责 | 关键类型 |
|---|---|---|
| `crates/definitions/src/state/flows/opening.rs` | 游戏准备：起手抓 5、换牌、选首发 | `PregameHooks{arcane, base_cost}`、`PregameChoices` |
| `state/flows/switch.rs` | 切换角色 / 击倒后补位 + 出战状态转移 | `SwitchOutcome` |
| `state/flows/defeat.rs` | 击倒清理（移出角色区、弃装备、清状态 / 充能、重置生命上限、记入击倒区） | `DefeatHpReset`、`DefeatOutcome` |
| `state/flows/revive.rs` | 复苏：击倒区 -> 角色区、生命复位 | `ReviveOutcome` |
| `state/flows/end_phase.rs` | 结束阶段 tick：出战状态 / 召唤物持续回合与可用次数、解除饱腹 | `EndPhasePending`、`EndPhaseOutcome` |
| `state/flows/round_begin.rs` | 回合开始：回合 +1、每回合计数清零、下落标记清除 | — |
| `state/flows/plunging.rs` | 战斗行动结束：清除该方下落攻击标记 | — |

共同口径：
- **纯函数**：入参 `&DefState` 不变；内部克隆后改私有区（`parts_mut` 仅 `state::flows` 可用）。
- **只派发不执行**（D186）：区层触发被装进各区的 `*Pending` 列表返回，由调用方（`flow/*` 或上层）在**步边界**执行。
- **成对入口**（D34）：`*_me` / `*_opp`，不传 Side 参数。

## ③ 公开入口（签名）

### 游戏准备 `state/flows/opening.rs`

```rust
pub struct PregameHooks<'a> {
    pub arcane: &'a dyn Fn(CardId) -> bool,                      // 这张牌是不是「秘传」（起手第 1 步优先抓）
    pub base_cost: &'a dyn Fn(CardId) -> Vec<CostComponent>,     // 基础费用（新进手牌建 CurrentCost）
}
pub struct PregameChoices { pub me_mulligan: Vec<EntityId>, pub opp_mulligan: Vec<EntityId>,
                            pub me_first: EntityId, pub opp_first: EntityId }
impl PregameChoices { pub fn new(me_first, opp_first) -> Self;
                      pub fn with_me_mulligan(self, v) -> Self; pub fn with_opp_mulligan(self, v) -> Self; }

pub fn draw_opening_hands(state: &DefState, hooks: &PregameHooks) -> Vec<(DefState, Fraction)>
pub fn mulligan(state: &DefState, me: &[EntityId], opp: &[EntityId], hooks: &PregameHooks) -> Vec<(DefState, Fraction)>
pub fn choose_first_characters(state: &DefState, me: EntityId, opp: EntityId) -> Option<DefState>
pub fn pregame(state: &DefState, choices: &PregameChoices, hooks: &PregameHooks) -> Vec<(DefState, Fraction)>
```

顺序固定为 `pregame_steps()`：**起手抓 5（秘传优先）-> 换牌 -> 选首发**。每一步展开成「分支 + 精确概率」（D190），中途任一步无分支 -> 整体空 `Vec` 且入参不变。抓牌 / 换牌后都调 `with_synced_hand_costs(hooks.base_cost)`。**本层不写 `first_player`**（第一回合先手规则书未写，由开局 / 加载流程外部裁定，留空 #33/#59）。

### 切换角色 `state/flows/switch.rs`

```rust
pub struct SwitchOutcome { pub state: DefState,
                           pub characters: Vec<CharacterZonePending>,
                           pub combat_status: Vec<CombatStatusPending> }

pub fn switch_me(state: &DefState, to: EntityId,
                 characters: &CharacterZoneTriggers, combat_status: &CombatStatusTriggers) -> Option<SwitchOutcome>
pub fn switch_opp(...) -> Option<SwitchOutcome>
pub fn choose_active_after_defeat_me(state: &DefState, to: EntityId,
                 characters: &CharacterZoneTriggers, combat_status: &CombatStatusTriggers) -> Option<SwitchOutcome>
pub fn choose_active_after_defeat_opp(...) -> Option<SwitchOutcome>
```

顺序：**先角色区切换**（派发 `SwitchOut -> SwitchIn -> ActiveChanged`）-> **再出战状态转移**（`CombatStatusZone::transfer_with_triggers`，派发 `Transferred`；待派出战状态为空时不派发）。**不付骰子**（1 个任意骰由调用方在调本流程前扣，D121/D133）。失败（`None`、状态不变）：无出战角色 / `to` 不在角色区 / `to` 已是出战。补位入口没有「切出」：只派发 `SwitchIn + ActiveChanged`。

### 击倒清理 `state/flows/defeat.rs`

```rust
pub struct DefeatHpReset<'a> { pub definition: Nat, pub growth: &'a GrowthList }   // D238
impl<'a> DefeatHpReset<'a> { pub const fn new(definition: Nat, growth: &'a GrowthList) -> Self }

pub struct DefeatOutcome {
    pub state: DefState,
    pub characters: Vec<CharacterZonePending>,   // 角色区派发（Left）
    pub equipment: Vec<EquipmentPending>,        // 装备区派发（Discarded）
    pub cleared_energy: Nat,                     // 清掉的充能
    pub cleared: CharacterState,                 // 清理后的运行期状态（状态清空 / 附着清空 / 充能 0 / 实际上限回定义值）
    pub reset_growth: GrowthList,                // 生命上限成长已清、其余成长保留
}

pub fn defeat_me(state: &DefState, character: EntityId, hp: &DefeatHpReset,
                 characters: &CharacterZoneTriggers, equipment: &EquipmentTriggers) -> Option<DefeatOutcome>
pub fn defeat_opp(...) -> Option<DefeatOutcome>
```

步骤（顺序即语义）：① 移出角色区（`Left`；出战指针置空等补位）-> ② 装备逐个 `detach_with_triggers`（`Discarded`）并移除装备栏 -> ③ 清状态 / 元素附着 / 充能（饱腹显式 `clear_on_defeat`）-> ④ 生命上限成长清空并重算实际值（D238；只清 `MaxHp`，充能上限成长不清）-> ⑤ 追加到 `PlayerDefs::defeated`（内部记录，不派发时机，留空 #75）。失败：角色不在角色区。**不判全灭**（归 `state::terminal`）。

### 复苏 `state/flows/revive.rs`

```rust
pub struct ReviveOutcome { pub state: DefState, pub characters: Vec<CharacterZonePending> }

pub fn revive_me(state: &DefState, character: EntityId, hp: Nat,
                 characters: &CharacterZoneTriggers) -> Option<ReviveOutcome>
pub fn revive_opp(...) -> Option<ReviveOutcome>
```

前提：角色在**击倒区**（`PlayerDefs::defeated`），否则 `None`。步骤：生命复位为 `hp`（钳到上限）-> `CharacterZone::add_with_triggers` 放回角色区（派发 `Entered`；无出战角色时按区语义自动成为出战）-> 从击倒区移除。**装备 / 状态 / 充能 / 生命上限成长不恢复**（击倒时已弃置 / 清空，D238）；**每回合次数不在这里**（调用方先用 `rules::ops::food::can_revive` 判，见 `flow::revive`，L2）。

### 结束阶段 `state/flows/end_phase.rs`

```rust
pub struct EndPhasePending { pub me_combat_status: Vec<CombatStatusPending>,
                             pub me_summons: Vec<SummonPending>,
                             pub opp_combat_status: Vec<CombatStatusPending>,
                             pub opp_summons: Vec<SummonPending> }
pub struct EndPhaseOutcome { pub state: DefState, pub pending: EndPhasePending }

pub fn end_phase_me_first(state: &DefState, combat_status: &CombatStatusTriggers,
                          summons: &SummonTriggers) -> EndPhaseOutcome
pub fn end_phase_opp_first(...) -> EndPhaseOutcome
```

只做「tick」：出战状态 / 召唤物持续回合 -1、可用次数 -1，耗尽立刻弃置；同时解除双方角色的「饱腹」（规则书·特殊词条 料理：回合结束解除）。`me_first` 与 `opp_first` 的**区别只在派发顺序**（先手方先），局面相同。**支援牌持续回合 tick 不在本文件**（在 `flow::turn::tick_support_side`，Z6）。

### 回合开始 / 下落标记 `state/flows/round_begin.rs`、`plunging.rs`

```rust
pub fn begin_round(state: &DefState) -> DefState;        // round=next_round(round)、双方 with_skill_uses_reset()、with_plunging_cleared_round()
pub fn battle_action_end_me(state: &DefState) -> DefState;  // 清除我方下落标记
pub fn battle_action_end_opp(state: &DefState) -> DefState;
```

`begin_round` 是**回合数唯一推进点**（`state::terminal::next_round`，15 封顶）。`battle_action_end_*` 只清该方标记（S8.10：一次战斗行动结束即清除），另一侧不动。

## ④ 不变量与禁止事项

1. 入参 `&DefState` 一个字节不改；所有失败都是 `None`/`Err` 且状态不变。
2. 区流程**不执行** `*Pending`（D186）；调用方必须在步边界执行 / 插入，顺序见 `flow::pending`。
3. 切换流程**不付骰子**、击倒流程**不选补位**、复苏流程**不判次数 / 不加饱腹** —— 各自由对应上层负责（`flow::switch_character` / `flow::turn` / `flow::revive` / `flow::play_card_*_food`）。
4. 击倒清理必须发生在**结算完成之后**（S7.3）；HP 归 0 未清理时 `terminal` 仍判 `Ongoing`。
5. 击倒 / 复苏**不改击倒区的规则语义**：`defeated` 是内部记录、不派发时机（留空 #75）。
6. `opening` 的 `base_cost` / `arcane` 回调由上层（cards）给；不要本层猜标签 / 费用。

## ⑤ 与规则书 / D 编号的对应

| 规则 / 决策 | 落点 |
|---|---|
| 规则书·游戏准备（起手 5、换牌、选首发） | `opening.rs` |
| S8.1 / S2.4 结束阶段（持续回合 -1、耗尽弃置） | `end_phase.rs` + `flow::turn` |
| S7.3 击倒（装备 / 状态弃置、充能清空） | `defeat.rs` |
| 游戏区域 I(5) 出战角色被击倒后补位 | `switch::choose_active_after_defeat_*` |
| 特殊词条「料理」饱腹：回合结束或击倒解除 | `end_phase.rs` + `defeat.rs` |
| S8.10 切换后下落攻击标记 | `switch.rs`（切换后由 flow 写回 `plunging`）+`plunging.rs`（战斗行动结束清除） |
| D34/D35 成对入口 | 全部 `*_me/*_opp` |
| D121/D133 支付归被花的东西 | 切换不付骰 |
| D186 派发只排序 / 不执行 | 全部 `*Pending` |
| D190 分支 + 精确概率 | `opening` 的抓牌 / 换牌 |
| D193 击倒清理归角色块 | `defeat.rs` |
| D238 生命上限定义值 / 实际值 | `DefeatHpReset` / `DefeatOutcome::reset_growth` |
| D255 清理顺序（结算 -> 清理 -> 判终局） | `revive/defeat` 供 flow 注入使用 |
| D261 切换置位下落标记 | `flow::switch_character` 返回 `plunging` |
| D262 结束阶段先效果再抓牌 | `flow::turn::turn_end` |
| D267 双负 | `state::terminal`（本层不判） |

## ⑥ 常见误用

- ❌ 在 `switch_me` 里顺便扣 1 个骰 —— 骰子支付在 `flow::switch_character`。
- ❌ 击倒后忘了补位：`defeat_*` 只把角色移走并置空出战指针；补位要调 `choose_active_after_defeat_*`。
- ❌ 用 `revive_*` 前自己判「角色区是否满」还复用结果 —— 区层已返回 `None`；次数判定用 `rules::ops::food::can_revive`。
- ❌ 期望复苏恢复装备 / 状态 / 充能 / 生命上限成长 —— 规则书没写，现不恢复（留空 #73/#74）。
- ❌ 在 `end_phase.rs` 里找支援牌持续回合递减 —— 它在 `flow::turn::end_phase` 的 support tick 里（Z6）。
- ❌ 在 `opening` 里写 `first_player` —— 第一回合先手必须由外部裁定。
- ❌ 直接改 `PlayerDefs::defeated` 判胜负 / 当可见区域 —— 见留空 #75。

## ⑦ 测试在哪

- `state/flows/opening.rs`：`pregame_draws_five_and_chooses_first_character`、`opening_hand_prefers_arcane_card_on_top`、`mulligan_swaps_cards_and_returns_them_to_the_pile`、`mulligan_with_nothing_to_swap_changes_nothing`、`choose_first_accepts_current_active_but_rejects_unknown_character`、`pregame_fails_as_a_whole_when_first_character_is_illegal`、`opening_keeps_both_sides_independent`。
- `state/flows/switch.rs`：`switch_changes_active_transfers_status_and_keeps_slot_order`、`switch_without_combat_status_dispatches_nothing`、`switch_rejects_unknown_or_same_or_no_active`、`opp_switch_does_not_touch_me`、`choose_active_after_defeat_dispatches_in_and_changed_only`。
- `state/flows/defeat.rs`：`defeat_removes_character_discards_equipment_and_clears_energy`、`defeat_rejects_character_not_in_zone`、`defeat_opp_does_not_touch_me`、`defeat_resets_actual_max_hp_to_definition_and_keeps_other_growth`、`defeat_clamps_current_hp_to_the_reset_max_hp`、`defeat_clears_satiated_of_the_defeated_character_and_keeps_others`。
- `state/flows/revive.rs`：`revive_returns_the_character_and_terminal_stops_judging_loss`、`revive_rejects_a_character_that_is_not_in_the_defeat_zone`、`revive_does_not_restore_discarded_equipment_or_cleared_state`、`revive_opp_does_not_touch_me`。
- `state/flows/end_phase.rs`：`end_phase_ticks_durations_and_usages_and_discards_when_depleted`、`end_phase_without_statuses_or_summons_dispatches_nothing`、`first_player_order_changes_only_the_dispatch_order_not_the_state`、`end_phase_clears_satiated_on_both_sides_and_keeps_other_character_states`。
- `state/flows/round_begin.rs`：`begin_round_clears_usage_and_keeps_limits_and_other_zones`、`begin_round_advances_the_round_counter`、`begin_round_stops_at_the_round_limit_and_terminal_judges_it`、`begin_round_clears_the_plunging_marks_on_both_sides`、`begin_round_resets_both_sides_independently`。
- `state/flows/plunging.rs`：`battle_action_end_clears_only_the_side_that_acted`、`battle_action_end_is_a_noop_without_a_mark`。

## ⑧ 待接入 / 待实测

- 第一回合先手裁定：留空 #33 / #59；`opening.rs` 不写 `first_player`。
- 结束阶段「先手」是「本回合先手」还是「刚宣布先手」：留空 #34（现分开存）。
- 支援牌持续回合的递减时机：留空 #67 / #93（现按结束阶段；已接线）。
- 击倒补位算不算一次「切换角色」行动（是否触发「切换时」效果）：`switch.rs` 待复核。
- 出战状态在角色被击倒时是否弃置：`defeat.rs` 按「不弃置、补位时转移」实现，待实测。
- 复苏后是否成为出战 / 是否派发 Entered / 是否恢复生命上限成长：留空 #73 / #74。
- 击倒区不是规则书可见区域：留空 #75。
- 复苏的流程接线（次数 / 饱腹 / 终局复判）已由 `flow::revive` / `play_card_*_food` 完成，口径见 [[定义层-Flow]]（旧条目 留空 #76 已过时）。
- 下落标记的 flow 端到端接线已完成（见 [[定义层-Flow]]），旧条目 留空 #77 已过时。
- 料理饱腹的正式 `StatusDef`、石化 / 眩晕去重：留空 #79（归状态块）。
