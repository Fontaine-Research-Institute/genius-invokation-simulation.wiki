# 定义层-Timeline

## ① 一句话职责

通用**触发 / 事件调度机制**：不认识任何具体时机，只提供「时机键 + 条件函数指针 + 效果函数指针」的注册表、按结算顺序的有序派发，以及插入式结算的帧 / 中断 / 恢复；本层**只派发、不执行**（D185 / D186 / D194 / D196）。

## ② 关键概念与类型

| 概念 | 文件 | 说明 |
|---|---|---|
| `Event` | `crates/definitions/src/timeline/event.rs` | 纯数据事件（谁 / 目标 / 数值 / 元素 / 来源）；不解释语义。 |
| `Trigger<K, E = Effect>` | `timeline/trigger.rs` | 一条登记项：时机键 `K`、`owner: EntityId`、`source_kind: EffectSource`（结算顺序第 2 条）、`entry: Nat`（第 3 条）、`condition: fn(&Event) -> bool`、`effect: E`（执行函数指针）。`new` 条件恒真，`with_condition` 带条件。 |
| `TriggerRegistry<K, E>` | 同上 | 普通值（不是全局单例）：`new` / `entries` / `len` / `is_empty` / `register` / `register_all` / `clear`。 |
| `dispatch` / `resolve` | `timeline/dispatch.rs` | `dispatch` 单侧派发：筛「时机 + 条件」-> 按 `EffectSource` -> `entry` -> 稳定登记顺序排序；`resolve` 双方派发：当前牌手注册表在前。返回 `Vec<Pending<E>>`，不执行。 |
| `Pending<'a, E>` / `Queued<E>` | `dispatch.rs` / `suspend.rs` | 待执行 = 效果函数指针 + 事件 + owner / source_kind / entry；`Pending` 借事件，`into_queued` 变 owned。 |
| `Frame<E>` / `Resolution<E>` | `timeline/suspend.rs` | 结算帧 = 待执行步骤 + `cursor`；`Resolution` 是帧列表（插入式子结算）：`insert` 插子结算、`next_step` 逐条取、`discard` 丢弃（确实被击倒）、`snapshot` 只读导出。**不是 LIFO 触发栈**（D196）。 |

时机键由**需要的区块自己定义**（如 `CharacterZoneTiming` / `SummonTiming` / `SupportTiming` / 阶段广播枚举）；timeline 不提供任何具体时机枚举。

## ③ 公开入口

```rust
pub type Condition = fn(&Event) -> bool;
pub const ALWAYS: Condition;
pub type Effect = fn(&Event);
impl<K, E> Trigger<K, E> {
    pub const fn new(timing: K, owner: EntityId, source_kind: EffectSource, entry: Nat, effect: E) -> Trigger<K, E>;
    pub const fn with_condition(/* 同上 + condition: Condition */) -> Trigger<K, E>;
    pub fn applies(&self, timing: K, event: &Event) -> bool;
}
impl<K, E> TriggerRegistry<K, E> {
    pub const fn new() -> Self;
    pub fn entries(&self) -> &[Trigger<K, E>];
    pub fn register(&mut self, trigger: Trigger<K, E>);
    pub fn register_all(&mut self, triggers: &[Trigger<K, E>]);
}

pub fn dispatch<'e, K, E>(registry: &TriggerRegistry<K, E>, timing: K, event: &'e Event)
    -> Vec<Pending<'e, E>>;
pub fn resolve<'e, K, E>(current: &TriggerRegistry<K, E>, other: &TriggerRegistry<K, E>,
                         timing: K, event: &'e Event) -> Vec<Pending<'e, E>>;

impl<E> Frame<E> { /* len / cursor / remaining / take_step / is_finished */ }
impl<E> Resolution<E> {
    pub fn new(steps: Vec<Queued<E>>) -> Resolution<E>;
    pub fn empty() -> Resolution<E>;
    pub fn insert(&mut self, steps: Vec<Queued<E>>);
    pub fn next_step(&mut self) -> Option<Queued<E>>;
    pub fn discard(self);
    pub fn snapshot(&self) -> ResolutionSnapshot;
}
```

## ④ 不变量与禁止事项

- **派发不执行效果**：`dispatch` / `resolve` 只产出有序列表；执行由注册方 / 调用方做（D186）。
- **不用 TypeId / 字符串时机键 / 全局单例**：时机键是区块定义的 `Copy` 值，注册表是普通字段（D185）。
- 顺序常量只在 `rules::ops::order` 一份：当前牌手优先 -> `EffectSource` -> `entry` -> 稳定登记顺序；timeline 不另存顺序表。
- 插入式结算**不重排原帧步骤**：子结算执行完回到插入点 `cursor` 继续（D194 / D196）。
- 中断 = 保留帧与 cursor；确实被击倒 = 丢弃帧；不要用「后进先出栈」模拟（会改变已排好的顺序）。
- 条件只吃事件（`fn(&Event) -> bool`）；实例级过滤放效果函数里（用 `Pending::owner`），不要给条件加 owner 参数（D186）。

## ⑤ 与规则书 / D 编号的对应

- 规则书·其他规则 结算顺序：① 当前牌手先 -> `resolve`；② 角色牌 → 角色装备和状态 → 阵营出战状态 → 召唤物 → 支援牌 -> `EffectSource`；③ 同来源按进场先后 -> `entry`；完全同序稳定排序；
- D185：时机键由对应 families/types 定义，区块主动派发；
- D186：登记执行函数指针，不登记效果数据；派发不执行；
- D194 / D196：插入式结算（新帧），中断 / 恢复 / 丢弃，debug 快照；权威文档 `结算顺序.md` §二 / §五；
- D258（技术债）：通用 `Resolution` 与反应专用帧类型并存（见 ⑧）。

## ⑥ 常见误用

1. 以为 `dispatch` 会执行效果 —— 它只返回函数指针列表；忘了执行 = 效果不生效。
2. 给条件闭包捕获状态 —— `Condition` 是函数指针，闭包捕获不了；实例过滤放效果函数。
3. 用「触发器栈」实现插入式结算 —— 应使用 `Resolution::insert` 新帧；LIFO 会改变原结算顺序。
4. 把时机键做成字符串 / `TypeId` 以便跨模块共用 —— 由区块定义具体类型；通用层只做相等比较。
5. 自己另写一份来源顺序表 —— 必须复用 `rules::ops::order`，否则两处会漂移。

## ⑦ 测试在哪

- `timeline/dispatch.rs`：`dispatch_only_matches_the_requested_timing`、`same_timing_multiple_sources_follow_rulebook_order`、`same_source_orders_by_entry_order`、`ties_keep_registration_order_and_are_stable`、`resolve_puts_current_player_effects_first_even_for_later_source_kinds`、`dispatch_does_not_execute_effects`、`same_card_two_instances_only_the_owner_responds`；
- `timeline/trigger.rs`：`applies_requires_the_same_timing`、`register_all_copies_a_static_table`、`duplicate_registrations_are_not_deduplicated`；
- `timeline/suspend.rs`：`inserted_sub_resolution_returns_to_the_insertion_point`、`nested_insertions_return_level_by_level`、`interruption_keeps_frames_and_cursor_then_resumes`、`truly_defeated_discards_frames`、`snapshot_exposes_current_frame_remaining_steps_and_cursor`。

## ⑧ 待接入 / 待实测

- `留空.md#51`：`timeline::Resolution`（通用）与 `keywords::reaction::ReactionFrames`（反应专用）同语义但不同类型，后续把 `Resolution` 泛型化到「帧数据」后合并；
- 各区块是否把所有规则书时机都定义成时机键、是否全部主动派发，逐块见各自 wiki / `留空.md#15` / `#66`。
