# 定义层-Character

> 中文 · [[定义层-Character-EN|English]]

*本页范围：`crates/definitions/src/families/character/` —— 角色牌族的定义载体、运行期状态、三个区、伤害链、技能流程、时机与形态 / 成长 / 饱腹。*

---

## 1. 职责

角色牌族：**定义载体**（`CharacterDef` / `SkillDef`）+ **运行期状态**（`CharacterState`）+ **三个区**（角色区 / 装备栏 / 出战状态区）+ **伤害链** + **技能流程** + 时机 / 形态 / 成长 / 饱腹。不做高层语义封装（D133）、不做「布尔获取充能」（D138）、不含具体卡牌（D240）。

## 2. 关键概念与类型

### 2.1 定义载体

| 类型 | 文件 | 要点 |
|---|---|---|
| `CharacterDef<Tags>` | `definition.rs` | `id` / `name` / `tags`（泛型标签集合）/ `max_hp` / `max_energy` / `skills: &'static [&'static SkillDef]`；上限是**定义数据**，运行期当前值在 `CharacterState` |
| `SkillDef` / `SkillCost` | `skill.rs` | `id`（= 角色 id × 10 + 序号）/ 文案 / `kind: SkillKind` / `cost: SkillCost { dice: &'static [CostComponent], energy: Nat }` / `effect: SkillEffect = fn()`（**占位签名**，D162） |
| `SkillKind` / `SpecialNormalAttack` / `DamageType` | `types.rs` | 技能 4 类：`NormalAttack(Option<SpecialNormalAttack>)`（`None` 普攻本体 / `Some(Charged)` 重击 / `Some(Plunging)` 下落攻击）/ `ElementalSkill` / `ElementalBurst` / `Passive`；伤害类型：`Elemental(Element)` / `Physical` / `Piercing` |

> [!NOTE]
> 重击 / 下落攻击不是独立技能种类（D123 / D126），仍属普通攻击类（D124）；判断「对普通攻击生效」用 `is_normal_attack`。

### 2.2 运行期状态（`character.rs`）

```rust
CharacterState {
    hp: Nat, max_hp: Nat,          // hp <= max_hp（构造与写操作都钳住）
    energy: Nat, max_energy: Nat,  // 元素爆发「花费所有充能」由卡面数据表达
    states: StateList,             // D105：所有状态共用一张列表；布尔类 layers=None
    attachment: Attachment,        // D167：元素布尔集合（可多元素共存、无计量；不是状态）
}
```

- 纯函数：`hp_add / hp_sub / hp_set`、`energy_add / energy_sub / energy_set`、`from_def`；全部 `Nat` 饱和，不改入参。
- **不做**「获取充能（布尔）」与「生命值变动 = 被击倒」这类语义（D138 / D133）；触发式操作在 `trigger.rs`。

### 2.3 三个区（D42：区 = 字段；敌我 = 两实例）

| 区 | 文件 | 关键规则 |
|---|---|---|
| 角色区 `CharacterZone` | `zones/field.rs` | `CHARACTER_SLOTS = 3`；`slots` 顺序 = 进场先后（切换不重排）；**出战角色是独立指针**（`active()` / `active_entity()`），不是槽位 0；时机 `Entered / Left / SwitchOut / SwitchIn / ActiveChanged` |
| 装备栏 `EquipmentZone` | `zones/equipment.rs` | **每个场上角色一个**；槽位 `SlotKind { Weapon, Artifact, Talent, Technique }`；互斥 / 武器类型门复用 `rules::ops::equip`（D16）；同槽已有 → 强制替换并弃置旧装备；天赋同卡覆盖；时机 `Equipped / Discarded` |
| 出战状态区 `CombatStatusZone` | `zones/combat_status.rs` | 附在出战角色上（`attached_to`）；切换时**只改 attached_to、条目不动**；同名再附着层数相加、持续回合保留原值；结束阶段 `tick_end_phase_with_triggers`；时机 `Attached / Transferred / Removed / DurationTicked / Depleted` |

### 2.4 伤害链（`damage_chain/`）

`DamageChainEnv`（`chain.rs`）只借只读指针：

```text
combat_status / character_states   // 读护盾、减伤、免疫的承载（两处都读）
shields / reductions / immunities  // 状态身份集合（默认 statuses::*_STATUSES）
modifiers: DamageModifiers         // AmountOp 四段修饰 + 取整方向
type_override: Option<DamageType>  // 类型覆盖（物理→元素等；先于反应判定，留空 #110/#120）
```

**结算顺序**：免疫（归 0，穿透不吃）→ 加伤 → 乘算 / 除算 → 护盾 → 减伤 → 扣血（只给 `to_hp`，不扣血）。

| 段 | 实现 | 说明 |
|---|---|---|
| 0 免疫 | `statuses::IMMUNITY_STATUSES` + `step_immunity` | 「免疫所有伤害」→ 短路成「基础 → 免疫 → 扣血 0」；**穿透不吃免疫**（K5） |
| 1 加伤 | `bonus::DamageBonus` + `step_bonus` | 通用增伤 + 反应加伤 + 元素精通（`MASTERY_DAMAGE_PER_POINT` 待实测）；穿透整段跳过 |
| 2 乘算 / 除算 | `bonus::{AmountOp, MulMode, MultiplierZone, Rounding}` + `step_scale` | 四段模型（分工计划 §4.4.5）：区内加减 → 独立乘法 + 倍数区（乘数相加）→ 所有除数相乘后一起除并取整 → 区外加减；除零 panic（D44） |
| 3 护盾 | `rules::ops::damage::mitigate` + `step_shield` | 出战状态 203 + 角色状态 134 的点数相加；穿透不吃 |
| 4 减伤 | 同上 + `step_reduction` | 「伤害抵消」各条相加后一次扣；穿透不吃 |
| 5 扣血 | `step_to_hp` | 结果交给 `damage()`（附着 / 反应判定 / 触发照旧） |

- 插入式结算（D196）：`schedule()` 返回 `ScheduledChain`（`timeline::Resolution` 帧 + cursor），可 `insert` 子结算、`snapshot()` 导出 debug。
- 结果：`ChainStage`（Base / Bypassed / Boosted / Immune / Scaled / Shielded / Reduced / ToHp）、`ChainOutcome`（`bonus_total` / `damage_after_bonus` / `after_scale` / `shield_used` / `reduction_total` / `to_hp` / `bypassed` / `immune` / `immunity_available` / `scale` / `stages`）。
- 记录（D221 / D223 / D224 / D225）：`settle_records` / `damage_with_chain_recorded` 写 `DamageChainRecord`（Hit / TypeOverride / Increase / Mastery / ReactionBonus / BonusTotal / PiercingBypass / Immune / Scale / Shield / Reduction / ToHp / Reaction），**在计算处写真实值**，不靠 diff；关闭 `records` feature 零开销。

**底层伤害入口**（`damage.rs`）：`damage()` = 扣血 + 元素附着 + 反应判定 / 消耗参与元素 + 触发注册（D164 / D167）；`damage_with_triggers` 额外派发「生命值变动」；`damage_with_chain`（含 `_recorded`）先走伤修链再调 `damage()`。附着与反应注册接口在 `attachment.rs`（`Attachment` 布尔集合；`ReactionRegistry` 支持按种类 / 按元素对 / 任意回调三种注册）。

### 2.5 技能流程（`skill_flow/`）

| 模块 | 内容 |
|---|---|
| `mod.rs` | `SkillUseContext` / `SkillUsePolicy` / `can_use` / `pay_skill_cost` / `skill_energy_gain` / `use_skill` / `use_skill_with_plunging` / `SkillUse { skill, effective_kind, dice, character, uses, before, after }` |
| `attack_form.rs` | S8.9 / S8.10 的「视为」判定：`AttackForm{Normal,Charged,Plunging}`、`AttackFormInputs{dice_total,plunging_pending}`、`is_even`、`effective_normal_attack`、`PlungingMark` |
| `forbidden.rs` | R5 状态禁用技能查询：`SKILL_FORBIDDING_STATUSES`（冻结 / 眩晕 / 石化）、`ForbiddenUses`、`ForbiddenState`、`forbidden_by` / `skill_allowed` / `technique_allowed` |
| `technique.rs` | L4 特技流程：`SkillUseClass` + `UseFlow`、`TechniqueContext`、`can_use_technique` / `use_technique`、`TechniqueUse`、`dispatch_technique`（**恒空**） |
| `usage.rs` | `SkillUses`（每技能每回合上限 + 已用次数，`engine::stats::Counter`；**规则状态，不放 stats/**，D198） |
| `prepared.rs` | 准备技能（K53）：`PreparedSkills`（begin / complete / interrupt / tick_action_round / pending_action）；阻塞主动选技能 |
| `timing.rs` | `dispatch_skill`：按「任意 → 某一类 → 具体技能」三档作用域派发 `SkillTiming::SkillUsed`，归并后返回待执行（D186） |

**`can_use` 判据顺序**（固定，返回第一个命中的 `CannotUse`）：

```text
1 PassiveSkill           被动不可主动使用（policy 可开）
2 ForbiddenByStatus      冻结 / 石化 / 眩晕（R5；S6.6 / K55 / S8.4）
3 Preparing / PreparedSkillReady   K53 准备技能阻塞（policy 可关）
4 UsageLimit             每回合次数
5 NotEnoughEnergy        充能（元素爆发的 charge_cost = 充能上限）
6 NotEnoughDice          骰子（can_afford 是「可能就行」上界）
```

**`use_skill` 顺序**：`can_use` → 派发「使用技能时」→ 支付（骰 + 充能）→ 派发「使用技能后」→ 记使用次数 + 给充能（普攻 / 元素战技 +1）；**不执行技能效果体**（`SkillDef::effect` 仍是占位 `fn()`）。`effective_kind` 是判定后的生效形态（重击 / 下落），仅用于观测与后续派发。

### 2.6 时机与触发（`trigger.rs`）

`CharacterTiming` 是角色族**唯一一张**注册表的键（D185 / D198）：

```text
HpChanged        // 生命值变动（受伤 / 治疗 / 裸加减血都算）
Healed           // 治疗后
Defeated         // 被击倒（生命归 0 且结算完成后，D194）
AvoidedDefeat    // 免于被击倒（只标记，不含治疗）
SkillUsed { phase: Before|After, scope: Any|Kind(SkillKind)|Skill(SkillId) }
FormTransformed  // 转换形态（form.rs 派发）
```

触发项 = 「时机键 + 条件函数指针 + 效果函数指针 + 排序标识」（D186）；`dispatch_character` 只排序产出待执行，`execute_character` 才执行；`CharacterFrames = timeline::Resolution<CharacterEffect>`（插入式结算）。**特技与准备技能的使用都不派发 `SkillUsed`**（K58 / K53）。

### 2.7 形态 / 成长 / 饱腹

| 模块 | 要点 |
|---|---|
| `form.rs` | `FormDef`（名称 / 元素 / 标签指针切片 / 技能列表）/ `Form` / `FormState`（base + current；`transform_to` / `restore` 纯函数）；`FormTriggers` + `transform_with_triggers` 派发 `FormTransformed`；**`CharacterState` 还没有形态字段**（留空 #32 / #22） |
| `growth.rs` | `GrowthAttribute{Attack,MaxHp,MaxEnergy}` + `GrowthDirection` + `Growth` / `GrowthList`；`effective_max_hp` / `actual_max_hp(定义值)`；定义值不可变，实际值 = 定义值 + 成长；击倒时 `reset_max_hp()`（D238） |
| `satiated.rs` | 身份 `SATIATED`（数据 303300；布尔）；`CharacterState::{satiated, with_satiated, clear_satiated, food_targetable}`；`clear_at_round_end` / `clear_on_defeat`（S8.1 第 3 条） |
| `energy.rs` | `energy_gain(base, modifiers)`：获得量修正（D193：不做「充能变动」时机键） |

### 2.8 与状态的关系

- 角色状态 = `CharacterState.states`（公共 `StateList`，位置 `CHARACTER_STATE_POS = 0`）；护盾 / 减伤 / 免疫 / 冻结 / 眩晕 / 石化 / 饱腹的身份由 `damage_chain::statuses` 提供或桥接（见 [[定义层-Summon-Enemy-Status]]）。
- 出战状态 = `CombatStatusZone`（挂出战角色）；装备 = `EquipmentZone`（每角色一个）。

## 3. 公开入口

| 入口组 | 代表符号 | 文件 |
|---|---|---|
| 定义 | `CharacterDef`、`SkillDef`、`SkillCost`、`SkillKind`、`DamageType` | `definition.rs` / `skill.rs` / `types.rs` |
| 运行期 | `CharacterState::{new, from_def, hp_add, hp_sub, hp_set, energy_add, energy_sub, energy_set}`；`satiated` 系列 | `character.rs` / `satiated.rs` |
| 角色区 | `CharacterZone::{new, try_from_slots, active, active_entity, with_state, add_with_triggers, remove_with_triggers, switch_active_with_triggers, choose_active_after_defeat_with_triggers}` | `zones/field.rs` |
| 装备 / 出战状态 | `EquipmentZone::{equip_with_triggers, detach_with_triggers, slot_entry}`；`CombatStatusZone::{attach_with_triggers, remove_with_triggers, transfer_with_triggers, tick_end_phase_with_triggers}` | `zones/equipment.rs` / `zones/combat_status.rs` |
| 伤害 | `damage`、`damage_with_triggers`、`damage_with_chain`（含 `_recorded`）、`chain::{settle, settle_records, schedule}` | `damage.rs` / `damage_chain/` |
| 技能 | `can_use`、`pay_skill_cost`、`use_skill`、`use_skill_with_plunging`、`skill_flow::{attack_form, forbidden, technique}::*`、`SkillUses`、`PreparedSkills` | `skill_flow/` |
| 时机 / 形态 / 成长 | `dispatch_character`、`execute_character`、`FormState::{transform_to, restore}`、`transform_with_triggers`、`GrowthList::{effective, actual_max_hp, reset_max_hp, apply_to_character}` | `trigger.rs` / `form.rs` / `growth.rs` |

## 4. 不变量与禁止

- 生命 / 充能永远不超过上限；上限只由定义或明确效果给。
- 角色区槽位顺序 = 进场先后；切换出战**不重排**槽位；出战是独立指针。
- 伤害链**不改 `damage()` 语义**：扣血 / 附着 / 反应判定 / 消耗参与元素 / 触发注册仍是原来那份代码。
- **穿透伤害什么加成都不吃**：免疫 / 加伤 / 乘算 / 护盾 / 减伤全部跳过（规则书·特殊词条 穿透伤害 + K5）。
- 特技不是技能：不派发 `SkillUsed`（`dispatch_technique` 恒空）、伤害不算角色造成、是战斗行动（S8.4 / K58）。
- 冻结 / 石化 / 眩晕禁用技能与特技：`can_use` / `can_use_technique` 统一查询（S6.6 / K55 / S8.4）。
- 准备技能不走 `use_skill`（K53 不触发「使用技能时 / 后」）。
- 统计（stats）不参与局面等价；技能次数是规则状态（D198）。
- 纯函数、失败不改入参；数值全 `Nat`；零 `f64`、零 `HashMap`。

> [!IMPORTANT]
> 免疫最前短路、类型覆盖先于反应判定（留空 #25 / #110 / #120）；顺序未定的项不要自行拍板，登记到 留空.md。

## 5. 依据（规则书与 D 编号）

| 主题 | 依据 |
|---|---|
| 角色区 3 槽 / 出战角色 / 切换角色（付 1 骰） | 规则书「游戏区域 I(3)(4)(5)」+「战斗行动【切换角色】」；支付在 flow 层 |
| 装备栏：每角色 1 武器 / 1 圣遗物 / 1 特技 / 任意天赋 | 规则书「游戏区域 II(1)」；D16 |
| 出战状态随切换转移、结束阶段 -1 | 规则书「游戏区域 II(3)」+「特殊词条 持续回合」 |
| 伤害会附着并触发反应 | D164 / D167 |
| 伤害链顺序 | 规则书·特殊词条 + `结算顺序.md` §三 + 分工计划 §4.4.5；留空 #17 / #25–#28 |
| 击倒 / 免于击倒 / 治疗拆开 | D193 / D194 / D195 |
| 技能时机键与三档作用域 | D198；规则书「进行行动 使用技能」+ 卡面措辞 |
| 重击 / 下落攻击的「视为」 | S8.9 / S8.10；D123–D126；留空 #29 / #30 |
| 特技流程 | S8.4 + K58；留空 #85–#87 / #101 |
| 饱腹与料理 | S8.1 + 数据 303300；D17；留空 #78–#81 |
| 形态转换 / 成长 | 规则书·其他规则 转换形态 + K1013/K1014；K64/K65；D238 |

### 5.1 文档与代码不一致（供复核）

> [!NOTE]
> 以下为本轮复核发现，均以当前代码为准；需在旧文档或决策日志中更正。

1. `结构.md` §4.3 把技能流程画成 `families/character/skills/{prepared,transform,defeat,attack_kind}.rs`；实际是 `families/character/skill_flow/` + `form.rs` + `trigger.rs` + `damage_chain/`。
2. `结构.md` 的 `character/zones/{status.rs, skill.rs, equipment.rs}` 与实际不符：实际为 `zones/{field.rs, equipment.rs, combat_status.rs}`；角色状态走公共 `StateList`。
3. `决策日志.md` **D165** 说 `families/character/prepared.rs` 取消，但代码保留 `skill_flow/prepared.rs`（`can_use` 会阻塞准备中的技能），需 Lead 确认以哪条为准。
4. `留空.md` 第 32 条称 `flow/skill_use.rs` 尚未调用 `use_skill_with_plunging`，实际 flow 已有 `use_skill_me_with_plunging`，该条已过期。

## 6. 常见误用

> [!WARNING]
> 下面几条会直接改变结算语义或绕过统一入口。

1. **把「重击 / 下落」当独立技能种类**：它们只是 `NormalAttack(Some(...))`（D123 / D126）；判断「对普通攻击生效」用 `is_normal_attack`。
2. **自己判冻结 / 眩晕**：用 `skill_flow::forbidden`；不要另建状态名表。
3. **把 `can_use` 当完整行动校验**：它不看出战角色、行动权 / 阶段、目标合法性、费用修正链。
4. **特技走 `use_skill`**：特技不是技能，走 `skill_flow::technique`（端到端是 `flow::use_technique_me/opp`）。
5. **给 `DamageChainEnv` 传第二份状态列表 / 自造护盾承载**：链只读 `CombatStatusZone` + `CharacterState.states`（D183）。
6. **忘了 `type_override`**：在「物理伤害变为水元素伤害」场景必须用 `with_type_override`，否则反应按原类型判定。
7. **把饱腹做成层数 / 手写状态文本**：饱腹是布尔共享身份（数据 303300）；替换定义需与状态块协调（留空 #79）。
8. **击倒时只把 hp 设 0**：还要走 `trigger::defeat_with_triggers` / 上层清理；实际上限按 D238 重置。

## 7. 测试

| 文件 | 代表测试 |
|---|---|
| `character.rs` | `new_clamps_current_values_to_their_maxima`、`hp_sub_saturates_at_zero`、`numeric_operations_are_pure` |
| `types.rs` | `four_skill_kinds_are_covered`、`special_forms_still_count_as_normal_attack`、`physical_and_piercing_are_not_elemental` |
| `definition.rs` / `skill.rs` | `definition_carries_skill_list_in_order`、`skill_def_carries_identity_kind_cost_and_effect` |
| `zones/field.rs` / `zones/equipment.rs` / `zones/combat_status.rs` | `switch_dispatches_out_then_in_then_active_changed`、`occupied_slot_replaces_and_discards_old_equipment`、`transfer_moves_attachment_and_keeps_entries` |
| `damage_chain/chain.rs` / `bonus.rs` / `record.rs` | `immunity_short_circuits_the_chain_and_deals_zero`、`multipliers_apply_between_bonus_and_shield`、`type_override_rewrites_the_type_before_the_chain` |
| `damage.rs` | `damage_with_chain_shield_reduces_the_damage_that_lands`、`damage_with_chain_is_pure_on_the_character_state` |
| `skill_flow/*` | `forbidden_status_blocks_skill_use_and_changes_nothing`、`even_dice_total_turns_normal_attack_into_charged`、`technique_dispatches_no_skill_used_trigger` |
| `form.rs` / `growth.rs` / `satiated.rs` | `transform_switches_name_element_tags_and_skills`、`reset_max_hp_returns_actual_cap_to_definition`、`food_effect_grants_satiated_once_and_blocks_food_targeting` |

## 8. 待接入与待实测

- **伤害乘算 / 免疫**：免疫与加伤先后、免疫时是否附着 / 反应、倍数区叠加、取整方向、`DamageBonus` 与乘算先后 —— 留空 #25–#28；具体护罩身份归状态块 #31；卡面「翻倍」由卡牌层声明 #32。
- **重击 / 下落**：下落 vs 重击优先级 #29；下落标记保留规则 #30；标记持有与 flow 清理 #59–#61 / #77；「宣布结束」是否清标记 #95。
- **特技**：费用规则书未写 #85；是否占每回合次数 / 不触发「角色引发元素反应后」的派发过滤 #86；端到端已在 `flow/technique.rs`，细节 #101。
- **状态禁用技能**：判据顺序（只影响错误码优先级）#83；冻结等解除调度在 state/flows #84；行为变化提醒（`CannotUse::ForbiddenByStatus`）由 flow 自动获得 #88。
- **饱腹**：解除发生在结束阶段哪一步 #78；正式 `StatusDef` 与共享身份二选一 #79；描述与规则书措辞差异 #80；调度归 cards + flow #81。
- **形态 / 类型转换**：`CharacterState` 无形态字段、事件装不下形态身份 #22；`DamageChainEnv::type_override` 已接（#120），「哪些卡用哪种转换」归 cards。
- **敌人牌**：`EnemyDef` 缺充能上限、无运行期区（留空 #15）。

---
最后核对：2026-10-19（代码：`crates/definitions/src/families/character/skill_flow/mod.rs::can_use`）
