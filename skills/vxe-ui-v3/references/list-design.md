---
name: vxe-list-design
description: 基于 vxe-design 的 Vue 2 列表设计器代码。当用户要求使用 vxe-list-design 创建拖拉拽列表设计器时使用，配套渲染视图组件 vxe-list-view。注意：组件与类型来自独立的 vxe-design 包；收录时官方 v3 文档未提供该组件的示例支持（示例页为占位空 Demo），正文仅为占位说明，API 表保留供参考，生成具体代码前务必以 vxe-design 官方最新文档为准，勿凭空编造属性与用法。
---

# vxe-list-design 列表设计器

vxe-design 提供的可视化列表设计器，拖拉拽生成列表 JSON 数据，配套渲染视图组件 vxe-list-view 生成列表视图，也可与表单设计器 vxe-form-design 联动。

注意：本技能包收录时，官方 v3 文档中该组件的示例页为占位空 Demo，暂无可参考的官方示例代码；以下仅保留基础说明与官方 API 表，使用前请核对 vxe-design 官方最新文档。

命名约定与易混点：

- 组件与类型来自独立包 `vxe-design`（不是 `vxe-pc-ui`），需 `import VxeUIDesign from 'vxe-design'` 并 `Vue.use(VxeUIDesign)`，样式引入 `vxe-design/lib/style.css`。
- 按需加载：借助 `babel-plugin-import`（`libraryName: 'vxe-design'`）可单独引入 `VxeListDesign`、`VxeListView` 并通过 `VxeUI.component(...)` 注册，组件按需加载不带语言包和主题，需手动导入。
- 渲染视图组件为 `vxe-list-view`，与 `vxe-list-design` 配套使用，不要与 `vxe-list` 混淆。
- 与表单设计器联动时，通过 `loadFormDesignConfig(config)` 传入表单设计器产出的 JSON（具体用法以官方文档为准）。
- 本组件暂无官方示例数据，以下章节为占位说明。

## 最小示例

官方 v3 文档暂无该组件的可运行示例数据（示例页为占位空 Demo）。如需使用，请查阅 vxe-design 官方文档的最新说明；请勿凭空编造组件属性、事件与用法。

## 关键用法模式

官方 v3 文档暂无该组件的示例数据，待官方文档补充后再行收录。若需列表设计能力，请先确认目标项目已安装 `vxe-design` 并参照其官方文档；下方 API 表（Props/Methods）来自官方 API 数据，可作属性参考。

## API

### vxe-list-design Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string |  |  |  | 尺寸 |  |
| height | number \| string | 400 |  |  | 高度 |  |
| config | any |  |  |  | 设计器配置 |  |
| show-pc | boolean |  |  |  | 显示电脑端设计 |  |
| show-mobile | boolean |  |  |  | 显示移动端设计 |  |
| action-codes | string[] |  |  |  | 操作按钮列表 |  |

### vxe-list-design Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getConfig() |  |  |  |  | 获取配置 |
| loadConfig(config) |  |  |  |  | 加载配置 |
| reloadConfig(config) |  | config: VxeListDesignDefines.ListDesignConfig |  |  | 重新加载设计器配置 |
| loadFormDesignConfig(formDesignConfig) |  | formDesignConfig: VxeFormDesignDefines.FormDesignConfig |  |  | 加载表单设计器配置 |
| reloadFormDesignConfig(formDesignConfig) |  | formDesignConfig: VxeFormDesignDefines.FormDesignConfig |  |  | 重新加载表单设计器配置 |
| clearConfig() |  |  |  |  | 清除配置 |

### vxe-list-view Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| config | any |  |  |  | 列表设计器配置 |  |
| loading | boolean | false |  |  | 加载中 |  |
| height | number \| string |  |  |  | 高度 |  |
| action-buttons | any[] |  |  |  | 操作按钮列表 |  |
| grid-options | any |  |  |  | 表格配置项 |  |
| grid-options.id | string |  |  |  |  |  |
| grid-options.data | any[] |  |  |  |  |  |
| grid-options.height | number \| string |  | %, px |  |  |  |
| grid-options.minHeight | number \| string | 默认 144，继承 setConfig.table.minHeight | %, px |  | 表格最小高度 |  |
| grid-options.maxHeight | number \| string |  | %, px |  |  |  |
| grid-options.autoResize | boolean | 默认 true，继承 setConfig.table.autoResize |  |  |  |  |
| grid-options.syncResize | boolean \| string \| number |  |  |  |  |  |
| grid-options.resizable | boolean | 默认 false，继承 setConfig.table.resizable |  |  | 已废弃，被 column-config.resizable 替换 | ❌ 已废弃 |
| grid-options.stripe | boolean | 默认 false，继承 setConfig.table.stripe |  |  |  |  |
| grid-options.border | boolean \| string | 默认 false，继承 setConfig.table.border | default（默认）, full（完整边框）, outer（外边框）, inner（内边框）, none（无边框） |  |  |  |
| grid-options.padding | boolean | 默认 true，继承 setConfig.table.padding |  | 3.9.0 |  | ❌ 已废弃 |
| grid-options.round | boolean | 默认 false，继承 setConfig.table.round |  |  |  |  |
| grid-options.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-options.loading | boolean | true |  |  |  |  |
| grid-options.align | string | left | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-options.headerAlign | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-options.footerAlign | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-options.showHeader | boolean | false |  |  |  |  |
| grid-options.highlightCurrentRow | boolean | false |  |  | 已废弃，被 row-config.isCurrent 替换 | ❌ 已废弃 |
| grid-options.highlightHoverRow | boolean | false |  |  | 已废弃，被 row-config.isHover 替换 | ❌ 已废弃 |
| grid-options.highlightCurrentColumn | boolean | false |  |  | 已废弃，被 column-config.isCurrent 替换 | ❌ 已废弃 |
| grid-options.highlightHoverColumn | boolean | false |  |  | 已废弃，被 column-config.isHover 替换 | ❌ 已废弃 |
| grid-options.rowClassName | string \| (({ row, rowIndex, $rowIndex }) => any) |  |  |  |  |  |
| grid-options.cellClassName | string \| (({ row, rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-options.headerRowClassName | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |  |
| grid-options.headerCellClassName | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-options.footerRowClassName | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |  |
| grid-options.footerCellClassName | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-options.cellStyle | any \| (({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-options.headerCellStyle | any \| (({ $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-options.footerCellStyle | any \| (({ $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-options.rowStyle | any \| (({ row, rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-options.headerRowStyle | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-options.footerRowStyle | any \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-options.showFooter | boolean | false |  |  |  |  |
| grid-options.footerData | any[] |  |  |  |  |  |
| grid-options.footerMethod | ({ columns, data }) => any[][] |  |  |  |  | ⚠️不建议使用 |
| grid-options.showCustomHeader | boolean | false |  | 3.18.2 |  |  |
| grid-options.mergeCells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |  |
| grid-options.mergeHeaderCells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 3.18.2 |  |  |
| grid-options.mergeFooterCells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 3.18.2 |  |  |
| grid-options.mergeFooterItems | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |  |
| grid-options.spanMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  | ⚠️不建议使用 |
| grid-options.footerSpanMethod | ({ $rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  | ⚠️不建议使用 |
| grid-options.showOverflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-options.showHeaderOverflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-options.showFooterOverflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-options.columnKey | boolean | false |  |  | 已废弃，被 column-config.useKey 替换 | ❌ 已废弃 |
| grid-options.rowKey | boolean | false |  |  | 已废弃，被 row-config.useKey 替换 | ❌ 已废弃 |
| grid-options.rowId | string | 默认 _X_ROW_KEY，继承 setConfig.table.rowId |  |  | 已废弃，被 row-config.keyField 替换 | ❌ 已废弃 |
| grid-options.keepSource | boolean | 默认 false，继承 setConfig.table.keepSource |  |  |  |  |
| grid-options.columnConfig | any | 继承 setConfig.table.columnConfig |  |  | 列配置信息 |  |
| grid-options.columnConfig.useKey | boolean | false |  |  | 是否需要为每一列的虚拟节点设置 key 属性 |  |
| grid-options.columnConfig.isCurrent | boolean | false |  |  | 当鼠标点击列头时，是否要高亮当前列 |  |
| grid-options.columnConfig.currentMethod | ({ column }) => boolean |  |  |  | 已废弃，请使用 current-column-config.beforeSelectMethod | ❌ 已废弃 |
| grid-options.columnConfig.isHover | boolean | false |  |  | 当鼠标移到列头时，是否要高亮当前头 |  |
| grid-options.columnConfig.resizable | boolean |  | false |  | 每一列是否启用列宽调整 |  |
| grid-options.columnConfig.width | number, string |  | auto, px, % |  | 每一列的宽度 |  |
| grid-options.columnConfig.minWidth | number, string |  | auto, px, % |  | 每一列的最小宽度 |  |
| grid-options.columnConfig.autoOptions | object |  |  | 3.16.0 | 用于 column.width=auto \| column.min-width=auto 自适应单元格宽度参数 |  |
| grid-options.columnConfig.autoOptions.isCalcHeader | boolean | true |  |  |  |  |
| grid-options.columnConfig.autoOptions.isCalcBody | boolean | true |  |  |  |  |
| grid-options.columnConfig.autoOptions.isCalcFooter | boolean | true |  |  |  |  |
| grid-options.columnConfig.maxFixedSize | number | 4 |  |  | 冻结列允许设置的最大数量（如果是分组，则一个分组算一个） |  |
| grid-options.columnConfig.maxWidth | number, string |  | px, % | 3.21.6 | 每一列的最大宽度 |  |
| grid-options.columnConfig.drag | boolean | false |  | 3.11.0 |  |  |
| grid-options.columnConfig.headerExportMethod | ({ column, options }) => string |  |  |  | 每一列的自定义表头单元格数据导出方法，返回自定义的标题 |  |
| grid-options.columnConfig.exportMethod | ({ row, column }) => string |  |  |  | 每一列的自定义单元格数据导出方法，返回自定义的值 |  |
| grid-options.columnConfig.footerExportMethod | ({ items, _columnIndex }) => string |  |  |  | 每一列的自定义表尾单元格数据导出方法，返回自定义的值 |  |
| grid-options.currentColumnConfig | any | 继承 setConfig.table.currentColumnConfig |  | 3.14.0 | 当前列配置信息 |  |
| grid-options.currentColumnConfig.trigger | string | default | default,header,cell,manual |  | 触发方式 |  |
| grid-options.currentColumnConfig.strict | boolean | true |  | 3.20.0 |  |  |
| grid-options.currentColumnConfig.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮列 |  |
| grid-options.currentColumnConfig.beforeSelectMethod | ({ selected, column }) => boolean |  |  | 3.15.0 |  |  |
| grid-options.cellConfig | any | 继承 setConfig.table.cellConfig |  | 3.10.0 |  |  |
| grid-options.cellConfig.padding | boolean | true |  | 3.12.10 |  |  |
| grid-options.cellConfig.padding.top | boolean |  |  | 3.23.2 |  |  |
| grid-options.cellConfig.padding.bottom | boolean |  |  | 3.23.2 |  |  |
| grid-options.cellConfig.padding.left | boolean |  |  | 3.23.2 |  |  |
| grid-options.cellConfig.padding.right | boolean |  |  | 3.23.2 |  |  |
| grid-options.cellConfig.height | number |  |  | 3.12.10 |  |  |
| grid-options.cellConfig.minHeight | number |  |  | 3.23.0 |  |  |
| grid-options.cellConfig.maxHeight | number |  |  | 3.23.0 |  |  |
| grid-options.cellConfig.verticalAlign | string | center | top, center |  |  |  |
| grid-options.headerCellConfig | any | 继承 setConfig.table.headerCellConfig |  | 3.12.10 |  |  |
| grid-options.headerCellConfig.padding | boolean | true |  |  |  |  |
| grid-options.headerCellConfig.padding.top | boolean |  |  | 3.23.2 |  |  |
| grid-options.headerCellConfig.padding.bottom | boolean |  |  | 3.23.2 |  |  |
| grid-options.headerCellConfig.padding.left | boolean |  |  | 3.23.2 |  |  |
| grid-options.headerCellConfig.padding.right | boolean |  |  | 3.23.2 |  |  |
| grid-options.headerCellConfig.height | number |  |  |  |  |  |
| grid-options.footerCellConfig | any | 继承 setConfig.table.footerCellConfig |  | 3.12.10 |  |  |
| grid-options.footerCellConfig.padding | boolean | true |  |  |  |  |
| grid-options.footerCellConfig.padding.top | boolean |  |  | 3.23.2 |  |  |
| grid-options.footerCellConfig.padding.bottom | boolean |  |  | 3.23.2 |  |  |
| grid-options.footerCellConfig.padding.left | boolean |  |  | 3.23.2 |  |  |
| grid-options.footerCellConfig.padding.right | boolean |  |  | 3.23.2 |  |  |
| grid-options.footerCellConfig.height | number |  |  |  |  |  |
| grid-options.rowConfig | any | 继承 setConfig.table.rowConfig |  |  | 行配置信息 |  |
| grid-options.rowConfig.useKey | boolean | false |  |  | 是否需要为每一行的虚拟节点设置 key 属性 |  |
| grid-options.rowConfig.keyField | string | _X_ROW_KEY |  |  | 自定义行数据唯一主键的字段名（默认自动生成） |  |
| grid-options.rowConfig.createKeyMethod | ({ row, keyField }) => string |  |  | 3.20.0 |  |  |
| grid-options.rowConfig.isCurrent | boolean | false |  |  | 当鼠标点击行时，是否要高亮当前行 |  |
| grid-options.rowConfig.currentMethod | ({ row }) => boolean |  |  |  | 已废弃，请使用 current-row-config.beforeSelectMethod | ❌ 已废弃 |
| grid-options.rowConfig.isHover | boolean | false |  |  | 当鼠标移到行时，是否要高亮当前行 |  |
| grid-options.rowConfig.height | number |  |  |  | 只对 show-overflow 有效，每一行的高度 | ❌ 已废弃 |
| grid-options.rowConfig.drag | boolean | false |  | 3.10.2 |  |  |
| grid-options.rowConfig.resizable | boolean | false |  | 3.12.10 |  |  |
| grid-options.currentRowConfig | any | 继承 setConfig.table.currentRowConfig |  | 3.15.0 | 当前行配置信息 |  |
| grid-options.currentRowConfig.trigger | string | default | default,row,manual |  | 触发方式 |  |
| grid-options.currentRowConfig.strict | boolean | true |  | 3.20.0 |  |  |
| grid-options.currentRowConfig.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮行 |  |
| grid-options.currentRowConfig.beforeSelectMethod | ({ selected, row }) => boolean |  |  | 3.15.0 |  |  |
| grid-options.aggregateConfig | any | 继承 setConfig.table.aggregateConfig |  | 3.15.35 | 数据聚合配置项 |  |
| grid-options.aggregateConfig.groupFields | string[] |  |  |  |  |  |
| grid-options.aggregateConfig.placement | string | left | left,right,top,bottom | 3.21.1 |  |  |
| grid-options.aggregateConfig.padding | boolean | true |  |  |  |  |
| grid-options.aggregateConfig.accordion | boolean | false |  |  |  |  |
| grid-options.aggregateConfig.rowField | string | id |  |  |  |  |
| grid-options.aggregateConfig.mode | string | default | default,column,combined | 3.15.33 |  |  |
| grid-options.aggregateConfig.trigger | string | default | default,cell,row,manual |  |  |  |
| grid-options.aggregateConfig.indent | number |  |  |  |  |  |
| grid-options.aggregateConfig.expandAll | boolean | false |  | 3.17.0 |  |  |
| grid-options.aggregateConfig.expandGroupFields | string[] |  |  | 3.17.0 |  |  |
| grid-options.aggregateConfig.showIcon | boolean | true |  |  |  |  |
| grid-options.aggregateConfig.showAggFuncTitle | boolean | true |  | 3.15.48 |  |  |
| grid-options.aggregateConfig.initialAggFuncMethod | ({ column }) => string |  |  | 3.15.48 |  |  |
| grid-options.aggregateConfig.maxGroupSize | number | 4 |  | 3.15.48 |  |  |
| grid-options.aggregateConfig.includeGroupFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-options.aggregateConfig.excludeGroupFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-options.aggregateConfig.includeValuesFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-options.aggregateConfig.excludeValuesFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-options.aggregateConfig.showTotal | boolean | false |  |  |  |  |
| grid-options.aggregateConfig.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => number |  |  |  |  |  |
| grid-options.aggregateConfig.calcValuesMethod | ({ groupField, groupColumn, groupValue, aggValue, childCount, children }) => number |  |  | 3.15.35 |  |  |
| grid-options.aggregateConfig.formatValuesMethod | ({ aggValue, groupField, groupColumn, groupValue, aggValue, childCount, children }) => number \| string |  |  | 3.19.22 |  |  |
| grid-options.aggregateConfig.contentMethod | ({ groupField, groupColumn, groupValue, children }) => number \| string |  |  |  |  |  |
| grid-options.rowGroupConfig | any | 继承 setConfig.table.rowGroupConfig |  | 3.15.6 |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.groupFields | string[] |  |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.padding | boolean | true |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.accordion | boolean | false |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.rowField | string | id |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.mode | string | default | default,column | 3.15.33 |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.trigger | string | default | default,cell,row,manual |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.indent | number |  |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.showIcon | boolean | true |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.showTotal | boolean | false |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  |  |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.countFields | string[] |  |  | 3.15.33 |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.countMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  | 3.15.33 |  | ❌ 已废弃 |
| grid-options.rowGroupConfig.contentMethod | ({ groupField, groupColumn, groupValue, children }) => string |  |  |  |  | ❌ 已废弃 |
| grid-options.resizeConfig | Object | 继承 setConfig.table.resizeConfig |  |  | 响应式布局配置项 | ⚠️不建议使用 |
| grid-options.resizeConfig.refreshDelay | number | 250 |  |  | 只对 auto-resize 有效，刷新延时，当父容器发生变化时，至少多少毫秒刷新布局 | ⚠️不建议使用 |
| grid-options.resizableConfig | Object | 继承 setConfig.table.resizableConfig |  |  |  |  |
| grid-options.resizableConfig.dragMode | string | auto | auto,fixed | 3.11.16 | 拖拽模式，如果是列宽拖拽，则支持自适应和固定模式 |  |
| grid-options.resizableConfig.isAllRowDrag | boolean | false |  | 3.12.10 | 所有单元格默认允许拖拽调整行高 |  |
| grid-options.resizableConfig.isAllColumnDrag | boolean | false |  | 3.12.10 | 所有单元格默认允许拖拽调整列宽 |  |
| grid-options.resizableConfig.showDragTip | boolean | false |  | 3.11.16 | 显示列宽拖拽提示，拖拽过程中实时显示列宽 |  |
| grid-options.resizableConfig.isDblclickAutoWidth | boolean | false |  | 3.12.1 | 双击自适应列宽，启用后双向拖拽线，自动根据整列的内容自适应调整列宽 |  |
| grid-options.resizableConfig.isDblclickAutoHeight | boolean | false |  | 3.12.10 | 双击自适应行高，启用后双击拖拽线，自动根据整列的内容自适应调整行高 |  |
| grid-options.resizableConfig.isSyncAutoWidth | boolean | true |  | ExtendCellArea@3.2.3 | 当拖拽调整列宽时，是否自动同步更新所选区域的所有列宽 |  |
| grid-options.resizableConfig.isSyncAutoHeight | boolean | true |  | ExtendCellArea@3.2.3 | 当拖拽调整行高时，是否自动同步更新所选区域的所有行高 |  |
| grid-options.resizableConfig.minWidth | number \| string \| (({ $table, column, columnIndex, columnIndex, $columnIndex, cell }) => number \| string) | auto，继承 column.min-width |  |  | 列宽拖动的最小宽度 |  |
| grid-options.resizableConfig.maxWidth | number \| string \| (({ $table, column, columnIndex, columnIndex, $columnIndex, cell }) => number \| string) | auto |  | 3.21.6 | 列宽拖动的最大宽度 |  |
| grid-options.resizableConfig.minHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 3.19.0 |  |  |
| grid-options.resizableConfig.maxHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 3.19.0 |  |  |
| grid-options.seqConfig | any | 继承 setConfig.table.seqConfig |  |  |  |  |
| grid-options.seqConfig.startIndex | number | 0 |  |  | 已废弃，请使用 seqMethod | ❌ 已废弃 |
| grid-options.seqConfig.seqMethod | ({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, columnIndex, $columnIndex, $table }) => string\| number |  |  |  | 自定义序号的方法，返回处理后的值 |  |
| grid-options.sortConfig | any | 继承 setConfig.table.sortConfig |  |  |  |  |
| grid-options.sortConfig.ascTitle | string |  |  | 3.13.25 | 个性化列头升级按钮的 title 提示语 |  |
| grid-options.sortConfig.descTitle | string |  |  | 3.13.25 | 个性化列头倒序按钮的 title 提示语 |  |
| grid-options.sortConfig.defaultSort | any \| any[] |  |  |  | 默认排序（只会在初始化时被触发一次） |  |
| grid-options.sortConfig.defaultSort.field | string |  |  |  | 列字段名 |  |
| grid-options.sortConfig.defaultSort.order | string |  | asc（升序）,desc（降序）, null |  | 排序方式 |  |
| grid-options.sortConfig.orders | string[] | ['asc', 'desc', 'null'] | asc, desc, null |  | 自定义轮转顺序 |  |
| grid-options.sortConfig.sortMethod | ({ data, sortList, $table }) => any[] |  |  |  | 全局排序方法，当触发排序时会调用该函数，返回排序后的列表 |  |
| grid-options.sortConfig.multiple | boolean | false |  |  | 是否启用多列组合筛选 |  |
| grid-options.sortConfig.chronological | boolean | false |  |  | 只对 multiple 有效，是否按照先后触发顺序进行排序 |  |
| grid-options.sortConfig.remote | boolean | false |  |  | 所有列是否使用服务端排序，如果设置为 true 则不会对数据进行处理 |  |
| grid-options.sortConfig.trigger | string | default | default（点击按钮触发）, cell（点击表头触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-options.sortConfig.isDeep | boolean | true |  | 3.20.9 |  |  |
| grid-options.sortConfig.showIcon | boolean | true |  |  | 是否显示列头排序图标 |  |
| grid-options.sortConfig.iconVisibleMethod | ({ column }) => boolean |  |  | 3.12.1 | 排序按钮图标的显示方法，该方法的返回值用于决定该列是否显示排序按钮图标 |  |
| grid-options.sortConfig.iconLayout | string | vertical | vertical,horizontal |  | 图标布局方式，支持纵向和横向 |  |
| grid-options.sortConfig.iconAsc | string |  |  |  | 自定义升序的图标 |  |
| grid-options.sortConfig.iconDesc | string |  |  |  | 自定义降序的图标 |  |
| grid-options.dragConfig | any | 继承 setConfig.table.dragConfig |  | 3.10.2 | 拖拽配置信息 | ❌ 已废弃 |
| grid-options.dragConfig.showRowIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 | ❌ 已废弃 |
| grid-options.dragConfig.rowDisabledMethod | ({ row }) => boolean |  |  | 3.10.3 | 是否禁用拖拽按钮 | ❌ 已废弃 |
| grid-options.dragConfig.rowVisibleMethod | ({ row }) => boolean |  |  | 3.10.3 | 是否显示拖拽按钮 | ❌ 已废弃 |
| grid-options.dragConfig.dragStartMethod | ({ row, column }) => boolean |  |  | 3.10.3 |  | ❌ 已废弃 |
| grid-options.dragConfig.dragEndMethod | ({ newRow, oldRow }) => boolean |  |  | 3.10.3 |  | ❌ 已废弃 |
| grid-options.rowDragConfig | any | 继承 setConfig.table.rowDragConfig |  | 3.11.0 | 行拖拽配置信息 |  |
| grid-options.rowDragConfig.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |  |
| grid-options.rowDragConfig.showDragTip | boolean | true |  | 3.12.13 | 显示拖拽提示，拖拽过程中显示信息 |  |
| grid-options.rowDragConfig.trigger | string | default | default,cell | 3.11.32 | 触发拖拽方式 |  |
| grid-options.rowDragConfig.isPeerDrag | boolean | false |  | 3.12.0 | 只对 tree-config 启用有效，是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |  |
| grid-options.rowDragConfig.isCrossDrag | boolean | false |  | 3.11.22 | 只对 tree-config 启用有效，是否允许同级/跨层行拖拽，用于树结构，启用后允许跨层级拖拽（除了上级拖到子级） |  |
| grid-options.rowDragConfig.isToChildDrag | boolean | false |  | 3.11.25 | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许拖拽成目标行的子级 |  |
| grid-options.rowDragConfig.isSelfToChildDrag | boolean | false |  | 3.11.22 | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许将自己拖拽到子级行中 |  |
| grid-options.rowDragConfig.isAutoLazyLoadToChild | boolean | false |  | 3.25.5 | 只对 tree-config 和 tree-config.lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级 |  |
| grid-options.rowDragConfig.isAutoExpandToChild | boolean | false |  | 3.25.5 | 需要 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |  |
| grid-options.rowDragConfig.isCrossTableDrag | boolean | false |  | 3.18.0 | 是否允许在不同表格之间进行拖拽 |  |
| grid-options.rowDragConfig.showGuidesStatus | boolean | true |  | 3.11.22 | 是否显示拖拽辅助状态显示 |  |
| grid-options.rowDragConfig.disabledMethod | ({ row }) => boolean |  |  |  | 是否禁用拖拽按钮 |  |
| grid-options.rowDragConfig.visibleMethod | ({ row }) => boolean |  |  |  | 是否显示拖拽按钮 |  |
| grid-options.rowDragConfig.animation | boolean | true |  | 3.11.33 | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |  |
| grid-options.rowDragConfig.dragStartMethod | ({ row, column }) => boolean |  |  |  |  |  |
| grid-options.rowDragConfig.dragEndMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  |  |  |
| grid-options.rowDragConfig.dragToChildMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => boolean |  |  | 3.12.10 |  |  |
| grid-options.columnDragConfig | any | 继承 setConfig.table.columnDragConfig |  | 3.11.0 | 拖拽配置信息 |  |
| grid-options.columnDragConfig.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |  |
| grid-options.columnDragConfig.showDragTip | boolean | true |  | 3.12.13 | 显示拖拽提示，拖拽过程中显示信息 |  |
| grid-options.columnDragConfig.trigger | string | default | default,cell | 3.11.32 | 触发拖拽方式 |  |
| grid-options.columnDragConfig.isPeerDrag | boolean | false |  | 3.12.0 | 用于分组表头，是否允许同级列拖拽，启用后允许同层级列之间进行拖拽 |  |
| grid-options.columnDragConfig.isCrossDrag | boolean | false |  | 3.11.27 | 需要 isCrossDrag，用于分组表头，是否同级/跨层列拖拽，启用后允许跨拖拽列拖拽（除了上级拖到子级） |  |
| grid-options.columnDragConfig.isToChildDrag | boolean | false |  | 3.11.27 | 需要 isCrossDrag，是否允许拖拽成目标列的子级 |  |
| grid-options.columnDragConfig.isSelfToChildDrag | boolean | false |  | 3.11.27 | 用于分组表头，是否允许将自己拖拽到子孙列中 |  |
| grid-options.columnDragConfig.showGuidesStatus | boolean | true |  | 3.11.22 | 是否显示拖拽辅助状态显示 |  |
| grid-options.columnDragConfig.disabledMethod | ({ column }) => boolean |  |  |  | 是否禁用拖拽按钮 |  |
| grid-options.columnDragConfig.visibleMethod | ({ column }) => boolean |  |  | 3.11.22 | 是否显示拖拽按钮 |  |
| grid-options.columnDragConfig.animation | boolean | true |  | 3.11.33 | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |  |
| grid-options.columnDragConfig.dragStartMethod | ({ column }) => boolean |  |  | 3.11.22 |  |  |
| grid-options.columnDragConfig.dragEndMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  | 3.11.22 |  |  |
| grid-options.columnDragConfig.dragToChildMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => boolean |  |  | 3.12.10 |  |  |
| grid-options.filterConfig | any | 继承 setConfig.table.filterConfig |  |  |  |  |
| grid-options.filterConfig.isEvery | boolean | true |  | 3.14.0 | 是否精确筛选到每一行，默认情况下是父级被匹配到则所有子级也被匹配；如果传 true 则会对每一行进行筛选 |  |
| grid-options.filterConfig.remote | boolean |  |  |  | 所有列是否使用服务端筛选，如果设置为 true 则不会对数据进行处理 |  |
| grid-options.filterConfig.filterMethod | ({ options, values, cellValue, row, column }) => boolean |  |  |  | 全局筛选方法，当触发筛选时会调用该函数，返回是否有效 |  |
| grid-options.filterConfig.showIcon | boolean | true |  |  | 是否显示列头筛选图标 |  |
| grid-options.filterConfig.isDeep | boolean | true |  | 3.20.9 |  |  |
| grid-options.filterConfig.iconVisibleMethod | ({ column }) => boolean |  |  | 3.12.1 | 筛选按钮图标的显示方法，该方法的返回值用于决定该列是否显示筛选按钮图标 |  |
| grid-options.filterConfig.iconNone | string |  |  |  | 自定义无条件时显示的图标 |  |
| grid-options.filterConfig.iconMatch | string |  |  |  | 自定义带条件时显示的图标 |  |
| grid-options.filterConfig.confirmButtonText | string |  |  |  | 自定义确认按钮文本 |  |
| grid-options.filterConfig.resetButtonText | string |  |  |  | 自定义重置按钮文本 |  |
| grid-options.filterConfig.className | string |  |  | 3.18.16 |  |  |
| grid-options.filterConfig.destroyOnClose | boolean | true |  | 3.11.35 | 在筛选面板被关闭时是否销毁内容 |  |
| grid-options.filterConfig.maxHeight | number | 320 |  | 3.20.3 |  |  |
| grid-options.filterConfig.zIndex | number |  |  | 3.20.3 |  |  |
| grid-options.filterConfig.transfer | boolean | false |  | 3.13.2 |  |  |
| grid-options.floatingFilterConfig | any | 继承 setConfig.table.floatingFilterConfig |  | 3.21.0 |  |  |
| grid-options.floatingFilterConfig.enabled | boolean | false |  |  |  |  |
| grid-options.floatingFilterConfig.floatingFilters | boolean | false |  |  |  |  |
| grid-options.floatingFilterConfig.position | string | bottom | top,bottom | 3.25.15 |  |  |
| grid-options.floatingFilterConfig.rowClassName | string |  |  | 3.21.16 |  |  |
| grid-options.floatingFilterConfig.cellClassName | string |  |  | 3.21.16 |  |  |
| grid-options.exportConfig | any | 继承 setConfig.table.exportConfig |  |  |  |  |
| grid-options.exportConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-options.exportConfig.filename | string \| (({ options, $table }) => string) |  |  | 3.12.0 | 文件名 |  |
| grid-options.exportConfig.sheetName | string \| (({ options, $table }) => string) |  |  | 3.12.0 | 表名（只对支持的文档类型有效） |  |
| grid-options.exportConfig.type | string | csv | csv, html, xml, txt |  | 文件类型 |  |
| grid-options.exportConfig.types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |  |
| grid-options.exportConfig.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |  |
| grid-options.exportConfig.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |  |
| grid-options.exportConfig.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |  |
| grid-options.exportConfig.message | boolean | true |  |  | 是否显示内置的消息提示 |  |
| grid-options.exportConfig.isHeader | boolean | true |  | 3.14.5 | 是否需要表头 |  |
| grid-options.exportConfig.isTitle | boolean | true |  |  | 是否显示列标题 |  |
| grid-options.exportConfig.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |  |
| grid-options.exportConfig.isFooter | boolean | true |  |  | 是否需要表尾 |  |
| grid-options.exportConfig.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |  |
| grid-options.exportConfig.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 | ❌ 已废弃 |
| grid-options.exportConfig.isTreeAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有树层级 |  |
| grid-options.exportConfig.isRowGroupAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有分组层级 |  |
| grid-options.exportConfig.download | boolean | true |  |  | 是否马上下载，如果设置为 false 则通过返回结果为内容的 Promise |  |
| grid-options.exportConfig.data | any[] |  |  |  | 指定数据 |  |
| grid-options.exportConfig.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |  |
| grid-options.exportConfig.extraFields | string[] |  |  | 3.22.6 |  |  |
| grid-options.exportConfig.includeFields | string[] |  |  | 3.11.34 | 用于指定哪些列 |  |
| grid-options.exportConfig.excludeFields | string[] |  |  | 3.11.34 | 用于排除指定列 |  |
| grid-options.exportConfig.checkMethod | ({ column }) => boolean |  |  | 3.23.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |  |
| grid-options.exportConfig.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |  |
| grid-options.exportConfig.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |  |
| grid-options.exportConfig.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |  |
| grid-options.exportConfig.remote | boolean | false |  |  | 是否服务端导出 |  |
| grid-options.exportConfig.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |  |
| grid-options.exportConfig.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |  |
| grid-options.exportConfig.sheetMethod | ({ options, workbook, worksheet }) => void |  |  | 2.10.9 | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |  |
| grid-options.exportConfig.exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |  |
| grid-options.exportConfig.beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |  |
| grid-options.exportConfig.afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |  |
| grid-options.exportConfig.modelOptions |  |  |  | 3.23.0 |  |  |
| grid-options.exportConfig.modelOptions.title | string | 消息提示 |  |  |  |  |
| grid-options.exportConfig.modelOptions.className | string |  |  |  | 给窗口附加 className |  |
| grid-options.exportConfig.modelOptions.showFooter | boolean | false |  |  |  |  |
| grid-options.exportConfig.modelOptions.mask | boolean | true |  |  |  |  |
| grid-options.exportConfig.modelOptions.resize | boolean | false |  |  |  |  |
| grid-options.exportConfig.modelOptions.width | number \| string |  |  |  |  |  |
| grid-options.exportConfig.modelOptions.height | number \| string |  |  |  |  |  |
| grid-options.exportConfig.modelOptions.position | any |  | center,top-left,top-right |  |  |  |
| grid-options.exportConfig.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |  |
| grid-options.exportConfig.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |  |
| grid-options.exportConfig.modelOptions.fullscreen | boolean | false |  |  |  |  |
| grid-options.exportConfig.modelOptions.remember | boolean | false |  |  |  |  |
| grid-options.exportConfig.settingOptions |  |  |  | 3.23.0 |  |  |
| grid-options.exportConfig.settingOptions.showFileName | boolean |  |  |  |  |  |
| grid-options.exportConfig.settingOptions.showSheet | boolean |  |  |  |  |  |
| grid-options.exportConfig.settingOptions.showType | boolean |  |  |  |  |  |
| grid-options.exportConfig.settingOptions.showMode | boolean |  |  |  |  |  |
| grid-options.exportConfig.settingOptions.showColumn | boolean |  |  |  |  |  |
| grid-options.exportConfig.settingOptions.showWidthMode | boolean |  |  |  |  |  |
| grid-options.exportConfig.settingOptions.showParameter | boolean |  |  |  |  |  |
| grid-options.exportConfig.params | any |  |  | 3.10.0 |  |  |
| grid-options.exportConfig.slots |  |  |  | 3.10.0 |  |  |
| grid-options.exportConfig.slots.top |  | { options, params } |  |  |  |  |
| grid-options.exportConfig.slots.bottom |  | { options, params } |  |  |  |  |
| grid-options.exportConfig.slots.footer |  | { options, params } |  |  |  |  |
| grid-options.exportConfig.slots.parameter |  | { options, params } |  |  |  |  |
| grid-options.exportConfig.slots.default |  | { options, params } |  |  |  |  |
| grid-options.importConfig | any | 继承 setConfig.table.importConfig |  |  |  |  |
| grid-options.importConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-options.importConfig.mode | string | insertTop | covering, insertBottom, insertTop |  | 导入数据的方式 |  |
| grid-options.importConfig.message | boolean | true |  |  | 是否显示内置的消息提示 |  |
| grid-options.importConfig.types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |  |
| grid-options.importConfig.encoding | string | utf-8 |  |  | 导入的文件的编码类型 |  |
| grid-options.importConfig.remote | boolean | false |  |  | 是否服务端导入 |  |
| grid-options.importConfig.importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |  |
| grid-options.importConfig.beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |  |
| grid-options.importConfig.afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |  |
| grid-options.importConfig.modelOptions |  |  |  | 3.23.0 |  |  |
| grid-options.importConfig.modelOptions.title | string | 消息提示 |  |  |  |  |
| grid-options.importConfig.modelOptions.className | string |  |  |  | 给窗口附加 className |  |
| grid-options.importConfig.modelOptions.showFooter | boolean | false |  |  |  |  |
| grid-options.importConfig.modelOptions.mask | boolean | true |  |  |  |  |
| grid-options.importConfig.modelOptions.resize | boolean | false |  |  |  |  |
| grid-options.importConfig.modelOptions.width | number \| string |  |  |  |  |  |
| grid-options.importConfig.modelOptions.height | number \| string |  |  |  |  |  |
| grid-options.importConfig.modelOptions.position | any |  | center,top-left,top-right |  |  |  |
| grid-options.importConfig.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |  |
| grid-options.importConfig.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |  |
| grid-options.importConfig.modelOptions.fullscreen | boolean | false |  |  |  |  |
| grid-options.importConfig.modelOptions.remember | boolean | false |  |  |  |  |
| grid-options.importConfig.settingOptions |  |  |  | 3.23.0 |  |  |
| grid-options.importConfig.settingOptions.showMode | boolean |  |  |  |  |  |
| grid-options.importConfig.params | any |  |  | 3.10.0 |  |  |
| grid-options.importConfig.slots |  |  |  | 3.10.0 |  |  |
| grid-options.importConfig.slots.top |  | { options, params } |  |  |  |  |
| grid-options.importConfig.slots.bottom |  | { options, params } |  |  |  |  |
| grid-options.importConfig.slots.footer |  | { options, params } |  |  |  |  |
| grid-options.importConfig.slots.default |  | { options, params } |  |  |  |  |
| grid-options.printConfig | any | 继承 setConfig.table.printConfig |  |  |  |  |
| grid-options.printConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-options.printConfig.sheetName | string \| (({ options, $table }) => string) |  |  | 3.12.0 | 表名（只对支持的文档类型有效） |  |
| grid-options.printConfig.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |  |
| grid-options.printConfig.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |  |
| grid-options.printConfig.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |  |
| grid-options.printConfig.isHeader | boolean | true |  | 3.14.5 | 是否需要表头 |  |
| grid-options.printConfig.isTitle | boolean | true |  |  | 是否显示列标题 |  |
| grid-options.printConfig.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |  |
| grid-options.printConfig.isFooter | boolean | true |  |  | 是否需要表尾 |  |
| grid-options.printConfig.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |  |
| grid-options.printConfig.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 | ❌ 已废弃 |
| grid-options.printConfig.isTreeAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有树层级 |  |
| grid-options.printConfig.isRowGroupAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有分组层级 |  |
| grid-options.printConfig.data | any[] |  |  |  | 指定数据 |  |
| grid-options.printConfig.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |  |
| grid-options.printConfig.extraFields | string[] |  |  | 3.22.6 |  |  |
| grid-options.printConfig.includeFields | string[] |  |  | 3.11.34 | 用于指定哪些列 |  |
| grid-options.printConfig.excludeFields | string[] |  |  | 3.11.34 | 用于排除指定列 |  |
| grid-options.printConfig.checkMethod | ({ column }) => boolean |  |  | 3.23.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |  |
| grid-options.printConfig.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |  |
| grid-options.printConfig.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |  |
| grid-options.printConfig.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |  |
| grid-options.printConfig.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |  |
| grid-options.printConfig.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |  |
| grid-options.printConfig.modelOptions |  |  |  | 3.23.0 |  |  |
| grid-options.printConfig.modelOptions.title | string | 消息提示 |  |  |  |  |
| grid-options.printConfig.modelOptions.className | string |  |  |  | 给窗口附加 className |  |
| grid-options.printConfig.modelOptions.showFooter | boolean | false |  |  |  |  |
| grid-options.printConfig.modelOptions.mask | boolean | true |  |  |  |  |
| grid-options.printConfig.modelOptions.resize | boolean | false |  |  |  |  |
| grid-options.printConfig.modelOptions.width | number \| string |  |  |  |  |  |
| grid-options.printConfig.modelOptions.height | number \| string |  |  |  |  |  |
| grid-options.printConfig.modelOptions.position | any |  | center,top-left,top-right |  |  |  |
| grid-options.printConfig.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |  |
| grid-options.printConfig.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |  |
| grid-options.printConfig.modelOptions.fullscreen | boolean | false |  |  |  |  |
| grid-options.printConfig.modelOptions.remember | boolean | false |  |  |  |  |
| grid-options.printConfig.settingOptions |  |  |  | 3.23.0 |  |  |
| grid-options.printConfig.settingOptions.showFileName | boolean |  |  |  |  |  |
| grid-options.printConfig.settingOptions.showSheet | boolean |  |  |  |  |  |
| grid-options.printConfig.settingOptions.showType | boolean |  |  |  |  |  |
| grid-options.printConfig.settingOptions.showMode | boolean |  |  |  |  |  |
| grid-options.printConfig.settingOptions.showColumn | boolean |  |  |  |  |  |
| grid-options.printConfig.settingOptions.showWidthMode | boolean |  |  |  |  |  |
| grid-options.printConfig.settingOptions.showParameter | boolean |  |  |  |  |  |
| grid-options.printConfig.params | any |  |  | 3.10.0 |  |  |
| grid-options.printConfig.slots |  |  |  | 3.10.0 |  |  |
| grid-options.printConfig.slots.top |  | { options, params } |  |  |  |  |
| grid-options.printConfig.slots.bottom |  | { options, params } |  |  |  |  |
| grid-options.printConfig.slots.footer |  | { options, params } |  |  |  |  |
| grid-options.printConfig.slots.parameter |  | { options, params } |  |  |  |  |
| grid-options.printConfig.slots.default |  | { options, params } |  |  |  |  |
| grid-options.printConfig.widthMode | string | default | default,auto,scale | 3.21.3 |  |  |
| grid-options.printConfig.content | string |  |  |  | 自定义打印的内容 |  |
| grid-options.printConfig.beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |  |
| grid-options.printConfig.printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |  |
| grid-options.printConfig.afterPrintMethod | ({ content, options }) => string |  |  | v3.23.0 | 该函数会在打印之后触发 |  |
| grid-options.radioConfig | any | 继承 setConfig.table.radioConfig |  |  |  |  |
| grid-options.radioConfig.strict | boolean | true |  |  | 严格模式，选中后不能取消 |  |
| grid-options.radioConfig.reserve | boolean | false |  |  | 是否保留勾选状态，例如：数据被刷新或者分页之后还保留之前选中的状态（需要有 row-config.keyField） |  |
| grid-options.radioConfig.labelField | string |  |  |  | 单选框显示的字段名，可以直接显示在单选框中 |  |
| grid-options.radioConfig.checkRowKey | string |  |  |  | 默认选中指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-options.radioConfig.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 radio 是否显示 |  |
| grid-options.radioConfig.checkMethod | ({ row }) => boolean |  |  |  | 是否允许选中的方法，该方法，的返回值用来决定这一行的 radio 是否可以选中 |  |
| grid-options.radioConfig.allowClear | boolean | true |  | 3.12.10 | 只对 allowBtn 有效，是否启用当点击排序图标时，如果与当前一致，则取消排序 |  |
| grid-options.radioConfig.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-options.radioConfig.allowBtn | boolean | true |  | 3.12.10 | 是否允许点击排序图标进行操作 |  |
| grid-options.radioConfig.highlight | boolean | false |  |  | 高亮选中行 |  |
| grid-options.checkboxConfig | any | 继承 setConfig.table.checkboxConfig |  |  |  |  |
| grid-options.checkboxConfig.headerTitle | string |  |  | 3.13.25 | 个性化列头复选框的 title 提示语 |  |
| grid-options.checkboxConfig.labelField | string |  |  |  | 复选框显示的字段名，可以直接显示在复选框中 |  |
| grid-options.checkboxConfig.checkField | string |  |  |  | 绑定选中属性（行数据中必须存在该字段，否则无效） |  |
| grid-options.checkboxConfig.indeterminateField | string |  |  |  | 绑定半选属性（行数据中必须存在该字段，否则无效） |  |
| grid-options.checkboxConfig.showHeader | boolean | true |  |  | 是否显示全选按钮（如果 checkStrictly=true 则默认为 false） |  |
| grid-options.checkboxConfig.checkAll | boolean | false |  |  | 默认勾选所有（只会在初始化时被触发一次） |  |
| grid-options.checkboxConfig.checkRowKeys | string[] |  |  |  | 默认勾选指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-options.checkboxConfig.checkStrictly | boolean | false |  |  | 是否严格的遵循父子不互相关联的做法 |  |
| grid-options.checkboxConfig.cascadeChild | boolean | false |  | 3.27.0 |  |  |
| grid-options.checkboxConfig.strict | boolean | true |  |  | 严格模式，当数据为空或全部禁用时，列头的复选框为禁用状态 |  |
| grid-options.checkboxConfig.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否显示 |  |
| grid-options.checkboxConfig.checkMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否可以勾选 |  |
| grid-options.checkboxConfig.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-options.checkboxConfig.highlight | boolean | false |  |  | 高亮勾选行 |  |
| grid-options.checkboxConfig.reserve | boolean | false |  |  | 是否保留勾选状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前选中的状态（需要有 row-config.keyField） |  |
| grid-options.checkboxConfig.range | boolean | false |  |  | 开启复选框范围选择功能（启用后通过鼠标在复选框的列内滑动选中或取消指定行） |  |
| grid-options.checkboxConfig.isShiftKey | boolean | false |  |  | 开启复选框指定行选择功能（启用后通过鼠标点击和 shift 键选取指定范围的行） |  |
| grid-options.tooltipConfig | any | 继承 setConfig.table.tooltipConfig |  |  |  |  |
| grid-options.tooltipConfig.mode | string | tooltip | ellipsis,title,tooltip | 3.22.3 |  |  |
| grid-options.tooltipConfig.showAll | boolean | false |  |  | 所有单元格开启工具提示 |  |
| grid-options.tooltipConfig.theme | string | dark | dark,light |  | 主题颜色 |  |
| grid-options.tooltipConfig.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |  |
| grid-options.tooltipConfig.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |  |
| grid-options.tooltipConfig.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |  |
| grid-options.tooltipConfig.width | number |  |  | 3.18.8 |  |  |
| grid-options.tooltipConfig.height | number |  |  | 3.18.8 |  |  |
| grid-options.tooltipConfig.minWidth | number |  |  | 3.18.8 |  |  |
| grid-options.tooltipConfig.minHeight | number |  |  | 3.18.8 |  |  |
| grid-options.tooltipConfig.maxWidth | number | 600 |  | 3.18.8 |  |  |
| grid-options.tooltipConfig.maxHeight | number | 800 |  | 3.18.8 |  |  |
| grid-options.tooltipConfig.placement | number |  |  | 3.20.10 |  |  |
| grid-options.tooltipConfig.defaultPlacement | number |  |  | 3.20.10 |  |  |
| grid-options.tooltipConfig.popupClassName | number |  |  | 3.20.10 |  |  |
| grid-options.tooltipConfig.contentMethod | ({ row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |  |
| grid-options.headerTooltipConfig | any | 继承 setConfig.table.headerTooltipConfig |  | 3.16.11 |  |  |
| grid-options.headerTooltipConfig.mode | string | tooltip | ellipsis,title,tooltip | 3.22.3 |  |  |
| grid-options.headerTooltipConfig.showAll | boolean | false |  |  | 所有单元格开启工具提示 |  |
| grid-options.headerTooltipConfig.theme | string | dark | dark,light |  | 主题颜色 |  |
| grid-options.headerTooltipConfig.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |  |
| grid-options.headerTooltipConfig.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |  |
| grid-options.headerTooltipConfig.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |  |
| grid-options.headerTooltipConfig.width | number |  |  |  |  |  |
| grid-options.headerTooltipConfig.height | number |  |  |  |  |  |
| grid-options.headerTooltipConfig.minWidth | number |  |  |  |  |  |
| grid-options.headerTooltipConfig.minHeight | number |  |  |  |  |  |
| grid-options.headerTooltipConfig.maxWidth | number | 600 |  |  |  |  |
| grid-options.headerTooltipConfig.maxHeight | number | 800 |  |  |  |  |
| grid-options.headerTooltipConfig.contentMethod | ({ $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |  |
| grid-options.footerTooltipConfig | any | 继承 setConfig.table.footerTooltipConfig |  | 3.16.11 |  |  |
| grid-options.footerTooltipConfig.mode | string | tooltip | ellipsis,title,tooltip | 3.22.3 |  |  |
| grid-options.footerTooltipConfig.showAll | boolean | false |  |  | 所有单元格开启工具提示 |  |
| grid-options.footerTooltipConfig.theme | string | dark | dark,light |  | 主题颜色 |  |
| grid-options.footerTooltipConfig.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |  |
| grid-options.footerTooltipConfig.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |  |
| grid-options.footerTooltipConfig.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |  |
| grid-options.footerTooltipConfig.width | number |  |  |  |  |  |
| grid-options.footerTooltipConfig.height | number |  |  |  |  |  |
| grid-options.footerTooltipConfig.minWidth | number |  |  |  |  |  |
| grid-options.footerTooltipConfig.minHeight | number |  |  |  |  |  |
| grid-options.footerTooltipConfig.maxWidth | number | 600 |  |  |  |  |
| grid-options.footerTooltipConfig.maxHeight | number | 800 |  |  |  |  |
| grid-options.footerTooltipConfig.contentMethod | ({ items, row, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |  |
| grid-options.expandConfig | any | 继承 setConfig.table.expandConfig |  |  |  |  |
| grid-options.expandConfig.labelField | string |  |  |  | 展开列显示的字段名，可以直接显示在单元格中 |  |
| grid-options.expandConfig.expandAll | boolean | false |  |  | 默认展开所有行（只会在初始化时被触发一次） |  |
| grid-options.expandConfig.expandRowKeys | string[] |  |  |  | 默认展开指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-options.expandConfig.accordion | boolean | false |  |  | 每次只能展开一行 |  |
| grid-options.expandConfig.height | number |  |  |  | 展开内容的高度，默认自适应高度 |  |
| grid-options.expandConfig.padding | boolean | false |  |  | 展开内容的内间距 |  |
| grid-options.expandConfig.indent | number |  |  | 3.15.6 |  |  |
| grid-options.expandConfig.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-options.expandConfig.lazy | boolean | false |  |  | 是否使用懒加载 |  |
| grid-options.expandConfig.loadMethod | ({ row, rowIndex?, $rowIndex? }) => Promise<any[]> |  |  |  | 该方法用于异步加载展开后的内容 |  |
| grid-options.expandConfig.toggleMethod | ({ expanded, column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |  |
| grid-options.expandConfig.visibleMethod | ({ column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示展开按钮 |  |
| grid-options.expandConfig.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |  |
| grid-options.expandConfig.showIcon | boolean | true |  |  | 是否显示图标按钮 |  |
| grid-options.expandConfig.iconOpen | string |  |  |  | 自定义展开后显示的图标 |  |
| grid-options.expandConfig.iconClose | string |  |  |  | 自定义收起后显示的图标 |  |
| grid-options.expandConfig.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |  |
| grid-options.treeConfig | any | 继承 setConfig.table.treeConfig |  |  |  |  |
| grid-options.treeConfig.transform | string | false |  |  | 自动将列表转为树结构（支持虚拟滚动） |  |
| grid-options.treeConfig.rowField | string | id |  |  | 用于 tree-config.transform，树节点的字段名 |  |
| grid-options.treeConfig.parentField | string | parentId |  |  | 用于 tree-config.transform，树父节点的字段名 |  |
| grid-options.treeConfig.childrenField | string | children |  | 3.7.0 | 树子节点的字段名 |  |
| grid-options.treeConfig.children | string | children |  |  | 已废弃，请使用 childrenField | ❌ 已废弃 |
| grid-options.treeConfig.padding | boolean | true |  | 3.15.6 |  |  |
| grid-options.treeConfig.seqMode | string | default | default,increasing,fixed | 3.15.0 |  |  |
| grid-options.treeConfig.indent | number |  |  |  | 树节点的缩进 |  |
| grid-options.treeConfig.showLine | boolean | false |  |  | 树节点的连接线 |  |
| grid-options.treeConfig.line | boolean | false |  |  | 已废弃，请使用 showLine | ❌ 已废弃 |
| grid-options.treeConfig.showRootLine | boolean | true |  | 3.19.4 | 只对 showLine 有效，显示树的根节点连接线 |  |
| grid-options.treeConfig.lineType | string | solid | solid,dashed,dotted | 3.26.0 |  |  |
| grid-options.treeConfig.lineColor | string |  |  | 3.26.0 |  |  |
| grid-options.treeConfig.lineWidth | number | 1 |  | 3.26.0 |  |  |
| grid-options.treeConfig.expandAll | boolean | false |  |  | 默认展开所有子孙树节点（只会在初始化时被触发一次） |  |
| grid-options.treeConfig.expandRowKeys | string[] |  |  |  | 默认展开指定树节点（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-options.treeConfig.accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |  |
| grid-options.treeConfig.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-options.treeConfig.lazy | boolean | false |  |  | 是否使用懒加载（启用后只有指定 hasChild 字段的节点才允许被点击） |  |
| grid-options.treeConfig.hasChildField | string | hasChild |  |  | 只对 lazy 启用后有效，标识是否存在子节点，从而控制是否允许被点击 |  |
| grid-options.treeConfig.hasChild | string | hasChild |  |  | 已废弃，请使用 hasChildField | ❌ 已废弃 |
| grid-options.treeConfig.visibleMethod | ({ row }) => boolean |  |  | 3.19.24 | 该方法的返回值用来决定当前行是否显示树展开按钮 |  |
| grid-options.treeConfig.loadMethod | ({ row }) => Promise<any[]> |  |  |  | 该方法用于异步加载子节点 |  |
| grid-options.treeConfig.toggleMethod | ({ expanded, row, column, columnIndex }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |  |
| grid-options.treeConfig.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |  |
| grid-options.treeConfig.showIcon | boolean | true |  |  | 是否显示图标按钮 |  |
| grid-options.treeConfig.iconOpen | string |  |  |  | 自定义展开后显示的图标 |  |
| grid-options.treeConfig.iconClose | string |  |  |  | 自定义收起后显示的图标 |  |
| grid-options.treeConfig.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |  |
| grid-options.menuConfig | any | 继承 setConfig.table.menuConfig |  |  |  |  |
| grid-options.menuConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-options.menuConfig.header | any |  |  |  | 表头的右键菜单 |  |
| grid-options.menuConfig.header.disabled | boolean | false |  |  | 是否禁用右键 |  |
| grid-options.menuConfig.header.options | any[][] |  |  |  | 菜单配置 |  |
| grid-options.menuConfig.header.options[].code | string |  |  |  | 菜单键值 |  |
| grid-options.menuConfig.header.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |  |
| grid-options.menuConfig.header.options[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-options.menuConfig.header.options[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-options.menuConfig.header.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].prefixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].prefixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-options.menuConfig.header.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].suffixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].suffixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].className | string |  |  |  | 菜单项的 className |  |
| grid-options.menuConfig.header.options[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-options.menuConfig.header.options[].visible | boolean | true |  |  | 是否可视 |  |
| grid-options.menuConfig.header.options[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-options.menuConfig.header.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |  |
| grid-options.menuConfig.header.options[].children[].code | string |  |  |  | 菜单键值 |  |
| grid-options.menuConfig.header.options[].children[].name | string |  |  |  | 菜单名称 |  |
| grid-options.menuConfig.header.options[].children[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-options.menuConfig.header.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-options.menuConfig.header.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].prefixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].prefixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-options.menuConfig.header.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].suffixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].suffixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.header.options[].children[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-options.menuConfig.header.options[].children[].visible | boolean | true |  |  | 是否可视 |  |
| grid-options.menuConfig.header.options[].children[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-options.menuConfig.body | any |  |  |  | 内容的右键菜单 |  |
| grid-options.menuConfig.body.disabled | boolean | false |  |  | 是否禁用右键 |  |
| grid-options.menuConfig.body.options | any[][] |  |  |  | 菜单配置 |  |
| grid-options.menuConfig.body.options[].code | string |  |  |  | 菜单键值 |  |
| grid-options.menuConfig.body.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |  |
| grid-options.menuConfig.body.options[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-options.menuConfig.body.options[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-options.menuConfig.body.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].prefixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].prefixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-options.menuConfig.body.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].suffixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].suffixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].className | string |  |  |  | 菜单项的 className |  |
| grid-options.menuConfig.body.options[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-options.menuConfig.body.options[].visible | boolean | true |  |  | 是否可视 |  |
| grid-options.menuConfig.body.options[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-options.menuConfig.body.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |  |
| grid-options.menuConfig.body.options[].children[].code | string |  |  |  | 菜单键值 |  |
| grid-options.menuConfig.body.options[].children[].name | string |  |  |  | 菜单名称 |  |
| grid-options.menuConfig.body.options[].children[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-options.menuConfig.body.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-options.menuConfig.body.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].prefixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].prefixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-options.menuConfig.body.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].suffixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].suffixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.body.options[].children[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-options.menuConfig.body.options[].children[].visible | boolean | true |  |  | 是否可视 |  |
| grid-options.menuConfig.body.options[].children[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-options.menuConfig.footer | any |  |  |  | 表尾的右键菜单 |  |
| grid-options.menuConfig.footer.disabled | boolean | false |  |  | 是否禁用右键 |  |
| grid-options.menuConfig.footer.options | any[][] |  |  |  | 菜单配置 |  |
| grid-options.menuConfig.footer.options[].code | string |  |  |  | 菜单键值 |  |
| grid-options.menuConfig.footer.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |  |
| grid-options.menuConfig.footer.options[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-options.menuConfig.footer.options[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-options.menuConfig.footer.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].prefixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].prefixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-options.menuConfig.footer.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].suffixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].suffixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].className | string |  |  |  | 菜单项的 className |  |
| grid-options.menuConfig.footer.options[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-options.menuConfig.footer.options[].visible | boolean | true |  |  | 是否可视 |  |
| grid-options.menuConfig.footer.options[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-options.menuConfig.footer.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |  |
| grid-options.menuConfig.footer.options[].children[].code | string |  |  |  | 菜单键值 |  |
| grid-options.menuConfig.footer.options[].children[].name | string |  |  |  | 菜单名称 |  |
| grid-options.menuConfig.footer.options[].children[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-options.menuConfig.footer.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-options.menuConfig.footer.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].prefixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].prefixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-options.menuConfig.footer.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].suffixConfig.content | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].suffixConfig.className | string |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-options.menuConfig.footer.options[].children[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-options.menuConfig.footer.options[].children[].visible | boolean | true |  |  | 是否可视 |  |
| grid-options.menuConfig.footer.options[].children[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-options.menuConfig.trigger | string | default | default（默认右键表格触发）, cell（右键单元格触发） |  | 触发方式 |  |
| grid-options.menuConfig.visibleMethod | ({ type, options, columns, row?, rowIndex?, column?, columnIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |  |
| grid-options.menuConfig.className | string |  |  |  | 菜单面板的 className |  |
| grid-options.menuConfig.zIndex | number |  |  | 3.20.3 |  |  |
| grid-options.menuConfig.transfer | boolean | false |  | 3.18.16 |  |  |
| grid-options.menuConfig.destroyOnClose | boolean | true |  | 3.18.16 |  |  |
| grid-options.clipConfig | any | 继承 setConfig.table.clipConfig |  | ExtendCellArea@3.0.0 |  |  |
| grid-options.clipConfig.isCopy | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用复制功能 |  |
| grid-options.clipConfig.isCut | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用剪贴功能 |  |
| grid-options.clipConfig.isPaste | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用粘贴功能 |  |
| grid-options.clipConfig.isCopyHeader | boolean | false |  | ExtendCellArea@3.5.6 |  |  |
| grid-options.clipConfig.isColgroup | boolean | false |  | ExtendCellArea@3.5.6 |  |  |
| grid-options.clipConfig.isDeepPaste | boolean | false |  | ExtendCellArea@3.0.0 | 只对 tree-config 启用有效，是否深层粘贴，用于树结构，启用后粘贴时会覆盖到子级数据进行粘贴 |  |
| grid-options.clipConfig.isAcrossRow | boolean | false |  | ExtendCellArea@3.7.0 | 只对 area-config.multiple 有效，对相同列数的跨行选取多区域进行复制 |  |
| grid-options.clipConfig.isAcrossColumn | boolean | false |  | ExtendCellArea@3.7.0 | 只对 area-config.multiple 有效，对相同行数的跨列选取多区域进行复制 |  |
| grid-options.clipConfig.isFillPaste | boolean | false |  | ExtendCellArea@3.0.0 | 是否填充粘贴，如果启用了，当被选取的粘贴单元格与粘贴单元格的行与列数量不匹配时，会将内容强制粘贴所选的单元格 |  |
| grid-options.clipConfig.isRowIncrement | boolean | false |  | ExtendCellArea@3.0.0 | 是否启用行自增，当粘贴的行数超出表格时自动插入新行 |  |
| grid-options.clipConfig.isColumnIncrement | boolean | false |  | ExtendCellArea@3.0.0 | 是否启用列自增，当粘贴的列数超出表格时自动插入新列（需要注意自增的列自字段是否定义，否则将无法响应） |  |
| grid-options.clipConfig.includeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于指定哪些列允许被复制粘贴 |  |
| grid-options.clipConfig.excludeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于排除指定列允许不允许被复制粘贴 |  |
| grid-options.clipConfig.copyToLabel | boolean | false |  | ExtendCellArea@3.8.3 |  | ❌ 已废弃 |
| grid-options.clipConfig.isCopyToContent | boolean | false |  | ExtendCellArea@3.10.0 |  |  |
| grid-options.clipConfig.isTrimCopyContent | boolean | false |  | ExtendCellArea@3.10.0 |  |  |
| grid-options.clipConfig.trailingNewline | boolean | true |  | ExtendCellArea@3.13.2 |  |  |
| grid-options.clipConfig.copyHeaderMethod | ({ isCut, column, cellTitle }) => string |  |  | ExtendCellArea@3.5.9 | 重写表头单元格复制取值的方法，将表头单元格复制到剪贴板 |  |
| grid-options.clipConfig.copyMethod | ({ isCut, row, column, cellValue }) => string |  |  | ExtendCellArea@3.0.0 | 重写单元格复制取值的方法，将单元格复制到剪贴板 |  |
| grid-options.clipConfig.beforeCopyMethod | ({ isCut, activeArea, targetAreas }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格复制取值之前的方法，可以通过返回 false 阻止复制行为 |  |
| grid-options.clipConfig.afterCopyMethod | ({ isCut, targetAreas }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格复制到剪贴板之后的方法 |  |
| grid-options.clipConfig.cutMethod | ({ row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.0.0 | 重写单元格剪贴值清除的方法，将剪贴单元格的值清除 |  |
| grid-options.clipConfig.beforeCutMethod | ({ cutAreas, activeArea, currentAreas, clipData }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格剪贴值清除之前的方法，可以通过返回 false 阻止清除行为 |  |
| grid-options.clipConfig.afterCutMethod | ({ cutAreas, currentAreas }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格剪贴值清除之后的方法 |  |
| grid-options.clipConfig.pasteMethod | ({ isCut, row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.0.0 | 重写单元格粘贴赋值的方法，从剪贴板赋值到单元格 |  |
| grid-options.clipConfig.beforePasteMethod | ({ isCut, activeArea, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, clipData }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格粘贴赋值之前的方法，可以通过返回 false 阻止复制行为 |  |
| grid-options.clipConfig.afterPasteMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows, insertColumns }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格粘贴赋值之后的方法 |  |
| grid-options.clipConfig.createRowsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows }) => any[] |  |  | ExtendCellArea@3.0.0 | 只对 isRowIncrement 有效，自定义创建自增行数据的方法 |  |
| grid-options.clipConfig.createColumnsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertColumns }) => any[] |  |  | ExtendCellArea@3.0.0 | 只对 isColumnIncrement 有效，自定义创建自增列配置的方法 |  |
| grid-options.fnrConfig | any | 继承 setConfig.table.fnrConfig |  | ExtendCellArea@3.0.0 |  |  |
| grid-options.fnrConfig.isFind | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用查找功能 |  |
| grid-options.fnrConfig.findMethod | ({ cellValue, row, column, isWhole, isRE, isSensitive, findValue, findRE }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格查找方法 |  |
| grid-options.fnrConfig.beforeFindMethod | ({ isAll, findValue }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格查找之前的方法，可以通过返回 false 阻止查找行为 |  |
| grid-options.fnrConfig.afterFindMethod | ({ isAll, findValue, result }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格查找之后的方法 |  |
| grid-options.fnrConfig.isReplace | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用替换功能 |  |
| grid-options.fnrConfig.replaceMethod | ({ row, column, replaceValue }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格替换方法 |  |
| grid-options.fnrConfig.beforeReplaceMethod | ({ isAll, findValue, replaceValue }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格替换之前的方法，可以通过返回 false 阻止替换行为 |  |
| grid-options.fnrConfig.afterReplaceMethod | ({ isAll, findValue, replaceValue, result }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格替换之后的方法 |  |
| grid-options.fnrConfig.matchOptions |  |  |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.matchOptions.isRE | boolean | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.matchOptions.isWhole | boolean | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.matchOptions.isSensitive | boolean | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.listOptions |  |  |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.listOptions.formatCellValue | ({ cellValue, item }) => string | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.modalOptions |  |  |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.modalOptions.title | string |  |  | ExtendCellArea@3.5.5 | 窗口的标题 |  |
| grid-options.fnrConfig.modalOptions.width | number \| string | 540 |  | ExtendCellArea@3.5.5 | 窗口的宽度 |  |
| grid-options.fnrConfig.modalOptions.minWidth | number \| string | 540 |  | ExtendCellArea@3.5.5 | 窗口的最小宽度 |  |
| grid-options.fnrConfig.modalOptions.height | number \| string | 400 |  | ExtendCellArea@3.5.5 | 窗口的高度 |  |
| grid-options.fnrConfig.modalOptions.minHeight | number \| string | 400 |  | ExtendCellArea@3.5.5 | 窗口的最小高度 |  |
| grid-options.fnrConfig.modalOptions.className | string |  |  | ExtendCellArea@3.5.5 | 设置弹窗的 class |  |
| grid-options.fnrConfig.modalOptions.showZoom | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示窗口最大化和最小化按钮 | ⚠️不建议使用 |
| grid-options.fnrConfig.modalOptions.showMaximize | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示窗口最大化按钮 |  |
| grid-options.fnrConfig.modalOptions.showMinimize | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示窗口最小化按钮 |  |
| grid-options.fnrConfig.modalOptions.mask | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示遮罩层 |  |
| grid-options.fnrConfig.modalOptions.lockView | boolean | true |  | ExtendCellArea@3.5.5 | 是否锁定视图 |  |
| grid-options.fnrConfig.modalOptions.resize | boolean | true |  | ExtendCellArea@3.5.5 | 是否允许手动调整窗口大小 |  |
| grid-options.fnrConfig.modalOptions.maskClosable | boolean | false |  | ExtendCellArea@3.5.5 |  |  |
| grid-options.fnrConfig.modalOptions.escClosable | boolean | true |  | ExtendCellArea@3.5.5 | 是否允许通过 Esc 按键关闭窗口 |  |
| grid-options.mouseConfig | any | 继承 setConfig.table.mouseConfig |  |  |  |  |
| grid-options.mouseConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-options.mouseConfig.selected | boolean | false |  |  | 开启单元格选中功能（只对 edit-config.mode=cell 有效） |  |
| grid-options.mouseConfig.area | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，则开启鼠标左键单元格区域选取功能，非连续的区域，同时按住 鼠标左键 + Ctrl 键，用鼠标逐一选取 |  |
| grid-options.mouseConfig.extension | boolean | true |  | ExtendCellArea@3.0.0 | 只对 area 启用后有效，是否开启区域扩展选取功能，开启后可以通过鼠标左键按住区域内右下角扩展按钮，将区域横向或纵向扩大（支持扩大区域并复制值） |  |
| grid-options.areaConfig | any | 继承 setConfig.table.areaConfig |  | ExtendCellArea@3.0.0 |  |  |
| grid-options.areaConfig.enabled | boolean | false |  | ExtendCellArea@3.14.0 |  |  |
| grid-options.areaConfig.showColumnStatus | boolean | false |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，显示选取单元格所对应列的状态 |  |
| grid-options.areaConfig.showRowStatus | boolean | false |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，显示选取单元格所对应行的状态 |  |
| grid-options.areaConfig.multiple | boolean | false |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，启用多区域选取功能 |  |
| grid-options.areaConfig.overlapMode | string | subtract | subtract,stack | ExtendCellArea@3.15.1 |  |  |
| grid-options.areaConfig.includeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于指定哪些列允许被选取 |  |
| grid-options.areaConfig.excludeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于排除指定列允许不允许被选取 |  |
| grid-options.areaConfig.selectedMethod | ({ row, column}) => boolean |  |  | ExtendCellArea@3.0.0 | 用于自定义指定单元格是否被选取 |  |
| grid-options.areaConfig.selectCellByHeader | boolean | true |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，点击列头是否选取当前列的所有单元格 |  |
| grid-options.areaConfig.selectCellToRow | boolean | false |  | ExtendCellArea@3.0.0 | 选择单元格自动选中行 |  |
| grid-options.areaConfig.isFillByCopy | boolean | false |  | ExtendCellArea@3.11.1 |  |  |
| grid-options.areaConfig.extendByCopy | boolean | false |  | ExtendCellArea@3.0.0 |  |  |
| grid-options.areaConfig.extendByCalc | boolean | false |  | ExtendCellArea@3.0.0 |  |  |
| grid-options.areaConfig.extendByDblclickCopy | boolean | false |  | ExtendCellArea@3.15.1 |  |  |
| grid-options.areaConfig.extendByDblclickCalc | boolean | false |  | ExtendCellArea@3.15.1 |  |  |
| grid-options.areaConfig.extendCalcMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => any[][] |  |  | ExtendCellArea@3.0.0 | 只对 extendByCalc 启用后有效，重写单元格扩展区域计算值的方法 |  |
| grid-options.areaConfig.extendSetMethod | ({ cellValue, row, column, rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@3.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，重写单元格扩展区域赋值的方法 |  |
| grid-options.areaConfig.extendDirection | object |  |  | ExtendCellArea@3.2.2 |  |  |
| grid-options.areaConfig.extendDirection.top | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-options.areaConfig.extendDirection.bottom | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-options.areaConfig.extendDirection.left | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-options.areaConfig.extendDirection.right | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-options.areaConfig.autoClear | boolean | true |  |  | 当点击表格之外，是否自动清除单元格的选取状态 |  |
| grid-options.areaConfig.beforeExtendMethod | ({ rows, cols }) => boolean |  |  | ExtendCellArea@3.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之前的方法，可以通过返回 false 阻止扩展行为 |  |
| grid-options.areaConfig.afterExtendMethod | ({ rows, cols, targetRows, targetCols }) => boolean |  |  | ExtendCellArea@3.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之后的方法 |  |
| grid-options.areaConfig.beforeExtendSetMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => boolean |  |  | ExtendCellArea@3.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之前的方法，可以通过返回 false 阻止扩展区域赋值行为 |  |
| grid-options.areaConfig.afterExtendSetMethod | (params: { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@3.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之后的方法 |  |
| grid-options.areaConfig.showActionMsg | boolean | true |  | ExtendCellArea@3.8.0 |  |  |
| grid-options.areaConfig.customModalMsg | (params: { type, message, status }) => void |  |  | ExtendCellArea@3.8.0 |  |  |
| grid-options.keyboardConfig | any | 继承 setConfig.table.keyboardConfig |  |  |  |  |
| grid-options.keyboardConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-options.keyboardConfig.isAll | boolean | true |  | ExtendCellArea@3.5.8 | 开启方向键功能 |  |
| grid-options.keyboardConfig.isArrow | boolean | false |  |  | 开启方向键功能 |  |
| grid-options.keyboardConfig.isEsc | boolean | true |  |  | 开启Esc键关闭编辑功能 |  |
| grid-options.keyboardConfig.isDel | boolean | false |  |  | 开启删除键功能，用于 edit-config 编辑模式 |  |
| grid-options.keyboardConfig.isBack | boolean | false |  |  | 开启回退键功能，用于 edit-config 编辑模式或者树形结构回退到上一级节点 |  |
| grid-options.keyboardConfig.isEnter | boolean | false |  |  | 开启回车键功能 |  |
| grid-options.keyboardConfig.isTab | boolean | false |  |  | 开启 Tab 键功能 |  |
| grid-options.keyboardConfig.isShift | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启同时按住方向键以活动区域为起始，向指定方向扩展单元格区域 |  |
| grid-options.keyboardConfig.isEdit | boolean | false |  |  | 开启任意键进入编辑（功能键除外），用于 edit-config.mode 和 column.editRender 编辑模式 |  |
| grid-options.keyboardConfig.isMerge | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启合并和取消合并功能 |  |
| grid-options.keyboardConfig.isClip | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启复制、剪贴、粘贴功能 |  |
| grid-options.keyboardConfig.isFNR | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启查找和替换功能 |  |
| grid-options.keyboardConfig.isChecked | boolean | false |  |  | 如果功能被支持，用于 column.type=checkbox\|radio，开启空格键切换复选框或单选框状态功能 |  |
| grid-options.keyboardConfig.arrowCursorLock | boolean | false |  | ExtendCellArea@3.0.0 | 用于 mouse-config.area 与 edit-config.mode=cell，方向键光标锁，开启后处于非聚焦式编辑状态，将支持在编辑状态中通过方向键切换单元格。（切换为聚焦编辑状态，可以按 F2 键或者鼠标左键点击输入框，就可以用方向键左右移动输入框的光标） |  |
| grid-options.keyboardConfig.enterToTab | boolean | false |  |  | 是否将回车键行为改成 Tab 键行为 |  |
| grid-options.keyboardConfig.editMode | string | coverage | coverage, insert | 3.11.18 | 只有 isEdit 有效，编辑模式，支持覆盖式和末端插入式编辑 |  |
| grid-options.keyboardConfig.isLastEnterAppendRow | boolean | false |  | 3.11.18 | 当活动单元格在最后一行时，按回车键自动在尾部追加一行 |  |
| grid-options.keyboardConfig.beforeEnterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 3.11.18 | 只对 isEnter=true 有效，用于回车键执行之前的方法，返回 false 可以阻止默认行为 |  |
| grid-options.keyboardConfig.enterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 3.11.18 | 只对 isEnter=true 有效，用于重写回车键的方法 |  |
| grid-options.keyboardConfig.isLastTabAppendRow | boolean | false |  | 3.20.0 | 当在最后一行按下Tab键时，自动插入新行 |  |
| grid-options.keyboardConfig.beforeTabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 3.20.0 | 只对 isTab=true 有效，用于Tab键执行之前的方法，返回 false 可以阻止默认行为 |  |
| grid-options.keyboardConfig.tabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 3.20.0 | 只对 isTab=true 有效，用于重写Tab键的方法 |  |
| grid-options.keyboardConfig.delMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于删除键清空单元格内容方法 |  |
| grid-options.keyboardConfig.backMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于重写回退键清空单元格内容并激活为编辑状态方法 |  |
| grid-options.keyboardConfig.editMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isEdit=true 有效，用于重写编辑单元格方法 |  |
| grid-options.keyboardConfig.isUndoRedo | boolean | false |  | 3.21.1 | 是否开启撤销/重做功能 |  |
| grid-options.editConfig | any | 继承 setConfig.table.editConfig |  |  |  |  |
| grid-options.editConfig.trigger | string | click | manual（手动触发方式，只能用于 mode=row）,click（点击触发编辑）,dblclick（双击触发编辑） |  | 触发方式 |  |
| grid-options.editConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-options.editConfig.mode | string | cell | cell（单元格编辑模式）,row（行编辑模式） |  | 编辑模式 |  |
| grid-options.editConfig.showIcon | boolean | true |  |  | 是否显示列头编辑图标 |  |
| grid-options.editConfig.showStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增与修改状态 |  |
| grid-options.editConfig.showUpdateStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格修改状态 |  |
| grid-options.editConfig.showInsertStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增状态 |  |
| grid-options.editConfig.showAsterisk | boolean | true |  |  | 是否显示必填字段的红色星号 |  |
| grid-options.editConfig.autoFocus | boolean | true |  | 3.9.0 | 当单元格被激活为编辑状态时，是否自动聚焦，默认 input，可以通过 item-render.autoFocus 指定 |  |
| grid-options.editConfig.autoPos | boolean | true |  | 3.9.0 | 当单元格被激活为编辑状态时，是否自动定位 |  |
| grid-options.editConfig.autoClear | boolean | true |  |  | 当点击表格之外或者非编辑列之后，是否自动清除单元格的激活状态 |  |
| grid-options.editConfig.activeMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 已废弃，请使用 beforeEditMethod | ❌ 已废弃 |
| grid-options.editConfig.beforeEditMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,不支持异步，支持按键编辑功能 |  |
| grid-options.editConfig.beforeEditAsyncMethod | ({ row, rowIndex, column, columnIndex }) => boolean \| Promise<boolean> |  |  | 3.25.18 | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,支持异步，不支持按键编辑功能 |  |
| grid-options.editConfig.afterEditMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 自定义激活编辑之后逻辑（激活编辑是单元格转为编辑状态之后，并不是指编辑完成） |  |
| grid-options.editConfig.isReuseKeep | boolean | true |  | 3.23.0 |  |  |
| grid-options.editConfig.cache | boolean | true |  | 3.23.0 |  |  |
| grid-options.editConfig.icon | string \| (({}) => JSX) |  |  |  | 自定义可编辑列的状态图标 |  |
| grid-options.editDirtyConfig |  |  |  | 3.20.0 |  |  |
| grid-options.editDirtyConfig.extraFields | string[] |  |  | 3.21.14 |  |  |
| grid-options.editDirtyConfig.includeFields | string[] |  |  |  |  |  |
| grid-options.editDirtyConfig.excludeFields | string[] |  |  |  |  |  |
| grid-options.validConfig | any |  |  |  |  |  |
| grid-options.validConfig.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的单元格 |  |
| grid-options.validConfig.autoClear | boolean | true |  |  | 当点击表格之外或者其他列之后，是否自动清除单元格的校验消息 |  |
| grid-options.validConfig.showMessage | bolean | true |  |  | 已废弃，请使用 showErrorMessage | ❌ 已废弃 |
| grid-options.validConfig.showErrorMessage | bolean | true |  | 3.20.0 | 是否显示错误提示内容 |  |
| grid-options.validConfig.showErrorBackground | bolean | false |  | 3.20.0 | 是否显示错误单元格背景色 |  |
| grid-options.validConfig.msgMode | string | single | single（单个提示），full（全量提示） |  | 校验消息提示方式 |  |
| grid-options.validConfig.theme | string | bright | simple（简化样式），bright（高亮样式） | 3.10.7 | 提示消息主题样式 |  |
| grid-options.validConfig.maxWidth | string \| number | 320 |  |  | 校验提示框的最大宽度 | ⚠️不建议使用 |
| grid-options.validConfig.className | string \| ((params) => {}) |  |  |  | 给校验提示框附加 calss |  |
| grid-options.editRules | { [field: string]: VxeTableDefines.ValidatorRule[] } |  |  |  |  |  |
| grid-options.editRules.field | string |  |  | 3.20.0 |  |  |
| grid-options.editRules.required | boolean | false |  |  | 是否必填 |  |
| grid-options.editRules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| grid-options.editRules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| grid-options.editRules.type | string | string | number, string, array |  | 数据校验的类型 |  |
| grid-options.editRules.pattern | RegExp \| string |  |  |  | 正则校验 |  |
| grid-options.editRules.validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| grid-options.editRules.message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| grid-options.editRules.trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） | ⚠️不建议使用 |
| grid-options.editRules.maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） | ⚠️不建议使用 |
| grid-options.emptyText | string |  |  |  |  |  |
| grid-options.emptyRender | any | 继承 setConfig.table.emptyRender |  |  |  |  |
| grid-options.emptyRender.name | string |  |  |  | 渲染器名称 |  |
| grid-options.undoRedoHistoryConfig | any | 继承 setConfig.table.undoRedoHistoryConfig |  | 3.21.1 | 撤销/恢复历史配置项 |  |
| grid-options.undoRedoHistoryConfig.stackSize | number | 50 |  |  | 撤销栈的最大步数，最多保留多少步‌撤销操作 |  |
| grid-options.loadingConfig | any | 继承 setConfig.table.loadingConfig |  |  | 加载中配置项 |  |
| grid-options.loadingConfig.icon | string |  |  |  | 显示图标 |  |
| grid-options.loadingConfig.text | string |  |  |  | 显示文字 |  |
| grid-options.customConfig | any | 继承 setConfig.table.customConfig |  |  |  |  |
| grid-options.customConfig.enabled | boolean |  |  | 3.11.19 | 是否启用 |  |
| grid-options.customConfig.storage | boolean |  |  |  | 是否启用 localStorage 本地保存，会将列操作状态保留在本地（需要有 id） |  |
| grid-options.customConfig.storeDriver | string |  | indexedDB,localStorage | 3.25.12 | 本地保存支持 indexedDB 和 localStorage，如果设置为 indexedDB，当运行环境不支持 indexedDB 时会自动降为 localStorage 模式 |  |
| grid-options.customConfig.storeOptions | any |  |  | 3.15.40 | 只对 storage 有效，配置缓存项 |  |
| grid-options.customConfig.storeOptions.visible | boolean | true |  |  | 启用显示/隐藏列状态缓存 |  |
| grid-options.customConfig.storeOptions.resizable | boolean | true |  |  | 启用列宽状态缓存 |  |
| grid-options.customConfig.storeOptions.sort | boolean | true |  |  | 启用列顺序缓存 |  |
| grid-options.customConfig.storeOptions.fixed | boolean | true |  |  | 启用冻结列状态缓存 |  |
| grid-options.customConfig.storeOptions.align | boolean | true |  | 3.21.23 |  |  |
| grid-options.customConfig.storeOptions.headerAlign | boolean | 默认继承 align |  | 3.21.23 |  |  |
| grid-options.customConfig.storeOptions.footerAlign | boolean | 默认继承 align |  | 3.21.23 |  |  |
| grid-options.customConfig.storeOptions.aggGroup | boolean | false |  | ExtendPivotTable@3.0.0 | 启用数据聚合分组 |  |
| grid-options.customConfig.storeOptions.aggFunc | boolean | false |  | ExtendPivotTable@3.0.0 | 启用数据聚合函数 |  |
| grid-options.customConfig.mode | string | default | default,modal,drawer |  | 操作模式，default默认模式；modal 窗口模式（只对 trigger=click 有效）；drawer 抽屉模式（只对 trigger=click 有效） |  |
| grid-options.customConfig.trigger | string | click | manual,click,hover |  | 触发方式 | ⚠️不建议使用 |
| grid-options.customConfig.immediate | boolean | false |  |  | 列勾选之后是否实时同步 |  |
| grid-options.customConfig.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |  |
| grid-options.customConfig.icon | string |  |  |  | 自定义图标 |  |
| grid-options.customConfig.showSortDragButton | boolean | true |  | 3.21.1 |  |  |
| grid-options.customConfig.showSortMoveButton | boolean | false |  | 3.21.1 |  |  |
| grid-options.customConfig.showSortPutButton | boolean | false |  | 3.21.1 |  |  |
| grid-options.customConfig.allowVisible | boolean | true |  |  | 是否允许个性化列显示与隐藏 |  |
| grid-options.customConfig.allowFixed | boolean | true |  |  | 是否允许自定义冻结列 |  |
| grid-options.customConfig.allowSort | boolean | true |  |  | 是否允许自定义排序 |  |
| grid-options.customConfig.allowResizable | boolean | true |  |  | 是否允许自定义调整列宽 |  |
| grid-options.customConfig.allowAlign | boolean | true |  | 3.21.23 |  |  |
| grid-options.customConfig.allowHeaderAlign | boolean | false |  | 3.21.23 |  |  |
| grid-options.customConfig.allowFooterAlign | boolean | false |  | 3.21.23 |  |  |
| grid-options.customConfig.allowGroup | boolean | false |  | ExtendPivotTable@3.0.0 | 是否允许自定义调整聚合数据 |  |
| grid-options.customConfig.allowValues | boolean | false |  | ExtendPivotTable@3.0.0 | 是否允许自定义调整聚合函数 |  |
| grid-options.customConfig.autoAggGroupValues | boolean | false |  | ExtendPivotTable@3.0.0 | 当拖拽数据分组或聚合列时，自动更新列可视状态 |  |
| grid-options.customConfig.restoreStore | (params: {id, type, storeData}) => Promise<storeData> |  |  |  | 只对 storage 有效，用于重写默认的恢复自定义配置逻辑，比如需要将服务器保持的个性化信息恢复到本地时可能会用到 |  |
| grid-options.customConfig.updateStore | (params: {id, type, storeData}) => Promise<any> |  |  |  | 只对 storage 有效，重写默认的保存方法，比如需要将个性化列信息保持到服务器时可能会用到 |  |
| grid-options.customConfig.placement | string | topRight | left, right, topLeft, topRight, bottomLeft, bottomRight |  | 设置自定义弹窗面板的位置 |  |
| grid-options.customConfig.confirmButtonText | string | 确定 |  |  | 确定按钮的文本内容 |  |
| grid-options.customConfig.resetButtonText | string | 重置 |  |  | 重置按钮的文本内容 |  |
| grid-options.customConfig.checkMethod | ({ column }) => boolean |  |  |  | 个性化列是否允许选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |  |
| grid-options.customConfig.visibleMethod | ({ column }) => boolean |  |  |  | 个性化列是否的方法，该方法的返回值用来决定这一列是否显示 |  |
| grid-options.customConfig.popupOptions |  |  |  | 3.20.0 |  |  |
| grid-options.customConfig.popupOptions.transfer | boolean | false |  | 3.20.11 |  |  |
| grid-options.customConfig.popupOptions.mode | string | auto | auto,inside,outside |  |  |  |
| grid-options.customConfig.popupOptions.minWidth | number \| string |  |  | 3.21.23 |  |  |
| grid-options.customConfig.popupOptions.maxWidth | number \| string |  |  | 3.21.23 |  |  |
| grid-options.customConfig.popupOptions.maxHeight | number \| string |  |  |  |  |  |
| grid-options.customConfig.modalOptions | object |  |  |  | 只对 mode=modal 有效，设置弹窗的参数 |  |
| grid-options.customConfig.modalOptions.title | string |  |  |  | 窗口的标题 |  |
| grid-options.customConfig.modalOptions.width | number \| string | 50% |  |  | 窗口的宽度 |  |
| grid-options.customConfig.modalOptions.minWidth | number \| string |  |  |  | 窗口的最小宽度 |  |
| grid-options.customConfig.modalOptions.height | number \| string | 50% |  |  | 窗口的高度 |  |
| grid-options.customConfig.modalOptions.minHeight | number \| string |  |  |  | 窗口的最小高度 |  |
| grid-options.customConfig.modalOptions.className | string |  |  |  | 设置弹窗的 class |  |
| grid-options.customConfig.modalOptions.showZoom | boolean | true |  |  | 是否显示窗口最大化和最小化按钮 | ⚠️不建议使用 |
| grid-options.customConfig.modalOptions.showMaximize | boolean | true |  |  | 是否显示窗口最大化按钮 |  |
| grid-options.customConfig.modalOptions.showMinimize | boolean | true |  |  | 是否显示窗口最小化按钮 |  |
| grid-options.customConfig.modalOptions.mask | boolean | true |  |  | 是否显示遮罩层 |  |
| grid-options.customConfig.modalOptions.lockView | boolean | true |  |  | 是否锁定视图 |  |
| grid-options.customConfig.modalOptions.resize | boolean | true |  |  | 是否允许手动调整窗口大小 |  |
| grid-options.customConfig.modalOptions.maskClosable | boolean | false |  |  |  |  |
| grid-options.customConfig.modalOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭窗口 |  |
| grid-options.customConfig.modalOptions.transfer | boolean | false |  | 3.21.23 |  |  |
| grid-options.customConfig.drawerOptions | object |  |  |  | 只对 mode=drawer 有效，设置抽屉的参数 |  |
| grid-options.customConfig.drawerOptions.title | string |  |  |  | 抽屉的标题 |  |
| grid-options.customConfig.drawerOptions.width | number \| string | 50% |  |  | 抽屉的宽度 |  |
| grid-options.customConfig.drawerOptions.height | number \| string | 50% |  |  | 抽屉的高度 |  |
| grid-options.customConfig.drawerOptions.className | string |  |  |  | 设置抽屉的 class |  |
| grid-options.customConfig.drawerOptions.mask | boolean | true |  | 3.11.21 | 是否显示遮罩层 |  |
| grid-options.customConfig.drawerOptions.lockView | boolean | true |  | 3.11.21 | 是否锁定视图 |  |
| grid-options.customConfig.drawerOptions.resize | boolean | true |  | 3.11.21 | 是否允许手动调整抽屉大小 |  |
| grid-options.customConfig.drawerOptions.maskClosable | boolean | false |  | 3.11.21 |  |  |
| grid-options.customConfig.drawerOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭抽屉 |  |
| grid-options.customConfig.drawerOptions.transfer | boolean | false |  | 3.21.23 |  |  |
| grid-options.customConfig.slots |  |  |  | 3.10.4 |  |  |
| grid-options.customConfig.slots.top |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-options.customConfig.slots.bottom |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-options.customConfig.slots.header |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-options.customConfig.slots.footer |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-options.customConfig.slots.default |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-options.scrollX | any | 继承 setConfig.table.scrollX |  |  | 横向滚动配置 | ❌ 已废弃 |
| grid-options.scrollX.enabled | boolean | false |  |  | 是否启用 |  |
| grid-options.scrollX.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| grid-options.scrollX.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |  |
| grid-options.scrollX.immediate | boolean | false |  | 3.11.6 |  |  |
| grid-options.scrollX.scrollToLeftOnChange | boolean | false |  |  | 当数据源被更改时，自动将横向滚动条滚动到左侧 |  |
| grid-options.scrollX.threshold | number | 1 |  | 3.10.10 | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |  |
| grid-options.scrollY | any | 继承 setConfig.table.scrollY |  |  | 纵向滚动配置 | ❌ 已废弃 |
| grid-options.scrollY.enabled | boolean | false |  |  | 是否启用 | ❌ 已废弃 |
| grid-options.scrollY.mode | string | default | default,scroll,wheel |  | 滚动模式 | ❌ 已废弃 |
| grid-options.scrollY.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false | ❌ 已废弃 |
| grid-options.scrollY.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） | ❌ 已废弃 |
| grid-options.scrollY.immediate | boolean | false |  | 3.11.6 |  | ❌ 已废弃 |
| grid-options.scrollY.scrollToTopOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到顶部 | ❌ 已废弃 |
| grid-options.scrollY.threshold | number | 1 |  | 3.10.10 | 滚动到边界触发的阈值会触发 scroll-boundary 事件 | ❌ 已废弃 |
| grid-options.virtualXConfig | any | 继承 setConfig.table.virtualXConfig |  | 3.12.10 | 横向滚动配置 |  |
| grid-options.virtualXConfig.enabled | boolean | false |  |  | 是否启用 |  |
| grid-options.virtualXConfig.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| grid-options.virtualXConfig.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |  |
| grid-options.virtualXConfig.immediate | boolean | false |  |  |  |  |
| grid-options.virtualXConfig.scrollToLeftOnChange | boolean | false |  |  | 当数据源被更改时，自动将横向滚动条滚动到左侧 |  |
| grid-options.virtualXConfig.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |  |
| grid-options.virtualYConfig | any | 继承 setConfig.table.virtualYConfig |  | 3.12.10 | 纵向滚动配置 |  |
| grid-options.virtualYConfig.enabled | boolean | false |  |  | 是否启用 |  |
| grid-options.virtualYConfig.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| grid-options.virtualYConfig.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |  |
| grid-options.virtualYConfig.immediate | boolean | false |  |  |  |  |
| grid-options.virtualYConfig.scrollToTopOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到顶部 |  |
| grid-options.virtualYConfig.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |  |
| grid-options.virtualYConfig.mode | string | default | default,scroll,wheel | 3.6.6 |  |  |
| grid-options.useScrollbar | boolean | false |  | 3.25.0 |  |  |
| grid-options.scrollbarConfig | any | 继承 setConfig.table.scrollbarConfig |  | 3.12.10 | 滚动条配置 |  |
| grid-options.scrollbarConfig.width | number |  |  |  | 滚动条宽度 |  |
| grid-options.scrollbarConfig.height | number |  |  |  | 滚动条高度 |  |
| grid-options.scrollbarConfig.padding | boolean | false |  | 3.25.0 |  |  |
| grid-options.scrollbarConfig.autoHide | boolean | false |  | 3.25.0 |  |  |
| grid-options.scrollbarConfig.fluentOverlay | boolean | false |  | 3.25.1 |  |  |
| grid-options.scrollbarConfig.visible | boolean | true |  | 3.25.0 |  |  |
| grid-options.scrollbarConfig.overscrollBehavior | string |  | contain,none | 3.19.0 |  |  |
| grid-options.scrollbarConfig.x | number |  |  |  | 横向滚动条 | ❌ 已废弃 |
| grid-options.scrollbarConfig.x.position | string | bottom | top,bottom |  | 滚动条显示位置 | ❌ 已废弃 |
| grid-options.scrollbarConfig.x.visible | boolean | true |  | 3.18.1 |  | ❌ 已废弃 |
| grid-options.scrollbarConfig.x.overscrollBehavior | string |  | contain,none | 3.19.0 |  | ❌ 已废弃 |
| grid-options.scrollbarConfig.xConfig | number |  |  |  | 横向滚动条 |  |
| grid-options.scrollbarConfig.xConfig.height | number |  |  |  |  |  |
| grid-options.scrollbarConfig.xConfig.position | string | bottom | top,bottom |  | 滚动条显示位置 |  |
| grid-options.scrollbarConfig.xConfig.visible | boolean | true |  | 3.18.1 |  |  |
| grid-options.scrollbarConfig.xConfig.autoHide | boolean | false |  | 3.25.0 |  |  |
| grid-options.scrollbarConfig.y | number | bottom | top,bottom |  | 纵向滚动条 | ❌ 已废弃 |
| grid-options.scrollbarConfig.y.position | string | right | left,right |  | 滚动条显示位置 | ❌ 已废弃 |
| grid-options.scrollbarConfig.y.visible | boolean | true |  | 3.18.1 |  | ❌ 已废弃 |
| grid-options.scrollbarConfig.y.overscrollBehavior | string |  | contain,none | 3.19.0 |  | ❌ 已废弃 |
| grid-options.scrollbarConfig.yConfig | number | bottom | top,bottom |  | 纵向滚动条 |  |
| grid-options.scrollbarConfig.yConfig.position | string | right | left,right |  | 滚动条显示位置 |  |
| grid-options.scrollbarConfig.yConfig.visible | boolean | true |  | 3.18.1 |  |  |
| grid-options.scrollbarConfig.yConfig.autoHide | boolean | false |  | 3.25.0 |  |  |
| grid-options.rendererConfig |  |  |  | 3.24.0 |  |  |
| grid-options.params | any |  |  |  |  |  |
| grid-options.formConfig | any | 继承 setConfig.grid.formConfig |  |  |  |  |
| grid-options.formConfig.data | any |  |  |  |  |  |
| grid-options.formConfig.loading | boolean | false |  |  |  |  |
| grid-options.formConfig.span | string \| number |  |  |  |  |  |
| grid-options.formConfig.align | string |  |  |  |  |  |
| grid-options.formConfig.verticalAlign | string |  | center | 3.1.0 |  |  |
| grid-options.formConfig.border | boolean | false |  | 3.1.0 |  |  |
| grid-options.formConfig.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-options.formConfig.titleBackground | boolean | false |  | 3.1.0 |  |  |
| grid-options.formConfig.titleAlign | string |  |  |  |  |  |
| grid-options.formConfig.titleWidth | string \| number |  | auto,px,% |  |  |  |
| grid-options.formConfig.titleColon | boolean | 默认 false，继承 setConfig.form.titleColon |  |  |  |  |
| grid-options.formConfig.titleAsterisk | boolean | 默认 true，继承 setConfig.form.titleAsterisk |  |  |  |  |
| grid-options.formConfig.titleOverflow | string \| boolean |  | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-options.formConfig.padding | boolean | 默认 true，继承 setConfig.form.padding |  |  |  |  |
| grid-options.formConfig.vertical | boolean | false |  |  | 所有项使用垂直布局 |  |
| grid-options.formConfig.className | string, ({ data }) => string |  |  |  | 给表单附加 className |  |
| grid-options.formConfig.readonly | boolean | false |  |  | 将表单设置为只读状态，同时校验功能失效，被支持的组件将全部自动继承只读状态 |  |
| grid-options.formConfig.disabled | boolean | false |  |  | 将表单设置为禁用状态，同时支持校验功能，被支持的组件将全部自动继承禁用状态 |  |
| grid-options.formConfig.collapseStatus | boolean | true |  |  | v-model 绑定值，折叠状态 |  |
| grid-options.formConfig.customLayout | boolean | 默认 false，继承 setConfig.form.customLayout |  |  | 是否使用自定义布局 |  |
| grid-options.formConfig.rules | { [field: string]: VxeFormDefines.FormRule[] } |  |  |  |  |  |
| grid-options.formConfig.rules.field | string |  |  | 3.12.15 |  |  |
| grid-options.formConfig.rules.required | boolean | false |  |  | 是否必填 |  |
| grid-options.formConfig.rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| grid-options.formConfig.rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| grid-options.formConfig.rules.type | string | string | number \| string |  | 数据校验的类型 |  |
| grid-options.formConfig.rules.pattern | RegExp \| string |  |  |  | 正则校验 |  |
| grid-options.formConfig.rules.validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| grid-options.formConfig.rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| grid-options.formConfig.rules.trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| grid-options.formConfig.rules.maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| grid-options.formConfig.preventSubmit | boolean | false |  |  | 是否禁用默认的回车提交方式，禁用后配合 validate() 方法可以更加自由的控制提交逻辑 |  |
| grid-options.formConfig.validConfig | any |  |  |  | 检验配置项 |  |
| grid-options.formConfig.validConfig.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的项 |  |
| grid-options.formConfig.validConfig.theme | string | bright | simple（简化样式），bright（高亮样式） | 3.3.5 | 提示消息主题样式 |  |
| grid-options.formConfig.validConfig.showMessage | boolean | true |  |  | 已废弃，请使用 showErrorMessage | ❌ 已废弃 |
| grid-options.formConfig.validConfig.showErrorMessage | boolean | true |  | 3.9.28 |  |  |
| grid-options.formConfig.validConfig.showErrorBackground | bolean | false |  | 3.11.28 | 是否显示错误单元格背景色 |  |
| grid-options.formConfig.validConfig.showErrorIcon | boolean | false |  | 3.9.28 |  |  |
| grid-options.formConfig.validConfig.errorIcon | string |  |  | 3.9.28 |  |  |
| grid-options.formConfig.collapseConfig | any |  |  | 3.1.33 |  |  |
| grid-options.formConfig.collapseConfig.foldIcon | string |  |  |  |  |  |
| grid-options.formConfig.collapseConfig.unfoldIcon | string |  |  |  |  |  |
| grid-options.formConfig.collapseConfig.foldButtonText | string |  |  |  |  |  |
| grid-options.formConfig.collapseConfig.unfoldButtonText | string |  |  |  |  |  |
| grid-options.formConfig.params | any |  |  | 3.6.45 |  |  |
| grid-options.formConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-options.formConfig.items | any[] |  |  |  | 项配置 |  |
| grid-options.formConfig.items[].field | string |  |  |  |  |  |
| grid-options.formConfig.items[].title | string |  |  |  |  |  |
| grid-options.formConfig.items[].permissionCode | string |  |  | 3.21.20 |  |  |
| grid-options.formConfig.items[].span | string \| number |  |  |  |  |  |
| grid-options.formConfig.items[].align | string |  |  |  |  |  |
| grid-options.formConfig.items[].verticalAlign | string |  | center | 3.1.0 |  |  |
| grid-options.formConfig.items[].titleBackground | boolean | false |  | 3.1.0 |  |  |
| grid-options.formConfig.items[].titleAlign | string |  |  |  |  |  |
| grid-options.formConfig.items[].titleWidth | string \| number |  | auto,px,% |  |  |  |
| grid-options.formConfig.items[].titleColon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |  |
| grid-options.formConfig.items[].titleAsterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |  |
| grid-options.formConfig.items[].titleOverflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-options.formConfig.items[].showTitle | boolean | true |  |  | 是否显示标题 |  |
| grid-options.formConfig.items[].padding | boolean | 继承 form.padding |  |  |  |  |
| grid-options.formConfig.items[].vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |  |
| grid-options.formConfig.items[].className | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |  |
| grid-options.formConfig.items[].contentClassName | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |  |
| grid-options.formConfig.items[].contentStyle | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |  |
| grid-options.formConfig.items[].visible | boolean | true |  |  |  |  |
| grid-options.formConfig.items[].visibleMethod | ({ data }) => boolean |  |  |  |  |  |
| grid-options.formConfig.items[].folding | boolean | false |  |  |  |  |
| grid-options.formConfig.items[].collapseNode | boolean | false |  |  |  |  |
| grid-options.formConfig.items[].titlePrefix | any |  |  |  |  |  |
| grid-options.formConfig.items[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| grid-options.formConfig.items[].titlePrefix.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| grid-options.formConfig.items[].titlePrefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| grid-options.formConfig.items[].titlePrefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| grid-options.formConfig.items[].titlePrefix.icon | string |  |  |  | 自定义图标 |  |
| grid-options.formConfig.items[].titlePrefix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |  |
| grid-options.formConfig.items[].titleSuffix | any |  |  |  |  |  |
| grid-options.formConfig.items[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| grid-options.formConfig.items[].titleSuffix.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| grid-options.formConfig.items[].titleSuffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| grid-options.formConfig.items[].titleSuffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| grid-options.formConfig.items[].titleSuffix.icon | string |  |  |  | 自定义图标 |  |
| grid-options.formConfig.items[].titleSuffix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |  |
| grid-options.formConfig.items[].resetValue | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 |  |  |
| grid-options.formConfig.items[].formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 |  |  |
| grid-options.formConfig.items[].itemRender | any |  |  |  |  |  |
| grid-options.formConfig.items[].itemRender.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |  |
| grid-options.formConfig.items[].itemRender.enabled | boolean | true |  |  | 是否启用 |  |
| grid-options.formConfig.items[].itemRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| grid-options.formConfig.items[].itemRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |  |
| grid-options.formConfig.items[].itemRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |  |
| grid-options.formConfig.items[].itemRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |  |
| grid-options.formConfig.items[].itemRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |  |
| grid-options.formConfig.items[].itemRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| grid-options.formConfig.items[].itemRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| grid-options.formConfig.items[].itemRender.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值 |  |
| grid-options.formConfig.items[].itemRender.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时触发提交 |  |
| grid-options.formConfig.items[].rules | array |  |  | 3.14.22 |  |  |
| grid-options.formConfig.items[].rules[].field | string |  |  |  |  |  |
| grid-options.formConfig.items[].rules[].required | boolean | false |  |  | 是否必填 |  |
| grid-options.formConfig.items[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| grid-options.formConfig.items[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| grid-options.formConfig.items[].rules[].type | string | string | number \| string |  | 数据校验的类型 |  |
| grid-options.formConfig.items[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |  |
| grid-options.formConfig.items[].rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| grid-options.formConfig.items[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| grid-options.formConfig.items[].rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| grid-options.formConfig.items[].rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| grid-options.formConfig.items[].params | any |  |  | 3.6.45 |  |  |
| grid-options.formConfig.items[].slots |  |  |  |  |  |  |
| grid-options.formConfig.items[].slots.default | string, ((params) => JSX) | { data, field } |  |  | 自定义表单项 |  |
| grid-options.formConfig.items[].slots.title | string, ((params) => JSX) | { data, field } |  |  | 自定义标题 |  |
| grid-options.formConfig.items[].slots.prefix | string, ((params) => JSX) | { data, field } |  | 3.7.19 |  |  |
| grid-options.formConfig.items[].slots.suffix | string, ((params) => JSX) | { data, field } |  | 3.7.19 |  |  |
| grid-options.formConfig.items[].slots.extra | string, ((params) => JSX) | { data, field } |  |  | 自定义标题右侧 | ❌ 已废弃 |
| grid-options.toolbarConfig | any | 继承 setConfig.grid.toolbarConfig |  |  |  |  |
| grid-options.toolbarConfig.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-options.toolbarConfig.loading | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.className | string \| (({}) => string) |  |  |  | 给工具栏 className |  |
| grid-options.toolbarConfig.import | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.importOptions | object | 默认继承 setConfig.toolbar.importOptions |  | 3.15.41 |  |  |
| grid-options.toolbarConfig.importOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-options.toolbarConfig.export | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.exportOptions | object | 默认继承 setConfig.toolbar.exportOptions |  | 3.15.41 |  |  |
| grid-options.toolbarConfig.exportOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-options.toolbarConfig.print | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.printOptions | boolean \| object | 默认继承 setConfig.toolbar.printOptions |  |  |  |  |
| grid-options.toolbarConfig.printOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-options.toolbarConfig.refresh | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.refreshOptions | object | 默认继承 setConfig.toolbar.refreshOptions |  |  |  |  |
| grid-options.toolbarConfig.refreshOptions.queryMethod | () => Promise<any> |  |  |  | 查询的方法 |  |
| grid-options.toolbarConfig.refreshOptions.query | () => Promise<any> |  |  |  | 查询的方法 | ❌ 已废弃 |
| grid-options.toolbarConfig.refreshOptions.code | string | reload | query,reload |  | 刷新方式，query仅查询，reload重置并查询 |  |
| grid-options.toolbarConfig.refreshOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-options.toolbarConfig.refreshOptions.iconLoading | string |  |  |  | 自定义加载中图标 |  |
| grid-options.toolbarConfig.custom | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.customOptions | object | 默认继承 setConfig.toolbar.customOptions |  |  |  |  |
| grid-options.toolbarConfig.customOptions.trigger | string | click | manual,click,hover |  | 触发方式 |  |
| grid-options.toolbarConfig.customOptions.immediate | boolean | false |  |  | 列勾选之后是否实时同步 |  |
| grid-options.toolbarConfig.customOptions.isFooter | boolean | true |  |  | 已废弃，请使用 showFooter | ❌ 已废弃 |
| grid-options.toolbarConfig.customOptions.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |  |
| grid-options.toolbarConfig.customOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-options.toolbarConfig.customOptions.allowFixed | boolean | true |  |  | 是否允许自定义冻结列 |  |
| grid-options.toolbarConfig.customOptions.confirmButtonText | string | 确定 |  |  | 确定按钮的文本内容 |  |
| grid-options.toolbarConfig.customOptions.resetButtonText | string | 重置 |  |  | 重置按钮的文本内容 |  |
| grid-options.toolbarConfig.buttons | any[] | 默认继承 setConfig.toolbar.buttons |  |  | 左侧按钮列表 |  |
| grid-options.toolbarConfig.buttons[].content | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-options.toolbarConfig.buttons[].title | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].type | string |  | submit,reset |  |  |  |
| grid-options.toolbarConfig.buttons[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-options.toolbarConfig.buttons[].name | string \| number |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.buttons[].iconRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].iconRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].iconRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.buttons[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.buttons[].prefixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.buttons[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.buttons[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.buttons[].suffixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.buttons[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-options.toolbarConfig.buttons[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-options.toolbarConfig.buttons[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.buttons[].disabled | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].permissionCode | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-options.toolbarConfig.buttons[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-options.toolbarConfig.buttons[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].loading | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-options.toolbarConfig.buttons[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-options.toolbarConfig.buttons[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-options.toolbarConfig.buttons[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-options.toolbarConfig.buttons[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-options.toolbarConfig.buttons[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-options.toolbarConfig.buttons[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.buttons[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.buttons[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].code | string |  |  |  | 指令编码 |  |
| grid-options.toolbarConfig.buttons[].code.reload |  |  |  |  | 刷新数据并清除所有状态；触发 ajax.query 方法 |  |
| grid-options.toolbarConfig.buttons[].code.query |  |  |  |  | 刷新数据；会自动触发 ajax.query 方法 |  |
| grid-options.toolbarConfig.buttons[].code.insert |  |  |  |  | 新增数据 |  |
| grid-options.toolbarConfig.buttons[].code.insert_edit |  |  |  |  | 新增数据并且默认激活第一个可编辑的单元格 |  |
| grid-options.toolbarConfig.buttons[].code.mark_cancel |  |  |  |  | 将选中的数据标记或取消删除 |  |
| grid-options.toolbarConfig.buttons[].code.delete |  |  |  |  | 删除选中行；会自动触发 ajax.delete 方法 |  |
| grid-options.toolbarConfig.buttons[].code.remove |  |  |  |  | 移除选中行 |  |
| grid-options.toolbarConfig.buttons[].code.save |  |  |  |  | 保存数据；会自动触发 ajax.save 方法，并且在 Promise 完成之后重新触发 ajax.query 方法 |  |
| grid-options.toolbarConfig.buttons[].code.import |  |  |  |  | 直接导入 |  |
| grid-options.toolbarConfig.buttons[].code.open_import |  |  |  |  | 高级导入 |  |
| grid-options.toolbarConfig.buttons[].code.export |  |  |  |  | 直接导出 |  |
| grid-options.toolbarConfig.buttons[].code.open_export |  |  |  |  | 高级导出 |  |
| grid-options.toolbarConfig.buttons[].code.reset_custom |  |  |  |  | 重置个性化数据（显示/隐藏列、列宽拖动状态） |  |
| grid-options.toolbarConfig.buttons[].dropdowns | any[] |  |  |  | 下拉按钮列表 |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].content | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].title | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].type | string |  | submit,reset |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].name | string \| number |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].iconRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].iconRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].iconRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].disabled | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].permissionCode | string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].dropdowns[].loading | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].dropdowns[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].dropdowns[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.buttons[].dropdowns[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.buttons[].dropdowns[].code | string |  |  |  | 按钮编码 |  |
| grid-options.toolbarConfig.tools | any[] | 默认继承 setConfig.toolbar.tools |  |  | 右侧工具列表 |  |
| grid-options.toolbarConfig.tools[].content | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-options.toolbarConfig.tools[].title | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].type | string |  | submit,reset |  |  |  |
| grid-options.toolbarConfig.tools[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-options.toolbarConfig.tools[].name | string \| number |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.tools[].iconRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].iconRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].iconRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.tools[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.tools[].prefixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].prefixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].prefixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.tools[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.tools[].prefixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.tools[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.tools[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.tools[].suffixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].suffixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].suffixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.tools[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.tools[].suffixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.tools[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-options.toolbarConfig.tools[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-options.toolbarConfig.tools[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.tools[].disabled | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].permissionCode | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-options.toolbarConfig.tools[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-options.toolbarConfig.tools[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].loading | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-options.toolbarConfig.tools[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-options.toolbarConfig.tools[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-options.toolbarConfig.tools[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-options.toolbarConfig.tools[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-options.toolbarConfig.tools[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-options.toolbarConfig.tools[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.tools[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.tools[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].code | string |  |  |  | 指令编码 |  |
| grid-options.toolbarConfig.tools[].code.print | string |  |  | 3.15.41 | 打印 |  |
| grid-options.toolbarConfig.tools[].code.custom | string |  |  | 3.15.41 | 个性化列 |  |
| grid-options.toolbarConfig.tools[].code.export | string |  |  | 3.15.41 | 导出 |  |
| grid-options.toolbarConfig.tools[].code.open_export | string |  |  | 3.15.41 | 高级导出 |  |
| grid-options.toolbarConfig.tools[].code.import | string |  |  | 3.15.41 | 导入 |  |
| grid-options.toolbarConfig.tools[].code.open_import | string |  |  | 3.15.41 | 高级导入 |  |
| grid-options.toolbarConfig.tools[].code.refresh | string |  |  | 3.15.41 | 刷新 |  |
| grid-options.toolbarConfig.tools[].dropdowns | any[] |  |  |  | 下拉按钮列表 |  |
| grid-options.toolbarConfig.tools[].dropdowns[].content | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].title | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].type | string |  | submit,reset |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].name | string \| number |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].iconRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].iconRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].iconRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixRender.name | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixRender.props |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixRender.events |  |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixTooltip.content | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-options.toolbarConfig.tools[].dropdowns[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-options.toolbarConfig.tools[].dropdowns[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].disabled | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].permissionCode | string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-options.toolbarConfig.tools[].dropdowns[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].dropdowns[].loading | boolean | false |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].dropdowns[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-options.toolbarConfig.tools[].dropdowns[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-options.toolbarConfig.tools[].dropdowns[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].dropdowns[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-options.toolbarConfig.tools[].dropdowns[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-options.toolbarConfig.tools[].dropdowns[].code | string |  |  |  | 按钮编码 |  |
| grid-options.toolbarConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-options.toolbarConfig.zoom | boolean | false |  |  | 是否允许最大化显示 |  |
| grid-options.toolbarConfig.zoomOptions | object |  |  | 3.15.41 |  |  |
| grid-options.toolbarConfig.zoomOptions.iconIn | string |  |  |  | 自定义最大化图标 |  |
| grid-options.toolbarConfig.zoomOptions.iconOut | string |  |  |  | 自定义还原图标 |  |
| grid-options.toolbarConfig.slots |  |  |  |  |  |  |
| grid-options.toolbarConfig.slots.buttons | string, ((params) => JSX) | {} |  |  | 自定义左侧按钮列表插槽模板 |  |
| grid-options.toolbarConfig.slots.buttonPrefix | string, ((params) => JSX) | { buttons } |  | 3.12.0 | 自定义左侧按钮列表前缀插槽模板 |  |
| grid-options.toolbarConfig.slots.buttonSuffix | string, ((params) => JSX) | { buttons } |  | 3.12.0 | 自定义左侧按钮列表后缀插槽模板 |  |
| grid-options.toolbarConfig.slots.tools | string, ((params) => JSX) | {} |  |  | 自定义右侧工具列表插槽模板 |  |
| grid-options.toolbarConfig.slots.toolPrefix | string, ((params) => JSX) | { tools } |  | 3.12.0 | 自定义右侧工具列表前缀插槽模板 |  |
| grid-options.toolbarConfig.slots.toolSuffix | string, ((params) => JSX) | { tools } |  | 3.12.0 | 自定义右侧工具列表后缀插槽模板 |  |
| grid-options.pagerConfig | any | 继承 setConfig.grid.pagerConfig |  |  |  |  |
| grid-options.pagerConfig.layouts | string[] | 默认 [PrevJump, PrevPage, Jump, PageCount, NextPage, NextJump, Sizes, Total]，继承 setConfig.pager.layouts | Home, PrevJump, PrevPage, Number, JumpNumber, NextPage, NextJump, End, Sizes, Jump, FullJump, PageCount, Total |  |  |  |
| grid-options.pagerConfig.currentPage | number | 1 |  |  |  |  |
| grid-options.pagerConfig.pageSize | number | 默认 10，继承 setConfig.pager.pageSize |  |  |  |  |
| grid-options.pagerConfig.total | number | 0 |  |  |  |  |
| grid-options.pagerConfig.pagerCount | number | 默认 7，继承 setConfig.pager.pagerCount |  |  |  |  |
| grid-options.pagerConfig.pageSizes | number[] \| Array<{label: string, value: number}> | 默认 [10,15,20,50,100]，继承 setConfig.pager.pageSizes |  |  |  |  |
| grid-options.pagerConfig.pageSizePlacement | string | 继承 setConfig.pager.pageSizePlacement |  |  | 自定义每页大小下拉框的方向 |  |
| grid-options.pagerConfig.align | string | 默认 right，继承 setConfig.pager.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-options.pagerConfig.border | boolean | 默认 false，继承 setConfig.pager.border |  |  |  |  |
| grid-options.pagerConfig.background | boolean | 默认 false，继承 setConfig.pager.background |  |  |  |  |
| grid-options.pagerConfig.className | string, ({}) => string |  |  |  | 给分页附加 className |  |
| grid-options.pagerConfig.autoHidden | boolean | 默认 false，继承 setConfig.pager.autoHidden |  |  | 当只有一页时自动隐藏 |  |
| grid-options.pagerConfig.iconPrevPage | string |  |  |  |  |  |
| grid-options.pagerConfig.iconJumpPrev | string |  |  |  |  |  |
| grid-options.pagerConfig.iconJumpNext | string |  |  |  |  |  |
| grid-options.pagerConfig.iconNextPage | string |  |  |  |  |  |
| grid-options.pagerConfig.iconJumpMore | string |  |  |  |  |  |
| grid-options.pagerConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-options.pagerConfig.slots |  |  |  |  |  |  |
| grid-options.pagerConfig.slots.left | string, ((params) => JSX) | {} |  |  | 自定义左侧模板 |  |
| grid-options.pagerConfig.slots.right | string, ((params) => JSX) | {} |  |  | 自定义右侧模板 |  |
| grid-options.pagerConfig.slots.home | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.prevPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.prevJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.nextJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.nextPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.end | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.number | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.numberJump | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.sizes | string, ((params) => JSX) | { currentPage, total, pageSize, options } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.fullJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.jump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.pageCount | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.pagerConfig.slots.total | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-options.proxyConfig | any | 继承 setConfig.grid.proxyConfig |  |  |  |  |
| grid-options.proxyConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-options.proxyConfig.autoLoad | boolean | true |  |  | 是否自动加载查询数据 |  |
| grid-options.proxyConfig.message | boolean | true |  |  | 请使用 showResponseMsg | ❌ 已废弃 |
| grid-options.proxyConfig.showResponseMsg | boolean | true |  |  | 是否显示内置的响应提示 |  |
| grid-options.proxyConfig.showLoading | boolean | true |  | 3.16.0 | 是否显示加载中 |  |
| grid-options.proxyConfig.showActiveMsg | boolean | true |  |  | 是否显示内置的操作提示） | ❌ 已废弃 |
| grid-options.proxyConfig.showActionMsg | boolean | true |  | 3.16.3 | 是否显示内置的操作提示） |  |
| grid-options.proxyConfig.seq | boolean | false |  |  | 存在 type=index 列时有效，是否代理动态序号（根据分页动态变化） |  |
| grid-options.proxyConfig.sort | boolean | false |  |  | 是否代理排序 |  |
| grid-options.proxyConfig.filter | boolean | false |  |  | 是否代理筛选 |  |
| grid-options.proxyConfig.form | boolean | false |  |  | 是否代理表单 |  |
| grid-options.proxyConfig.formOptions |  |  |  | 3.24.1 |  |  |
| grid-options.proxyConfig.formOptions.formSubmitMode |  | reload | reload,query |  |  |  |
| grid-options.proxyConfig.props | any |  |  |  | 获取的属性配置 | ❌ 已废弃 |
| grid-options.proxyConfig.props.list | string \|\| (({ data }) => {}) |  |  |  | 响应结果中获取数据列表的属性 | ❌ 已废弃 |
| grid-options.proxyConfig.props.result | string | result \|\| (({ data }) => {}) |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性 | ❌ 已废弃 |
| grid-options.proxyConfig.props.total | string \|\| (({ data }) => {}) | page.total |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性 | ❌ 已废弃 |
| grid-options.proxyConfig.props.footerData | string \| (({ data }) => {}) | footerData |  | 3.19.21 |  | ❌ 已废弃 |
| grid-options.proxyConfig.props.message | string | message |  |  | 只对 pager-config 配置了有效，响应结果中获取提示消息的属性 | ❌ 已废弃 |
| grid-options.proxyConfig.response | any |  |  |  | 获取响应的值配置 |  |
| grid-options.proxyConfig.response.list | string \| ({ data }) => any[] |  |  |  | 响应结果中获取数据列表的属性（不分页场景） |  |
| grid-options.proxyConfig.response.result | string | result \| ({ data }) => any[] |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性（分页场景） |  |
| grid-options.proxyConfig.response.total | string | page.total \| ({ data }) => number |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性（分页场景） |  |
| grid-options.proxyConfig.response.footerData | string \| (({ data }) => {}) | footerData |  | 3.19.21 |  |  |
| grid-options.proxyConfig.response.message | string | message \| ({ data }) => string |  |  | 响应结果中获取提示消息的属性 |  |
| grid-options.proxyConfig.ajax | any |  |  |  | 代理配置（任何使用 Promise API 的任何库都可以对接数据代理） |  |
| grid-options.proxyConfig.ajax.beforeQuery | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.query | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 查询方法，可以通过 proxy-config.response 配置读取响应结构的字段；如果使用了服务端排序，sort 属性可以获取相关信息；如果使用了服务端过滤，filter 属性可以获取相关信息；如果使用了表单，form 属性可以获取相关信息 |  |
| grid-options.proxyConfig.ajax.afterQuery | ({ page, sort, sorts, filters, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.querySuccess | ({ page, sort, sorts, filters, form, response }) => void |  |  |  | 自定义查询成功之后的方法 |  |
| grid-options.proxyConfig.ajax.queryError | ({ page, sort, sorts, filters, form, response }) => void |  |  |  | 自定义查询失败之后的方法 |  |
| grid-options.proxyConfig.ajax.beforeQueryAll | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.queryAll | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 全量查询方法，和 query 同样属于查询方法，区别是 queryAll 只会被特殊行为触发，例如导出模式 export-config.mode=all 时会触发该方法并将返回值进行导出 |  |
| grid-options.proxyConfig.ajax.afterQueryAll | ({ page, sort, sorts, filters, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.beforeFooterQuery | ({ page, filters, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.queryFooter | ({ page, filters, form }) => Promise<any> |  |  | 3.22.10 | 查询方法，可以通过 proxy-config.response 配置读取响应结构的字段；如果使用了服务端排序，sort 属性可以获取相关信息；如果使用了服务端过滤，filter 属性可以获取相关信息；如果使用了表单，form 属性可以获取相关信息 |  |
| grid-options.proxyConfig.ajax.afterFooterQuery | ({ page, filters, form }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.queryFooterSuccess | ({ page, filters, form, response }) => void |  |  | 3.22.10 | 自定义查询成功之后的方法 |  |
| grid-options.proxyConfig.ajax.queryFooterError | ({ page, filters, form, response }) => void |  |  | 3.22.10 | 自定义查询失败之后的方法 |  |
| grid-options.proxyConfig.ajax.beforeDelete | ({ body, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.delete | ({ body={removeRecords}, form }) => Promise<any> |  |  |  | 删除方法，提交的参数 { removeRecords } |  |
| grid-options.proxyConfig.ajax.afterDelete | ({ body, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.deleteSuccess | ({ body, form, response }) => void |  |  |  | 自定义删除成功之后的方法 |  |
| grid-options.proxyConfig.ajax.deleteError | ({ body, form, response }) => void |  |  |  | 自定义删除失败之后的方法 |  |
| grid-options.proxyConfig.ajax.beforeSave | ({ body, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.save | ({ body={insertRecords,updateRecords,removeRecords,pendingRecord}, form }) => Promise<any> |  |  |  | 保存方法，body 参数 { insertRecords, updateRecords, removeRecords, pendingRecords } |  |
| grid-options.proxyConfig.ajax.afterSave | ({ body, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-options.proxyConfig.ajax.saveSuccess | ({ body, form, response }) => void |  |  |  | 自定义保存成功之后的方法 |  |
| grid-options.proxyConfig.ajax.saveError | ({ body, form, response }) => void |  |  |  | 自定义保存失败之后的方法 |  |
| grid-options.zoomConfig | any | 继承 setConfig.grid.zoomConfig |  |  |  |  |
| grid-options.zoomConfig.escRestore | boolean | true |  |  | 是否允许通过按下 ESC 键还原 |  |
| grid-options.layouts | string[][] | 默认 [[Form], [Toolbar, Top, Table, Bottom, Pager]]，继承 setConfig.grid.layouts | Form, Toolbar, Top, Table, Bottom, Pager | 3.12.1 |  |  |
| grid-events | any |  |  |  | 事件配置 |  |
| view-render | any |  |  |  | 视图渲染 |  |
| view-render.name | string |  |  |  | 名称 |  |

### vxe-list-view Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| cellAction |  | { row, column, buttons } |  |  | 自定义单元格操作按钮插槽项目 |
| footerCell |  | { row, column } |  |  | 自定义表尾单元格操作按钮插槽项目 |

### vxe-list-view Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| cell-action |  | { row, column, button, $event } |  |  |  |

### vxe-list-view Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadConfig(config) |  | config: VxeListDesignDefines.ListDesignConfig |  |  | 加载设计器配置 |
| parseConfig(config) | { formItems, tableColumns } | config: VxeListDesignDefines.ListDesignConfig |  |  | 解析配置 |
| getTableRecord(configOrListColumns) | any | configOrListColumns: VxeListDesignDefines.ListDesignConfig \| VxeListDesignDefines.ListColumnObjItem |  |  | 获取表格行记录对象 |
| clearConfig() |  |  |  |  | 清除配置 |
