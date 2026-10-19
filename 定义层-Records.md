# 定义层-Records

## ① 一句话职责

统一的**记录 API**：极薄的泛型容器「属于哪一步 + 任意内容」，内容类型与显示由各模块自己定义；feature `records` 关闭时零大小、push 空操作，不影响结算。

## ② 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| `Record<T>` | `crates/definitions/src/records/mod.rs` | 一条记录：`step: Nat` + `content: T`；`Record::new`。 |
| `Recorder<T>` | 同上 | 唯一写入入口 `push(step, content)`；只读遍历 `entries()`；`clear` / `len` / `is_empty` / `step_entries(step)`。 |
| `ShowRecord` | 同上 | 内容类型自己实现 `fn show(&self, out: &mut String)`；记录器不预设种类 / 字段，不定义显示格式。 |
| feature `records` | `crates/definitions/Cargo.toml` | 默认开启；关闭时 `Recorder<T>` 是零大小类型、`push` 丢弃内容、`entries` 恒空。 |

各模块的内容类型（每个模块自己定义、显示自己实现；D225 内容类型单独一个文件）：

| 模块 | 文件 | 内容类型（示例） |
|---|---|---|
| 关键字 | `keywords/record.rs` | `KeywordRecord`（执行了哪个关键字 / 入参 / 结果） |
| 伤害链 | `families/character/damage_chain/record.rs` | `DamageChainRecord`（Hit / Increase / Mastery / Shield / Reduction / ToHp / Reaction …） |
| 流程 | `flow/record.rs` | `FlowRecord` |
| 角色区 / 出战状态 / 装备栏 | `families/character/zones/record.rs` | `CharacterZoneRecord` |
| 召唤物区 | `families/summon/zones/record.rs` | `SummonZoneRecord` |
| 支援区 / 手牌卡状态 / 当前费用 | `families/action_card/areas/record.rs` | `SupportRecord` / `HandCardStateRecord` / `CostRecord` |
| 牌库 / 手牌 | `families/action_card/zones/{pile,hand}/record.rs` | `PileRecord` / `HandRecord` |

> 口径（D221–D225）：`Record<T>` 只回答「属于哪一步 + 任意内容」；内容类型由使用方定义；显示由内容类型实现 `ShowRecord`；记录器本身**不含业务逻辑**，只存 + 按步读。**记录只写观测、不改结算**。

## ③ 公开入口

```rust
// records/mod.rs
pub struct Record<T> { pub step: Nat, pub content: T }
impl<T> Record<T> { pub const fn new(step: Nat, content: T) -> Record<T>; }

pub trait ShowRecord {
    fn show(&self, out: &mut String);
}

#[cfg(feature = "records")]
pub struct Recorder<T> { /* entries: Vec<Record<T>> */ }
#[cfg(not(feature = "records"))]
pub struct Recorder<T> { /* PhantomData<T>（零大小） */ }

impl<T> Recorder<T> {
    pub const fn new() -> Recorder<T>;
    pub fn push(&mut self, step: Nat, content: T);   // 关闭时空操作
    pub fn entries(&self) -> &[Record<T>];           // 关闭时恒空
    pub fn clear(&mut self);
    pub fn len(&self) -> Nat;
    pub fn is_empty(&self) -> bool;
    pub fn step_entries(&self, step: Nat) -> impl Iterator<Item = &T> + '_;
}
impl<T> Default for Recorder<T>;                     // = new()
```

使用形状（各模块自己的 `record.rs` 里也会有 `type XRecorder = Recorder<XRecord>` 与 `*_recorded` 入口）：

```rust
let mut recorder: FlowRecorder = Recorder::new();
recorder.push(step, FlowRecord::/* ... */);
for record in recorder.entries() {
    let mut line = String::new();
    record.content.show(&mut line);
    // 打印 / 回放 / 对照
}
```

## ④ 不变量与禁止事项

- **步号由写入方给**：记录器不推断当前步；同一动作的多条内容可以同 step（如伤害链各阶段被外层重盖成同一结算步）。
- **内容类型归模块自己**：不要在 `records` 里加「记录种类大枚举」或统一字段；不同模块的内容可以完全不同。
- **显示归内容类型**：不要在记录器里写格式化 / 中文文案；`ShowRecord::show` 是唯一显示入口。
- **记录不改变结算**：记录器无业务逻辑；关闭 feature 时不允许留下“只有开记录才发生”的行为。
- **只读**：`entries()` 返回只读切片；写入只能 `push`；清空只能 `clear`。
- 关闭 feature 时不得构造内容：模块内的记录点用 `#[cfg(feature = "records")]` 包住 `push`，关闭时**不构造**内容（零开销）。
- 记录器不参与局面等价：各状态 / 区不把 `Recorder` 放进 `PartialEq` 比较（与统计同口径）。

## ⑤ 与规则书 / D 编号的对应

- D221：插入式结算回放的记录需求（「结算到哪一步」可回放 / 可对照）；
- D223 / D224：记录 API 极薄 —— 只提供「属于哪一步 + 任意内容」，内容类型与显示自己定义；
- D225：**内容类型单独一个文件**（上表各模块的 `record.rs`）；
- D190 / D191：观测展开与临时展开的记录语义（随机效果的分支 / 概率可记录，但不写回状态）；
- D187：统计与记录是两条线：统计是计数（`stats` feature），记录是「哪一步发生了什么」（`records` feature）。

## ⑥ 常见误用

1. 在 `records/mod.rs` 里加 `enum RecordKind` —— 违反「内容类型由模块自己定」；不同模块无法共用大枚举。
2. 在内容类型之外写中文格式化 —— `ShowRecord` 才是显示入口，避免两套格式。
3. 用记录结果反推 / 改写结算 —— 记录只写观测；结算必须走既有纯函数。
4. 关闭 feature 时在 `push` 参数里构造大对象 —— 应把构造放进 `#[cfg(feature = "records")]` 内，保证零开销。
5. 把记录器放进状态 `PartialEq/Eq` —— 会因记录差异破坏局面等价。

## ⑦ 测试在哪

- `records/mod.rs`：`records_keep_push_order_and_step_numbers`、`display_is_defined_by_content_types`、`entries_are_read_only_and_clear_empties_the_container`、`empty_recorder_renders_nothing_and_records_belong_to_explicit_steps`；
- 各模块 `record.rs` 自带（如伤害链 / 关键字 / 角色区 / 召唤物区 / 支援区 / 牌库 / 手牌 / 流程的记录测试）；关闭 feature 时记录器是零大小类型、push 为空操作（各模块测试按 feature 门控）。

## ⑧ 待接入 / 待实测

- `留空.md#56`：trace / record 路径不结算反应（轨迹类型没有反应条目），与 `execute_step_me` 不一致 -> 待接入；
- `记录器本身无规则语义`：没有专属 `留空` 条目；各模块「记录哪些动作」的覆盖范围随区块接线扩展（见 [[定义层-Timeline]] 与各区块文档）。
