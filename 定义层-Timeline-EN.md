# Definitions Layer: Timeline

> [[定义层-Timeline|中文]] · English

*Scope: the generic trigger / event scheduling mechanism — timing keys, trigger registries, `dispatch` / `resolve` ordering, and inserted-settlement frames / interruption / resumption.*

---

## 1. Responsibility

The generic **trigger / event scheduling mechanism**: it knows no concrete timing. It provides a registry of "timing key + condition function pointer + effect function pointer", ordered dispatch following the settlement order, and the frames / interruption / resumption of inserted settlements. This layer **only dispatches, never executes** (D185 / D186 / D194 / D196).

## 2. Key concepts and types

| Concept | File | Notes |
|---|---|---|
| `Event` | `crates/definitions/src/timeline/event.rs` | Pure-data event (who / target / amount / element / source); no semantics interpreted |
| `Trigger<K, E>` | `timeline/trigger.rs` | Timing key + `owner` + `EffectSource` + `entry` + `fn(&Event) -> bool` + effect function pointer |
| `TriggerRegistry<K, E>` | same | An ordinary value (not a global singleton): `register` / `register_all` / `entries` / `clear` |
| `dispatch` / `resolve` | `timeline/dispatch.rs` | Single-side / two-side dispatch; source kind -> entry -> stable registration order; returns `Pending`, never executes |
| `Pending` / `Queued` | `dispatch.rs` / `suspend.rs` | Pending work = effect function pointer + event + owner / source_kind / entry; `Queued` is owned |
| `Frame` / `Resolution` | `timeline/suspend.rs` | Settlement frame + cursor; `Resolution` supports inserted sub-settlements, step consumption, discard, read-only snapshot; not a LIFO stack |

Timing keys are defined by the blocks that need them (e.g. `CharacterZoneTiming` / `SummonTiming` / `SupportTiming` / phase-broadcast enums); timeline provides no concrete timing enums.

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `Trigger::{new, with_condition, applies}` | `timeline/trigger.rs` | `new` always matches; `with_condition` adds a predicate |
| `TriggerRegistry::{new, entries, register, register_all, clear}` | same | The registry is an ordinary field in state |
| `dispatch(registry, timing, event)` | `timeline/dispatch.rs` | Ordered single-side dispatch |
| `resolve(current, other, timing, event)` | same | Current player's registry first; each side internally ordered |
| `Resolution::{new, empty, insert, next_step, discard, snapshot}` | `timeline/suspend.rs` | Inserted settlement / interruption / resumption; `Frame` keeps the cursor |
| `Pending::into_queued` | `timeline/dispatch.rs` | Turns a borrowed event into an owned `Queued` for frames |

## 4. Invariants and prohibitions

> [!IMPORTANT]
> Dispatch never executes effects: `dispatch` / `resolve` only produce ordered lists; execution is done by the registrant / caller (D186).
> Ordering constants exist only in `rules::ops::order`; timeline keeps no second source-ordering table.

- No TypeId / string timing keys / global singleton; a timing key is a `Copy` value defined by a block.
- Inserted settlements do not reorder the original frame's steps: after the sub-settlement, resume at the insertion cursor.
- Interruption = keep frames and cursor; truly defeated = discard frames; never simulate with LIFO.
- Conditions only see the event; instance-level filtering goes in the effect function (`Pending::owner`), never as an owner parameter.

## 5. Basis (rulebook and D-numbers)

> [!NOTE]
> The sole authority for settlement order is the workspace-root `结算顺序.md` (provisional); ordering constants reuse `rules::ops::order`.

| Number | Conclusion |
|---|---|
| D185 | Timing keys are defined by the corresponding families/types, and blocks dispatch proactively |
| D186 | Register execution function pointers, not effect data; dispatch does not execute |
| D194 / D196 | Inserted settlements (new frames), interruption / resumption / discard, debug snapshot |
| D258 | The generic `Resolution` and the reaction-specific frame type coexist (tech debt) |

Rulebook · other rules · settlement order: ① current player first; ② character card -> character equipment and status -> side combat status -> summon -> support; ③ same source by entry order; fully equal order uses stable sort.

## 6. Common misuse

> [!WARNING]
> The first two patterns change the already ordered settlement sequence and diverge from the rulebook.

1. Assuming `dispatch` executes effects: it only returns a list of function pointers.
2. Implementing inserted settlements with a "trigger stack": use `Resolution::insert` new frames; LIFO changes the original order.
3. Capturing state in a condition closure: `Condition` is a function pointer and cannot capture.
4. Turning timing keys into strings / `TypeId`: blocks define concrete types.
5. Writing another source-ordering table: always reuse `rules::ops::order`.

## 7. Tests

| File | Tests |
|---|---|
| `timeline/dispatch.rs` | `dispatch_only_matches_the_requested_timing`, `same_timing_multiple_sources_follow_rulebook_order`, `same_source_orders_by_entry_order`, `ties_keep_registration_order_and_are_stable`, `resolve_puts_current_player_effects_first_even_for_later_source_kinds`, `dispatch_does_not_execute_effects`, `same_card_two_instances_only_the_owner_responds` |
| `timeline/trigger.rs` | `applies_requires_the_same_timing`, `register_all_copies_a_static_table`, `duplicate_registrations_are_not_deduplicated` |
| `timeline/suspend.rs` | `inserted_sub_resolution_returns_to_the_insertion_point`, `nested_insertions_return_level_by_level`, `interruption_keeps_frames_and_cursor_then_resumes`, `truly_defeated_discards_frames`, `snapshot_exposes_current_frame_remaining_steps_and_cursor` |

## 8. Not yet wired and to be verified

- `留空.md#51`: `timeline::Resolution` (generic) and `keywords::reaction::ReactionFrames` (reaction-specific) have the same semantics but different types; later `Resolution` should be made generic over "frame data" and merged.
- Whether each block defines all rulebook timings as timing keys and dispatches proactively: tracked per block and in `留空.md#15` / `#66`.

---

Last verified: 2026-10-19 (code: crates/definitions/src/timeline/dispatch.rs:dispatch)
