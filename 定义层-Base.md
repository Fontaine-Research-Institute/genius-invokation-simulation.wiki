# 定义层-Base

## ① 一句话职责

定义层的最底层：只提供**没有行为、没有状态**的基础数据 —— 元素、牌族（= id 区域）、卡牌 / 技能编号、视角方；以及状态身份「用指针当身份」的统一口径（实现位置见 ②）。

## ② 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| `Element` | `crates/definitions/src/base/element.rs` | 7 种元素，顺序固定为火/水/雷/草/冰/风/岩（与骰面、伤害类型前 7 种一致）；**没有编号 / 优先级语义**。`ELEMENTS` 是唯一全量数组。 |
| `CardFamily` | `crates/definitions/src/base/family.rs` | L1 牌族：行动牌 / 角色 / 召唤物 / 状态 / 敌人。**牌族决定 id 区域**：一个卡牌 = 一个牌族 + 一个类型 + 若干标签；跨牌族 id 不保证不重复。 |
| `CardId` / `SkillId` | `crates/definitions/src/base/id.rs` | 都是 `Nat` 的 `#[repr(transparent)]` 新类型，只有 `const fn new`。`CardId` 只在所属牌族内唯一；`SkillId` 由角色 id 派生（角色 id × 10 + 序号）。 |
| `Perspective` | `crates/definitions/src/base/perspective.rs` | 「我方 / 敌方」是**相对侧的两个具名实例**（`Me` / `Opp`），不是敌我编号 / 下标（D29 / D34）。`other()` 翻转，供成对入口绑定视角。 |
| `StateIdentity` / `identity_address` | `crates/definitions/src/families/action_card/status/state.rs` | 状态 / 反应 / 标签等「身份」的通用口径：身份 = **指向定义数据的地址**，不是 `&dyn` 的地址。 |

### 为什么 `identity_address` 不直接比 `&dyn StateIdentity`

Rust 的零大小类型（ZST）静态实例**没有独立地址**；本仓库实测（rustc 1.98.1）不同 ZST 静态实例的地址会重合。若把两个不同的零大小状态身份都转成 `&dyn StateIdentity` 再比地址，会把它们判成同一个身份（D57 / D58）。

因此：

- 每个身份必须有一份**唯一的定义数据**（`StateText` / `StatusDef` / 反应身份数据）；
- `StateIdentity::identity_address` 默认返回 `text()` 所指向那份 `StateText` 的地址；有独立定义的实现可覆盖成定义本身的地址；
- 比较一律用 `same_state_identity(left, right)`（内部比较 `identity_address`），**不要**用 `std::ptr::addr_eq` 直接比 `&dyn`。

反应身份的同类问题与「改用每反应一份 `ReactionDef` 数据」的待办见 [[定义层-Reactions]] 与 `留空.md#16`。

## ③ 公开入口

```rust
pub use crate::base::{CardFamily, CardId, Element, Perspective, SkillId};
pub use crate::base::element::ELEMENTS;          // [Element; 7]

CardId::new(v: u32) -> CardId;                    // const
SkillId::new(v: u32) -> SkillId;                  // const
Perspective::other(self) -> Perspective;          // const

// families/action_card/status/state.rs
pub trait StateIdentity: 'static + Debug {
    fn text(&self) -> &'static StateText;
    fn form(&self) -> StateForm;                  // Boolean / Layered
    fn identity_address(&self) -> *const ();      // 默认 = text() 地址
    fn name(&self) -> &'static str;               // 默认取 zh_cn
}
pub fn state_address(state: &'static dyn StateIdentity) -> *const ();
pub fn same_state_identity(left: &'static dyn StateIdentity, right: &'static dyn StateIdentity) -> bool;
```

## ④ 不变量与禁止事项

- `Element` / `CardFamily` 的变体顺序**不表示规则语义**；不要拿 `as usize` 当规则优先级。
- id 的唯一性**按牌族**：查找 / 存储一律用 `(CardFamily, CardId)`；游戏逻辑里没有「名字 → 卡」的查找。
- 不在 base 里定义标签：标签在 `tags/` 是**一标签一文件一零大小类型**（见 [[定义层-Tags]]）。
- 不要为身份比较引入 `TypeId`、字符串名、数字编号；身份只用指针（D57 / D58）。
- 不要写裸整型：编号一律 `Nat` / 新类型，常量用 `CardId::new` 等。

## ⑤ 与规则书 / D 编号的对应

- D51：状态的两个类型（角色状态 / 出战状态）共用状态牌族 **同一个 id 区域**；
- D53 / D54：标签是独立顶层 `tags/` 的零大小类型，一标签一文件，不是枚举 / 数字 / 字符串；
- D29 / D34：敌我是相对侧具名实例，不是编号；
- D57 / D58：身份 = 指向定义数据的地址；
- D67：标签运行期身份 = `&TAGS.<field>`（见 [[定义层-Tags]]）。

## ⑥ 常见误用

1. `let key = card_id` 当全局唯一键 —— 必须带牌族；不同牌族可复用同一数字。
2. 用 `std::ptr::eq(&dyn_a as *const dyn, &dyn_b as *const dyn)` 判状态身份 —— ZST 地址会重合；用 `same_state_identity`。
3. 把 `Perspective` 当 0/1 下标循环 —— 它表达相对方；成对入口 `*_me` / `*_opp` 负责绑定。
4. 给 `Element` 加编号以做运算 —— 需要数值时由使用处（如伤害类型）自己映射。

## ⑦ 测试在哪

- `base/element.rs::element_enum_is_complete_and_ordered`、`elements_are_all_distinct`
- `base/family.rs::card_family_has_all_five_id_regions`、`card_family_is_not_a_numeric_encoding`
- `base/id.rs::id_is_transparent_over_nat`、`uniqueness_is_per_family_not_global`、`skill_id_is_a_nat_newtype`
- `base/perspective.rs::other_flips_between_the_two_named_sides`
- 身份地址口径：`families/action_card/status/state.rs` 的测试（含「不同 ZST 身份地址可重合、必须靠 identity_address 区分」）

## ⑧ 待接入 / 待实测

- `留空.md#16`：反应身份目前是 ZST，`identity_address` 默认取名字字符串数据地址；更严谨做法是每反应一份静态 `ReactionDef` 并返回其地址（涉及 14 个反应文件）。
- `留空.md#6`：初始牌组 / 建局流程尚未实现（`cards_in_initial_deck` 只收外部传入的 `&[CardId]`）。
