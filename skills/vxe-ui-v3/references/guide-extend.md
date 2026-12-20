---
name: guide-extend
description: vxe-pc-ui/vxe-table 3.x 全局扩展功能。覆盖全局格式化（formats）、校验器（validators）、命令（commands）、右键菜单（menus）、拦截器（interceptor）与全局渲染器（renderer：table/form/form-design/button/icon-picker），通过 VxeUI.formats.add 等方法注册、入口文件引入后跨组件复用。当用户要求注册全局格式化、校验、命令、菜单、渲染器或实现低代码配置化时使用。
---

# vxe 全局扩展功能（formats / validators / commands / menus / interceptor / renderer）

命名约定与易混点：

- 全局能力都注册在 `VxeUI` 全局实例上（`VxeUI.formats.add` 等），注册文件需在入口文件（main.js/main.ts）引入才生效；官方示例为 `views/global/<分类>/<目标>/base/demo1.<目标>.<类型>.ts(x)` 形式的独立注册文件，文件头注释为 `// main.js`。
- v3 官方 demo 的导入源不统一：formats（table）/validators/commands（table）/menus/interceptor/renderer 的注册文件从 `vxe-pc-ui` 导入 `VxeUI`，formats（form）/commands（date-picker、date-range-picker）的注册文件从 `vxe-table` 导入；生成代码时按对应官方 demo 的导入源。
- 每类全局能力通用方法：`add(code, option)` 添加、`mixin(options)` 添加多个（参数跟 add 一致）、`delete(code)` 删除。
- 全局格式化/校验与组件属性 `formatter`/`validator` 的关系：组件属性按 code 引用全局注册的名称，注册一次多表复用。
- 渲染器需要 JSX/TSX 环境；v3 渲染器方法签名带 `h` 参数（Vue 2，如 `renderTableDefault (h, renderOpts, renderParams)`）；渲染器只负责组件与自定义组件之间的对接关系，复杂业务应封装成组件，不要写在渲染器里（官方提示：渲染器实现难度极高，出错会全局影响功能）。

## 最小示例

注册文件（在入口文件中引入）：

```typescript
// main.js

import { VxeUI } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

// 格式金额，默认2位数
VxeUI.formats.add('myAmount', {
  tableCellFormatMethod ({ cellValue }, digits = 2) {
    return XEUtils.commafy(XEUtils.toNumber(cellValue), { digits })
  },
  tableFooterCellFormatMethod ({ itemValue }, digits = 2) {
    return XEUtils.commafy(XEUtils.toNumber(itemValue), { digits })
  }
})
```

## 关键用法模式

### 1. 全局格式化（formats）

表格列用 `formatter`/`footer-formatter` 引用，支持传参（数组形式 `[code, ...args]`）：

```html
<vxe-column field="amount2" title="Amount2" align="right" formatter="myAmount" footer-formatter="myAmount"></vxe-column>
<vxe-column field="amount4" title="Amount4" align="right" :formatter="['myAmount', 1]" :footer-formatter="['myAmount', 3]"></vxe-column>
<vxe-column field="status" title="Status" formatter="mySwitch"></vxe-column>
```

Grid 配置式 columns 用 `formatter`/`footerFormatter`（camelCase）引用：

```javascript
columns: [
  { field: 'amount2', title: 'Amount2', align: 'right', formatter: 'myAmount', footerFormatter: 'myAmount' },
  { field: 'amount4', title: 'Amount4', align: 'right', formatter: ['myAmount', 1], footerFormatter: ['myAmount', 3] },
  { field: 'status', title: 'Status', formatter: 'mySwitch' }
]
```

表单配置式 items 用 `formatter` 引用：

```javascript
items: [
  { field: 'name', title: '名称', span: 12 },
  { field: 'status', title: '状态', span: 12, formatter: 'mySwitch' },
  { field: 'amount', title: '金额', span: 12, formatter: 'myAmount' }
]
```

### 2. 全局校验器（validators）

表格在 `edit-rules` 中按 validator 名称引用，`$table.validate(true)` 触发校验：

```javascript
const tableRules: VxeTablePropTypes.EditRules = {
  mobile: [
    { required: true, validator: 'ValidMobile' }
  ],
  email: [
    { validator: 'ValidEmail' }
  ]
}
```

```javascript
async validEvent () {
  const $table = this.$refs.tableRef as VxeTableInstance<RowVO>
  if ($table) {
    const errMap = await $table.validate(true)
    if (errMap) {
      VxeUI.modal.message({ status: 'error', content: '校验不通过！' })
    } else {
      VxeUI.modal.message({ status: 'success', content: '校验成功！' })
    }
  }
}
```

表单在 `rules` 中按 validator 名称引用：

```javascript
const formRules: VxeFormPropTypes.Rules = {
  mobile: [
    { required: true, validator: 'ValidMobile' }
  ],
  email: [
    { required: true, validator: 'ValidEmail' }
  ]
}
```

注册示例（官方 demo 原文，从 `vxe-pc-ui` 导入）：

```typescript
// main.js

import { VxeUI } from 'vxe-pc-ui'

// 手机号校验
VxeUI.validators.add('ValidMobile', {
  tableCellValidatorMethod ({ cellValue }) {
    if (!/^1[3-9]\d{9}$/.test(cellValue)) {
      return new Error('手机号不正确')
    }
  }
})

// 邮箱校验
VxeUI.validators.add('ValidEmail', {
  tableCellValidatorMethod ({ cellValue }) {
    if (!/\w[-.\w]*@[-a-z0-9]+(\.[-a-z0-9]+)*\.(com|cn)/.test(cellValue)) {
      return new Error('邮箱不正确')
    }
  }
})
```

### 3. 全局命令（commands）

工具栏按钮用 `code` 引用注册的命令：

```javascript
const toolbarButtons: VxeToolbarPropTypes.Buttons = [
  { code: 'myToolbarExport', name: '点击导出' },
  { code: 'myToolbarLink', name: '点击跳转' },
  { code: 'myToolbarCustom', name: '打开个性化设置' }
]
```

注册示例（导出/跳转/个性化设置，官方 demo 原文）：

```typescript
// main.js

import { VxeUI } from 'vxe-pc-ui'

// 定义工具栏一个导出指令
VxeUI.commands.add('myToolbarExport', {
  tableCommandMethod ({ $table }) {
    $table.exportData()
  }
})

// 定义工具栏一个跳转指令
VxeUI.commands.add('myToolbarLink', {
  tableCommandMethod () {
    open('https://VxeUI.com/')
  }
})

// 定义工具栏一个个性化设置指令
VxeUI.commands.add('myToolbarCustom', {
  tableCommandMethod ({ $table }) {
    $table.openCustom()
  }
})
```

日期选择器的快捷按钮指令用 `datePickerCommandMethod`（`dateRangePickerCommandMethod` 同理），在 shortcut-config 中按 code 引用；官方 demo 的注册文件从 `vxe-table` 导入。

### 4. 全局菜单（menus）

表格右键菜单在 `menu-config` 的 header/body/footer 中按 `code` 引用：

```javascript
const menuConfig: VxeTablePropTypes.MenuConfig<RowVO> = {
  header: {
    options: [
      [
        { code: 'myExportMenu', name: '导出数据' }
      ]
    ]
  },
  body: {
    options: [
      [
        { code: 'myExportMenu', name: '导出数据' },
        { code: 'myPrintMenu', name: '打印' },
        { code: 'myLinkMenu', name: '打开官网' }
      ]
    ]
  },
  footer: {
    options: [
      [
        { code: 'myLinkMenu', name: '打开官网' }
      ]
    ]
  }
}
```

注册示例（官方 demo 原文）：

```typescript
// main.js

import { VxeUI } from 'vxe-pc-ui'

// 注册一个导出菜单
VxeUI.menus.add('myExportMenu', {
  tableMenuMethod ({ $table }) {
    $table.exportData()
  }
})

// 注册一个打印菜单
VxeUI.menus.add('myPrintMenu', {
  tableMenuMethod ({ $table }) {
    $table.print()
  }
})

// 注册一个跳转链接菜单
VxeUI.menus.add('myLinkMenu', {
  tableMenuMethod () {
    open('https://VxeUI.com/')
  }
})
```

### 5. 全局拦截器（interceptor）

用于处理表格事件行为与第三方组件的兼容性，典型场景：edit-render 模式下拦截单元格清除事件，解决渲染第三方组件（弹出层）被关闭导致无法操作的问题（官方 demo 原文）：

```typescript
// main.js

import { VxeUI } from 'vxe-pc-ui'

// 用于 edit-render 模式，拦截单元格清除事件，解决渲染第三方组件被关闭导致无法操作问题
VxeUI.interceptor.add('event.clearEdit', {
  tableInterceptorMethod (params) {
    const { $event } = params
    // 比如点击了某个组件的弹出层面板之后，此时被激活单元格不希望被自动关闭销毁，可以通过返回 false 可以阻止默认的行为。
    if ($event.target.className.indexOf('other-popper') > -1) {
      return false
    }
  }
})
```

### 6. 全局渲染器（renderer）

渲染器抽象可复用的渲染逻辑，实现配置化/低代码。按目标组件分五类：table、form、form-design、button、icon-picker，注册后由组件属性按名称引用。

**表格单元格渲染器**（`renderTableDefault` 等，列上 `:cell-render` 引用，官方 demo 原文）：

```tsx
// main.js

import { VxeUI } from 'vxe-pc-ui'
import DemoCellLink from './DemoCellLink.vue'

// 创建单元格超链接
VxeUI.renderer.add('MyTableCellLink', {
  // 默认显示模板
  renderTableDefault (h, renderOpts, renderParams) {
    return <DemoCellLink render-params={renderParams} />
  }
})
```

```html
<vxe-column field="name" title="name" :cell-render="{name: 'MyTableCellLink'}"></vxe-column>
```

**工具栏按钮/工具渲染器**（`renderToolbarButton`/`renderToolbarTool`，toolbar `buttons`/`tools` 配置 `buttonRender`/`toolRender` 引用，官方 demo 原文）：

```tsx
// main.js

import { VxeUI } from 'vxe-pc-ui'

// 创建一个简单的工具栏-左侧按钮渲染
VxeUI.renderer.add('ToolbarBtnDownload', {
  renderToolbarButton (h, renderOpts, renderParams) {
    return <vxe-button icon="vxe-icon-download" onClick={
      () => {
        const { $table } = renderParams
        $table.exportData()
      }
    }>自定义导出</vxe-button>
  }
})

// 创建一个简单的工具栏-右侧工具渲染
VxeUI.renderer.add('ToolbarToolPrint', {
  renderToolbarTool (h, renderOpts, renderParams) {
    return <vxe-button circle icon="vxe-icon-print" onClick={
      () => {
        const { $table } = renderParams
        $table.print()
      }
    }></vxe-button>
  }
})
```

```javascript
const toolbarButtons: VxeToolbarPropTypes.Buttons = [
  { buttonRender: { name: 'ToolbarBtnDownload' } }
]
const toolbarTools: VxeToolbarPropTypes.Tools = [
  { toolRender: { name: 'ToolbarToolPrint' } }
]
```

**表单项渲染器**（`renderFormItemContent` 等，`vxe-form-item` 的 `:item-render` 引用，可带 props，官方 demo 原文）：

```tsx
// main.js

import { VxeUI } from 'vxe-pc-ui'
import DemoFormItemAmount from './DemoFormItemAmount.vue'

// 创建一个金额输入渲染器
VxeUI.renderer.add('MyFormItemAmount', {
  // 项显示模板
  renderFormItemContent (h, renderOpts, renderParams) {
    return <DemoFormItemAmount render-opts={renderOpts} render-params={renderParams} />
  }
})
```

```html
<vxe-form-item title="Amount1" field="amount1" span="24" :item-render="{ name: 'MyFormItemAmount' }"></vxe-form-item>
<vxe-form-item title="Amount2" field="amount2" span="24" :item-render="{ name: 'MyFormItemAmount', props: { digits: 4 } }"></vxe-form-item>
```

**按钮前缀/后缀渲染器**（`renderButtonPrefix`/`renderButtonSuffix`，`vxe-button` 的 `:prefix-render`/`:suffix-render`/`:icon-render` 引用）：

```html
<vxe-button :prefix-render="{name: 'myButtonPrefixIcon'}"></vxe-button>
<vxe-button mode="text" :icon-render="{name: 'myButtonPrefixIcon'}">按钮1</vxe-button>
<vxe-button :suffix-render="{name: 'myButtonSuffixIcon'}"></vxe-button>
```

**图标选择器选项图标渲染器**（`renderIconPickerOptionIcon`，icons 配置项 `iconRender` 引用）：

```javascript
const iconList: VxeIconPickerPropTypes.Icons = [
  { icon: 'myoptionIcon1', iconRender: { name: 'myIconPickerOptionIcon' } },
  { icon: 'myoptionIcon2', iconRender: { name: 'myIconPickerOptionIcon' } },
  { icon: 'myoptionIcon3', iconRender: { name: 'myIconPickerOptionIcon' } }
]
```

**表单设计器自定义控件**（widget：左侧控件栏新增控件 + 控件视图 + 右侧属性配置视图，官方 demo 原文）：

```tsx
// main.js

import { VxeUI } from 'vxe-pc-ui'
import { getFormDesignWidgetInputConfig } from './demoFormDesignInputWidget'
import DemoFormDesignInputWidgetView from './DemoFormDesignInputWidgetView.vue'
import DemoFormDesignInputWidgetProps from './DemoFormDesignInputWidgetProps.vue'

// 创建表单设计器控件 - 单行输入
VxeUI.renderer.add('MyFormDesignInputWidget', {
  // 定义左侧控件
  createFormDesignWidgetConfig: getFormDesignWidgetInputConfig,
  // 渲染控件的表单视图
  renderFormDesignWidgetView (h, renderOpts, renderParams) {
    return <DemoFormDesignInputWidgetView render-opts={renderOpts} render-params={renderParams} />
  },
  // 渲染控件右侧的属性配置视图
  renderFormDesignWidgetFormView (h, renderOpts, renderParams) {
    return <DemoFormDesignInputWidgetProps render-opts={renderOpts} render-params={renderParams} />
  }
})
```

控件配置（`createFormDesignWidgetConfig` 返回值，含控件名称、图标与右侧可配置参数，官方 demo 原文）：

```typescript
import type { VxeGlobalRendererHandles } from 'vxe-pc-ui'

export interface FormDesignWidgetInputProps {
  placeholder: string
  maxLength: string
  showWordCount: boolean
}

export const getFormDesignWidgetInputConfig = (): VxeGlobalRendererHandles.CreateFormDesignWidgetConfigObj<FormDesignWidgetInputProps> => {
  return {
    // 控件名称
    title: '单行输入',
    // 控件图标
    icon: 'vxe-icon-input',
    // 控件参数，用于在右侧配置
    options: {
      placeholder: '',
      maxLength: '',
      showWordCount: false
    }
  }
}
```

## API

各分类通用方法：`add(code, option)` 添加、`mixin(options)` 添加多个、`delete(code)` 删除。以下按分类列出处理方法。

### VxeUI.formats（全局格式化）

| 方法 | 说明 | 签名 | 版本 |
| --- | --- | --- | --- |
| add(code, option) | 添加 | code: string, option: any |  |
| tableCellFormatMethod | 表格 - 自定义单元格格式化方法 | ({ cellValue, row, column }) => string \| number |  |
| tableFooterCellFormatMethod | 表格 - 自定义表尾单元格格式化方法 | ({ itemValue, row, column }) => string \| number | 4.0.65 |
| formItemFormatMethod | 表单项 - 自定义表单项格式化方法（官方文档 desc 原文写作「表格 - 自定义单元格格式化方法」，按方法名与参数实为表单项方法） | ({ itemValue, field, data, item }) => string \| number |  |

### VxeUI.validators（全局校验器）

表格注册用 `add(code, option)`，表单项注册用 `add(name, option)`（官方 API 页签名差异，照录）：

| 方法 | 说明 | 签名 | 版本 |
| --- | --- | --- | --- |
| tableCellValidatorMethod | 自定义单元格校验方法 | (params: { cellValue, field, row, rowIndex, column, columnIndex, rule, rules, $table }) => void \| Error \| Promise<any> |  |
| formItemValidatorMethod | 自定义表单项校验方法 | (params: { itemValue, data, field, rule, rules, $form }) => void \| Error \| Promise<any> |  |

### VxeUI.commands（全局命令）

| 方法 | 说明 | 签名 | 版本 |
| --- | --- | --- | --- |
| add(code, option) | 添加 | code: string, option: any |  |
| tableCommandMethod | 表格 - 自定义工具栏或数据代理的指令方法 | ({ code, button, $table }) => void |  |
| datePickerCommandMethod | 日期选择器 - 自定义日期快捷按钮指令方法 | ({ code, option, $datePicker }) => void | 4.6.0 |
| dateRangePickerCommandMethod | 日期范围选择器 - 自定义日期范围快捷按钮指令方法 | ({ code, option, $datePicker }) => void | 4.6.0 |

### VxeUI.menus（全局菜单）

| 方法 | 说明 | 签名 | 版本 |
| --- | --- | --- | --- |
| add(code, option) | 添加 | code: string, option: any |  |
| tableMenuMethod | 表格 - 自定义菜单方法 | ({ menu, type, row, rowIndex, column, columnIndex, $grid, $table, $event }) => void |  |
| calendarMenuMethod | 日历 - 自定义菜单方法 | ({ menu, date, $calendar, $event }) => void | 3.12.1 |
| formDesignMenuMethod | 表单设计器 - 自定义菜单方法 | ({ menu, widget, $formDesign, $event }) => void | 3.12.1 |
| menuMenuMethod | 菜单 - 自定义菜单方法 | ({ menu, currentMenu, $menu, $event }) => void | 3.12.1 |
| treeMenuMethod | 树选择 - 自定义菜单方法 | ({ menu, node, $tree, $event }) => void | 3.12.1 |

### VxeUI.interceptor（全局拦截器）

| 方法/拦截点 | 说明 | 签名 | 版本 |
| --- | --- | --- | --- |
| add(code, option) | 添加 | code: string, option: any |  |
| tableInterceptorMethod | 表格 - 拦截器处理方法 | (params: any) => any |  |
| event.clearEdit | 清除激活单元格之前触发，允许返回 false 阻止默认行为 | boolean |  |
| event.clearFilter | 清除筛选面板之前触发，允许返回 false 阻止默认行为 | Boolean |  |
| event.clearAreas | 如果功能被支持，清除单元格区域之前触发，允许返回 false 阻止默认行为 | Boolean |  |
| event.keydown | 键盘按下之前触发，允许返回 false 阻止默认行为 | Boolean |  |
| event.showMenu | 显示右键菜单之前触发，允许返回 false 阻止默认行为 | Boolean |  |
| event.import | 工具栏中导入之前触发，允许返回 false 阻止默认行为 | Boolean |  |
| event.export | 工具栏中导出之前触发，允许返回 false 阻止默认行为 | Boolean |  |

内置拦截点（code）：`event.clearEdit`、`event.clearFilter`、`event.clearAreas`、`event.keydown`、`event.showMenu`、`event.import`、`event.export`，均允许返回 `false` 阻止默认行为。

### VxeUI.renderer - table（表格渲染器）

| 方法 | 说明 | 类型/签名 | 版本 |
| --- | --- | --- | --- |
| tableFilterClassName | 设置筛选容器 class | string \| ((params: { column, columnIndex, $columnIndex, $rowIndex }) => string) |  |
| showTableFilterFooter | 筛选容器是否显示尾部 | boolean |  |
| tableFilterAutoHeight | 是否自适应表格高度 | boolean | 3.18.19 |
| createTableFilterOptions | 定义筛选选项数据,用来替换 column.filters 简化配置 | (renderOpts, params: { column, columnIndex, $columnIndex, _columnIndex, $table }) => JSX \| VNode | 3.19.0 |
| renderTableFilter | 自定义默认筛选渲染内容 | (h, renderOpts, renderParams: { column, columnIndex, $columnIndex, _columnIndex, $table }) => JSX \| VNode |  |
| renderTableFloatingFilter | 自定义浮动筛选渲染内容 | (h, renderOpts, renderParams: { column, columnIndex, $columnIndex, _columnIndex, $table }) => JSX \| VNode | 3.19.0 |
| tableFilterMethod | 自定义筛选逻辑方法 | (params: { value, option, cellValue, row, column, $table }) => boolean |  |
| tableFilterResetMethod | 自定义筛选重置逻辑方法 | (params: { options, column }) => void |  |
| tableFilterRecoverMethod | 自定义筛选还原逻辑方法 | (params: { options, column }) => void |  |
| tableCellAlign | 单元格对齐方式 | left（左对齐）, center（居中对齐）, right（右对齐） | 3.1.33 |
| tableHeaderCellAlign | 表头单元格对齐方式 | left（左对齐）, center（居中对齐）, right（右对齐） | 3.1.33 |
| tableFooterCellAlign | 列尾单元格对齐方式 | left（左对齐）, center（居中对齐）, right（右对齐） | 3.1.33 |
| tableCellClassName | 单元格设置 class | string \| ((params: { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, $table }) => string) |  |
| tableCellStyle | 单元格设置样式 | Record<string, any> \| ((params: { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, $table }) => Record<string, any>) |  |
| renderTableHeader | 渲染头部 | (h, renderOpts, renderParams: { column, columnIndex, $columnIndex, _columnIndex, $rowIndex, $table }) => JSX \| VNode |  |
| renderTableDefault | 渲染单元格 | (h, renderOpts, renderParams: { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, $table }) => JSX \| VNode |  |
| renderTableFooter | 渲染尾部 | (h, renderOpts, renderParams: { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, $rowIndex, items, itemIndex, $table }) => JSX \| VNode |  |
| tableExportMethod | 自定义单元格导出逻辑 | (params: { row, column }) => string |  |
| tableFooterExportMethod | 自定义表尾单元格导出逻辑 | (params: { items, itemIndex, row, column, _columnIndex }) => string |  |
| tableCellFormatter | 自定义单元格格式化方法 | (renderOpts, params: { cellValue , row, column }) => string | 3.21.0 |
| tableAutoFocus | 激活编辑状态时，设置自动聚焦的 class | string \| ((params: { row, column, $table }) => HTMLElement) |  |
| tableAutoSelect | 激活编辑状态时，设置是否自动选中 tableAutofocus 指定的元素 | boolean |  |
| renderTableEdit | 渲染编辑状态时，与 renderTableCell 配合使用 | (h, renderOpts, renderParams: { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, $table }) => JSX \| VNode |  |
| renderTableCell | 渲染非编辑状态时，与 renderTableEdit 配合使用 | (h, renderOpts, renderParams: { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, $table }) => JSX \| VNode |  |
| tableCellCopyMethod | 自定义单元格复制方法 | (params: { isCut, row, column, cellValue }) => string | 3.19.21 |
| tableCellCutMethod | 自定义单元格剪贴方法 | (params: { row, column, cellValue, clipData }) => string | 3.19.21 |
| tableCellPasteMethod | 自定义单元格粘贴方法 | (params: { isCut, row, column, cellValue, clipDat }) => string | 3.19.21 |
| renderTableExpand | 展开行渲染 | (h, renderOpts, renderParams: { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $table }) => JSX \| VNode |  |
| renderTableEmpty | 空数据时渲染 | (h, renderOpts, renderParams: { $table }) => JSX \| VNode |  |

### VxeUI.renderer - form（表单项渲染器）

| 方法 | 说明 | 类型/签名 | 版本 |
| --- | --- | --- | --- |
| formItemClassName | 设置表单项的 class | string \| ((params: { data, field, disabled, readonly, $form }) => string) |  |
| formItemStyle | 设置表单项的样式 | Record<string, any> \| ((renderOpts, params: { data, field, disabled, readonly, $form }) => Record<string, any>) |  |
| formItemContentClassName | 设置表单项内容元素的 class | string \| ((params: { data, field, disabled, readonly, $form }) => string) |  |
| formItemContentStyle | 设置表单项内容元素的样式 | Record<string, any> \| ((renderOpts, params: { data, field, disabled, readonly, $form }) => Record<string, any>) |  |
| formItemTitleClassName | 设置表单项标题元素的 class | string \| ((params: { data, field, disabled, readonly, $form }) => string) |  |
| formItemTitleStyle | 设置表单项标题元素的样式 | Record<string, any> \| ((renderOpts, params: { data, field, disabled, readonly, $form }) => Record<string, any>) |  |
| renderFormItemTitle | 渲染表单项标题 | (h, renderOpts, renderParams: { data, item, field, disabled, readonly, $form }) => JSX \| VNode |  |
| renderFormItemContent | 渲染表单项内容 | (h, renderOpts, renderParams: { data, item, field, disabled, readonly, $form }) => JSX \| VNode |  |
| formItemVisibleMethod | 自定义表单项被显示隐藏逻辑 | (params: { data, field }) => boolean |  |
| formItemResetMethod | 自定义表单项被重置时的逻辑 | (params: { data, field }) => void |  |

### VxeUI.renderer - form-design（表单设计器渲染器）

| 方法 | 说明 | 类型/签名 | 版本 |
| --- | --- | --- | --- |
| renderFormDesignWidgetItem | 渲染左侧控件项 | (h, renderOpts: {}, params: { $formDesign }) => JSX \| VNode |  |
| createFormDesignSettingFormConfig | 创建设计器-表单属性数据 | (params: {}) => Record<string, any> |  |
| renderFormDesignSettingFormView | 渲染设计器-属性表单 | (h, renderOpts: {}, params: { $formDesign }) => JSX \| VNode |  |
| renderFormDesignStyleFormView | 渲染设计器-电脑端表单 | (h, renderOpts: {}, params: { formConfig, $formDesign }) => JSX \| VNode |  |
| renderFormDesignMobileStyleFormView | 渲染设计器-手机端表单 | (h, renderOpts: {}, params: { formConfig, $formDesign }) => JSX \| VNode |  |
| createFormDesignWidgetConfig | 创建控件-定义控件信息和控件表单数据 | (params: { name, $formDesign }) => any |  |
| renderFormDesignWidgetFormView | 渲染右侧-控件表单 | (h, renderOpts: { name }, params: { widget, $formDesign }) => JSX \| VNode |  |
| renderFormDesignWidgetEdit | 表单控件渲染（设计时），如果不设置，则使用 renderFormDesignWidgetView 渲染 | (h, renderOpts: { name }, params: { widget, isEditMode, isViewMode, $formDesign, $formView }) => JSX \| VNode |  |
| renderFormDesignWidgetPreview | 表单控件渲染（预览时 - 电脑端），如果不设置，则使用 renderFormDesignWidgetView 渲染 | (h, renderOpts: { name }, params: { widget, isEditMode, isViewMode, $formDesign, $formView }) => JSX \| VNode |  |
| renderFormDesignWidgetMobilePreview | 表单控件渲染（预览时 - 手机端），如果不设置，则使用 renderFormDesignWidgetView 渲染 | (renderOpts: { name }, params: { widget, isEditMode, isViewMode, $formDesign, $formView }) => JSX \| VNode |  |
| renderFormDesignWidgetView | 表单控件渲染（默认） | (h, renderOpts: { name }, params: { widget, isEditMode, isViewMode, $formDesign, $formView }) => JSX \| VNode |  |
| renderFormDesignWidgetSubtableDefaultView | 子表控件渲染（只读模式） | (h, renderOpts: { name }, params: { row, column, widget, $table, $grid }) => JSX \| VNode | 4.1.14 |
| renderFormDesignWidgetSubtableCellView | 子表控件渲染（编辑模式-查看），如果不设置，则使用 renderFormDesignWidgetSubtableDefaultView | (renderOpts: { name }, params: { row, column, widget, $table, $grid }) => JSX \| VNode | 4.1.14 |
| renderFormDesignWidgetSubtableEditView | 子表控件渲染（编辑模式-编辑） | (h, renderOpts: { name }, params: { row, column, widget, $table, $grid }) => JSX \| VNode | 4.1.14 |
| createFormDesignWidgetFieldValue | 创建控件字段的默认值 | (params: { widget, $formDesign }) => any |  |
| createFormDesignWidgetFieldRules | 创建控件字段的校验规则 | (params: { widget, $formDesign }) => FormRule[] |  |
| createFormViewFormConfig | 创建渲染电脑端表单 | (params: { viewRender, formConfig }) => VxeFormProps |  |
| createFormViewMobileFormConfig | 创建渲染手机端端表单 | (params: { viewRender, formConfig }) => VxeFormProps |  |

### VxeUI.renderer - button（按钮渲染器）

| 方法 | 说明 | 类型/签名 | 版本 |
| --- | --- | --- | --- |
| add(name, option) | 添加 | name: string, option: any |  |
| renderButtonPrefix | 渲染前缀 | (renderOpts, renderParams: { $button }) => JSX \| VNode | 3.7.4 |
| renderButtonSuffix | 渲染后缀 | (renderOpts, renderParams: { $button }) => JSX \| VNode | 3.7.4 |

### VxeUI.renderer - icon-picker（图标选择器渲染器）

| 方法 | 说明 | 类型/签名 | 版本 |
| --- | --- | --- | --- |
| add(name, option) | 添加 | name: string, option: any |  |
| renderIconPickerOptionIcon | 渲染选项图标 | (renderOpts, renderParams: { option, $button }) => JSX \| VNode | 3.7.4 |
