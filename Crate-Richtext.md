# Crate-Richtext（富文本解析）

> 目录：`new/crates/richtext/` · package：`gi-genius-invokation-richtext` · lib：`gi_genius_invokation_richtext`

## ① 一句话职责

**原始标记文本 → 中性片段序列**：只认语法结构（颜色标签 / `$[` 占位符 / `${[` token / `{SPRITE_PRESET#…}` 图标 / 普通文本），**不认识语言、名字表、卡牌、标签、关键字**；**严格解析**，任何未识别内容都返回错误，没有兜底分支。

## ② 关键概念与类型（文件路径）

| 概念 | 位置 | 说明 |
|---|---|---|
| 片段 | `src/parse.rs`：`Segment` | `Text(String)` / `ColorStart(String)` / `ColorEnd` / `Keyword { code: u32, variant: Option<String> }` / `Card(u32)` / `Character(u32)` / `Skill(u32)` / `Damage(DamageKey)` / `Variable(String)` / `TokenValue(String)` / `Icon(String)` |
| 伤害占位 | `src/parse.rs`：`DamageKey` | `Element` / `Damage` / `Numbered(u32)`；`marker()` 还原成原文标记 |
| 解析错误 | `src/parse.rs`：`ParseError` | `position`（字节下标）、`found`（卡住内容）、`expected`（期望说明）；`line_col()` / `snippet()` / `Display` / `std::error::Error` |
| any 白名单 | `src/parse.rs`：`AnyMatch` / `ALLOWED_ANY_MATCHES` | 唯一允许「中间任意」的匹配点 = 颜色值 `ColorDigits`（D65；证明见下） |
| 固定允许集 | `src/parse.rs` | `KEYWORD_VARIANTS = ["s1"]`、`SPRITE_PRESETS`（43 个图标预设名）、`TOKEN_VALUES`（1 个 token 名）—— 全部**逐个枚举、固定匹配**，未登记即失败（D65 / D66） |
| 解析入口 | `src/parse.rs`：`parse()` | 整段原文 → `Result<Vec<Segment>, ParseError>` |
| crate 导出 | `src/lib.rs` | 再导出 `Segment` / `parse` / `ParseError` / `AnyMatch` / `DamageKey` / 三个白名单常量；`#![forbid(unsafe_code)]` |
| 测试 | `src/tests.rs` | 17 条单元测试 + `lib.rs` 的 1 条 doctest |

**颜色为什么是唯一 any**：渲染阶段按规则**删除颜色标签**（分工计划 §4.4.16 规则 1），颜色值取什么都不改变渲染后的文本，所以中间值可以任意（D65 的「已证明不影响结果」）。
图标预设名 / 关键字变体 / token 名**都未证明**这一点，所以必须逐个枚举固定匹配（D66）。

## ③ 公开入口（签名）

```rust
pub fn parse(raw: &str) -> Result<Vec<Segment>, ParseError>;

pub enum Segment { Text(String), ColorStart(String), ColorEnd,
                   Keyword { code: u32, variant: Option<String> },
                   Card(u32), Character(u32), Skill(u32), Damage(DamageKey),
                   Variable(String), TokenValue(String), Icon(String) }
impl Segment {
    pub fn any_match(&self) -> Option<AnyMatch>;   // 该片段是否来自 any 匹配（穷尽 match）
    pub fn raw_marker(&self) -> Option<String>;    // 占位符片段还原原文（找不到值时可原样保留）
}
pub enum DamageKey { Element, Damage, Numbered(u32) }
impl DamageKey { pub fn marker(self) -> String; }

pub struct ParseError { pub position: usize, pub found: String, pub expected: &'static str }
impl ParseError { pub fn line_col(&self, raw: &str) -> (usize, usize);
                  pub fn snippet(&self, raw: &str) -> String; }

pub enum AnyMatch { ColorDigits }
pub const ALLOWED_ANY_MATCHES: [AnyMatch; 1];
pub const KEYWORD_VARIANTS: [&str; 1];
pub const SPRITE_PRESETS: [&str; 43];
pub const TOKEN_VALUES: [&str; 1];
```

**接受的标记形态**（全部按头尾固定串匹配）：

| 形态 | 例子 | 产物 |
|---|---|---|
| 颜色 | `<color=#FFFFFFFF>` / `</color>` | `ColorStart("#FFFFFFFF")` / `ColorEnd`（颜色值是唯一 any） |
| 关键字 | `$[K53]`、`$[K54|s1]` | `Keyword { code, variant }`（变体只允许 `s1`） |
| 名字引用 | `$[C114181]` / `$[A1418]` / `$[S14181]` | `Card(u32)` / `Character(u32)` / `Skill(u32)` |
| 伤害占位 | `$[D__KEY__ELEMENT]` / `$[D__KEY__DAMAGE]` / `$[D__KEY__DAMAGE_1]` | `Damage(DamageKey)` |
| 运行期变量 | `$[G16121]` | `Variable("$[G16121]")`（原样保留） |
| token 数值 | `${[GCG_TOKEN_SHIELD]}` | `TokenValue("...")`（原样保留；名字必须在 `TOKEN_VALUES`） |
| 图标 | `{SPRITE_PRESET#3503}` | `Icon("SPRITE_PRESET#3503")`（预设名必须在 `SPRITE_PRESETS`） |

## ④ 不变量与禁止事项

- **严格（D63）**：没有兜底分支；未知 `$[…]`、畸形颜色、未登记图标 / 变体 / token、孤立的 `$` / `{` / `<` 一律 `ParseError`，**不当普通文本吞掉**。
- **头尾固定匹配（D65）**：每条模式前缀 / 后缀都锚定；中间 any 只允许白名单（当前只有颜色值）。
- **整段消化**：解析成功时把原文全部片段化；普通文本 + 颜色结构 + 占位符结构可拼回原文（占位符用 `raw_marker`）。
- **零游戏语义（D76）**：不引用 `Lang` / `Localized`，不查名字表 / 卡牌 / 标签 / 关键字表；K / C / A / S 码在这里只是裸数字。
- **零依赖（D75）**：不依赖 engine / definitions，也不引第三方 crate；内部按 `usize` 位置切 `&str`（D75 允许；不属于「按编号取数据表」）。
- **禁止 `unsafe`**（`#![forbid(unsafe_code)]`）。
- **白名单只能靠证明扩充**：新增 any 类别必须在 `AnyMatch` 里写清证明；新增图标 / token / 关键字变体只改常量清单，不改解析逻辑。

## ⑤ 与规则书 / D 编号的对应

| 主题 | 依据 |
|---|---|
| 文本拆「解析 / 渲染」两段；全量文本解析测试 | D62 |
| 解析必须严格：未匹配 = 失败，不许兜底 | D63 |
| 头尾固定；中间 any 只允许已证明不影响结果的类别 | D65 |
| `{SPRITE_PRESET#…}` 未证明，不许 any（逐个枚举） | D66 |
| 富文本解析器独立成 crate，与 engine 同级；不依赖业务 crate | D75 |
| 只搬「文本解析器」；`Lang` / `Localized` / 渲染留在 definitions | D76 |
| crate 命名（`gi-genius-invokation-richtext`；包名不许出现 TCG） | D77 / D78 |
| 本 crate 无规则书映射（纯字符串结构，不解释规则） | — |

## ⑥ 常见误用

- ❌ 把解析器当渲染器：它**不取名字**、不选语言、不删颜色 / 图标——渲染在 `definitions/src/generated/text/render.rs`。
- ❌ 遇到未知标记就当普通文本：必须 `ParseError`（D63）；这正是全量解析测试的价值。
- ❌ 给图标 / token / 关键字变体加「any 匹配」：未证明就不许（D66）。
- ❌ 以为 `{SPRITE_PRESET#…}` 在解析阶段就被删掉：它是 `Segment::Icon`，删除发生在渲染层。
- ❌ 以为 `Variable` / `TokenValue` 有静态值可填：它们结构认识但值要运行期给，渲染时原样保留。
- ❌ 在 definitions 里再写一份解析器：`generated::text` 只 `pub use` 本 crate 的 `parse`（D75 / D76）。
- ⚠️ 新增数据里出现新占位符 / 新图标时：全量解析测试（`every_generated_text_parses_strictly`）会红；应**取证后**登记进常量清单，而不是放宽匹配。

## ⑦ 测试在哪

- `cargo test --offline -p gi-genius-invokation-richtext`：当前 **18** 条（17 单元 + 1 doctest）。
- 代表用例（`文件::模块::测试名`）：
  - `richtext/src/tests.rs::tests::plain_text_is_one_segment`
  - `richtext/src/tests.rs::tests::unknown_placeholder_is_error`
  - `richtext/src/tests.rs::tests::malformed_color_is_error` / `unterminated_color_is_error`
  - `richtext/src/tests.rs::tests::lone_marker_characters_are_errors`
  - `richtext/src/tests.rs::tests::unregistered_sprite_preset_is_error`
  - `richtext/src/tests.rs::tests::unregistered_keyword_variant_and_token_are_errors`
  - `richtext/src/tests.rs::tests::color_is_the_only_any_match`
  - `richtext/src/tests.rs::tests::raw_marker_rebuilds_placeholders`
  - `richtext/src/tests.rs::tests::line_col_points_at_error`
- **全量文本解析测试在 definitions 侧**（要用生成数据）：`definitions/src/generated/text/tests.rs::every_generated_text_parses_strictly`、`keyword_descriptions_parse_strictly`。

## ⑧ 待接入 / 待实测（引用 `留空.md` 编号）

本 crate 自身没有「待游戏实测」项（纯文本结构）；相关的数据 / 下游事项：

| 编号 | 事项 |
|---|---|
| #3 | 关键字名字有低置信反推样本（约 182 个「语言 × K 码」票数 < 3），靠换权威数据覆盖 JSON；与解析器无关 |
| — | 渲染侧的「结构认识但名字表没有」按 `MissingPolicy` 决定原样保留 / 掉落（`definitions/src/generated/text/render.rs`）；不属本 crate |
| — | 数据出现新图标 / token / 关键字变体时：先取证再登记常量（D65 / D66）；全量解析测试负责报警 |
