# UI 设计语言与组件套件

> 面向中后台页面的一套轻量设计系统：底层仍是 `ant-design-vue`，在其上沉淀一层版式/展示组件（`@vben/common-ui` 的 `ui-kit`）与一组全局 CSS 类，深浅主题自动跟随。
>
> 配套代码：`packages/effects/common-ui/src/components/ui-kit/`、`apps/web-antd/src/styles/ui-kit.css`、`apps/web-antd/src/utils/chartKit.ts`、`apps/web-antd/src/utils/statusMapping.ts`、`apps/web-antd/src/utils/table-sort.ts`、`apps/web-antd/src/components/column-setting.vue`、`apps/web-antd/src/composables/use-column-settings.ts`。

## 一、边界与原则

| 层 | 用什么 | 说明 |
|---|---|---|
| 基础控件 | `ant-design-vue` | Table / Button / Input / Select / DatePicker / Modal / Drawer / Tooltip 照旧，不另起一套控件库 |
| 版式与展示骨架 | `ui-kit` 组件 | 纯 Vue 3 + scoped CSS，只引用 `--card` / `--border` / `--foreground` 等平台 CSS 变量 |
| 页面容器 | `@vben/common-ui` 的 `Page` | 保留 |
| 图标 | `@vben/icons` 的 `IconifyIcon` | 离线图标集，不引在线图标 |
| 图表 | `@vben/plugins` 的 ECharts 封装 | 主题与 tooltip 走 `chartKit.ts` |
| 表格样式 | 全局类 `.vben-table`（`ui-kit.css`，`bootstrap.ts` 引入） | 表头、行高、hover、分页与固定列统一一份，页面不再写 `:deep(.ant-table)` |

- 新页面不要另起炉灶，也不要把 `ui-kit` 组件复制进页面；
- 业务项目在自己的 layer 追加业务状态词、图表构造器或专属样式，不回写模板公共层。

## 二、公共组件（`@vben/common-ui`）

| 组件 | 用途 | 关键 props / slots |
|---|---|---|
| `PageHero` | 模块头/实体头：光晕卡 + kicker + 标题 + 说明 | `kicker` `title` `description` `align='center'\|'start'`；slots `back` `leading` `title` `title-extra` `description` `meta` `actions` |
| `PanelCard` | 内容卡片容器（默认无内衬，放工具栏/表格） | `title` `description` `padding='none'\|'sm'\|'md'`；slots `title` `description` `extra`、默认插槽 |
| `StatTile` | 指标块（KPI 卡），支持语义色 | `label` `value` `tone`（`success/warning/caution/danger/info/muted/default`）`hint` `hintTone` `size='md'\|'sm'` `color`（内联色优先）；slot `hint` |
| `SegTabs` | 分段/页签/区间切换（`v-model`） | `modelValue` `options: {label,value,icon?,disabled?}[]` `variant='pill'\|'plain'\|'underline'` `size='md'\|'sm'`；slot `option` |
| `EmptyState` | 空态：图标底框 + 标题 + 说明 + 步骤条 + 动作 | `icon` `title` `description` `steps` `framed` `compact`；slots `action` / `description` |
| `FilterChips` | 筛选行：左侧标签 + 一组 chip，单选/多选/可关闭 | `label` `labelTitle` `options` `modelValue` `multiple` `closeable` `showUnlimited` `unlimitedLabel` `wrap` `disabled`；默认插槽追加内容 |
| `StatusChip` | 状态/标签 chip，语义色随深浅主题 | `tone='success'\|'warning'\|'caution'\|'danger'\|'info'\|'muted'` `variant='soft'\|'outline'\|'plain'` `dot`；默认插槽为文字 |
| `KeyValueList` | 键值对元信息（抽屉/详情头部/小卡） | `items: KeyValueItem[]` `columns=1\|2\|3` `size='sm'\|'md'`；slot `value` |
| `FilterBar` | 标准筛选工具栏：主控件 + 右侧操作 + chips + 可折叠高级筛选 | `loading` `showReset` `hasFilters` `expandable` `resetLabel` `expandLabel` `collapseLabel` `defaultExpanded`；slots `default` `extra` `chips` `advanced`；emit `reset` `update:expanded` |
| `DetailDrawer` | 标准侧滑详情抽屉，支持 `v-model:open` 与多层 Esc 栈 | `open` `title` `subtitle` `kicker` `width=640` `loading`；slots `header-extra` `default` `footer` `title` `subtitle`；emit `update:open` `close` |
| `SectionHeader` | 卡片内分区标题/副文/右侧操作 + 脚注 | `title` `subtitle` `footnote` `tight`；slots `title` `subtitle` `extra` `default` `footnote` |

### 表格列设置（app 层通用组件）

- `ColumnSetting`（`apps/web-antd/src/components/column-setting.vue`）：标准工具条按钮 + 面板，支持勾选、全选/取消全选、重置与拖动已选列调整顺序；按钮沿用 antd 默认尺寸，与筛选条里的主操作按钮对齐。
- `useColumnSettings`（`apps/web-antd/src/composables/use-column-settings.ts`）：
  - 固定列（`fixed: 'left' | 'right'`）始终显示、不进面板；中间列按 `modelValue` 顺序渲染；
  - 偏好按 `storageKey` 写入 `localStorage`，损坏或旧键自动丢弃并回落默认列；`defaultKeys` 控制默认显示哪些中间列，`excludeKeys` 排除仅导出/辅助列；
  - 返回 `columnKeys / settingOptions / resetColumns / tableScrollX / visibleColumns`，表格直接绑 `:columns="visibleColumns"` 与 `:scroll="{ x: tableScrollX }"`。
- 服务端分页表格的排序回调用 `utils/table-sort.ts` 的 `resolveSortField(sorter)` 取列键：没有 `dataIndex` 的派生列靠 `columnKey` 兜底，避免点列头「点了没反应」。

## 三、全局 CSS 类（`apps/web-antd/src/styles/ui-kit.css`，`bootstrap.ts` 引入）

| 类 | 用途 |
|---|---|
| `.vben-table` / `.vben-table.is-framed` | 统一 antd Table 的表头、行高、hover、分页与固定列头；需要外框圆角时加 `is-framed` |
| `.vben-num` | 数字/日期列等宽对齐（`tabular-nums`） |
| `.vben-footnote` | 区块底部口径注脚 |
| `.vben-kpi-strip` | 详情页顶部 KPI 指标条容器（内放 `StatTile`） |
| `.vben-page-stack` | 页面区块纵向节奏（`gap: 14px`） |
| `.vben-filter-row` / `.vben-filter-label` / `.vben-filter-chips` / `.vben-chip*` / `.vben-expand-toggle` | 筛选行与筛选 chip 的视觉（与 `FilterChips` / `FilterBar` 配套） |
| `.vben-wrap-anywhere` / `.vben-nowrap` / `.vben-change-cell` | 长文本折行、强制不换行、可悬停提示的变更下划线 |

表格统一挂 `class="vben-table"`，禁止在各页面重复写 `:deep(.ant-table)` 覆盖。

## 四、设计 token

- **圆角**：hero 16 · 卡片 14 · 内嵌面板 12 · 控件 8 · chip/tag 6 · 胶囊 999。
- **表面**：卡片 `hsl(var(--card))`；嵌套面板 `hsl(var(--background-deep) / 45%)`；表头/筛选条/分段容器 `hsl(var(--muted) / 45~55%)`。
- **描边**：外框 `1px solid hsl(var(--border))`；内部分割 `hsl(var(--border) / 60~75%)`。
- **头部光晕**：`radial-gradient(560px 180px at 0% 0%, rgb(22 119 255 / 14%), transparent 70%)`，叠在 `--card` 上；卡内 KPI 右上角同款小光斑（52px）。
- **字阶**：hero 标题 21/700，kicker 11/600 `letter-spacing: .08em` 主色，副文 12.5/1.6 muted；卡标题 13.5/600，卡副文 11.5 muted；表头 11.5/500 muted；正文 12.5；指标数值 19/700 `tabular-nums`；详情大数 32/700。中文行高 1.5~1.7。
- **语义色**：主色 `#1677ff`；涨 `#f56c6c` / 跌 `#10b981`（红涨绿跌习惯）；警示 `#d97706`；风险 `#dc2626`；正常 `#059669`；中性置灰 `#6B7280`。
- **节奏**：页面块间距 14px，卡片内 12~18px，chip 间 6px，指标网格 gap 10px；卡片 hover 边框 `rgb(22 119 255 / 35%)` + `translateY(-1px)`；过渡 `0.16s ease`。
- **响应式**：KPI 网格 2 → 4（≥700px）→ 7（≥1280px）；图表网格 1 → 2 栏（≥1200px）。
- **图标**：只在承载信息时使用（操作、状态、空态、区分），不加纯装饰图标。

## 五、图标使用规范（必要性原则）

- 可加：操作性按钮（新建 `+`、刷新、保存、复制、编辑、返回）；状态信息（状态圆点、告警）；空态插画；输入框搜索提示。
- 不加：列表行首「名称首字」方块头像；页面头部重复菜单图标的装饰块；文字已自解释的 tab 图标。
- 判断三问（任一为「是」就不加）：去掉它是否丢失信息？是否和旁边文字重复？是否每行都长得一样？

## 六、标准页面组装公式

1. **标准列表页**
   `Page → PageHero → PanelCard（FilterBar + class="vben-table" + StatusChip + EmptyState）`
   - `FilterBar` 的 `#default` 放主筛选控件，`#extra` 放列设置、导出、唯一 primary 新建按钮，`#chips` 放 `FilterChips` 或总数，`#advanced` 放高级筛选；
   - 状态列走 `<StatusChip :tone="resolveStatusTone(row.status)" />`，数字列挂 `.vben-num`，页底注脚挂 `.vben-footnote` 或 `SectionHeader`；
   - 列多或默认列有代价时接 `ColumnSetting + useColumnSettings`，默认隐藏次要列、允许勾选与拖动排序。

2. **标准实体详情页**
   `Page → PageHero（#back + kicker + 名称 + #title-extra 状态 + #actions）→ .vben-kpi-strip（StatTile）→ SegTabs → PanelCard + KeyValueList / SectionHeader + 图表`

3. **标准弹窗 / 抽屉**
   - 详情查看统一用 `DetailDrawer` + `KeyValueList`（默认宽 640，宽表 840 或百分比；多层抽屉 Esc 只关最上层）；
   - 新建/编辑表单 `Modal` 宽度只取 `520 / 680 / 840` 三档，底部按钮右对齐、主操作唯一。

4. **门禁**：不新增整页 scoped CSS；不新增 `:deep(.ant-table)`；不手写状态色映射；同构多入口抽共享组件，不复制页面。

## 七、图表与状态

- `chartKit.ts` 导出：
  - `getBaseChartTheme()`：跟随 `html.dark` 返回轴/网格/文本/tooltip 色与统一字体族；
  - `getBaseTooltipConfig(formatter?, options?)`：统一毛玻璃 tooltip 基底，热力图/环形图等 item 触发传 `trigger: 'item', axisPointer: false`；
  - `CHART_PALETTE`（10 色，首色主色蓝、次色琥珀橙、第三色青绿）、`UP_COLOR` / `DOWN_COLOR`、`PRIMARY_COLOR`；
  - `buildTrendLineOption({ series, markers, yLeft, yRight, legend, tooltip })`：日期并集、多序列、左右双轴、事件 `markLine` 与提示徽标、自定义 tooltip 统一在内处理。
- `statusMapping.ts`：`resolveStatusTone(codeOrLabel)` 把状态码/中文标签归一化为 `StatusChip` 的 tone（大小写、空格、下划线、连字符不敏感），未知值回退 `muted`；`STATUS_TONE_RULES` 是唯一字典。业务项目追加状态词在各自项目层做，不把业务词塞回模板。
- 图表约定：`grid.right` 至少 34（有右轴时 46），避免末位 X 轴标签被裁；面积图主色线 + 竖向渐变；瀑布图 0 贡献传 `null` 不出假柱；相关性热力图必须配 `visualMap`；环形图 legend 建议外置；深色/浅色切换后重新调用 chartKit 取主题并 `setOption`。

## 八、踩坑与自检

- scoped CSS 里不要写 `:global(.dark) .foo`：Vue SFC 编译会把它误压成 `.dark { ... }`；正确写法是 `.dark .foo { ... }`，正文需显式 `color: hsl(var(--foreground))`；
- 表格统一 `class="vben-table"`（外框圆角加 `is-framed`）；固定列头不透明背景已在 `ui-kit.css` 用 `color-mix` 统一；
- 新页面状态统一 `resolveStatusTone()` + `StatusChip`；筛选栏、抽屉、分区标题分别用 `FilterBar` / `DetailDrawer` / `SectionHeader`；
- 改完运行 `pnpm lint`、`pnpm -F @vben/web-antd run typecheck`、`pnpm test:unit`、`pnpm run build:antd`，并对深浅两套主题各截一次页面检查。
