# Release 示例

Tag：`vX.Y.Z`
Title：`vX.Y.Z — 简短中文主题`

Body：

```md
## Added

- **主题一**：细节一；细节二。
- **主题二**：细节一。

## Changed

- **行为调整**：改前口径与改后口径各一句话说明。

## Fixed

- **问题现象**：修复方式与影响范围。
```

要点：

- 标题使用长破折号 `—`，两侧各一个空格。
- 正文分类标题使用 `## Added` / `## Changed` / `## Deprecated` / `## Removed` /
  `## Fixed` / `## Security`，不要保留 CHANGELOG 中的 `###` 层级。
- 正文直接来自该版本 `CHANGELOG.md` 小节，去掉版本标题行；每个版本一个 Release，
  不要把多个版本堆在同一个 body。
- `base` 之前的历史 Release 保留；重建的 Release 先删除同名旧记录再创建。
