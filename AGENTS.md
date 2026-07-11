# StrangeSort 开发指引

## 开发环境

项目使用 .NET 10 作为运行时。

用户基于 Visual Studio 的解决方案开发，解决方案内有下列项目：

* StrangeSort 项目。类型为 C# 类库。启用了 AOT 兼容性检查。包含所有核心代码逻辑。
* StrangeSortTest 项目。类型为 C# xUnit 测试项目。启用了 AOT 发布。用于对 StrangeSort 项目代码逻辑进行测试。

## README 文件和 wiki 目录

1. `README.md` 写项目介绍，快速开始指导和文档索引。
2. `wiki/` 写快速开始和算法使用教程。

## 公开行为契约

精确的公开 API 行为、边界条件和异常语义以 `docs/contracts/public-algorithm-behavior.md` 为准。修改公开行为时，必须同步更新该契约、测试以及受影响的 README 或 Wiki 文档；不要将奇异算法静默改造成正常排序算法。

## GitHub 仓库

该项目已经推送到 GitHub 上的 yhcedpn/StrangeSort 仓库，已经具备必要的操作权限。

## Agent skills

### Issue tracker

Issues and PRDs for this repo live as GitHub issues; use the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Use the default canonical labels: `needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, and `wontfix`. See `docs/agents/triage-labels.md`.

### Domain docs

This is a single-context repo using root `CONTEXT.md` and `docs/adr/`. See `docs/agents/domain.md`.

