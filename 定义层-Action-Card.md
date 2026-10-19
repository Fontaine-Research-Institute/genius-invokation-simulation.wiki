# 定义层-Action-Card

## ① 一句话职责

行动牌族（`crates/definitions/src/families/action_card/`）：**定义载体**（类型 / 文案 / 基础费用 / 打出条件）+ **区域状态**（手牌、牌库、支援区、手牌卡状态、当前费用）+ **查询**（按类型 / 标签）+ **秘传揭令容器**（`families/status/arcane_edict.rs`）。行动牌是**唯一有类型树**的牌族之一（另一个是状态）。

## ② 关键概念与类型

### 定义（`def.rs` / `mod.rs`）

| 类型 | 文件 | 要点 |
|---|---|---|
| `ActionCardType` | `action_card/mod.rs` | `Support` / `Equipment` / `Event`；只是分类，无编号语义 |
| `ActionCardDef<Tags>` | `action_card/def.rs` | `id` / `card_type` / 4 语名字描述 / `tags` / `cost: &'static [CostComponent]`（基础费用）/ `play_condition: PlayConditionFn` |
| `PlayCondition` / `PlayConditionFn` | `action_card/def.rs` | `Ok` / `Rejected(&'static str)`；函数指针 `fn(&DefState, ViewSide) -> PlayCondition`（D217 / D186）。**比较是否付得起之前**调用（D217） |

落位（打到哪）不归本层：由 `flow::CardPlacement` 表达，本层只给 `card_type()` 供调用方判断。

### 支援区（`areas/support.rs`）

```text
SupportValue { None, Flag(bool), Count(Nat) }     // 三选一、互斥（分工计划 §4.4.15）
SupportDuration { Round(Nat), WholeGame }         // Z14：显式区分有限回合 / 整局
SupportEntry { card, entity, value, duration }   // card = 行动牌 id（支援牌不产生新卡定义）
SupportZone { entries, stats }                    // 顺序 = 进场先后 / 排列顺序
SUPPORT_CAP = 4
```

- **上限 4**：未满 → 1 个分支概率 1；**满 4 → 用 `enumerate_select` 展开「选择弃置哪张」（4 分支，各 1/4）**，派发顺序 `Discarded`（旧）→ `Entered`（新）；
- 结束阶段 `tick_end_phase_with_triggers`：`WholeGame` 跳过；`Round(n)` 减 1，剩 1 → 移出并派发 `Discarded`；返回的 pending 按排列顺序；
- 时机：`SupportTiming::{Entered, Discarded}`；对外只读指针 `entries()/len()/is_full()/free_slots()/value_of()/support_duration_of()/stats()`。

### 手牌（`zones/hand/`）

```text
HandState { entries: Vec<CardInstance> }   // 无序；CardInstance = { entity, card }
HandState::MAX = 10；HandState::OPENING_SIZE = 5
```

- **上限 10**；加入 / 生成溢出 → 不允许加入（返回失败、状态不变）；**抓牌溢出**由牌库抽取分支处理（抓到但手牌满 → 该张弃置）；
- **起手归手牌**（D90）：`draw_opening` 先按「秘传」标签向牌库抓，再补足到 5 张（D17 / D90）；
- 手牌**无序**、没有弃牌堆；舍弃 = 从手牌移除；
- 手牌卡状态在 `areas/hand_state.rs`（见下），用**实体号**做键，不改手牌容器。

### 手牌卡状态与 6 个身份（`areas/hand_state.rs` + `damage_chain/statuses.rs`）

```text
HandCardStates { entries: Vec<HandCardStateEntry> }   // 每张手牌一个 StateList，pos = HAND_STATE_POS = 0
HandCardStateTiming { StateAdded, StateRemoved }
```

6 个手牌状态（D116；K3003–K3008）：

| K 码 | 名字 | 身份实例 | 形态 | 定义位置 |
|---|---|---|---|---|
| K3003 | 电击 | `ELECTRIC_SHOCK` | 布尔 | `families/character/damage_chain/statuses.rs`（历史入口） |
| K3004 | 费用增加 | `HAND_COST_INCREASE` | 层数（待实测） | `families/action_card/areas/hand_state.rs` |
| K3005 | 费用降低 | `COST_REDUCTION` | 层数 | `families/character/damage_chain/statuses.rs`（历史入口） |
| K3006 | 赋能 | `HAND_EMPOWERMENT` | 布尔 | `areas/hand_state.rs` |
| K3007 | 不可调和 | `HAND_UNTUNABLE` | 布尔 | `areas/hand_state.rs` |
| K3008 | 无效化 | `HAND_INVALIDATION` | 布尔 | `areas/hand_state.rs` |

- 枚举 `reactions::effect::HandCardStatus`（6 变体，带 `ALL` / `k_code` / `from_k_code`）；桥表 `hand_status_identity(HandCardStatus) -> &'static dyn StateIdentity` 与反向 `hand_status_of_identity` 在 `damage_chain/statuses.rs`（Z13 收口）；
- 增 / 删复用 `StateList`（布尔幂等、层数相加），并派发 `StateAdded` / `StateRemoved`；`remove_card(entity)` 在牌离开手牌时清掉它的状态；
- 4 个新身份（K3004/K3006/K3007/K3008）的**描述数据为 null → 留空**（D118 / 留空 #10），形态为对称 / 默认推断（待实测）。

### 牌库（`zones/pile/`）

```text
PileState {
  entries: Vec<PileEntry>,       // 位置 = 下标（从顶往下数）；PileEntry { entity, card }
  segments: Vec<Segment>,        // Fixed { start, len } | Random { pool, start, len }
  marks: StateList,              // 位置标记（D105：公共状态列表，pos = 位置）
  pending_marks: Vec<PendingMark> // D188/D189：未物化的「随机塞状态」来源（按位置列表）
}
```

- **位置为键**（D93 / D94）：位置 = `entries` 下标；段是连续区间；`Random` 段的 `pool` 是同源分组 id（不建池表），同 pool 的段共享同一段 entries；
- **标记跟着位置走**（D52 / D82）：`marks` 用公共 `StateList`（D105），插入 / 删除时调 `on_insert` / `on_remove` 维护位置；
- **不预物化随机状态**（D188 / D189 / D190 / D191）：`add_pending_mark` 只记位置列表，抽到才展开（`pending_marks` 参与折叠键）；
- 抽取 / 折叠在 `pile/parse.rs`（本块自己的选择列表 + 去重函数，D91 / D92）：`draw / draw_top / draw_by_card / draw_from_random / draw_many` 返回 **`Vec<(DrawBranch, Fraction)>`**（分支 + 精确概率，不采样）；折叠加权：等价类权重 = 组内原始有序序列数（D83 / D84 / D97 / D98）；
- 其他操作：`discard / discard_at / discard_random`（舍弃也维护位置标记，D86）、`put_bottom / put_bottom_many`（置底不动标记，D89）、`insert_evenly / insert_evenly_with`（确定性均匀插入）、`split_random_segment`（拆段）、`add_mark / add_mark_with_opposite / clear_mark / pick_unmarked_targets`。

### 当前费用（`areas/cost.rs`）

```text
CurrentCost { base: Vec<CostComponent>, deltas: Vec<CostDelta>, current: Vec<CostComponent> }
CurrentCost::{new, base, deltas, current, total, with_delta, with_deltas, with_increase, with_decrease}
```

- 当前费用 = 基础费用 + 依次重放的加费 / 减费（`deltas` 有序、可还原）；
- 计算**复用** `resources::dice::apply_delta`（唯一一份费用算法）：加费整体加到 ① 指定元素（没有 ① 加 ② 同色；0 费加费新建 ②，D170 / D172 / D178）；减费按 ① → ② → ③ 依次减到 0（D169 / D170）；
- 纯数据字段：没有时机、不参与支付（支付在骰池 / 秘传揭令那边）。

### 秘传揭令（`families/status/arcane_edict.rs` + `rules/ops/arcane.rs`）

```text
ArcaneEdict { available: bool, played: Nat }     // 每位牌手一份（D264）
ArcaneEdict::{new, available, played, can_play, consume, record_play, PER_GAME}
ARCANE_EDICT                                     // 状态身份（布尔；K311 文本；无 StatusDef/无卡 id）
ArcanePlay { Allowed, AlreadyPlayed, NoEdict }
```

- 规则书「每位牌手只能使用一张秘传」+ K311「只有揭令仍存在才能打出、打出后消耗」；`can_play` 顺序：先看已打出张数，再看揭令；`record_play` 允许时 +1 并消耗揭令（`rules::ops::arcane::consumes_edict`）；
- 容器由**调用方持有**（与 flow 的 `RoundEndState` 同口径，留空 #68 / #98）：普通 `play_card_*` 签名不变，秘传走 `play_card_*_arcane`；
- 数据里**没有**秘传揭令的状态卡行 → 只给共享身份，不伪造 `StatusDef`。

## ③ 公开入口（签名摘录）

```rust
// 定义 / 类型
ActionCardType::{Support, Equipment, Event}; ActionCardType::ALL
ActionCardDef::<Tags>::{new, id, card_type, name, description, tags, cost, has_cost,
                        play_condition, check_play}

// 支援区
SupportZone::{new, entries, len, is_empty, is_full, free_slots, contains, entry_of,
              value_of, duration_of, support_duration_of, entry_of_card, enter_kind,
              add_with_triggers, discard_with_triggers, tick_end_phase_with_triggers}
SupportEntry::{new, with_duration, with_support_duration}
SupportDuration::{is_whole_game, rounds}; SUPPORT_CAP
execute_support(&[SupportPending], &mut SupportZone)

// 手牌
HandState::{new, len, is_empty, entries, contains, card_of, free_slots, has_space,
            add, discard, draw_opening}
// 手牌卡状态
HandCardStates::{new, entries, len, states_of, contains_state, layers,
                 add_state_with_triggers, remove_state_with_triggers, remove_card,
                 states_entries_of}
hand_status_identity(HandCardStatus) -> &'static dyn StateIdentity
hand_status_of_identity(&'static dyn StateIdentity) -> Option<HandCardStatus>

// 牌库
PileState::{new, from_fixed, from_random, len, entries, segments, marks, pending_marks,
            entry, position_of, card_of, contains, segment_of_position, is_random_position,
            pool_range, has_mark, marks_at, add_mark, add_mark_with_opposite, clear_mark,
            pick_unmarked_targets, add_pending_mark, add_pending_mark_many, clear_pending_marks,
            put_bottom, put_bottom_many, discard, discard_at, discard_random,
            insert_evenly, insert_evenly_with, split_random_segment,
            draw, draw_top, draw_by_card, draw_from_random, draw_many}

// 查询
trait CardMeta { fn ty(&self, CardId) -> Option<ActionCardType>;
                 fn tags(&self, CardId) -> &'static [&'static TagText] }
cards_in_initial_deck / cards_in_hand / cards_in_pile
card_matches / card_has_tag / is_discoverable

// 当前费用 / 秘传
CurrentCost::{new, base, deltas, current, total, with_delta, with_deltas,
              with_increase, with_decrease}
ArcaneEdict::{new, available, played, can_play, consume, record_play}
```

## ④ 不变量与禁止事项

1. **支援牌 = 行动牌本身**：打到支援区只是**同一张卡换区**，不产生新卡牌定义（分工计划 §4.4.3）。
2. **支援区上限 4**：满 4 时必须走 `enumerate_select` 的分支（不能悄悄覆盖 / 顺手弃第一张）。
3. **手牌无序**：不要假设 `entries` 顺序有含义；需要顺序用牌库。
4. **牌库位置 = 下标**；任何插入 / 删除都要维护 `marks` 与 `pending_marks` 的位置（D52 / D82 / D86 / D89）。
5. **抽牌不采样**：返回分支 + 精确概率（`Fraction`）；折叠发生在抽取那一刻（D52 / D83 / D97 / D98）。
6. **随机塞状态不物化**（D188 / D190 / D191）：只记位置列表，抽到再展开，展开后回收。
7. **查询默认排除三类**：不可发现 / 弃用 / 自走牌（D101）；一旦显式给类型或标签过滤，就不再额外排除。
8. **费用算法只有一份**：`CurrentCost` 复用 `resources::dice::apply_delta`，不重写。
9. **秘传每人一局一张**：`ArcaneEdict` 每位牌手一份；打出前必须先 `can_play`（D264）。
10. 纯函数、失败不改状态；全 `Nat` / `Fraction`；零 `f64`、零 `HashMap`（遍历序稳定）。

## ⑤ 与规则书 / D 编号的对应

| 主题 | 依据 |
|---|---|
| 支援区上限 4 / 满 4 选择弃置 / 按排列顺序结算 | 规则书「游戏区域 III」；留空 #67 / #93 |
| 手牌上限 10 / 只有手牌中的行动牌可打出与调和 | 规则书「游戏区域 VI」 |
| 起手 5 张、秘传必在起手 | 规则书「游戏准备」+ D17 / D90 |
| 牌库位置标记 / 抽牌折叠 / 舍弃与置底语义 | D52 / D80 / D82 / D83 / D84 / D86 / D89 / D93 / D94 / D97 / D98 |
| 延迟展开（未观测不物化） | D188 / D189 / D190 / D191 |
| 查询：注入 `CardMeta`、排除三类、按段分组 | D20 / D101 |
| 当前费用 = 基础 + 加费 / 减费；加费 / 减费顺序 | D11 / D168 / D169 / D170 / D172 / D178 |
| 打出条件先于付费 | D217 |
| 秘传揭令每位牌手一份 | 规则书「特殊词条 秘传」+ K311；D264；留空 #68 / #98 / #99 |
| 手牌 6 状态身份 | D116；K3003–K3008；留空 #10 / #106 / #115 |

## ⑥ 常见误用

1. **把支援牌当成一张新卡**：支援区条目的 `card` 就是行动牌 id；不要另建「支援牌定义」。
2. **满 4 时自己弃第一张**：必须展开选择分支（`enumerate_select`），否则概率与检索都不对。
3. **用手牌顺序表达规则**：手牌无序；「先抓到的先打出」不是规则。
4. **标记跟着牌走**：牌库标记跟**位置**（D52 / D82），不要挂在 `PileEntry` 上。
5. **在 definitions 里再写一遍费用算法**：加费 / 减费只用 `apply_delta`；支付只用 `DicePool::pay`。
6. **`can_afford` 当已付款**：它是「可能就行」的上界（折叠组按可能颜色计入）；折叠组未展开时 `pay` 仍可能失败（口径见 `skill_flow::CannotUse::NotEnoughDice` 的说明）。
7. **秘传先打后判**：顺序必须是手牌检查 → 秘传判定 → 打出条件（留空 #99），失败不消耗揭令。
8. **把 `with_duration(None)` 当「没有持续回合」**：旧 API 的 None = 整局；新代码请用 `SupportDuration::WholeGame` / `Round(n)` 显式表达（Z14）。
9. **直接读 `entries` 改容器**：走操作函数以维护上限 / 标记 / 统计。

## ⑦ 测试在哪

| 文件 | 代表测试 |
|---|---|
| `action_card/def.rs` | `check_play_binds_the_viewer_side`、`check_play_is_a_pure_read_only_function`、`cost_is_a_borrowed_static_slice_not_a_copy` |
| `areas/support.rs` | `full_zone_gives_one_branch_per_discard_candidate`、`full_zone_branches_dispatch_discard_then_enter`、`end_phase_duration_ticks_and_depleted_support_is_discarded`、`whole_game_duration_skips_tick_and_round_duration_still_ticks` |
| `areas/hand_state.rs` | `add_state_creates_entry_and_merges_by_state_list_rules`、`extra_hand_status_identities_have_names_forms_and_queries`、`remove_state_and_card` |
| `areas/cost.rs` | `increase_on_zero_cost_creates_same_color`、`decrease_drains_specific_then_same_color_then_any`、`deltas_are_replayable_and_ordered` |
| `zones/hand/mod.rs` | `add_fills_up_to_ten_then_rejects`、`opening_hand_draws_five_then_runs_out`、`opening_hand_prefers_arcane_cards` |
| `zones/pile/mod.rs` | `draw_many_unmarked_folds_to_combinations`、`draw_many_marks_fold_by_combination_d98`、`pending_marks_expand_when_drawn`、`states_follow_insert_and_discard`、`put_bottom_many_respects_order_function` |
| `zones/query.rs` | `query_all_excludes_non_discoverable_three_tags`、`multi_segment_query_maps_segment_by_segment`、`filter_by_tag_matches_any_of_card_tags_by_pointer` |
| `families/status/arcane_edict.rs` | `fresh_container_allows_arcane_and_records_play`、`consumed_edict_blocks_arcane_with_no_edict` |
| `rules/ops/food.rs`（关联） | `satiated_blocks_food_targeting_and_effects`（饱腹语义见 [[定义层-Character]]） |

## ⑧ 待接入 / 待实测（引用 留空.md）

- **加费 / 减费优先顺序**（支付侧）：留空 #1（代码当前按 D168–D178 的顺序，仍待实测）；
- **未指定来源骰的调和内置算法**：D117 / 留空 #9；
- **手牌 4 个状态的描述缺失**：留空 #10 / #106；
- **秘传揭令**：容器归属（调用方持有）与判定/打出条件先后：留空 #68 / #98 / #99；
- **支援牌持续回合**：递减时机（结束阶段）与「生产写入路径」：留空 #67 / #93 / #105 / #116 / #117；
- **结束阶段抓牌后的当前费用表 / `drawn_marks` 物化**：留空 #45 / #46 / #90 / #122；
- **支援效果执行顺序与 S2.4 的偏差**（待执行可能在抓牌后执行）：留空 #94；
- **炼金 / 元素幻变**等行动牌级钩子：留空 #108（已接投掷、开局流程未接）；
- **复苏料理**：留空 #109 / #119（与 [[定义层-Character]] 的饱腹、`flow/revive.rs` 组合）。
