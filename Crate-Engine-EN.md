# Crate-Engine (Mechanism Primitives)

> [[Crate-Engine|中文]] · English

*Scope: the `engine` crate's responsibility, modules and public entry points, invariants, basis, test locations, and pending work.*

---

## 1. Responsibility

The mechanism-primitive crate: it provides only the low-level pieces that carry no game semantics — numbers, ids, entities, area containers, randomness and choice, exact fractions, and statistics. It has zero dependencies by default; upper layers (`definitions` / `cards` / `simulation`) depend on it, and it depends on no business crate.

- Directory: `new/crates/engine/`
- package / lib: `gi-genius-invokation-engine` / `gi_genius_invokation_engine`

## 2. Key Concepts and Types

| Concept | Location | Notes |
|---|---|---|
| Saturating numeric family | `src/nat.rs`: `Nat8/16/32/64/128`, default `Nat = Nat32` | add / sub / mul saturate (overflow stops at `MAX`, subtraction stops at `ZERO`, no panic); division by zero panics (D44 / D36 / D37) |
| Exact numeric family | `src/nat.rs`: `ExactNat8/16/32/64/128`, default `ExactNat = ExactNat128` | add / sub / mul panic on overflow or underflow (D153); used by probabilities and fractions (D152 / D156) |
| Arithmetic macros | `src/nat.rs`: `nadd!` / `nsub!` / `nmul!` / `ndiv!` | one set of names for both families; semantics follow the type (D155) |
| Entity id | `src/id.rs`: `EntityId = Nat` | monotonic, never-reused serial number; the engine does not record areas (D42) |
| List index | `src/id.rs`: `ActionId = u32` | "which item in a list"; never participates in numeric arithmetic |
| Entity table | `src/entity.rs`: `EntityTable` | allocates ids only: `alloc` / `len` / `is_empty` |
| Area containers | `src/area.rs`: `Area` (multi-entity), `SingleArea` (single entity = a variable) | no identity, no numbering, no registration; they are state field types (D42) |
| Choice primitive | `src/select.rs`: `SelectionSource<S>` + `enumerate_select` | takes only "a list and a count", no `who` (D25); list shape belongs to each block's `parse.rs` (D26) |
| Random primitive | `src/random.rs`: `DedupFn` / `enumerate_random` / `enumerate_random_weighted` | pure enumeration, does not consume the PRNG; branch probabilities are `Fraction` (D149 / D158) |
| Exact fraction | `src/prob.rs`: `Fraction` / `total` / `normalize` / `pick_index` | numerator / denominator `ExactNat128`; auto-reduced; zero denominator panics |
| Random source | `src/rng.rs`: `Rng` | SplitMix64; externally only `next_u128` / `next_below_u128` (rejection sampling, D160) |
| Statistics | `src/stats.rs`: `Counter` / `Seq<T>` | plain value fields owned by areas, read-only outside (D181-D183) |
| Solver interface | `src/rules.rs`: `GameRules<S>` / `GameResult<P>` / `ActionList` | compiled only with feature `rules` (D24); includes `BothLose` (D267) |

**Cargo features**

| Feature | Meaning |
|---|---|
| default (empty) | zero external dependencies |
| `rules` | compiles `src/rules.rs` (solver interface) |
| `dedup` | enables probability dedup (fewer branches only; never changes the distribution) |
| `opt-all` | all computation optimizations (currently `= ["dedup"]`) |
| `dll` | mechanism dll loading (`dep:libloading`) — `src/load.rs` does not exist yet, so enabling it breaks the build |

## 3. Public Entry Points

`src/lib.rs` re-exports `Area` / `SingleArea` / `EntityTable` / `ActionId` / `EntityId` / `Nat` / `enumerate_random` / `DedupFn` / `enumerate_select` / `SelectionSource`; other modules are used by path.

| Entry point | Signature highlights |
|---|---|
| `Nat` / `ExactNat` | `ZERO` / `MAX` / `const fn new` / `get`; saturating or exact `add/sub/mul`; division by zero panics |
| `EntityTable` | `new` / `alloc(&mut self) -> EntityId` / `len` / `is_empty` |
| `Area` / `SingleArea` | `push` / `take_at` (swap_remove) / `remove` / `as_slice`; `get` / `set` / `clear` |
| `SelectionSource<S>` | `len` / `is_empty` / `apply(&self, &S, usize) -> (S, Fraction)` |
| `enumerate_select` | `(state, list, count: Nat) -> Vec<(S, Fraction)>` |
| `enumerate_random` | `(state, list, repeatable, all_same, times, dedup) -> Vec<(S, Fraction)>` |
| `enumerate_random_weighted` | adds `weights: Option<&[Fraction]>` |
| `Fraction` | `new(num, den)` (zero denominator panics) / `exact_add` / `exact_mul` / `exact_div` / `cmp_value` |
| `Rng` | `from_seed(u64)` / `next_u128()` / `next_below_u128(n)` (`n == 0` panics) |
| `Counter` / `Seq<T>` | counter add / sub / clear; sequence push / get / iter / as_slice |
| `GameRules<S>` | `type Player` + `to_move` / `terminal` / `actions` / `evaluate` (feature `rules`) |

**Boundary behavior (hard-coded)**

| Case | Result |
|---|---|
| `times == 0` / `list.len() == 0` | empty `Vec` |
| `all_same == true` | pick one item once, all draws use it; result length = `list.len()` (takes priority over the next rule) |
| `repeatable == false` and `times > list.len()` | empty `Vec` (no panic) |
| `count == 1` (choice) | `list.len()` branches, each `1/len` exact |
| `count > 1` (choice) | empty `Vec` (D25 undecided; no panic) |
| weight length mismatch / total weight zero | empty `Vec` (no panic) |
| fraction denominator 0 / division by zero / `next_below_u128(0)` | panic (a logic error, D44) |

## 4. Invariants and Prohibitions

> [!IMPORTANT]
> The engine has mechanisms, not semantics: it knows nothing about cards, summons, supports, damage, reactions, costs, or phases.
> There is no `Side` (D29 / D34) and no area id, area table, or entity-to-area table (D42).

- Zero external dependencies by default; the only exception is `libloading` under feature `dll` (`load.rs` is not implemented yet).
- Probabilities are always exact: branch probabilities and dedup weights are `Fraction`; each branch's probabilities sum to 1; dedup merges equivalent branches and adds weights, so the sum is preserved.
- Feature switches affect performance only, never the distribution: with `dedup` off the dedup argument is ignored, producing more branches but the same distribution.
- Enumeration never consumes the RNG: `enumerate_random` / `enumerate_select` are pure; only sampling uses `Rng` (D149).
- No new numeric types or arithmetic macros: the stats module explicitly does not extend the `Nat` family (D181).
- No global mutable state, no interior mutability (stat containers are the same).

## 5. Basis (Rulebook and D Numbers)

The engine is a mechanism layer and does not read the rulebook; its behavior comes entirely from the decision log.

| Topic | Basis |
|---|---|
| Dedup function pointer + feature switch | D1 / D3 |
| Solver interface not compiled by default | D24 |
| Choice has no `who`; list shape belongs to each `parse.rs` | D25 / D26 |
| Sides are not numbered; two named instances; no `Side` | D29 / D34 |
| `Nat` family / `Nat = Nat32` / registration for non-default widths | D36 / D37 |
| Area = state variable; no area id; no ownership table | D42 |
| Division by zero panics | D44 |
| Randomness split (pure enumeration; RNG only for sampling) | D149 / D150 / D151 |
| Exact fractions / exact family / type-dispatched macros | D152 / D153 / D155 / D156 |
| Exact external API, zero f64 repo-wide, `u128` random source | D158 / D159 / D160 |
| Stat primitives / area-owned / read-only outside | D181 / D182 / D183 |
| `GameResult::BothLose` (mutual defeat) | D267 / D268 |
| Boundary behavior table | `分工计划.md` section 4.2 |

## 6. Common Misuse

> [!WARNING]
> Do not add game concepts, `Side`, or `AreaId` to `engine`, and do not expect `enumerate_select` to pick multiple items (`count > 1` returns empty).

- Assuming dedup changes the probability distribution: it merges equivalent branches only and preserves the sum.
- Assuming `enumerate_random` consumes random numbers: it is pure.
- Using `f64` / 64-bit randomness / saturating semantics for probabilities: use `Fraction` (`ExactNat128`) and `u128`.
- Trying to find an entity's area via `EntityTable`: it cannot, and it should not (D42).
- Assuming the `rules` module exists: it requires `--features rules`.
- Enabling the `dll` feature: `load.rs` is missing, so the build fails.

## 7. Tests

- All tests: `cargo test --offline -p gi-genius-invokation-engine`, currently 184 (unit tests plus three integration files).
- Representative cases (`file::module::test_name`):

| Test | Coverage |
|---|---|
| `engine/src/nat.rs::nat::tests::add_saturates_on_overflow` | all five saturating widths |
| `engine/src/nat.rs::nat::exact_nat_tests::exact_width_nat128::add_overflow_by_method_panics` | exact-family overflow panic |
| `engine/src/prob.rs::prob::tests::normalize_gives_exact_proportions_summing_to_one` | exact normalization |
| `engine/src/random.rs::random::tests::none_weights_is_bit_identical_to_plain_enumerate_random` | weighted equals unweighted |
| `engine/src/random.rs::random::tests::dedup_fn_is_ignored_without_feature` | dedup-off distribution |
| `engine/src/rng.rs::rng::tests::next_u64_matches_splitmix64_reference_vectors` | PRNG algorithm pinned |
| `engine/tests/entity_area.rs::alloc_keeps_growing_and_never_reuses` | monotonic, non-reused entity ids |
| `engine/tests/select.rs::count_two_is_empty_and_does_not_panic` | undecided multi-select returns empty |

> [!NOTE]
> `tools/check_*.py` scans only upper crates such as definitions, not engine (section 8.3).

## 8. Pending Work and Field Verification

| No. | Item |
|---|---|
| #5 | Engine `DedupFn` has no context (folding currently happens as post-merge on the definitions side, D87) |
| #13 | `GameRules::evaluate` returns unsigned `ExactNat128`; a solver needing negative evaluations would need an exact signed type |
| #14 | Floating point is allowed only outside the core crates; `Fraction::to_f64` has been removed |
| #43 | `GameRules::to_move` / `actions` / `evaluate` are still placeholders |
| #44 | Whether the `definitions` `rules` feature is covered in CI — to be confirmed (`ci.yml` currently enables it via workspace features) |
| no number | `src/load.rs` for feature `dll` does not exist, so enabling it breaks the build (recorded in D226; the CI comment states dll is not enabled) |

---

Last reviewed: 2026-10-19 (code: `new/crates/engine/src/lib.rs:pub mod`)
