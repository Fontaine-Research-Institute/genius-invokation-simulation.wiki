# Card Research - <Name>

> [[卡牌研究-模板|中文]] · English

*Scope: <Name> (card <id>) - card text (Chinese / English originals + keyword expansion + related rulebook entries), implementation code (real source / planned code + missing work), test records, and notes.*

> [!NOTE]
> How to use: copy this page, rename it to `卡牌研究-<Name>-EN.md`, fill in the 4 sections, and add a row to section 4 of [[卡牌研究-EN]].
> Card text is verbatim; code is pasted in full; when unsure write "pending test" instead of inventing.

---

## 1. Card Text

### 1.1 Card data

| Item | Chinese | English |
|---|---|---|
| Card id | `<id>` (<family>) | `<id>` |
| Name | <Chinese name> | <English name> |
| Type / tags | <type; tag originals> | <type; tags> |
| Values / cost | <hp / maxenergy / playcost> | <same> |
| Data files | `.cache/genshin-db/cards/ChineseSimplified/...` | `.cache/genshin-db/cards/English/...` |

### 1.2 Card text (Chinese / English verbatim)

> Chinese original:
> <paste line by line>

> English original:
> <paste line by line>

### 1.3 Keyword expansion

| K code / placeholder | Name | Keyword description (source data) | Where it appears |
|---|---|---|---|
| `$[K..]` / `$[C...]` | <name> | <description> | <where> |

### 1.4 Related rulebook entries (excerpts)

> Rulebook, <item>:
> <quote>

## 2. Implementation Code

> [!IMPORTANT]
> Implemented: paste the **full** real source (verbatim, file path, no excerpts, including `use` / constants / tests and other boilerplate).
> Unimplemented: paste the **planned full code** and mark `[!WARNING] not implemented` at the start of this section, listing what is missing by capability.

### 2.1 <file / symbol>

File: `new/crates/...` (<N> lines at verification time, verbatim).

```rust
// Implemented: paste the full file verbatim from the current repository.
// Unimplemented: paste the planned full code.
```

### 2.2 Wiring (if any)

```rust
// Parent module declaration / source-table registration / other required wiring
```

### 2.3 Not implemented & what is missing (required when unimplemented)

> [!WARNING]
> Not implemented.

| Capability | Status | Missing |
|---|---|---|
| <capability> | not implemented / partial | <specific interface / data> |

## 3. Tests

| Item | Position / operation | In-game result | Our result | Conclusion |
|---|---|---|---|---|
| <item> | <concrete position + reproducible operation> | <measured / pending test> | <our result / test name> | match / mismatch / pending test |

**Reproducible verification steps**:

1. <step 1: build the position, perform the operation, observe the result>
2. <step 2>

## 4. Notes

### 4.1 Pitfalls

| Pitfall | Detail |
|---|---|
| <pitfall> | <wrong spelling -> why wrong -> correct spelling> |

### 4.2 Related D numbers

| No. | Conclusion |
|---|---|
| D<number> | <conclusion> |

### 4.3 Related pages

| Page | Content |
|---|---|
| [[卡牌研究-EN]] | column index and writing requirements |

---

Last verified: YYYY-MM-DD (code: `new/crates/...:<symbol>`)
