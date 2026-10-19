# Definitions Layer: State Flows

> [[定义层-State-Flows|中文]] · English

*Scope: the `state/flows/*` zone-flow pure functions (game setup / switch / defeat / revive / End Phase / round start / plunging-mark clearing).*

---

## 1. Responsibility

`state/flows/*` is the **zone-flow pure-function layer**: it expresses "game setup / switch / defeat / revive / End Phase / round start / plunging-mark clearing" as zone-level operations returning "`&DefState` -> new `DefState` + dispatched pending items". This layer only edits zones and dispatches (D186); it does **not execute** triggered effects and does **not** judge the terminal state.

## 2. Key concepts and types

| File | Responsibility | Key types |
|---|---|---|
| `crates/definitions/src/state/flows/opening.rs` | Game setup: opening hand of 5, mulligan, choose starting character | `PregameHooks`, `PregameChoices` |
| `state/flows/switch.rs` | Switch character / replacement after a defeat + combat-status transfer | `SwitchOutcome` |
| `state/flows/defeat.rs` | Defeat cleanup (leave character zone, discard equipment, clear states / Energy, reset Max HP, record in defeat zone) | `DefeatHpReset`, `DefeatOutcome` |
| `state/flows/revive.rs` | Revive: defeat zone -> character zone, HP reset | `ReviveOutcome` |
| `state/flows/end_phase.rs` | End Phase tick: combat-status / summon duration and usages, clear Satiated | `EndPhasePending`, `EndPhaseOutcome` |
| `state/flows/round_begin.rs` | Round start: round +1, reset per-round counters, clear plunging marks | — |
| `state/flows/plunging.rs` | Combat-action end: clear that side's plunging-attack mark | — |

Shared conventions: pure functions (input unchanged, clone then edit private zones); dispatch only, do not execute (D186); paired entries `*_me` / `*_opp` with no side parameter (D34).

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `draw_opening_hands` / `mulligan` / `choose_first_characters` / `pregame` | `state/flows/opening.rs` | Draw 5 (Arcane first) -> mulligan -> choose starting characters; branches + exact probabilities (D190) |
| `switch_me` / `switch_opp` / `choose_active_after_defeat_me/opp` | `state/flows/switch.rs` | Character-zone switch -> combat-status transfer; no dice; replacement only dispatches `SwitchIn + ActiveChanged` |
| `defeat_me` / `defeat_opp` | `state/flows/defeat.rs` | Defeat cleanup; needs a per-character `DefeatHpReset{definition, growth}` |
| `revive_me` / `revive_opp` | `state/flows/revive.rs` | Defeat zone -> character zone; HP reset; dispatches `Entered` |
| `end_phase_me_first` / `end_phase_opp_first` | `state/flows/end_phase.rs` | Combat-status / summon ticks; clear Satiated; dispatch only |
| `begin_round` / `battle_action_end_me/opp` | `state/flows/round_begin.rs`, `plunging.rs` | Advance the round / clear the plunging mark |

```rust
pub struct PregameHooks<'a> {
    pub arcane: &'a dyn Fn(CardId) -> bool,        // is the card "Arcane" (drawn first)
    pub base_cost: &'a dyn Fn(CardId) -> Vec<CostComponent>, // base cost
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

**Order**: `switch_*` first switches the character zone (`SwitchOut` -> `SwitchIn` -> `ActiveChanged`), then transfers combat status (`Transferred`); `defeat_*` leaves the character zone (`Left`) -> discards equipment (`Discarded`) -> clears states / attachments / Energy (Satiated via `clear_on_defeat`) -> resets Max HP (D238) -> records in the defeat zone; `revive_*` resets HP -> `add_with_triggers` (`Entered`) -> removes from the defeat zone.

`end_phase_*` only performs ticks: combat-status / summon duration and usages -1, discard when depleted, clear Satiated on both sides; `me_first` / `opp_first` only change the dispatch order. Support-card duration ticking lives in `flow::turn::tick_support_side` (Z6).

## 4. Invariants and prohibitions

> [!IMPORTANT]
> The input `&DefState` is not changed by a single byte; every failure is `None` / `Err` with the state unchanged.
> Zone flows do not execute `*Pending` (D186); the caller must execute / insert at step boundaries, in the order defined by `flow::pending`.
> Defeat cleanup must happen after settlement completes (S7.3); when HP is 0 without cleanup, `terminal` still returns `Ongoing`.

> [!WARNING]
> The switch flow does not pay dice, the defeat flow does not choose a replacement, and the revive flow does not check the count / apply Satiated.
> Those belong to `flow::switch_character` / `flow::turn::choose_*` / `flow::revive` / `flow::play_card_*_food` respectively.
> Defeat / revive do not change the rule semantics of the defeat zone: `defeated` is an internal record and dispatches no timings (留空 #75).

## 5. Basis (rulebook and D numbers)

| Rule / decision | Landing point |
|---|---|
| Rulebook, game setup (opening 5, mulligan, choose starting characters) | `opening.rs` |
| S8.1 / S2.4 End Phase (duration -1, discard when depleted) | `end_phase.rs` + `flow::turn` |
| S7.3 defeat (discard equipment / states, clear Energy) | `defeat.rs` |
| Game zone I(5) replacement after the active character is defeated | `switch::choose_active_after_defeat_*` |
| Special keyword "Food" Satiated: cleared at round end or on defeat | `end_phase.rs` + `defeat.rs` |
| S8.10 plunging-attack mark after a switch | `switch.rs` + `plunging.rs` |
| D34 / D35 paired entry points | all `*_me/*_opp` |
| D121 / D133 payment belongs to the thing being spent | no dice in the switch flow |
| D186 dispatch only orders, does not execute | all `*Pending` |
| D190 branches + exact probability | `opening` draw / mulligan |
| D193 defeat cleanup belongs to the character block | `defeat.rs` |
| D238 Max HP definition / actual value | `DefeatHpReset` / `DefeatOutcome::reset_growth` |
| D255 cleanup order (settle -> clean up -> terminal) | `revive/defeat` used by the flow injection point |
| D261 a switch arms the plunging mark | `flow::switch_character` returns `plunging` |
| D262 End Phase: effects first, then draw | `flow::turn::turn_end` |

## 6. Common misuse

> [!WARNING]
> Deducting 1 die inside `switch_me`; dice payment belongs to `flow::switch_character`.
> Forgetting replacement after a defeat: `defeat_*` only removes the character and clears the active pointer; call `choose_active_after_defeat_*`.
> Looking for support-card duration decrement in `end_phase.rs`; it is in the flow::turn support tick (Z6).

- Pre-checking "is the character zone full" before `revive_*` and reusing the result: the zone layer returns `None`; use `rules::ops::food::can_revive` for the count.
- Expecting revive to restore equipment / states / Energy / Max-HP growth: it does not (留空 #73/#74).
- Writing `first_player` in `opening`: the first player of round 1 must be decided externally (留空 #33/#59).

## 7. Tests

- `state/flows/opening.rs`: `pregame_draws_five_and_chooses_first_character`, `opening_hand_prefers_arcane_card_on_top`, `mulligan_swaps_cards_and_returns_them_to_the_pile`, `mulligan_with_nothing_to_swap_changes_nothing`, `choose_first_accepts_current_active_but_rejects_unknown_character`, `pregame_fails_as_a_whole_when_first_character_is_illegal`, `opening_keeps_both_sides_independent`.
- `state/flows/switch.rs`: `switch_changes_active_transfers_status_and_keeps_slot_order`, `switch_without_combat_status_dispatches_nothing`, `switch_rejects_unknown_or_same_or_no_active`, `opp_switch_does_not_touch_me`, `choose_active_after_defeat_dispatches_in_and_changed_only`.
- `state/flows/defeat.rs`: `defeat_removes_character_discards_equipment_and_clears_energy`, `defeat_rejects_character_not_in_zone`, `defeat_opp_does_not_touch_me`, `defeat_resets_actual_max_hp_to_definition_and_keeps_other_growth`, `defeat_clamps_current_hp_to_the_reset_max_hp`, `defeat_clears_satiated_of_the_defeated_character_and_keeps_others`.
- `state/flows/revive.rs`: `revive_returns_the_character_and_terminal_stops_judging_loss`, `revive_rejects_a_character_that_is_not_in_the_defeat_zone`, `revive_does_not_restore_discarded_equipment_or_cleared_state`, `revive_opp_does_not_touch_me`.
- `state/flows/end_phase.rs`: `end_phase_ticks_durations_and_usages_and_discards_when_depleted`, `end_phase_without_statuses_or_summons_dispatches_nothing`, `first_player_order_changes_only_the_dispatch_order_not_the_state`, `end_phase_clears_satiated_on_both_sides_and_keeps_other_character_states`.
- `state/flows/round_begin.rs`: `begin_round_clears_usage_and_keeps_limits_and_other_zones`, `begin_round_advances_the_round_counter`, `begin_round_stops_at_the_round_limit_and_terminal_judges_it`, `begin_round_clears_the_plunging_marks_on_both_sides`, `begin_round_resets_both_sides_independently`.
- `state/flows/plunging.rs`: `battle_action_end_clears_only_the_side_that_acted`, `battle_action_end_is_a_noop_without_a_mark`.

## 8. Pending integration and to-be-verified

> [!NOTE]
> The old 留空 #76 (revive wiring not done) and #77 (plunging-mark flow end-to-end not done) are complete; see [[定义层-Flow-EN]].

- First-player decision for round 1: 留空 #33 / #59; `opening.rs` does not write `first_player`.
- Whether the End Phase "first player" is this round's first player or the one who just declared: 留空 #34 (currently stored separately).
- Timing of the support-card duration decrement: 留空 #67 / #93 (currently done in the End Phase; already wired).
- Whether replacement after a defeat counts as a "switch character" action: `switch.rs` pending review.
- Whether combat statuses are discarded when a character is defeated: `defeat.rs` implements "do not discard; transfer on replacement", to be verified.
- Whether a revived character becomes active / dispatches `Entered` / restores Max-HP growth: 留空 #73 / #74.
- The defeat zone is not a rulebook-visible zone: 留空 #75.
- A formal `StatusDef` for Food Satiated and deduplicating Petrified / Stun: 留空 #79.

---

Last verified: 2026-10-19 (code: `crates/definitions/src/state/flows/`; `crates/definitions/src/state/player.rs`:PlayerDefs)
