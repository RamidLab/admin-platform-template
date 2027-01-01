# 模板同步与回馈规范

本规范说明模板族在**上游框架 → 模板 → 业务项目**之间如何同步更新，以及基于模板开发的
项目在改动公共能力后，如何把通用修复回馈给模板。提交信息、CHANGELOG、版本号、tag 与
Release 的写法仍以 [`git-workflow.md`](git-workflow.md) 为准。

## 1. 总原则

1. **模板是唯一同步点**：上游框架（例如前端的 Vben）只在一个地方同步——模板仓库本身；
   业务项目不再各自合并上游框架更新。
2. **公共能力只维护一份**：改了同一段通用逻辑，要回到模板修一次，再流向各项目；
   不要在多个项目里分别修、然后各自演化。
3. **业务与框架分界清楚**：项目只维护自己的业务、品牌与配置；模板不吸收公司专属信息
   （公司名、内部地址、专属角色、业务字段、内部审批流）。
4. **任何同步都要可验证**：同步提交必须跑对应的 lint / 类型检查 / 单测 / 迁移检查，
   并更新该仓库自己的 CHANGELOG（遵循 `Unreleased` 先行）。

## 2. 职责边界

| 层 | 归属 | 当前范围（示例） |
|---|---|---|
| 上游框架 | 上游项目 | Vben 的前端包、样式、布局与构建底座；只由模板跟进 |
| 模板公共层 | 模板维护，业务项目**不直接改源** | 前端 `packages/@core/*`、`packages/effects/*`、`internal/*`、`scripts/*`、通用系统管理模块；后端 `packages/platform-core/**` |
| 模板壳与示例 | 模板维护，项目可改名/替换 | 前端 `apps/web-antd` 的外壳与配置、后端 `config/` 与 `apps/demo_module` |
| 业务项目层 | 项目自维护 | 项目业务 app / views / api / 路由 / 菜单 / 品牌 / 业务字段 / 专属角色 |

说明：

- 迁移文件与 app label 属于稳定契约。公共包化后，app label（`core`、`auth_module`、
  `user_module`、`rbac_module`、`resource_module`、`tenant_module`）与表名保持不变。
- 业务项目若需要给公共模型加字段，用独立业务 profile 模型（OneToOne 等）扩展，
  不直接修改 `platform_core` 内的模型。
- 前端模板公共层保持上游中性命名（`@vben/*`、`@vben-core/*`、`Vben*`、`--vben-*`），
  方便直接同步 Vben；公司品牌与私有 scope 在派生项目/发布流水线注入，不写回模板。

## 3. 上游框架 → 模板（维护者操作）

### 3.1 前端 Vben 更新

1. 在模板前端仓库拉取上游更新，先在一个短分支上处理，不直接改模板公共层以外的东西。
2. 解决上游与模板公共层/示例壳之间的冲突；保持上游包名、组件名、CSS 变量等运行时标识不变，
   避免引入无意义的全量改名冲突。
3. 运行模板前端质量门：
   ```bash
   pnpm check:type
   pnpm test:unit
   pnpm lint
   pnpm build:antd
   ```
4. 按 [`git-workflow.md`](git-workflow.md) 更新 `CHANGELOG.md` 的 `Unreleased`，
   作为一个同步主题提交（线性历史，不保留 merge commit）。
5. 在发布批次最后一笔收口版本、打 tag、建 Release；业务项目按第 4 节同步。

业务项目**不**直接 fetch / merge Vben 上游，也不各自维护上游升级脚本。

### 3.2 后端与公共包更新

后端公共能力集中在 `packages/platform-core`（发行名 `platform-core`，导入路径
`platform_core.*`），模板根项目通过 uv workspace 路径依赖它。
更新模板后同样跑：

```bash
uv sync
uv run python manage.py makemigrations --check --dry-run
uv run python manage.py test
uv run ruff check .
uv run ruff format --check .
```

## 4. 模板 → 业务项目（项目更新操作）

### 4.1 当前阶段：目录快照同步

在私有 PyPI / 私有 pnpm 源尚未启用前，业务项目通过模板 release tag 同步公共层：

**后端**

```bash
# 1. 添加只读的模板远端（仅拉取，不推送）
git remote add template <backend-template-repo-url>
git fetch template main --tags

# 2. 用模板对应 tag 覆盖公共包目录（项目不直接修改这个目录）
git checkout template/main -- packages/platform-core
# 若本次发布说明包含接线变更（settings / urls / manage.py / Dockerfile / pyproject.toml），
# 按 Release 说明同步对应配置，而不是整文件覆盖项目业务配置

# 3. 验证
uv sync
uv run python manage.py makemigrations --check --dry-run
uv run python manage.py test
uv run ruff check .
```

**前端**

```bash
git remote add template <frontend-template-repo-url>   # 如尚未配置
git fetch template main --tags
```

- 按 Release 说明同步公共路径：`packages/@core/*`、`packages/effects/*`、
  `internal/*`、`scripts/*`、根配置与通用系统管理模块（当前位于
  `apps/web-antd/src/views/system` 与 `src/api/system`，后续会抽成 `@platform/system`）。
- 如果项目已把模板的前端 scope 改成自有 scope（例如 `@acme/*`），同步时按项目既有规则
  做 scope 映射（使用项目改名脚本或统一的映射步骤），不要手工散改 import；
  `Vben*` 组件前缀与 `--vben-*` 运行时变量保持与模板一致，除非项目已做完整成套改名。
- 同步后运行 `pnpm install`、`pnpm check:type`、`pnpm test:unit`、`pnpm lint`、`pnpm build:antd`。

**同步提交要求**

- 同步作为一个独立主题提交，例如 `chore(platform-core): 同步模板 vX.Y.Z`，
  并在项目 CHANGELOG 的 `Unreleased` 中写明同步的模板版本与本次带入的变更要点。
- 建议在项目文档中记录当前基线版本（例如 `docs/template-baseline.md` 或项目 CHANGELOG），
  方便下一次对比差异。
- 只在项目自有业务扩展点做适配，不为同步而修改公共包源码。

### 4.2 后续阶段：版本化依赖

私有 PyPI / pnpm 就绪后，优先切换为依赖升级：

- **后端**：模板侧发布 `platform-core` wheel 到私有 PyPI；业务项目把
  `platform-core` 依赖改为固定版本（或兼容范围），升级只改版本号与 `uv.lock`，
  由 Renovate 等自动化工具提 PR；数据库迁移随包携带。
- **前端**：自研通用模块发布为内部包（如 `@platform/system`），模板侧用 Changesets
  管理版本；业务项目只升级依赖版本，不再复制页面源码。
- Vben 派生层仍以模板为唯一上游同步点；是否整体包化另行评估，
  在此之前通过第 4.1 节的模板 release 同步。

## 5. 业务项目 → 模板（通用修复回馈）

### 5.1 判断是否应该回馈

应该回馈模板的内容：

- 公共包/公共前端组件里的缺陷修复、兼容性修复、安全问题；
- 通用能力增强（对所有使用方都有意义，且可通过配置开关或可选参数保持兼容）；
- 公共契约、文档、测试基座与工具链改进。

不应该回馈模板的内容：

- 公司名称、品牌、内部域名/地址、账号、业务角色与审批流；
- 只对某个业务有效的字段、状态机、筛选口径、页面文案；
- 依赖具体业务数据的测试样例。

规则：**如果改动属于通用层，先在模板修；如果项目里已经临时修过，尽快回馈模板，避免长期分叉。**

### 5.2 回馈步骤

1. **拆分提交**：在业务项目里把通用修复整理成一个只改公共路径的提交
   （不要混入业务文件）。例如后端只包含 `packages/platform-core/**` 与对应通用测试；
   前端只包含 `packages/**`、`internal/**` 或通用系统模块路径。
2. **中性化**：确认补丁里没有公司名、项目名、业务字段、内部地址；
   注释、测试数据、CHANGELOG 条目都使用模板的中性表述。
3. **提取补丁**：

   ```bash
   # 后端示例：只导出公共包相关改动
   git format-patch -1 <commit-sha> -- packages/platform-core

   # 前端示例：按公共路径导出
   git format-patch -1 <commit-sha> -- packages internal
   ```

   如果提交同时包含业务改动，先用交互式暂存/拆分提交，或直接按路径导出 diff：

   ```bash
   git diff <commit>^ <commit> -- packages/platform-core > fix.patch
   ```

4. **在模板中应用并校验**：
   ```bash
   git checkout -b fix/<issue> main
   git am -3 /path/to/fix.patch    # 或 git apply -3 fix.patch
   # 如补丁中的路径/scope 与模板不一致，按模板规范命名后在模板侧重新落一遍
   ```
   - 运行模板对应的 lint / 类型检查 / 单测 / 迁移检查。
   - 在模板子仓库 `CHANGELOG.md` 的 `Unreleased` 下增加条目（英文分类、扁平中文条目）。
   - 作为一个主题提交，按 `git-workflow.md` 走 PR/线性合并。
5. **发布并反向同步**：模板收口版本、打 tag、建 Release；业务项目再按第 4 节同步。
   如果多个项目都受影响，模板发布一次即可覆盖所有项目。

### 5.3 冲突处理

- 同步时优先使用三方合并/补丁应用（`git apply -3`、`git am -3`），不要整文件覆盖业务代码。
- **公共页面与通用模块回灌按“合并”而非“整页覆盖”**：以模板当前版本为基线，逐项核对模板原有的字段、校验、编辑状态重置、租户约束与测试；业务项目的页面若是另一套实现（例如精简了字段或删了表单校验），不得直接覆盖模板页，应取并集后再中性化。回灌前先对比旧版/新版调用的 API、表单字段与提交校验，缺失项要补回并写进模板 CHANGELOG。
- 若业务项目确实需要长期偏离模板（例如保留自有前端 scope），把差异限制在
  改名/配置/业务扩展点，并在项目文档记录；不要靠手工分叉公共源码来维持差异。
- 同步后必须跑项目全量或至少公共模块相关测试；若已有测试失败，先确认是否为项目已有问题，
  再决定是否阻塞同步并在提交说明中记录。

## 6. 快速检查清单

**模板发布前**

- [ ] 上游变更只在模板中处理，包名/运行时标识保持上游一致（前端）
- [ ] 公共包路径与导入名一致（后端 `platform_core.*`），迁移文件与 app label 未漂移
- [ ] lint / typecheck / 单测 / 迁移检查全部通过
- [ ] CHANGELOG 的 `Unreleased` 已更新并随发布提交收口
- [ ] 发布说明写出对业务项目的接线/迁移要求（如有）

**业务项目同步时**

- [ ] 只覆盖公共路径，不覆盖项目业务文件与业务配置
- [ ] 按发布说明补齐 settings / urls / Dockerfile / 依赖等接线变更
- [ ] 运行安装、迁移检查、测试、lint / 类型检查
- [ ] 在项目 CHANGELOG 记录同步的模板版本

**项目回馈模板时**

- [ ] 拆分出只含公共改动的提交
- [ ] 去除公司名称、业务字段与内部信息
- [ ] 补充或调整模板测试
- [ ] 更新模板 CHANGELOG，并在模板侧重新验证通过

## 7. AI 协作资产

模板族使用统一的 AI 协作资产，**唯一维护点在模板总仓根 `.ai/`**（与业务项目伞形仓的基线同源）；三个子模板仓不内置 `.ai/`，其 `AGENTS.md` 顶部指向总仓读取协议与 `.ai/` 路径。

- **目录归属**：`.ai/baseline/` 为通用基线（模板族维护）；`.ai/project/` 为模板族项目层（存放约定、禁词表）；`.ai/local/`（个人偏好、任务检查点、Playwright 配置）与 `.ai/index/` 不入库。
- **修改流程**：基线或项目层改动在模板总仓完成，并在总仓运行 `python .ai/baseline/scripts/check_assets.py` 与 `selftest.py`（9 项）；其他项目需要最新基线时从总仓复制 `.ai/baseline/`，禁止在子模板仓另存基线副本。禁止只改单处导致基线分叉。
- **入口与生成物**：总仓根 `AGENTS.md` 顶部写明读取协议；`CLAUDE.md`、`.cursor/rules/ai-assets.mdc`、`.github/copilot-instructions.md`、`.github` 的 PR/Issue 模板与技能目录由 `python .ai/baseline/scripts/ai_init.py`（内部调用适配脚本）在总仓生成并随总仓提交，不手工编辑。
- **子模板仓**：只保留各自工程代码、文档与 `AGENTS.md`；不提交 `.ai/`、`CLAUDE.md`、`.cursor/`、`.claude/`、`.workbuddy/skills/` 等 AI 资产派生物。
- **派生项目**：从模板新建项目时，从模板总仓取 `.ai/` 放到业务项目伞形仓根；若项目需要专属规则，写入该项目的 `AGENTS.md` 与 `.ai/project/`，通用改进回馈基线。
