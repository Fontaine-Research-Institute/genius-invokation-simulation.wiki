# Card Research - <Entry Name>

> [[卡牌研究-模板|中文]] · English

*Scope: settlement order and interaction-chain research for <Entry Name> (card <id> / keyword combination): step-by-step sequence, basis, framework mapping (real source), disputes, and pending tests.*

> [!NOTE]
> How to use: copy this page, rename it to `卡牌研究-<EntryName>-EN.md`, fill in the 7 sections below, and add a row to [[卡牌研究-EN]].
> Writing requirements are in [[卡牌研究-EN]] section 2; when unsure, write "pending test" instead of inventing.

---

## 1. Research Target

| Item | Content |
|---|---|
| Card id / entry | `<id>` (family id region) |
| Name | <name> |
| Type / tags | <event / support / equipment / character / summon / status; tags> |
| Interaction chain studied | <one sentence, e.g. "place at bottom -> draw", "Talent -> effect -> Normal Attack -> double-negative chain"> |
| Why it matters | <rulebook silence / implementation gap / frequently asked order point> |
| Data / code basis | card data file; `结算顺序.md`; decision-log D numbers |

## 2. Card Text

> Card text (verbatim):
> <paste every line of the card description here>

| Mode / paragraph | Content | Affected side | Branches / edges |
|---|---|---|---|
| <mode 1> | <text> | <you / opponent> | <count / target / edges> |
| <mode 2> | <text> | <you / opponent> | <count / target / edges> |

| Key marker | Meaning | Basis |
|---|---|---|
| `$[K..]` / tag / cost | <meaning> | `keywords.json` K code / rulebook item |

## 3. Step-by-Step Settlement Sequence

Common lead-in (before the effect resolves):

| No. | Action | Order basis |
|---|---|---|
| S1 | <pre-check> | <rulebook / keyword / D number> |
| S2 | <payment / leaving hand> | <basis> |
| ... | ... | ... |

Effect body / the interaction chain itself:

| No. | Action | Detail / order | Edges |
|---|---|---|---|
| 1 | <first action> | <count timing / order / who goes first> | <empty set / cap / tie> |
| 2 | <second action> | <count timing / order / who goes first> | <empty set / cap / tie> |

> [!IMPORTANT]
> Multi-step effects must state two things: **when counts are computed** and **the order basis for multiple cards** (e.g. D273: later-acquired higher).
> Bottom-placement effects must also state which primitive they map to (true append to the bottom / insert at the top of the bottom region; see section 5).

## 4. Basis

| Topic | Quote / conclusion | Source |
|---|---|---|
| Rulebook, <item> | <quote> | `tcgdetailedrules_2lang.json` <file / section> |
| Keyword K<code> | <quote> | `generated/data/keywords.json` |
| Decision D<number> | <conclusion / user's words> | `决策日志.md` |

Mapping to `结算顺序.md`:

| This page's step | `结算顺序.md` entry | Relationship |
|---|---|---|
| <step> | Section 1 same-timing order / Section 2 insertion-based settlement / Section 3 common insertion points | <why it applies / does not apply> |

## 5. Framework Mapping (real source)

> [!IMPORTANT]
> Every item needs: `file:symbol` + status (exists / missing) + **real source block** (signature + doc comment + function body when needed).
> Source must match the current repository verbatim; re-paste when the interface changes. Tables are only an index.

| Capability | Status | Location |
|---|---|---|
| <capability 1> | exists / missing | `<file>:<symbol>` |
| <capability 2> | exists / missing | `<file>:<symbol>` |

### 5.1 <capability 1>

`<file>:<symbol>`:

```rust
// Paste verbatim from the current repository: signature + doc comment (function body when needed).
```

### 5.2 <capability 2>

`<file>:<symbol>`:

```rust
// Paste verbatim from the current repository.
```

### 5.x Gap list

| Priority | Gap | Impact |
|---|---|---|
| P0 | <missing> | <why it blocks> |
| P1 | <missing> | <impact> |

## 6. Disputes

| No. | Dispute | Rulebook / data | This page's handling |
|---|---|---|---|
| C1 | <dispute> | <what is written / not written> | <how handled / pending test> |

## 7. Pending Tests

| No. | Item | Current handling | Waiting for |
|---|---|---|---|
| T1 | <item> | <temporary handling> | <in-game test / rulebook update / data> |

---

Last verified: YYYY-MM-DD (code: `new/crates/definitions/src/<path>:<symbol>`)

> 若本页引用官方卡图：图片下方必须原样写 `图片来源：米哈游《原神》官方素材，版权归 miHoYo / HoYoverse 所有。<br>Image source: official Genshin Impact artwork by HoYoverse. All rights belong to miHoYo / HoYoverse.`（见仓库 `ASSETS.md` §三），并在 `assets/SOURCES.md` 登记。
