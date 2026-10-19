# Definitions Layer: Reactions

> [[定义层-Reactions|中文]] · English

*Scope: the 14 elemental reaction identities, the rule / effect tables, `table::resolve`, and pure-function reaction effects with `EffectOp` requests.*

---

## 1. Responsibility

Fourteen elemental reaction identities + an effect table + pure-function effects: given a reaction event and a minimal position summary, output "this damage +N" and a list of low-level operations with exact probabilities. They do not settle anything themselves, do not sample, and do not touch attachments (handled by the damage entry point per D167). See inserted settlements in [[定义层-Timeline-EN]] and the record contract in [[定义层-Records-EN]].

## 2. Key concepts and types

| Concept | File | Notes |
|---|---|---|
| `ReactionIdentity` | `crates/definitions/src/families/character/attachment.rs` | Reaction identity trait; compare with `identity_address()`, never `&dyn` addresses |
| The 14 identities | `crates/definitions/src/reactions/*.rs` | One ZST + static instance per file: Melt / Vaporize / Overloaded / Superconduct / Electro-Charged / Frozen / Swirl / Crystallize / Burning / Bloom / Quicken / Lunar-Charged / Lunar-Bloom / Lunar-Crystallize |
| `CONDITIONS` | each reaction file | `[ReactionCondition; N]`: one entry per order of the same element pair (8 for Swirl / Crystallize) |
| `table` | `reactions/table.rs` | `base_rules` / `rules` / `EFFECTS` / `effect_of` / `resolve` / `is_lunar` / `rule_matches` |
| Effect types | `reactions/effect.rs` | `ReactionEffectResult { damage_bonus, branches }`, `ReactionBranch { ops, probability: Fraction }`, `EffectContext`, `Side` |
| `EffectOp` | same | Low-level requests: `Damage` / `Status` / `Summon` / `ForceSwitch` / `AddCardToHand` / `HandCardStatus` |
| `entities` | `reactions/entities.rs` | Entity ids generated / attached by reactions (Frozen 106, Shield 203, Dendro Core 116, Catalyzing Field 117, Burning Flame 115, Thundercloud 205, Moondrift 212, Moondrift Harmony 211) |

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `base_rules() -> Vec<ReactionRule>` | `reactions/table.rs` | The 11 base reaction rules |
| `rules(overrides: LunarOverrides) -> Vec<ReactionRule>` | same | Enabled lunar rules first (they override base reactions) |
| `effect_table() -> &'static [EffectEntry]` | same | 14 effect entries |
| `effect_of(reaction)` | same | Look up the effect function pointer by identity data address |
| `resolve(event, context) -> Option<ReactionEffectResult>` | same | Compute the effect of an already determined reaction |
| `is_lunar(reaction)` / `rule_matches(rule, attachment, attack)` | same | Whether it is lunar; whether a rule condition matches |

## 4. Invariants and prohibitions

> [!IMPORTANT]
> Effect functions are pure: they never execute, sample, or hold state; random effects are expanded at the observation point into "concrete branches + exact probabilities" (D190).
> This module does not touch attachments (D167, done by the damage entry point) and does not add `damage_bonus` into `damage()` (D184 gap).

- Random expansion is temporary and never written into state (D191).
- Lunar overrides are reaction-level replacement: enabled lunar rules precede base rules, so the original effect is not executed at all (D14 / D128 / D129); no character-level enable flags.
- Identity comparison always uses `same_reaction_identity` / `identity_address`.

## 5. Basis (rulebook and D-numbers)

> [!NOTE]
> Behavior evidence comes only from the rulebook (elemental reactions · rules / effects) + card text + authoritative keywords; order follows `结算顺序.md` §3.

| Reaction | Element pair (covered / attacking) | Effect summary |
|---|---|---|
| Melt | Cryo/Pyro (either order) | This damage +2 |
| Vaporize | Hydro/Pyro | This damage +2 |
| Overloaded | Electro/Pyro | This damage +2; force-switch to the next character if the target is active |
| Superconduct | Electro/Cryo | This damage +1; 1 piercing DMG to all enemy characters other than the target |
| Electro-Charged | Electro/Hydro | This damage +1; 1 piercing DMG to all enemy characters other than the target |
| Frozen | Cryo/Hydro | This damage +1; attach [Frozen] (cannot use skills until end of round; removed with +2 damage when hit by Pyro or Physical DMG) |
| Swirl | Anemo + Cryo/Hydro/Pyro/Electro | 1 DMG of that element to all enemy characters other than the target |
| Crystallize | Geo + Cryo/Hydro/Pyro/Electro | This damage +1; 1 shield on our active character (stackable, up to 2) |
| Burning / Bloom / Quicken | Pyro/Dendro, Hydro/Dendro, Electro/Dendro | This damage +1; create Burning Flame / Dendro Core / Catalyzing Field respectively |
| Lunar-Charged / Lunar-Bloom / Lunar-Crystallize | Hydro/Electro, Hydro/Dendro, Hydro/Geo | Lunar reactions (see `reactions/lunar_*.rs`) |

- D132: reaction trigger conditions; D167: attachment consumption; D184: the damage-modifier chain / reaction execution is still wired by the caller.
- D190 / D191: observation expansion + temporariness; D14 / D128 / D129: lunar overrides; keywords K3001 / K3009 / K3010.

## 6. Common misuse

> [!WARNING]
> Deducting HP / attaching statuses directly in a reaction effect bypasses the unified executor and desynchronizes records from settlement.

1. Deducting HP / attaching statuses in the effect function: produce `EffectOp` and let the executor call the existing entries.
2. Expecting `damage()` to add `damage_bonus` or execute `branches`: the caller must add the bonus before damage and execute branches after.
3. Sampling a random effect and returning one result: violates D190; return all branches with exact probabilities.
4. Treating lunar reactions as new element pairs: they share the base pairs and override through rule-table order.
5. Comparing reaction identities with `std::ptr`: ZST addresses collide; use `same_reaction_identity`.

## 7. Tests

| File | Tests |
|---|---|
| Each reaction file | `melt.rs::melt_adds_two_damage_with_no_extra_ops`, `crystallize.rs::crystallize_adds_one_and_shields_the_source_active_character`, `frozen.rs::frozen_adds_one_and_applies_frozen_status_to_the_reacted_character`, `lunar_charged.rs::lunar_charged_expands_random_hand_into_uniform_branches` |
| `reactions/mod.rs` | `melt_rule_plugs_into_the_existing_damage_entry`, `damage_entry_does_not_apply_the_bonus_yet` |
| `reactions/table.rs` / `entities.rs` | `EXPECTED_BONUS` table (14 identities + bonus values); `entity_ids_are_the_rulebook_entities` |

## 8. Not yet wired and to be verified

- `留空.md#52`: reaction effects execute at step boundaries (D204); the rulebook order may differ when the same step has later ops (D259).
- `留空.md#53`: whether reaction effects should recursively trigger a second layer is undecided.
- `留空.md#54` / `#55`: non-damage attachment consumption, and whether non-attachable Anemo/Geo forms trigger reactions.
- `留空.md#56` / `#57` / `#58`: trace / record paths do not settle reactions, pending order, and hand-card cost table synchronization on write-back.
- `留空.md#16`: reaction identities currently use the name-string data address; the plan is one static definition per reaction.
- Crystallize's "up to 2" shield conflicts with status 203's "no upper limit"; currently capped at 2 (`crystallize::SHIELD_STACK_CAP`), pending in-game verification.

---

Last verified: 2026-10-19 (code: crates/definitions/src/reactions/table.rs:resolve)
