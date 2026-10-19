# Card Research: Lost Legacies in the Sand

> [[卡牌研究-沙中遗事|中文]] · English

*Scope: an interaction-chain study of card 330012, Lost Legacies in the Sand - research target, card text, step-by-step settlement sequence, basis, framework mapping (real source), disputes, and pending tests. Focus: **bottom-deck order (D273) + draw-count timing + Arcane frequency**. *

---

## 1. Research Target

| Item | Content |
|---|---|
| Card id | `330012` (action card, Event family id region) |
| Name | Lost Legacies in the Sand |
| Type / tags | Event card (`GCG_CARD_EVENT`); Arcane Legend (`GCG_TAG_LEGEND`) / Undiscoverable (`GCG_TAG_NON_DISCOVERABLE`) |
| Cost (playcost data) | `GCG_COST_LEGEND` x 1 |
| Data file | `.cache/genshin-db/cards/ChineseSimplified/tcgactioncards/lostlegaciesinthesand.json` |
| Interaction chain studied | **Put at deck bottom (order of multiple cards) -> draw (timing of the count)**, combined with the **Arcane Legend** per-match limit |
| Why it matters | The rulebook has **no** rule for "place at the bottom of the deck"; the order of multiple placed cards is supplied only by D273 (a user ruling); the draw-count timing in "place first, then draw" is easy to get wrong; the Arcane limits / opening-hand guarantee span three modules |
| Code location | Section 5: keyword / pile / hand primitives exist, **but there is no card definition for 330012** |

## 2. Card Text

### 2.1 The two modes (verbatim)

> Choose one:
> Place 1 card in your opponent's Hand with the highest Current Elemental Dice Cost at the bottom of their deck.
> Or
> Place all cards in your Hand at the bottom of your deck, then draw the same number of cards +1.
> (Each player can only play 1 Arcane Legend card per match; this card is guaranteed to be in your starting hand.)

| Mode | Effect | Affected side | Draws? |
|---|---|---|---|
| Mode 1 | Place 1 card in the opponent's hand with the highest current Elemental Dice Cost at the bottom of their deck | Opponent | No |
| Mode 2 | Place all of your hand at the bottom of your deck, then draw the same number + 1 | You | Yes (same number + 1) |

The two modes are exclusive ("or"), but **when** the choice happens (at play time / at resolution time) is not specified by the rulebook or the card text -> sections 6 and 7.

### 2.2 Keywords and markers

| Marker | Meaning | Basis |
|---|---|---|
| `$[K59]` | Select | `generated/data/keywords.json` K59: choose 1 card from a specific set and activate its effect |
| `$[K3002]` | Current Elemental Dice Cost | K3002: Cost Increase / Cost Reduction attached to an Action Card changes the current cost; play-time dice-cost reductions do not affect this cost |
| Arcane Legend / `{SPRITE_PRESET#3007}` | Arcane Legend | Rulebook, Special Terms, Arcane Legend; tag type `tags::action_card::event::arcane_legend::ArcaneLegend` |
| Undiscoverable | Undiscoverable | tag type `tags::action_card::common::undiscoverable::Undiscoverable` |
| Arcane Edict (K311) | Tracks Arcane Legend uses | K311: an Arcane Legend card can only be played while an Arcane Edict is present; playing it consumes the current match's Arcane Edict chance |

> [!IMPORTANT]
> Per K3002, "current Elemental Dice Cost" = **base cost + Cost Increase / Cost Reduction**, and **not** play-time reductions.
> Mode 1 compares this value, not the base cost in the card definition.

## 3. Step-by-Step Settlement Sequence

### 3.1 Common lead-in: playing the card

| No. | Action | Order basis | Current implementation (file:symbol) |
|---|---|---|---|
| S1 | Choose a mode (one of two, K59 Select) | Card text: "Choose one" | **Missing**: `Step` is a static op list; there is no "choose one effect" op; no card definition either |
| S2 | Pre-play checks: card in hand; Arcane `can_play == Allowed` (not played yet + Edict present); card's own play condition | K311 / D217 | `flow/play_card.rs::play_card_arcane`, `play_card` |
| S3 | "Before play" triggers: both sides ordered by section 1, then **executed** | `结算顺序.md` section 1; S7.5 | `flow/play_card.rs` (`PlayTiming::Before`, executed by this layer) |
| S4 | Pay the cost | Rulebook, Taking Actions | `flow/play_card.rs::place_card` (`dice().pay`); LEGEND cost mapping in section 6 |
| S5 | Leave hand: removed from hand, current-cost table, and hand-card state table; event cards enter no zone after resolution | Rulebook, Game Areas VI; `play_card.rs` convention | `flow/play_card.rs::place_card` |
| S6 | Effect body = **one step**: execute the mode's ops | D204 / D208; card-text order | Mode 2: `keywords::step` (`PutHandToPileBottom` -> `DrawCards`); Mode 1: **missing** |
| S7 | End of step: execute pending / insert reaction sub-settlements (none for this card) | D204; `结算顺序.md` section 2 | `keywords/step.rs::run_step`; `flow/play_card.rs` step-end flush |
| S8 | "After play" triggers: dispatched only, not executed (caller executes at step boundaries) | `结算顺序.md` section 1; D186 | `flow/play_card.rs` (`PlayTiming::After`) |
| S9 | Arcane bookkeeping: on success `record_play` (played +1, consume Edict per K311) | K311 / D264 | `flow/play_card.rs::play_card_arcane` |
| S10 | Defeat cleanup / terminal check (no damage here, but the flow still runs) | Rulebook, Other Rules | `flow/play_card.rs` |

> [!NOTE]
> **S9 happens after S6**: `play_card_arcane` runs the whole normal play flow (including the effect step) first and only then calls `record_play`.
> A failure (not enough dice, condition not met) pays nothing, does not leave the hand, and does not consume the Edict.

### 3.2 Mode 2: place all hand at the bottom -> draw the same number + 1

Let H be the hand size before playing (including this card), and P the pile size above.

| No. | Action | Detail / order |
|---|---|---|
| M1 | Record the hand size N at **step start** | S5 already removed this card, so **N = H - 1**; the dynamic count is captured once at step start (D204; `EffectEnv::step_start_hand`) |
| M2 | Place each hand card at the bottom of your deck | Processing order **new -> old** (D273): later-acquired first, earlier-acquired last; later-processed cards end up lower, so **later-acquired cards end up higher** |
| M3 | Draw N + 1 | Draw from the **top** of the pile one by one (rulebook, Game Areas V); the count was fixed at M1, so it does not become 0 + 1 after the hand is emptied |
| M4 | Hand after resolution | Net hand = N + 1 = H (same as before playing); pile net -1 (the Arcane card leaves the match and enters no zone) |
| M5 | Edge: empty hand | N = 0 -> nothing to place, draw 0 + 1 = 1 |
| M6 | Edge: empty pile | After placing, the pile is exactly the N placed cards; drawing N+1 can only take those N (the rulebook's "no card gained when the pile has no cards" only covers drawing when there are none) |
| M7 | Edge: drawing just-placed cards? | If P >= N+1, all drawn cards come from the original pile top; if P < N+1, the draw enters the just-placed bottom block and takes from its top (the later-acquired ones first). The user ruling leans toward "must not include just-placed cards" -> sections 6 and 7, **pending test** |
| M8 | Hand limit | The hand is emptied first and then H cards are drawn; H <= 10 (the hand limit before playing), so this mode does not trigger overflow discard |

**Ordering examples** (acquisition order a < b < c, so c is latest; processing new -> old = c, b, a):

| Example | Hand before playing | Pile (top -> bottom) | Pile after placing | Draw N+1 | Result |
|---|---|---|---|---|---|
| A | Arcane + a,b,c (H=4) | `[1..10]` | `[1..10, c, b, a]` | 4 cards: 1,2,3,4 | No just-placed card drawn |
| B | Arcane + a,b,c (H=4) | `[1, 2]` | `[1, 2, c, b, a]` | 4 cards: 1,2,c,b | Just-placed c and b are drawn (later-acquired higher) -> pending test |
| C | Only the Arcane card (H=1) | `[1..10]` | unchanged | 1 card: 1 | Degenerate: N=0, draw 1 |
| D | Arcane + a,b,c (H=4) | `[]` | `[c, b, a]` | 4 requested, only 3 available: c,b,a | When only placed cards remain, draw them top -> bottom |

> [!WARNING]
> Example B is the key dispute: the placed cards are at the **bottom**, but when the pile above is insufficient the draw exhausts it and enters the bottom block.
> This conflicts with the intuition that drawn cards must not include just-placed cards; the rulebook is silent, so this page marks it **pending test** and does not decide.

### 3.3 Mode 1: place the opponent's highest-current-cost hand card at the bottom

| No. | Action | Detail / order |
|---|---|---|
| O1 | Build the candidate set | All current opponent hand cards (`TargetSelector::HandCards(Opponent)`) |
| O2 | Compare "current Elemental Dice Cost" | = base cost + Cost Increase / Cost Reduction (K3002); play-time reductions do not affect it; the comparison rule (total dice count) is not specified -> section 6 |
| O3 | Pick the highest | What to do on a tie is **not specified** -> sections 6 and 7 |
| O4 | The card leaves the opponent's hand | Remove from hand, opponent's current-cost table, and opponent's hand-card state table (same convention as S5) |
| O5 | Put it at the bottom of the opponent's deck | Single card, so no multi-card ordering; append to the end of `entries`, extend the tail segment by 1 (random segments too) |
| O6 | Side effect | The opponent draws it later; if the tail segment is a **random segment**, the appended card joins that random pool -> section 6, pending confirmation |
| O7 | Edge | Opponent hand empty: no legal target; whether the card can still be played / how it degrades is not specified -> section 7 |

Mode 1 **does not draw**; your hand and pile are unchanged.

### 3.4 Mode comparison

| Item | Mode 1 | Mode 2 |
|---|---|---|
| Affected side | Opponent | You |
| Cards placed | 1 | all hand cards (H - 1 after S5) |
| Placement order | none (single card) | new -> old (D273), later-acquired higher |
| Draw | none | N + 1 cards, N = hand size at step start |
| Net hand change | opponent -1 (into deck bottom) | your hand returns to H |

## 4. Basis

### 4.1 Playing an action card (event card)

> Rulebook, Taking Actions, Fast Action [Play Card]:
> Pay the required cost with Elemental Dice and play a card from your hand. Hand cards fall into these types:
> [Equipment Card] Equip to a character and strengthen it.
> [Support Card] Place in your support zone for ongoing support.
> [Event Card] After playing, resolve all of its effects at once.

This card has no "Combat Action (Action Card)" tag, so it is a fast action (`flow/play_card.rs` convention: no combat-action rule = fast action).

### 4.2 Pile and drawing

> Rulebook, Game Areas V, Pile:
> Before the game, shuffle all Action Cards in the deck to form the pile. When drawing, draw Action Cards from the top of the pile into the hand. If the pile has no cards, the player gains no card.

> Rulebook, Game Areas VI, Hand:
> After the game starts, draw 5 cards from the pile as the starting hand. At the end of each round, both players draw 2 cards. Only Action Cards in the hand can be played or used for Elemental Tuning. The hand limit is 10; cards drawn beyond it are automatically discarded.

### 4.3 Arcane Legend

> Rulebook, Special Terms, Arcane Legend:
> Each player can only use 1 Arcane Legend card per match. An Arcane Legend card is guaranteed to be in your starting hand. (If the number of Arcane Legend cards in the deck exceeds the starting hand size, random Arcane Legend cards will appear in the starting hand.)

> Rulebook, Game Preparation:
> (1) Both players draw 5 starting cards. Then each player has one chance to replace any number of cards in their hand.

| Point | Rule | Our implementation |
|---|---|---|
| One per player per match | Rulebook + K311 | `rules::ops::arcane::ARCANE_LEGEND_PER_GAME`, `ArcaneEdict`; D264 |
| Guaranteed in opening hand | Rulebook | `HandState::draw_opening` draws Arcane first via a predicate; D17 / D90 |
| Edict consumption | K311 | `ArcaneEdict::record_play`; `flow::play_card::play_card_arcane` |
| Mulligan | Rulebook grants one chance | **Not implemented**: `rules::ops::opening::PregameStep::Mulligan` is marked pending |

### 4.4 Step (the atomic unit inside one effect)

> User ruling (D208): "...Lost Legacies placing all cards is actually ordered by later-acquired cards being higher after being put at the bottom; you can put them one by one, but wrap it as one step."

> User ruling (D204): a step = all actions inside one observable effect; **actions execute in written order**; **no external settlement may be inserted inside a step**; triggers are dispatched only at the end of the step.

> User ruling (D209): implement putting cards at the bottom as a generic function whose **insertion order is supplied by the caller as a function**.

For this card: mode 2's "place each card at the bottom" and "draw N+1" are **two ops inside one effect body (one step)**, executed in card-text order (place first, then draw) with no insertion in between.

### 4.5 Bottom order (D273, user ruling)

> User's words (D273): "The order means: cards that later enter the hand, after being placed at the bottom of the deck, are in a higher position."

| Point | Ruling |
|---|---|
| Final order | When multiple cards are placed, **later-acquired cards end up higher** (closer to the top, drawn earlier); earlier-acquired cards sink deeper |
| Processing order | D273's operational convention: process **new -> old** (push later-acquired first, earlier-acquired last) |
| Precondition | The hand must record **acquisition order**; `HandState` is currently **unordered** (D90), see `留空.md` #133 |
| Nature | The rulebook has **no** "place at deck bottom" entry (full-text search finds none); this is a user-supplied convention, **pending in-game test** |

> [!WARNING]
> Order semantics are bound to the specific primitive and must not be mixed:
> - `put_bottom` **appends to the very bottom**: processing new -> old leaves the older cards deeper and the newer cards on top (matches D273).
> - `put_bottom_many` **inserts at the top of the bottom region** (later-processed is higher): to satisfy D273 the processing order must be **reversed (old -> new)**;
>   passing D273's "new -> old" directly to `put_bottom_many` **reverses** the final order. See section 5.2 source and tests.

> [!NOTE]
> `put_bottom_many` **only accepts a homogeneous list** `&[(EntityId, CardId)]` (each item is an entity id + card id; there is no per-item order field), and the order is entirely supplied by the `order` function.
> So D273's "new -> old" has two correct landings: push one by one with `put_bottom` (works directly), or invert the `order` function (old -> new) when using `put_bottom_many`. Both satisfy D273's **final order** (later-acquired higher).

### 4.6 Arcane Edict per player (D264)

> D264: the Arcane Edict is modeled **per player** (available / played); the rulebook's "each player" wins over K311's "current match" wording.

### 4.7 Mapping to `结算顺序.md`

> `结算顺序.md` section 1, order within the same timing (Rulebook, Other Rules, Settlement Order):
> 1. Current player first: resolve all effects of the current player, then the opponent's.
> 2. Within one player, by source category: character cards -> character equipment and statuses -> team combat statuses -> summons -> support cards.
> 3. Within the same category, by entry order (earlier first).
> 4. Exact ties keep registration order (stable, no reordering).

> `结算顺序.md` section 3, common insertion points (rows relevant to this card):
> | Timing | What is inserted | Basis |
> |---|---|---|
> | Summon / create | Execute at the step's own position (never earlier than damage) | card-text order |
> | End Phase | Resolve all End Phase triggers by source category | Rulebook, Round Flow, End Phase |

| This page's step | `结算顺序.md` entry | Relationship |
|---|---|---|
| S3 / S8 (before / after play triggers) | Section 1 (current player -> source category -> entry order -> registration order) | There may be multiple triggers at one timing, ordered by section 1; `flow/play_card.rs` follows S7.5 (current player first) |
| S6 (two ops inside one effect step) | Section 2, insertion-based settlement (not a stack) | The internal order is card-text order (D204), **not** section 1's multi-effect ordering; place then draw is fixed |
| S7 (step-end flush / trigger dispatch) | Section 2 + D204 (insertion only between steps) | Pending work from this step is handled at **step end**; reaction sub-settlements are inserted there; no insertion inside the step |
| S6's place / draw | Section 3, "Summon / create: execute at the step's own position" | **Same spirit**: placing and drawing both execute at the effect step, not earlier than payment / before-play; section 3 has no "place at bottom" row, so the order is supplied by card text + D204/D273 |
| S2 / S9 (Arcane check / bookkeeping) | Not in `结算顺序.md` | "Can it be played" and post-success bookkeeping are governed by the Arcane Legend special term + K311 + D264 |

> [!NOTE]
> Section 1 applies when multiple effects share one timing. Mode 2 is a sequence of actions inside a single effect (one step), so its internal order follows the card text, not section 1's source categories.

## 5. Framework Mapping (real source)

> [!IMPORTANT]
> Every block below is copied verbatim from the current repository (doc comments included) and labelled `file:symbol`; re-paste when an interface changes.

### 5.1 Overview

| Capability | Status | Location |
|---|---|---|
| Pile bottom (single / many) | **Exists** | `families/action_card/zones/pile/mod.rs::put_bottom` / `put_bottom_many` |
| Draw (single / many, exact branches) | **Exists** | `pile/mod.rs::draw_top` / `draw_many` |
| Mode 2 "all hand to bottom" keyword | **Exists (with gaps)** | `keywords/keyword.rs::put_hand_to_pile_bottom` (rebuilds the pile via `from_fixed`) |
| Mode 2 "draw same number + 1" | **Exists** | `keywords/op.rs::DrawCount::HandAtStepStartPlus` + `keywords/keyword.rs::draw_cards` |
| Step + intra-step order | **Exists** | `keywords/step.rs::Step` / `run_step` |
| Arcane check / bookkeeping | **Exists** | `families/status/arcane_edict.rs::ArcaneEdict`, `rules/ops/arcane.rs`, `flow/play_card.rs::play_card_arcane` |
| Arcane play entry | **Exists** | `flow/play_card.rs::play_card_me_arcane` etc. |
| Arcane first in opening hand | **Exists** | `families/action_card/zones/hand/mod.rs::draw_opening` |
| Mode 1 "pick opponent's highest current-cost hand card" | **Missing** | no single-hand-card-to-bottom keyword op, no max-current-cost selector |
| "Choose one" two-mode branch | **Missing** | `Step` is a static `Vec<KeywordOp>`; no choose-one-effect op |
| 330012 card definition | **Missing** | `crates/cards/` currently only has Aino |
| Arcane cost (LEGEND) mapping | **Missing** | `CostComponent` has only three categories |
| Pile-enter / hand-enter triggers | **Missing** | pile module has only `stats` / `record`, no trigger registry |
| Hand acquisition order | **Missing** | `HandState` unordered (D90); `留空.md` #133 |

### 5.2 Pile: bottom and draw

`new/crates/definitions/src/families/action_card/zones/pile/mod.rs` - **single-card bottom** (true append to the end):

```rust
    /// **置底**：把这张牌移到牌库最下面。
    ///
    /// 语义（D89/D93）：
    /// 1. 实体不在牌库 -> None（状态不变）；
    /// 2. 先按「移除」处理：它自己的状态随位置一起消失；
    /// 3. 追加到 entries 末尾；尾部追加不影响其它位置。最后一段的区间长度 +1
    ///    （同 pool 的随机段一起 +1）。
    pub fn put_bottom(&self, entity: EntityId) -> Option<PileState> {
        let position = self.position_of(entity)?;
        let mut next = self.clone();
        let entry = next.remove_at(position)?;
        next.append_entry(entry);
        next.stats.on_put_bottom();
        Some(next)
    }
```

`pile/mod.rs` - **multi-card bottom** (generic; order injected by the caller):

```rust
    /// **通用「把若干新牌放牌组底」**（D209）：放几张、按什么顺序放都由调用方指定。
    ///
    /// - cards：要放到底部的新牌（实体号 + 卡 id；已在牌库里的 / 重复的会被忽略）；
    /// - order：第 step 次（0 起）放 cards 里的哪一张（返回 Some(cards 的下标)）；None 表示结束；
    ///   越界 / 重复下标会被忽略；
    /// - 放置语义（例：330012「将我方所有手牌置于牌组底」）：逐张放到**底部区域顶端**——
    ///   即每次都插在「本次已经放好的那叠」的最上面，所以**后放的在底区更上面**；
    /// - 卡 id / 实体都来自调用方，本函数不建映射表。
    ///
    /// 失败语义：没有一张真正放进去 -> None（状态不变）。
    pub fn put_bottom_many(
        &self,
        cards: &[(EntityId, CardId)],
        order: impl Fn(Nat) -> Option<Nat>,
    ) -> Option<PileState> {
        if cards.is_empty() {
            return None;
        }
        let card_count = Nat::new(cards.len() as _);
        let anchor = self.len();
        let mut next = self.clone();
        let mut used: Vec<Nat> = Vec::new();
        let mut placed = Nat::ZERO;
        let mut step = Nat::ZERO;
        while step < card_count {
            let Some(index) = order(step) else {
                break;
            };
            step = nadd!(step, Nat::new(1));
            if index >= card_count || used.contains(&index) {
                continue;
            }
            let Some((entity, card)) = at(cards, index).copied() else {
                continue;
            };
            if next.contains(entity) {
                continue;
            }
            used.push(index);
            next.insert_entry(anchor, PileEntry::new(entity, card));
            placed = nadd!(placed, Nat::new(1));
        }
        if placed.get() == 0 {
            return None;
        }
        let mut count = Nat::ZERO;
        while count < placed {
            next.stats.on_put_bottom();
            count = nadd!(count, Nat::new(1));
        }
        Some(next)
    }
```

> [!IMPORTANT]
> The two primitives have **different** order semantics:
> - `put_bottom` appends to the end of `entries` (very bottom). Processing new -> old leaves older cards deeper, so **newer cards are higher** (matches D273).
> - `put_bottom_many` inserts every card at the anchor (the pre-loop end, i.e. the top of the bottom region), so **later-processed cards are higher**.
>   To satisfy D273 the processing order must be **old -> new**; passing D273's "new -> old" directly reverses the result.
>   The test `put_bottom_many_respects_order_function` pins this down: "place 10 then 11 -> the later-placed 11 is higher in the bottom region".

`pile/mod.rs` - **draw the top card** (fixed segment = segment top; random segment = uniform within the pool):

```rust
    /// 按类型 / 标签抽最上面一张；matches 是调用方注入的谓词（拿 CardId 查类型 / 标签，D20/D26）。
    ///
    /// 命中规则（D88）：固定段 = 只看段顶那张；随机段 = 池内匹配者等概率。
    pub fn draw_top(
        &self,
        hand: &HandState,
        matches: &dyn Fn(CardId) -> bool,
    ) -> Vec<(DrawBranch, Fraction)> {
        parse::draw_one(self, hand, Some(matches))
    }
```

`pile/mod.rs` - **draw n cards** (exact probability branches; fewer if the pile is short):

```rust
    /// 抓 **n 张**（不够则少给）；返回折叠后的分支列表（D83/D84/D85）。
    ///
    /// - 一张都抓不到（空库 / n = 0）-> 空 Vec；
    /// - 折叠口径见 parse.rs 文件头；
    /// - 手牌溢出时退化成有序分支（概率仍精确）。**实际对局认为不会发生溢出（D99）**，
    ///   这一句只是安全兜底：保证分支后继状态与概率一致，不是待补功能。
    pub fn draw_many(&self, hand: &HandState, n: Nat) -> Vec<(DrawBranch, Fraction)> {
        parse::draw_many(self, hand, n)
    }
```

`pile/mod.rs` - **the rebuild function used by the current keyword implementation** (`put_hand_to_pile_bottom` uses `from_fixed`):

```rust
    /// 用一串**有序**的牌建牌库：整串作为**一个固定段**（前 = 顶）。
    ///
    /// 建局时按初始卡组列表 alloc 实体号后调用这里；空列表 -> 空牌库（不建空段）。
    pub fn from_fixed(instances: Vec<(EntityId, CardId)>) -> PileState {
        let entries: Vec<PileEntry> = instances
            .into_iter()
            .map(|(entity, card)| PileEntry::new(entity, card))
            .collect();
        let mut state = PileState {
            entries,
            segments: Vec::new(),
            states: StateList::new(),
            stats: PileStats::EMPTY,
            pending: Vec::new(),
        };
        if !state.entries.is_empty() {
            state.segments.push(Segment::Fixed {
                start: Nat::ZERO,
                len: state.len(),
            });
        }
        state
    }
```

> [!WARNING]
> `from_fixed` keeps only `entries` and builds **one fixed segment**: `segments` / `states` / `pending` are all dropped.
> The current `put_hand_to_pile_bottom` rebuilds the whole pile with it, so random segments / pile shared states / pending marks are lost - a known implementation gap
> (the keyword source itself notes "the pile area needs an insert_bottom_with primitive"). `put_bottom_many` now exists, but its order function must not be copied blindly (see the semantics above).

### 5.3 Keyword: all-hand-to-bottom + dynamic draw

`new/crates/definitions/src/keywords/op.rs` - arguments and default order:

```rust
/// **把某一方全部手牌置于牌组底**（沙中遗事；D208）。
///
/// 顺序口径（用户口径）：**后处理的牌在牌组底更上面**。处理顺序**不写死**：由调用方
/// 注入 [OrderFn]（D209），默认 [default_put_bottom_order]（按手牌容器顺序从后往前）。
/// **待实测**（手牌无序，顺序只按容器顺序）。
#[derive(Clone, Copy, Debug)]
pub struct PutHandToPileBottomArgs {
    /// 哪一方（相对视角方）。
    pub side: SideScope,
    /// 处理序 -> 手牌容器下标（注入顺序，D209）。
    pub order: OrderFn,
}

impl PartialEq for PutHandToPileBottomArgs {
    fn eq(&self, other: &PutHandToPileBottomArgs) -> bool {
        self.side == other.side && self.order as usize == other.order as usize
    }
}

impl Eq for PutHandToPileBottomArgs {}

/// 默认置底顺序：**从后往前**处理手牌（后处理的牌最终在牌组底更上面）。
///
/// 输入 (处理序号 i, 手牌数 n)，输出手牌下标 = n - 1 - i。
pub fn default_put_bottom_order(index: Nat, total: Nat) -> Nat {
    if total == Nat::ZERO {
        return Nat::ZERO;
    }
    gi_genius_invokation_engine::nsub!(
        gi_genius_invokation_engine::nsub!(total, Nat::new(1)),
        index
    )
}

impl PutHandToPileBottomArgs {
    /// 用默认顺序建参数。
    pub const fn new(side: SideScope) -> PutHandToPileBottomArgs {
        PutHandToPileBottomArgs {
            side,
            order: default_put_bottom_order,
        }
    }
}
```

`op.rs` - dynamic draw count:

```rust
/// **抽几张**的表达（有动态量：沙中遗事抓「原手牌数 + 1」）。
///
/// 动态度在**一步开始时**取（D204：一步是原子结算单位），所以「先把手牌放回牌组、
/// 再抓原手牌数 + 1」这种写法不会因为手牌已经离手而算错。
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum DrawCount {
    /// 固定张数。
    Fixed(Nat),
    /// **本步开始时**那一方手牌数 + 偏移（沙中遗事 = +1）。
    HandAtStepStartPlus(Nat),
}

impl DrawCount {
    /// 固定一张。
    pub const fn one() -> DrawCount {
        DrawCount::Fixed(Nat::new(1))
    }
}

/// **抽牌**的参数。
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub struct DrawCardsArgs {
    /// 哪一方抽（相对视角方）。
    pub side: SideScope,
    /// 抽几张（不够则少给）。
    pub count: DrawCount,
}
```

`new/crates/definitions/src/keywords/keyword.rs` - executing all-hand-to-bottom:

```rust
/// **把某一方全部手牌置于牌组底**（沙中遗事；D208）。
///
/// 顺序口径：**后处理的牌在牌组底更上面**。实现上按手牌容器顺序**从后往前**追加到
/// 牌库末尾（末尾 = 底），于是容器里靠后的手牌最终落在底区更上面。
///
/// **待接入 / 待实测**：
/// - 牌库区没有「把不在牌库的牌插到底部」的公开原语（families 本块只读），这里用
///   PileState::from_fixed 重建整副牌库 —— 会丢掉随机段 / 公共状态列表；
///   需要牌库区补一个 insert_bottom_with(instance) 原语；
/// - 手牌容器声明无序，这里只按容器顺序（可复现，不承诺是玩家选择顺序）。
pub fn put_hand_to_pile_bottom(
    state: &DefState,
    env: &EffectEnv<'_>,
    args: &PutHandToPileBottomArgs,
) -> KeywordResult {
    let (sides, count) = super::target::sides_of(args.side, env.viewer());
    let mut current = state.clone();
    for side in sides.iter().take(count) {
        let player = player_of(&current, *side);
        let hand_entries = player.hand().entries();
        let total = Nat::new(hand_entries.len() as _);
        if total == Nat::ZERO {
            continue;
        }
        let mut instances: Vec<(EntityId, CardId)> = player
            .pile()
            .entries()
            .iter()
            .map(|entry| (entry.entity, entry.card))
            .collect();
        // 顺序由调用方注入（D209）；默认「从后往前」，于是后处理的牌在底区更上面。
        let mut processed = Nat::ZERO;
        while processed < total {
            let index = (args.order)(processed, total);
            if let Some(instance) = hand_entries.get(index.get() as usize) {
                instances.push((instance.entity, instance.card));
            }
            processed = nadd!(processed, Nat::new(1));
        }
        let pile = PileState::from_fixed(instances);
        let next_player = player
            .clone()
            .with_pile(pile)
            .with_hand(HandState::new());
        current = set_player(&current, *side, next_player);
    }
    KeywordResult::single(current, PendingSet::new(), env.alloc())
}
```

`keyword.rs` - executing the draw:

```rust
/// **抽牌**：每张抽取的折叠分支原样展开（PileState::draw_many 的精确概率）。
pub fn draw_cards(state: &DefState, env: &EffectEnv<'_>, args: &DrawCardsArgs) -> KeywordResult {
    let (sides, count) = super::target::sides_of(args.side, env.viewer());
    let mut branches: Vec<KeywordBranch> = vec![KeywordBranch::determined(state.clone())];
    for side in sides.iter().take(count) {
        let draw_count = match args.count {
            DrawCount::Fixed(value) => value,
            DrawCount::HandAtStepStartPlus(extra) => nadd!(env.step_start_hand(*side), extra),
        };
        if draw_count == Nat::ZERO {
            continue;
        }
        let mut next_branches: Vec<KeywordBranch> = Vec::new();
        for branch in &branches {
            let player = player_of(&branch.state, *side);
            let draws = player.pile().draw_many(player.hand(), draw_count);
            if draws.is_empty() {
                next_branches.push(branch.clone());
                continue;
            }
            for (draw, probability) in draws {
                let next_player = player.clone().with_pile(draw.pile).with_hand(draw.hand);
                next_branches.push(KeywordBranch::new(
                    set_player(&branch.state, *side, next_player),
                    branch.probability.exact_mul(probability),
                    branch.pending.clone(),
                ));
            }
        }
        branches = next_branches;
    }
    KeywordResult {
        branches,
        alloc: env.alloc(),
    }
}
```

`new/crates/definitions/src/keywords/effect.rs` - "hand sizes at step start":

```rust
    /// 填「本步开始时的双方手牌数」（动态张数用；步执行器在步开始时自动填）。
    pub fn with_step_start_hands(mut self, me: Nat, opp: Nat) -> EffectEnv<'a> {
        self.step_start_me_hand = me;
        self.step_start_opp_hand = opp;
        self
    }

    /// 本步开始时某一方的手牌数。
    pub fn step_start_hand(&self, side: Perspective) -> Nat {
        match side {
            Perspective::Me => self.step_start_me_hand,
            Perspective::Opp => self.step_start_opp_hand,
        }
    }
```

> [!WARNING]
> The current `put_hand_to_pile_bottom` has three gaps:
> 1. **It rebuilds the whole pile** via `from_fixed`, dropping segments / states / pending (see 5.2);
> 2. **It does not clean the cost table / hand-card state table**: it only calls `with_hand(HandState::new())`, leaving stale entries in `HandCosts` and `HandCardStates`;
> 3. **Order is based only on hand container order**: `default_put_bottom_order` is "container back to front", assuming container order = acquisition order; but `HandState` is declared unordered (D90 / `留空.md` #133).

### 5.4 Step and intra-step order

`new/crates/definitions/src/keywords/step.rs` - step definition and hard constraints (module header + `Step`):

```rust
//! **一步（Step）**：一个可观察效果内的全部动作（D204 / D208）。
//!
//! ## 语义（Lead 拍板 D204 / D208）
//!
//! - 步**可以**包含多个关键字操作；**步内按书写顺序依次执行**；
//! - **步内禁止插入任何外来结算**（触发、其它效果、子结算都不行）：
//!   execute_step 只调用关键字函数，**不做任何 insert / execute_pending**；
//! - 触发 / 其它效果**只在步末统一派发**：关键字函数把各区的待执行装进
//!   PendingSet 返回；步执行器把它们原样带回，由调用方在**步与步之间**执行 / 插入
//!   （D196 的 insert 只能用在步边界）；
//! - 所以一步同时是**显示单位**和**不可中断的原子结算单位**；
//! - **重复（Repeat）**（D208 / D209）：一个 Repeat 操作在执行一步时循环执行内部操作，
//!   仍然属于**同一步**、不拆步、不插入；
//! - 步与步**顺序执行**：[execute_steps_me] / [execute_steps_opp] 在每步末尾执行上一步
//!   派发出来的待执行（= 插入发生在步边界）；
//! - **反应效果**（R4 / R2）：一步内判出的反应不立即执行；本步全部操作做完后，在**步边界**
//!   用 [super::reaction::settle_inserted] 把反应子结算插入执行（做完回到原步骤），
//!   反应派发的待执行接在本步待执行之前。因此一步仍是不可中断的原子单位（D204）。
//!
//! 「执行步(state, step, env) -> 分支」在本层是**成对入口**（D29 / D34：不传侧参数）：
//! [execute_step_me] / [execute_step_opp]，共用一份实现 [run_step]。
//!
//! ## 与 D190 / D191 的关系
//!
//! 步执行本身是展开点：一个操作可能展开成多支（例如「随机 1 张手牌」），多支之间概率
//! 精确相乘；步执行器**不折叠**（折叠回由调用方在需要时做，见 flow::fold_states）。

use crate::families::character::damage_chain::executor::EntityAlloc;
use crate::flow::pending::execute_pending;
use crate::state::DefState;
use gi_genius_invokation_engine::prob::Fraction;
use gi_genius_invokation_engine::{nadd, Nat};

use super::effect::EffectEnv;
use super::keyword::{
    apply_card_status, apply_status, attach_element, cause_damage, consume_energy, convert_dice,
    create_card, discard, draw_cards, force_switch, gain_dice, heal, put_hand_to_pile_bottom,
    summon, switch_character,
};
use super::op::{KeywordBranch, KeywordOp, KeywordResult, RepeatArgs};
use super::reaction::{settle_inserted, ReactionRequest};
use super::target::Perspective;

/// **一步**：一组关键字操作（数据；顺序 = 显示 / 执行顺序）。
#[derive(Clone, PartialEq, Eq, Debug)]
pub struct Step {
    ops: Vec<KeywordOp>,
}

impl Step {
    /// 用一组操作建一步。
    pub fn new(ops: Vec<KeywordOp>) -> Step {
        Step { ops }
    }

    /// 没有操作的一步。
    pub fn empty() -> Step {
        Step { ops: Vec::new() }
    }

    /// 操作清单（只读）。
    pub fn ops(&self) -> &[KeywordOp] {
        &self.ops
    }

    /// 操作条数。
    pub fn len(&self) -> Nat {
        Nat::new(self.ops.len() as _)
    }

    /// 是否没有操作。
    pub fn is_empty(&self) -> bool {
        self.ops.is_empty()
    }
}
```

`step.rs` - executing one step (records both hand sizes at step start; inserts reaction sub-settlements at step end):

```rust
/// 共用实现：视角方已绑定在 env 里。
///
/// 一步的全部关键字操作按书写顺序执行完之后，在**步边界**把本步产生的反应子结算
/// 插入执行（R4 / R2；D204 步内不插）；反应效果派发的待执行接在本步待执行之前
/// （结算顺序.md §三 的元素伤害段落：反应效果先于「扣血后」类触发）。
fn run_step(state: &DefState, step: &Step, env: &EffectEnv<'_>) -> StepOutcome {
    let env = env
        .fork(env.alloc())
        .with_step_start_hands(state.me().hand().len(), state.opp().hand().len());
    let work = run_ops(state, &env, step.ops());
    let mut next_alloc = env.alloc();
    let mut branches: Vec<KeywordBranch> = Vec::new();
    for branch in work {
        // 步边界插入：一步内的动作已经全部做完；反应效果作为子结算执行完回到原步骤。
        let settled = settle_inserted(&branch.state, &branch.reactions, &env.fork(branch.alloc));
        for settled_branch in settled.branches {
            let mut pending = settled_branch.pending;
            for item in branch.pending.me.iter() {
                pending.push_me(item.clone());
            }
            for item in branch.pending.opp.iter() {
                pending.push_opp(item.clone());
            }
            branches.push(
                KeywordBranch::new(
                    settled_branch.state,
                    branch.probability.exact_mul(settled_branch.probability),
                    pending,
                )
                .with_reactions(settled_branch.reactions),
            );
        }
        if settled.alloc.next() > next_alloc.next() {
            next_alloc = settled.alloc;
        }
    }
    StepOutcome {
        branches,
        alloc: next_alloc,
    }
}
```

### 5.5 Hand and current cost (needed by mode 1)

`new/crates/definitions/src/families/action_card/zones/hand/mod.rs` - unordered hand and basic queries:

```rust
    /// 手牌张数（Nat，不是裸整型）。
    pub fn len(&self) -> Nat {
        Nat::new(self.entries.len() as _)
    }

    /// 手牌是否为空。
    pub fn is_empty(&self) -> bool {
        self.entries.is_empty()
    }

    /// 手牌里的全部卡牌实例（**无序**：不要假设顺序有含义）。
    pub fn entries(&self) -> &[CardInstance] {
        &self.entries
    }

    /// 手牌统计（D187；只读指针，D183；feature 关闭时读到的都是 0）。
    pub fn stats(&self) -> &HandStats {
        &self.stats
    }

    /// 这张实体是否在手牌里。
    pub fn contains(&self, entity: EntityId) -> bool {
        self.entries.iter().any(|entry| entry.entity == entity)
    }

    /// 这张实体的卡牌定义 id（不在手牌里 -> None）。
    ///
    /// 手牌自己存着「实体号 + 卡 id」，所以**不需要任何全局映射表**。
    pub fn card_of(&self, entity: EntityId) -> Option<CardId> {
        self.entries
            .iter()
            .find(|entry| entry.entity == entity)
            .map(|entry| entry.card)
    }

    /// 还能再放几张（MAX - len；已满 -> 0）。
    pub fn free_slots(&self) -> Nat {
        nsub!(Self::MAX, self.len())
    }

    /// 手牌是否还有空位。
    pub fn has_space(&self) -> bool {
        self.len() < Self::MAX
    }
```

`hand/mod.rs` - add (append to the container end) and leave hand (`swap_remove`, no discard pile):

```rust
    /// 把一张**已存在**的卡牌实体加入手牌；返回 (新状态, 是否加入)。
    ///
    /// 边界 / 失败语义（都不改状态）：
    /// - 手牌已满（10 张）-> (self.clone(), false)；
    /// - 这张实体**已经在手牌里** -> (self.clone(), false)（同一实体不能重复占位）。
    ///
    /// 注意（D99）：实际对局**认为不会发生手牌溢出**；上面「满 -> 不加」只是安全兜底，
    /// 不是正常流程。
    ///
    /// 新牌放在容器末尾（手牌无序，位置不表示任何语义）。
    pub fn add(&self, instance: CardInstance) -> (HandState, bool) {
        if !self.has_space() || self.contains(instance.entity) {
            return (self.clone(), false);
        }
        let mut next = self.clone();
        next.entries.push(instance);
        next.stats.on_added(Nat::new(1));
        (next, true)
    }

    /// 从手牌**舍弃**一张牌（移除，没有弃牌堆）。
    ///
    /// 返回新状态；这张实体不在手牌里 -> None（状态不变）。
    /// 手牌无序，移除后不承诺剩余元素的顺序。
    pub fn discard(&self, entity: EntityId) -> Option<HandState> {
        let mut next = self.clone();
        let index = next
            .entries
            .iter()
            .position(|entry| entry.entity == entity)?;
        next.entries.swap_remove(index);
        next.stats.on_discarded(Nat::new(1));
        Some(next)
    }
```

`new/crates/definitions/src/state/player.rs` - per-hand-card current-cost table (used by mode 1 comparisons):

```rust
/// **每张手牌的当前元素骰费用表**（手牌实体号 -> 当前费用）。
///
/// - 手牌无序：本表只按实体号存，**不承诺顺序**（顺序 = 手牌容器当前顺序，仅供复现）；
/// - 一张牌离开手牌 -> 这一项删掉（费用跟着这张牌，牌不在手牌就没有「当前费用」可言）；
/// - 纯函数：`with_cost` / `without` / `synced` 都返回新表，不改入参；
/// - 对外只读指针（D183）：`entries()` / `cost_of()`。
#[derive(Clone, Debug, Default, PartialEq, Eq)]
pub struct HandCosts {
    /// (手牌实体号, 当前费用)。没有用 `HashMap`（全仓禁用）。
    entries: Vec<(EntityId, CurrentCost)>,
}

impl HandCosts {
    /// 空费用表。
    pub const fn new() -> HandCosts {
        HandCosts {
            entries: Vec::new(),
        }
    }

    /// 有费用的手牌张数。
    pub fn len(&self) -> Nat {
        Nat::new(self.entries.len() as _)
    }

    /// 是否一张都没有。
    pub fn is_empty(&self) -> bool {
        self.entries.is_empty()
    }

    /// 全部条目（**只读指针**，D183）。
    pub fn entries(&self) -> &[(EntityId, CurrentCost)] {
        &self.entries
    }

    /// 这张手牌有没有费用记录。
    pub fn contains(&self, entity: EntityId) -> bool {
        self.entries.iter().any(|entry| entry.0 == entity)
    }

    /// 这张手牌的当前费用（**只读指针**；不在表里 -> None）。
    pub fn cost_of(&self, entity: EntityId) -> Option<&CurrentCost> {
        self.entries
            .iter()
            .find(|entry| entry.0 == entity)
            .map(|entry| &entry.1)
    }

    /// 写入 / 覆盖一张手牌的费用（纯函数）。
    pub fn with_cost(&self, entity: EntityId, cost: CurrentCost) -> HandCosts {
        let mut next = self.clone();
        match next.entries.iter_mut().find(|entry| entry.0 == entity) {
            Some(entry) => entry.1 = cost,
            None => next.entries.push((entity, cost)),
        }
        next
    }

    /// 删掉一张手牌的费用（纯函数；本来没有也返回等价的表）。
    pub fn without(&self, entity: EntityId) -> HandCosts {
        let mut next = self.clone();
        next.entries.retain(|entry| entry.0 != entity);
        next
    }

    /// **跟当前手牌同步**（纯函数）：
    ///
    /// - 新手牌里的每张牌：已有费用记录 -> **保留**（含已叠加的加减费 delta）；
    ///   没有 -> 用 `base_cost(card)` 建一个 `CurrentCost`；
    /// - 已经不在手牌里的牌 -> 丢掉；
    /// - 顺序 = 当前手牌容器顺序（可复现）。
    pub fn synced(
        &self,
        hand: &HandState,
        base_cost: &dyn Fn(CardId) -> Vec<CostComponent>,
    ) -> HandCosts {
        let mut next = HandCosts::new();
        for instance in hand.entries() {
            let cost = match self.cost_of(instance.entity) {
                Some(existing) => existing.clone(),
                None => CurrentCost::new(base_cost(instance.card)),
            };
            next.entries.push((instance.entity, cost));
        }
        next
    }
}
```

`new/crates/definitions/src/families/action_card/areas/cost.rs` - reading the current cost:

```rust
    /// **当前费用**（**只读指针**，D183；对外只读的入口就是它）。
    pub fn current(&self) -> &[CostComponent] {
        &self.current
    }

    /// 当前费用的总骰数（把各项数量相加；用于「够不够付」的粗略比较，真正的支付归骰池）。
    pub fn total(&self) -> Nat {
        let mut total = Nat::ZERO;
        for component in &self.current {
            total = nadd!(total, component_count(*component));
        }
        total
    }
```

`new/crates/definitions/src/keywords/target.rs` - hand candidate selectors:

```rust
    /// 手牌（候选集合 = 那一方当前手牌；随机一张牌由上层展开分支）。
    HandCards(SideScope),
    /// 手牌中**第 index 张**（顺序 = 手牌容器顺序；0 起）。
    ///
    /// **待复核**：手牌容器声明「无序」，这里只按容器顺序取下标，用于把
    /// reactions::effect::EffectOp::HandCardStatus 的 index 迁到关键字层。
    HandCardIndex {
        /// 哪一方的手牌。
        side: SideScope,
        /// 下标（0 起）。
        index: Nat,
    },
```

> [!NOTE]
> Mode 1's inputs already exist: the opponent hand candidate set (`TargetSelector::HandCards`) and each card's current cost (`HandCosts::cost_of` -> `CurrentCost::total`).
> **What is missing is the policy layer**: pick the maximum current cost, resolve ties, and a "put one hand card to the bottom" keyword op (the existing `PutHandToPileBottom` only handles "all hand cards of one side").

### 5.6 Arcane Legend: container, check, play entry, opening hand

`new/crates/definitions/src/families/status/arcane_edict.rs` - the per-player container:

```rust
/// 每位牌手一份的**秘传揭令容器**（使用机会 + 已打出张数）。
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub struct ArcaneEdict {
    /// 秘传揭令是否仍存在（存在 = 还能打出秘传）。
    available: bool,
    /// 本局该牌手已打出的秘传张数。
    played: Nat,
}

impl ArcaneEdict {
    /// 整局每位牌手最多打出 1 张秘传（规则书 + K311；复用规则层常量）。
    pub const PER_GAME: Nat = ARCANE_LEGEND_PER_GAME;

    /// 开局状态：揭令存在、还没有打出过秘传。
    pub const fn new() -> ArcaneEdict {
        ArcaneEdict {
            available: true,
            played: Nat::ZERO,
        }
    }

    /// 秘传揭令是否仍存在。
    pub const fn available(&self) -> bool {
        self.available
    }

    /// 本局已打出的秘传张数。
    pub const fn played(&self) -> Nat {
        self.played
    }

    /// 现在能不能打出秘传（复用规则层的判定顺序：先看已打出张数，再看揭令）。
    pub fn can_play(&self) -> ArcanePlay {
        can_play(self.played, self.available)
    }

    /// 只**消耗**揭令（不打牌；供「移除揭令」类效果使用，待实测）。
    ///
    /// 本来就不存在 -> None（状态不变）。
    pub const fn consume(&self) -> Option<ArcaneEdict> {
        if self.available {
            Some(ArcaneEdict {
                available: false,
                played: self.played,
            })
        } else {
            None
        }
    }

    /// 打出秘传：允许时记录「已打出 +1」并按 K311 消耗揭令；不允许 -> None（状态不变）。
    pub fn record_play(&self) -> Option<ArcaneEdict> {
        match self.can_play() {
            ArcanePlay::Allowed => Some(ArcaneEdict {
                available: if consumes_edict() {
                    false
                } else {
                    self.available
                },
                played: nadd!(self.played, Nat::new(1)),
            }),
            ArcanePlay::AlreadyPlayed | ArcanePlay::NoEdict => None,
        }
    }

    /// 这个容器的状态身份（供状态列表 / 查询按静态身份指针使用）。
    pub fn status_identity(&self) -> &'static dyn StateIdentity {
        &ARCANE_EDICT
    }
}
```

`new/crates/definitions/src/rules/ops/arcane.rs` - rule-layer check:

```rust
/// 整局每位牌手最多打出 1 张秘传（规则书第 1 条 + 关键字 #70）。
pub const ARCANE_LEGEND_PER_GAME: Nat = Nat::new(1);

/// 秘传一定在起始手牌中（规则书第 2 条；数量超过起始手牌数时只随机出现一部分）。
pub const ARCANE_LEGEND_IN_OPENING_HAND: bool = true;

/// 是否「所有秘传都在起始手牌中」：牌组里的秘传数不超过起始手牌数时成立（规则书第 2 条）。
pub fn all_arcane_guaranteed(arcane_in_deck: Nat, opening_hand: Nat) -> bool {
    arcane_in_deck <= opening_hand
}

/// 起始手牌中出现的秘传张数：等于秘传总数；超过起始手牌数时取起始手牌数（随机抽）。
pub fn arcane_in_opening_hand(arcane_in_deck: Nat, opening_hand: Nat) -> Nat {
    if arcane_in_deck < opening_hand {
        arcane_in_deck
    } else {
        opening_hand
    }
}

/// 秘传：起手一定在手上（用于把「秘传」标签转成起手抓牌谓词）。
pub fn guaranteed_in_opening_hand() -> bool {
    ARCANE_LEGEND_IN_OPENING_HAND
}

/// 打出判定结果。
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum ArcanePlay {
    /// 可以打出。
    Allowed,
    /// 本局已经打出过秘传（每人 1 张）。
    AlreadyPlayed,
    /// 秘传揭令已消耗 / 不存在。
    NoEdict,
}

/// 打出判定：played_this_game = 本局该牌手已打出的秘传张数，
/// edict_available = 秘传揭令是否仍存在。
pub fn can_play(played_this_game: Nat, edict_available: bool) -> ArcanePlay {
    if played_this_game >= ARCANE_LEGEND_PER_GAME {
        ArcanePlay::AlreadyPlayed
    } else if !edict_available {
        ArcanePlay::NoEdict
    } else {
        ArcanePlay::Allowed
    }
}

/// 打出后是否消耗秘传揭令（关键字 #70：会消耗）。
pub fn consumes_edict() -> bool {
    true
}
```

`new/crates/definitions/src/flow/play_card.rs` - Arcane play entries and shared implementation:

```rust
/// **秘传打出的结果**（Z12 / K311）：打牌结果 + **打出后**的秘传揭令容器。
#[derive(Clone, Debug)]
pub struct ArcanePlayOutcome {
    /// 普通打牌流程的完整结果（分支 / 前后派发 / 时机 / 记录）。
    pub play: PlayCardOutcome,
    /// 打出后的秘传揭令容器（已 record_play：本局张数 +1、按 K311 消耗揭令）。
    pub edict: ArcaneEdict,
}

/// **打出「秘传」行动牌**（我方；Z12 / K311）。
///
/// - 打牌**前置**：edict.can_play() 必须是 Allowed（揭令仍存在 + 本局未打出过）；
///   否则 Err(ArcaneNotPlayable(原因))、入参不变；
/// - 打牌**后置**：成功结算后 record_play（张数 +1、消耗揭令），新容器放进
///   ArcanePlayOutcome.edict（调用方写回自己持有的揭令状态）。
///
/// 与 play_card_me 的区别只在「秘传判定 + 揭令记账」：普通牌不要走这个入口。
pub fn play_card_me_arcane(
    state: &DefState,
    env: &PlayCardEnv<'_>,
    request: &PlayCardRequest<'_>,
    edict: ArcaneEdict,
) -> Result<ArcanePlayOutcome, PlayCardError> {
    play_card_arcane(state, env, request, edict, true, false)
}

/// **打出「秘传」行动牌**（我方；按牌是否带「战斗行动」规则判时机；S8.8）。
pub fn play_card_me_arcane_with_timing(
    state: &DefState,
    env: &PlayCardEnv<'_>,
    request: &PlayCardRequest<'_>,
    edict: ArcaneEdict,
    has_combat_action_tag: bool,
) -> Result<ArcanePlayOutcome, PlayCardError> {
    play_card_arcane(state, env, request, edict, true, has_combat_action_tag)
}

/// **打出「秘传」行动牌**（敌方；与 play_card_me_arcane 共用一份实现，D35）。
pub fn play_card_opp_arcane(
    state: &DefState,
    env: &PlayCardEnv<'_>,
    request: &PlayCardRequest<'_>,
    edict: ArcaneEdict,
) -> Result<ArcanePlayOutcome, PlayCardError> {
    play_card_arcane(state, env, request, edict, false, false)
}

/// **打出「秘传」行动牌**（敌方；按牌是否带「战斗行动」规则判时机）。
pub fn play_card_opp_arcane_with_timing(
    state: &DefState,
    env: &PlayCardEnv<'_>,
    request: &PlayCardRequest<'_>,
    edict: ArcaneEdict,
    has_combat_action_tag: bool,
) -> Result<ArcanePlayOutcome, PlayCardError> {
    play_card_arcane(state, env, request, edict, false, has_combat_action_tag)
}

/// 秘传打牌的共用实现：前置判定（K311）-> 普通打牌流程 -> 后置 record_play。
fn play_card_arcane(
    state: &DefState,
    env: &PlayCardEnv<'_>,
    request: &PlayCardRequest<'_>,
    edict: ArcaneEdict,
    playing_me: bool,
    has_combat_action_tag: bool,
) -> Result<ArcanePlayOutcome, PlayCardError> {
    // 0) 手牌检查优先（与普通入口一致）：不在手牌 -> NotInHand，先于秘传 / 条件判定。
    let user = if playing_me { state.me() } else { state.opp() };
    if !user.hand().contains(request.entity) {
        return Err(PlayCardError::NotInHand);
    }
    // 1) 前置：秘传揭令仍存在 + 本局该牌手还没打出过秘传（规则书·特殊词条 秘传 + K311）。
    let verdict = edict.can_play();
    if verdict != ArcanePlay::Allowed {
        return Err(PlayCardError::ArcaneNotPlayable(verdict));
    }
    // 2) 普通打牌流程（纯函数；失败 -> 入参不变、不消耗揭令）。
    let play = play(state, env, request, playing_me, has_combat_action_tag, None)?;
    // 3) 后置：成功才记账（张数 +1 并消耗揭令）。前置已确认 Allowed，这里不会失败。
    let next = edict
        .record_play()
        .ok_or(PlayCardError::ArcaneNotPlayable(edict.can_play()))?;
    Ok(ArcanePlayOutcome { play, edict: next })
}
```

`play_card.rs` - the shared pre-check / bookkeeping implementation (whole function):

```rust
/// 秘传打牌的共用实现：前置判定（K311）-> 普通打牌流程 -> 后置 record_play。
fn play_card_arcane(
    state: &DefState,
    env: &PlayCardEnv<'_>,
    request: &PlayCardRequest<'_>,
    edict: ArcaneEdict,
    playing_me: bool,
    has_combat_action_tag: bool,
) -> Result<ArcanePlayOutcome, PlayCardError> {
    // 0) 手牌检查优先（与普通入口一致）：不在手牌 -> NotInHand，先于秘传 / 条件判定。
    let user = if playing_me { state.me() } else { state.opp() };
    if !user.hand().contains(request.entity) {
        return Err(PlayCardError::NotInHand);
    }
    // 1) 前置：秘传揭令仍存在 + 本局该牌手还没打出过秘传（规则书·特殊词条 秘传 + K311）。
    let verdict = edict.can_play();
    if verdict != ArcanePlay::Allowed {
        return Err(PlayCardError::ArcaneNotPlayable(verdict));
    }
    // 2) 普通打牌流程（纯函数；失败 -> 入参不变、不消耗揭令）。
    let play = play(state, env, request, playing_me, has_combat_action_tag, None)?;
    // 3) 后置：成功才记账（张数 +1 并消耗揭令）。前置已确认 Allowed，这里不会失败。
    let next = edict
        .record_play()
        .ok_or(PlayCardError::ArcaneNotPlayable(edict.can_play()))?;
    Ok(ArcanePlayOutcome { play, edict: next })
}
```

`new/crates/definitions/src/rules/ops/opening.rs` - game-preparation steps (mulligan not implemented):

```rust
/// 游戏准备步骤（规则书·《七圣召唤》游戏准备；顺序即执行顺序）。
#[derive(Clone, Copy, PartialEq, Eq, Debug)]
pub enum PregameStep {
    /// 双方各抓 5 张起始手牌（秘传优先，D17 / D90）。
    DrawOpeningHand,
    /// 双方各有 1 次机会替换任意数量的手牌（HandState 尚无换牌原语，// 待接入）。
    Mulligan,
    /// 双方各自选择一张角色牌作为出战角色（// 待接入 角色块）。
    ChooseFirstCharacter,
}

/// 游戏准备的执行顺序。
pub fn pregame_steps() -> [PregameStep; 3] {
    [
        PregameStep::DrawOpeningHand,
        PregameStep::Mulligan,
        PregameStep::ChooseFirstCharacter,
    ]
}
```

`new/crates/definitions/src/families/action_card/zones/hand/mod.rs` - Arcane first in the opening hand:

```rust
    /// **起手**（D17 / D90）：先按「秘传」标签向牌库抓，再补足到 OPENING_SIZE 张。
    ///
    /// 参数：
    /// - pile：起手要抓的牌库（牌库快照，不改入参）；
    /// - arcane：调用方注入的谓词（拿 CardId 判断是不是「秘传」；zones 不认识标签语义）。
    ///
    /// 行为：
    /// 1. 循环：只要手牌没到 5 张、且牌库顶段还有匹配秘传的牌 -> 按谓词抓最上面一张；
    ///    抓不到匹配牌就进入下一步；
    /// 2. 补足：循环抓牌直到手牌 5 张或牌库空了；
    /// 3. 每一步的随机分支都由牌库的抓牌原语（内部走引擎 enumerate_random）给出，
    ///    这里只做**跨步分支的组合**：概率 = 前面各步概率之积（引擎给的权重相乘，不自己造分布）。
    ///
    /// 返回 (手牌, 牌库, 概率) 的分支列表；一条分支都没有 -> 空 Vec（不 panic）。
    pub fn draw_opening(
        &self,
        pile: &PileState,
        arcane: &dyn Fn(CardId) -> bool,
    ) -> Vec<(HandState, PileState, Fraction)> {
        let mut branches: Vec<(HandState, PileState, Fraction)> =
            vec![(self.clone(), pile.clone(), Fraction::ONE)];

        // 第 1 步：优先抓秘传（按谓词抓最上面一张，直到抓满或牌库顶部不再有匹配牌）。
        loop {
            let (next, progressed) = expand_branches(branches, |hand, pile| {
                pile.draw_top(hand, arcane)
            });
            branches = next;
            if !progressed || !needs_more(&branches) {
                break;
            }
        }

        // 第 2 步：补足到 5 张。
        while needs_more(&branches) {
            let (next, progressed) = expand_branches(branches, |hand, pile| {
                let remaining = nsub!(HandState::OPENING_SIZE, hand.len());
                pile.draw_many(hand, remaining)
            });
            branches = next;
            if !progressed {
                break;
            }
        }
        // D187：起手阶段单独统计抓到的张数（各分支分别累计）。
        let initial = self.len();
        branches
            .into_iter()
            .map(|(mut hand, pile, probability)| {
                let drawn = nsub!(hand.len(), initial);
                hand.stats.on_opening_drawn(drawn);
                (hand, pile, probability)
            })
            .collect()
    }
}
```

### 5.7 Play flow: placement, leaving hand, effect step

`flow/play_card.rs` - placement type (event-card effect body is supplied by the caller):

```rust
/// 行动牌的**落位**（三个变体 = ActionCardType 的三个值；落位数据由调用方按卡牌定义给）。
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
pub enum CardPlacement<'a> {
    /// 支援牌：进支援区（值三选一，D182 / 分工计划 §4.4.15）。
    Support {
        /// 支援牌的值。
        value: SupportValue,
        /// **持续回合**（Z6 / Z14；S8.6 持续回合）：由卡牌定义给；
        /// 整局用 [SupportDuration::WholeGame]，有限回合用 [SupportDuration::Round]。
        duration: SupportDuration,
    },
    /// 装备牌：挂到指定角色身上（槽位 / 武器门由卡牌标签给）。
    Equipment {
        /// 挂到哪个角色。
        character: EntityId,
        /// 槽位种类。
        slot: SlotKind,
        /// 需要的角色武器类型（武器牌才有）。
        required_weapon: Option<WeaponType>,
        /// 该角色的装备条件（武器类型）。
        character_equip: CharacterEquip,
    },
    /// 事件牌：结算完离场（不进任何区）。
    Event {
        /// 效果体（D227：关键字层一步；None = 无效果体，由调用方在「打出后」之前自己执行）。
        effect: Option<&'a Step>,
    },
}

impl<'a> CardPlacement<'a> {
    /// 这次落位对应哪个 ActionCardType（本层按它分支）。
    pub fn card_type(self) -> ActionCardType {
        match self {
            CardPlacement::Support { .. } => ActionCardType::Support,
            CardPlacement::Equipment { .. } => ActionCardType::Equipment,
            CardPlacement::Event { .. } => ActionCardType::Event,
        }
    }

    /// 装备牌要挂到的角色（其它类型 -> None）。
    fn equip_character(self) -> Option<EntityId> {
        match self {
            CardPlacement::Equipment { character, .. } => Some(character),
            CardPlacement::Support { .. } | CardPlacement::Event { .. } => None,
        }
    }
}
```

`play_card.rs` - play request:

```rust
/// 一次打牌的**请求**（本层不替你选牌 / 目标）。
pub struct PlayCardRequest<'a> {
    /// 手牌实体号（必须真在手牌里）。
    pub entity: EntityId,
    /// 当前费用（由调用方按当前费用表给：基础费用 + 加减费 delta）。
    pub cost: Vec<CostComponent>,
    /// 同色费用支付时选的颜色（SameColor 费用需要）。
    pub same_color: Option<crate::base::Element>,
    /// 落位。
    pub placement: CardPlacement<'a>,
    /// 打出的**条件**（D217；由调用方从 `ActionCardDef::play_condition()` 给，`None` = 无条件）。
    ///
    /// 本层在「手牌里有这张牌」之后、**比较是否付得起**与「打出前」触发**之前**调用它：
    /// 拒绝 -> [PlayCardError::ConditionNotMet]、入参不变。
    pub play_condition: Option<PlayConditionFn>,
}
```

`play_card.rs` - payment -> leaving hand (event cards enter no zone after resolution):

```rust
/// 支付 -> 从手牌 / 费用表 / 手牌卡状态表移除 -> 按 ActionCardType 落位。
///
/// 返回每支（局面 + 精确概率 + 待执行）；失败不改任何状态（只在克隆上算）。
fn place_card(
    user: &PlayerDefs,
    env: &PlayCardEnv<'_>,
    request: &PlayCardRequest<'_>,
) -> Result<Vec<(PlayerDefs, Fraction, Vec<FlowPending>)>, PlayCardError> {
    let Some(card) = user.hand().card_of(request.entity) else {
        return Err(PlayCardError::NotInHand);
    };
    // 支付（纯函数；付不起 -> Err、状态不变）。
    let Some(paid_dice) = user.dice().pay(&request.cost, request.same_color) else {
        return Err(PlayCardError::NotEnoughDice);
    };
    // 离开手牌：手牌区 + 当前费用表 + 手牌卡状态表（同一张牌的三个视角）。
    let hand = user
        .hand()
        .discard(request.entity)
        .unwrap_or_else(|| user.hand().clone());
    let costs = user.costs().without(request.entity);
    let hand_states = user
        .hand_states()
        .remove_card(request.entity)
        .unwrap_or_else(|| user.hand_states().clone());
    let base = user
        .clone()
        .with_dice(paid_dice)
        .with_hand(hand)
        .with_costs(costs)
        .with_hand_states(hand_states);
```

`play_card.rs` - event-card effect body executed as one step + step-end flush:

```rust
            CardPlacement::Event { effect: Some(step) } => {
                let Some(keywords) = env.keywords.as_ref() else {
                    return Err(PlayCardError::MissingKeywordEnv);
                };
                let effect_env = keywords.effect_env(request.entity);
                let stepped = if playing_me {
                    execute_step_me(&base_state, step, &effect_env)
                } else {
                    execute_step_opp(&base_state, step, &effect_env)
                };
                alloc = Some(stepped.alloc);
                events.push(FlowRecord::Step {
                    index: Nat::ZERO,
                    ops: step.len(),
                    branches: Nat::new(stepped.branches.len() as _),
                });
                let mut pending_total = Nat::ZERO;
                for step_branch in stepped.branches {
                    pending_total = nadd!(pending_total, step_branch.pending.len());
                    // 步末 flush（D204：插入只能发生在步与步之间）。
                    let flushed = execute_pending(&step_branch.state, &step_branch.pending);
                    // L1（S8.1 第 1 条）：料理事件牌**生效后**，目标角色进入「饱腹」。
                    let flushed = apply_food_satiation(&flushed, food_target);
                    // D255：结算 -> 击倒清理 -> 判终局。清理待执行并进分支 pending。
                    let mut branch_pending = set.clone();
                    let flushed =
                        apply_defeat_cleanup(&flushed, env.defeat_cleanup, &mut branch_pending);
                    let outcome = settlement_outcome(&flushed);
                    branches.push(PlayBranch {
                        state: flushed,
                        probability: probability.exact_mul(step_branch.probability),
                        pending: branch_pending,
                        outcome,
                    });
                }
                events.push(FlowRecord::Flush {
                    after_step: Nat::ZERO,
                    pending: pending_total,
                });
            }
```

> [!IMPORTANT]
> An event card's effect body is a caller-supplied `Option<&Step>` (`CardPlacement::Event`), not an `ActionCardDef` field; and `Step` is a static op list.
> Therefore "Choose one" **cannot branch at resolution time** in the current model: the caller must decide which `Step` to pass before building `PlayCardRequest` (choice moved earlier), or a new choose-one op is needed.

### 5.8 Gap list (priority)

| Priority | Gap | Impact |
|---|---|---|
| P0 | No `ActionCardDef` and no two-mode `Step` for 330012 | the card cannot be played yet |
| P0 | No branch mechanism for "Choose one" (static `Step`; no choose-one op) | the two modes cannot be chosen at resolution |
| P0 | Mode 2 migration: `from_fixed` -> `put_bottom_many` (order reversed) + clean `HandCosts` / `HandCardStates` | current version drops segments / states / pending marks and leaves stale cost / state entries |
| P0 | Mode 1 lacks a "put the opponent's highest-current-cost hand card at the bottom" op | mode 1 cannot be wired |
| P1 | Hand acquisition order (`留空.md` #133) | D273's new -> old can only be approximated by container order |
| P1 | `GCG_COST_LEGEND` -> `CostComponent` mapping | cannot express / pay the Arcane cost |
| P1 | Pile-enter / hand-enter triggers | related trigger cards cannot connect |
| P2 | Mulligan (`PregameStep::Mulligan` pending) | mulligan x Arcane-guarantee interaction untestable |
| P2 | Random tail-segment append semantics (`after_append`) | whether placement should join a random pool is unconfirmed |

## 6. Disputes

| No. | Dispute | Rulebook / data | This page's handling |
|---|---|---|---|
| C1 | Mode 1: which card to pick on a tie for highest | rulebook silent | pending test; no assumption of player choice / randomness |
| C2 | Mode 1: comparison rule for "highest cost" (total dice? category priority?) | K3002 only says the current cost changes with increases / reductions | this page reads it as "total dice count"; **pending confirmation** |
| C3 | Mode 2: may the draw include just-placed cards | rulebook silent; user ruling leans "must not include" | deterministic analysis in section 3.2 example B; **pending test** |
| C4 | Mode 2: degenerate case of an empty hand | rulebook silent; card-text formula gives 0+1 | draw 1 per the formula; **pending test** |
| C5 | What "later-acquired" is based on | D273 user ruling; D90 hand is unordered | needs acquisition order (`留空.md` #133); currently container-order approximation only |
| C6 | Does placing at the bottom trigger "enters the bottom of the deck" effects | rulebook silent; implementation has no pile-enter trigger | pending test / pending integration |
| C7 | Does appending to a random tail segment join the random pool | rulebook silent; `after_append` extends the tail segment | current implementation does join; **pending confirmation** |
| C8 | Arcane Edict per player vs global | rulebook "each player" vs K311 "current match" | D264 per player; **pending test** |
| C9 | How `GCG_COST_LEGEND` x 1 maps to `CostComponent` | data has only costtype; `CostComponent` has three categories (D168) | **pending confirmation**; no LEGEND category |
| C10 | When the two modes are chosen (play time / resolution time) | card text only says "Choose one" | pending test |
| C11 | Mode 1 with an empty opponent hand | rulebook silent | pending test |
| C12 | Is Arcane still guaranteed after a mulligan | rulebook only guarantees the starting hand | mulligan not implemented; pending test |
| C13 | Implementation of "random Arcane cards" when there are more Arcane cards than opening cards | rulebook says random | `draw_opening` draws matching top cards; equivalent under a shuffled pile, **pending review** |
| C14 | Should mode 2 also clear hand-card states / current costs | cards leaving the hand should be cleaned (hand-area convention) | current keyword implementation does **not**; see section 5.3 |

## 7. Pending Tests

| No. | Item | Current handling | Waiting for |
|---|---|---|---|
| T1 | Mode 1: tie for highest | not implemented, no assumption | in-game test / official precedent |
| T2 | Mode 1: highest-cost comparison rule | read as `CurrentCost::total()` | K3002 details / in-game test |
| T3 | Mode 2: can the draw include just-placed cards | keep the deterministic branch (example B) | in-game test (user ruling leans "must not include") |
| T4 | Mode 2: empty-hand degenerate case | draw 1 per the formula | in-game test |
| T5 | D273 final order | document/tests say "newer higher" | in-game confirmation (D273 is already a user ruling) |
| T6 | Does placement trigger "enters the bottom" effects | no trigger | rulebook / in-game test |
| T7 | Placement into a random tail segment | current implementation joins the random segment | rulebook / in-game test |
| T8 | Arcane Edict per player vs global | D264 per player | in-game test |
| T9 | How the Arcane cost is paid | not wired | data / rulebook / in-game test |
| T10 | When the two modes are chosen | not implemented | in-game test |
| T11 | Mode 1 with an empty opponent hand | not implemented | in-game test |
| T12 | Mulligan x Arcane guarantee | not implemented | test after mulligan lands |
| T13 | "Random Arcane cards" when Arcanes exceed the opening hand | `draw_opening` draws top cards | review under the shuffle model |
| T14 | Do mode 2's uncleaned hand states / costs matter | current implementation leaves them | review after the fix |

### 7.1 Existing tests (primitives)

| Test | Coverage |
|---|---|
| `keywords::keyword::tests::put_hand_to_pile_bottom_keeps_later_cards_above` | all-hand bottom: later container cards are higher in the bottom region (current approximation of D273) |
| `keywords::keyword::tests::injected_order_changes_the_bottom_order` | order-function injection changes the result |
| `families::action_card::zones::pile::tests::put_bottom_many_respects_order_function` | `put_bottom_many`: later-processed cards are higher |
| `families::action_card::zones::pile::tests::put_bottom_appends_and_drops_own_states` | single-card bottom: append + own states disappear with the position |
| `families::action_card::zones::pile::tests::draw_many_amount_clamps_to_available` | draw-count cap / empty-pile convention |
| `families::action_card::zones::hand::tests::opening_hand_prefers_arcane_cards` | Arcane drawn first in the opening hand |
| `families::status::arcane_edict::tests::fresh_container_allows_arcane_and_records_play` | one per match + bookkeeping |
| `flow::play_card::tests::arcane_play_consumes_the_edict_and_rejects_the_second_play` | Arcane pre-check / second play rejected |
| `flow::play_card::tests::arcane_play_opp_binds_the_other_side_and_records_the_edict` | opponent entry / bookkeeping |

> [!NOTE]
> There are **no** card-level tests for 330012 yet (no card definition); the table lists existing primitive tests as the regression base for wiring.

---

Last verified: 2026-10-19 (code: `new/crates/definitions/src/families/action_card/zones/pile/mod.rs:put_bottom_many`)
