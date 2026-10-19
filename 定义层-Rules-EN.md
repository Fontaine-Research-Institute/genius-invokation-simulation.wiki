# Definitions Layer: Rules

> [[定义层-Rules|中文]] · English

*Scope: the unified static rule table for L1 card families / L2 types / L3 tags (`RuleRow` + `BaseRule`) and how the pure functions under `rules/ops/` are organized.*

---

## 1. Responsibility

Unify the **basic operations** of the three layers (family / type / tag) into one static rule table; each row only declares mechanism, stages, filter roles, and evidence, while the concrete operations are pure functions under `rules/ops/`. This layer holds no state and creates no containers (D20).

## 2. Key concepts and types

| Concept | File | Notes |
|---|---|---|
| `Layer` / `RuleKind` / `Stage` / `QueryRole` / `RuleOp` | `crates/definitions/src/rules/mod.rs` | Layer; mechanism vs classification-only; active stages; filter roles; which group of basic operations |
| `RuleRow` | same | One shape for all three layers: `layer/kind/ops/stages/query_roles/evidence/basis` + optional data (slots / numbers / opening hook / damage role / query policy, etc.) |
| `BaseRule` | same | Unified accessors; only implementation = `RuleRow`; consumers depend on the trait only |
| `Evidence` / `NumRule` / `OpeningSpec` / `DamageRole` / `RuleName` | same | Card id + one-line card text; rule number (Nat); opening hook; shield / reduction role; names from generated data or the single mapping |
| Three-layer tables | `families.rs` / `types.rs` / `tags_action.rs` / `tags_character.rs` / `tags_summon_enemy.rs` | Each exposes `pub static ROWS: &[RuleRow]`; `rows()` concatenates family -> type -> tag |
| Basic operations | `crates/definitions/src/rules/ops/*.rs` | 14 pure-function modules: `equip` / `support` / `damage` / `lifetime` / `opening` / `order` / `query` / `resonance` / `adventure` / `simulanka` / `arkhe` / `stage` / `food` / `arcane` |

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `rows()` / `all_rows()` | `rules/mod.rs` | Iterate the full table (family -> type -> tag) |
| `row_of_tag` / `row_of_family` / `row_of_action_card_type` / `row_of_status_type` | same | Look up a row by tag / family / action-card type / status type |
| `family_name(family)` | same | The single mapping for family display names |
| `trait BaseRule` | same | `layer/name/kind/ops/stages/query_roles/evidence/basis/tag/slots/nums/opening/support_cap/damage/query_policy` |
| `rules::ops::*` | `rules/ops/` | Pure-function modules mapping one-to-one to `RuleOp` |

## 4. Invariants and prohibitions

> [!IMPORTANT]
> This layer holds no state and creates no containers: area state belongs to each block; ops only do "check + result" (D20).
> Every row must have `evidence` or `basis`; mechanism rows must declare `ops`, while classification-only rows must not.

- Tag rows cover every tag except the "automaton card"; automaton cards get no row and no implementation.
- Numbers are always `Nat`; this layer does no probability arithmetic — randomness is exposed only as ranges / sets, sampling goes through the engine.
- Row names are not duplicated: tags / types use generated text pointers; family names go only through `family_name`.
- For a new mechanism, check existing `RuleOp` / pure-function modules first; never scatter special cases around the table.

## 5. Basis (rulebook and D-numbers)

> [!NOTE]
> Evidence priority: rulebook > authoritative keywords > card text; reference implementations are not read (D122).
> When the rulebook conflicts with an older decision, the rulebook wins (e.g. duration now ticks at end phase).

| Number | Conclusion |
|---|---|
| D20 | The framework provides interfaces only; check / result are pure functions with no state |
| D122 | Organization and evidence sources of `rules/ops/` |
| D108 | This layer does not interpret concrete state semantics, it only declares mechanisms |
| D240 | Concrete card effects are not in this layer (they live in the cards crate) |

## 6. Common misuse

> [!WARNING]
> Bypassing the table with special cases breaks both traversability and testability; coverage is pinned by tests.

1. Creating areas / caching state inside ops: violates D20.
2. Matching `RuleRow` fields directly for special cases: use `BaseRule` accessors.
3. Declaring `ops` on a classification-only tag: tests fail; classification tags only have `query_roles`.
4. Adding a tag but forgetting a row in `tags_*/ROWS`: `tag_rows_cover_every_tag_except_automaton` catches it.
5. Using an `evidence` card id for arithmetic: it is for audit / display only.

## 7. Tests

| File | Tests |
|---|---|
| `rules/mod.rs` | `table_covers_all_three_layers`, `tag_rows_cover_every_tag_except_automaton`, `every_row_has_evidence_or_basis`, `classification_rows_have_no_operations`, `mechanism_rows_declare_operations`, `every_rule_op_is_declared_by_some_row`, `lookups_work_for_families_and_types`, `numeric_rules_are_positive`, `query_policy_rows_match_query_module`, `opening_hooks_are_attached_to_expected_rows` |
| `rules/ops/*.rs` | e.g. `equip.rs::matching_weapon_attaches_to_empty_slot`, `support.rs::support_zone_cap_is_four`, `lifetime.rs::duration_ticks_at_end_phase_only`, `order.rs::five_sources_are_in_rulebook_order`, `damage.rs::shield_absorbs_then_reduction_subtracts` |

## 8. Not yet wired and to be verified

- `留空.md#15`: the unified three-layer still has items needing state blocks (settlement-order scheduling, end-phase duration / usage ticking, opening mulligan, first-character choice, defeat / avoid-defeat / form change, support-full-4 branch, summon zone full, elemental transmutation timing).
- `留空.md#63`: self-playing modes (charging / extra action / level ascension) are not merged into the normal flow and are out of scope for this stage.
- `留空.md#66`: two review items — the F7 timing call site and F10 end-phase ordering.
- `留空.md#70` / `#71`: Z15 overflow handling and the summon "layers vs usage" convention need in-game verification.

---

Last verified: 2026-10-19 (code: crates/definitions/src/rules/mod.rs:RuleRow)
