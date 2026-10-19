# Definitions: Summon / Enemy / Status

> [[定义层-Summon-Enemy-Status|中文]] · English

*Scope: `crates/definitions/src/families/{summon,enemy,status}/` — summons (definition + summon zone), enemies (definition only), statuses (definition + identities + arcane edict container; bearing lives in the character family).*

---

## 1. Responsibility

Three families without a type tree: **summons** (definition + summon zone), **enemies** (definition only), **statuses** (definition + state identities + arcane edict container). Status **bearing is not in this family**: character statuses live in `CharacterState.states`, combat statuses in `CombatStatusZone`.

## 2. Key concepts and types

### 2.1 Summons (`summon/`)

| Type | File | Notes |
|---|---|---|
| `SummonDef<Tags>` | `summon/def.rs` | `id` / `name` / `description` / `effect_kind: SummonEffectKind` / `effect_points: Nat` / `default_uses: Option<Nat>` / `tags`; `entry(summon) -> SummonEntry` is a pure transfer |
| `SummonEffectKind` | `summon/def.rs` | Minimal set: `Damage` / `Heal` / `Status` / `Other` (no structured data field; inferred, to be reviewed) |
| `SummonEntry` | `summon/zones/mod.rs` | `summon` (entity) / `card` (card id) / `uses: Option<Nat>` / `points: Option<Nat>` / `effect_kind: Option<SummonEffectKind>` |
| `SummonZone` | `summon/zones/mod.rs` | `entries` (order = summon order) + `stats`; `SUMMON_CAP = 4` |

Summon-zone rules:

- Cap 4: when full, **no new summon can be created**; but a **same-name summon still merges first** (merging adds no slot, so the cap is not violated; to be reviewed).
- **Same-name merge**: uses and effect points take the **maximum**, effect kind takes the **newest**, and the **original position is kept** (plan §4.4.15).
- **Usage decrements per trigger** (D12): `tick_with_triggers` decrements by 1 each trigger; at 0 the summon is **discarded immediately** (reusing `rules::ops::lifetime`).
- Timings: `SummonTiming::{Summoned, Merged, Triggered, Depleted, Discarded}` (D185); `execute_summon` executes pending effects.
- Pending: concrete execution actions (`SummonAction` / `SummonMeasure`) belong to a later summon-execution block; this block only provides measurements + the formal effect kind.

### 2.2 Enemies (`enemy/`)

```rust
EnemyDef<Tags> {
    id, name, description: Localized,      // no top-level description in the data -> Localized::EMPTY (D56)
    max_hp: Nat,                           // definition data (source of the cap)
    skills: &'static [&'static SkillDef],  // reuses character skill definitions (D121 / D162)
    tags,                                  // element / faction / weapon subclass / other weapons (D55)
}
```

- Enemy cards have **no zone and no operations** in this round: definition carrier only; runtime bearing and concrete enemies are pending (code marks `待接入`; 留空.md has no dedicated entry, recommend adding one).
- The data has a `maxenergy` field but this block does not collect it (energy caps belong to the energy block, pending).
- Descriptions are not assembled from skill text (that would be a second copy of the data).

### 2.3 Statuses (`status/`)

| Type | File | Notes |
|---|---|---|
| `StatusType` | `status/mod.rs` | `CharacterStatus` / `CombatStatus`; **both types share one status id region** (D51) and are told apart by type |
| `StatusDef<Tags>` | `status/def.rs` | `id` / `status_type` / `text: StateText` / `default_layers: Option<Nat>` (None = boolean) / `duration: Option<Nat>` / `tags`; `form()` is derived from `default_layers` |
| Formal identities (5) | `status/known.rs` | 203 combat shield / 134 character shield / 106 frozen / 116 dendro core / 117 catalyzing field; each identity holds a `&'static StatusDef` (pointer-sized, **not a ZST**: ZST static addresses can coincide, D200) |
| `ArcaneEdict` + `ARCANE_EDICT` | `status/arcane_edict.rs` | Arcane edict (K311): **no status card row → no fabricated StatusDef**; only a state identity (boolean) plus a per-player usage container |

Status types and bearing (D51 / D105 / D201):

```text
character status -> CharacterState.states (shared StateList; position CHARACTER_STATE_POS = 0)
combat status    -> CombatStatusZone (attached to the active character; transfers on switch; duration -1 per End Phase)
the status family has no zone: StatusDef is definition data, identity = static pointer to it
```

- Statuses share **one common list** `StateList` (D104 / D105): `StateEntry { state, pos, layers }`; booleans use `layers = None` (presence means "has it").
- **No third status type**: the data's "character equipment" (276 entries) conflicts with D51 → not modelled (D201, to be reviewed).
- **Tags**: `tags/status/` is empty in this round; status definitions only import already-defined tags (shield / dendro construct), the rest are `()`.

### 2.4 Key state identities (cross-file)

| Status | Identity | Form | Data / basis | Definition |
|---|---|---|---|---|
| Frozen | `FROZEN` | boolean (duration 1, to be reviewed) | status 106; S6.6 "cannot use skills" | `families/status/known.rs` |
| Stun | `STUN` | boolean | K55 + data 100001 | `families/character/skill_flow/forbidden.rs` (shared identity) |
| Petrified | `PETRIFIED` | boolean | data 116033 / 176033 (two entries, same effect) | same |
| Satiety | `SATIATED` | boolean | data 303300; S8.1 | `families/character/satiated.rs` (shared identity) |
| Shield (combat / character) | `SHIELD_COMBAT` / `SHIELD_CHARACTER` | layered | status 203 / 134 | `families/status/known.rs` |
| Dendro core / catalyzing field | `DENDRO_CORE` / `CATALYZING_FIELD` | layered (usage) | status 116 / 117 | `families/status/known.rs` |
| Damage negation | `DAMAGE_NEGATION` | layered | rulebook special entry; no standalone card | `families/character/damage_chain/statuses.rs` (shared identity) |
| Damage immunity | `DAMAGE_IMMUNITY` | boolean | K5 + card text "immune to all DMG"; no standalone card | same (shared identity) |

Bridge table (`families/character/damage_chain/statuses.rs`):

- `STATUS_ENTITIES: [StatusEntity; 8]` = 106 / 203 / 116 / 117 / 134 + 100001 stun / 116033 petrified / 303300 satiety.
- `status_of_card(CardId) -> Option<&'static dyn StateIdentity>`; `same_identity` / `identity_in` compare only `identity_address()` (D57 / D58 / D200).
- Sets: `SHIELD_STATUSES` / `REDUCTION_STATUSES` / `IMMUNITY_STATUSES`; the six hand-card statuses have `hand_status_identity` / `hand_status_of_identity` (see [[定义层-Action-Card-EN]]).

### 2.5 Status duration (D13 vs the rulebook)

- Rulebook "Duration (Rounds)": **each End Phase** -1, discarded immediately when depleted ("Each End Phase" in English).
- `rules/ops/lifetime.rs` follows the **rulebook** (`ticks_in_end_phase() = true`, `duration_after_end_phase`) and its comments explicitly note that this supersedes D13's older wording ("decrement at round start").
- Both `CombatStatusZone::tick_end_phase_with_triggers` and the support-zone equivalent tick at the End Phase.

> [!IMPORTANT]
> Usage is not duration: usage decrements **per trigger** (D12); duration decrements **per End Phase** (rulebook; D13's older wording is superseded).
> Never merge the two fields, and never implement "usage -1 at action phase start" (the reference implementation's old bug, called out by D12).

## 3. Public entry points

| Entry group | Representative symbols | Files |
|---|---|---|
| Summon definition | `SummonDef::{new, has_uses, has_effect_points, entry}`; `SummonEffectKind::ALL` | `summon/def.rs` |
| Summon zone | `SummonZone::{new, entries, len, is_full, free_slots, entry_of, entry_of_card, summon_with_triggers, tick_with_triggers, discard_with_triggers}`; `execute_summon`; `SUMMON_CAP` | `summon/zones/mod.rs` |
| Enemies | `EnemyDef::{new, has_skills, skill_count}` | `enemy/def.rs` |
| Status definition | `StatusDef::{new, text, name, description, form, is_boolean, has_duration}`; `StatusType::ALL` | `status/def.rs` / `mod.rs` |
| Formal identities | `known::{SHIELD_COMBAT, SHIELD_CHARACTER, FROZEN, DENDRO_CORE, CATALYZING_FIELD}` | `status/known.rs` |
| Arcane edict | `ArcaneEdict::{new, available, played, can_play, consume, record_play, PER_GAME}`; `ARCANE_EDICT` | `status/arcane_edict.rs` |
| Identity bridge | `statuses::{status_of_card, same_identity, identity_in, SHIELD_STATUSES, REDUCTION_STATUSES, IMMUNITY_STATUSES}` | `families/character/damage_chain/statuses.rs` |

## 4. Invariants and prohibitions

- **Usage is not duration** (D12 / rulebook "Duration (Rounds)").
- **Summon cap 4**: no new slot when full; a same-name merge adds no slot and **keeps the original position**; uses / points take the max, effect kind the newest (plan §4.4.15).
- **Statuses have one common list** (D104 / D105): no second container / numbering table / per-zone split.
- **Identity = the definition data address** (D57 / D58 / D200): compare with `same_identity`, never with `&dyn` fat pointers or ZST addresses.
- **The framework does not interpret status semantics** (D108): `StateList` / `CombatStatusZone` store identity + layers + duration only.
- **Only two status types** (D51 / D201): no "character equipment" third type.
- **Shared identities never fabricate a card id / StatusDef** (arcane edict, damage negation, damage immunity): identities without card data get static text only.
- **Enemies: definition only, no zone** in this round; do not copy character-zone logic to enemies.
- Pure functions, state unchanged on failure; numbers are `Nat` / `Fraction`; zero `f64`, zero `HashMap`.

> [!WARNING]
> Numbering statuses / building per-zone tables / using ZST self-addresses as identity breaks status merging and reaction matching (D42 / D105 / D200).

> [!NOTE]
> Satiety / stun / petrified are currently **shared identities** provided by the character family; the formal `StatusDef` belongs to the status block and only one of the two may exist (留空.md #79).

## 5. Basis (rulebook and D-numbers)

| Topic | Basis |
|---|---|
| Summon cap 4 / cannot create when full / settle in entry order | Rulebook "Game Zones IV" |
| Usage decrements per trigger, discard when depleted | Rulebook special entry "Usage"; D12 |
| Duration -1 per End Phase | Rulebook special entry "Duration (Rounds)"; code follows the rulebook, D13's older wording is superseded |
| Same-name summon merge | Plan §4.4.15 (Lead ruling) |
| Two status types share one id region | D51; rulebook "Game Zones II" |
| Shared status list / boolean presence / pointer identity | D95 / D96 / D104 / D105 / D108 / D110 / D200 |
| One arcane edict per player | Rulebook special entry "Arcane Legend" + K311; D264; 留空.md #68 / #98 / #99 |
| Satiety / frozen / stun / petrified | S8.1 / S6.6 / K55 / K58 / S8.4; 留空.md #31 / #79 / #80 / #82 |
| Enemy cards | data `tcgenemycards`; runtime bearing not designed (pending) |

### 5.1 Documentation vs code mismatches (for review)

> [!NOTE]
> The current code and the rulebook win over the documents below.

1. `决策日志.md` **D13** says "duration decrements at round start", while the rulebook says "each End Phase"; `rules/ops/lifetime.rs` follows the rulebook and notes the supersession — the decision log should get a correction entry.
2. `结构.md` implies `families/status/` owns status zones; actually bearing is in the character family (`CharacterState.states` / `CombatStatusZone`), and `families/status/` only has definitions and identities.
3. The formal status definitions for stun / petrified / satiety are not yet in `families/status/known.rs`; the character family provides shared identities for now (known debt, 留空.md #79).

## 6. Common misuse

> [!WARNING]
> Most of the patterns below do not fail at the type level, but they change settlement results.

1. **Implementing "usage -1" at action-phase start**: the reference implementation's old bug (named by D12); usage is per trigger, duration is per End Phase.
2. **Creating a new slot for a same-name summon**: merge instead (max uses / points, newest kind, same position).
3. **Numbering statuses / per-zone tables / a second list**: violates D42 / D105.
4. **Using ZST self-addresses as identity**: different ZST statics may share an address → broken merging / reaction matching (D200); always use `identity_address()`.
5. **Treating the arcane edict as a status card**: no card id, no `StatusDef`; decide with `ArcaneEdict::can_play`.
6. **Creating another identity for satiety / stun / petrified**: they are shared identities now; the formal definition belongs to the status block and only one may exist (留空.md #79).
7. **Treating the status type as a third "character equipment" type**: present in data, deliberately not modelled (D201).
8. **Copying the character zone for enemies**: enemy runtime bearing is not designed yet.

## 7. Tests

| File | Representative tests |
|---|---|
| `summon/def.rs` | `summon_def_carries_id_text_kind_points_uses_and_tags`, `entry_carries_the_def_measurements_into_the_zone_entry` |
| `summon/zones/mod.rs` | `cap_is_four_and_fifth_is_rejected_without_state_change`, `same_card_merges_uses_points_and_keeps_kind_newest`, `merge_keeps_position_and_works_when_full`, `tick_decrements_uses_and_discards_at_zero` |
| `enemy/def.rs` | `enemy_def_carries_id_name_description_hp_tags_and_skills`, `enemy_def_reuses_skill_defs_in_data_order` |
| `status/def.rs` | `status_def_carries_id_type_text_layers_duration_and_tags`, `form_is_derived_from_default_layers_only` |
| `status/known.rs` | `known_status_defs_use_the_data_ids_and_types`, `identities_are_distinct_static_instances_with_one_text_copy` |
| `status/arcane_edict.rs` | `fresh_container_allows_arcane_and_records_play`, `consumed_edict_blocks_arcane_with_no_edict` |
| `families/character/damage_chain/statuses.rs` | `keyword_and_card_statuses_are_registered_by_their_data_ids` (bridge entries 100001 / 116033 / 303300) |
| `families/character/satiated.rs` | `satiated_identity_comes_from_the_status_data`, `food_effect_grants_satiated_once_and_blocks_food_targeting` |

## 8. Pending and to be verified

- **Enemy runtime bearing / energy cap**: code marks `待接入`; 留空.md has no dedicated entry (recommend adding one).
- **Formal `StatusDef` for satiety / stun / petrified**: shared identities now; #79 requires choosing one of the two (no coexistence); wording differences #80; the two petrified data entries share one identity #82.
- **Concrete ward identities** (cryo/electro/hydro/pyro wards, surge/thunder/flame wards, conditional immunity of "Weakness Exposed"): #31.
- **Third status type "character equipment"**: not modelled, to be reviewed #23.
- **Hand-card status identities and descriptions**: #10 / #106 / #115.
- **Arcane edict**: container owner / check vs play-condition order / whether it shows as a status: #68 / #98 / #99.
- **Stack caps for summons / hand-card statuses** (`stack_cap` / `stack_limit`): #70 / #71 / #72.
- **Elemental transmutation**: #108 / #118.
- **Duration vs D13**: code follows the rulebook (End Phase); D13's older wording is superseded — the decision log should get a correction entry.

---
Last verified: 2026-10-19 (code: `crates/definitions/src/rules/ops/lifetime.rs::duration_after_end_phase`)
