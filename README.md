[English](./README_en.md) | **简体中文**

# dsh-efficiency-orchestrator

[![npm version](https://img.shields.io/npm/v/dsh-efficiency-orchestrator.svg)](https://www.npmjs.com/package/dsh-efficiency-orchestrator)
[![DSH](https://img.shields.io/badge/DSH-0.1.7--rc.1%20~%200.2.1--rc.5%20%7C%200.2.2--alpha.3%20~%200.2.2--rc.5-blue)](#兼容性)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

面向 DeepSeek Harness（DSH）的运行时插件，用一个进程内调度器统一编排四块效率能力：OPS 只读工具接管、推理复读截断、批量工具调用建议、会话预算守护。插件把官方 `read` / `glob` / `grep` 从模型视野里换成 `ops_inspect_local_file` / `ops_glob` / `ops_grep`；官方工具在 TUI / headless 里挂在 profile 层，在 Web / Desktop 里挂在 Agent preset 层，所以插件在两边对应的作用域里注册和掩码，接管动作放在 `agent/created` 这个时机做。其余三块只改提示段和流式内容，不新增工具。

状态：developer preview。已在 DSH `0.2.2-rc.2` + Cordis `4.1.0` 上做源码级和实机验证；npm 公开版本中落在 `engines.dsh` 区间内的 20 个版本逐一 smoke 通过，明细见[兼容性](#兼容性)。

## 快速开始

```bash
dsh plugin --profile desktop add dsh-efficiency-orchestrator
```

装完重启就能用。Web / Desktop 也可以在 Plugins → Add plugin 里搜包名安装；npm 分发的是构建好的 `lib/`，不用本地编译。其他 profile 同理，例如 `--profile web`。

新开一个会话，应该能看到：

- 插件 fiber 是 `ACTIVE`，没有 `live/failed-fiber`、`live/pending-missing-service`；
- 常规组合下该 Agent 只看到 `ops_inspect_local_file` / `ops_glob` / `ops_grep`，官方 `read` / `glob` / `grep` 不可见，系统提示词多一行 `⚠️ 工具替换` 的说明；
- 批量段开了（默认关）会看到 `dsh-efficiency-orchestrator:batch-policy`，点名该 Agent 能看到的只读工具；
- 预算段按会话层开关决定是否注册，没有可读预算时是空的。

插件没有 UI 和设置页，所有开关都通过 bundle 行的 `config` 传入，见[配置](#配置)。

### 备选安装方式

从 GitHub 直装（npm 会克隆源码、装 devDependencies 并自动跑 `prepare` 构建）：

```bash
dsh plugin --profile desktop add github:LAICH03/dsh-efficiency-orchestrator
```

本地源码 / 目录安装，开发调试用，先构建：

```bash
npm install          # 构建期 devDependencies
npm run build        # 产出 lib/index.js 与 lib/types/
```

1. Web / Desktop 插件面板：Plugins → Add plugin → 选本目录；
2. DSH CLI：`dsh plugin --profile <profile> add <本目录的绝对路径>`。

> [!IMPORTANT]
> 本地目录安装会直接解析 `package.json#exports["."].import = ./lib/index.js`，所以先确认 `lib/index.js` 和 `lib/types/index.d.ts` 已经存在。

## 会话里发生了什么变化

| 维度 | 安装前（默认 DSH） | 安装后 |
|---|---|---|
| 只读工具 | 官方 `read` / `glob` / `grep` | 已接管的 Agent 只看到 `ops_inspect_local_file` / `ops_glob` / `ops_grep` |
| 模型提示 | 无替换说明 | 系统提示词多一行 `⚠️ 工具替换`，说明该用 OPS 工具 |
| 推理复读 | 模型可以一直原地打转 | `llm/stream` 命中复读 / 自指后截断后续推理增量，落盘的是截断版 |
| 批量调用 | 无静态建议段 | 开启 `execution.batch` 后新增 `:batch-policy` 段，点名该 Agent 当前可见的只读工具 |
| 会话预算 | 无预算提醒 | 开启后按可读预算渲染提醒；可配置硬停止 |
| 外部 OPS 提供者 | — | 检测到外部 OPS 时插件不注册也不掩码，直接复用 |

## 配置

示例：

```yaml
# cordis.patch.yml（或你在 profile 补丁中的覆盖行）
- insert:
    - id: dsh-efficiency-orchestrator
      name: 'dsh-efficiency-orchestrator'
      config:
        toolLayer:
          enabled: true
          warning: true      # 默认 true：接管成功后注入"官方工具已禁用"提示
        streaming:
          enabled: true
        execution:
          enabled: true
          batch:
            enabled: true      # 默认 false：不启用就不注册段
            order: 9550        # 钳制在 9550–9599
            maxToolHints: 4    # 段内最多点名几个当前可见工具
          notice: true         # 仅在批量段注册成功时生效
        session:
          enabled: true
          hardStop: false      # 超预算时是否 reject 步骤（需宿主支持）
          fallbackStepLimit: 0 # 0 = 自建计数器永不触发；>0 才启用
          warnWithin: 2        # 距上限几步开始渲染提醒
```

| 字段 | 默认 | 说明 |
|---|---|---|
| `toolLayer.enabled` | `true` | 关闭后不探测、不注册、不掩码、不冻结映射表 |
| `toolLayer.warning` | `true` | 接管成功后注入"官方工具已禁用"提示段；按 Agent 条件渲染 |
| `streaming.enabled` | `true` | 关闭后不挂 `llm/stream` 监听 |
| `execution.enabled` | `true` | 关闭后不挂执行层（批量段与 notice 均不生效） |
| `execution.batch.enabled` | `false` | 批量建议段开关（显式开启才注册） |
| `execution.batch.order` | `9550` | 钳制到 `9550–9599` |
| `execution.batch.maxToolHints` | `4` | 段内可点名的工具数量（`0–12`） |
| `execution.notice` | `true` | 压缩后 notice（依赖批量段已注册） |
| `session.enabled` | `true` | 会话预算段开关 |
| `session.hardStop` | `false` | 超预算时是否尝试 `{ kind: 'reject' }` |
| `session.fallbackStepLimit` | `0` | 外部预算不可用时的自建步数上限；`0` = 永不触发 |
| `session.warnWithin` | `2` | 剩余步数 / 轮数 ≤ 此值时渲染提醒 |

## 兼容性

`engines.dsh` 以区间声明为 `>=0.1.7-rc.1 <0.2.2-0 || >=0.2.2-alpha.3 <0.2.3-0`。当前 npm 公开版本里落在区间内的是下列 20 个，其他公开版本（如 `0.2.2-alpha.2`、`0.2.3-alpha.*`）不在区间内，会被安装/加载门槛拒绝：

| 版本线 | 区间内且实测通过的版本 |
|---|---|
| `0.1.7` | `0.1.7-rc.1`、`0.1.7-rc.2` |
| `0.2.0` | `0.2.0-rc.1`、`0.2.0-rc.2` |
| `0.2.1` | `0.2.1-alpha.1`–`0.2.1-alpha.5`、`0.2.1-rc.1`–`0.2.1-rc.5` |
| `0.2.2` | `0.2.2-alpha.3`、`0.2.2-rc.1`–`0.2.2-rc.5` |

> [!WARNING]
> 区间里的新版本发布后会被自动放行，但没有逐版本实测。要只放行实测过的 20 个版本，就把 `engines.dsh` 换回精确版本清单。

这 20 个版本是用 [`dsh-plugin-health`](https://www.npmjs.com/package/dsh-plugin-health) 的 `smoke` 命令验证的（独立验证工具，不是运行时依赖）：

```sh
dsh-plugin-health smoke \
  --dsh-dir <该版本 @deepseek-ai/dsh 的安装目录> \
  --plugin dsh-efficiency-orchestrator@0.1.1 \
  --boot-only
```

- Cordis `4.1.0`（`peerDependencies` 声明为 `~4.1.0`）；
- Node.js `>=20`（构建与运行时依赖 `node:crypto`，产物为 ES2022 ESM）；
- 没有第三方运行时依赖，`@deepseek-ai/cordis` 只用于类型（`import type`）。

## 已知限制

- 内置的批量建议段和预算段文案是中文；工具 ID、配置键是英文。
- 接管范围固定为 `read ↔ ops_inspect_local_file`、`glob ↔ ops_glob`、`grep ↔ ops_grep`（`OPS_TOOL_PAIRS`），新增工具要同时扩这张表和 `aliasDefinition` 的透传字段。
- 宿主缺少 Agent 作用域注册面或 `agent.ctx` 时，Agent 路径只记录诊断并保留官方工具可见，profile 路径照常工作，插件不会因此挂掉；debug 日志会打印当前走的是 profile 路径还是 per-Agent 路径。
- 开了 `session.hardStop` 且预算超限后，该会话后续 `pre-step` 会一直被拒绝，直到会话预算状态重置（新会话或插件重载）；不需要时保持 `hardStop: false`。
- 外部预算探测是启发式的，会按 `turnLimit`、`maxTurns`、`maxUserTurns`、`maxRounds`、`roundLimit` 这些键名匹配 `settings` / `configEditor` / `agentPresets` 的可读配置；别的插件恰好用了同名字段就可能被当成显式轮数上限，介意时关掉 `session` 层。
- 检测到 `ops_inspect_local_file` / `ops_glob` / `ops_grep` 已被解析时，本插件不会注册、也不会掩码，替换语义交给外部实现。
- 没有 UI / 设置页：配置通过 bundle 行传入，插件不注册 Web 路由和客户端模块。
- 卸载或禁用后，OPS 别名、掩码和提示段全部撤销；重新启用会创建全新的调度器实例。

## 开发

```bash
npm install
npm run typecheck    # tsc --noEmit
npm run build        # tsc -> lib/
npm pack --dry-run   # 查看将被打包的文件
```

- `lib/` 必须在安装前构建，`lib/` 和 `node_modules/` 已在 `.gitignore` 里忽略；源码是 ES2022 ESM，开了 `verbatimModuleSyntax` 和 `isolatedModules`，相对导入都带 `.js` 扩展名（NodeNext 规则）。
- 提交前跑一下 `npm run typecheck`；CI（GitHub Actions）会执行 `npm install && npm run typecheck && npm run build && npm pack --dry-run`。

## 致谢与参考

本插件的设计与以下社区项目 / 规范相关，特此致谢（均为 MIT 许可或公开语义参考）：

- [dsh-no-loop-plugin](https://github.com/54nanmiao/dsh-no-loop-plugin) —— 流式推理熔断的信号模型（ritual / recycle / tail 与三档阈值），以及"block-end 必须落盘截断版"的关键经验。
- [dsh-batch-tool-calls](https://github.com/liancha22/dsh-batch-tool-calls) —— 静态提示段的定位（order 9500 一带）与"压缩后下一次 pre-step 插一条 notice"的通道设计。
- [dsh-ops](https://github.com/T-Auto/dsh-ops) —— OPS 工具命名与"仅当 OPS counterpart 可见时才隐藏官方工具"的替换语义。

> 本项目的检测器为独立 TypeScript 实现（并非上游源码的逐字拷贝），但信号模型受上述项目启发；若你继续分发本项目，请保留本节的致谢信息。

## License

[MIT](./LICENSE) © 2026 LAICH03
