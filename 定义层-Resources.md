# 定义层-Resources

## ① 一句话职责

资源层管「被花的东西」：**骰池是纯计数**（不是实体），并给出三类费用、够不够付 / 扣减、折叠组的按需展开与查询快照；「当前元素骰费用」（行动牌字段）在同目录的 cost 块。见 [[定义层-Base]] 的 id / 元素约定。

## ② 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| `DieFace` | `crates/definitions/src/resources/dice/mod.rs` | 8 种骰面（7 元素 + 万能）；`element()` / `is_omni()` / `from_element()`。 |
| `DicePool` | 同上 | 三块表示（D49）：`omni`（万能计数）+ `folded`（颜色未知的同色组）+ `known`（已展开的具体色）。字段私有，读取只经 `all_dice` 快照（D143 / D145）。 |
| `FoldedGroup` | 同上 | `size` + `color_mass: [ExactNat128; 7]`（真实条件概率质量，不是写死 1/7）+ `source` 同源标记。**同源组必须一起展开**（D148）。 |
| `DiceSnapshot` | 同上 | 一次查询的固定快照：`omni` / `known` / `folded`（原样保留）+ `expanded`（本次按条件概率采样展开出的具体色）。 |
| `CostComponent` / `CostDelta` | 同上 | 三类费用：① `SpecificElement(Element, Nat)`、② `SameColor(Nat)`、③ `AnyColor(Nat)`；增减费 `Increase/Decrease { amount }`。 |
| `CurrentCost` | `crates/definitions/src/families/action_card/areas/cost.rs` | 行动牌上的「当前元素骰费用」= 基础费用 + 加费 / 减费（复用 `CostComponent`）。 |

> 口径：骰池**不占实体区、不发号**（D47）；上限 16，生成时超出直接截断；全模块不用浮点，概率量是 `ExactNat128` / `Fraction`（D156 / D158 / D159）。随机生成只给分支与概率，**采样只发生在 `all_dice` 查询**（D146 / D149）。

## ③ 公开入口

```rust
// resources/dice/mod.rs
pub const DICE_CAP: Nat = Nat::new(16);
impl DicePool {
    pub const fn empty() -> DicePool;
    pub fn new(omni: Nat, folded: Vec<FoldedGroup>, known: Vec<(Element, Nat)>) -> DicePool;
    pub fn total(&self) -> Nat;
    pub fn all_dice(&self, rng: &mut Rng) -> DiceSnapshot;       // 查询快照（按条件概率采样展开）
    pub fn add(&self, face: DieFace, count: Nat) -> DicePool;    // 超上限截断
    pub fn remove(&self, face: DieFace, count: Nat) -> Option<DicePool>;
    pub fn convert(&self, source: Option<DieFace>, count: Nat, target: DieFace) -> Option<DicePool>;
    pub fn expand_source(&self, source: Nat) -> Vec<(DicePool, Fraction)>; // 同源组一起展开
    pub fn condition(&self, predicate: &dyn Fn(&BasicColors) -> bool) -> Vec<(DicePool, Fraction)>;
    pub fn can_afford(&self, cost: &[CostComponent]) -> bool;    // 「可能就行」
    pub fn pay(&self, cost: &[CostComponent], same_color: Option<Element>) -> Option<DicePool>;
    pub fn generate_random(&self, count: Nat, limited_to_basic: bool, distinct: bool) -> Vec<(DicePool, Fraction)>;
    pub fn generate(&self, content: &[DiceSlot], limited_to_basic: bool) -> Vec<(DicePool, Fraction)>;
}

pub fn validate_cost(cost: &[CostComponent]);                       // 非法组合 panic（逻辑错误）
pub fn apply_delta(cost: &[CostComponent], delta: CostDelta) -> Vec<CostComponent>;

// families/action_card/areas/cost.rs
impl CurrentCost {
    pub fn new(base: Vec<CostComponent>) -> CurrentCost;
    pub fn base(&self) -> &[CostComponent];
    pub fn deltas(&self) -> &[CostDelta];
    pub fn current(&self) -> &[CostComponent];
    pub fn total(&self) -> Nat;
    pub fn with_delta(&self, delta: CostDelta) -> CurrentCost;
    pub fn with_deltas(&self, deltas: &[CostDelta]) -> CurrentCost;
    pub fn with_increase(&self, amount: Nat) -> CurrentCost;
    pub fn with_decrease(&self, amount: Nat) -> CurrentCost;
}
```

## ④ 不变量与禁止事项

- **纯计数不是实体**：不要给骰子发实体号 / 放进实体区；`DicePool` 只保存计数。
- **上限 16**（`DICE_CAP`）：`add` / `new` / 生成都截断；`new` 的规范化顺序：万能 -> 具体色（元素序）-> 折叠组（source, size）。
- **折叠组不能用于指定色扣减**：`pay` 要求先展开；因此 `can_afford == true` 不保证 `pay` 成功（`pay` 是确定性扣减，D47 / D144）。
- `SameColor` 的费用必须由调用方给 `same_color: Option<Element>`；不给 -> `None`（不猜）。
- 同一次随机产生的多个折叠组必须**一起展开、视为同色**（D148）；不要在组之间独立采样。
- 概率一律精确分数 / 整数质量，**禁止浮点**；抽样只经引擎 `Rng`，本模块只算概率。
- 状态是纯函数：所有操作返回新 `DicePool`，不改入参。

## ⑤ 与规则书 / D 编号的对应

- D46 / D47：骰子用计数表示、按需展开；上限 16；支付只扣计数；
- D48 / D49：非万能按颜色分组计数；三块表示 + 展开规则；
- D117 / D121：调和 = 转化（不是获得），必须指定目标；未指定目标的内置选择算法**留空**（`留空.md#9` / `#38`）；
- D139 / D140 / D141 / D148：生成给 n、可限定基础 / 不限定；指定内容 = 有序表达式；同源折叠组；
- D146 / D149：查询时按**当前局面的真实条件概率**采样展开，快照保留折叠组；
- D156 / D158 / D159：概率精确族，全程不经过浮点；
- D168 / D169：费用三类与扣减顺序（①->②->③）。

## ⑥ 常见误用

1. 用 `can_afford` 之后直接 `expect` `pay` —— 折叠组未展开时 `pay` 会返回 `None`。
2. 给 `SameColor` 传 `None` 并期望自动挑色 —— 本模块不猜（由调用方 / 规则给）。
3. 把 `all_dice` 的 `expanded` 当成稳定值 —— 每次查询按条件概率重新采样；`folded` 才保留原状。
4. 直接改 `DicePool` 字段 —— 字段私有，必须走 `add/remove/convert/pay/new` 的规范化路径。
5. 在费用里放两个不同元素的 ① —— `validate_cost` 会 panic（逻辑错误，不是可恢复失败）。

## ⑦ 测试在哪

- `resources/dice/mod.rs`：`add_stops_at_cap`、`constructor_normalizes_and_caps`、`can_afford_uses_omni_and_possible_folded`、`pay_is_deterministic_and_needs_same_color`、`pay_uses_class_order_not_input_order`、`all_dice_returns_owned_snapshot`、`expand_source_uses_stored_mass_not_uniform`、`condition_enumerates_hidden_joint_colors`、`delta_*` 一组；
- `resources/dice/parse.rs`：`random_two_basic_folds_into_count_vectors`、`content_slot_order_does_not_change_result`、`fold_branches_merges_equivalent_pools`。

## ⑧ 待接入 / 待实测

- `留空.md#1`：支付时加费 / 减费同时存在的优先顺序规则书未写，由调用方定序列；
- `留空.md#9`：调和未指定目标时的自动选择算法明确不做；
- `留空.md#37`：目标非法 vs 骰不够的优先级未写（flow 先校验目标再支付）；
- `留空.md#38`：来源骰是否允许万能 / 同面转换未写，当前不限制；
- `留空.md#45` / `#58`：新抓手牌 / 反应写回时的当前费用表同步缺口（缺 base_cost 回调）。
