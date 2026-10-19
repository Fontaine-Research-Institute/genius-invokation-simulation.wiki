# Implementation Example: Aino

> [[实现示例-爱诺|中文]] · English

*Scope: the full current code of Aino (character card 1216), section-by-section rationale, framework mapping, common misuse, tests, and pending tests. Module pages: [[Crate-Cards-EN]] / [[定义层-Character-EN]].*

---

## 1. Card text and keywords

### 1.1 Basic information

| Item | Content |
|---|---|
| Card id | `1216` (character-family id region; referencing a card must carry the family, see `base/id.rs`) |
| Name | Aino |
| Family | Character (no L2 type, D51) |
| Max HP | `hp = 10` |
| Max Energy | `maxenergy = 2` (the data has only `maxenergy`, no `energy` field) |
| Synced version | `card_game_version!(6, 2)` -> `GAME_VERSION = 6.2` (**synced to**, not the repository's latest version; D245 / D246) |
| Data convention | in-game text description (verbatim); the four-language corpus kept in the repository is `new/crates/definitions/generated/data/descriptions.json` (test corpus only, not a runtime API) |
| Code location | `new/crates/cards/src/cards/character/aino/mod.rs` (371 lines at the time of verification) |

### 1.2 Tags

| Tag | Card-face `tagstext` | Type in code (unique definition path, D54 / D55) |
|---|---|---|
| Hydro | 水元素 (`GCG_TAG_ELEMENT_HYDRO`) | `tags::character::element::hydro::Hydro` -> `new/crates/definitions/src/tags/character/element/hydro.rs` |
| Claymore | 双手剑 (`GCG_TAG_WEAPON_CLAYMORE`) | `tags::action_card::equipment::claymore::Claymore` -> `new/crates/definitions/src/tags/action_card/equipment/claymore.rs` (weapon tags are defined once, under equipment; characters import the same one) |
| Nod-Krai | 挪德卡莱 (`GCG_TAG_NATION_NODKRAI`) | `tags::character::nation::nodkrai::NodKrai` -> `new/crates/definitions/src/tags/character/nation/nodkrai.rs` |

> [!NOTE]
> The tag set in code is a **type-level zero-sized tuple** `(Hydro, Claymore, NodKrai)` (D162). A tag is the type itself (D54),
> and the representation (tuple / Vec / bitmap) is still **undecided for this round** in `definitions/src/lib.rs`; see 3.7.

### 1.3 Skills

| Skill id | Name | Card-face category | `SkillKind` in code | Cost (card-face playcost) |
|---|---|---|---|---|
| 12161 | Bish-Bash-Bosh Repair | Normal Attack | `SkillKind::normal_attack()` | 1 Hydro Die + 2 Colorless Dice |
| 12162 | Musecatcher | Elemental Skill | `SkillKind::ElementalSkill` | 3 Hydro Dice |
| 12163 | Precision Hydronic Cooler | Elemental Burst | `SkillKind::ElementalBurst` | 3 Hydro Dice + 2 Energy |
| 12164 | Modular Efficiency Protocol | Passive Skill | `SkillKind::Passive` | none |

Card text verbatim (English text from the same in-game text corpus; the Chinese originals are on the Chinese page):

| Skill id | Card text |
|---|---|
| 12161 | Deals 2 Physical DMG. |
| 12162 | Deal 2 Hydro DMG with 1 stack of Agile Switch created. If you have a card with Empowerment in your Hand, deal 3 Hydro DMG instead. |
| 12163 | Deals 2 Hydro DMG and summons Cool Your Jets Ducky. |
| 12164 | (Passive) When Empowerment is attached to your card: If there is Cool Your Jets Ducky on your side, it gains 1 Usage, otherwise, gains 1 Energy. (Once per Round) |

> [!NOTE]
> The Chinese page records a verbatim-punctuation difference for 12162 (the code ends with the full-width `。` while the Chinese
> corpus entry ends with an ASCII `.`); it is marked pending in section 7 of the Chinese page and listed again below.

Two rulebook passages directly relevant to this card (English translation of the quotes carried in the framework file headers):

> Rulebook, Taking Actions - Combat Action, Use Skill:
> Pay the required cost with Elemental Dice to make your active character use a skill to attack the opponent's active character.
> After a character uses a Normal Attack or an Elemental Skill, they gain 1 Energy.
> Once a character's Energy reaches its maximum, they may spend all their Energy to use a powerful Elemental Burst!

> Rulebook, Game Areas IV:
> Some character skills create Summons in the Summon Zone. The Summon Zone can hold at most 4 Summons. Once it is full, no new Summons can be created.

> Rulebook, Special Terms - Usage(s):
> Each time this card's effect is triggered, 1 Usage is consumed. When Usages run out, this card is discarded immediately.

The quotes above are translated from the Basis headers of `new/crates/definitions/src/families/character/skill_flow/mod.rs`
and `new/crates/definitions/src/families/summon/zones/mod.rs`.

### 1.4 Keywords and related cards

| Keyword / card | K code / card id | Role in this card | Current framework status |
|---|---|---|---|
| Empowerment | K3006 | condition for 12162 (a card with Empowerment in hand); trigger for 12164 | **Identity exists**: `HAND_EMPOWERMENT` (`new/crates/definitions/src/families/action_card/areas/hand_state.rs`, boolean form, description is null in the data and stays empty); query API `HandCardStates::contains_state` exists |
| Energy | K310 | 12164 gains 1 Energy; 12163 costs 2 Energy | **Low-level support exists**: `CharacterState::energy_add` (`families/character/character.rs`), gain modifiers `energy::energy_gain` (`families/character/energy.rs`) |
| Agile Switch | `$[C170]` | 12162 creates 1 stack | **Not built**: no definition anywhere in the repository; which status family (character status / combat status) is pending confirmation |
| Cool Your Jets Ducky | summon 112161 | 12163 summons it; 12164 checks whether it is on your side and grants +1 Usage | **Framework carriers exist**: `SummonDef` (`families/summon/def.rs`) + Summon Zone (`families/summon/zones/mod.rs`); **the concrete summon definition is not built** |
| The Burden of Creative Genius | action card 212161 | related Talent card (after equipping, immediately use Precision Hydronic Cooler once); out of scope here | **No definition in the repository**; the equipment area exists (`families/character/zones/equipment.rs`), action-card definitions belong to a later block |

> [!NOTE]
> K codes come from `new/crates/definitions/generated/data/keywords.json`. The K310 description reads:
> Characters must consume Energy to use their Elemental Bursts. When characters use an Elemental Skill or a Normal Attack, they gain 1 Energy.
> This explains why 12163 costs 2 Energy and why 12164's gain lands on the same resource.
> Related card text (data): Cool Your Jets Ducky - End Phase: Deal 2 Hydro DMG. Usage(s): 2 (`K102` / `K3`).

## 2. Implementation code

Target: `new/crates/cards/src/cards/character/aino/mod.rs` (371 lines at the time of verification).

> [!IMPORTANT]
> Below is the **full file**, verbatim against the repository at verification time: `use`, constants,
> `card_game_version!`, `card_source!`, the four skill definitions, `AINO`, and the `#[cfg(test)]` tests - nothing truncated.

### 2.1 Full card file

```rust
//! 爱诺（角色牌 1216）——「第一张卡」样板。
//!
//! **数据口径**：逐字取游戏内文本描述（本地中文数据，已核对）。
//! - id `1216`；生命上限 `hp = 10`；充能上限 `maxenergy = 2`（数据里只有 `maxenergy`，没有 `energy` 字段）；
//! - 标签：水元素 / 双手剑 / 挪德卡莱；
//! - 4 个技能：12161 敲打修理法（普攻）、12162 妙思捕手（战技）、
//!   12163 精密水冷仪（爆发）、12164 模块式高效运作（被动）。
//!
//! **相关但本轮不实现**（对应定义块还没建，只在注释里列出）：
//! - 召唤物 `112161 冷静一下鸭`：结束阶段造成 2 点水元素伤害，可用次数 2
//!   （游戏内文本描述）；
//! - 天赋牌 `212161 天才之为构造之责任`：装备牌 / 战斗行动，费用 3 水 + 2 充能
//!   （游戏内文本描述）；
//! - 状态「敏捷切换」（12162 生成 1 层）；
//! - 关键词「赋能」（K3006，12162 条件 / 12164 触发）。

// 卡牌「资源与形状」（id / 牌族 / 类型 / 标签 / 定义载体 / 费用组件）在 definitions（D241），
// 本 crate 只放这张卡的具体数据；导入路径因此都走 gi-genius-invokation-definitions。
use gi_genius_invokation_definitions::base::{CardId, Element, SkillId};
use gi_genius_invokation_definitions::families::character::definition::CharacterDef;
use gi_genius_invokation_definitions::families::character::skill::{SkillCost, SkillDef};
use gi_genius_invokation_definitions::families::character::types::SkillKind;
use gi_genius_invokation_definitions::generated::Localized;
use gi_genius_invokation_definitions::resources::dice::CostComponent;
use gi_genius_invokation_definitions::tags::action_card::equipment::claymore::Claymore;
use gi_genius_invokation_definitions::tags::character::element::hydro::Hydro;
use gi_genius_invokation_definitions::tags::character::nation::nodkrai::NodKrai;
use gi_genius_invokation_engine::Nat;

/// 爱诺的卡牌 id（角色牌族）。
pub const ID: CardId = CardId::new(1216);

// ======================================================================
// 游戏版本同步（D244 / D245 / D246）：本卡已同步（核对）到的最新游戏版本
// ======================================================================
//
// 口径（用户原话）：「不写最新版本号，只写同步了的最新版本」。
// - 这个值 = 本卡**已同步（核对）**到的最新游戏版本（现在是 6.2）；
// - 「已同步到最新版本」的唯一表示 = 把宏里的数字改成最新版本号；
// - **新版本没调整这张卡时，只改这里的数字**（6, 2 -> 6, 3），卡牌内容不动、同样算同步；
// - 宏是**通用定义**，留在 gi-genius-invokation-definitions（D242），本 crate 直接调用。
gi_genius_invokation_definitions::card_game_version!(6, 2);

// ======================================================================
// 编译期源码自声明（D214 / D215 / D216）：本文件源码归属角色牌 1216
// ======================================================================
//
// - 宏是**通用定义**，留在 gi-genius-invokation-definitions（D242）；本 crate 直接调用它；
// - 路径是分段列表 ["character", "aino"]（实际代表 character/aino，D216）；
// - include_str! 以**本 crate** 的 CARGO_MANIFEST_DIR 为根 → crates/cards/src/cards/character/aino/mod.rs，
//   但 path 字段仍是 "src/cards/character/aino/mod.rs"（结构不变）；
// - 不写 id：宏自动绑定本模块上面的 pub const ID: CardId（D215）；
// - 宏展开出 pub static SOURCE：原文 + 编译期解析的 use 依赖。
gi_genius_invokation_definitions::card_source!(path: ["character", "aino"]);

/// 生命上限（数据 `hp`）。
pub const MAX_HP: Nat = Nat::new(10);

/// 充能上限（数据 `maxenergy`）。
pub const MAX_ENERGY: Nat = Nat::new(2);

/// 标签集合（**类型级零大小元组**）：水元素 / 双手剑 / 挪德卡莱。
///
/// 标签就是类型本身（D54），所以这个元组零大小、无分配。
pub type Tags = (Hydro, Claymore, NodKrai);

/// 标签集合的常量值（三个零大小标签；运行期不存在）。
pub const TAGS: Tags = (Hydro, Claymore, NodKrai);

// ======================================================================
// 技能 id：角色 id × 10 + 序号（见 base::id 的派生口径）
// ======================================================================

/// 12161 敲打修理法（普通攻击）。
pub const SKILL_ID_NORMAL_ATTACK: SkillId = SkillId::new(12161);
/// 12162 妙思捕手（元素战技）。
pub const SKILL_ID_ELEMENTAL_SKILL: SkillId = SkillId::new(12162);
/// 12163 精密水冷仪（元素爆发）。
pub const SKILL_ID_ELEMENTAL_BURST: SkillId = SkillId::new(12163);
/// 12164 模块式高效运作（被动技能）。
pub const SKILL_ID_PASSIVE: SkillId = SkillId::new(12164);

/// 只填中文的本地化文本（D120）。
///
/// 现成接口只有 `Localized::from_parts`（**没有** `from_static_zh`），
/// 所以样板用 `from_parts(Some(中文), None, None, None)` 表示「只有中文」。
const fn zh_only(text: &'static str) -> Localized {
    Localized::from_parts(Some(text), None, None, None)
}

// ======================================================================
// 效果体（全部 TODO：每一处都写明缺哪个接口，P0/P1 清单落点）
// ======================================================================

/// 12161 敲打修理法：造成 2 点物理伤害。
fn normal_attack_effect() {
    // 效果：造成 2 点物理伤害。
    // 缺：伤害结算入口 —— `DamageType::Physical` 只有类型（families/character/types.rs），
    //     `families/character/damage.rs` 的「造成伤害」入口尚未建立。
    todo!("缺：伤害结算入口（damage.rs 未建）")
}

/// 12162 妙思捕手：造成 2 点水元素伤害，生成 1 层敏捷切换；
/// 若手牌中有卡牌具有赋能，则改为造成 3 点水元素伤害。
fn elemental_skill_effect() {
    // 效果：造成 2 点水元素伤害，生成 1 层「敏捷切换」；
    //       如果手牌中有卡牌具有「赋能」，则改为造成 3 点水元素伤害。
    // 缺：伤害结算入口（damage.rs 未建）。
    // 缺：状态定义与增删接口（「敏捷切换」状态定义未建）。
    // 缺：手牌查询 + 关键词「赋能」（K3006）判定（手牌区 / 关键词查询未建）。
    todo!("缺：伤害结算入口 + 状态生成 + 手牌赋能判定")
}

/// 12163 精密水冷仪：造成 2 点水元素伤害，召唤冷静一下鸭。
fn elemental_burst_effect() {
    // 效果：造成 2 点水元素伤害，召唤「冷静一下鸭」。
    // 缺：伤害结算入口（damage.rs 未建）。
    // 缺：召唤物定义与召唤物区（冷静一下鸭 112161：SummonDef / zones/summon.rs 未建）。
    todo!("缺：伤害结算入口 + 召唤物区")
}

/// 12164 模块式高效运作（被动）。
fn passive_effect() {
    // 效果：【被动】我方卡牌被赋予「赋能」时：如果我方场上存在「冷静一下鸭」，
    //       则使其可用次数 +1，否则自身获得 1 点充能。（每回合 1 次）
    // 缺：被动 / 触发注册机制（"被赋予赋能时"的钩子未建）。
    // 缺：召唤物区查询（我方场上是否存在冷静一下鸭）。
    // 缺：回合时间线 + 每回合 1 次计数。
    // 注：自身获得 1 点充能这一步**底层已有**
    //     `CharacterState::energy_add`（families/character/character.rs），只差接线。
    todo!("缺：被动触发注册 + 召唤物区查询 + 每回合 1 次计数")
}

// ======================================================================
// 4 个技能定义
// ======================================================================

/// 技能 12161 敲打修理法（普通攻击）。
///
/// - 文案：造成 2 点物理伤害。
/// - 消耗：1 水元素骰 + 2 无色骰。
pub static SKILL_12161: SkillDef = SkillDef {
    id: SKILL_ID_NORMAL_ATTACK,
    name: zh_only("敲打修理法"),
    description: zh_only("造成2点物理伤害。"),
    kind: SkillKind::normal_attack(),
    cost: SkillCost::from_dice(&[
        CostComponent::SpecificElement(Element::Hydro, Nat::new(1)),
        CostComponent::AnyColor(Nat::new(2)),
    ]),
    effect: normal_attack_effect,
};

/// 技能 12162 妙思捕手（元素战技）。
///
/// - 文案：造成 2 点水元素伤害，生成 1 层敏捷切换。
///   如果手牌中有卡牌具有赋能，则改为造成 3 点水元素伤害。
/// - 消耗：3 水元素骰。
pub static SKILL_12162: SkillDef = SkillDef {
    id: SKILL_ID_ELEMENTAL_SKILL,
    name: zh_only("妙思捕手"),
    description: zh_only(
        "造成2点水元素伤害，生成1层敏捷切换。如果手牌中有卡牌具有赋能，则改为造成3点水元素伤害。",
    ),
    kind: SkillKind::ElementalSkill,
    cost: SkillCost::from_dice(&[CostComponent::SpecificElement(Element::Hydro, Nat::new(3))]),
    effect: elemental_skill_effect,
};

/// 技能 12163 精密水冷仪（元素爆发）。
///
/// - 文案：造成 2 点水元素伤害，召唤冷静一下鸭。
/// - 消耗：3 水元素骰 + 2 充能。
pub static SKILL_12163: SkillDef = SkillDef {
    id: SKILL_ID_ELEMENTAL_BURST,
    name: zh_only("精密水冷仪"),
    description: zh_only("造成2点水元素伤害，召唤冷静一下鸭。"),
    kind: SkillKind::ElementalBurst,
    cost: SkillCost::from_dice_and_energy(
        &[CostComponent::SpecificElement(Element::Hydro, Nat::new(3))],
        Nat::new(2),
    ),
    effect: elemental_burst_effect,
};

/// 技能 12164 模块式高效运作（被动技能）。
///
/// - 文案：【被动】我方卡牌被赋予赋能时：如果我方场上存在冷静一下鸭，
///   则使其可用次数+1，否则自身获得1点充能。（每回合1次）
/// - 消耗：无。
pub static SKILL_12164: SkillDef = SkillDef {
    id: SKILL_ID_PASSIVE,
    name: zh_only("模块式高效运作"),
    description: zh_only(
        "【被动】我方卡牌被赋予赋能时：如果我方场上存在冷静一下鸭，则使其可用次数+1，否则自身获得1点充能。（每回合1次）",
    ),
    kind: SkillKind::Passive,
    cost: SkillCost::FREE,
    effect: passive_effect,
};

// ======================================================================
// 角色牌定义
// ======================================================================

/// 爱诺的角色牌定义（第一张卡样板）。
///
/// 用 `static` 而不是 `const`：定义需要**稳定地址**（将来注册表 / 状态里存引用）。
pub static AINO: CharacterDef<Tags> = CharacterDef {
    id: ID,
    name: zh_only("爱诺"),
    tags: TAGS,
    max_hp: MAX_HP,
    max_energy: MAX_ENERGY,
    // 顺序固定：普攻 → 战技 → 爆发 → 被动（与游戏内文本描述的 skills 顺序一致）。
    skills: &[&SKILL_12161, &SKILL_12162, &SKILL_12163, &SKILL_12164],
};

#[cfg(test)]
mod tests {
    use super::*;
    use gi_genius_invokation_definitions::generated::{Lang, Resolved};

    // ------------------------------------------------------------------
    // D244 / D245 / D246：本卡声明的「已同步到」的游戏版本
    // ------------------------------------------------------------------

    #[test]
    fn game_version_matches_declared_sync_version() {
        assert_eq!(GAME_VERSION.major(), Nat::new(6));
        assert_eq!(GAME_VERSION.minor(), Nat::new(2));
        // Display 输出 major.minor。
        assert_eq!(format!("{GAME_VERSION}"), "6.2");
    }

    #[test]
    fn aino_basic_data_matches_in_game_text() {
        let aino = &AINO;
        assert_eq!(aino.id, ID);
        assert_eq!(aino.id, CardId::new(1216));
        assert_eq!(aino.name.get(Lang::ZhCn), Resolved::Exact("爱诺"));
        // 生命 / 充能上限来自数据 hp=10、maxenergy=2。
        assert_eq!(aino.max_hp, Nat::new(10));
        assert_eq!(aino.max_energy, Nat::new(2));
        // 4 个技能：普攻 / 战技 / 爆发 / 被动。
        assert_eq!(aino.skills.len(), 4);
    }

    #[test]
    fn aino_tags_are_three_zero_sized_tags() {
        // 标签 = 类型本身（D54）：三个零大小标签组合起来仍然零大小。
        assert_eq!(
            std::mem::size_of::<Tags>(),
            0,
            "标签集合必须是零大小类型（D54）"
        );
        let (element, weapon, nation) = AINO.tags;
        assert_eq!(element, Hydro);
        assert_eq!(weapon, Claymore);
        assert_eq!(nation, NodKrai);
    }

    #[test]
    fn aino_skills_match_in_game_text() {
        let skills = AINO.skills;
        let expected: [(SkillId, &str, SkillKind); 4] = [
            (
                SkillId::new(12161),
                "敲打修理法",
                SkillKind::normal_attack(),
            ),
            (SkillId::new(12162), "妙思捕手", SkillKind::ElementalSkill),
            (SkillId::new(12163), "精密水冷仪", SkillKind::ElementalBurst),
            (SkillId::new(12164), "模块式高效运作", SkillKind::Passive),
        ];
        for (skill, (id, name, kind)) in skills.iter().zip(expected) {
            assert_eq!(skill.id, id);
            assert_eq!(skill.name.get(Lang::ZhCn), Resolved::Exact(name));
            assert_eq!(skill.kind, kind);
        }

        // 消耗（数据 playcost）：12161 = 1 水 + 2 无色；12162 = 3 水；
        // 12163 = 3 水 + 2 充能；12164 = 无。
        let one_hydro_two_any: &[CostComponent] = &[
            CostComponent::SpecificElement(Element::Hydro, Nat::new(1)),
            CostComponent::AnyColor(Nat::new(2)),
        ];
        let three_hydro: &[CostComponent] =
            &[CostComponent::SpecificElement(Element::Hydro, Nat::new(3))];
        assert_eq!(skills[0].cost.dice, one_hydro_two_any);
        assert_eq!(skills[0].cost.energy, Nat::ZERO);
        assert_eq!(skills[1].cost.dice, three_hydro);
        assert_eq!(skills[1].cost.energy, Nat::ZERO);
        assert_eq!(skills[2].cost.dice, three_hydro);
        assert_eq!(skills[2].cost.energy, Nat::new(2));
        assert!(skills[3].cost.dice.is_empty());
        assert_eq!(skills[3].cost.energy, Nat::ZERO);

        // 文案：只填中文（D120），取自游戏内文本描述的 description。
        assert_eq!(
            skills[0].description.get(Lang::ZhCn),
            Resolved::Exact("造成2点物理伤害。")
        );
        assert_eq!(
            skills[3].description.get(Lang::ZhCn),
            Resolved::Exact(
                "【被动】我方卡牌被赋予赋能时：如果我方场上存在冷静一下鸭，则使其可用次数+1，否则自身获得1点充能。（每回合1次）"
            )
        );
    }

    // ------------------------------------------------------------------
    // D214 / D215 / D216 / D242：本文件源码在编译期被嵌入 SOURCE（原文，不解析、不宏展开）。
    // 宏本身留在 definitions；本 crate 的 Cargo.toml 显式打开 embed-source，所以原文一定嵌入。
    // ------------------------------------------------------------------

    #[test]
    fn source_embeds_this_file_verbatim() {
        // 归属：宏没写 id，自动绑定本模块的 ID（D215）。
        assert_eq!(SOURCE.owner, crate::source::SourceOwner::Card(ID));
        // 路径：分段列表拼出相对 crate 根的真实路径（D216）。
        assert_eq!(SOURCE.segments, ["character", "aino"]);
        assert_eq!(SOURCE.path, "src/cards/character/aino/mod.rs");
        // content 首行 = 本文件首行注释。
        assert!(SOURCE.content.starts_with("//! 爱诺（角色牌 1216）"));
        // content 里能看到宏调用本身：证明是原文，没有被展开 / 清洗。
        assert!(
            SOURCE.content.contains(
                r#"gi_genius_invokation_definitions::card_source!(path: ["character", "aino"]);"#
            ),
            "原文里应保留宏调用"
        );
        // 与磁盘原文逐字节一致（仅测试期读盘对照；运行期零 IO）。
        let disk = std::fs::read_to_string(concat!(
            env!("CARGO_MANIFEST_DIR"),
            "/src/cards/character/aino/mod.rs"
        ))
        .expect("读本文件失败");
        assert_eq!(SOURCE.content, disk, "嵌入文本必须与文件原文一致");
    }

    #[test]
    fn source_parses_use_dependencies() {
        use crate::source::DependencyKind;
        let deps: Vec<_> = SOURCE.dependencies().iter().collect();
        assert!(!deps.is_empty(), "本文件的 use 应被解析成依赖");
        // 花括号依赖：gi_genius_invokation_definitions::base::{CardId, Element, SkillId}
        assert!(deps.iter().any(|dep| dep.kind() == DependencyKind::Brace
            && dep.path().collect::<Vec<_>>() == ["gi_genius_invokation_definitions", "base"]));
        // 单条依赖：gi_genius_invokation_definitions::generated::Localized
        assert!(deps.iter().any(|dep| dep.kind() == DependencyKind::Single
            && dep.path().collect::<Vec<_>>()
                == ["gi_genius_invokation_definitions", "generated", "Localized"]));
        // 通配（tests 里的 use super::*;）解析不了：保留原文、标未解析。
        assert!(deps
            .iter()
            .any(|dep| !dep.is_parsed() && dep.raw().is_some_and(|raw| raw.contains("super::*"))));
    }

    #[test]
    fn source_is_registered_in_source_registry() {
        let entry =
            crate::source::source_of(SOURCE.path).expect("本文件应已登记到 source::SOURCE_FILES");
        assert_eq!(entry.owner, crate::source::SourceOwner::Card(ID));
        assert_eq!(entry.content, SOURCE.content);
        assert!(
            std::ptr::addr_eq(entry, &SOURCE),
            "登记项应指向同一份静态 SOURCE"
        );
    }
}
```

### 2.2 Wiring points (outside this file, but required)

Parent module declaration (end of `new/crates/cards/src/cards/character/mod.rs`):

```rust
pub mod aino;
```

Source-table registration (`new/crates/cards/src/source/mod.rs`; missing it still compiles, but `source_of` / `source_files` cannot find this card):

```rust
pub static SOURCE_FILES: &[&SourceFile] = &[&crate::cards::character::aino::SOURCE];
```

Open the card crate's source-embedding feature (`new/crates/cards/Cargo.toml`; otherwise `card_source!` keeps only ownership and embeds no text):

```toml
[dependencies]
gi-genius-invokation-definitions = { path = "../definitions", features = ["embed-source"] }
gi-genius-invokation-engine = { path = "../engine" }
```

## 3. Section-by-section rationale (why it is written this way)

> [!IMPORTANT]
> Each subsection follows the same convention: **code fragment -> card text / rule -> framework primitive (path) -> why it is written this way (D number)**.
> Infrastructure items (id / version macro / source embedding) have **no card-text sentence**; their basis is the decision number and framework mechanism, stated in the table.
> Line numbers below refer to the 371-line version at verification time; after edits, go by symbols.

### 3.1 File-header comments (data convention + related but unimplemented)

Fragment (lines 1-16):

```rust
//! 爱诺（角色牌 1216）——「第一张卡」样板。
//!
//! **数据口径**：逐字取游戏内文本描述（本地中文数据，已核对）。
//! - id `1216`；生命上限 `hp = 10`；充能上限 `maxenergy = 2`（数据里只有 `maxenergy`，没有 `energy` 字段）；
//! - 标签：水元素 / 双手剑 / 挪德卡莱；
//! - 4 个技能：12161 敲打修理法（普攻）、12162 妙思捕手（战技）、
//!   12163 精密水冷仪（爆发）、12164 模块式高效运作（被动）。
//!
//! **相关但本轮不实现**（对应定义块还没建，只在注释里列出）：
//! - 召唤物 `112161 冷静一下鸭`：结束阶段造成 2 点水元素伤害，可用次数 2
//!   （游戏内文本描述）；
//! - 天赋牌 `212161 天才之为构造之责任`：装备牌 / 战斗行动，费用 3 水 + 2 充能
//!   （游戏内文本描述）；
//! - 状态「敏捷切换」（12162 生成 1 层）；
//! - 关键词「赋能」（K3006，12162 条件 / 12164 触发）。

```

| Content | Card text / rule | Framework / basis | Why it is written this way |
|---|---|---|---|
| Verbatim from the in-game text description | Card text is the authoritative source of card data | `RULES.md` section 3, items 2 and 3: rulebook > card text / authoritative keywords > reference implementation; taking concrete card data from the reference implementation is forbidden (D122) | Tells reviewers the data source and evidence order at a glance; the card file is not something copied casually |
| Wording of hp / maxenergy | Card-face data | same as above | Records that the data has no `energy` field, only `maxenergy`, so nobody adds a fake `energy` later |
| List of related but unimplemented items | Cool Your Jets Ducky / keywords referenced by 12163 and 12164 | Scope discipline from the structure plan: what is not done this round does not enter the structure | Prevents readers from treating commented items as implemented; keeps next steps next to the card |
| Unimplemented list in the header, not scattered | - | Consistent with the no-central-registry rule in `cards/mod.rs`: everything about one card lives in its own directory | With one-directory-per-card (D163), the card context goes with the card |

> [!WARNING]
> This comment block predates the current framework. `damage.rs`, the summon definition carriers / Summon Zone, and the hand-card
> status (Empowerment) now exist, so several not-built remarks are **stale**. This page explains the current code and lists the
> stale points in section 7; do not copy the comments as the current state.

### 3.2 `use` imports

Fragment (lines 17-28):

```rust
// 卡牌「资源与形状」（id / 牌族 / 类型 / 标签 / 定义载体 / 费用组件）在 definitions（D241），
// 本 crate 只放这张卡的具体数据；导入路径因此都走 gi-genius-invokation-definitions。
use gi_genius_invokation_definitions::base::{CardId, Element, SkillId};
use gi_genius_invokation_definitions::families::character::definition::CharacterDef;
use gi_genius_invokation_definitions::families::character::skill::{SkillCost, SkillDef};
use gi_genius_invokation_definitions::families::character::types::SkillKind;
use gi_genius_invokation_definitions::generated::Localized;
use gi_genius_invokation_definitions::resources::dice::CostComponent;
use gi_genius_invokation_definitions::tags::action_card::equipment::claymore::Claymore;
use gi_genius_invokation_definitions::tags::character::element::hydro::Hydro;
use gi_genius_invokation_definitions::tags::character::nation::nodkrai::NodKrai;
use gi_genius_invokation_engine::Nat;
```

| Import | Card text / rule | Framework primitive (path) | Why it is written this way |
|---|---|---|---|
| `base::{CardId, Element, SkillId}` | card id / element / skill id | `new/crates/definitions/src/base/{id,element}.rs` | Card resources and shapes stay in definitions (D240 / D241); `CardId` / `SkillId` are newtypes over Nat, and element is a value enum |
| `families::character::definition::CharacterDef` | the shape of one character card | `families/character/definition.rs` | The definition carrier was temporarily in cards (D162 TODO) and has moved into definitions; concrete cards keep instance data only (D241) |
| `families::character::skill::{SkillCost, SkillDef}` | skill cost and definition | `families/character/skill.rs` | Skill kind / cost / definition carrier are character-family shapes (D121 / D133 / D162), not redefined at card level |
| `families::character::types::SkillKind` | card-face categories (Normal Attack / Elemental Skill / Elemental Burst / Passive Skill) | `families/character/types.rs` | The four skill kinds are framework types (D121); Charged / Plunging are only special normal-attack forms (D123-D126) and this card has none |
| `generated::Localized` | card text (Chinese-only in this card) | `generated/localized.rs` | Four-language text type (D56 / D68); Chinese-only convention in 3.9 (D120) |
| `resources::dice::CostComponent` | card-face playcost | `resources/dice/mod.rs` | Cost format belongs to the dice module; **do not create a second one** (D142 / D161; D168 defines exactly three categories) |
| three `tags::...` imports | the three card-face tags | `tags/character/element/hydro.rs`, `tags/action_card/equipment/claymore.rs`, `tags/character/nation/nodkrai.rs` | Tags are types, one file per tag (D54); each tag has exactly one definition and users import that one (D55). Weapon tags are defined under equipment and characters import the same one |
| `gi_genius_invokation_engine::Nat` | hp / energy / cost numbers | `new/crates/engine/src/nat.rs` | Business numbers default to `Nat` (saturating arithmetic); the definition layer forbids bare-int arithmetic (section 8.3; crate-level `deny(clippy::arithmetic_side_effects)`) |

> [!NOTE]
> All imports use **absolute crate paths** (`gi_genius_invokation_definitions::...`), not `use crate::...`, and there is no prelude:
> the card crate depends one-way on definitions (D240 / D241), so explicit paths make the dependency direction visible and let the
> `card_source!` use-dependency parser record which definitions modules this card relies on (D214 / D216).

### 3.3 Card id constant

Fragment (lines 30-31):

```rust
/// 爱诺的卡牌 id（角色牌族）。
pub const ID: CardId = CardId::new(1216);
```

| Point | Explanation |
|---|---|
| Why `CardId`, not `u32` | `CardId` is a Nat newtype (`base/id.rs`); an id is unique only inside its **own family** id region, so a reference to a card must carry the family. The card file already sits under the character directory, and the file location carries the family half of that information |
| Why `const` | Compile-time constant, zero runtime cost; the `const _: CardId = ID;` inside the `card_source!` expansion uses it for a type check (D215) |
| Why `pub` | The parent module / source table / tests read it as `aino::ID`; `SourceOwner::Card(ID)` also comes from it |
| Why 1216 appears only once | The constant is the single source; skill ids derive from it (see 3.8), and a test asserts `CardId::new(1216)` to catch typos |

> [!NOTE]
> `ID` must be visible where `card_source!` expands. This file puts `ID` before the macro call (line 31) purely for reading order;
> Rust item scope is order-independent. The macro deliberately writes **no id**: a missing `ID` or a wrong type is a compile error (D215).

### 3.4 `card_game_version!(6, 2)` version declaration

Fragment (lines 33-42):

```rust
// ======================================================================
// 游戏版本同步（D244 / D245 / D246）：本卡已同步（核对）到的最新游戏版本
// ======================================================================
//
// 口径（用户原话）：「不写最新版本号，只写同步了的最新版本」。
// - 这个值 = 本卡**已同步（核对）**到的最新游戏版本（现在是 6.2）；
// - 「已同步到最新版本」的唯一表示 = 把宏里的数字改成最新版本号；
// - **新版本没调整这张卡时，只改这里的数字**（6, 2 -> 6, 3），卡牌内容不动、同样算同步；
// - 宏是**通用定义**，留在 gi-genius-invokation-definitions（D242），本 crate 直接调用。
gi_genius_invokation_definitions::card_game_version!(6, 2);
```

| Point | Explanation |
|---|---|
| What the macro expands to | `pub const GAME_VERSION: GameVersion = GameVersion::new(Nat::new(6), Nat::new(2));` (`new/crates/definitions/src/version/macros.rs`) |
| Meaning of the value | **The latest game version this card has been synced to (verified against)**, not the repository's latest version (D245). 6.2 means the card was verified against 6.2 and unchanged in 6.2 |
| Why no global latest-version constant | D245 explicitly removes `CURRENT_GAME_VERSION`-style constants: no second source of version truth; each card declares only its own value |
| How to upgrade | **Change the numbers only**: 6.2 -> 6.3; card content stays untouched and still counts as synced (D246) |
| Why in the card file, not definitions | The version is a **per-card** declaration (D245); definitions provides only the `GameVersion` type and the macro (common definitions) |
| Test | `game_version_matches_declared_sync_version` asserts major / minor and the `Display` output `6.2`, guarding the macro arguments and the display format |

### 3.5 `card_source!` source self-declaration

Fragment (lines 44-54):

```rust
// ======================================================================
// 编译期源码自声明（D214 / D215 / D216）：本文件源码归属角色牌 1216
// ======================================================================
//
// - 宏是**通用定义**，留在 gi-genius-invokation-definitions（D242）；本 crate 直接调用它；
// - 路径是分段列表 ["character", "aino"]（实际代表 character/aino，D216）；
// - include_str! 以**本 crate** 的 CARGO_MANIFEST_DIR 为根 → crates/cards/src/cards/character/aino/mod.rs，
//   但 path 字段仍是 "src/cards/character/aino/mod.rs"（结构不变）；
// - 不写 id：宏自动绑定本模块上面的 pub const ID: CardId（D215）；
// - 宏展开出 pub static SOURCE：原文 + 编译期解析的 use 依赖。
gi_genius_invokation_definitions::card_source!(path: ["character", "aino"]);
```

| Point | Explanation |
|---|---|
| What the macro does | Expands to a `pub static SOURCE: SourceFile`: ownership + `path` + `segments` + `include_str!` verbatim text + compile-time parsed use dependencies (D213 / D214 / D216; `new/crates/definitions/src/source/mod.rs`) |
| Why every file self-declares | Makes the mapping from source file to card a compile-time datum; the verbatim text is directly readable at runtime with zero IO and zero allocation (D213) |
| Why the path is a **segment list** `["character", "aino"]` | The macro builds `src/cards/character/aino/mod.rs` from the segments; `segments` is preserved for tooling (D216). After D240 moved cards into their own crate, `path` still starts with `src/cards/` (layout unchanged) |
| Why no card id is written | D215: the macro automatically binds the module's `pub const ID: CardId`; a missing `ID` or a wrong type fails at `const _: CardId = ID;`, so it cannot silently bind the wrong id |
| Root of `include_str!` | `env!("CARGO_MANIFEST_DIR")` is the **calling crate's** root (the cards crate), so it reads `crates/cards/src/cards/...`; the `path` field still says `src/cards/...` |
| Why `SOURCE` is `pub static` | Definitions need a **stable address**: the source table and tests compare the same static with `std::ptr::addr_eq`; no copies are stored |
| Why dependency parsing is compile-time | D214: zero runtime IO / allocation; dependencies store only byte spans in the text and slice the text when names are requested. Unparsed entries keep their raw text (`Unparsed`) and never panic |
| Why a line in `SOURCE_FILES` is still required | Rust has no stable automatic collection of per-file statics; the summary table is a **hand-written list**. A missing line still compiles, but `source_of` / `source_files` cannot find the file (`source/mod.rs` module docs) |
| Why Cargo explicitly enables `embed-source` | The card crate must obtain the card text; enabling it explicitly prevents an upstream `--no-default-features` from switching it off (comment in `cards/Cargo.toml`) |

### 3.6 Max HP / Max Energy

Fragment (lines 56-60):

```rust
/// 生命上限（数据 `hp`）。
pub const MAX_HP: Nat = Nat::new(10);

/// 充能上限（数据 `maxenergy`）。
pub const MAX_ENERGY: Nat = Nat::new(2);
```

| Point | Explanation |
|---|---|
| Why these are definition data | Upper limits belong to the card definition (`CharacterDef::max_hp` / `max_energy`); the **current runtime value** lives in `CharacterState`. `CharacterState::from_def` states it explicitly: HP = maximum, Energy = 0 (`families/character/character.rs`) |
| Why `Nat` | Business numbers use `Nat` (`engine/nat.rs`); saturating arithmetic means hitting a cap never overflows; the definition layer forbids bare-int arithmetic (section 8.3) |
| Why constants instead of inlining into `AINO` | Tests, display, and the future card-building flow all read them; constants avoid duplicated literals and `AINO` references them directly |

### 3.7 Tag set (type-level zero-sized tuple)

Fragment (lines 62-68):

```rust
/// 标签集合（**类型级零大小元组**）：水元素 / 双手剑 / 挪德卡莱。
///
/// 标签就是类型本身（D54），所以这个元组零大小、无分配。
pub type Tags = (Hydro, Claymore, NodKrai);

/// 标签集合的常量值（三个零大小标签；运行期不存在）。
pub const TAGS: Tags = (Hydro, Claymore, NodKrai);
```

| Point | Explanation |
|---|---|
| What a tag is | A zero-sized type, one file per tag (D54); not a string, not a number, and there is no umbrella tag enum |
| Why a tuple | A tag is the type itself; `(Hydro, Claymore, NodKrai)` as a type is zero-sized and allocation-free, and `size_of == 0` can be asserted at compile time. The test `aino_tags_are_three_zero_sized_tags` is that guard |
| Why not `Vec<&str>` / a bitmap | String or numeric encoding violates D54 (tags are neither numbers nor strings); a bitmap compresses tags into numbers, which also contradicts tag-is-type. The representation itself is still **undecided for this round** (`definitions/src/lib.rs`), so `CharacterDef<Tags>` is generic (D162) and a future decision changes only that one place |
| Why the extra `TAGS` constant | The tuple type needs a value to fill `CharacterDef.tags`; three ZST values occupy no space |
| Why import concrete tag paths | D55 single definition: a card may import only the final tag type, not an upper-level collection; weapon tags are defined under `action_card/equipment/` and characters import the same one |

### 3.8 Skill ids

Fragment (lines 70-81):

```rust
// ======================================================================
// 技能 id：角色 id × 10 + 序号（见 base::id 的派生口径）
// ======================================================================

/// 12161 敲打修理法（普通攻击）。
pub const SKILL_ID_NORMAL_ATTACK: SkillId = SkillId::new(12161);
/// 12162 妙思捕手（元素战技）。
pub const SKILL_ID_ELEMENTAL_SKILL: SkillId = SkillId::new(12162);
/// 12163 精密水冷仪（元素爆发）。
pub const SKILL_ID_ELEMENTAL_BURST: SkillId = SkillId::new(12163);
/// 12164 模块式高效运作（被动技能）。
pub const SKILL_ID_PASSIVE: SkillId = SkillId::new(12164);
```

| Point | Explanation |
|---|---|
| Derivation rule | `SkillId = character id x 10 + index` (`base/id.rs`): 1216 x 10 + 1...4 = 12161...12164 |
| Why constants | No bare numbers; `SkillDef::id`, tests, and future effect functions / timing keys all use them; four named constants document which skill is which |
| Why not one array definition | The four ids have different **roles** (normal attack / skill / burst / passive); the constant names are documentation, while an array would force index-based access |

### 3.9 Chinese-only `Localized`

Fragment (lines 83-89):

```rust
/// 只填中文的本地化文本（D120）。
///
/// 现成接口只有 `Localized::from_parts`（**没有** `from_static_zh`），
/// 所以样板用 `from_parts(Some(中文), None, None, None)` 表示「只有中文」。
const fn zh_only(text: &'static str) -> Localized {
    Localized::from_parts(Some(text), None, None, None)
}
```

| Point | Explanation |
|---|---|
| Why Chinese only | D120: card text fills Chinese only and is not taken from the rulebook first; the four `Localized` slots are `Option<&'static str>` (`generated/localized.rs`), and a missing language is `None` - it is **never silently replaced** by another language (D56) |
| Why `from_parts(Some(..), None, None, None)` | The available **constructors** are only `from_parts` / `from_all` / `EMPTY` (there is no `from_static_zh`); `from_parts` is the only way to express Chinese-only without fabricating other languages |
| Why the `zh_only` helper | The four skills plus the character name and two descriptions need the same spelling; a `const fn` can be called in a `static` initializer and avoids repeating four `None`s |
| Why not `from_all` | There is no English / Japanese / Korean text; `from_all` would require strings, which would be fabrication |
| Where text will come from later | TODO(P3): look it up from `generated` by (family, card id, skill id) (structure plan section 4.4 rule 6). `generated` currently only has the `#[cfg(test)]` full corpus `TEXT_CORPUS`, with no runtime text-by-id API, so the text is written into the card code for now (D162 exception) |

> [!NOTE]
> For 12162 the Chinese code text ends with the full-width `。`, while the same `zh` entry in `generated/data/descriptions.json` ends
> with an ASCII `.`. This is the only verbatim difference at present and is pending review (see section 7 of the Chinese page).

### 3.10 Why the effect bodies are `todo!()`

Fragment (lines 91-132, all four effect bodies):

```rust
// ======================================================================
// 效果体（全部 TODO：每一处都写明缺哪个接口，P0/P1 清单落点）
// ======================================================================

/// 12161 敲打修理法：造成 2 点物理伤害。
fn normal_attack_effect() {
    // 效果：造成 2 点物理伤害。
    // 缺：伤害结算入口 —— `DamageType::Physical` 只有类型（families/character/types.rs），
    //     `families/character/damage.rs` 的「造成伤害」入口尚未建立。
    todo!("缺：伤害结算入口（damage.rs 未建）")
}

/// 12162 妙思捕手：造成 2 点水元素伤害，生成 1 层敏捷切换；
/// 若手牌中有卡牌具有赋能，则改为造成 3 点水元素伤害。
fn elemental_skill_effect() {
    // 效果：造成 2 点水元素伤害，生成 1 层「敏捷切换」；
    //       如果手牌中有卡牌具有「赋能」，则改为造成 3 点水元素伤害。
    // 缺：伤害结算入口（damage.rs 未建）。
    // 缺：状态定义与增删接口（「敏捷切换」状态定义未建）。
    // 缺：手牌查询 + 关键词「赋能」（K3006）判定（手牌区 / 关键词查询未建）。
    todo!("缺：伤害结算入口 + 状态生成 + 手牌赋能判定")
}

/// 12163 精密水冷仪：造成 2 点水元素伤害，召唤冷静一下鸭。
fn elemental_burst_effect() {
    // 效果：造成 2 点水元素伤害，召唤「冷静一下鸭」。
    // 缺：伤害结算入口（damage.rs 未建）。
    // 缺：召唤物定义与召唤物区（冷静一下鸭 112161：SummonDef / zones/summon.rs 未建）。
    todo!("缺：伤害结算入口 + 召唤物区")
}

/// 12164 模块式高效运作（被动）。
fn passive_effect() {
    // 效果：【被动】我方卡牌被赋予「赋能」时：如果我方场上存在「冷静一下鸭」，
    //       则使其可用次数 +1，否则自身获得 1 点充能。（每回合 1 次）
    // 缺：被动 / 触发注册机制（"被赋予赋能时"的钩子未建）。
    // 缺：召唤物区查询（我方场上是否存在冷静一下鸭）。
    // 缺：回合时间线 + 每回合 1 次计数。
    // 注：自身获得 1 点充能这一步**底层已有**
    //     `CharacterState::energy_add`（families/character/character.rs），只差接线。
    todo!("缺：被动触发注册 + 召唤物区查询 + 每回合 1 次计数")
}
```

| Point | Explanation |
|---|---|
| Why the signature is `fn()` | `SkillEffect = fn()` is the **placeholder signature** fixed by D162 (`families/character/skill.rs`). The unified skill wrapper does **not execute** `SkillDef::effect` yet (`skill_flow/mod.rs`, Do-not item 3), and the context type is undecided; inventing a `SkillContext` early would violate stop-when-information-is-missing (`RULES.md` section 3 item 1) and D133 |
| Why `todo!` in the body | A placeholder must **fail loudly when called**, never silently do nothing - otherwise a rules bug would look like a normal no-op. The message names the missing interface; `clippy::todo` is not in the default lint group, so `-D warnings` does not fire |
| Why every body lists missing pieces | The next implementer does not have to dig through chat history: the missing interfaces are written next to the effect, matching the framework mapping in section 4 |
| Why plain functions instead of closures / traits | They must fit into `static SkillDef` (`effect: normal_attack_effect`); a function item converts to an `fn()` pointer at zero cost and needs no heap allocation |

**What each effect body is missing (against the framework as of 2026-10-19)**:

| Skill | Code comment says missing | Current framework state | Conclusion |
|---|---|---|---|
| 12161 | damage entry (`damage.rs` not built) | **Exists now**: `damage()` in `families/character/damage.rs` (HP loss + attachment + reaction check / consumption, D164 / D167); it needs a `DamageEnv` (allowed attachment set / reaction rule table / registry) | comment is **stale**; the effect still lacks the skill-use context (who hits whom, where state comes from) |
| 12162 | damage entry + status creation + hand-Empowerment check | damage entry exists; **Empowerment identity and query exist** (`HAND_EMPOWERMENT` / `HandCardStates::contains_state`); **there is no Agile Switch definition** | partly stale; still needs the Agile Switch definition + skill context |
| 12163 | damage entry + summon definition / Summon Zone | **Summon definition carrier exists** (`SummonDef`, `families/summon/def.rs`), **Summon Zone exists** (`families/summon/zones/mod.rs`); **the concrete Cool Your Jets Ducky definition does not** | partly stale; still needs the concrete summon definition + skill context |
| 12164 | passive trigger registration + Summon Zone query + once-per-Round counter | character trigger registration exists (`families/character/trigger.rs`); hand-status attachment has `HandCardStateTiming::StateAdded` (`families/action_card/areas/hand_state.rs`); Summon Zone queries exist; **cross-area wiring and the once-per-Round counter have no dedicated connection** | partly stale; passive-trigger wiring is still missing |

> [!WARNING]
> The effect bodies are **never called by tests** (see section 6), so the `todo!` does not fail the suite; but any real flow that calls one panics.
> Until the skill-effect context lands, this card is a **data sample only**.

### 3.11 The four skill definitions

Fragment (lines 134-200):

```rust
// ======================================================================
// 4 个技能定义
// ======================================================================

/// 技能 12161 敲打修理法（普通攻击）。
///
/// - 文案：造成 2 点物理伤害。
/// - 消耗：1 水元素骰 + 2 无色骰。
pub static SKILL_12161: SkillDef = SkillDef {
    id: SKILL_ID_NORMAL_ATTACK,
    name: zh_only("敲打修理法"),
    description: zh_only("造成2点物理伤害。"),
    kind: SkillKind::normal_attack(),
    cost: SkillCost::from_dice(&[
        CostComponent::SpecificElement(Element::Hydro, Nat::new(1)),
        CostComponent::AnyColor(Nat::new(2)),
    ]),
    effect: normal_attack_effect,
};

/// 技能 12162 妙思捕手（元素战技）。
///
/// - 文案：造成 2 点水元素伤害，生成 1 层敏捷切换。
///   如果手牌中有卡牌具有赋能，则改为造成 3 点水元素伤害。
/// - 消耗：3 水元素骰。
pub static SKILL_12162: SkillDef = SkillDef {
    id: SKILL_ID_ELEMENTAL_SKILL,
    name: zh_only("妙思捕手"),
    description: zh_only(
        "造成2点水元素伤害，生成1层敏捷切换。如果手牌中有卡牌具有赋能，则改为造成3点水元素伤害。",
    ),
    kind: SkillKind::ElementalSkill,
    cost: SkillCost::from_dice(&[CostComponent::SpecificElement(Element::Hydro, Nat::new(3))]),
    effect: elemental_skill_effect,
};

/// 技能 12163 精密水冷仪（元素爆发）。
///
/// - 文案：造成 2 点水元素伤害，召唤冷静一下鸭。
/// - 消耗：3 水元素骰 + 2 充能。
pub static SKILL_12163: SkillDef = SkillDef {
    id: SKILL_ID_ELEMENTAL_BURST,
    name: zh_only("精密水冷仪"),
    description: zh_only("造成2点水元素伤害，召唤冷静一下鸭。"),
    kind: SkillKind::ElementalBurst,
    cost: SkillCost::from_dice_and_energy(
        &[CostComponent::SpecificElement(Element::Hydro, Nat::new(3))],
        Nat::new(2),
    ),
    effect: elemental_burst_effect,
};

/// 技能 12164 模块式高效运作（被动技能）。
///
/// - 文案：【被动】我方卡牌被赋予赋能时：如果我方场上存在冷静一下鸭，
///   则使其可用次数+1，否则自身获得1点充能。（每回合1次）
/// - 消耗：无。
pub static SKILL_12164: SkillDef = SkillDef {
    id: SKILL_ID_PASSIVE,
    name: zh_only("模块式高效运作"),
    description: zh_only(
        "【被动】我方卡牌被赋予赋能时：如果我方场上存在冷静一下鸭，则使其可用次数+1，否则自身获得1点充能。（每回合1次）",
    ),
    kind: SkillKind::Passive,
    cost: SkillCost::FREE,
    effect: passive_effect,
};
```

| Point | Explanation |
|---|---|
| Why `static`, not `const` | A definition needs a **stable address**: `AINO.skills` stores `&'static SkillDef`, and registries / state may store references later; a `const` may be copied per use and has no stable address (the code comment says the same) |
| `id` | Uses the skill-id constants from 3.8; no bare numbers |
| `name` / `description` | `zh_only(..)`: D120 Chinese-only; the text is copied from the card face. `description` is the **full card text** (conditions and limits included), not a summary |
| `kind` | 12161 uses `SkillKind::normal_attack()` (= `NormalAttack(None)`, D125: the empty default is the plain Normal Attack) instead of writing `SkillKind::NormalAttack(None)`, so the call-site intent is clearer; 12162 / 63 / 64 use `ElementalSkill` / `ElementalBurst` / `Passive` (D121). This card has no Charged / Plunging form, so no `Some(SpecialNormalAttack::..)` appears (D123 / D126) |
| 12161 cost: `SpecificElement(Hydro, 1) + AnyColor(2)` | Card face: 1 Hydro + 2 Colorless. The **1 Hydro** is a specific-element die -> `SpecificElement`; the **2 Colorless** are any element -> `AnyColor`. It must not become `SpecificElement(Hydro, 3)` (locking colorless dice to Hydro is stricter than the rules), and it must not use `SameColor(1)` (that means n dice of the same color chosen at payment time; D168 defines three different semantics) |
| 12162 cost: `SpecificElement(Hydro, 3)` | Card face: 3 Hydro, all specific Hydro |
| 12163 cost: `from_dice_and_energy(.., 2)` | Card face: 3 Hydro + 2 Energy. 2 is the Energy maximum: the rulebook says once Energy reaches its maximum you may spend all Energy to use an Elemental Burst, and `maxenergy = 2` matches exactly |
| 12164 cost: `FREE` | Passive skills cannot be used actively (`skill_flow` defaults `allow_passive: false`); there is no playcost |
| Why reuse `CostComponent` for the cost format | D142 / D161: spending / consuming keeps the existing format and **does not invent** a `DiceCostTarget`; D168: only three categories (specific element / same color / any color). `validate_cost` also panics when one cost list contains two different elements in category 1 (D168 / D171 / D172); this card's costs comply |

> [!NOTE]
> `SkillCost` describes only **what must be paid**; it does not pay anything. Payment lives in `skill_flow::pay_skill_cost`
> (dice through `resources::dice` `can_afford` / `pay`, Energy through `CharacterState::energy_sub`).

### 3.12 The `AINO: CharacterDef<Tags>` definition

Fragment (lines 202-217):

```rust
// ======================================================================
// 角色牌定义
// ======================================================================

/// 爱诺的角色牌定义（第一张卡样板）。
///
/// 用 `static` 而不是 `const`：定义需要**稳定地址**（将来注册表 / 状态里存引用）。
pub static AINO: CharacterDef<Tags> = CharacterDef {
    id: ID,
    name: zh_only("爱诺"),
    tags: TAGS,
    max_hp: MAX_HP,
    max_energy: MAX_ENERGY,
    // 顺序固定：普攻 → 战技 → 爆发 → 被动（与游戏内文本描述的 skills 顺序一致）。
    skills: &[&SKILL_12161, &SKILL_12162, &SKILL_12163, &SKILL_12164],
};
```

| Point | Explanation |
|---|---|
| Why `static` | Same as 3.11: definitions need a stable address; tests use `let aino = &AINO;`, and the source table / future registries reference it |
| Field source | `id` / `name` / `tags` / `max_hp` / `max_energy` / `skills` all come from `CharacterDef` (`families/character/definition.rs`); the maxima are definition data, and the current runtime value is produced by `CharacterState::from_def` |
| `skills` order | Normal attack -> elemental skill -> elemental burst -> passive, matching the card data order; the `CharacterDef` docs say the order is the use / display order, so the order is data, not something to sort casually |
| Why store `&[&SKILL_..]` instead of four inline `SkillDef`s | Each skill is already one `static` definition; this stores references (pointers) only, does not copy `SkillDef`, and keeps one definition per skill; other places can also refer to a skill by `SkillId` |
| Why `tags: TAGS` | The tag set is a zero-sized value placed directly; no allocation and no lifetime problem |

### 3.13 Why the tests look like this

The test section (lines 219-371) is already included in the full listing above. The design:

| Test | What regression it guards | Why it lives in the card file |
|---|---|---|
| `game_version_matches_declared_sync_version` | version macro arguments changed, or `Display` format changed | The version declaration is in this file, so the test sits next to it |
| `aino_basic_data_matches_in_game_text` | wrong id / name / hp / maxenergy / skill count | Card-data guard; comparing the name also catches a wrong `Localized` slot |
| `aino_tags_are_three_zero_sized_tags` | the tag set degrading from a ZST tuple to a data-carrying container (D54) | Tag types live in definitions, but **which three tags this card uses** is this file's responsibility |
| `aino_skills_match_in_game_text` | skill order / id / name / `SkillKind` / each cost / text changed | One test covers every key field of the four skills |
| `source_embeds_this_file_verbatim` | `card_source!` or `embed-source` disabled, embedded text cleaned, or the macro expanded | The macro expands in this file; only this file can prove the text is verbatim |
| `source_parses_use_dependencies` | the use-dependency parser regressing (Brace / Single / Unparsed all covered) | It parses this file's `use`s; `use super::*;` must stay `Unparsed` without panicking |
| `source_is_registered_in_source_registry` | forgetting to add the line to `SOURCE_FILES` | This card is an entry in that list; it verifies the entry and `SOURCE` are the same address |

Testing trade-off: **effect bodies are not called**. They are `todo!()` placeholders (see section 6); the tests assert data, macros, and the source table only.
That makes the statement that the data is correct verifiable now, without waiting for effect bodies.

## 4. Mapping to the framework

### 4.1 How one card travels from card text to code

```text
Card text (in-game text description)
   | copied verbatim (D120: Chinese only)
   v
Card file mod.rs
   |-- ID / MAX_HP / MAX_ENERGY / TAGS / SKILL_ID_*      <- constants (base/id.rs, Nat)
   |-- card_game_version!(6, 2)                         <- definitions::card_game_version! (D244-D246)
   |-- card_source!(path: ["character", "aino"])        <- definitions::card_source! (D213-D216)
   |-- 4 x static SKILL_*: SkillDef                      <- families/character/skill.rs
   `-- static AINO: CharacterDef<Tags>                   <- families/character/definition.rs
        |
        v
Wiring: parent module pub mod aino; + source/SOURCE_FILES registration
        |
        v
Tests: data / tags / skills / version / source embedding / dependency parsing / source table
```

### 4.2 Primitive mapping

| Item in card code | Framework primitive | File path | Basis |
|---|---|---|---|
| `ID`, `SKILL_ID_*` | `CardId` / `SkillId` (Nat newtypes) | `new/crates/definitions/src/base/id.rs` | family id region; skill id = character id x 10 + index |
| `Element::Hydro` | `Element` | `new/crates/definitions/src/base/element.rs` | seven-element value enum (not a tag) |
| `SkillKind::*` | `SkillKind` / `SpecialNormalAttack` | `new/crates/definitions/src/families/character/types.rs` | D121 / D123-D126 |
| `CharacterDef<Tags>` | `CharacterDef` | `new/crates/definitions/src/families/character/definition.rs` | D162 migration; definition data separated from runtime state |
| `SkillDef` / `SkillCost` / `SkillEffect` | same-named types | `new/crates/definitions/src/families/character/skill.rs` | D121 / D133 / D162 |
| `CostComponent::*` | `CostComponent` + `validate_cost` | `new/crates/definitions/src/resources/dice/mod.rs` | D142 / D161 / D168 |
| `Localized` / `Lang` / `Resolved` | localization text types | `new/crates/definitions/src/generated/localized.rs` | D56 / D68; Chinese-only in this card (D120) |
| `Hydro` / `Claymore` / `NodKrai` | tag zero-sized types | `tags/character/element/hydro.rs`, `tags/action_card/equipment/claymore.rs`, `tags/character/nation/nodkrai.rs` | D54 / D55 |
| `Nat` | saturating numeric primitive | `new/crates/engine/src/nat.rs` | section 8.3; bare-int arithmetic banned in definitions / cards |
| `card_game_version!(6, 2)` | version macro + `GameVersion` | `new/crates/definitions/src/version/{macros.rs,mod.rs}` | D244-D246 |
| `card_source!(path: ..)`, `SOURCE` | source-embedding mechanism | `new/crates/definitions/src/source/mod.rs` | D213-D216 / D242 |
| `SOURCE_FILES` registration | card source table | `new/crates/cards/src/source/mod.rs` | D242 (mechanism in definitions, list with the cards) |
| Consumers of `MAX_HP` / `MAX_ENERGY` | `CharacterState::from_def` | `new/crates/definitions/src/families/character/character.rs` | initial state: HP = maximum, Energy = 0 |
| 12164 gains 1 Energy | `CharacterState::energy_add` / `energy::energy_gain` | `families/character/character.rs` / `energy.rs` | numeric layer exists; effect body not wired |
| Damage of 12161 / 12162 / 12163 | `damage()` (+ `DamageEnv`) | `new/crates/definitions/src/families/character/damage.rs` | D164 / D167; effect bodies not wired |
| 12163 summon | `SummonDef` / Summon Zone | `families/summon/def.rs` / `families/summon/zones/mod.rs` | rulebook Game Areas IV + Special Terms Usage(s); the Cool Your Jets Ducky definition is not built |
| 12162 Empowerment check | `HAND_EMPOWERMENT` / `HandCardStates::contains_state` | `families/action_card/areas/hand_state.rs` | K3006; D104 / D105 / D112 / D113 |
| 12164 when Empowerment is attached | `HandCardStateTiming::StateAdded` | `families/action_card/areas/hand_state.rs` | timing keys defined by the area itself (D185); effect body not wired |
| Skill-use flow | `skill_flow` (does not execute `SkillDef::effect`) | `families/character/skill_flow/mod.rs` | D162 TODO: effect context undecided |
| Card multi-versioning | **Not implemented** | - | D248 / D249 / D251; pending item #24 in `留空.md` |
| Card registration mechanism | **Not implemented** | comment in `new/crates/cards/src/cards/mod.rs` | structure plan section 4.4 rule 1; no central registry |
| Runtime text lookup by id | **Not implemented** | `new/crates/definitions/src/generated/mod.rs` | `TEXT_CORPUS` is `#[cfg(test)]`; text is temporarily written into the card code (D162 exception) |

## 5. Pitfalls and common misuse

> [!WARNING]
> The 12 items below are realistic for this card; especially items 1, 4, 5, and 6, where a mistake silently changes data or rules.

1. **Writing the 1 Hydro die as `SameColor(1)`.** `SameColor(n)` means n dice of the same color chosen at payment time (D168); the card face specifies Hydro, so it must be `SpecificElement(Element::Hydro, 1)`; `SameColor` would let any color satisfy the cost and widen the rule.
2. **Writing the 2 Colorless dice as `SpecificElement(Hydro, 2)`.** Colorless means any element; that would be stricter than the rules. The correct spelling is `AnyColor(Nat::new(2))`.
3. **Assuming `SameColor` and `SpecificElement` are just different names.** D168's three categories are three different rule semantics (specific element / same color / any color) and cannot be swapped.
4. **Changing card content while syncing a version.** D246: change only the number in `card_game_version!`; leave unchanged cards' content alone.
5. **Forgetting the `SOURCE_FILES` line for a new card.** It still compiles, but `source_of("src/cards/...")` returns `None` (`cards/src/source/mod.rs` docs); `source_is_registered_in_source_registry` guards this.
6. **Forgetting `card_game_version!` or not bumping the number.** Every card must declare the version it has been synced to (D245 / D246); otherwise there is no `GAME_VERSION` to read.
7. **Omitting `ID`, or typing it as `u32` / non-`pub const`.** The `const _: CardId = ID;` in the `card_source!` expansion fails to compile; this is the **intentional design** of D215, not a wrong macro argument.
8. **Writing tags as strings / numbers / an umbrella enum.** D54: a tag is a zero-sized type with one file per tag; a card imports concrete types only (D55).
9. **Moving definition carriers into cards.** `CardId` / `CardFamily` / tags / `CostComponent` / `CharacterDef` / `SkillDef` stay in definitions (D240 / D241); cards depend one-way on definitions, and a guard test (`dependency_direction_is_cards_to_definitions`) checks the reverse direction.
10. **Taking concrete card data from the reference implementation.** D122: the reference implementation is only for implementation technique; this card's data comes from the in-game text description (`RULES.md` section 3, items 2 and 3).
11. **Treating `todo!()` effect bodies as runnable.** Calling them panics; tests deliberately do not call them (section 6). Until they are wired, the card is a data sample only.
12. **Copying the file-header comments as the current state.** Some not-built remarks in 12161 / 12163 / 12164 are stale (`damage.rs`, summon carriers, and hand-card status all exist now); rely on section 7 of this page and update the comments separately.

## 6. Tests

Run (inside `new/`):

```bash
cargo test --offline -p gi-genius-invokation-cards
cargo clippy --offline --workspace --all-targets -- -D warnings
```

Verification result (2026-10-19): **11 passed, 0 failed** (7 in the card file + 4 in the card source table).

| Test | File | Coverage |
|---|---|---|
| `cards::character::aino::tests::game_version_matches_declared_sync_version` | card file | version macro expansion, major / minor, `Display` 6.2 |
| `cards::character::aino::tests::aino_basic_data_matches_in_game_text` | card file | id / name / hp=10 / maxenergy=2 / 4 skills |
| `cards::character::aino::tests::aino_tags_are_three_zero_sized_tags` | card file | tag tuple `size_of == 0` + three tags checked individually |
| `cards::character::aino::tests::aino_skills_match_in_game_text` | card file | 4 skills' id / name / `SkillKind` / each cost / text |
| `cards::character::aino::tests::source_embeds_this_file_verbatim` | card file | `SOURCE` owner, path, first line, macro call text, byte-identical to disk |
| `cards::character::aino::tests::source_parses_use_dependencies` | card file | use-dependency parsing (Brace / Single / Unparsed) |
| `cards::character::aino::tests::source_is_registered_in_source_registry` | card file | registry entry and `SOURCE` share one address |
| `source::tests::registry_lists_card_files_in_path_order` | `cards/src/source/mod.rs` | `SOURCE_FILES` registration and ascending path order |
| `source::tests::registry_keeps_verbatim_file_content` | `cards/src/source/mod.rs` | registered text matches disk, macro call text kept |
| `source::tests::prefix_helper_filters_by_path_prefix` | `cards/src/source/mod.rs` | `source_files_under` prefix filtering |
| `source::tests::dependency_direction_is_cards_to_definitions` | `cards/src/source/mod.rs` | dependency-direction guard (definitions must not depend on cards) |

> [!NOTE]
> Tests **never call any effect body**: all four are `todo!()` and panic if called. They cover data + macros + the source table,
> which is what can and should be verified at this stage; once effect bodies are wired, behavior tests must be added against real positions.

## 7. Pending tests

| Item | Current state | Waiting for / temporary handling |
|---|---|---|
| 12161 effect: 2 Physical DMG | `todo!`; `damage()` entry exists (`families/character/damage.rs`) | waiting for the skill-effect context (`SkillEffect` is still `fn()`, D162 TODO); calling it before wiring panics |
| 12162 effect: 2/3 Hydro DMG + 1 Agile Switch + Empowerment condition | `todo!`; damage entry and `HAND_EMPOWERMENT` / `contains_state` exist; **no Agile Switch definition** | waiting for the Agile Switch status definition (status family pending confirmation) + skill context; the hand-query wiring point is still undecided |
| 12163 effect: 2 Hydro DMG + summon Cool Your Jets Ducky | `todo!`; `SummonDef` / Summon Zone exist; **the concrete Cool Your Jets Ducky definition does not** | waiting for the summon-definition block + skill context; same-name merge details follow the division plan section 4.4.15 (max uses, max effect points, latest effect kind) and remain **pending in-game verification** |
| 12164 effect: passive trigger / +1 Usage / otherwise +1 Energy / once per Round | `todo!`; `StateAdded` timing, Summon Zone queries, `energy_add` exist; cross-area wiring is missing | waiting for passive-trigger registration wiring; the once-per-Round counter carrier is undecided (`SkillUses` counts skill uses, not passive triggers) - **pending confirmation** |
| 12162 text trailing punctuation | the code uses `。`; the `generated/data/descriptions.json` entry ends with `.` | a difference under the verbatim rule; whether it is a data-version difference or a transcription difference is **pending confirmation** |
| Data-snapshot version convention | `descriptions.json` / `keywords.json` header `version = 5.2.14`; the card declares synced to 6.2 | what each version means (data-package version vs game version) is **pending confirmation**; updating the data snapshot would be a separate task |
| Status family and stack semantics of Agile Switch | no definition anywhere | the rulebook / in-game test must confirm whether it is a character status, combat status, or something else, and what 1 stack means |
| Talent card 212161 The Burden of Creative Genius | not implemented (no definition in the repository) | the equipment area exists (`families/character/zones/equipment.rs`); action-card definitions / Combat Action flow belong to a later block, out of scope here |
| Card multi-versioning (intervals + load-time selection) | not implemented | D248 / D249 / D251; pending item #24 in `留空.md` |
| Card registration mechanism | not built | `cards/mod.rs` states there is no central registry; waiting for the registration mechanism (P3) |
| Runtime text lookup by id | not built | `generated` has the test corpus only; waiting for P3; text is currently written into the card code (D162 exception) |
| File-header comments disagree with the framework | some not-built remarks in 12161 / 12163 / 12164 are stale | update the comments the next time this card changes; do not edit comments alone without the code (the source-embedding verbatim test would move with it, which is normal coupling) |
| English page | this page | keep it in sync with the Chinese page on every code change |

---

Last verified: 2026-10-19 (code: `new/crates/cards/src/cards/character/aino/mod.rs:AINO`)
