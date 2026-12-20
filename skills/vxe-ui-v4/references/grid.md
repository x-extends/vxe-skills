---
name: vxe-grid
description: 基于 vxe-table 的 Vue 3 编写数据网格代码。当用户要求使用 vxe-grid 创建配置式数据网格，涉及表单集成（formConfig）、工具栏（toolbarConfig）、数据代理（proxyConfig）、分页（pagerConfig）、列个性化（customConfig）、导入导出打印（exportConfig/importConfig/printConfig）、无限加载、权限码等时使用。vxe-table 的列能力（排序/筛选/编辑/树/展开/虚拟滚动/右键菜单/合并单元格）对 grid 同样适用。不适用于纯展示简单表格或需要细粒度列插槽的场景（使用 vxe-table，见 table 文件）。
---

# vxe-grid 数据网格

命名约定与易混点：

- grid 是**配置式**表格：表格、表单、工具栏、分页、导出、导入、打印全部通过一个 `gridOptions` 响应式对象配置，`<vxe-grid v-bind="gridOptions">` 挂载。table 的全部功能（列类型、树结构、展开行、合并单元格、行分组、拖拽、虚拟滚动、右键菜单、编辑、校验等）都适用于 grid，配置项为 camelCase，写在 `gridOptions` 里。
- **类型从 `vxe-table` 导入**：`VxeGridProps`、`VxeGridListeners`、`VxeGridInstance`、`VxeGridPropTypes`、`VxeTablePropTypes`、`VxeWithRequired`、`VxeUI`（grid 场景下 `VxeUI` 也从 `vxe-table` 导入均可）。注意与 gantt（`vxe-gantt` 包）区分。
- `columns` 是列配置数组（不是 `<vxe-column>` 标签），类型 `VxeGridPropTypes.Columns`；`columns` 与 `data` 都是双向同步的，直接修改 `gridOptions.columns`/`gridOptions.data` 即可刷新。
- `formConfig.items[].itemRender.name` 用组件名字符串（`'VxeInput'`、`'VxeNumberInput'`、`'VxeDateRangePicker'`、`'VxeButtonGroup'` 等 PascalCase），不是标签名。
- 工具栏内置 code 区分大小写与语义：`export`（直接导出）与 `open_export`（打开导出参数面板）、`import`/`open_import`、`print`/`open_print` 成对出现。
- 服务端排序/筛选/表单代理的开关是 `proxyConfig.sort/filter/form: true`，同时要求对应的 `sortConfig.remote`/`filterConfig.remote` 为 `true`，三者缺一不可。
- 按需加载方式引入时，grid 的表单、工具栏、分页、导入、导出、打印功能需要分别导入 `vxe-form`、`vxe-toolbar`、`vxe-pager` 等组件。

## 最小示例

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

## 关键用法模式

### 1. 配置式结构与数据加载

- 最简用法直接传 `:columns` 与 `:data`；标准用法是 `reactive<VxeGridProps<RowVO>>({...})` + `v-bind`，所有配置集中在一个对象里，适合低代码平台纯 JSON 生成。
- `columns` 与 `data` 双向同步：修改 `gridOptions.columns` 更新列配置（增删列），修改 `gridOptions.data` 刷新数据；也可调用实例方法 `loadData`/`reloadData`。
- 数据量大时加 `rowConfig.useKey: true`、`columnConfig.useKey: true` 提升渲染性能；HTML 内容列用 `type: 'html'`（需确保内容可信，防 XSS）。
- 加载中状态：`gridOptions.loading = true/false`；空数据提示用 `emptyText` 或 `#empty` 插槽。

```vue
<template>
  <div>
    <vxe-button status="primary" @click="loadColumConfig">更新列配置</vxe-button>
    <vxe-button status="primary" @click="loadListEvent">更新数据</vxe-button>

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
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  loading: false,
  rowConfig: {
    useKey: true
  },
  columnConfig: {
    useKey: true
  },
  columns: [],
  data: []
})

const loadColumConfig = () => {
  // 模拟后台接口
  gridOptions.loading = true
  setTimeout(() => {
    gridOptions.columns = [
      { type: 'seq', width: 70 },
      { field: 'name', title: '姓名' },
      { field: 'role', title: '岗位' },
      { field: 'age', title: '年龄' }
    ]
    gridOptions.data = []
    gridOptions.loading = false
  }, 500)
}

const loadListEvent = () => {
  gridOptions.data = [
    { id: 10001, name: '张三1', role: '开发工程师', sex: '男', age: 28 },
    { id: 10002, name: '李四2', role: '测试工程师', sex: '女', age: 22 }
  ]
}

loadColumConfig()
</script>
```

### 2. 布局 layouts

`layouts` 是一维数组，任意调整各区域顺序，可选值：`'Top'`（表格顶部）、`'Form'`（表单）、`'Toolbar'`（工具栏）、`'Table'`（基础表格）、`'Bottom'`（表格底部）、`'Pager'`（分页）：

```ts
const gridOptions = reactive<VxeGridProps<RowVO>>({
  // 分页在表格上方
  layouts: ['Top', 'Form', 'Toolbar', 'Pager', 'Table', 'Bottom'],
  // 或工具栏沉底
  layouts: ['Top', 'Form', 'Table', 'Bottom', 'Toolbar', 'Pager']
})
```

区域插槽：`#top`（表格顶部）、`#bottom`（表格底部）、`#form`（完全自定义表单区域，放一个 `<vxe-form>`）、`#pager`（自定义分页）。

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions">
      <template #top>
        <div>表格顶部模板</div>
      </template>
      <template #bottom>
        <vxe-notice-bar loop content="表格底部模板"></vxe-notice-bar>
      </template>
    </vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps } from 'vxe-table'

interface RowVO {
  [key: string]: any
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  showOverflow: true,
  border: true,
  height: 548,
  layouts: ['Top', 'Form', 'Toolbar', 'Pager', 'Table', 'Bottom'],
  formConfig: {
    items: [
      { field: 'name', title: '姓名', itemRender: { name: 'VxeInput' } },
      { field: 'email', title: '邮件', itemRender: { name: 'VxeInput' } },
      {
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
    custom: true
  },
  pagerConfig: {
    enabled: true
  },
  columns: [
    { type: 'seq', width: 70, fixed: 'left' },
    { field: 'name', title: '姓名', minWidth: 160 },
    { field: 'email', title: '邮箱', minWidth: 160 }
  ],
  data: []
})
</script>
```

`#form` 插槽放完整 `<vxe-form>`（类型 `VxeFormProps` 从 `vxe-pc-ui` 导入），适合配置式表单项不够用的复杂场景：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions">
      <template #form>
        <vxe-form ref="formRef" v-bind="formOptions">
          <template #action>
            <vxe-button status="primary" @click="searchEvent">搜索</vxe-button>
            <vxe-button @click="resetEvent">重置</vxe-button>
          </template>
        </vxe-form>
      </template>
    </vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeGridProps } from 'vxe-table'
import { VxeFormProps, VxeFormInstance } from 'vxe-pc-ui'

const formRef = ref<VxeFormInstance>()

const formOptions = reactive<VxeFormProps>({
  titleWidth: 'auto',
  data: {
    name: '',
    sex: ''
  },
  items: [
    { field: 'name', title: '姓名', itemRender: { name: 'VxeInput' } },
    { field: 'sex', title: '性别', itemRender: { name: 'VxeInput' } },
    { slots: { default: 'action' } }
  ]
})

const gridOptions = reactive<VxeGridProps>({
  border: true,
  columns: [],
  data: []
})

const searchEvent = () => {
  console.log('search form', formOptions.data)
}

const resetEvent = () => {
  const $form = formRef.value
  if ($form) {
    $form.reset()
  }
}
</script>
```

### 3. 集成表单 formConfig

配置式表单由 `formConfig.items` 和 `formConfig.data` 渲染：

- 表单项：`{ field, title, span, folding, collapseNode, itemRender: { name, props, defaultValue }, slots }`。`span` 控制栅格宽度（24 分制），`folding: true` 默认折叠隐藏，`collapseNode: true` 的项作为折叠按钮的操作行。
- `itemRender.name`：`'VxeInput'`、`'VxeNumberInput'`、`'VxeDateRangePicker'`、`'VxeSelect'` 等；`props` 传组件属性，`defaultValue` 默认值。
- 日期范围拆分字段：`itemRender: { name: 'VxeDateRangePicker', startField: 'startDate', endField: 'endDate' }`。
- 搜索/重置按钮：`itemRender: { name: 'VxeButtonGroup', options: [{ type: 'submit', content: '搜索', status: 'primary' }, { type: 'reset', content: '重置' }] }`。
- 事件 `formSubmit`/`formReset` 监听搜索与重置；`formConfig.data` 设默认值。
- 自定义表单项：项上 `slots: { default: 'nameItem' }`，模板作用域 `{ data }` 为表单数据对象。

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
  sex: string
  age: number
  address: string
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  showOverflow: true,
  border: true,
  height: 500,
  formConfig: {
    data: {
      name: '',
      role: '',
      sex: '',
      age: ''
    },
    items: [
      { field: 'name', title: '姓名', span: 8, itemRender: { name: 'VxeInput' } },
      { field: 'role', title: '岗位', span: 8, itemRender: { name: 'VxeInput' } },
      { field: 'age', title: '年龄', span: 8, folding: true, itemRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
      {
        span: 24,
        align: 'center',
        collapseNode: true,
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
    { field: 'sex', title: '性别' },
    { field: 'age', title: '年龄' },
    { field: 'address', title: '地址' }
  ],
  data: []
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

### 4. 编辑与校验 editRules

grid 的编辑校验基于 `editConfig` + `editRules`（与 table 一致，但配置在 `gridOptions` 里）：

- `editConfig: { trigger: 'click', mode: 'cell' | 'row', showStatus: true }`；`keepSource: true` 记录原始数据用于比对变动。
- `editRules: { 字段: [{ required: true, message: '必须填写' }] }`，规则对象是响应式的，可直接替换 `gridOptions.editRules` 更新规则。
- 校验方法：`$grid.validate()` 校验变动数据、`$grid.validate(true)` 校验全量数据，返回 `errMap`（空为通过）；`$grid.validateField(data, field)` 校验指定单元格、`fullValidateField` 批量校验。
- `validConfig: { theme: 'normal' | 'beautify' }` 错误提示样式（beautify 为高亮样式，建议全局设置）；`validConfig.mode` 默认单个错误提示，`'full'` 同时显示多个错误（配合 `fullValidate` 方法）。
- 自定义校验提示：列 `slots: { valid: 'nameValid' }`，作用域 `{ content }`。

```vue
<template>
  <div>
    <div>
      <vxe-button @click="validEvent">校验变动数据</vxe-button>
      <vxe-button @click="fullValidEvent">校验全量数据</vxe-button>
    </div>
    <vxe-grid ref="gridRef" v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeUI, VxeGridProps, VxeGridInstance } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
  sex: string
  age: number | null
}

const gridRef = ref<VxeGridInstance<RowVO>>()

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  showOverflow: true,
  keepSource: true,
  height: 300,
  editConfig: {
    trigger: 'click',
    mode: 'row',
    showStatus: true
  },
  editRules: {
    name: [
      { required: true, message: '必须填写' }
    ],
    role: [
      { required: true, message: '必须填写' }
    ]
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名', width: 180, editRender: { name: 'VxeInput' } },
    { field: 'role', title: '岗位', minWidth: 260, editRender: { name: 'VxeInput' } },
    { field: 'age', title: '年龄', minWidth: 200, editRender: { name: 'VxeInput' } }
  ],
  data: [
    { id: 10001, name: '张三1', role: '开发工程师', sex: '0', age: null },
    { id: 10002, name: '', role: '测试工程师', sex: '1', age: 22 }
  ]
})

const validEvent = async () => {
  const $grid = gridRef.value
  if ($grid) {
    const errMap = await $grid.validate()
    if (errMap) {
      VxeUI.modal.message({ status: 'error', content: '校验不通过！' })
    } else {
      VxeUI.modal.message({ status: 'success', content: '校验成功！' })
    }
  }
}

const fullValidEvent = async () => {
  const $grid = gridRef.value
  if ($grid) {
    const errMap = await $grid.validate(true)
    if (errMap) {
      VxeUI.modal.message({ status: 'error', content: '校验不通过！' })
    } else {
      VxeUI.modal.message({ status: 'success', content: '校验成功！' })
    }
  }
}
</script>
```

### 5. 工具栏 toolbarConfig

`toolbarConfig.buttons`（左侧按钮）与 `toolbarConfig.tools`（右侧工具）配置按钮数组：

- 按钮项：`{ name, code, icon, status, disabled, loading, round, trigger, dropdowns }`。`status` 为按钮状态（`primary`/`error`/`success` 等），`round: true` 圆形按钮，`trigger: 'click'` 点击触发下拉（默认 hover），`dropdowns` 下拉子项数组（`{ name, code, status, mode }`）。
- 事件 `toolbarButtonClick` / `toolbarToolClick`，处理函数取 `params.code` 判断。
- **内置 code 功能**（开关 + 自定义项两种方式）：
  - `refresh: true` 刷新（配合 proxyConfig 重查）；
  - `zoom: true` 最大化；
  - `custom: true` 列个性化设置；
  - `export: true` / `open_export` 导出 / 高级导出；`import: true` / `open_import` 导入 / 高级导入；`print: true` / `open_print` 打印 / 高级打印（需对应 `exportConfig`/`importConfig`/`printConfig: {}`）。
- **内置按钮图标替换**：`refreshOptions: { icon, iconLoading }`、`importOptions: { icon }`、`exportOptions: { icon }`、`printOptions: { icon }`、`zoomOptions: { iconIn, iconOut }`、`customOptions: { icon }`，图标一律 `vxe-icon-*` 类名。
- **插槽**：`toolbarConfig.slots: { buttons: 'toolbarButtons', tools: 'toolbarTools' }` 完全自定义左右区域；另有 `buttonPrefix`/`buttonSuffix`/`toolPrefix`/`toolSuffix` 在内置按钮前后插入内容。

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
  nickname: string
  role: string
  address: string
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  showOverflow: true,
  height: 400,
  toolbarConfig: {
    // 左侧按钮
    buttons: [
      { name: '新增', code: 'myAdd', icon: 'vxe-icon-add', status: 'primary' },
      { name: '删除', code: 'myDel', status: 'error' },
      { name: '保存', code: 'mySave', status: 'success' },
      { name: '按钮禁用', code: 'myBtn1', status: 'primary', disabled: true },
      { name: '按钮加载中', code: 'myBtn2', status: 'primary', loading: true },
      {
        name: '下拉按钮1',
        code: 'myDropBtn1',
        status: 'primary',
        dropdowns: [
          { name: '通过', code: 'myDropBtn11', status: 'success', mode: 'text' },
          { name: '驳回', code: 'myDropBtn12', status: 'error', mode: 'text' }
        ]
      },
      {
        name: '点击下拉按钮2',
        code: 'myDropBtn2',
        status: 'primary',
        trigger: 'click',
        dropdowns: [
          { name: '通过', code: 'myDropBtn21', status: 'success' },
          { name: '驳回', code: 'myDropBtn22', status: 'error' }
        ]
      }
    ],
    // 右侧工具按钮
    tools: [
      { name: '筛选', code: 'filter', status: 'primary' }
    ],
    // 内置功能示例
    refresh: true,
    zoom: true
  },
  columns: [
    { type: 'checkbox', width: 50 },
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名' },
    { field: 'nickname', title: '昵称' },
    { field: 'role', title: '岗位' },
    { field: 'address', title: '地址' }
  ],
  data: []
})

const gridEvents: VxeGridListeners = {
  toolbarButtonClick (params) {
    console.log(params.code)
  },
  toolbarToolClick (params) {
    console.log(params.code)
  }
}
</script>
```

### 6. 数据代理 proxyConfig

`proxyConfig.ajax.query` 配置查询接口，组件自动处理加载中状态：

- **列表模式**：query 返回 `Promise<RowVO[]>`，不配 `pagerConfig`。
- **分页模式**：加 `pagerConfig: {}`，query 接收 `({ page })`，默认返回 `Promise<{ result: [], page: { total: 100 } }>`。
- `response` 映射响应字段：`response: { result: 'result', total: 'page.total' }`（表尾数据另加 `footerData`）。
- `showLoading: false` 关闭加载中效果。
- **表单代理**：`proxyConfig.form: true` + `formConfig.items`，query 接收 `({ page, form })`，表单数据自动带入查询条件。
- **排序代理**：`sortConfig: { remote: true }` + `proxyConfig.sort: true`，query 接收 `({ page, sorts })`，sorts 为 `[{ field, order }]`。
- **筛选代理**：`filterConfig: { remote: true }` + `proxyConfig.filter: true`，query 接收 `({ page, filters })`。
- **表尾汇总**：`proxyConfig.ajax.queryFooter ({ form })` 单独查询表尾数据（需 `showFooter: true`）。
- **分页序号**：`proxyConfig.seq: true` 序号跟随分页连续。
- **增删改接口**：`ajax.delete ({ body })` 删除（body 含 `removeRecords`）、`ajax.save ({ body })` 保存（body 含 `insertRecords`/`updateRecords`/`removeRecords`/`pendingRecords`）。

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
  nickname: string
  role: string
  address: string
}

// 模拟接口
const findPageList = (pageSize: number, currentPage: number, queryObj: any) => {
  return new Promise<{
    result: RowVO[]
    page: {
      total: number
    }
  }>(resolve => {
    setTimeout(() => {
      const list = []
      resolve({
        result: list.slice((currentPage - 1) * pageSize, currentPage * pageSize),
        page: {
          total: list.length
        }
      })
    }, 100)
  })
}

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 500,
  pagerConfig: {},
  formConfig: {
    items: [
      { field: 'name', title: '姓名', span: 8, itemRender: { name: 'VxeInput' } },
      { field: 'email', title: '邮件', span: 8, itemRender: { name: 'VxeInput' } },
      {
        span: 24,
        align: 'center',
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
  proxyConfig: {
    // 启用表单代理
    form: true,
    ajax: {
      query: ({ page, form }) => {
        return findPageList(page.pageSize, page.currentPage, form)
      }
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名' },
    { field: 'nickname', title: '昵称' },
    { field: 'role', title: '岗位' },
    { field: 'address', title: '地址', showOverflow: true }
  ]
})
</script>
```

### 7. 代理内置按钮与手动调用

- **内置 code 按钮**（toolbarConfig.buttons 中配置同 code 项即可）：
  - `query` 查询当前（不重置条件）、`reload` 重新加载（有分页时返回第一页）；
  - `delete` 删除选中（自动调用 `ajax.delete`，成功后执行 query）；`remove` 直接删除选中行（不走代理）；
  - `mark_cancel` 标记/取消标记删除、`save` 保存（自动调用 `ajax.save`）；
  - `insert` 新增空行、`insert_edit` 新增并进入编辑；
  - `import`/`open_import` 导入/高级导入、`export`/`open_export` 导出/高级导出、`print`/`open_print` 打印/高级打印；
  - `reset_custom` 重置列个性化设置；`queryFooter` 查询表尾汇总。
- **手动调用**：`$grid.commitProxy(code)` 触发代理操作，如 `$grid.commitProxy('reload')`、`$grid.commitProxy('query')`、`$grid.commitProxy('delete')`、`$grid.commitProxy('save')`。
- 手动标记删除行：`$grid.setPendingRow(row, 'remove')` 后 `commitProxy('save')` 提交。
- 取变更集：`const { insertRecords, removeRecords, updateRecords } = $grid.getRecordset()`。
- 手动切换分页：直接修改 `gridOptions.pagerConfig.currentPage`/`pageSize` 或 `commitProxy('reload')`。

```vue
<template>
  <div>
    <vxe-button status="primary" @click="reloadEvent">手动刷新-重置分页</vxe-button>
    <vxe-button status="primary" @click="queryEvent">手动刷新-不重置分页</vxe-button>

    <vxe-grid ref="gridRef" v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGridInstance, VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
}

const gridRef = ref<VxeGridInstance<RowVO>>()

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 400,
  pagerConfig: {},
  proxyConfig: {
    ajax: {
      query: ({ page }) => {
        return findPageList(page.pageSize, page.currentPage)
      }
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名' }
  ]
})

const reloadEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.commitProxy('reload')
  }
}

const queryEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.commitProxy('query')
  }
}
</script>
```

### 8. 分页 pagerConfig

- `pagerConfig: {}` 开启分页；完整对象 `reactive<VxeGridPropTypes.PagerConfig>({ total, currentPage, pageSize, layouts })`。
- `layouts` 分页布局可选值：`'Home' | 'PrevJump' | 'PrevPage' | 'Number' | 'NextPage' | 'NextJump' | 'End' | 'Sizes' | 'FullJump' | 'Total'`。
- **前端分页**：不配代理，`pagerConfig` 绑 `pagerVO`，监听 `pageChange ({ pageSize, currentPage })` 手动切片数据并维护 `loading`。
- 分页后序号默认每页从 1 开始，用 `seqConfig.seqMethod ({ rowIndex })` 实现跨页连续序号。
- `#pager` 插槽完全自定义分页（放 `<vxe-pager>`，事件类型 `VxePagerEvents` 从 `vxe-pc-ui` 导入）；另有 `pagerLeft`/`pagerRight` 插槽在默认分页两侧加内容。
- **注意**：按需加载方式引入时，分页功能需要导入 `vxe-pc-ui` 的 pager 组件。

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions" v-on="gridEvents"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGridProps, VxeGridPropTypes, VxeGridListeners } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
}

const allList = [
  { id: 10001, name: '张三1', role: '开发工程师' },
  { id: 10002, name: '李四2', role: '测试工程师' }
  // ...更多数据
]

// 前端分页
const handlePageData = () => {
  gridOptions.loading = true
  setTimeout(() => {
    const { pageSize = 10, currentPage = 1 } = pagerVO
    pagerVO.total = allList.length
    gridOptions.data = allList.slice((currentPage - 1) * pageSize, currentPage * pageSize)
    gridOptions.loading = false
  }, 100)
}

const pagerVO = reactive<VxeGridPropTypes.PagerConfig>({
  total: 0,
  currentPage: 1,
  pageSize: 10,
  layouts: ['Home', 'PrevJump', 'PrevPage', 'Number', 'NextPage', 'NextJump', 'End', 'Sizes', 'FullJump', 'Total']
})

const gridOptions = reactive<VxeGridProps<RowVO>>({
  showOverflow: true,
  border: true,
  loading: false,
  height: 500,
  pagerConfig: pagerVO,
  // 跨页连续序号
  seqConfig: {
    seqMethod ({ rowIndex }) {
      return (pagerVO.currentPage - 1) * pagerVO.pageSize + rowIndex + 1
    }
  },
  columns: [
    { type: 'seq', width: 70, fixed: 'left' },
    { field: 'name', title: '姓名', minWidth: 160 },
    { field: 'role', title: '岗位', minWidth: 160 }
  ],
  data: []
})

const gridEvents: VxeGridListeners = {
  pageChange ({ pageSize, currentPage }) {
    pagerVO.currentPage = currentPage
    pagerVO.pageSize = pageSize
    handlePageData()
  }
}

handlePageData()
</script>
```

### 9. 列个性化 customConfig

`toolbarConfig.custom: true` 开启列个性化设置入口，`customConfig` 控制面板行为：

- `mode: 'default' | 'modal' | 'drawer'`：默认弹出面板、弹窗模式、抽屉模式。
- `immediate: true` 勾选后立即生效（默认点击确认后才生效）。
- 能力开关：`allowVisible`（列显示隐藏）、`allowFixed`（冻结列，默认最低允许冻结 4 列，配合 `columnConfig.maxFixedSize` 限制数量）、`allowResizable`（列宽拖拽，配合 `resizableConfig.minWidth/maxWidth`）、`allowSort`（拖拽排序）、`allowAlign`/`allowHeaderAlign`/`allowFooterAlign`（对齐方式调整）。全部关闭某项后该项从面板隐藏。
- `showSortMoveButton`/`showSortPutButton` 上移下移/置顶置底快捷按钮。
- **本地储存**：表格设全局唯一 `id`，`customConfig.storage: true` + `storeDriver: 'indexedDB' | 'localStorage'`，刷新后恢复设置。
- **服务端保存**：`customConfig.updateStore ({ storeData })` 自定义保存（可异步），`restoreStore` 自定义恢复；`VxeTableDefines.CustomStoreData` 为数据类型（从 `vxe-table` 导入）。
- 获取/重设个性化数据：`$grid.getCustomStoreData()`、`$grid.setCustomStoreData()`；手动控制列显示改列对象 `visible`。
- 事件 `custom ({ type })` 监听个性化操作。
- 面板插槽：`customHeader`/`customTop`/`customDefault`/`customBottom`/`customFooter`。
- **注意**：按需加载方式引入时，个性化设置功能需要导入相应组件；分组列头拖拽排序要求分组列设置唯一 `field`。

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps, VxeTablePropTypes } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  role: string
  address: string
}

const customConfig = reactive<VxeTablePropTypes.CustomConfig<RowVO>>({
  mode: 'modal',
  allowVisible: true,
  allowFixed: true,
  allowResizable: true,
  allowSort: true,
  storage: true,
  storeDriver: 'indexedDB',
  immediate: true
})

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  // 个性化记忆按表格 id 保存，必须全局唯一
  id: 'myCustomStorage1',
  rowConfig: {
    keyField: 'id'
  },
  toolbarConfig: {
    custom: true
  },
  customConfig,
  columnConfig: {
    drag: true,
    resizable: true
  },
  columns: [
    { field: 'seq', type: 'seq', width: 90 },
    { field: 'name', title: '姓名', minWidth: 300 },
    { field: 'role', title: '岗位', width: 140 },
    { field: 'address', title: '地址', width: 180 }
  ],
  data: []
})
</script>
```

### 10. 导出 exportConfig

- **直接导出**：`exportConfig: {}` + `$grid.exportData()`，弹出文件类型选择后下载；指定 `$grid.exportData({ type: 'csv' })` 直接导出 CSV。
- **高级导出**（带参数面板）：`$grid.openExport()`；或工具栏内置 code `open_export`。
- `exportConfig` 常用项：
  - `filename ()` / `sheetName ()` 文件名/标题；
  - `columns` 指定导出列或自定义顺序；`includeFields` 额外包含字段、`excludeFields` 排除字段（默认导出有 `field` 的列）；
  - 列 `cellType: 'string' | 'number' | ...` 指定单元格数据类型（CSV 导出默认自动转换）；
  - `exportMethod ({ row, column })` 格式化导出内容（列 `exportMethod` 优先级更高）；
  - `modes` 自定义导出模式列表（内置 `current` 当前页、`selected` 勾选数据）；
  - `remote: true` + `exportMethod ({ options })` 服务端导出（options 含 mode/data/columns，组件不再做任何操作）；
  - `types` 自定义文件类型列表；`checkMethod` 禁止勾选列；`modelOptions` 弹窗参数；
  - `settingOptions` 控制面板显示项：`showFileName`/`showSheet`/`showType`/`showMode`/`showParameter`。
- 面板插槽：`exportTop`/`exportBottom`/`exportDefault`/`exportFooter`/`exportParameter`。
- **注意**：按需加载方式引入时，导出功能需要导入相应组件。

```vue
<template>
  <div>
    <vxe-button status="primary" @click="exportEvent">导出</vxe-button>
    <vxe-button status="primary" @click="openEvent">高级导出</vxe-button>

    <vxe-grid ref="gridRef" v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGridInstance, VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  sex: string
  age: number
}

const gridRef = ref<VxeGridInstance<RowVO>>()

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  exportConfig: {
    filename () {
      return `导出文件名${Date.now()}`
    },
    sheetName () {
      return `导出标题${Date.now()}`
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { type: 'checkbox', width: 70 },
    { field: 'name', title: '姓名' },
    { field: 'sex', title: '性别' },
    { field: 'age', title: '年龄' }
  ],
  data: []
})

const exportEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.exportData()
  }
}

const openEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.openExport()
  }
}
</script>
```

### 11. 导入 importConfig

- **直接导入**：`importConfig: {}` + `$grid.importData()`；**高级导入**（带参数面板）：`$grid.openImport()`；工具栏内置 code `import`/`open_import`。
- 导入时列字段需匹配，通常配合导出时的 `exportData({ original: true })` 源数据导出。
- `importMethod ({ file })` 服务端导入：自定义解析文件逻辑（异步）。
- **注意**：导入不支持分组列头和表尾数据；按需加载需导入相应组件。

```vue
<template>
  <div>
    <vxe-button status="primary" @click="exportEvent">源数据导出</vxe-button>
    <vxe-button status="primary" @click="importEvent">导入</vxe-button>

    <vxe-grid ref="gridRef" v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGridInstance, VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  sex: string
  age: number
}

const gridRef = ref<VxeGridInstance<RowVO>>()

const gridOptions = reactive<VxeGridProps<RowVO>>({
  height: 500,
  importConfig: {},
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '名字' },
    { field: 'sex', title: '性别' },
    { field: 'age', title: '年龄' }
  ],
  data: []
})

const exportEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.exportData({
      original: true
    })
  }
}

const importEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.importData()
  }
}
</script>
```

### 12. 打印 printConfig

- **直接打印**：`printConfig: {}` + `$grid.print()`；**高级打印**（带参数面板）：`$grid.openPrint()`；工具栏内置 code `print`/`open_print`。长列表直接打印会自动分页。
- `printConfig` 常用项：
  - `widthMode` 列宽渲染模式（`''` 默认 / `'auto'` 自适应 / `'fit'` 适应等）；
  - `columns`/`includeFields`/`excludeFields` 指定列；`checkMethod` 禁止勾选列；
  - `beforePrintMethod`/`afterPrintMethod` 自定义打印顶部和底部内容（也可用 `html` 直接指定打印 HTML）；
  - `margin` 边距；`modelOptions` 弹窗参数；
  - `settingOptions` 控制面板显示项：`showSheet`/`showMode`/`showWidthMode`/`showParameter`。
- 页眉/页脚/页码：用 `$grid.getPrintHtml()` 生成 html 后交给 `VxeUI.print` 的 `headerHtml`/`footerHtml`（见下方示例）；切割多页打印需算好每页数量后按页分割。
- 面板插槽：`printTop`/`printBottom`/`printDefault`/`printFooter`/`printParameter`。
- **注意**：按需加载方式引入时，打印功能需要导入相应组件。

```vue
<template>
  <div>
    <vxe-button @click="printEvent">直接打印</vxe-button>

    <vxe-grid ref="gridRef" v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeTablePropTypes, VxeGridInstance, VxeGridProps } from 'vxe-table'

interface RowVO {
  id: number
  name: string
  sex: string
  age: number
}

const gridRef = ref<VxeGridInstance<RowVO>>()

const printConfig = reactive<VxeTablePropTypes.PrintConfig>({
  widthMode: ''
})

const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 400,
  columnConfig: {
    resizable: true
  },
  printConfig,
  columns: [
    { type: 'seq', width: 70 },
    { field: 'name', title: '姓名', minWidth: 300 },
    { field: 'sex', title: '性别' },
    { field: 'age', title: '年龄' }
  ],
  data: []
})

const printEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.print()
  }
}
</script>
```

自定义页眉/页脚/页码用 `$grid.getPrintHtml()` + `VxeUI.print` 的 `headerHtml`/`footerHtml`（函数或 HTML 字符串，函数接收 `{ currentPage, pageCount }`）：

```ts
import { VxeUI } from 'vxe-pc-ui'

const printEvent = () => {
  const $grid = gridRef.value
  if ($grid) {
    $grid.getPrintHtml().then(({ html }) => {
      VxeUI.print({
        headerHtml ({ currentPage, pageCount }) {
          return `<div style="font-size: 20px;padding-top: 20px;text-align: center;">
            <span>标题：自定义标题 </span>
            <span>页码：${currentPage}/${pageCount}</span>
          </div>`
        },
        footerHtml: '<div style="font-size: 40px">自定义页尾</div>',
        pageBreaks: [
          {
            bodyHtml: html
          }
        ]
      })
    })
  }
}
```

切割多页打印：`XEUtils.chunk(data, 每页条数)` 分割数据，逐页 `$grid.getPrintHtml({ data: pageData })` 生成 `pageBreaks`，最后 `VxeUI.print({ title, showPageNumber: true, pageBreaks })`。`pageBreaks` 为自定义分页模式，放弃内置自动分页，可灵活实现任意分页（如第一页放图片、第二页放表格）。

### 13. 无限加载（虚拟滚动 + 边界事件）

配合虚拟滚动实现行/列懒加载，两种方式：

**方式一：`scroll` 事件触碰边缘**

- 纵向：`virtualYConfig: { enabled: true, gt: 0 }` + `scroll ({ isTop, isBottom })`，`isBottom` 时追加数据。
- 横向：`virtualXConfig: { enabled: true, gt: 0 }` + `scroll ({ isLeft, isRight })`，`isRight` 时追加列。
- 行列同时加载：两个虚拟滚动配置都开启，`scroll` 中分别判断。

**方式二：阈值事件 `scrollBoundary`**

- `virtualXConfig.threshold` / `virtualYConfig.threshold`（如 50）指定边缘阈值，滚动到阈值范围触发 `scrollBoundary ({ direction })`，direction 为 `'top' | 'bottom' | 'left' | 'right'`。

大数据量追加时避免直接改响应式 data（性能差），用实例方法 `$grid.reloadData(dataList)`、`$grid.reloadColumn(columnList)`，并配 `loading` 状态防重复加载。

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions" v-on="gridEvents"></vxe-grid>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGridProps, VxeGridListeners, VxeWithRequired } from 'vxe-table'

interface RowVO {
  id: string
  name: string
  role: string
}

const gridOptions = reactive<VxeWithRequired<VxeGridProps<RowVO>, 'data'>>({
  border: true,
  loading: false,
  showOverflow: true,
  height: 600,
  virtualYConfig: {
    enabled: true,
    gt: 0
  },
  columns: [
    { type: 'seq', width: 80 },
    { field: 'id', title: 'ID', width: 120 },
    { field: 'name', title: '姓名' },
    { field: 'role', title: '岗位' }
  ],
  data: []
})

let rowKey = 0

// 模拟后端接口
const loadList = (size = 200) => {
  if (gridOptions.loading) {
    return
  }
  gridOptions.loading = true
  setTimeout(() => {
    const dataList: RowVO[] = []
    for (let i = 0; i < size; i++) {
      rowKey++
      dataList.push({
        id: `${rowKey}`,
        name: ['张三', '李四', '王五', '赵六'][(rowKey - 1) % 4] + rowKey,
        role: ['开发工程师', '测试工程师', '产品经理', '设计师'][(rowKey - 1) % 4]
      })
    }
    gridOptions.data = [...gridOptions.data, ...dataList]
    gridOptions.loading = false
  }, 300)
}

const gridEvents: VxeGridListeners = {
  scroll ({ isTop, isBottom }) {
    if (isTop) {
      console.log('触碰到顶部')
    }
    if (isBottom) {
      console.log('触碰到底部')
      loadList(20)
    }
  }
}

loadList(20)
</script>
```

### 14. 权限控制 permissionCode

给列或右键菜单选项配置 `permissionCode` 权限码，根据全局权限自动隐藏（全局权限控制见 `VxeUI.setPermission`）：

- 列权限：`columns: [{ field: 'age', title: '年龄', permissionCode: 'UserDownloadPage' }]`，无权限时该列不显示。
- 菜单权限：`menuConfig` 选项上 `permissionCode: 'CopyUserBtn1'`，无权限时菜单项自动隐藏。

```ts
const gridOptions = reactive<VxeGridProps<RowVO>>({
  border: true,
  height: 400,
  toolbarConfig: {
    custom: true
  },
  columns: [
    { field: 'name', title: '姓名' },
    { field: 'nickname', title: '昵称', permissionCode: 'UserManagePage' },
    { field: 'age', title: '年龄（无权限显示）', permissionCode: 'UserDownloadPage' },
    { field: 'role', title: '岗位' },
    { field: 'address', title: '地址' }
  ],
  data: []
})
```

### 15. 常用事件

- `ready ({ $grid })`：表格准备就绪，可在此调用实例方法（如 `$grid.setCheckboxRowByKey('10002', true)`）。
- 点击：`cellClick ({ row, column })`、`cellDblclick ({ row, column })`。
- 数据渲染：`dataChange`（数据列表改变）、`initRendered`（赋值并首次渲染完成）、`dataRendered`（赋值并渲染完成）。
- 滚动：`scroll ({ direction, isLeft, isRight, isTop, isBottom })`。
- 表单/分页：`formSubmit`、`formReset`、`pageChange`。
- 工具栏：`toolbarButtonClick`、`toolbarToolClick`；个性化：`custom ({ type })`。

```ts
const gridEvents: VxeGridListeners<RowVO> = {
  ready ({ $grid }) {
    console.log('ready 表格准备就绪')
    $grid.setCheckboxRowByKey('10002', true)
  },
  cellClick ({ row, column }) {
    console.log(`单击行：${row.id} 单击列：${column.title}`)
  },
  dataChange () {
    console.log('data-change 数据列表发生改变')
  },
  initRendered () {
    console.log('init-rendered 数据列表被赋值并首次渲染完成')
  },
  dataRendered () {
    console.log('data-rendered 数据列表被赋值并渲染完成')
  },
  scroll ({ direction, isLeft, isRight, isTop, isBottom }) {
    console.log(`方向 ${direction}`)
  }
}
```

### 16. 实例方法与实用技巧

- **滚动定位**：`$grid.scrollToRow(row)`、`$grid.scrollToColumn(field)`、`$grid.scrollToStartRow()`、`$grid.scrollToEndRow()`、`$grid.scrollTo({ top, left })`；`$grid.getScrollData()` 取 `scrollTop`/`isBottom` 等。不定行高的虚拟滚动定位有偏差时可多调用一次提高准确度。
- **列显隐**：`$grid.showColumn(field)`、`$grid.hideColumn(field)`（支持单个 field 或数组）。
- **跨页勾选**：`checkboxConfig: { reserve: true }` 分页与多选配合时保留已选。
- **紧凑模式**：`cellConfig: { height: 30, padding: { top: 0, bottom: 0 } }` 减小默认单元格高度和边距（建议不低于 30px，否则无法适配标准控件）。
- **自动滚动**：`scrollbarConfig.y.visible` 隐藏滚动条 + 定时器 `scrollTo` 实现数据自动滚动展示。
- **渲染性能排序**：提前转换好数据给 `data=[{...}]`（最优） > 列 `formatter` 格式化（优，field 值变化时调用） > 列 `slots` 自定义插槽模板（差，实时响应调用）。
- **树形搜索**：`XEUtils.searchTree` 过滤后 `setAllTreeExpand(true)` 展开结果。

## API

### vxe-grid Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| id | string |  |  |  |  |
| columns | array |  |  |  | 列配置 |
| columns[].type | string |  |  |  |  |
| columns[].type.seq |  |  |  |  |  |
| columns[].type.checkbox |  |  |  |  |  |
| columns[].type.radio |  |  |  |  |  |
| columns[].type.expand |  |  |  |  |  |
| columns[].type.html |  |  |  |  |  |
| columns[].field | string |  |  |  |  |
| columns[].title | string |  |  |  |  |
| columns[].permissionCode | string |  |  | 4.24.11 |  |
| columns[].width | number \| string | 继承 table.column-config.width | auto, px, % |  |  |
| columns[].minWidth | number \| string | 继承 table.column-config.minWidth | auto, px, % |  |  |
| columns[].maxWidth | number \| string | 继承 table.column-config.maxWidth | px, % | 4.19.6 |  |
| columns[].resizable | boolean | 继承 table.resizable |  |  |  |
| columns[].visible | boolean | true |  |  |  |
| columns[].fixed | string |  | left（冻结左侧）, right（冻结右侧） |  |  |
| columns[].align | string | 继承 table.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| columns[].headerAlign | string | 继承 align > 继承 table.header-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| columns[].footerAlign | string | 继承 align > 继承 table.footer-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| columns[].showOverflow | string \| boolean | 继承 table.show-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| columns[].showHeaderOverflow | string \| boolean | 继承 table.show-header-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| columns[].showFooterOverflow | boolean \| string | 继承 table.show-footer-overflow | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| columns[].className | string \| (({row, rowIndex, $rowIndex, column, columnIndex, $columnIndex}) => any) |  |  |  |  |
| columns[].headerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |
| columns[].footerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |
| columns[].padding | boolean | 继承 cell-config.padding |  | 4.10.6 |  |
| columns[].padding.top | boolean |  |  | 4.21.2 |  |
| columns[].padding.bottom | boolean |  |  | 4.21.2 |  |
| columns[].padding.left | boolean |  |  | 4.21.2 |  |
| columns[].padding.right | boolean |  |  | 4.21.2 |  |
| columns[].dragSort | boolean | false |  | 4.10.0 |  |
| columns[].verticalAlign | string | 继承 cell-config.verticalAlign | top, center | 4.10.6 |  |
| columns[].formatter | (({ cellValue, row, column }) => string) \| any[] \| string |  |  |  |  |
| columns[].headerFormatter | (({ cellValue, column, cellTitle }) => string) \| any[] \| string |  |  | 4.19.5 |  |
| columns[].footerFormatter | (({ cellValue, row, column, itemValue, items }) => string) \| any[] \| string |  |  | 4.17.0 |  |
| columns[].sortable | boolean | false |  |  |  |
| columns[].sortBy | string \| (({ row, column }) => string \| number) |  |  |  |  |
| columns[].sortType | string | auto | auto, number, string |  |  |
| columns[].filters | any[] |  |  |  |  |
| columns[].filters[].label | string |  |  |  | 显示的值 |
| columns[].filters[].value | any |  |  |  | 实际的值 |
| columns[].filters[].checked | boolean | false |  |  | 默认是否选中 |
| columns[].filters[].resetValue | any |  |  |  | 重置时的默认值 |
| columns[].filters[].data | any |  |  |  | 自定义渲染的数据值（当使用自定义模板时可能会用到） |
| columns[].floatingFilters | boolean | false |  | 4.17.0 |  |
| columns[].filterMultiple | boolean | true |  |  |  |
| columns[].filterMethod | ({ value, option, cellValue, row, column }) => boolean |  |  |  |  |
| columns[].filterResetMethod | ({ options, column }) => void |  |  |  |  |
| columns[].filterRecoverMethod | ({ option, column }) => void |  |  |  |  |
| columns[].filterRender | any |  |  |  |  |
| columns[].filterRender.name | String |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect |  | 渲染器名称 |
| columns[].filterRender.props | Object |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].filterRender.events | Object | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].filterRender.content | String |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| columns[].headerExportMethod | ({ column, options }) => string |  |  | 4.4.6 | 自定义表头单元格数据导出方法，返回自定义的标题 |
| columns[].exportMethod | ({ row, column, options }) => string |  |  |  | 自定义单元格数据导出方法，返回自定义的值 |
| columns[].footerExportMethod | ({ items, _columnIndex, options }) => string |  |  |  | 自定义表尾单元格数据导出方法，返回自定义的值 |
| columns[].titleHelp | any |  |  |  | 即将废弃，请使用 title.prefix |
| columns[].titleHelp.content | string |  |  | 4.1.1 | 提示消息（支持开启国际化） |
| columns[].titleHelp.message | string |  |  |  | 请使用 content |
| columns[].titleHelp.icon | string |  |  |  | 自定义图标 |
| columns[].titlePrefix | any |  |  | 4.2.0 | 标题前缀图标配置项 |
| columns[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| columns[].titlePrefix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| columns[].titlePrefix.icon | string |  |  |  | 自定义图标 |
| columns[].titleSuffix | any |  |  | 4.5.21 | 标题后缀图标配置项 |
| columns[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| columns[].titleSuffix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| columns[].titleSuffix.icon | string |  |  |  | 自定义图标 |
| columns[].aggFunc | boolean \| string |  | sum,max,count,avg,min,max,first,last |  |  |
| columns[].copyMethod | (params: { isCut, row, column, cellValue }) => string |  |  | ExtendCellArea@4.9.2 |  |
| columns[].cutMethod | (params: { row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@4.9.2 |  |
| columns[].pasteMethod | (params: { isCut, row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@4.9.2 |  |
| columns[].cellType | string | auto | auto（默认自动转换），number（数值）, string（字符串） |  |  |
| columns[].cellRender | any |  |  |  |  |
| columns[].cellRender.name | string |  | VxeText, VxeLink, VxeButton, VxeButtonGroup, VxeSwitch, VxeTextEllipsis, VxeImage, VxeImageGroup, VxeRate, VxeUpload, FormatSelect, FormatTreeSelect, FormatNumberInput |  | 渲染器名称 |
| columns[].cellRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].cellRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |
| columns[].cellRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |
| columns[].cellRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |
| columns[].cellRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |
| columns[].cellRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].cellRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| columns[].cellRender.showNegativeStatus | boolean | false |  | 4.11.5 | 当值为负数时，自动显示为红色（仅用于特殊组件） |
| columns[].rules | array |  |  | 4.19.2 |  |
| columns[].rules[].field | string |  |  |  |  |
| columns[].rules[].required | boolean | false |  |  | 是否必填 |
| columns[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| columns[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| columns[].rules[].type | string | string | number, string, array |  | 数据校验的类型 |
| columns[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| columns[].rules[].validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| columns[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| columns[].rules[].trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） |
| columns[].rules[].maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| columns[].editRender | any |  |  |  |  |
| columns[].editRender.name | string |  | input, textarea, select, VxeInput, VxeSelect, VxeSwitch, VxeDatePicker, VxeDateRangePicker, VxeNumberInput, VxeTreeSelect, VxeTableSelect, VxeIconPicker, VxeColorPicker |  | 渲染器名称 |
| columns[].editRender.enabled | boolean | true |  |  | 是否启用 |
| columns[].editRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].editRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |
| columns[].editRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |
| columns[].editRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |
| columns[].editRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |
| columns[].editRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].editRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| columns[].editRender.autofocus | String |  |  |  | 请使用 autoFocus |
| columns[].editRender.autoFocus | boolean \| string |  |  | 4.8.12 | 如果是自定义渲染可以指定聚焦的选择器,例如 .my-input |
| columns[].editRender.autoselect | boolean | false |  |  | 请使用 autoSelect |
| columns[].editRender.autoSelect | boolean | false |  | 4.7.66 | 是否在激活编辑之后自动选中输入框内容 |
| columns[].editRender.defaultValue | any \| ({ column }) => any | null |  |  | 默认值（插入数据时列的默认值） |
| columns[].editRender.immediate | boolean | false |  |  | 输入值实时同步更新（默认情况下单元格编辑的值只会在被触发时同步，如果需要实时同步可以设置为 true） |
| columns[].editRender.placeholder | string |  |  | 4.0.5 | 单元格占位符，但单元格为空值时显示的占位符 |
| columns[].editRender.showNegativeStatus | boolean | false |  | 4.11.5 | 当值为负数时，自动显示为红色（仅用于特殊组件） |
| columns[].contentRender | any |  |  |  |  |
| columns[].contentRender.name | string |  |  |  | 渲染器名称 |
| columns[].contentRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].contentRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].treeNode | boolean | false |  |  |  |
| columns[].params | any |  |  |  |  |
| columns[].colId | string \| number |  |  |  | 自定义列的唯一主键（注：列主键必须确保唯一，操作不正确将导致出现问题） |
| columns[].children | Array<ColumnConfig> |  |  |  | 表头分组 |
| columns[].slots |  |  |  |  | 插槽 |
| columns[].slots.default | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 自定义显示内容模板 |
| columns[].slots.header | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, firstFilterOption, fixed} |  | *,4.10.1 | 自定义表头内容的模板 |
| columns[].slots.footer | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, items, fixed} |  |  | 自定义表尾内容的模板（只有传 footerData 才有对应参数 row, rowIndex, $rowIndex） |
| columns[].slots.title | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, fixed} |  | 4.0.15 | 只对 type=checkbox,radio 有效，自定义标题模板 |
| columns[].slots.checkbox | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, indeterminate, fixed} |  | 4.0.15 | 只对 type=checkbox 有效，自定义复选框模板 |
| columns[].slots.radio | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, fixed} |  | 4.0.15 | 只对 type=radio 有效，自定义单选框模板 |
| columns[].slots.content | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, fixed} |  |  | 只对 type=expand 有效，自定义展开后的内容模板 |
| columns[].slots.groupContent | string \| ((params) => JSX) | { groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 4.15.10 |  |
| columns[].slots.groupValues | string \| ((params) => JSX) | { aggValue, groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 4.17.33 |  |
| columns[].slots.filter | string \| ((params) => JSX) | {option, column, columnIndex, $columnIndex, fixed} |  |  | 只对 filter-render 启用时有效，自定义筛选模板 |
| columns[].slots.edit | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 只对 edit-render 启用时有效，自定义可编辑组件模板 |
| columns[].slots.valid | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, rule, content} |  | 4.5.20 | 只对 edit-rules 与 edit-render 启用时有效，自定义校验提示模板 |
| data | any[] |  |  |  |  |
| height | number \| string |  | %, px |  |  |
| min-height | number \| string | 默认 144，继承 setConfig.table.minHeight | %, px | 4.5.0 | 表格最小高度 |
| max-height | number \| string |  | %, px |  |  |
| auto-resize | boolean | 默认 true，继承 setConfig.table.autoResize |  |  |  |
| sync-resize | boolean \| string \| number |  |  |  |  |
| resizable | boolean | 默认 false，继承 setConfig.table.resizable |  |  | 已废弃，被 column-config.resizable 替换 |
| stripe | boolean | 默认 false，继承 setConfig.table.stripe |  |  |  |
| border | boolean \| string | 默认 false，继承 setConfig.table.border | default（默认）, full（完整边框）, outer（外边框）, inner（内边框）, none（无边框） |  |  |
| padding | boolean | 默认 true，继承 setConfig.table.padding |  | 4.7.82 |  |
| round | boolean | 默认 false，继承 setConfig.table.round |  |  |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| loading | boolean | true |  |  |  |
| align | string | left | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| header-align | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| footer-align | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| show-header | boolean | false |  |  |  |
| highlight-current-row | boolean | false |  |  | 已废弃，被 row-config.isCurrent 替换 |
| highlight-hover-row | boolean | false |  |  | 已废弃，被 row-config.isHover 替换 |
| highlight-current-column | boolean | false |  |  | 已废弃，被 column-config.isCurrent 替换 |
| highlight-hover-column | boolean | false |  |  | 已废弃，被 column-config.isHover 替换 |
| row-class-name | string \| (({ row, rowIndex, $rowIndex }) => any) |  |  |  |  |
| cell-class-name | string \| (({ row, rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| header-row-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| header-cell-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| footer-row-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| footer-cell-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| cell-style | any \| (({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| header-cell-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| footer-cell-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| row-style | any \| (({ row, rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| header-row-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| footer-row-style | any \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| show-footer | boolean | false |  |  |  |
| footer-data | any[] |  |  | 4.5.22 |  |
| footer-method | ({ columns, data }) => any[][] |  |  |  |  |
| show-custom-header | boolean | false |  | 4.16.2 |  |
| merge-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |
| merge-header-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 4.16.2 |  |
| merge-footer-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 4.16.2 |  |
| merge-footer-items | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |
| span-method | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  |
| footer-span-method | ({ $rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  |
| show-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| show-header-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| show-footer-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| column-key | boolean | false |  |  | 已废弃，被 column-config.useKey 替换 |
| row-key | boolean | false |  |  | 已废弃，被 row-config.useKey 替换 |
| row-id | string | 默认 _X_ROW_KEY，继承 setConfig.table.rowId |  |  | 已废弃，被 row-config.keyField 替换 |
| keep-source | boolean | 默认 false，继承 setConfig.table.keepSource |  |  |  |
| column-config | any | 继承 setConfig.table.columnConfig |  |  | 列配置信息 |
| column-config.useKey | boolean | false |  | 4.2.0 | 是否需要为每一列的 VNode 设置 key 属性 |
| column-config.isCurrent | boolean | false |  | 4.1.5 | 当鼠标点击列头时，是否要高亮当前列 |
| column-config.currentMethod | ({ column }) => boolean |  |  | 4.7.45 | 已废弃，请使用 current-column-config.beforeSelectMethod |
| column-config.isHover | boolean | false |  | 4.1.5 | 当鼠标移到列头时，是否要高亮当前头 |
| column-config.resizable | boolean |  | false | 4.1.0 | 每一列是否启用列宽调整 |
| column-config.width | number, string |  | auto, px, % |  | 每一列的宽度 |
| column-config.minWidth | number, string |  | auto, px, % |  | 每一列的最小宽度 |
| column-config.autoOptions | object |  |  | 4.14.0 | 用于 column.width=auto \| column.min-width=auto 自适应单元格宽度参数 |
| column-config.autoOptions.isCalcHeader | boolean | true |  |  |  |
| column-config.autoOptions.isCalcBody | boolean | true |  |  |  |
| column-config.autoOptions.isCalcFooter | boolean | true |  |  |  |
| column-config.maxFixedSize | number | 4 |  | 4.5.0 | 冻结列允许设置的最大数量（如果是分组，则一个分组算一个） |
| column-config.maxWidth | number, string |  | px, % | 4.19.6 | 每一列的最大宽度 |
| column-config.drag | boolean | false |  | 4.9.0 |  |
| column-config.headerExportMethod | ({ column, options }) => string |  |  | 4.5.0 | 每一列的自定义表头单元格数据导出方法，返回自定义的标题 |
| column-config.exportMethod | ({ row, column }) => string |  |  | 4.5.0 | 每一列的自定义单元格数据导出方法，返回自定义的值 |
| column-config.footerExportMethod | ({ items, _columnIndex }) => string |  |  | 4.5.0 | 每一列的自定义表尾单元格数据导出方法，返回自定义的值 |
| current-column-config | any | 继承 setConfig.table.currentColumnConfig |  | 4.12.0 | 当前列配置信息 |
| current-column-config.trigger | string | default | default,header,cell,manual |  | 触发方式 |
| current-column-config.strict | boolean | true |  | 4.18.0 |  |
| current-column-config.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮列 |
| current-column-config.beforeSelectMethod | ({ selected, column }) => boolean |  |  | 4.13.0 |  |
| cell-config | any | 继承 setConfig.table.cellConfig |  | 4.8.0 |  |
| cell-config.padding | boolean | true |  | 4.10.6 |  |
| cell-config.padding.top | boolean |  |  | 4.21.2 |  |
| cell-config.padding.bottom | boolean |  |  | 4.21.2 |  |
| cell-config.padding.left | boolean |  |  | 4.21.2 |  |
| cell-config.padding.right | boolean |  |  | 4.21.2 |  |
| cell-config.height | number |  |  | 4.10.6 |  |
| cell-config.minHeight | number |  |  | 4.21.0 |  |
| cell-config.maxHeight | number |  |  | 4.21.0 |  |
| cell-config.verticalAlign | string | center | top, center |  |  |
| header-cell-config | any | 继承 setConfig.table.headerCellConfig |  | 4.10.6 |  |
| header-cell-config.padding | boolean | true |  |  |  |
| header-cell-config.padding.top | boolean |  |  | 4.21.2 |  |
| header-cell-config.padding.bottom | boolean |  |  | 4.21.2 |  |
| header-cell-config.padding.left | boolean |  |  | 4.21.2 |  |
| header-cell-config.padding.right | boolean |  |  | 4.21.2 |  |
| header-cell-config.height | number |  |  |  |  |
| footer-cell-config | any | 继承 setConfig.table.footerCellConfig |  | 4.10.6 |  |
| footer-cell-config.padding | boolean | true |  |  |  |
| footer-cell-config.padding.top | boolean |  |  | 4.21.2 |  |
| footer-cell-config.padding.bottom | boolean |  |  | 4.21.2 |  |
| footer-cell-config.padding.left | boolean |  |  | 4.21.2 |  |
| footer-cell-config.padding.right | boolean |  |  | 4.21.2 |  |
| footer-cell-config.height | number |  |  |  |  |
| row-config | any | 继承 setConfig.table.rowConfig |  | 4.1.1 | 行配置信息 |
| row-config.useKey | boolean | false |  | 4.2.0 | 是否需要为每一行的 VNode 设置 key 属性 |
| row-config.keyField | string | _X_ROW_KEY |  | 4.2.0 | 自定义行数据唯一主键的字段名（默认自动生成） |
| row-config.createKeyMethod | ({ row, keyField }) => string |  |  | 4.18.0 |  |
| row-config.isCurrent | boolean | false |  | 4.1.5 | 当鼠标点击行时，是否要高亮当前行 |
| row-config.currentMethod | ({ row }) => boolean |  |  | 4.7.45 | 已废弃，请使用 current-row-config.beforeSelectMethod |
| row-config.isHover | boolean | false |  | 4.1.5 | 当鼠标移到行时，是否要高亮当前行 |
| row-config.height | number |  |  |  | 只对 show-overflow 有效，每一行的高度 |
| row-config.drag | boolean | false |  | 4.8.1 |  |
| row-config.resizable | boolean | false |  | 4.10.6 |  |
| current-row-config | any | 继承 setConfig.table.currentRowConfig |  | 4.12.0 | 当前行配置信息 |
| current-row-config.trigger | string | default | default,row,manual |  | 触发方式 |
| current-row-config.strict | boolean | true |  | 4.18.0 |  |
| current-row-config.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮行 |
| current-row-config.beforeSelectMethod | ({ selected, row }) => boolean |  |  | 4.13.0 |  |
| aggregate-config | any | 继承 setConfig.table.aggregateConfig |  | 4.13.35 | 数据聚合配置项 |
| aggregate-config.groupFields | string[] |  |  |  |  |
| aggregate-config.placement | string | left | left,right,top,bottom | 4.19.1 |  |
| aggregate-config.padding | boolean | true |  |  |  |
| aggregate-config.accordion | boolean | false |  |  |  |
| aggregate-config.rowField | string | id |  |  |  |
| aggregate-config.mode | string | default | default,column,combined | 4.13.33 |  |
| aggregate-config.trigger | string | default | default,cell,row,manual |  |  |
| aggregate-config.indent | number |  |  |  |  |
| aggregate-config.expandAll | boolean | false |  | 4.15.0 |  |
| aggregate-config.expandGroupFields | string[] |  |  | 4.15.0 |  |
| aggregate-config.showIcon | boolean | true |  |  |  |
| aggregate-config.showAggFuncTitle | boolean | true |  | 4.13.48 |  |
| aggregate-config.initialAggFuncMethod | ({ column }) => string |  |  | 4.13.48 |  |
| aggregate-config.maxGroupSize | number | 4 |  | 4.13.48 |  |
| aggregate-config.includeGroupFields | string[] |  |  | ExtendPivotTable@4.0.0 |  |
| aggregate-config.excludeGroupFields | string[] |  |  | ExtendPivotTable@4.0.0 |  |
| aggregate-config.includeValuesFields | string[] |  |  | ExtendPivotTable@4.0.0 |  |
| aggregate-config.excludeValuesFields | string[] |  |  | ExtendPivotTable@4.0.0 |  |
| aggregate-config.showTotal | boolean | false |  |  |  |
| aggregate-config.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => number |  |  |  |  |
| aggregate-config.calcValuesMethod | ({ groupField, groupColumn, groupValue, aggValue, childCount, children }) => number |  |  | 4.13.35 |  |
| aggregate-config.formatValuesMethod | ({ aggValue, groupField, groupColumn, groupValue, aggValue, childCount, children }) => number \| string |  |  | 4.17.22 |  |
| aggregate-config.contentMethod | ({ groupField, groupColumn, groupValue, children }) => number \| string |  |  |  |  |
| row-group-config | any | 继承 setConfig.table.rowGroupConfig |  | 4.13.6 |  |
| row-group-config.groupFields | string[] |  |  |  |  |
| row-group-config.padding | boolean | true |  |  |  |
| row-group-config.accordion | boolean | false |  |  |  |
| row-group-config.rowField | string | id |  |  |  |
| row-group-config.mode | string | default | default,column | 4.13.33 |  |
| row-group-config.trigger | string | default | default,cell,row,manual |  |  |
| row-group-config.indent | number |  |  |  |  |
| row-group-config.showIcon | boolean | true |  |  |  |
| row-group-config.showTotal | boolean | false |  |  |  |
| row-group-config.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  |  |  |
| row-group-config.countFields | string[] |  | d | 4.13.33 |  |
| row-group-config.countMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  | 4.13.33 |  |
| row-group-config.contentMethod | ({ groupField, groupColumn, groupValue, children }) => string |  |  |  |  |
| resize-config | Object | 继承 setConfig.table.resizeConfig |  | 4.3.11 | 响应式布局配置项 |
| resize-config.refreshDelay | number | 250 |  |  | 只对 auto-resize 有效，刷新延时，当父容器发生变化时，至少多少毫秒刷新布局 |
| resizable-config | Object | 继承 setConfig.table.resizableConfig |  |  |  |
| resizable-config.dragMode | string | auto | auto,fixed | 4.9.13 | 拖拽模式，如果是列宽拖拽，则支持自适应和固定模式 |
| resizable-config.isAllRowDrag | boolean | false |  | 4.10.6 | 所有单元格默认允许拖拽调整行高 |
| resizable-config.isAllColumnDrag | boolean | false |  | 4.10.6 | 所有单元格默认允许拖拽调整列宽 |
| resizable-config.showDragTip | boolean | false |  | 4.9.13 | 显示列宽拖拽提示，拖拽过程中实时显示列宽 |
| resizable-config.isDblclickAutoWidth | boolean | false |  | 4.10.1 | 双击自适应列宽，启用后双击拖拽线，自动根据整列的内容自适应调整列宽 |
| resizable-config.isDblclickAutoHeight | boolean | false |  | 4.10.6 | 双击自适应行高，启用后双击拖拽线，自动根据整列的内容自适应调整行高 |
| resizable-config.isSyncAutoWidth | boolean | true |  | ExtendCellArea@4.2.3 | 当拖拽调整列宽时，是否自动同步更新所选区域的所有列宽 |
| resizable-config.isSyncAutoHeight | boolean | true |  | ExtendCellArea@4.2.3 | 当拖拽调整行高时，是否自动同步更新所选区域的所有行高 |
| resizable-config.minWidth | number \| string \| (({ $table, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  |  | 列宽拖动的最小宽度 |
| resizable-config.maxWidth | number \| string \| (({ $table, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 4.19.5 | 列宽拖动的最大宽度 |
| resizable-config.minHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 4.17.0 |  |
| resizable-config.maxHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 4.17.0 |  |
| seq-config | any | 继承 setConfig.table.seqConfig |  |  |  |
| seq-config.startIndex | number | 0 |  |  | 已废弃，请使用 seqMethod |
| seq-config.seqMethod | ({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, $columnIndex, $table }) => string\| number |  |  |  | 自定义序号的方法，返回处理后的值 |
| sort-config | any | 继承 setConfig.table.sortConfig |  |  |  |
| sort-config.ascTitle | string |  |  | 4.11.23 | 个性化列头升级按钮的 title 提示语 |
| sort-config.descTitle | string |  |  | 4.11.23 | 个性化列头倒序按钮的 title 提示语 |
| sort-config.defaultSort | any \| any[] |  |  |  | 默认排序（只会在初始化时被触发一次） |
| sort-config.defaultSort.field | string |  |  |  | 列字段名 |
| sort-config.defaultSort.order | string |  | asc（升序）,desc（降序）, null |  | 排序方式 |
| sort-config.orders | string[] | ['asc', 'desc', 'null'] | asc, desc, null |  | 自定义轮转顺序 |
| sort-config.sortMethod | ({ data, sortList, $table }) => any[] |  |  |  | 全局排序方法，当触发排序时会调用该函数，返回排序后的列表 |
| sort-config.multiple | boolean | false |  |  | 是否启用多列组合筛选 |
| sort-config.chronological | boolean | false |  | 4.2.1 | 只对 multiple 有效，是否按照先后触发顺序进行排序 |
| sort-config.remote | boolean | false |  |  | 所有列是否使用服务端排序，如果设置为 true 则不会对数据进行处理 |
| sort-config.allowClear | boolean | true |  | 4.10.6 | 只对 allowBtn 有效，是否启用当点击排序图标时，如果与当前一致，则取消排序 |
| sort-config.trigger | string | default | default（点击按钮触发）, cell（点击表头触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| sort-config.allowBtn | boolean | true |  | 4.10.6 | 是否允许点击排序图标进行操作 |
| sort-config.isDeep | boolean | true |  | 4.18.9 |  |
| sort-config.showIcon | boolean | true |  |  | 是否显示列头排序图标 |
| sort-config.iconVisibleMethod | ({ column }) => boolean |  |  | 4.10.1 | 排序按钮图标的显示方法，该方法的返回值用于决定该列是否显示排序按钮图标 |
| sort-config.iconLayout | string | vertical | vertical,horizontal | 4.5.21 | 图标布局方式，支持纵向和横向 |
| sort-config.iconAsc | string |  |  |  | 自定义升序的图标 |
| sort-config.iconDesc | string |  |  |  | 自定义降序的图标 |
| drag-config | any |  |  | 4.8.1 | 拖拽配置信息 |
| drag-config.showRowIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |
| drag-config.rowDisabledMethod | ({ row }) => boolean |  |  | 4.8.2 | 是否禁用拖拽按钮 |
| drag-config.rowVisibleMethod | ({ row }) => boolean |  |  | 4.8.2 | 是否显示拖拽按钮 |
| drag-config.dragStartMethod | ({ row, column }) => boolean |  |  | 4.8.2 |  |
| drag-config.dragEndMethod | ({ newRow, oldRow }) => boolean |  |  | 4.8.2 |  |
| row-drag-config | any | 继承 setConfig.table.rowDragConfig |  | 4.9.0 | 行拖拽配置信息 |
| row-drag-config.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |
| row-drag-config.showDragTip | boolean | true |  | 4.10.9 | 显示拖拽提示，拖拽过程中显示信息 |
| row-drag-config.trigger | string | default | default,cell | 4.9.28 | 触发拖拽方式 |
| row-drag-config.isPeerDrag | boolean | false |  | 4.10.0 | 只对 tree-config 启用有效，是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |
| row-drag-config.isCrossDrag | boolean | false |  | 4.9.19 | 只对 tree-config 启用有效，是否允许同级/跨层行拖拽，用于树结构，启用后允许跨层级拖拽（除了上级拖到子级） |
| row-drag-config.isToChildDrag | boolean | false |  | 4.9.21 | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许拖拽成目标行的子级 |
| row-drag-config.isSelfToChildDrag | boolean | false |  | 4.9.19 | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许将自己拖拽到子级行中 |
| row-drag-config.isAutoLazyLoadToChild | boolean | false |  | 4.23.5 | 只对 tree-config 和 tree-config.lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级 |
| row-drag-config.isAutoExpandToChild | boolean | false |  | 4.23.5 | 需要 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |
| row-drag-config.isCrossTableDrag | boolean | false |  | 4.16.0 | 是否允许在不同表格之间进行拖拽 |
| row-drag-config.showGuidesStatus | boolean | true |  | 4.9.19 | 是否显示拖拽辅助状态显示 |
| row-drag-config.disabledMethod | ({ row }) => boolean |  |  |  | 是否禁用拖拽按钮 |
| row-drag-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否显示拖拽按钮 |
| row-drag-config.animation | boolean | true |  | 4.9.29 | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |
| row-drag-config.dragStartMethod | ({ row, column }) => boolean |  |  |  |  |
| row-drag-config.dragEndMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  |  |
| row-drag-config.dragToChildMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => boolean |  |  | 4.10.6 |  |
| column-drag-config | any | 继承 setConfig.table.columnDragConfig |  | 4.9.0 | 拖拽配置信息 |
| column-drag-config.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |
| column-drag-config.showDragTip | boolean | true |  | 4.10.9 | 显示拖拽提示，拖拽过程中显示信息 |
| column-drag-config.trigger | string | default | default,cell | 4.9.28 | 触发拖拽方式 |
| column-drag-config.isPeerDrag | boolean | false |  | 4.10.0 | 用于分组表头，是否允许同级列拖拽，启用后允许同层级列之间进行拖拽 |
| column-drag-config.isCrossDrag | boolean | false |  | 4.9.24 | 需要 isCrossDrag，用于分组表头，是否同级/跨层列拖拽，启用后允许跨拖拽列拖拽（除了上级拖到子级） |
| column-drag-config.isToChildDrag | boolean | false |  | 4.9.24 | 需要 isCrossDrag，是否允许拖拽成目标列的子级 |
| column-drag-config.isSelfToChildDrag | boolean | false |  | 4.9.24 | 用于分组表头，是否允许将自己拖拽到子孙列中 |
| column-drag-config.showGuidesStatus | boolean | true |  | 4.9.19 | 是否显示拖拽辅助状态显示 |
| column-drag-config.disabledMethod | ({ column }) => boolean |  |  |  | 是否禁用拖拽按钮 |
| column-drag-config.visibleMethod | ({ column }) => boolean |  |  | 4.8.2 | 是否显示拖拽按钮 |
| column-drag-config.animation | boolean | true |  | 4.9.29 | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |
| column-drag-config.dragStartMethod | ({ column }) => boolean |  |  | 4.8.2 |  |
| column-drag-config.dragEndMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  | 4.8.2 |  |
| column-drag-config.dragToChildMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => boolean |  |  | 4.10.6 |  |
| filter-config | any | 继承 setConfig.table.filterConfig |  |  |  |
| filter-config.isEvery | boolean | true |  | 4.12.0 | 是否精确筛选到每一行，默认情况下是父级被匹配到则所有子级也被匹配；如果传 true 则会对每一行进行筛选 |
| filter-config.remote | boolean |  |  |  | 所有列是否使用服务端筛选，如果设置为 true 则不会对数据进行处理 |
| filter-config.filterMethod | ({ options, values, cellValue, row, column }) => boolean |  |  |  | 全局筛选方法，当触发筛选时会调用该函数，返回是否有效 |
| filter-config.showIcon | boolean | true |  |  | 是否显示列头筛选图标 |
| filter-config.isDeep | boolean | true |  | 4.18.9 |  |
| filter-config.iconVisibleMethod | ({ column }) => boolean |  |  | 4.10.1 | 筛选按钮图标的显示方法，该方法的返回值用于决定该列是否显示筛选按钮图标 |
| filter-config.iconNone | string |  |  |  | 自定义无条件时显示的图标 |
| filter-config.iconMatch | string |  |  |  | 自定义带条件时显示的图标 |
| filter-config.confirmButtonText | string |  |  | 4.5.19 | 自定义确认按钮文本 |
| filter-config.resetButtonText | string |  |  | 4.5.19 | 自定义重置按钮文本 |
| filter-config.className | string |  |  | 4.16.16 |  |
| filter-config.destroyOnClose | boolean | true |  | 4.9.31 | 在筛选面板被关闭时是否销毁内容 |
| filter-config.maxHeight | number | 320 |  | 4.18.3 |  |
| filter-config.zIndex | number |  |  | 4.18.3 |  |
| filter-config.transfer | boolean | false |  | 4.13.2 |  |
| floating-filter-config | any | 继承 setConfig.table.floatingFilterConfig |  | 4.17.0 |  |
| floating-filter-config.enabled | boolean | false |  |  |  |
| floating-filter-config.floatingFilters | boolean | false |  |  |  |
| floating-filter-config.position | string | bottom | top,bottom | 4.25.15 |  |
| floating-filter-config.rowClassName | string |  |  | 4.19.15 |  |
| floating-filter-config.cellClassName | string |  |  | 4.19.15 |  |
| export-config | any | 继承 setConfig.table.exportConfig |  |  |  |
| export-config.enabled | boolean | false |  | 4.23.0 |  |
| export-config.filename | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 文件名 |
| export-config.sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| export-config.type | string | csv | csv, html, xml, txt |  | 文件类型 |
| export-config.types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |
| export-config.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| export-config.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |
| export-config.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| export-config.message | boolean | true |  |  | 是否显示内置的消息提示 |
| export-config.isHeader | boolean | true |  |  | 是否需要表头 |
| export-config.isTitle | boolean | true |  | 4.12.5 | 是否显示列标题 |
| export-config.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| export-config.isFooter | boolean | true |  |  | 是否需要表尾 |
| export-config.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| export-config.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| export-config.isTreeAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有树层级 |
| export-config.isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有分组层级 |
| export-config.download | boolean | true |  |  | 是否马上下载，如果设置为 false 则通过返回结果为内容的 Promise |
| export-config.data | any[] |  |  |  | 指定数据 |
| export-config.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| export-config.extraFields | string[] |  |  | 4.20.6 |  |
| export-config.includeFields | string[] |  |  | 4.9.30 | 用于指定哪些列 |
| export-config.excludeFields | string[] |  |  | 4.9.30 | 用于排除指定列 |
| export-config.checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| export-config.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| export-config.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| export-config.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| export-config.remote | boolean | false |  |  | 是否服务端导出 |
| export-config.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| export-config.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| export-config.sheetMethod | ({ options, workbook, worksheet }) => void |  |  | 2.10.9 | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |
| export-config.exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |
| export-config.beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |
| export-config.afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |
| export-config.modelOptions |  |  |  | 4.21.0 |  |
| export-config.modelOptions.title | string | 消息提示 |  |  |  |
| export-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| export-config.modelOptions.showFooter | boolean | false |  |  |  |
| export-config.modelOptions.mask | boolean | true |  |  |  |
| export-config.modelOptions.resize | boolean | false |  |  |  |
| export-config.modelOptions.width | number \| string |  |  |  |  |
| export-config.modelOptions.height | number \| string |  |  |  |  |
| export-config.modelOptions.position | any |  | center,top-left,top-right |  |  |
| export-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| export-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| export-config.modelOptions.fullscreen | boolean | false |  |  |  |
| export-config.modelOptions.remember | boolean | false |  |  |  |
| export-config.settingOptions |  |  |  | 4.21.0 |  |
| export-config.settingOptions.showFileName | boolean |  |  |  |  |
| export-config.settingOptions.showSheet | boolean |  |  |  |  |
| export-config.settingOptions.showType | boolean |  |  |  |  |
| export-config.settingOptions.showMode | boolean |  |  |  |  |
| export-config.settingOptions.showColumn | boolean |  |  |  |  |
| export-config.settingOptions.showWidthMode | boolean |  |  |  |  |
| export-config.settingOptions.showParameter | boolean |  |  |  |  |
| export-config.params | any |  |  | 4.8.0 |  |
| export-config.slots |  |  |  | 4.8.0 |  |
| export-config.slots.top |  | { options, params } |  |  |  |
| export-config.slots.bottom |  | { options, params } |  |  |  |
| export-config.slots.footer |  | { options, params } |  |  |  |
| export-config.slots.parameter |  | { options, params } |  |  |  |
| export-config.slots.default |  | { options, params } |  |  |  |
| import-config | any | 继承 setConfig.table.importConfig |  |  |  |
| import-config.enabled | boolean | false |  | 4.23.0 |  |
| import-config.mode | string | insertTop | covering, insertBottom, insertTop | 4.7.50,4.7.57 | 导入数据的方式 |
| import-config.message | boolean | true |  |  | 是否显示内置的消息提示 |
| import-config.types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |
| import-config.encoding | string | utf-8 |  | 4.2.1 | 导入的文件的编码类型 |
| import-config.remote | boolean | false |  |  | 是否服务端导入 |
| import-config.importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |
| import-config.beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |
| import-config.afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |
| import-config.modelOptions |  |  |  | 4.21.0 |  |
| import-config.modelOptions.title | string | 消息提示 |  |  |  |
| import-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| import-config.modelOptions.showFooter | boolean | false |  |  |  |
| import-config.modelOptions.mask | boolean | true |  |  |  |
| import-config.modelOptions.resize | boolean | false |  |  |  |
| import-config.modelOptions.width | number \| string |  |  |  |  |
| import-config.modelOptions.height | number \| string |  |  |  |  |
| import-config.modelOptions.position | any |  | center,top-left,top-right |  |  |
| import-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| import-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| import-config.modelOptions.fullscreen | boolean | false |  |  |  |
| import-config.modelOptions.remember | boolean | false |  |  |  |
| import-config.settingOptions |  |  |  | 4.21.0 |  |
| import-config.settingOptions.showMode | boolean |  |  |  |  |
| import-config.params | any |  |  | 4.8.0 |  |
| import-config.slots |  |  |  | 4.8.0 |  |
| import-config.slots.top |  | { options, params } |  |  |  |
| import-config.slots.bottom |  | { options, params } |  |  |  |
| import-config.slots.footer |  | { options, params } |  |  |  |
| import-config.slots.default |  | { options, params } |  |  |  |
| print-config | any | 继承 setConfig.table.printConfig |  |  |  |
| print-config.enabled | boolean | false |  | 4.23.0 |  |
| print-config.sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| print-config.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| print-config.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |
| print-config.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| print-config.isHeader | boolean | true |  |  | 是否需要表头 |
| print-config.isTitle | boolean | true |  | 4.12.5 | 是否显示列标题 |
| print-config.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| print-config.isFooter | boolean | true |  |  | 是否需要表尾 |
| print-config.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| print-config.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| print-config.isTreeAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有树层级 |
| print-config.isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有分组层级 |
| print-config.data | any[] |  |  |  | 指定数据 |
| print-config.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| print-config.extraFields | string[] |  |  | 4.20.6 |  |
| print-config.includeFields | string[] |  |  | 4.9.30 | 用于指定哪些列 |
| print-config.excludeFields | string[] |  |  | 4.9.30 | 用于排除指定列 |
| print-config.checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| print-config.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| print-config.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| print-config.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| print-config.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| print-config.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| print-config.modelOptions |  |  |  | 4.21.0 |  |
| print-config.modelOptions.title | string | 消息提示 |  |  |  |
| print-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| print-config.modelOptions.showFooter | boolean | false |  |  |  |
| print-config.modelOptions.mask | boolean | true |  |  |  |
| print-config.modelOptions.resize | boolean | false |  |  |  |
| print-config.modelOptions.width | number \| string |  |  |  |  |
| print-config.modelOptions.height | number \| string |  |  |  |  |
| print-config.modelOptions.position | any |  | center,top-left,top-right |  |  |
| print-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| print-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| print-config.modelOptions.fullscreen | boolean | false |  |  |  |
| print-config.modelOptions.remember | boolean | false |  |  |  |
| print-config.settingOptions |  |  |  | 4.21.0 |  |
| print-config.settingOptions.showFileName | boolean |  |  |  |  |
| print-config.settingOptions.showSheet | boolean |  |  |  |  |
| print-config.settingOptions.showType | boolean |  |  |  |  |
| print-config.settingOptions.showMode | boolean |  |  |  |  |
| print-config.settingOptions.showColumn | boolean |  |  |  |  |
| print-config.settingOptions.showWidthMode | boolean |  |  |  |  |
| print-config.settingOptions.showParameter | boolean |  |  |  |  |
| print-config.params | any |  |  | 4.8.0 |  |
| print-config.slots |  |  |  | 4.8.0 |  |
| print-config.slots.top |  | { options, params } |  |  |  |
| print-config.slots.bottom |  | { options, params } |  |  |  |
| print-config.slots.footer |  | { options, params } |  |  |  |
| print-config.slots.parameter |  | { options, params } |  |  |  |
| print-config.slots.default |  | { options, params } |  |  |  |
| print-config.widthMode | string | default | default,auto,scale | 4.20.3 |  |
| print-config.content | string |  |  |  | 自定义打印的内容 |
| print-config.beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| print-config.printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| print-config.afterPrintMethod | ({ content, options }) => string |  |  | v4.21.0 | 该函数会在打印之后触发 |
| radio-config | any | 继承 setConfig.table.radioConfig |  |  |  |
| radio-config.strict | boolean | true |  | 4.0.22 | 严格模式，选中后不能取消 |
| radio-config.reserve | boolean | false |  |  | 是否保留勾选状态，例如：数据被刷新或者分页之后还保留之前选中的状态（需要有 row-config.keyField） |
| radio-config.labelField | string |  |  |  | 单选框显示的字段名，可以直接显示在单选框中 |
| radio-config.checkRowKey | string |  |  |  | 默认选中指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| radio-config.visibleMethod | ({ row }) => boolean |  |  | 4.1.3 | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 radio 是否显示 |
| radio-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许选中的方法，该方法，的返回值用来决定这一行的 radio 是否可以选中 |
| radio-config.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| radio-config.highlight | boolean | false |  |  | 高亮选中行 |
| checkbox-config | any | 继承 setConfig.table.checkboxConfig |  |  |  |
| checkbox-config.headerTitle | string |  |  | 4.11.23 | 个性化列头复选框的 title 提示语 |
| checkbox-config.labelField | string |  |  |  | 复选框显示的字段名，可以直接显示在复选框中 |
| checkbox-config.checkField | string |  |  |  | 绑定选中属性（行数据中必须存在该字段，否则无效） |
| checkbox-config.indeterminateField | string |  |  | 4.5.0 | 绑定半选属性（行数据中必须存在该字段，否则无效） |
| checkbox-config.showHeader | boolean | true |  |  | 是否显示全选按钮（如果 checkStrictly=true 则默认为 false） |
| checkbox-config.checkAll | boolean | false |  |  | 默认勾选所有（只会在初始化时被触发一次） |
| checkbox-config.checkRowKeys | string[] |  |  |  | 默认勾选指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| checkbox-config.checkStrictly | boolean | false |  |  | 是否严格的遵循父子不互相关联的做法 |
| checkbox-config.strict | boolean | true |  |  | 严格模式，当数据为空或全部禁用时，列头的复选框为禁用状态 |
| checkbox-config.visibleMethod | ({ row }) => boolean |  |  | 4.1.3 | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否显示 |
| checkbox-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否可以勾选 |
| checkbox-config.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| checkbox-config.highlight | boolean | false |  |  | 高亮勾选行 |
| checkbox-config.reserve | boolean | false |  |  | 是否保留勾选状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前选中的状态（需要有 row-config.keyField） |
| checkbox-config.range | boolean | false |  |  | 开启复选框范围选择功能（启用后通过鼠标在复选框的列内滑动选中或取消指定行） |
| checkbox-config.isShiftKey | boolean | false |  | 4.5 | 开启复选框指定行选择功能（启用后通过鼠标点击和 shift 键选取指定范围的行） |
| tooltip-config | any | 继承 setConfig.table.tooltipConfig |  |  |  |
| tooltip-config.mode | string | tooltip | ellipsis,title,tooltip | 4.20.3 |  |
| tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| tooltip-config.enterDelay | number | 500 |  | 4.1.21 | 鼠标移入后延时多少才显示工具提示 |
| tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| tooltip-config.width | number |  |  | 4.16.8 |  |
| tooltip-config.height | number |  |  | 4.16.8 |  |
| tooltip-config.minWidth | number |  |  | 4.16.8 |  |
| tooltip-config.minHeight | number |  |  | 4.16.8 |  |
| tooltip-config.maxWidth | number | 600 |  | 4.16.8 |  |
| tooltip-config.maxHeight | number | 800 |  | 4.16.8 |  |
| tooltip-config.placement | number |  |  | 4.18.10 |  |
| tooltip-config.defaultPlacement | number |  |  | 4.18.10 |  |
| tooltip-config.popupClassName | number |  |  | 4.18.10 |  |
| tooltip-config.contentMethod | ({ row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| header-tooltip-config | any | 继承 setConfig.table.headerTooltipConfig |  | 4.16.11 |  |
| header-tooltip-config.mode | string | tooltip | ellipsis,title,tooltip | 4.20.3 |  |
| header-tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| header-tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| header-tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| header-tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| header-tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| header-tooltip-config.width | number |  |  |  |  |
| header-tooltip-config.height | number |  |  |  |  |
| header-tooltip-config.minWidth | number |  |  |  |  |
| header-tooltip-config.minHeight | number |  |  |  |  |
| header-tooltip-config.maxWidth | number | 600 |  |  |  |
| header-tooltip-config.maxHeight | number | 800 |  |  |  |
| header-tooltip-config.contentMethod | ({ $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| footer-tooltip-config | any | 继承 setConfig.table.footerTooltipConfig |  | 4.16.11 |  |
| footer-tooltip-config.mode | string | tooltip | ellipsis,title,tooltip | 4.20.3 |  |
| footer-tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| footer-tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| footer-tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| footer-tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| footer-tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| footer-tooltip-config.width | number |  |  |  |  |
| footer-tooltip-config.height | number |  |  |  |  |
| footer-tooltip-config.minWidth | number |  |  |  |  |
| footer-tooltip-config.minHeight | number |  |  |  |  |
| footer-tooltip-config.maxWidth | number | 600 |  |  |  |
| footer-tooltip-config.maxHeight | number | 800 |  |  |  |
| footer-tooltip-config.contentMethod | ({ items, row, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| expand-config | any | 继承 setConfig.table.expandConfig |  |  |  |
| expand-config.labelField | string |  |  |  | 展开列显示的字段名，可以直接显示在单元格中 |
| expand-config.expandAll | boolean | false |  |  | 默认展开所有行（只会在初始化时被触发一次） |
| expand-config.expandRowKeys | string[] |  |  |  | 默认展开指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| expand-config.accordion | boolean | false |  |  | 每次只能展开一行 |
| expand-config.height | number |  |  | 4.3.0 | 展开内容的高度，默认自适应高度 |
| expand-config.padding | boolean | false |  | 4.7.8 | 展开内容的内间距 |
| expand-config.indent | number |  |  | 4.13.6 |  |
| expand-config.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| expand-config.lazy | boolean | false |  |  | 是否使用懒加载 |
| expand-config.loadMethod | ({ row, rowIndex?, $rowIndex? }) => Promise<any[]> |  |  |  | 该方法用于异步加载展开后的内容 |
| expand-config.toggleMethod | ({ expanded, column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |
| expand-config.visibleMethod | ({ column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示展开按钮 |
| expand-config.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |
| expand-config.showIcon | boolean | true |  |  | 是否显示图标按钮 |
| expand-config.iconOpen | string |  |  |  | 自定义展开后显示的图标 |
| expand-config.iconClose | string |  |  |  | 自定义收起后显示的图标 |
| expand-config.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |
| tree-config | any | 继承 setConfig.table.treeConfig |  |  |  |
| tree-config.transform | string | false |  | 4.1.3 | 自动将列表转为树结构（支持虚拟滚动） |
| tree-config.rowField | string | id |  | 4.1.3 | 用于 tree-config.transform，树节点的字段名 |
| tree-config.parentField | string | parentId |  | 4.1.3 | 用于 tree-config.transform，树父节点的字段名 |
| tree-config.childrenField | string | children |  | 4.2.0 | 树子节点的字段名 |
| tree-config.children | string | children |  |  | 已废弃，请使用 childrenField |
| tree-config.padding | boolean | true |  | 4.13.6 |  |
| tree-config.seqMode | string | default | default,increasing,fixed | 4.17.0 |  |
| tree-config.indent | number |  |  |  | 树节点的缩进 |
| tree-config.showLine | boolean | false |  | 4.5.0 | 树节点的连接线 |
| tree-config.line | boolean | false |  |  | 已废弃，请使用 showLine |
| tree-config.showRootLine | boolean | true |  | 4.17.4 | 只对 showLine 有效，显示树的根节点连接线 |
| tree-config.lineType | string | solid | solid,dashed,dotted | 4.24.0 |  |
| tree-config.lineColor | string |  |  | 4.24.0 |  |
| tree-config.lineWidth | number | 1 |  | 4.24.0 |  |
| tree-config.expandAll | boolean | false |  |  | 默认展开所有子孙树节点（只会在初始化时被触发一次） |
| tree-config.expandRowKeys | string[] |  |  |  | 默认展开指定树节点（只会在初始化时被触发一次，需要有 row-config.keyField） |
| tree-config.accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |
| tree-config.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| tree-config.lazy | boolean | false |  |  | 是否使用懒加载（启用后只有指定 hasChild 字段的节点才允许被点击） |
| tree-config.hasChildField | string | hasChild |  | 4.5.0 | 只对 lazy 启用后有效，标识是否存在子节点，从而控制是否允许被点击 |
| tree-config.hasChild | string | hasChild |  |  | 已废弃，请使用 hasChildField |
| tree-config.loadMethod | ({ row }) => Promise<any[]> |  |  |  | 该方法用于异步加载子节点 |
| tree-config.visibleMethod | ({ row }) => boolean |  |  | 4.19.24 | 该方法的返回值用来决定当前行是否显示树展开按钮 |
| tree-config.toggleMethod | ({ expanded, row, column, columnIndex }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |
| tree-config.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |
| tree-config.showIcon | boolean | true |  |  | 是否显示图标按钮 |
| tree-config.iconOpen | string |  |  |  | 自定义展开后显示的图标 |
| tree-config.iconClose | string |  |  |  | 自定义收起后显示的图标 |
| tree-config.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |
| menu-config | any | 继承 setConfig.table.menuConfig |  |  |  |
| menu-config.enabled | boolean | true |  |  | 是否启用 |
| menu-config.header | any |  |  |  | 表头的右键菜单 |
| menu-config.header.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.header.options | any[][] |  |  |  | 菜单配置 |
| menu-config.header.options[].code | string |  |  |  | 菜单键值 |
| menu-config.header.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.header.options[].permissionCode | string |  |  | 4.24.11 |  |
| menu-config.header.options[].prefixConfig | string |  |  | 4.7.71 | 前缀配置项 |
| menu-config.header.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].prefixConfig.content | string |  |  |  |  |
| menu-config.header.options[].prefixConfig.className | string |  |  |  |  |
| menu-config.header.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].suffixConfig | string |  |  | 4.7.71 | 后缀配置项 |
| menu-config.header.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].suffixConfig.content | string |  |  |  |  |
| menu-config.header.options[].suffixConfig.className | string |  |  |  |  |
| menu-config.header.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.header.options[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.header.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.header.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.header.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.header.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.header.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.header.options[].children[].permissionCode | string |  |  | 4.24.11 |  |
| menu-config.header.options[].children[].prefixConfig | string |  |  | 4.7.71 | 前缀配置项 |
| menu-config.header.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].prefixConfig.content | string |  |  |  |  |
| menu-config.header.options[].children[].prefixConfig.className | string |  |  |  |  |
| menu-config.header.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].suffixConfig | string |  |  | 4.7.71 | 后缀配置项 |
| menu-config.header.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].suffixConfig.content | string |  |  |  |  |
| menu-config.header.options[].children[].suffixConfig.className | string |  |  |  |  |
| menu-config.header.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.header.options[].children[].visible | boolean | true |  |  | 是否可视 |
| menu-config.header.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.body | any |  |  |  | 内容的右键菜单 |
| menu-config.body.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.body.options | any[][] |  |  |  | 菜单配置 |
| menu-config.body.options[].code | string |  |  |  | 菜单键值 |
| menu-config.body.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.body.options[].permissionCode | string |  |  | 4.24.11 |  |
| menu-config.body.options[].prefixConfig | string |  |  | 4.7.71 | 前缀配置项 |
| menu-config.body.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].prefixConfig.content | string |  |  |  |  |
| menu-config.body.options[].prefixConfig.className | string |  |  |  |  |
| menu-config.body.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].suffixConfig | string |  |  | 4.7.71 | 后缀配置项 |
| menu-config.body.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].suffixConfig.content | string |  |  |  |  |
| menu-config.body.options[].suffixConfig.className | string |  |  |  |  |
| menu-config.body.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.body.options[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.body.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.body.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.body.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.body.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.body.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.body.options[].children[].permissionCode | string |  |  | 4.24.11 |  |
| menu-config.body.options[].children[].prefixConfig | string |  |  | 4.7.71 | 前缀配置项 |
| menu-config.body.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].prefixConfig.content | string |  |  |  |  |
| menu-config.body.options[].children[].prefixConfig.className | string |  |  |  |  |
| menu-config.body.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].suffixConfig | string |  |  | 4.7.71 | 后缀配置项 |
| menu-config.body.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].suffixConfig.content | string |  |  |  |  |
| menu-config.body.options[].children[].suffixConfig.className | string |  |  |  |  |
| menu-config.body.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.body.options[].children[].visible | boolean | true |  |  | 是否可视 |
| menu-config.body.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.footer | any |  |  |  | 表尾的右键菜单 |
| menu-config.footer.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.footer.options | any[][] |  |  |  | 菜单配置 |
| menu-config.footer.options[].code | string |  |  |  | 菜单键值 |
| menu-config.footer.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.footer.options[].permissionCode | string |  |  | 4.24.11 |  |
| menu-config.footer.options[].prefixConfig | string |  |  | 4.7.71 | 前缀配置项 |
| menu-config.footer.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].prefixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].prefixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].suffixConfig | string |  |  | 4.7.71 | 后缀配置项 |
| menu-config.footer.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].suffixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].suffixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.footer.options[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.footer.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.footer.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.footer.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.footer.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.footer.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.footer.options[].children[].permissionCode | string |  |  | 4.24.11 |  |
| menu-config.footer.options[].children[].prefixConfig | string |  |  | 4.7.71 | 前缀配置项 |
| menu-config.footer.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].prefixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].children[].prefixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].suffixConfig | string |  |  | 4.7.71 | 后缀配置项 |
| menu-config.footer.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].suffixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].children[].suffixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.footer.options[].children[].visible | boolean | true |  |  | 是否可视 |
| menu-config.footer.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.trigger | string | default | default（默认右键表格触发）, cell（右键单元格触发） |  | 触发方式 |
| menu-config.visibleMethod | ({ type, options, columns, row?, rowIndex?, column?, columnIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |
| menu-config.className | string |  |  |  | 菜单面板的 className |
| menu-config.zIndex | number |  |  | 4.18.3 |  |
| menu-config.transfer | boolean | false |  | 4.16.16 |  |
| menu-config.destroyOnClose | boolean | true |  | 4.16.16 |  |
| clip-config | any | 继承 setConfig.table.clipConfig |  | ExtendCellArea@4.0.0 |  |
| clip-config.isCopy | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用复制功能 |
| clip-config.isCut | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用剪贴功能 |
| clip-config.isPaste | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用粘贴功能 |
| clip-config.isCopyHeader | boolean | false |  | ExtendCellArea@4.5.6 |  |
| clip-config.isColgroup | boolean | false |  | ExtendCellArea@4.5.6 |  |
| clip-config.isDeepPaste | boolean | false |  | ExtendCellArea@4.0.0 | 只对 tree-config 启用有效，是否深层粘贴，用于树结构，启用后粘贴时会覆盖到子级数据进行粘贴 |
| clip-config.isAcrossRow | boolean | false |  | ExtendCellArea@4.7.0 | 只对 area-config.multiple 有效，对相同列数的跨行选取多区域进行复制 |
| clip-config.isAcrossColumn | boolean | false |  | ExtendCellArea@4.7.0 | 只对 area-config.multiple 有效，对相同行数的跨列选取多区域进行复制 |
| clip-config.isFillPaste | boolean | false |  | ExtendCellArea@4.0.0 | 是否填充粘贴，如果启用了，当被选取的粘贴单元格与粘贴单元格的行与列数量不匹配时，会将内容强制粘贴所选的单元格 |
| clip-config.isRowIncrement | boolean | false |  | ExtendCellArea@4.0.0 | 是否启用行自增，当粘贴的行数超出表格时自动插入新行 |
| clip-config.isColumnIncrement | boolean | false |  | ExtendCellArea@4.0.0 | 是否启用列自增，当粘贴的列数超出表格时自动插入新列（需要注意自增的列自字段是否定义，否则将无法响应） |
| clip-config.includeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于指定哪些列允许被复制粘贴 |
| clip-config.excludeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于排除指定列允许不允许被复制粘贴 |
| clip-config.copyToLabel | boolean | false |  | ExtendCellArea@4.8.3 |  |
| clip-config.isCopyToContent | boolean | false |  | ExtendCellArea@4.10.0 |  |
| clip-config.isTrimCopyContent | boolean | false |  | ExtendCellArea@4.10.0 |  |
| clip-config.trailingNewline | boolean | true |  | ExtendCellArea@4.13.2 |  |
| clip-config.copyHeaderMethod | ({ isCut, column, cellTitle }) => string |  |  | ExtendCellArea@4.5.9 | 重写表头单元格复制取值的方法，将表头单元格复制到剪贴板 |
| clip-config.copyMethod | ({ isCut, row, column, cellValue }) => string |  |  | ExtendCellArea@4.0.0 | 重写单元格复制取值的方法，将单元格复制到剪贴板 |
| clip-config.beforeCopyMethod | ({ isCut, activeArea, targetAreas }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格复制取值之前的方法，可以通过返回 false 阻止复制行为 |
| clip-config.afterCopyMethod | ({ isCut, targetAreas }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格复制到剪贴板之后的方法 |
| clip-config.cutMethod | ({ row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@4.0.0 | 重写单元格剪贴值清除的方法，将剪贴单元格的值清除 |
| clip-config.beforeCutMethod | ({ cutAreas, activeArea, currentAreas, clipData }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格剪贴值清除之前的方法，可以通过返回 false 阻止清除行为 |
| clip-config.afterCutMethod | ({ cutAreas, currentAreas }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格剪贴值清除之后的方法 |
| clip-config.pasteMethod | ({ isCut, row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@4.0.0 | 重写单元格粘贴赋值的方法，从剪贴板赋值到单元格 |
| clip-config.beforePasteMethod | ({ isCut, activeArea, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, clipData }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格粘贴赋值之前的方法，可以通过返回 false 阻止复制行为 |
| clip-config.afterPasteMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows, insertColumns }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格粘贴赋值之后的方法 |
| clip-config.createRowsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows }) => any[] |  |  | ExtendCellArea@4.0.0 | 只对 isRowIncrement 有效，自定义创建自增行数据的方法 |
| clip-config.createColumnsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertColumns }) => any[] |  |  | ExtendCellArea@4.0.0 | 只对 isColumnIncrement 有效，自定义创建自增列配置的方法 |
| fnr-config | any | 继承 setConfig.table.fnrConfig |  | ExtendCellArea@4.0.0 |  |
| fnr-config.isFind | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用查找功能 |
| fnr-config.findMethod | ({ cellValue, row, column, isWhole, isRE, isSensitive, findValue, findRE }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格查找方法 |
| fnr-config.beforeFindMethod | ({ isAll, findValue }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格查找之前的方法，可以通过返回 false 阻止查找行为 |
| fnr-config.afterFindMethod | ({ isAll, findValue, result }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格查找之后的方法 |
| fnr-config.isReplace | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用替换功能 |
| fnr-config.replaceMethod | ({ row, column, replaceValue }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格替换方法 |
| fnr-config.beforeReplaceMethod | ({ isAll, findValue, replaceValue }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格替换之前的方法，可以通过返回 false 阻止替换行为 |
| fnr-config.afterReplaceMethod | ({ isAll, findValue, replaceValue, result }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格替换之后的方法 |
| fnr-config.matchOptions |  |  |  | ExtendCellArea@4.5.5 |  |
| fnr-config.matchOptions.isRE | boolean | true |  | ExtendCellArea@4.5.5 |  |
| fnr-config.matchOptions.isWhole | boolean | true |  | ExtendCellArea@4.5.5 |  |
| fnr-config.matchOptions.isSensitive | boolean | true |  | ExtendCellArea@4.5.5 |  |
| fnr-config.listOptions |  |  |  | ExtendCellArea@4.5.5 |  |
| fnr-config.listOptions.formatCellValue | ({ cellValue, item }) => string | true |  | ExtendCellArea@4.5.5 |  |
| fnr-config.modalOptions |  |  |  | ExtendCellArea@4.5.5 |  |
| fnr-config.modalOptions.title | string |  |  | ExtendCellArea@4.5.5 | 窗口的标题 |
| fnr-config.modalOptions.width | number \| string | 540 |  | ExtendCellArea@4.5.5 | 窗口的宽度 |
| fnr-config.modalOptions.minWidth | number \| string | 540 |  | ExtendCellArea@4.5.5 | 窗口的最小宽度 |
| fnr-config.modalOptions.height | number \| string | 400 |  | ExtendCellArea@4.5.5 | 窗口的高度 |
| fnr-config.modalOptions.minHeight | number \| string | 400 |  | ExtendCellArea@4.5.5 | 窗口的最小高度 |
| fnr-config.modalOptions.className | string |  |  | ExtendCellArea@4.5.5 | 设置弹窗的 class |
| fnr-config.modalOptions.showZoom | boolean | true |  | ExtendCellArea@4.5.5 | 是否显示窗口最大化和最小化按钮 |
| fnr-config.modalOptions.showMaximize | boolean | true |  | ExtendCellArea@4.5.5 | 是否显示窗口最大化按钮 |
| fnr-config.modalOptions.showMinimize | boolean | true |  | ExtendCellArea@4.5.5 | 是否显示窗口最小化按钮 |
| fnr-config.modalOptions.mask | boolean | true |  | ExtendCellArea@4.5.5 | 是否显示遮罩层 |
| fnr-config.modalOptions.lockView | boolean | true |  | ExtendCellArea@4.5.5 | 是否锁定视图 |
| fnr-config.modalOptions.resize | boolean | true |  | ExtendCellArea@4.5.5 | 是否允许手动调整窗口大小 |
| fnr-config.modalOptions.maskClosable | boolean | false |  | ExtendCellArea@4.5.5 |  |
| fnr-config.modalOptions.escClosable | boolean | true |  | ExtendCellArea@4.5.5 | 是否允许通过 Esc 按键关闭窗口 |
| mouse-config | any | 继承 setConfig.table.mouseConfig |  |  |  |
| mouse-config.enabled | boolean | false |  | 4.23.0 |  |
| mouse-config.selected | boolean | false |  |  | 开启单元格选中功能（只对 edit-config.mode=cell 有效） |
| mouse-config.area | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，则开启鼠标左键单元格区域选取功能，非连续的区域，同时按住 鼠标左键 + Ctrl 键，用鼠标逐一选取 |
| mouse-config.extension | boolean | true |  | ExtendCellArea@4.0.0 | 只对 area 启用后有效，是否开启区域扩展选取功能，开启后可以通过鼠标左键按住区域内右下角扩展按钮，将区域横向或纵向扩大（支持扩大区域并复制值） |
| area-config | any | 继承 setConfig.table.areaConfig |  | ExtendCellArea@4.0.0 |  |
| area-config.enabled | boolean | false |  | ExtendCellArea@4.14.0 |  |
| area-config.showColumnStatus | boolean | false |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 启用后有效，显示选取单元格所对应列的状态 |
| area-config.showRowStatus | boolean | false |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 启用后有效，显示选取单元格所对应行的状态 |
| area-config.multiple | boolean | false |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 启用后有效，启用多区域选取功能 |
| area-config.overlapMode | string | subtract | subtract,stack | ExtendCellArea@4.15.1 |  |
| area-config.includeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于指定哪些列允许被选取 |
| area-config.excludeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于排除指定列允许不允许被选取 |
| area-config.selectedMethod | ({ row, column}) => boolean |  |  | ExtendCellArea@4.0.0 | 用于自定义指定单元格是否被选取 |
| area-config.selectCellByHeader | boolean | true |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 启用后有效，点击列头是否选取当前列的所有单元格 |
| area-config.selectCellToRow | boolean | false |  | ExtendCellArea@4.0.0 | 选择单元格自动选中行 |
| area-config.isFillByCopy | boolean | false |  | ExtendCellArea@4.11.1 |  |
| area-config.extendByCopy | boolean | false |  | ExtendCellArea@4.0.0 |  |
| area-config.extendByCalc | boolean | false |  | ExtendCellArea@4.0.0 |  |
| area-config.extendByDblclickCopy | boolean | false |  | ExtendCellArea@4.15.1 |  |
| area-config.extendByDblclickCalc | boolean | false |  | ExtendCellArea@4.15.1 |  |
| area-config.extendCalcMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => any[][] |  |  | ExtendCellArea@4.0.0 | 只对 extendByCalc 启用后有效，重写单元格扩展区域计算值的方法 |
| area-config.extendSetMethod | ({ cellValue, row, column, rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@4.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，重写单元格扩展区域赋值的方法 |
| area-config.extendDirection | object |  |  | ExtendCellArea@4.2.2 |  |
| area-config.extendDirection.top | boolean | true |  | ExtendCellArea@4.2.2 |  |
| area-config.extendDirection.bottom | boolean | true |  | ExtendCellArea@4.2.2 |  |
| area-config.extendDirection.left | boolean | true |  | ExtendCellArea@4.2.2 |  |
| area-config.extendDirection.right | boolean | true |  | ExtendCellArea@4.2.2 |  |
| area-config.autoClear | boolean | true |  | 4.6.11 | 当点击表格之外，是否自动清除单元格的选取状态 |
| area-config.beforeExtendMethod | ({ rows, cols }) => boolean |  |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之前的方法，可以通过返回 false 阻止扩展行为 |
| area-config.afterExtendMethod | ({ rows, cols, targetRows, targetCols }) => boolean |  |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之后的方法 |
| area-config.beforeExtendSetMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => boolean |  |  | ExtendCellArea@4.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之前的方法，可以通过返回 false 阻止扩展区域赋值行为 |
| area-config.afterExtendSetMethod | (params: { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@4.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之后的方法 |
| area-config.showActionMsg | boolean | true |  | ExtendCellArea@4.8.0 |  |
| area-config.customModalMsg | (params: { type, message, status }) => void |  |  | ExtendCellArea@4.8.0 |  |
| keyboard-config | any | 继承 setConfig.table.keyboardConfig |  |  |  |
| keyboard-config.enabled | boolean | false |  | 4.23.0 |  |
| keyboard-config.isAll | boolean | true |  | ExtendCellArea@4.5.8 | 开启方向键功能 |
| keyboard-config.isArrow | boolean | false |  |  | 开启方向键功能 |
| keyboard-config.isEsc | boolean | true |  | 4.1.7 | 开启Esc键关闭编辑功能 |
| keyboard-config.isDel | boolean | false |  |  | 开启删除键功能，用于 edit-config 编辑模式 |
| keyboard-config.isBack | boolean | false |  | 4.7.31 | 开启回退键功能，用于 edit-config 编辑模式或者树形结构回退到上一级节点 |
| keyboard-config.isEnter | boolean | false |  |  | 开启回车键功能 |
| keyboard-config.isTab | boolean | false |  |  | 开启 Tab 键功能 |
| keyboard-config.isShift | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启同时按住方向键以活动区域为起始，向指定方向扩展单元格区域 |
| keyboard-config.isEdit | boolean | false |  |  | 开启任意键进入编辑（功能键除外），用于 edit-config.mode 和 column.editRender 编辑模式 |
| keyboard-config.isMerge | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启合并和取消合并功能 |
| keyboard-config.isClip | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启复制、剪贴、粘贴功能 |
| keyboard-config.isFNR | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启查找和替换功能 |
| keyboard-config.isChecked | boolean | false |  |  | 如果功能被支持，用于 column.type=checkbox\|radio，开启空格键切换复选框或单选框状态功能 |
| keyboard-config.arrowCursorLock | boolean | false |  | ExtendCellArea@4.0.0 | 用于 mouse-config.area 与 edit-config.mode=cell，方向键光标锁，开启后处于非聚焦式编辑状态，将支持在编辑状态中通过方向键切换单元格。（切换为聚焦编辑状态，可以按 F2 键或者鼠标左键点击输入框，就可以用方向键左右移动输入框的光标） |
| keyboard-config.enterToTab | boolean | false |  |  | 是否将回车键行为改成 Tab 键行为 |
| keyboard-config.editMode | string | coverage | coverage, insert | 4.9.15 | 只有 isEdit 有效，编辑模式，支持覆盖式和末端插入式编辑 |
| keyboard-config.isLastEnterAppendRow | boolean | false |  | 4.9.15 | 当活动单元格在最后一行时，按回车键自动在尾部追加一行 |
| keyboard-config.beforeEnterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 4.9.15 | 只对 isEnter=true 有效，用于回车键执行之前的方法，返回 false 可以阻止默认行为 |
| keyboard-config.enterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 4.9.15 | 只对 isEnter=true 有效，用于重写回车键的方法 |
| keyboard-config.isLastTabAppendRow | boolean | false |  | 4.18.0 | 当在最后一行按下Tab键时，自动插入新行 |
| keyboard-config.beforeTabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 4.18.0 | 只对 isTab=true 有效，用于Tab键执行之前的方法，返回 false 可以阻止默认行为 |
| keyboard-config.tabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 4.18.0 | 只对 isTab=true 有效，用于重写Tab键的方法 |
| keyboard-config.delMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于删除键清空单元格内容方法 |
| keyboard-config.backMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于重写回退键清空单元格内容并激活为编辑状态方法 |
| keyboard-config.editMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isEdit=true 有效，用于重写编辑单元格方法 |
| keyboard-config.isUndoRedo | boolean | false |  | 4.19.0 | 是否开启撤销/重做功能 |
| edit-config | any | 继承 setConfig.table.editConfig |  |  |  |
| edit-config.trigger | string | click | manual（手动触发方式，只能用于 mode=row）,click（点击触发编辑）,dblclick（双击触发编辑） |  | 触发方式 |
| edit-config.enabled | boolean | true |  | 4.0.17 | 是否启用 |
| edit-config.mode | string | cell | cell（单元格编辑模式）,row（行编辑模式） |  | 编辑模式 |
| edit-config.showIcon | boolean | true |  |  | 是否显示列头编辑图标 |
| edit-config.showStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增与修改状态 |
| edit-config.showUpdateStatus | boolean | false |  | 4.0.1 | 只对 keep-source 开启有效，是否显示单元格修改状态 |
| edit-config.showInsertStatus | boolean | false |  | 4.0.1 | 只对 keep-source 开启有效，是否显示单元格新增状态 |
| edit-config.showAsterisk | boolean | true |  |  | 是否显示必填字段的红色星号 |
| edit-config.autoFocus | boolean | true |  | 4.7.83 | 当单元格被激活为编辑状态时，是否自动聚焦，默认 input，可以通过 item-render.autoFocus 指定 |
| edit-config.autoPos | boolean | true |  | 4.7.83 | 当单元格被激活为编辑状态时，是否自动定位 |
| edit-config.autoClear | boolean | true |  |  | 当点击表格之外或者非编辑列之后，是否自动清除单元格的激活状态 |
| edit-config.activeMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 已废弃，请使用 beforeEditMethod |
| edit-config.beforeEditMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  | 4.2.5 | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,不支持异步，支持按键编辑功能 |
| edit-config.beforeEditAsyncMethod | ({ row, rowIndex, column, columnIndex }) => boolean \| Promise<boolean> |  |  | 4.23.18 | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,支持异步，不支持按键编辑功能 |
| edit-config.afterEditMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  | 4.6.0 | 自定义激活编辑之后逻辑（激活编辑是单元格转为编辑状态之后，并不是指编辑完成） |
| edit-config.isReuseKeep | boolean | true |  | 4.21.0 |  |
| edit-config.cache | boolean | true |  | 3.23.0 |  |
| edit-config.icon | string \| (({}) => JSX) |  |  |  | 自定义可编辑列的状态图标 |
| edit-dirty-config | VxeGridPropTypes.EditDirtyConfig |  |  | 4.20.0 |  |
| edit-dirty-config.extraFields | string[] |  |  | 4.19.14 |  |
| edit-dirty-config.includeFields | string[] |  |  |  |  |
| edit-dirty-config.excludeFields | string[] |  |  |  |  |
| valid-config | any |  |  |  |  |
| valid-config.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的单元格 |
| valid-config.autoClear | boolean | true |  | 4.5.0 | 当点击表格之外或者其他列之后，是否自动清除单元格的校验消息 |
| valid-config.showMessage | bolean | true |  |  | 已废弃，请使用 showErrorMessage |
| valid-config.showErrorMessage | bolean | true |  | 4.18.0 | 是否显示错误提示内容 |
| valid-config.showErrorBackground | bolean | false |  | 4.18.0 | 是否显示错误单元格背景色 |
| valid-config.msgMode | string | single | single（单个提示），full（全量提示） | 4.5.0 | 校验消息提示方式 |
| valid-config.theme | string | bright | simple（简化样式），bright（高亮样式） | 4.8.6 | 提示消息主题样式 |
| valid-config.maxWidth | string \| number | 320 |  |  | 校验提示框的最大宽度 |
| valid-config.className | string \| ((params) => {}) |  |  | 4.5.20 | 给校验提示框附加 calss |
| edit-rules | { [field: string]: VxeTableDefines.ValidatorRule[] } |  |  |  |  |
| edit-rules.field | string |  |  | 4.18.0 |  |
| edit-rules.required | boolean | false |  |  | 是否必填 |
| edit-rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| edit-rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| edit-rules.type | string | string | number, string, array |  | 数据校验的类型 |
| edit-rules.pattern | RegExp \| string |  |  |  | 正则校验 |
| edit-rules.validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| edit-rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |
| edit-rules.trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） |
| edit-rules.maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| empty-text | string |  |  |  |  |
| empty-render | any | 继承 setConfig.table.emptyRender |  |  |  |
| empty-render.name | string |  |  |  | 渲染器名称 |
| undo-redo-history-config | any | 继承 setConfig.table.undoRedoHistoryConfig |  | 4.19.0 | 撤销/恢复历史配置项 |
| undo-redo-history-config.stackSize | number | 50 |  |  | 撤销栈的最大步数，最多保留多少步‌撤销操作 |
| loading-config | any | 继承 setConfig.table.loadingConfig |  | 4.3.0 | 加载中配置项 |
| loading-config.icon | string |  |  |  | 显示图标 |
| loading-config.text | string |  |  |  | 显示文字 |
| custom-config | any | 继承 setConfig.table.customConfig |  |  |  |
| custom-config.enabled | boolean |  |  | 4.9.16 | 是否启用 |
| custom-config.storage | boolean |  |  |  | 是否启用 localStorage 本地保存，会将列操作状态保留在本地（需要有 id） |
| custom-config.storeDriver | string |  | indexedDB,localStorage | 4.23.12 | 本地保存支持 indexedDB 和 localStorage，如果设置为 indexedDB，当运行环境不支持 indexedDB 时会自动降为 localStorage 模式 |
| custom-config.storeOptions | any |  |  | 4.13.40 | 只对 storage 有效，配置缓存项 |
| custom-config.storeOptions.visible | boolean | true |  |  | 启用显示/隐藏列状态缓存 |
| custom-config.storeOptions.resizable | boolean | true |  |  | 启用列宽状态缓存 |
| custom-config.storeOptions.sort | boolean | true |  |  | 启用列顺序缓存 |
| custom-config.storeOptions.fixed | boolean | true |  |  | 启用冻结列状态缓存 |
| custom-config.storeOptions.align | boolean | true |  | 4.19.23 |  |
| custom-config.storeOptions.headerAlign | boolean | 默认继承 align |  | 4.19.23 |  |
| custom-config.storeOptions.footerAlign | boolean | 默认继承 align |  | 4.19.23 |  |
| custom-config.storeOptions.aggGroup | boolean | false |  | ExtendPivotTable@4.0.0 | 启用数据聚合分组 |
| custom-config.storeOptions.aggFunc | boolean | false |  | ExtendPivotTable@4.0.0 | 启用数据聚合函数 |
| custom-config.mode | string | default | default,modal,drawer | 4.7.43 | 操作模式，default默认模式；modal 窗口模式（只对 trigger=click 有效）；drawer 抽屉模式（只对 trigger=click 有效） |
| custom-config.trigger | string | click | manual,click,hover | 4.6.0 | 触发方式 |
| custom-config.immediate | boolean | false |  | 4.6.0 | 列勾选之后是否实时同步 |
| custom-config.showFooter | boolean | true |  | 4.6.0 | 是否显示底部操作按钮 |
| custom-config.icon | string |  |  | 4.6.0 | 自定义图标 |
| custom-config.showSortDragButton | boolean | true |  | 4.19.0 |  |
| custom-config.showSortMoveButton | boolean | false |  | 4.19.0 |  |
| custom-config.showSortPutButton | boolean | false |  | 4.19.0 |  |
| custom-config.allowVisible | boolean | true |  | 4.7.7 | 是否允许个性化列显示与隐藏 |
| custom-config.allowFixed | boolean | true |  | 4.6.0 | 是否允许自定义冻结列 |
| custom-config.allowSort | boolean | true |  | 4.7.5 | 是否允许自定义排序 |
| custom-config.allowResizable | boolean | true |  | 4.7.7 | 是否允许自定义调整列宽 |
| custom-config.allowAlign | boolean | true |  | 4.19.23 |  |
| custom-config.allowHeaderAlign | boolean | false |  | 4.19.23 |  |
| custom-config.allowFooterAlign | boolean | false |  | 4.19.23 |  |
| custom-config.allowGroup | boolean | false |  | ExtendPivotTable@4.0.0 | 是否允许自定义调整聚合数据 |
| custom-config.allowValues | boolean | false |  | ExtendPivotTable@4.0.0 | 是否允许自定义调整聚合函数 |
| custom-config.autoAggGroupValues | boolean | false |  | ExtendPivotTable@4.0.0 | 当拖拽数据分组或聚合列时，自动更新列可视状态 |
| custom-config.restoreStore | (params: {id, type, storeData}) => Promise<storeData> |  |  | 4.7.11 | 只对 storage 有效，用于重写默认的恢复自定义配置逻辑，比如需要将服务器保持的个性化信息恢复到本地时可能会用到 |
| custom-config.updateStore | (params: {id, type, storeData}) => Promise<any> |  |  | 4.7.7 | 只对 storage 有效，重写默认的保存方法，比如需要将个性化列信息保持到服务器时可能会用到 |
| custom-config.placement | string | topRight | left, right, topLeft, topRight, bottomLeft, bottomRight | 4.7.7 | 设置自定义弹窗面板的位置 |
| custom-config.confirmButtonText | string | 确定 |  | 4.6.0 | 确定按钮的文本内容 |
| custom-config.resetButtonText | string | 重置 |  | 4.6.0 | 重置按钮的文本内容 |
| custom-config.checkMethod | ({ column }) => boolean |  |  |  | 个性化列是否允许选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| custom-config.visibleMethod | ({ column }) => boolean |  |  | 4.6.1 | 个性化列是否的方法，该方法的返回值用来决定这一列是否显示 |
| custom-config.popupOptions |  |  |  | 4.18.0 |  |
| custom-config.popupOptions.transfer | boolean | false |  | 4.18.11 |  |
| custom-config.popupOptions.mode | string | auto | auto,inside,outside |  |  |
| custom-config.popupOptions.minWidth | number \| string |  |  | 4.19.23 |  |
| custom-config.popupOptions.maxWidth | number \| string |  |  | 4.19.23 |  |
| custom-config.popupOptions.maxHeight | number \| string |  |  |  |  |
| custom-config.modalOptions | object |  |  | 4.7.11 | 只对 mode=modal 有效，设置弹窗的参数 |
| custom-config.modalOptions.title | string |  |  |  | 窗口的标题 |
| custom-config.modalOptions.width | number \| string | 50% |  |  | 窗口的宽度 |
| custom-config.modalOptions.minWidth | number \| string |  |  |  | 窗口的最小宽度 |
| custom-config.modalOptions.height | number \| string | 50% |  |  | 窗口的高度 |
| custom-config.modalOptions.minHeight | number \| string |  |  |  | 窗口的最小高度 |
| custom-config.modalOptions.className | string |  |  |  | 设置弹窗的 class |
| custom-config.modalOptions.showZoom | boolean | true |  |  | 是否显示窗口最大化和最小化按钮 |
| custom-config.modalOptions.showMaximize | boolean | true |  | 4.0.47 | 是否显示窗口最大化按钮 |
| custom-config.modalOptions.showMinimize | boolean | true |  | 4.0.47 | 是否显示窗口最小化按钮 |
| custom-config.modalOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| custom-config.modalOptions.lockView | boolean | true |  |  | 是否锁定视图 |
| custom-config.modalOptions.resize | boolean | true |  |  | 是否允许手动调整窗口大小 |
| custom-config.modalOptions.maskClosable | boolean | false |  |  |  |
| custom-config.modalOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭窗口 |
| custom-config.modalOptions.transfer | boolean | false |  | 4.19.23 |  |
| custom-config.drawerOptions | object |  |  | 4.7.11 | 只对 mode=drawer 有效，设置抽屉的参数 |
| custom-config.drawerOptions.title | string |  |  |  | 抽屉的标题 |
| custom-config.drawerOptions.width | number \| string | 50% |  |  | 抽屉的宽度 |
| custom-config.drawerOptions.height | number \| string | 50% |  |  | 抽屉的高度 |
| custom-config.drawerOptions.className | string |  |  |  | 设置抽屉的 class |
| custom-config.drawerOptions.mask | boolean | true |  | 4.9.18 | 是否显示遮罩层 |
| custom-config.drawerOptions.lockView | boolean | true |  | 4.9.18 | 是否锁定视图 |
| custom-config.drawerOptions.resize | boolean | true |  | 4.9.18 | 是否允许手动调整抽屉大小 |
| custom-config.drawerOptions.maskClosable | boolean | false |  | 4.9.18 |  |
| custom-config.drawerOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭抽屉 |
| custom-config.drawerOptions.transfer | boolean | false |  | 4.19.23 |  |
| custom-config.slots |  |  |  | 4.8.5 |  |
| custom-config.slots.top |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.bottom |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.header |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.footer |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.default |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| scroll-x | any | 继承 setConfig.table.scrollX |  |  | 横向滚动配置 |
| scroll-x.enabled | boolean | false |  |  | 是否启用 |
| scroll-x.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| scroll-x.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |
| scroll-x.immediate | boolean | false |  | 4.9.6 |  |
| scroll-x.scrollToLeftOnChange | boolean | false |  | 4.2.6 | 当数据源被更改时，自动将横向滚动条滚动到左侧 |
| scroll-x.threshold | number | 1 |  | 4.8.10 | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| scroll-y | any | 继承 setConfig.table.scrollY |  |  | 纵向滚动配置 |
| scroll-y.enabled | boolean | false |  |  | 是否启用 |
| scroll-y.mode | string | default | default,scroll,wheel | 4.0.9 | 滚动模式 |
| scroll-y.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| scroll-y.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |
| scroll-y.immediate | boolean | false |  | 4.9.6 |  |
| scroll-y.scrollToTopOnChange | boolean | false |  | 4.2.6 | 当数据源被更改时，自动将纵向滚动条滚动到顶部 |
| scroll-y.threshold | number | 1 |  | 4.8.10 | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| virtual-x-config | any | 继承 setConfig.table.virtualXConfig |  | 4.10.6 | 横向滚动配置 |
| virtual-x-config.enabled | boolean | false |  |  | 是否启用 |
| virtual-x-config.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| virtual-x-config.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |
| virtual-x-config.immediate | boolean | false |  |  |  |
| virtual-x-config.scrollToLeftOnChange | boolean | false |  |  | 当数据源被更改时，自动将横向滚动条滚动到左侧 |
| virtual-x-config.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| virtual-y-config | any | 继承 setConfig.table.virtualYConfig |  | 4.10.6 | 纵向滚动配置 |
| virtual-y-config.enabled | boolean | false |  |  | 是否启用 |
| virtual-y-config.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| virtual-y-config.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |
| virtual-y-config.immediate | boolean | false |  |  |  |
| virtual-y-config.scrollToTopOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到顶部 |
| virtual-y-config.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| virtual-y-config.mode | string | default | default,scroll,wheel | 4.6.6 |  |
| use-scrollbar | boolean | false |  | 4.23.0 |  |
| scrollbar-config | any | 继承 setConfig.table.scrollbarConfig |  | 4.10.6 | 滚动条配置 |
| scrollbar-config.width | number |  |  |  | 滚动条宽度 |
| scrollbar-config.height | number |  |  |  | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 4.23.0 |  |
| scrollbar-config.autoHide | boolean | false |  | 4.23.0 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.23.1 |  |
| scrollbar-config.visible | boolean | true |  | 4.23.0 |  |
| scrollbar-config.overscrollBehavior | string |  | contain,none | 4.17.0 |  |
| scrollbar-config.x | number |  |  |  | 横向滚动条 |
| scrollbar-config.x.position | string | bottom | top,bottom |  | 滚动条显示位置 |
| scrollbar-config.x.visible | boolean | true |  | 4.16.1 |  |
| scrollbar-config.x.overscrollBehavior | string |  | contain,none | 4.17.0 |  |
| scrollbar-config.xConfig | number |  |  |  | 横向滚动条 |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.position | string | bottom | top,bottom |  | 滚动条显示位置 |
| scrollbar-config.xConfig.visible | boolean | true |  | 4.16.1 |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  | 4.23.0 |  |
| scrollbar-config.y | number | bottom | top,bottom |  | 纵向滚动条 |
| scrollbar-config.y.position | string | right | left,right |  | 滚动条显示位置 |
| scrollbar-config.y.visible | boolean | true |  | 4.16.1 |  |
| scrollbar-config.y.overscrollBehavior | string |  | contain,none | 4.17.0 |  |
| scrollbar-config.yConfig | number | bottom | top,bottom |  | 纵向滚动条 |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.position | string | right | left,right |  | 滚动条显示位置 |
| scrollbar-config.yConfig.visible | boolean | true |  | 4.16.1 |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  | 4.23.0 |  |
| renderer-config | VxeGridPropTypes.RendererConfig |  |  | 4.22.0 |  |
| params | any |  |  |  |  |
| form-config | any | 继承 setConfig.grid.formConfig |  |  | 表单配置项 |
| form-config.data | any |  |  |  |  |
| form-config.loading | boolean | false |  |  |  |
| form-config.span | string \| number |  |  |  |  |
| form-config.align | string |  |  |  |  |
| form-config.verticalAlign | string |  | center | 4.2.0 |  |
| form-config.border | boolean | false |  | 4.2.0 |  |
| form-config.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| form-config.titleBackground | boolean | false |  | 4.2.0 |  |
| form-config.titleAlign | string |  |  |  |  |
| form-config.titleWidth | string \| number |  | auto,px,% |  |  |
| form-config.titleColon | boolean | 默认 false，继承 setConfig.form.titleColon |  |  |  |
| form-config.titleAsterisk | boolean | 默认 true，继承 setConfig.form.titleAsterisk |  |  |  |
| form-config.titleOverflow | string \| boolean |  | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） | 4.0.4 |  |
| form-config.padding | boolean | 默认 true，继承 setConfig.form.padding |  | 4.1.0 |  |
| form-config.vertical | boolean | false |  | 4.5.10 | 所有项使用垂直布局 |
| form-config.className | string, ({ data }) => string |  |  | 4.0.9 | 给表单附加 className |
| form-config.readonly | boolean | false |  | 4.0.51 | 将表单设置为只读状态，同时校验功能失效，被支持的组件将全部自动继承只读状态 |
| form-config.disabled | boolean | false |  | 4.0.51 | 将表单设置为禁用状态，同时支持校验功能，被支持的组件将全部自动继承禁用状态 |
| form-config.collapseStatus | boolean | true |  | 4.0.29 | v-model 绑定值，折叠状态 |
| form-config.customLayout | boolean | 默认 false，继承 setConfig.form.customLayout |  | 4.0.29 | 是否使用自定义布局 |
| form-config.rules | { [field: string]: VxeFormDefines.FormRule[] } |  |  |  |  |
| form-config.rules.field | string |  |  | 4.12.15 |  |
| form-config.rules.required | boolean | false |  |  | 是否必填 |
| form-config.rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| form-config.rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| form-config.rules.type | string | string | number \| string |  | 数据校验的类型 |
| form-config.rules.pattern | RegExp \| string |  |  |  | 正则校验 |
| form-config.rules.validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| form-config.rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |
| form-config.rules.trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| form-config.rules.maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| form-config.preventSubmit | boolean | false |  |  | 是否禁用默认的回车提交方式，禁用后配合 validate() 方法可以更加自由的控制提交逻辑 |
| form-config.validConfig | any |  |  |  | 检验配置项 |
| form-config.validConfig.autoPos | boolean | true |  |  | 是否自动定位到校验不通过的项 |
| form-config.validConfig.theme | string | bright | simple（简化样式），bright（高亮样式） | 4.3.4 | 提示消息主题样式 |
| form-config.validConfig.showMessage | boolean | true |  |  | 已废弃，请使用 showErrorMessage |
| form-config.validConfig.showErrorMessage | boolean | true |  | 4.9.28 |  |
| form-config.validConfig.showErrorBackground | bolean | false |  | 4.11.28 | 是否显示错误单元格背景色 |
| form-config.validConfig.showErrorIcon | boolean | false |  | 4.9.28 |  |
| form-config.validConfig.errorIcon | string |  |  | 4.9.28 |  |
| form-config.collapseConfig | any |  |  | 4.2.26 |  |
| form-config.collapseConfig.foldIcon | string |  |  |  |  |
| form-config.collapseConfig.unfoldIcon | string |  |  |  |  |
| form-config.collapseConfig.foldButtonText | string |  |  |  |  |
| form-config.collapseConfig.unfoldButtonText | string |  |  |  |  |
| form-config.params | any |  |  | 4.6.45 |  |
| form-config.enabled | boolean | true |  |  | 是否启用 |
| form-config.items | any[] |  |  |  | 项配置 |
| form-config.items[].field | string |  |  |  |  |
| form-config.items[].title | string |  |  |  |  |
| form-config.items[].permissionCode | string |  |  | 4.21.20 |  |
| form-config.items[].span | string \| number |  |  |  |  |
| form-config.items[].align | string |  |  |  |  |
| form-config.items[].verticalAlign | string |  | center | 4.2.0 |  |
| form-config.items[].titleBackground | boolean | false |  | 4.2.0 |  |
| form-config.items[].titleAlign | string |  |  |  |  |
| form-config.items[].titleWidth | string \| number |  | auto,px,% |  |  |
| form-config.items[].titleColon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |
| form-config.items[].titleAsterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |
| form-config.items[].titleOverflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| form-config.items[].showTitle | boolean | true |  |  | 是否显示标题 |
| form-config.items[].padding | boolean | 继承 form.padding |  | 4.1.0 |  |
| form-config.items[].vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |
| form-config.items[].className | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |
| form-config.items[].contentClassName | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |
| form-config.items[].contentStyle | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |
| form-config.items[].visible | boolean | true |  |  |  |
| form-config.items[].visibleMethod | ({ data }) => boolean |  |  |  |  |
| form-config.items[].folding | boolean | false |  |  |  |
| form-config.items[].collapseNode | boolean | false |  |  |  |
| form-config.items[].titlePrefix | any |  |  |  |  |
| form-config.items[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| form-config.items[].titlePrefix.message | string |  |  |  | 请使用 content |
| form-config.items[].titlePrefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| form-config.items[].titlePrefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| form-config.items[].titlePrefix.icon | string |  |  |  | 自定义图标 |
| form-config.items[].titlePrefix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |
| form-config.items[].titleSuffix | any |  |  |  |  |
| form-config.items[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| form-config.items[].titleSuffix.message | string |  |  |  | 请使用 content |
| form-config.items[].titleSuffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| form-config.items[].titleSuffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| form-config.items[].titleSuffix.icon | string |  |  |  | 自定义图标 |
| form-config.items[].titleSuffix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |
| form-config.items[].resetValue | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 4.3.8 |  |
| form-config.items[].formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 4.6.2 |  |
| form-config.items[].itemRender | any |  |  |  |  |
| form-config.items[].itemRender.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |
| form-config.items[].itemRender.enabled | boolean | true |  |  | 是否启用 |
| form-config.items[].itemRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| form-config.items[].itemRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |
| form-config.items[].itemRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |
| form-config.items[].itemRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |
| form-config.items[].itemRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |
| form-config.items[].itemRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| form-config.items[].itemRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| form-config.items[].itemRender.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值 |
| form-config.items[].itemRender.changeToSubmit | boolean | false |  | 4.11.27 | 是否在 change 时触发提交 |
| form-config.items[].rules | array |  |  | 4.14.22 |  |
| form-config.items[].rules[].field | string |  |  |  |  |
| form-config.items[].rules[].required | boolean | false |  |  | 是否必填 |
| form-config.items[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| form-config.items[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| form-config.items[].rules[].type | string | string | number \| string |  | 数据校验的类型 |
| form-config.items[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| form-config.items[].rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| form-config.items[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| form-config.items[].rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| form-config.items[].rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| form-config.items[].params | any |  |  | 4.6.45 |  |
| form-config.items[].slots |  |  |  |  |  |
| form-config.items[].slots.default | string, ((params) => JSX) | { data, field } |  |  | 自定义表单项 |
| form-config.items[].slots.title | string, ((params) => JSX) | { data, field } |  |  | 自定义标题 |
| form-config.items[].slots.prefix | string, ((params) => JSX) | { data, field } |  | 4.7.19 |  |
| form-config.items[].slots.suffix | string, ((params) => JSX) | { data, field } |  | 4.7.19 |  |
| form-config.items[].slots.extra | string, ((params) => JSX) | { data, field } |  |  | 自定义标题右侧 |
| toolbar-config | any | 继承 setConfig.grid.toolbarConfig |  |  | 工具栏配置 |
| toolbar-config.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| toolbar-config.loading | boolean | false |  |  |  |
| toolbar-config.className | string \| (({}) => string) |  |  | 4.0.7 | 给工具栏 className |
| toolbar-config.import | boolean | false |  |  |  |
| toolbar-config.importOptions | object | 默认继承 setConfig.toolbar.importOptions |  | 4.13.41 |  |
| toolbar-config.importOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.export | boolean | false |  |  |  |
| toolbar-config.exportOptions | object | 默认继承 setConfig.toolbar.exportOptions |  | 4.13.41 |  |
| toolbar-config.exportOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.print | boolean | false |  |  |  |
| toolbar-config.printOptions | object | 默认继承 setConfig.toolbar.printOptions |  | 4.13.41 |  |
| toolbar-config.printOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.refresh | boolean | false |  |  |  |
| toolbar-config.refreshOptions | object | 默认继承 setConfig.toolbar.refreshOptions |  | 4.13.41 |  |
| toolbar-config.refreshOptions.queryMethod | () => Promise<any> |  |  | 4.3.1 | 查询的方法 |
| toolbar-config.refreshOptions.query | () => Promise<any> |  |  |  | 查询的方法 |
| toolbar-config.refreshOptions.code | string | reload | query,reload | 4.3.1 | 刷新方式，query仅查询，reload重置并查询 |
| toolbar-config.refreshOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.refreshOptions.iconLoading | string |  |  |  | 自定义加载中图标 |
| toolbar-config.custom | boolean | false |  |  |  |
| toolbar-config.customOptions | object | 默认继承 setConfig.toolbar.customOptions |  | 4.13.41 |  |
| toolbar-config.customOptions.trigger | string | click | manual,click,hover |  | 触发方式 |
| toolbar-config.customOptions.immediate | boolean | false |  |  | 列勾选之后是否实时同步 |
| toolbar-config.customOptions.isFooter | boolean | true |  |  | 已废弃，请使用 showFooter |
| toolbar-config.customOptions.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |
| toolbar-config.customOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.customOptions.allowFixed | boolean | true |  | 4.5.0 | 是否允许自定义冻结列 |
| toolbar-config.customOptions.confirmButtonText | string | 确定 |  | 4.5.0 | 确定按钮的文本内容 |
| toolbar-config.customOptions.resetButtonText | string | 重置 |  | 4.5.0 | 重置按钮的文本内容 |
| toolbar-config.buttons | any[] | 默认继承 setConfig.toolbar.buttons |  |  | 左侧按钮列表 |
| toolbar-config.buttons[].content | string |  |  |  |  |
| toolbar-config.buttons[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |
| toolbar-config.buttons[].title | string |  |  |  |  |
| toolbar-config.buttons[].type | string |  | submit,reset |  |  |
| toolbar-config.buttons[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| toolbar-config.buttons[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.buttons[].icon | string |  |  |  |  |
| toolbar-config.buttons[].iconRender |  |  |  | 4.7.4 |  |
| toolbar-config.buttons[].iconRender.name | string |  |  |  |  |
| toolbar-config.buttons[].iconRender.props |  |  |  |  |  |
| toolbar-config.buttons[].iconRender.events |  |  |  |  |  |
| toolbar-config.buttons[].prefixIcon | string |  |  | 4.6.42 |  |
| toolbar-config.buttons[].prefixRender |  |  |  | 4.7.4 |  |
| toolbar-config.buttons[].prefixRender.name | string |  |  |  |  |
| toolbar-config.buttons[].prefixRender.props |  |  |  |  |  |
| toolbar-config.buttons[].prefixRender.events |  |  |  |  |  |
| toolbar-config.buttons[].prefixTooltip |  |  |  | 4.9.16 |  |
| toolbar-config.buttons[].prefixTooltip.icon | string |  |  |  |  |
| toolbar-config.buttons[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.buttons[].prefixTooltip.content | string |  |  |  |  |
| toolbar-config.buttons[].prefixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.buttons[].prefixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.buttons[].prefixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.buttons[].suffixIcon | string |  |  | 4.6.42 |  |
| toolbar-config.buttons[].suffixRender |  |  |  | 4.7.4 |  |
| toolbar-config.buttons[].suffixRender.name | string |  |  |  |  |
| toolbar-config.buttons[].suffixRender.props |  |  |  |  |  |
| toolbar-config.buttons[].suffixRender.events |  |  |  |  |  |
| toolbar-config.buttons[].suffixTooltip |  |  |  | 4.9.16 |  |
| toolbar-config.buttons[].suffixTooltip.icon | string |  |  |  |  |
| toolbar-config.buttons[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.buttons[].suffixTooltip.content | string |  |  |  |  |
| toolbar-config.buttons[].suffixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.buttons[].suffixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.buttons[].suffixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.buttons[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| toolbar-config.buttons[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| toolbar-config.buttons[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |
| toolbar-config.buttons[].disabled | boolean | false |  |  |  |
| toolbar-config.buttons[].permissionCode | string |  |  | 4.0.40 |  |
| toolbar-config.buttons[].routerLink | {name,query,params} |  |  | 4.0.89 |  |
| toolbar-config.buttons[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| toolbar-config.buttons[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className |
| toolbar-config.buttons[].loading | boolean | false |  |  |  |
| toolbar-config.buttons[].placement | string | bottom | top, bottom |  |  |
| toolbar-config.buttons[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |
| toolbar-config.buttons[].trigger | string | hover | manual,hover,click | 4.0.79 | 触发方式 |
| toolbar-config.buttons[].zIndex | number |  |  | 4.9.21 |  |
| toolbar-config.buttons[].popupConfig |  |  |  | 4.12.0 |  |
| toolbar-config.buttons[].popupConfig.placement | string | bottom | top, bottom |  |  |
| toolbar-config.buttons[].popupConfig.zIndex | number, string |  |  |  |  |
| toolbar-config.buttons[].popupConfig.transfer | boolean |  |  |  |  |
| toolbar-config.buttons[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 |  |
| toolbar-config.buttons[].popupConfig.className | string \| (({}) => string) |  |  |  |  |
| toolbar-config.buttons[].showDropdownIcon | boolean | true |  | 4.11.31 |  |
| toolbar-config.buttons[].dropdownOpenIcon | string |  |  | 4.18.3 |  |
| toolbar-config.buttons[].dropdownCloseIcon | string |  |  | 4.18.3 |  |
| toolbar-config.buttons[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  |
| toolbar-config.buttons[].code | string |  |  |  | 指令编码 |
| toolbar-config.buttons[].code.reload |  |  |  |  | 刷新数据并清除所有状态；触发 ajax.query 方法 |
| toolbar-config.buttons[].code.query |  |  |  |  | 刷新数据；会自动触发 ajax.query 方法 |
| toolbar-config.buttons[].code.insert |  |  |  |  | 新增数据 |
| toolbar-config.buttons[].code.insert_edit |  |  |  |  | 新增数据并且默认激活第一个可编辑的单元格 |
| toolbar-config.buttons[].code.mark_cancel |  |  |  |  | 将选中的数据标记或取消删除 |
| toolbar-config.buttons[].code.delete |  |  |  |  | 删除选中行；会自动触发 ajax.delete 方法 |
| toolbar-config.buttons[].code.remove |  |  |  |  | 移除选中行 |
| toolbar-config.buttons[].code.save |  |  |  |  | 保存数据；会自动触发 ajax.save 方法，并且在 Promise 完成之后重新触发 ajax.query 方法 |
| toolbar-config.buttons[].code.import |  |  |  |  | 直接导入 |
| toolbar-config.buttons[].code.open_import |  |  |  |  | 高级导入 |
| toolbar-config.buttons[].code.export |  |  |  |  | 直接导出 |
| toolbar-config.buttons[].code.open_export |  |  |  |  | 高级导出 |
| toolbar-config.buttons[].code.reset_custom |  |  |  |  | 重置个性化数据（显示/隐藏列、列宽拖动状态） |
| toolbar-config.buttons[].dropdowns | any[] |  |  |  | 下拉按钮列表 |
| toolbar-config.buttons[].dropdowns[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.buttons[].dropdowns[].code | string |  |  |  | 按钮编码 |
| toolbar-config.tools | any[] | 默认继承 setConfig.toolbar.tools |  | 4.0.7 | 右侧工具列表 |
| toolbar-config.tools[].content | string |  |  |  |  |
| toolbar-config.tools[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |
| toolbar-config.tools[].title | string |  |  |  |  |
| toolbar-config.tools[].type | string |  | submit,reset |  |  |
| toolbar-config.tools[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| toolbar-config.tools[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.tools[].icon | string |  |  |  |  |
| toolbar-config.tools[].iconRender |  |  |  | 4.7.4 |  |
| toolbar-config.tools[].iconRender.name | string |  |  |  |  |
| toolbar-config.tools[].iconRender.props |  |  |  |  |  |
| toolbar-config.tools[].iconRender.events |  |  |  |  |  |
| toolbar-config.tools[].prefixIcon | string |  |  | 4.6.42 |  |
| toolbar-config.tools[].prefixRender |  |  |  | 4.7.4 |  |
| toolbar-config.tools[].prefixRender.name | string |  |  |  |  |
| toolbar-config.tools[].prefixRender.props |  |  |  |  |  |
| toolbar-config.tools[].prefixRender.events |  |  |  |  |  |
| toolbar-config.tools[].prefixTooltip |  |  |  | 4.9.16 |  |
| toolbar-config.tools[].prefixTooltip.icon | string |  |  |  |  |
| toolbar-config.tools[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.tools[].prefixTooltip.content | string |  |  |  |  |
| toolbar-config.tools[].prefixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.tools[].prefixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.tools[].prefixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.tools[].suffixIcon | string |  |  | 4.6.42 |  |
| toolbar-config.tools[].suffixRender |  |  |  | 4.7.4 |  |
| toolbar-config.tools[].suffixRender.name | string |  |  |  |  |
| toolbar-config.tools[].suffixRender.props |  |  |  |  |  |
| toolbar-config.tools[].suffixRender.events |  |  |  |  |  |
| toolbar-config.tools[].suffixTooltip |  |  |  | 4.9.16 |  |
| toolbar-config.tools[].suffixTooltip.icon | string |  |  |  |  |
| toolbar-config.tools[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.tools[].suffixTooltip.content | string |  |  |  |  |
| toolbar-config.tools[].suffixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.tools[].suffixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.tools[].suffixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.tools[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| toolbar-config.tools[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| toolbar-config.tools[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |
| toolbar-config.tools[].disabled | boolean | false |  |  |  |
| toolbar-config.tools[].permissionCode | string |  |  | 4.0.40 |  |
| toolbar-config.tools[].routerLink | {name,query,params} |  |  | 4.0.89 |  |
| toolbar-config.tools[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| toolbar-config.tools[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className |
| toolbar-config.tools[].loading | boolean | false |  |  |  |
| toolbar-config.tools[].placement | string | bottom | top, bottom |  |  |
| toolbar-config.tools[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |
| toolbar-config.tools[].trigger | string | hover | manual,hover,click | 4.0.79 | 触发方式 |
| toolbar-config.tools[].zIndex | number |  |  | 4.9.21 |  |
| toolbar-config.tools[].popupConfig |  |  |  | 4.12.0 |  |
| toolbar-config.tools[].popupConfig.placement | string | bottom | top, bottom |  |  |
| toolbar-config.tools[].popupConfig.zIndex | number, string |  |  |  |  |
| toolbar-config.tools[].popupConfig.transfer | boolean |  |  |  |  |
| toolbar-config.tools[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 |  |
| toolbar-config.tools[].popupConfig.className | string \| (({}) => string) |  |  |  |  |
| toolbar-config.tools[].showDropdownIcon | boolean | true |  | 4.11.31 |  |
| toolbar-config.tools[].dropdownOpenIcon | string |  |  | 4.18.3 |  |
| toolbar-config.tools[].dropdownCloseIcon | string |  |  | 4.18.3 |  |
| toolbar-config.tools[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  |
| toolbar-config.tools[].code | string |  |  |  | 指令编码 |
| toolbar-config.tools[].code.print | string |  |  | 4.13.41 | 打印 |
| toolbar-config.tools[].code.custom | string |  |  | 4.13.41 | 个性化列 |
| toolbar-config.tools[].code.export | string |  |  | 4.13.41 | 导出 |
| toolbar-config.tools[].code.open_export | string |  |  | 4.13.41 | 高级导出 |
| toolbar-config.tools[].code.import | string |  |  | 4.13.41 | 导入 |
| toolbar-config.tools[].code.open_import | string |  |  | 4.13.41 | 高级导入 |
| toolbar-config.tools[].code.refresh | string |  |  | 4.13.41 | 刷新 |
| toolbar-config.tools[].dropdowns | any[] |  |  |  | 下拉按钮列表 |
| toolbar-config.tools[].dropdowns[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.tools[].dropdowns[].code | string |  |  |  | 按钮编码 |
| toolbar-config.enabled | boolean | true |  |  | 是否启用 |
| toolbar-config.zoom | boolean | false |  |  | 是否允许最大化显示 |
| toolbar-config.zoomOptions | object |  |  | 4.13.41 | 最大化参数配置项 |
| toolbar-config.zoomOptions.iconIn | string |  |  |  | 自定义最大化图标 |
| toolbar-config.zoomOptions.iconOut | string |  |  |  | 自定义还原图标 |
| toolbar-config.slots |  |  |  |  | 插槽 |
| toolbar-config.slots.buttons | string, ((params) => JSX) | {} |  |  | 按钮列表 |
| toolbar-config.slots.buttonPrefix | string, ((params) => JSX) | { buttons } |  | 4.10.0 | 自定义左侧按钮列表前缀插槽模板 |
| toolbar-config.slots.buttonSuffix | string, ((params) => JSX) | { buttons } |  | 4.10.0 | 自定义左侧按钮列表后缀插槽模板 |
| toolbar-config.slots.tools | string, ((params) => JSX) | {} |  |  | 右侧工具列表 |
| toolbar-config.slots.toolPrefix | string, ((params) => JSX) | { tools } |  | 4.10.0 | 自定义右侧工具列表前缀插槽模板 |
| toolbar-config.slots.toolSuffix | string, ((params) => JSX) | { tools } |  | 4.10.0 | 自定义右侧工具列表后缀插槽模板 |
| pager-config | any | 继承 setConfig.grid.pagerConfig |  |  | 分页配置项 |
| pager-config.layouts | string[] | 默认 [PrevJump, PrevPage, Jump, PageCount, NextPage, NextJump, Sizes, Total]，继承 setConfig.pager.layouts | Home, PrevJump, PrevPage, Number, JumpNumber, NextPage, NextJump, End, Sizes, Jump, FullJump, PageCount, Total |  |  |
| pager-config.currentPage | number | 1 |  |  |  |
| pager-config.pageSize | number | 默认 10，继承 setConfig.pager.pageSize |  |  |  |
| pager-config.total | number | 0 |  |  |  |
| pager-config.pagerCount | number | 默认 7，继承 setConfig.pager.pagerCount |  |  |  |
| pager-config.pageSizes | number[] \| Array<{label: string, value: number}> | 默认 [10,15,20,50,100]，继承 setConfig.pager.pageSizes |  |  |  |
| pager-config.pageSizePlacement | string | 继承 setConfig.pager.pageSizePlacement |  |  | 自定义每页大小下拉框的方向 |
| pager-config.align | string | 默认 right，继承 setConfig.pager.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| pager-config.border | boolean | 默认 false，继承 setConfig.pager.border |  |  |  |
| pager-config.background | boolean | 默认 false，继承 setConfig.pager.background |  |  |  |
| pager-config.className | string, ({}) => string |  |  |  | 给分页附加 className |
| pager-config.autoHidden | boolean | 默认 false，继承 setConfig.pager.autoHidden |  |  | 当只有一页时自动隐藏 |
| pager-config.iconPrevPage | string |  |  |  |  |
| pager-config.iconJumpPrev | string |  |  |  |  |
| pager-config.iconJumpNext | string |  |  |  |  |
| pager-config.iconNextPage | string |  |  |  |  |
| pager-config.iconJumpMore | string |  |  |  |  |
| pager-config.enabled | boolean | true |  |  | 是否启用 |
| pager-config.slots |  |  |  |  | 插槽 |
| pager-config.slots.left | string, ((params) => JSX) | {} |  |  | 自定义左侧模板 |
| pager-config.slots.right | string, ((params) => JSX) | {} |  |  | 自定义右侧模板 |
| pager-config.slots.home | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义首页按钮模板 |
| pager-config.slots.prevPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义上一页按钮模板 |
| pager-config.slots.prevJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义向上跳页按钮模板 |
| pager-config.slots.nextJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义向下跳页按钮模板 |
| pager-config.slots.nextPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义下一页按钮模板 |
| pager-config.slots.end | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义末页按钮模板 |
| pager-config.slots.number | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  | 4.3.96 | 自定义页数按钮模板 |
| pager-config.slots.numberJump | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  | 4.3.96 | 自定义页数带跳页按钮模板 |
| pager-config.slots.sizes | string, ((params) => JSX) | { currentPage, total, pageCount, options } |  | 4.3.96 | 自定义页大小切换按钮模板 |
| pager-config.slots.fullJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义完整跳页按钮模板 |
| pager-config.slots.jump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义跳页按钮模板 |
| pager-config.slots.pageCount | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义总页数按钮模板 |
| pager-config.slots.total | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 4.3.96 | 自定义总条数按钮模板 |
| proxy-config | any | 继承 setConfig.grid.proxyConfig |  |  | 数据代理配置项（基于 Promise API） |
| proxy-config.enabled | boolean | true |  |  | 是否启用 |
| proxy-config.autoLoad | boolean | true |  |  | 是否自动加载查询数据 |
| proxy-config.message | boolean | true |  |  | 已废弃，请使用 proxy-config.showResponseMsg |
| proxy-config.showResponseMsg | boolean | true |  | 4.7.58 | 是否显示内置的消息提示（可以设为 false 关闭内置的消息提示） |
| proxy-config.showLoading | boolean | true |  | 4.14.0 | 是否显示加载中 |
| proxy-config.showActiveMsg | boolean | true |  | 4.7.58 | 是否显示内置的操作提示 |
| proxy-config.showActionMsg | boolean | true |  | 4.14.3 | 是否显示内置的消息提示（可以设为 false 关闭内置的消息提示） |
| proxy-config.seq | boolean | false |  |  | 存在 type=seq 列时有效，是否代理动态序号（根据分页动态变化） |
| proxy-config.sort | boolean | false |  |  | 是否代理排序 |
| proxy-config.filter | boolean | false |  |  | 是否代理筛选 |
| proxy-config.form | boolean | false |  |  | 是否代理表单 |
| proxy-config.formOptions |  |  |  | 4.22.1 | 代理表单参数 |
| proxy-config.formOptions.formSubmitMode |  | reload | reload,query |  | 代理表单提交模式，支持 reload 和 query 方式提交 |
| proxy-config.props | any |  |  |  | 获取的属性配置 |
| proxy-config.props.list | string \|\| (({ data }) => {}) |  |  |  | 响应结果中获取数据列表的属性 |
| proxy-config.props.result | string \|\| (({ data }) => {}) | result |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性 |
| proxy-config.props.total | string \|\| (({ data }) => {}) | page.total |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性 |
| proxy-config.props.footerData | string \| (({ data }) => {}) | footerData |  | 4.17.21 | 只对 pager-config 配置了有效，响应结果中获取表尾数据（表尾数据场景） |
| proxy-config.props.message | string \|\| (({ data }) => {}) | message |  |  | 只对 pager-config 配置了有效，响应结果中获取提示消息的属性 |
| proxy-config.response | any |  |  | 4.6.13 | 获取响应的值配置 |
| proxy-config.response.list | string \| ({ data }) => any[] |  |  |  | 响应结果中获取数据列表的属性（不分页场景） |
| proxy-config.response.result | string | result \| ({ data }) => any[] |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性（分页场景） |
| proxy-config.response.total | string | page.total \| ({ data }) => number |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性（分页场景） |
| proxy-config.response.message | string | message \| ({ data }) => string |  |  | 响应结果中获取提示消息的属性 |
| proxy-config.ajax | any |  |  |  | 代理配置（任何使用 Promise API 的任何库都可以对接数据代理） |
| proxy-config.ajax.beforeQuery | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  | 4.20.10 | 查询列表数据之前方法，可以返回 false 阻止本次操作 |
| proxy-config.ajax.query | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 查询列表数据方法，执行顺序 beforeQuery > query > afterQuery > querySuccess\|queryError |
| proxy-config.ajax.afterQuery | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  | 4.20.10 | 该方法用于重写查询列表数据的默认行为，用于自定义加载数据的处理方法 |
| proxy-config.ajax.querySuccess | ({ page, sort, sorts, filters, form, response }) => void |  |  | 4.7.60 | 自定义查询成功之后的方法 |
| proxy-config.ajax.queryError | ({ page, sort, sorts, filters, form, response }) => void |  |  | 4.7.60 | 自定义查询失败之后的方法 |
| proxy-config.ajax.beforeQueryAll | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  | 4.20.10 | 查询全量数据之前方法，可以返回 false 阻止本次操作 |
| proxy-config.ajax.queryAll | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 查询全量数据的方法，执行顺序 beforeQueryAll > queryAll > afterQueryAll > queryAllSuccess\|queryAllError，区别是 queryAll 只会被特殊行为触发，例如导出模式 export-config.mode=all 时会触发该方法并将返回值进行导出 |
| proxy-config.ajax.afterQueryAll | ({ page, sort, sorts, filters, form, response, status }) => Promise<any> |  |  | 4.20.10 | 该方法用于重写查询全量数据的默认行为，用于自定义加载数据的处理方法 |
| proxy-config.ajax.beforeFooterQuery | ({ page, filters, form }) => Promise<boolean> |  |  | 4.20.10 | 查询表尾数据之前方法，可以返回 false 阻止本次操作 |
| proxy-config.ajax.queryFooter | ({ page, filters, form }) => Promise<any> |  |  | 4.20.10 | 查询表尾数据的方法，执行顺序 beforeQueryFooter > queryFooter > afterQueryFooter > queryFooterSuccess\|queryFooterError |
| proxy-config.ajax.afterFooterQuery | ({ page, filters, form }) => Promise<any> |  |  | 4.20.10 | 该方法用于重写查询表尾数据的默认行为，用于自定义加载数据的处理方法 |
| proxy-config.ajax.queryFooterSuccess | ({ page, filters, form, response }) => void |  |  | 4.20.10 | 自定义查询表尾数据成功之后的方法 |
| proxy-config.ajax.queryFooterError | ({ page, filters, form, response }) => void |  |  | 4.20.10 | 自定义查询表尾数据失败之后的方法 |
| proxy-config.ajax.beforeDelete | ({ body, form }) => Promise<boolean> |  |  | 4.20.10 | 删除列表数据之前方法，可以返回 false 阻止本次操作 |
| proxy-config.ajax.delete | ({ body={removeRecords}, form }) => Promise<any> |  |  |  | 删除列表数据的方法，执行顺序 beforeDelete > delete > afterDelete > deleteSuccess\|deleteError |
| proxy-config.ajax.afterDelete | ({ body, form, response, status }) => Promise<any> |  |  | 4.20.10 | 该方法用于重写删除列表数据的默认行为，用于自定义删除数据的处理方法 |
| proxy-config.ajax.deleteSuccess | ({ body, form, response }) => void |  |  | 4.7.60 | 自定义删除成功之后的方法 |
| proxy-config.ajax.deleteError | ({ body, form, response }) => void |  |  | 4.7.60 | 自定义删除失败之后的方法 |
| proxy-config.ajax.beforeSave | ({ body, form }) => Promise<boolean> |  |  | 4.20.10 | 保存数据之前方法，可以返回 false 阻止本次操作 |
| proxy-config.ajax.save | ({ body={insertRecords,updateRecords,removeRecords,pendingRecord}, form }) => Promise<any> |  |  |  | 保存数据的方法，执行顺序 beforeSave > save > afterSave > saveSuccess\|saveError |
| proxy-config.ajax.afterSave | ({ body, form, response, status }) => Promise<any> |  |  | 4.20.10 | 该方法用于重写保存数据的默认行为，用于自定义保存数据的处理方法 |
| proxy-config.ajax.saveSuccess | ({ body, form, response }) => void |  |  | 4.7.60 | 自定义保存成功之后的方法 |
| proxy-config.ajax.saveError | ({ body, form, response }) => void |  |  | 4.7.60 | 自定义保存失败之后的方法 |
| zoom-config | any | 继承 setConfig.grid.zoomConfig |  |  | 缩放配置项 |
| zoom-config.escRestore | boolean | true |  |  | 是否允许通过按下 ESC 键还原 |
| layouts | string[][] | 默认 [[Form], [Toolbar, Top, Table, Bottom, Pager]]，继承 setConfig.grid.layouts | Form, Toolbar, Top, Table, Bottom, Pager | 4.5.19,4.10.1 | 自定义布局 |

### vxe-grid Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| empty |  | {} |  |  |  |
| loading |  | {} |  | 4.3.7 | 自定义加载中模板 |
| row-drag-icon |  | { row } |  | 4.10.4 |  |
| row-drag-tip |  | { row } |  | 4.24.7 |  |
| column-drag-icon |  | { column } |  | 4.10.4 |  |
| column-drag-tip |  | { column } |  | 4.24.7 |  |
| header-tooltip |  | { column, tooltipContent } |  | 4.16.8 |  |
| tooltip |  | { row, column, tooltipContent } |  | 4.16.8 |  |
| footer-tooltip |  | { row, column, tooltipContent } |  | 4.16.8 |  |
| form |  | {} |  |  | 表单模板 |
| toolbar |  | {} |  |  | 工具栏模板 |
| top |  | {} |  |  | 表格顶部模板 |
| bottom |  | {} |  |  | 表格底部模板 |
| left |  | {} |  | 4.7 | 表格左边模板 |
| right |  | {} |  | 4.7 | 表格右边模板 |
| asideLeft |  | {} |  | 4.10.1 | 左侧模板 |
| asideRight |  | {} |  | 4.10.1 | 右侧模板 |
| pager |  | {} |  |  | 分页模板 |

### vxe-grid Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| ready |  | { $event } |  | 4.17.29 |  |
| init-rendered |  | { visibleColumn, visibleData, $event } |  | 4.17.29 |  |
| data-rendered |  | { isReload, visibleColumn, visibleData, $event } |  | 4.17.29 |  |
| columns-change |  | { visibleColumn, visibleColgroups, $event } |  | 4.16.2 |  |
| data-change |  | { visibleData, visibleColumn, $event } |  | 4.16.2 |  |
| footer-data-change |  | { footerData, visibleColumn, $event } |  | 4.16.2 |  |
| context-menu |  | { $event } |  | 4.18.0 |  |
| keydown-start |  | { $event } |  | 4.2.0 | 当表格被激活且键盘被按下开始时会触发的事件 |
| keydown |  | { $event } |  |  | 当表格被激活且键盘被按下时会触发的事件 |
| keydown-end |  | { $event } |  | 4.2.0 | 当表格被激活且键盘被按下结束时会触发的事件 |
| current-change |  | { newValue, oldValue, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| current-row-change |  | { newValue, oldValue, row, $event } |  | 4.13.0 |  |
| current-row-disabled |  | { row, $event } |  | 4.13.0 |  |
| current-column-change |  | { newValue, oldValue, column, $event } |  | 4.13.0 |  |
| current-column-disabled |  | { column, $event } |  | 4.13.0 |  |
| radio-change |  | { newValue, oldValue, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| checkbox-change |  | { checked, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| checkbox-all |  | { checked, $event } |  |  |  |
| checkbox-range-select |  | { rangeRecords, $event } |  | 4.6.0 | 当按住 Shift 键同时勾选复选框转为范围选择时会触发的事件 |
| checkbox-range-start |  | { $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择开始时会触发的事件 |
| checkbox-range-change |  | { records, reserves, $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择内的行数发生变化时会触发的事件 |
| checkbox-range-end |  | { records, reserves, $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择结束时会触发的事件 |
| cell-click |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, triggerRadio, triggerCheckbox, triggerTreeNode, triggerExpandNode, $event } |  |  |  |
| cell-dblclick |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-menu |  | { type, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-mouseenter |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-mouseleave |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-delete-value |  | { row, rowIndex, column, columnIndex, activeArea, cellAreas, $event } |  | 4.6.15 | 只对 keyboard-config.isDel 有效，当按下删除键指定清空单元格值时会触发该事件 |
| header-cell-click |  | { $rowIndex, column, columnIndex, $columnIndex, triggerResizable, triggerSort, triggerFilter, $event } |  |  |  |
| header-cell-dblclick |  | { $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| header-cell-menu |  | { type, column, columnIndex, $event } |  |  |  |
| footer-cell-click |  | { items, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| footer-cell-dblclick |  | { items, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| footer-cell-menu |  | { type, column, columnIndex, $event } |  |  |  |
| clear-merge |  | { mergeCells, mergeFooterItems, $event } |  | 4.0.18 | 当用户点击取消所有临时合并时会触发该事件 |
| sort-change |  | { column, field, order, sortBy, sortList, $event } |  |  |  |
| clear-sort |  | { sortList, $event } |  | 4.0.18 | 当用户点击清除所有排序时会触发该事件 |
| clear-all-sort |  | { cols, sortList, $event } |  | 4.13.27 |  |
| filter-change |  | { column, field, values, datas, filterList, $event } |  |  |  |
| filter-visible |  | { column, field, visible, filterList, $event } |  | 4.1.0 | 当筛选面板被触发时会触发该事件 |
| clear-filter |  | { filterList, $event } |  | 4.0.18 | 当用户点击清除所有筛选条件时会触发该事件 |
| clear-all-filter |  | { cols, filterList, $event } |  | 4.13.27 |  |
| resizable-change |  | { $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 已废弃，使用 column-resizable-change |
| column-resizable-change |  | { resizeColumn, resizeWidth, $rowIndex, column, columnIndex, $columnIndex, $event } |  | 4.10.6 |  |
| row-resizable-change |  | { row, $rowIndex, rowIndex, column, columnIndex, $columnIndex, $event } |  | 4.10.6 |  |
| toggle-row-expand |  | { expanded, column, columnIndex, $columnIndex, $event } |  | 4.13.6 |  |
| toggle-tree-expand |  | { expanded, row, column, columnIndex, $columnIndex, $event } |  |  |  |
| menu-click |  | { menu, type, row, rowIndex, column, columnIndex, $event } |  |  |  |
| cell-selected |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| edit-closed |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| edit-actived |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  | 已废弃，使用 edit-activated |
| edit-activated |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  | 4.5.17 |  |
| edit-disabled |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| valid-error |  | { rule, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| scroll |  | { type, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, scrollHeight, scrollWidth, bodyWidth, bodyHeight, isX, isY, $event } |  | 4.8.8 |  |
| scroll-boundary |  | { type, direction, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, scrollHeight, scrollWidth, bodyWidth, bodyHeight, isX, isY, $event } |  | 4.8.10 |  |
| custom |  | { type, $event } |  |  | 如果与工具栏关联，在个性化列按钮被手动点击后会触发该事件 |
| custom-open |  | { $event } |  | 4.19.22 |  |
| custom-close |  | { $event } |  | 4.19.22 |  |
| custom-cancel |  | { $event } |  | 4.19.22 |  |
| custom-reset |  | { $event } |  | 4.19.22 |  |
| custom-confirm |  | { $event } |  | 4.19.22 |  |
| custom-sort-change |  | { newColumn, oldColumn, dragColumn, dragPos, dragToChild, offsetIndex, $event } |  | 4.17.0 |  |
| custom-fixed-change |  | { column, fixed, $event } |  | 4.13.45 |  |
| custom-visible-change |  | { column, checked, $event } |  | 4.13.45 |  |
| custom-visible-all |  | { checked, $event } |  | 4.13.45 |  |
| custom-align-change |  | { align, $event } |  | 4.19.23 |  |
| custom-header-align-change |  | { headerAlign, $event } |  | 4.19.23 |  |
| custom-footer-align-change |  | { footerAlign, $event } |  | 4.19.23 |  |
| open-fnr |  | { tab, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框被打开时会触发该事件 |
| hide-fnr |  | { tab } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框被隐藏时会触发该事件 |
| show-fnr |  | { tab } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框被打显示时会触发该事件 |
| fnr-change |  | { tab, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框的 Tab 页被切换时会触发该事件 |
| fnr-find |  | { findValue, row, column, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在点击查找时会触发该事件 |
| fnr-find-all |  | { findValue, result, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在点击查找所有时会触发该事件 |
| fnr-replace |  | { findValue, replaceValue, row, column, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在点击替换时会触发该事件 |
| fnr-replace-all |  | { findValue, replaceValue, result, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isFNR 配置时有效，在点击替换所有时会触发该事件 |
| cell-area-copy |  | { status, invalid, targetAreas, cellValues, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isClip 配置时有效，在单元格被复制时会触发该事件 |
| cell-area-cut |  | { status, invalid, targetAreas, cellValues, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isClip 配置时有效，在单元格被剪贴时会触发该事件 |
| cell-area-paste |  | { status, invalid, targetAreas, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isClip 配置时有效，在单元格被粘贴时会触发该事件 |
| cell-area-merge |  | { status, targetAreas, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isMerge 配置时有效，在单元格临时合并、取消时会触发该事件 |
| clear-cell-area-merge |  | { mergeCells, $event } |  | ExtendCellArea@4.0.0 | 只对 keyboard-config.isMerge 配置时有效，用户点击单元格取消时会触发该事件 |
| clear-cell-area-selection |  | { cellAreas, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，用户点击表格之外选取区域被清除时会触发该事件 |
| header-cell-area-selection |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, targetRows, targetCols, $event } |  | ExtendCellArea@4.0.0 | 只对 area-config.selectCellByHeader 配置时有效，点击列头选取当前列的所有单元格时会触发该事件 |
| cell-area-selection-start |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，在单元格区域选取开始时会触发该事件 |
| cell-area-selection-drag |  | { rows, cols, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，在单元格区域选取过程中持续触发该事件 |
| cell-area-selection-end |  | { rows, cols, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，在单元格区域选取结束时会触发该事件 |
| cell-area-selection-invalid |  | { row, column, $event } |  | ExtendCellArea@4.0.0 | 用于 area-config.excludeFields,area-config.includeFields 配置是否禁用，鼠标在单元格区域选取被禁用时会触发该事件 |
| cell-area-extension-start |  | { targetRows, targetCols, fixed, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展开始时会触发该事件 |
| cell-area-extension-drag |  | { targetRows, targetCols, rows, cols, fixed, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展过程中持续触发该事件 |
| cell-area-extension-end |  | { targetRows, targetCols, rows, cols, fixed, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展结束时会触发该事件 |
| cell-area-extension-fill |  | { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction, $event } |  | ExtendCellArea@4.7.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展并填充值时会触发该事件 |
| cell-area-fill-copy |  | { cellAreas, $event } |  | ExtendCellArea@4.11.1 |  |
| cell-area-selection-all-start |  | { $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，按快捷键全选所有单元格开始时会触发该事件 |
| cell-area-selection-all-end |  | { rows, cols, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，按快捷键全选所有单元格结束时会触发该事件 |
| cell-area-selection-fill |  | { rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction, $event } |  | ExtendCellArea@4.9.1 | 只对 area-config.extendByCopy 或 area-config.extendByCalc 配置时有效，当对扩展区域进行数据填充时会触发该事件 |
| cell-area-arrows-start |  | { rows, cols, targetRows, targetCols, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，通过 Shift 键向指定方向移动选取区域开始时会触发该事件 |
| cell-area-arrows-end |  | { rows, cols, targetRows, targetCols, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，通过 Shift 键向指定方向移动选取区域结束时会触发该事件 |
| active-cell-change-start |  | { row, column, activeArea, isTab, isEnter, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 与 keyboard-config.isArrow\|isEnter\|isTab 配置时有效，通过按键或鼠标切换活动单元格开始时会触发该事件 |
| active-cell-change-end |  | { row, column, activeArea, beforeActiveArea, isTab, isEnter, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 与 keyboard-config.isArrow\|isEnter\|isTab 配置时有效，通过按键或鼠标切换活动单元格结束时会触发该事件 |
| row-dragstart |  | { row, column, $event } |  | 4.8.1 |  |
| row-dragover |  | { oldRow, targetRow, dragRow, dragPos, $event } |  | 4.8.1 |  |
| row-dragend |  | { newRow, oldRow, dragRow, dragPos, dragToChild, offsetIndex, $event } |  | 4.8.1 |  |
| row-remove-dragend |  | { row, $event } |  | 4.16.1 |  |
| row-insert-dragend |  | { newRow, oldRow, dragRow, dragPos, dragToChild, offsetIndex, $event } |  | 4.16.1 |  |
| column-dragstart |  | { column, $event } |  | 4.9.0,4.10.1 |  |
| column-dragover |  | { oldColumn, targetColumn, dragColumn, dragPos, dragToChild, $event } |  | 4.9.0,4.10.1 |  |
| column-dragend |  | { newColumn, oldColumn, dragColumn, dragPos, offsetIndex, $event } |  | 4.9.0 |  |
| enter-append-row |  | { row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex } |  | 4.9.15 | 只对 isEnter=true 有效，当通过回车键自动新增行之后触会发该事件 |
| tab-append-row |  | { row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex } |  | 4.18.0 | 只对 isTab=true 有效，当通过Tab键自动新增行之后触会发该事件 |
| undo |  | {} |  | 4.19.0 |  |
| redo |  | {} |  | 4.19.0 |  |
| page-change |  | { type, currentPage, pageSize, $event } |  |  | 只对 pager-config 配置时有效，分页发生改变时会触发该事件 |
| form-submit |  | { data, $event } |  |  | 只对 form-config 配置时有效，表单提交时会触发该事件 |
| form-submit-invalid |  | { data, errMap, $event } |  |  | 只对 form-config 配置时有效，表单提交时如果校验不通过会触发该事件 |
| form-reset |  | { data, $event } |  |  | 只对 form-config 配置时有效，表单重置时会触发该事件 |
| form-toggle-collapse |  | { status, data, $event } |  |  | 即将废弃，请使用 form-collapse |
| form-collapse |  | { status, data, $event } |  |  | 只对 form-config 配置时有效，当折叠按钮被手动点击时会触发该事件 |
| proxy-query |  | { status, isReload, isInited } |  | 4.3.10 | 只对 proxy-config.ajax.query 配置时有效，当手动点击查询时会触发该事件 |
| proxy-delete |  | { status } |  | 4.3.10 | 只对 proxy-config.ajax.delete 配置时有效，当手动点击删除时会触发该事件 |
| proxy-save |  | { status } |  | 4.3.10 | 只对 proxy-config.ajax.save 配置时有效，当手动点击保存时会触发该事件 |
| toolbar-button-click |  | { code, button, $event } |  |  | 只对 toolbar.buttons 配置时有效，当左侧按钮被点击时会后触发该事件 |
| toolbar-tool-click |  | { code, tool, $event } |  | 4.0.7 | 只对 toolbar.tools 配置时有效，当右侧工具被点击时会后触发该事件 |
| zoom |  | { type, $event } |  |  | 当最大化或还原操作被手动点击时会后触发该事件 |

### vxe-grid Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getEl() | HTMLDivElement |  |  | 4.11.19 | 获取容器元素 |
| loadData(data) | Promise<any> | data: array |  |  | 加载数据（对于表格数据需要重载、局部递增场景下可能会用到） |
| reloadData(data) | Promise<any> | data: array |  |  | 加载数据并清除所有状态（对于表格数据需要重载、局部更新被修改的数据） |
| updateData() | Promise<any> |  |  |  | 手动处理数据，用于手动排序与筛选（对于手动更改了排序、筛选...等条件后需要重新处理数据时可能会用到） |
| setRow(rows, record) | Promise<any> | rows: Row \| Row[], record: object |  | 4.7.1 | 修改行数据 |
| reloadRow(rows, record, field) | Promise<any> | rows: Row \| Row[], record: object, field?: string |  |  | 修改行数据并恢复到初始状态，比如编辑之后需要修改成未编辑状态。仅用于修改的数据，对新增的临时数据无效（对于行数据需要局部更改的场景中可能会用到） |
| reloadRowExpand(row) | Promise<any> | rows: Row |  | 4.1.1 | 重新懒加载展开行，并展开内容 |
| reloadExpandContent(row) | Promise<any> | rows: Row |  |  | 即将废弃，请使用 reloadRowExpand |
| reloadTreeExpand(row, autoExpand) | Promise<any> | rows: Row, autoExpand?: boolean |  | 4.1.1 | 重新懒加载树节点，并展开该节点 |
| reloadTreeChilds(row) | Promise<any> | rows: Row |  |  | 即将废弃，请使用 reloadTreeExpand |
| loadColumn(columns) | Promise<any> | columns: array |  |  | 加载列配置（对于表格列需要重载、局部递增场景下可能会用到） |
| reloadColumn(columns) | Promise<any> | columns: array |  |  | 加载列配置并恢复到初始状态（对于表格列需要重载、局部递增场景下可能会用到） |
| refreshColumn() | Promise<any> |  |  |  | 刷新列配置（对于动态修改属性、显示/隐藏列等场景下可能会用到） |
| createRow(records) | Promise<row\|rows> | records: object \| array |  |  | 创建 Row\|Rows 对象（对于某些特殊场景需要对数据进行手动插入时可能会用到） |
| createData(records) | Promise<Array> | records: array |  |  | 创建 data 对象（对于某些特殊场景可能会用到，会自动对数据的字段名进行检测，如果不存在就自动定义） |
| insert(records) | Promise<{row, rows}> | records?: object \| Array<object> |  |  | 往表格插入临时数据，从第一行插入一行或多行新数据 |
| insertAt(records, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, targetRowOrRowid?: string \| Row \| -1 \| 0 |  |  | 往表格插入临时数据，从指定位置插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| insertNextAt(records, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, targetRowOrRowid?: string \| Row \| -1 \| 0 |  | 4.5.3 | 往表格插入临时数据，从指定位置的下一行插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| insertChild(records, parentRowOrParentId) | Promise<{row, rows}> | records: object \| Array<object>, parentRowOrParentId: string \| Row |  | 4.9.32 | 用于树结构，往指定节点插入子级临时数据，从子级的第一行新增一行或多行新数据 |
| insertChildAt(records, parentRowOrParentId, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, parentRowOrParentId: string \| Row, targetRowOrRowid: string \| Row |  | 4.9.32 | 用于树结构，往指定节点插入子级临时数据 |
| insertChildNextAt(records, parentRowOrParentId, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, parentRowOrParentId: string \| Row, targetRowOrRowid: string \| Row |  | 4.9.32 | 与 insertChildAt 行为一致，区别就是会插入指定目标子级的到下一行 |
| revertData(rows, field) | Promise<any> | rows: Row \| Array<Row>, field?: string |  |  | 只对 keep-source 开启有效，还原指定行 row 或者整个表格的数据 |
| remove(rows) | Promise<{row, rows}> | rows: Row \| Array<Row> |  |  | 删除指定行数据，指定 row 或 [row, ...] 删除多条数据，如果为空则删除所有数据 |
| removeCheckboxRow() | Promise<{row, rows}> |  |  |  | 删除复选框选中的行数据 |
| removeRadioRow() | Promise<{row, rows}> |  |  |  | 删除单选框选中的行数据 |
| removeCurrentRow() | Promise<{row, rows}> |  |  |  | 删除当前行选中的行数据 |
| removeInsertRow() | Promise<{row, rows}> |  |  | 4.0.30 | 删除新增的临时数据 |
| removeMergeCells(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  |  | 取消单元格的临时合并状态，如果为数组，则取消多个合并 |
| removeMergeHeaderCells(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  | 4.16.2 |  |
| removeMergeFooterCells(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  | 4.16.2 |  |
| removeMergeFooterItems(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  |  | 取消表尾的临时合并状态，如果为数组，则取消多个合并 |
| getParams() | any |  |  | 4.7.32 | 获取自定义的 params 属性 |
| getRowSeq(row) | string \| number | row: Row |  | 4.1.9 | 根据 row 获取行的序号 |
| getRowIndex(row) | number | row: Row |  |  | 根据 row 获取相对于 data 中的索引 |
| getVTRowIndex(row) | number | row: Row |  |  | 根据 row 获取相对于当前数据中的索引 |
| getVMRowIndex(row) | number | row: Row |  |  | 根据 row 获取渲染中的虚拟索引 |
| getTreeRowChildren(rowOrRowid) | any[] | rowOrRowid: string \| Row |  | 4.9.11 | 只对 tree-config 有效，用于树形结构，获取指定行的子级 |
| getTreeRowLevel(rowOrRowid) | any | rowOrRowid: string \| Row |  | 4.9.11 |  |
| getTreeParentRow(rowOrRowid) | number | rowOrRowid: string \| Row |  | 4.16.0 | 只对 tree-config 有效，用于树形结构，获取指定行的层级 |
| getParentRow(rowOrRowid) | any | rowOrRowid: string \| Row |  | 4.1.17 | 已废弃，请使用 getTreeParentRow |
| getRowNode(tr) | {item, items, index, parent} | tr: Element |  |  | 根据 tr 元素获取对应的 row 信息 |
| getColumns() | Array |  |  |  | 获取表格的可视的列 |
| getColid(column) | String | column: ColumnConfig |  | 4.7.26 | 根据列获取列的唯一主键 |
| getColumnById(colid) | Column | colid: string |  |  | 根据列的唯一主键获取列 |
| getColumnByField(field) | Column | field: string |  |  | 根据列的字段名获取列 |
| getParentColumn(field) | Column | field: string |  | 4.7.66 | 如果存在，获取父级列 |
| getTableColumn() | {collectColumn, fullColumn, visibleColumn, tableColumn} |  |  |  | 获取当前表格的列（收集到的全量列、全量表头列、处理条件之后的全量表头列、当前渲染中的表头列） |
| getFullColumns() | Column[] |  |  | 4.9.19 | 获取表格的全量列 |
| getColumnIndex(column) | number | column: ColumnConfig |  |  | 根据 column 获取相对于 columns 中的索引 |
| getVMColumnIndex(column) | number | column |  |  | 根据 column 获取渲染中的虚拟索引 |
| getVTColumnIndex(column) | number | column |  |  | 根据 column 获取相对于当前表格列中的索引（分组表头可能会用到） |
| getColumnNode(cell) | {item, items, index, parent} | cell: HTMLTableDataCellElement \| HTMLTableHeaderCellElement |  |  | 根据 th/td 元素获取对应的 column 信息 |
| getSortColumns() | any[] |  |  |  | 获取当前排序的所有列信息 |
| getCheckedFilters() | any[] |  |  |  | 获取当前筛选的所有列信息 |
| getCellElement(row, fieldOrColumn) | HTMLTableDataCellElement \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  | 4.7.26 | 获取单元格对应的 TD 元素，如果是非可视区，则需要先滚动到可视区后再进行获取 |
| getCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  | 4.7.26 | 获取单元格的显示值，支持 formatter（除了插槽之外） |
| updateCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  | 4.18.3 |  |
| clearFormatterCache() | Promiae<void> |  |  | 4.18.3 |  |
| getHeaderCellLabel(fieldOrColumn) | string | fieldOrColumn?: string \| ColumnInfo |  | 4.19.5 |  |
| updateHeaderCellLabel(fieldOrColumn) | string | fieldOrColumn?: string \| ColumnInfo |  | 4.19.5 |  |
| clearHeaderFormatterCache() | Promiae<void> |  |  | 4.19.5 |  |
| getFooterCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  | 4.17.30 | 获取表尾单元格的显示值，支持 footer-formatter（除了插槽之外） |
| updateFooterCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  | 4.18.3 |  |
| clearFooterFormatterCache() | Promiae<void> |  |  | 4.18.3 |  |
| effectCellData(row, column, options) | VxeTableDefines.CellCacheResultObj | row: any, column: VxeTableDefines.ColumnInfo, options: VxeTableDefines.CellCacheHandleOptions |  | 4.19.9 |  |
| getTableData() | {fullData, visibleData, tableData, footerData} |  |  |  | 获取当前表格的数据（完整的全量表体数据、处理条件之后的全量表体数据、当前渲染中的表体数据、当前渲染中的表尾数据） |
| getFullData() | any[] |  |  | 4.9.19 | 获取完整的全量表体数据，如果是 tree-config 则返回带层级的树结构 |
| getRowById(rowid) | String | rowid: string |  |  | 根据行的唯一主键获取行（需要 row-config.keyField） |
| getRowid(row) | Row | row: Row |  |  | 根据行获取行的唯一主键（需要 row-config.keyField） |
| getData(rowIndex) | Array | rowIndex?: number |  |  | 获取数据，和 data 的行为一致，也可以指定索引获取数据 |
| getRecordset() | {insertRecords, removeRecords, updateRecords} |  |  |  | 获取表格数据集（获取插入、删除、更改的数据，对于增删改查表格非常方便） |
| getInsertRecords() | Array |  |  |  | 用于 edit-config，获取插入的临时数据 |
| getRemoveRecords() | Array |  |  |  | 获取已删除的数据 |
| getUpdateRecords() | Array |  |  |  | 只对 keep-source 开启有效，获取已修改的数据 |
| getUpdateCells() | Array<{row,field,newValue,oldValue}> |  |  | 4.19.19 | 只对 keep-source 开启有效，获取已修改的单元格 |
| getMergeCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  |  | 获取临时合并的单元格 |
| getMergeHeaderCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  | 4.16.2 |  |
| getMergeFooterCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  | 4.16.2 |  |
| getMergeFooterItems() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  |  | 获取临时合并的表尾 |
| getCurrentColumn() | ColumnConfig |  |  |  | 用于 column-config.isCurrent，获取当前列 |
| getCurrentRecord(isFull) | Row | isFull?: boolean |  |  | 用于 row-config.isCurrent，获取高亮的当前行数据 |
| getRadioRecord(isFull) | Row | isFull?: boolean |  |  | 用于 type=radio，获取当前已选中的行数据，包含当前列表（如果 isFull=true 包含完整列表） |
| getRadioReserveRecord(isFull) | Row | isFull?: boolean |  |  | 用于 radio-config.reserve，获取已保留选中的行数据，不包含当前列表（如果 isFull=true 不包含完整列表） |
| getCheckboxRecords(isFull) | Array<Row> | isFull?: boolean |  |  | 用于 type=checkbox，获取当前已选中的行数据，包含当前列表（如果 isFull=true 包含完整列表） |
| getCheckboxReserveRecords(isFull) | Array<Row> | isFull?: boolean |  |  | 用于 checkbox-config.reserve，获取已保留选中的行数据，不包含当前列表（如果 isFull=true 不包含完整列表） |
| getCheckboxIndeterminateRecords(isFull) | Array<Row> | isFull?: boolean |  |  | 用于 tree-config 和 type=checkbox，获取半选状态的行数据，包含当前列表（如果 isFull=true 包含完整列表） |
| getPendingRecords() | Array<Row> |  |  | 4.7.0 | 获取被标记为删除状态的数据 |
| getRowExpandRecords() | Array<Row> |  |  |  | 用于 expand-config，用于展开行，获取已展开的行数据 |
| getTreeExpandRecords() | Array<Row> |  |  |  | 用于 tree-config，用于树表格，获取已展开的节点（注意，即使父节点被收起，只要该节点还处于展开状态都能获取到） |
| getActiveRecord() | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex} | row |  |  |  |
| getEditRecord() | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex} | row |  | 4.2.4 |  |
| getEditCell() | { row, column } |  |  | 4.13.45 | 用于 edit-config，获取已激活编辑的单元格信息 |
| getSelectedCell() | { row, column } |  |  |  | 用于 mouse-config.selected，获取选中的单元格信息 |
| getCellAreas() | Array<{cols: ColumnConfig[], rows: any[]}> |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，用于获取鼠标选择的所有区域 |
| getActiveCellArea() | {column: ColumnConfig, row: any} |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，用于获取区域中的活动单元格 |
| getRowGroups() | { field }[] |  |  | 4.16.7 |  |
| getRowGroupFields() | string[] |  |  | 4.16.7 |  |
| getAggregateContentByRow(row) | any[] | row: any |  | 4.13.44 |  |
| getAggregateRowChildren(row) | any[] | row: any |  | 4.13.44 |  |
| refreshAggregateCalcValues() | Promise<any> |  |  | 4.17.23 |  |
| updateCellAreas() |  |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，更新已选区域的单元格样式 |
| getCopyCellArea() | VxeTableExtendCellAreaDefines.MouseCellArea[] |  |  | ExtendCellArea@4.7.0 | 如果功能被支持，用于 mouse-config.area，用于获取被标记为复制状态的所有区域 |
| getScroll() | { virtualX, virtualY, scrollTop, scrollLeft } |  |  |  | 获取表格的滚动状态 |
| getScrollData() | { virtualX, virtualY, scrollTop, scrollLeft, scrollbarHeight, scrollbarWidth, scrollHeight, scrollWidth, clientHeight, clientWidth } |  |  | 4.17.1 | 获取表格的滚动数据 |
| isActiveByRow(row) | boolean | row |  |  | 已废弃，请使用 isEditByRow |
| isEditByRow(row) | boolean | row |  | 4.2.4 | 用于 edit-config，判断行是否为激活编辑状态 |
| isInsertByRow(row) | boolean | row: Row |  |  | 用于 edit-config，判断行是否为插入的临时数据 |
| isUpdateByRow(row, field) | boolean | row: Row, field?: string |  |  | 只对 keep-source 开启有效，判断行数据是否发生改变 |
| isAllCheckboxChecked() | boolean |  |  |  | 用于 type=checkbox，判断列头复选框是否被选中 |
| isAllCheckboxIndeterminate() | boolean |  |  |  | 用于 type=checkbox，判断列头复选框是否被半选 |
| isCheckedByCheckboxRow(row) | boolean | row: Row |  |  | 用于 type=checkbox，判断复选行数据是否勾选 |
| isCheckedByCheckboxRowKey(key) | boolean | key: string |  | 4.9.26 | 用于 type=checkbox，判断复选行数据是否勾选 |
| isIndeterminateByCheckboxRow(row) | boolean | row: Row |  | 4.0.18 | 用于 type=checkbox，判断复选行数据是否半选 |
| isIndeterminateByCheckboxRowKey(key) | boolean | key: string |  | 4.9.26 | 用于 type=checkbox，判断复选行数据是否半选 |
| isCheckedByRadioRow(row) | boolean | row: Row |  |  | 用于 type=radio，判断单选行数据是否勾选 |
| isCheckedByRadioRowKey(key) | boolean | key: string |  | 4.9.26 | 用于 type=radio，判断单选行数据是否勾选 |
| isPendingByRow(row) | boolean | row: Row |  | 4.7.14 | 判断指定行是否被标记为删除状态 |
| isRowGroupExpandByRow(row) | boolean | row |  | 4.13.6 |  |
| isRowGroupRecord(row) | boolean | row |  | 4.13.6 |  |
| isAggregateExpandByRow(row) | boolean | row |  | 4.13.35 |  |
| isAggregateRecord(row) | boolean | row |  | 4.13.35 |  |
| isExpandByRow(row) | boolean | row |  |  | 已废弃，请使用 isRowExpandByRow |
| isRowExpandByRow(row) | boolean | row |  | 4.5.14 | 用于 expand-config，判断行是否为展开状态 |
| isRowExpandLoaded(row) | boolean | row |  |  | 用于 expand-config.lazy，用于懒加载展开行，判断展开行是否懒加载完成 |
| isTreeExpandByRow(row) | boolean | row: Row |  |  | 用于 tree-config，判断行是否为树形节点展开状态 |
| isTreeExpandLoaded(row) | boolean | row: Row |  |  | 用于 tree-config.lazy，用于懒加载树表格，判断树节点是否懒加载完成 |
| isFilter(fieldOrColumn) | boolean | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo |  |  | 判断指定列是否为筛选状态，如果为空则判断所有列 |
| isActiveFilterByColumn(fieldOrColumn) | boolean | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo |  | 4.14.0 | 判断指定列是否为筛选状态，如果为空则判断所有列 |
| updateFilterOptionStatus(option, checked) | Promise<void> | option: any, checked: boolean |  | 4.7.55 | 将筛选指定的选项设置为选中状态，配合 updateData 可以自定义筛选逻辑 |
| setFilter(fieldOrColumn, options, update) | Promise<void> | fieldOrColumn: string \| VxeTableDefines.ColumnInfo, options: VxeColumnPropTypes.Filters, update?: boolean |  |  | 用于 filters，修改筛选列的选项（在筛选条件更新之后可以调用 updateData 函数处理表格数据） |
| setFilterByEvent(event, fieldOrColumn, options) | Promise<void> | event: Event, fieldOrColumn: string \| VxeTableDefines.ColumnInfo, options: VxeColumnPropTypes.Filters |  | 4.13.28 |  |
| openFilter(fieldOrColumn) | Promise<void> | fieldOrColumn: string \| ColumnInfo |  | 4.1.9 | 用于 column.filters，手动弹出筛选面板 |
| getCustomStoreData() | VxeTableDefines.CustomStoreData |  |  | 4.7.7 | 用于 custom-config，用于获取个性化列设置信息，用于服务端保持 |
| setCustomStoreData(storeData) | Promise<void> | storeData: VxeTableDefines.CustomStoreData |  | 4.19.8 |  |
| getCustomVisible() | boolean |  |  | 4.15.1 |  |
| toggleCustom() | Promise<void> |  |  | 4.13.45 | 用于 custom-config，手动切换个性化列面板打开与关闭 |
| openCustom() | Promise<any> |  |  | 4.6.0 | 用于 custom-config，手动打开个性化列面板 |
| closeCustom() | Promise<any> |  |  | 4.6.0 | 用于 custom-config，手动关闭个性化列面板 |
| cancelCustom() | Promise<any> |  |  | 4.8.5 | 用于 custom-config，手动取消个性化列操作 |
| saveCustom() | Promise<any> |  |  | 4.8.5 | 用于 custom-config，手动保存个性化列操作 |
| resetCustom(options) | Promise<any> | options: boolean \| object |  | 4.8.5 | 用于 custom-config，重置个性化列操作 支持只重置指定的操作（列可视、列宽、冻结列、列顺序） |
| resetCustom(options).visible | boolean | true |  |  | 是否重置可视列状态 |
| resetCustom(options).resizable | boolean | false |  |  | 是否重置列宽拖动状态 |
| resetCustom(options).fixed | boolean | false |  |  | 是否重置冻结列状态 |
| resetCustom(options).order | boolean | false |  |  | 是否重置排序状态 |
| toggleCustomAllCheckbox() | Promise<any> |  |  | 4.8.5 | 用于 custom-config，手动切换个性化列全选状态 |
| setCustomAllCheckbox(checked) | Promise<any> | checked: boolean |  | 4.8.5 | 用于 custom-config，手动设置个性化列全选状态 |
| setActiveRow(row) | Promise<any> | row: Row |  |  | 已废弃，请使用 setEditRow |
| setEditRow(row, fieldOrColumn) | Promise<any> | row: Row, fieldOrColumn?: string \| VxeTableDefines.ColumnInfo |  | 4.2.4 | 用于 edit-config，激活行编辑并激活第一个单元格；默认激活第一列，可以指定列 fieldOrColumn |
| setActiveCell(row, fieldOrColumn) | Promise<any> | row: Row, fieldOrColumn: string \| VxeTableDefines.ColumnInfo |  |  | 已废弃， 请使用 setEditCell |
| setEditCell(row, fieldOrColumn) | Promise<any> | row: Row, fieldOrColumn: string \| VxeTableDefines.ColumnInfo |  | 4.2.4 | 用于 edit-config，激活单元格编辑 |
| setSelectCell(row, fieldOrColumn) | Promise<any> | row: Row, fieldOrColumn: string \| VxeTableDefines.ColumnInfo |  |  | 用于 mouse-config.selected，选中指定的单元格 |
| setCellAreas(areaConfigs, activeArea) | Promise<any> | areaConfigs: CellAreaConfig[], activeArea?: { area?: CellAreaConfig, row: Row, column: ColumnInfo } |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，选择指定区域的单元格（示例：setCellAreas([{ startRow, endRow, startColumn, endColumn }])） |
| setMergeCells(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  |  | 临时合并单元格，如果为数组则合并多个 |
| setMergeHeaderCells(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  | 4.16.2 |  |
| setMergeFooterCells(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  | 4.16.2 |  |
| setMergeFooterItems(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  |  | 临时合并表尾，如果为数组则合并多个 |
| setRowGroupExpand(rows, expanded) | Promise<any> | rows: Row \| Array<Row>, expanded: boolean |  | 4.13.6 |  |
| setRowGroupExpandByField(groupFields, expanded) | Promise<any> | groupFields: string \| string[], expanded: boolean |  | 4.15.0 |  |
| setAllRowGroupExpand(expanded) | Promise<any> | expanded: boolean |  | 4.13.6 |  |
| setRowGroups(fieldOrColumns) | Promise<any> | fieldOrColumns: string \| string[] \| VxeTableDefines.ColumnInfo \| VxeTableDefines.ColumnInfo[] |  | 4.13.6 |  |
| setRowExpand(rows, expanded) | Promise<any> | rows: Row \| Array<Row>, expanded: boolean |  |  | 用于 expand-config，设置展开行，二个参数设置这一行展开与否 |
| setAllRowExpand(expanded) | Promise<any> | expanded: boolean |  |  | 用于 expand-config，设置所有行的展开与否（如果是关闭所有行，可以使用 clearRowExpand 快速清除） |
| setTreeExpand(rows, expanded) | Promise<any> | rows: Row \| Array<Row>, expanded: boolean |  |  | 用于 tree-config，设置展开树形节点，二个参数设置这一行展开与否 |
| setAllTreeExpand(expanded) | Promise<any> | expanded: boolean |  |  | 用于 tree-config，设置所有树节点的展开与否（如果是关闭所有树节点，可以使用 clearTreeExpand 快速清除） |
| setCurrentRow(row) | Promise<any> | row: Row |  |  | 用于 row-config.isCurrent，设置指定行为高亮状态 |
| setCurrentColumn(fieldOrColumn) | Promise<any> | fieldOrColumn: string \| VxeTableDefines.ColumnInfo |  |  | 用于 column-config.isCurrent，设置某列行为高亮状态 |
| setRadioRow(row) | Promise<any> | row: any |  |  | 用于 type=radio 单选框，设置指定行为选中状态 |
| setRadioRowKey(key) | Promise<any> | key: string |  | 4.9.26 | 用于 type=radio 单选框，设置指定行为选中状态 |
| setPendingRow(row) | Promise<any> | row: Row |  | 4.7.0 | 设置指定行为删除状态 |
| setCheckboxRow(rows, checked) | Promise<any> | rows: Row \| Array<Row>, checked: boolean \| { checked: boolean, force: boolean } |  |  | 用于 type=checkbox 复选框，设置行为选中状态，第二个参数为选中与否 |
| setCheckboxRowKey(keys, checked) | Promise<any> | keys: string \| string[], checked: boolean |  | 4.9.26 | 用于 type=checkbox 复选框，设置行为选中状态，第二个参数为选中与否 |
| setCheckboxRowByKey(keys, checked) | Promise<any> | keys: string \| string[], checked: boolean \| { checked: boolean, force: boolean } |  | 4.24.0 | 用于 type=checkbox 复选框，设置行为选中状态，第二个参数为选中与否 |
| setAllCheckboxRow(checked) | Promise<any> | checked: boolean \| { checked: boolean, force: boolean } |  |  | 用于 type=checkbox，设置所有行的选中状态 |
| toggleCheckboxRow(row, options) | Promise<any> | row: Row, options?: { force: boolean } |  |  | 用于 type=checkbox，切换某一行的选中状态 |
| toggleAllCheckboxRow(options) | Promise<any> | options?: { force: boolean } |  |  | 用于 type=checkbox，切换所有行的选中状态 |
| togglePendingRow() | Promise<any> |  |  | 4.7.0 | 切换与取消标记为删除状态 |
| toggleRowExpand(row) | Promise<any> | row: Row |  |  | 用于 type=expand，切换展开行的状态 |
| toggleTreeExpand(row) | Promise<any> | row: Row |  |  | 用于 tree-config，切换展开树形节点的状态 |
| clearMergeCells() | Promise<any> |  |  |  | 手动清除临时合并的单元格 |
| clearMergeHeaderCells() | Promise<any> |  |  | 4.16.2 |  |
| clearMergeFooterCells() | Promise<any> |  |  | 4.16.2 |  |
| clearMergeFooterItems() | Promise<any> |  |  |  | 手动清除临时合并的表尾 |
| clearCurrentRow() | Promise<any> |  |  |  | 用于 row-config.isCurrent，手动清空当前高亮的状态 |
| clearCurrentColumn() | Promise<any> |  |  |  | 用于 column-config.isCurrent，手动清空当前高亮的状态 |
| clearRadioRow() | Promise<any> |  |  |  | 用于 type=radio，手动清空用户的选择 |
| clearRadioReserve() | Promise<any> |  |  |  | 用于 radio-config.reserve，手动清空用户保留选中的行数据 |
| clearCheckboxRow() | Promise<any> |  |  |  | 用于 type=checkbox，手动清空用户的选择 |
| clearCheckboxReserve() | Promise<any> |  |  |  | 用于 checkbox-config.reserve，手动清空用户保留选中的行数据 |
| clearPendingRow() | Promise<any> |  |  | 4.7.0 | 手动清空被标记为删除状态数据，还原成正常状态 |
| clearRowGroupExpand() | Promise<any> |  |  | 4.13.6 |  |
| clearRowGroups() | Promise<any> |  |  | 4.13.6 |  |
| clearRowExpand() | Promise<any> |  |  |  | 用于 type=expand，手动清空展开行状态，数据会恢复成未展开的状态 |
| clearRowExpandLoaded(row) | Promise<any> | row: any |  |  | 用于 expand-config.lazy，手动清空懒加载展开行的状态，数据会恢复成未展开的状态，当再次展开时会重新加载 |
| clearTreeExpand() | Promise<any> |  |  |  | 用于 tree-config，手动清空树形节点的展开状态，数据会恢复成未展开的状态 |
| clearTreeExpandLoaded(rows) | Promise<any> | rows: any \| any[] |  |  | 用于 tree-config.lazy，手动清空懒加载树节点的状态，数据会恢复成未展开的状态，当再次展开时会重新加载 |
| clearSort(fieldOrColumn) | Promise<any> | fieldOrColumn?: string \| ColumnConfig |  |  | 手动清空排序条件，数据会恢复成未排序的状态 |
| clearSortByEvent(event, fieldOrColumn) | Promise<any> | event: Event, fieldOrColumn?: string \| ColumnConfig |  | 4.13.27 |  |
| clearFilter(fieldOrColumn) | Promise<any> | fieldOrColumn?: string \| ColumnConfig |  |  | 手动清空筛选条件（如果不传 column 则清空所有筛选条件），数据会恢复成未筛选的状态 |
| clearFilterByEvent(event, fieldOrColumn) | Promise<any> | event: Event, fieldOrColumn?: string \| ColumnConfig |  | 4.13.27 |  |
| clearSelected() | Promise<any> |  |  |  | 手动清除单元格选中状态 |
| clearActived() | Promise<any> |  |  |  | 已废弃，请使用 clearEdit |
| clearEdit() | Promise<any> |  |  | 4.2.4 | 手动清除单元格激活状态 |
| clearCellAreas(area) | Promise<any> | area?: any |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，用于清除鼠标选择的区域，可以指定清除的区域 |
| clearCopyCellArea() | Promise<any> |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，手动清除标记为复制粘贴的区域 |
| clearData(rows, field) | Promise<any> | rows?: Row \| Array<Row>, field?: string |  |  | 手动清空单元格内容，如果不创参数，则清空整个表格内容，如果传了行则清空指定行内容，如果传了指定字段，则清空该字段内容 |
| clearScroll() | Promise<any> |  |  |  | 手动清除滚动相关信息，还原到初始状态 |
| clearValidate() | Promise<any> |  |  |  | 手动清除校验 |
| clearAll() | Promise<any> |  |  |  | 手动清除表格所有选项，还原到初始状态（对于增删改查的场景中可能会用到，比如在数据保存之后清除表格缓存） |
| resetFilter() | Promise<any> | fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 手动重置指定列的筛选面板选项 |
| resetFilterByEvent(event) | Promise<any> | event: Event, fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 区别就是会触发 filter-change 事件 |
| resetFilterPanel() | Promise<any> |  |  | 4.9.6 | 只能在筛选面板中使用，手动重置筛选面板选项 |
| resetFilterPanelByEvent(event) | Promise<any> | event: Event |  | 4.13.18 | 区别就是会触发 filter-change 事件 |
| saveFilter(fieldOrColumn) | Promise<any> | fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 手动保存指定列的筛选面板选项 |
| saveFilterByEvent(event, fieldOrColumn) | Promise<any> | event: Event, fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 区别就是会触发 filter-change 事件 |
| saveFilterPanel() | Promise<any> |  |  | 4.9.6 | 只能在筛选面板中使用，手动保存筛选面板选项 |
| saveFilterPanelByEvent(event) | Promise<any> | event: Event |  | 4.13.18 | 区别就是会触发 filter-change 事件 |
| resetColumn(options) | Promise<any> | options: boolean \| object |  |  | 手动重置列的显示隐藏、列宽拖动的状态；如果为 true 则重置所有状态（如果已关联工具栏，则会同步更新） |
| resetColumn(options).visible | boolean | true |  |  | 是否重置可视列状态 |
| resetColumn(options).resizable | boolean | false |  |  | 是否重置列宽拖动状态 |
| resetColumn(options).fixed | boolean | false |  |  | 是否重置冻结列状态 |
| resetColumn(options).order | boolean | false |  |  | 是否重置排序状态 |
| closeFilter() | Promise<any> |  |  |  | 手动关闭筛选面板 |
| closeTooltip() | Promise<any> |  |  |  | 手动关闭 tooltip 提示 |
| closeMenu() | Promise<any> |  |  |  | 手动关闭右键菜单 |
| closeFNR() | Promise<any> |  |  | ExtendCellArea@4.0.0 | 手动关闭查找与替换窗口 |
| updateFooter() | Promise<any> |  |  |  | 手动更新表尾（对于某些需要频繁更新的场景下可能会用到） |
| updateStatus(slotParams) | Promise<any> | slotParams: { row, column } |  |  | 更新单元格状态（当使用自定义渲染时可能会用到） |
| setColumnFixed(fieldOrColumns, fixed) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[], fixed: string |  | 4.4.2 | 设置指定列为冻结列 |
| clearColumnFixed(fieldOrColumns) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[] |  | 4.4.2 | 取消指定的冻结列 |
| hideColumn(fieldOrColumns) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[] |  |  | 隐藏指定列 |
| showColumn(fieldOrColumns) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[] |  |  | 显示指定列 |
| setColumnWidth(fieldOrColumns, width) | Promise<{ status }> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[], width: number \| string | px, % | 4.3.12 | 设置列宽 |
| getColumnWidth(fieldOrColumns) | number | fieldOrColumn:  string \| ColumnConfig |  | 4.3.12 | 获取列宽 |
| setRowHeight(rowOrId, height) | Promise<{ status }> | rowOrId: string \| any \| string[] \| any[], height: number \| string | px, % | 4.10.6 | 设置行高 |
| getRowHeight(rowOrId) | number | rowOrId: string \| any |  | 4.10.6 | 获取行高 |
| setRowHeightConf(heightConf) | Promise<{ status }> | heightConf: Record<string, number> |  | 4.10.6 | 批量设置行高 |
| getRowHeightConf(isFull) | Record<string, number> | isFull?: boolean |  | 4.10.6 | 批量获取行高 |
| recalcRowHeight() | Promise<void> |  |  | 4.15.5 |  |
| moveColumnTo(fieldOrColumn, targetFieldOrColumn, options) | Promise<{ status }> | fieldOrColumn: string \| ColumnConfig, targetFieldOrColumn: string \| ColumnConfig, options?: { isCrossDrag?: boolean, dragToChild?: boolean, dragPos?: "left" } |  | 4.11.19 | 移动列到指定列的位置 |
| moveRowTo(rowidOrRow, targetRowidOrRow, options) | Promise<{ status }> | rowidOrRow: Row, targetRowidOrRow: Row, options?: { isCrossDrag?: boolean, dragToChild?: boolean, dragPos?: "top" } |  | 4.11.19 | 移动行到指定行的位置 |
| scrollTo(x, y) | Promise<any> | x: { top, left } \| number \| null, y?: number |  |  | 如果有滚动条，则滚动到对应的位置 |
| scrollToRow(rowOrRowid, fieldOrColumn, options) | Promise<any> | rowOrRowid: Row \| string \| number, fieldOrColumn?: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToRowConfig |  |  | 如果有滚动条，则滚动到对应的行（对于某些特定的场景可能会用到，比如定位到某一行） |
| scrollToStartRow(fieldOrColumn, options) | Promise<any> | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToRowConfig |  | 4.17.37 | 如果有滚动条，则滚动到第一行 |
| scrollToEndRow(fieldOrColumn, options) | Promise<any> | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToRowConfig |  | 4.17.37 | 如果有滚动条，则滚动到最后一行 |
| scrollToColumn(fieldOrColumn, options) | Promise<any> | fieldOrColumn: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToColumnConfig |  |  | 如果有滚动条，则滚动到对应的列（对于某些特定的场景可能会用到，比如定位到某一列） |
| scrollToStartColumn(options) | Promise<any> | options?: VxeTableDefines.ScrollToColumnConfig |  | 4.17.37 | 如果有滚动条，则滚动到第一列 |
| scrollToEndColumn(options) | Promise<any> | options?: VxeTableDefines.ScrollToColumnConfig |  | 4.17.37 | 如果有滚动条，则滚动到最后一列 |
| sort(sortConfs, order) | Promise<any> | sortConfs: string \| { field: string \| ColumnInfo, order: 'desc' \| 'asc' \| null } \| { field: string \| ColumnInfo, order?: 'desc' \| 'asc' \| null }[], order?: 'desc' \| 'asc' \| null |  |  | 手动对表格进行排序（如果 order 为空则自动切换排序） |
| setSort(sortConfs, update) | Promise<any> | sortConfs: { field: string \| ColumnInfo, order: 'desc' \| 'asc' \| null } \| { field: string \| ColumnInfo, order?: 'desc' \| 'asc' \| null }[], update?: boolean |  | 4.9.21 | 手动对表格进行排序，如果 update=true 则同时更新数据，否则只改变排序状态 |
| setSortByEvent(event, sortConfs) | Promise<any> | event: Event, sortConfs: { field: string \| ColumnInfo, order: 'desc' \| 'asc' \| null } \| { field: string \| ColumnInfo, order?: 'desc' \| 'asc' \| null }[] |  | 4.13.28 |  |
| isSort(fieldOrColumn) | boolean | fieldOrColumn?: string \| ColumnInfo |  |  | 判断指定列是否为排序状态，如果为空则判断所有列 |
| recalculate(refull) | Promise<any> | refull?: boolean |  |  | 重新计算表格，如果传 true 则进行完整计算（对于某些特殊场景可能会用到，比如隐藏的表格、重新计算列宽...等） |
| refreshScroll() | Promise<any> |  |  |  | 刷新滚动操作，手动同步滚动相关位置（对于某些特殊的操作，比如滚动条错位、固定列不同步） |
| validate(rows) | Promise<ErrMap> | rows?: boolean \| Row \| Row[] |  |  | 快速校验，如果存在记录不通过的记录，则返回不再继续校验（异步校验除外）；如果第一个参数为 true 则校验当前表格数据，如果指定 row 或 rows 则校验指定行或多行，如果不指定数据，则默认只校验临时变动的数据，例如新增或修改 |
| fullValidate(rows) | Promise<ErrMap> | rows?: boolean \| Row \| Row[] \| |  |  | 完整校验，和 validate 的区别就是默认校验当前表格数据并且给有效数据中的每一行进行校验 |
| validateField(rows, fieldOrColumns) | Promise<ErrMap> | rows?: boolean \| Row \| Row[], fieldOrColumns: string \| ColumnInfo \| string[] \| ColumnInfo[] |  | 4.8.16 |  |
| fullValidateField(rows, fieldOrColumns) | Promise<ErrMap> | rows?: boolean \| Row \| Row[] \|, fieldOrColumns: string \| ColumnInfo \| string[] \| ColumnInfo[] |  | 4.8.16 |  |
| exportData(options) | Promise<any> | options: object |  |  | 将表格数据导出（树结构和虚拟滚动只允许导出数据源） |
| exportData(options).filename | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 文件名 |
| exportData(options).sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| exportData(options).type | string | csv | csv, html, xml, txt |  | 文件类型 |
| exportData(options).types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |
| exportData(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| exportData(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| exportData(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| exportData(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| exportData(options).isHeader | boolean | true |  |  | 是否需要表头 |
| exportData(options).isTitle | boolean | true |  | 4.12.5 | 是否显示列标题 |
| exportData(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| exportData(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| exportData(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| exportData(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| exportData(options).isTreeAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有树层级 |
| exportData(options).isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有分组层级 |
| exportData(options).download | boolean | true |  |  | 是否马上下载，如果设置为 false 则通过返回结果为内容的 Promise |
| exportData(options).data | any[] |  |  |  | 指定数据 |
| exportData(options).columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| exportData(options).extraFields | string[] |  |  | 4.20.6 |  |
| exportData(options).includeFields | string[] |  |  | 4.9.30 | 用于指定哪些列 |
| exportData(options).excludeFields | string[] |  |  | 4.9.30 | 用于排除指定列 |
| exportData(options).checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| exportData(options).columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| exportData(options).dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| exportData(options).footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| exportData(options).remote | boolean | false |  |  | 是否服务端导出 |
| exportData(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| exportData(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| exportData(options).sheetMethod | ({ options, workbook, worksheet }) => void |  |  | 2.10.9 | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |
| exportData(options).exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |
| exportData(options).beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |
| exportData(options).afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |
| exportData(options).params | any |  |  | 4.8.0 |  |
| exportData(options).slots |  |  |  | 4.8.0 |  |
| exportData(options).slots.top |  | { options, params } |  |  |  |
| exportData(options).slots.bottom |  | { options, params } |  |  |  |
| exportData(options).slots.footer |  | { options, params } |  |  |  |
| exportData(options).slots.parameter |  | { options, params } |  |  |  |
| exportData(options).slots.default |  | { options, params } |  |  |  |
| openExport(options) | Promise<any> | options: object |  |  | 打开高级导出（只对 export-config 启用后有效） |
| openExport(options).filename | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 文件名 |
| openExport(options).sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| openExport(options).type | string | csv | csv, html, xml, txt |  | 文件类型 |
| openExport(options).types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |
| openExport(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| openExport(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| openExport(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| openExport(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| openExport(options).isHeader | boolean | true |  |  | 是否需要表头 |
| openExport(options).isTitle | boolean | true |  | 4.12.5 | 是否显示列标题 |
| openExport(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| openExport(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| openExport(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| openExport(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| openExport(options).isTreeAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有树层级 |
| openExport(options).isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有分组层级 |
| openExport(options).extraFields | string[] |  |  | 4.20.6 |  |
| openExport(options).includeFields | string[] |  |  | 4.9.30 | 用于指定哪些列 |
| openExport(options).excludeFields | string[] |  |  | 4.9.30 | 用于排除指定列 |
| openExport(options).checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| openExport(options).remote | boolean | false |  |  | 是否服务端导出 |
| openExport(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| openExport(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| openExport(options).sheetMethod | ({ options, workbook, worksheet }) => void |  |  | 2.10.9 | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |
| openExport(options).exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |
| openExport(options).beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |
| openExport(options).afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |
| openExport(options).params | any |  |  | 4.8.0 |  |
| openExport(options).slots |  |  |  | 4.8.0 |  |
| openExport(options).slots.top |  | { options, params } |  |  |  |
| openExport(options).slots.bottom |  | { options, params } |  |  |  |
| openExport(options).slots.footer |  | { options, params } |  |  |  |
| openExport(options).slots.parameter |  | { options, params } |  |  |  |
| openExport(options).slots.default |  | { options, params } |  |  |  |
| closeExport() | Promise<any> |  |  | 4.8.0 |  |
| importData(options) | Promise<any> | options: object |  |  | 将数据导入表格（只支持基本数据结构） |
| importData(options).mode | string | insertTop | covering, insertBottom, insertTop | 4.7.50,4.7.57 | 导入数据的方式 |
| importData(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| importData(options).types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |
| importData(options).encoding | string | utf-8 |  | 4.2.1 | 导入的文件的编码类型 |
| importData(options).remote | boolean | false |  |  | 是否服务端导入 |
| importData(options).importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |
| importData(options).beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |
| importData(options).afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |
| importData(options).params | any |  |  | 4.8.0 |  |
| importData(options).slots |  |  |  | 4.8.0 |  |
| importData(options).slots.top |  | { options, params } |  |  |  |
| importData(options).slots.bottom |  | { options, params } |  |  |  |
| importData(options).slots.footer |  | { options, params } |  |  |  |
| importData(options).slots.default |  | { options, params } |  |  |  |
| openImport(options) | Promise<any> | options: object |  |  | 打开高级导入（只对 import-config 启用后有效） |
| openImport(options).mode | string | insertTop | covering, insertBottom, insertTop | 4.7.50,4.7.57 | 导入数据的方式 |
| openImport(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| openImport(options).types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |
| openImport(options).encoding | string | utf-8 |  | 4.2.1 | 导入的文件的编码类型 |
| openImport(options).remote | boolean | false |  |  | 是否服务端导入 |
| openImport(options).importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |
| openImport(options).beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |
| openImport(options).afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |
| openImport(options).params | any |  |  | 4.8.0 |  |
| openImport(options).slots |  |  |  | 4.8.0 |  |
| openImport(options).slots.top |  | { options, params } |  |  |  |
| openImport(options).slots.bottom |  | { options, params } |  |  |  |
| openImport(options).slots.footer |  | { options, params } |  |  |  |
| openImport(options).slots.default |  | { options, params } |  |  |  |
| closeImport() | Promise<any> |  |  | 4.8.0 |  |
| print(options) | Promise<any> | options: object |  |  | 打印 |
| print(options).sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| print(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| print(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| print(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| print(options).isHeader | boolean | true |  |  | 是否需要表头 |
| print(options).isTitle | boolean | true |  | 4.12.5 | 是否显示列标题 |
| print(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| print(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| print(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| print(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| print(options).isTreeAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有树层级 |
| print(options).isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有分组层级 |
| print(options).data | any[] |  |  |  | 指定数据 |
| print(options).columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| print(options).extraFields | string[] |  |  | 4.20.6 |  |
| print(options).includeFields | string[] |  |  | 4.9.30 | 用于指定哪些列 |
| print(options).excludeFields | string[] |  |  | 4.9.30 | 用于排除指定列 |
| print(options).checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| print(options).columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| print(options).dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| print(options).footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| print(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| print(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| print(options).params | any |  |  | 4.8.0 |  |
| print(options).widthMode | string | default | default,auto,scale | 4.20.3 |  |
| print(options).content | string |  |  |  | 自定义打印的内容 |
| print(options).beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| print(options).printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| print(options).afterPrintMethod | ({ content, options }) => string |  |  | v4.21.0 | 该函数会在打印之后触发 |
| openPrint(options) | Promise<any> | options: object |  |  | 打开高级打印（只对 print-config 启用后有效） |
| openPrint(options).sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| openPrint(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| openPrint(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| openPrint(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| openPrint(options).isHeader | boolean | true |  |  | 是否需要表头 |
| openPrint(options).isTitle | boolean | true |  | 4.12.5 | 是否显示列标题 |
| openPrint(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| openPrint(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| openPrint(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| openPrint(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| openPrint(options).isTreeAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有树层级 |
| openPrint(options).isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有分组层级 |
| openPrint(options).extraFields | string[] |  |  | 4.20.6 |  |
| openPrint(options).includeFields | string[] |  |  | 4.9.30 | 用于指定哪些列 |
| openPrint(options).excludeFields | string[] |  |  | 4.9.30 | 用于排除指定列 |
| openPrint(options).checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| openPrint(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| openPrint(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| openPrint(options).params | any |  |  | 4.8.0 |  |
| openPrint(options).widthMode | string | default | default,auto,scale | 4.20.3 |  |
| openPrint(options).content | string |  |  |  | 自定义打印的内容 |
| openPrint(options).beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| openPrint(options).printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| openPrint(options).afterPrintMethod | ({ content, options }) => string |  |  | v4.21.0 | 该函数会在打印之后触发 |
| closePrint() | Promise<any> |  |  | 4.8.0 |  |
| getPrintHtml(options) | Promise<{html}> | options: object |  | 4.7.6 | 获取打印的 HTML 标签 |
| getPrintHtml(options).sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| getPrintHtml(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| getPrintHtml(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| getPrintHtml(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| getPrintHtml(options).isHeader | boolean | true |  |  | 是否需要表头 |
| getPrintHtml(options).isTitle | boolean | true |  | 4.12.5 | 是否显示列标题 |
| getPrintHtml(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| getPrintHtml(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| getPrintHtml(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| getPrintHtml(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| getPrintHtml(options).isTreeAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有树层级 |
| getPrintHtml(options).isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 如果存在，则自动展开所有分组层级 |
| getPrintHtml(options).extraFields | string[] |  |  | 4.20.6 |  |
| getPrintHtml(options).includeFields | string[] |  |  | 4.9.30 | 用于指定哪些列 |
| getPrintHtml(options).excludeFields | string[] |  |  | 4.9.30 | 用于排除指定列 |
| getPrintHtml(options).checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| getPrintHtml(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| getPrintHtml(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| getPrintHtml(options).params | any |  |  | 4.8.0 |  |
| getPrintHtml(options).widthMode | string | default | default,auto,scale | 4.20.3 |  |
| getPrintHtml(options).content | string |  |  |  | 自定义打印的内容 |
| getPrintHtml(options).beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| getPrintHtml(options).printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| getPrintHtml(options).afterPrintMethod | ({ content, options }) => string |  |  | v4.21.0 | 该函数会在打印之后触发 |
| saveFile(options) | Promise<any> | options: object |  |  | 保存文件到本地 |
| saveFile(options).filename | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 文件名 |
| saveFile(options).type | string |  |  |  | 文件类型 |
| saveFile(options).content | string \| Blob |  |  |  | 内容 |
| readFile(options) | Promise<{ file, files }> | options: object |  |  | 读取本地文件 |
| readFile(options).multiple | boolean | false |  |  | 是否允许多选 |
| readFile(options).types | Array | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 支持选取的文件类型 |
| readFile(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| openTooltip(target, content) | Promise<any> | target: HTMLElement, content: string \| number |  |  | 打开 tooltip 提示 |
| openFind() | Promise<any> |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，打开单元格查找功能 |
| openReplace() | Promise<any> |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，打开单元格替换功能 |
| openFNR(options) | Promise<any> | {type: 'find' \| 'replace'} |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，打开单元格查找与替换功能，type 可以指定默认页签 |
| clearHistory() | Promise<void> |  |  | 4.19.0 |  |
| undo() | Promise<{status: boolean}> |  |  | 4.19.0 |  |
| redo() | Promise<{status: boolean}> |  |  | 4.19.0 |  |
| connectToolbar($toolbar) | Promise<void> | $toolbar: VxeToolbarConstructor \| VxeToolbarInstance |  | 4.15.6 |  |
| focus() | Promise<any> |  |  |  | 使表格获取焦点 |
| blur() | Promise<any> |  |  |  | 使表格失去焦点 |
| commitProxy(code, ...arguments) |  | code: string |  |  | 给数据代理提交指令（支持额外的参数，例如：手动调用触发查询、保存等方法） |
| commitProxy(code, ...arguments).initial |  |  |  | 4.15.0 |  |
| commitProxy(code, ...arguments).reload |  |  |  |  |  |
| commitProxy(code, ...arguments).query |  |  |  |  |  |
| commitProxy(code, ...arguments).delete |  |  |  |  |  |
| commitProxy(code, ...arguments).save |  |  |  |  |  |
| commitProxy(code, ...arguments).insert |  |  |  |  |  |
| commitProxy(code, ...arguments).insert_edit |  |  |  |  |  |
| commitProxy(code, ...arguments).mark_cancel |  |  |  |  |  |
| commitProxy(code, ...arguments).remove |  |  |  |  |  |
| commitProxy(code, ...arguments).import |  |  |  |  |  |
| commitProxy(code, ...arguments).open_import |  |  |  | 4.14.0 |  |
| commitProxy(code, ...arguments).export |  |  |  |  |  |
| commitProxy(code, ...arguments).open_export |  |  |  | 4.14.0 |  |
| commitProxy(code, ...arguments).reset_custom |  |  |  |  |  |
| resetForm() | Promise<any> |  |  | 4.15.0 | 只对 form-config 有效，重置表单 |
| validateForm() | Promise<VxeFormDefines.ValidateErrorMapParams> |  |  | 4.15.0 | 只对 form-config 有效，对表单进行校验，返回校验结果 promise |
| validateFormField(field) | Promise<VxeFormDefines.ValidateErrorMapParams> | field: VxeFormItemPropTypes.Field \| VxeFormItemPropTypes.Field[] |  | 4.15.0 |  |
| clearFormValidate(field) | Promise<VxeFormDefines.ValidateErrorMapParams> | field?: VxeFormItemPropTypes.Field \| VxeFormItemPropTypes.Field[] |  | 4.15.0 |  |
| homePage() | Promise<any> |  |  | 4.15.0 | 只对 pager-config 有效，跳转首页 |
| homePageByEvent(evnt) | Promise<any> | evnt: Event |  | 4.15.0 |  |
| endPage() | Promise<any> |  |  | 4.15.0 | 只对 pager-config 有效，跳转末页 |
| endPageByEvent(evnt) | Promise<any> | evnt: Event |  | 4.15.0 |  |
| getCurrentPage() | number |  |  | 4.17.0 | 获取当前页数 |
| setCurrentPage(currentPage) | Promise<any> | currentPage: number |  | 4.15.0 |  |
| setCurrentPageByEvent(evnt, currentPage) | Promise<any> | evnt: Event, currentPage: number |  | 4.15.0 |  |
| getPageSize() | number |  |  | 4.17.0 | 获取每页大小 |
| setPageSize(pageSize) | Promise<any> | pageSize: number |  | 4.15.0 |  |
| setPageSizeByEvent(evnt, pageSize) | Promise<any> | evnt: Event, pageSize: number |  | 4.15.0 |  |
| zoom() | Promise<status> |  |  |  | 切换表格最大化/还原 |
| isMaximized() | Boolean |  |  |  | 判断是否最大化显示 |
| maximize() |  |  |  |  | 如果表格处于常规状态，则最大化表格 |
| revert() |  |  |  |  | 如果表格处于最大化状态，则还原表格 |
| getFormData() | any |  |  | 4.7.66 | 只对 form-config 有效，获取表单数据 |
| getFormItems(index) | Array | index? number |  |  | 只对 form-config 有效，获取表单项列表 |
| getFormFlatItems() | Array |  |  | 4.21.11 | 获取表单扁平化的项列表 |
| getFormNestedItems() | Array |  |  | 4.21.11 | 获取表单项列表，与 form-config.items 一致 |
| getFormItemByField(field) | any | field: string |  | 4.21.11 |  |
| getProxyInfo() | {data, filter, form, sort, pager, pendingRecords} |  |  |  | 获取数据代理信息 |
