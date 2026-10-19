# Definitions: Character

> [[定义层-Character|中文]] · English

*Scope: `crates/definitions/src/families/character/` — definition carriers, runtime state, the three zones, the damage chain, the skill flow, timings, and form / growth / satiety.*

---

## 1. Responsibility

The character card family: **definition carriers** (`CharacterDef` / `SkillDef`) + **runtime state** (`CharacterState`) + **three zones** (character zone / equipment zone / combat status zone) + **damage chain** + **skill flow** + timings / form / growth / satiety. No high-level semantic wrappers (D133), no "boolean energy gain" (D138), no concrete cards (D240).

## 2. Key concepts and types

### 2.1 Definition carriers

| Type | File | Notes |
|---|---|---|
| `CharacterDef<Tags>` | `definition.rs` | `id` / `name` / `tags` (generic tag set) / `max_hp` / `max_energy` / `skills: &'static [&'static SkillDef]`; caps are **definition data**, runtime current values live in `CharacterState` |
| `SkillDef` / `SkillCost` | `skill.rs` | `id` (= character id × 10 + index) / text / `kind: SkillKind` / `cost: SkillCost { dice: &'static [CostComponent], energy: Nat }` / `effect: SkillEffect = fn()` (**placeholder signature**, D162) |
| `SkillKind` / `SpecialNormalAttack` / `DamageType` | `types.rs` | Four skill kinds: `NormalAttack(Option<SpecialNormalAttack>)` (`None` = plain normal attack / `Some(Charged)` = charged / `Some(Plunging)` = plunging) / `ElementalSkill` / `ElementalBurst` / `Passive`; damage types: `Elemental(Element)` / `Physical` / `Piercing` |

> [!NOTE]
> Charged / plunging attacks are not separate skill kinds (D123 / D126); they still count as normal attacks (D124). To test "affects normal attacks", use `is_normal_attack`.

### 2.2 Runtime state (`character.rs`)

```rust
CharacterState {
    hp: Nat, max_hp: Nat,          // hp <= max_hp (clamped in the constructor and every write)
    energy: Nat, max_energy: Nat,  // "spend all energy" for bursts is expressed by card data
    states: StateList,             // D105: all statuses share one list; booleans use layers=None
    attachment: Attachment,        // D167: boolean element set (multi-element, no stacks; not a status)
}
```

- Pure functions: `hp_add / hp_sub / hp_set`, `energy_add / energy_sub / energy_set`, `from_def`; all saturating `Nat`, inputs untouched.
- **Does not do** "energy gain (boolean)" or "HP changed = defeated" semantics (D138 / D133); triggered operations live in `trigger.rs`.

### 2.3 The three zones (D42: zone = field; sides = two instances)

| Zone | File | Key rules |
|---|---|---|
| Character zone `CharacterZone` | `zones/field.rs` | `CHARACTER_SLOTS = 3`; `slots` order = entry order (switching does not reorder); **the active character is an independent pointer** (`active()` / `active_entity()`), not slot 0; timings `Entered / Left / SwitchOut / SwitchIn / ActiveChanged` |
| Equipment zone `EquipmentZone` | `zones/equipment.rs` | **One per on-field character**; slots `SlotKind { Weapon, Artifact, Talent, Technique }`; exclusivity / weapon-type gate reuse `rules::ops::equip` (D16); occupied slot → forced replace and discard the old equipment; talents overwrite by identical card; timings `Equipped / Discarded` |
| Combat status zone `CombatStatusZone` | `zones/combat_status.rs` | Attached to the active character (`attached_to`); switching **only changes attached_to, entries stay put**; re-attaching the same status adds layers and keeps the old duration; End Phase `tick_end_phase_with_triggers`; timings `Attached / Transferred / Removed / DurationTicked / Depleted` |

### 2.4 Damage chain (`damage_chain/`)

`DamageChainEnv` (`chain.rs`) borrows read-only pointers only:

```text
combat_status / character_states   // carriers read for shields, reductions, immunity (both are read)
shields / reductions / immunities  // status identity sets (default statuses::*_STATUSES)
modifiers: DamageModifiers         // AmountOp four-stage modifiers + rounding direction
type_override: Option<DamageType>  // type override (physical -> element etc.; before reaction check, 留空.md #110/#120)
```

**Settlement order**: immunity (zero it out; piercing ignores it) → bonuses → multiplication / division → shields → reductions → HP loss (only yields `to_hp`; does not subtract HP).

| Stage | Implementation | Notes |
|---|---|---|
| 0 Immunity | `statuses::IMMUNITY_STATUSES` + `step_immunity` | "immune to all damage" → short-circuits into "base → immune → HP loss 0"; **piercing ignores immunity** (K5) |
| 1 Bonuses | `bonus::DamageBonus` + `step_bonus` | generic increases + reaction bonus + elemental mastery (`MASTERY_DAMAGE_PER_POINT` to be measured); piercing skips the whole stage |
| 2 Multiplication / division | `bonus::{AmountOp, MulMode, MultiplierZone, Rounding}` + `step_scale` | Four-stage model (plan §4.4.5): in-zone add/subtract → standalone multipliers + multiplier zone (multipliers added) → multiply all divisors into one denominator, divide and round → out-of-zone add/subtract; division by zero panics (D44) |
| 3 Shields | `rules::ops::damage::mitigate` + `step_shield` | combat status 203 + character status 134 points are summed; piercing ignores |
| 4 Reductions | same + `step_reduction` | "damage negation" entries are summed and applied once; piercing ignores |
| 5 HP loss | `step_to_hp` | the result is handed to `damage()` (attachment / reaction check / triggers unchanged) |

- Insert-style settlement (D196): `schedule()` returns `ScheduledChain` (a `timeline::Resolution` frame + cursor); supports `insert` of sub-settlements and `snapshot()` for debugging.
- Result: `ChainStage` (Base / Bypassed / Boosted / Immune / Scaled / Shielded / Reduced / ToHp), `ChainOutcome` (`bonus_total` / `damage_after_bonus` / `after_scale` / `shield_used` / `reduction_total` / `to_hp` / `bypassed` / `immune` / `immunity_available` / `scale` / `stages`).
- Records (D221 / D223 / D224 / D225): `settle_records` / `damage_with_chain_recorded` write `DamageChainRecord` (Hit / TypeOverride / Increase / Mastery / ReactionBonus / BonusTotal / PiercingBypass / Immune / Scale / Shield / Reduction / ToHp / Reaction), **with the real values at the computation site**, never derived from before/after diffs; disabling the `records` feature costs nothing.

**Low-level damage entry** (`damage.rs`): `damage()` = HP loss + elemental attachment + reaction check / consuming participating elements + trigger registration (D164 / D167); `damage_with_triggers` additionally dispatches "HP changed"; `damage_with_chain` (and `_recorded`) runs the damage chain first and then calls `damage()`. Attachment and reaction registration live in `attachment.rs` (`Attachment` is a boolean set; `ReactionRegistry` supports registration by kind / by element pair / any-callback).

### 2.5 Skill flow (`skill_flow/`)

| Module | Contents |
|---|---|
| `mod.rs` | `SkillUseContext` / `SkillUsePolicy` / `can_use` / `pay_skill_cost` / `skill_energy_gain` / `use_skill` / `use_skill_with_plunging` / `SkillUse { skill, effective_kind, dice, character, uses, before, after }` |
| `attack_form.rs` | "Counts as" rulings of S8.9 / S8.10: `AttackForm{Normal,Charged,Plunging}`, `AttackFormInputs{dice_total,plunging_pending}`, `is_even`, `effective_normal_attack`, `PlungingMark` |
| `forbidden.rs` | R5 query "which skills does a status forbid": `SKILL_FORBIDDING_STATUSES` (frozen / stun / petrified), `ForbiddenUses`, `ForbiddenState`, `forbidden_by` / `skill_allowed` / `technique_allowed` |
| `technique.rs` | L4 technique flow: `SkillUseClass` + `UseFlow`, `TechniqueContext`, `can_use_technique` / `use_technique`, `TechniqueUse`, `dispatch_technique` (**always empty**) |
| `usage.rs` | `SkillUses` (per-skill per-round limit + used count, `engine::stats::Counter`; **a rules state, not under stats/**, D198) |
| `prepared.rs` | Prepared skills (K53): `PreparedSkills` (begin / complete / interrupt / tick_action_round / pending_action); blocks active skill selection |
| `timing.rs` | `dispatch_skill`: dispatches `SkillTiming::SkillUsed` across the three scopes "any → a kind → a specific skill", merges, returns pending effects (D186) |

**`can_use` check order** (fixed; returns the first matching `CannotUse`):

```text
1 PassiveSkill            passives cannot be actively used (policy can enable)
2 ForbiddenByStatus       frozen / petrified / stun (R5; S6.6 / K55 / S8.4)
3 Preparing / PreparedSkillReady   K53 prepared-skill blocking (policy can disable)
4 UsageLimit              per-round usage count
5 NotEnoughEnergy         energy (a burst's charge_cost = its energy cap)
6 NotEnoughDice           dice (can_afford is a "possibly enough" upper bound)
```

**`use_skill` order**: `can_use` → dispatch "before skill use" → pay (dice + energy) → dispatch "after skill use" → record usage + grant energy (normal attack / elemental skill +1); **it does not execute the skill effect body** (`SkillDef::effect` is still a placeholder `fn()`). `effective_kind` is the post-ruling effective form (charged / plunging), for observation and later dispatch only.

### 2.6 Timings and triggers (`trigger.rs`)

`CharacterTiming` is the key type of the character family's **single** registry (D185 / D198):

```text
HpChanged        // HP changed (damage / heal / raw add or subtract)
Healed           // after healing
Defeated         // defeated (HP 0 and settlement finished, D194)
AvoidedDefeat    // "not considered defeated" (marker only, no healing)
SkillUsed { phase: Before|After, scope: Any|Kind(SkillKind)|Skill(SkillId) }
FormTransformed  // form transformed (dispatched by form.rs)
```

A trigger entry = "timing key + condition fn pointer + effect fn pointer + ordering tag" (D186); `dispatch_character` only orders and returns pending effects, `execute_character` actually executes; `CharacterFrames = timeline::Resolution<CharacterEffect>` (insert-style settlement). **Neither techniques nor prepared skills dispatch `SkillUsed`** (K58 / K53).

### 2.7 Form / growth / satiety

| Module | Notes |
|---|---|
| `form.rs` | `FormDef` (name / element / tag pointer slice / skill list) / `Form` / `FormState` (base + current; `transform_to` / `restore` are pure); `FormTriggers` + `transform_with_triggers` dispatch `FormTransformed`; **`CharacterState` has no form field yet** (留空.md #32 / #22) |
| `growth.rs` | `GrowthAttribute{Attack,MaxHp,MaxEnergy}` + `GrowthDirection` + `Growth` / `GrowthList`; `effective_max_hp` / `actual_max_hp(definition value)`; definition value immutable, actual = definition + growth; on defeat `reset_max_hp()` (D238) |
| `satiated.rs` | Identity `SATIATED` (data 303300; boolean); `CharacterState::{satiated, with_satiated, clear_satiated, food_targetable}`; `clear_at_round_end` / `clear_on_defeat` (S8.1 clause 3) |
| `energy.rs` | `energy_gain(base, modifiers)`: gain modifiers (D193: no "energy changed" timing key) |

### 2.8 Relation to statuses

- Character statuses = `CharacterState.states` (shared `StateList`, position `CHARACTER_STATE_POS = 0`); shield / reduction / immunity / frozen / stun / petrified / satiety identities are provided or bridged by `damage_chain::statuses` (see [[定义层-Summon-Enemy-Status-EN]]).
- Combat statuses = `CombatStatusZone` (attached to the active character); equipment = `EquipmentZone` (one per character).

## 3. Public entry points

| Entry group | Representative symbols | Files |
|---|---|---|
| Definitions | `CharacterDef`, `SkillDef`, `SkillCost`, `SkillKind`, `DamageType` | `definition.rs` / `skill.rs` / `types.rs` |
| Runtime | `CharacterState::{new, from_def, hp_add, hp_sub, hp_set, energy_add, energy_sub, energy_set}`; `satiated` family | `character.rs` / `satiated.rs` |
| Character zone | `CharacterZone::{new, try_from_slots, active, active_entity, with_state, add_with_triggers, remove_with_triggers, switch_active_with_triggers, choose_active_after_defeat_with_triggers}` | `zones/field.rs` |
| Equipment / combat status | `EquipmentZone::{equip_with_triggers, detach_with_triggers, slot_entry}`; `CombatStatusZone::{attach_with_triggers, remove_with_triggers, transfer_with_triggers, tick_end_phase_with_triggers}` | `zones/equipment.rs` / `zones/combat_status.rs` |
| Damage | `damage`, `damage_with_triggers`, `damage_with_chain` (and `_recorded`), `chain::{settle, settle_records, schedule}` | `damage.rs` / `damage_chain/` |
| Skills | `can_use`, `pay_skill_cost`, `use_skill`, `use_skill_with_plunging`, `skill_flow::{attack_form, forbidden, technique}::*`, `SkillUses`, `PreparedSkills` | `skill_flow/` |
| Timings / form / growth | `dispatch_character`, `execute_character`, `FormState::{transform_to, restore}`, `transform_with_triggers`, `GrowthList::{effective, actual_max_hp, reset_max_hp, apply_to_character}` | `trigger.rs` / `form.rs` / `growth.rs` |

## 4. Invariants and prohibitions

- HP / energy never exceed their caps; caps come only from the definition or an explicit effect.
- Character-zone slot order = entry order; switching the active character **does not reorder** slots; the active character is an independent pointer.
- The damage chain **never changes `damage()` semantics**: HP loss / attachment / reaction check / consuming participating elements / trigger registration remain that one implementation.
- **Piercing damage takes no bonuses at all**: immunity / bonuses / multiplication / shields / reductions are all skipped (rulebook "Piercing DMG" + K5).
- A technique is not a skill: no `SkillUsed` dispatch (`dispatch_technique` is always empty), its damage is not dealt by the character, and it is a combat action (S8.4 / K58).
- Frozen / petrified / stun forbid skills and techniques, queried uniformly through `can_use` / `can_use_technique` (S6.6 / K55 / S8.4).
- Prepared skills do not go through `use_skill` (K53: neither "before" nor "after skill use" triggers).
- Stats do not participate in position equality; skill usage counts are rules state (D198).
- Pure functions, inputs untouched on failure; numbers are `Nat`; zero `f64`, zero `HashMap`.

> [!IMPORTANT]
> Immunity short-circuits first, and type override happens before the reaction check (留空.md #25 / #110 / #120).
> When the order is not decided by the rulebook, do not invent one; record it in 留空.md.

## 5. Basis (rulebook and D-numbers)

| Topic | Basis |
|---|---|
| Character zone: 3 slots / active character / switching (pay 1 die) | Rulebook "Game Zones I(3)(4)(5)" + combat action [Switch Character]; payment lives in flow |
| Equipment zone: per character 1 weapon / 1 artifact / 1 technique / any talents | Rulebook "Game Zones II(1)"; D16 |
| Combat statuses transfer on switch, -1 per End Phase | Rulebook "Game Zones II(3)" + special entry "Duration (Rounds)" |
| Damage attaches elements and triggers reactions | D164 / D167 |
| Damage-chain order | Rulebook special entries + `结算顺序.md` §3 + plan §4.4.5; 留空.md #17 / #25–#28 |
| Defeat / avoid-defeat / healing split apart | D193 / D194 / D195 |
| Skill timing keys and three scopes | D198; rulebook "Take Action: Use Skill" + card wording |
| Charged / plunging "counts as" | S8.9 / S8.10; D123–D126; 留空.md #29 / #30 |
| Technique flow | S8.4 + K58; 留空.md #85–#87 / #101 |
| Satiety and food | S8.1 + data 303300; D17; 留空.md #78–#81 |
| Form transformation / growth | Rulebook "Other Rules: Form Transformation" + K1013/K1014; K64/K65; D238 |

### 5.1 Documentation vs code mismatches (for review)

> [!NOTE]
> The items below were found in this review; the current code wins and the old docs / decision log need updates.

1. `结构.md` §4.3 draws the skill flow as `families/character/skills/{prepared,transform,defeat,attack_kind}.rs`; it actually is `families/character/skill_flow/` + `form.rs` + `trigger.rs` + `damage_chain/`.
2. `结构.md` lists `character/zones/{status.rs, skill.rs, equipment.rs}`, which does not match: the real files are `zones/{field.rs, equipment.rs, combat_status.rs}`; character statuses use the shared `StateList`.
3. `决策日志.md` **D165** says `families/character/prepared.rs` is cancelled, but code keeps `skill_flow/prepared.rs` (`can_use` blocks skills while preparing); the Lead must decide which one wins.
4. `留空.md` item #32 says `flow/skill_use.rs` does not call `use_skill_with_plunging` yet, but flow already has `use_skill_me_with_plunging`; that entry is stale.

## 6. Common misuse

> [!WARNING]
> The following patterns change settlement semantics or bypass the unified entry points.

1. **Treating charged / plunging as separate skill kinds**: they are just `NormalAttack(Some(...))` (D123 / D126); use `is_normal_attack` to test "affects normal attacks".
2. **Checking frozen / stun yourself**: use `skill_flow::forbidden`; do not build another status-name table.
3. **Treating `can_use` as full action validation**: it does not check the active character, action rights / phase, target legality, or the cost-modifier chain.
4. **Routing techniques through `use_skill`**: a technique is not a skill; use `skill_flow::technique` (end-to-end: `flow::use_technique_me/opp`).
5. **Passing a second status list to `DamageChainEnv` / building your own shield carrier**: the chain only reads `CombatStatusZone` + `CharacterState.states` (D183).
6. **Forgetting `type_override`**: for "physical damage becomes Hydro damage" you must use `with_type_override`, otherwise the reaction is judged on the original type.
7. **Modelling satiety as layers / hand-writing its text**: satiety is a boolean shared identity (data 303300); replacing the definition must be coordinated with the status block (留空.md #79).
8. **Only setting HP to 0 on defeat**: also go through `trigger::defeat_with_triggers` / upper-layer cleanup; the actual cap resets per D238.

## 7. Tests

| File | Representative tests |
|---|---|
| `character.rs` | `new_clamps_current_values_to_their_maxima`, `hp_sub_saturates_at_zero`, `numeric_operations_are_pure` |
| `types.rs` | `four_skill_kinds_are_covered`, `special_forms_still_count_as_normal_attack`, `physical_and_piercing_are_not_elemental` |
| `definition.rs` / `skill.rs` | `definition_carries_skill_list_in_order`, `skill_def_carries_identity_kind_cost_and_effect` |
| `zones/field.rs` / `zones/equipment.rs` / `zones/combat_status.rs` | `switch_dispatches_out_then_in_then_active_changed`, `occupied_slot_replaces_and_discards_old_equipment`, `transfer_moves_attachment_and_keeps_entries` |
| `damage_chain/chain.rs` / `bonus.rs` / `record.rs` | `immunity_short_circuits_the_chain_and_deals_zero`, `multipliers_apply_between_bonus_and_shield`, `type_override_rewrites_the_type_before_the_chain` |
| `damage.rs` | `damage_with_chain_shield_reduces_the_damage_that_lands`, `damage_with_chain_is_pure_on_the_character_state` |
| `skill_flow/*` | `forbidden_status_blocks_skill_use_and_changes_nothing`, `even_dice_total_turns_normal_attack_into_charged`, `technique_dispatches_no_skill_used_trigger` |
| `form.rs` / `growth.rs` / `satiated.rs` | `transform_switches_name_element_tags_and_skills`, `reset_max_hp_returns_actual_cap_to_definition`, `food_effect_grants_satiated_once_and_blocks_food_targeting` |

## 8. Pending and to be verified

- **Damage multipliers / immunity**: immunity-before-bonus order, whether attachment / reactions happen under immunity, multiplier-zone stacking, rounding direction, `DamageBonus` vs multiplication order — 留空.md #25–#28; concrete ward identities belong to the status block #31; card "double damage" is declared at the card layer #32.
- **Charged / plunging**: plunging vs charged priority #29; plunging-mark retention #30; mark holding and flow cleanup #59–#61 / #77; whether "declare round end" clears the mark #95.
- **Techniques**: cost not specified by the rulebook #85; whether it consumes per-round usage / the dispatch filter for "after the character triggers an elemental reaction" #86; end-to-end already exists in `flow/technique.rs`, details #101.
- **Status-forbidden skills**: check ordering (only affects error-code priority) #83; frozen and friends are cleared in state/flows #84; the behaviour change (`CannotUse::ForbiddenByStatus`) is automatically applied by flow #88.
- **Satiety**: which End Phase step clears it #78; formal `StatusDef` vs the shared identity, only one may exist #79; data text vs rulebook wording #80; scheduling belongs to cards + flow #81.
- **Form / type conversion**: `CharacterState` has no form field and the event cannot carry form identity #22; `DamageChainEnv::type_override` is wired (#120), which cards use which conversion belongs to cards.
- **Enemy cards**: `EnemyDef` lacks an energy cap and has no runtime zone (留空.md #15).

---
Last verified: 2026-10-19 (code: `crates/definitions/src/families/character/skill_flow/mod.rs::can_use`)
