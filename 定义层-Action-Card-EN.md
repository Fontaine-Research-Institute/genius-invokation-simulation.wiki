# Definitions: Action Cards

> [[定义层-Action-Card|中文]] · English

*Scope: `crates/definitions/src/families/action_card/` — the definition carrier, the five carriers (hand / pile / support zone / hand-card states / current cost), and the arcane edict container.*

---

## 1. Responsibility

The action card family: **definition carriers** (type / text / base cost / play condition) + **zone state** (hand, pile, support zone, hand-card states, current cost) + **queries** (by type / tag) + the **arcane edict container** (`families/status/arcane_edict.rs`). Action cards are one of the only two families with a type tree (the other is status).

## 2. Key concepts and types

### 2.1 Definitions (`def.rs` / `mod.rs`)

| Type | File | Notes |
|---|---|---|
| `ActionCardType` | `action_card/mod.rs` | `Support` / `Equipment` / `Event`; classification only, no numeric semantics |
| `ActionCardDef<Tags>` | `action_card/def.rs` | `id` / `card_type` / four-language name and description / `tags` / `cost: &'static [CostComponent]` (base cost) / `play_condition: PlayConditionFn` |
| `PlayCondition` / `PlayConditionFn` | `action_card/def.rs` | `Ok` / `Rejected(&'static str)`; function pointer `fn(&DefState, ViewSide) -> PlayCondition` (D217 / D186) |

> [!IMPORTANT]
> The play condition runs **before the affordability check** (D217): a rejection changes nothing; only after passing do payment, leaving hand, placement and dispatch happen.
> Placement is not this layer's job: `flow::CardPlacement` expresses it; this layer only exposes `card_type()`.

### 2.2 Support zone (`areas/support.rs`)

```text
SupportValue    { None, Flag(bool), Count(Nat) }  // one of three, mutually exclusive (plan §4.4.15)
SupportDuration { Round(Nat), WholeGame }          // Z14: finite rounds vs whole game, explicit
SupportEntry    { card, entity, value, duration }  // card = action card id (no separate support definition)
SUPPORT_CAP = 4
```

- **Cap 4**: not full → one branch with probability 1; **full → `enumerate_select` expands "which one to discard" (4 branches, 1/4 each)**; dispatch order `Discarded` (old) → `Entered` (new).
- End Phase `tick_end_phase_with_triggers`: `WholeGame` skipped; `Round(n)` decrements by 1, remaining 1 → removed and `Discarded` dispatched; pending effects follow entry order.
- Timings: `SupportTiming::{Entered, Discarded}`; read-only pointers: `entries()/len()/is_full()/free_slots()/value_of()/support_duration_of()/stats()`.

### 2.3 Hand (`zones/hand/`)

```text
HandState { entries: Vec<CardInstance> }   // unordered; CardInstance = { entity, card }
HandState::MAX = 10; HandState::OPENING_SIZE = 5
```

- **Cap 10**: adding / generating when full → rejected (failure, state unchanged); **draw overflow** is handled by the pile draw branches (drawn card discarded when hand is full).
- **Opening hand belongs to the hand** (D90): `draw_opening` first draws arcane-legend cards by tag, then fills up to 5 (D17 / D90).
- Hand is **unordered** and has no discard pile; discarding = removing from the hand.

### 2.4 Hand-card states and the six identities (`areas/hand_state.rs` + `damage_chain/statuses.rs`)

```text
HandCardStates { entries: Vec<HandCardStateEntry> }   // one StateList per hand card, pos = HAND_STATE_POS = 0
HandCardStateTiming { StateAdded, StateRemoved }
```

Six hand-card statuses (D116; K3003–K3008):

| K code | Name | Identity | Form | Definition |
|---|---|---|---|---|
| K3003 | Electric Shock | `ELECTRIC_SHOCK` | boolean | `families/character/damage_chain/statuses.rs` (legacy entry) |
| K3004 | Cost Increase | `HAND_COST_INCREASE` | layered (to be verified) | `families/action_card/areas/hand_state.rs` |
| K3005 | Cost Reduction | `COST_REDUCTION` | layered | `families/character/damage_chain/statuses.rs` (legacy entry) |
| K3006 | Empowerment | `HAND_EMPOWERMENT` | boolean | `areas/hand_state.rs` |
| K3007 | Untunable | `HAND_UNTUNABLE` | boolean | `areas/hand_state.rs` |
| K3008 | Invalidation | `HAND_INVALIDATION` | boolean | `areas/hand_state.rs` |

- Enum `reactions::effect::HandCardStatus` (6 variants with `ALL` / `k_code` / `from_k_code`); bridge `hand_status_identity(HandCardStatus) -> &'static dyn StateIdentity` and the reverse `hand_status_of_identity` live in `damage_chain/statuses.rs` (Z13).
- Add / remove reuse `StateList` (boolean idempotent, layers add) and dispatch `StateAdded` / `StateRemoved`; `remove_card(entity)` clears a card's states when it leaves the hand.
- The four new identities (K3004/K3006/K3007/K3008) have **null descriptions → left empty** (D118 / 留空.md #10); their forms are symmetric / inferred (to be verified).

### 2.5 Pile (`zones/pile/`)

```text
PileState {
  entries: Vec<PileEntry>,        // position = index (counted from the top); PileEntry { entity, card }
  segments: Vec<Segment>,         // Fixed { start, len } | Random { pool, start, len }
  marks: StateList,               // position marks (D105 shared state list; pos = position)
  pending_marks: Vec<PendingMark> // D188/D189: unmaterialized "randomly attach a status" sources (by position list)
}
```

- **Position-keyed** (D93 / D94): a position is an index into `entries`; segments are contiguous ranges; a `Random` segment's `pool` is a same-source group id (no pool table), and segments with the same pool share their entries.
- **Marks follow positions** (D52 / D82): `marks` uses the shared `StateList` (D105); insertion / removal maintains positions.
- **Random status attachment is not materialized** (D188–D191): `add_pending_mark` records position lists only; it expands when drawn (`pending_marks` participates in the fold key).
- Drawing / folding lives in `pile/parse.rs` (this block's own selection list + dedup function, D91 / D92): `draw` / `draw_top` / `draw_by_card` / `draw_from_random` / `draw_many` return **`Vec<(DrawBranch, Fraction)>`** (branches + exact probabilities, no sampling).
- Other operations: `discard / discard_at / discard_random` (discard also maintains marks, D86), `put_bottom / put_bottom_many` (putting on the bottom keeps marks, D89), `insert_evenly / insert_evenly_with`, `split_random_segment`, `add_mark / add_mark_with_opposite / clear_mark / pick_unmarked_targets`.

### 2.6 Current cost (`areas/cost.rs`)

```text
CurrentCost { base: Vec<CostComponent>, deltas: Vec<CostDelta>, current: Vec<CostComponent> }
CurrentCost::{new, base, deltas, current, total, with_delta, with_deltas, with_increase, with_decrease}
```

- Current cost = base cost + increases / decreases replayed in order (`deltas` ordered and replayable).
- The computation **reuses** `resources::dice::apply_delta` (the single cost algorithm): an increase goes to the same class (specific element / same color / any; a zero-cost increase creates a same-color entry, D170 / D172 / D178); a decrease drains in order down to 0 (D169 / D170).
- A pure data field: no timings, no payment (payment belongs to the dice pool / arcane edict).

### 2.7 Arcane edict (`families/status/arcane_edict.rs` + `rules/ops/arcane.rs`)

```text
ArcaneEdict { available: bool, played: Nat }     // one per player (D264)
ArcanePlay { Allowed, AlreadyPlayed, NoEdict }
ARCANE_EDICT                                     // state identity (boolean; K311 text; no StatusDef / no card id)
```

- Rulebook "each player may use only one Arcane Legend card" + K311 "playable only while the edict exists; playing consumes it"; `can_play` checks the played count first, then the edict; `record_play` increments and consumes when allowed.
- The container is **held by the caller** (留空.md #68 / #98): normal `play_card_*` signatures stay unchanged; arcane cards go through `play_card_*_arcane`.
- There is **no status card row** for the arcane edict in the data → shared identity only, no fabricated `StatusDef`.

## 3. Public entry points

| Entry group | Representative symbols | Files |
|---|---|---|
| Definition / type | `ActionCardType`, `ActionCardDef::{new, id, card_type, name, description, tags, cost, has_cost, play_condition, check_play}` | `action_card/mod.rs` / `def.rs` |
| Support zone | `SupportZone::{new, entries, len, is_full, free_slots, value_of, support_duration_of, add_with_triggers, discard_with_triggers, tick_end_phase_with_triggers}`; `execute_support` | `areas/support.rs` |
| Hand | `HandState::{new, len, entries, contains, card_of, free_slots, has_space, add, discard, draw_opening}` | `zones/hand/mod.rs` |
| Hand-card states | `HandCardStates::{states_of, contains_state, layers, add_state_with_triggers, remove_state_with_triggers, remove_card}`; `hand_status_identity` | `areas/hand_state.rs` |
| Pile | `PileState::{new, from_fixed, from_random, entries, segments, marks, pending_marks, entry, position_of, add_mark, add_pending_mark, put_bottom, discard, insert_evenly, split_random_segment, draw, draw_top, draw_by_card, draw_many}` | `zones/pile/mod.rs` |
| Queries | `trait CardMeta`, `cards_in_initial_deck` / `cards_in_hand` / `cards_in_pile`, `card_matches` / `card_has_tag` / `is_discoverable` | `zones/query.rs` |
| Current cost / arcane | `CurrentCost::*`; `ArcaneEdict::{new, can_play, consume, record_play}` | `areas/cost.rs` / `families/status/arcane_edict.rs` |

## 4. Invariants and prohibitions

- **A support card is the action card itself**: moving to the support zone is a zone change, not a new card definition (plan §4.4.3).
- **Support cap 4**: when full, the `enumerate_select` branch must be used (never silently overwrite / discard the first entry).
- **Hand is unordered**: never assume `entries` order means anything; use the pile when order matters.
- **Pile position = index**; every insert / remove must maintain `marks` and `pending_marks` (D52 / D82 / D86 / D89).
- **Drawing never samples**: return branches + exact probabilities (`Fraction`); folding happens at draw time (D52 / D83 / D97 / D98).
- **Random status attachment is not materialized** (D188 / D190 / D191): record position lists, expand on draw, fold back afterwards.
- **Queries exclude three categories by default**: undiscoverable / scrapped / automaton cards (D101); an explicit type or tag filter disables the extra exclusion.
- **One cost algorithm only**: `CurrentCost` reuses `resources::dice::apply_delta`.
- **One Arcane Legend per player per game**: one `ArcaneEdict` per player; call `can_play` before playing (D264).

> [!IMPORTANT]
> A zone is a field (D42): hand / pile / support containers are owned by `PlayerDefs`; no zone numbers, no "entity → zone" table.
> Every operation is pure: takes `&`, returns a new value; failure = state unchanged + `None` / `false` / empty branches.

> [!CAUTION]
> Mutating `entries` directly bypasses caps, position marks and stats; always use the entry points listed in §3.

## 5. Basis (rulebook and D-numbers)

| Topic | Basis |
|---|---|
| Support cap 4 / choose one to discard when full / settle in entry order | Rulebook "Game Zones III"; 留空.md #67 / #93 |
| Hand cap 10 / only hand action cards may be played or tuned | Rulebook "Game Zones VI" |
| Opening hand 5, Arcane Legend guaranteed | Rulebook "Game Preparation" + D17 / D90 |
| Pile position marks / draw folding / discard and put-bottom semantics | D52 / D80 / D82 / D83 / D84 / D86 / D89 / D93 / D94 / D97 / D98 |
| Deferred expansion (do not materialize unobserved randomness) | D188 / D189 / D190 / D191 |
| Queries: `CardMeta` injection, three excluded categories, per-segment grouping | D20 / D101 |
| Current cost = base + increases/decreases; increase/decrease order | D11 / D168 / D169 / D170 / D172 / D178 |
| Play condition before payment | D217 |
| One arcane edict per player | Rulebook "Special Entry: Arcane Legend" + K311; D264; 留空.md #68 / #98 / #99 |
| Six hand-card state identities | D116; K3003–K3008; 留空.md #10 / #106 / #115 |

### 5.1 Documentation vs code mismatches (for review)

> [!NOTE]
> `结构.md` draws support / equipment / event under `families/action_card/types/`; that directory does not exist in code (type-level behaviour is in `rules/` + `flow/`), and carriers are split into `zones/` and `areas/` as on this page.

1. `结构.md`'s `types/support|equipment|event/` and the `tags/` sub-layer do not exist; tags live in top-level `src/tags/` (D53).
2. The arcane edict has no standalone `StatusDef` (no status card row in the data), only the `ARCANE_EDICT` shared identity + `ArcaneEdict` container.

## 6. Common misuse

> [!WARNING]
> The patterns below break cost / probability / position semantics, and most of them do not fail at the type level.

1. **Treating a support card as a new card**: the support entry's `card` is the action card id; do not create a "support definition".
2. **Discarding the first entry when full**: always expand the selection branches (`enumerate_select`), otherwise probabilities and queries are wrong.
3. **Encoding rules in hand order**: the hand is unordered; "first drawn, first played" is not a rule.
4. **Attaching marks to cards**: pile marks follow positions (D52 / D82); never store them on `PileEntry`.
5. **Re-implementing the cost algorithm in definitions**: use `apply_delta` only; payment uses `DicePool::pay`.
6. **Treating `can_afford` as paid**: it is a "possibly enough" upper bound; `pay` may still fail when folded groups are not expanded.
7. **Playing the arcane card before checking**: the order is hand check → arcane check → play condition (留空.md #99); a failure consumes nothing.
8. **Treating `with_duration(None)` as "no duration"**: the old API's None meant whole game; new code uses `SupportDuration::WholeGame` / `Round(n)` (Z14).

## 7. Tests

| File | Representative tests |
|---|---|
| `action_card/def.rs` | `check_play_binds_the_viewer_side`, `check_play_is_a_pure_read_only_function`, `cost_is_a_borrowed_static_slice_not_a_copy` |
| `areas/support.rs` | `full_zone_gives_one_branch_per_discard_candidate`, `full_zone_branches_dispatch_discard_then_enter`, `end_phase_duration_ticks_and_depleted_support_is_discarded`, `whole_game_duration_skips_tick_and_round_duration_still_ticks` |
| `areas/hand_state.rs` | `add_state_creates_entry_and_merges_by_state_list_rules`, `extra_hand_status_identities_have_names_forms_and_queries`, `remove_state_and_card` |
| `areas/cost.rs` | `increase_on_zero_cost_creates_same_color`, `decrease_drains_specific_then_same_color_then_any`, `deltas_are_replayable_and_ordered` |
| `zones/hand/mod.rs` | `add_fills_up_to_ten_then_rejects`, `opening_hand_draws_five_then_runs_out`, `opening_hand_prefers_arcane_cards` |
| `zones/pile/mod.rs` | `draw_many_unmarked_folds_to_combinations`, `draw_many_marks_fold_by_combination_d98`, `pending_marks_expand_when_drawn`, `states_follow_insert_and_discard` |
| `zones/query.rs` | `query_all_excludes_non_discoverable_three_tags`, `multi_segment_query_maps_segment_by_segment`, `filter_by_tag_matches_any_of_card_tags_by_pointer` |
| `families/status/arcane_edict.rs` | `fresh_container_allows_arcane_and_records_play`, `consumed_edict_blocks_arcane_with_no_edict` |

## 8. Pending and to be verified

- **Increase / decrease priority** (payment side): 留空.md #1 (code follows D168–D178, still to be measured).
- **Built-in tuning algorithm when no source die is specified**: D117 / 留空.md #9.
- **Missing descriptions for four hand-card states**: 留空.md #10 / #106.
- **Arcane edict**: container ownership and the order of check vs play condition: 留空.md #68 / #98 / #99.
- **Support duration**: tick timing (End Phase) and the production write path: 留空.md #67 / #93 / #105 / #116 / #117.
- **Current-cost table / `drawn_marks` materialization after the End-Phase draw**: 留空.md #45 / #46 / #90 / #122.
- **Support effect execution order deviating from S2.4**: 留空.md #94.
- **Elemental transmutation** and other action-card hooks: 留空.md #108 (dice roll wired, opening flow not).
- **Revive food**: 留空.md #109 / #119 (combined with satiety in [[定义层-Character-EN]] and `flow/revive.rs`).

---
Last verified: 2026-10-19 (code: `crates/definitions/src/families/action_card/areas/support.rs::SupportZone::add_with_triggers`)
