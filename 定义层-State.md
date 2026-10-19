# 定义层-State

> 中文 · [[定义层-State-EN|English]]

*本页范围：`state` 层的纯数据状态（`DefState` / `PlayerDefs`）、每方区表与只读终局判定。*

---

## 1. 职责

`state` 层定义**一局对局的完整纯数据状态**（`DefState` = 我方 `PlayerDefs` + 敌方 `PlayerDefs` + 回合数 + 先手），并提供**只读**的终局判定。所有流程（`flow/*`）都吃 `&DefState`、返回**新的** `DefState`，不改入参。

## 2. 关键概念与类型

### 2.1 根状态 `DefState`

文件：`crates/definitions/src/state/def_state.rs`。字段全部私有，对外只读。

| 字段 | 类型 | 含义 |
|---|---|---|
| `me` / `opp` | `PlayerDefs` | 两个具名玩家实例（D34：不用敌我编号 / 下标） |
| `round` | `Nat` | 回合数；`0` = 第一回合还没开始，每回合开始 +1，上限见 `ROUND_LIMIT` |
| `first_player` | `Option<Perspective>` | 本回合先手牌手（D260）；`None` = 尚未裁定，不是默认我方 |

`Perspective` 在 `crates/definitions/src/base/perspective.rs`（D260：state 不能依赖 keywords），旧路径 `keywords::target::Perspective` 仍重导出。

### 2.2 每方全部区 `PlayerDefs`

文件：`crates/definitions/src/state/player.rs`。字段私有，只读指针（D183）；对应规则书游戏区域。

| 区 / 表 | 类型（文件） | 说明 |
|---|---|---|
| 骰池 | `DicePool`（`resources/dice/mod.rs`） | 纯计数，上限 16（D47/D48） |
| 手牌 | `HandState`（`families/action_card/zones/hand/mod.rs`） | 上限 10；开局 5 张（D90） |
| 牌库 | `PileState`（`families/action_card/zones/pile/mod.rs`） | 位置为键 + 段视图 + 公共状态列表 + 待展开随机状态（D93/D105/D188） |
| 手牌卡状态 | `HandCardStates`（`families/action_card/areas/hand_state.rs`） | 减费 / 赋能 / 不可调和 / 无效化等（Z13） |
| 每张手牌当前费用 | `HandCosts`（`state/player.rs`） | 实体号 -> `CurrentCost`；基础费用由上层给，加减费叠 delta（D170/D172/D178） |
| 角色区 | `CharacterZone`（`families/character/zones/field.rs`） | 3 槽位 + 出战指针；角色离场后槽位保留顺序 |
| 出战状态区 | `CombatStatusZone`（`families/character/zones/combat_status.rs`） | 挂在出战角色上，切换时转移 |
| 每角色装备栏 | `Vec<EquipmentZone>`（`families/character/zones/equipment.rs`） | 每角色一个实例 |
| 召唤物区 | `SummonZone`（`families/summon/zones/mod.rs`） | 上限 4、同名合并、可用次数 |
| 支援区 | `SupportZone`（`families/action_card/areas/support.rs`） | 上限 4；支援牌可带 `SupportDuration`（Z14） |
| 每回合技能使用计数 | `SkillUses`（`families/character/skill_flow/usage.rs`） | 回合开始 `reset_round` |
| 下落攻击标记 | `PlungingMark`（`families/character/skill_flow/attack_form.rs`） | 每方一个；切换后置位、战斗行动结束 / 回合边界清除（D261 / S8.10） |
| 击倒区 | `Vec<CharacterSlot>`（本文件） | 内部记录：身份 + 清理后状态，供复苏放回角色区；不是规则书可见区域（留空 #75） |

访问器：`dice()/hand()/pile()/costs()/cost_of()/characters()/combat_status()/equipment()/equipment_of()/summons()/supports()/hand_states()/skill_uses()/plunging()/defeated()/defeated_character()`；派生一律 `with_*`。唯一可变入口 `pub(crate) parts_mut` 只给 `state::flows` 用。

### 2.3 终局判定 `Outcome`

文件：`crates/definitions/src/state/terminal.rs`。判定顺序：`round == 0` -> `Ongoing`；双方角色区都空 -> `BothLose`；只有一方空 -> 对方胜；双方都有角色且 `round >= 15` -> `RoundLimit`（双方都输）；否则 `Ongoing`。

| 结果 | 含义 |
|---|---|
| `Ongoing` | 对局继续（未开始第一回合 / 双方都有角色且未到上限） |
| `MeWins` / `OppWins` | 一方角色区为空，另一方获胜（S1.4） |
| `RoundLimit` | 第 15 回合开始仍未分胜负：双方都输（S7.7） |
| `BothLose` | 步边界双方角色区都为空：双方都输，不是平局（D267/D268） |

> [!IMPORTANT]
> 全灭判据是「角色区为空」，不是「当前 HP > 0 的角色数」。
> HP 归 0 但尚未击倒清理时仍判 `Ongoing`（S7.3 / S7.4）。
> 判定时机只能是步边界，步内不提前终止（D204 / D267）。

## 3. 公开入口

| 入口 | 文件 | 说明 |
|---|---|---|
| `DefState::{new, from_players, me, opp, round, with_round, first_player, with_first_player, with_me, with_opp}` | `state/def_state.rs` | 根状态构造 / 只读访问 / 纯函数派生 |
| `terminal(state) -> Outcome`、`at_round_limit(round)`、`next_round(round)`、`Outcome::is_terminal` | `state/terminal.rs` | 只读终局判定；`next_round` 到 15 封顶 |
| `PlayerDefs::with_synced_hand_costs(base_cost)` | `state/player.rs` | 手牌费用表同步（F10） |
| `PlayerDefs::{with_skill_uses_reset, with_plunging, with_plunging_after_combat_action, with_plunging_cleared_round}` | `state/player.rs` | 回合 / 下落标记派生 |
| `DefRules`（`feature = "rules"`） | `state/terminal.rs` | 引擎适配：`Outcome` -> `GameResult`，`to_move` 读 `first_player` |

```rust
pub const ROUND_LIMIT: Nat = Nat::new(15);          // S7.7
pub fn terminal(state: &DefState) -> Outcome;       // 纯读
pub fn at_round_limit(round: Nat) -> bool;
pub fn next_round(round: Nat) -> Nat;               // +1，到 15 封顶
pub enum Outcome { Ongoing, MeWins, OppWins, RoundLimit, BothLose }
```

## 4. 不变量与禁止

> [!IMPORTANT]
> 所有构造 / 派生吃 `&self` 或 `self`，返回新值；`DefState` 没有公开可变入口（D183）。
> 两方是两个具名实例，不出现玩家下标 / 敌我编号参数（D29 / D34）。
> `round` 的唯一推进点是 `state::flows::round_begin::begin_round`（`next_round`，15 封顶）。

> [!WARNING]
> 不要在未做击倒清理时判「已全灭」：HP = 0 不等于击倒。
> 不要把 `defeated` 当规则书「击倒区」建模，它不派发时机、不参与结算（留空 #75）。
> 不要给「双方同时全灭」加特例分支，它是步边界判定的自然结果（D267/D268）。

> [!CAUTION]
> 不要用卡牌定义里的固定最大生命值计算受伤量 / 排名。
> 运行期实际值只有 `CharacterState::max_hp`（D238）；`DefeatHpReset.definition` 是击倒重置用的定义值。

## 5. 依据（规则书与 D 编号）

| 规则 / 决策 | 落点 |
|---|---|
| S1.4 胜利条件 | `terminal` 的 `MeWins` / `OppWins` |
| S7.3 击倒（结算完成后才击倒） | HP=0 不立即判负；`state::flows::defeat` 清理后才算 |
| S7.4 免于被击倒 | 角色仍在角色区 -> `Ongoing` |
| S7.7 对局回合上限（第 15 回合开始，双方都输） | `ROUND_LIMIT` / `RoundLimit` / `next_round` 封顶 |
| 游戏区域 I–VI（角色 / 手牌 / 支援 / 召唤物 / 牌堆 / 元素骰） | `PlayerDefs` 各区字段 |
| D34 / D42 两具名实例、无区号 | `me/opp` 字段 |
| D182 / D183 区自持 + 只读指针 | 字段私有 + `&T` 访问器 |
| D204 步是原子单位 | 终局判定只在步边界 |
| D238 生命上限定义值 / 实际值 | `DefeatHpReset`、`CharacterState::max_hp` |
| D255 终局判定 flow 只读 | `flow::game_end::settlement_outcome` 薄入口 |
| D260 先手进 `DefState`、`Perspective` 上移 base | `first_player` 字段 |
| D261 切换置位下落标记 | `PlayerDefs::plunging` + `state::flows::switch` |
| D267 / D268 / D269 双负 = `BothLose` | `Outcome::BothLose` + 引擎 `GameResult::BothLose` |
| D270 第七轮收口 | 本页口径对应 1130 tests 基线 |

## 6. 常见误用

> [!WARNING]
> 用 `slots().iter().filter(hp > 0).count()` 判全灭；应使用 `characters().is_empty()`。
> 在伤害结算中途（步内）调 `terminal` 并提前结束；只能在步边界判（D204 / D267）。
> 拿 `defeated()` 是否为空决定胜负；复活窗口只在结算后、规则书没写终局前检查击倒区（留空 #41/#65）。

- 用 `CharacterDef::max_hp` 算受伤量 / 最低生命：必须用运行期 `CharacterState::max_hp`。
- 假设 `first_player` 默认我方：未裁定时 `to_move` 的 `ME` 只是占位。
- 直接 `with_round(r)` 绕过 `begin_round`，或让 `next_round` 超过 15 后继续增长。

## 7. 测试

- `state/terminal.rs`：`both_sides_wiped_at_the_step_boundary_means_both_lose`、`step_is_atomic_so_the_mid_step_single_side_state_is_not_judged`、`same_step_enemy_damage_plus_self_damage_ends_in_both_lose`、`fifteenth_round_start_is_the_round_limit`、`defeat_takes_precedence_over_the_round_limit`、`hp_zero_is_not_a_loss_until_the_defeat_settlement_completes`、`next_round_counts_up_and_stops_at_the_limit`、`engine_adapter_maps_outcomes_to_game_results`、`engine_to_move_follows_the_first_player`。
- `state/flows/round_begin.rs`：`begin_round_advances_the_round_counter`、`begin_round_stops_at_the_round_limit_and_terminal_judges_it`、`begin_round_clears_the_plunging_marks_on_both_sides`。
- `flow/game_end.rs`：`settlement_outcome_reads_the_state_without_changing_it`、`unstarted_or_ongoing_games_are_not_terminal`。
- `state/flows/defeat.rs` / `revive.rs`：见 [[定义层-State-Flows]]。

## 8. 待接入与待实测

> [!NOTE]
> 规则书没写先手裁定（留空 #33 / #59）与结束阶段「先手」口径（留空 #34）；
> 现在 `first_player` 由开局 / 加载流程外部给，结束阶段用本回合先手。

- 终局判定前是否要检查击倒区里还有可复苏角色：规则书未写，现不检查（留空 #41/#65）。
- 复苏后是否成为出战 / 派发哪些时机（留空 #73）；是否恢复生命上限成长（留空 #74）。
- 「击倒区」不是规则书可见区域，仅是内部记录（留空 #75）。
- 击倒清理注入点 `DefeatCleanup` 只覆盖 `use_skill_*` / `play_card_*`；结束阶段分支尚未注入（留空 §二十二 #122）。

---

最后核对：2026-10-19（代码：`crates/definitions/src/state/def_state.rs`:DefState；`crates/definitions/src/state/terminal.rs`:terminal）
