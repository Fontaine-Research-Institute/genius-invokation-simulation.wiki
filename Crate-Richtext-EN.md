# Crate-Richtext (Rich-Text Parsing)

> [[Crate-Richtext|中文]] · English

*Scope: the `richtext` crate's responsibility, segment model and whitelists, public entry points, invariants, basis, tests, and pending work.*

---

## 1. Responsibility

Raw marked-up text -> neutral segment sequence. It recognizes syntax structure only (color tags, `$[` placeholders, `${[` tokens, `{SPRITE_PRESET#...}` icons, plain text); it knows nothing about languages, name tables, cards, tags, or keywords. Parsing is strict: any unrecognized content returns an error, with no fallback branch.

- Directory: `new/crates/richtext/`
- package / lib: `gi-genius-invokation-richtext` / `gi_genius_invokation_richtext`
- Dependencies: none (not engine, not definitions, no third-party crate; D75 / D76)

## 2. Key Concepts and Types

| Concept | Location | Notes |
|---|---|---|
| Segment | `src/parse.rs`: `Segment` | `Text` / `ColorStart` / `ColorEnd` / `Keyword { code, variant }` / `Card` / `Character` / `Skill` / `Damage` / `Variable` / `TokenValue` / `Icon` |
| Damage placeholder | `src/parse.rs`: `DamageKey` | `Element` / `Damage` / `Numbered(u32)`; `marker()` rebuilds the raw marker |
| Parse error | `src/parse.rs`: `ParseError` | `position` (byte index) + `found` + `expected`; `line_col()` / `snippet()` / `Display` / `Error` |
| Any-match whitelist | `src/parse.rs`: `AnyMatch` / `ALLOWED_ANY_MATCHES` | the only wildcard point is the color value (`ColorDigits`, D65) |
| Fixed allow-lists | `src/parse.rs` | `KEYWORD_VARIANTS = ["s1"]`, `SPRITE_PRESETS` (43), `TOKEN_VALUES` (1): enumerated, fixed matching, unregistered means failure (D65 / D66) |
| Parse entry | `src/parse.rs`: `parse()` | whole text -> `Result<Vec<Segment>, ParseError>` |
| Crate exports | `src/lib.rs` | re-exports `Segment` / `parse` / `ParseError` / `AnyMatch` / `DamageKey` / the three allow-lists; `#![forbid(unsafe_code)]` |
| Tests | `src/tests.rs` | 17 unit tests + 1 doctest |

**Accepted marker forms**

| Form | Example | Output |
|---|---|---|
| Color | `<color=#FFFFFFFF>` / `</color>` | `ColorStart("#FFFFFFFF")` / `ColorEnd` (color value is the only any-match) |
| Keyword | `$[K53]`, `$[K54|s1]` | `Keyword { code, variant }` (variant may only be `s1`) |
| Name reference | `$[C114181]` / `$[A1418]` / `$[S14181]` | `Card` / `Character` / `Skill` |
| Damage placeholder | `$[D__KEY__ELEMENT]` / `$[D__KEY__DAMAGE_1]` | `Damage(DamageKey)` |
| Runtime variable | `$[G16121]` | `Variable` (kept verbatim) |
| Token value | `${[GCG_TOKEN_SHIELD]}` | `TokenValue` (name must be in `TOKEN_VALUES`) |
| Icon | `{SPRITE_PRESET#3503}` | `Icon` (preset must be in `SPRITE_PRESETS`) |

## 3. Public Entry Points

| Entry point | Signature |
|---|---|
| `parse` | `pub fn parse(raw: &str) -> Result<Vec<Segment>, ParseError>` |
| `Segment::any_match` | `pub fn any_match(&self) -> Option<AnyMatch>` (exhaustive match) |
| `Segment::raw_marker` | `pub fn raw_marker(&self) -> Option<String>` (rebuild placeholder text) |
| `DamageKey::marker` | `pub fn marker(self) -> String` |
| `ParseError::line_col` / `snippet` | `(&self, raw: &str) -> (usize, usize)` / `-> String` |
| Allow-list consts | `ALLOWED_ANY_MATCHES` / `KEYWORD_VARIANTS` / `SPRITE_PRESETS` / `TOKEN_VALUES` |

> [!NOTE]
> The definitions side only `pub use`s this crate's parser (`generated::text`) and keeps no second parser (D75 / D76); rendering lives in `definitions/src/generated/text/render.rs`.

## 4. Invariants and Prohibitions

> [!IMPORTANT]
> Strict parsing (D63): no fallback branch. Unknown `$[...]`, malformed colors, unregistered icons/variants/tokens, and stray `$` / `{` / `<` all return `ParseError` and are never swallowed as plain text.

- Head/tail anchored matching (D65): every pattern anchors its prefix and suffix; the only wildcard is the color value.
- Whole-input consumption: on success the input is fully segmented; plain text, color structure, and placeholders can be rebuilt into the original text.
- Zero game semantics (D76): no `Lang` / `Localized`, no name/card/tag/keyword tables; K / C / A / S codes are bare numbers here.
- Zero dependencies (D75); internal `usize` slicing of `&str` is allowed.
- No `unsafe` (`#![forbid(unsafe_code)]`).
- Whitelists expand only with proof: a new any-match class must document its proof in `AnyMatch`; new icons/tokens/variants only extend the constant lists.

> [!WARNING]
> Color is the only any-match because the render layer deletes color tags, so the value cannot affect the final text. Icons, tokens, and keyword variants are unproven and must stay fixed-match (D66).

## 5. Basis (Rulebook and D Numbers)

| Topic | Basis |
|---|---|
| Split text handling into parse and render; parse all texts in tests | D62 |
| Parsing must be strict: no match means failure | D63 |
| Head/tail fixed; any-match only for proven-irrelevant classes | D65 / D66 |
| Rich-text parser is a separate crate next to engine; no business deps | D75 / D76 |
| Crate naming (the package name must not contain TCG) | D77 / D78 |
| This crate has no rulebook mapping (pure string structure) | - |

## 6. Common Misuse

> [!WARNING]
> Do not treat the parser as a renderer: it does not resolve names, choose languages, or strip colors/icons; never swallow unknown markup as text (D63).

- Adding "any-match" for icons/tokens/keyword variants: unproven, forbidden (D66).
- Expecting `{SPRITE_PRESET#...}` to be stripped at parse time: it is a `Segment::Icon`; stripping happens in the renderer.
- Expecting `Variable` / `TokenValue` to carry static values: they are kept verbatim.
- Writing a second parser inside definitions: only `pub use` this crate.
- Loosening matching when new data appears: gather evidence and register first; the full-text test will flag it.

## 7. Tests

- `cargo test --offline -p gi-genius-invokation-richtext`: currently 18 (17 unit tests + 1 doctest).
- Representative cases:

| Test | Coverage |
|---|---|
| `richtext/src/tests.rs::tests::plain_text_is_one_segment` | plain text |
| `richtext/src/tests.rs::tests::unknown_placeholder_is_error` | unknown placeholder errors |
| `richtext/src/tests.rs::tests::malformed_color_is_error` | malformed color |
| `richtext/src/tests.rs::tests::lone_marker_characters_are_errors` | stray marker characters |
| `richtext/src/tests.rs::tests::unregistered_sprite_preset_is_error` | unregistered icon |
| `richtext/src/tests.rs::tests::unregistered_keyword_variant_and_token_are_errors` | unregistered variant/token |
| `richtext/src/tests.rs::tests::color_is_the_only_any_match` | any-match whitelist |
| `richtext/src/tests.rs::tests::raw_marker_rebuilds_placeholders` | marker rebuilding |
| `richtext/src/tests.rs::tests::line_col_points_at_error` | error location |

> [!NOTE]
> The full-text parse tests live on the definitions side (they need generated data): `definitions/src/generated/text/tests.rs::every_generated_text_parses_strictly` and `keyword_descriptions_parse_strictly`.

## 8. Pending Work and Field Verification

| No. | Item |
|---|---|
| #3 | Keyword names include low-confidence reconstructed samples (about 182 language x K-code votes below 3); replacing the authoritative JSON fixes it; unrelated to the parser |
| no number | Render-side "structure known but missing from the name table" is handled by `MissingPolicy` (`definitions/src/generated/text/render.rs`); not this crate |
| no number | New icons / tokens / keyword variants in data: gather evidence and register constants (D65 / D66) |

---

Last reviewed: 2026-10-19 (code: `new/crates/richtext/src/parse.rs:parse`)
