# Card Research

> [[卡牌研究|中文]] · English

*Scope: what this column is (settlement-order / interaction-chain research), writing requirements, the page template, studied entries, basis, and maintenance conventions.*

---

## 1. What This Column Is

**Card Research** studies **settlement order and interaction chains** for a concrete card or keyword combination: in what order an effect happens, how effects interact, and where the rulebook is silent.

| Item | Detail |
|---|---|
| Target | one card / a keyword group / an interaction chain (e.g. "place at bottom -> draw", "Talent -> effect -> Normal Attack -> double-negative chain") |
| Output | a **reproducible step-by-step settlement sequence**, the mapping to `结算顺序.md` / the rulebook, and our implementation status and gaps |
| Out of scope | no line-by-line code walkthrough. Implementation walkthroughs live in the other column: [[实现示例-爱诺]] |
| Evidence rule | every step names its basis (rulebook item / keyword / D number / in-game test); when the rulebook is silent, write "pending test" and do not decide |

> [!IMPORTANT]
> The value of this column is **reproducible order**: a reader must be able to follow the sequence and reproduce the same order and outcome in the same position.
> Implementation structure (how the code is organized) is not expanded here; this column only cares about **order** and **whether the implementation can support it**.

## 2. Writing Requirements

Every page has exactly 7 sections:

| Section | What must be written |
|---|---|
| `## 1. Research target` | card id / name / type, which **interaction chain** the page studies, and why it matters |
| `## 2. Card text` | the card text verbatim (list each mode for multi-mode cards); key markers (K codes / tags / cost) |
| `## 3. Step-by-step settlement sequence` | numbered steps; each step gives "what happens + basis + branches / edges"; multi-step effects must state when counts are computed and the order of multiple cards |
| `## 4. Basis` | rulebook quotes, keyword data, `结算顺序.md` sections 1 / 3, D numbers; plus the mapping to `结算顺序.md` |
| `## 5. Framework mapping (real source)` | item-by-item implementation status: `file:symbol` + status (exists / missing) + **real source blocks** (signature + doc comment + function body when needed) |
| `## 6. Disputes` | rulebook silence, conflicting material, points an in-game test may overturn; each with current handling |
| `## 7. Pending tests` | items waiting for in-game tests / review; use `留空.md` #numbers where available |

Hard requirements:

1. **Source must be real**: whenever a public entry / operation interface / key function is mentioned, paste the current repository source verbatim and label `file:symbol`; do not compress it into a table, and re-paste when the interface changes.
2. **Separate order from basis**: the sequence says "what happens"; the basis says "why". An order without a basis can only go to Disputes / Pending tests.
3. **Rulebook first**: evidence order = rulebook > card text / authoritative keywords > reference implementation (implementation technique only; `RULES.md` section 3, items 2 and 3).
4. **No emoji**; use `[!NOTE]` / `[!IMPORTANT]` / `[!WARNING]`; the footer `Last verified` names the code symbol.

## 3. Page Template

Copy [[卡牌研究-模板-EN]] to start a new entry. The template has the same 7 sections.

Steps:

1. Collect the order evidence from the rulebook / card text / keyword data first (do not let the implementation decide the order);
2. Fill sections 1 and 2;
3. Write the step-by-step sequence in section 3 (branches and edges included);
4. Write section 4 and map every step to `结算顺序.md`;
5. Write section 5 with real source blocks and list what exists / what is missing;
6. Move open questions to sections 6 and 7, add a row to the index table, and set the footer.

## 4. Studied Entries

| Card id / entry | Name | Research topic | Conclusion status | Page |
|---|---|---|---|---|
| 330012 | Lost Legacies in the Sand | bottom-deck order (D273: later-acquired higher) + draw-count timing + Arcane frequency | rules broken down; mode 2 primitives exist (with gaps), mode 1 not wired | [[卡牌研究-沙中遗事-EN]] |
| 1211 / 1212 etc. | Furina | Talent -> effect -> Normal Attack -> double-negative chain interaction | refactored into an interaction-chain study (pending tests on the page) | [[卡牌研究-芙宁娜-EN]] |

> [!NOTE]
> Cards from the "Implementation Examples" column are **not** listed here; they are only cross-referenced: for a code walkthrough of Aino see [[实现示例-爱诺-EN]].

## 5. Basis and Related Pages

| Topic | Page / file |
|---|---|
| Single authority for settlement and insertion order | workspace-root `结算顺序.md` (sections 1 / 3) |
| Rulebook text | `.cache/genshin-db/tcgdetailedrules_2lang.json` (Game Areas / Taking Actions / Special Terms / Other Rules) |
| Authoritative keyword data | `new/crates/definitions/generated/data/keywords.json` |
| Decision records | workspace-root `决策日志.md` (append-only) |
| Pending measurement / integration list | workspace-root `留空.md` |
| Concrete-card crate | [[Crate-Cards-EN]] |
| Action cards / pile / hand | [[定义层-Action-Card-EN]]、[[定义层-State-EN]] |
| Implementation walkthrough example | [[实现示例-爱诺-EN]] |

## 6. Maintenance Conventions

- **Order authority**: when `结算顺序.md` changes, review the affected pages; code order constants and insertion points follow it.
- **Re-paste source when the implementation changes**: section-5 blocks are verbatim from the repository; re-paste and update the footer.
- **New entries**: template + one row in section 4; file name `卡牌研究-<entry>.md` (English: `卡牌研究-<entry>-EN.md`).
- **Conclusion status** only uses: rules broken down / partially implemented / not implemented / pending test; do not write unsupported claims.
- Pages use wiki links; `_Sidebar.md` / `_Footer.md` are maintained centrally.

---

Last verified: 2026-10-19 (code: `new/crates/definitions/src/families/action_card/zones/pile/mod.rs:put_bottom_many`)
