# 🌌 GitHub Social Graph Action

Analyze a GitHub user's social network and automatically post a report as a PR comment or Job Summary.

分析 GitHub 用户的社交网络，自动将报告发布为 PR 评论或 Job Summary。

[![GitHub Marketplace](https://img.shields.io/badge/Marketplace-GitHub%20Social%20Graph-blue?logo=github)](https://github.com/marketplace/actions/github-social-graph)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## Features / 功能特性

- Analyzes followers, following, and mutual connections / 分析关注者、关注列表及互相关注关系
- Identifies top collaborators across repositories / 识别跨仓库的顶级协作者
- Recommends developers based on collaboration patterns / 基于协作模式推荐开发者
- Shows programming language distribution / 展示编程语言分布
- Posts a formatted Markdown report as a PR comment (auto-updates on re-run) / 将格式化 Markdown 报告发布为 PR 评论（重新运行时自动更新）
- Writes a summary to the GitHub Actions Job Summary page / 将摘要写入 GitHub Actions Job Summary 页面

---

## Usage / 使用方法

### Analyze PR author automatically / 自动分析 PR 作者

```yaml
name: Social Graph Analysis

on:
  pull_request:
    types: [opened, synchronize]

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      contents: read        # 读取仓库/贡献者数据；私有仓库需额外授权
      pull-requests: write  # 发布或更新 PR 评论
    steps:
      - uses: h1s97x/action-gh-social-graph@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

### Analyze a specific user manually / 手动分析指定用户

```yaml
name: Social Graph Analysis

on:
  workflow_dispatch:
    inputs:
      username:
        description: 'GitHub username to analyze'
        required: true

jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: h1s97x/action-gh-social-graph@v1
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
          username: ${{ github.event.inputs.username }}
          comment-on-pr: 'false'
```

### Use outputs in subsequent steps / 在后续步骤中使用输出

```yaml
- uses: h1s97x/action-gh-social-graph@v1
  id: graph
  with:
    github-token: ${{ secrets.GITHUB_TOKEN }}

- run: |
    echo "Total nodes: ${{ steps.graph.outputs.total-nodes }}"
    echo "Recommendations: ${{ steps.graph.outputs.recommendations }}"
```

---

## Inputs / 输入参数

| Input | Description / 说明 | Required / 必填 | Default / 默认值 |
|-------|---------------------|-----------------|------------------|
| `github-token` | GitHub token for API calls and PR comments / 用于 API 调用和 PR 评论的 Token | Yes / 是 | `${{ github.token }}` |
| `username` | GitHub username to analyze. Defaults to PR author / 要分析的用户名，默认为 PR 作者 | No / 否 | `''` |
| `max-followers` | Maximum number of followers **and** following to analyze (each capped separately) / 最多分析的关注者数量（关注者与关注中列表分别截断） | No / 否 | `50` |
| `max-repos` | Maximum number of repositories included in the graph and detailed analysis / 最多分析的仓库数量 | No / 否 | `15` |
| `comment-on-pr` | Post report as a PR comment / 将报告发布为 PR 评论 | No / 否 | `true` |

---

## Outputs / 输出参数

| Output | Description / 说明 |
|--------|--------------------|
| `report` | Generated Markdown report / 生成的 Markdown 报告 |
| `total-nodes` | Total number of graph nodes / 图谱总节点数 |
| `total-links` | Total number of graph links / 图谱总连接数 |
| `user-nodes` | Number of developer nodes / 开发者节点数 |
| `repo-nodes` | Number of repository nodes / 仓库节点数 |
| `recommendations` | Recommended developers (JSON array of logins) / 推荐开发者（JSON 数组） |

---

## Permissions / 权限

```yaml
permissions:
  contents: read        # read repository / contributor data / 读取仓库与贡献者数据
  pull-requests: write  # required for PR comments / PR 评论所需权限
```

### Token and fallback behavior / Token 与降级行为

- `github-token` defaults to the built-in `GITHUB_TOKEN`; with `contents: read` it can analyze public repository data, and with `pull-requests: write` it can post/update the PR comment. For private repositories, pass a PAT that can read them (the default token only sees repositories allowed by the workflow permissions). / `github-token` 默认使用内置 `GITHUB_TOKEN`；`contents: read` 可读取公开仓库数据，`pull-requests: write` 用于发布/更新 PR 评论。分析私有仓库请传入有读取权限的 PAT（默认 Token 只能看到 workflow 权限允许的仓库）。
- Stargazers are requested first with the `application/vnd.github.v3.star+json` media type. On 401/403 the action retries with the default media type, then anonymously for public repositories. If every attempt fails (for example a private repository without access), it logs a warning and omits star-based signals for that repository; the rest of the report is still generated. / 星标接口优先使用 `star+json` 媒体类型；遇到 401/403 会回退到默认媒体类型，再对公开仓库匿名重试。全部失败时（如无权限的私有仓库）只输出告警并跳过该仓库的星标信号，报告其余部分仍会生成。
- `max-followers` / `max-repos` must be non-negative integers; invalid values fail the step with a clear error. / 两个上限必须是非负整数，非法值会让步骤明确失败。

---

## Example Report Output / 示例报告输出

When triggered on a pull request, the action posts a comment like this:

触发后，Action 会在 PR 下发布如下评论：

> ## 🌌 GitHub Social Graph — @octocat
>
> ### 📊 Overview / 概览
>
> | Metric / 指标 | Value / 数值 |
> |---|---|
> | 👥 Developers / 开发者节点 | 42 |
> | 📦 Repositories / 仓库节点 | 10 |
> | 🔗 Connections / 关系连接 | 87 |
>
> ### 💻 Languages / 编程语言
>
> `TypeScript` ×12  `Python` ×8  `Go` ×5
>
> ### 🎯 Recommended Developers / 推荐关注

---

## Architecture & Data Flow / 架构与数据流

This action follows a clean **three-stage pipeline**: API fetch → analyze → report.

本 Action 采用清晰的**三阶段流水线**：数据获取（API）→ 分析（Analyzer）→ 报告（Reporter）。

```
 ┌────────────┐     ┌───────────────┐     ┌───────────────┐
 │   api.ts   │ ──▶ │  analyzer.ts  │ ──▶ │  reporter.ts  │
 │  (GitHub    │     │  (社交图谱分析) │     │ (Markdown 报告) │
 │   API 客户端) │     │               │     │               │
 └────────────┘     └───────────────┘     └───────────────┘
      │                    │                    │
  限流重试、            图谱构建、            报告生成、
  并发批处理            推荐与洞察            输出与发布
```

### Stage 1 — API Client (`src/lib/github/api.ts`) / 数据获取

- Wraps the GitHub REST API with typed methods (`getUser`, `getAllFollowers`, `getAllFollowing`, `getAllRepositories`) / 封装 GitHub REST API，提供类型化方法
- Implements **rate-limit aware retry** (429/5xx) and **concurrent batch fetching** to stay within limits / 实现**限流感知重试**与**并发批处理**，避免超出速率限制
- Exposes rate-limit info for monitoring / 暴露限流信息用于监控

### Stage 2 — Analyzer (`src/lib/github/analyzer.ts`) / 分析

- Builds a social graph (nodes & links) from users, followers, following and repositories / 由用户、关注者、关注及仓库构建社交图谱（节点与连接）
- Detects **mutual followers**, **top collaborators**, and **language distribution** / 识别互相关注、顶级协作者及语言分布
- Generates **developer recommendations** based on collaboration patterns / 基于协作模式生成开发者推荐

### Stage 3 — Reporter (`src/reporter.ts`) / 报告

- Turns the analysis result into a bilingual **Markdown report** / 将分析结果转换为中英双语 **Markdown 报告**
- Sets action **outputs** and writes a **Job Summary** / 设置 Action 输出并写入 Job Summary
- Posts the report as a **PR comment** (auto-updates on re-run) / 将报告发布为 **PR 评论**（重新运行时自动更新）

### Orchestration / 编排

- `src/index.ts` reads inputs, invokes the pipeline, and handles PR comment / summary delivery / `src/index.ts` 读取输入、调用流水线，并负责 PR 评论与摘要的发布
- Each stage is decoupled so components can be tested and extended independently / 各阶段解耦，便于独立测试与扩展

```yaml
# Data flow overview / 数据流总览
GitHub API ──▶ api.ts ──▶ analyzer.ts ──▶ reporter.ts ──▶ PR comment / Job Summary
```

---

## Rate Limits / 速率限制

The default `GITHUB_TOKEN` allows **5,000 API requests/hour**. For large networks, consider using a Personal Access Token with higher limits.

默认 `GITHUB_TOKEN` 每小时允许 **5,000 次** API 请求。对于大型网络，建议使用具有更高限额的 Personal Access Token。

```yaml
- uses: h1s97x/action-gh-social-graph@v1
  with:
    github-token: ${{ secrets.MY_GITHUB_TOKEN }}
```

---

## Contributing / 贡献

See [CONTRIBUTING.md](CONTRIBUTING.md) for development setup and contribution guidelines.

请参阅 [CONTRIBUTING.md](CONTRIBUTING.md) 了解开发环境配置和贡献指南。

---

## License / 许可证

[MIT](LICENSE) © [h1s97x](https://github.com/h1s97x)
