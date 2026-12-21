# vxe-table v4.x 实战指南：从安装到完整的管理后台表格（代码全部可直接复制粘贴运行）

> 适用环境：**Vue 3** + **vxe-table 4.x**（配套 `vxe-pc-ui`）。
> 本文所有 API 与示例均基于参考版本核对：`vxe-pc-ui ~4.21.31`、`vxe-table ~4.24.17`、`vue 3.5.16`、`xe-utils ^4.4.1`。4.x 系列向下兼容，任意 4.x 版本均可使用本文代码。
> 如果你的项目是 Vue 2 / vxe-pc-ui 3.x，请改用 vxe-ui-v3 版本的语法，**禁止两版混写**。

---

## 目录

1. [安装与注册](#1-安装与注册)
2. [vxe-table 与 vxe-grid：先选对组件](#2-vxe-table-与-vxe-grid先选对组件)
3. [vxe-table 最小示例（模板式写法）](#3-vxe-table-最小示例模板式写法)
4. [vxe-grid 核心配置逐项详解](#4-vxe-grid-核心配置逐项详解)
5. [完整示例：管理后台用户表格（单文件，复制粘贴即可运行）](#5-完整示例管理后台用户表格单文件复制粘贴即可运行)
6. [常用方法与事件速查](#6-常用方法与事件速查)
7. [常见误区清单](#7-常见误区清单)

---

## 1. 安装与注册

### 1.1 npm 安装

```shell
npm install vxe-pc-ui vxe-table
```

`package.json` 官方建议用 `~` 锁定次版本（4.x 虽向下兼容，`~` 更易管理）：

```json
{
  "vxe-pc-ui": "~4.21.31",
  "vxe-table": "~4.24.17",
  "vue": "3.5.16",
  "xe-utils": "^4.4.1"
}
```

### 1.2 全局注册（main.ts，直接复制粘贴）

```javascript
import { createApp } from 'vue'
import App from './App.vue'
import VxeUIBase from 'vxe-pc-ui'
import 'vxe-pc-ui/es/style.css'
import VxeUITable from 'vxe-table'
import 'vxe-table/es/style.css'

createApp(App).use(VxeUIBase).use(VxeUITable).mount('#app')
```

只用表格时，不需要注册其他 vxe 组件库。可以打印版本号确认安装结果：

```javascript
import { VxeUI } from 'vxe-table'
console.log(`UI=${VxeUI.uiVersion} Table=${VxeUI.tableVersion}`)
```

### 1.3 按需引入（vite + vite-plugin-lazy-import / webpack + babel-plugin-import）

按需加载不带语言包和主题，需要手动导入：

```javascript
import { VxeUI, VxeButton } from 'vxe-pc-ui'
import { VxeTable, VxeColumn } from 'vxe-table'
import 'vxe-pc-ui/styles/cssvar.scss'
import 'vxe-table/styles/cssvar.scss'
import zhCN from 'vxe-pc-ui/lib/language/zh-CN'

VxeUI.setI18n('zh-CN', zhCN)
VxeUI.setLanguage('zh-CN')
```

注意两点：

- 按需引入时，grid 的**表单、工具栏、分页、导入、导出、打印**功能需要分别导入 `vxe-form`、`vxe-toolbar`、`vxe-pager` 等组件。
- 配置式（未在模板显性导入）的组件需逐个 `VxeUI.component(VxeXxx)` 注册；模板式已显性导入的无需注册。

### 1.4 CDN 快速体验（单个 HTML 文件，复制粘贴即可跑）

模板一律 kebab-case，CSS 文件名是 `style.mini.css`，务必锁定版本号：

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/vxe-pc-ui@4.21.31/lib/style.mini.css">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/vxe-table@4.24.17/lib/style.mini.css">
  <script src="https://cdn.jsdelivr.net/npm/vue@3.5.16/dist/vue.global.prod.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/xe-utils/lib/index.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/vxe-pc-ui@4.21.31/lib/index.umd.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/vxe-table@4.24.17/lib/index.umd.min.js"></script>
</head>
<body>
  <div id="app">
    <vxe-grid v-bind="gridOptions"></vxe-grid>
  </div>
  <script>
    const { createApp, reactive } = Vue
    const gridOptions = reactive({
      border: true,
      height: 300,
      columns: [
        { type: 'seq', width: 70 },
        { field: 'name', title: '姓名' },
        { field: 'sex', title: '性别' },
        { field: 'age', title: '年龄' }
      ],
      data: [
        { id: 10001, name: '张三1', sex: '男', age: 28 },
        { id: 10002, name: '李四2', sex: '女', age: 22 },
        { id: 10003, name: '王五3', sex: '男', age: 32 }
      ]
    })
    createApp({ setup () { return { gridOptions } } })
      .use(VxeUIBase).use(VxeUITable).mount('#app')
  </script>
</body>
</html>
```

UMD 全局对象为 `VxeUIBase`（vxe-pc-ui）、`VxeUITable`（vxe-table）。不建议将不受信任的第三方 CDN 用于正式环境。

---

## 2. vxe-table 与 vxe-grid：先选对组件

| | vxe-table | vxe-grid |
| --- | --- | --- |
| 写法 | 模板式：`<vxe-table>` + `<vxe-column>` 标签 | 配置式：一个 `gridOptions` 对象 + `<vxe-grid v-bind="gridOptions">` |
| 适合 | 纯展示简单表格、需要细粒度列插槽 | 管理后台：表单 + 工具栏 + 分页 + 代理 + 导出集成 |
| 列定义 | `<vxe-column>` 标签 | `columns` 数组（不是标签） |

关键认知：

- **vxe-grid 是配置式表格**：表格、表单、工具栏、分页、导出、导入、打印全部通过一个 `gridOptions` 响应式对象配置。
- **vxe-table 的全部能力对 grid 同样适用**：列类型、树结构、展开行、合并单元格、行分组、拖拽、虚拟滚动、右键菜单、编辑、校验等，配置项为 camelCase，写在 `gridOptions` 里。
- `columns` 与 `data` 都是双向同步的，直接修改 `gridOptions.columns` / `gridOptions.data` 即可刷新。
- **类型一律从 `vxe-table` 导入**：`VxeGridProps`、`VxeGridListeners`、`VxeGridInstance`、`VxeGridPropTypes`、`VxeTablePropTypes`。不要从 `vxe-pc-ui` 导入表格类型。

---

## 3. vxe-table 最小示例（模板式写法）

直接复制粘贴到任意 Vue 3 + vxe-table 4.x 项目即可运行：

```vue
<template>
  <div>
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

interface RowVO {
  id: number
  name: string
  sex: string
  age: number
}

const tableData = ref<RowVO[]>([
  { id: 10001, name: '张三1', sex: '男', age: 28 },
  { id: 10002, name: '李四2', sex: '女', age: 22 },
  { id: 10003, name: '王五3', sex: '男', age: 32 }
])
</script>
```

要点：

- 模板命名一律 **kebab-case**（`<vxe-column>`、`show-overflow`）；SFC 中 camelCase 也有效，CDN 场景必须 kebab-case。
- 数据源通过 `data` 设置；`type="seq"` 是内置序号列。
- v4 用 `<script lang="ts" setup>` + Composition API，禁止 `Vue.extend`、Options API 等 v3 语法。

---

## 4. vxe-grid 核心配置逐项详解

以下每个小节都是一段独立可运行的代码。

### 4.1 最小示例

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
  sex: string
  age: number
  address: string
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 400,
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名' },
    { field: 'sex', title: '性别' },
    { field: 'age', title: '年龄' }
  ],
  data: [
    { id: 10001, name: '张三1', role: '开发工程师', sex: '男', age: 28, address: '上海市浦东新区' },
    { id: 10002, name: '李四2', role: '测试工程师', sex: '女', age: 22, address: '广州市天河区' },
    { id: 10003, name: '王五3', role: '产品经理', sex: '男', age: 32, address: '上海市浦东新区' },
    { id: 10004, name: '赵六4', role: '设计师', sex: '女', age: 24, address: '上海市浦东新区' }
  ]
})
</script>
```

### 4.2 列配置 columns

常用列属性（均为 camelCase，写在 `columns` 数组里）：

```javascript
columns: [
  { type: 'checkbox', width: 50 },            // 复选框列
  { type: 'seq', width: 70 },                 // 序号列
  { field: 'name', title: '姓名', minWidth: 160 },  // 普通列，minWidth 弹性宽度
  { field: 'address', title: '地址', showOverflow: true },  // 溢出省略
  { field: 'createDate', title: '创建时间', visible: false } // 初始隐藏，配合列个性化显示
]
```

- `width` 固定宽度，`minWidth` 最小弹性宽度；
- `showOverflow: true` 让超长内容单行省略（配合 tooltip 展示）；
- `visible: false` 隐藏列，可用工具栏列个性化功能重新显示；
- 列配置数组支持 `columnConfig: { resizable: true }` 开启拖拽调整列宽。

### 4.3 排序 sortConfig

列上加 `sortable: true`，`sortConfig.multiple` 控制多字段排序：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions" v-on="gridEvents"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps, VxeGridListeners } from 'vxe-table'

interface RowVO {
  name: string
  role: string
  num: number
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 300,
  sortConfig: {
    multiple: true
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名', sortable: true },
    { field: 'role', title: '岗位', sortable: true },
    { field: 'num', title: '数量', sortable: true }
  ],
  data: [
    { name: '小红', role: '前端', num: 7 },
    { name: '老王', role: '后端', num: 6 },
    { name: '小明', role: '前端', num: 2 }
  ]
})

const gridEvents: VxeGridListeners<RowVO> = {
  sortChange ({ sortList }) {
    console.info(sortList.map((item) => `${item.field},${item.order}`).join('; '))
  }
}
</script>
```

服务端排序需同时满足三个条件：`proxyConfig.sort: true`、`sortConfig.remote: true`、代理接口存在，缺一不可。

### 4.4 筛选 filterConfig

列上配置 `filters` 选项数组，`filterMultiple: false` 变为单选筛选：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  sex: string
  age: number
  address: string
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 400,
  columns: [
    { field: 'id', title: 'ID' },
    {
      field: 'name',
      title: '姓名',
      filters: [
        { label: '张三1', value: '张三1' },
        { label: '李四2', value: '李四2' },
        { label: '王五3', value: '王五3' }
      ]
    },
    {
      field: 'sex',
      title: '性别',
      filterMultiple: false,
      filters: [
        { label: '男', value: '男' },
        { label: '女', value: '女' }
      ]
    }
  ],
  data: [
    { id: 10001, name: '张三1', sex: '女', age: 28, address: '上海市浦东新区' },
    { id: 10002, name: '李四2', sex: '男', age: 22, address: '广州市天河区' },
    { id: 10003, name: '王五3', sex: '男', age: 32, address: '上海市浦东新区' }
  ]
})
</script>
```

### 4.5 编辑 editConfig

`rowConfig.keyField` 指定行主键，`editConfig` 开启编辑，列上加 `editRender`：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  sex: string
  age: number
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  showOverflow: true,
  rowConfig: {
    keyField: 'id'
  },
  editConfig: {
    trigger: 'click',
    mode: 'cell'
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名', editRender: { name: 'input' } },
    { field: 'sex', title: '性别', editRender: { name: 'input' } },
    { field: 'age', title: '年龄', editRender: { name: 'input' } }
  ],
  data: [
    { id: 10001, name: '张三1', sex: '男', age: 28 },
    { id: 10002, name: '李四2', sex: '女', age: 22 }
  ]
})
</script>
```

- `trigger: 'click'` 单击进入编辑（也有 `'dblclick'` 双击、`'menu'` 等）；
- `mode: 'cell'` 单单元格编辑（`'row'` 为整行编辑）；
- `editRender: { name: 'input' }` 使用内置输入框渲染器；
- 配合 `keep-source` 可用 `getUpdateRecords()` / `getInsertRecords()` 拿到增改数据做批量保存。

### 4.6 工具栏 toolbarConfig

左侧 `buttons`、右侧 `tools`，内置 `refresh` 无需表格配置即可启用：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions" v-on="gridEvents"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps, VxeGridListeners } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 400,
  toolbarConfig: {
    refresh: true,
    buttons: [
      { name: '新增', code: 'myAdd', icon: 'vxe-icon-add', status: 'primary' },
      { name: '删除', code: 'myDel', status: 'error' },
      { name: '保存', code: 'mySave', status: 'success' }
    ],
    tools: [
      { name: '列设置', code: 'mySetting', status: 'info' }
    ]
  },
  columns: [
    { type: 'checkbox', width: 50 },
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名' },
    { field: 'role', title: '岗位' }
  ],
  data: [
    { id: 10001, name: '张三1', role: '开发工程师' },
    { id: 10002, name: '李四2', role: '测试工程师' }
  ]
})

const gridEvents: VxeGridListeners = {
  toolbarButtonClick (params) {
    console.log(params.code)
  }
}
</script>
```

注意：

- 图标用 `vxe-icon-*` 前缀类名；`status` 取值 `primary/success/info/warning/error`（**危险语义用 `error`，不是 `danger`**）。
- 内置功能 code 区分大小写与语义：`export`（直接导出）与 `open_export`（打开导出参数面板）、`import`/`open_import`、`print`/`open_print` 成对出现；启用 `export` 按钮需表格配置 `exportConfig: {}`，`import`/`print` 同理。
- 右侧 `tools` 的点击事件是 `toolbarToolClick`，左侧 `buttons` 是 `toolbarButtonClick`。

### 4.7 分页 pagerConfig + 数据代理 proxyConfig

`pagerConfig` 开启分页，`proxyConfig.ajax.query` 接入数据源，代理自动处理翻页请求：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
  age: number
}

const allList = Array.from({ length: 42 }, (_, i) => ({
  id: 10001 + i,
  name: `用户${i + 1}`,
  role: i % 2 === 0 ? '开发工程师' : '测试工程师',
  age: 20 + (i % 20)
}))

// 模拟后端接口：返回 { result: 当前页数据, page: { total: 总数 } }
const fetchApi = (currentPage: number, pageSize: number) => {
  return new Promise<{ result: RowVO[]; page: { total: number } }>(resolve => {
    setTimeout(() => {
      resolve({
        result: allList.slice((currentPage - 1) * pageSize, currentPage * pageSize),
        page: { total: allList.length }
      })
    }, 100)
  })
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 500,
  pagerConfig: {
    enabled: true,
    pageSize: 15
  },
  proxyConfig: {
    response: {
      result: 'result',
      total: 'page.total'
    },
    ajax: {
      query: ({ page }) => {
        return fetchApi(page.currentPage, page.pageSize)
      }
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名' },
    { field: 'role', title: '岗位' },
    { field: 'age', title: '年龄' }
  ]
})
</script>
```

要点：

- 配置 `proxyConfig` 后，表格挂载时自动执行一次查询，翻页时自动再次查询，**不需要手动调用加载方法**；
- `response` 把接口返回结构映射为 `result`（数据）与 `total`（总数），路径写法如 `'page.total'`；
- 不用代理时，也可以监听 `pageChange` 事件自己取数：`pageChange ({ pageSize, currentPage })`；
- 前端本地分页同样用 `pagerConfig`，只是 `query` 里对全量数据做 `slice`。

### 4.8 查询表单 formConfig

`formConfig.items` 渲染搜索表单，`itemRender.name` 用**组件名字符串**（PascalCase，如 `'VxeInput'`），不是标签名：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions" v-on="gridEvents"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps, VxeGridListeners } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 400,
  formConfig: {
    data: {
      name: '',
      role: ''
    },
    items: [
      { field: 'name', title: '姓名', span: 6, itemRender: { name: 'VxeInput' } },
      { field: 'role', title: '岗位', span: 6, itemRender: { name: 'VxeInput' } },
      {
        span: 6,
        itemRender: {
          name: 'VxeButtonGroup',
          options: [
            { type: 'submit', content: '搜索', status: 'primary' },
            { type: 'reset', content: '重置' }
          ]
        }
      }
    ]
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名' },
    { field: 'role', title: '岗位' }
  ],
  data: [
    { id: 10001, name: '张三1', role: '开发工程师' },
    { id: 10002, name: '李四2', role: '测试工程师' }
  ]
})

const gridEvents: VxeGridListeners = {
  formSubmit () {
    console.log('form submit')
  },
  formReset () {
    console.log('form reset')
  }
}
</script>
```

常用表单项渲染器名：`'VxeInput'`、`'VxeNumberInput'`、`'VxeDateRangePicker'`、`'VxeButtonGroup'` 等。按需加载时，表单功能需要导入 `vxe-form` 组件。

---

## 5. 完整示例：管理后台用户表格（单文件，复制粘贴即可运行）

把下面整个文件保存为 `UserGrid.vue`，在任何 Vue 3 + vxe-table 4.x 项目中引入即可运行。它组合了：查询表单、工具栏（刷新 + 自定义按钮）、分页、数据代理、列排序、单元格编辑，全部 API 均为本文已核对项。

```vue
<template>
  <div>
    <vxe-grid ref="gridRef" v-bind="gridOptions" v-on="gridEvents"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGridProps, VxeGridListeners, VxeGridInstance } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
  sex: string
  age: number
  address: string
}

const gridRef = ref<VxeGridInstance>()

const allList = Array.from({ length: 42 }, (_, i) => ({
  id: 10001 + i,
  name: `用户${i + 1}`,
  role: ['开发工程师', '测试工程师', '产品经理', '设计师'][i % 4],
  sex: i % 2 === 0 ? '男' : '女',
  age: 20 + (i % 20),
  address: ['上海市浦东新区', '广州市天河区', '深圳市南山区'][i % 3]
}))

// 模拟后端接口：返回 { result: 当前页数据, page: { total: 总数 } }
const fetchApi = (currentPage: number, pageSize: number) => {
  return new Promise<{ result: RowVO[]; page: { total: number } }>(resolve => {
    setTimeout(() => {
      resolve({
        result: allList.slice((currentPage - 1) * pageSize, currentPage * pageSize),
        page: { total: allList.length }
      })
    }, 100)
  })
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  showOverflow: true,
  height: 460,
  rowConfig: {
    keyField: 'id'
  },
  columnConfig: {
    resizable: true
  },
  formConfig: {
    data: {
      name: '',
      role: ''
    },
    items: [
      { field: 'name', title: '姓名', span: 6, itemRender: { name: 'VxeInput' } },
      { field: 'role', title: '岗位', span: 6, itemRender: { name: 'VxeInput' } },
      {
        span: 6,
        itemRender: {
          name: 'VxeButtonGroup',
          options: [
            { type: 'submit', content: '搜索', status: 'primary' },
            { type: 'reset', content: '重置' }
          ]
        }
      }
    ]
  },
  toolbarConfig: {
    refresh: true,
    buttons: [
      { name: '新增', code: 'add', icon: 'vxe-icon-add', status: 'primary' },
      { name: '批量删除', code: 'removeChecked', status: 'error' },
      { name: '保存', code: 'save', status: 'success' }
    ]
  },
  pagerConfig: {
    enabled: true,
    pageSize: 10
  },
  proxyConfig: {
    response: {
      result: 'result',
      total: 'page.total'
    },
    ajax: {
      query: ({ page }) => {
        return fetchApi(page.currentPage, page.pageSize)
      }
    }
  },
  editConfig: {
    trigger: 'click',
    mode: 'cell'
  },
  sortConfig: {
    multiple: true
  },
  columns: [
    { type: 'checkbox', width: 50, fixed: 'left' },
    { type: 'seq', width: 70, fixed: 'left' },
    { field: 'name', title: '姓名', sortable: true, editRender: { name: 'input' } },
    { field: 'role', title: '岗位', sortable: true, editRender: { name: 'input' } },
    { field: 'sex', title: '性别', editRender: { name: 'input' } },
    { field: 'age', title: '年龄', sortable: true, width: 100, editRender: { name: 'input' } },
    { field: 'address', title: '地址', showOverflow: true, editRender: { name: 'input' } }
  ]
})

const gridEvents: VxeGridListeners<RowVO> = {
  toolbarButtonClick (params) {
    if (params.code === 'add') {
      console.log('新增：这里调用你的新增接口或打开弹窗')
    } else if (params.code === 'removeChecked') {
      gridRef.value?.removeCheckboxRow()
    } else if (params.code === 'save') {
      const recordset = gridRef.value?.getRecordset()
      console.log('待提交数据：', recordset)
    }
  },
  formSubmit () {
    // 手动触发一次代理查询（也可以依赖表单与代理的联动）
    gridRef.value?.commitProxy('query')
  },
  formReset () {
    gridRef.value?.commitProxy('query')
  },
  sortChange ({ sortList }) {
    console.info(sortList.map((item) => `${item.field},${item.order}`).join('; '))
  }
}
</script>
```

运行效果：顶部搜索表单 + 工具栏（刷新/新增/批量删除/保存），表格支持多选、序号、排序、单击单元格编辑，底部分页由代理自动取数。

---

## 6. 常用方法与事件速查

### 6.1 表格实例方法（`ref<VxeGridInstance>()` / `ref<VxeTableInstance>()`）

| 方法 | 说明 |
| --- | --- |
| `loadData(data)` | 加载数据（重载、局部递增场景） |
| `reloadData(data)` | 加载数据并清除所有状态 |
| `updateData()` | 手动处理数据（手动改排序/筛选条件后重新处理） |
| `setRow(rows, record)` | 修改行数据 |
| `reloadRow(rows, record, field)` | 修改行数据并恢复到初始状态（编辑后取消编辑态） |
| `insert(records)` / `insertAt(records, target)` | 往表格插入临时数据（首行 / 指定位置，`-1` 为末尾） |
| `remove(rows)` | 删除指定行数据 |
| `removeCheckboxRow()` | 删除复选框选中的行数据 |
| `refreshColumn()` | 刷新列配置（动态改属性、显示/隐藏列） |
| `loadColumn(columns)` / `reloadColumn(columns)` | 加载/重载列配置 |
| `getColumnByField(field)` | 按字段名获取列 |
| `getRowById(rowid)` | 按行主键获取行（需 `rowConfig.keyField`） |
| `getRecordset()` | 获取数据集（插入、删除、更改的数据），增删改查表格很方便 |
| `getInsertRecords()` / `getUpdateRecords()` | 获取新增的临时数据 / 已修改的数据（`getUpdateRecords` 需 `keep-source`） |
| `commitProxy(code, ...args)` | 给数据代理提交指令，如 `commitProxy('query')` 手动触发查询、`commitProxy('save')` 保存 |

### 6.2 常用事件（`VxeGridListeners` / `VxeTableListeners`）

| 事件 | 回调参数要点 |
| --- | --- |
| `toolbarButtonClick` | `{ code, ... }`，左侧按钮点击 |
| `toolbarToolClick` | `{ code, ... }`，右侧工具点击 |
| `formSubmit` / `formReset` | 搜索表单提交 / 重置 |
| `pageChange` | `{ pageSize, currentPage }`，分页变化（不用代理时自己取数） |
| `sortChange` | `{ sortList }`，排序变化，`sortList` 项含 `field`、`order` |

---

## 7. 常见误区清单

| 误用 | 正确做法 |
| --- | --- |
| 危险按钮用 `status="danger"` | 用 `status="error"`（值域：`primary/success/info/warning/error`） |
| 模板写 camelCase 属性（CDN 场景） | 模板一律 kebab-case（`<vxe-column>`、`show-overflow`） |
| grid/table 类型从 `vxe-pc-ui` 导入 | table/grid/toolbar 类型从 `vxe-table` 导入 |
| `formConfig.items[].itemRender.name` 写标签名 | 写组件名字符串，PascalCase：`'VxeInput'`、`'VxeButtonGroup'` |
| 服务端排序只开 `proxyConfig.sort` | 还需 `sortConfig.remote: true` 且代理接口配合，三者缺一不可 |
| v3 语法（`Vue.extend`、Options API）写入 v4 | v4 用 `<script setup>` + Composition API |
| 版本号用 `^` 或 latest | 官方建议用 `~` 锁定次版本更可控 |
| 大数据量一次性渲染 | 用虚拟滚动/虚拟列表配置 |
| 按需引入后表格无工具栏/分页/表单 | 分别导入 `vxe-toolbar`、`vxe-pager`、`vxe-form` 组件 |
| 操作 DOM 绕过组件功能 | 只用组件提供的 Props/Methods/Events/Slots |

---

## 小结

- **选组件**：管理后台、需要表单/工具栏/分页/代理集成 → `vxe-grid`（配置式）；简单展示、细粒度插槽 → `vxe-table`（模板式）。
- **版本**：Vue 3 用 vxe-table 4.x + vxe-pc-ui 4.x，类型统一从 `vxe-table` 导入，模板一律 kebab-case。
- **数据流**：`proxyConfig.ajax.query` 接管查询与翻页，`response` 做字段映射；不用代理时监听 `pageChange` 自行加载。
- **交互**：排序靠列 `sortable` + `sortConfig`，筛选靠列 `filters`，编辑靠 `editConfig` + `editRender`，批量操作靠 `getRecordset()` / `removeCheckboxRow()` 等实例方法。

本文所有代码块均为完整可运行片段，直接复制粘贴到符合版本要求的项目即可使用。