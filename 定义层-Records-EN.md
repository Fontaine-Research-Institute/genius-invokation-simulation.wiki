# Definitions Layer: Records

> [[定义层-Records|中文]] · English

*Scope: the unified record API — the `Record<T>` / `Recorder<T>` / `ShowRecord` contract, per-module content types, and zero-overhead behavior when the feature is off.*

---

## 1. Responsibility

The unified record API: a very thin generic container of "which step + arbitrary content"; content types and display are defined by each module. When feature `records` is off, `Recorder` is zero-sized and `push` is a no-op, without affecting settlement.

## 2. Key concepts and types

| Concept | File | Notes |
|---|---|---|
| `Record<T>` | `crates/definitions/src/records/mod.rs` | One record: `step: Nat` + `content: T` |
| `Recorder<T>` | same | Single writer `push`; read-only `entries`; `clear` / `len` / `is_empty` / `step_entries` |
| `ShowRecord` | same | Content types implement `show(&self, out: &mut String)`; the recorder presets no kinds / fields |
| feature `records` | `crates/definitions/Cargo.toml` | On by default; off -> zero-sized `Recorder`, `push` discards, `entries` always empty |

Per-module content types (one `record.rs` per module, D225):

| Module | File | Content type |
|---|---|---|
| Keywords | `keywords/record.rs` | `KeywordRecord` |
| Damage chain | `families/character/damage_chain/record.rs` | `DamageChainRecord` |
| Flow | `flow/record.rs` | `FlowRecord` |
| Character zone / combat status / equipment | `families/character/zones/record.rs` | `CharacterZoneRecord` |
| Summon zone | `families/summon/zones/record.rs` | `SummonZoneRecord` |
| Support zone / hand-card states / current cost | `families/action_card/areas/record.rs` | `SupportRecord` / `HandCardStateRecord` / `CostRecord` |
| Deck / hand | `families/action_card/zones/{pile,hand}/record.rs` | `PileRecord` / `HandRecord` |

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `Record::new(step, content)` | `records/mod.rs` | `const` construction of one record |
| `Recorder::{new, push, entries, clear, len, is_empty, step_entries}` | same | Write / read-only / clear / filter by step |
| `impl<T> Default for Recorder<T>` | same | Equivalent to `new()` |
| `trait ShowRecord` | same | Content types implement display themselves |
| `type XRecorder = Recorder<XRecord>` and `*_recorded` entries | each module's `record.rs` | Module-specific recorders / recorded entry points |

## 4. Invariants and prohibitions

> [!IMPORTANT]
> The step number is supplied by the writer: the recorder never infers the current step; multiple contents of one action may share a step.
> Records only observe; they never change settlement. When the feature is off, no behavior may depend on recording being enabled.

- Content types belong to their modules: do not add a unified record-kind enum or unified fields in `records`.
- Display belongs to content types: do not format / write localized text inside the recorder; `ShowRecord::show` is the only entry.
- Read-only: `entries()` returns a read-only slice; writes only via `push`; clearing only via `clear`.
- When the feature is off, do not construct content: wrap `push` in `#[cfg(feature = "records")]` at record points.
- The recorder takes no part in position equivalence: states / zones never include `Recorder` in `PartialEq`.

## 5. Basis (rulebook and D-numbers)

> [!NOTE]
> The recorder itself interprets no rules; it only serves the observation need "inserted settlements can be replayed / compared".

| Number | Conclusion |
|---|---|
| D221 | Recording need for replaying inserted settlements |
| D223 / D224 | Minimal record API: step + arbitrary content; content types and display are self-defined |
| D225 | Content types in a separate file (each module's `record.rs`) |
| D190 / D191 | Randomized observation expansion can be recorded but is not written back to state |
| D187 | Statistics (counts) and records (what happened at which step) are separate tracks |

## 6. Common misuse

> [!WARNING]
> Treating records as settlement input creates circular dependencies; putting recorders into position equality breaks state comparison.

1. Adding `enum RecordKind` in `records/mod.rs`: violates "content type belongs to the module".
2. Writing localized formatting outside content types: `ShowRecord` is the display entry.
3. Inferring / rewriting settlement from record results: records only observe.
4. Constructing large objects in `push` arguments when the feature is off: keep construction inside `#[cfg(feature = "records")]`.
5. Putting the recorder into state `PartialEq/Eq`: breaks position equivalence.

## 7. Tests

| File | Tests |
|---|---|
| `records/mod.rs` | `records_keep_push_order_and_step_numbers`, `display_is_defined_by_content_types`, `entries_are_read_only_and_clear_empties_the_container`, `empty_recorder_renders_nothing_and_records_belong_to_explicit_steps` |
| Each module's `record.rs` | record tests for damage chain / keywords / character zones / summon zones / support zone / pile / hand / flow (feature-gated) |

## 8. Not yet wired and to be verified

- `留空.md#56`: trace / record paths do not settle reactions (trace types have no reaction entries), diverging from `execute_step_me`.
- The recorder itself has no rule semantics and no dedicated `留空` entry; each module's "which actions are recorded" grows with block wiring.

---

Last verified: 2026-10-19 (code: crates/definitions/src/records/mod.rs:Recorder)
