# 七圣召唤模拟器 · 开发 Wiki

> 本 Wiki 是 `genius-invokation-simulation` 仓库的开发文档：给**复核者**（作者本人）与**新开发者**读。
> 每个断言尽量标出依据（决策编号 `DNNN` / 代码路径 / 测试名），能对着代码走通。

## 仓库是什么

- **项目**：粉丝自制的《七圣召唤》（Genius Invokation TCG）模拟器 —— **规则引擎 · 对局模拟 · 精确概率求解**，Rust 实现。
- **非官方**：与 HoYoverse / miHoYo 无任何关联；Apache-2.0；仓库不含官方美术 / 音频 / 模型 / 卡图。
- **核心坚持**（`new/README.md` + D20）：
  1. 框架**不做**中枢统计、不做中枢收集、不做内建行为表 —— 只给接口与原语；
  2. 具体功能**谁要谁实现**（卡牌 / 牌族 / 具体 tag 自己写）；
  3. 同类功能归同一个「统一包装」层（例如技能类行为统一包装在角色牌族里）；
  4. 框架负责「能不能」，卡牌负责「做什么」。
- **精确概率**：随机与选择不采样，保留成「分支 + 精确分数」（D158 / D159）；同一局面可复现。
- **当前形态**：6 个 crate —— `engine`（机制原语）、`richtext`（富文本解析）、`definitions`（游戏定义层）、`cards`（具体卡牌）、`simulation`（对外门面）、`compute`（算力 bin 集合）；`solver` 尚未建（见 `new/Cargo.toml` 注释）。
- **进度**：定义层基础部分已收口（D265 / D266 / D270）；具体卡牌目前只有**爱诺**样板（`cards/character/aino`），效果体仍是 `todo!` 占位。

## 怎么读

1. [[Architecture]] —— 先看 crate 依赖方向、一局对局的数据流、「框架只给接口」怎么落地。
2. [[Conventions]] —— 设计约定速查（身份 / 数据唯一 / 纯函数 / 零浮点 / Nat 与 ExactNat / 一步 / 记录）。
3. 按层读 crate 页：[[Crate-Engine]] → [[Crate-Richtext]] → [[Crate-Definitions]] → [[Crate-Cards]]，再看 [[Crate-Simulation]] / [[Crate-Compute]]。
4. 需要具体模块时再进定义层页面。

**依据优先级**（`RULES.md` §三）：**规则书 > 卡面 / 权威关键字 > 参考实现**（参考实现只看实现方法，不取具体卡牌信息）。
**待实测 / 待接入**：统一记在工作区根 `留空.md`（本 Wiki 用 `#N` 引用）。**结算顺序**的唯一权威是工作区根 `结算顺序.md`（标注「暂定」）。
**决策编号**：`DNNN` 见工作区根 `决策日志.md`（只追加）。本 Wiki 只引用编号与结论，不重复决策原文。

## 验证命令

```bash
cd new
cargo test --offline --workspace
cargo clippy --offline --workspace --all-targets -- -D warnings
python tools/run-compute.py --list
```

> 本机离线：一律带 `--offline`。CI（`new/.github/workflows/ci.yml`）用 `--locked`，并额外跑三个源文本扫描脚本（只提示、不阻断）。
> Windows 若链接报错，把 `TEMP` / `TMP` 指到工作区 `.tmp`（工作区规则，见 `RULES.md` §二.7）。

## 页面索引（按分组；共 25 页）

### 入门
- [[Home]] · [[Architecture]] · [[Conventions]]

### 基础 crate
- [[Crate-Engine]] · [[Crate-Richtext]] · [[Crate-Definitions]] · [[Crate-Simulation]] · [[Crate-Cards]] · [[Crate-Compute]]

### 定义层 · 基础设施
- [[定义层-Base]] · [[定义层-Resources]] · [[定义层-Rules]] · [[定义层-Tags]] · [[定义层-Timeline]] · [[定义层-Reactions]] · [[定义层-Records]] · [[定义层-Source-Version-Generated]]

### 定义层 · 运行时
- [[定义层-State]] · [[定义层-State-Flows]] · [[定义层-Flow]] · [[定义层-Keywords]]

### 定义层 · 牌族
- [[定义层-Families]] · [[定义层-Character]] · [[定义层-Action-Card]] · [[定义层-Summon-Enemy-Status]]

## 按任务找入口

| 想做什么 | 先看 |
|---|---|
| 改数值原语 / 实体与区 / 随机与选择 / 分数 | [[Crate-Engine]] |
| 改文本解析、加占位符白名单 | [[Crate-Richtext]] |
| 加一张具体卡 | [[Crate-Cards]] + [[定义层-Character]] / [[定义层-Action-Card]] |
| 改一局怎么走（技能 / 打牌 / 切人 / 回合） | [[定义层-Flow]] + [[定义层-State-Flows]] |
| 加关键字函数 / 一步 | [[定义层-Keywords]] |
| 加触发时机 / 结算插入 | [[定义层-Timeline]]（配合 `结算顺序.md`） |
| 加颜色 / 图标 / token 的解析白名单 | [[Crate-Richtext]] |
| 加一个算力任务 | [[Crate-Compute]] |

## 文档维护约定

- 所有页面放在 `new/docs/wiki/`，**文件名即页面名**；页面之间只用 wiki 链接（`[[页面名]]`），不用相对路径。
- `_Sidebar.md` / `_Footer.md` 由维护者统一维护，普通页面不要写。
- 每个模块页固定 8 节：① 一句话职责 ② 关键概念与类型（带文件路径）③ 公开入口 ④ 不变量与禁止 ⑤ 规则书 / D 编号对应 ⑥ 常见误用 ⑦ 测试在哪 ⑧ 待接入 / 待实测（引用 `留空.md` 编号）。
- 本 Wiki 写的是**代码现状**。与旧文档（`new/README.md`、`结构.md`、`分工计划.md` 等）冲突时，以**代码 + 决策日志**为准；已知偏差见 [[Architecture]] 末尾「已知文档偏差」。
