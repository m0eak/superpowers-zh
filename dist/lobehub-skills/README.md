# dist/lobehub-skills

机器生成的 LobeHub 可导入 skill，请勿手改；每次同步上游会全量重写。

## 推荐：一次导入（合集入口）

本目录根的 `SKILL.md`（`superpowers-zh-bundle`）是 20 合一入口：内含全部子技能的
路由表 + 使用协议。只导入这一个，激活后按表格加载对应子文件夹的 SKILL.md；
若导入时子目录未被捆绑，表格同时提供 raw 直链兜底。

```
https://github.com/m0eak/superpowers-zh/blob/main/dist/lobehub-skills/SKILL.md
```

## 可选：逐个导入（路由更精准）

单个 skill 导入 URL 形如：

```
https://github.com/m0eak/superpowers-zh/blob/main/dist/lobehub-skills/<name>/SKILL.md
```

生成时间：2026-12-01  来源：superpowers-zh@0bec1f1  共 21 个。

| skill | version | 资源 |
|---|---|---|
| brainstorming | 1.9.1+lobe.2026-12-01 | builder-check-prompt.md, scripts/frame-template.html, scripts/helper.js, scripts/server.cjs, scripts/start-server.sh, scripts/stop-server.sh, visual-companion.md |
| chinese-code-review | 1.9.1+lobe.2026-12-01 | — |
| chinese-commit-conventions | 1.9.1+lobe.2026-12-01 | — |
| chinese-documentation | 1.9.1+lobe.2026-12-01 | — |
| chinese-git-workflow | 1.9.1+lobe.2026-12-01 | — |
| diagnosing-superpowers | 1.9.1+lobe.2026-12-01 | prompts/analyst-common.md, prompts/cost-and-time.md, prompts/plan-adherence.md, prompts/quality-evidence.md, prompts/repeated-work.md, prompts/request-conflicts.md, prompts/scrub-audit.md, prompts/scrub.md, prompts/similar-session.md, prompts/skill-timeline.md, prompts/stumbles.md, references/context-safety.md, references/github-issues.md, references/redaction-policy.md, references/session-discovery.md, templates/bundle-README.md, templates/case.md, templates/issue.md, templates/report.md |
| dispatching-parallel-agents | 1.9.1+lobe.2026-12-01 | — |
| executing-plans | 1.9.1+lobe.2026-12-01 | scripts/task-done, scripts/task-start |
| finishing-a-development-branch | 1.9.1+lobe.2026-12-01 | — |
| mcp-builder | 1.9.1+lobe.2026-12-01 | — |
| receiving-code-review | 1.9.1+lobe.2026-12-01 | — |
| requesting-code-review | 1.9.1+lobe.2026-12-01 | code-reviewer.md |
| subagent-driven-development | 1.9.1+lobe.2026-12-01 | implementer-prompt.md, re-review-prompt.md, references/example-workflow.md, references/final-review.md, references/finishing.md, references/fix-loop.md, references/preflight-and-resuming.md, references/report-handling.md, scripts/review-package, scripts/sdd-repo, scripts/sdd-workspace, scripts/task-brief, task-reviewer-prompt.md |
| systematic-debugging | 1.9.1+lobe.2026-12-01 | condition-based-waiting-example.ts, condition-based-waiting.md, defense-in-depth.md, find-polluter.sh, root-cause-tracing.md |
| test-driven-development | 1.9.1+lobe.2026-12-01 | writing-good-tests.md |
| using-git-worktrees | 1.9.1+lobe.2026-12-01 | — |
| using-superpowers | 1.9.1+lobe.2026-12-01 | references/antigravity-tools.md, references/claude-code-tools.md, references/codex-tools.md, references/copilot-tools.md, references/gemini-tools.md, references/hermes-tools.md, references/muse-tools.md, references/pi-tools.md, references/qoder-tools.md |
| verification-before-completion | 1.9.1+lobe.2026-12-01 | — |
| workflow-runner | 1.9.1+lobe.2026-12-01 | — |
| writing-plans | 1.9.1+lobe.2026-12-01 | — |
| writing-skills | 1.9.1+lobe.2026-12-01 | anthropic-best-practices.md, examples/CLAUDE_MD_TESTING.md, graphviz-conventions.dot, persuasion-principles.md, references/bulletproofing.md, references/discovery.md, references/flowcharts.md, references/skill-template.md, render-graphs.js, testing-skills-with-subagents.md |
