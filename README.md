# admin-platform-template — 通用中后台模板族

三套互相咬合的工程模板，从一套生产环境在用的中后台平台里抽离出来：
**前端中后台 + 后端 API + 通用 MCP 数据服务**。它们共用同一套工程约定
（分层配置、自动权限码、统一响应信封、CHANGELOG/发版习惯），所以可以整族端走，也可以单独取一套。

模板族以伞形仓库组织：本仓库承载跨仓文档与统一的 AI 协作资产（`.ai/`），三个子模板仓通过 Git 子模块固定在明确版本上。

**第一次使用请先读 [`docs/developer-handbook.md`](docs/developer-handbook.md)**：从总仓拉取全部子模块、跑通三套模板、与 AI 协作开发、改名换域接入真实服务到发布的完整手册与自检清单。

三套模板共用同一个示例域 —— **商品（Product）**：MCP 模板里是 `Product + ProductPrice` 两张表，
后端模板里是 `apps/demo_module` 的商品 CRUD，前端模板里是 `views/demo/product` 的列表页。
沿着这一条业务线读三个仓库，就能看到同一个实体在三层各自的标准写法。

## 目录

| 目录 | 定位 | 技术栈 | 一句话 |
|---|---|---|---|
| [`backend/`](backend/) | 中后台 API | Python 3.14 · Django 6 · DRF · Celery · Redis · PostgreSQL/SQLite · MinIO · **uv** | 认证 + RBAC + 菜单 + 文件 + 定时任务的完整骨架，零外部服务也能启动 |
| [`frontend/`](frontend/) | 中后台 UI | Node 24 · Vue 3.5 · Vite · TypeScript · Ant Design Vue · pnpm + turborepo | Vben 风格的 monorepo，自带 Nitro mock，不接后端也能跑通登录和示例页 |
| [`mcp-service-template/`](mcp-service-template/) | 通用数据服务 MCP | Python 3.12 · FastMCP 3 · SQLAlchemy async · Pydantic v2 · **uv** | 注册表驱动的 CRUD MCP 服务，一行注册实体即得增删改查工具 |

```
        ┌──────────────────────┐   HTTP /api（dev 走 Vite 代理，部署走 nginx 反代）
        │  frontend            │ ─────────────────┐
        │  Vue3 + Ant Design   │                  │
        └──────────────────────┘                  ▼
                                       ┌──────────────────────────┐
                                       │  backend  Django + DRF   │
                                       │  JWT · RBAC(AC_*) · Celery│
                                       └────────────┬─────────────┘
                                                    │ proxy（HTTP JSON-RPC）
                                                    ▼
                                   ┌─────────────────────────────────┐
                                   │  mcp-service-template           │
                                   │  FastMCP · SM_* 权限码 · CRUD   │
                                   └─────────────────────────────────┘
```

三者的耦合是**契约级**而不是代码级：前端只认后端的 `{code, message, data}` 信封和菜单/权限码；
后端只认 MCP 服务的 `tools/call` 与 `GET /permissions`。任何一方都可以单独替换。

## 五分钟跑通

详见 [`docs/demo-walkthrough.md`](docs/demo-walkthrough.md)。最短路径（只要前端界面）：

```bash
cd frontend
pnpm install
pnpm dev:antd          # http://localhost:5666，mock 模式开箱可登录
```

加上后端：

```bash
cd backend
uv venv && uv sync
uv run python manage.py init_system
uv run python manage.py init_local_admin --username admin --password '<PASSWORD>'
uv run python manage.py init_demo_data
uv run python manage.py runserver      # http://localhost:8000/api
```

## 工程约定（三套一致）

- **包管理**：Python 一律 `uv`（`uv.lock` 入库），前端一律 `pnpm`（`preinstall: only-allow pnpm`，锁文件不手改）。
- **Python 质量门**：`ruff check` + `ruff format`（line-length 100、双引号、isort）；`RUF001-003` 全角标点**刻意 ignore**，代码内中文注释是惯例。
- **提交信息**：`type(scope): 中文描述`；type 取 `feat/fix/perf/refactor/style/docs/chore`；前端 scope 必须是包名或 `project`（commitlint 校验）。
- **代码注释与提交信息里不出现版本号（x.y.z）和阶段标识（P1/Phase N）**，版本只由 `pyproject.toml` / `package.json`、git tag 与 CHANGELOG 承载。
- **CHANGELOG 是源头**（Keep a Changelog：英文小标题 + 中文条目），README / AGENTS / docs 是派生；改完先更 CHANGELOG。
- **Unreleased 先行**：开发途中的小增量统一挂 `## [Unreleased]`，不单独占版本号；阶段性收口时再升格为正式版本节并打 tag。
- **测试零外部服务**：后端用内存/文件 SQLite + locmem 缓存；前端 vitest 走 happy-dom。CI 不需要 Postgres/Redis/LDAP。

完整规范见 [`docs/git-workflow.md`](docs/git-workflow.md)：提交信息、线性历史、CHANGELOG 逐提交写法、版本号规则与版本收口、tag / Release 多远端同步、存量仓库历史整理步骤与发布前验收清单。可直接复制的模板在 [`docs/templates/`](docs/templates/)；基于模板创建新项目时请一并保留该规范文档（或按项目实际替换其中的 compare 链接与远端说明）。

模板与派生项目之间的更新同步、业务项目向模板回馈通用修复的职责边界、操作步骤与检查清单见 [`docs/template-sync.md`](docs/template-sync.md)；基于模板创建项目时请与 `git-workflow.md` 一并保留。

前端 UI 设计语言、`@vben/common-ui` 的 `ui-kit` 组件、全局样式类与标准页面组装公式见 [`docs/ui-design-language.md`](docs/ui-design-language.md)；基于模板开发中后台页面时直接沿用，不另起一套组件库。

## AI 协作资产

团队 AI 协作资产（通用基线 `.ai/baseline/` 与模板族项目层 `.ai/project/`）只在模板总仓根维护一份，三个子模板仓不内置；入口与读取协议见 [`AGENTS.md`](AGENTS.md)，三层约定与维护规则见 [`.ai/README.md`](.ai/README.md)。从模板派生业务项目时，将总仓 `.ai/` 放到业务项目伞形仓根即可继承全部规则、技能与验证脚本。

## 拿这套模板开工

完整步骤（拉取全部子模版、AI 协作、改名、换域、接真实服务、提测与发布自检）见
[`docs/developer-handbook.md`](docs/developer-handbook.md)；下面是精简版。

1. **先定规范**：读 [`docs/developer-handbook.md`](docs/developer-handbook.md)、[`docs/git-workflow.md`](docs/git-workflow.md) 与 [`docs/template-sync.md`](docs/template-sync.md)，把 `docs/templates/CHANGELOG-header.md` 里的占位仓库地址换成你的实际仓库地址；派生项目继续沿用提交/CHANGELOG/版本/发布与同步规则。
2. **复制走**：取需要的目录，删掉 `.git`（`mcp-service-template` 自带 git 历史，按需用 `git init` 重开）；把 `docs/git-workflow.md` 与 `docs/templates/` 一并保留到你的项目文档目录。
3. **改名**：
   ```bash
   # backend
   uv run python scripts/rename_project.py my_app --dry-run && uv run python scripts/rename_project.py my_app --write
   # frontend（默认 dry-run，加 --write 落盘）
   pnpm rename my-org --write
   # mcp
   uv run python scripts/rename_project.py my_company --project my-company-mcp
   ```
   改名脚本只动字符串、不动目录结构；跑完按脚本尾部的提示 `uv sync` / `pnpm install` + 跑一次测试。
4. **换示例域为你的业务**：照 `docs/demo-walkthrough.md` 末尾"把它变成你的业务"一节，从
   后端 `apps/demo_module` → 前端 `views/demo/product` → MCP `service_mcp/models/orm/product.py` 三处一起改。
5. **删掉示例**：三层的 demo 都可整体删除，互不残留。
6. **首次发版**：版本从 `0.1.0` 起按规范递增；发布批次最后一笔做版本收口，同步版本文件、`CHANGELOG.md` 与 `vX.Y.Z` tag，再按需创建 Release。

## 红线：模板保持通用

模板（尤其是 `mcp-service-template`）是中性的可复用资产。
**不要往模板里堆公司专属逻辑**（品牌、内部流程、专属字段与审核流、特定站点适配），
需要按需启用的能力一律走配置注入（环境变量 / TOML / 注册表），由调用方传入。
专属逻辑落在你自己 fork 之后的项目里 —— 这也是为什么原项目把 MCP 放在通用层、
把品牌与业务放在 backend/frontend 专属层。

## 许可

三套模板均为 MIT（`LICENSE` 里的 `[year] [fullname]` 自行填写）。
