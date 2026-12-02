# fd-vertical-packs

> **属于 [寻数·萬星 Constellation 线](https://www.finddatatech.cloud/products/constellation)** — 以智能体相连的人——常驻、可达、可计量的服务。

> [English](README.md) · [简体中文](README.zh-CN.md)

FindData AI 平台（`craw.finddatatech.cloud`）与其 MCP registry 市场（`mcp.finddatatech.cloud`）的垂类包资产。

- `skills/<name>/SKILL.md` — 42 个技能（真源；多数已注册进 registry 并从平台 Store 安装）。其中四个是原先记录的行业入口：
  - `legal-contract-workflow` — 法律-合同（law-bench MCP）
  - `legal-case-workflow` — 法律-案件（fd-legal-search-mcp，可用时）
  - `stock-research-workflow` — 数据-股票（fd-open-data-mcp + fd-cn-report）
  - `china-macro-brief-workflow` — 数据-中国经济（fd-open-data-mcp + fd-cn-report）

  三个技能**有意不登记**（2026-11-22 盘点结论）：`format-conversion-elementized`、
  `legal-corpus-explorer`、`statute-lifecycle-tracker`。它们是 2026-11-10「识律 16 技能」
  那批进来的完整技能，但没有任何 pack / plugin 引用它们——registry 里加进去只会给冷启动
  增加负担。等某个 pack 收编时再注册。`agent-graph-gate` 同理：它是
  `plugins/finddata-coding-crew/` 的组成部分，随那个 plugin 分发。
- `agents.json` — 云端 agent 目录（`AGENTS_CONFIG_URL`）：三个 chat 模式 pack agent。凭据一律是环境变量引用；本仓不含秘密。
- `registry-groups.json` — 平台角色可见性映射的参考副本（活副本是 fd-infra-deploy 里的 ConfigMap）。

## ZCode 插件市场（`marketplace.json`）

本仓根目录的 `marketplace.json` 声明了一个可直接在 ZCode 里添加的插件市场：
**Settings → Plugin Marketplace → Add → Add Plugin Marketplace** →
粘贴 `https://github.com/FindDataTechnology/fd-vertical-packs`。

- `plugins/finddata-coding-crew/` — v2 五角色团队（planner、explorer、implementer、merger、verifier）**加上** team-v3 新增的三个角色：`relay` 度量模型路径并发放本轮并发宽度，`contractor` 把公开接口钉到一份机器可读契约，`sentry` 以真实存在的产物为合并门。

  **一个 agent 目录不能同时服务两套名册。** team-v3 收窄了部分授权（merger `[Read, Write]`，verifier/sentry `[Read, Bash]`，implementer 无 `MultiEdit`），并给 planner `Glob`，而 v2 名册声明的是这些文件当前携带的更宽集合。所以插件的工具授权跟随 **v2**；若把它指向 `roster/team-v3.yaml`，`fd-agent-graph bind --check-host` 会对四个重叠角色报 `binding.host.tools-drift`——那是名册不匹配，不是 agent 坏了。纯 v3 团队请改为生成定义：

  ```bash
  cd fd-agent-graph
  PYTHONPATH=. python3 -m fd_agent_graph.cli export --manifest roster/team-v3.yaml --out ./agents-v3
  ```

  无论发布哪种配对都要检查：`bind --manifest <roster> --host-agents <dir>` 在发布前必须报 0 错误。
  `tools`、`disallowedTools`、`skills`、`mcpServers`、`thoughtLevel` 与 `color` 是宿主会解析并强制执行的 agent frontmatter 字段。**记忆权限不在其中**——它在正文里以散文陈述（本宿主的 `memory` 字段选择目录范围，不是权限），所以那一行当指导看，不要当强制约束。
- 该团队的 `agent-graph-gate` 技能也单独发布在 `skills/agent-graph-gate/`：它在派发前检查 agent 协作图的形状——端口类型兼容、效应声明与花费护栏、重试幂等，以及合并点是否会丢掉某分支的约束。

团队名册的真源是 `fd-agent-graph` 包的 `roster/finddata-coding.yaml`；`plugins/finddata-coding-crew/agents/*.md` 由它生成（`fd-agent-graph export`），漂移时单测会失败。

演示手册：paas 仓（fd-craw-private）的 `docs/vertical-packs.md`。