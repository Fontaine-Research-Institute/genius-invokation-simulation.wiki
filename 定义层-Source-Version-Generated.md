# 定义层-Source-Version-Generated

## ① 一句话职责

三件「非规则」的基础设施：① 每文件自声明源码（编译期嵌入全文 + 依赖 + 归属，可裁剪）；② 游戏版本声明宏（只写「本卡 / 本模块已同步到的版本」）；③ 生成数据与富文本渲染（`generated/`，运行期不读文件）。

## ② 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| `card_source!` / `module_source!` | `crates/definitions/src/source/mod.rs`（宏在 crate 根导出） | 文件头部声明「本文件 ↔ 归属」：`card_source!(path: ["character", "aino"])`（卡牌 crate 内用，绑定本模块 `pub const ID: CardId`，不写 id）/ `module_source!(path: [...], name: MODULE_NAME)`（非卡牌模块）。 |
| `SourceFile` | 同上 | `owner: SourceOwner`、`path`、`segments`、`content`（`include_str!` 原文）、`dependencies: ParsedDependencies`；`dependencies()` 返回零分配视图。 |
| `SourceOwner` | 同上 | `Card(CardId)` / `Module(&'static Localized)`。 |
| `SOURCE_FILES` / `source_files()` / `source_of(path)` / `source_files_under(prefix)` | 同上 | **手写清单**（Rust 无自动收集静态项的稳定机制）：新文件声明宏后还要在清单加一行；漏加不会编译失败，但汇总入口找不到它。 |
| `Span` / `DependencyKind` / `Dependency` / `DependencyList` | 同上 | 依赖只存原文字节区间（编译期解析），运行期取名字才切原文；解析不了的条目记 `Unparsed` 并保留原文，不 panic。 |
| `GameVersion` | `crates/definitions/src/version/mod.rs` | `major/minor`（`Nat`），`Ord`，`Display` 输出 `major.minor`。 |
| `card_game_version!` | `crates/definitions/src/version/macros.rs` | `crate::card_game_version!(6, 2)` -> `pub const GAME_VERSION: GameVersion`。语义 = 本卡 / 本模块**已同步（核对）到的最新游戏版本**。 |
| 生成数据 | `crates/definitions/build.rs` + `generated/data/*.json` | 编译期读 JSON，生成静态表到 `OUT_DIR`，`generated/mod.rs` 里 `include!`；运行期不读文件。 |
| `Localized` / `Resolved` / `TagText` / `TAGS` | `generated/localized.rs`、`build.rs` | 文本三态与标签唯一数据（见 [[定义层-Tags]]）。 |
| 富文本两段式 | `generated/text/mod.rs`、`generated/text/render.rs`、独立 crate `gi-genius-invokation-richtext` | 解析（严格、结构、无游戏语义）与渲染（名字表 + 伤害值 + 缺失策略）分离。 |

## ③ 公开入口

```rust
// source/mod.rs
pub static SOURCE_FILES: &[&SourceFile];                    // feature embed-source 开 / 关两种
pub fn source_files() -> &'static [&'static SourceFile];
pub fn source_of(path: &str) -> Option<&'static SourceFile>;
pub fn source_files_under(prefix: &str) -> impl Iterator<Item = &'static SourceFile> + '_;
pub const fn parse_dependencies(source: &str) -> ParsedDependencies;
impl SourceFile { pub fn dependencies(&self) -> DependencyList<'_>; }
impl DependencyList<'_> { pub fn iter(&self) -> impl Iterator<Item = Dependency<'_>> + '_; }
impl Dependency<'_> {
    pub const fn kind(self) -> DependencyKind;
    pub const fn is_parsed(self) -> bool;
    pub fn path(self) -> impl Iterator<Item = &'a str> + 'a;
    pub fn members(self) -> impl Iterator<Item = &'a str> + 'a;
    pub fn alias(self) -> Option<&'a str>;
    pub fn raw(self) -> Option<&'a str>;                    // Unparsed 的整条原文
}

// version/mod.rs + macros.rs
pub struct GameVersion;
impl GameVersion {
    pub const fn new(major: Nat, minor: Nat) -> GameVersion;
    pub const fn major(self) -> Nat;
    pub const fn minor(self) -> Nat;
}
pub const fn card_game_version!(major, minor);              // 生成 GAME_VERSION

// generated/mod.rs
pub fn keyword(code: KeywordCode) -> Option<&'static KeywordDef>;
pub fn keywords_all() -> &'static [KeywordDef];
pub fn action_card_type_text(card_type: ActionCardType) -> Option<&'static TextEntry>;
pub fn status_type_text(status_type: StatusType) -> Option<&'static TextEntry>;

// generated/text/render.rs
pub fn render(raw: &str, lang: Lang, sources: &dyn TextSources) -> Result<String, ParseError>;
pub fn render_segments(segments: &[Segment], lang: Lang, sources: &dyn TextSources) -> String;
pub trait TextSources { /* keyword_name / card_name / character_name / skill_name /
                          base_element / element_name / damage_value / missing_policy */ }
pub enum MissingPolicy { KeepPlaceholder, Empty }
pub struct DefinitionsSources;                              // 关键字名 + 元素名走生成表
```

## ④ 不变量与禁止事项

- **源码嵌入**：`SourceFile.content` 是宏调用文件**原文**（不展开宏、不解析）；路径 / 分段由宏给，卡牌宏自动绑定 `ID`，不写 id（D213 / D215）。
- `SOURCE_FILES` 是**手写清单**：漏加不报编译错，但汇总入口找不到；直接读文件自己的 `SOURCE` 常量不受影响（D242）。
- feature `embed-source` 默认开启；关闭时 `SOURCE_FILES` 为空、各文件 `SOURCE.content` 为空串、依赖表为空，访问器照常可调用。
- `embed-source` 关闭版宏只保留归属与路径，不 `include_str!` 全文。
- **版本**：只声明「本卡已同步到的版本」，没有全仓最新版本常量（D245）；升级 = 改数字，不要求卡牌内容改动（D246）。
- 生成数据运行期不读文件；标签 / 类型文本只有一份在 `generated`（D67）；新增标签必须同时改 `terms.json` 与标签文件。
- 富文本：数据层保留原文标记；解析严格失败返回 `ParseError`，渲染不静默丢字（默认 `KeepPlaceholder`）。

## ⑤ 与规则书 / D 编号的对应

- D213 / D214 / D215 / D216：每个文件自声明源码、编译期解析 use 依赖、卡牌宏不写 id、两种宏；
- D242：通用机制留 definitions，卡牌源码表在 cards crate；
- D244 / D245 / D246：版本宏与「只写同步版本」；D247：阶段收口；
- D248 / D249 / D250 / D251：卡牌**多版本区间**（仅设计、未实现）；按卡独立选择、默认最新、已实现旧版本不删除（流程策略，不是本模块代码）；
- D62 / D75 / D76：富文本两段式（解析在 richtext crate，渲染在 definitions）；
- D67：标签数据唯一一份、字段访问；
- D240 / D241 / D243：具体卡牌在 cards crate（可选 feature），simulation 默认不含卡牌。

## ⑥ 常见误用

1. 新文件用了 `module_source!` 但忘了在 `SOURCE_FILES` 加行 —— 汇总查询不到；测试只保证已登记清单的路径顺序。
2. 在卡牌宏里手写 id —— 宏自动绑定本模块 `ID`；缺 `ID` 或类型不对会编译报错（不静默）。
3. 把版本宏当作「最新版本」判断 —— 它只表示「已同步到」；没有 `is_synced_to` / 最新常量（D245 已删）。
4. 期望旧版本区间已被实现 —— D248 只是设计；当前没有多版本定义 / 加载器。
5. 绕过 `generated::TAGS` 在标签文件里写文案 —— 数据必须唯一一份；测试会抓字符串字面量。
6. 把解析器的兜底当渲染缺失策略 —— 解析未匹配 = `ParseError`；`MissingPolicy` 只处理「结构认识、名字表缺失」。

## ⑦ 测试在哪

- `source/mod.rs`：`registry_lists_onboarded_module_files_in_path_order`、`prefix_helper_filters_by_path_prefix`、`module_owner_keeps_multilingual_name`、`disabled_embed_means_empty_registry`、`parses_single_alias_brace_and_keeps_unparsed_raw`、`parses_multi_line_brace_import`、`unsupported_forms_are_unparsed_with_raw_text`；
- `version/mod.rs`：`version_compares_and_displays`、`macro_generates_a_readable_constant`、`different_cards_can_declare_different_versions`；
- `generated/mod.rs`：`keyword_table_is_non_empty_sorted_and_complete`、`type_texts_cover_all_four_languages`、`damage_element_names_are_complete`、`tag_data_is_one_field_per_tag_and_pointers_are_distinct`、`descriptions_corpus_is_non_empty`；
- `generated/text/render.rs`：`strips_color_and_sprite_markers`、`replaces_names_by_language`、`replaces_keyword_and_ignores_variant`、`replaces_damage_and_element`、`missing_names_keep_placeholder_or_empty`、`runtime_placeholders_are_kept`、`definitions_sources_uses_generated_keyword_table`；
- `generated/text/tests.rs`：`every_generated_text_parses_strictly`、`keyword_descriptions_parse_strictly`。

## ⑧ 待接入 / 待实测

- `留空.md#24`：卡牌多版本区间（D248）**未实现**；按卡独立选择 / 默认最新 / 旧版本不删除（D249–D251）目前只是设计约定，没有代码路径。
- `留空.md#11`：卡面文案只填中文，其它语言留空（渲染走 `Resolved::Fallback`）；补 4 语未定。
- 源码嵌入 / 生成数据本身无规则语义，没有专属 `留空` 条目；`SOURCE_FILES` 手写清单是已知限制（D242 文档已写明）。
