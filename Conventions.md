# 设计约定速查

> 中文 · [[Conventions-EN|English]]

*本页范围：写代码前必须对一遍的硬约定；每条给要求、为什么、落点、反例与依据。*

---

## 1. 类型定身份：零大小类型 + 指针身份

**要求**

- 标签 = 一个零大小类型 + 一个文件（D54）；标签不是枚举常量、不是字符串、不是数字。
- 标签的运行期身份 = 指向它唯一一份静态数据的指针（D57 / D58）；标签文件里的 `data()` 只返回引用，不写字面量。
- 状态 / 反应的身份比较一律用 `identity_address()`（指向定义数据的 `*const ()`），比较用 `std::ptr::eq` / `std::ptr::addr_eq`（D199 / D200 / D202）。
- 除卡牌 id 这类必须留数字的以外，一切 id 编译后消失（D41）：不引入 `TypeId`、字符串键、数字编号。

**落点**

| 内容 | 位置 |
|---|---|
| 标签类型 + `data()` | `definitions/src/tags/action_card/support/location.rs` |
| 标签数据唯一一份 | `definitions/src/generated/mod.rs` 的 `TAGS`（一个标签一个字段） |
| 状态身份 | `definitions/src/status/def.rs`、`status/state.rs` 的 `identity_address()` |
| 反应身份 | `definitions/src/reactions/mod.rs`（`ReactionIdentity::identity_address()`） |

> [!WARNING]
> 零大小静态实例的地址可能相同，直接对 ZST 做 `ptr::addr_eq` / `ptr::eq` 会把不同身份判成同一个（D200 实测）。
> 身份必须落到「定义数据」的地址。

## 2. 数据只一份

**要求**

- 每个标签恰好一份静态数据；访问一律字段访问（`TAGS.location.name`），不建数组 / 下标表 / 名字→下标映射 / `HashMap`（D64 / D67）。
- 标签文件里不许出现名字字符串字面量，只引用生成数据（D64 的校验测试盯这一点）。
- 同一份格式只允许一个定义处：`CostComponent` 归骰子模块、其它地方只再导出（D161）；源码嵌入宏与类型归 `definitions`、只有汇总表跟 crate 走（D242）。

> [!TIP]
> 需要「方便访问」时，先问：这份数据是不是已经有唯一的一份？有就从那一份走，别再抄。

## 3. 纯函数 + `Option` / `Result`

**要求**

- 对外入口一律纯函数：吃 `&DefState`、返回新 `DefState`（需要时带待执行 / 分支 + 精确概率）；失败返回 `Err` 或 `None`。
- 入参一个字节都不能改；内部可以先 `clone` 再改，那份克隆就是返回值。
- `&mut` 只允许出现在执行器内部（如 `flow::pending::execute_pending` 调各区的 `execute_*`），对外仍保持纯函数形状。
- 多分支用 `Vec<(DefState, Fraction)>`，不采样、不合并概率。

> [!IMPORTANT]
> 选型说明见 `definitions/src/state/flows/mod.rs`：搜索必须能分叉、插入式结算要能「不执行也返回」、回滚 / 对照 / 单测都要求入参不变。

## 4. 零浮点

**要求**

- `crates/` 下不出现 `f64`（D159；`grep -r "f64" new/crates` 应为 0 命中）。
- 概率 / 权重 / 概率质量一律 `Fraction`（分子 / 分母 `ExactNat128`；D152 / D153 / D158）。
- 随机源对外只给 128 位整数：`Rng::next_u128` / `Rng::next_below_u128`（D160）。
- 观测点展开成「确定分支 + 精确概率」，不采样（D190）。

> [!NOTE]
> 只有将来对外展示 / 求解器边界才允许一次性转浮点，且不在核心 crate 内（留空 #14）。

## 5. Nat 与 ExactNat

| 要求 | 说明 | 依据 |
|---|---|---|
| 业务数值默认 `Nat` = `Nat32`（饱和） | 别的宽度（`Nat8/16/64/128`）只有特意设计才用，且必须登记到 `不入库/nat-宽度统计.md` | D37 |
| 概率相关用 `ExactNat` = `ExactNat128`（精确） | 加 / 减 / 乘上溢或下溢都 panic | D153 / D156 |
| 算术宏两族共用 | `nadd!` / `nsub!` / `nmul!` / `ndiv!`，语义由类型决定 | D155 |
| 禁止裸整型与手写裸 `+ - * /` | `definitions` / `cards` 有 `#![deny(clippy::arithmetic_side_effects)]`，另有三个扫描脚本 | §8.3 |

> [!WARNING]
> 反例：`let hp: u32 = 10;`、`let n = 2 + 3;`、用饱和 `Nat` 算概率、随便引入 `Nat64` 而不登记。

## 6. 饱和运算

**要求**

- 饱和族：加 / 减 / 乘饱和，溢出停 `MAX`、减法到 `ZERO` 停，不 panic（溢出是正常业务）。
- 除法是唯一会崩的运算：除数为 0 → panic（D44；`Div` 与 `ndiv!` 一致，debug / release 相同）。
- 不提供 `div_or_zero` / `saturating_div` 之类变体（D44）。

**落点**：`engine/src/nat.rs` 的 `saturating_add/sub/mul`、`Div` 与四个宏；`Fraction::new` 分母 0 → panic。

> [!WARNING]
> 不要依赖「溢出会 panic」发现业务问题，也不要用 `max/min` 手动兜底代替饱和语义。

## 7. 一步（Step）是原子单位

**要求**

- 一步 = 一次可观察效果内的全部动作（含多目标 / 多实例 / 逐张处理 / Repeat），按书写顺序执行（D204 / D207 / D208 / D209）。
- 步内禁止插入任何外来结算（触发 / 其它效果 / 子结算都不行）。
- 触发与待执行只在步末统一派发 / 执行；`timeline::Resolution::insert` 只能用在步与步之间。
- 一步同时是显示单位和不可中断的原子结算单位。

**落点**：`definitions/src/keywords/step.rs`、`keywords/mod.rs` 的硬约束、`flow/skill_use.rs` 的步末 flush。

> [!IMPORTANT]
> 反例：在关键字函数内部直接执行 pending / 插入子结算（破坏原子性）；把「一步」理解成「一个动作」。

## 8. 效果 = 执行函数指针

**要求**

- 触发登记项 = 时机键 + `owner` + `source_kind` + `entry` + 条件函数指针 + 执行函数指针。
- 注册表是普通值（每侧一个实例、放在状态字段里），没有全局单例；不用 `TypeId`、不用字符串键（D185）。
- `dispatch` 只做时机 / 条件匹配与排序，不执行效果（D186）；执行归调用方。
- 同一张卡多实例：全部登记进同一张表，用 `owner` 在效果函数内部做实例过滤。

**落点**：`definitions/src/timeline/trigger.rs`、`timeline/mod.rs`（`dispatch` / `resolve`）；顺序常量唯一来源 `rules/ops/order.rs`。

> [!WARNING]
> 不要登记闭包 / trait object / 效果数据 enum；不要在 `dispatch` 里顺手执行效果；不要每个实例建一张注册表。

## 9. 记录 API

**要求**

- 统一记录器在 `definitions/src/records/`：`Record<T> { step: Nat, content: T }`、`Recorder<T>::push / entries / step_entries / render`。
- 记录器不预设种类 / 字段；显示由内容类型实现 `ShowRecord` 自己定义（D224）。
- 每个模块的记录内容类型单独一个文件（D225）：`keywords/record.rs`、`damage_chain/record.rs`、`zones/record.rs`、`flow/record.rs` …；`push` 调用留在业务处。
- feature `records` 默认开启；关掉时 `Recorder` 是零大小类型、`push` 空操作，结算结果不变。

**入口**：带 `_recorded` 后缀的入口（如 `flow::recorded::use_skill_me_recorded`）。

> [!WARNING]
> 不要在 `records` 里定义业务枚举 / 固定字段；不要各模块自造平行记录格式或直接 `println!`。

## 10. 敌我不编号；区是变量

**要求**

- 敌我 = 同一套结构的两个具名实例（`me` / `opp`）；一切「对某一方」的入口成对出现（`xxx_me` / `xxx_opp`），共用一份实现。
- 不传 `Side`、不用 `[T; 2]` + 下标、不用 0/1 编码。
- 区 = 状态里的字段：没有区号、没有区表、引擎不记录「实体属于哪个区」；容器只有 `Area` / `SingleArea` 两种类型。

**落点**：`definitions/src/state/def_state.rs`、`state/player.rs`；`engine/src/area.rs` / `entity.rs`。

> [!WARNING]
> 不要在 `definitions` 里新造 `Side` 枚举到处传，也不要用 `players[0]` / `players[1]` 区分敌我。

## 11. 结算顺序与插入

**要求**

- 同一时机内的顺序以工作区根 `结算顺序.md` 为唯一权威（暂定）；顺序常量只有 `rules/ops/order.rs` 一份。
- 结算是插入式不是栈：帧 + `cursor`，子结算做完回到插入点继续；插入不重排父结算（D196）。

**落点**：`definitions/src/timeline/mod.rs`、`timeline/suspend.rs`、`rules/ops/order.rs`。

> [!WARNING]
> 不要在别处再写一份「角色牌 → … → 支援牌」的顺序表，不要用 LIFO 栈实现触发队列。

## 12. 相关页面

| 页面 | 内容 |
|---|---|
| [[Architecture]] | 依赖方向、数据流、已知文档偏差 |
| [[Crate-Engine]] | 数值 / 分数 / 随机原语 |
| [[定义层-Keywords]] | 一步与关键字函数 |
| [[定义层-Timeline]] | 触发注册与插入式结算 |
| [[定义层-Records]] | 记录器实现 |

---

最后核对：2026-10-19（代码：`new/crates/definitions/src/keywords/step.rs:Step`）
