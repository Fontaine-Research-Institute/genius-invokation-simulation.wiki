# Definitions Layer: Base

> [[定义层-Base|中文]] · English

*Scope: the stateless, behavior-free base data of the definitions layer — elements, card families, ids, and the player perspective — plus the shared convention that a state "identity" is a data address.*

---

## 1. Responsibility

Provide **behavior-free, state-free** base data: `Element`, `CardFamily` (= id region), `CardId` / `SkillId`, and `Perspective`; plus the shared convention that state identities **use pointers as identity** (implementation: `families/action_card/status/state.rs`, not the `base/` directory).

## 2. Key concepts and types

| Concept | File | Notes |
|---|---|---|
| `Element` | `crates/definitions/src/base/element.rs` | Seven elements in fixed order Pyro / Hydro / Electro / Dendro / Cryo / Anemo / Geo; no numeric or priority semantics; `ELEMENTS` is the only complete array |
| `CardFamily` | `crates/definitions/src/base/family.rs` | ActionCard / Character / Summon / Status / Enemy; **the family defines the id region**, so ids are not guaranteed unique across families |
| `CardId` / `SkillId` | `crates/definitions/src/base/id.rs` | `#[repr(transparent)]` newtypes over `Nat`; `CardId` is unique only within its family; `SkillId` is derived from the character id (×10 + index) |
| `Perspective` | `crates/definitions/src/base/perspective.rs` | "Our side / opponent" are two named relative-side instances (`Me` / `Opp`), not numbers; `other()` flips |
| `StateIdentity` / `identity_address` | `crates/definitions/src/families/action_card/status/state.rs` | Identity = **the address of the definition data**, not the address of `&dyn` |

### Why identity_address does not compare &dyn addresses

Static instances of zero-sized types (ZSTs) in Rust have no distinct address; in this repository (rustc 1.98.1) different ZST static instances can share an address. Comparing different zero-sized identities as `&dyn StateIdentity` by pointer would treat them as the same identity (D57 / D58).

Every identity therefore owns exactly one definition data item (`StateText` / `StatusDef` / reaction identity data). `identity_address` returns the `StateText` address that `text()` points to by default; comparison always goes through `same_state_identity`.

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `CardId::new(v: u32) -> CardId` | `base/id.rs` | `const`; ids always use newtypes, never bare integers |
| `SkillId::new(v: u32) -> SkillId` | `base/id.rs` | `const`; skill ids derive from character ids |
| `Perspective::other(self) -> Perspective` | `base/perspective.rs` | `const`; paired entry points bind the perspective |
| `StateIdentity::{text, form, identity_address, name}` | `families/action_card/status/state.rs` | Identity trait; `name` defaults to Chinese |
| `same_state_identity(left, right)` | same | Compares `identity_address`; the only correct comparison |

Example references (type + file + note): `ELEMENTS: [Element; 7]` in `base/element.rs`; the state trait in `families/action_card/status/state.rs`.

## 4. Invariants and prohibitions

> [!IMPORTANT]
> Id uniqueness is per family: always look up / store with `(CardFamily, CardId)`; game logic contains no "name → card" lookup.
> Compare identities only with `same_state_identity` (which compares `identity_address`); never introduce TypeId, string names, or numeric codes.

- Variant order in `Element` / `CardFamily` carries no rule semantics; never use `as usize` as a priority.
- Do not define tags in `base`: in `tags/`, a tag is one file / one zero-sized type (see [[定义层-Tags-EN]]).
- Ids are always `Nat` / newtypes; constants go through `CardId::new` and friends.

## 5. Basis (rulebook and D-numbers)

> [!NOTE]
> Evidence priority: rulebook > authoritative keywords > card text (D122). All numbers below are in `决策日志.md`.

| Number | Conclusion |
|---|---|
| D51 | Character status / combat status share one id region of the status family |
| D53 / D54 | Tags are zero-sized types in the independent top-level `tags/` directory, one file per tag |
| D29 / D34 | enemy/ally are named relative-side instances, not numbers |
| D57 / D58 | Identity = the address of the definition data |
| D67 | The runtime identity of a tag = `&TAGS.<field>` |

## 6. Common misuse

> [!WARNING]
> The first two patterns conflate different identities or different families; tests pin both.

1. Using `let key = card_id` as a globally unique key — different families may reuse the same number; include the family.
2. Comparing state identity with `std::ptr::eq(&dyn_a as *const dyn, &dyn_b as *const dyn)` — ZST addresses collide; use `same_state_identity`.
3. Iterating `Perspective` as a 0/1 index — it expresses a relative side; paired `*_me` / `*_opp` entry points bind it.

## 7. Tests

| File | Tests |
|---|---|
| `base/element.rs` | `element_enum_is_complete_and_ordered`, `elements_are_all_distinct` |
| `base/family.rs` | `card_family_has_all_five_id_regions`, `card_family_is_not_a_numeric_encoding` |
| `base/id.rs` | `id_is_transparent_over_nat`, `uniqueness_is_per_family_not_global`, `skill_id_is_a_nat_newtype` |
| `base/perspective.rs` | `other_flips_between_the_two_named_sides` |
| `families/action_card/status/state.rs` | different ZST identities may share an address and must be distinguished via `identity_address` |

## 8. Not yet wired and to be verified

- `留空.md#16`: reaction identities are ZSTs and `identity_address` defaults to the name-string data address; the plan is one static `ReactionDef` per reaction (affects the 14 reaction files).
- `留空.md#6`: the initial deck / game-setup flow is not implemented (`cards_in_initial_deck` only accepts an externally supplied `&[CardId]`).

---

Last verified: 2026-10-19 (code: crates/definitions/src/base/id.rs:CardId)
