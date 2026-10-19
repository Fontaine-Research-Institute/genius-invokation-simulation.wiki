# Crate-Cards（具体卡牌）

> 目录：`new/crates/cards/` · package：`gi-genius-invokation-cards` · lib：`gi_genius_invokation_cards`

## ① 一句话职责

**具体卡牌层**：只放「这张卡具体是什么」——每张卡自己的数据（id / 标签 / 生命 / 充能 / 技能 / 文案）与效果逻辑；卡牌的**资源与形状**定义留在 `definitions`（D240 / D241）。单向依赖 `definitions` / `engine`，不反向。

## ② 关键概念与类型（文件路径）

| 概念 | 位置 | 说明 |
|---|---|---|
| crate 根 | `src/lib.rs` | `pub mod cards; pub mod source;` + `#![deny(clippy::arithmetic_side_effects)]` |
| 具体卡牌树 | `src/cards/` | 目录结构**平移自**原 `definitions/src/cards/`（用户口径「结构还这么放」）；目前只有 `character/aino/` |
| 牌族入口 | `src/cards/character/mod.rs` | 每张卡一个自建目录（D163）；**没有集中注册表**（结构.md §4.4 规则 1；注册机制待建） |
| 第一张样板卡 | `src/cards/character/aino/mod.rs` | 爱诺（角色牌 1216）：`ID` / `MAX_HP = 10` / `MAX_ENERGY = 2` / 标签元组 `(Hydro, Claymore, NodKrai)` / 4 个 `SkillDef` 静态量 / `AINO: CharacterDef<Tags>` |
| 版本同步 | 同文件：`gi_genius_invokation_definitions::card_game_version!(6, 2);` | 生成 `GAME_VERSION: GameVersion`（D244–D246）；「已同步到的最新版本」= 改数字 |
| 源码自声明 | 同文件：`gi_genius_invokation_definitions::card_source!(path: ["character", "aino"]);` | 生成 `pub static SOURCE: SourceFile`（原文 + 编译期解析的 use 依赖；D214–D216） |
| 卡牌源码表 | `src/source/mod.rs` | `SOURCE_FILES`（**手写清单**，每张卡一行）、`source_files()` / `source_of(path)` / `source_files_under(prefix)`；再导出 `SourceOwner` / `DependencyKind` |
| 源码机制（通用定义） | `definitions/src/source/mod.rs` | `card_source!` / `module_source!`、`SourceFile` / `SourceOwner` / 依赖解析器**留在 definitions**（D242）；卡牌只用，不复制 |
| 效果体 | 同 Aino 文件 | 4 个 `fn ..._effect()` 目前是 `todo!("缺：…")` 占位（文件里逐条列出缺哪些接口） |
| 版本类型 | `definitions/src/version/mod.rs` / `version/macros.rs` | `GameVersion { major, minor }` + `card_game_version!` |

**标签**：卡牌的标签集合形态本轮**未定**；样板用**类型级零大小元组** `type Tags = (Hydro, Claymore, NodKrai)` + 常量 `const TAGS: Tags`（D54：标签就是类型本身，元组零大小）。

## ③ 公开入口（签名）

```rust
// ---- new/crates/cards/src/lib.rs ----
pub mod cards;
pub mod source;

// ---- cards/character/aino/mod.rs（样板卡）----
pub const ID: CardId = CardId::new(1216);
gi_genius_invokation_definitions::card_game_version!(6, 2);   // -> pub const GAME_VERSION: GameVersion
pub const MAX_HP: Nat = Nat::new(10);
pub const MAX_ENERGY: Nat = Nat::new(2);
pub type Tags = (Hydro, Claymore, NodKrai);
pub const TAGS: Tags = (Hydro, Claymore, NodKrai);
pub const SKILL_ID_NORMAL_ATTACK: SkillId;   // 12161
pub const SKILL_ID_ELEMENTAL_SKILL: SkillId; // 12162
pub const SKILL_ID_ELEMENTAL_BURST: SkillId; // 12163
pub const SKILL_ID_PASSIVE: SkillId;         // 12164
pub static SKILL_12161: SkillDef;            // 4 个技能定义（名字 / 描述 / 消耗 / kind / effect）
pub static SKILL_12162: SkillDef;
pub static SKILL_12163: SkillDef;
pub static SKILL_12164: SkillDef;
pub static AINO: CharacterDef<Tags>;          // 角色牌定义（用 static：需要稳定地址）
gi_genius_invokation_definitions::card_source!(path: ["character", "aino"]); // -> pub static SOURCE

// ---- cards/source/mod.rs ----
pub static SOURCE_FILES: &[&SourceFile];     // 当前 = [&aino::SOURCE]
pub fn source_files() -> &'static [&'static SourceFile];
pub fn source_of(path: &str) -> Option<&'static SourceFile>;
pub fn source_files_under(prefix: &str) -> impl Iterator<Item = &'static SourceFile> + '_;
pub use gi_genius_invokation_definitions::source::{DependencyKind, SourceOwner};
```

**来源自证**（宏展开：`SourceFile`，定义在 `definitions/src/source/mod.rs`）：`owner`（`SourceOwner::Card(ID)` 或 `Module(&Localized)`）、`path`（如 `"src/cards/character/aino/mod.rs"`）、`segments`（如 `["character", "aino"]`）、`content`（`include_str!` 原文，不预处理）、`dependencies`（编译期解析的 use 依赖，只存原文 span）。

## ④ 不变量与禁止事项

- **单向依赖**：`cards -> definitions / engine`；`definitions` **不得**依赖 `cards`（守卫测试 `source::tests::dependency_direction_is_cards_to_definitions` 直接读两个 `Cargo.toml` 断言）。
- **卡牌结构 = 原 definitions 结构**：`src/cards/<牌族>/[<类型>/]<卡>`，一卡一目录（D163）；源码 `path` 仍以 `src/cards/` 开头。
- **资源 / 形状不搬**：`CardId` / `CardFamily` / 类型 / 标签 / `CostComponent` / `CharacterDef` / `SkillDef` 等留在 `definitions`（D241）。
- **每张卡必须声明 `card_game_version!`**：数值 = 该卡「已同步（核对）到的最新游戏版本」；新版本没调整这张卡时**只改数字**（D245 / D246）。
- **源码自声明**：卡牌文件用 `card_source!`（不写 id，宏自动绑定本模块 `ID`，D215）；**还要**在 `src/source/mod.rs` 的 `SOURCE_FILES` 加一行 —— 漏加不会编译失败，但 `source_files` / `source_of` 找不到（手写清单的已知限制）。
- **`SOURCE_FILES` 按 path 升序**、path 以 `src/cards/` 开头（测试钉住）。
- **文案**：当前按 D120 只填**中文**（`Localized::from_parts(Some(zh), None, None, None)`）；四语原文在 `definitions/generated/data/descriptions.json`（测试语料，不进运行时 API）。
- **数字口径**：`Nat` / `SkillId::new(...)` 常量；crate 级 `deny(clippy::arithmetic_side_effects)`，不写裸 `+ - * /`。
- **对齐规则书**：卡牌数据逐字取自「游戏内文本描述」；**禁止**从参考实现取具体卡牌信息（D122）。

## ⑤ 与规则书 / D 编号的对应

| 主题 | 依据 |
|---|---|
| 角色牌结构照参考项目；卡面文案只填中文；不优先从规则书取文案 | D120 |
| 参考实现只允许看「实现方法」，禁止取具体信息 | D122 |
| 第一张卡（爱诺）样板的结构口径 | D162 |
| 具体卡牌路径：`cards/<牌族>/[<类型>/]<卡名>/`，一卡一目录 | D163 |
| 具体卡牌拆到独立 crate；目录结构不变 | D240 |
| 卡牌「资源与形状」留在 definitions，只搬具体卡牌实例 | D241 |
| 源码嵌入的宏与机制留在 definitions；只有 `SOURCE_FILES` 跟卡牌走 | D242 |
| simulation 默认不含具体卡牌（cards 可选） | D243 |
| 版本宏：不写「最新版本号」，只写「本卡已同步到的最新版本」；升级只改数字 | D244 / D245 / D246 |
| 卡牌多版本区间（未实现） | D248（留空 #24） |
| 规则书 / 卡面文案：爱诺数据逐字取游戏内文本描述 | 规则书 + 本地数据（文件头注释） |

## ⑥ 常见误用

- ❌ 把卡牌的资源 / 形状类型（id、牌族、类型、标签、费用组件、定义载体）放进 **cards**——它们属于 `definitions`（D241）。
- ❌ 让 `definitions` 依赖 `cards`（反向依赖；守卫测试会红）。
- ❌ 忘记在 `SOURCE_FILES` 里登记新卡：编译能过，但源码查询找不到它。
- ❌ 忘记 `card_game_version!`：每张卡都必须声明（D244–D246）。
- ❌ 新版本同步时顺手改卡牌内容：没调整的卡**只改版本数字**（D246）。
- ❌ 在卡牌层重新实现规则 / 复制 definitions 的结算逻辑：卡牌只写「这张卡做什么」，底层操作用 `definitions` 的接口。
- ❌ 从参考实现抄卡牌具体数据（D122）；文案与数值只取游戏内文本描述。
- ❌ 现在就开始写「多版本卡牌」：D248 的多版本区间**未实现**（留空 #24）。
- ⚠️ 爱诺的 4 个效果体是 `todo!`：调用即 panic，只作数据样板（文件注释已列缺失接口）。

## ⑦ 测试在哪

- `cargo test --offline -p gi-genius-invokation-cards`：当前 **11** 条。
- 代表用例（`文件::模块::测试名`）：
  - `cards/src/cards/character/aino/mod.rs::cards::character::aino::tests::aino_basic_data_matches_in_game_text`
  - `cards/src/cards/character/aino/mod.rs::cards::character::aino::tests::aino_tags_are_three_zero_sized_tags`
  - `cards/src/cards/character/aino/mod.rs::cards::character::aino::tests::aino_skills_match_in_game_text`
  - `cards/src/cards/character/aino/mod.rs::cards::character::aino::tests::game_version_matches_declared_sync_version`
  - `cards/src/cards/character/aino/mod.rs::cards::character::aino::tests::source_embeds_this_file_verbatim`
  - `cards/src/cards/character/aino/mod.rs::cards::character::aino::tests::source_is_registered_in_source_registry`
  - `cards/src/cards/character/aino/mod.rs::cards::character::aino::tests::source_parses_use_dependencies`
  - `cards/src/source/mod.rs::source::tests::registry_lists_card_files_in_path_order`
  - `cards/src/source/mod.rs::source::tests::registry_keeps_verbatim_file_content`
  - `cards/src/source/mod.rs::source::tests::prefix_helper_filters_by_path_prefix`
  - `cards/src/source/mod.rs::source::tests::dependency_direction_is_cards_to_definitions`

## ⑧ 待接入 / 待实测（引用 `留空.md` 编号）

| 编号 | 事项 |
|---|---|
| #24 | 卡牌多版本（区间不重叠）+ 加载时只选一个版本（D248）**未实现**；按卡独立选版本、默认最新（D249 / D251）待做 |
| #32 | 卡面「翻倍」类效果需要在 cards 层声明 `DamageArgs::with_modifiers`；卡牌尚未接入 |
| #92 | `has_combat_action_tag` 的**数据来源在 cards 层**（flow 只收 bool）：卡牌定义 / 标签要给 |
| #81 / #109 | 料理（含复苏料理）的调度归 **cards + flow**；definitions 只给纯操作与 `flow::revive` |
| —（无编号） | **注册机制缺**：`cards/mod.rs` 明说「没有集中注册表，等注册机制（缺，P3）建好再接」；爱诺暂未注册 |
| —（无编号） | 爱诺 4 个效果体是 `todo!("缺：…")`：伤害结算入口 / 状态生成 / 召唤物区 / 被动触发注册等接口在文件注释里逐条列出 |
