# Crate-Engine（机制原语）

> 目录：`new/crates/engine/` · package：`gi-genius-invokation-engine` · lib：`gi_genius_invokation_engine`

## ① 一句话职责

**机制原语 crate**：只提供数值、标识、实体、区容器、随机与选择、精确分数、统计这些「没有任何游戏语义」的底层零件；**默认零依赖**，上层（`definitions` / `cards` / `simulation`）依赖它，它不依赖任何业务 crate。

## ② 关键概念与类型（文件路径）

| 概念 | 类型 / 位置 | 说明 |
|---|---|---|
| 饱和数值族 | `src/nat.rs`：`Nat8/16/32/64/128`，默认 `Nat = Nat32` | 加 / 减 / 乘**饱和**（溢出停 `MAX`、减法到 `ZERO` 停，不 panic）；除零 panic（D44 / D36 / D37） |
| 精确数值族 | `src/nat.rs`：`ExactNat8/16/32/64/128`，默认 `ExactNat = ExactNat128` | 加 / 减 / 乘**上溢 / 下溢都 panic**（D153）；概率 / 分数用它（D152 / D156） |
| 算术宏 | `src/nat.rs`：`nadd!` / `nsub!` / `nmul!` / `ndiv!` | 两族**共用一套名字**，语义由类型决定（`NatArith` 分派，D155）；除零都 panic |
| 实体标识 | `src/id.rs`：`EntityId = Nat` | 单调、不复用的流水号；**引擎不记实体在哪个区**（D42） |
| 列表下标 | `src/id.rs`：`ActionId = u32` | 只是「列表第几项」，**不参与数值运算** |
| 实体表 | `src/entity.rs`：`EntityTable` | 只发号：`alloc` / `len` / `is_empty`；不记录归属 |
| 区容器 | `src/area.rs`：`Area`（多实体）、`SingleArea`（单实体 = 一个变量） | 没有身份、没有编号、不登记；就是状态字段的类型（D42） |
| 选择原语 | `src/select.rs`：`SelectionSource<S>` + `enumerate_select` | 只收「列表 + 数量」，**没有 who**（D25）；列表形状归各块 `parse.rs`（D26） |
| 随机原语 | `src/random.rs`：`DedupFn` / `enumerate_random` / `enumerate_random_weighted` | 纯枚举，不消费 PRNG；分支概率是 `Fraction`（D149 / D158） |
| 精确分数 | `src/prob.rs`：`Fraction` / `total` / `normalize` / `pick_index` | 分子 / 分母 `ExactNat128`；加 / 乘 / 除自动约分；分母 0 panic（D152 / D153） |
| 随机源 | `src/rng.rs`：`Rng` | SplitMix64；对外只有 `next_u128` / `next_below_u128`（拒绝采样，无取模偏差；D160） |
| 统计原语 | `src/stats.rs`：`Counter` / `Seq<T>` | 通用计数器 + 有序可重复序列；普通值字段，区自持、对外只读（D181 / D182 / D183） |
| 求解接口 | `src/rules.rs`：`GameRules<S>` / `GameResult<P>` / `ActionList` | **仅 feature `rules` 时编译**（D24）；`GameResult` 含 `BothLose`（D267） |

`src/lib.rs` 导出：`Area` / `SingleArea` / `EntityTable` / `ActionId` / `EntityId` / `Nat` / `enumerate_random` / `DedupFn` / `enumerate_select` / `SelectionSource`；其余模块（`nat::` / `prob::` / `rng::` / `stats::` / `random::`）按路径使用。

**Cargo feature**（`Cargo.toml`）：

| feature | 含义 |
|---|---|
| 默认（空） | 零外部依赖 |
| `rules` | 编译 `src/rules.rs`（求解接口，D24） |
| `dedup` | 启用概率去重（只优化分支数，不改分布） |
| `opt-all` | 全部计算优化（当前 `= ["dedup"]`） |
| `dll` | 机制 dll 加载（`dep:libloading`）——**注意：`src/load.rs` 尚未实现，打开会编译失败**（D226 记录、`.github/workflows/ci.yml` 注释明确不开） |

## ③ 公开入口（签名）

```rust
// ---- nat.rs ----
impl Nat { const ZERO: Nat; const MAX: Nat; const fn new(v: u32) -> Nat; const fn get(self) -> u32;
           const fn saturating_add(self, rhs: Nat) -> Nat; /* sub / mul 同理 */ }
impl ExactNat { const ZERO: ExactNat; const MAX: ExactNat; const fn new(v: u128) -> ExactNat;
                const fn get(self) -> u128; const fn exact_add(self, rhs: ExactNat) -> ExactNat; /* sub / mul */ }
macro_rules! nadd { (`a:expr, `b:expr) => { NatArith::nat_add(`a, `b) } }   // 同样有 nsub!/nmul!/ndiv!

// ---- id.rs / entity.rs / area.rs ----
pub type EntityId = Nat;
pub type ActionId = u32;
impl EntityTable { pub const fn new() -> Self; pub fn alloc(&mut self) -> EntityId;
                   pub fn len(&self) -> usize; pub fn is_empty(&self) -> bool; }
impl Area { pub const fn new() -> Self; pub fn push(&mut self, id: EntityId) -> usize;
            pub fn len(&self) -> usize; pub fn as_slice(&self) -> &[EntityId];
            pub fn iter(&self) -> std::slice::Iter<'_, EntityId>; pub fn contains(&self, id: EntityId) -> bool;
            pub fn index_of(&self, id: EntityId) -> Option<usize>;
            pub fn take_at(&mut self, index: usize) -> Option<EntityId>;   // swap_remove 语义
            pub fn remove(&mut self, id: EntityId) -> bool; }
impl SingleArea { pub const fn new() -> Self; pub const fn get(&self) -> Option<EntityId>;
                  pub fn set(&mut self, id: EntityId) -> Option<EntityId>;
                  pub fn clear(&mut self) -> Option<EntityId>; pub fn is_empty(&self) -> bool; }

// ---- select.rs ----
pub trait SelectionSource<S> {
    fn len(&self) -> usize;
    fn is_empty(&self) -> bool;
    fn apply(&self, state: &S, index: usize) -> (S, Fraction);   // 取第 index 项后的新状态 + 权重
}
pub fn enumerate_select<S, L>(state: &S, list: &L, count: Nat) -> Vec<(S, Fraction)>
where S: Clone, L: SelectionSource<S>;

// ---- random.rs ----
pub type DedupFn = fn(Vec<(usize, Fraction)>) -> Vec<(usize, Fraction)>;
pub fn enumerate_random<S, L>(state: &S, list: &L, repeatable: bool, all_same: bool,
                              times: Nat, dedup: Option<DedupFn>) -> Vec<(S, Fraction)>;
pub fn enumerate_random_weighted<S, L>(state: &S, list: &L, repeatable: bool, all_same: bool,
                                       times: Nat, dedup: Option<DedupFn>,
                                       weights: Option<&[Fraction]>) -> Vec<(S, Fraction)>;

// ---- prob.rs ----
impl Fraction {
    const ZERO: Fraction; const ONE: Fraction;
    pub const fn new(num: ExactNat128, den: ExactNat128) -> Fraction;   // 分母 0 -> panic
    pub const fn num(self) -> ExactNat128; pub const fn den(self) -> ExactNat128;
    pub const fn is_zero(self) -> bool; pub const fn is_one(self) -> bool;
    pub const fn exact_add(self, rhs: Fraction) -> Fraction;            // 自动约分；溢出 panic
    pub const fn exact_mul(self, rhs: Fraction) -> Fraction;
    pub const fn exact_div(self, rhs: Fraction) -> Fraction;            // 除数分子 0 -> panic
    pub fn cmp_value(self, other: Fraction) -> std::cmp::Ordering;      // 精确比较（256 位交叉乘）
}
pub fn total(fractions: &[Fraction]) -> Fraction;
pub fn normalize(fractions: &[Fraction]) -> Option<Vec<Fraction>>;
pub fn pick_index(fractions: &[Fraction], unit: u128) -> Option<usize>;

// ---- rng.rs ----
impl Rng { pub const fn from_seed(seed: u64) -> Rng;
           pub fn next_u128(&mut self) -> u128;
           pub fn next_below_u128(&mut self, n: u128) -> u128; }   // n == 0 -> panic

// ---- stats.rs ----
impl Counter { const ZERO: Counter; const fn new(value: Nat) -> Counter; const fn get(self) -> Nat;
               const fn is_zero(&self) -> bool; pub fn add(&mut self, amount: Nat) -> Nat;
               pub fn sub(&mut self, amount: Nat) -> Nat; pub fn clear(&mut self); }
impl<T: Clone> Seq<T> { const fn new() -> Seq<T>; pub fn push(&mut self, item: T);
                        pub fn len(&self) -> Nat; pub fn is_empty(&self) -> bool;
                        pub fn get(&self, index: Nat) -> Option<&T>;
                        pub fn iter(&self) -> impl Iterator<Item = &T>; pub fn clear(&mut self);
                        pub fn as_slice(&self) -> &[T]; }

// ---- rules.rs（feature = "rules"）----
pub trait GameRules<S> {
    type Player: Copy + Eq;                       // 敌我：定义层给两个具名实例，不是编号（D34）
    fn to_move(&self, st: &S) -> Self::Player;
    fn terminal(&self, st: &S) -> Option<GameResult<Self::Player>>;
    fn actions(&self, st: &S, who: Self::Player) -> Vec<ActionList>;
    fn evaluate(&self, st: &S) -> ExactNat128;    // 精确估值，零浮点（D159）
}
pub enum GameResult<P> { Win(P), Draw, RoundLimit, BothLose }
```

**边界行为（写死在代码里的；分工计划 §4.2 表）**

| 情形 | 结果 |
|---|---|
| `times == 0` / `list.len() == 0`（随机） | 空 `Vec` |
| `all_same == true` | 先选 1 项、其余次数都取它；结果条数 = `list.len()`；**优先于**下面的「不重复且超次数」 |
| `repeatable == false` 且 `times > list.len()` | 空 `Vec`（不 panic） |
| `count == 0` / `count == 1`（选择） | 空 / `list.len()` 支、每支 `1/len`（精确分数） |
| `count > 1`（选择） | **空 `Vec`**（D25 多选语义未拍板；不 panic） |
| 权重长度不等 / 权重之和为 0 | 空 `Vec`（不 panic） |
| 去重函数返回不存在的原始分支序号 | 跳过（`debug_assert` 失败；不带崩枚举） |
| 分数分母 0 / 除零 / `next_below_u128(0)` | **panic**（逻辑错误，D44） |

## ④ 不变量与禁止事项

- **默认零外部依赖**；唯一允许的外部依赖是 `dll` feature 下的 `libloading`（当前 `load.rs` 未实现）。
- **不含任何上层语义**：不认识卡牌 / 召唤物 / 支援 / 伤害 / 反应 / 费用 / 阶段。
- **没有 `Side`**（D29 / D34）：敌我是定义层的两个具名实例；引擎不提供「玩家标识」。
- **没有区编号 / 区表 / 实体归属表**（D42）：`EntityTable` 只发号。
- **概率一律精确**：分支概率与去重权重都是 `Fraction`；每条分支概率之和 = 1（精确分数）；去重只合并等价分支、权重相加，**Σ 不变**。
- **feature 开关只影响性能、不影响分布**：`dedup` 关闭时去重参数被忽略，分支更多但分布一致；`records` 之外的 feature 同理（本 crate 无 `records`）。
- **枚举不消费 RNG**：`enumerate_random` / `enumerate_select` 是纯函数；只有采样才用 `Rng`（D149）。
- **不新增数值类型 / 运算宏**：统计模块明确不扩展 `Nat` 族口径（D181）。
- 无全局可变状态、无 `static mut`、无内部可变性（统计容器也是这样，D183）。

## ⑤ 与规则书 / D 编号的对应

引擎是**机制层**，不读规则书、不解释规则；它的行为依据全部来自决策日志：

| 主题 | 依据 |
|---|---|
| 去重函数指针 + feature 开关 | D1 / D3 |
| 求解接口 / `GameRules` 默认不编译 | D24 |
| 选择原语没有 who；列表形状归各自 `parse.rs` | D25 / D26 |
| 敌我不编号、两个具名实例；无 `Side` | D29 / D34 |
| `Nat` 族 / `Nat = Nat32` / 非默认宽度要登记 | D36 / D37 |
| 区 = 状态变量、无区号、无归属表 | D42 |
| 除零 panic（不是饱和） | D44 |
| 随机分工：枚举纯函数、采样才用 RNG | D149 / D150 / D151 |
| 精确分数 / 精确族 / 宏按类型分派 / 概率一律 `ExactNat128` | D152 / D153 / D155 / D156 |
| 对外也精确、全仓零 f64、随机源 `u128` | D158 / D159 / D160 |
| 统计原语 / 区自持 / 对外只读指针 | D181 / D182 / D183 |
| `GameResult::BothLose`（双负） | D267 / D268 |
| 边界行为表（空结果不 panic） | 分工计划 §4.2「边界行为（写死）」 |

> 规则书条目由定义层各块负责（例如 `规则书·进行行动` 的使用技能流程在 [[定义层-Flow]]）；引擎这里没有规则书映射。

## ⑥ 常见误用

- ❌ 在 `engine` 里加游戏概念（骰子语义、费用、状态、阶段）——硬红线（§2.2）。
- ❌ 给 `engine` 加 `Side` / `AreaId` / `area_of(entity)`——D29 / D34 / D42 已删。
- ❌ 以为 `enumerate_select` 支持一次选多个：`count > 1` 返回空（D25 未拍板）。
- ❌ 以为去重会改变概率分布：只合并等价分支、权重相加，Σ 不变。
- ❌ 以为 `enumerate_random` 会消耗随机数：它是纯函数；采样要自己拿 `Rng`。
- ❌ 用 `f64` / 64 位随机 / 饱和语义算概率：概率必须 `Fraction`（`ExactNat128`）、随机必须 `u128`（D158–D160）。
- ❌ 想用 `EntityTable` 查实体在哪个区：查不到，也不该查（D42）。
- ❌ 默认以为 `rules` 模块存在：要 `--features rules`。
- ❌ 打开 `dll` feature：`load.rs` 未实现，会编译失败（等机制 dll 加载块）。
- ⚠️ 边界返回空 `Vec` 而不是 panic：调用方要把「空」当「没有分支」，不能当「成功但 0 概率」（概率之和为 0 的情况用 `Option::None`，见 `normalize` / `pick_index`）。

## ⑦ 测试在哪

- 全部测试：`cargo test --offline -p gi-genius-invokation-engine`（当前 **184** 条：单元 + 3 个集成测试文件）。
- 代表用例（形式：`文件::模块::测试名`）：
  - `engine/src/nat.rs::nat::tests::add_saturates_on_overflow`（饱和族五个宽度都有一份）
  - `engine/src/nat.rs::nat::exact_nat_tests::exact_width_nat128::add_overflow_by_method_panics`（精确族溢出 panic）
  - `engine/src/prob.rs::prob::tests::normalize_gives_exact_proportions_summing_to_one`
  - `engine/src/random.rs::random::tests::none_weights_is_bit_identical_to_plain_enumerate_random`
  - `engine/src/random.rs::random::tests::dedup_fn_is_ignored_without_feature`
  - `engine/src/rng.rs::rng::tests::next_u64_matches_splitmix64_reference_vectors`（锁死算法）
  - `engine/src/stats.rs::stats::tests::stats_are_independent_plain_value_fields`
  - `engine/tests/entity_area.rs::alloc_keeps_growing_and_never_reuses`
  - `engine/tests/select.rs::count_two_is_empty_and_does_not_panic`
- 扫描：`tools/check_*.py` 只扫 definitions 等上层 crate，**不扫 engine**（§8.3）。

## ⑧ 待接入 / 待实测（引用 `留空.md` 编号）

| 编号 | 事项 |
|---|---|
| #5 | 引擎 `DedupFn` 无上下文（当前折叠是 definitions 侧后置合并，D87）；将来搬回引擎需改成带上下文的 trait/闭包 |
| #13 | `GameRules::evaluate` 返回无符号 `ExactNat128`；求解器若需要**有符号**估值要另立精确有符号类型 |
| #14 | 浮点只允许出现在核心 crates 之外；`Fraction::to_f64` 已删除 |
| #43 | `GameRules::to_move` / `actions` / `evaluate` 仍是占位（等先手归属 / 动作列表 / 估值方案） |
| #44 | `definitions` 的 `rules` feature 是否进 CI——**待确认**：`ci.yml` 目前以 `--features rules,dedup,opt-all` 跑 workspace，看起来已覆盖，留空条目未同步 |
| —（无编号） | `dll` feature 的 `src/load.rs` 不存在，打开即编译失败：D226 记录、CI 注释「不开 dll feature」；等机制 dll 加载块 |
