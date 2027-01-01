# 开发者手册：从模板总仓到自己的平台

> 读者：第一次拿到模板总仓的开发者，以及配合开发工作的 AI 工具。
> 目标：按顺序走完「拉取全部子模板 → 跑通 → 与 AI 协作 → 改名换域 → 接真实服务 → 发布」，
> 不必先读完所有规范。相关细则分别见
> [`demo-walkthrough.md`](demo-walkthrough.md)、[`template-sync.md`](template-sync.md)、
> [`git-workflow.md`](git-workflow.md)、[`ui-design-language.md`](ui-design-language.md) 与
> 总仓根 [`.ai/README.md`](../.ai/README.md)。

## 1. 先看全貌

模板族由三个可独立使用的工程模板组成，统一收在模板总仓（伞形仓库）下：

| 目录 | 定位 | 技术栈 | 示例域 |
|---|---|---|---|
| `backend/` | 中后台 API | Python 3.14+ · Django 6 · DRF · Celery · PostgreSQL/SQLite · uv | `apps/demo_module` 商品 CRUD |
| `frontend/` | 中后台 UI | Node 24 · pnpm 11 · Vue 3.5 · Vite · TypeScript · Ant Design Vue | `views/demo/product` 商品页 |
| `mcp-service-template/` | 通用数据服务 | Python 3.12+ · FastMCP 3 · SQLAlchemy async · Pydantic v2 · uv | `Product` + `ProductPrice` |

三者是**契约耦合而非代码耦合**：前端只认后端 `{code, message, data}` 信封与权限码，后端通过
HTTP（JSON-RPC）调用 MCP 的 `tools/call` 与 `GET /permissions`。任何一套都可以单独使用。

总仓自身只承载跨仓内容：本手册与 `docs/` 文档、统一的 AI 协作资产 `.ai/`，以及把三个子模板
固定在明确版本上的 Git 子模块（`.gitmodules`）。工作区根 `AGENTS.md` 是 AI 工具的入口。

```
admin-platform-template/
├── README.md / AGENTS.md / CLAUDE.md     # 入口与跨仓约定
├── docs/                                 # 模板族文档（本手册所在）
├── .ai/                                  # 团队 AI 协作资产（唯一维护点）
├── backend/                              # 子模块：Django + DRF 后端
├── frontend/                             # 子模块：Vue 3 中后台前端
└── mcp-service-template/                 # 子模块：FastMCP 数据服务
```

三条红线先记住：

1. **模板保持通用**：不把公司专属逻辑（品牌、内部流程、专属字段、内部地址）写进模板；需要分化的部分放项目层。
2. **公共层只改源头**：前端 `packages/@core/*`、`packages/effects/*`、`internal/*`，后端 `packages/platform-core/**` 由模板维护，业务项目通过同步或版本依赖获取，不直接改源。
3. **示例域是示范**：三套模板共用「商品 Product」示例；换业务时三处一起换、一起删，不留半截引用。

## 2. 拉取模板

### 2.1 整族拉取（推荐）

```bash
git clone --recurse-submodules <模板总仓地址> my-platform
cd my-platform
git submodule status        # 三行：backend / frontend / mcp-service-template，各带固定提交
```

已克隆但子模块目录为空时补拉：

```bash
git submodule update --init --recursive
```

子模块更新与固定：子模块指向固定提交，不是分支最新。要升级某个子模板：

```bash
git submodule update --remote <子模板名>   # 拉取该子模块远端最新并切换到对应提交
git add <子模板名> && git commit -m "chore: 更新子模板版本"   # 在总仓提交新的 gitlink
```

### 2.2 只取一套模板

- **方式 A：从总仓复制目录**。复制 `backend/`（或另两套）到新项目目录后，删除其中的 `.git`
  文件（伞形仓下它是指向总仓 `.git/modules/` 的 gitfile），再 `git init` 作为独立仓库。
- **方式 B：单独克隆子模板仓库**。子模板仓库地址见总仓 `.gitmodules`：
  ```bash
  git clone <backend 子模板仓库地址> my-backend
  ```

单独取一套时，AI 协作资产需按 §4.2 从总仓 `.ai/` 复制到新项目。

### 2.3 环境准备

| 组件 | 要求 | 说明 |
|---|---|---|
| Python 后端 | Python 3.14+、`uv` | `uv venv && uv sync` |
| Python MCP | Python 3.12+、`uv` | `uv venv && uv sync --dev` |
| 前端 | Node 24、pnpm 11 | `corepack enable` 或 `npm i -g pnpm@11` |
| 容器（可选） | Docker + Compose | 部署与可选外部服务（Postgres / Redis / MinIO） |
| Git | 2.30+ | 伞形仓需支持子模块；SSH 或 HTTPS 凭据按你的仓库托管平台配置 |

Windows 提示：终端中文报 `UnicodeEncodeError` 时设 `PYTHONIOENCODING=utf-8`；批量替换文件不要用
PowerShell（会破坏中文编码），使用编辑器或文件工具逐文件处理。

## 3. 跑通模板（先验证，再改造）

三条路径互相独立，先跑前端或「前端 + 后端」即可。详细步骤、接口示例与验收点见
[`demo-walkthrough.md`](demo-walkthrough.md)。

| 路径 | 命令（在对应目录内） | 结果 |
|---|---|---|
| 前端（mock，无需后端） | `pnpm install && pnpm dev:antd` | <http://localhost:5666>，用页面提示的 mock 账号登录（`super` / `123456`） |
| 后端 | `uv venv && uv sync && uv run python manage.py init_system && uv run python manage.py init_local_admin --username admin --password '<PASSWORD>' && uv run python manage.py init_demo_data && uv run python manage.py runserver` | <http://127.0.0.1:8000/api/> |
| MCP | `uv venv && uv sync --dev && uv run service-mcp streamable-http --host 0.0.0.0 --port 8001` | <http://127.0.0.1:8001> |

后端本地管理员二选一：按上表在 `init_system` 后执行 `init_local_admin`；或先复制
`config/.config.example.json5` 为 `config/.config.json5`，在 `SpecialUser.LOCAL_FOUNDER_ADMIN`
填账号密码后执行 `init_system`（免去 `init_local_admin` 一步）。

串联起来：

- 前端连真实后端：`frontend/apps/web-antd/.env.development` 把 `VITE_NITRO_MOCK=false`，或设置
  `VITE_PROXY_TARGET=http://127.0.0.1:8000`（优先级更高），重启 dev server。
- 后端接 MCP：`MCP_SERVICES=product`、`MCP_PRODUCT_URL=http://127.0.0.1:8001`、
  `MCP_PRODUCT_PREFIX=SM_` 后运行 `uv run python manage.py init_mcp_permissions`，业务代码调用
  `utils.mcp_client.call_mcp(...)`。

## 4. 与 AI 协作开发

### 4.1 AI 资产在哪里

AI 协作资产只在模板总仓根 `.ai/` 维护一份，三个子模板仓不内置；各子仓 `AGENTS.md` 顶部的
「AI 协作入口」指向总仓读取协议与 `.ai/` 路径。三层结构：

| 层 | 位置 | 入库 | 内容 |
|---|---|---|---|
| 通用基线 | `.ai/baseline/` | 是 | 规则 14 篇、技能 10 个、模板、Playwright 复用工具、研发只读 MCP、校验与自测脚本；与具体项目无关 |
| 项目层 | 根 `AGENTS.md`、`.ai/project/` | 是 | 仓库地图、硬约束、任务路由、存放约定、禁词表、项目专属技能 |
| 个人本地层 | `.ai/local/` | 否 | 个人偏好 `preferences.md`、任务检查点 `current-task.md`、本地环境与 Playwright 配置 |

各 AI 工具的入口由适配脚本生成（不手工修改）：

| 工具 | 读取入口 |
|---|---|
| 通用 / Codex | `AGENTS.md`（读取协议所在） |
| Claude Code | `CLAUDE.md`、`.claude/skills/` |
| Cursor | `AGENTS.md`、`.cursor/rules/ai-assets.mdc` |
| GitHub Copilot | `.github/copilot-instructions.md` |
| WorkBuddy | `AGENTS.md`、`.workbuddy/skills/` |

在模板总仓内工作时，AI 直接按根 `AGENTS.md` 的读取协议加载：本文件 → `.ai/project/` →
`.ai/baseline/` → `.ai/local/preferences.md`；优先级为安全红线与硬门禁 > 项目层 > 通用基线 > 个人偏好。

### 4.2 派生项目如何带上 AI 资产

模板总仓的 `.ai/` 可以整体复制给任意项目使用，按你的仓库形态二选一：

**伞形多仓项目（整族派生，推荐）**：新建你自己的伞形仓库，`.gitmodules` 指向你自己的子仓库，
把模板总仓的 `.ai/` 与 `AGENTS.md` 骨架放到伞形仓根：

```bash
cp -r <模板总仓>/.ai <你的项目>/.ai
cp <模板总仓>/AGENTS.md <你的项目>/AGENTS.md   # 随后改写仓库地图、硬约束与任务路由
cd <你的项目>
python .ai/baseline/scripts/ai_init.py         # 生成各工具入口与 .ai/local/，并做资产校验
```

**单仓项目（只取一套模板）**：把 `.ai/` 复制到项目根，运行同一个 `ai_init.py`，并在项目
`AGENTS.md` 顶部保留读取协议段（骨架参考 `.ai/baseline/AGENTS.template.md`）。

派生后需要改写的项目层文件：

- `AGENTS.md`：仓库地图、硬约束、任务路由、常用命令（对应你的真实项目）。
- `.ai/project/placement.md`：目录存放与分层约定。
- `.ai/project/forbidden-words.txt`：需要防止泄漏到基线的项目专属词（品牌、内部域名、私有包前缀）。
- 需要项目专属流程时新增 `.ai/project/skills/<name>/SKILL.md` 或 `.ai/project/rules/*.md`。

`.ai/local/` 与 `.ai/index/` 不入库，项目的 `.gitignore` 必须包含 `.ai/local/` 与 `.ai/index/`。
不要直接改 `.ai/baseline/` 里的通用规则来适配单个项目；通用改进按
[`template-sync.md`](template-sync.md) 回馈模板。

### 4.3 日常协作怎么运转

**首次初始化**：`ai_init.py` 会创建 `.ai/local/preferences.md`。可运行技能 `ai-init`：
标准模式问答采集个人偏好并写入该文件；轻量模式在文件为空时自动建骨架、不阻塞任务。

**长任务与上下文**：对话变长、被压缩或续接旧任务时，先读 `.ai/local/current-task.md`，
并可运行 `python .ai/baseline/scripts/context_brief.py` 重建约束、偏好与当前任务锚点。

**任务与技能的对应**（技能位于 `.ai/baseline/skills/<name>/SKILL.md`）：

| 场景 | 技能 | 关键产出 / 门禁 |
|---|---|---|
| 新功能、跨模块改造、技术选型 | `solution-design` | 先出方案（备选与取舍、风险与坑点、测试映射、发布回滚），评审确认后再实施 |
| 写或改代码 | `code-implementation` | 遵循 `code-style`、`boundaries-and-layout`、`testing` 规则与项目检查命令 |
| 提交、CHANGELOG、版本收口、发布 | `commit-release` | 每笔提交带 CHANGELOG 条目；发布批次做版本收口与 tag |
| 创建或更新 PR / Issue | `pull-request`、`issue-report` | 按模板补全必填信息与验收标准 |
| 代码评审 | `code-review` | 以证据给结论与可操作修改项 |
| 前端页面走查与验收 | `frontend-acceptance` | 用 `.ai/baseline/tools/playwright/session.mjs` 截图与断言，输出灰度测试清单 |
| 后端接口验收 | `api-acceptance` | 契约、可用性、越权、错误码、一致性与幂等清单 |
| 写设计文档、方案、手册 | `doc-writing` | 正式书面语、统一元数据 |
| 初始化项目或个人偏好 | `ai-init` | `.ai/local/preferences.md` |

**给 AI 派活的写法**（把任务与技能名说清楚，并给出事实边界）：

```text
先按 AGENTS.md 的读取协议加载上下文；用 solution-design 为「<需求>」出方案，先不改代码。
```

```text
按 code-implementation 实现已确认的方案；改完运行项目质量门命令，贴出实际输出。
```

```text
按 frontend-acceptance 走查 <路由/页面>：Playwright 截图保存到 .ai/local/，输出 result.json 与灰度测试清单。
```

```text
按 api-acceptance 验收 <接口>：契约字段、权限码越权、租户/数据作用域、错误码与幂等。
```

**事实来源工具**：

- 文档检索：先 `python .ai/baseline/scripts/build_index.py` 生成 `.ai/index/`，再通过注册的
  `docs-search` 只读 MCP 检索（配置见 `.ai/baseline/mcp/mcp.example.json`）。
- 数据库只读：`db-readonly` 只读 MCP，仅允许单条 `SELECT/WITH/SHOW/EXPLAIN`，需要开发/测试库的
  `DEV_DB_DSN`；不连接生产库。

**个人本地配置**：Playwright 验收配置复制
`.ai/baseline/templates/local/playwright.config.example.json` 为 `.ai/local/playwright.config.json`
后按本地环境填写。验收脚本要求真实浏览器会话与登录时，按 `.ai/README.md` 的说明使用
`session.mjs` 提供的 `createSession()`，不要把个人账号与令牌写入入库文件。

**协作红线**：方案经确认后再做大范围改动；不绕过测试、lint 与验收门禁；密钥、令牌、账号、
连接串不得进入仓库、文档或提交说明；`.ai/local/` 与 `.ai/index/` 不入库；提交、推送、发布前
确认目标分支与远端。

### 4.4 改造后同步更新 AI 资产

改名与换域完成后，同步修改 `AGENTS.md`（仓库地图、硬约束、命令）、`.ai/project/placement.md`
与 `.ai/project/forbidden-words.txt`；若项目形成多仓协作，在 `.ai/project/skills/` 补充项目专属
技能（如仓库路由、发布流程）。此后每次从模板总仓更新 `.ai/baseline/`，都重新运行
`python .ai/baseline/scripts/ai_init.py` 并执行 `check_assets.py` 与 `selftest.py`（9 项）。

## 5. 改造成自己的平台

### 5.1 改造顺序

1. 确定仓库形态（整族伞形仓或多仓 / 单仓）与命名（Python 包名、前端 scope、显示名、权限码前缀）。
2. 三套模板分别改名，跑一次测试确认没改坏。
3. 换示例域：后端 `demo_module` → 前端 `views/demo` → MCP 实体，三处一起改。
4. 删除示例或保留一条最小示例作回归基线。
5. 按需接入真实基础设施（Postgres / Redis / MinIO / LDAP）。
6. 配置前端环境与部署产物；更新 `AGENTS.md`、AI 项目层、README 与 CHANGELOG。
7. 初始化空库、首版发布。

### 5.2 改名

三套模板都自带改名脚本（`uv.lock` 与 `pnpm-lock.yaml` 不参与替换，改后重新生成）。

| 模板 | 命令（均先预览，确认后再加写入参数） | 改后必做 |
|---|---|---|
| backend | `uv run python scripts/rename_project.py my_app --project my-platform --display "My Platform"`，确认后加 `--write` | `uv sync`；`uv run python manage.py test apps` |
| frontend | `pnpm rename @acme --project acme-admin --display "Acme Admin"`，确认后加 `--write` | `pnpm install`；`pnpm check:type` |
| mcp | `uv run python scripts/rename_project.py my_company --project my-company-mcp --display "My Company MCP" --db my_company_data`，确认后加 `--write`（可用 `--perm-prefix` 换权限码前缀，默认 `SM_`） | `uv sync`；`uv run pytest` |

需要手工补改的派生命名：

- **backend**：脚本只改字符串、不改目录名（`apps` / `config` / `utils` 保持稳定），替换占位
  发行名、前缀、库名与日志名。改完 `uv sync` 重建锁文件与元数据。
- **frontend**：`apps/web-antd/.env` 的 `VITE_APP_NAMESPACE`、`.changeset/config.json` 的 `repo`、
  git remote 需自改。以下载荷标识**禁止改名**（布局与样式引擎运行时按名字解析）：
  `$namespace: 'vben'`、`DEFAULT_NAMESPACE`、`--vben-*` CSS 变量、`__vben_main_content`、
  `_VBEN_ADMIN_PRO_APP_CONF_`。详见 `frontend/README.md` 的「Do not rename（红线）」。
- **mcp**：脚本会重命名包目录并改导入；改完 `uv sync` 与 `uv run pytest`。
- **伞形总仓**：派生后把自己的子仓库地址写入 `.gitmodules` 与 README；增加只读的模板远端以便后续同步，见 §6。

改名后用搜索复查残留占位名（例如 `service_admin`、`Service Admin`、`@vben/`、`Service MCP`），
并同步更新 README / AGENTS 里的项目描述。

### 5.3 换示例域

示例域是「一条打通前后端与 MCP 的最小业务线」，三个位置的示例可以复制后改造成你的业务：

| 层 | 示例位置 | 扩展方法 |
|---|---|---|
| 后端 | `backend/apps/demo_module`（模型、序列化器、视图、路由、`init_demo_data`、测试） | 照 `backend/README.md` 的「Add a new business module」六步新建模块 |
| 前端 | `frontend/apps/web-antd/src/views/demo/product`、`api/demo`、`router/routes/modules/demo.ts`、`apps/backend-mock/api/demo` | 照 `frontend/README.md` 的「Add a new page」复制示例页；新路由的 `meta.authority` 换成新权限码 |
| MCP | `mcp-service-template/service_mcp/models/orm/product.py`、`crud_factory._ENTITIES`、查询工具、枚举、mock 与测试 | 照 `mcp-service-template/README.md` 的「Add a new entity」八步注册实体 |

要点：

- **权限码号段**：后端 `module_code` 两位数字全项目唯一，现有号段示例为 `01` 认证、`02` 资源、
  `03` 权限、`09` 数据字典、`10` 用户/部门、`20` 示例；新模块取未占用的号段。改完视图声明后执行
  `uv run python manage.py init_permissions`、`init_role_permissions`、`init_route_menu`
  （已上线实例新增菜单需单独跑 `init_route_menu`）。
- **权限闭环**：前端 `meta.authority` 与 `PERMISSION_CODES` 填 `AC_*` 权限码；`userInfo.roles` 里是
  角色码，二者不同命名空间，`authority` 填角色码不会命中。接口越权由后端 `ActionPermission` 返回 403。
- **删除示例**：从 `config/settings/base.py` 的 `INSTALLED_APPS` 与 `config/urls.py` 摘除
  `demo_module`，前端删 `views/demo`、`api/demo`、`routes/modules/demo.ts` 与 mock 对应目录，MCP
  删实体注册、模型、mock 与测试；再清理已写入的菜单、权限与演示数据（开发库可直接重建并重新
  `init_system`）。删除后用全局搜索确认无残留引用，并跑测试。演示数据命令 `init_demo_data`
  替换为你自己的 seed 命令。

### 5.4 接入真实基础设施

开发默认零外部服务（SQLite、locmem 缓存、数据库会话、本地存储），按需逐项开启：

| 能力 | 开发默认 | 接入方式 |
|---|---|---|
| 数据库 | SQLite | `DB_ENGINE=postgres` 与 `DB_NAME/DB_USER/DB_PASSWORD/DB_HOST/DB_PORT`（生产必填）；迁移文件随仓库发布 |
| 缓存 / 会话 | locmem + DB 会话 | 配置 `REDIS_URL`（0 缓存 / 1 会话 / 2 权限） |
| 异步任务 | 未启动 worker | 配置 `CELERY_BROKER_URL`（默认取自 `REDIS_URL` 或 `redis://127.0.0.1:6379/3`），启动 worker 与 beat；队列与周期表在 `config/settings/base.py` |
| 文件存储 | 本地存储 | `config/.config.json5` 的 `Storage` 段填 S3/MinIO 地址、密钥与桶，即切到 S3 |
| 域账号 | 无 | `uv sync --extra ldap` 并配置 `config/.config.json5` 的 `Base` / `AD` / `ADManager` 段 |
| 生产安全 | 开发默认值 | 生产必填 `JWT_SECRET_KEY`、`JWT_SIGNING_KEY`、`DJANGO_ALLOWED_HOSTS`，按需配 `CORS_ALLOWED_ORIGINS` 与 `REFRESH_COOKIE_SECURE` |

- 后端外部分层配置：复制 `backend/config/.config.example.json5` 为 `config/.config.json5`（不入库），
  每段可选，缺段用代码默认；环境变量全表与权限码规则见 `backend/README.md`。
- 前端环境：`apps/web-antd/.env.development` 与 `.env.production`；`VITE_NITRO_MOCK=false` 接真实
  后端，`VITE_PROXY_TARGET` 可覆盖代理目标；接口统一走同源 `/api`，生产由 nginx 反代 `/api`，
  浏览器不直接访问后端域名（不需要 CORS）。构建命令 `pnpm build:antd`。
- MCP 配置：`configs/config.{MCP_ENV}.toml`（首次启动自动生成默认配置，含内存 SQLite 与 Redis 缓存
  配置）；JWT 中间件与 `mcp_perm` 权限发现；权限码前缀与后端注册时的 `*_PREFIX` 对齐。
- 部署：后端 `backend/docker/`（`compose.yml`、`compose.dev.yml`、`compose.app.yml`、`ctl.ps1`，
  说明见 `backend/docs/LOCAL_DEPLOYMENT.md`、`SERVER_DEPLOYMENT.md`）；MCP `docker/ctl.sh`
  （Windows 用 `ctl.ps1`）与 `docker/compose*.yml`；前端为静态产物加 nginx 反代。

### 5.5 品牌、页面与设计语言

前端页面沿用 [`ui-design-language.md`](ui-design-language.md) 的标准页面公式与 `ui-kit` 组件
（`PageHero / PanelCard / StatTile / SegTabs / EmptyState / StatusChip / KeyValueList / DetailDrawer`
等）与全局样式类，不另起第二套组件库。偏好覆盖写在 `apps/web-antd/src/preferences.ts`；
文案与语言包位于 `apps/web-antd/src/locales/`；改完偏好需清浏览器缓存。界面结构遵循
`frontend/README.md` 的页面组装说明。

## 6. 开发、验证与发布

- 提交、CHANGELOG、版本与 Release 全部按 [`git-workflow.md`](git-workflow.md)：提交信息
  `type(scope): 中文描述`；非 `chore` 提交当笔带 `CHANGELOG.md` 的 `Unreleased` 条目；发布批次最后
  一笔做版本收口与 tag；主链保持线性，不对共享分支强推。
- 质量门（改完对应模板后执行）：

| 模板 | 检查命令 |
|---|---|
| backend | `uv run ruff check .`、`uv run ruff format --check .`、`uv run python manage.py test apps` |
| frontend | `pnpm check:type`、`pnpm test:unit`、`pnpm lint`、`pnpm build:antd` |
| mcp | `uv run pytest`、`uv run ruff check .`、`uv run ruff format --check .` |

- 验收：前端使用 `frontend-acceptance` 技能与 Playwright `session.mjs`；后端接口使用
  `api-acceptance` 技能。AI 资产变更后运行 `python .ai/baseline/scripts/check_assets.py` 与
  `python .ai/baseline/scripts/selftest.py`。
- 模板同步：派生项目保留只读的模板远端并记下当前基线版本，按 [`template-sync.md`](template-sync.md)
  同步公共层；项目侧对公共层的通用修复要回馈模板，不在项目内分叉。

## 7. 自检清单

**开工前**

- [ ] `git submodule status` 三行均有提交；三个子模板目录非空。
- [ ] 前端 `pnpm dev:antd` 能用 mock 账号登录并打开示例页；后端 `manage.py test apps` 通过；MCP `uv run pytest` 通过。
- [ ] 项目已按 §4.2 带上 `.ai/`，`python .ai/baseline/scripts/ai_init.py` 执行成功，`.ai/local/` 与 `.ai/index/` 已加入 `.gitignore`。
- [ ] 三套模板已完成改名（或明确不改名），残留占位名已搜索确认。

**提测前**

- [ ] 对应模板的质量门命令全部通过，测试覆盖新逻辑与权限闭环。
- [ ] `CHANGELOG.md` 的 `Unreleased` 已写本次条目。
- [ ] 后端接口按 `api-acceptance` 清单验证（契约、越权、租户/作用域、错误码）。
- [ ] 前端页面按 `frontend-acceptance` 走查并产出灰度测试清单。
- [ ] `AGENTS.md` 与 `.ai/project/` 已随改动更新。

**发布前**

- [ ] 版本收口完成（版本文件、`CHANGELOG.md`、`vX.Y.Z` tag、Release 说明）。
- [ ] 生产必填环境变量已配置，密钥不入库；`.config.json5` 与 `.env` 未提交。
- [ ] 构建产物与部署方式确认（前端 `pnpm build:antd`；后端/MCP Docker 或进程部署）。
- [ ] 回滚方案明确（上一版本镜像 / 提交 / 数据库迁移可回退性）。

## 8. 常见问题

**克隆后 `backend/`、`frontend/` 目录是空的。**
子模块未初始化：在仓库根执行 `git submodule update --init --recursive`；若提示无权限，检查你的 SSH
密钥或仓库访问权限，并确认 `.gitmodules` 中的地址可达。

**子仓里找不到 `.ai/`、`CLAUDE.md` 或 `.cursor/`。**
这是有意设计：AI 协作资产只在模板总仓根 `.ai/` 维护，子模板仓只保留工程代码与指向总仓的说明
（§4.1）。派生项目需要复制 `.ai/` 并运行 `ai_init.py`（§4.2）。

**在总仓改了子模板的文件，总仓不显示改动。**
子模块是独立仓库，改动要在子模板内提交并推送；之后在总仓 `git add <子模板>` 提交新的 gitlink，
总仓才会固定到新版本。

**改名或改依赖后类型检查 / 导入失败。**
按 §5.2 重装依赖（`pnpm install` / `uv sync`）让锁文件与 workspace 软链重建；不要手改锁文件。

**接口返回 403 或菜单不显示。**
确认已执行 `init_permissions`、`init_role_permissions`、`init_route_menu`；前端 `meta.authority`
是否填了 `AC_*` 权限码（不是角色码）；当前用户是否为超级管理员或已通过角色获得该权限。

**前端请求 404 / 跨域。**
本地检查 `VITE_NITRO_MOCK` 是否为 `false`、`VITE_PROXY_TARGET` 是否指向正确后端；生产环境由
nginx 反代 `/api` 到后端，保持同源，不要在前端代码里写死后端绝对地址。

**AI 给的建议与项目现状不一致。**
让 AI 先按读取协议读 `AGENTS.md` 与 `.ai/project/`，并用测试、`check_assets.py`、只读 MCP 取证；
不要用记忆替代事实。上下文被压缩或续接旧任务时，先读 `.ai/local/current-task.md` 并可运行
`context_brief.py`。

**想把项目里踩到的坑回馈给模板。**
按 [`template-sync.md`](template-sync.md) 的回馈流程：只在模板源仓修改公共层并补测试，再流向各项目；
不要只在自己的项目里改公共层。

## 9. 进一步阅读

| 文档 | 用途 |
|---|---|
| [`../README.md`](../README.md) | 模板族导览、五分钟跑通、工程约定与红线 |
| [`demo-walkthrough.md`](demo-walkthrough.md) | 三条演示路径的逐步命令与验收点 |
| [`../.ai/README.md`](../.ai/README.md) | AI 协作资产三层约定、技能规范、只读 MCP、索引与维护规则 |
| [`template-sync.md`](template-sync.md) | 上游 → 模板 → 项目同步、AI 资产归属与通用修复回馈 |
| [`git-workflow.md`](git-workflow.md) | 提交信息、CHANGELOG、版本号、tag / Release 与历史整理 |
| [`ui-design-language.md`](ui-design-language.md) | 前端设计语言、`ui-kit` 组件与标准页面组装公式 |
| `backend/README.md`、`frontend/README.md`、`mcp-service-template/README.md` | 各子模板的功能、配置、扩展步骤与改名说明 |
| `backend/docs/LOCAL_DEPLOYMENT.md`、`backend/docs/SERVER_DEPLOYMENT.md` | 后端本地与服务器部署 |
