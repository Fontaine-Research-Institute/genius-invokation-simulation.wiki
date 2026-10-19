# Definitions Layer: Flow

> [[定义层-Flow|中文]] · English

*Scope: the `flow/*` end-to-end flows (skill use / card play / turns / terminal / injection points / revive / technique / transmutation), including ordering, branches and pending semantics.*

---

## 1. Responsibility

`flow/*` is the **end-to-end flow layer**: it runs an entry request (use a skill / play a card / a turn phase / revive / technique, …) on a `&DefState` through "validate -> pay -> dispatch / execute -> one-step effect -> step-end flush -> step-boundary insertion -> defeat cleanup -> terminal judgement", returning **branches + exact probabilities + pending items + terminal outcome**. This layer neither owns a persistent recorder nor advances the right to act on behalf of the caller.

## 2. Key concepts and types

| File | Responsibility |
|---|---|
| `crates/definitions/src/flow/skill_use.rs` | Skill use (`use_skill_me/opp`; legacy `SkillEffectPlan` / new `Step` effect-body paths) |
| `flow/play_card.rs` | Action-card play (normal / with timing / Food / Arcane) |
| `flow/turn.rs` | Turn flow: round start, roll / reroll, phase broadcasts, declare end, End Phase, next round |
| `flow/game_end.rs` | Thin terminal entry (`settlement_outcome` / `is_terminal`) |
| `flow/hooks.rs` | Injection points: `DefeatCleanup` (D255) and `DrawHooks` (F10 / D188) |
| `flow/revive.rs` | L2 revive end-to-end (count check + revive + counter update) |
| `flow/technique.rs` | L4 technique end-to-end (check / pay card-face cost / Combat Action / always-empty SkillUsed) |
| `flow/elemental_transmutation.rs` | L9 Elemental Transmutation: roll-phase 2+2 conversion, opening conversion |
| `flow/pending.rs` | Unified pending items `FlowPending` / `PendingSet` + dispatch executor |
| `flow/recorded.rs` / `record.rs` | Recorder paths (`use_skill_*_recorded`, `play_card_*_recorded`; `FlowRecord`) |
| `flow/switch_character.rs` / `tuning.rs` | Switch character / Elemental Tuning (payment in flow; zone operations in state/flows) |

### 2.1 Branches and pending items

| Concept | Convention |
|---|---|
| Branches (D190) | Every entry returns `Vec<Branch>`; each branch carries `state` + `probability: Fraction` (exact fraction, no sampling); deterministic entries expose `single()` |
| Pending (D186) | Dispatch only orders; each zone's `*Pending` is normalized into `FlowPending` / `PendingSet` (`me` / `opp`) |
| Executor | `execute_pending(&DefState, &PendingSet) -> DefState` / `execute_pending_mut`; only routes by type to the matching `execute_*` |
| Who executes | What an entry already executed is labelled "executed, kept for observation"; only the returned `pending` must be executed / inserted by the caller at step boundaries (D196 / D204) |

### 2.2 Injection points `flow/hooks.rs`

| Type / function | File | Notes |
|---|---|---|
| `DefeatCleanup = fn(&DefState, Perspective) -> (DefState, PendingSet)` | `flow/hooks.rs` | Cleanup callback for the D255 order "settle -> clean up -> terminal"; the upper layer injects the real implementation, and the default `NO_DEFEAT_CLEANUP` changes nothing |
| `apply_defeat_cleanup(state, cleanup, &mut pending)` | `flow/hooks.rs` | Runs me first, then opp; merges cleanup-dispatched pending into `pending` |
| `DrawHooks { base_cost: Option<&dyn Fn(CardId) -> Vec<CostComponent>> }` | `flow/hooks.rs` | F10 hand-cost table + D188 `drawn_marks` materialization |
| `apply_draw_branch(player, &DrawBranch, hooks)` | `flow/hooks.rs` | Land hand / pile -> sync costs (when `base_cost` present) -> materialize `drawn_marks` into the hand-card state table (empty registry; no state triggers dispatched) |

### 2.3 Main env structs (borrowed, not owned)

| Env | File | Key fields |
|---|---|---|
| `SkillFlowEnv` | `flow/skill_use.rs` | `triggers: SkillTriggerBook`, `keyword_triggers: TriggerBook`, `defeat_cleanup`, `allow`, `rules`, `reaction_registry`, `reaction_triggers`, `mastery`, `increases`, `effect_context`, `alloc`, `policy`, `energy_gain_bonus`, `same_color` |
| `PlayCardEnv` | `flow/play_card.rs` | `triggers: PlayTriggerBook`, `support_triggers`, `equipment_triggers`, `keywords: Option<KeywordEnv>`, `defeat_cleanup` |
| `TurnEnv` | `flow/turn.rs` | `triggers` (single phase-broadcast table), `combat_status`, `summons`, `supports`, `draw: DrawHooks` |

## 3. Public entry points

### 3.1 Skill use `flow/skill_use.rs`

| Entry | Notes |
|---|---|
| `use_skill_me` / `use_skill_opp` | Reads the user's root-state `PlayerDefs::plunging`; takes `settlement: &mut SkillFrames` (= alias of `families::character::skill_flow::timing::CharacterFrames`) |
| `use_skill_me_with_plunging` / `use_skill_opp_with_plunging` | Passes `PlungingMark` explicitly (D256) |
| `SkillUseRequest { skill, prepared, effect }` | `effect: SkillEffectBody::Plan(...)` legacy path / `Step(&Step)` new path |

**Internal order**: take both active characters (the legacy damage plan requires an enemy active character, otherwise `NoTargetCharacter`) -> `can_use` inside `skill_flow::use_skill_with_plunging` -> dispatch before -> pay (dice / Energy) -> gain Energy -> dispatch after -> record usage count -> effect body (legacy `Plan` uses damage_chain; new `Step` uses `execute_step_*`) -> new path step-end flush -> per branch: `battle_action_end_*` clears the user's plunging mark -> `apply_defeat_cleanup` -> `settlement_outcome` -> "After skill" dispatch only, no execution (legacy-path reactions go into the branch `pending`; the new path has already flushed and keeps it empty).

### 3.2 Card play `flow/play_card.rs`

| Entry | Notes |
|---|---|
| `play_card_me` / `play_card_opp` | Normal entries; Fast Action by default |
| `play_card_me_with_timing` / `play_card_opp_with_timing` | Action timing from `has_combat_action_tag` (D263 / S8.8) |
| `play_card_me_food` / `play_card_opp_food` (+`_with_timing`) | Food: normal Food (character zone) or revive Food (defeat zone); returns `FoodPlayOutcome { play, revived_this_round }` |
| `play_card_me_arcane` / `play_card_opp_arcane` (+`_with_timing`) | Arcane: pre-check `ArcaneEdict::can_play`; on success `record_play`; returns `ArcanePlayOutcome { play, edict }` |

**Normal play order**: action timing (`timing_of_card_play`) -> hand check -> play condition `play_condition` (D217; before cost and before "Before play") -> "Before play" dispatch and execution -> pay + leave hand + placement (support / equipment / event) -> event-card one-step effect body -> step-end flush -> Satiated (Food) -> `apply_defeat_cleanup` -> `settlement_outcome` -> "After play" dispatch only (`PlayCardOutcome::after`, executed by the caller).

**Placement**: `CardPlacement::Support { value, duration }` (Z6) / `Equipment { character, slot, required_weapon, character_equip }` / `Event { effect: Option<&Step> }`. Every failure leaves the input unchanged; errors are in `PlayCardError` (`NotInHand` / `NotEnoughDice` / `CannotEquip` / `PlacementMismatch` / `MissingKeywordEnv` / `ConditionNotMet` / `ArcaneNotPlayable` / `FoodTargetNotAllowed` / `FoodReviveNotAllowed`).

### 3.3 Turn flow `flow/turn.rs`

| Entry | Notes |
|---|---|
| `round_begin` / `begin_next_round` | Round start: round +1, reset counters, dispatch RoundBegin, terminal check |
| `roll_phase` / `roll_me/opp` / `reroll_me/opp` | Roll / reroll: expanded into branches + exact probabilities (D190) |
| `roll_me/opp_with_transmutation` | Elemental Transmutation switch: `None` behaves exactly as before; `Some` = 2+2 fixed among 8 dice |
| `action_phase_start` / `action_phase_end` | Phase broadcasts (dispatch only) |
| `declare_round_end_me/opp` / `RoundEndState` | Declare round end; after both declare, write `first_player` and enter the End Phase (S3.6) |
| `end_phase_me_first/opp_first` / `end_phase_by_first_player` / `round_end` | End Phase (S2.4 / D262) |

`TurnEndOutcome { branches, end_phase, pending, support_me, support_opp }`; each branch is `TurnEndBranch { state, probability, outcome }`.

**Internal order of `end_phase_*` (D262)**: combat-status / summon tick -> execute End-Phase-triggered effects (all of the first-player side -> the other side; within a side by S7.5 source kind -> entry order; `end_phase` / `pending` are already executed and kept for observation) -> support-zone duration tick (Z6; `support_me/opp` not executed) -> both sides draw 2 (branches cross-multiplied + `fold_states`; goes through `apply_draw_branch`) -> each branch carries a terminal judgement.

### 3.4 Terminal / revive / technique / transmutation

| Entry | File | Notes |
|---|---|---|
| `settlement_outcome(state)` / `is_terminal(state)` | `flow/game_end.rs` | Thin entry over `state::terminal::terminal`; call after settlement + cleanup |
| `revive_me/opp(state, env, card, character, hp)` | `flow/revive.rs` | `ReviveEnv { characters, revived_this_round }`; errors `NoReviveLeft` / `NotRevivable` / `CharacterZoneFull` |
| `use_technique_me/opp(state, env, request)` | `flow/technique.rs` | `TechniqueEnv { skill_triggers }`, `TechniqueRequest { who, cost, same_color, target }`; returns a Combat Action + always-empty `skill_used` |
| `transmute_roll_phase_me/opp` / `transmute_opening_me/opp` | `flow/elemental_transmutation.rs` | Roll-phase 2+2 / round-1 opening conversion; the direct hook only converts 4 dice in the pool |
| `fold_states(branches)` | `flow/mod.rs` | Folds equal states, adding probabilities (D191) |

## 4. Invariants and prohibitions

> [!IMPORTANT]
> Pure functions: the input `&DefState` is unchanged; on `Err` or zero branches the state is unchanged.
> Every random point expands into branches + exact `Fraction`, never sampling; branch probabilities must sum to 1.
> A step is the atomic unit (D204): no insertion inside a step; flow flushes / inserts only at step end / step boundary.

> [!WARNING]
> `before` (skill / before play) has already been executed by flow; `PlayCardOutcome::after`, `support_me/opp` and branch `pending` are not executed.
> `TurnEndOutcome::end_phase` / `pending` are already executed in order; do not execute them again.
> Advancing the right to act is not flow's job: `timing` only reports the timing; it does not switch the acting side.

## 5. Basis (rulebook and D numbers)

| Rule / decision | Landing point |
|---|---|
| S3.1 actions (Fast / Combat) + S8.8 Combat Action (Action Card) | `play_card_*_with_timing` / `timing_of_card_play` (D263) |
| S2.4 End Phase "1 effects -> 2 draw" | `turn::turn_end` (D262) |
| S7.5 settlement order (current player -> source kind -> entry order) | dispatch ordering in `skill_use` / `play_card` / `turn` |
| S8.10 Plunging Attack | `use_skill_*_with_plunging` + `battle_action_end_*` (D256 / D261) |
| S8.1 Food (Satiated / one revive per round) | `play_card_*_food` + `flow::revive` (L1 / L2) |
| K58 Technique (Combat Action, no SkillUsed dispatch, damage not dealt by the character) | `flow::technique` (L4) |
| Z12 / K311 Arcane (one per player / edict consumption) | `play_card_*_arcane` (D264) |
| Z6 support-card duration | `CardPlacement::Support{duration}` + support tick |
| L9 Elemental Transmutation | `roll_*_with_transmutation` + `flow::elemental_transmutation` |
| D186 dispatch only orders, does not execute | `pending.rs` + the per-entry documentation |
| D190 / D191 observation expansion + folding | branches + `fold_states` |
| D196 insertion-based settlement (not a stack) | `timeline::Resolution` / `SkillFrames` / `ReactionFrames` |
| D204 / D208 step atomicity, Repeat in the same step | `execute_step_*` / `execute_steps_*` |
| D225 / D227 flow recording | `FlowRecord` + `flow/recorded.rs` |
| D255 settle -> clean up -> terminal | `DefeatCleanup` injection |
| D267 / D268 double loss | `settlement_outcome` -> `Outcome::BothLose` |
| D270 round-7 wrap-up | this page matches the 1130-test baseline |

## 6. Common misuse

> [!WARNING]
> Executing `SkillOutcome::before` / `PlayCardOutcome::before` again; they are already executed and kept only for observation / recording.
> Manually calling insert / execute_pending inside a step executor; insertion only happens at step boundaries (D204).
> Sending Arcane cards through the normal `play_card_me`; the normal entry does no edict check / accounting (Z12 has dedicated entries).

> [!TIP]
> Defeat cleanup before terminal: inject a real implementation via `SkillFlowEnv::defeat_cleanup` / `PlayCardEnv::defeat_cleanup` (default no-op).
> Correct cost table after drawing: inject `TurnEnv::draw = DrawHooks::with_base_cost(...)` for the End Phase; opening draws in `state/flows/opening` already include `base_cost`.

- Playing a Food card without `FoodReviveEnv` while expecting a target in the defeat zone: you will get `FoodTargetNotAllowed`.
- Treating `TechniqueOutcome::skill_used` as dispatchable: it is always empty (K58).
- Using `transmute_roll_phase_*` instead of `roll_*_with_transmutation`: the direct hook only converts 4 dice and does not generate 8-die branches.

## 7. Tests

- `flow/skill_use.rs`: `skill_end_to_end_pays_damages_and_runs_reaction`, `skill_fails_without_enough_dice_and_changes_nothing`, `skill_pays_energy_for_burst_style_effects`, `skill_damage_goes_through_shield_and_reduction`, `after_skill_pending_is_inserted_at_the_current_settlement_position`, `before_skill_pending_is_dispatched_and_executed_before_the_effect_body`, `passive_skill_cannot_be_used_and_changes_nothing`, `damage_plan_without_enemy_active_character_is_rejected`, `opp_entry_uses_the_same_pipeline_and_binds_sides_correctly`, `step_effect_body_matches_the_plan_path_on_the_same_damage`, `step_pending_is_flushed_at_the_step_boundary_before_the_after_insertion`, `after_skill_triggers_follow_current_player_first_*`, `plunging_mark_turns_the_next_normal_attack_into_plunging_and_is_cleared`, `use_skill_reads_the_plunging_mark_from_state_and_clears_it_after_the_action`, `defeat_cleanup_runs_before_the_terminal_judgement`, `skill_branch_outcome_waits_for_defeat_cleanup`.
- `flow/play_card.rs`: `support_card_goes_to_the_support_zone_and_pays_dice`, `full_support_zone_returns_one_branch_per_discard_choice`, `equipment_card_goes_to_the_equipment_zone_of_the_target_character`, `event_card_step_effect_runs_at_the_step_boundary`, `before_play_pending_is_executed_and_after_pending_is_returned`, `condition_is_checked_before_the_cost_check`, `play_card_triggers_follow_current_player_first_with_two_registries`, `card_play_timing_is_fast_unless_the_card_has_the_combat_action_rule`, `arcane_play_consumes_the_edict_and_rejects_the_second_play`, `food_play_marks_the_target_satiated`, `revive_food_puts_the_target_back_and_marks_it_satiated`, `defeat_cleanup_runs_before_the_terminal_judgement`.
- `flow/turn.rs`: `round_begin_resets_skill_uses_and_dispatches_the_broadcast`, `roll_me_returns_eight_dice_branches_with_probability_one`, `reroll_keeps_dice_count_and_replaces_the_selected_ones`, `end_phase_ticks_combat_status_and_summons`, `end_phase_ticks_support_durations_and_returns_pending_to_callers`, `end_phase_draws_two_cards_for_each_side`, `end_phase_draw_branches_combine_with_exact_probabilities`, `end_phase_branch_carries_the_terminal_outcome`, `declare_round_end_records_first_declarer_and_opens_the_end_phase`, `first_declarer_becomes_the_next_round_first_player`, `ordered_end_phase_follows_the_first_player`, `end_phase_effects_execute_before_the_draw`, `roll_with_transmutation_guarantees_two_plus_two_among_eight_dice`, `opening_transmutation_applies_in_round_one`, `end_phase_draw_syncs_costs_and_materializes_drawn_marks`.
- `flow/game_end.rs`: `settlement_outcome_reads_the_state_without_changing_it`, `unstarted_or_ongoing_games_are_not_terminal`.
- `flow/hooks.rs`: `draw_hooks_sync_the_cost_table_for_new_hand_cards`, `draw_branch_materializes_drawn_marks_into_hand_card_states`, `apply_defeat_cleanup_cleans_both_sides_and_merges_pending`, `default_cleanup_is_a_noop`.
- `flow/revive.rs`: `revive_puts_the_character_back_and_counts_once`, `revive_is_rejected_when_the_round_count_is_used_up`, `revive_rejects_characters_that_are_not_defeated`, `revive_rejects_a_full_character_zone`, `revive_opp_does_not_touch_me`.
- `flow/technique.rs`: `technique_is_a_combat_action_and_dispatches_no_skill_used`, `technique_without_a_card_cost_does_not_pay`, `technique_rejection_reasons_are_surfaced`, `technique_rejects_when_the_card_cost_cannot_be_paid`, `use_technique_opp_binds_the_other_side`.
- `flow/elemental_transmutation.rs`: `roll_phase_hook_turns_four_dice_into_two_plus_two`, `roll_phase_hook_rejects_fewer_than_four_dice_without_changing_state`, `opening_hook_only_applies_in_round_one`, `hook_is_additive_and_does_not_change_existing_flow_results`.

## 8. Pending integration and to-be-verified

> [!NOTE]
> Several old 留空 entries (#66 / #67 / #68 / #89 / #90 / #97 / #105 / #108 / #110 / #122) are covered by round-7 work,
> but only the §22 summary was updated; the body wording still needs a uniform pass (see delivery message and 留空).

- `DefeatCleanup` is currently a whole-side pure function (not per-character + `DefeatHpReset`); it is only injected into `use_skill_*` / `play_card_*`, and the End Phase branch is not injected yet (留空 §22 #122).
- `drawn_marks` materialization does not dispatch "hand-card state added" triggers (留空 §22 #122).
- The End Phase phase broadcast has only one `TurnTriggers` table (the opponent side is pending, 留空 #91).
- Support-card duration decrement timing (留空 #67/#93) and the "support effects vs draw" order deviation (留空 #94).
- L9 transmutation timing and trigger conditions are supplied by the card layer (留空 #108/#118/#122).
- The Arcane edict container is held by the caller (`ArcaneEdict`, D264); the order of the check relative to the D217 condition is not specified (留空 #99).
- Revive vs Food taking effect / HP after revive / target-side restriction: 留空 #109/#119.
- Whether a technique consumes a per-round usage / cost rules / target legality: 留空 #85/#86/#101.
- Recorder paths: `play_card_*_recorded_with_timing` exists; `use_skill_*_recorded` has no `_with_plunging` variant (to be confirmed).
- Advancing the right to act is not flow's job (`DefRules::to_move` is still a placeholder; see [[定义层-State-EN]]).

---

Last verified: 2026-10-19 (code: `crates/definitions/src/flow/`; `flow/hooks.rs`:DefeatCleanup / DrawHooks)
