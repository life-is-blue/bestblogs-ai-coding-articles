# bestblogs-ai-coding-articles

100 篇 AI Coding 精选文章归档仓库。

这个仓库只做三件事：
- 收集可读的 Markdown 文章
- 保持结构稳定、可检索
- 给后续 MCP/Agent 检索集成提供干净输入

不做的事：
- 不在这里做花哨网站
- 不把仓库变成“万能平台”
- 不引入和内容无关的复杂工具链

## 目录结构

- `articles/`: 文章正文（100 篇 Markdown）
- `docs/`: 仓库说明与集成说明
- `.gitignore`: 本地噪音文件忽略规则

## 使用方式

- 浏览文章：直接看 `articles/`
- 批量检索：配合 ripgrep，例如 `rg "Codex|Claude Code|Cursor" articles/`
- 二次集成：先看 `docs/integration-mcp.md`

## 维护原则（Linus 风格）

- 命名直接，不玩文字游戏
- 结构简单，能少一层就少一层
- 文档讲事实，不讲口号
- 任何改动都要回答一个问题：这是否让仓库更容易被人和机器使用？
