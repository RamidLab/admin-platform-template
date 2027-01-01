# AGENTS.md — admin-platform-template 模板族伞形指南

本文件是模板族的 AI 协作入口：只保留跨仓库共性、地图与统一约定；详细规范、技能与模板位于根 `.ai/`。三个子模板为独立仓库，以 Git 子模块固定在模板族总仓；进入任一子模板工作前，**以该子目录自己的 `AGENTS.md` 为权威**（`backend/AGENTS.md`、`frontend/AGENTS.md`、`mcp-service-template/AGENTS.md`）。第一次使用本模板族或要派生新平台，先读 [`docs/developer-handbook.md`](docs/developer-handbook.md)（拉取、跑通、AI 协作、改名换域、接真实服务与发布的自检清单）。

**读取协议**：任务开始时按以下读取顺序加载——本文件（入口与约定）→ `.ai/project/`（模板族项目层）→ `.ai/baseline/`（通用基线，按任务路由取规则与技能）→ `.ai/local/preferences.md`（个人本地偏好，若存在）。优先级：安全红线与硬门禁 > 项目层 > 通用基线 > 个人偏好；个人偏好只能改变个人习惯，不得放宽硬约束与验证门禁。规则详见 `.ai/baseline/rules/ai-collaboration.md`。首次接触（`.ai/local/preferences.md` 不存在或为空）时，先按 `.ai/baseline/skills/ai-init/SKILL.md` 的轻量流程初始化，再继续当前任务。对话变长、出现上下文压缩摘要或接手未完成任务时，先读 `.ai/local/current-task.md`（若存在），并可运行 `python .ai/baseline/scripts/context_brief.py` 重建约束与偏好锚点后再动手。

入门与演示用例见 [`README.md`](README.md) 与 [`docs/demo-walkthrough.md`](docs/demo-walkthrough.md)。

**全族提交、CHANGELOG、版本号、tag 与 Release 规范见 [`docs/git-workflow.md`](docs/git-workflow.md)**，
所有基于本模板创建/派生的项目沿用该规范；进入任何子模板开发前先读一遍。

**模板更新如何流向业务项目、业务项目发现问题后如何把通用修复回馈模板，见 [`docs/template-sync.md`](docs/template-sync.md)**；
公共层（前端公共包 / 后端 `packages/platform-core`）由模板维护，业务项目通过同步或版本依赖获取，不直接修改公共源码。

## AI 协作资产（模板总仓统一维护）

模板族的 AI 协作资产只在模板总仓根 `.ai/` 维护一份：`.ai/baseline/`（通用基线：规则、技能、模板、Playwright 复用工具、研发只读 MCP、上下文锚点与自测）与 `.ai/project/`（模板族项目层：存放约定与禁词表）。三个子模板仓不内置 `.ai/`，其 `AGENTS.md` 顶部指向本总仓的读取协议与 `.ai/` 路径。

- `.ai/local/`（个人偏好、任务检查点、Playwright 配置）与 `.ai/index/` 不入库；首次初始化运行 `python .ai/baseline/scripts/ai_init.py`。
- 修改基线或项目层后在本总仓运行 `python .ai/baseline/scripts/selftest.py`（9 项）与 `check_assets.py`；同一份基线可整体复制到业务项目的伞形仓，禁止在子模板仓另存基线副本。
- 各 AI 工具入口（`CLAUDE.md`、`.cursor/rules/ai-assets.mdc`、`.github/copilot-instructions.md`）与技能目录由适配脚本在总仓生成，不手工修改。
- 从模板派生新项目时，从本总仓取 `.ai/` 放到业务项目伞形仓根；项目专属约定写进该项目的 `AGENTS.md` 与 `.ai/project/`，不要写入通用基线。

## 地图

| 目录 | 层 | 栈 | 示例域 |
|---|---|---|---|
| `frontend/` | 中后台 UI | Node 24 · Vue 3.5 · Vite · TS · Ant Design Vue · pnpm + turborepo | `views/demo/product` 商品列表页 |
| `backend/` | 中后台 API | Python 3.14 · Django 6 · DRF · Celery · Redis(可选) · PostgreSQL/SQLite · MinIO(可选) · uv | `apps/demo_module` 商品 CRUD（权限码 `AC_2020xx`） |
| `mcp-service-template/` | 通用数据服务 | Python 3.12 · FastMCP 3 · SQLAlchemy async · Pydantic v2 · uv | `Product` + `ProductPrice`（权限码 `SM_*`） |

三者是**契约耦合**，不是代码耦合：前端只认 `{code, message, data}` 信封与权限码；
后端只认 MCP 的 `tools/call` 与 `GET /permissions`（HTTP proxy，不装对方的包）。

## 全族统一约定

- **包管理**：Python 一律 `uv`（`uv.lock` 入库）；前端一律 `pnpm`（`preinstall: only-allow pnpm`，锁文件禁手改，新依赖走 `pnpm-workspace.yaml` 的 `catalog`）。
- **提交信息**：`type(scope): 中文描述`；scope 用业务模块名（Python）或包名 / `project`（前端，commitlint 校验）；中文用正式书面语，保留技术标识，不写口语缩写。
- **历史线性**：功能/修复从 `main` 拉短分支，以 squash/rebase 合回，主链不保留 merge commit；禁止对共享分支强推（存量历史整理按 `docs/git-workflow.md` 第 6 节先备份并获确认）。
- **提交粒度**：一笔提交只做一个主题；版本号、锁文件、格式、诊断等平凡改动不单独成提交，随功能提交或版本收口提交走；不提交临时产物。
- **代码注释与提交信息禁止出现版本号（x.y.z / vX.Y.Z）与阶段标识（P1 / Phase N / v1、v2 迭代代号）**，版本只由版本文件、git tag 与 CHANGELOG 承载；指代历史改动时用语义词（"初版/扩展/proxy-only 改造"）。
- **CHANGELOG 是源头**（Keep a Changelog，英文小标题 + 中文条目），`AGENTS.md` / `README.md` / `docs/` 是派生；改完先更 CHANGELOG。每笔功能/修复/文档提交在自己的 diff 中带上对应条目，禁止事后单独提交“整理 CHANGELOG”。
- **Unreleased 先行**：开发途中的小增量一律挂 `## [Unreleased]`，不单独占版本号；发布批次最后一笔做版本收口（`Unreleased` 升为 `## [x.y.z] - YYYY-MM-DD` 并重建空 `Unreleased`），同步版本文件、compare 脚注与 `vX.Y.Z` tag，提交信息不写版本号。版本递增规则、版本文件清单、Release 规范与验收清单见 [`docs/git-workflow.md`](docs/git-workflow.md)。
- **Python 质量门**：`ruff check` + `ruff format`（line-length 100、双引号、isort 开）；`RUF001-003`（全角标点）**刻意 ignore**，中文注释是惯例，别去"修"这些报错。
- **测试零外部服务**：后端 SQLite + locmem 缓存（`DJANGO_ENV=testing`），前端 vitest + happy-dom。CI 不需要 Postgres / Redis / LDAP / 网络。
- **时间与语言**：后端 `USE_TZ=False`、`TIME_ZONE=Asia/Shanghai`，所有 datetime 一律 naive；注释/提交/CHANGELOG 中文为主，技术分类用英文。
- **Windows 铁律**：**禁止用 PowerShell 批量替换文件**（毁中文编码），批量改动用文件工具逐文件处理；新建含中文的测试/源文件用写文件工具而非 shell。

## 分层红线（本目录最高优先级）

模板 = 通用可复用资产。**不要往模板里堆公司专属逻辑**：品牌、内部审批流、专属业务字段、
特定站点/系统适配、硬编码的账号与地址。需要按需启用的能力一律走配置注入
（环境变量 / TOML / 注册表），由调用方传入，命名与对外文案保持中性。

- MCP 模板保持通用：它是中性的 FastMCP 服务，不该知道任何具体机构；
- 品牌、LDAP/JWT 接入细节、专属权限体系落在你自己的 fork 里；
- 确需分化时，把专属部分外迁到你自己的项目层，而不是在模板里加开关。

## 改名（三套都有脚本）

```bash
cd backend  && uv run python scripts/rename_project.py my_app --dry-run && ... --write
cd frontend && pnpm rename my-org --write
cd mcp-service-template && uv run python scripts/rename_project.py my_company --project my-company-mcp
```

脚本只替换字符串、不改目录结构；跑完按各自尾部提示重装依赖并跑一次测试。
**前端有几处载荷标识禁改**（样式/布局引擎在运行时按名解析）：`$namespace: 'vben'`、
`DEFAULT_NAMESPACE`、`--vben-*` CSS 变量、`__vben_main_content`、`_VBEN_ADMIN_PRO_APP_CONF_`。

## 会话收尾

每次改完照各子模板的习惯跑 `changelog-update` 式流程：总结变更 → 沉淀踩坑（现象/原因/解决/文件/教训）
→ 按 `docs/git-workflow.md` 写 CHANGELOG（每笔提交自带条目，不单独补整理提交）→ 发布批次收口时同步版本文件、tag、Release
→ 同步 AGENTS/README/docs。三套模板同源，通用模块的修复要同步回其它模板，
别让示例域在三处发生分化（现在三处都是"商品 Product"，这是刻意的）。
