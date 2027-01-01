# Git 提交、CHANGELOG 与发布规范

本规范适用于 `admin-platform-template` 三套子模板（`frontend/`、`backend/`、`mcp-service-template/`）
以及基于模板创建或派生出的所有项目仓库。三套模板互相独立，每个独立仓库各自遵守本规范；
同一项目的多仓发布批次可以共用同一个版本号，也可以各自按发布节奏收口。

> 目标：提交可读、历史可追踪、变更说明和版本号只有一个真实来源，任何一个已经发布的版本都能从
> `CHANGELOG + tag + Release` 还原出来。

---

## 1. 总则

- **每个仓库一份 `CHANGELOG.md`**，跟随仓库根目录；模板内的 `frontend/`、`backend/`、
  `mcp-service-template/` 各自维护自己的 `CHANGELOG.md`。
- **`main` 保持线性、随时可发布**：不把未完成的功能直接堆在主分支上，也不保留无意义的合并提交。
- **版本号只出现在四处**：版本文件、`CHANGELOG.md`、Git tag、Release。提交信息、代码注释、
  测试名称里都不写版本号与阶段标识（如 `v1.2.3`、`P1`、`Phase 2`）。
- **小步提交，批次收口**：日常变更先进入 `CHANGELOG.md` 的 `## [Unreleased]`；一个发布批次
  （例如一周或一个迭代）的最后一笔提交做“版本收口”，把 `Unreleased` 升格为正式版本节。
- **不绕过质量门**：提交前跑仓库自带的 lint / typecheck / test；不要用 `--no-verify` 跳过钩子。

---

## 2. 分支与提交

### 2.1 分支与线性历史

- 新功能、修复、重构从 `main` 拉短生命周期分支，例如 `feat/product-filter`、
  `fix/login-refresh`。
- 合并回 `main` 时使用 **squash merge** 或 **rebase merge**，保持 `main` 为线性历史；
  不要用普通 merge commit 把分支拓扑带进主分支。
- 提交前先 `git fetch` 并 rebase 到最新 `main`，在最新代码上跑完测试。
- **禁止在共享分支上强推**。只有在执行第 6 节的“存量仓库历史整理”且完成备份、并经团队确认后，
  才允许整理后强制推送，且必须先推送 tag、核对远端 SHA 与 Release。
- 同一个主题拆成多笔提交时，按“可独立理解、可独立回滚”的粒度拆分，避免把互不相关的业务、
  重命名、格式化混在一笔里。

### 2.2 提交信息

格式统一为：

```
<type>(<scope>): <中文描述>
```

- `type` 取值：

| type | 用途 |
|---|---|
| `feat` | 新功能 |
| `fix` | 缺陷修复 |
| `perf` | 性能优化 |
| `refactor` | 不改变行为的重构 |
| `docs` | 文档 |
| `test` | 测试 |
| `style` | 格式、样式（不改变逻辑） |
| `chore` | 工程杂项、依赖、版本收口 |

- `scope`：业务模块名（Python 后端/MCP 常用）、包名，或跨包/整仓变更使用 `project`；
  前端已接入 commitlint，scope 以仓库实际校验配置为准。
- 中文描述使用**正式书面语**：一句话说明“做了什么/修了什么/为什么”，避免“修好、兜底、顺手、
  别再加、白屏、卡死”等口语，避免中英文混用作动词（例如 `fix limit 跳码` 应写成
  `修复 limit 参数跳码问题`）。
- 保留技术名词、函数名、字段名、接口路径与命令名（如 `prod_nav_date`、`CHANGELOG`、
  `runserver`）。
- 不写版本号、阶段标识、日期与无意义前缀；不要出现 `Merge pull request ...`、
  `update`、`fix bug`、`wip` 之类无法回溯的提交信息。
- 多笔提交整理或合并后，提交摘要不得只写“完善 XX 等功能”，要保留具体主题与行为变化。
- **版本收口提交**同样遵守“提交信息不写版本号”的规则，例如：
  `chore(project): 收口发布批次并升版`。

### 2.3 提交内容边界

- 不提交临时产物、旧构建目录、截图、调试日志和本机媒体文件。确需保留的先移到仓库外备份目录，
  不要留在 Git 历史里。
- 用 `git add <files>` 逐文件/逐目录暂存，避免 `git add -A` 把 `.bak`、`dist.bak-*` 带上。
- 依赖锁文件（`pnpm-lock.yaml`、`uv.lock`）只由包管理器更新，不手工编辑。
- 纯格式化、重命名文件等大范围无行为变更，尽量单独成提交，不和业务逻辑混在一起，
  方便 review 与 `git blame`。

---

## 3. CHANGELOG 规范

`CHANGELOG.md` 采用 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/) 的结构与
[语义化版本](https://semver.org/lang/zh-CN/) 的思路，正文用中文，分类标题用英文。

### 3.1 文件结构

```md
# 更新日志 / # Changelog

本文件记录项目中所有重要变更。

格式基于 Keep a Changelog 与语义化版本控制。

## [Unreleased]

### Added

- **主题**：细节一；细节二。

## [x.y.z] - YYYY-MM-DD

### Changed

- **主题**：改前改后的口径与影响。

[unreleased]: https://github.com/<org>/<repo>/compare/v<prev>...HEAD
[x.y.z]: https://github.com/<org>/<repo>/compare/v<prev>...v<x.y.z>
```

可直接复制 [`docs/templates/changelog-header.md`](templates/changelog-header.md) 作为新项目起点。

### 3.2 硬规则

- **`## [Unreleased]` 永远在最顶部**；开发中的变更先写这里，不在日常提交里提前造版本号。
- 每个已发布版本一节：`## [x.y.z] - YYYY-MM-DD`（版本号不带 `v`，日期为 ISO 8601），
  新版本在上、旧版本在下。
- 分类只用英文：`### Added` / `### Changed` / `### Deprecated` / `### Removed` /
  `### Fixed` / `### Security`；没有内容的分类不写。
- **扁平单层列表**：每条一行 `- **主题**：细节一；细节二；细节三。` 或 `- 描述。`，
  不用嵌套子列表或缩进树；句末使用中文句号。
- 条目写面向使用者的行为变化，不写“修改文件 X”或只写“完善 XX 等功能”；有口径、边界、
  破坏性变化时在条目里说清。
- **每笔功能/修复/文档提交都在自己的 diff 中带上对应的 `CHANGELOG.md` 条目**（纯 `chore`、
  纯格式或 CI 调整可不写）。不要最后再补一个独立的 `docs: 整理 CHANGELOG` 提交；
  存量整理时把 CHANGELOG 条目并入对应的主题提交。
- 旧版本节风格不统一时，在整理存量历史时按本规范的扁平风格补齐，保证整份文件前后一致。
- 文件底部维护 compare 脚注：`[unreleased]` 指向最新已发布版本到 `HEAD`，
  每个版本指向上一版本到本版本；仓库地址/组织名由项目创建时替换。
- 不要在 CHANGELOG 中写公司内部地址、账号、密钥或业务敏感信息；项目专属业务说明留在项目仓库的
  CHANGELOG 中，不回写进通用模板的 CHANGELOG。

---

## 4. 版本号与版本收口

### 4.1 版本号规则

- 延续历史最新版本递增，**绝不跳号、断代或回退**；发版前对照最新 tag 与 CHANGELOG 校验。
- **自然月发布**：
  - 进入新的自然月，且本发布批次包含 `feat`（新功能）→ `minor + 1`，`patch` 归 `0`；
  - 同一自然月内的功能补充、修复、维护 → `patch + 1`；
  - `major` 仅在明确的不兼容变更时使用，需在 CHANGELOG 的 `Changed`/`Removed` 中写清迁移影响。
- 初始模板项目从 `0.1.0` 起；已有历史版本的项目从历史最新版本继续，不另起跳号。
- **版本文件必须同步修改**：

| 项目类型 | 需要同步的版本文件 |
|---|---|
| 前端（pnpm monorepo） | 根 `package.json`、实际发布应用 `apps/web-antd/package.json`；如使用 Changesets，由 `pnpm changeset` / `pnpm version` 推进，锁文件由 pnpm 更新 |
| 后端（uv / Django） | `pyproject.toml`、`uv.lock` 中对应包名的 `version` |
| MCP 服务（uv） | `pyproject.toml`、`uv.lock` 中对应包名的 `version` |

> 前端模板默认启用 Changesets 并将内部包设为 `fixed` 版本组：不要手改子包 `version` 或
> `pnpm-lock.yaml`。无论使用 Changesets 还是手工收口，最终根 `package.json` 与发布应用
> `package.json` 的版本必须与本次 tag 一致。

### 4.2 版本收口步骤

一个发布批次的**最后一笔提交**负责收口：

1. 确认本次所有变更都已在 `CHANGELOG.md` 的 `## [Unreleased]` 下有对应条目；
2. 按 4.1 计算新版本号 `x.y.z`；
3. 把 `## [Unreleased]` 下的内容移动到新的 `## [x.y.z] - YYYY-MM-DD` 小节，
   并在顶部新建空的 `## [Unreleased]`；
4. 同步修改 4.1 表中的版本文件，更新底部 compare 脚注（`[unreleased]` 与 `[x.y.z]`）；
5. 跑完仓库的 lint / typecheck / test 与构建；
6. 提交一笔版本收口提交，提交信息不写版本号，例如
   `chore(project): 收口发布批次并升版`。

版本收口提交会同时改变 `CHANGELOG.md` 与版本文件，这是允许的例外；其他任何普通提交不要顺手
改版本号。

---

## 5. Tag 与 Release

### 5.1 Tag

- 每个版本打一个 tag：`vX.Y.Z`，指向该版本的**版本收口提交**。
- 默认使用轻量 tag（与模板现有历史保持一致）：

```bash
git tag vX.Y.Z <version-close-commit-sha>
```

如果项目团队决定使用附注 tag（`git tag -a vX.Y.Z -m "..."`），同一仓库必须始终统一一种；
附注 tag 清理时要先 peel 到 commit 再判断祖先关系：

```bash
git rev-parse <tag>^{commit}
```

- **已发布 tag 不移动、不复用、不覆盖**；只有历史整理时才允许按第 6 节流程重建。
- 推送 tag：

```bash
git push <remote> vX.Y.Z
```

### 5.2 Release

使用 GitHub Releases（或等价平台）时，每个版本创建一个 Release：

- 标题：`vX.Y.Z — 简短中文主题`（长破折号 `—` 两侧各一个空格）；主题优先取该版本
  CHANGELOG 第一条加粗主题，否则取首句短摘要。
- 正文：直接取该版本 `CHANGELOG.md` 小节，去掉版本标题行，把 `### Added` / `### Changed` /
  `### Fixed` 转成 `## Added` / `## Changed` / `## Fixed`。
- 每个版本一个 Release，不要把多个版本堆进同一个 body；
  [`docs/templates/release-notes.md`](templates/release-notes.md) 提供了示例。
- Release 正文必须与对应版本的 CHANGELOG 小节一致；改 CHANGELOG 时同步更新已发布 Release。

### 5.3 多远端同步

同一个仓库配置多个远端时（例如组织仓库与个人 fork、内网与公网镜像），每个远端都要同步：

```bash
git push <remote> main:main
git push <remote> --tags
```

- 删除远端不再存在的旧 tag：

```bash
git push <remote> --delete refs/tags/<old-tag>
```

- 删除 tag 前先用 `git rev-parse <tag>^{commit}` 确认它已不在新历史中；
  保留基线之前可达的历史 tag 与 Release。
- 通过 REST API 管理 Release 时，token 只从环境变量读取，不写入文件、不打印到日志；
  `GET /repos/{owner}/{repo}/releases` 可能漏掉孤儿 Release，清理前用
  `gh release list -L 300 --json tagName` 或逐个 tag 查询交叉核对。
- 核对清单：
  - 每个远端 `main` SHA 与本地 `HEAD` 一致；
  - 每个远端 tag 集合与本地一致；
  - 每个 Release 的 tag 都在本地 tag 集合中，最新 Release 对应最新版本；
  - 本地所有 tag 的 peeled commit 都是当前 `HEAD` 的祖先；
  - `git status` 干净。

---

## 6. 存量仓库一次性整理（可选，破坏性操作）

如果旧仓库历史中已经有大量 merge commit、口语文案、缺失的 CHANGELOG 条目或错乱的 tag/Release，
在**团队明确同意**后可以按本节做一次整理。整理会重写 `main` 历史并强推，必须全程可回退。

### 6.1 先备份

每个仓库整理前都要创建可回退备份：

```bash
git bundle create ../_backups/git-rewrite-YYYYMMDD/<repo>.bundle --all
git diff HEAD > ../_backups/git-rewrite-YYYYMMDD/<repo>.dirty.patch
git diff --cached > ../_backups/git-rewrite-YYYYMMDD/<repo>.staged.patch
git ls-files --others --exclude-standard -z | tar --null -T - -czf \
  ../_backups/git-rewrite-YYYYMMDD/<repo>.untracked.tgz
git update-ref refs/rewrite-backup/main-YYYYMMDD HEAD
```

### 6.2 整理范围与重建

1. **圈定基线**：选一个日期或已稳定提交作为 `base`，只重写 `base..HEAD` 的链；
   `base` 及之前的提交、tag 保留。
2. **按天按主题聚合**：以 `git log --first-parent` 列出主链提交，按作者日期和主题聚类；
   把平凡提交（版本号、锁文件、诊断、lint、纯格式、小文档）并入相邻的功能提交，
   每天保留多个主题提交，不要压成一笔。
3. **线性化**：处理 merge commit 时取合并后的最终树，吸收侧分支的语义进主题描述，
   重写后链上 `git rev-list --merges --count HEAD` 必须为 `0`。
4. **规范提交信息**：按 2.2 用正式中文重写；保留作者/提交者日期与原始技术标识。
5. **逐提交写 CHANGELOG**：把每条主题提交对应的条目写进它自己的 diff；
   不要额外生成“整理 CHANGELOG”提交。
6. **版本收口**：按发布批次在每个收口提交中同步改 CHANGELOG、版本文件与脚注；
   同一版本只对应一个收口提交。
7. **重建方式**：推荐用 `git commit-tree` 在临时 index 上逐笔重建（保留作者/提交者身份、
   日期与代码树），不要直接用 `git rebase` 硬改导致日期丢失与冲突噪声。
   每笔重建后校验：除 `CHANGELOG.md`、版本文件、脚注外，代码树与旧提交一致。
8. **tag 与 Release 清理**：
   - 按版本号首次出现在 `CHANGELOG.md` 的收口提交建立版本→提交映射，重建轻量 tag；
   - 删除重写窗口中已不在 `HEAD` 祖先链上的旧 tag（附注 tag 先 peel 到 commit 判断）；
   - 删除对应旧 Release，按 5.2 风格重建；`base` 之前的历史 tag/Release 保留。
9. **推送与核对**：全部本地验收通过并再次确认备份后，再对每个远端执行
   `git push --force <remote> main:main`、`git push --force <remote> --tags` 与旧 tag 清理；
   核对第 5.3 节清单。

> 模板不附带带具体项目路径/远端/业务配置的整理脚本；需要脚本化处理时，
> 可基于本规范编写通用巡检工具。`docs/templates/history-cleanup-prompt.md` 提供了一份
> 可交给自动化助手的通用指令模板，使用前必须替换占位参数并确认备份。

---

## 7. 发布前验收清单

- [ ] `git status --short` 为空（临时产物已移出仓库）
- [ ] 主链无 merge commit（`git rev-list --merges --count HEAD` 为 `0`，或本仓库明确采用线性策略）
- [ ] 每笔功能/修复/文档提交都带对应的 `CHANGELOG.md` 条目
- [ ] `## [Unreleased]` 在顶部；发布版本节使用 `## [x.y.z] - YYYY-MM-DD` 且分类英文
- [ ] 版本文件与最新 tag / CHANGELOG 版本一致（前端含根与发布应用；Python 含 `pyproject.toml` 与 `uv.lock`）
- [ ] 版本收口提交为最后一笔；tag 指向收口提交；Release 正文与 CHANGELOG 一致
- [ ] lint / typecheck / test 通过，未跳过钩子
- [ ] 需要同步的远端均已完成 main、tag 与 Release 核对

---

## 8. 与本模板的关系

- 三套子模板根目录都有自己的 `CHANGELOG.md`，根目录的 `AGENTS.md` 汇总全族共同约定；
  进入子模板工作时以该子模板的 `AGENTS.md` 为补充，冲突处本规范优先。
- 模板自身的版本与发布仅用于同步框架能力；由模板派生的业务项目应继承本规范，
  把业务变更记录写入项目自己的 CHANGELOG，不要把公司名称、内部地址或业务字段写回模板仓库。
- 前端模板的上游依赖同步（如样式/布局框架升级）同样遵循本规范：每次同步作为一个主题提交
  进入 `Unreleased`，不要单独为版本号或锁文件刷一堆无意义提交。
- 模板与派生项目之间的同步方向、公共层归属、业务项目回馈通用修复的步骤见
  [`template-sync.md`](template-sync.md)。
