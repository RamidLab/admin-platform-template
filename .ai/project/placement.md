---
title: 模板族存放约定
owner: template
last_verified: 2027-01-01
---

# 存放约定（admin-platform-template）

- 模板总仓只承载跨仓共性内容：根 `README.md`、`AGENTS.md`、`docs/`、`.ai/` 与子模块 gitlink；三个子模板（`backend/`、`frontend/`、`mcp-service-template/`）为独立仓库，由总仓以 Git 子模块固定版本。
- AI 资产唯一维护点为总仓 `.ai/`：`.ai/baseline/`（通用基线）、`.ai/project/`（模板族项目层：本文件与禁词表）、`.ai/local/`（个人本地，不入库）；子模板仓不内置 `.ai/`，其 `AGENTS.md` 顶部指向总仓读取协议。
- 总仓文档：`docs/developer-handbook.md`（开发者手册：拉取、跑通、AI 协作、改名换域与发布）、`docs/git-workflow.md`（提交、版本与 Release 规范）、`docs/template-sync.md`（模板同步与 AI 资产）、`docs/demo-walkthrough.md`（示例业务走查）、`docs/ui-design-language.md`（前端设计语言）、`docs/templates/`（可复制模板）。
- 各子模板内部目录与分层（公共层 / 壳与示例 / 业务层）以其 `AGENTS.md` 为准；模板族公共层只改子模板源仓库并按子模板 CHANGELOG 流程提交，不在总仓留副本。
- 运行产物、备份、导出包与临时日志不入库。
