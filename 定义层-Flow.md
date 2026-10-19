# 定义层-Flow

## ① 一句话职责

`flow/*` 是**端到端流程层**：把入口请求（用技能 / 打牌 / 回合阶段 / 复苏 / 特技…）在一个 `&DefState` 上跑完「校验 -> 支付 -> 派发 / 执行 -> 一步效果 -> 步末 flush -> 步边界插入 -> 击倒清理 -> 终局判定」，返回**分支 + 精确概率 + 待执行 + 终局结果**；本层不拥有持久记录器，也不替调用方推进行动权。

## ② 关键概念与类型

| 文件 | 职责 |
|---|---|
| `crates/definitions/src/flow/skill_use.rs` | 使用技能（`use_skill_me/opp`，旧 `SkillEffectPlan` / 新 `Step` 两条效果体路径） |
| `flow/play_card.rs` | 打出行事牌（普通 / 带时机 / 料理 / 秘传） |
| `flow/turn.rs` | 回合流程：回合开始、投掷 / 重投、阶段广播、宣布结束、结束阶段、下一回合 |
| `flow/game_end.rs` | 终局判定薄入口（`settlement_outcome` / `is_terminal`） |
| `flow/hooks.rs` | **注入点**：`DefeatCleanup`（D255）与 `DrawHooks`（F10 / D188） |
| `flow/revive.rs` | L2 复苏端到端（次数判定 + 复苏 + 计数更新） |
| `flow/technique.rs` | L4 特技端到端（判定 / 支付卡面费用 / 战斗行动 / 恒空 SkillUsed） |
| `flow/elemental_transmutation.rs` | L9 元素幻变：投掷阶段 2+2 转换、首次生成转换 |
| `flow/pending.rs` | 统一待执行 `FlowPending` / `PendingSet` + 分派执行器 |
| `flow/recorded.rs` / `record.rs` | 记录器路径（`use_skill_*_recorded`、`play_card_*_recorded`；`FlowRecord`） |
| `flow/switch_character.rs` / `tuning.rs` | 切换角色 / 元素调和（支付在 flow；区操作在 state/flows） |

### 分支与待执行

- **分支**（D190）：每个入口返回 `Vec<Branch>`，每支带 `state` + `probability: Fraction`（精确分数，不采样）。确定性入口 `single()` 取唯一一支。
- **待执行**（D186）：派发只排序、不执行。各区 `*Pending` 被 flow 归一成 `FlowPending` / `PendingSet`（`me` / `opp` 两个具名字段）；`execute_pending(&DefState, &PendingSet) -> DefState` 与 `execute_pending_mut` 只做「按类型送到对应 `execute_*`」。
- **谁执行**：每个入口的文档字段明确标注。一般规律：入口内部已执行的在结果里标「已执行，保留供观测」；返回给调用方的 `pending` 才需要调用方在**步边界**执行 / 插入（D196 / D204）。

### 注入点 `flow/hooks.rs`

```rust
pub type DefeatCleanup = fn(&DefState, Perspective) -> (DefState, PendingSet);
pub fn no_defeat_cleanup(state: &DefState, _side: Perspective) -> (DefState, PendingSet);
pub const NO_DEFEAT_CLEANUP: DefeatCleanup;

pub struct DrawHooks<'a> { pub base_cost: Option<&'a dyn Fn(CardId) -> Vec<CostComponent>> }
impl<'a> DrawHooks<'a> { pub const fn none() -> Self; pub const fn with_base_cost(&'a dyn Fn(CardId)->Vec<CostComponent>) -> Self; }

pub fn apply_draw_branch(player: &PlayerDefs, branch: &DrawBranch, hooks: DrawHooks<'_>) -> PlayerDefs;
pub fn apply_defeat_cleanup(state: &DefState, cleanup: DefeatCleanup, pending: &mut PendingSet) -> DefState;
```

- `DefeatCleanup`：D255 顺序「结算 -> 清理 -> 判终局」的**清理回调**。上层（cards）注入真实实现（`state::flows::defeat` 需要按角色给 `DefeatHpReset`）；不注入 = `NO_DEFEAT_CLEANUP`（不改任何东西、行为与旧版一致）。`apply_defeat_cleanup` **先 me 后 opp**，清理派发的待执行并进 `pending`。
- `DrawHooks`：F10 手牌费用表 + D188 `drawn_marks` 物化。`apply_draw_branch` = 手牌 / 牌库落地 -> 有 `base_cost` 时 `with_synced_hand_costs` -> `DrawBranch::drawn_marks` 逐个 `add_state_with_triggers` 进**手牌卡状态表**（空注册表；不派发状态触发）。

### 主要 Env（只借不拥有）

```rust
pub struct SkillFlowEnv<'a> {
    pub triggers: SkillTriggerBook<'a>,        // 两侧 SkillTriggers（S7.5）
    pub keyword_triggers: TriggerBook<'a>,     // 一步路径的区 / 角色族 / 支援 / 装备触发
    pub defeat_cleanup: DefeatCleanup,         // D255 注入点
    pub allow: AttachmentAllowSet,
    pub rules: &'a [ReactionRule],
    pub reaction_registry: &'a ReactionRegistry,
    pub reaction_triggers: &'a ReactionTriggers,
    pub mastery: Nat,
    pub increases: &'a [Nat],
    pub effect_context: &'a EffectContext,
    pub alloc: EntityAlloc,
    pub policy: SkillUsePolicy,
    pub energy_gain_bonus: &'a [Nat],
    pub same_color: Option<Element>,
}

pub struct PlayCardEnv<'a> {
    pub triggers: PlayTriggerBook<'a>,         // 两侧 PlayTriggers（Before / After）
    pub support_triggers: &'a SupportTriggers,
    pub equipment_triggers: &'a EquipmentTriggers,
    pub keywords: Option<KeywordEnv<'a>>,      // 事件牌一步效果体必需
    pub defeat_cleanup: DefeatCleanup,
}

pub struct TurnEnv<'a> {
    pub triggers: &'a TurnTriggers,            // 阶段广播（单表；见待接入）
    pub combat_status: &'a CombatStatusTriggers,
    pub summons: &'a SummonTriggers,
    pub supports: &'a SupportTriggers,
    pub draw: DrawHooks<'a>,                   // F10 / D188 注入点
}
```

## ③ 公开入口（签名）

### 使用技能 `flow/skill_use.rs`

```rust
// settlement: &mut SkillFrames = families::character::skill_flow::timing::CharacterFrames 的别名（插入式结算帧）
pub fn use_skill_me(state: &DefState, env: &SkillFlowEnv<'_>, request: &SkillUseRequest<'_>,
                   settlement: &mut SkillFrames) -> Result<SkillOutcome, SkillUseError>
pub fn use_skill_opp(...) -> Result<SkillOutcome, SkillUseError>
pub fn use_skill_me_with_plunging(..., plunging: PlungingMark) -> Result<SkillOutcome, SkillUseError>
pub fn use_skill_opp_with_plunging(...) -> Result<SkillOutcome, SkillUseError>

pub struct SkillUseRequest<'a> { pub skill: &'a SkillDef, pub prepared: &'a PreparedSkills, pub effect: SkillEffectBody<'a> }
pub enum SkillEffectBody<'a> { Plan(SkillEffectPlan), Step(&'a Step) }   // 旧路径 / 关键字一步
pub enum SkillEffectPlan { None, Damage { amount: Nat, ty: DamageType } }
```

返回 `SkillOutcome { branches, damage, reaction, before, alloc, effective_kind, plunging, events }`；每支 `SkillBranch { state, probability, pending, outcome }`。``use_skill_me/opp`` 读使用方根状态 `PlayerDefs::plunging`；`_with_plunging` 显式传标记（D256）。

**内部顺序**：① 取双方出战角色（旧路径伤害计划要求对方有出战，否则 `NoTargetCharacter`）-> ② `skill_flow::use_skill_with_plunging` 内做 `can_use` -> 派发 before -> 支付（骰 / 能量）-> 充能 -> 派发 after -> 记使用次数 -> ③ 效果体：旧 `Plan` 走 damage_chain（伤害 + 反应执行在同一旧路径内），新 `Step` 走 `execute_step_*`（一步原子）-> ④ 新路径步末 flush（`execute_pending`）-> ⑤ 每支：`battle_action_end_*` 清除使用方下落标记 -> **`apply_defeat_cleanup`** -> `settlement_outcome` -> ⑥ 「使用后」触发只派发、不执行：旧路径反应派发进分支 `pending`（`SkillBranch.pending`，新路径步末已 flush、恒空）；`before` 已执行。

### 打牌 `flow/play_card.rs`

```rust
pub fn play_card_me(state, env: &PlayCardEnv, request: &PlayCardRequest) -> Result<PlayCardOutcome, PlayCardError>
pub fn play_card_me_with_timing(..., has_combat_action_tag: bool) -> Result<...>
pub fn play_card_opp(...) / play_card_opp_with_timing(...)
pub fn play_card_me_food(state, env, request, target: EntityId, revive: Option<FoodReviveEnv<'_>>) -> Result<FoodPlayOutcome, PlayCardError>
pub fn play_card_me_food_with_timing(...) / play_card_opp_food(...)
pub fn play_card_me_arcane(state, env, request, edict: ArcaneEdict) -> Result<ArcanePlayOutcome, PlayCardError>
pub fn play_card_me_arcane_with_timing(...) / play_card_opp_arcane(...)

pub struct PlayCardRequest<'a> {
    pub entity: EntityId, pub cost: Vec<CostComponent>, pub same_color: Option<Element>,
    pub placement: CardPlacement<'a>, pub play_condition: Option<PlayConditionFn>,
}
pub enum CardPlacement<'a> {
    Support { pub value: SupportValue, pub duration: SupportDuration },   // Z6
    Equipment { character: EntityId, slot: SlotKind, required_weapon: Option<WeaponType>, character_equip: CharacterEquip },
    Event { effect: Option<&'a Step> },
}
pub struct FoodReviveEnv<'a> { pub characters: &'a CharacterZoneTriggers, pub revived_this_round: Nat,
                               pub hp: Nat, pub card: CardId }
```

**普通打牌顺序**：0) 行动时机（`timing_of_card_play(has_combat_action_tag)`，默认快速行动 / 带规则战斗行动，D263）-> 1) 手牌检查 -> 2) 打出条件 `play_condition`（D217，在付费与「打出前」之前）-> 3) 「打出前」派发**并执行** -> 4) 支付 + 离开手牌 + 落位（支援 / 装备 / 事件）-> 5) 事件牌一步效果体（新路径）-> 步末 flush -> 饱腹（料理）-> **`apply_defeat_cleanup`** -> `settlement_outcome` -> 6) 「打出后」只派发（`PlayCardOutcome::after`，调用方执行）。

**料理入口**：先手牌检查 -> 目标落区（角色区 = 普通料理，击破区 = 复苏料理）-> 普通料理校验目标（在场 + 未饱腹，S8.1 第 2 条）或复苏前置（`can_revive` 次数 -> 在击破区 -> 角色区未满，S8.1 第 4 条）-> 普通打牌流程 -> 每支：普通料理加饱腹 / 复苏料理「`flow::revive::revive_*` -> 加饱腹 -> 重算终局」，复苏待执行并入分支 `pending`。返回 `FoodPlayOutcome { play, revived_this_round: Option<Nat> }`。

**秘传入口**：手牌检查 -> `ArcaneEdict::can_play()`（揭令存在 + 本局未打出，Z12/K311）-> 普通打牌流程 -> 成功后 `record_play()`（张数 +1、消耗揭令），返回 `ArcanePlayOutcome { play, edict }`；失败不消耗揭令。

**错误**：`PlayCardError` = `NotInHand` / `NotEnoughDice` / `CannotEquip(EquipReject)` / `PlacementMismatch` / `MissingKeywordEnv` / `ConditionNotMet(&'static str)` / `ArcaneNotPlayable(ArcanePlay)` / `FoodTargetNotAllowed` / `FoodReviveNotAllowed(ReviveError)`。所有失败保证入参不变。

### 回合流程 `flow/turn.rs`

```rust
// 回合开始
pub fn round_begin(state, env: &TurnEnv) -> RoundBeginOutcome { state, pending, outcome }
pub fn begin_next_round(state, round: &RoundEndState, env) -> (RoundBeginOutcome, RoundEndState)

// 投掷 / 重投（观测展开，D190）
pub fn roll_phase(state, env) -> (DefState, Vec<TurnPending>)          // 只广播
pub fn roll_me(state) -> Vec<(DefState, Fraction)>; pub fn roll_opp(...)
pub fn roll_me_with_transmutation(state, Option<RollTransmutation>) -> Vec<(DefState, Fraction)>
pub fn roll_opp_with_transmutation(...)
pub fn reroll_me(state, rerolled: &[(DieFace, Nat)]) -> Vec<(DefState, Fraction)>; reroll_opp(...)

// 阶段广播
pub fn action_phase_start(state, env) -> (DefState, Vec<TurnPending>)
pub fn action_phase_end(state, env) -> (DefState, Vec<TurnPending>)

// 宣布回合结束 / 先手（S3.6）
pub fn declare_round_end_me(state, round: &RoundEndState, env) -> Result<DeclareRoundEndOutcome, DeclareRoundEndError>
pub fn declare_round_end_opp(...)
pub struct RoundEndState;  // first_player / first_declarer / me_ended / opp_ended
impl RoundEndState { new(); with_first_player(first); first_player(); first_declarer(); next_first_player();
                     me_ended(); opp_ended(); both_ended(); has_ended(side); start_next_round() }

// 结束阶段（S2.4）
pub fn end_phase_me_first(state, env) -> TurnEndOutcome
pub fn end_phase_opp_first(state, env) -> TurnEndOutcome
pub fn end_phase_by_first_player(state, round: &RoundEndState, env) -> Result<TurnEndOutcome, EndPhaseError>
pub fn round_end(state, env) -> (DefState, Vec<TurnPending>)
```

`TurnEndOutcome { branches: Vec<TurnEndBranch>, end_phase: EndPhasePending, pending: Vec<TurnPending>, support_me, support_opp }`；每支 `TurnEndBranch { state, probability, outcome }`。

**`end_phase_*` 内部顺序（D262）**：① 出战状态 / 召唤物 tick（state/flows/end_phase）-> ② 执行结束阶段触发的效果（先手方全部 -> 另一方；同侧按 S7.5 来源类别 -> 进场先后；`end_phase` / `pending` 保留供观测，**已执行**）-> ③ 支援区持续回合 tick（Z6；`support_me/opp` 返回**未执行**的 SupportPending）-> ④ 双方各抓 2 张（`PileState::draw_many` 展开成分支，两侧交叉相乘、`fold_states` 折叠）-> ⑤ 每支带终局判定。抓牌走 `apply_draw_branch`（F10 费用表 + D188 drawn_marks）。支援 pending 的执行先后由调用方按先手方决定。

### 终局 / 注入 / 复苏 / 特技 / 幻变

```rust
// flow/game_end.rs
pub fn settlement_outcome(state: &DefState) -> Outcome;   // = state::terminal::terminal
pub fn is_terminal(state: &DefState) -> bool;

// flow/hooks.rs（见上）
apply_draw_branch / apply_defeat_cleanup / DefeatCleanup / NO_DEFEAT_CLEANUP / DrawHooks

// flow/revive.rs
pub struct ReviveEnv<'a> { pub characters: &'a CharacterZoneTriggers, pub revived_this_round: Nat }
pub fn revive_me(state, env: &ReviveEnv, card: CardId, character: EntityId, hp: Nat) -> Result<ReviveOutcome, ReviveError>
pub fn revive_opp(...)
pub enum ReviveError { NoReviveLeft, NotRevivable, CharacterZoneFull }
pub struct ReviveOutcome { state, characters, card, revived_this_round }

// flow/technique.rs
pub struct TechniqueEnv<'a> { pub skill_triggers: &'a SkillTriggers }
pub struct TechniqueRequest<'a> { pub who: EntityId, pub cost: Option<&'a [CostComponent]>,
                                 pub same_color: Option<Element>, pub target: Option<EntityId> }
pub fn use_technique_me(state, env: &TechniqueEnv, request: TechniqueRequest) -> Result<TechniqueOutcome, TechniqueError>
pub fn use_technique_opp(...)
pub enum TechniqueError { CannotUse(CannotUseTechnique), NoSuchCharacter, NotEnoughDice }
pub struct TechniqueOutcome { state, used: TechniqueUse, timing: Timing, skill_used: Vec<SkillPending>, paid_cost: bool }

// flow/elemental_transmutation.rs
pub fn transmute_roll_phase_me(state, rule: ElementalTransmutation) -> Option<DefState>   // 投掷阶段 2+2
pub fn transmute_roll_phase_opp(...)
pub fn transmute_opening_me(state, rule) -> Option<DefState>                              // 第 1 轮首次生成
pub fn transmute_opening_opp(...)

// flow/mod.rs
pub fn fold_states(branches: Vec<(DefState, Fraction)>) -> Vec<(DefState, Fraction)>
```

## ④ 不变量与禁止事项

1. **纯函数**：入参 `&DefState` 不变；失败 `Err` / 无分支时状态不变。
2. **分支概率精确**：所有随机点展开为分支 + `Fraction`，不采样；求和应 = 1（`probability_total` 可断言）。
3. **步是原子单位**（D204）：步内不插入；关键字函数只把待执行 / 反应请求装进结果；flow 只在**步末 / 步边界** flush / 插入。
4. **待执行归属**：`before`（技能 / 打出前）已由 flow 执行；`PlayCardOutcome::after` 未执行；`TurnEndOutcome::end_phase/pending` 已执行、`support_me/opp` 未执行；分支里的 `pending` 未执行。
5. **顺序**：同一时机多触发按 S7.5（当前牌手先 -> 来源类别 -> 进场先后 -> 登记顺序）；flow 用 `rules::ops::order` 的唯一顺序表。
6. **D255 顺序**：结算 -> `apply_defeat_cleanup`（me、opp）-> `settlement_outcome`；注入默认 `NO_DEFEAT_CLEANUP` 时等价旧行为。
7. **行动权推进不在 flow**：`PlayCardOutcome::timing` / `TechniqueOutcome::timing` 只报告时机，不切换行动方。
8. **记录器不持有**：`flow/recorded.rs` 的入口由调用方传 `Recorder`；普通入口只返回 `events: Vec<FlowRecord>`。

## ⑤ 与规则书 / D 编号的对应

| 规则 / 决策 | 落点 |
|---|---|
| S3.1 行动（快速 / 战斗）+ S8.8 战斗行动（行动牌） | `play_card_*_with_timing` / `rules::ops::stage::timing_of_card_play`（D263） |
| S2.4 结束阶段「1 效果 -> 2 抓牌」 | `turn::turn_end`（D262） |
| S7.5 结算顺序（当前牌手 -> 来源类别 -> 进场先后） | `skill_use` / `play_card` / `turn` 的派发排序 |
| S8.10 下落攻击（切换后下一次普攻、一次战斗行动结束清除） | `use_skill_*_with_plunging` + `battle_action_end_*`（D256 / D261） |
| S8.1 料理（饱腹 / 每回合复苏 1 次） | `play_card_*_food` + `flow::revive`（L1 / L2） |
| K58 特技（战斗行动、不派发 SkillUsed、伤害不算角色造成） | `flow::technique`（L4） |
| Z12 / K311 秘传（每位牌手 1 张 / 揭令消耗） | `play_card_*_arcane`（D264） |
| Z6 支援牌持续回合 | `CardPlacement::Support{duration}` + `turn` 的 support tick |
| L9 元素幻变（投掷 2+2 / 首次生成） | `roll_*_with_transmutation` + `flow::elemental_transmutation` |
| D186 派发只排序、不执行 | `pending.rs` + 各入口字段口径 |
| D190/D191 观测展开 + 折叠 | 各分支 + `fold_states` |
| D196 插入式结算（不是栈） | `timeline::Resolution` / `SkillFrames` / `ReactionFrames` |
| D204/D208 一步原子、Repeat 同属一步 | `execute_step_*` / `execute_steps_*` |
| D225/D227 流程记录 | `FlowRecord` + `flow/recorded.rs` |
| D255 结算 -> 清理 -> 终局 | `DefeatCleanup` 注入 |
| D267/D268 双负 | `settlement_outcome` -> `Outcome::BothLose` |
| D270 第七轮收口（常规 S1–S8 A/B/C = 61/0/0） | 本页对应 1130 tests 基线 |

## ⑥ 常见误用

- ❌ 把 `SkillOutcome::before` / `PlayCardOutcome::before` 再执行一次 —— 它们**已执行**，保留仅供观测 / 记录。
- ❌ 把 `TurnEndOutcome::end_phase` / `pending` 再执行 —— 本层已按序执行；只有 `support_me/opp` 需要调用方执行。
- ❌ 在一步执行器内手动 insert / execute_pending —— 破坏 D204；插入只能在步边界。
- ❌ 打秘传牌走普通 `play_card_me` —— 普通入口不做揭令判定 / 记账（Z12 专门入口）。
- ❌ 打料理牌不传 `FoodReviveEnv` 却期望目标在击破区 —— 会得到 `FoodTargetNotAllowed`。
- ❌ 期望 flow 帮你击倒清理 —— 必须通过 `SkillFlowEnv::defeat_cleanup` / `PlayCardEnv::defeat_cleanup` 注入真实实现（默认 no-op）。
- ❌ 期望抓牌后费用表自动正确 —— 结束阶段 `TurnEnv::draw` 默认 `DrawHooks::none()`，需注入 `base_cost`；开局抓牌在 `state/flows/opening`（那边自带 `base_cost`）。
- ❌ 把 `TechniqueOutcome::skill_used` 当成会派发 —— 它恒空（K58：特技不触发「使用技能时 / 后」）。
- ❌ 用 `transmute_roll_phase_*` 代替 `roll_*_with_transmutation` —— 直投钩子只做「把骰池里 4 颗转成 2+2」，不生成 8 颗骰分支。

## ⑦ 测试在哪

- `flow/skill_use.rs`：`skill_end_to_end_pays_damages_and_runs_reaction`、`skill_fails_without_enough_dice_and_changes_nothing`、`skill_pays_energy_for_burst_style_effects`、`skill_damage_goes_through_shield_and_reduction`、`after_skill_pending_is_inserted_at_the_current_settlement_position`、`before_skill_pending_is_dispatched_and_executed_before_the_effect_body`、`passive_skill_cannot_be_used_and_changes_nothing`、`damage_plan_without_enemy_active_character_is_rejected`、`opp_entry_uses_the_same_pipeline_and_binds_sides_correctly`、`step_effect_body_matches_the_plan_path_on_the_same_damage`、`step_pending_is_flushed_at_the_step_boundary_before_the_after_insertion`、`after_skill_triggers_follow_current_player_first_*`、`plunging_mark_turns_the_next_normal_attack_into_plunging_and_is_cleared`、`use_skill_reads_the_plunging_mark_from_state_and_clears_it_after_the_action`、`defeat_cleanup_runs_before_the_terminal_judgement`、`skill_branch_outcome_waits_for_defeat_cleanup`。
- `flow/play_card.rs`：`support_card_goes_to_the_support_zone_and_pays_dice`、`full_support_zone_returns_one_branch_per_discard_choice`、`equipment_card_goes_to_the_equipment_zone_of_the_target_character`、`event_card_step_effect_runs_at_the_step_boundary`、`before_play_pending_is_executed_and_after_pending_is_returned`、`condition_is_checked_before_the_cost_check`、`play_card_triggers_follow_current_player_first_with_two_registries`、`card_play_timing_is_fast_unless_the_card_has_the_combat_action_rule`、`arcane_play_consumes_the_edict_and_rejects_the_second_play`、`food_play_marks_the_target_satiated`、`revive_food_puts_the_target_back_and_marks_it_satiated`、`defeat_cleanup_runs_before_the_terminal_judgement`。
- `flow/turn.rs`：`round_begin_resets_skill_uses_and_dispatches_the_broadcast`、`roll_me_returns_eight_dice_branches_with_probability_one`、`reroll_keeps_dice_count_and_replaces_the_selected_ones`、`end_phase_ticks_combat_status_and_summons`、`end_phase_ticks_support_durations_and_returns_pending_to_callers`、`end_phase_draws_two_cards_for_each_side`、`end_phase_draw_branches_combine_with_exact_probabilities`、`end_phase_branch_carries_the_terminal_outcome`、`declare_round_end_records_first_declarer_and_opens_the_end_phase`、`first_declarer_becomes_the_next_round_first_player`、`ordered_end_phase_follows_the_first_player`、`end_phase_effects_execute_before_the_draw`、`roll_with_transmutation_guarantees_two_plus_two_among_eight_dice`、`opening_transmutation_applies_in_round_one`、`end_phase_draw_syncs_costs_and_materializes_drawn_marks`。
- `flow/game_end.rs`：`settlement_outcome_reads_the_state_without_changing_it`、`unstarted_or_ongoing_games_are_not_terminal`。
- `flow/hooks.rs`：`draw_hooks_sync_the_cost_table_for_new_hand_cards`、`draw_branch_materializes_drawn_marks_into_hand_card_states`、`apply_defeat_cleanup_cleans_both_sides_and_merges_pending`、`default_cleanup_is_a_noop`。
- `flow/revive.rs`：`revive_puts_the_character_back_and_counts_once`、`revive_is_rejected_when_the_round_count_is_used_up`、`revive_rejects_characters_that_are_not_defeated`、`revive_rejects_a_full_character_zone`、`revive_opp_does_not_touch_me`。
- `flow/technique.rs`：`technique_is_a_combat_action_and_dispatches_no_skill_used`、`technique_without_a_card_cost_does_not_pay`、`technique_rejection_reasons_are_surfaced`、`technique_rejects_when_the_card_cost_cannot_be_paid`、`use_technique_opp_binds_the_other_side`。
- `flow/elemental_transmutation.rs`：`roll_phase_hook_turns_four_dice_into_two_plus_two`、`roll_phase_hook_rejects_fewer_than_four_dice_without_changing_state`、`opening_hook_only_applies_in_round_one`、`hook_is_additive_and_does_not_change_existing_flow_results`。

## ⑧ 待接入 / 待实测

- `DefeatCleanup` 现为**整侧纯函数**（非逐角色 + `DefeatHpReset` 形式）；只注入 `use_skill_*` / `play_card_*`，结束阶段分支尚未注入（留空 §二十二 #122）。
- `drawn_marks` 物化**不派发**「手牌卡状态加上」触发（留空 §二十二 #122）。
- F10 费用表同步：结束阶段抓牌必须注入 `DrawHooks::base_cost`；默认 `none` 不同步。开局抓牌在 `state/flows/opening`（已有 `base_cost`，旧留空 #122「开局未接」已过时）。
- 结束阶段阶段广播只有一张 `TurnTriggers`（对方侧待接入，留空 #91；`EndPhaseEffect::side` 已标 TODO）。
- 支援牌持续回合的递减时机（留空 #67/#93）与「支援效果 vs 抓牌」顺序偏差（留空 #94）。
- L9 幻变时序（2+2 在重投前 / 后、首次生成在抓 -> 弃 -> 上场哪一步）与触发条件（卡在场 + 队伍元素 = {X,Y}）由卡牌层给（留空 #108/#118/#122）。
- 秘传：揭令容器由调用方持有（`ArcaneEdict`）；「每位牌手」vs「当前对局」按每位牌手（D264）；判定与 D217 条件的先后规则书未写（留空 #99）。
- 复活与「料理生效」先后 / 复苏后生命值 / 目标阵营限制：留空 #109/#119。
- 特技是否占每回合使用次数 / 费用规则 / 目标合法性 / 「角色引发元素反应后」过滤：留空 #85/#86/#101。
- 记录器路径：`play_card_*_recorded_with_timing` 已有（旧留空 #89 的「recorded 缺 timing 变体」已过时）；`use_skill_*_recorded` 没有 `_with_plunging` 变体，需要显式下落标记时走普通入口 + 记录器组合（待确认）。
- 「行动权推进 / 是否换手」不归 flow：由上层行动循环决定（`DefRules::to_move` 目前仍是占位，见 [[定义层-State]]）。
