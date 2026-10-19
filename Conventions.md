# 设计约定速查

> 这一页是**硬约定**：写代码前先对一遍。每条给「要求 / 为什么 / 落点 / 反例」，依据标 D 编号或代码路径。
> 违反不会总被编译器抓住，但会被评审、扫描脚本（`tools/check_*.py`）或回归测试抓住。

## 1. 类型定身份：零大小类型 + 指针身份

**要求**

- **标签 = 一个零大小类型 + 一个文件**（D54）。标签不是枚举常量、不是字符串、不是数字。
- 标签的**运行期身份 = 指向它唯一一份静态数据的指针**（D57 / D58）；标签文件里的 `data()` 只返回引用，不写字面量。
- 状态 / 反应的**身份比较**一律用 `identity_address()`（指向定义数据的 `*const ()`），比较用 `std::ptr::eq(...)` / `std::ptr::addr_eq(...)`（D199 / D200 / D202）。
- 除卡牌 id 这类必须留数字的之外，**一切 id 编译后消失**（D41）：不引入 `TypeId`、字符串键、数字编号。

**为什么**

- 标签是「类型系统里的身份」：编译后完全消失、零内存；需要名字 / 描述时才去那份**唯一**的静态数据取。
- **ZST 的地址不可靠**：不同零大小静态实例的地址可能相同 —— 直接对 ZST 做 `ptr::addr_eq` / `ptr::eq` 会把不同身份判成同一个（D200 实测）。所以身份必须落到「定义数据」的地址。

**落点**

- 标签文件：`definitions/src/tags/action_card/support/location.rs`（类型 + `data()`）。
- 标签数据唯一一份：`definitions/src/generated/mod.rs` 的 `TAGS`（build.rs 生成，一个标签一个字段）。
- 状态身份：`definitions/src/status/def.rs`、`status/state.rs` 的 `identity_address()`。
- 反应身份：`definitions/src/reactions/mod.rs`（`ReactionIdentity::identity_address()`）。
- 比较工具：`std::ptr::addr_eq`（只比数据地址，不比 vtable，D199）。

**反例**

- `assert_eq!(size_of::<&Location>(), 0)` 之后又用 `&Location` 的地址当身份。
- 给标签再建一个「总枚举」或 `TagId(Nat)`（D54 明确没有）。
- 用 `format!("{:?}", ty)`、类型名字符串或 `TypeId` 当注册键。

## 2. 数据只一份

**要求**

- 每个标签**恰好一份**静态数据；访问一律**字段访问**（`TAGS.location.name`），不建数组 / 下标表 / 名字→下标映射 / `HashMap`（D64 / D67）。
- 标签文件里**不许**出现名字字符串字面量，只 `pub use` / 引用生成数据（D64 的校验测试盯这一点）。
- 同一份格式只允许一个定义处：`CostComponent` 由骰子模块承载、其它地方只再导出（D161）；源码嵌入宏与类型是 `definitions` 的通用定义、只有汇总表 `SOURCE_FILES` 跟 crate 走（D242）。

**为什么**

- 第二份 = 必然不同步；也会让「按指针比较身份」失效（两份数据两个地址）。

**落点**

- `generated/mod.rs`：`TAGS` 字段 + 访问器；`tags/**/mod.rs`：只给类型 + `data()`。
- `resources/dice/mod.rs` 的 `CostComponent`；`families/action_card/` 只再导出。
- `definitions/src/source/mod.rs`（宏 / `SourceFile` / 依赖解析）与 `cards/src/source/mod.rs`（卡牌 `SOURCE_FILES` 清单）。

**反例**

- 在标签文件里写 `const NAME: &str = "场地";`。
- 为「方便」再抄一份卡牌名字表 / 关键字表 / 标签表。
- 同一个类型定义两份（如 `CostComponent` 在 cost 块再定义一次）。

## 3. 纯函数 + `Option` / `Result`

**要求**

- 对外入口一律**纯函数**：吃 `&DefState`、返回**新 `DefState`**（需要时带待执行 / 分支 + 精确概率）；失败返回 `Err(...)` 或 `None`。
- **入参一个字节都不能改**；内部可以先 `clone` 再改 —— 那份克隆就是返回值。
- `&mut` 只允许出现在**执行器**内部（如 `flow::pending::execute_pending` 调各区的 `execute_*`），对外仍保持纯函数形状。
- 多分支用 `Vec<(DefState, Fraction)>`，不采样、不合并概率（折叠由调用方显式做）。

**为什么**

- 搜索必须能分叉；插入式结算要能「不执行也返回」；回滚 / 对照 / 单测都要求入参不变（见 `definitions/src/state/flows/mod.rs` 的「为什么是纯函数」）。

**落点**

- `definitions/src/state/flows/mod.rs`：所有流程的选型说明。
- `definitions/src/flow/mod.rs`：入口签名（`Result<...Outcome, ...Error>`）。
- 各区：`HandState::with_*` / `DicePool::pay` 等（返回新值 / `Option`）。

**反例**

- `fn draw(st: &mut DefState)` 直接改调用方的状态。
- 出错时返回「默认状态」而不是 `Err`；用 `bool` 吞掉错误原因。
- 在入口里直接执行 pending（应该把待执行交回调用方）。

## 4. 零 f64

**要求**

- `crates/` 下**不出现 `f64`**（D159；可用 `grep -r "f64" new/crates` 验证 = 0 命中）。
- 概率 / 权重 / 概率质量一律 `Fraction`（分子 / 分母 `ExactNat128`；D152 / D153 / D158）。
- 随机源对外只给 128 位整数：`Rng::next_u128` / `Rng::next_below_u128`（D160）。
- 观测点展开成「确定分支 + 精确概率」，**不采样**（D190）。
- 只有将来**对外展示 / 求解器边界**才允许一次性转浮点，且不在核心 crate 内（留空 #14）。

**落点**

- `engine/src/prob.rs`（`Fraction` / `total` / `normalize` / `pick_index`）。
- `engine/src/rng.rs`（SplitMix64，对外 `u128`）。
- 骰池 / 抽牌 / 反应 / 流程的分支：`Fraction` 精确相加（`flow::fold_states` 折叠回）。

**反例**

- `let p = 1.0 / n as f64;` 或从外部拿回 `f64` 再传进 engine。
- 用 `[0,1)` 浮点随机数落一单。
- 在 `definitions` 里写 `f64::EPSILON` 比较概率。

## 5. Nat / ExactNat

**要求**

- **业务数值默认 `Nat` = `Nat32`（饱和）**；别的宽度（`Nat8/16/64/128`）只有「特意设计」才用，且必须登记到 git 外的 `不入库/nat-宽度统计.md`（D37）。
- **概率相关数值用 `ExactNat` = `ExactNat128`（精确）**：加 / 减 / 乘上溢或下溢都 **panic**（D153 / D156）。
- 算术宏**两族共用**：`nadd!` / `nsub!` / `nmul!` / `ndiv!`，语义由**类型**决定（D155）。
- `definitions` / `cards` 禁止裸整型与手写裸 `+ - * /`（§8.3）：`#![deny(clippy::arithmetic_side_effects)]` + 三个源文本扫描脚本。`definitions/src/base/` 是**裸整型扫描**白名单（id 新类型声明所在目录；裸算术仍禁止）。

**落点**

- `engine/src/nat.rs`：两族 + `NatArith` 分派 + 四个宏。
- `definitions/src/lib.rs`、`cards/src/lib.rs` 的 crate 级 `deny`。
- `new/tools/check_bare_int.py` / `check_nat_width.py` / `check_no_index.py`（只提示、退出码 0）。

**反例**

- `let hp: u32 = 10;`、`let n = 2 + 3;`（应 `nadd!`）。
- 用饱和 `Nat` 算概率（溢出静默失真）或反之用 `ExactNat` 算业务血量（意外溢出会 panic）。
- 随便引入 `Nat64` 而不登记。

## 6. 饱和运算

**要求**

- 饱和族：加 / 减 / 乘**饱和** —— 溢出停 `MAX`、减法到 `ZERO` 停，**不 panic**（溢出是正常业务）。
- **除法是唯一会崩的运算**：除数为 0 → panic（D44；`Div` 与 `ndiv!` 一致，debug / release 相同）。
- 不提供 `div_or_zero` / `saturating_div` 之类变体（D44：避免两套口径）。

**落点**

- `engine/src/nat.rs`：`saturating_add/sub/mul`、`Div`、四个宏。
- 分数 `Fraction::new` 分母 0 → panic；`stable` 边界行为见 [[Crate-Engine]]。

**反例**

- 依赖「溢出会 panic」来发现业务问题。
- 用 `.max(ZERO).min(MAX)` 手动兜底代替饱和运算。
- 把除零当业务分支（先判 `== Nat::ZERO` 再调用）。

## 7. 一步（Step）是原子单位（D204）

**要求**

- **一步 = 一次可观察效果内的全部动作**（含多目标 / 多实例 / 逐张处理 / Repeat），按书写顺序执行（D204 / D207 / D208 / D209）。
- **步内禁止插入**任何外来结算（触发 / 其它效果 / 子结算都不行）；反应判定在步内，**反应效果在步边界插入执行**。
- 触发与其它待执行**只在步末统一派发 / 执行**；`timeline::Resolution::insert` 只能用在**步与步之间**。
- 一步同时是**显示单位**和**不可中断的原子结算单位**。

**落点**

- `definitions/src/keywords/step.rs`（`Step` / `execute_step_me` / `execute_step_opp` / `execute_steps_*`）。
- `definitions/src/keywords/mod.rs` 的「硬约束」；`definitions/src/flow/skill_use.rs` 的步末 flush。

**反例**

- 在关键字函数内部直接执行 pending / 插入子结算（破坏原子性）。
- 为了「顺序正确」把两个效果塞进一步（该拆步的必须拆）。
- 把一步当成「一个动作」理解（一步可以含很多动作）。

## 8. 效果 = 执行函数指针（D185 / D186）

**要求**

- 触发登记项 = 时机键 `timing`（牌族 / 类型自己定义）+ `owner` + `source_kind` + `entry` + **条件函数指针** + **执行函数指针**。
- 注册表是**普通值**（每侧一个实例、放在状态字段里），**没有全局单例**；不用 `TypeId`、不用字符串键（D185）。
- `dispatch` 只做「时机 + 条件」匹配与排序，**不执行**效果（D186）；执行归调用方。
- 同一张卡多实例：全部登记进同一张表，用 `owner` 在**效果函数内部**做实例过滤。

**落点**

- `definitions/src/timeline/trigger.rs`（`Trigger` / `TriggerRegistry` / `Condition` / `Effect`）。
- `definitions/src/timeline/mod.rs`（`dispatch` / `resolve` / 结算顺序）。
- 排序常量唯一来源：`definitions/src/rules/ops/order.rs`。

**反例**

- 注册闭包 / trait object / 效果 enum 数据（D186 明确只登记函数指针）。
- 在 `dispatch` 里顺手执行效果。
- 每个实例建一张注册表（状态会变重；应共享家族表 + `owner` 过滤）。

## 9. 记录 API（D222–D225）

**要求**

- 统一记录器在 `definitions/src/records/`：`Record<T> { step: Nat, content: T }`、`Recorder<T>::push / entries / step_entries / render`。
- 记录器**不预设种类 / 字段**；显示由内容类型实现 `ShowRecord` 自己定义（D224）。
- 每个模块的**记录内容类型单独一个文件**（D225）：`keywords/record.rs`、`damage_chain/record.rs`、`zones/record.rs`、`flow/record.rs` …；`push` 调用留在业务处（谁干活谁记录）。
- feature `records` 默认开启；关掉时 `Recorder` 是零大小类型、`push` 空操作，**结算结果不变**。

**落点**

- `definitions/src/records/mod.rs`；各模块的 `record.rs`；带 `_recorded` 后缀的入口（如 `flow::recorded::use_skill_me_recorded`）。

**反例**

- 在 `records` 里定义业务枚举 / 固定字段（应该是泛型内容类型）。
- 各模块自造一套平行记录格式 / 直接 `println!`。
- 关掉 feature 后记录影响结算（必须完全无影响）。

## 10. 敌我不编号；区是变量（D29 / D34 / D42）

**要求**

- 敌我 = 同一套结构的**两个具名实例**（`me` / `opp`）；一切「对某一方」的入口**成对**出现（`xxx_me` / `xxx_opp`），共用一份实现；**不传 `Side`**、不用 `[T; 2]` + 下标、不用 0/1 编码。
- **区 = 状态里的字段**：没有区号、没有区表、引擎不记录「实体属于哪个区」；容器只有「多实体 `Area` / 单实体 `SingleArea`」两种类型。

**落点**

- `definitions/src/state/def_state.rs`、`state/player.rs`；`engine/src/area.rs` / `entity.rs`。

**反例**

- 在 `definitions` 里新造一个 `Side` 枚举到处传。
- 用 `players[0]` / `players[1]` 区分敌我。
- 让引擎提供 `area_of(entity)` 或区编号。

## 11. 结算顺序与插入（D196 / D197）

**要求**

- 同一时机内的顺序以工作区根 `结算顺序.md` 为**唯一权威**（暂定）；顺序常量只有 `rules/ops/order.rs` 一份。
- 结算是**插入式**不是栈：帧 + `cursor`，子结算做完回到插入点继续；插入不重排父结算（D196）。

**落点**

- `definitions/src/timeline/mod.rs`、`timeline/suspend.rs`；`definitions/src/rules/ops/order.rs`。

**反例**

- 在别处再写一份「角色牌 → … → 支援牌」的顺序表。
- 用 LIFO 栈实现触发队列。
- 在步内插入（先违反 D204）。

## 12. 相关页面

- 规则 / 决策依据：[[Architecture]] §6「已知文档偏差」；工作区根 `RULES.md` §三（依据优先级）
- 引擎原语：[[Crate-Engine]]；关键字与一步：[[定义层-Keywords]]；调度：[[定义层-Timeline]]；记录：[[定义层-Records]]
