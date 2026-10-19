# Crate-Compute（算力工具链）

> 目录：`new/crates/compute/` · package：`gi-genius-invokation-compute` · 入口：无 lib，只有 `src/bin/<计算名>/`

## ① 一句话职责

**按「计算名」组织仓库里的 Rust 计算程序**：一个计算 = 一个 bin 文件夹；脚本只按名字定位、编译、运行，**不向程序传计算参数**（参数组合预先写在仓库配置里）；compute 程序本身不承载游戏逻辑。

## ② 关键概念与类型（文件路径）

| 概念 | 位置 | 说明 |
|---|---|---|
| crate | `new/crates/compute/Cargo.toml` | workspace 成员；**默认 `[dependencies]` 为空**；某个计算需要 engine / definitions / simulation 时自己加（会影响全部计算） |
| 一个计算 = 一个文件夹 | `src/bin/<计算名>/` | 文件夹名 = 计算名 = Cargo bin target 名；Cargo 自动识别 `src/bin/<名字>/main.rs`，**不用写 `[[bin]]`** |
| 入口 | `src/bin/<计算名>/main.rs` | 入口文件名固定；同目录其它 `.rs` 用 `mod xxx;` 当子模块（可多文件 / 子目录，按 Rust 普通模块规则） |
| 用例配置 | `src/bin/<计算名>/compute.json`（可选） | `cases[]`（`name` / `cmd` / `expected_file` / `timeout_minutes`）+ 全局 `timeout_minutes` |
| 正确答案 | `src/bin/<计算名>/expected/*.json` | 配置里只给**相对路径**（D236）；内容是程序 stdout 应有的 JSON 值 |
| 驱动脚本 | `new/tools/run-compute.py` | 只收一个计算名（或 `--list` / `--configs` / `--all`）；用例串行、比对、汇总 |
| 说明文档 | `new/tools/COMPUTE.md` | 怎么加计算 / 配置格式 / 本地跑 / CI 用法（本页的展开来源） |
| CI | `new/.github/workflows/compute.yml` | 手动触发；`discover` 扫配置 → `compute` matrix：一个计算一个 job / runner 并行 |
| 示例计算 | `src/bin/ftk_state_count/` | `main.rs` + `helper.rs` + `compute.json` + `expected/{default,big}.json`；**占位，不真算** |

**示例计算的行为**（`ftk_state_count/main.rs`）：读 `--samples <数>`（参数来自 `compute.json` 的 `cases[].cmd`），没有时读环境变量 `FTK_STATE_COUNT_SAMPLES`，再兜到 `DEFAULT_SAMPLES`；输出一行 JSON：`{"compute":"ftk_state_count","samples":N,"states":M}`，其中 `M = N / 4`（占位「算法」，`helper.rs`）。

**compute.json 示例**（`ftk_state_count` 实际内容）：

```json
{
  "cases": [
    { "name": "默认", "cmd": [], "expected_file": "expected/default.json" },
    { "name": "大样本", "cmd": ["--samples", "4000000"], "expected_file": "expected/big.json" },
    { "name": "只跑（无正确答案）", "cmd": ["--samples", "1234"] }
  ],
  "timeout_minutes": 10
}
```

## ③ 公开入口（命令行 / 配置契约）

**本地脚本**（在 `new/` 下跑；脚本自己定位仓库根）：

| 命令 | 作用 |
|---|---|
| `python tools/run-compute.py <计算名>` | 按 `cases` 顺序**串行**跑该计算的所有用例，逐条比对答案、最后打印汇总 |
| `python tools/run-compute.py --list` | 列出全部计算名，并标出「有配置 / 无配置、用例条数、有答案 / 无答案条数、答案缺失条数」 |
| `python tools/run-compute.py --configs` | 只列出带 `compute.json` 的计算名（每行一个；CI 的 discover 调它） |
| `python tools/run-compute.py --all` | 依次跑所有带 `compute.json` 的计算，最后打绿 / 红汇总 |

脚本实际执行的命令（每条用例一次）：

```bash
cargo run --offline --release -p gi-genius-invokation-compute --bin <计算名> -- <用例的 cmd...>
```

**程序契约**：stdout **只放结果**（有正确答案时必须是一个合法 JSON 值）；进度 / 日志写 stderr；同一次运行内用例串行，不并发。

**退出码**（脚本）：

| 退出码 | 含义 |
|---|---|
| 0 | 全部用例通过（含「只运行、无正确答案」的视作成功） |
| 1 | 计算名非法 / 不存在 / 配置非法；`--all` 有红项时也返回 1 |
| 3 | stdout 不是合法 JSON，或与答案文件不一致 |
| 124 | 超过用例 / 全局 `timeout_minutes` |
| 其它 | 第一条失败的编译 / 运行退出码原样返回（常见 101；127 = 找不到 cargo） |

**CI**（`compute.yml`，只能手动触发）：

- 输入：`name`（可选；留空 = 跑所有带 `compute.json` 的计算）、`timeout-minutes`（可选，默认 30，每个 matrix job 的超时；单用例细粒度超时写在 `compute.json`）；
- job 结构：`discover`（扫 `--configs`，输出 JSON 数组 `names`；空数组直接失败）→ `compute`（`matrix.compute`，`fail-fast: false`，**一个计算一个独立 runner**）；
- artifact：`compute-output-<计算名>`，内含 `<名字>.stdout.txt` / `<名字>.stderr.txt` / `<名字>.exit-code.txt`；
- 新增计算**不需要改 workflow**：放好文件夹和 `compute.json`，下次手动触发时 discover 自动发现。

## ④ 不变量与禁止事项

- **计算名 = 文件夹名**：只用小写字母、数字、`-`、`_`；不能含路径分隔符或 `..`；精确匹配、区分大小写。
- **入口固定 `main.rs`**；一个计算可多文件（`mod` 引入）。
- **脚本不接受计算参数**：命令行只有一个计算名；参数组合写在 `compute.json` 的 `cases[].cmd` 里（D231）。
- **正确答案只用文件**：配置只允许 `expected_file`（相对该计算目录、`/` 分隔）；**不支持内联 `expected`**（D236）。答案文件缺失 → 警告 + 按「无答案」处理（只运行、视作绿）。
- **stdout 只放结果**；stderr 放日志 / 进度，否则比对失败、artifact 被污染。
- **同一计算内用例串行；不同计算并行**（matrix 各一个 runner）；不要在同一计算内并发抢产物。
- **离线**：脚本固定 `cargo run --offline`；依赖必须在 `Cargo.lock` 里且本机能离线解析（当前仓库零第三方依赖）。
- **不承载游戏逻辑**：compute 只做「驱动 + 参数装配 + 输出格式」；算法应留在 engine / definitions 复用，不在计算程序里复制游戏逻辑。
- **不需要改 `Cargo.toml` 的 `[[bin]]`**（Cargo 自动识别）；也**不需要改 workflow**。

## ⑤ 与规则书 / D 编号的对应

| 主题 | 依据 |
|---|---|
| 按**计算名**去仓库找 Rust 程序、编译并运行；不传计算参数 | D231 |
| 计算名 = **文件夹**（可含多个 `.rs`），不是单个 `.rs` 文件 | D232 |
| 每个计算目录可放配置文件：声明正确答案 + 是否测试（实现里「是否测试」由**有无 `expected_file`**表达） | D233（由 D235 / D236 细化） |
| CI：每个计算一个独立 job + 独立 runner，**并行**跑 | D234 |
| 配置改成「多套执行命令 + 各自正确答案」；同一计算内多条用例**顺序执行** | D235 |
| 正确答案只用**文件路径**引用，配置里不内联内容 | D236 |
| 本 crate 无规则书映射（算力工具，不解释规则） | — |

## ⑥ 常见误用

- ❌ 给 `run-compute.py` 传计算参数（如 `--samples 4000`）：脚本只收计算名，多写参数直接报错退出；参数要写进 `compute.json`。
- ❌ 在 `compute.json` 里写内联 `expected`：配置非法（D236），只能 `expected_file` 指向文件。
- ❌ 把结果 / 进度打到 stderr 或把日志打到 stdout：stdout 必须是结果 JSON。
- ❌ 用 `cargo run ... --bin my-compute` 但文件夹叫 `my_compute`：名字精确匹配，不通用。
- ❌ 同一计算内开多线程并发跑用例：违反「同计算串行」。
- ❌ 在 compute 里复制游戏逻辑 / 硬编码卡牌数据：应该调用 engine / definitions 的接口复用。
- ❌ 为了一个计算往 `[dependencies]` 塞重依赖：会影响全部计算的编译；能不加就不加。
- ❌ 新增计算后去改 workflow：discover 自动发现，不用改。

## ⑦ 测试在哪

- 本 crate 自身**没有 Rust 单元测试**（`cargo test -p gi-genius-invokation-compute -- --list` 当前 0 条）——它的「测试」是**计算用例 + 答案文件比对**：
  - `python tools/run-compute.py --list` → 应列出 `ftk_state_count` 并显示用例 / 答案统计；
  - `python tools/run-compute.py ftk_state_count` → 3 条用例：默认（有答案）/ 大样本（有答案）/ 只跑（无答案）；
  - 答案文件：`src/bin/ftk_state_count/expected/default.json`（`samples 1000000 / states 250000`）、`expected/big.json`（`samples 4000000 / states 1000000`）；
  - CI：`new/.github/workflows/compute.yml`（手动 `workflow_dispatch`）。
- 全仓编译 / clippy 仍是常规验证：`cargo test --offline --workspace`、`cargo clippy --offline --workspace --all-targets -- -D warnings`。

## ⑧ 待接入 / 待实测（引用 `留空.md` 编号）

| 编号 | 事项 |
|---|---|
| —（无编号） | 示例计算 `ftk_state_count` 是**占位**（`samples / 4`），不做真实计算；真实 FTK / 枚举算法待后续在 engine / definitions 里实现后接入 |
| —（无编号） | 计算用例的「正确答案已固化」目前只有占位样例；真实计算结果入 golden 前需先定算法与可复现口径（D239 / D234 的 CI 用法） |
| —（无编号） | CI 只能**手动触发**（`workflow_dispatch`），不是 push 自动跑；大计算需要等待人工触发或另配（D231–D236 未要求自动） |
| —（无编号） | 本 crate 无游戏语义，不涉及 `留空.md` 的规则待实测项；相关算法缺口见 [[Crate-Engine]] / [[Crate-Definitions]] 的待接入表 |
