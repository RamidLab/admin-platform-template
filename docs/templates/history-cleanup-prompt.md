# 存量仓库 Git 历史整理指令模板

> 用途：当项目历史里堆积了 merge commit、口语/英文提交、缺失 CHANGELOG 条目或错乱的
> tag/Release 时，把下面指令交给自动化助手或维护者执行。执行前必须替换尖括号占位参数，
> 并确认已完成备份。**历史重写与强推属于破坏性操作，必须先备份、本地验收并获团队确认。**

---

请按 `docs/git-workflow.md` 及以下规则整理本仓库的历史、CHANGELOG、版本文件、tag 与 Release
（不要自行简化规则）：

1. **先备份**：每个仓库创建 `git bundle create <backup-dir>/<repo>.bundle --all`、
   未提交改动 `git diff` / `git diff --cached` 的 patch、未跟踪文件 tar，
   并用 `git update-ref refs/rewrite-backup/main-<date> HEAD` 保存旧 `main`。
   未完成可回退备份前不得开始重写。
2. **范围**：只重写从 `<起始日期或基线提交>` 到 `HEAD` 的 first-parent 主链；
   基线及之前的提交、tag 与 Release 保持不变。
3. **提交**：
   - 按天按主题聚类，把平凡提交（版本号、`chore`、锁文件、诊断、lint、格式、小文档）
     并入相邻功能提交；每天保留多个主题提交，不压成一笔；
   - 消除所有 merge commit（线性化，保留合并后的最终树）；
   - 提交信息统一 `type(scope): 正式中文描述`，保留技术标识，不写版本号与阶段标识；
   - 用 `git commit-tree` 逐笔重建，保留原 author/committer 与日期，代码树除允许文件外不变。
4. **CHANGELOG**：
   - 顶部始终 `## [Unreleased]`；每个发布版本一节 `## [x.y.z] - YYYY-MM-DD`；
     只写有内容的英文分类（Added/Changed/Deprecated/Removed/Fixed/Security）；
   - 扁平单层条目，`- **主题**：细节一；细节二。`，不用嵌套列表；
   - 每笔主题提交的 diff 带对应 CHANGELOG 条目，不单独做“整理 CHANGELOG”提交；
   - 维护底部 `[unreleased]` 与逐版本 compare 脚注。
5. **版本号**：
   - 从历史最新版本继续递增，不跳号；
   - 进入新自然月且该发布批次含 `feat` → `minor + 1` 且 `patch = 0`；
     其余月内发布 → `patch + 1`；
   - 每个发布批次的最后一笔为版本收口提交：`Unreleased` 升为 `## [x.y.z] - 日期`，
     新建空 `Unreleased`，同步版本文件（前端根 `package.json` 与发布应用 `package.json`；
     Python 仓 `pyproject.toml` 与 `uv.lock` 对应行），提交信息不写版本号。
6. **未提交改动**：
   - 临时产物（截图、旧构建、本机媒体、诊断输出）移到仓库外备份目录，不入库；
   - 剩余源码按主题拆成若干提交，逐笔补 CHANGELOG 条目，最后一笔收口新版本；
   - 提交前跑仓库自带 lint / typecheck / test，不跳过钩子；完成后工作区必须干净。
7. **Tag**：
   - 沿用 `vX.Y.Z` 格式（默认轻量 tag），指向各版本收口提交；
   - 删除重写窗口中已不在新 `HEAD` 祖先链上的旧 tag（附注 tag 先 peel 到 commit 判断）；
   - 基线之前的可达 tag 保留。
8. **Release（如使用 GitHub Releases）**：
   - 标题 `vX.Y.Z — 简短中文主题`；正文为该版本 CHANGELOG 小节，分类从 `###` 改为 `##`；
   - 删除失效 tag 对应的旧 Release 与同名旧 Release 后重建；基线之前的历史 Release 保留；
   - 多远端（`<remote-a>`、`<remote-b>`）都同步；token 只从环境变量读取，不写入文件或日志；
   - Release 列表接口可能漏掉孤儿记录，清理前用 `gh release list` 交叉核对。
9. **推送与验收**：
   - 本地验收通过并再次确认备份后，对每个远端执行 `git push --force <remote> main:main`、
     `git push --force <remote> --tags` 并删除远端 stale tags；
   - 核对：远端 `main` == 本地 `HEAD`；本地/远端 tag 集合一致；Release 无失效标签且最新版本正确；
     `git status` 干净；`git rev-list --merges --count HEAD == 0`；每笔主题提交带 CHANGELOG；
     每个新 tag 指向正确收口提交；代码树除 CHANGELOG/版本文件外无意外变化。
   - 破坏性操作前若不确定，先停下询问。

本项目参数：

- 仓库：`<repo paths>`
- 起始基线：`<date / base commit>`
- 远端：`<remote names and URLs>`
- 令牌环境变量：`<TOKEN_ENV_NAME>`（不要把值写入任何文件或输出到日志）
