# Crate-Simulation（对外门面）

> 目录：`new/crates/simulation/` · package：`gi-genius-invokation-simulation` · lib：`gi_genius_invokation_simulation`

## ① 一句话职责

本工作区的**对外唯一入口**（门面 crate）：**只有 re-export，没有逻辑**。外部使用者只依赖它，就能按统一路径拿到 engine / definitions / richtext（以及可选的 cards）。

## ② 关键概念与类型（文件路径）

| 概念 | 位置 | 说明 |
|---|---|---|
| 门面 crate | `src/lib.rs` | 全文只有 4 条 `pub use`（见下） |
| 门面路径 | `gi_genius_invokation_simulation::{engine, definitions, richtext}` | 跨 crate 导入的统一路径 |
| 可选卡牌 | `#[cfg(feature = "cards")] pub use gi_genius_invokation_cards as cards;` | 默认**不**编译、不进入依赖图（D243） |
| feature | `Cargo.toml`：`default = []`、`cards = ["dep:gi-genius-invokation-cards"]` | 需要具体卡牌时显式打开 |

**依赖**（`Cargo.toml`）：engine、definitions、richtext 三个必需；cards 为**可选依赖**（D243）。
**依赖方向**：simulation 在最上层；它依赖 definitions（definitions 再依赖 engine / richtext），cards 依赖 definitions / engine。

## ③ 公开入口（签名）

```rust
// new/crates/simulation/src/lib.rs（全文）
pub use gi_genius_invokation_engine as engine;
pub use gi_genius_invokation_definitions as definitions;
pub use gi_genius_invokation_richtext as richtext;

/// 具体卡牌（D240 / D241）：**可选**，默认不编译、不进入依赖图（D243）。
#[cfg(feature = "cards")]
pub use gi_genius_invokation_cards as cards;
```

使用（下游 `Cargo.toml`）：

```toml
[dependencies]
gi-genius-invokation-simulation = { path = "crates/simulation" }
# 需要具体卡牌时：
# gi-genius-invokation-simulation = { path = "crates/simulation", features = ["cards"] }
```

```rust
use gi_genius_invokation_simulation::{engine, definitions, richtext};
// 打开 feature cards 后：
// use gi_genius_invokation_simulation::cards;
```

## ④ 不变量与禁止事项

- **没有逻辑**：不放函数、类型、常量；只允许 `pub use`（门面契约）。
- **默认不含具体卡牌**（D243）：cards 是可选 feature，默认不编译、不进入依赖图（用户口径「整个模拟 crate 默认不含具体 cards」）。
- **不反向依赖**：simulation 不依赖 cards 之外的业务实现；cards 也不依赖 simulation。
- **外部路径统一**：跨 crate 类型一律经 `simulation::{engine, definitions, richtext}` 使用，不直接依赖内部 crate（门面存在的意义；D79 / D78 的命名口径）。
- **feature 不改语义**：打开 `cards` 只增加 `cards` 路径，不改变已有三个 re-export。

## ⑤ 与规则书 / D 编号的对应

| 主题 | 依据 |
|---|---|
| 全仓 crate 统一前缀 `gi-genius-invokation-*` | D78 |
| 门面包名 = `gi-genius-invokation-simulation`；`crates/` 下目录用短名 | D79 |
| 具体卡牌拆到独立 crate（cards） | D240 / D241 |
| 模拟门面默认**不含**具体卡牌（cards 作为可选依赖） | D243 |
| 本 crate 无规则书映射（门面不承载任何语义） | — |

## ⑥ 常见误用

- ❌ 往门面 crate 里加「方便函数」或业务逻辑——门面只做转发。
- ❌ 把 `cards` 设成 default feature（违反 D243 的默认口径）。
- ❌ 下游同时依赖 `simulation` 和内部 crate 并从两条路径导入类型（同一类型两种路径，容易重复实现 / 版本漂移）。
- ❌ 忘了对具体卡牌打开 `--features cards`：默认情况下 `simulation::cards` 不存在（编译期报「找不到模块」是预期行为）。
- ⚠️ 只依赖 `simulation` 且用默认 feature 时，cards 里的卡牌**不会**被编译进来——这是有意的。

## ⑦ 测试在哪

- 本 crate **没有测试**（门面契约 = 只有 re-export；`cargo test -p gi-genius-invokation-simulation -- --list` 当前为 0 条）。
- 它的正确性由**编译**保证：
  - `cargo build --offline -p gi-genius-invokation-simulation`（默认，不含 cards）
  - `cargo build --offline -p gi-genius-invokation-simulation --features cards`
- 全仓验证：`cargo test --offline --workspace` / `cargo clippy --offline --workspace --all-targets -- -D warnings`。

## ⑧ 待接入 / 待实测（引用 `留空.md` 编号）

| 编号 | 事项 |
|---|---|
| #24 / #25 | 卡牌多版本与加载期选版本（D248–D251）**未实现**；将来「默认选最新 / 加载后可单独指定版本」的入口预期会落在加载/门面层 |
| —（无编号） | `solver` crate 尚未建（`new/Cargo.toml` 注释「solver 以后再加」）；将来求解器作为独立 crate（不进 engine / definitions） |
| —（无编号） | 文档站（D239：GitHub Pages 为主）与本 Wiki 的关系待维护者定；本 crate 无文档相关代码 |
