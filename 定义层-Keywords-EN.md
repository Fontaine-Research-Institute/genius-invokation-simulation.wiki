# Definitions Layer: Keywords

> [[定义层-Keywords|中文]] · English

*Scope: the `keywords/*` keyword layer (target selectors / keyword functions / the atomic step / reaction sub-settlement / migration / traces).*

---

## 1. Responsibility

`keywords/*` is the **keyword layer**: it splits card text into "target selector + keyword operations (a `Step`, one step) + keyword functions", executes them on a `&DefState`, and returns "branches + exact probabilities + pending items + reaction sub-settlements". This layer **does not execute** the triggers it dispatches (D186) and **does not insert inside a step** (D204).

## 2. Key concepts and types

| File | Responsibility |
|---|---|
| `crates/definitions/src/keywords/target.rs` | `TargetSelector` parses card text into a candidate entity set (including "nearest" `NearestToActive`) |
| `keywords/op.rs` | Data representation: `KeywordOp` + `*Args` + `KeywordBranch` / `KeywordResult` |
| `keywords/keyword.rs` | One function per keyword (damage / heal / attach / status / summon / draw / discard / dice / create card / switch / energy / hand-card status / put on bottom) |
| `keywords/step.rs` | `Step`: one atomic step — run ops in written order, no insertion inside, step-end flush, insert reactions at step boundary |
| `keywords/effect.rs` | `EffectEnv` (effect subject / viewer / damage dependency / both sides' triggers / mastery / increases / reaction summary / allocator) |
| `keywords/reaction.rs` | Reaction sub-settlement: `ReactionRequest`, `ReactionFrames`, `settle_reaction(s)` / `settle_inserted` |
| `keywords/migrate.rs` | Legacy -> new: `SkillEffectPlan` / `EffectOp` -> `Step` / `KeywordOp` |
| `keywords/trace.rs` | Replay traces: `Trace` / `StepTrace` / `BranchTrace` / `OpTrace` / `ReactionTrace` + `*_traced` entries |
| `keywords/record.rs` | Keyword recording (`KeywordRecord`) and recorded entries |

### 2.1 Target selectors (including "nearest target")

`TargetSelector` describes only the **candidate set**, never "which one is chosen" (D25/D26); when randomness is needed, `TargetPick::OneUniform` expands it into branches (each with probability 1/N) inside the keyword function (D190). `SideScope::{Own, Opponent, Both}` is relative to the **viewer** (D29/D34).

| Variant | Semantics / notes |
|---|---|
| `Subject` | The effect subject itself; the entity id comes from `ResolveContext::subject` (D205/D206) |
| `Reacted` | The reaction-bearing character (via `with_reacted`; absent -> empty set) |
| `Active(side)` / `Characters(side)` / `Standby(side)` | Active / all / standby characters (character-zone slot order) |
| `NearestToActive { reference, candidates }` | Nearest (K7 / L12): smallest absolute difference between the reference side's active slot index and each candidate's slot index; ties go to the foremost slot; defeated characters excluded (hp==0). Preset: `nearest_opponent_to_own_active()`. To be verified: mirrored positions, defeated-slot occupancy (留空 #62/#69) |
| `AfterActive{side,offset}` / `BeforeActive{side,offset}` | The n-th character after / before the active character, cycling through slots; offset=0 = the active character itself; whether defeated characters are skipped is to be verified |
| `HpRank{side,order,n,tie}` | n-th by current HP (1-based): three-level ordering HP -> active-first (`tie.active_first`) -> slot direction (D228/D229/D230) |
| `LostHpRank{side,order,n,tie}` | n-th by damage taken (actual Max HP − current HP; must use runtime `max_hp`, D237); same three-level ordering; defeated characters excluded |
| `AllExceptReacted(side)` | All characters of that side except the reaction-bearing character |
| `HandCards(side)` / `HandCardIndex{side,index}` | Hand candidates / the index-th card (hand unordered; container order; pending review) |
| `Summons` / `Supports` / `Equipments(side)` | Summons / supports / equipment in all equipment zones of that side |
| `PileTop(side)` / `PileCards(side)` | Top of the pile / all cards in the pile |

`resolve(state, selector, context) -> TargetSet` (pure read); `TargetSet` is a **per-side entity list** (`of(me/opp)` / `me()` / `opp()` / `len()` / `is_empty()` / `contains()` / `iter()`); it neither sorts nor picks. Helpers: `player_of(state, side)`, `locate(state, entity)`, `sides_of(scope, viewer)`. The tie rule `HpTie { active_first, direction }` defaults to `DEFAULT` (active first + left-to-right, to be verified).

### 2.2 Execution context `EffectEnv`

`keywords/effect.rs`: private `subject` / `viewer` / `reacted` / `alloc` plus `damage`, `triggers` (`TriggerBook`: both sides' zones / characters / supports / equipment), `mastery`, `increases`, `effect_context`, `reaction_modifiers`, `step_start_me_hand` / `step_start_opp_hand` (dynamic counts sampled at step start, D204). `TriggerBook::empty()` gives all-empty tables; `fork` / `with_viewer` / `with_step_start_hands` produce a new context.

### 2.3 The step `Step` (D204 / D208)

| Type / entry | File | Notes |
|---|---|---|
| `Step { ops: Vec<KeywordOp> }` | `keywords/step.rs` | A group of keyword operations; `new` / `empty` / `ops()` / `len()` / `is_empty()` |
| `StepOutcome { branches, alloc }` | `keywords/step.rs` | `single()` / `probability_total()` |
| `execute_step_me` / `execute_step_opp` | `keywords/step.rs` | Execute one step: ops in order, no insert / execute_pending |
| `execute_steps_me` / `execute_steps_opp` | `keywords/step.rs` | Execute several steps in order; at each step end, execute the previous step's pending items (insertion only at step boundaries) |

Semantics: **inside a step, ops run in written order and no insert / execute_pending is performed**; `Repeat` still belongs to the same step (D208/D209). **Reactions**: reactions determined inside a step are not executed immediately; `settle_inserted` inserts them at the step boundary; pending items dispatched by a reaction are placed **before** the step's own pending items (D258/D259).

### 2.4 Keyword operations and results

| Type | File | Notes |
|---|---|---|
| `KeywordOp` | `keywords/op.rs` | `Damage / Heal / AttachElement / Status / Summon / DrawCards / Discard / GainDice / ConvertDice / CreateCard / SwitchCharacter / ForceSwitch / ConsumeEnergy / CardStatus / PutHandToPileBottom / Repeat` |
| `DamageArgs` | `keywords/op.rs` | `{ targets, amount, ty, source_kind, pick, modifiers }`; `TargetPick::All / OneUniform`; piercing damage skips the whole chain |
| `StatusArgs` | `keywords/op.rs` | `{ targets, place: Character/CombatStatus/HandCard, card, layers, duration, stack_cap }`; `stack_cap` clamps after summing layers (Z15, 留空 #70) |
| `SummonArgs` | `keywords/op.rs` | `{ side, card, uses, points, effect_kind, stack_limit }`; `stack_limit` clamps usages (留空 #71) |
| `DrawCardsArgs` / `DiscardArgs` / `GainDiceArgs` / `ConvertDiceArgs` / `CreateCardArgs` | `keywords/op.rs` | Draw / discard / dice gain / conversion / create card; `DrawCount::Fixed / HandAtStepStartPlus` |
| `SwitchCharacterArgs` / `ForceSwitchArgs` / `ConsumeEnergyArgs` / `CardStatusArgs` / `RepeatArgs` / `PutHandToPileBottomArgs` | `keywords/op.rs` | Switch / forced switch / Energy / card states (Z13) / Repeat (D209) / put on bottom (order injected via `OrderFn`) |

| Result type | File | Notes |
|---|---|---|
| `KeywordResult { branches, alloc }` | `keywords/op.rs` | `unchanged` / `single` / `probability_total` / `states` |
| `KeywordBranch { state, probability, pending, reactions }` | `keywords/op.rs` | `new` / `determined` / `with_reactions` / `with_pending` |

### 2.5 Keyword functions (`keyword.rs`)

Uniform paired signature: `fn(state: &DefState, env: &EffectEnv<'_>, args: &XxxArgs) -> KeywordResult`.

| Function | Args | Notes |
|---|---|---|
| `cause_damage` | `DamageArgs` | Goes through `damage::damage_with_chain` (damage chain + attachment + reaction prediction); damage semantics not rewritten |
| `heal` | `HealArgs` | Uses the healing primitive |
| `attach_element` | `AttachElementArgs` | Non-damage attachment; may determine a reaction (non-damage, ignoring all damage effects when settled) |
| `apply_status` | `StatusArgs` | Statuses on characters / combat status / hand cards; layers / duration / stack_cap |
| `summon` | `SummonArgs` | Create / merge a summon |
| `draw_cards` / `discard` | `DrawCardsArgs` / `DiscardArgs` | Draw / discard (pile-zone primitives, D190 branch expansion) |
| `gain_dice` / `convert_dice` | `GainDiceArgs` / `ConvertDiceArgs` | Dice gain / conversion |
| `create_card` | `CreateCardArgs` | Create a card into hand |
| `switch_character` / `force_switch` | `SwitchCharacterArgs` / `ForceSwitchArgs` | Switch / forced switch |
| `consume_energy` | `ConsumeEnergyArgs` | Consume Energy (all / fixed) |
| `apply_card_status` | `CardStatusArgs` | Add a status to a hand / pile card (Z13; hand-card state triggers live in the zone layer) |
| `put_hand_to_pile_bottom` | `PutHandToPileBottomArgs` | Put all hand cards on the bottom (order injected via `OrderFn`, D209) |

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `resolve(state, selector, context)` | `keywords/target.rs` | Resolve into `TargetSet` (pure read) |
| `player_of` / `locate` / `sides_of` | `keywords/target.rs` | Side -> player, entity -> side, `SideScope` expansion |
| `ResolveContext { viewer, subject, reacted }` | `keywords/target.rs` | `new` / `with_reacted` |
| `execute_step_me/opp` / `execute_steps_me/opp` | `keywords/step.rs` | One-step / multi-step execution (paired entries) |
| `settle_reaction` / `settle_reactions` / `settle_inserted` | `keywords/reaction.rs` | Single / ordered group / step-boundary insertion |
| `ReactionRequest { hit, source, target, non_damage }` / `ReactionFrames` | `keywords/reaction.rs` | Insertion-based settlement frames (`insert` / `next_frame` / `is_finished` / `depth`) |
| `step_from_skill_effect_plan` / `keyword_op_from_effect_op` / `step_from_effect_ops` / `step_from_reaction_ops` / `discard_self_step` | `keywords/migrate.rs` | Migration bridge; `MigratedStep { step, needs_reacted }` |
| `execute_step_me_traced/opp_traced` / `execute_steps_me_traced/opp_traced` | `keywords/trace.rs` | Execution with traces |
| `Trace::new` / `step_count` / `render` / `record_trace` | `keywords/trace.rs` / `record.rs` | Traces / recording |

```rust
pub fn resolve(state: &DefState, selector: TargetSelector,
               context: &ResolveContext) -> TargetSet
pub fn execute_step_me(state: &DefState, step: &Step,
                       env: &EffectEnv<'_>) -> StepOutcome
pub fn settle_inserted(state: &DefState, requests: &[ReactionRequest],
                       env: &EffectEnv<'_>) -> KeywordResult
```

## 4. Invariants and prohibitions

> [!IMPORTANT]
> Keyword functions never hard-code entity ids (D206): use `Subject` for self and `SideScope` for sides; entity ids exist only in `EffectEnv` / `ResolveContext`.
> Read-only state: every keyword function takes `&DefState` and returns new branches; it does not modify `EffectEnv` (the allocator advances via the returned value).
> No insertion inside a step (D204): only place dispatch results into `pending: PendingSet` and reaction requests into `reactions`; execution / insertion happens at step end / step boundary.

> [!WARNING]
> No sampling (D190): random points expand into branches + exact `Fraction`; probabilities must sum to 1.
> Reaction execution does not rewrite the executor: `settle_reaction` reuses `damage_chain::executor::execute_reaction`; non-damage reactions first call `without_damage()` (S5.2).
> Dynamic counts are sampled at step start: use `EffectEnv.step_start_*_hand`, never read the current hand in the middle of an op.

## 5. Basis (rulebook and D numbers)

| Rule / decision | Landing point |
|---|---|
| Game zone I / Use Skill (attack the opponent's active character) | `Active(Opponent)` / `opponent_active()` |
| Card text "(down) (n)-th character", "all opponent standby characters", "lowest HP" | `AfterActive` / `Standby` / `HpRank` |
| Authoritative keyword K7 "nearest" (not in the rulebook body, L12) | `NearestToActive` (留空 #62/#69) |
| S5.2 elemental reactions / non-damage attachments also trigger reactions (damage effects ignored) | `attach_element` + `ReactionRequest.non_damage` |
| Settlement Order §2 insertion-based settlement (not a stack) | `ReactionFrames` / `timeline::Resolution` |
| S7.5 settlement order | ordering in `flow`; the keyword layer only dispatches |
| D25 / D26 no selection strategy | `TargetSelector` filters candidates only + `TargetPick` |
| D29 / D34 relative perspective / paired entries | `SideScope` + `execute_step_me/opp` |
| D57 / D58 state identity compared by address | `same_state_identity` |
| D105 shared state list | `StateList` / `StateEntry` / `Mark` |
| D167 non-damage attachment element-consumption convention | `attach_element` to-be-verified entries |
| D186 dispatch only orders | `KeywordBranch.pending` / `reactions` |
| D190 / D191 branches + exact probability + folding | `KeywordBranch.probability`; folding via `flow::fold_states` |
| D204 / D208 / D209 step atomicity / Repeat in the same step / injected order | `step.rs` / `RepeatArgs` / `OrderFn` |
| D205 / D206 self is a selector, entity ids from the context | `Subject` + `ResolveContext.subject` |
| D228 / D229 / D230 three-level HP-ranking ties | `HpRank` / `HpTie` |
| D237 damage taken = actual Max HP − current HP | `LostHpRank` (reads runtime `max_hp`) |
| D238 Max HP definition / actual value | rankings / damage taken always use the runtime value |
| D258 dedicated frames for reaction sub-settlement | `ReactionFrames` |
| D259 reactions execute at step boundaries | `settle_inserted` / `run_step` |
| Z13 six hand-card states | `CardStatusArgs` + `reactions::effect::HandCardStatus` |
| Z15 stack_cap | `StatusArgs.stack_cap` / `SummonArgs.stack_limit` |

## 6. Common misuse

> [!WARNING]
> Assuming a `Step` can "continue after a triggered effect finishes"; there is no insertion inside a step, so write follow-up actions as the next step.
> Executing `pending` / `reactions` inside a keyword function; the `Step` / flow should do it at step end / step boundary.
> Using the definition data `CharacterDef::max_hp` for HP rankings / damage taken; use runtime `CharacterState::max_hp` (D237/D238).

- Passing the wrong perspective to `resolve`: `SideScope::Own` is the viewer's own side (bound automatically by paired entries), not a global "our side".
- Expecting `TargetSelector` to choose random targets: randomness is expanded into branches by `TargetPick::OneUniform` in the keyword layer.
- Using `settle_reactions` instead of `settle_inserted`: the former settles a list of requests in order (no insertion); the latter is the step-boundary insertion entry.
- Treating `Equipments` as one character's equipment zone: the equipment selector covers all equipment in that side's equipment zones.
- Expecting a lossless 1:1 migration: `EffectOp::Status`'s `uses / stack_cap` have no counterpart and are dropped (pending integration).

## 7. Tests

- `keywords/target.rs`: `active_standby_and_all_characters`, `both_side_scope_fills_two_named_sets`, `after_and_before_active_cycle_in_slot_order`, `nearest_to_active_uses_slot_distance`, `nearest_to_active_tie_breaks_to_foremost`, `nearest_to_active_is_empty_without_reference_or_candidates`, `hp_rank_takes_the_nth_by_current_hp_with_stable_ties`, `hp_rank_tie_breaks_by_active_then_direction`, `hp_rank_handles_single_and_empty_zones`, `subject_is_resolved_from_context_not_written_in_code`, `hand_and_pile_selectors`, `reaction_and_equipment_selectors`, `lost_hp_rank_uses_actual_max_hp_minus_current_hp`, `lost_hp_rank_ties_follow_the_same_three_levels`, `lost_hp_rank_uses_runtime_max_hp_not_definition`, `defeated_characters_are_excluded_from_hp_and_lost_hp_rankings`, `empty_zones_resolve_to_empty_sets`.
- `keywords/keyword.rs`: `damage_self_hurts_only_the_subject`, `damage_args_multipliers_reach_the_damage_chain`, `damage_random_one_target_expands_to_exact_branches`, `heal_self_refills_only_the_subject`, `attach_element_writes_the_attachment_set`, `status_combat_and_hand_places_write_their_own_zones`, `consume_all_energy_and_switch_to_next_character`, `force_switch_rotates_opponent_active`, `dice_and_draw_keywords_use_the_zone_primitives`, `summon_status_and_create_card_apply_through_zones`, `put_hand_to_pile_bottom_keeps_later_cards_above`, `injected_order_changes_the_bottom_order`, `card_status_random_hand_card_expands_to_exact_probability_branches`, `stack_cap_clamps_layered_character_status`, `stack_cap_is_partial_when_remaining_room_is_smaller`, `stack_cap_applies_to_combat_and_hand_card_statuses`, `summon_stack_limit_clamps_uses`, `card_status_stack_cap_clamps_hand_and_pile_states`.
- `keywords/step.rs`: `one_step_runs_ops_in_order_without_any_insertion`, `insertion_happens_only_between_two_steps`, `one_step_is_one_display_unit_even_with_many_ops`, `repeat_zero_does_nothing`, `repeat_three_passes_index_and_stays_inside_one_step`, `shazhong_yishi_step_puts_hand_under_pile_then_draws_hand_plus_one`, `yuezhao_full_glory_two_grants_are_one_step_with_exact_branches`, `felis_burst_is_one_atomic_step`.
- `keywords/reaction.rs`: `reaction_frames_insert_and_return_like_resolution`, `non_damage_reaction_ignores_all_damage_effects`, `settle_reactions_keeps_probability_and_order`, `reaction_damage_uses_keyword_reaction_modifiers`.
- `keywords/trace.rs` / `keywords/migrate.rs`: module-local tests (trace rendering / migration equivalence and `needs_reacted`).

## 8. Pending integration and to-be-verified

> [!NOTE]
> Every convention the rulebook does not define is marked "to be verified" and never invented; numbers refer to `留空.md`.

- "Nearest" (K7): mirrored distance, defeated-slot occupancy, tie convention (留空 #62/#69).
- HP / damage-taken ranking tie conventions (active-first, left/right direction) are not specified by the rulebook (留空; D229/D230 already record "to be verified").
- `stack_cap` over-cap handling (留空 #70); summon `stack_limit` interpreted as usages (留空 #71); hand-card states have no stack_cap (留空 #72).
- "How the attachment is consumed after a non-damage reaction" follows the D167 convention, to be verified; Anemo / Geo cannot be attached natively and do not determine a reaction (`reaction.rs` pending review).
- Whether damage dealt by a reaction effect can trigger a second layer of reactions (`damage_chain/executor` pending review); the hand-cost table is not synchronized after a reaction adds cards / states to hand (pending integration).
- Migration losses: `EffectOp::Status`'s `uses / stack_cap` have no argument; `SkillEffectPlan`'s damage source kind is fixed to `Other` (pending: supply it from the skill definition).
- The keyword layer has no "add support card" op (留空 #117 only implements the flow side `CardPlacement::Support`).
- Damage type conversion lives in `DamageChainEnv.type_override` (D270 / 留空 #120); the keyword layer does not duplicate it.
- Hand-card 6-state identities / bridge table (Z13) are in `reactions/effect.rs` + `damage_chain/statuses.rs` (留空 #115).

---

Last verified: 2026-10-19 (code: `crates/definitions/src/keywords/`; `keywords/target.rs`:TargetSelector)
