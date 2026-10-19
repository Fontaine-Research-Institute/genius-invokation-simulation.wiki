# 定义层-Tags

## ① 一句话职责

标签是**独立顶层目录** `tags/` 下的「一标签一文件一零大小类型」（D53 / D54）；标签的文本数据只有一份，在编译期生成到 `generated::TAGS`，运行期身份 = 字段地址（D67），不建枚举 / 数字 / 字符串 / 查表。

## ② 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| 标签类型 | `crates/definitions/src/tags/<family>/<type>/<tag>.rs` | 每个标签一个 `pub struct Xxx;`（ZST），派生 `Clone, Copy, PartialEq, Eq, Hash, Debug`；例如 `tags/action_card/support/location.rs` 的 `Location`。文件还提供 `pub fn data() -> &'static crate::generated::TagText`，返回 `&TAGS.<field>`，不写字面量。 |
| 目录分组 | `tags/action_card/{support,equipment,event}`、`tags/action_card/common`、`tags/character/{element,nation,arkhe}`、`tags/summon`、`tags/enemy`、`tags/status` | 按牌族 / 类型分组；跨牌族共用标签只导入**唯一定义处**那一份（D55）。武器子类定义在 `action_card/equipment/`，元素 / 国家定义在 `character/`。 |
| `TagText` | 由 `crates/definitions/build.rs` 生成（`OUT_DIR/generated_data.rs`） | `{ name: Localized, description: Localized }`；`description` 当前**本轮无数据、全部为空**（构建脚本注释）。 |
| `TAGS` / `Tags` | 同上 | 一个标签一个字段的静态结构；字段名 = 标签文件里声明的 snake_case（由 `terms.json` 的 `rust` 标识转小写）。字段访问 = 基址 + 固定偏移，无查表。 |
| `Localized` | `crates/definitions/src/generated/localized.rs` | 4 语文本（`zh_cn/en_us/ja_jp/ko_kr: Option<&'static str>`）；`EMPTY` / `from_parts` / `from_all` / `slot` / `has` / `get`。 |
| `Resolved` | 同上 | `get(lang)` 的三态：`Exact(text)` / `Fallback { text, from }` / `Missing`；**缺语言显式报告回退**，不静默拿别语言顶上（D56 / D68）。 |
| `Lang` | 同上 | `ZhCn / EnUs / JaJp / KoKr`；`ALL` 顺序固定，也是回退顺序。 |

> 数据来源：`generated/data/terms.json`（标签 / 类型的 4 语文本）→ `build.rs` 生成；运行期不读文件。标签全集来自游戏内文本描述（`tagstext`），当前 **52 个标签**（测试钉死；规则表实现其中 51 个，排除自走牌，见 [[定义层-Rules]]）。

## ③ 公开入口

```rust
// 典型标签文件
pub struct Location;                                  // ZST
pub fn data() -> &'static crate::generated::TagText;  // 返回 &crate::generated::TAGS.location

// generated::Tags 字段访问（示例）
crate::generated::TAGS.location.name.get(Lang::ZhCn)  // -> Resolved

// Localized
impl Localized {
    pub const EMPTY: Localized;
    pub const fn from_parts(zh: Option<&'static str>, en: Option<&'static str>,
                            ja: Option<&'static str>, ko: Option<&'static str>) -> Localized;
    pub const fn from_all(zh: &'static str, en: &'static str,
                          ja: &'static str, ko: &'static str) -> Localized;
    pub const fn slot(self, lang: Lang) -> Option<&'static str>;
    pub const fn has(self, lang: Lang) -> bool;
    pub const fn get(self, lang: Lang) -> Resolved;
}

// Resolved
impl Resolved {
    pub const fn text(self) -> Option<&'static str>;
    pub const fn is_exact(self) -> bool;
    pub const fn is_fallback(self) -> bool;
    pub const fn is_missing(self) -> bool;
    pub const fn fallback_from(self) -> Option<Lang>;
}
```

## ④ 不变量与禁止事项

- **一个标签一个文件、一个零大小类型**；没有「总标签枚举」、没有数字 / 字符串编号（D54）。
- 只能导入最终层级的具体标签（例如 `use crate::tags::action_card::support::location::Location;`），不要导「某类型的标签集合」。
- 标签文本**只有一份**（`TAGS`）：标签文件里不写文案字面量；运行期身份 = 字段地址（D67）。
- 跨牌族共用标签只导入定义处那一份（D55）；不许复制第二份类型 / 数据。
- 缺语言必须走 `Resolved` 显式回退；不要用 `slot()` 自己拼「拿别的语言顶上」的静默逻辑。
- 标签集合形态（元组 / Vec / 位图）**本轮未定**；不要擅自引入全局标签位图。

## ⑤ 与规则书 / D 编号的对应

- D53 / D54：标签是零大小类型、一标签一文件，不是枚举 / 数字 / 字符串；
- D55：每个标签唯一定义、全建（52 个）；跨牌族共用只导入定义处；
- D67：运行期身份 = `&TAGS.<field>` 的地址，字段访问不查表；
- D56 / D68：语言用枚举、缺语言显式回退（`Resolved`）；名字 / 描述字段命名固定；
- D62：富文本原文保留标记，渲染在 `generated::text`（见 [[定义层-Source-Version-Generated]]）。

## ⑥ 常见误用

1. 新加标签只在 `tags/` 建类型、忘了在 `terms.json` 加对应条目 —— `TAGS` 没有字段，`data()` 编译失败。
2. 在标签文件里写名字字符串 —— 违反「数据唯一一份」；`generated::tests::tag_files_have_no_string_literals_and_all_expose_data` 会抓。
3. 用 `tag as usize` / `TypeId` 当身份 —— 身份是数据地址；数字 / TypeId 不参与规则。
4. 请求语言缺失时直接取 `slot()` 并当作有效文本 —— 必须看 `Resolved` 的 `Exact / Fallback / Missing`。
5. 把 `status/` 标签当成已有标签全集 —— 数据里状态没有标签，本轮 `tags/status/` 先空。

## ⑦ 测试在哪

- `tags/mod.rs::every_tag_is_a_distinct_zero_sized_type`（52 个、类型名互异）；
- `generated/mod.rs::tag_data_is_one_field_per_tag_and_pointers_are_distinct`、`tag_files_have_no_string_literals_and_all_expose_data`、`tags_struct_fields_match_tag_files_one_to_one`、`no_index_access_to_tag_data_in_sources`；
- `generated/localized.rs::lang_all_order_is_fixed`、`resolved_exact_when_language_present`、`resolved_fallback_reports_source_language`、`resolved_missing_is_not_silent`、`only_missing_slots_are_none`。

## ⑧ 待接入 / 待实测

- `留空.md#11`：卡面 / 标签文案只填中文（其他语言为 `None`，取用时走 `Fallback`）；是否补齐 4 语未定。
- `留空.md#10`：手牌状态的描述在关键字数据里缺失（与标签数据缺失同口径：不编）。
- 标签集合形态未定（元组 / Vec / 位图），属设计待定，无对应固定编号。
