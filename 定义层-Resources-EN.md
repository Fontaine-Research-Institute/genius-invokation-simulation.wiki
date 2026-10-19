# Definitions Layer: Resources

> [[定义层-Resources|中文]] · English

*Scope: the dice pool (pure counting), the three cost classes, afford / pay, on-demand expansion and query snapshots of folded groups, and the current elemental dice cost of action cards.*

---

## 1. Responsibility

The resources layer owns "things that get spent": the dice pool is pure counting (not an entity); it provides the three cost classes, `can_afford` / `pay`, on-demand expansion and query snapshots of folded groups; the "current elemental dice cost" of action cards lives in the sibling cost block. Id / element conventions are in [[定义层-Base-EN]].

## 2. Key concepts and types

| Concept | File | Notes |
|---|---|---|
| `DieFace` | `crates/definitions/src/resources/dice/mod.rs` | Eight die faces (seven elements + omni); `element` / `is_omni` / `from_element` |
| `DicePool` | same | Three blocks: `omni` + `folded` (same-color groups with unknown color) + `known` (expanded concrete colors); fields private |
| `FoldedGroup` | same | `size` + `color_mass: [ExactNat128; 7]` (true conditional probability mass) + `source`; same-source groups must expand together |
| `DiceSnapshot` | same | Fixed query snapshot: `omni` / `known` / `folded` + `expanded` sampled for this query |
| `CostComponent` / `CostDelta` | same | Three cost classes (specific element / same color / any) and cost deltas |
| `CurrentCost` | `crates/definitions/src/families/action_card/areas/cost.rs` | Current cost of an action card = base cost + increases / decreases |

> [!NOTE]
> The dice pool occupies no entity area and allocates no entity ids (D47); cap 16; no floating point — probability masses are `ExactNat128` / `Fraction`.
> Random generation only returns branches and probabilities; **sampling happens only in `all_dice` queries** (D146 / D149).

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `DicePool::{empty, new, total, add, remove, convert}` | `resources/dice/mod.rs` | Construct / count / add / remove / convert; `add` and `new` truncate at cap 16 |
| `DicePool::{expand_source, condition}` | same | Expand same-source groups together / condition on a predicate; both return branches + exact probabilities |
| `DicePool::{can_afford, pay, all_dice}` | same | "Possibly enough" check; deterministic deduction; query snapshot |
| `DicePool::{generate_random, generate}` | same | Random n dice / generated from an ordered content expression |
| `validate_cost` / `apply_delta` | same | Validate a cost (panics on illegal combinations); apply one delta |
| `CurrentCost::{new, base, deltas, current, total, with_delta, with_increase, with_decrease}` | `families/action_card/areas/cost.rs` | Pure data for the current cost |

## 4. Invariants and prohibitions

> [!IMPORTANT]
> `pay` is deterministic: folded groups must be expanded before paying for specific / same colors, so `can_afford == true` does not guarantee `pay` succeeds.
> `SameColor` costs require the caller to pass `same_color`; without it the result is `None` (no guessing).

- The dice pool is pure counting: never allocate entity ids or put dice in an entity area.
- Cap 16: `add` / `new` / generation all truncate; `new` normalizes omni -> concrete colors (element order) -> folded groups (source, size).
- Multiple folded groups from one random event must expand together and be treated as the same color (D148); never sample them independently.
- Probabilities are exact fractions / integer masses; floating point is forbidden; sampling goes only through the engine `Rng`.
- Every operation returns a new `DicePool` and never mutates its input.

## 5. Basis (rulebook and D-numbers)

> [!NOTE]
> Evidence priority: rulebook > authoritative keywords > card text > reference implementations. All numbers are in `决策日志.md`.

| Number | Conclusion |
|---|---|
| D46 / D47 | Dice are counts, expanded on demand; cap 16; payment only deducts counts |
| D48 / D49 | Non-omni dice are grouped by color; three-block representation + expansion rules |
| D117 / D121 | Tuning = conversion (not gain); a target must be specified |
| D139 / D140 / D141 / D148 | Generation takes n, optionally basic-only; ordered expressions; same-source folded groups |
| D146 / D149 | Queries sample using the true conditional probability of the current position; snapshots keep folded groups |
| D156 / D158 / D159 | Exact probability family; no floating point |
| D168 / D169 | Three cost classes and deduction order ① -> ② -> ③ |

## 6. Common misuse

> [!WARNING]
> These patterns turn "looks affordable" into a runtime `None` / panic; check folded groups and cost legality first.

1. Calling `expect` on `pay` after `can_afford`: `pay` returns `None` while folded groups are unexpanded.
2. Passing `None` for `SameColor` and expecting automatic color choice: this module does not guess.
3. Treating `all_dice`'s `expanded` as stable: every query re-samples; only `folded` is preserved as-is.
4. Mutating `DicePool` fields directly: they are private; use `add/remove/convert/pay/new`.
5. Putting two ① components with different elements into one cost: `validate_cost` panics (logic error).

## 7. Tests

| File | Tests |
|---|---|
| `resources/dice/mod.rs` | `add_stops_at_cap`, `constructor_normalizes_and_caps`, `can_afford_uses_omni_and_possible_folded`, `pay_is_deterministic_and_needs_same_color`, `all_dice_returns_owned_snapshot`, `expand_source_uses_stored_mass_not_uniform`, `condition_enumerates_hidden_joint_colors`, `delta_*` |
| `resources/dice/parse.rs` | `random_two_basic_folds_into_count_vectors`, `content_slot_order_does_not_change_result`, `fold_branches_merges_equivalent_pools` |

## 8. Not yet wired and to be verified

- `留空.md#1`: the rulebook does not specify payment priority when cost increases and decreases coexist; the caller defines the sequence.
- `留空.md#9`: the automatic selection algorithm for unspecified tuning targets is explicitly not implemented.
- `留空.md#37`: the priority between "illegal target" and "not enough dice" is unspecified (flow validates the target before paying).
- `留空.md#38`: whether source dice may be omni / same-face conversion is unspecified; currently unrestricted.
- `留空.md#45` / `#58`: the current-cost table is not synchronized when new cards are drawn / reaction results are written back.

---

Last verified: 2026-10-19 (code: crates/definitions/src/resources/dice/mod.rs:DicePool)
