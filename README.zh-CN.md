<p align="center">
  <img src="./assets/logo.svg" width="76" height="76" alt="Rigor Logo" />
</p>

<h1 align="center">Rigor</h1>

<p align="center">
  <strong>适用于 Antigravity 的模型无关工程交付流（<code>/rigor</code>）与独立旗舰审计插件（<code>/audit</code>）——三档模型自动路由、风险自适应门禁、原生 Swarm 并行开发与温缓存复审。</strong>
</p>

<p align="center">
  <a href="https://github.com/LAwLi3tCoding/rigor/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="License: MIT" /></a>
  <img src="https://img.shields.io/badge/platform-Antigravity-0EA5E9.svg" alt="Antigravity Plugin" />
  <img src="https://img.shields.io/badge/version-0.4.1-06B6D4.svg" alt="Version 0.4.1" />
  <img src="https://img.shields.io/badge/model%20lock--in-none-22C55E.svg" alt="Zero Model Lock-in" />
</p>

<p align="center">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="#快速开始">快速开始</a> ·
  <a href="#为什么用-rigor">为什么用 Rigor</a> ·
  <a href="#工作流程">工作流程</a> ·
  <a href="#三档模型路由策略">模型路由</a> ·
  <a href="#审计红线与安全护栏">审计红线</a> ·
  <a href="#性能与缓存优化">性能与缓存</a> ·
  <a href="#命令参考">命令参考</a>
</p>

---

**Rigor** 是一个轻量的 Antigravity 插件，把**日常高频编码**与**独立、磁盘优先的旗舰深度审计**清晰解耦——既避免全程绑定重型 Orchestrator 带来的延迟与配额消耗，也避免裸跑 `/swarm` 时多个子 Agent 互相放水、漏项交付。

- **执行前公示三档模型**：动态解析并在对话开头展示 **当前模型（Current）**（协调与核心开发）、**旗舰模型（Flagship）**（独立只读审计）与 **轻量模型（Lightweight）**（高 effort 快档，承接机械化与详尽方案的并行切片）。
- **风险自适应 Gate 1 + 必选 Gate 2**：架构改造、公共契约变更或多切片并行任务先过 Gate 1 方案审计；方向清晰的单切片中小改动直接跳过 Gate 1，走快速通道并在开发完成后过冷启动 Gate 2 兜底。
- **R1 冷启动，R2 温复用**：R1 坚持冷启动（不继承主会话历史），杜绝作者盲区；需要复审时直接唤醒处于 `waiting` 状态的同一 R1 审计员，只传增量改动吃满 KV 缓存，不再从零重翻整个仓库。
- **需求完备性与防偷懒拦截**：Gate 2 逐条核对验收清单在磁盘上的真实实现状态（IMPLEMENTED / PARTIAL / MISSING / STUBBED），直接拦截 TODO/空桩、假测试、幻觉宣称以及协调员静默驳回 P0/P1。

---

## 快速开始

### 安装

```bash
# 方式一：Antigravity CLI（推荐）
git clone https://github.com/LAwLi3tCoding/rigor.git
agy plugin install ./rigor

# 方式二：直接安装到全局插件目录
git clone https://github.com/LAwLi3tCoding/rigor.git ~/.gemini/config/plugins/rigor
```

安装后在下一轮对话自动生效，提供 `/rigor` 与 `/audit` 两个命令（无常驻全局规则，平时零开销）。常用管理与更新命令：

```bash
agy plugin enable rigor
agy plugin disable rigor
cd rigor && git pull && agy plugin install .
```

### 日常使用

```text
/rigor 重构认证令牌刷新链路以支持并发调用
/rigor full 重新设计存储 Schema 并迁移所有服务适配器
/audit diff
```

---

## 为什么用 Rigor

| 维度 | 单均衡模型（如单跑 Neon） | 裸跑 `/swarm` | Orchestrator 模式 | **Rigor（`/rigor` 与 `/audit`）** |
|---|---|---|---|---|
| **日常响应速度** | 快 | 快 | 慢（每轮规划/交接都等重模型） | **快**（仅在关键门禁启用旗舰；小中改动自动跳过 Gate 1） |
| **配额与缓存效率** | 最高 | 不稳定 | 长会话消耗大 | **高**（R2 温复用热缓存、快档分担机械切片、静前动后前缀复用） |
| **独立性与防盲区** | 弱（自审受作者先入为主影响） | 弱（同档位 worker 互相报喜） | 中（共享连续编排上下文） | **强**（R1 冷启动只读旗舰审计，禁止静默驳回 P0/P1） |
| **完备性与防偷懒** | 无强制校验 | 易出现部分合入与并发测试撞车 | 依赖规划器自律 | **硬拦截**（磁盘优先逐条验收矩阵 + 合入后串行全量验证） |
| **并行开发能力** | 手动 | 原生，但缺门禁保护 | 与手动 `/swarm` 叠床架屋 | **原生 `/swarm`**（共享契约先行 -> 独占文件 `share` 并行 -> 串行验证） |
| **闲置开销** | 无 | 无 | 选中即常驻 | **零开销**（仅按需加载的 progressive-disclosure skills） |

---

## 工作流程

```mermaid
flowchart TD
    P0["Phase 0：锁定并公示三档模型 — Current / Flagship / Lightweight"]
    P1["Phase 1：协调员摸排 — 影响面分析、编号验收清单与 Gate 1 路由决策"]
    G1["Phase 2（Gate 1）：冷启动旗舰方案与路由审计 — 有 P0/P1 时 R2 温复用"]
    P3["Phase 3：开发与验证 — 单小分片直做，或原生 Swarm 并行（Current + Lightweight）<br/>合入后立即清理 worker -> 统一串行验证 -> 快速 Pre-Flight 自检"]
    G2["Phase 4（Gate 2，必选）：冷启动旗舰 Diff 与完备性审计 — 有 P0/P1 时 R2 温复用"]
    P5["Phase 5：收尾汇报 — 清理审计员、验收矩阵、验证结果与争议 P0/P1 透明披露"]

    P0 --> P1
    P1 -->|"架构 / 契约 / 多切片 / full"| G1
    P1 -->|"方向清晰的小中改动快路径"| P3
    G1 -->|PASS| P3
    P3 --> G2
    G2 -->|PASS| P5
```

### 一次典型执行输出

```text
Phase 0 模型阵容：
- Current Model（协调与核心实现）：gemini-4-neon-high
- Flagship Model（Gate 1 & Gate 2 独立审计）：gemini-4-carbon-high
- Lightweight Model（机械/细规并行切片）：gemini-helium-xhigh

Gate 2 完备性验收矩阵（基于磁盘核验）：
| ID | 状态        | 代码证据                           |
|----|-------------|------------------------------------|
| A1 | IMPLEMENTED | src/auth/refresh.ts:42-89          |
| A2 | IMPLEMENTED | src/auth/lock.ts:15-61             |
| A3 | IMPLEMENTED | tests/auth/refresh.test.ts:104-148 |
裁决：PASS
```

---

## 三档模型路由策略

Rigor 不硬编码具体模型版本号。进入 **Phase 0** 时，并行调用 `swarm` 的 `models`（`all: true`）与 `status`：若接口提供显式能力分级元数据则优先使用；仅返回按字母排序的模型 ID、展示名与配额时，按以下非穷举分层线索动态映射（严禁凭字母序或 `xhigh` 标签猜旗舰；遇到表外新代号先查实时文档或一行确认）：

| 角色 | 职责 | 分层线索与挑选规则 |
|---|---|---|
| **Current（当前模型）** | 协调规划、共享契约、复杂核心开发、单切片直做 | 沿用当前主会话模型（通常为主力档：`neon`、`opus`、`sol`；永不篡改会话设置；核心并行 worker 省略 `model` 即继承） |
| **Flagship（旗舰模型）** | Gate 1 方案/路由审计与 Gate 2 Diff/完备性审计 | 旗舰档（`carbon`、`astra`、`fable`，排除 `*orchestrator*`）-> 同档优先 Gemini 家族（`carbon`）-> 取最高可用 effort（`xhigh` > `high` > `medium` > `low`）；仅当无旗舰配额时回退主力档 |
| **Lightweight（轻量模型）** | 机械化模板改动与 Gate 1 审批通过的详尽方案并行切片（仅审计模式标注 `N/A`） | 必须严格轻于当前模型：快档（`helium`、`flash`、`haiku`、`terra`、`luna`，排除 `*orchestrator*`、`*lite*`、`*nano*`）且 **effort 不低于 `high`**（`xhigh` > `high`，禁用 `medium`/`low`）-> 优先 Gemini 家族（`helium`/`flash`）-> 无符合条件快档时安全回退为同当前模型 |

> **典型示例：** 当主会话为 *Gemini Neon (High)* 时，Phase 0 自动锁定 **Current** = `gemini-4-neon-high`、**Flagship** = `gemini-4-carbon-high`、**Lightweight** = `gemini-helium-xhigh`。支持通过 `model=<id>`（或 `auditor=<id>`）覆盖旗舰模型、`light=<id>` 覆盖轻量模型。若轻量 worker 偏离规范或在 Gate 2 触发逻辑类 P0/P1，自动升级回当前模型接手。

---

## 审计红线与安全护栏

`/rigor` 与 `/audit` 共用同一套磁盘优先的 **Findings-First Audit Bar**：

- **磁盘优先核验与完备性矩阵**：审计员必须直接读磁盘文件、`git diff` 与原始命令输出，不轻信口头总结。验收清单中任何核心项出现缺失、部分实现、占位或未经同意降级，一律判为阻塞级 P0。
- **防偷懒、防幻觉与验证真实性**：拦截新增 TODO/FIXME/空实现、生产路径硬编码假返回值、只修 happy path 漏掉兄弟调用方、删改/跳过测试断言、仅测 mock 绕过真实改动路径，以及无代码依据的 API/配置/验证宣称。
- **高信噪比与反膨胀**：每条发现必须包含级别（P0/P1/P2）、位置、可达触发路径、违背的契约及最小修复方案；单轮一次报全所有 P0/P1；过滤真实调用不可达的假想边界与过度防御补丁；P2 最多保留 5 条高价值建议。
- **禁止静默驳回 P0/P1**：协调员不得私自吞掉旗舰审计员报出的 P0/P1。认为误报必须拿出硬代码/运行反证并在最终汇报原样披露，存在真实权衡时升级给用户决策。
- **合入后串行验证与干净生命周期**：并行 `workspace: "share"` worker 的独立自报不作为最终结论；全部合入主工作区后立即 `kill` Phase 3 执行 worker（避免 Gate 2 修复打回陈旧 worktree），并在统一工作区串行跑完验证后再进 Gate 2。
- **受控迭代与默认只读**：自动修复-复审上限为 **2 轮**（仅剩细微验证残留时最多 3 轮）；`/audit` 默认只读，仅在显式要求修复时改代码；旗舰配额受限时自动切下一档旗舰，绝不静默退化为主会话自审。

---

## 性能与缓存优化

- **风险自适应 Gate 1 与单小分片直做**：方向明确的单切片改动自动跳过 Gate 1、在主会话直接完成（避免冷启动 worker 与合入开销），仅保留必选冷启动 Gate 2，端到端耗时减半。
- **R1 冷启动 + R2 温缓存增量复审**：R1 审计员审完留在 `waiting` 状态（空闲零成本）；修完所有 R1 确认问题后再一次性唤醒原 R1 审计员，只传变更范围与复测输出（不重贴未改动的长背景），直吃热 KV 缓存，且未提交场景不强迫额外打 git commit。
- **缓存友好的原生 `swarm` 并行**：把只跑 1–2 轮的细碎机械活合并为 2–4 个较厚的多轮分片，避免短命 worker 反复冷写；同型号并发的 `brief` 坚持「共享规则/契约/Audit Bar 放前、分片差异放尾（优先 `tasks` 注入）」，最大化跨 worker 前缀缓存命中。
- **低轮次摸排与日志瘦身**：纯事实上下文索引包大幅减少冷启动旗舰找文件轮次；Gate 2 前快模型 Pre-Flight 拦掉低级漏项；15+ 文件跨模块大改动支持 2–3 个域分片并行严审（严格与逻辑合并裁决）；超长验证日志落盘临时文件，保护主会话热缓存不膨胀。

---

## 命令参考

| 命令 | 模式 | 说明 |
|---|---|---|
| `/rigor <task>` | 自适应 Phase 0–5 | 公示三档模型 -> 计划与验收清单 -> Gate 1（架构/契约/多切片自动启用，小中改动跳过）-> 开发与串行验证 -> 必选 Gate 2（R2 温复用）-> 汇报。 |
| `/rigor full <task>` | 完整双门禁 | 无论改动大小，强制执行 Gate 1 方案审计与 Gate 2 Diff 审计。 |
| `/rigor plan [target]` | 仅 Gate 1 | 仅对方案或设计执行独立冷启动审计。 |
| `/rigor diff [range]` | 仅 Gate 2 | 仅对现有改动执行独立冷启动 Diff 与完备性审计。 |
| `/audit [target]` | 独立审计（自动） | 根据工作区状态自动识别 plan 或 diff，执行单次旗舰只读审计。 |
| `/audit plan [target]` | 独立方案审计 | 对方案、RFC 或架构设计做独立只读审计。 |
| `/audit diff [range]` | 独立 Diff 审计 | 对未提交改动或指定 git 范围（`merge-base..HEAD`）做独立只读审计。 |

### 示例

```text
/rigor 重构认证令牌刷新链路以支持并发调用
/rigor full 重新设计存储引擎并迁移所有服务适配器
/rigor plan 写代码前先评审这份数据库迁移方案
/rigor diff origin/main..HEAD
/rigor light=<fast-model-id> 将 12 个服务配置批量迁移到 v2 schema
/audit diff
/audit diff origin/main..HEAD and fix
/audit plan model=<explicit-model-id>
```

---

## 目录结构与校验

```text
rigor/
├── plugin.json               # Antigravity 插件清单
├── assets/logo.svg           # 插件图标（128x128 透明 SVG）
├── skills/
│   ├── rigor/SKILL.md        # /rigor 自适应审计交付工作流
│   └── audit/SKILL.md        # /audit 独立旗舰审计工作流
├── README.md                 # 英文文档
├── README.zh-CN.md           # 简体中文文档
└── LICENSE
```

发布前使用严格校验检查插件完整性：

```bash
agy plugin validate --strict .
```

## 开源协议

[MIT](./LICENSE)
