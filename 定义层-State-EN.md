# Definitions Layer: State

> [[定义层-State|中文]] · English

*Scope: the pure-data state of a match (`DefState` / `PlayerDefs`), the per-side zone tables, and the read-only terminal check.*

---

## 1. Responsibility

The `state` layer defines the **complete pure-data state of one match** (`DefState` = our `PlayerDefs` + the opponent's `PlayerDefs` + round counter + first player) and exposes a **read-only** terminal check. Every flow (`flow/*`) takes `&DefState` and returns a **new** `DefState`; the input is never mutated.

## 2. Key concepts and types

### 2.1 Root state `DefState`

File: `crates/definitions/src/state/def_state.rs`. All fields are private and read-only.

| Field | Type | Meaning |
|---|---|---|
| `me` / `opp` | `PlayerDefs` | Two named player instances (D34: no side indexes) |
| `round` | `Nat` | Round counter; `0` = first round has not started, +1 at each round start, capped by `ROUND_LIMIT` |
| `first_player` | `Option<Perspective>` | First player of this round (D260); `None` = not decided, not a default of our side |

`Perspective` lives in `crates/definitions/src/base/perspective.rs` (D260: state must not depend on keywords); the old path `keywords::target::Perspective` is still re-exported.

### 2.2 All zones of a player `PlayerDefs`

File: `crates/definitions/src/state/player.rs`. Fields are private and exposed via read-only pointers (D183); they map to the rulebook's Game Zones.

| Zone / table | Type (file) | Notes |
|---|---|---|
| Dice pool | `DicePool` (`resources/dice/mod.rs`) | Pure counters, cap 16 (D47/D48) |
| Hand | `HandState` (`families/action_card/zones/hand/mod.rs`) | Cap 10; opening hand 5 (D90) |
| Pile | `PileState` (`families/action_card/zones/pile/mod.rs`) | Position-keyed + segments + shared state list + pending random marks (D93/D105/D188) |
| Hand-card states | `HandCardStates` (`families/action_card/areas/hand_state.rs`) | Cost reduction / Empowerment / Untunable / Invalidation, etc. (Z13) |
| Current cost per hand card | `HandCosts` (`state/player.rs`) | Entity id -> `CurrentCost`; base cost from the upper layer, deltas stacked (D170/D172/D178) |
| Character zone | `CharacterZone` (`families/character/zones/field.rs`) | 3 slots + active pointer; slot order preserved after a character leaves |
| Combat status zone | `CombatStatusZone` (`families/character/zones/combat_status.rs`) | Attached to the active character; transfers on switch |
| Per-character equipment zone | `Vec<EquipmentZone>` (`families/character/zones/equipment.rs`) | One instance per character |
| Summon zone | `SummonZone` (`families/summon/zones/mod.rs`) | Cap 4, same-name merge, usages |
| Support zone | `SupportZone` (`families/action_card/areas/support.rs`) | Cap 4; support cards may carry `SupportDuration` (Z14) |
| Per-round skill usage counters | `SkillUses` (`families/character/skill_flow/usage.rs`) | `reset_round` at round start |
| Plunging-attack mark | `PlungingMark` (`families/character/skill_flow/attack_form.rs`) | One per side; set after a switch, cleared at combat-action end / round boundary (D261 / S8.10) |
| Defeat zone | `Vec<CharacterSlot>` (this file) | Internal record: identity + post-cleanup state for revive; not a rulebook-visible zone (留空 #75) |

Accessors: `dice()/hand()/pile()/costs()/cost_of()/characters()/combat_status()/equipment()/equipment_of()/summons()/supports()/hand_states()/skill_uses()/plunging()/defeated()/defeated_character()`; all derivations are `with_*`. The only mutable entry point, `pub(crate) parts_mut`, is reserved for `state::flows`.

### 2.3 Terminal check `Outcome`

File: `crates/definitions/src/state/terminal.rs`. Order: `round == 0` -> `Ongoing`; both character zones empty -> `BothLose`; exactly one side empty -> the other side wins; both sides have characters and `round >= 15` -> `RoundLimit` (both lose); otherwise `Ongoing`.

| Result | Meaning |
|---|---|
| `Ongoing` | The match continues (round 1 not started / both sides have characters below the limit) |
| `MeWins` / `OppWins` | One character zone is empty; the other side wins (S1.4) |
| `RoundLimit` | Start of round 15 with no winner: both lose (S7.7) |
| `BothLose` | Both character zones empty at a step boundary: both lose, not a draw (D267/D268) |

> [!IMPORTANT]
> Wipe-out is judged by "character zone is empty", not by "number of characters with HP > 0".
> HP 0 without defeat cleanup still yields `Ongoing` (S7.3 / S7.4).
> Judgement happens only at step boundaries; no early termination inside a step (D204 / D267).

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `DefState::{new, from_players, me, opp, round, with_round, first_player, with_first_player, with_me, with_opp}` | `state/def_state.rs` | Root-state construction / read-only access / pure derivations |
| `terminal(state) -> Outcome`, `at_round_limit(round)`, `next_round(round)`, `Outcome::is_terminal` | `state/terminal.rs` | Read-only terminal check; `next_round` clamped at 15 |
| `PlayerDefs::with_synced_hand_costs(base_cost)` | `state/player.rs` | Hand-cost table sync (F10) |
| `PlayerDefs::{with_skill_uses_reset, with_plunging, with_plunging_after_combat_action, with_plunging_cleared_round}` | `state/player.rs` | Round / plunging-mark derivations |
| `DefRules` (`feature = "rules"`) | `state/terminal.rs` | Engine adapter: `Outcome` -> `GameResult`, `to_move` reads `first_player` |

```rust
pub const ROUND_LIMIT: Nat = Nat::new(15);          // S7.7
pub fn terminal(state: &DefState) -> Outcome;       // read-only
pub fn at_round_limit(round: Nat) -> bool;
pub fn next_round(round: Nat) -> Nat;               // +1, clamped at 15
pub enum Outcome { Ongoing, MeWins, OppWins, RoundLimit, BothLose }
```

## 4. Invariants and prohibitions

> [!IMPORTANT]
> All constructors / derivations take `&self` or `self` and return a new value; `DefState` has no public mutable entry point (D183).
> The two sides are two named instances; no player index / side id parameters (D29 / D34).
> The only place that advances `round` is `state::flows::round_begin::begin_round` (`next_round`, clamped at 15).

> [!WARNING]
> Do not judge "wiped out" before defeat cleanup: HP 0 is not a defeat.
> Do not treat `defeated` as the rulebook's defeat zone; it dispatches no timings and takes no part in settlement (留空 #75).
> Do not add a special-case branch for "both sides wiped simultaneously"; it follows from step-boundary judgement (D267/D268).

> [!CAUTION]
> Do not compute damage taken / rankings from the fixed Max HP in card definitions.
> The only runtime actual value is `CharacterState::max_hp` (D238); `DefeatHpReset.definition` is the definition value used for the defeat reset.

## 5. Basis (rulebook and D numbers)

| Rule / decision | Landing point |
|---|---|
| S1.4 victory condition | `MeWins` / `OppWins` of `terminal` |
| S7.3 defeat (only after settlement completes) | HP 0 does not immediately lose; only `state::flows::defeat` cleanup counts |
| S7.4 saved from defeat | character still in the character zone -> `Ongoing` |
| S7.7 round limit (start of round 15, both lose) | `ROUND_LIMIT` / `RoundLimit` / `next_round` clamp |
| Game zones I–VI (characters / hand / support / summons / pile / elemental dice) | `PlayerDefs` zone fields |
| D34 / D42 two named instances, no zone registry | `me/opp` fields |
| D182 / D183 zones own their data + read-only pointers | private fields + `&T` accessors |
| D204 a step is the atomic unit | terminal check only at step boundaries |
| D238 Max HP definition / actual value | `DefeatHpReset`, `CharacterState::max_hp` |
| D255 the terminal check is read-only in flow | thin `flow::game_end::settlement_outcome` |
| D260 first player stored in `DefState`, `Perspective` moved to base | `first_player` field |
| D261 a switch arms the plunging mark | `PlayerDefs::plunging` + `state::flows::switch` |
| D267 / D268 / D269 double loss = `BothLose` | `Outcome::BothLose` + engine `GameResult::BothLose` |
| D270 round-7 wrap-up | this page matches the 1130-test baseline |

## 6. Common misuse

> [!WARNING]
> Judging a wipe-out with `slots().iter().filter(hp > 0).count()`; use `characters().is_empty()` instead.
> Calling `terminal` in the middle of damage settlement (inside a step) and ending early; judge only at step boundaries (D204 / D267).
> Deciding the winner from whether `defeated()` is empty; the revive window only exists after settlement and the rulebook does not define a pre-terminal defeat-zone check (留空 #41/#65).

- Computing damage taken / lowest HP with `CharacterDef::max_hp`: the runtime `CharacterState::max_hp` is mandatory.
- Assuming `first_player` defaults to our side: when undecided, `ME` in `to_move` is only a placeholder.
- Calling `with_round(r)` directly to bypass `begin_round`, or letting `next_round` grow past 15.

## 7. Tests

- `state/terminal.rs`: `both_sides_wiped_at_the_step_boundary_means_both_lose`, `step_is_atomic_so_the_mid_step_single_side_state_is_not_judged`, `same_step_enemy_damage_plus_self_damage_ends_in_both_lose`, `fifteenth_round_start_is_the_round_limit`, `defeat_takes_precedence_over_the_round_limit`, `hp_zero_is_not_a_loss_until_the_defeat_settlement_completes`, `next_round_counts_up_and_stops_at_the_limit`, `engine_adapter_maps_outcomes_to_game_results`, `engine_to_move_follows_the_first_player`.
- `state/flows/round_begin.rs`: `begin_round_advances_the_round_counter`, `begin_round_stops_at_the_round_limit_and_terminal_judges_it`, `begin_round_clears_the_plunging_marks_on_both_sides`.
- `flow/game_end.rs`: `settlement_outcome_reads_the_state_without_changing_it`, `unstarted_or_ongoing_games_are_not_terminal`.
- `state/flows/defeat.rs` / `revive.rs`: see [[定义层-State-Flows-EN]].

## 8. Pending integration and to-be-verified

> [!NOTE]
> The rulebook does not define the first player (留空 #33 / #59) or the End Phase "first player" convention (留空 #34);
> currently `first_player` is supplied externally and the End Phase uses this round's first player.

- Whether the terminal check should inspect the defeat zone for revivable characters: the rulebook does not say and the code does not check (留空 #41/#65).
- Whether a revived character becomes active / which timings are dispatched (留空 #73); whether Max-HP growth is restored (留空 #74).
- The "defeat zone" is not a rulebook-visible zone, only an internal record (留空 #75).
- The defeat-cleanup injection point `DefeatCleanup` only covers `use_skill_*` / `play_card_*`; the End Phase branch is not injected yet (留空 §22 #122).

---

Last verified: 2026-10-19 (code: `crates/definitions/src/state/def_state.rs`:DefState; `crates/definitions/src/state/terminal.rs`:terminal)
