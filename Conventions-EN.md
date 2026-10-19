# Design Conventions Quick Reference

> [[Conventions|中文]] · English

*Scope: hard conventions to check before writing code; each item gives the requirement, rationale, locations, counterexamples, and basis.*

---

## 1. Types Define Identity: Zero-Sized Types + Pointer Identity

**Requirement**

- A tag is one zero-sized type in one file (D54); it is not an enum constant, a string, or a number.
- A tag's runtime identity is the pointer to its single piece of static data (D57 / D58); the tag file's `data()` returns a reference only and contains no literals.
- State / reaction identity comparisons always use `identity_address()` (a `*const ()` pointing at the definition data), compared with `std::ptr::eq` / `std::ptr::addr_eq` (D199 / D200 / D202).
- Except card ids (which must remain numbers), every id disappears after compilation (D41): no `TypeId`, no string keys, no numeric ids.

**Locations**

| Content | Location |
|---|---|
| Tag type + `data()` | `definitions/src/tags/action_card/support/location.rs` |
| Single source of tag data | `TAGS` in `definitions/src/generated/mod.rs` (one field per tag) |
| State identity | `identity_address()` in `definitions/src/status/def.rs` and `status/state.rs` |
| Reaction identity | `ReactionIdentity::identity_address()` in `definitions/src/reactions/mod.rs` |

> [!WARNING]
> Different zero-sized statics can share the same address; comparing `ptr::addr_eq` / `ptr::eq` on the ZSTs themselves merges distinct identities (measured in D200).
> Identity must land on the address of the definition data.

## 2. A Single Source of Data

**Requirement**

- Each tag has exactly one piece of static data; access is by field (`TAGS.location.name`), never arrays, index tables, name-to-index maps, or `HashMap` (D64 / D67).
- Tag files must not contain name string literals; they reference generated data only (a test guards this, D64).
- One format has one definition site: `CostComponent` belongs to the dice module and others only re-export it (D161); source-embedding macros and types belong to `definitions`, and only the summary table travels with the crate (D242).

> [!TIP]
> When "convenient access" seems necessary, first ask whether a single copy already exists; if so, use it instead of copying.

## 3. Pure Functions + `Option` / `Result`

**Requirement**

- Public entry points are pure: take `&DefState` and return a new `DefState` (with pending work / branches + exact probabilities when needed); failures return `Err` or `None`.
- Inputs are untouched byte for byte; internally you may `clone` first, and that clone becomes the return value.
- `&mut` appears only inside executors (for example `flow::pending::execute_pending` calling each area's `execute_*`); the public shape stays pure.
- Multiple branches use `Vec<(DefState, Fraction)>`; never sample and never merge probabilities implicitly.

> [!IMPORTANT]
> The rationale is in `definitions/src/state/flows/mod.rs`: search must branch, insertion-based settlement must be able to "return without executing", and rollback / comparison / unit tests require unchanged inputs.

## 4. Zero Floating Point

**Requirement**

- `crates/` contains no `f64` (D159; `grep -r "f64" new/crates` must yield zero hits).
- Probabilities, weights, and probability mass are always `Fraction` (numerator / denominator `ExactNat128`; D152 / D153 / D158).
- The random source exposes 128-bit integers only: `Rng::next_u128` / `Rng::next_below_u128` (D160).
- Observation points expand into concrete branches with exact probabilities; never sample (D190).

> [!NOTE]
> Only a future external display or solver boundary may convert to floating point once, and never inside the core crates (pending item #14).

## 5. Nat and ExactNat

| Requirement | Detail | Basis |
|---|---|---|
| Business numbers default to `Nat` = `Nat32` (saturating) | Other widths (`Nat8/16/64/128`) only for deliberate designs and must be registered in `不入库/nat-宽度统计.md` | D37 |
| Probability-related values use `ExactNat` = `ExactNat128` (exact) | Add / sub / mul panic on overflow or underflow | D153 / D156 |
| Arithmetic macros are shared by both families | `nadd!` / `nsub!` / `nmul!` / `ndiv!`; semantics follow the type | D155 |
| No bare integers or bare `+ - * /` | `definitions` / `cards` deny `clippy::arithmetic_side_effects`; three scanners also advise | Section 8.3 |

> [!WARNING]
> Counterexamples: `let hp: u32 = 10;`, `let n = 2 + 3;`, using saturating `Nat` for probabilities, adding a `Nat64` without registration.

## 6. Saturating Arithmetic

**Requirement**

- Saturating family: add / sub / mul saturate; overflow stops at `MAX` and underflow stops at `ZERO`, without panicking (overflow is normal business).
- Division is the only operation that can crash: a zero divisor panics (D44; `Div` and `ndiv!` agree, debug and release alike).
- No `div_or_zero` / `saturating_div` variants (D44).

**Locations**: `engine/src/nat.rs` `saturating_add/sub/mul`, `Div`, and the four macros; `Fraction::new` panics on a zero denominator.

> [!WARNING]
> Do not rely on "overflow panics" to find business errors, and do not hand-wrap with `max/min` instead of saturating semantics.

## 7. A Step Is Atomic

**Requirement**

- A step is every action inside one observable effect (including multiple targets, multiple instances, per-card processing, and Repeat), executed in written order (D204 / D207 / D208 / D209).
- No foreign settlement may be inserted inside a step (triggers, other effects, sub-settlements).
- Triggers and pending work are dispatched and executed only at step ends; `timeline::Resolution::insert` is allowed only between steps.
- A step is both the display unit and the non-interruptible atomic settlement unit.

**Locations**: `definitions/src/keywords/step.rs`, the hard constraints in `keywords/mod.rs`, and the step-end flush in `flow/skill_use.rs`.

> [!IMPORTANT]
> Counterexamples: executing pending work or inserting a sub-settlement inside a keyword function; reading "a step" as "one action".

## 8. Effects Are Function Pointers

**Requirement**

- A trigger entry is: timing key + `owner` + `source_kind` + `entry` + condition function pointer + effect function pointer.
- A registry is a plain value (one instance per side, stored in a state field); there is no global singleton, no `TypeId`, and no string key (D185).
- `dispatch` only matches timings/conditions and sorts; it never executes effects (D186). Execution belongs to the caller.
- Multiple instances of the same card all register into the same family registry; use `owner` for instance filtering inside the effect function.

**Locations**: `definitions/src/timeline/trigger.rs`, `timeline/mod.rs` (`dispatch` / `resolve`); the single order constant source is `rules/ops/order.rs`.

> [!WARNING]
> Do not register closures, trait objects, or effect-data enums; do not execute effects inside `dispatch`; do not create one registry per instance.

## 9. Record API

**Requirement**

- The unified recorder lives in `definitions/src/records/`: `Record<T> { step: Nat, content: T }`, `Recorder<T>::push / entries / step_entries / render`.
- The recorder presets no kind or field; display is defined by the content type implementing `ShowRecord` (D224).
- Each module's record content type lives in its own file (D225): `keywords/record.rs`, `damage_chain/record.rs`, `zones/record.rs`, `flow/record.rs`, ...; `push` calls stay in the business code.
- Feature `records` is on by default; when off, `Recorder` is a zero-sized type and `push` is a no-op, with no effect on settlement.

**Entry points**: the `_recorded` wrappers (for example `flow::recorded::use_skill_me_recorded`).

> [!WARNING]
> Do not define business enums or fixed fields in `records`; do not build parallel record formats per module or call `println!` directly.

## 10. Sides Are Not Numbered; Areas Are Variables

**Requirement**

- A side is one of two named instances of the same structure (`me` / `opp`); every "do it for one side" entry point appears in pairs (`xxx_me` / `xxx_opp`) sharing one implementation.
- Do not pass `Side`, do not use `[T; 2]` with indices, and do not encode sides as 0/1.
- An area is a field in state: no area id, no area table, and the engine never records which area an entity belongs to; containers are only `Area` / `SingleArea`.

**Locations**: `definitions/src/state/def_state.rs`, `state/player.rs`; `engine/src/area.rs` / `entity.rs`.

> [!WARNING]
> Do not introduce a `Side` enum and pass it around inside `definitions`; do not use `players[0]` / `players[1]` for sides.

## 11. Settlement Order and Insertion

**Requirement**

- Within one timing, the workspace-root `结算顺序.md` is the single authority (provisional); the order constants exist only in `rules/ops/order.rs`.
- Settlement is insertion-based, not a stack: frames + `cursor`; after a sub-settlement, execution resumes at the insertion point; insertion never reorders the parent settlement (D196).

**Locations**: `definitions/src/timeline/mod.rs`, `timeline/suspend.rs`, `rules/ops/order.rs`.

> [!WARNING]
> Do not duplicate the "character card -> ... -> support card" order table elsewhere; do not implement trigger queues with a LIFO stack.

## 12. Related Pages

| Page | Content |
|---|---|
| [[Architecture-EN]] | dependency direction, data flow, known documentation deviations |
| [[Crate-Engine-EN]] | numeric, fraction, and random primitives |
| [[定义层-Keywords-EN]] | steps and keyword functions |
| [[定义层-Timeline-EN]] | trigger registration and insertion-based settlement |
| [[定义层-Records-EN]] | recorder implementation |

---

Last reviewed: 2026-10-19 (code: `new/crates/definitions/src/keywords/step.rs:Step`)
