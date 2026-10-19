# 定义层-Keywords

## ① 一句话职责

`keywords/*` 是**关键字层**：把卡面写法拆成「目标选择器 + 关键字操作（`Step` 一步）+ 关键字函数」，在 `&DefState` 上执行并返回「分支 + 精确概率 + 待执行 + 反应子结算」；本层**不执行**自己派发出来的触发（D186），**步内不插入**（D204）。

## ② 关键概念与类型

| 文件 | 职责 |
|---|---|
| `crates/definitions/src/keywords/target.rs` | `TargetSelector` 把卡面写法解析成候选实体集合（含「距离最近」NearestToActive） |
| `keywords/op.rs` | 关键字操作的数据表达：`KeywordOp` + 各 `*Args` + `KeywordBranch` / `KeywordResult` |
| `keywords/keyword.rs` | 一个关键字一个函数（伤害 / 治疗 / 附着 / 状态 / 召唤 / 抽牌 / 弃置 / 骰子 / 生成卡 / 切换 / 充能 / 手牌卡状态 / 置底） |
| `keywords/step.rs` | `Step` 一步原子：按书写顺序跑 ops、步内不插、步末 flush、步边界插入反应 |
| `keywords/effect.rs` | `EffectEnv`（效果主体 / 视角 / 伤害依赖 / 双方触发 / 精通 / 增伤 / 反应摘要 / 发号器） |
| `keywords/reaction.rs` | 反应子结算：`ReactionRequest`、`ReactionFrames`、`settle_reaction(s)` / `settle_inserted` |
| `keywords/migrate.rs` | 旧写法 -> 新写法：`SkillEffectPlan` / `EffectOp` -> `Step` / `KeywordOp` |
| `keywords/trace.rs` | 回放轨迹：`Trace` / `StepTrace` / `BranchTrace` / `OpTrace` / `ReactionTrace` … + `*_traced` 入口 |
| `keywords/record.rs` | 关键字记录（`KeywordRecord`）与 recorded 入口 |

### 目标选择器（含「最近目标」）

`TargetSelector`（`keywords/target.rs`）只描述**候选集合**，不决定「选哪个」（D25/D26）；需要随机时由 `op.rs` 的 `TargetPick::OneUniform` 在关键字函数里展开成「每支 1/N」的分支（D190）。相对侧 `SideScope::{Own, Opponent, Both}` 相对**视角方**而言（D29/D34）。

| 变体 | 语义 / 备注 |
|---|---|
| `Subject` | 效果主体自身，实体号从 `ResolveContext::subject` 取（D205/D206，不手写） |
| `Reacted` | 反应承载角色（上下文 `with_reacted`；没给 -> 空集） |
| `Active(side)` / `Characters(side)` / `Standby(side)` | 出战 / 全部 / 后台角色（出战 + 后台按角色区槽位顺序） |
| **`NearestToActive { reference, candidates }`** | **「距离最近」**（K7 / L12；规则书正文无此词条）：以 reference 方**出战角色的槽位下标**与 candidates 方各角色槽位下标的**绝对差**最小者；并列取**槽位更靠前**（下标更小 / 左侧）；**被击倒角色不参与**（当前按 hp==0）。`TargetSelector::nearest_opponent_to_own_active()` 是 K7 预设。**待实测**：是否按镜像位置（我方 i <-> 对方 len-1-i）、击倒角色是否仍占位（留空 #62/#69） |
| `AfterActive{side,offset}` / `BeforeActive{side,offset}` | 出战角色之后 / 之前第 n 个角色，槽位循环偏移；offset=0 = 出战本身；是否跳过击倒角色待实测 |
| `HpRank{side,order,n,tie}` | 当前生命值排名取第 n（1 起）：三级排序 **血量 -> 是否出战（tie.active_first）-> 槽位方向**（D228/D229/D230） |
| `LostHpRank{side,order,n,tie}` | 受伤量排名（实际最大生命值 − 当前生命值；**必须用运行期 max_hp**，不能用定义值，D237）；排序同三级；击倒角色不参与 |
| `AllExceptReacted(side)` | 该方所有角色去掉反应承载角色 |
| `HandCards(side)` / `HandCardIndex{side,index}` | 手牌候选 / 第 index 张（手牌无序，按容器顺序；待复核） |
| `Summons / Supports / Equipments(side)` | 召唤物 / 支援牌 / 该方所有角色装备 |
| `PileTop(side)` / `PileCards(side)` | 牌库顶 / 牌库全部卡 |

`resolve(state, selector, context) -> TargetSet`（纯读）；`TargetSet` 是**分侧实体列表**（`of(me/opp)` / `me()` / `opp()` / `len()` / `is_empty()` / `contains()` / `iter()`），不排序、不选策略。辅助：`player_of(state, side)`、`locate(state, entity)`、`sides_of(scope, viewer)`。并列规则 `HpTie { active_first, direction }` 默认 `DEFAULT`（出战优先 + 左到右，待实测）。

### 执行上下文 `EffectEnv`

`keywords/effect.rs`：`subject` / `viewer` / `reacted` / `alloc` 私有 + `damage`、`triggers`（`TriggerBook`：双方区 / 角色族 / 支援 / 装备）、`mastery`、`increases`、`effect_context`、`reaction_modifiers`、`step_start_me_hand` / `step_start_opp_hand`（动态张数在**一步开始时**取样，D204）。`TriggerBook::empty()` 提供全空表；`fork` / `with_viewer` / `with_step_start_hands` 生成新上下文（不改原值）。

### 一步 `Step`（D204 / D208）

```rust
pub struct Step { ops: Vec<KeywordOp> }
impl Step { pub fn new(ops: Vec<KeywordOp>) -> Step; pub fn empty() -> Step;
           pub fn ops(&self) -> &[KeywordOp]; pub fn len(&self) -> Nat; pub fn is_empty(&self) -> bool }

pub struct StepOutcome { pub branches: Vec<KeywordBranch>, pub alloc: EntityAlloc }
impl StepOutcome { pub fn single(&self) -> Option<&KeywordBranch>; pub fn probability_total(&self) -> Fraction }

pub fn execute_step_me(state: &DefState, step: &Step, env: &EffectEnv<'_>) -> StepOutcome
pub fn execute_step_opp(...) -> StepOutcome
pub fn execute_steps_me(state: &DefState, steps: &[Step], env: &EffectEnv<'_>) -> StepOutcome
pub fn execute_steps_opp(...) -> StepOutcome
```

语义：**步内按 ops 书写顺序执行、不做任何 insert / execute_pending**；`Repeat` 仍属同一步（D208/D209）；`execute_steps_*` 在**每步末**执行上一步派发的待执行（插入只在步边界）。**反应**：一步内判出的反应不立即执行，统一在步边界 `settle_inserted` 插入；反应派发的待执行接在本步待执行**之前**（D258/D259）。

### 关键字操作与返回

`KeywordOp`（`op.rs`）变体：`Damage / Heal / AttachElement / Status / Summon / DrawCards / Discard / GainDice / ConvertDice / CreateCard / SwitchCharacter / ForceSwitch / ConsumeEnergy / CardStatus / PutHandToPileBottom / Repeat`。

主要参数结构：
- `DamageArgs { targets, amount, ty, source_kind, pick, modifiers }`（`TargetPick::All | OneUniform`；穿透伤害整段跳过；加乘修饰 `DamageModifiers`）。
- `HealArgs { targets, amount }`；`AttachElementArgs { targets, element }`。
- `StatusArgs { targets, place: Character|CombatStatus|HandCard, card, layers, duration, stack_cap }`（`stack_cap` = 层数相加后截断，Z15；规则书没写超限处理，留空 #70）。
- `SummonArgs { side, card, uses, points, effect_kind, stack_limit }`（`stack_limit` 按可用次数截断，留空 #71）。
- `DrawCardsArgs { side, count: DrawCount }`（`DrawCount::Fixed(Nat)` / `HandAtStepStartPlus(Nat)`，动态量在步开始时取样）；`DiscardArgs { targets }`、`GainDiceArgs { side, face, count }`、`ConvertDiceArgs { side, source, count, target }`、`CreateCardArgs { side, card }`、`SwitchCharacterArgs { to }`、`ForceSwitchArgs { targets }`、`ConsumeEnergyArgs { targets, amount: EnergyAmount }`、`CardStatusArgs { targets, status: HandCardStatus, pick, stack_cap }`、`RepeatArgs { count, plan: RepeatOpFn }`、`PutHandToPileBottomArgs { side, order: OrderFn }`（`default_put_bottom_order`）。

返回：
```rust
pub struct KeywordResult { pub branches: Vec<KeywordBranch>, pub alloc: EntityAlloc }
pub struct KeywordBranch { pub state: DefState, pub probability: Fraction,
                           pub pending: PendingSet, pub reactions: Vec<ReactionRequest> }
impl KeywordBranch { pub fn new(state, probability, pending) -> Self;
                     pub fn determined(state) -> Self;
                     pub fn with_reactions(self, reactions) -> Self;
                     pub fn with_pending(self, pending) -> Self }
impl KeywordResult { pub fn unchanged(state, alloc) -> Self; pub fn single(state, pending, alloc) -> Self;
                     pub fn probability_total(&self) -> Fraction; pub fn states(&self) -> Vec<(DefState, Fraction)> }
```

### 关键字函数（`keyword.rs`）

成对统一签名：`fn(state: &DefState, env: &EffectEnv<'_>, args: &XxxArgs) -> KeywordResult`。函数与参数一一对应：

| 函数 | 参数 | 说明 |
|---|---|---|
| `cause_damage` | `DamageArgs` | 走 `damage::damage_with_chain`（伤害链 + 附着 + 反应预测）；不重写伤害语义 |
| `heal` | `HealArgs` | 走治疗原语 |
| `attach_element` | `AttachElementArgs` | 非伤害形式附着；可能判反应（非伤害反应，结算时忽略伤害类效果） |
| `apply_status` | `StatusArgs` | 角色 / 出战 / 手牌三处状态；层数 / 持续回合 / stack_cap |
| `summon` | `SummonArgs` | 生成 / 合并召唤物 |
| `draw_cards` / `discard` | `DrawCardsArgs` / `DiscardArgs` | 抽牌 / 弃置（牌库区原语，D190 展开分支） |
| `gain_dice` / `convert_dice` | `GainDiceArgs` / `ConvertDiceArgs` | 骰子增减 / 转化 |
| `create_card` | `CreateCardArgs` | 生成一张卡入手 |
| `switch_character` / `force_switch` | `SwitchCharacterArgs` / `ForceSwitchArgs` | 切换 / 强制切换 |
| `consume_energy` | `ConsumeEnergyArgs` | 消耗充能（全部 / 指定） |
| `apply_card_status` | `CardStatusArgs` | 给手牌 / 牌库卡加状态（Z13；手牌卡状态触发在区层） |
| `put_hand_to_pile_bottom` | `PutHandToPileBottomArgs` | 全部手牌置底（顺序由 `OrderFn` 注入，D209） |

## ③ 公开入口（签名，节选）

```rust
// target
pub fn resolve(state: &DefState, selector: TargetSelector, context: &ResolveContext) -> TargetSet
pub fn player_of(state: &DefState, side: Perspective) -> &PlayerDefs
pub fn locate(state: &DefState, entity: EntityId) -> Option<Perspective>
pub fn sides_of(scope: SideScope, viewer: Perspective) -> ([Perspective; 2], usize)
pub struct ResolveContext { pub viewer: Perspective, pub subject: EntityId, pub reacted: Option<EntityId> }
impl ResolveContext { pub const fn new(viewer, subject) -> Self; pub const fn with_reacted(self, Option<EntityId>) -> Self }

// step
pub fn execute_step_me/opp(...) -> StepOutcome
pub fn execute_steps_me/opp(...) -> StepOutcome

// keyword（全部）
pub fn cause_damage(state, env, args: &DamageArgs) -> KeywordResult
pub fn heal(...) -> KeywordResult
... // 见上表

// reaction
pub struct ReactionRequest { pub hit: ReactionHit, pub source: Perspective, pub target: Perspective, pub non_damage: bool }
pub struct ReactionFrames;  // insert(requests) / next_frame() / is_finished() / depth()
pub fn settle_reaction(state, request: &ReactionRequest, env: &EffectEnv) -> Vec<(KeywordBranch, EntityAlloc)>
pub fn settle_reactions(state, requests: &[ReactionRequest], env: &EffectEnv) -> KeywordResult
pub fn settle_inserted(state, requests: &[ReactionRequest], env: &EffectEnv) -> KeywordResult   // 步边界插入执行

// migrate
pub struct MigratedStep { pub step: Step, pub needs_reacted: bool }
pub fn step_from_skill_effect_plan(plan: SkillEffectPlan) -> Step
pub fn keyword_op_from_effect_op(op: EffectOp) -> KeywordOp
pub fn step_from_effect_ops(ops: &[EffectOp]) -> MigratedStep
pub fn step_from_reaction_ops(ops: &[EffectOp]) -> MigratedStep
pub fn discard_self_step() -> Step

// trace
pub fn execute_step_me_traced/opp_traced(state, step, env) -> TracedStep
pub fn execute_steps_me_traced/opp_traced(...) -> TracedStep
impl Trace { pub fn new() -> Trace; pub fn step_count(&self) -> Nat; pub fn render(&self) -> String }
pub fn record_trace(trace: &Trace, recorder: &mut Recorder<KeywordRecord>)
```

## ④ 不变量与禁止事项

1. **关键字函数不拼实体号**（D206）：自己用 `Subject`、敌我用 `SideScope`；实体号只在 `EffectEnv` / `ResolveContext`。
2. **只读局面**：所有关键字函数吃 `&DefState`、返回新分支；不修改 `EffectEnv`（发号器通过返回值带回，换 alloc 用 `fork`）。
3. **步内不插入**（D204）：关键字函数只把派发结果装进 `pending: PendingSet`、把反应请求装进 `reactions`；执行 / 插入只在步末 / 步边界。
4. **不采样**（D190）：随机点展开成「分支 + 精确 `Fraction`」，分支概率之和应为 1。
5. **反应执行不重写执行器**：`settle_reaction` 复用 `damage_chain::executor::execute_reaction`；非伤害反应先 `without_damage()`（S5.2 第 2 条）。
6. **动态张数在步开始时取样**：`DrawCount` 这类动态量用 `EffectEnv.step_start_*_hand`，不要在 op 执行中途读当前手牌。
7. **迁移层不改旧流程**（D162/D184）：`migrate` 只提供等价表达；旧 `Plan` 路径行为不变。

## ⑤ 与规则书 / D 编号的对应

| 规则 / 决策 | 落点 |
|---|---|
| 规则书·游戏区域 I / 进行行动 使用技能（攻击对方出战角色） | `Active(Opponent)` / `opponent_active()` |
| 卡面「(下)(n)个角色」「所有敌方后台角色」「生命值最低」 | `AfterActive` / `Standby` / `HpRank` |
| 权威关键字 K7「距离最近」（规则书正文无，L12） | `NearestToActive`（留空 #62/#69） |
| S5.2 元素反应 / 非伤害附着也引发反应（忽略伤害类效果） | `attach_element` + `ReactionRequest.non_damage` |
| 结算顺序.md §二 插入式结算（不是栈） | `ReactionFrames` / `timeline::Resolution` |
| S7.5 结算顺序 | `flow` 层排序；关键字层只派发 |
| D25/D26 不做选择策略 | `TargetSelector` 只筛候选 + `TargetPick` |
| D29/D34 相对视角 / 成对入口 | `SideScope` + `execute_step_me/opp` |
| D57/D58 状态身份按地址比较 | `same_state_identity`（`families/action_card/status/state.rs`） |
| D105 公共状态列表 | `StateList` / `StateEntry` / `Mark` |
| D167 非伤害附着的元素消耗口径 | `attach_element` 待实测条目 |
| D186 派发只排序 | `KeywordBranch.pending` / `reactions` |
| D190/D191 分支 + 精确概率 + 折叠回 | `KeywordBranch.probability`；折叠由 `flow::fold_states` |
| D204/D208/D209 一步原子 / Repeat 同属一步 / 注入顺序 | `step.rs` / `RepeatArgs` / `OrderFn` |
| D205/D206 自己是选择器、实体号从上下文来 | `Subject` + `ResolveContext.subject` |
| D228/D229/D230 生命排名三级并列 | `HpRank` / `HpTie` |
| D237 受伤量 = 实际最大生命 − 当前生命 | `LostHpRank`（读运行期 `max_hp`） |
| D238 生命上限定义值 / 实际值 | 排名 / 受伤量一律用运行期值 |
| D258 反应子结算专用帧 | `ReactionFrames` |
| D259 反应在步边界执行 | `settle_inserted` / `run_step` |
| Z13 手牌 6 状态 | `CardStatusArgs` + `reactions::effect::HandCardStatus` |
| Z15 stack_cap | `StatusArgs.stack_cap` / `SummonArgs.stack_limit` |

## ⑥ 常见误用

- ❌ 在 `Step` 里塞「等触发效果执行完再继续」的假设 —— 步内不插；把后续动作写成下一步。
- ❌ 在关键字函数里直接执行 `pending` / `reactions` —— 应在步末 / 步边界由 `Step` / flow 统一做。
- ❌ 用定义数据 `CharacterDef::max_hp` 算生命排名 / 受伤量 —— 必须读运行期 `CharacterState::max_hp`（D237/D238）。
- ❌ 给 `resolve` 传错视角：`SideScope::Own` 是**视角方**自己（成对入口自动绑），不是「我方」。
- ❌ 期望 `TargetSelector` 帮你选随机目标 —— 随机由 `TargetPick::OneUniform` 在关键字层展开分支。
- ❌ 用 `settle_reactions` 替代 `settle_inserted` —— 前者按顺序结算一组请求（不插入），后者是步边界的插入执行入口。
- ❌ 手写实体号 / 用 `Equipments` 当「某角色装备栏」 —— 装备选择器是「该方所有角色装备栏里的装备」，指定角色用 `EquipmentZone` / `actor` 上下文。
- ❌ 在 `migrate` 里期待 1:1 无损 —— `EffectOp::Status` 的 `uses / stack_cap` 在状态区无对应入参，迁移时丢弃（待接入）。

## ⑦ 测试在哪

- `keywords/target.rs`：`active_standby_and_all_characters`、`both_side_scope_fills_two_named_sets`、`after_and_before_active_cycle_in_slot_order`、`nearest_to_active_uses_slot_distance`、`nearest_to_active_tie_breaks_to_foremost`、`nearest_to_active_is_empty_without_reference_or_candidates`、`hp_rank_takes_the_nth_by_current_hp_with_stable_ties`、`hp_rank_tie_breaks_by_active_then_direction`、`hp_rank_handles_single_and_empty_zones`、`subject_is_resolved_from_context_not_written_in_code`、`hand_and_pile_selectors`、`reaction_and_equipment_selectors`、`lost_hp_rank_uses_actual_max_hp_minus_current_hp`、`lost_hp_rank_ties_follow_the_same_three_levels`、`lost_hp_rank_uses_runtime_max_hp_not_definition`、`defeated_characters_are_excluded_from_hp_and_lost_hp_rankings`、`empty_zones_resolve_to_empty_sets`。
- `keywords/keyword.rs`：`damage_self_hurts_only_the_subject`、`damage_args_multipliers_reach_the_damage_chain`、`damage_random_one_target_expands_to_exact_branches`、`heal_self_refills_only_the_subject`、`attach_element_writes_the_attachment_set`、`status_combat_and_hand_places_write_their_own_zones`、`consume_all_energy_and_switch_to_next_character`、`force_switch_rotates_opponent_active`、`dice_and_draw_keywords_use_the_zone_primitives`、`summon_status_and_create_card_apply_through_zones`、`put_hand_to_pile_bottom_keeps_later_cards_above`、`injected_order_changes_the_bottom_order`、`card_status_random_hand_card_expands_to_exact_probability_branches`、`stack_cap_clamps_layered_character_status`、`stack_cap_is_partial_when_remaining_room_is_smaller`、`stack_cap_applies_to_combat_and_hand_card_statuses`、`summon_stack_limit_clamps_uses`、`card_status_stack_cap_clamps_hand_and_pile_states`。
- `keywords/step.rs`：`one_step_runs_ops_in_order_without_any_insertion`、`insertion_happens_only_between_two_steps`、`one_step_is_one_display_unit_even_with_many_ops`、`repeat_zero_does_nothing`、`repeat_three_passes_index_and_stays_inside_one_step`、`shazhong_yishi_step_puts_hand_under_pile_then_draws_hand_plus_one`、`yuezhao_full_glory_two_grants_are_one_step_with_exact_branches`、`felis_burst_is_one_atomic_step`。
- `keywords/reaction.rs`（R2/R4）：`reaction_frames_insert_and_return_like_resolution`、`non_damage_reaction_ignores_all_damage_effects`、`settle_reactions_keeps_probability_and_order`、`reaction_damage_uses_keyword_reaction_modifiers`。
- `keywords/trace.rs` / `keywords/migrate.rs`：各自模块内测试（轨迹渲染 / 迁移等价与 `needs_reacted`）。

## ⑧ 待接入 / 待实测

- 「距离最近」（K7）：距离是否镜像、击倒角色是否占位、并列口径 —— 留空 #62/#69。
- 生命 / 受伤排名并列口径（出战优先、左右方向）规则书没写 —— 留空（D229/D230 已记「待实测」）。
- `stack_cap` 超限处理（截断 / 无效 / 替换）—— 留空 #70；召唤物 `stack_limit` 按可用次数解释 —— 留空 #71；手牌卡状态未加 stack_cap —— 留空 #72。
- 非伤害附着的「反应后附着怎么消耗」按 D167 同口径，待实测；风 / 岩天生不可附着不判反应 —— `reaction.rs` 待复核。
- 反应效果造成的伤害是否再引发第二层反应 —— `damage_chain/executor` 待复核；反应效果给手牌加牌 / 状态后费用表未同步 —— 待接入（F10 hooks 在 flow 层，关键字层未接）。
- 迁移丢失项：`EffectOp::Status` 的 `uses / stack_cap` 无入参（待状态区补「可用次数 / 叠加上限」）；`SkillEffectPlan` 伤害来源类别固定 `Other`（待由技能定义给）。
- 关键字层没有「加支援牌」op（留空 #117 只做 flow 侧 `CardPlacement::Support`）；支援牌 duration 若要 op，需要把 `SupportDuration` 随参数传。
- 伤害类型转换（物理 -> 元素）在 `DamageChainEnv.type_override`（D270 / 留空 #120），关键字层不重复实现。
- 手牌 6 状态身份 / 桥表（Z13）见 `reactions/effect.rs` + `damage_chain/statuses.rs`（留空 #115）。
