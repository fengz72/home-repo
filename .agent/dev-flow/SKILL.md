---
name: dev-flow
description: 'Universal development & delivery workflow (plan → execute on local or remote SSH/Docker via configured Executor → review by Reviewer A & optional Reviewer B → deliver/PR). Triggers: /dev-flow, /ship, "implement in <env>", "让 foreman 做", "发到容器里做".'
---

# dev-flow（通用研发工作流）

按 **规划 → 委派执行 → 检视 → 交付** 闭环推进工程任务；仅几行的微调可直接处理，无需派发。

## 0. 角色绑定（换模型 / 换执行器只改此处）
- **Orchestrator / Reviewer A**：当前会话模型（当前为 T3 Code 中的 Gemini），负责拆解、需求对齐检视与最终仲裁。
- **Executor**：`pi-foreman` MCP（本机统一用 `env="local"`，远端用对应 SSH/Docker 环境；`foreman_envs/run/send/wait/inspect/read`）。
- **Reviewer B**：`disabled`（可选第二独立检视者；未来接入 Codex / GPT 等时在此填写调用方式，中大型任务在 plan 与 diff 阶段触发）。

## 1. 路由与规划
1. 先调 `foreman_envs()` 确认目标环境、默认 `cwd`、`readOnly` 与 `workspaces[].role`（本机选 `"local"`，按需传 `cwd`）。
2. **小任务**（≤2 文件、无公共接口变更、或用户要求直接做）→ `foreman_run(..., mode="execute")`。
3. **中大型任务** → `foreman_run(..., mode="plan")`（物理锁定 `write/edit`）→ 拿到 `plan` 后由 **Reviewer A** 自审（若 **Reviewer B** 非 `disabled`，同步交其独立审阅）→ 按「阻断 / 建议 / 可忽略」仲裁，有阻断项则 `foreman_send(F, 修订意见)`（不传 `mode` 保持锁定）→ 确认后再 `foreman_send(F, "开始实现", mode="execute")` 解锁执行；遇重大架构分歧再问用户。
4. 同仓库并发修改传 `worktree: true`。

## 2. 执行与等待循环
- `running` → 循环 `foreman_wait`（勿重复 `foreman_run`；重试复用同一 `requestId`）。
- `needs_decision` → 将 `decision.question` 与 `options` 原样转问用户，回填 `foreman_send`。
- `needs_mentor` → **不打扰用户**，由 Orchestrator 直接用 `foreman_inspect` / `foreman_read` 排查后经 `foreman_send` 给出指导。
- `failed` / `aborted` → 结合 `errorReason` 决定 `foreman_send` 续跑或汇报用户。

## 3. 执行者内置协同能力（按需在 task 中指派）
- **并行子任务**：让执行者用 `spawn`（可选 `role: scout|worker|reviewer`、`worktree: true`）+ `collect_spawn`。
- **长期会话互通**：让执行者用 `intercom`（`roster` 查在线状态、`ask` 阻塞问答、`send` 支持 `followUp` / `silent` / `steer`、`cancel` 撤回）。
- **联网与顾问**：执行者自带宿主机 `web_search` / `fetch_content` 及已配置的 `ask_teacher`（结果随 `consultations[]` 返回）。

## 4. 检视、交付与红线
- 拿到 `done` 后，用 `foreman_inspect(env, "diff" | "status")`、`foreman_read` 与 `artifacts.testSummary` 提取改动与测试证据，由 **Reviewer A** 检视（若 **Reviewer B** 非 `disabled`，将 diff 与改动清单交给 B 独立复审，再由 A 仲裁）；有阻断问题直接 `foreman_send(F, 修改意见)` 返工复检。
- 若 `artifacts.prUrl` 为空且存在 `artifacts.branch`，在宿主机用 `gh pr create` 创建 PR，并在总结中给出需求、方案、检视结论、实测结果与链接。
- 只用 `foreman_inspect` / `foreman_read` 查看必要片段，**不拉整段会话日志**；不在 `readOnly` 环境期待写文件；严禁把密钥/token 写入任务、PR 或日志。
