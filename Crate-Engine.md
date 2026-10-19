# Crate-Engine（机制原语）

> 中文 · [[Crate-Engine-EN|English]]

*本页范围：`engine` crate 的职责、模块与公开入口、不变量、依据、测试定位与待接入项。*

---

## 1. 职责

机制原语 crate：只提供数值、标识、实体、区容器、随机与选择、精确分数、统计这些「没有任何游戏语义」的底层零件。默认零依赖；上层（`definitions` / `cards` / `simulation`）依赖它，它不依赖任何业务 crate。

- 目录：`new/crates/engine/`
- package / lib：`gi-genius-invokation-engine` / `gi_genius_invokation_engine`

## 2. 关键概念与类型

| 概念 | 位置 | 说明 |
|---|---|---|
| 饱和数值族 | `src/nat.rs`：`Nat8/16/32/64/128`，默认 `Nat = Nat32` | 加 / 减 / 乘饱和（溢出停 `MAX`、减法到 `ZERO` 停，不 panic）；除零 panic（D44 / D36 / D37） |
| 精确数值族 | `src/nat.rs`：`ExactNat8/16/32/64/128`，默认 `ExactNat = ExactNat128` | 加 / 减 / 乘上溢 / 下溢都 panic（D153）；概率 / 分数用它（D152 / D156） |
| 算术宏 | `src/nat.rs`：`nadd!` / `nsub!` / `nmul!` / `ndiv!` | 两族共用一套名字，语义由类型决定（D155） |
| 实体标识 | `src/id.rs`：`EntityId = Nat` | 单调不复用流水号；引擎不记实体在哪个区（D42） |
| 列表下标 | `src/id.rs`：`ActionId = u32` | 只是「列表第几项」，不参与数值运算 |
| 实体表 | `src/entity.rs`：`EntityTable` | 只发号：`alloc` / `len` / `is_empty` |
| 区容器 | `src/area.rs`：`Area`（多实体）、`SingleArea`（单实体 = 变量） | 没有身份、编号、登记；是状态字段的类型（D42） |
| 选择原语 | `src/select.rs`：`SelectionSource<S>` + `enumerate_select` | 只收「列表 + 数量」，没有 `who`（D25）；列表形状归各块 `parse.rs`（D26） |
| 随机原语 | `src/random.rs`：`DedupFn` / `enumerate_random` / `enumerate_random_weighted` | 纯枚举、不消费 PRNG；分支概率是 `Fraction`（D149 / D158） |
| 精确分数 | `src/prob.rs`：`Fraction` / `total` / `normalize` / `pick_index` | 分子 / 分母 `ExactNat128`；自动约分；分母 0 panic |
| 随机源 | `src/rng.rs`：`Rng` | SplitMix64；对外只有 `next_u128` / `next_below_u128`（拒绝采样，D160） |
| 统计原语 | `src/stats.rs`：`Counter` / `Seq<T>` | 普通值字段，区自持、对外只读（D181–D183） |
| 求解接口 | `src/rules.rs`：`GameRules<S>` / `GameResult<P>` / `ActionList` | 仅 feature `rules` 时编译（D24）；含 `BothLose`（D267） |

**Cargo feature**

| feature | 含义 |
|---|---|
| 默认（空） | 零外部依赖 |
| `rules` | 编译 `src/rules.rs`（求解接口） |
| `dedup` | 启用概率去重（只优化分支数，不改分布） |
| `opt-all` | 全部计算优化（当前 `= ["dedup"]`） |
| `dll` | 机制 dll 加载（`dep:libloading`）——`src/load.rs` 尚未实现，打开会编译失败 |

## 3. 公开入口

`src/lib.rs` 导出 `Area` / `SingleArea` / `EntityTable` / `ActionId` / `EntityId` / `Nat` / `enumerate_random` / `DedupFn` / `enumerate_select` / `SelectionSource`；其余模块按路径使用。

| 入口 | 签名要点 |
|---|---|
| `Nat` / `ExactNat` | `ZERO` / `MAX` / `const fn new` / `get`；饱和或精确的 `add/sub/mul`；除零 panic |
| `EntityTable` | `new` / `alloc(&mut self) -> EntityId` / `len` / `is_empty` |
| `Area` / `SingleArea` | `push` / `take_at`（swap_remove）/ `remove` / `as_slice`；`get` / `set` / `clear` |
| `SelectionSource<S>` | `len` / `is_empty` / `apply(&self, &S, usize) -> (S, Fraction)` |
| `enumerate_select` | `(state, list, count: Nat) -> Vec<(S, Fraction)>` |
| `enumerate_random` | `(state, list, repeatable, all_same, times, dedup) -> Vec<(S, Fraction)>` |
| `enumerate_random_weighted` | 增加 `weights: Option<&[Fraction]>` |
| `Fraction` | `new(num, den)`（分母 0 panic）/ `exact_add` / `exact_mul` / `exact_div` / `cmp_value` |
| `Rng` | `from_seed(u64)` / `next_u128()` / `next_below_u128(n)`（`n == 0` panic） |
| `Counter` / `Seq<T>` | 计数增 / 减 / 清零；序列 push / get / iter / as_slice |
| `GameRules<S>` | `type Player` + `to_move` / `terminal` / `actions` / `evaluate`（feature `rules`） |

**边界行为（写死）**

| 情形 | 结果 |
|---|---|
| `times == 0` / `list.len() == 0` | 空 `Vec` |
| `all_same == true` | 先选 1 项、其余次数都取它；结果条数 = `list.len()`（优先于下面判定） |
| `repeatable == false` 且 `times > list.len()` | 空 `Vec`（不 panic） |
| `count == 1`（选择） | `list.len()` 支、每支 `1/len`（精确分数） |
| `count > 1`（选择） | 空 `Vec`（D25 未拍板，不 panic） |
| 权重长度不等 / 权重之和为 0 | 空 `Vec`（不 panic） |
| 分数分母 0 / 除零 / `next_below_u128(0)` | panic（逻辑错误，D44） |

## 4. 不变量与禁止

> [!IMPORTANT]
> 引擎只有机制、没有语义：不认识卡牌 / 召唤物 / 支援 / 伤害 / 反应 / 费用 / 阶段。
> 没有 `Side`（D29 / D34）、没有区编号 / 区表 / 实体归属表（D42）。

- 默认零外部依赖；唯一例外是 `dll` feature 下的 `libloading`（当前 `load.rs` 未实现）。
- 概率一律精确：分支概率与去重权重都是 `Fraction`；每条分支概率之和 = 1；去重只合并等价分支、权重相加，Σ 不变。
- feature 开关只影响性能、不影响分布：`dedup` 关闭时去重参数被忽略，分支更多但分布一致。
- 枚举不消费 RNG：`enumerate_random` / `enumerate_select` 是纯函数；只有采样才用 `Rng`（D149）。
- 不新增数值类型 / 运算宏：统计模块明确不扩展 `Nat` 族口径（D181）。
- 无全局可变状态、无内部可变性（统计容器也是）。

## 5. 依据（规则书与 D 编号）

引擎是机制层，不读规则书；行为依据全部来自决策日志。

| 主题 | 依据 |
|---|---|
| 去重函数指针 + feature 开关 | D1 / D3 |
| 求解接口默认不编译 | D24 |
| 选择原语没有 who；列表归各自 `parse.rs` | D25 / D26 |
| 敌我不编号、两个具名实例、无 `Side` | D29 / D34 |
| `Nat` 族 / `Nat = Nat32` / 非默认宽度要登记 | D36 / D37 |
| 区 = 状态变量、无区号、无归属表 | D42 |
| 除零 panic | D44 |
| 随机分工（枚举纯函数、采样才用 RNG） | D149 / D150 / D151 |
| 精确分数 / 精确族 / 宏按类型分派 | D152 / D153 / D155 / D156 |
| 对外精确、全仓零 f64、随机源 `u128` | D158 / D159 / D160 |
| 统计原语 / 区自持 / 对外只读 | D181 / D182 / D183 |
| `GameResult::BothLose`（双负） | D267 / D268 |
| 边界行为表 | `分工计划.md` §4.2「边界行为（写死）」 |

## 6. 常见误用

> [!WARNING]
> 不要在 `engine` 里加游戏概念、`Side`、`AreaId`，也不要以为 `enumerate_select` 支持一次选多个（`count > 1` 返回空）。

- 以为去重会改变概率分布：只合并等价分支、Σ 不变。
- 以为 `enumerate_random` 会消耗随机数：它是纯函数。
- 用 `f64` / 64 位随机 / 饱和语义算概率：必须 `Fraction`（`ExactNat128`）与 `u128`。
- 想用 `EntityTable` 查实体在哪个区：查不到，也不该查（D42）。
- 默认以为 `rules` 模块存在：要 `--features rules`。
- 打开 `dll` feature：`load.rs` 未实现，会编译失败。

## 7. 测试

- 全部测试：`cargo test --offline -p gi-genius-invokation-engine`，当前 184 条（单元 + 3 个集成测试文件）。
- 代表用例（`文件::模块::测试名`）：

| 用例 | 覆盖点 |
|---|---|
| `engine/src/nat.rs::nat::tests::add_saturates_on_overflow` | 饱和族五个宽度 |
| `engine/src/nat.rs::nat::exact_nat_tests::exact_width_nat128::add_overflow_by_method_panics` | 精确族溢出 panic |
| `engine/src/prob.rs::prob::tests::normalize_gives_exact_proportions_summing_to_one` | 精确归一化 |
| `engine/src/random.rs::random::tests::none_weights_is_bit_identical_to_plain_enumerate_random` | 加权与等概率一致 |
| `engine/src/random.rs::random::tests::dedup_fn_is_ignored_without_feature` | dedup feature 关闭分布不变 |
| `engine/src/rng.rs::rng::tests::next_u64_matches_splitmix64_reference_vectors` | 锁死 PRNG 算法 |
| `engine/tests/entity_area.rs::alloc_keeps_growing_and_never_reuses` | 实体号单调不复用 |
| `engine/tests/select.rs::count_two_is_empty_and_does_not_panic` | 多选未拍板时返回空 |

> [!NOTE]
> `tools/check_*.py` 只扫 definitions 等上层 crate，不扫 engine（§8.3）。

## 8. 待接入与待实测

| 编号 | 事项 |
|---|---|
| #5 | 引擎 `DedupFn` 无上下文（当前折叠是 definitions 侧后置合并，D87） |
| #13 | `GameRules::evaluate` 返回无符号 `ExactNat128`；求解器若有负分局面需另立精确有符号类型 |
| #14 | 浮点只允许出现在核心 crates 之外；`Fraction::to_f64` 已删除 |
| #43 | `GameRules::to_move` / `actions` / `evaluate` 仍是占位 |
| #44 | `definitions` 的 `rules` feature 是否进 CI——待确认（`ci.yml` 已用 workspace features 覆盖） |
| 无编号 | `dll` feature 的 `src/load.rs` 不存在，打开即编译失败（D226 记录、CI 注释明确不开） |

---

最后核对：2026-10-19（代码：`new/crates/engine/src/lib.rs:pub mod`）
