# MCP 集成建议（面向后续接入）

## 目标

让 AI Agent 可以基于本仓库进行稳定检索和引用。

## 最小集成方案

1. 把 `articles/` 作为只读语料目录。
2. 在外部检索层建立索引（标题、关键词、正文切片）。
3. 通过 MCP 暴露统一查询接口（例如：关键词检索、按主题召回、返回来源路径）。

## 与 git-library 的关系

建议把 `git-library` 当作检索中枢，本仓库作为一个数据源：
- `git-library`: 负责索引、检索、路由
- 本仓库: 负责内容存储与版本管理

## 已知数据主题

覆盖 Claude Code、Codex、Cursor 及大厂实践文章，适合作为 Agentic Coding 场景下的知识补充语料。

## 下一步

- 为 `articles/` 生成稳定 metadata（标题、语言、主题标签、来源、日期）。
- 增加一个可机器读取的清单文件（如 `docs/catalog.json` 或 `docs/catalog.csv`）。
