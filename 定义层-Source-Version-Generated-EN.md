# Definitions Layer: Source, Version, Generated

> [[定义层-Source-Version-Generated|中文]] · English

*Scope: source embedding (each file declares its own source + dependencies), the version declaration macro and the "old versions are not deleted" convention, and generated data with rich-text rendering.*

---

## 1. Responsibility

Three non-rule infrastructure pieces: ① each file declares its own source (full text + dependencies + ownership embedded at compile time, feature-trimmable); ② a game-version declaration macro (only "the version this card / module has been synced to"); ③ generated data and rich-text rendering (`generated/`, nothing read from files at runtime).

## 2. Key concepts and types

| Concept | File | Notes |
|---|---|---|
| `card_source!` / `module_source!` | `crates/definitions/src/source/mod.rs` | Declare "this file ↔ ownership" at the file top; the card macro binds the module's `pub const ID: CardId` and does not write the id |
| `SourceFile` | same | `owner` / `path` / `segments` / `content` (`include_str!` original text) / `dependencies`; `dependencies()` returns a zero-allocation view |
| `SOURCE_FILES` / `source_files` / `source_of` / `source_files_under` | same | Summary entry points; `SOURCE_FILES` is a hand-written list — missing entries compile but cannot be found |
| `GameVersion` / `card_game_version!` | `crates/definitions/src/version/mod.rs`, `version/macros.rs` | `major.minor`; the macro generates `GAME_VERSION`, meaning "synced to this game version" |
| Generated data | `crates/definitions/build.rs` + `generated/data/*.json` | JSON is read at compile time to build static tables; nothing is read at runtime |
| `Localized` / `Resolved` / `TagText` / `TAGS` | `generated/localized.rs`, `build.rs` | Three-state text and the single tag data (see [[定义层-Tags-EN]]) |
| Rich-text two-stage | `generated/text/mod.rs`, `generated/text/render.rs`, richtext crate | Parsing (strict, no game semantics) separated from rendering (name tables + damage values + missing policy) |

## 3. Public entry points

| Entry | File | Notes |
|---|---|---|
| `source_files()` / `source_of(path)` / `source_files_under(prefix)` | `source/mod.rs` | Read-only queries over the hand-written summary list |
| `SourceFile::dependencies()` / `Dependency::{kind, is_parsed, path, members, alias, raw}` | same | Dependencies store only byte spans of the original text; unparsable entries become `Unparsed` and keep their raw text |
| `GameVersion::{new, major, minor}` | `version/mod.rs` | `const`, `Ord`, `Display` prints `major.minor` |
| `card_game_version!(major, minor)` | `version/macros.rs` | Generates `pub const GAME_VERSION` |
| `keyword` / `keywords_all` / `action_card_type_text` / `status_type_text` | `generated/mod.rs` | Queries over generated tables |
| `render` / `render_segments` / `TextSources` / `MissingPolicy` | `generated/text/render.rs` | Render after strict parsing; the default missing policy keeps placeholders |

## 4. Invariants and prohibitions

> [!IMPORTANT]
> `SOURCE_FILES` is a hand-written list: a missing entry does not fail compilation, but the summary entry point cannot find it; reading a file's own `SOURCE` constant still works (D242).
> The version macro only states "the version this card / module has been synced to"; there is no repository-wide latest-version constant (D245).

- `SourceFile.content` is the original macro-call file text (macros are not expanded and nothing is parsed); the card macro binds `ID` automatically.
- Feature `embed-source` is on by default; off -> `SOURCE_FILES` is empty, each file's `content` is an empty string, dependency tables are empty, and accessors still work.
- Generated data is never read from files at runtime; tag / type text exists exactly once in `generated` (D67); adding a tag requires both `terms.json` and the tag file.
- Rich text keeps markers in the data layer; strict parsing failure returns `ParseError`, and rendering keeps missing text by default instead of silently dropping it.

## 5. Basis (rulebook and D-numbers)

> [!NOTE]
> This section covers infrastructure, not rulebook clauses; version / source policies come from user decisions and the decision log.

| Number | Conclusion |
|---|---|
| D213 / D214 / D215 / D216 | Each file declares its source, dependencies parsed at compile time, the card macro writes no id, two macro forms |
| D242 | Shared mechanisms stay in definitions; the card source table lives in the cards crate; `SOURCE_FILES` is hand-written |
| D244 / D245 / D246 | Version macro and "declare the synced version only"; D247 closed the phase |
| D248 / D249 / D250 / D251 | Card version intervals (design only, not implemented); per-card selection, latest by default, implemented old versions are kept |
| D62 / D75 / D76 | Rich-text two-stage: parsing in the richtext crate, rendering in definitions |
| D67 | Single tag data source, field access |
| D240 / D241 / D243 | Concrete cards live in the cards crate (optional feature); simulation excludes cards by default |

## 6. Common misuse

> [!WARNING]
> Treating the version macro as a "latest-version check" or expecting version intervals to exist both lead to wrong conclusions.

1. Using `module_source!` but forgetting the `SOURCE_FILES` line: summary queries cannot find it (tests only pin path order of registered entries).
2. Writing an id by hand in the card macro: it binds the module's `ID`; a missing `ID` or wrong type fails compilation.
3. Treating the version macro as a latest-version check: it only means "synced to"; there is no `is_synced_to` / latest constant (removed by D245).
4. Expecting version intervals to be implemented: D248 is design only; there is currently no multi-version definition / loader.
5. Bypassing `generated::TAGS` and writing text in tag files: data must have a single copy.
6. Treating parser fallback as the render missing policy: unmatched parsing is `ParseError`; `MissingPolicy` only handles missing name-table entries.

## 7. Tests

| File | Tests |
|---|---|
| `source/mod.rs` | `registry_lists_onboarded_module_files_in_path_order`, `prefix_helper_filters_by_path_prefix`, `module_owner_keeps_multilingual_name`, `disabled_embed_means_empty_registry`, `parses_single_alias_brace_and_keeps_unparsed_raw`, `parses_multi_line_brace_import`, `unsupported_forms_are_unparsed_with_raw_text` |
| `version/mod.rs` | `version_compares_and_displays`, `macro_generates_a_readable_constant`, `different_cards_can_declare_different_versions` |
| `generated/mod.rs` | `keyword_table_is_non_empty_sorted_and_complete`, `type_texts_cover_all_four_languages`, `damage_element_names_are_complete`, `tag_data_is_one_field_per_tag_and_pointers_are_distinct`, `descriptions_corpus_is_non_empty` |
| `generated/text/render.rs` | `strips_color_and_sprite_markers`, `replaces_names_by_language`, `replaces_keyword_and_ignores_variant`, `replaces_damage_and_element`, `missing_names_keep_placeholder_or_empty`, `runtime_placeholders_are_kept`, `definitions_sources_uses_generated_keyword_table` |
| `generated/text/tests.rs` | `every_generated_text_parses_strictly`, `keyword_descriptions_parse_strictly` |

## 8. Not yet wired and to be verified

- `留空.md#24`: card version intervals (D248) are not implemented; per-card selection / latest by default / old versions kept (D249–D251) are design conventions with no code path.
- `留空.md#11`: card-face text fills Chinese only; other languages are empty (rendered via `Resolved::Fallback`); filling all four is undecided.
- Source embedding / generated data have no rule semantics and no dedicated `留空` entry; the hand-written `SOURCE_FILES` list is a known limitation (documented in D242).

---

Last verified: 2026-10-19 (code: crates/definitions/src/source/mod.rs:SourceFile)
