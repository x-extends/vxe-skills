---
name: vxe-toolbar
description: 基于 vxe-table 的 Vue 3 编写工具栏代码。当用户要求使用 vxe-toolbar 创建工具栏并配合 vxe-table，涉及左侧按钮（buttons）、右侧工具（tools）、内置功能（refresh 刷新 / custom 个性化列 / export 导出 / import 导入 / print 打印）、自定义刷新方法、按钮配置数组与插槽模板时使用。不适用于 grid 的配置式工具栏（grid 用 toolbarConfig，见 grid 文件）。
---

# vxe-toolbar 工具栏

命名约定与易混点：

- vxe-toolbar 是**独立模板式工具栏**，与 `<vxe-table>` 搭配使用；类型从 `vxe-table` 导入（`VxeToolbarInstance`、`VxeToolbarPropTypes`、`VxeToolbarEvents`、`VxeTableInstance`）。
- **与 grid 工具栏区分**：grid 的工具栏通过 `gridOptions.toolbarConfig` 配置（配置式，见 grid 文件）；本组件是 `<vxe-toolbar>` 标签，用于 `<vxe-table>` 场景。
- **内置功能必须关联表格**：`refresh`/`custom`/`export`/`import`/`print` 这些内置按钮，需要①在表格上设置对应配置（`:custom-config="{}"`、`:export-config="{}"` 等），②在 `onMounted` 里调用 `$table.connect($toolbar)` 把工具栏与表格关联，功能才会生效。
- `buttons`/`tools` 是按钮配置数组（`{ name, code, status, icon, ... }`），点击事件用 `@button-click`/`@tool-click` 监听，回调取 `code` 判断。
- 插槽名官方示例用 camelCase（`#buttons`、`#tools`、`#buttonPrefix`、`#buttonSuffix`、`#toolPrefix`、`#toolSuffix`）；API 表 Slots 列的是 kebab-case（`button-prefix` 等），以示例为准。

## 最小示例

```vue
<template>
  <div>
    <vxe-toolbar :buttons="toolbarButtons" @button-click="buttonClickEvent"></vxe-toolbar>
    <vxe-table :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="sex" title="性别"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeToolbarPropTypes, VxeToolbarEvents } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  sex: string
  age: number
}

const tableData = ref<RowVO[]>([
  { id: 10001, name: '张三1', sex: '男', age: 28 },
  { id: 10002, name: '李四2', sex: '女', age: 22 }
])

const toolbarButtons = ref<VxeToolbarPropTypes.Buttons>([
  { name: '新增', code: 'add', status: 'primary' },
  { name: '删除', code: 'del', status: 'error' },
  { name: '保存', code: 'save', status: 'success' }
])

const buttonClickEvent: VxeToolbarEvents.ButtonClick = ({ code }) => {
  VxeUI.modal.message({ content: `点击了 ${code}`, status: 'success' })
}
</script>
```

## 关键用法模式

### 1. 左侧按钮 buttons 与点击事件

`buttons` 配置左侧按钮列表，项为 `{ name, code, status, icon, disabled, loading, round, circle, trigger, dropdowns, permissionCode, routerLink }`。`status` 取值 `primary/success/info/warning/error`。点击触发 `button-click` 事件（类型 `VxeToolbarEvents.ButtonClick`，回调参数 `{ code, button, $event }`），**只对 buttons 配置时有效**。

```vue
<template>
  <div>
    <vxe-toolbar :buttons="toolbarButtons" @button-click="buttonClickEvent"></vxe-toolbar>
    <vxe-table :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeToolbarPropTypes, VxeToolbarEvents } from 'vxe-table'

interface RowVO {
  id: number
  name: string
}

const tableData = ref<RowVO[]>([
  { id: 10001, name: '张三1' },
  { id: 10002, name: '李四2' }
])

const toolbarButtons = ref<VxeToolbarPropTypes.Buttons>([
  { name: '新增', code: 'add', status: 'primary' },
  { name: '删除', code: 'del', status: 'error' },
  { name: '保存', code: 'save', status: 'success' }
])

const buttonClickEvent: VxeToolbarEvents.ButtonClick = ({ code }) => {
  VxeUI.modal.message({ content: `点击了 ${code}`, status: 'success' })
}
</script>
```

### 2. 右侧工具 tools 与点击事件

`tools` 配置右侧工具列表，结构与 `buttons` 一致。点击触发 `tool-click` 事件（类型 `VxeToolbarEvents.ToolClick`，回调参数 `{ code, tool, $event }`），**只对 tools 配置时有效**。

```vue
<template>
  <div>
    <vxe-toolbar :tools="toolbarTools" @tool-click="toolClickEvent"></vxe-toolbar>
    <vxe-table :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeToolbarPropTypes, VxeToolbarEvents } from 'vxe-table'

interface RowVO {
  id: number
  name: string
}

const tableData = ref<RowVO[]>([
  { id: 10001, name: '张三1' },
  { id: 10002, name: '李四2' }
])

const toolbarTools = ref<VxeToolbarPropTypes.Tools>([
  { name: '刷新', code: 'refresh', status: 'primary' },
  { name: '设置', code: 'setting', status: 'info' }
])

const toolClickEvent: VxeToolbarEvents.ToolClick = ({ code }) => {
  VxeUI.modal.message({ content: `点击了 ${code}`, status: 'success' })
}
</script>
```

### 3. 内置功能 refresh / custom / export / import / print

在 `<vxe-toolbar>` 上直接加布尔属性启用内置按钮，**必须满足两个条件**：①表格设置对应配置对象（`custom` 配 `:custom-config="{}"`、`export` 配 `:export-config="{}"`、`import` 配 `:import-config="{}"`、`print` 配 `:print-config="{}"`；`refresh` 无需表格配置）；②`onMounted` 中 `$table.connect($toolbar)` 关联表格（类型 `VxeTableInstance`、`VxeToolbarInstance`）。

```vue
<template>
  <div>
    <vxe-toolbar ref="toolbarRef" custom export import print></vxe-toolbar>
    <vxe-table
      id="table_toolbar_demo"
      ref="tableRef"
      :custom-config="{}"
      :export-config="{}"
      :import-config="{}"
      :print-config="{}"
      :data="tableData"
    >
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="sex" title="性别"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { onMounted, ref } from 'vue'
import type { VxeToolbarInstance, VxeTableInstance } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  sex: string
}

const toolbarRef = ref<VxeToolbarInstance>()
const tableRef = ref<VxeTableInstance>()

const tableData = ref<RowVO[]>([
  { id: 10001, name: '张三1', sex: '男' },
  { id: 10002, name: '李四2', sex: '女' }
])

onMounted(() => {
  const $table = tableRef.value
  const $toolbar = toolbarRef.value
  if ($table && $toolbar) {
    $table.connect($toolbar)
  }
})
</script>
```

各内置按钮的参数配置项（图标、触发方式等）通过 `*-options` 设置：`refresh-options`、`custom-options`（`trigger`/`immediate`/`showFooter`/`allowFixed`/`confirmButtonText`/`resetButtonText`/`icon`）、`export-options.icon`、`import-options.icon`、`print-options.icon`、`custom-options.icon`，图标一律 `vxe-icon-*`。默认继承 `VxeUI.setConfig({ toolbar: { ... } })` 的全局配置。

### 4. 自定义刷新方法 refresh-options

`refresh` 按钮默认触发 `reload`（重置并查询），可用 `refresh-options` 自定义：`queryMethod`/`query`（查询方法，返回 Promise）、`code`（`query` 仅查询 / `reload` 重置并查询，默认 `reload`）、`icon`、`iconLoading`（类型 `VxeToolbarPropTypes.RefreshOptions`）。

```vue
<template>
  <div>
    <vxe-toolbar ref="toolbarRef" refresh :refresh-options="refreshOptions"></vxe-toolbar>
    <vxe-table ref="tableRef" :loading="loading" :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { onMounted, reactive, ref } from 'vue'
import type { VxeToolbarInstance, VxeTableInstance, VxeToolbarPropTypes } from 'vxe-table'

interface RowVO {
  id: number
  name: string
}

const toolbarRef = ref<VxeToolbarInstance>()
const tableRef = ref<VxeTableInstance>()
const loading = ref(false)
const tableData = ref<RowVO[]>([])

// 模拟后端接口
const queryMethod = () => {
  loading.value = true
  return new Promise<void>(resolve => {
    setTimeout(() => {
      tableData.value = [
        { id: 10001, name: '张三1 ' + Date.now() },
        { id: 10002, name: '李四2 ' + Date.now() }
      ]
      loading.value = false
      resolve()
    }, 300)
  })
}

const refreshOptions = reactive<VxeToolbarPropTypes.RefreshOptions>({
  queryMethod
})

queryMethod()

onMounted(() => {
  const $table = tableRef.value
  const $toolbar = toolbarRef.value
  if ($table && $toolbar) {
    $table.connect($toolbar)
  }
})
</script>
```

### 5. 内置 code 按钮

除布尔属性外，也可在 `buttons`/`tools` 数组里配置内置 `code` 项触发对应功能：`refresh`（刷新）、`custom`（个性化列）、`export`（导出）、`open_export`（高级导出）、`import`（导入）、`open_import`（高级导入）、`print`（打印）。同样需要表格关联（`connect`）与对应配置。

```ts
const toolbarButtons = ref<VxeToolbarPropTypes.Buttons>([
  { name: '导出', code: 'export', status: 'primary' },
  { name: '高级导出', code: 'open_export', status: 'primary' },
  { name: '打印', code: 'print', status: 'info' }
])
```

### 6. 插槽自定义

用插槽完全自定义或局部插入工具栏内容：`#buttons`（左侧按钮区）、`#tools`（右侧工具区）、`#buttonPrefix`/`#buttonSuffix`（左侧按钮区前/后缀）、`#toolPrefix`/`#toolSuffix`（右侧工具区前/后缀）。插槽作用域为 `{ buttons }` / `{ tools }`。

```vue
<template>
  <div>
    <vxe-toolbar>
      <template #buttonPrefix>
        <vxe-button status="error">前缀按钮</vxe-button>
      </template>

      <template #buttons>
        <vxe-button status="primary">按钮1</vxe-button>
        <vxe-button status="primary">按钮2</vxe-button>
      </template>

      <template #toolSuffix>
        <vxe-button status="error">后缀按钮</vxe-button>
      </template>
    </vxe-toolbar>
    <vxe-table :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

interface RowVO {
  id: number
  name: string
}

const tableData = ref<RowVO[]>([
  { id: 10001, name: '张三1' },
  { id: 10002, name: '李四2' }
])
</script>
```

## 扩展插件（官方）

官方扩展插件示例取自官方文档仓库 `other4`，按目标组件归集；每个插件先给出安装要点，再按官方导航分组给出场景示例。示例一律照抄官方编译产物（TS 版），不重写语法。

### 使用第三方 iconfont 图标（other-iconfont）

#### Font class

**toolbar**

支持使用任意第三方字体图标，例如 iconfont ，在官网创建图标后，引入对应的 Font class 的 css 文件。

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions">
      <template #name_edit="{ row }">
        <vxe-input v-model="row.name"></vxe-input>
      </template>
      <template #nickname_edit="{ row }">
        <vxe-input v-model="row.nickname"></vxe-input>
      </template>
      <template #role_edit="{ row }">
        <vxe-input v-model="row.role"></vxe-input>
      </template>
      <template #address_edit="{ row }">
        <vxe-input v-model="row.address"></vxe-input>
      </template>
    </vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  nickname: string
  role: string
  sex: string
  age: number
  address: string
}

// 模拟后台接口
const fetchApi = (currentPage: number, pageSize: number) => {
  return new Promise(resolve => {
    setTimeout(() => {
      const list = [
        { id: 10001, name: '无线蓝牙耳机', nickname: 'SKU-10001', role: '数码', sex: '线上', age: 28, address: '广东深圳' },
        { id: 10002, name: '机械键盘', nickname: 'SKU-10002', role: '服饰', sex: '线下', age: 22, address: '广东广州' },
        { id: 10003, name: '4K 显示器', nickname: 'SKU-10003', role: '食品', sex: '线上', age: 32, address: '上海' },
        { id: 10004, name: '智能手表', nickname: 'SKU-10004', role: '家居', sex: '线下', age: 23, address: '广东深圳' },
        { id: 10005, name: '便携音箱', nickname: 'SKU-10005', role: '数码', sex: '线下', age: 30, address: '上海' },
        { id: 10006, name: '移动电源', nickname: 'SKU-10006', role: '家居', sex: '线下', age: 21, address: '广东深圳' },
        { id: 10007, name: '车载支架', nickname: 'SKU-10007', role: '服饰', sex: '线上', age: 29, address: '浙江杭州' },
        { id: 10008, name: '智能台灯', nickname: 'SKU-10008', role: '数码', sex: '线上', age: 35, address: '广东深圳' },
        { id: 10009, name: '空气净化器', nickname: 'SKU-10009', role: '数码', sex: '线上', age: 35, address: '广东深圳' },
        { id: 100010, name: '扫地机器人', nickname: 'SKU-100010', role: '数码', sex: '线上', age: 35, address: '广东广州' },
        { id: 100011, name: '电动牙刷', nickname: 'SKU-100011', role: '服饰', sex: '线下', age: 26, address: '浙江杭州' },
        { id: 100012, name: '加湿器', nickname: 'SKU-100012', role: '数码', sex: '线上', age: 34, address: '广东广州' },
        { id: 100013, name: '蓝牙音箱', nickname: 'SKU-100013', role: '服饰', sex: '线下', age: 22, address: '广东深圳' }
      ]
      resolve({
        page: {
          total: list.length
        },
        result: list.slice((currentPage - 1) * pageSize, currentPage * pageSize)
      })
    }, 100)
  })
}

// 模拟后台接口
const delApi = (removeRecords: RowVO[]) => {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve({
        result: [],
        msg: `delete，${removeRecords.length}条`
      })
    }, 100)
  })
}

// 模拟后台接口
const saveApi = (insertRecords: RowVO[]) => {
  return new Promise(resolve => {
    setTimeout(() => {
      resolve({
        result: [],
        msg: `success, ${insertRecords.length}条`
      })
    }, 100)
  })
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  keepSource: true,
  height: 500,
  printConfig: {},
  importConfig: {},
  exportConfig: {},
  columnConfig: {
    resizable: true
  },
  pagerConfig: {
    enabled: true,
    pageSize: 15
  },
  editConfig: {
    trigger: 'click',
    mode: 'row',
    showStatus: true
  },
  toolbarConfig: {
    refresh: true,
    refreshOptions: {
      icon: 'mytesticonfont mytest-search',
      iconLoading: 'mytesticonfont mytest-closure roll'
    },
    import: true,
    importOptions: {
      icon: 'mytesticonfont mytest-assets'
    },
    export: true,
    exportOptions: {
      icon: 'mytesticonfont mytest-link'
    },
    print: true,
    printOptions: {
      icon: 'mytesticonfont mytest-ransmission'
    },
    zoom: true,
    zoomOptions: {
      iconIn: 'mytesticonfont mytest-switch',
      iconOut: 'mytesticonfont mytest-closure'
    },
    custom: true,
    customOptions: {
      icon: 'mytesticonfont mytest-Telephone'
    }
  },
  proxyConfig: {
    response: {
      result: 'result',
      total: 'page.total'
    },
    ajax: {
      // 接收 Promise
      query: ({ page }) => {
        return fetchApi(page.currentPage, page.pageSize)
      },
      // body 对象： { removeRecords }
      delete: ({ body }) => {
        return delApi(body.removeRecords)
      },
      // body 对象： { insertRecords, updateRecords, removeRecords, pendingRecords }
      save: ({ body }) => {
        return saveApi(body.insertRecords)
      }
    }
  },
  columns: [
    { type: 'checkbox', width: 50 },
    { type: 'seq', width: 70 },
    { field: 'name', title: '商品名称', editRender: { autofocus: '.vxe-input--inner' }, slots: { edit: 'name_edit' } },
    { field: 'nickname', title: '商品编码', editRender: {}, slots: { edit: 'nickname_edit' } },
    { field: 'role', title: '商品分类', editRender: {}, slots: { edit: 'role_edit' } },
    { field: 'address', title: '发货地', showOverflow: true, editRender: {}, slots: { edit: 'address_edit' } }
  ]
})
</script>
```

## API

### vxe-toolbar Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| loading | boolean | false |  |  | 是否加载中 |  |
| class-name | string \| (({}) => string) |  |  | 4.0.7 | 给工具栏 className |  |
| import | boolean | false |  |  | 导入按钮配置（需要设置 "import-config"） |  |
| import-options | object | 默认继承 setConfig.toolbar.importOptions |  | 4.13.41 | 导入参数配置项 |  |
| import-options.icon | string |  |  |  | 自定义图标 |  |
| export | boolean | false |  |  | 导出按钮配置（需要设置 "export-config"） |  |
| export-options | object | 默认继承 setConfig.toolbar.exportOptions |  | 4.13.41 | 导出参数配置项 |  |
| export-options.icon | string |  |  |  | 自定义图标 |  |
| print | boolean | false |  |  | 打印按钮配置 |  |
| print-options | object | 默认继承 setConfig.toolbar.printOptions |  | 4.13.41 | 打印参数配置项 |  |
| print-options.icon | string |  |  |  | 自定义图标 |  |
| refresh | boolean | false |  |  | 刷新按钮配置 |  |
| refresh-options | object | 默认继承 setConfig.toolbar.refreshOptions |  | 4.13.41 | 刷新参数配置项 |  |
| refresh-options.queryMethod | () => Promise<any> |  |  | 4.3.1 | 查询的方法 |  |
| refresh-options.query | () => Promise<any> |  |  |  | 已废弃，请使用 queryMethod | ❌ 已废弃 |
| refresh-options.code | string | reload | query,reload | 4.3.1 | 刷新方式，query仅查询，reload重置并查询 |  |
| refresh-options.icon | string |  |  |  | 自定义图标 |  |
| refresh-options.iconLoading | string |  |  |  | 自定义加载中图标 |  |
| custom | boolean | false |  |  | 个性化列配置 |  |
| custom-options | object | 默认继承 setConfig.toolbar.customOptions |  | 4.13.41 | 个性化列参数配置项 |  |
| custom-options.trigger | string | click | manual,click,hover |  | 触发方式 |  |
| custom-options.immediate | boolean | false |  |  | 是否实时同步操作 |  |
| custom-options.isFooter | boolean | true |  |  | 已废弃，请使用 showFooter | ❌ 已废弃 |
| custom-options.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |  |
| custom-options.icon | string |  |  |  | 自定义图标 |  |
| custom-options.allowFixed | boolean | true |  | 4.5.0 | 是否允许自定义冻结列 |  |
| custom-options.confirmButtonText | string | 确定 |  | 4.5.0 | 确定按钮的文本内容 |  |
| custom-options.resetButtonText | string | 重置 |  | 4.5.0 | 重置按钮的文本内容 |  |
| buttons | any[] | 默认继承 setConfig.toolbar.buttons |  |  | 左侧按钮列表 |  |
| buttons[].content | string |  |  |  |  |  |
| buttons[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| buttons[].title | string |  |  |  |  |  |
| buttons[].type | string |  | submit,reset |  |  |  |
| buttons[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| buttons[].name | string \| number |  |  |  | 按钮名称（支持开启国际化） |  |
| buttons[].icon | string |  |  |  |  |  |
| buttons[].iconRender |  |  |  | 4.7.4 |  |  |
| buttons[].iconRender.name | string |  |  |  |  |  |
| buttons[].iconRender.props |  |  |  |  |  |  |
| buttons[].iconRender.events |  |  |  |  |  |  |
| buttons[].prefixIcon | string |  |  | 4.6.42 |  |  |
| buttons[].prefixRender |  |  |  | 4.7.4 |  |  |
| buttons[].prefixRender.name | string |  |  |  |  |  |
| buttons[].prefixRender.props |  |  |  |  |  |  |
| buttons[].prefixRender.events |  |  |  |  |  |  |
| buttons[].prefixTooltip |  |  |  | 4.9.16 |  |  |
| buttons[].prefixTooltip.icon | string |  |  |  |  |  |
| buttons[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| buttons[].prefixTooltip.content | string |  |  |  |  |  |
| buttons[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| buttons[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| buttons[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| buttons[].suffixIcon | string |  |  | 4.6.42 |  |  |
| buttons[].suffixRender |  |  |  | 4.7.4 |  |  |
| buttons[].suffixRender.name | string |  |  |  |  |  |
| buttons[].suffixRender.props |  |  |  |  |  |  |
| buttons[].suffixRender.events |  |  |  |  |  |  |
| buttons[].suffixTooltip |  |  |  | 4.9.16 |  |  |
| buttons[].suffixTooltip.icon | string |  |  |  |  |  |
| buttons[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| buttons[].suffixTooltip.content | string |  |  |  |  |  |
| buttons[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| buttons[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| buttons[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| buttons[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| buttons[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| buttons[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| buttons[].disabled | boolean | false |  |  |  |  |
| buttons[].permissionCode | string |  |  | 4.0.40 |  |  |
| buttons[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 |  |  |
| buttons[].routerLink | {name,query,params} |  |  | 4.0.89 |  |  |
| buttons[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| buttons[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| buttons[].loading | boolean | false |  |  |  |  |
| buttons[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| buttons[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| buttons[].trigger | string | hover | manual,hover,click | 4.0.79 | 触发方式 |  |
| buttons[].zIndex | number |  |  | 4.9.21 |  | ⚠️不建议使用 |
| buttons[].popupConfig |  |  |  | 4.12.0 |  |  |
| buttons[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| buttons[].popupConfig.zIndex | number, string |  |  |  |  |  |
| buttons[].popupConfig.transfer | boolean |  |  |  |  |  |
| buttons[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 |  |  |
| buttons[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| buttons[].showDropdownIcon | boolean | true |  | 4.11.31 |  |  |
| buttons[].dropdownOpenIcon | string |  |  | 4.18.3 |  |  |
| buttons[].dropdownCloseIcon | string |  |  | 4.18.3 |  |  |
| buttons[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| buttons[].code | string |  |  |  | 指令编码 |  |
| buttons[].code.print | string |  |  | 4.13.41 | 打印 |  |
| buttons[].code.custom | string |  |  | 4.13.41 | 个性化列 |  |
| buttons[].code.export | string |  |  | 4.13.41 | 导出 |  |
| buttons[].code.open_export | string |  |  | 4.13.41 | 高级导出 |  |
| buttons[].code.import | string |  |  | 4.13.41 | 导入 |  |
| buttons[].code.open_import | string |  |  | 4.13.41 | 高级导入 |  |
| buttons[].code.refresh | string |  |  | 4.13.41 | 刷新 |  |
| buttons[].dropdowns | any[] |  |  |  | 下拉按钮列表 |  |
| buttons[].dropdowns[].name | string |  |  |  | 按钮名称（支持开启国际化） |  |
| buttons[].dropdowns[].code | string |  |  |  | 指令编码 |  |
| tools | any[] | 默认继承 setConfig.toolbar.tools |  | 4.0.7 | 右侧工具列表 |  |
| tools[].content | string |  |  |  |  |  |
| tools[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| tools[].title | string |  |  |  |  |  |
| tools[].type | string |  | submit,reset |  |  |  |
| tools[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| tools[].name | string \| number |  |  |  | 按钮名称（支持开启国际化） |  |
| tools[].icon | string |  |  |  |  |  |
| tools[].iconRender |  |  |  | 4.7.4 |  |  |
| tools[].iconRender.name | string |  |  |  |  |  |
| tools[].iconRender.props |  |  |  |  |  |  |
| tools[].iconRender.events |  |  |  |  |  |  |
| tools[].prefixIcon | string |  |  | 4.6.42 |  |  |
| tools[].prefixRender |  |  |  | 4.7.4 |  |  |
| tools[].prefixRender.name | string |  |  |  |  |  |
| tools[].prefixRender.props |  |  |  |  |  |  |
| tools[].prefixRender.events |  |  |  |  |  |  |
| tools[].prefixTooltip |  |  |  | 4.9.16 |  |  |
| tools[].prefixTooltip.icon | string |  |  |  |  |  |
| tools[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| tools[].prefixTooltip.content | string |  |  |  |  |  |
| tools[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| tools[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| tools[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| tools[].suffixIcon | string |  |  | 4.6.42 |  |  |
| tools[].suffixRender |  |  |  | 4.7.4 |  |  |
| tools[].suffixRender.name | string |  |  |  |  |  |
| tools[].suffixRender.props |  |  |  |  |  |  |
| tools[].suffixRender.events |  |  |  |  |  |  |
| tools[].suffixTooltip |  |  |  | 4.9.16 |  |  |
| tools[].suffixTooltip.icon | string |  |  |  |  |  |
| tools[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| tools[].suffixTooltip.content | string |  |  |  |  |  |
| tools[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| tools[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| tools[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| tools[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| tools[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| tools[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| tools[].disabled | boolean | false |  |  |  |  |
| tools[].permissionCode | string |  |  | 4.0.40 |  |  |
| tools[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 |  |  |
| tools[].routerLink | {name,query,params} |  |  | 4.0.89 |  |  |
| tools[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| tools[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| tools[].loading | boolean | false |  |  |  |  |
| tools[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| tools[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| tools[].trigger | string | hover | manual,hover,click | 4.0.79 | 触发方式 |  |
| tools[].zIndex | number |  |  | 4.9.21 |  | ⚠️不建议使用 |
| tools[].popupConfig |  |  |  | 4.12.0 |  |  |
| tools[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| tools[].popupConfig.zIndex | number, string |  |  |  |  |  |
| tools[].popupConfig.transfer | boolean |  |  |  |  |  |
| tools[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 |  |  |
| tools[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| tools[].showDropdownIcon | boolean | true |  | 4.11.31 |  |  |
| tools[].dropdownOpenIcon | string |  |  | 4.18.3 |  |  |
| tools[].dropdownCloseIcon | string |  |  | 4.18.3 |  |  |
| tools[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| tools[].code | string |  |  |  | 指令编码 |  |
| tools[].code.print | string |  |  | 4.13.41 | 打印 |  |
| tools[].code.custom | string |  |  | 4.13.41 | 个性化列 |  |
| tools[].code.export | string |  |  | 4.13.41 | 导出 |  |
| tools[].code.open_export | string |  |  | 4.13.41 | 高级导出 |  |
| tools[].code.import | string |  |  | 4.13.41 | 导入 |  |
| tools[].code.open_import | string |  |  | 4.13.41 | 高级导入 |  |
| tools[].code.refresh | string |  |  | 4.13.41 | 刷新 |  |
| tools[].dropdowns | any[] |  |  |  | 下拉按钮列表 |  |
| tools[].dropdowns[].name | string |  |  |  | 按钮名称（支持开启国际化） |  |
| tools[].dropdowns[].code | string |  |  |  | 指令编码 |  |

### vxe-toolbar Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| buttons |  | {} |  |  | 按钮列表 |
| button-prefix |  | { buttons } |  | 4.10.0 | 自定义左侧按钮列表前缀插槽模板 |
| button-suffix |  | { buttons } |  | 4.10.0 | 自定义左侧按钮列表后缀插槽模板 |
| tools |  | {} |  |  | 右侧工具列表 |
| tool-prefix |  | { tools } |  | 4.10.0 | 自定义右侧工具列表前缀插槽模板 |
| tool-suffix |  | { tools } |  | 4.10.0 | 自定义右侧工具列表后缀插槽模板 |

### vxe-toolbar Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| button-click |  | { code, button, $event} |  |  | 只对 buttons 配置时有效，当左侧按钮被点击时会后触发该事件 |
| tool-click |  | { code, tool, $event} |  | 4.0.7 | 只对 tools 配置时有效，当右侧工具被点击时会后触发该事件 |
