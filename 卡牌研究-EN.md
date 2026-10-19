# Card Research

> [[卡牌研究|中文]] · English

*Scope: what this column is (card text + implementation code + test records), writing requirements, the page template, studied entries, basis, and maintenance conventions.*

---

## 1. What This Column Is

**Card Research** = **card text + implementation code (+ test records)**: for one concrete card, put the card-face originals, our implementation code, and test records on the same page for review and comparison.

| Item | Detail |
|---|---|
| Target | one concrete card (character / action card / summon / status, etc.) |
| Content | card text (Chinese / English + keyword expansion) -> full implementation code (real source) -> test records -> notes |
| Out of scope | no long "interaction-chain step sequence" reasoning framework; an order conclusion is a one-liner in tests / notes |
| Unimplemented cards | Section 2 shows **the planned full code** with `[!WARNING] not implemented` and lists what is missing by capability |

> [!IMPORTANT]
> Card text is copied verbatim; implementation code is pasted in full (including `use`, constants, tests and other boilerplate), never key-line excerpts.

## 2. Writing Requirements

Every page has exactly 4 sections:

| Section | What must be written |
|---|---|
| `## 1. Card text` | Chinese / English data originals verbatim; keyword expansion (K code -> description); related rulebook excerpts |
| `## 2. Implementation code` | the **full** implementation code (real source verbatim, file path, no excerpts); if unimplemented, the planned full code + `[!WARNING] not implemented` + what is missing by capability |
| `## 3. Tests` | table: `Item / Position + operation / In-game result / Our result / Conclusion`; untested items say "pending test" with reproducible steps |
| `## 4. Notes` (optional) | pitfalls / related D numbers / related pages |

Format rules:

1. No emoji; tables with alignment rows; critical notes use `[!NOTE]` / `[!IMPORTANT]` / `[!WARNING]`.
2. Fence code as `rust` (commands as `bash`, config as `toml`); source must match the current repository verbatim and be re-pasted when interfaces change.
3. Footer: `---` + `Last verified: YYYY-MM-DD (code: <file>:<symbol>)`.
4. Evidence order: rulebook > card text / authoritative keywords > reference implementation (technique only; `RULES.md` section 3, items 2 and 3).

## 3. Page Template

Copy [[卡牌研究-模板-EN]] for a new card; add a row to section 4 of this page.

## 4. Studied Entries

| Card id | Name | Type | Status | Page |
|---|---|---|---|---|
| 1216 | Aino | character card | implemented (four effect bodies are still `todo!()` placeholders) | [[卡牌研究-爱诺-EN]] |
| 330012 | Lost Legacies in the Sand | event card, Arcane Legend | card not implemented (pile / hand / Arcane bookkeeping primitives exist) | [[卡牌研究-沙中遗事-EN]] |
| 1211 / 1212 etc. | Furina | character card (multi-card) | being rewritten to this structure by defs-char | [[卡牌研究-芙宁娜]] |

## 5. Basis and Related Pages

| Topic | Page / file |
|---|---|
| Settlement and insertion order (authority for order conclusions) | workspace-root `结算顺序.md` (sections 1 / 3) |
| Rulebook text | `.cache/genshin-db/tcgdetailedrules_2lang.json` |
| Authoritative keyword data | `new/crates/definitions/generated/data/keywords.json` |
| Decision records | workspace-root `决策日志.md` (append-only) |
| Pending measurement / integration list | workspace-root `留空.md` |
| Concrete-card crate | [[Crate-Cards-EN]] |
| Action cards / pile / hand | [[定义层-Action-Card-EN]]、[[定义层-State-EN]] |
| Character family | [[定义层-Character-EN]] |
| Dice and cost | [[定义层-Resources-EN]] |

## 6. Maintenance Conventions

- **Re-paste code when it changes**: section-2 source is verbatim from the repository; re-paste and update the footer.
- **New cards**: template + one row in section 4; Chinese page `卡牌研究-<name>.md`, English page `卡牌研究-<name>-EN.md`.
- **Test results** only use: match / mismatch / pending test; a mismatch states the exact difference (punctuation, number, etc.).
- **Order conclusions**: do not expand into long interaction chains; one sentence + reproducible steps in section 3, D numbers in 4.2.
- `_Sidebar.md` / `_Footer.md` are maintained centrally.

---

Last verified: 2026-10-19 (code: `new/crates/cards/src/cards/character/aino/mod.rs:AINO`)
