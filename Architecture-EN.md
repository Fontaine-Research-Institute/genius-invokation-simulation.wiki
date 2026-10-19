# Architecture Overview

> [[Architecture|中文]] · English

*Scope: dependency direction of the six crates, repository layout, the data flow of a match, how "the framework only provides interfaces" lands, and known documentation deviations.*

---

## 1. Crates and Dependency Direction

```text
richtext (zero-dependency: parsing only)
     ^
     |
cards --> definitions --> engine (mechanism primitives, zero deps by default)
  |            |
  |            +--> richtext
  |
simulation (facade) --> engine / definitions / richtext (+ optional cards)
compute (compute bins) --> no deps by default; a task adds its own
```

| Crate (package name) | Directory | Depends on | Responsibility |
|---|---|---|---|
| `gi-genius-invokation-engine` | `new/crates/engine` | none (`libloading` only under feature `dll`) | Mechanism primitives: numbers, ids, entities, areas, randomness and choice, exact fractions, statistics |
| `gi-genius-invokation-richtext` | `new/crates/richtext` | none | Rich-text parsing: raw markup -> neutral segment sequence |
| `gi-genius-invokation-definitions` | `new/crates/definitions` | engine, richtext | Game definition layer (families, types, tags, resources, rules, state, flow, keywords, dispatch, records) |
| `gi-genius-invokation-cards` | `new/crates/cards` | definitions, engine | Concrete cards: each card's data plus effect logic |
| `gi-genius-invokation-simulation` | `new/crates/simulation` | the four above (cards optional) | The single public facade: re-exports only, no logic |
| `gi-genius-invokation-compute` | `new/crates/compute` | none by default | Compute toolchain: one computation = one bin folder |

> [!IMPORTANT]
> Dependency direction is enforced by Cargo: `definitions` never depends on `cards` (a guard test checks it); `richtext` depends on no business crate; `engine` has no upper-layer semantics.
> External users depend on the `simulation` facade only; cross-crate imports go through `gi_genius_invokation_simulation::{engine, definitions, richtext}`.

## 2. Repository Layout

```text
new/
├─ Cargo.toml              # workspace: members = crates/*
├─ rust-toolchain.toml     # stable (offline: no concrete version)
├─ docs/wiki/              # this wiki
├─ crates/{engine,richtext,definitions,cards,simulation,compute}/
├─ tools/                  # run-compute.py, three scanners, COMPUTE.md
└─ .github/workflows/      # ci.yml, compute.yml
```

Inside `definitions`: `base/` (L1 families + ids + elements + perspective), `families/` (per-family type enums + definition carriers + areas + operations), `tags/` (L3 tags, a top-level directory), `resources/` (dice pool), `rules/` (unified three-level base operations), `timeline/` (trigger registry + dispatch + settlement frames), `reactions/` (elemental reactions), `records/` (record API), `source/` (source embedding), `version/` (version sync), `generated/` (generated data + rendering), `state/` (`DefState` + chained flows), `flow/` (end-to-end actions), `keywords/` (keyword functions + steps). See [[Crate-Definitions-EN]].

## 3. Data Flow of a Match

| Layer | Location | Role |
|---|---|---|
| State | `definitions/src/state/` | `DefState`: two named instances `me` / `opp` + `round` + `first_player`; every area owns its state (D42 / D182 / D183) |
| Flow | `definitions/src/flow/` | Action entry points over `&DefState`: skill use, card play, switching, tuning, techniques, round skeleton; return a new state plus pending work, or `Err` |
| Effect composition | `definitions/src/keywords/` | Keyword functions + a Step (D204): in-step order as written, no insertion |
| Dispatch | `definitions/src/timeline/` | Registry + ordered dispatch (sorting only, never executing, D186) + settlement frames (insertion-based, D196) |
| Base operations | `definitions/src/rules/` | Pure functions for unified three-level base operations (slots, caps, opening, queries, order, ...) |
| Reactions | `definitions/src/reactions/` | Reaction identity -> effect function pointer; the damage modifier chain lives in `families/character/damage_chain/` |
| Records | `definitions/src/records/` | `Recorder<T>`: step number + arbitrary content (D223 / D224) |

**Example: using a skill** (`definitions/src/flow/skill_use.rs`):

1. Paired entry points `use_skill_me` / `use_skill_opp` (one shared implementation, D29 / D34).
2. Can-use checks -> payment (dice / energy) -> dispatch "before skill use" (sorting only).
3. Execute the effect body: `keywords::Step`, calling keyword functions in order.
4. Flush at step end: pending work collected from areas is handed to the caller (`flow/pending.rs`); reaction sub-settlements are inserted at step boundaries.
5. Dispatch "after skill use" and use `timeline::Resolution::insert` at the current settlement position (D196).
6. Per-branch game-over check (`state/terminal.rs`; mutual defeat is `BothLose`, D267).

**Text data flow**: `generated/data/*.json` -> `build.rs` (generates static tables into `OUT_DIR` at compile time) -> `generated` accessors -> `richtext::parse` (strict) -> `generated::text::render` (sources -> final string).

## 4. How "The Framework Only Provides Interfaces" Lands

> [!NOTE]
> This is the highest principle (D20; `new/README.md` "project philosophy"; `分工计划.md` section 8.5) and overrides concrete designs.

| Feature | What the framework provides (mechanism) | Who implements the business |
|---|---|---|
| Randomness / choice | `enumerate_random` / `enumerate_random_weighted` / `enumerate_select` + exact fractions | Each block's own `parse.rs` for the select list and dedup function (D25 / D26) |
| Trigger dispatch | `timeline::TriggerRegistry` + `dispatch` (sorting only) | Families/types define timing keys and dispatch proactively; cards register effect function pointers (D185 / D186) |
| Settlement insertion | `timeline::Resolution` frames + `cursor` | The effect layer decides what to insert and where (D196) |
| Areas / state | Areas own their state + `with_*` pure functions; `state` only composes | Each area itself (D42 / D182 / D183) |
| Three-level base ops | `rules/` static rule table + `rules::ops` pure functions | Cards call them as needed; no central tables (D176-D179) |
| Payment | Dice pool / energy / arcane edict provide `can_afford` / `pay` | Cards only declare cost data (D121 / D133 / D144) |
| Text | `generated` accessors + `richtext` parser + `render` | Cards write `Localized` or reference generated data (D56 / D62 / D75) |
| Records | `records::Recorder`, a thin generic container | Each module defines its record content type and calls `push` (D222-D225) |

> [!WARNING]
> Forbidden (no exceptions): central statistics, central collection, built-in behavior tables, a unified cost-reduction calculator, attribute statistics tables, behavior switch tables, built-in buff tables.

## 5. Time and Uncertainty

| Topic | Rule | Basis |
|---|---|---|
| Settlement order | Within one timing, the workspace-root `结算顺序.md` is the single authority; order constants exist only in `rules::ops::order` | D197; `结算顺序.md` |
| Insertion-based settlement | Frames + `cursor`; a sub-settlement returns to the insertion point; it is not a LIFO stack | D196 |
| Step atomicity | In-step order as written, no insertion inside; insertion only between steps | D204 |
| Uncertainty | Do not materialize what is undetermined; on observation expand into concrete branches with exact probabilities, then fold back | D190 / D191 |
| Zero floating point | Probabilities, weights, and randomness are all integers (`Fraction` = `ExactNat128` numerator/denominator; `Rng` exposes only `u128`) | D158-D160 |

## 6. Known Documentation Deviations

> [!WARNING]
> The following older documents disagree with the current code or decisions. This wiki documents the code; the old documents are for the maintainers to update.

| Old document | Deviation |
|---|---|
| `new/README.md` / `README.en.md` | "Each die is an entity", "compile-time settlement order", type-tree inheritance, dll / two-phase loading, "core / engine / definitions, three crates", `Rc` structural sharing |
| `结构.md` / `分工计划.md` | Old layout and signatures: f64 probabilities, old `DefState` fields, `CardType` / `CardTag` in base, "card code stores no text" |
| `definitions/src/lib.rs` | Module docs still say resources / timeline / loader come later; they already exist |
| `definitions/src/families/mod.rs` | Still says families "only hold type enums"; they also hold definition carriers, areas, and operations |
| `definitions/src/records/mod.rs` | Still says damage_chain / area records are "pending"; several `record.rs` files already use `Recorder` |
| `definitions/build.rs` | Hand-written JSON parser (offline zero-dependency), which conflicts with D74 ("switch to a JSON crate") |

## 7. Related Pages

| Page | Content |
|---|---|
| [[Conventions-EN]] | design conventions quick reference |
| [[Crate-Engine-EN]] / [[Crate-Richtext-EN]] / [[Crate-Definitions-EN]] / [[Crate-Cards-EN]] / [[Crate-Simulation-EN]] / [[Crate-Compute-EN]] | crate details |
| [[定义层-State-EN]] / [[定义层-Flow-EN]] / [[定义层-Keywords-EN]] / [[定义层-Timeline-EN]] | runtime layers |

---

Last reviewed: 2026-10-19 (code: `new/crates/definitions/src/lib.rs:pub mod`)
