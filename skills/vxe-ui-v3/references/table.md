---
name: vxe-table
description: 基于 vxe-pc-ui 的 Vue 3 编写表格代码。当用户要求使用 vxe-table 创建数据表格，涉及列定义（vxe-column/vxe-colgroup）、排序、筛选、编辑、树结构、展开行、虚拟滚动、右键菜单、导入导出打印、合并单元格、行分组、拖拽等表格能力时使用。不适用于大数据量高性能场景（改用 vxe-grid，见 grid 文件）；甘特图使用 vxe-gantt（见 gantt 文件）。
---

# vxe-table 表格

命名约定与易混点：

- `vxe-table` 是基础表格，来自 `vxe-table` 包；`vxe-grid` 是封装了表格、工具栏、分页、表单、自定义列等功能的高性能表格，大数据量场景优先用 `vxe-grid`。
- 列用 `vxe-column` 定义，分组表头用 `vxe-colgroup` 嵌套 `vxe-column`；`type` 特殊列取值 `seq`（序号）、`checkbox`（复选）、`radio`（单选）、`expand`（展开行）、`html`（HTML 内容）。
- 复杂配置集中在对象参数：`row-config`、`column-config`、`edit-config`、`tree-config`、`checkbox-config`、`radio-config`、`sort-config`、`filter-config`、`menu-config`、`tooltip-config`、`virtual-y-config`、`virtual-x-config`、`keyboard-config`、`aggregate-config`、`expand-config`、`valid-config` 等。
- 表格实例方法通过 `ref` 获取：`const $table = tableRef.value`，常用 `loadData`/`reloadData`/`getTableData`/`getCheckboxRecords`/`setEditRow`/`clearEdit`/`validate`/`exportData`/`print` 等。
- 危险语义状态用 `error`（不用 `danger`）；图标用 `vxe-icon-*` 前缀；size 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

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

## 关键用法模式

### 1. 数据源与行主键

`data` 支持对象数组（标准结构）或二维数组；深层结构可用 `row-config.keyField` 指定主键字段（不存在时表格自动生成）。深层结构中字段名的 `.` 是层级关键字，层级越深性能影响越大：

```vue
<template>
  <div>
    <vxe-table :row-config="{ keyField: 'id' }" :data="tableData">
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>
```

自定义主键生成逻辑用 `row-config.createKeyMethod`；`row-config.useKey` 开启后行对象可复用 key。

### 2. 特殊列类型

`type` 指定特殊列，配合 `width` 使用：

```vue
<template>
  <div>
    <vxe-table :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column type="checkbox" width="60"></vxe-column>
      <vxe-column type="radio" width="60"></vxe-column>
      <vxe-column type="expand" width="60">
        <template #content="{ row }">
          <div>Name：{{ row.name }}</div>
        </template>
      </vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
    </vxe-table>
  </div>
</template>
```

- `seq` 序号列：`seq-config.startIndex` 自定义起始序号，`seq-config.seqMethod` 自定义序号内容；树表格中 `tree-config.seqMode='increasing'` 自增序号、`'fixed'` 固定序号。
- `checkbox`/`radio` 列：见「多选与单选」一节。
- `expand` 列：见「展开行」一节。
- `html` 列（`type="html"` + `field`）：把字段值渲染为 HTML 标签，需配合 `row-config.useKey` 与 `column-config.useKey`，不支持与其他功能列共存；动态渲染任意 HTML 有 XSS 风险，内容必须可信。

### 3. 边框、尺寸与外观

`border` 取值：`false`/`'default'` 默认边框、`true`/`'full'` 完整边框、`'outer'` 外边框、`'inner'` 内边框、`'none'` 隐藏边框。`stripe` 开启斑马线样式；`round` 开启圆角边框；`padding` 去掉单元格默认边距：

```vue
<template>
  <div>
    <vxe-table border="inner" stripe round :data="tableData">
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>
```

`row-config.isHover` 启用 hover 行高亮；`size` 设置表格整体尺寸（`xlarge/large/default/medium/small/mini`）。

### 4. 列宽与冻结列

- `width`：固定像素或百分比；不设置时按表格宽度均匀分配。不要全部用固定像素（总宽小于表格宽度会出现空白区），可配合 `min-width` 或百分比等比例缩放。
- `min-width`：列最小宽度；`max-width`：列最大宽度（避免全部列都设置，否则会出现空白区）。
- `width='auto'`/`min-width='auto'`：根据内容自适应宽度；`column-config.auto-options` 可只针对单元格自适应而列头保持自动换行。
- `fixed='left'|'right'`：冻结列。横向内容多时把重要列冻结在两侧；**冻结列场景建议开启 `show-overflow`**，可大幅提升渲染速度并防止冻结列内组件重复渲染。

```vue
<template>
  <div>
    <vxe-table show-overflow :data="tableData">
      <vxe-column type="seq" width="70" fixed="left"></vxe-column>
      <vxe-column field="name" title="姓名" min-width="800"></vxe-column>
      <vxe-column field="role" title="岗位" width="400"></vxe-column>
      <vxe-column field="address" title="地址" fixed="right" width="300"></vxe-column>
    </vxe-table>
  </div>
</template>
```

分组表头冻结时必须按每一组（`vxe-colgroup`）整体设置 `fixed`。

### 5. 对齐与标题

列级 `align`（left/center/right）、`header-align`、`footer-align`；表格级 `align`、`header-align`、`footer-align` 设置整体对齐。`visible='false'` 隐藏列（可通过个性化设置勾选显示）；`title-prefix`/`title-suffix` 设置列头标题前缀/后缀图标；`title-prefix`/`title-suffix` 配合插槽可自定义内容。

### 6. 分组表头

用 `vxe-colgroup` 嵌套 `vxe-column` 实现多级表头；`vxe-colgroup` 支持 `field`、`title`、`header-align`、`fixed` 等，可多层嵌套：

```vue
<template>
  <div>
    <vxe-table border :data="tableData">
      <vxe-colgroup title="操作" fixed="left">
        <vxe-column type="seq" width="70"></vxe-column>
        <vxe-column type="checkbox" width="70"></vxe-column>
      </vxe-colgroup>
      <vxe-column field="name" title="姓名" min-width="800"></vxe-column>
      <vxe-colgroup title="其他信息" fixed="right">
        <vxe-column field="age" title="年龄" width="100"></vxe-column>
        <vxe-column field="address" title="地址" width="200"></vxe-column>
      </vxe-colgroup>
    </vxe-table>
  </div>
</template>
```

### 7. 高度与滚动条

- `height`：固定高度，纵向内容多时固定表头出现滚动条；`'100%'`/`'auto'` 自动铺满父容器（只在数据重新加载时计算）；`auto-resize` 自动跟随父容器宽高变化（父容器需 `overflow: hidden`，否则只支持增大不支持缩小）。
- `max-height`：最大高度，内容未达到时自适应；`min-height`：最小高度。可与 `height` 同时设置。
- `sync-resize`：表格尺寸变化时同步监听父容器。
- 默认使用原生滚动条；`use-scrollbar='false'` 可禁用（虚拟）滚动条；`:scrollbar-config="{ visible: true, autoHide: true, width: 14, height: 14 }"` 使用虚拟滚动条并设置宽度、自动隐藏、位置（`xConfig.position`/`yConfig.position`）。滚动条背景色可通过 css 变量修改。

```vue
<template>
  <div>
    <vxe-table height="300" :use-scrollbar="false" :data="tableData">
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>
```

### 8. 内容溢出与工具提示

`show-overflow` 内容溢出显示省略号，取值控制提示方式：`'ellipsis'` 原生 title、`'title'`、`'tooltip'`（默认值由 `tooltip-config.mode` 决定）。`show-header-overflow`/`show-footer-overflow` 分别控制表头/表尾。`tooltip-config.enterable` 允许鼠标进入提示中。

全表工具提示用 `tooltip-config.showAll`，配合 `contentMethod` 重写提示内容（返回 `null` 使用默认提示）：

```vue
<template>
  <div>
    <vxe-table show-overflow show-header-overflow show-footer-overflow :tooltip-config="tooltipConfig" :data="tableData">
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="address" title="地址" width="160"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const tooltipConfig = reactive({
  showAll: true,
  enterable: true,
  contentMethod ({ column, row }) {
    if (column.field === 'address') {
      return `地址：${row.address}`
    }
    return null
  }
})
</script>
```

表头/表尾提示分别用 `header-tooltip-config`、`footer-tooltip-config`；内容多时可设置 `tooltip-config.width/height/maxWidth/maxHeight` 限制容器尺寸。

### 9. 格式化内容

列级 `formatter` 只在该列 `field` 值改变时触发；多字段关联变化要用自定义模板（`#default` 插槽）。`header-formatter`/`footer-formatter` 分别格式化表头/表尾。也可通过全局 `formatter` 注册格式函数，渲染时自动调用，适合业务统一格式化：

```vue
<template>
  <div>
    <vxe-table :data="tableData">
      <vxe-column field="date" title="日期" :formatter="dateFormatter"></vxe-column>
      <vxe-column field="name" title="姓名" header-formatter="姓名（必填）" footer-formatter="合计"></vxe-column>
    </vxe-table>
  </div>
</template>
```

### 10. 动态样式与类名

`cell-style`/`header-cell-style`/`footer-cell-style`/`row-style` 动态设置行、单元格、表头、表尾样式；`cell-class-name`/`header-cell-class-name`/`row-class-name` 动态设置类名。注意自定义样式可能覆盖表格默认样式（如选中行高亮），需自行处理：

```vue
<template>
  <div>
    <vxe-table :row-class-name="rowClassName" :cell-style="cellStyle" :data="tableData">
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const rowClassName = ({ row }) => (row.age > 30 ? 'my-row-class' : '')
const cellStyle = ({ row, column }) => (column.field === 'age' ? { color: 'red' } : null)
</script>
```

### 11. 空数据与加载状态

`empty-text` 设置空数据提示文本（可用渲染器全局复用）；`#empty` 插槽自定义提示语；`loading` 开启自带加载效果，`loading-config` 修改图标及文字（如 `{ icon: 'vxe-icon-indicator roll', text: '正在拼命加载中...' }`），`#loading` 插槽自定义加载内容：

```vue
<template>
  <div>
    <vxe-table border :loading="loading" :data="tableData">
      <vxe-column field="name" title="姓名"></vxe-column>
      <template #empty>
        <div>没有更多数据了！</div>
      </template>
      <template #loading>
        <div>正在加载中，请稍后...</div>
      </template>
    </vxe-table>
  </div>
</template>
```

### 12. 表尾合计

`show-footer` 开启表尾；`footer-data` 设置表尾数据（结构与 `data` 一致，响应式，支持多行）；`footer-method` 自定义表尾数据（接收二维数组）；列级 `footer-formatter` 格式化表尾内容；`#footer` 插槽自定义表尾内容。配合编辑可实时合计（见「编辑」一节）。

### 13. 多选与单选

`type='checkbox'` 多选、`type='radio'` 单选。用户手动勾选触发 `checkbox-change`/`checkbox-all`、`radio-change` 事件，通过 `$table.getCheckboxRecords()` 获取选中行：

```vue
<template>
  <div>
    <vxe-table
      ref="tableRef"
      border
      :row-config="{ keyField: 'id', isHover: true }"
      :data="tableData"
      :checkbox-config="{ checkRowKeys: [10002, 10003] }"
      @checkbox-change="selectChangeEvent"
      @checkbox-all="selectAllChangeEvent"
    >
      <vxe-column type="checkbox" width="60"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import type { VxeTableInstance } from 'vxe-table'

const tableRef = ref<VxeTableInstance>()

const selectChangeEvent = ({ checked }) => {
  console.log(checked ? '勾选' : '取消', tableRef.value?.getCheckboxRecords())
}
const selectAllChangeEvent = ({ checked }) => {
  console.log(checked ? '全选' : '取消全选', tableRef.value?.getCheckboxRecords())
}
</script>
```

常用方法：`toggleCheckboxRow(row)`、`setCheckboxRow(rows, checked)`、`setAllCheckboxRow(checked)`、`clearCheckboxRow()`、`getCheckboxRecords()`；单选对应 `setRadioRow`/`getRadioRecord`/`clearRadioRow`。

`checkbox-config` 关键参数：

- `trigger: 'row'`：点击行即可勾选。
- `checkRowKeys`：默认选中行主键（需 `row-config.keyField`）；默认行为只在 `reload` 后触发一次。
- `checkStrictly: true`：父子节点不互相关联（启用后 `showHeader` 默认 false，可用 `checkbox-config.showHeader` 恢复表头全选框）。
- `range: true`：鼠标按住复选框列上下滑动范围选中（不支持 tree-config 模式）。
- `checkMethod`：控制是否允许用户手动勾选；被禁用时仍可调用 `setCheckboxRow` 手动设置。
- `visibleMethod`：控制复选框是否显示。
- `labelField`：复选框列显示指定字段（如姓名），常用于把 `type='checkbox'` 列放到「姓名」列位置。
- `isShift`：启用按键批量范围选择（按住 Shift + 鼠标）。

`radio-config` 关键参数：`strict: false` 允许取消单选默认选中（严格模式不允许取消）；`trigger` 指定触发方式；`checkRowKeys` 默认选中。`highlight` 高亮选中行（`checkbox-config.highlight`/`radio-config.highlight`）。`#checkbox`/`#radio` 插槽自定义复选/单选模板（保留自带勾选逻辑）。

### 14. 高亮当前行/列

`row-config.isCurrent` 开启高亮行，点击切换 `current-row-change` 事件；`current-row-config.beforeSelectMethod` 控制是否允许被选择（返回 `false` 禁止，触发 `current-row-disabled` 事件）：

```vue
<template>
  <div>
    <vxe-table
      border
      :row-config="{ isCurrent: true, isHover: true }"
      :current-row-config="currentRowConfig"
      :data="tableData"
      @current-row-change="({ rowIndex }) => console.log(rowIndex)"
    >
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const currentRowConfig = {
  beforeSelectMethod ({ row }) {
    return row.age <= 30
  }
}
</script>
```

方法：`setCurrentRow(row)`、`clearCurrentRow()`、`getCurrentRecord()`。当前列高亮用 `column-config.isCurrent` + `current-column-config.beforeSelectMethod`。

### 15. 排序

列上 `sortable` 开启排序；`sort-by` 指定排序字段或返回自定义排序值的方法；`sort-type` 指定排序值类型（`string`/`number`/`auto` 默认自动转换数值）：

```vue
<template>
  <div>
    <vxe-table border :sort-config="sortConfig" :data="tableData">
      <vxe-column field="name" title="姓名" sortable></vxe-column>
      <vxe-column field="age" title="年龄" sortable sort-type="number"></vxe-column>
      <vxe-column field="role" title="岗位" sortable></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const sortConfig = {
  multiple: true,
  defaultSort: { field: 'age', order: 'desc' },
  trigger: 'default',
  allowBtn: false,
  orders: ['desc', 'asc', null]
}
</script>
```

`sort-config` 关键参数：`multiple` 多字段排序；`chronological` 排序字段先后顺序；`defaultSort` 默认排序列；`orders` 自定义触发轮询顺序（如 `['asc','desc',null]`）；`trigger` 触发方式（`default` 点击表头、`null` 手动）；`allowBtn` 是否允许点击图标按钮；`sortMethod` 完全自定义排序逻辑；`remote: true` 服务端排序——配合 `sort-change` 事件接收排序参数后自行加载数据。

手动操作：`setSort(field, order)`（不触发任何事件）、`clearSort()`。服务端多列排序配合 `sort-config.multiple` + `remote`。

### 16. 筛选

列上 `filters` 传入选项数组（`{ label, value }`）开启筛选，本地筛选自动过滤；`filter-multiple='false'` 单选：

```vue
<template>
  <div>
    <vxe-table border :data="tableData">
      <vxe-column field="name" title="姓名" :filters="nameOptions"></vxe-column>
      <vxe-column field="sex" title="性别" :filters="sexOptions"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const sexOptions = [
  { label: '男', value: '男' },
  { label: '女', value: '女' }
]
</script>
```

- 服务端筛选：`filter-config.remote='true'` + `filter-change` 事件（参数 `filterList` 携带各列选中值），自行加载数据后更新 `data`。
- `filter-config.transfer`：表格在滚动容器内时筛选面板被遮挡，挂到 body 解决。
- `checked` 设置默认选中选项；`setFilter(filterList, relatedData)` 手动设置本地筛选（不触发事件）；`setFilterByEvent` 手动设置并触发事件；`clearFilter()`/`clearAllFilter()` 清除。
- 树结构筛选：`filter-config.isDeep=true` 深层筛选，树结构同时对每层子节点筛选，父节点匹配则子节点也匹配（仅支持 `transform` 平级转树模式）。
- 浮动筛选：`floating-filter-config.enabled` 启用，指定列设置 `floating-filters` 开启筛选渲染，可用 `#floating-filter` 类插槽或内置控件（日期/输入框/数值/下拉）自定义面板。
- `#filter` 插槽自定义筛选面板模板。

### 17. 单元格编辑

`edit-config` 开启编辑，列上 `edit-render` 声明编辑器。`trigger` 取值 `click`（单击）、`dblclick`（双击）、`manual`（手动）、`null`（禁用）；`mode` 取值 `cell`（单元格）、`row`（行）：

```vue
<template>
  <div>
    <vxe-table
      ref="tableRef"
      border
      show-overflow
      keep-source
      :edit-config="editConfig"
      :edit-rules="validRules"
      :data="tableData"
    >
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名" :edit-render="{ name: 'input' }"></vxe-column>
      <vxe-column field="age" title="年龄" :edit-render="{ name: 'VxeInput', props: { type: 'integer' } }"></vxe-column>
      <vxe-column field="sex" title="性别" :edit-render="{ name: 'VxeSelect', options: sexOptions }"></vxe-column>
      <vxe-column title="操作" width="120">
        <template #default="{ row }">
          <vxe-button v-if="!tableRef?.isEditByRow(row)" @click="tableRef?.setEditRow(row)">编辑</vxe-button>
          <vxe-button v-else @click="saveEvent">保存</vxe-button>
        </template>
      </vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const editConfig = ref({ trigger: 'manual', mode: 'row', showStatus: true, autoClear: false })
const validRules = ref({
  name: [{ required: true, message: '必须填写' }]
})

const saveEvent = () => {
  tableRef.value?.clearEdit().then(() => {
    // 校验通过后保存数据
  })
}
</script>
```

编辑器内置渲染器名（`edit-render.name`）：`input`（原生输入框，性能最优）、`select`（原生下拉）、`VxeInput`、`VxeSelect`、`VxeNumberInput`、`VxeDatePicker`、`VxeDateRangePicker`、`VxeCascader`、`VxeTreeSelect`、`VxeTableSelect`、`VxeColorPicker`、`VxeIconPicker` 等；也可用组件名字符串或自定义组件。渲染器参数：`options` 选项列表（支持大数据量流畅渲染、分组选项）、`props` 组件属性、`attrs`、`events` 事件（渲染器实现了对应事件才有效）、`autoSelect` 自动选中、`placeholder` 空值占位符、`showNegativeStatus` 负数自动标红（仅特定控件支持）。自定义插槽编辑用 `#edit` 列插槽，可配合 `edit-render.autoFocus` 自动聚焦（`true` 自动匹配第一个可输入元素，或传 css 选择器）。

`edit-config` 关键参数：

- `beforeEditMethod`：判断单元格是否可编辑（返回 `false` 禁止编辑）；也可在列上 `edit-render.disabled` 禁用。
- `autoClear: false`：关闭默认的清除激活行为，手动模式需自行调用 `clearEdit`。
- `showStatus`：开启编辑状态显示（编辑过的单元格标记），配合 `reloadRow` 保存后恢复初始状态。
- `revertData`：取消时还原数据（需配合 `keep-source`）。
- `validConfig`：校验配置；行编辑模式 `mode: 'row'` 配合 `manual` 触发实现「编辑-保存/取消」交互。

CRUD 两种模式二选一：

1. **内置 CRUD 管理器**（临时数据，与数据源不同步）：`insert`/`insertAt` 插入临时行、`remove` 移除临时行、`setPendingRow` 标记待删除、`getInsertRecords`/`getUpdateRecords`/`getRemoveRecords`/`getPendingRecords`/`getUpdateCells` 获取操作记录、`revertData` 恢复、`clearEdit` 保存前校验。开启 `keep-source` 后可还原原始值；`edit-dirty-config`（`extraFields`/`includeFields`/`excludeFields`）控制监听哪些字段变化。
2. **自行操作数据源**：直接修改 `data` 数据（双向绑定自动同步），不使用内置 CRUD 方法。新增行可调用 `createRow` 创建行对象再 `setEditRow`。

校验：`edit-rules` 配置校验规则（`required`、`message`、正则、长度、数值范围、自定义 `validator` 同步/异步）；`validate()` 只校验临时变动数据，`validate(true)` 校验全量；`valid-config.mode='full'` 同时显示多个错误提示（配合 `fullValidate`）；`valid-config.theme='beautify'` 高亮样式；`#valid-error` 插槽自定义错误提示模板。`edit-closed` 事件可实现编辑完成即时保存（配合 `reloadRow` 局部刷新）。

### 18. 树结构

`tree-config` + 列 `tree-node` 开启树表格，支持两种结构：

1. **平级结构**（父子层级字段）：`tree-config.transform='true'` 自动转换，`rowField`/`parentField` 指定字段名（默认 `id`/`parentId`）。
2. **层级结构**：数据自带 `children` 嵌套，`tree-config` 空对象即可。**层级模式仅支持部分功能，不支持虚拟滚动，数据量大不建议使用。**

```vue
<template>
  <div>
    <vxe-table
      border
      :row-config="{ keyField: 'id' }"
      :tree-config="treeConfig"
      :data="tableData"
    >
      <vxe-column field="name" title="姓名" tree-node></vxe-column>
      <vxe-column field="size" title="尺寸"></vxe-column>
      <vxe-column field="date" title="日期"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const treeConfig = {
  transform: true,
  rowField: 'id',
  parentField: 'parentId'
}
</script>
```

`tree-config` 关键参数：`expandRowKeys` 默认展开节点主键、`expandAll` 默认展开所有、`accordion` 手风琴（同级只展开一个）、`showLine`/`showRootLine` 连接线、`lineType` 线类型、`lineColor` 线颜色、`indent` 缩进、`iconOpen`/`iconClose` 自定义展开图标、`toggleMethod` 展开细节控制（返回值决定是否继续执行）、`seqMode` 树序号模式、`hasChild` + `lazy` + `loadMethod` 懒加载。

懒加载：`row-config.keyField` 必须设置，`tree-config.lazy='true'` + `loadMethod` 异步返回子节点；数据必须用 `hasChild` 字段标识是否存在子节点。`expandRowKeys` 默认展开需在数据初始化前赋值且只执行一次，非首次用 `setTreeExpand` 方法展开。

方法：`setAllTreeExpand(expanded)`、`clearTreeExpand()`、`toggleTreeExpand(row)`、`setTreeExpand(rows, expanded)`、`getTreeExpandRecords()`；事件 `toggle-tree-expand`（参数 `row`、`expanded`）；`getParentRow(row)` 获取父节点。树表格支持与展开行、编辑、筛选、排序、右键菜单、冻结列、复选/单选（`checkRowKeys`/`checkStrictly`/`radio` 列）组合使用。

### 19. 展开行

`type='expand'` 列 + `#content` 插槽自定义展开内容（见「特殊列类型」）。`expand-config` 关键参数：

- `height`/`padding`：展开容器高度（超出出滚动条）与内间距。
- `lazy` + `loadMethod`：展开时懒加载一次。
- `trigger`：触发方式（`default` 点击按钮、`cell` 点击单元格、`row` 点击行、`manual` 手动）。
- `visibleMethod`：控制展开按钮是否显示（禁用后可手动调用展开/关闭）。
- `transfer`：挂到 body 防止被滚动容器遮挡。

方法：`toggleExpandRow(row)`、`setExpandRowConfigs` 等；展开行中可嵌套子表格展示主从数据；与冻结列同时使用时展开内容始终保持在可视区。

### 20. 合并单元格

`merge-cells` 配置合并规则（`row` 开始行、`col` 开始列、`rowspan` 合并行数、`colspan` 合并列数，索引从 0 开始），响应式重新赋值即生效；也可调用 `setMergeCells(cells)` 临时合并：

```vue
<template>
  <div>
    <vxe-table border :merge-cells="mergeCells" :data="tableData">
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="sex" title="性别"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const mergeCells = [
  { row: 0, col: 1, rowspan: 2, colspan: 1 },
  { row: 2, col: 0, rowspan: 1, colspan: 2 }
]
</script>
```

注意临时合并数据的影响，重新赋值会覆盖之前的临时合并。`span-method` 函数方式自定义合并（对分组行合并更灵活）；合并影响渲染性能：所有行合并为一个单元格等同于关闭纵向虚拟滚动，所有列合并等同于关闭横向虚拟滚动，避免合并范围过大。表尾也支持合并。

### 21. 行分组与聚合

`aggregate-config.groupFields` 指定分组字段，列上 `row-group-node` 标记分组展示列：

```vue
<template>
  <div>
    <vxe-table :aggregate-config="aggregateConfig" :data="tableData">
      <vxe-column field="name" title="姓名" min-width="300" row-group-node></vxe-column>
      <vxe-column field="role" title="岗位"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const aggregateConfig = {
  groupFields: ['role'],
  showTotal: true
}
</script>
```

- `groupFields` 支持多字段分组。
- `showTotal` 显示分组统计；`totalMethod` 自定义分组统计值。
- `calcValuesMethod` 自定义列统计值（`aggFunc` 求和/平均等），`formatValuesMethod` 格式化显示内容。
- `setRowGroups`/`clearRowGroups` 手动设置/取消分组。
- `#group-content` 插槽自定义分组内容模板；`#group-values` 插槽自定义分组列聚合数据模板。
- 分组可与树结构结合实现数据分组；`span-method` 对分组行合并时注意虚拟滚动限制（跨行合并不支持纵向虚拟滚动，跨列合并不支持横向虚拟滚动）。

### 22. 行拖拽与列拖拽

**行拖拽**：`row-config.drag='true'` + 列 `drag-sort` 启用（可配置多个触发按钮列）：

```vue
<template>
  <div>
    <vxe-table border :row-config="{ drag: true }" :data="tableData">
      <vxe-column field="name" title="姓名" drag-sort></vxe-column>
      <vxe-column field="role" title="岗位" drag-sort></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>
```

拖拽排序不会改变数据源，需要改变数据时放弃内置拖拽自行实现。`row-drag-config` 关键参数：`trigger`（`default` 拖拽按钮、`cell` 拖拽整行）、`icon` 自定义图标、`disabledMethod`/`visibleMethod` 控制按钮禁用/显示、`dragStartMethod`/`dragEndMethod` 拖拽开始/结束拦截（可二次确认）、`showGuidesStatus` 拖拽辅助样式、`isCrossDrag` 跨层级拖拽、`isToChildDrag` 拖拽成子节点（按住 Ctrl）、`isSelfToChildDrag` 自己拖给自己子级、`isAutoExpandToChild`/`isAutoLazyLoadToChild` 拖到子级时自动展开/加载（树拖拽仅支持 `transform` 平级转树模式）。事件：`row-dragstart`、`row-dragend`。

**列拖拽**：`column-config.drag='true'` 启用列拖拽排序。`column-drag-config` 关键参数：`trigger`、`icon`、`disabledMethod`/`visibleMethod`、`dragStartMethod`/`dragEndMethod`、`showGuidesStatus`。事件：`column-dragstart`、`column-dragend`。冻结列场景下列拖拽受限（冻结列不允许被拖拽，需先取消冻结）；分组表头拖拽范围限定在同一分组内。

### 23. 列宽拖动与行高拖拽

- **列宽拖动**：`column-config.resizable='true'`；`resizable-config.dragMode='fixed'` 固定宽度模式（拖拽后保持所见列宽，不再重新分配剩余列宽），默认模式下未设置列宽的列会重新动态分配剩余宽度。冻结列、分组表头均支持。
- **行高拖拽**：`row-config.resizable='true'` + 表格 `row-resize` 指定触发列（可多列）。方法：`setRowHeight(row, height)`、`getRowHeight(row)`。冻结列与树结构均支持。

### 24. 虚拟滚动

`virtual-y-config`（纵向）与 `virtual-x-config`（横向）组合开启，`enabled` 为总开关，`gt` 指总行数/列数大于指定值时自动开启（`gt: 0` 总是启用）：

```vue
<template>
  <div>
    <vxe-table
      border
      show-overflow
      show-header-overflow
      show-footer-overflow
      height="1000"
      :virtual-y-config="{ enabled: true, gt: 0 }"
      :data="tableData"
    >
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>
```

- 理论上限：纵向最大 30w 行、横向平均 8w 列（最大 20w 列）。渲染量限制：纵向可视区最大 60 行、横向可视区最大 40 列。流畅度：可视区单元格数量（行×列）小于 160 极致流畅、小于 400 流畅、大于 600 卡顿、大于 1400 严重卡顿。
- 开启虚拟滚动建议同时开启 `show-overflow`（横向再加 `show-header-overflow`/`show-footer-overflow`）获得最高性能；列较多时 table 性能很差，应改用 `vxe-grid`。
- 默认支持自适应行高（`show-overflow='false'` 关闭）；动态行高与横向虚拟滚动同用时，被卷去的单元格不渲染，滑入可视区可能突然出现高度差。
- 数据量上万时用 `loadData`/`reloadData` 函数式加载代替双向绑定：`reloadData` 清除缓存并重置状态（筛选、排序、滚动条），`loadData` 叠加缓存。
- 树结构虚拟滚动仅支持 `transform` 平级转树模式；支持编辑、合并单元格（`merge-cells`/`setMergeCells`）、冻结列（避免左右同时冻结）、分组表头、按键导航等组合。

### 25. 键盘导航与单元格选择

`keyboard-config` 配置按键功能，`mouse-config.selected` 启用单元格选择：

```vue
<template>
  <div>
    <vxe-table
      border
      show-overflow
      height="500"
      :keyboard-config="{ isArrow: true, isEnter: true, isTab: true, isDel: true }"
      :mouse-config="{ selected: true }"
      :data="tableData"
    >
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>
```

按键说明：方向键移动活动单元格；`Tab`/`Shift+Tab` 左右移动；`Spacebar` 翻页或进入编辑/切换勾选；`Enter` 取消编辑并下移；`Page Up/Down`、`Home`、`End` 滚动。其他参数：`isLastEnterAppendRow` 最后一行回车自动新增一行；`editMode`/`editMethod` 追加式编辑；`isUndoRedo` 撤销与重做（支持单元格编辑、新增行、删除行、复制粘贴、拖拽自动填充，可设最大栈步数，其他功能不支持）；树结构配合 `row-config.isCurrent` + `keyboard-config` 实现按键操作与节点展开收起（与树编辑同用时冲突按键被编辑功能覆盖）。

### 26. 右键菜单

`menu-config` 配置表头（`header`）、内容（`body`）、表尾（`footer`）菜单，`options` 为二维数组（每组一行），选项支持 `code`/`name`/`children` 二级菜单/`disabled`/`visibleMethod`/`visible`/`prefixConfig`（图标等）/`suffixConfig`（快捷键提示等）/`permission-code` 权限码（按权限自动隐藏）：

```vue
<template>
  <div>
    <vxe-table
      border
      :menu-config="menuConfig"
      :data="tableData"
      @menu-click="({ menu }) => console.log(menu.code)"
    >
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
const menuConfig = {
  header: {
    options: [[{ code: 'exportAll', name: '导出所有.csv' }]]
  },
  body: {
    options: [
      [{ code: 'copy', name: '复制', prefixConfig: { icon: 'vxe-icon-copy' }, suffixConfig: { content: 'Ctrl+C' } }],
      [
        { code: 'remove', name: '删除', prefixConfig: { icon: 'vxe-icon-delete-fill' } },
        {
          code: 'sort',
          name: '排序',
          children: [
            { code: 'sortAsc', name: '升序' },
            { code: 'sortDesc', name: '倒序' }
          ]
        }
      ]
    ]
  },
  footer: {
    options: [[{ code: 'clearAll', name: '清空数据' }]]
  }
}
</script>
```

`menu-config.transfer` 防止菜单面板被滚动容器遮挡；`className` 自定义菜单样式类；`prefix-config`/`suffix-config` 表格级统一前后缀配置。菜单支持按键操作（方向键/Esc/Enter）。

### 27. 工具栏与个性化设置

`vxe-toolbar` 独立于表格，通过 `connect` 关联开启内置功能（`custom` 个性化、`export` 导出、`import` 导入、`print` 打印、`refresh` 刷新）：

```vue
<template>
  <div>
    <vxe-toolbar ref="toolbarRef" custom refresh :buttons="toolbarButtons" @button-click="buttonClickEvent"></vxe-toolbar>
    <vxe-table ref="tableRef" border :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
      <vxe-column field="age" title="年龄"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { onMounted, ref } from 'vue'

const toolbarRef = ref()
const tableRef = ref()

const toolbarButtons = [
  { name: '新增', code: 'add', status: 'primary' },
  { name: '删除', code: 'del', status: 'error' }
]

const buttonClickEvent = ({ code }) => {
  console.log('点击了', code)
}

onMounted(() => {
  tableRef.value?.connect(toolbarRef.value)
})
</script>
```

- `buttons` 左侧按钮列表、`tools` 右侧按钮列表；插槽 `#button-prefix`/`#button-suffix`/`#buttons`/`#tool-prefix`/`#tool-suffix`/`#tools` 自定义内容。
- `refresh-options.queryMethod` 自定义刷新方法。
- 个性化设置：`custom-config.mode='drawer'|'modal'` 抽屉/弹窗模式；`immediate` 操作后实时更新；`allowSort` 允许拖拽列顺序；`allowFixed` 允许调整列冻结（默认最多 4 列，`column-config.maxFixedSize=0` 取消限制）；`checkMethod`/`visibleMethod` 控制操作列勾选/列显示；`storage` 本地储存（需表格 `id` 全局唯一、每列 `field` 唯一）；`updateStore`/`restoreStore` 自定义服务端保存与恢复；`custom` 事件监听。按需加载时需导入 button/number-input/modal/drawer 等组件。

### 28. 导入、导出与打印

- **导出**：`$table.exportData()` 直接导出；必须设置 `export-config`（可为空对象 `{}`）才能启用高级导出。`export-config.columns` 指定默认勾选列、`includeFields`/`excludeFields` 默认包含/排除字段；`export-method` 格式化导出内容；`data` 指定导出数据；支持 csv/txt/html/xml 等格式（`cell-type` 设置单元格类型，默认自动转换）。按需加载需导入 checkbox/select/button/input/modal 组件。
- **导入**：`import-config` 启用高级导入，列字段匹配（`original` 源数据导出可自动识别 field/title）。按需加载需导入对应组件。
- **打印**：`$table.print()` 打印当前表格；`print-config` 启用高级打印；`print-page-break` 配合打印组件实现分页切割、一页多表、自定义布局（出货单等）。按需加载需导入 print 组件。

### 29. 分页

表格本身不含分页，配合 `vxe-pager` 组件实现前端/后端分页：

```vue
<template>
  <div>
    <vxe-table border :loading="loading" :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="姓名"></vxe-column>
    </vxe-table>

    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      @page-change="pageChange"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'

const pageVO = reactive({ total: 0, currentPage: 1, pageSize: 10 })
const loading = ref(false)
const tableData = ref([])

const pageChange = ({ currentPage, pageSize }) => {
  pageVO.currentPage = currentPage
  pageVO.pageSize = pageSize
  // 前端分页：slice 截取；后端分页：带参数请求接口后 loadData
}
</script>
```

前端分页时序号列需 `seq-config.seqMethod` 自定义起始序号（当前页起始 = `(currentPage - 1) * pageSize + 1`）。

### 30. 自定义模板与插槽

列插槽（性能从优到劣：提前转换好数据给 `data` > `formatter` > 自定义插槽模板实时响应）：

- `#default="{ row, rowIndex, column, $columnIndex }"`：单元格模板（自定义单元格内容）。
- `#edit="{ row, rowIndex }"`：编辑态模板（配合 `updateStatus` 方法在值改变时更新校验状态）。
- `#header="{ column }"`：表头单元格模板（**重写列头，会覆盖排序/筛选等默认功能**）。
- `#title="{ column }"`：表头标题模板（与内置列头功能共存）。
- `#footer`：表尾单元格模板。
- `#filter`：筛选面板模板。
- `#content="{ row }"`：展开行模板。
- `#checkbox`/`#radio`：复选/单选模板。
- `#empty`/`#loading`：空数据/加载模板。
- `#header-tooltip`/`#tooltip`/`#footer-tooltip`：单元格/表头/表尾文本溢出提示模板。
- `#valid-error`：校验错误提示模板。

`rowIndex` 指向 data 中的索引（`$rowIndex` 为 DOM 实际行索引、`_rowIndex` 为当前表格数据索引）；列索引同理（`columnIndex`/`$columnIndex`/`_columnIndex`）。

### 31. 常用事件

| 事件 | 说明 |
| --- | --- |
| `cell-click` / `cell-dblclick` | 单元格单击/双击 |
| `cell-mouse-enter` / `cell-mouse-leave` | 单元格鼠标进入/离开 |
| `row-click` / `row-dblclick` | 行单击/双击 |
| `current-row-change` / `current-row-disabled` | 高亮行切换/禁止选中 |
| `current-column-change` | 高亮列切换 |
| `checkbox-change` / `checkbox-all` | 复选勾选/全选 |
| `radio-change` | 单选切换 |
| `sort-change` | 排序变化（服务端排序用） |
| `filter-change` | 筛选变化（服务端筛选用） |
| `edit-closed` | 编辑完成（即时保存场景） |
| `menu-click` | 右键菜单点击 |
| `scroll` | 滚动条滚动 |
| `ready` | 表格准备就绪 |
| `data-change` / `init-rendered` / `data-rendered` | 数据变化/初始化渲染完成/数据渲染完成 |
| `toggle-tree-expand` | 树节点展开/关闭 |
| `row-dragstart` / `row-dragend` | 行拖拽开始/结束 |
| `column-dragstart` / `column-dragend` | 列拖拽开始/结束 |
| `custom` | 个性化设置变化 |

事件参数类型从 `vxe-table` 导入，如 `VxeTableEvents.CheckboxChange<RowVO>`、`VxeTableEvents.MenuClick<RowVO>`；实例类型 `VxeTableInstance<RowVO>`；配置类型 `VxeTablePropTypes.EditConfig<RowVO>` 等。

## API

### vxe-table Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| id | string |  |  |  | 唯一标识（被某些特定的功能所依赖） |
| data | any[] |  |  |  | 表格数据 |
| height | number \| string |  | %, px |  | 表格的高度；支持铺满父容器或者固定高度 |
| min-height | number \| string | 默认 144，继承 setConfig.table.minHeight | %, px | 4.5.0 | 表格最小高度 |
| max-height | number \| string |  | %, px |  | 表格的最大高度 |
| auto-resize | boolean | 默认 true，继承 setConfig.table.autoResize |  |  | 自动监听父元素的变化去重新调用 recalculate  方法计算样式（对于父元素可能存在动态变化、显示隐藏的容器中、列宽异常等场景中的可能会用到） |
| sync-resize | boolean \| string \| number |  |  |  | 自动跟随某个属性的变化去重新计算样式，和手动调用 recalculate 方法是一样的效果（对于通过某个属性来控制显示/隐藏切换时可能会用到） |
| resizable | boolean | 默认 false，继承 setConfig.table.resizable |  |  | 已废弃，被 column-config.resizable 替换 |
| stripe | boolean | 默认 false，继承 setConfig.table.stripe |  |  | 是否带有斑马纹样式 |
| border | boolean \| string | 默认 false，继承 setConfig.table.border | default（默认）, full（完整边框）, outer（外边框）, inner（内边框）, none（无边框） |  | 是否带有边框 |
| padding | boolean | 默认 true，继承 setConfig.table.padding |  | 4.7.82 | 已废弃，请使用 cell-config.padding |
| round | boolean | 默认 false，继承 setConfig.table.round |  |  | 是否为圆角边框 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 表格的尺寸 |
| loading | boolean | true |  |  | 表格是否显示加载中 |
| align | string | left | left（左对齐）, center（居中对齐）, right（右对齐） |  | 所有的列对齐方式 |
| header-align | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 所有的表头列的对齐方式 |
| footer-align | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 所有的表尾列的对齐方式 |
| show-header | boolean | false |  |  | 是否显示表头 |
| highlight-current-row | boolean | false |  |  | 已废弃，被 row-config.isCurrent 替换 |
| highlight-hover-row | boolean | false |  |  | 已废弃，被 row-config.isHover 替换 |
| highlight-current-column | boolean | false |  |  | 已废弃，被 column-config.isCurrent 替换 |
| highlight-hover-column | boolean | false |  |  | 已废弃，被 column-config.isHover 替换 |
| row-class-name | string \| (({ row, rowIndex, $rowIndex }) => any) |  |  |  | 给行附加 className |
| cell-class-name | string \| (({ row, rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  | 给单元格附加 className |
| header-row-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  | 给表头的行附加 className |
| header-cell-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  | 给表头的单元格附加 className |
| footer-row-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  | 给表尾的行附加 className |
| footer-cell-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  | 给表尾的单元格附加 className |
| cell-style | any \| (({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  | 给单元格附加样式 |
| header-cell-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  | 给表头单元格附加样式 |
| footer-cell-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  | 给表尾单元格附加样式 |
| row-style | any \| (({ row, rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  | 给行附加样式，也可以是函数 |
| header-row-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  | 给表头行附加样式 |
| footer-row-style | any \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  | 给表尾行附加样式 |
| show-footer | boolean | false |  |  | 是否显示表尾 |
| footer-data | any[] |  |  | 4.5.22 | 表尾数据 |
| footer-method | ({ columns, data }) => any[][] |  |  |  | 表尾的数据获取方法，返回一个二维数组 |
| show-custom-header | boolean | false |  | 4.16.2 | 用于分组表头，显示为自定义列头，配合 mergeHeaderCells 灵活实现自定义合并 |
| merge-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  | 临时合并指定的单元格 (不能用于展开行，不建议用于固定列、树形结构) |
| merge-header-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 4.16.2 | 临时合并指定的表头单元格 |
| merge-footer-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 4.16.2 | 临时合并指定的表尾单元格 |
| merge-footer-items | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  | 临时合并表尾 (不能用于展开行，不建议用于固定列、树形结构) |
| span-method | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  | 自定义当前合并函数，该函数只用于合并已渲染的单元格，返回计算后的值（如果是虚拟滚动、展开行，不建议用于固定列、树形结构的场景，不能同时跨行与跨列） |
| footer-span-method | ({ $rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  | 表尾合并行或列，该函数只用于合并已渲染的单元格，返回计算后的值 （如果是虚拟滚动、展开行，不建议用于固定列、树形结构的场景，不能同时跨行与跨列） |
| show-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  | 设置所有内容过长时显示为省略号（如果是固定列建议设置该值，提升渲染速度） |
| show-header-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  | 设置表头所有内容过长时显示为省略号 |
| show-footer-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  | 设置表尾所有内容过长时显示为省略号 |
| column-key | boolean | false |  |  | 已废弃，被 column-config.useKey 替换 |
| row-key | boolean | false |  |  | 已废弃，被 row-config.useKey 替换 |
| row-id | string | 默认 _X_ROW_KEY，继承 setConfig.table.rowId |  |  | 已废弃，被 row-config.keyField 替换 |
| keep-source | boolean | 默认 false，继承 setConfig.table.keepSource |  |  | 保持原始值的状态，被某些功能所依赖，比如编辑状态、还原数据等（开启后影响性能，具体取决于数据量） |
| column-config | any | 继承 setConfig.table.columnConfig |  |  | 列配置信息 |
| column-config.useKey | boolean | false |  | 4.2.0 | 是否需要为每一列的 VNode 设置 key 属性 |
| column-config.isCurrent | boolean | false |  | 4.1.5 | 当鼠标点击列头时，是否要高亮当前列 |
| column-config.currentMethod | ({ column }) => boolean |  |  | 4.7.45 | 已废弃，请使用 current-column-config.beforeSelectMethod |
| column-config.isHover | boolean | false |  | 4.1.5 | 当鼠标移到列头时，是否要高亮当前头 |
| column-config.resizable | boolean |  | false | 4.1.0 | 每一列是否启用列宽调整 |
| column-config.width | number, string |  | auto, px, % |  | 每一列的宽度，如果为 auto 则根据内容自适应宽度 |
| column-config.minWidth | number, string |  | auto, px, % |  | 每一列的最小宽度 |
| column-config.autoOptions | object |  |  | 4.14.0 | 用于 column.width=auto,column.min-width=auto 自适应单元格宽度参数 |
| column-config.autoOptions.isCalcHeader | boolean | true |  |  | 是否启用自适应表头单元格宽度 |
| column-config.autoOptions.isCalcBody | boolean | true |  |  | 是否启用自适应表体单元格宽度 |
| column-config.autoOptions.isCalcFooter | boolean | true |  |  | 是否启用自适应表尾单元格宽度 |
| column-config.maxFixedSize | number | 4 |  | 4.5.0 | 冻结列允许设置的最大数量（如果是分组，则一个分组算一个） |
| column-config.maxWidth | number, string |  | px, % | 4.19.6 | 每一列的最大宽度 |
| column-config.drag | boolean | false |  | 4.9.0 | 启用列拖拽调整顺序 |
| column-config.headerExportMethod | ({ column, options }) => string |  |  | 4.5.0 | 每一列的自定义表头单元格数据导出方法，返回自定义的标题 |
| column-config.exportMethod | ({ row, column }) => string |  |  | 4.5.0 | 每一列的自定义单元格数据导出方法，返回自定义的值 |
| column-config.footerExportMethod | ({ items, _columnIndex }) => string |  |  | 4.5.0 | 每一列的自定义表尾单元格数据导出方法，返回自定义的值 |
| current-column-config | any | 继承 setConfig.table.currentColumnConfig |  | 4.12.0 | 当前列配置信息 |
| current-column-config.trigger | string | default | default,header,cell,manual |  | 触发方式 |
| current-column-config.strict | boolean | true |  | 4.18.0 | 严格模式，选中后不能取消 |
| current-column-config.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮列 |
| current-column-config.beforeSelectMethod | ({ selected, column }) => boolean |  |  | 4.13.0 | 是否允许选中当前列的方法，该方法，的返回值用来决定这一列是否可以选中 |
| cell-config | any | 继承 setConfig.table.cellConfig |  | 4.8.0 | 单元格配置项 |
| cell-config.padding | boolean | true |  | 4.10.6 | 是否显示间距 |
| cell-config.padding.top | boolean |  |  | 4.21.2 | 上间距 |
| cell-config.padding.bottom | boolean |  |  | 4.21.2 | 下间距 |
| cell-config.padding.left | boolean |  |  | 4.21.2 | 左间距 |
| cell-config.padding.right | boolean |  |  | 4.21.2 | 右间距 |
| cell-config.height | number |  |  | 4.10.6 | 默认单元格高度 |
| cell-config.minHeight | number |  |  | 4.21.0 | 单元格最小高度 |
| cell-config.maxHeight | number |  |  | 4.21.0 | 单元格最大高度 |
| cell-config.verticalAlign | string | center | top, center |  | 垂直居中 |
| header-cell-config | any | 继承 setConfig.table.headerCellConfig |  | 4.10.6 | 表头单元格配置项 |
| header-cell-config.padding | boolean | true |  |  | 是否显示间距 |
| header-cell-config.padding.top | boolean |  |  | 4.21.2 | 上间距 |
| header-cell-config.padding.bottom | boolean |  |  | 4.21.2 | 下间距 |
| header-cell-config.padding.left | boolean |  |  | 4.21.2 | 左间距 |
| header-cell-config.padding.right | boolean |  |  | 4.21.2 | 右间距 |
| header-cell-config.height | number |  |  |  | 默认单元格高度 |
| footer-cell-config | any | 继承 setConfig.table.footerCellConfig |  | 4.10.6 | 表尾单元格配置项 |
| footer-cell-config.padding | boolean | true |  |  | 是否显示间距 |
| footer-cell-config.padding.top | boolean |  |  | 4.21.2 | 上间距 |
| footer-cell-config.padding.bottom | boolean |  |  | 4.21.2 | 下间距 |
| footer-cell-config.padding.left | boolean |  |  | 4.21.2 | 左间距 |
| footer-cell-config.padding.right | boolean |  |  | 4.21.2 | 右间距 |
| footer-cell-config.height | number |  |  |  | 默认单元格高度 |
| row-config | any | 继承 setConfig.table.rowConfig |  | 4.1.1 | 行配置信息 |
| row-config.useKey | boolean | false |  | 4.2.0 | 是否需要为每一行的 VNode 设置 key 属性 |
| row-config.keyField | string | _X_ROW_KEY |  | 4.2.0 | 自定义行数据唯一主键的字段名（默认自动生成） |
| row-config.createKeyMethod | ({ row, keyField }) => string |  |  | 4.18.0 | 自定义行主键生成的方法 |
| row-config.isCurrent | boolean | false |  | 4.1.5 | 当鼠标点击行时，是否要高亮当前行 |
| row-config.currentMethod | ({ row }) => boolean |  |  | 4.7.45 | 已废弃，请使用 current-row-config.beforeSelectMethod |
| row-config.isHover | boolean | false |  | 4.1.5 | 当鼠标移到行时，是否要高亮当前行 |
| row-config.height | number |  |  |  | 已废弃，请使用 cell-config.height |
| row-config.drag | boolean | false |  | 4.8.1 | 启用行拖拽调整顺序 |
| row-config.resizable | boolean | false |  | 4.10.6 | 每一行开启调整行高度，配合 column.row-resize 指定触发拖拽按钮 |
| current-row-config | any | 继承 setConfig.table.currentRowConfig |  | 4.12.0 | 当前行配置信息 |
| current-row-config.trigger | string | default | default,row,manual |  | 触发方式 |
| current-row-config.strict | boolean | true |  | 4.18.0 | 严格模式，选中后不能取消 |
| current-row-config.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮行 |
| current-row-config.beforeSelectMethod | ({ selected, row }) => boolean |  |  | 4.13.0 | 是否允许选中当前行的方法，该方法，的返回值用来决定这一行是否可以选中 |
| aggregate-config | any | 继承 setConfig.table.aggregateConfig |  | 4.13.35 | 数据聚合配置项 |
| aggregate-config.groupFields | string[] |  |  |  | 按指定字段对数据进行分组 |
| aggregate-config.placement | string | left | left,right,top,bottom | 4.19.1 | 显示位置 |
| aggregate-config.padding | boolean | true |  |  | 是否显示边距 |
| aggregate-config.accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |
| aggregate-config.rowField | string | id |  |  | 分组节点的字段名 |
| aggregate-config.mode | string | default | default,column,combined | 4.13.33 | 分组列展示方式 |
| aggregate-config.trigger | string | default | default,cell,row,manual |  | 触发方式 |
| aggregate-config.indent | number |  |  |  | 分组节点的缩进 |
| aggregate-config.expandAll | boolean | false |  | 4.15.0 | 默认展开所有分组行（只会在初始化时被触发一次） |
| aggregate-config.expandGroupFields | string[] |  |  | 4.15.0 | 默认展开指定分组行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| aggregate-config.showIcon | boolean | true |  |  | 是否显示展开图标按钮 |
| aggregate-config.showAggFuncTitle | boolean | true |  | 4.13.48 | 是否显示聚合函数的列标题 |
| aggregate-config.initialAggFuncMethod | ({ column }) => string |  |  | 4.13.48 | 聚合函数默认值初始化的方法，当聚合列被创建时会执行一次 |
| aggregate-config.maxGroupSize | number | 4 |  | 4.13.48 | 数据分组允许设置的最大数量 |
| aggregate-config.includeGroupFields | string[] |  |  | ExtendPivotTable@4.0.0 | 指定哪些列允许拖拽到分组 |
| aggregate-config.excludeGroupFields | string[] |  |  | ExtendPivotTable@4.0.0 | 排除哪些列允许拖拽到分组 |
| aggregate-config.includeValuesFields | string[] |  |  | ExtendPivotTable@4.0.0 | 指定哪些列允许拖拽到值 |
| aggregate-config.excludeValuesFields | string[] |  |  | ExtendPivotTable@4.0.0 | 排除哪些列允许拖拽到值 |
| aggregate-config.showTotal | boolean | false |  |  | 是否显示分组的统计 |
| aggregate-config.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => number |  |  |  | 自定义分组的统计的方法 |
| aggregate-config.calcValuesMethod | ({ groupField, groupColumn, groupValue, aggValue, childCount, children }) => number |  |  | 4.13.35 | 自定义列聚合数据的计算方法 |
| aggregate-config.formatValuesMethod | ({ aggValue, groupField, groupColumn, groupValue, aggValue, childCount, children }) => number \| string |  |  | 4.17.22 | 自定义列聚合数据的格式化方法，可以对 calcValuesMethod 的计算结果进行格式化显示 |
| aggregate-config.contentMethod | ({ groupField, groupColumn, groupValue, children }) => number \| string |  |  |  | 自定义分组单元格展示内容 |
| row-group-config | any | 继承 setConfig.table.rowGroupConfig |  | 4.13.6 | 已废弃，请使用 aggregate-config |
| row-group-config.groupFields | string[] |  |  |  | 按指定字段对数据进行分组 |
| row-group-config.padding | boolean | true |  |  | 是否显示边距 |
| row-group-config.accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |
| row-group-config.rowField | string | id |  |  | 分组节点的字段名 |
| row-group-config.mode | string | default | default,column | 4.13.33 | 分组列展示方式 |
| row-group-config.trigger | string | default | default,cell,row,manual |  | 触发方式 |
| row-group-config.indent | number |  |  |  | 分组节点的缩进 |
| row-group-config.showIcon | boolean | true |  |  | 是否显示展开图标按钮 |
| row-group-config.showTotal | boolean | false |  |  | 是否显示分组的统计 |
| row-group-config.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  |  | 自定义分组的统计的方法 |
| row-group-config.countFields | string[] |  | d | 4.13.33 | 指定需要显示合计的字段 |
| row-group-config.countMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  | 4.13.33 | 已废弃，请使用 calcValuesMethod |
| row-group-config.contentMethod | ({ groupField, groupColumn, groupValue, children }) => string |  |  |  | 自定义分组单元格展示内容 |
| resize-config | Object | 继承 setConfig.table.resizeConfig |  | 4.3.11 | 响应式布局配置项 |
| resize-config.refreshDelay | number | 250 |  |  | 只对 auto-resize 有效，刷新延时，当父容器发生变化时，至少多少毫秒刷新布局 |
| resizable-config | Object | 继承 setConfig.table.resizableConfig |  |  | 列宽拖动配置项 |
| resizable-config.dragMode | string | auto | auto,fixed | 4.9.13 | 列宽拖拽模式，支持自适应和固定模式 |
| resizable-config.isAllRowDrag | boolean | false |  | 4.10.6 | 所有单元格默认允许拖拽调整行高 |
| resizable-config.isAllColumnDrag | boolean | false |  | 4.10.6 | 所有单元格默认允许拖拽调整列宽 |
| resizable-config.showDragTip | boolean | false |  | 4.9.13 | 显示拖拽提示，拖拽过程中显示信息 |
| resizable-config.isDblclickAutoWidth | boolean | false |  | 4.10.1 | 双击自适应列宽，启用后双向拖拽线，自动根据整列的内容自适应调整列宽 |
| resizable-config.isDblclickAutoHeight | boolean | false |  | 4.10.6 | 双击自适应行高，启用后双击拖拽线，自动根据整列的内容自适应调整行高 |
| resizable-config.isSyncAutoWidth | boolean | true |  | ExtendCellArea@4.2.3 | 当拖拽调整列宽时，是否自动同步更新所选区域的所有列宽 |
| resizable-config.isSyncAutoHeight | boolean | true |  | ExtendCellArea@4.2.3 | 当拖拽调整行高时，是否自动同步更新所选区域的所有行高 |
| resizable-config.minWidth | number \| string \| (({ $table, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  |  | 自定义列宽拖动的最小宽度限制，默认继承 column.min-width，该方式优先级最高，谨慎使用 |
| resizable-config.maxWidth | number \| string \| (({ $table, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 4.19.5 | 自定义列宽拖动的最大宽度限制，默认继承 column.max-width，该方式优先级最高，谨慎使用 |
| resizable-config.minHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 4.17.0 | 自定义列宽拖动的最小行高限制 |
| resizable-config.maxHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 4.17.0 | 自定义列宽拖动的最大行高限制 |
| seq-config | any | 继承 setConfig.table.seqConfig |  |  | 序号配置项 |
| seq-config.startIndex | number | 0 |  |  | 已废弃，请使用 seqMethod |
| seq-config.seqMethod | ({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, $columnIndex, $table }) => string\| number |  |  |  | 自定义序号的方法，返回处理后的值 |
| sort-config | any | 继承 setConfig.table.sortConfig |  |  | 排序配置项 |
| sort-config.ascTitle | string |  |  | 4.11.23 | 个性化列头升级按钮的 title 提示语 |
| sort-config.descTitle | string |  |  | 4.11.23 | 个性化列头倒序按钮的 title 提示语 |
| sort-config.defaultSort | any \| any[] |  |  |  | 默认排序（只会在初始化时被触发一次） |
| sort-config.defaultSort.field | string |  |  |  | 列字段名 |
| sort-config.defaultSort.order | string |  | asc（升序）,desc（降序）, null |  | 排序方式 |
| sort-config.orders | string[] | ['asc', 'desc', 'null'] | asc, desc, null |  | 自定义轮转顺序 |
| sort-config.sortMethod | ({ data, sortList, $table }) => any[] |  |  |  | 全局排序方法，当触发排序时会调用该函数，返回排序后的列表 |
| sort-config.multiple | boolean | false |  |  | 是否启用多列排序 |
| sort-config.chronological | boolean | false |  | 4.2.1 | 只对 multiple 有效，是否按照先后触发顺序进行排序 |
| sort-config.remote | boolean | false |  |  | 所有列是否使用服务端排序，如果设置为 true 则不会对数据进行处理 |
| sort-config.allowClear | boolean | true |  | 4.10.6 | 只对 allowBtn 有效，是否启用当点击排序图标时，如果与当前一致，则取消排序 |
| sort-config.trigger | string | default | default（点击按钮触发）, cell（点击表头触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| sort-config.allowBtn | boolean | true |  | 4.10.6 | 是否允许点击排序图标进行操作 |
| sort-config.isDeep | boolean | true |  | 4.18.9 | 只对 tree-config.transform 有效，是否允许同时排序子孙层级 |
| sort-config.showIcon | boolean | true |  |  | 是否显示列头排序图标 |
| sort-config.iconVisibleMethod | ({ column }) => boolean |  |  | 4.10.1 | 排序按钮图标的显示方法，该方法的返回值用于决定该列是否显示排序按钮图标 |
| sort-config.iconLayout | string | vertical | vertical,horizontal | 4.5.21 | 图标布局方式，支持纵向和横向 |
| sort-config.iconAsc | string |  |  |  | 自定义升序的图标 |
| sort-config.iconDesc | string |  |  |  | 自定义降序的图标 |
| drag-config | any |  |  | 4.8.1 | 已废弃，被 row-drag-config 替换 |
| drag-config.showRowIcon | boolean | true |  |  | 已废弃，被 row-drag-config.show-icon 替换 |
| drag-config.rowDisabledMethod | ({ row }) => boolean |  |  | 4.8.2 | 已废弃，被 row-drag-config.disabled-method 替换 |
| drag-config.rowVisibleMethod | ({ row }) => boolean |  |  | 4.8.2 | 已废弃，被 row-drag-config.visible-method 替换 |
| drag-config.dragStartMethod | ({ row, column }) => boolean |  |  | 4.8.2 | 已废弃，被 row-drag-config.drag-start-method 替换 |
| drag-config.dragEndMethod | ({ newRow, oldRow }) => boolean |  |  | 4.8.2 | 已废弃，被 row-drag-config.drag-end-method 替换 |
| row-drag-config | any | 继承 setConfig.table.rowDragConfig |  | 4.9.0 | 行拖拽配置项 |
| row-drag-config.showIcon | boolean | true |  |  | 显示触发按钮图标 |
| row-drag-config.showDragTip | boolean | true |  | 4.10.9 | 显示拖拽提示，拖拽过程中显示信息 |
| row-drag-config.trigger | string | default | default,cell | 4.9.28 | 触发方式，支持默认default、单元格cell、行row |
| row-drag-config.isPeerDrag | boolean | false |  | 4.10.0 | 只对 tree-config 启用有效，是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |
| row-drag-config.isCrossDrag | boolean | false |  | 4.9.19 | 只对 tree-config 启用有效，是否跨节点拖拽，用于树结构，启用后允许跨级拖拽到其他的节点的子节点，除自身相邻节点之外 |
| row-drag-config.isToChildDrag | boolean | false |  | 4.9.21 | 只对 tree-config 启用有效，是否允许拖拽成目标节点的子级 |
| row-drag-config.isSelfToChildDrag | boolean | false |  | 4.9.19 | 只对 tree-config 启用有效，是否允许将自己拖拽到子孙节点中 |
| row-drag-config.isAutoLazyLoadToChild | boolean | false |  | 4.23.5 | 用于 isToChildDrag 启用有效，只对 tree-config 和 tree-config.lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级；如果已设置 isAutoExpandToChild 则该属性会被忽略 |
| row-drag-config.isAutoExpandToChild | boolean | false |  | 4.23.5 | 用于 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |
| row-drag-config.isCrossTableDrag | boolean | false |  | 4.16.0 | 是否允许在不同表格之间进行拖拽 |
| row-drag-config.showGuidesStatus | boolean | true |  | 4.9.19 | 是否显示拖拽辅助状态显示 |
| row-drag-config.disabledMethod | ({ row }) => boolean |  |  |  | 是否禁用拖拽按钮，该返回值决定是否为拖拽按钮禁用状态 |
| row-drag-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否显示拖拽按钮，该返回值决定该行是否显示拖拽按钮 |
| row-drag-config.animation | boolean | true |  | 4.9.29 | 是否显示拖拽动画 |
| row-drag-config.dragStartMethod | ({ row, column }) => boolean |  |  |  | 拖拽开始时，可以通过返回值是否允许拖拽 |
| row-drag-config.dragEndMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  | 拖拽结束时，可以通过返回值是否插入目标位置 |
| row-drag-config.dragToChildMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => boolean |  |  | 4.10.6 | 用于 isToChildDrag，在拖拽完成后，该方法的返回值用于决定是否拖拽成子级 |
| column-drag-config | any | 继承 setConfig.table.columnDragConfig |  | 4.9.0 | 列拖拽配置项 |
| column-drag-config.showIcon | boolean | true |  |  | 显示触发按钮图标 |
| column-drag-config.showDragTip | boolean | true |  | 4.10.9 | 显示拖拽提示，拖拽过程中显示信息 |
| column-drag-config.trigger | string | default | default,cell | 4.9.28 | 触发方式，支持默认default、单元格cell |
| column-drag-config.isPeerDrag | boolean | false |  | 4.10.0 | 用于分组表头，是否允许同级列拖拽，启用后允许同层级列之间进行拖拽 |
| column-drag-config.isCrossDrag | boolean | false |  | 4.9.24 | 用于分组表头，是否跨级拖拽，启用后允许跨级拖拽到其他的分组中，除自身相邻列之外 |
| column-drag-config.isToChildDrag | boolean | false |  | 4.9.24 | 是否允许拖拽成目标列的子级 |
| column-drag-config.isSelfToChildDrag | boolean | false |  | 4.9.24 | 用于分组表头，是否允许将自己拖拽到子孙列中 |
| column-drag-config.showGuidesStatus | boolean | true |  | 4.9.19 | 是否显示拖拽辅助状态显示 |
| column-drag-config.disabledMethod | ({ column }) => boolean |  |  |  | 是否禁用拖拽按钮，该返回值决定是否为拖拽按钮禁用状态 |
| column-drag-config.visibleMethod | ({ column }) => boolean |  |  | 4.8.2 | 是否显示拖拽按钮，该返回值决定该行是否显示拖拽按钮 |
| column-drag-config.animation | boolean | true |  | 4.9.29 | 是否显示拖拽动画 |
| column-drag-config.dragStartMethod | ({ column }) => boolean |  |  | 4.8.2 | 拖拽开始时，可以通过返回值是否允许拖拽 |
| column-drag-config.dragEndMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  | 4.8.2 | 拖拽结束时，可以通过返回值是否插入目标位置 |
| column-drag-config.dragToChildMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => boolean |  |  | 4.10.6 | 用于 isToChildDrag，在拖拽完成后，该方法的返回值用于决定是否拖拽成子级 |
| filter-config | any | 继承 setConfig.table.filterConfig |  |  | 筛选配置项 |
| filter-config.isEvery | boolean | true |  | 4.12.0 | 是否精确筛选到每一行，默认情况下是父级被匹配到则所有子级也被匹配；如果传 true 则会对每一行进行筛选 |
| filter-config.remote | boolean |  |  |  | 所有列是否使用服务端筛选，如果设置为 true 则不会对数据进行处理 |
| filter-config.filterMethod | ({ options, values, cellValue, row, column }) => boolean |  |  |  | 全局筛选方法，当触发筛选时会调用该函数，返回是否有效 |
| filter-config.showIcon | boolean | true |  |  | 是否显示列头筛选图标 |
| filter-config.isDeep | boolean | true |  | 4.18.9 | 只对 tree-config.transform 有效，是否允许筛选排序子孙层级 |
| filter-config.iconVisibleMethod | ({ column }) => boolean |  |  | 4.10.1 | 筛选按钮图标的显示方法，该方法的返回值用于决定该列是否显示筛选按钮图标 |
| filter-config.iconNone | string |  |  |  | 自定义无条件时显示的图标 |
| filter-config.iconMatch | string |  |  |  | 自定义带条件时显示的图标 |
| filter-config.confirmButtonText | string |  |  | 4.5.19 | 自定义确认按钮文本 |
| filter-config.resetButtonText | string |  |  | 4.5.19 | 自定义重置按钮文本 |
| filter-config.className | string |  |  | 4.16.16 | 筛选面板的 className |
| filter-config.destroyOnClose | boolean | true |  | 4.9.31 | 在筛选面板被关闭时是否销毁内容 |
| filter-config.maxHeight | number | 320 |  | 4.18.3 | 弹框容器的最大高度，如果为 0 则不限制 |
| filter-config.zIndex | number |  |  | 4.18.3 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| filter-config.transfer | boolean | false |  | 4.13.2 | 是否将弹框容器插入于 body 内 |
| floating-filter-config | any | 继承 setConfig.table.floatingFilterConfig |  | 4.17.0 | 浮动筛选配置项 |
| floating-filter-config.enabled | boolean | false |  |  | 是否启用 |
| floating-filter-config.floatingFilters | boolean | false |  |  | 所有列头显示浮动筛选 |
| floating-filter-config.position | string | bottom | top,bottom | 4.25.15 | 显示位置，支持显示表头的上方或下方 |
| floating-filter-config.rowClassName | string |  |  | 4.19.15 | 给浮动筛选行附加 className |
| floating-filter-config.cellClassName | string |  |  | 4.19.15 | 给浮动筛选单元格附加 className |
| export-config | any | 继承 setConfig.table.exportConfig |  |  | 导出配置项 |
| export-config.enabled | boolean | false |  | 4.23.0 | 是否启用 |
| export-config.filename | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 文件名 |
| export-config.sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| export-config.type | string | csv | csv, html, xml, txt |  | 文件类型 |
| export-config.types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |
| export-config.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| export-config.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| export-config.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| export-config.message | boolean | true |  |  | 是否显示内置的消息提示 |
| export-config.isHeader | boolean | true |  |  | 是否需要表头 |
| export-config.isTitle | boolean | true |  | 4.12.5 | 是否导出标题 |
| export-config.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| export-config.isFooter | boolean | true |  |  | 是否需要表尾 |
| export-config.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| export-config.isAllExpand | boolean | false |  |  | 已废弃，请使用 isRowGroupAllExpanded |
| export-config.isTreeAllExpanded | boolean | false |  | 4.19.3 | 是否展开所有树层级 |
| export-config.isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 是否展开所有分组层级 |
| export-config.download | boolean | true |  |  | 是否马上下载，如果设置为 false 则通过返回结果为内容的 Promise |
| export-config.data | any[] |  |  |  | 指定数据 |
| export-config.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| export-config.extraFields | string[] |  |  | 4.20.6 | 额外被导出的列，如果同时设置 includeFields 则无效 |
| export-config.includeFields | string[] |  |  | 4.9.30 | 指定哪些列需要被导出 |
| export-config.excludeFields | string[] |  |  | 4.9.30 | 排除哪些列不被导出 |
| export-config.checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| export-config.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| export-config.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| export-config.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| export-config.remote | boolean | false |  |  | 是否服务端导出 |
| export-config.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| export-config.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| export-config.sheetMethod | ({ options, workbook, worksheet }) => void |  |  | 2.10.9 | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |
| export-config.exportMethod | ({ options }) => Promise<any> |  |  |  | 自定义导出方法 |
| export-config.beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发，可以通过返回 false 阻止导出行为 |
| export-config.afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |
| export-config.modelOptions |  |  |  | 4.21.0 | 弹窗参数 |
| export-config.modelOptions.title | string | 消息提示 |  |  | 标题 |
| export-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| export-config.modelOptions.showFooter | boolean | false |  |  |  |
| export-config.modelOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| export-config.modelOptions.resize | boolean | false |  |  | 是否允许窗口边缘拖动调整窗口大小 |
| export-config.modelOptions.width | number \| string |  |  |  | 宽度 |
| export-config.modelOptions.height | number \| string |  |  |  | 高度 |
| export-config.modelOptions.position | any |  | center,top-left,top-right |  | 只对 type=modal 有效，窗口的默认位置，可以设置为 center 居中显示 |
| export-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| export-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| export-config.modelOptions.fullscreen | boolean | false |  |  | 窗口打开时默认最大化显示（默认只会在首次打开触发一次，如果需要每次都发可以通过 remember 设置） |
| export-config.modelOptions.remember | boolean | false |  |  | 记忆功能，会记住最后操作状态，再次打开窗口时还原窗口状态 |
| export-config.settingOptions |  |  |  | 4.21.0 | 功能设置 |
| export-config.settingOptions.showFileName | boolean |  |  |  | 是否显示文件名 |
| export-config.settingOptions.showSheet | boolean |  |  |  | 是否显示标题 |
| export-config.settingOptions.showType | boolean |  |  |  | 是否显示文件类型 |
| export-config.settingOptions.showMode | boolean |  |  |  | 是否显示选择数据 |
| export-config.settingOptions.showColumn | boolean |  |  |  | 是否显示自定义列 |
| export-config.settingOptions.showWidthMode | boolean |  |  |  | 是否显示列宽模式 |
| export-config.settingOptions.showParameter | boolean |  |  |  | 是否显示参数设置 |
| export-config.params | any |  |  | 4.8.0 | 导出面板自定义参数 |
| export-config.slots |  |  |  | 4.8.0 | 自定义导出面板插槽 |
| export-config.slots.top |  | { options, params } |  |  | 自定义顶部插槽 |
| export-config.slots.bottom |  | { options, params } |  |  | 自定义底部插槽 |
| export-config.slots.footer |  | { options, params } |  |  | 自定义面板尾部按钮插槽 |
| export-config.slots.parameter |  | { options, params } |  |  | 自定义参数设置插槽 |
| export-config.slots.default |  | { options, params } |  |  | 自定义面板默认插槽 |
| import-config | any | 继承 setConfig.table.importConfig |  |  | 导入配置项 |
| import-config.enabled | boolean | false |  | 4.23.0 | 是否启用 |
| import-config.mode | string | insertTop | covering, insertBottom, insertTop | 4.7.50,4.7.57 | 导入数据的方式 |
| import-config.message | boolean | true |  |  | 是否显示内置的消息提示 |
| import-config.types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |
| import-config.encoding | string | utf-8 |  | 4.2.1 | 导入的文件的编码类型 |
| import-config.remote | boolean | false |  |  | 是否服务端导入 |
| import-config.importMethod | ({ file, options }) => Promise<any> |  |  |  | 自定义导入方法 |
| import-config.beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发，可以通过返回 false 阻止导入行为 |
| import-config.afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |
| import-config.modelOptions |  |  |  | 4.21.0 | 弹窗参数 |
| import-config.modelOptions.title | string | 消息提示 |  |  | 标题 |
| import-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| import-config.modelOptions.showFooter | boolean | false |  |  |  |
| import-config.modelOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| import-config.modelOptions.resize | boolean | false |  |  | 是否允许窗口边缘拖动调整窗口大小 |
| import-config.modelOptions.width | number \| string |  |  |  | 宽度 |
| import-config.modelOptions.height | number \| string |  |  |  | 宽度 |
| import-config.modelOptions.position | any |  | center,top-left,top-right |  | 只对 type=modal 有效，窗口的默认位置，可以设置为 center 居中显示 |
| import-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| import-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| import-config.modelOptions.fullscreen | boolean | false |  |  | 窗口打开时默认最大化显示（默认只会在首次打开触发一次，如果需要每次都发可以通过 remember 设置） |
| import-config.modelOptions.remember | boolean | false |  |  | 记忆功能，会记住最后操作状态，再次打开窗口时还原窗口状态 |
| import-config.settingOptions |  |  |  | 4.21.0 | 功能设置 |
| import-config.settingOptions.showMode | boolean |  |  |  | 是否显示导入模式 |
| import-config.params | any |  |  | 4.8.0 | 导入面板自定义参数 |
| import-config.slots |  |  |  | 4.8.0 | 自定义导入面板插槽 |
| import-config.slots.top |  | { options, params } |  |  | 自定义顶部插槽 |
| import-config.slots.bottom |  | { options, params } |  |  | 自定义底部插槽 |
| import-config.slots.footer |  | { options, params } |  |  | 自定义面板尾部按钮插槽 |
| import-config.slots.default |  | { options, params } |  |  | 自定义面板默认插槽 |
| print-config | any | 继承 setConfig.table.printConfig |  |  | 打印配置项 |
| print-config.enabled | boolean | false |  | 4.23.0 | 是否启用 |
| print-config.sheetName | string \| (({ options, $table }) => string) |  |  | 4.10.0 | 表名（只对支持的文档类型有效） |
| print-config.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| print-config.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| print-config.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| print-config.isHeader | boolean | true |  |  | 是否需要表头 |
| print-config.isTitle | boolean | true |  | 4.12.5 | 是否导出标题 |
| print-config.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| print-config.isFooter | boolean | true |  |  | 是否需要表尾 |
| print-config.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| print-config.isAllExpand | boolean | false |  |  | 已废弃，请使用 isRowGroupAllExpanded |
| print-config.isTreeAllExpanded | boolean | false |  | 4.19.3 | 是否展开所有树层级 |
| print-config.isRowGroupAllExpanded | boolean | false |  | 4.19.3 | 是否展开所有分组层级 |
| print-config.data | any[] |  |  |  | 指定数据 |
| print-config.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| print-config.extraFields | string[] |  |  | 4.20.6 | 额外被导出的列，如果同时设置 includeFields 则无效 |
| print-config.includeFields | string[] |  |  | 4.9.30 | 指定哪些列需要被打印 |
| print-config.excludeFields | string[] |  |  | 4.9.30 | 排除哪些列不被打印 |
| print-config.checkMethod | ({ column }) => boolean |  |  | 4.21.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| print-config.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| print-config.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| print-config.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| print-config.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| print-config.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| print-config.modelOptions |  |  |  | 4.21.0 | 弹窗参数 |
| print-config.modelOptions.title | string | 消息提示 |  |  | 标题 |
| print-config.modelOptions.className | string |  |  |  | 给弹窗附加 className |
| print-config.modelOptions.showFooter | boolean | false |  |  | 是否显示弹窗底部 |
| print-config.modelOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| print-config.modelOptions.resize | boolean | false |  |  | 是否允许窗口边缘拖动调整窗口大小 |
| print-config.modelOptions.width | number \| string |  |  |  | 宽度 |
| print-config.modelOptions.height | number \| string |  |  |  | 高度 |
| print-config.modelOptions.position | any |  | center,top-left,top-right |  | 只对 type=modal 有效，窗口的默认位置，可以设置为 center 居中显示 |
| print-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| print-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| print-config.modelOptions.fullscreen | boolean | false |  |  | 窗口打开时默认最大化显示（默认只会在首次打开触发一次，如果需要每次都发可以通过 remember 设置） |
| print-config.modelOptions.remember | boolean | false |  |  | 记忆功能，会记住最后操作状态，再次打开窗口时还原窗口状态 |
| print-config.settingOptions |  |  |  | 4.21.0 | 功能设置 |
| print-config.settingOptions.showFileName | boolean |  |  |  | 是否显示文件名 |
| print-config.settingOptions.showSheet | boolean |  |  |  | 是否显示标题 |
| print-config.settingOptions.showType | boolean |  |  |  | 是否显示文件类型 |
| print-config.settingOptions.showMode | boolean |  |  |  | 是否显示选择数据 |
| print-config.settingOptions.showColumn | boolean |  |  |  | 是否显示自定义列 |
| print-config.settingOptions.showWidthMode | boolean |  |  |  | 是否显示列宽模式 |
| print-config.settingOptions.showParameter | boolean |  |  |  | 是否显示参数设置 |
| print-config.params | any |  |  | 4.8.0 | 打印面板自定义参数 |
| print-config.slots |  |  |  | 4.8.0 | 自定义打印面板插槽 |
| print-config.slots.top |  | { options, params } |  |  | 自定义顶部插槽 |
| print-config.slots.bottom |  | { options, params } |  |  | 自定义底部插槽 |
| print-config.slots.footer |  | { options, params } |  |  | 自定义面板尾部按钮插槽 |
| print-config.slots.parameter |  | { options, params } |  |  | 自定义参数设置插槽 |
| print-config.slots.default |  | { options, params } |  |  | 自定义面板默认插槽 |
| print-config.widthMode | string | default | default,auto,scale | 4.20.3 | 列宽计算模式 |
| print-config.content | string |  |  |  | 自定义打印的内容 |
| print-config.beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该方法会在打印之前触发，可以通过返回 false 阻止打印行为 |
| print-config.printMethod | ({ content, options }) => string |  |  |  | 自定义打印方法，可以通过返回自定义打印的内容 |
| print-config.afterPrintMethod | ({ content, options }) => string |  |  | v4.21.0 | 打印之后的方法 |
| radio-config | any | 继承 setConfig.table.radioConfig |  |  | 单选框配置项 |
| radio-config.strict | boolean | true |  | 4.0.22 | 严格模式，选中后不能取消 |
| radio-config.reserve | boolean | false |  |  | 是否保留勾选状态，例如：数据被刷新或者分页之后还保留之前选中的状态（需要有 row-config.keyField） |
| radio-config.labelField | string |  |  |  | 单选框显示的字段名，可以直接显示在单选框中 |
| radio-config.checkRowKey | string |  |  |  | 默认选中指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| radio-config.visibleMethod | ({ row }) => boolean |  |  | 4.1.3 | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 radio 是否显示 |
| radio-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许选中的方法，该方法，的返回值用来决定这一行的 radio 是否可以选中 |
| radio-config.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| radio-config.highlight | boolean | false |  |  | 高亮选中行 |
| checkbox-config | any | 继承 setConfig.table.checkboxConfig |  |  | 复选框配置项 |
| checkbox-config.headerTitle | string |  |  | 4.11.23 | 个性化列头复选框的 title 提示语 |
| checkbox-config.labelField | string |  |  |  | 复选框显示的字段名，可以直接显示在复选框中 |
| checkbox-config.checkField | string |  |  |  | 绑定选中属性（行数据中必须存在该字段，否则无效） |
| checkbox-config.indeterminateField | string |  |  | 4.5.0 | 绑定半选只读属性（仅有只读权限，行数据中必须存在该字段，否则无效） |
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
| tooltip-config | any | 继承 setConfig.table.tooltipConfig |  |  | tooltip 配置项 |
| tooltip-config.mode | string | tooltip | ellipsis,title,tooltip | 4.20.3 | 当设置 show-overflow=true 的默认值 |
| tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| tooltip-config.enterDelay | number | 500 |  | 4.1.21 | 鼠标移入后延时多少才显示工具提示 |
| tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| tooltip-config.width | number |  |  | 4.16.8 | 宽度 |
| tooltip-config.height | number |  |  | 4.16.8 | 高度 |
| tooltip-config.minWidth | number |  |  | 4.16.8 | 最小宽度 |
| tooltip-config.minHeight | number |  |  | 4.16.8 | 最小高度 |
| tooltip-config.maxWidth | number | 600 |  | 4.16.8 | 最大宽度 |
| tooltip-config.maxHeight | number | 800 |  | 4.16.8 | 最大高度 |
| tooltip-config.placement | number |  |  | 4.18.10 | 固定方向 |
| tooltip-config.defaultPlacement | number |  |  | 4.18.10 | 默认方向 |
| tooltip-config.popupClassName | number |  |  | 4.18.10 | 给容器附加 className |
| tooltip-config.contentMethod | ({ row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| header-tooltip-config | any | 继承 setConfig.table.headerTooltipConfig |  | 4.16.11 | 表头提示信息配置项 |
| header-tooltip-config.mode | string | tooltip | ellipsis,title,tooltip | 4.20.3 | 当设置 show-header-overflow=true 的默认值 |
| header-tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| header-tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| header-tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| header-tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| header-tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| header-tooltip-config.width | number |  |  |  | 宽度 |
| header-tooltip-config.height | number |  |  |  | 高度 |
| header-tooltip-config.minWidth | number |  |  |  | 最小宽度 |
| header-tooltip-config.minHeight | number |  |  |  | 最小高度 |
| header-tooltip-config.maxWidth | number | 600 |  |  | 最大宽度 |
| header-tooltip-config.maxHeight | number | 800 |  |  | 最大高度 |
| header-tooltip-config.contentMethod | ({ $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| footer-tooltip-config | any | 继承 setConfig.table.footerTooltipConfig |  | 4.16.11 | 表尾提示信息配置项 |
| footer-tooltip-config.mode | string | tooltip | ellipsis,title,tooltip | 4.20.3 | 当设置 show-footer-overflow=true 的默认值 |
| footer-tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| footer-tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| footer-tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| footer-tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| footer-tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| footer-tooltip-config.width | number |  |  |  | 宽度 |
| footer-tooltip-config.height | number |  |  |  | 高度 |
| footer-tooltip-config.minWidth | number |  |  |  | 最小宽度 |
| footer-tooltip-config.minHeight | number |  |  |  | 最小高度 |
| footer-tooltip-config.maxWidth | number | 600 |  |  | 最大宽度 |
| footer-tooltip-config.maxHeight | number | 800 |  |  | 最大高度 |
| footer-tooltip-config.contentMethod | ({ items, row, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| expand-config | any | 继承 setConfig.table.expandConfig |  |  | 展开行配置项 |
| expand-config.labelField | string |  |  |  | 展开列显示的字段名，可以直接显示在单元格中 |
| expand-config.expandAll | boolean | false |  |  | 默认展开所有行（只会在初始化时被触发一次） |
| expand-config.expandRowKeys | string[] |  |  |  | 默认展开指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| expand-config.accordion | boolean | false |  |  | 每次只能展开一行 |
| expand-config.height | number |  |  | 4.3.0 | 展开内容的高度，默认自适应高度 |
| expand-config.padding | boolean | false |  | 4.7.8 | 展开内容的内间距 |
| expand-config.indent | number |  |  | 4.13.6 | 当存在树结构时，展开内容的缩进，默认继承树配置 |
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
| tree-config | any | 继承 setConfig.table.treeConfig |  |  | 树形结构配置项 |
| tree-config.transform | string | false |  | 4.1.3 | 自动将列表转为树结构（支持虚拟滚动） |
| tree-config.rowField | string | id |  | 4.1.3 | 用于 tree-config.transform，树节点的字段名 |
| tree-config.parentField | string | parentId |  | 4.1.3 | 用于 tree-config.transform，树父节点的字段名 |
| tree-config.childrenField | string | children |  | 4.2.0 | 树子节点的字段名 |
| tree-config.children | string | children |  |  | 已废弃，请使用 childrenField |
| tree-config.padding | boolean | true |  | 4.13.6 | 是否显示边距 |
| tree-config.seqMode | string | default | default,increasing,fixed | 4.17.0 | 树结构序号显示模式，支持层级序号和自增序号（仅支持 transform）和固定序号 |
| tree-config.indent | number |  |  |  | 树节点的缩进 |
| tree-config.showLine | boolean | false |  | 4.5.0 | 树节点的连接线 |
| tree-config.line | boolean | false |  |  | 已废弃，请使用 showLine |
| tree-config.showRootLine | boolean | true |  | 4.17.4 | 只对 showLine 有效，显示树的根节点连接线 |
| tree-config.lineType | string | solid | solid,dashed,dotted | 4.24.0 | 连接线样式类型 |
| tree-config.lineColor | string |  |  | 4.24.0 | 连接线颜色 |
| tree-config.lineWidth | number | 1 |  | 4.24.0 | 连接线宽度 |
| tree-config.expandAll | boolean | false |  |  | 默认展开所有子孙树节点（只会在初始化时被触发一次） |
| tree-config.expandRowKeys | string[] |  |  |  | 默认展开指定树节点（只会在初始化时被触发一次，需要有 row-config.keyField） |
| tree-config.accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |
| tree-config.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| tree-config.lazy | boolean | false |  |  | 是否使用懒加载（启用后只有指定 hasChild 字段的节点才允许被点击） |
| tree-config.hasChildField | string | hasChild |  | 4.5.0 | 只对 lazy 启用后有效，标识是否存在子节点，从而控制是否允许被点击 |
| tree-config.hasChild | string | hasChild |  |  | 已废弃，请使用 hasChildField |
| tree-config.loadMethod | ({ row }) => Promise<any[]> |  |  |  | 该方法用于异步加载子节点 |
| tree-config.visibleMethod | ({ row }) => boolean |  |  | 4.19.24 | 该方法的返回值用来决定该树节点图标是否显示 |
| tree-config.toggleMethod | ({ expanded, row, column, columnIndex }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |
| tree-config.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |
| tree-config.showIcon | boolean | true |  |  | 是否显示图标按钮 |
| tree-config.iconOpen | string |  |  |  | 自定义展开后显示的图标 |
| tree-config.iconClose | string |  |  |  | 自定义收起后显示的图标 |
| tree-config.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |
| menu-config | any | 继承 setConfig.table.menuConfig |  |  | 右键菜单配置项 |
| menu-config.enabled | boolean | true |  |  | 是否启用 |
| menu-config.header | any |  |  |  | 表头的右键菜单 |
| menu-config.header.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.header.options | any[][] |  |  |  | 菜单配置 |
| menu-config.header.options[].code | string |  |  |  | 菜单键值 |
| menu-config.header.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.header.options[].permissionCode | string |  |  | 4.24.11 | 权限码 |
| menu-config.header.options[].prefixConfig | string |  |  | 4.7.71 | 菜单前缀配置项 |
| menu-config.header.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  | 前缀图标 |
| menu-config.header.options[].prefixConfig.content | string |  |  |  | 前缀内容 |
| menu-config.header.options[].prefixConfig.className | string |  |  |  | 给前缀附加 className |
| menu-config.header.options[].prefixIcon | string \| (({}) => JSX) |  |  |  | 前缀图标 prefixConfig.icon 的简写 |
| menu-config.header.options[].suffixConfig | string |  |  | 4.7.71 | 菜单后缀配置项 |
| menu-config.header.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  | 后缀图标 |
| menu-config.header.options[].suffixConfig.content | string |  |  |  | 后缀内容 |
| menu-config.header.options[].suffixConfig.className | string |  |  |  | 给后缀附加 className |
| menu-config.header.options[].suffixIcon | string \| (({}) => JSX) |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| menu-config.header.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.header.options[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.header.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.header.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.header.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.header.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.header.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.header.options[].children[].permissionCode | string |  |  | 4.24.11 | 权限码 |
| menu-config.header.options[].children[].prefixConfig | string |  |  | 4.7.71 | 二级菜单前缀配置项 |
| menu-config.header.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  | 前缀图标 |
| menu-config.header.options[].children[].prefixConfig.content | string |  |  |  | 前缀内容 |
| menu-config.header.options[].children[].prefixConfig.className | string |  |  |  | 给前缀附加 className |
| menu-config.header.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  | 前缀图标 prefixConfig.icon 的简写 |
| menu-config.header.options[].children[].suffixConfig | string |  |  | 4.7.71 | 二级菜单后缀配置项 |
| menu-config.header.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  | 后缀图标 |
| menu-config.header.options[].children[].suffixConfig.content | string |  |  |  | 后缀内容 |
| menu-config.header.options[].children[].suffixConfig.className | string |  |  |  | 给后缀附加 className |
| menu-config.header.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| menu-config.header.options[].children[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.header.options[].children[].visible | boolean | true |  |  | 是否显示 |
| menu-config.header.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.body | any |  |  |  | 内容的右键菜单 |
| menu-config.body.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.body.options | any[][] |  |  |  | 菜单配置 |
| menu-config.body.options[].code | string |  |  |  | 菜单键值 |
| menu-config.body.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.body.options[].permissionCode | string |  |  | 4.24.11 | 权限码 |
| menu-config.body.options[].prefixConfig | string |  |  | 4.7.71 | 菜单前缀配置项 |
| menu-config.body.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  | 前缀图标 |
| menu-config.body.options[].prefixConfig.content | string |  |  |  | 前缀内容 |
| menu-config.body.options[].prefixConfig.className | string |  |  |  | 给前缀附加 className |
| menu-config.body.options[].prefixIcon | string \| (({}) => JSX) |  |  |  | 前缀图标 prefixConfig.icon 的简写 |
| menu-config.body.options[].suffixConfig | string |  |  | 4.7.71 | 菜单后缀配置项 |
| menu-config.body.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  | 后缀图标 |
| menu-config.body.options[].suffixConfig.content | string |  |  |  | 后缀内容 |
| menu-config.body.options[].suffixConfig.className | string |  |  |  | 给后缀附加 className |
| menu-config.body.options[].suffixIcon | string \| (({}) => JSX) |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| menu-config.body.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.body.options[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.body.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.body.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.body.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.body.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.body.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.body.options[].children[].permissionCode | string |  |  | 4.24.11 | 权限码 |
| menu-config.body.options[].children[].prefixConfig | string |  |  | 4.7.71 | 二级菜单前缀配置项 |
| menu-config.body.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  | 前缀图标 |
| menu-config.body.options[].children[].prefixConfig.content | string |  |  |  | 前缀内容 |
| menu-config.body.options[].children[].prefixConfig.className | string |  |  |  | 给前缀附加 className |
| menu-config.body.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  | 前缀图标 prefixConfig.icon 的简写 |
| menu-config.body.options[].children[].suffixConfig | string |  |  | 4.7.71 | 二级菜单后缀配置项 |
| menu-config.body.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  | 后缀图标 |
| menu-config.body.options[].children[].suffixConfig.content | string |  |  |  | 后缀内容 |
| menu-config.body.options[].children[].suffixConfig.className | string |  |  |  | 给后缀附加 className |
| menu-config.body.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| menu-config.body.options[].children[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.body.options[].children[].visible | boolean | true |  |  | 是否显示 |
| menu-config.body.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.footer | any |  |  |  | 表尾的右键菜单 |
| menu-config.footer.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.footer.options | any[][] |  |  |  | 菜单配置 |
| menu-config.footer.options[].code | string |  |  |  | 菜单键值 |
| menu-config.footer.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.footer.options[].permissionCode | string |  |  | 4.24.11 | 权限码 |
| menu-config.footer.options[].prefixConfig | string |  |  | 4.7.71 | 菜单前缀配置项 |
| menu-config.footer.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  | 前缀图标 |
| menu-config.footer.options[].prefixConfig.content | string |  |  |  | 前缀内容 |
| menu-config.footer.options[].prefixConfig.className | string |  |  |  | 给前缀附加 className |
| menu-config.footer.options[].prefixIcon | string \| (({}) => JSX) |  |  |  | 前缀图标 prefixConfig.icon 的简写 |
| menu-config.footer.options[].suffixConfig | string |  |  | 4.7.71 | 菜单后缀配置项 |
| menu-config.footer.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  | 后缀图标 |
| menu-config.footer.options[].suffixConfig.content | string |  |  |  | 后缀内容 |
| menu-config.footer.options[].suffixConfig.className | string |  |  |  | 给后缀附加 className |
| menu-config.footer.options[].suffixIcon | string \| (({}) => JSX) |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| menu-config.footer.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.footer.options[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.footer.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.footer.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.footer.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.footer.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.footer.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.footer.options[].children[].permissionCode | string |  |  | 4.24.11 | 权限码 |
| menu-config.footer.options[].children[].prefixConfig | string |  |  | 4.7.71 | 二级菜单前缀配置项 |
| menu-config.footer.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  | 前缀图标 |
| menu-config.footer.options[].children[].prefixConfig.content | string |  |  |  | 前缀内容 |
| menu-config.footer.options[].children[].prefixConfig.className | string |  |  |  | 给前缀附加 className |
| menu-config.footer.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  | 前缀图标 prefixConfig.icon 的简写 |
| menu-config.footer.options[].children[].suffixConfig | string |  |  | 4.7.71 | 二级菜单后缀配置项 |
| menu-config.footer.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  | 后缀图标 |
| menu-config.footer.options[].children[].suffixConfig.content | string |  |  |  | 后缀内容 |
| menu-config.footer.options[].children[].suffixConfig.className | string |  |  |  | 给后缀附加 className |
| menu-config.footer.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| menu-config.footer.options[].children[].loading | boolean | false |  | 4.17.13 | 加载中 |
| menu-config.footer.options[].children[].visible | boolean | true |  |  | 是否显示 |
| menu-config.footer.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.trigger | string | default | default（默认右键表格触发）, cell（右键单元格触发） |  | 触发方式 |
| menu-config.visibleMethod | ({ type, options, columns, row?, rowIndex?, column?, columnIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |
| menu-config.className | string |  |  |  | 菜单面板的 className |
| menu-config.zIndex | number |  |  | 4.18.3 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| menu-config.transfer | boolean | false |  | 4.16.16 | 是否将弹框容器插入于 body 内 |
| menu-config.destroyOnClose | boolean | true |  | 4.16.16 | 在菜单面板被关闭时是否销毁内容 |
| clip-config | any | 继承 setConfig.table.clipConfig |  | ExtendCellArea@4.0.0 | 复制/粘贴配置项 |
| clip-config.isCopy | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用复制功能 |
| clip-config.isCut | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用剪贴功能 |
| clip-config.isPaste | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用粘贴功能 |
| clip-config.isCopyHeader | boolean | false |  | ExtendCellArea@4.5.6 | 是否同时复制列头 |
| clip-config.isColgroup | boolean | false |  | ExtendCellArea@4.5.6 | 只对 isCopyHeader 有效，是否支持分组列头 |
| clip-config.isDeepPaste | boolean | false |  | ExtendCellArea@4.0.0 | 只对 tree-config 启用有效，是否深层粘贴，用于树结构，启用后粘贴时会覆盖到子级数据进行粘贴 |
| clip-config.isAcrossRow | boolean | false |  | ExtendCellArea@4.7.0 | 只对 area-config.multiple 有效，对相同列数的跨行选取多区域进行复制粘贴 |
| clip-config.isAcrossColumn | boolean | false |  | ExtendCellArea@4.7.0 | 只对 area-config.multiple 有效，对相同行数的跨列选取多区域进行复制粘贴 |
| clip-config.isFillPaste | boolean | false |  | ExtendCellArea@4.0.0 | 是否填充粘贴，如果启用了，当被选取的粘贴单元格与粘贴单元格的行与列数量不匹配时，会将内容强制粘贴所选的单元格 |
| clip-config.isRowIncrement | boolean | false |  | ExtendCellArea@4.0.0 | 是否启用行自增，当粘贴的行数超出表格时自动插入新行 |
| clip-config.isColumnIncrement | boolean | false |  | ExtendCellArea@4.0.0 | 是否启用列自增，当粘贴的列数超出表格时自动插入新列（需要注意自增的列自字段是否定义，否则将无法响应） |
| clip-config.includeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于指定哪些列允许被复制粘贴 |
| clip-config.excludeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于排除指定列允许不允许被复制粘贴 |
| clip-config.copyToLabel | boolean | false |  | ExtendCellArea@4.8.3 | 已废弃，请使用 isCopyToContent |
| clip-config.isCopyToContent | boolean | false |  | ExtendCellArea@4.10.0 | 用于 isCopy，当复制单元格时，是否为对应格式化后的值 |
| clip-config.isTrimCopyContent | boolean | false |  | ExtendCellArea@4.10.0 | 已废弃，请使用 clip-config.trailingNewline |
| clip-config.trailingNewline | boolean | true |  | ExtendCellArea@4.13.2 | 用于 isCopy，是否给复制到剪贴板的文本的末尾带一个换行符 |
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
| fnr-config | any | 继承 setConfig.table.fnrConfig |  | ExtendCellArea@4.0.0 | 查找/替换配置项 |
| fnr-config.isFind | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用查找功能 |
| fnr-config.findMethod | ({ cellValue, row, column, isWhole, isRE, isSensitive, findValue, findRE }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格查找方法 |
| fnr-config.beforeFindMethod | ({ isAll, findValue }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格查找之前的方法，可以通过返回 false 阻止查找行为 |
| fnr-config.afterFindMethod | ({ isAll, findValue, result }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格查找之后的方法 |
| fnr-config.isReplace | boolean | true |  | ExtendCellArea@4.0.0 | 是否启用替换功能 |
| fnr-config.replaceMethod | ({ row, column, replaceValue }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格替换方法 |
| fnr-config.beforeReplaceMethod | ({ isAll, findValue, replaceValue }) => boolean |  |  | ExtendCellArea@4.0.0 | 自定义单元格替换之前的方法，可以通过返回 false 阻止替换行为 |
| fnr-config.afterReplaceMethod | ({ isAll, findValue, replaceValue, result }) => void |  |  | ExtendCellArea@4.0.0 | 自定义单元格替换之后的方法 |
| fnr-config.matchOptions |  |  |  | ExtendCellArea@4.5.5 | 匹配选项配置 |
| fnr-config.matchOptions.isRE | boolean | true |  | ExtendCellArea@4.5.5 | 是否启用正则表达式 |
| fnr-config.matchOptions.isWhole | boolean | true |  | ExtendCellArea@4.5.5 | 是否启用全词匹配 |
| fnr-config.matchOptions.isSensitive | boolean | true |  | ExtendCellArea@4.5.5 | 是否启用区分大小写 |
| fnr-config.listOptions |  |  |  | ExtendCellArea@4.5.5 | 列表配置项 |
| fnr-config.listOptions.formatCellValue | ({ cellValue, item }) => string | true |  | ExtendCellArea@4.5.5 | 格式化列表的显示值 |
| fnr-config.modalOptions |  |  |  | ExtendCellArea@4.5.5 | 弹窗配置项 |
| fnr-config.modalOptions.title | string |  |  | ExtendCellArea@4.5.5 | 窗口类型 |
| fnr-config.modalOptions.width | number \| string | 540 |  | ExtendCellArea@4.5.5 | 窗口的宽度 |
| fnr-config.modalOptions.minWidth | number \| string | 540 |  | ExtendCellArea@4.5.5 | 窗口的最小宽度 |
| fnr-config.modalOptions.height | number \| string | 400 |  | ExtendCellArea@4.5.5 | 窗口的高度 |
| fnr-config.modalOptions.minHeight | number \| string | 400 |  | ExtendCellArea@4.5.5 | 窗口的最小高度 |
| fnr-config.modalOptions.className | string |  |  | ExtendCellArea@4.5.5 | 给窗口附加 className |
| fnr-config.modalOptions.showZoom | boolean | true |  | ExtendCellArea@4.5.5 | 不建议使用，被 show-maximize 和 show-minimize 替换 |
| fnr-config.modalOptions.showMaximize | boolean | true |  | ExtendCellArea@4.5.5 | 是否显示最大化按钮 |
| fnr-config.modalOptions.showMinimize | boolean | true |  | ExtendCellArea@4.5.5 | 是否显示最小化按钮 |
| fnr-config.modalOptions.mask | boolean | true |  | ExtendCellArea@4.5.5 | 是否显示遮罩层 |
| fnr-config.modalOptions.lockView | boolean | true |  | ExtendCellArea@4.5.5 | 是否锁住页面，不允许窗口之外的任何操作 |
| fnr-config.modalOptions.resize | boolean | true |  | ExtendCellArea@4.5.5 | 是否允许窗口边缘拖动调整窗口大小 |
| fnr-config.modalOptions.maskClosable | boolean | false |  | ExtendCellArea@4.5.5 | 是否允许点击遮罩层关闭窗口 |
| fnr-config.modalOptions.escClosable | boolean | true |  | ExtendCellArea@4.5.5 | 是否允许按 Esc 键关闭窗口 |
| mouse-config | any | 继承 setConfig.table.mouseConfig |  |  | 鼠标配置项 |
| mouse-config.enabled | boolean | false |  | 4.23.0 | 是否启用 |
| mouse-config.selected | boolean | false |  |  | 开启单元格选中功能（只对 edit-config.mode=cell 有效） |
| mouse-config.area | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，则开启鼠标左键单元格区域选取功能，非连续的区域，同时按住 鼠标左键 + Ctrl 键，用鼠标逐一选取 |
| mouse-config.extension | boolean | true |  | ExtendCellArea@4.0.0 | 只对 area 启用后有效，是否开启区域扩展选取功能，开启后可以通过鼠标左键按住区域内右下角扩展按钮，将区域横向或纵向扩大（支持扩大区域并复制值） |
| area-config | any | 继承 setConfig.table.areaConfig |  | ExtendCellArea@4.0.0 | 区域选取配置项 |
| area-config.enabled | boolean | false |  | ExtendCellArea@4.14.0 | 是否启用 |
| area-config.showColumnStatus | boolean | false |  | ExtendCellArea@4.0.0 | 显示列选取状态 |
| area-config.showRowStatus | boolean | false |  | ExtendCellArea@4.0.0 | 显示行选取状态 |
| area-config.multiple | boolean | false |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 启用后有效，启用多区域选取功能 |
| area-config.overlapMode | string | subtract | subtract,stack | ExtendCellArea@4.15.1 | 只对 multiple 启用后有效，多区域选取模式（stack 叠加模式，subtract 扣除模式） |
| area-config.includeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于指定哪些列允许被选取 |
| area-config.excludeFields | string[] |  |  | ExtendCellArea@4.0.0 | 用于排除指定列允许不允许被选取 |
| area-config.selectedMethod | ({ row, column}) => boolean |  |  | ExtendCellArea@4.0.0 | 与 includeFields、excludeFields 行为一致，用于控制指定区域范围内的单元格是否被允许被选取 |
| area-config.selectCellByHeader | boolean | true |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 启用后有效，点击列头是否选取当前列的所有单元格 |
| area-config.selectCellToRow | boolean | false |  | ExtendCellArea@4.0.0 | 点击单元格后自动选取当前行的单元格;如果为 true，当选中第一列时联动选择当前行的单元格 |
| area-config.isFillByCopy | boolean | false |  | ExtendCellArea@4.11.1 | 只对 mouse-config.area 启用后有效，将被选取区域的值复制到扩展区域中（同时按住 shift 键可取消值复制功能） |
| area-config.extendByCopy | boolean | false |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 启用后有效，将被选取区域的值进行填充 |
| area-config.extendByCalc | boolean | false |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 启用后有效，将被选取区域的值进行填充，如果是数字会自动识别数字规则进行计算（同时按住 ctrl 键可取消值自动识别数字功能） |
| area-config.extendByDblclickCopy | boolean | false |  | ExtendCellArea@4.15.1 | 只对 mouse-config.extension 启用后有效，双击填充柄后自动根据两侧相邻列中连续数据最长的那一列得数据为基准进行向下填充 |
| area-config.extendByDblclickCalc | boolean | false |  | ExtendCellArea@4.15.1 | 只对 mouse-config.extension 启用后有效，双击填充柄后自动根据两侧相邻列中连续数据最长的那一列得数据为基准进行向下填充，如果是数字会自动识别数字规则进行计算 |
| area-config.extendCalcMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => any[][] |  |  | ExtendCellArea@4.0.0 | 只对 extendByCalc 启用后有效，重写单元格扩展区域计算值的方法 |
| area-config.extendSetMethod | ({ cellValue, row, column, rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@4.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，重写单元格扩展区域赋值的方法 |
| area-config.extendDirection | object |  |  | ExtendCellArea@4.2.2 | 只对 mouse-config.extension 启用后有效，扩展区域的方向控制 |
| area-config.extendDirection.top | boolean | true |  | ExtendCellArea@4.2.2 | 是否允许向上扩展 |
| area-config.extendDirection.bottom | boolean | true |  | ExtendCellArea@4.2.2 | 是否允许向下扩展 |
| area-config.extendDirection.left | boolean | true |  | ExtendCellArea@4.2.2 | 是否允许向左扩展 |
| area-config.extendDirection.right | boolean | true |  | ExtendCellArea@4.2.2 | 是否允许向右扩展 |
| area-config.autoClear | boolean | true |  | 4.6.11 | 当点击表格之外，是否自动清除单元格的选取状态 |
| area-config.beforeExtendMethod | ({ rows, cols }) => boolean |  |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之前的方法，可以通过返回 false 阻止扩展行为 |
| area-config.afterExtendMethod | ({ rows, cols, targetRows, targetCols }) => boolean |  |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之后的方法 |
| area-config.beforeExtendSetMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => boolean |  |  | ExtendCellArea@4.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之前的方法，可以通过返回 false 阻止扩展区域赋值行为 |
| area-config.afterExtendSetMethod | (params: { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@4.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之后的方法 |
| area-config.showActionMsg | boolean | true |  | ExtendCellArea@4.8.0 | 是否显示区域选取操作提示消息 |
| area-config.customModalMsg | (params: { type, message, status }) => void |  |  | ExtendCellArea@4.8.0 | 自定义区域选取的所有操作提示消息 |
| keyboard-config | any | 继承 setConfig.table.keyboardConfig |  |  | 按键配置项 |
| keyboard-config.enabled | boolean | false |  | 4.23.0 | 是否启用 |
| keyboard-config.isAll | boolean | true |  | ExtendCellArea@4.5.8 | 开启快捷键全选功能 |
| keyboard-config.isArrow | boolean | false |  |  | 开启方向键功能 |
| keyboard-config.isEsc | boolean | true |  | 4.1.7 | 开启Esc键关闭编辑功能 |
| keyboard-config.isDel | boolean | false |  |  | 开启删除键功能，用于 edit-config.mode 和 column.editRender 编辑模式 |
| keyboard-config.isBack | boolean | false |  | 4.7.31 | 是否启用 Backspace 键功能 |
| keyboard-config.isEnter | boolean | false |  |  | 开启回车键功能 |
| keyboard-config.isTab | boolean | false |  |  | 开启 Tab 键功能 |
| keyboard-config.isShift | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启同时按住方向键以活动区域为起始，向指定方向延伸单元格区域 |
| keyboard-config.isEdit | boolean | false |  |  | 开启任意键进入编辑（功能键除外），用于 edit-config.mode 和 column.editRender 编辑模式 |
| keyboard-config.isMerge | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启合并和取消合并功能 |
| keyboard-config.isClip | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启复制、剪贴、粘贴功能 |
| keyboard-config.isFNR | boolean | false |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，开启查找和替换功能 |
| keyboard-config.isChecked | boolean | false |  |  | 如果功能被支持，用于 column.type=checkbox,radio，开启空格键切换复选框或单选框状态功能 |
| keyboard-config.arrowCursorLock | boolean | false |  | ExtendCellArea@4.0.0 | 用于 mouse-config.area 与 edit-config.mode=cell，方向键光标锁，开启后处于非聚焦式编辑状态，将支持在编辑状态中通过方向键切换单元格。（切换为聚焦编辑状态，可以按 F2 键或者鼠标左键点击输入框，就可以用方向键左右移动输入框的光标） |
| keyboard-config.enterToTab | boolean | false |  |  | 是否将回车键行为改成 Tab 键行为 |
| keyboard-config.editMode | string | coverage | coverage, insert | 4.9.15 | 只有 isEdit 有效，编辑模式，支持覆盖式和末端插入式编辑 |
| keyboard-config.isLastEnterAppendRow | boolean | false |  | 4.9.15 | 当活动单元格在最后一行时，按回车键自动在尾部追加一行 |
| keyboard-config.beforeEnterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 4.9.15 | 只对 isEnter=true 有效，用于 mouse-config.selected 或 mouse-config.area 按键操作时回车键执行之前的方法，返回 false 可以阻止默认行为 |
| keyboard-config.enterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 4.9.15 | 只对 isEnter=true 有效，用于 mouse-config.selected 或 mouse-config.area 按键操作时重写回车键的方法 |
| keyboard-config.isLastTabAppendRow | boolean | false |  | 4.18.0 | 当在最后一行的最后一列按下Tab键时，自动插入新行 |
| keyboard-config.beforeTabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 4.18.0 | 只对 isTab=true 有效，用于Tab键执行之前的方法，返回 false 可以阻止默认行为 |
| keyboard-config.tabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 4.18.0 | 只对 isTab=true 有效，用于重写Tab键的方法 |
| keyboard-config.delMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于删除键清空单元格内容方法 |
| keyboard-config.backMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于重写回退键清空单元格内容并激活为编辑状态方法 |
| keyboard-config.editMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isEdit=true 有效，用于重写编辑单元格方法 |
| keyboard-config.isUndoRedo | boolean | false |  | 4.19.0 | 是否开启撤销/重做功能 |
| edit-config | any | 继承 setConfig.table.editConfig |  |  | 可编辑配置项 |
| edit-config.trigger | string | click | manual（手动触发方式，只能用于 mode=row）,click（点击触发编辑）,dblclick（双击触发编辑） |  | 触发方式 |
| edit-config.enabled | boolean | true |  | 4.0.17 | 是否启用 |
| edit-config.mode | string | cell | cell（单元格编辑模式）,row（行编辑模式） |  | 编辑模式 |
| edit-config.showIcon | boolean | true |  |  | 是否显示列头编辑图标 |
| edit-config.showStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增与修改状态 |
| edit-config.showUpdateStatus | boolean | false |  | 4.0.1 | 只对 keep-source 开启有效，是否显示单元格修改状态 |
| edit-config.showInsertStatus | boolean | false |  | 4.0.1 | 只对 keep-source 开启有效，是否显示单元格新增状态 |
| edit-config.showAsterisk | boolean | true |  |  | 是否显示必填字段的红色星号 |
| edit-config.autoFocus | boolean | true |  | 4.7.83 | 当单元格被激活为编辑状态时自动聚焦 |
| edit-config.autoPos | boolean | true |  | 4.7.83 | 当单元格被激活为编辑状态时自动定位 |
| edit-config.autoClear | boolean | true |  |  | 当点击表格之外或者非编辑列之后，是否自动清除单元格的激活状态 |
| edit-config.activeMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 已废弃，请使用 beforeEditMethod |
| edit-config.beforeEditMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  | 4.2.5 | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑，不支持异步，支持按键编辑功能 |
| edit-config.beforeEditAsyncMethod | ({ row, rowIndex, column, columnIndex }) => boolean \| Promise<boolean> |  |  | 4.23.18 | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑，支持异步，不支持按键编辑功能 |
| edit-config.afterEditMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  | 4.6.0 | 自定义激活编辑之后逻辑（激活编辑是单元格转为编辑状态之后，并不是指编辑完成） |
| edit-config.isReuseKeep | boolean | true |  | 4.21.0 | 启用可复用渲染模式，对于全键盘方式编辑单元格时对中文输入法兼容性较好 |
| edit-config.cache | boolean | true |  | 3.23.0 | 是否启用缓存，启用后渲染性能的大幅提升，数据越大提升越好 |
| edit-config.icon | string \| (({}) => JSX) |  |  |  | 自定义可编辑列的状态图标 |
| edit-dirty-config | VxeTablePropTypes.EditDirtyConfig |  |  | 4.20.0 | 数据状态监听配置项 |
| edit-dirty-config.extraFields | string[] |  |  | 4.19.14 | 监听数据额外的列的字段，如果同时指定 includeFields 则会被覆盖 |
| edit-dirty-config.includeFields | string[] |  |  |  | 监听数据指定列的字段 |
| edit-dirty-config.excludeFields | string[] |  |  |  | 排除监听数据指定列的字段 |
| valid-config | any |  |  |  | 校验配置项 |
| valid-config.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的单元格 |
| valid-config.autoClear | boolean | true |  | 4.5.0 | 当点击表格之外或者其他列之后，是否自动清除单元格的校验消息 |
| valid-config.showMessage | bolean | true |  |  | 已废弃，被 showErrorMessage 替换 |
| valid-config.showErrorMessage | bolean | true |  | 4.18.0 | 是否显示错误提示内容 |
| valid-config.showErrorBackground | bolean | false |  | 4.18.0 | 是否显示错误单元格背景色 |
| valid-config.msgMode | string | single | single（单个提示），full（全量提示） | 4.5.0 | 校验消息提示方式 |
| valid-config.theme | string | bright | simple（简化样式），bright（高亮样式） | 4.8.6 | 主题色，支持普通样式和高亮样式 |
| valid-config.maxWidth | string \| number | 320 |  |  | 校验提示框的最大宽度 |
| valid-config.className | string \| ((params) => {}) |  |  | 4.5.20 | 给校验提示框附加 class |
| edit-rules | { [field: string]: VxeTableDefines.ValidatorRule[] } |  |  |  | 校验规则配置项 |
| edit-rules.field | string |  |  | 4.18.0 | 指定字段，但需要进行多字段复杂校验时可能会用到 |
| edit-rules.required | boolean | false |  |  | 是否必填 |
| edit-rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| edit-rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| edit-rules.type | string | string | number, string, array |  | 数据校验的类型 |
| edit-rules.pattern | RegExp \| string |  |  |  | 正则校验 |
| edit-rules.validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| edit-rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |
| edit-rules.trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） |
| edit-rules.maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| empty-text | string |  |  |  | 空数据时显示的内容 |
| empty-render | any | 继承 setConfig.table.emptyRender |  |  | 空内容渲染配置项，empty-render 的优先级大于 empty-text |
| empty-render.name | string |  |  |  | 渲染器名称 |
| undo-redo-history-config | any | 继承 setConfig.table.undoRedoHistoryConfig |  | 4.19.0 | 撤销/恢重做历史配置项 |
| undo-redo-history-config.stackSize | number | 50 |  |  | 栈的最大步数，最多保留多少步‌撤销/重做操作 |
| loading-config | any | 继承 setConfig.table.loadingConfig |  | 4.3.0 | 加载中配置项 |
| loading-config.icon | string |  |  |  | 显示图标 |
| loading-config.text | string |  |  |  | 显示文字 |
| custom-config | any | 继承 setConfig.table.customConfig |  |  | 个性化信息配置项 |
| custom-config.enabled | boolean |  |  | 4.9.16 | 是否启用 |
| custom-config.storage | boolean |  |  |  | 是否启用 localStorage 本地保存，会将列操作状态保留在本地（需要有 id） |
| custom-config.storeDriver | string |  | indexedDB,localStorage | 4.23.12 | 只对 storage 有效，本地保存支持 indexedDB 和 localStorage，如果设置为 indexedDB，当运行环境不支持 indexedDB 时会自动降为 localStorage 模式 |
| custom-config.storeOptions | any |  |  | 4.13.40 | 只对 storage 有效，缓存项的配置 |
| custom-config.storeOptions.visible | boolean | true |  |  | 保存列可视状态 |
| custom-config.storeOptions.resizable | boolean | true |  |  | 保存列宽调整状态 |
| custom-config.storeOptions.sort | boolean | true |  |  | 保存列顺序状态 |
| custom-config.storeOptions.fixed | boolean | true |  |  | 保存列冻结状态 |
| custom-config.storeOptions.align | boolean | true |  | 4.19.23 | 保存列对齐方式 |
| custom-config.storeOptions.headerAlign | boolean | 默认继承 align |  | 4.19.23 | 保存表头列对齐方式 |
| custom-config.storeOptions.footerAlign | boolean | 默认继承 align |  | 4.19.23 | 保存表尾列对齐方式 |
| custom-config.storeOptions.aggGroup | boolean | false |  | ExtendPivotTable@4.0.0 | 保存列的聚合分组状态 |
| custom-config.storeOptions.aggFunc | boolean | false |  | ExtendPivotTable@4.0.0 | 保存列聚合函数状态 |
| custom-config.mode | string | default | default,modal,drawer | 4.7.43 | 操作模式，simple简化模式；popup 弹窗模式（只对 trigger=click 有效） |
| custom-config.trigger | string | click | manual,click,hover | 4.6.0 | 触发方式 |
| custom-config.immediate | boolean | false |  | 4.6.0 | 是否实时同步操作 |
| custom-config.showFooter | boolean | true |  | 4.6.0 | 是否显示底部操作按钮 |
| custom-config.icon | string |  |  | 4.6.0 | 自定义图标 |
| custom-config.showSortDragButton | boolean | true |  | 4.19.0 | 是否显示排序拖拽按钮 |
| custom-config.showSortMoveButton | boolean | false |  | 4.19.0 | 是否显示上移/下移排序按钮 |
| custom-config.showSortPutButton | boolean | false |  | 4.19.0 | 是否显示置顶/置尾排序按钮 |
| custom-config.allowVisible | boolean | true |  | 4.7.7 | 是否允许个性化列显示与隐藏 |
| custom-config.allowFixed | boolean | true |  | 4.6.0 | 是否允许自定义冻结列 |
| custom-config.allowSort | boolean | true |  | 4.7.5 | 是否允许自定义排序 |
| custom-config.allowResizable | boolean | true |  | 4.7.7 | 是否允许自定义调整列宽 |
| custom-config.allowAlign | boolean | true |  | 4.19.23 | 是否允许自定义列对齐方式 |
| custom-config.allowHeaderAlign | boolean | false |  | 4.19.23 | 是否允许自定义表头列对齐方式 |
| custom-config.allowFooterAlign | boolean | false |  | 4.19.23 | 是否允许自定义表尾列对齐方式 |
| custom-config.allowGroup | boolean | false |  | ExtendPivotTable@4.0.0 | 允许自定义聚合分组配置 |
| custom-config.allowValues | boolean | false |  | ExtendPivotTable@4.0.0 | 允许自定义聚合函数配置 |
| custom-config.autoAggGroupValues | boolean | false |  | ExtendPivotTable@4.0.0 | 当拖拽数据分组或聚合列时，自动更新列可视状态 |
| custom-config.restoreStore | (params: {id, type, storeData}) => Promise<storeData> |  |  | 4.7.11 | 只对 storage 有效，用于重写默认的恢复自定义配置逻辑，比如需要将服务器保持的个性化信息恢复到本地时可能会用到 |
| custom-config.updateStore | (params: {id, type, storeData}) => Promise<any> |  |  | 4.7.7 | 只对 storage 有效，重写默认的保存方法，比如需要将个性化列信息保持到服务器时可能会用到 |
| custom-config.placement | string | topRight | left, right, topLeft, topRight, bottomLeft, bottomRight | 4.7.7 | 设置自定义弹窗面板的位置 |
| custom-config.confirmButtonText | string | 确定 |  | 4.6.0 | 确定按钮的文本内容 |
| custom-config.resetButtonText | string | 重置 |  | 4.6.0 | 重置按钮的文本内容 |
| custom-config.checkMethod | ({ column }) => boolean |  |  |  | 个性化列是否允许选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| custom-config.visibleMethod | ({ column }) => boolean |  |  | 4.6.1 | 个性化列是否的方法，该方法的返回值用来决定这一列是否显示 |
| custom-config.popupOptions |  |  |  | 4.18.0 | 默认模式配置项 |
| custom-config.popupOptions.transfer | boolean | false |  | 4.18.11 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| custom-config.popupOptions.mode | string | auto | auto,inside,outside |  | 弹出层展示模式，支持auto(自适应表格高度)、inside(最大为表格高度)、outside（允许超过表格高度显示） |
| custom-config.popupOptions.minWidth | number \| string |  |  | 4.19.23 | 最小宽度 |
| custom-config.popupOptions.maxWidth | number \| string |  |  | 4.19.23 | 最大宽度 |
| custom-config.popupOptions.maxHeight | number \| string |  |  |  | 最大高度 |
| custom-config.modalOptions | object |  |  | 4.7.11 | 只对 mode=popup 有效，设置弹窗的参数 |
| custom-config.modalOptions.title | string |  |  |  | 标题 |
| custom-config.modalOptions.width | number \| string | 50% |  |  | 宽度 |
| custom-config.modalOptions.minWidth | number \| string |  |  |  | 最小宽度 |
| custom-config.modalOptions.height | number \| string | 50% |  |  | 高度 |
| custom-config.modalOptions.minHeight | number \| string |  |  |  | 最小高度 |
| custom-config.modalOptions.className | string |  |  |  | 给弹窗添加 class |
| custom-config.modalOptions.showZoom | boolean | true |  |  | 不建议使用，被 show-maximize 和 show-minimize 替换 |
| custom-config.modalOptions.showMaximize | boolean | true |  | 4.0.47 | 是否显示最大化按钮 |
| custom-config.modalOptions.showMinimize | boolean | true |  | 4.0.47 | 是否显示最小化按钮 |
| custom-config.modalOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| custom-config.modalOptions.lockView | boolean | true |  |  | 是否锁住页面，不允许窗口之外的任何操作 |
| custom-config.modalOptions.resize | boolean | true |  |  | 是否允许窗口边缘拖动调整窗口大小 |
| custom-config.modalOptions.maskClosable | boolean | false |  |  | 是否允许点击遮罩层关闭窗口 |
| custom-config.modalOptions.escClosable | boolean | true |  |  | 是否允许按 Esc 键关闭窗口 |
| custom-config.modalOptions.transfer | boolean | false |  | 4.19.23 | 是否将弹框容器插入于 body 内 |
| custom-config.drawerOptions | object |  |  | 4.7.11 | 抽屉配置项 |
| custom-config.drawerOptions.title | string |  |  |  | 抽屉标题 |
| custom-config.drawerOptions.width | number \| string | 50% |  |  | 抽屉的宽度 |
| custom-config.drawerOptions.height | number \| string | 50% |  |  | 抽屉的高度 |
| custom-config.drawerOptions.className | string |  |  |  | 设置抽屉的 className |
| custom-config.drawerOptions.mask | boolean | true |  | 4.9.18 | 是否显示遮罩层 |
| custom-config.drawerOptions.lockView | boolean | true |  | 4.9.18 | 是否锁住页面，不允许抽屉之外的任何操作 |
| custom-config.drawerOptions.resize | boolean | true |  | 4.9.18 | 是否允许调整抽屉大小 |
| custom-config.drawerOptions.maskClosable | boolean | false |  | 4.9.18 | 是否允许点击遮罩层关闭窗口 |
| custom-config.drawerOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭窗口 |
| custom-config.drawerOptions.transfer | boolean | false |  | 4.19.23 | 是否将弹框容器插入于 body 内 |
| custom-config.slots |  |  |  | 4.8.5 | 自定义面板插槽 |
| custom-config.slots.top |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  | 自定义顶部插槽 |
| custom-config.slots.bottom |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  | 自定义底部插槽 |
| custom-config.slots.header |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  | 自定义头部插槽 |
| custom-config.slots.footer |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  | 自定义尾部插槽 |
| custom-config.slots.default |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  | 自定义面板默认插槽 |
| scroll-x | any | 继承 setConfig.table.scrollX |  |  | 已废弃，请使用 virtual-x-config |
| scroll-x.enabled | boolean | false |  |  | 是否启用 |
| scroll-x.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| scroll-x.oSize | number | 0 |  |  | 指定每次渲染的数据额外数据，额外数据越大渲染次数就越少，但每次渲染耗时就越久（对于低性能浏览器可以设置大一点，减低渲染次数） |
| scroll-x.immediate | boolean | false |  | 4.9.6 | 是否开启强制实时渲染，默认是自动优化 |
| scroll-x.scrollToLeftOnChange | boolean | false |  | 4.2.6 | 当数据源被更改时，自动将横向滚动条滚动到左侧 |
| scroll-x.threshold | number | 1 |  | 4.8.10 | 滚动到边界触发的阈值会触发 scroll-boundary 事 |
| scroll-y | any | 继承 setConfig.table.scrollY |  |  | 已废弃，请使用 virtual-y-config |
| scroll-y.enabled | boolean | false |  |  | 是否启用 |
| scroll-y.mode | string | default | default,scroll,wheel | 4.0.9 | 滚动模式，会在受支持的场景中使用该模式 |
| scroll-y.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false（注：启用纵向虚拟滚动之后将不能支持动态行高） |
| scroll-y.oSize | number | 0 |  |  | 指定每次渲染的数据额外数据，额外数据越大渲染次数就越少，但每次渲染耗时就越久（对于低性能浏览器可以设置大一点，减低渲染次数） |
| scroll-y.immediate | boolean | false |  | 4.9.6 | 是否开启强制实时渲染，默认是自动优化 |
| scroll-y.scrollToTopOnChange | boolean | false |  | 4.2.6 | 当数据源被更改时，自动将纵向滚动条滚动到顶部 |
| scroll-y.threshold | number | 1 |  | 4.8.10 | 设置纵向滚动条触发边界的阈值，当滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| virtual-x-config | any | 继承 setConfig.table.virtualXConfig |  | 4.10.6 | 横向虚拟滚动配置项 |
| virtual-x-config.enabled | boolean | false |  |  | 是否启用 |
| virtual-x-config.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false，支持全局设置 |
| virtual-x-config.oSize | number | 0 |  |  | 指定每次渲染更多的数据，值越大渲染耗时就越久 |
| virtual-x-config.immediate | boolean | false |  |  | 启用实时渲染 |
| virtual-x-config.scrollToLeftOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到左侧 |
| virtual-x-config.threshold | number | 1 |  |  | 指定滚动到边界距离的阈值，当滚动位置达到时会触发 scroll-boundary 事件 |
| virtual-y-config | any | 继承 setConfig.table.virtualYConfig |  | 4.10.6 | 纵向虚拟滚动配置项 |
| virtual-y-config.enabled | boolean | false |  |  | 是否启用 |
| virtual-y-config.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false，支持全局设置 |
| virtual-y-config.oSize | number | 0 |  |  | 指定每次渲染更多的数据，值越大渲染耗时就越久 |
| virtual-y-config.immediate | boolean | false |  |  | 启用实时渲染 |
| virtual-y-config.scrollToTopOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到顶部 |
| virtual-y-config.threshold | number | 1 |  |  | 滚指定滚动到边界距离的阈值，当滚动位置达到时会触发 scroll-boundary 事件 |
| virtual-y-config.mode | string | default | default,scroll,wheel | 4.6.6 | 滚动模式，会在受支持的场景中使用该模式 |
| use-scrollbar | boolean | false |  | 4.23.0 | 是否使用虚拟滚动条 |
| scrollbar-config | any | 继承 setConfig.table.scrollbarConfig |  | 4.10.6 | 滚动条配置项 |
| scrollbar-config.width | number |  |  |  | 滚动条宽度 |
| scrollbar-config.height | number |  |  |  | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 4.23.0 |  |
| scrollbar-config.autoHide | boolean | false |  | 4.23.0 | 是否自动隐藏 |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.23.1 | 是否悬浮叠加滚动条，默认细线，鼠标悬浮上去滑块变宽 |
| scrollbar-config.visible | boolean | true |  | 4.23.0 | 是否显示 |
| scrollbar-config.overscrollBehavior | string |  | contain,none | 4.17.0 | 滚动时过度效果；contain‌：限制滚动事件传播，仅当前元素响应边界事件；‌none‌：完全禁用滚动惯性及事件传播 |
| scrollbar-config.x | number |  |  |  | 横向滚动条 |
| scrollbar-config.x.position | string | bottom | top,bottom |  | 滚动条显示位置 |
| scrollbar-config.x.visible | boolean | true |  | 4.16.1 | 滚动条显示方式 |
| scrollbar-config.x.overscrollBehavior | string |  | contain,none | 4.17.0 | 横向滚动条，滚动时过度效果；contain‌：限制滚动事件传播，仅当前元素响应边界事件；‌none‌：完全禁用滚动惯性及事件传播 |
| scrollbar-config.xConfig | number |  |  |  | 横向滚动条 |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.position | string | bottom | top,bottom |  | 滚动条显示位置 |
| scrollbar-config.xConfig.visible | boolean | true |  | 4.16.1 |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  | 4.23.0 |  |
| scrollbar-config.y | number | bottom | top,bottom |  | 纵向滚动条 |
| scrollbar-config.y.position | string | right | left,right |  | 滚动条显示位置 |
| scrollbar-config.y.visible | boolean | true |  | 4.16.1 | 滚动条显示方式 |
| scrollbar-config.y.overscrollBehavior | string |  | contain,none | 4.17.0 | 纵向滚动条，滚动时过度效果；contain‌：限制滚动事件传播，仅当前元素响应边界事件；‌none‌：完全禁用滚动惯性及事件传播 |
| scrollbar-config.yConfig | number | bottom | top,bottom |  | 纵向滚动条 |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.position | string | right | left,right |  | 滚动条显示位置 |
| scrollbar-config.yConfig.visible | boolean | true |  | 4.16.1 |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  | 4.23.0 |  |
| renderer-config | VxeTablePropTypes.RendererConfig |  |  | 4.22.0 | 渲染器配置项 |
| params | any |  |  |  | 自定义参数（可以用来存放一些自定义的数据） |

### vxe-table Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| empty |  | {} |  |  | 自定义空数据时显示模板 |
| loading |  | {} |  | 4.3.7 | 自定义加载中模板 |
| row-drag-icon |  | { row } |  | 4.10.4 | 自定义行拖拽按钮插槽模板 |
| row-drag-tip |  | { row } |  | 4.24.7 | 自定义行拖拽提示插槽模板 |
| column-drag-icon |  | { column } |  | 4.10.4 | 自定义列拖拽按钮插槽模板 |
| column-drag-tip |  | { column } |  | 4.24.7 | 自定义列拖拽提示插槽模板 |
| header-tooltip |  | { column, tooltipContent } |  | 4.16.8 | 用于 show-header-overflow=tooltip，自定义表头单元格提示内容模板 |
| tooltip |  | { row, column, tooltipContent } |  | 4.16.8 | 用于 show-overflow=tooltip，自定义单元格提示内容模板 |
| footer-tooltip |  | { row, column, tooltipContent } |  | 4.16.8 | 用于 show-footer-overflow=tooltip，自定义表尾单元格提示内容模板 |

### vxe-table Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| ready |  | { $event } |  | 4.17.29 | 表格准备就绪事件 |
| init-rendered |  | { visibleColumn, visibleData, $event } |  | 4.17.29 | 当表格渲染数据完成时会触发该事件（首次有效） |
| data-rendered |  | { isReload, visibleColumn, visibleData, $event } |  | 4.17.29 | 当表格渲染数据完成时会触发该事件（非首次有效） |
| columns-change |  | { visibleColumn, visibleColgroups, $event } |  | 4.16.2 | 当列被加载时会触发该事件（当需要重新计算合并规则、处理列权限等场景可能会用到） |
| data-change |  | { visibleData, visibleColumn, $event } |  | 4.16.2 | 当数据被加载时会触发该事件（当需要重新计算表尾数据等场景可能会用到） |
| footer-data-change |  | { footerData, visibleColumn, $event } |  | 4.16.2 | 当表尾数据被加载时会触发该事件 |
| context-menu |  | { $event } |  | 4.18.0 | 当右键单击上下文菜单时 contextmenu 会触发该事件 |
| keydown-start |  | { $event } |  | 4.2.0 | 当表格被激活且键盘被按下开始时会触发的事件 |
| keydown |  | { $event } |  |  | 当表格被激活且键盘被按下时会触发的事件 |
| keydown-end |  | { $event } |  | 4.2.0 | 当表格被激活且键盘被按下结束时会触发的事件 |
| current-change |  | { newValue, oldValue, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 已废弃，请使用 current-row-change |
| current-row-change |  | { newValue, oldValue, row, $event } |  | 4.13.0 | 只对 row-config.isCurrent 有效，当前行选中状态发生变化时触发的事件 |
| current-row-disabled |  | { row, $event } |  | 4.13.0 | 只对 current-row-config.beforeSelectMethod 有效，当前列选中状态发生变化时触发的事件 |
| current-column-change |  | { newValue, oldValue, column, $event } |  | 4.13.0 | 只对 column-config.isCurrent 有效，当手动选中列并且值发生改变时触发的事件 |
| current-column-disabled |  | { column, $event } |  | 4.13.0 | 只对 current-column-config.beforeSelectMethod 有效，当手动选中列并且被禁止选中时触发的事件 |
| radio-change |  | { newValue, oldValue, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 只对 type=radio 有效，当手动勾选并且值发生改变时触发的事件 |
| checkbox-change |  | { checked, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 只对 type=checkbox 有效，当手动勾选并且值发生改变时触发的事件 |
| checkbox-all |  | { checked, $event } |  |  | 只对 type=checkbox 有效，当手动勾选全选时触发的事件 |
| checkbox-range-select |  | { rangeRecords, $event } |  | 4.6.0 | 当同时按住 Shift 键勾选复选框转为范围选择时会触发的事件 |
| checkbox-range-start |  | { $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择开始时会触发的事件 |
| checkbox-range-change |  | { records, reserves, $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择内的行数发生变化时会触发的事件 |
| checkbox-range-end |  | { records, reserves, $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择结束时会触发的事件 |
| cell-click |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, triggerRadio, triggerCheckbox, triggerTreeNode, triggerExpandNode, $event } |  |  | 单元格被点击时会触发该事件 |
| cell-dblclick |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 单元格被双击时会触发该事件 |
| cell-menu |  | { type, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 只对 menu-config 配置时有效，单元格被鼠标右键时触发该事件 |
| cell-mouseenter |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 只对 tooltip-config 配置时有效，当鼠标移动到单元格时会触发该事件 |
| cell-mouseleave |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 只对 tooltip-config 配置时有效，当鼠标移开单元格时会触发该事件 |
| cell-delete-value |  | { row, rowIndex, column, columnIndex, activeArea, cellAreas, $event } |  | 4.6.15 | 只对 keyboard-config.isDel 有效，当按下删除键指定清空单元格值时会触发该事件 |
| header-cell-click |  | { $rowIndex, column, columnIndex, $columnIndex, triggerResizable, triggerSort, triggerFilter, $event } |  |  | 表头单元格被点击时会触发该事件 |
| header-cell-dblclick |  | { $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 表头单元格被双击时会触发该事件 |
| header-cell-menu |  | { type, column, columnIndex, $event } |  |  | 只对 menu-config 配置时有效，表头单元格被鼠标右键时触发该事件 |
| footer-cell-click |  | { items, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 表尾单元格被点击时会触发该事件 |
| footer-cell-dblclick |  | { items, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 表尾单元格被双击时会触发该事件 |
| footer-cell-menu |  | { type, column, columnIndex, $event } |  |  | 只对 menu-config 配置时有效，表尾单元格被鼠标右键时触发该事件 |
| clear-merge |  | { mergeCells, mergeFooterItems, $event } |  | 4.0.18 | 当用户点击取消所有临时合并时会触发该事件 |
| sort-change |  | { column, field, order, sortBy, sortList, $event } |  |  | 当排序条件发生变化时会触发该事件 |
| clear-sort |  | { sortList, $event } |  | 4.0.18 | 当用户点击清除所有排序时会触发该事件 |
| clear-all-sort |  | { cols, sortList, $event } |  | 4.13.27 | 当所有列排序条件都被清除空时会触发该事件 |
| filter-change |  | { column, field, values, datas, filterList, $event } |  |  | 当筛选条件发生变化时会触发该事件 |
| filter-visible |  | { column, field, visible, filterList, $event } |  | 4.1.0 | 当筛选面板被触发时会触发该事件 |
| clear-filter |  | { filterList, $event } |  | 4.0.18 | 当用户点击清除所有筛选条件时会触发该事件 |
| clear-all-filter |  | { cols, filterList, $event } |  | 4.13.27 | 当所有列筛选条件都被清除空时会触发该事件 |
| resizable-change |  | { $rowIndex, column, columnIndex, $columnIndex, $event } |  |  | 已废弃，使用 column-resizable-change |
| column-resizable-change |  | { resizeColumn, resizeWidth, $rowIndex, column, columnIndex, $columnIndex, $event } |  | 4.10.6 | 当列宽拖动发生变化时会触发该事件 |
| row-resizable-change |  | { row, $rowIndex, rowIndex, column, columnIndex, $columnIndex, $event } |  | 4.10.6 | 当行高拖动发生变化时会触发该事件 |
| toggle-row-expand |  | { expanded, column, columnIndex, $columnIndex, $event } |  | 4.13.6 | 当行展开或收起时会触发该事件 |
| toggle-tree-expand |  | { expanded, row, column, columnIndex, $columnIndex, $event } |  |  | 当树节点展开或收起时会触发该事件 |
| menu-click |  | { menu, type, row, rowIndex, column, columnIndex, $event } |  |  | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |
| cell-selected |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  | 只对 mouse-config.selected 配置时有效，单元格被选中时会触发该事件 |
| edit-closed |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  | 只对 edit-config 配置时有效，单元格编辑状态下被关闭时会触发该事件 |
| edit-actived |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  | 已废弃，使用 edit-activated |
| edit-activated |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  | 4.5.17 | 只对 edit-config 配置时有效，单元格被激活编辑时会触发该事件 |
| edit-disabled |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  | 只对 edit-config 配置时有效，当单元格激活时如果是禁用状态时会触发该事件 |
| valid-error |  | { rule, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  | 只对 edit-rules 配置时有效，当数据校验不通过时会触发该事件 |
| scroll |  | { type, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, scrollHeight, scrollWidth, bodyWidth, bodyHeight, isX, isY, $event } |  | 4.8.8 | 表格滚动时会触发该事件 |
| scroll-boundary |  | { type, direction, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, scrollHeight, scrollWidth, bodyWidth, bodyHeight, isX, isY, $event } |  | 4.8.10 | 当滚动条滚动到边界时会触发该事件 |
| custom |  | { type, $event } |  |  | 在个性化列按钮被点击后会触发该事件 |
| custom-open |  | { $event } |  | 4.19.22 | 用于 custom-config，在个性化列面板被打开时会触发该事件 |
| custom-close |  | { $event } |  | 4.19.22 | 用于 custom-config，在个性化列面板被关闭时会触发该事件 |
| custom-cancel |  | { $event } |  | 4.19.22 | 用于 custom-config，在个性化列面板点击取消按钮时会触发该事件 |
| custom-reset |  | { $event } |  | 4.19.22 | 用于 custom-config，在个性化列面板点击重置按钮时会触发该事件 |
| custom-confirm |  | { $event } |  | 4.19.22 | 用于 custom-config，在个性化列面板点击确认按钮时会触发该事件 |
| custom-sort-change |  | { newColumn, oldColumn, dragColumn, dragPos, dragToChild, offsetIndex, $event } |  | 4.17.0 | 用于 custom-config，个性化列面板排序列时会触发该事件 |
| custom-fixed-change |  | { column, fixed, $event } |  | 4.13.45 | 用于 custom-config，个性化列面板中切换列冻结状态时会触发该事件 |
| custom-visible-change |  | { column, checked, $event } |  | 4.13.45 | 用于 custom-config，个性化列面板中切换列可视时会触发该事件 |
| custom-visible-all |  | { checked, $event } |  | 4.13.45 | 用于 custom-config，个性化列面板中切换全部列可视时会触发该事件 |
| custom-align-change |  | { align, $event } |  | 4.19.23 | 用于 custom-config，个性化列面板设置列对齐方式时会触发该事件 |
| custom-header-align-change |  | { headerAlign, $event } |  | 4.19.23 | 用于 custom-config，个性化列面板设置表头列对齐方式时会触发该事件 |
| custom-footer-align-change |  | { footerAlign, $event } |  | 4.19.23 | 用于 custom-config，个性化列面板设置表尾列对齐方式时会触发该事件 |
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
| clear-cell-area-selection |  | { cellAreas, $event } |  | ExtendCellArea@4.0.0 | 当单元格选取区域被清除时会被触发该事件 |
| header-cell-area-selection |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, targetRows, targetCols, $event } |  | ExtendCellArea@4.0.0 | 只对 area-config.selectCellByHeader 配置时有效，点击列头选取当前列的所有单元格时会触发该事件 |
| cell-area-selection-start |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，在单元格区域选取开始时会触发该事件 |
| cell-area-selection-drag |  | { rows, cols, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，在单元格区域选取过程中持续触发该事件 |
| cell-area-selection-end |  | { rows, cols, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，在单元格区域选取结束时会触发该事件 |
| cell-area-selection-invalid |  | { row, column, $event } |  | ExtendCellArea@4.0.0 | 用于 area-config.excludeFields 或 area-config.includeFields 配置是否禁用，鼠标在单元格区域选取被禁用时会触发该事件 |
| cell-area-extension-start |  | { targetRows, targetCols, fixed, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展开始时会触发该事件 |
| cell-area-extension-drag |  | { targetRows, targetCols, rows, cols, fixed, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展过程中持续触发该事件 |
| cell-area-extension-end |  | { targetRows, targetCols, rows, cols, fixed, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展结束时会触发该事件 |
| cell-area-extension-fill |  | { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction, $event } |  | ExtendCellArea@4.7.0 | 只对 mouse-config.extension 配置时有效，在单元格区域扩展完成并填充值时会触发该事件 |
| cell-area-fill-copy |  | { cellAreas, $event } |  | ExtendCellArea@4.11.1 | 只对 mouse-config.isFillByCopy 配置时有效，当把上面的单元格内容填到下面时会触发该事件 |
| cell-area-selection-all-start |  | { $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，当所有单元格被全选开始时会触发该事件 |
| cell-area-selection-all-end |  | { rows, cols, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，当所有单元格被全选结束时会触发该事件 |
| cell-area-selection-fill |  | { rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction, $event } |  | ExtendCellArea@4.9.1 | 只对 area-config.extendByCopy 或 area-config.extendByCalc 配置时有效，当对扩展区域进行数据填充时会触发该事件 |
| cell-area-arrows-start |  | { rows, cols, targetRows, targetCols, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，通过 Shift 键向指定方向移动选取区域开始时会触发该事件 |
| cell-area-arrows-end |  | { rows, cols, targetRows, targetCols, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 配置时有效，通过 Shift 键向指定方向移动选取区域结束时会触发该事件 |
| active-cell-change-start |  | { row, column, activeArea, isTab, isEnter, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 与 keyboard-config.isArrow,isEnter,isTab 配置时有效，通过按键或鼠标切换活动单元格开始时会触发该事件 |
| active-cell-change-end |  | { row, column, activeArea, beforeActiveArea, isTab, isEnter, isLeft, isUp, isRight, isDown, $event } |  | ExtendCellArea@4.0.0 | 只对 mouse-config.area 与 keyboard-config.isArrow,isEnter,isTab 配置时有效，通过按键或鼠标切换活动单元格结束时会触发该事件 |
| row-dragstart |  | { row, column, $event } |  | 4.8.1 | 用于 row-config.drag，当行开始拖拽时会触发改事件 |
| row-dragover |  | { oldRow, targetRow, dragRow, dragPos, $event } |  | 4.8.1 | 用于 row-config.drag，当行拖拽过程中会触发改事件 |
| row-dragend |  | { newRow, oldRow, dragRow, dragPos, dragToChild, offsetIndex, $event } |  | 4.8.1 | 用于 row-config.drag，当行拖拽结束时会触发改事 |
| row-remove-dragend |  | { row, $event } |  | 4.16.1 | 用于 row-drag-config.isCrossTableDrag，当行被跨表拖拽到新表格被移除时会触发改事 |
| row-insert-dragend |  | { newRow, oldRow, dragRow, dragPos, dragToChild, offsetIndex, $event } |  | 4.16.1 | 用于 row-drag-config.isCrossTableDrag，当行被跨表拖拽到新表格插入时会触发改事 |
| column-dragstart |  | { column, $event } |  | 4.9.0,4.10.1 | 用于 column-config.drag，当列开始拖拽时会触发改事件 |
| column-dragover |  | { oldColumn, targetColumn, dragColumn, dragPos, dragToChild, $event } |  | 4.9.0,4.10.1 | 用于 column-config.drag，当列拖拽过程中会触发改事件 |
| column-dragend |  | { newColumn, oldColumn, dragColumn, dragPos, offsetIndex, $event } |  | 4.9.0 | 用于 column-config.drag，当列拖拽结束时会触发改事件 |
| enter-append-row |  | { row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex } |  | 4.9.15 | 只对 isEnter=true 有效，当通过回车自动新增行之后触会发该事件 |
| tab-append-row |  | { row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex } |  | 4.18.0 | 只对 isTab=true 有效，当通过Tab键自动新增行之后触会发该事件 |
| undo |  | {} |  | 4.19.0 | 表格撤销时会触发该事件 |
| redo |  | {} |  | 4.19.0 | 表格重做时会触发该事件 |

### vxe-table Methods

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
| getParams() | any |  |  | 4.7.32 | 用于 params，获取自定义的参数 |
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
| clearFormatterCache() | Promiae<void> |  |  | 4.18.3 | 清除单元格格式化缓存 |
| getHeaderCellLabel(fieldOrColumn) | string | fieldOrColumn?: string \| ColumnInfo |  | 4.19.5 |  |
| updateHeaderCellLabel(fieldOrColumn) | string | fieldOrColumn?: string \| ColumnInfo |  | 4.19.5 |  |
| clearHeaderFormatterCache() | Promiae<void> |  |  | 4.19.5 | 清除表头单元格格式化缓存 |
| getFooterCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  | 4.17.30 | 获取表尾单元格的显示值，支持 footer-formatter（除了插槽之外） |
| updateFooterCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  | 4.18.3 |  |
| clearFooterFormatterCache() | Promiae<void> |  |  | 4.18.3 | 清除表尾单元格格式化缓存 |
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
| getUpdateCells() | Array<{row,field,newValue,oldValue}> |  |  | 4.19.19 | 用于 edit-config，获取已修改的单元格数据 |
| getMergeCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  |  | 获取临时合并的单元格 |
| getMergeHeaderCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  | 4.16.2 | 获取临时合并的表头单元格 |
| getMergeFooterCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  | 4.16.2 | 获取临时合并的表尾单元格 |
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
| getActiveRecord() | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex} | row |  |  | 已废弃，请使用 getEditCell |
| getEditRecord() | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex} | row |  | 4.2.4 | 已废弃，请使用 getEditCell |
| getEditCell() | { row, column } |  |  | 4.13.45 | 用于 edit-config，获取已激活编辑的单元格信息 |
| getSelectedCell() | { row, column } |  |  |  | 用于 mouse-config.selected，获取选中的单元格信息 |
| getCellAreas() | Array<{cols: ColumnConfig[], rows: any[]}> |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，用于获取鼠标选择的所有区域 |
| getActiveCellArea() | {column: ColumnConfig, row: any} |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，用于获取区域中的活动单元格 |
| getRowGroups() | { field }[] |  |  | 4.16.7 | 获取行分组列信息 |
| getRowGroupFields() | string[] |  |  | 4.16.7 | 获取行分组列字段 |
| getAggregateContentByRow(row) | any[] | row: any |  | 4.13.44 |  |
| getAggregateRowChildren(row) | any[] | row: any |  | 4.13.44 |  |
| refreshAggregateCalcValues() | Promise<any> |  |  | 4.17.23 | 用于数据聚合，手动刷新聚合函数计算值 |
| updateCellAreas() |  |  |  | ExtendCellArea@4.0.0 | 如果功能被支持，用于 mouse-config.area，更新已选区域的单元格样式 |
| getCopyCellArea() | VxeTableExtendCellAreaDefines.MouseCellArea[] |  |  | ExtendCellArea@4.7.0 | 用于 mouse-config.area，用于获取标记为复制粘贴的区域 |
| getScroll() | { virtualX, virtualY, scrollTop, scrollLeft } |  |  |  | 获取表格的滚动状态 |
| getScrollData() | { virtualX, virtualY, scrollTop, scrollLeft, scrollbarHeight, scrollbarWidth, scrollHeight, scrollWidth, clientHeight, clientWidth } |  |  | 4.17.1 | 获取表格的滚动元素相关的数据 |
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
| getCustomVisible() | boolean |  |  | 4.15.1 | 用于 custom-config，用于获取个性化列面板显示状态 |
| toggleCustom() | Promise<void> |  |  | 4.13.45 | 用于 custom-config，手动切换个性化列面板打开与关闭 |
| openCustom() | Promise<any> |  |  | 4.6.0 | 用于 custom-config，手动弹出个性化列面板 |
| closeCustom() | Promise<any> |  |  | 4.6.0 | 用于 custom-config，手动关闭个性化列面板 |
| cancelCustom() | Promise<any> |  |  | 4.8.5 | 用于个性化列功能，取消个性化列 |
| saveCustom() | Promise<any> |  |  | 4.8.5 | 用于个性化列功能，保存个性化列 |
| resetCustom(options) | Promise<any> | options: boolean \| object |  | 4.8.5 | 用于 custom-config，重置个性化列操作 支持只重置指定的操作（列可视、列宽、冻结列、列顺序） |
| resetCustom(options).visible | boolean | true |  |  | 是否重置可视列状态 |
| resetCustom(options).resizable | boolean | false |  |  | 是否重置列宽拖动状态 |
| resetCustom(options).fixed | boolean | false |  |  | 是否重置冻结列状态 |
| resetCustom(options).order | boolean | false |  |  | 是否重置排序状态 |
| toggleCustomAllCheckbox() | Promise<any> |  |  | 4.8.5 | 用于个性化列功能，切换全部 |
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
| clearMergeHeaderCells() | Promise<any> |  |  | 4.16.2 | 手动清除临时合并的表头单元格 |
| clearMergeFooterCells() | Promise<any> |  |  | 4.16.2 | 手动清除临时合并的表尾单元格 |
| clearMergeFooterItems() | Promise<any> |  |  |  | 手动清除临时合并的表尾 |
| clearCurrentRow() | Promise<any> |  |  |  | 用于 row-config.isCurrent，手动清空当前高亮的状态 |
| clearCurrentColumn() | Promise<any> |  |  |  | 用于 column-config.isCurrent，手动清空当前高亮的状态 |
| clearRadioRow() | Promise<any> |  |  |  | 用于 type=radio，手动清空用户的选择 |
| clearRadioReserve() | Promise<any> |  |  |  | 用于 radio-config.reserve，手动清空用户保留选中的行数据 |
| clearCheckboxRow() | Promise<any> |  |  |  | 用于 type=checkbox，手动清空用户的选择 |
| clearCheckboxReserve() | Promise<any> |  |  |  | 用于 checkbox-config.reserve，手动清空用户保留选中的行数据 |
| clearPendingRow() | Promise<any> |  |  | 4.7.0 | 手动清空被标记为删除状态数据，还原成正常状态 |
| clearRowGroupExpand() | Promise<any> |  |  | 4.13.6 | 用于行分组，手动清空所有行分组展开状态 |
| clearRowGroups() | Promise<any> |  |  | 4.13.6 | 清除行分组 |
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
| clearAll() | Promise<any> |  |  |  | 手动清除表格所有条件，还原到初始状态（对于增删改查的场景中可能会用到，比如在数据保存之后清除表格缓存） |
| resetFilter() | Promise<any> | fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 手动重置指定列筛选 |
| resetFilterByEvent(event) | Promise<any> | event: Event, fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 区别就是会触发 filter-change 事件 |
| resetFilterPanel() | Promise<any> |  |  | 4.9.6 | 用于在自定义面板中使用，手动重置筛选面板条件 |
| resetFilterPanelByEvent(event) | Promise<any> | event: Event |  | 4.13.18 | 区别就是会触发 filter-change 事件 |
| saveFilter(fieldOrColumn) | Promise<any> | fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 手动保存指定列的筛选面板选项 |
| saveFilterByEvent(event, fieldOrColumn) | Promise<any> | event: Event, fieldOrColumn: string \| ColumnConfig |  | 4.17.0 | 区别就是会触发 filter-change 事件 |
| saveFilterPanel() | Promise<any> |  |  | 4.9.6 | 用于在自定义面板中使用，手动保存筛选面板条件 |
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
| recalcRowHeight() | Promise<void> |  |  | 4.15.5 | 手动计算单元格高度 |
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
| closeExport() | Promise<any> |  |  | 4.8.0 | 手动关闭导出面板 |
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
| closeImport() | Promise<any> |  |  | 4.8.0 | 手动关闭导入面板 |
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
| closePrint() | Promise<any> |  |  | 4.8.0 | 手动关闭打印面板 |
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
| clearHistory() | Promise<void> |  |  | 4.19.0 | 清除历史记录，清除后不可撤销和重做 |
| undo() | Promise<{status: boolean}> |  |  | 4.19.0 | 手动撤销 |
| redo() | Promise<{status: boolean}> |  |  | 4.19.0 | 手动重做 |
| connectToolbar($toolbar) | Promise<void> | $toolbar: VxeToolbarConstructor \| VxeToolbarInstance |  | 4.15.6 |  |
| focus() | Promise<any> |  |  |  | 使表格获取焦点 |
| blur() | Promise<any> |  |  |  | 使表格失去焦点 |

### vxe-column Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| type | string |  |  |  | 列的类型（部分功能需要设置 column-config.useKey 或 row-config.useKey） |
| type.seq |  |  |  |  | 序号 |
| type.checkbox |  |  |  |  | 复选框 |
| type.radio |  |  |  |  | 单选框 |
| type.expand |  |  |  |  | 展开行 |
| type.html |  |  |  |  | HTML 标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，应该确保内容是可信的） |
| field | string |  |  |  | 列字段名（注：属性层级越深，渲染性能就越差，例如：aa.bb.cc.dd.ee） |
| title | string |  |  |  | 列标题（支持开启国际化） |
| permission-code | string |  |  | 4.24.11 | 权限码 |
| width | number \| string | 继承 table.column-config.width | auto, px, % |  | 列宽度（如果为空则均匀分配剩余宽度，如果全部列固定了，可能会存在宽屏下不会铺满，可以配合 "%" 或者 "min-width" 布局） |
| min-width | number \| string | 继承 table.column-config.minWidth | auto, px, % |  | 最小列宽度；会自动将剩余空间按比例分配 |
| max-width | number \| string | 继承 table.column-config.maxWidth | px, % | 4.19.6 | 最大列宽度；会限制最大空间分配上限 |
| resizable | boolean | 继承 table.resizable |  |  | 列是否允许拖动列宽调整大小 |
| visible | boolean | true |  |  | 默认是否显示 |
| fixed | string |  | left（冻结左侧）, right（冻结右侧） |  | 将列固定在左侧或者右侧（注意：固定列应该放在左右两侧的位置） |
| align | string | 继承 table.align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 列对齐方式 |
| header-align | string | 继承 align > 继承 table.header-align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 表头列的对齐方式 |
| footer-align | string | 继承 align > 继承 table.footer-align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 表尾列的对齐方式 |
| show-overflow | string \| boolean | 继承 table.show-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 当内容过长时显示为省略号 |
| show-header-overflow | string \| boolean | 继承 table.show-header-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 当表头内容过长时显示为省略号 |
| show-footer-overflow | boolean \| string | 继承 table.show-footer-overflow | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  | 当表尾内容过长时显示为省略号 |
| class-name | string \| (({row, rowIndex, $rowIndex, column, columnIndex, $columnIndex}) => any) |  |  |  | 给单元格附加 className |
| header-class-name | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  | 给表头的单元格附加 className |
| footer-class-name | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  | 给表尾的单元格附加 className |
| padding | boolean | 继承 cell-config.padding |  | 4.10.6 | 显示边距 |
| padding.top | boolean |  |  | 4.21.2 | 上边距 |
| padding.bottom | boolean |  |  | 4.21.2 | 下边距 |
| padding.left | boolean |  |  | 4.21.2 | 左边距 |
| padding.right | boolean |  |  | 4.21.2 | 右边距 |
| drag-sort | boolean | false |  | 4.10.0 | 用于 row-config.drag，指定列显示拖拽按钮 |
| vertical-align | string | 继承 cell-config.verticalAlign | top, center | 4.10.6 | 项垂直的对齐方式 |
| formatter | (({ cellValue, row, column }) => string) \| any[] \| string |  |  |  | 格式化显示内容 |
| header-formatter | (({ cellValue, column, cellTitle }) => string) \| any[] \| string |  |  | 4.19.5 | 格式化表头显示内容 |
| footer-formatter | (({ cellValue, row, column, itemValue, items }) => string) \| any[] \| string |  |  | 4.17.0 | 格式化表尾显示内容 |
| sortable | boolean | false |  |  | 数据排序，是否允许列排序 |
| sort-by | string \| (({ row, column }) => string \| number) |  |  |  | 数据排序，只对 sortable 有效，指定排序的字段（当值 formatter 格式化后，可以设置该字段，使用值进行排序） |
| sort-type | string | auto | auto, number, string |  | 数据排序，排序的字段类型，比如字符串转数值等 |
| filters | any[] |  |  |  | 数据筛选，配置筛选条件（注：筛选只能用于列表，如果是树结构则过滤根节点） |
| filters[].label | string |  |  |  | 显示的值 |
| filters[].value | any |  |  |  | 实际的值 |
| filters[].checked | boolean | false |  |  | 默认是否选中 |
| filters[].resetValue | any |  |  |  | 重置时的默认值 |
| filters[].data | any |  |  |  | 自定义渲染的数据值（当使用自定义模板时可能会用到） |
| floating-filters | boolean | false |  | 4.17.0 | 显示浮动筛选,在表头下放额外的单元格用来渲染筛选 |
| filter-multiple | boolean | true |  |  | 数据筛选，只对 filters 有效，筛选是否允许多选 |
| filter-method | ({ value, option, cellValue, row, column }) => boolean |  |  |  | 数据筛选，只对 filters 有效，列的筛选方法，该方法的返回值用来决定该行是否显示 |
| filter-reset-method | ({ options, column }) => void |  |  |  | 数据筛选，只对 filters 有效，自定义筛选重置方法 |
| filter-recover-method | ({ option, column }) => void |  |  |  | 数据筛选，只对 filters 有效，自定义筛选复原方法（使用自定义筛选时可能会用到） |
| filter-render | any |  |  |  | 数据筛选，筛选渲染器配置项 |
| filter-render.name | String |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect |  | 渲染器名称 |
| filter-render.props | Object |  |  |  | 渲染的参数（请查看自定义的 Props） |
| filter-render.events | Object | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| filter-render.content | String |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| header-export-method | ({ column, options }) => string |  |  | 4.4.6 | 自定义表头单元格数据导出方法，返回自定义的标题 |
| export-method | ({ row, column, options }) => string |  |  |  | 自定义单元格数据导出方法，返回自定义的值 |
| footer-export-method | ({ items, _columnIndex, options }) => string |  |  |  | 自定义表尾单元格数据导出方法，返回自定义的值 |
| title-help | any |  |  |  | 即将废弃，请使用 title.prefix |
| title-help.content | string |  |  | 4.1.1 | 提示消息（支持开启国际化） |
| title-help.message | string |  |  |  | 请使用 content |
| title-help.icon | string |  |  |  | 自定义图标 |
| title-prefix | any |  |  | 4.2.0 | 标题前缀图标配置项 |
| title-prefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| title-prefix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| title-prefix.icon | string |  |  |  | 自定义图标 |
| title-suffix | any |  |  | 4.5.21 | 标题后缀图标配置项 |
| title-suffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| title-suffix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| title-suffix.icon | string |  |  |  | 自定义图标 |
| agg-func | boolean \| string |  | sum,max,count,avg,min,max,first,last |  | 指定聚合函数 |
| copy-method | (params: { isCut, row, column, cellValue }) => string |  |  | ExtendCellArea@4.9.2 | 用于 clip-config.isCopy，重写单元格复制取值的方法，将单元格复制到剪贴板 |
| cut-method | (params: { row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@4.9.2 | 用于 clip-config.isCut，重写单元格剪贴值清除的方法，将剪贴单元格的值清除 |
| paste-method | (params: { isCut, row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@4.9.2 | 用于 clip-config.isPaste，重写单元格粘贴赋值的方法，从剪贴板赋值到单元格 |
| cell-type | string | auto | auto（默认自动转换），number（数值）, string（字符串） |  | 只对特定功能有效，单元格值类型（例如：导出数据类型设置） |
| cell-render | any |  |  |  | 默认的渲染器配置项 |
| cell-render.name | string |  | VxeText, VxeLink, VxeButton, VxeButtonGroup, VxeSwitch, VxeTextEllipsis, VxeImage, VxeImageGroup, VxeRate, VxeUpload, FormatSelect, FormatTreeSelect, FormatNumberInput |  | 渲染器名称 |
| cell-render.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| cell-render.options | any[] |  |  |  | 下拉选项列表 |
| cell-render.optionProps | any | { value, label } |  |  | 下拉选项属性参数配置 |
| cell-render.optionGroups | any[] |  |  |  | 下拉分组选项列表 |
| cell-render.optionGroupProps | any | { options, label } |  |  | 下拉分组选项属性参数配置 |
| cell-render.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| cell-render.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| cell-render.showNegativeStatus | boolean | false |  | 4.11.5 | 当值为负数时，自动显示为红色（仅用于特殊组件） |
| rules | array |  |  | 4.19.2 | 列的校验规则 |
| rules[].field | string |  |  |  | 指定字段，但需要进行多字段复杂校验时可能会用到 |
| rules[].required | boolean | false |  |  | 是否必填 |
| rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| rules[].type | string | string | number, string, array |  | 数据校验的类型 |
| rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| rules[].validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| rules[].trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） |
| rules[].maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| edit-render | any |  |  |  | 可编辑渲染器配置项 |
| edit-render.name | string |  | input, textarea, select, VxeInput, VxeSelect, VxeSwitch, VxeDatePicker, VxeDateRangePicker, VxeNumberInput, VxeTreeSelect, VxeTableSelect, VxeIconPicker, VxeColorPicker |  | 渲染器名称 |
| edit-render.enabled | boolean | true |  |  | 是否启用 |
| edit-render.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| edit-render.options | any[] |  |  |  | 下拉选项列表 |
| edit-render.optionProps | any | { value, label } |  |  | 下拉选项属性参数配置 |
| edit-render.optionGroups | any[] |  |  |  | 下拉分组选项列表 |
| edit-render.optionGroupProps | any | { options, label } |  |  | 下拉分组选项属性参数配置 |
| edit-render.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| edit-render.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| edit-render.autofocus | String |  |  |  | 如果是自定义渲染可以指定聚焦的选择器，例如 .my-input |
| edit-render.autoFocus | boolean \| string |  |  | 4.8.12 | 设置激活编辑之后自动聚焦的元素，如果为 true，则自动匹配，如果为字符串则为 css 选择器 |
| edit-render.autoselect | boolean | false |  |  | 是否在激活编辑之后自动选中输入框内容 |
| edit-render.autoSelect | boolean | false |  | 4.7.66 | 是否在激活编辑之后自动选中输入框内容 |
| edit-render.defaultValue | any \| ({ column }) => any | null |  |  | 默认值，插入数据时列的默认值（如果是对象类型，一个通过方法来返回值） |
| edit-render.immediate | boolean | false |  |  | 输入值实时同步更新（默认情况下单元格编辑的值只会在被触发时同步，如果需要实时同步可以设置为 true） |
| edit-render.placeholder | string |  |  | 4.0.5 | 单元格占位符，但单元格为空值时显示的占位符 |
| edit-render.showNegativeStatus | boolean | false |  | 4.11.5 | 当值为负数时，自动显示为红色（仅用于特殊组件） |
| content-render | any |  |  |  | 内容渲染配置项 |
| content-render.name | string |  |  |  | 渲染器名称 |
| content-render.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| content-render.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| tree-node | boolean | false |  |  | 只对 tree-config 配置时有效，指定为树节点 |
| params | any |  |  |  | 额外的参数（可以用来存放一些私有参数） |
| col-id | string \| number |  |  |  | 个性化列的唯一主键（注：列主键必须确保唯一，操作不正确将导致出现问题） |

### vxe-column Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 自定义显示内容模板 |
| header |  | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, firstFilterOption, fixed} |  | *,4.10.1 | 自定义表头内容的模板 |
| footer |  | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, items, fixed} |  |  | 自定义表尾内容的模板（只有传 footerData 才有对应参数 row, rowIndex, $rowIndex） |
| title |  | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, fixed} |  | 4.0.15 | 只对 type=checkbox,radio 有效，自定义标题模板 |
| checkbox |  | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, indeterminate, fixed} |  | 4.0.15 | 只对 type=checkbox 有效，自定义复选框模板 |
| radio |  | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, fixed} |  | 4.0.15 | 只对 type=radio 有效，自定义单选框模板 |
| content |  | {row, rowIndex, $rowIndex, column, fixed} |  |  | 只对 type=expand 有效，自定义展开后的内容模板 |
| group-content |  | { groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 4.15.10 | 只对 aggregate-config 开启后有效，自定义分组列内容模板 |
| group-values |  | { aggValue, groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 4.17.33 | 只对 agg-func 开启后有效，自定义分组列聚合数据模板 |
| filter |  | {option, column, columnIndex, $columnIndex, fixed} |  |  | 只对 filter-render 启用时有效，自定义筛选模板 |
| edit |  | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 只对 edit-render 启用时有效，自定义可编辑组件模板 |
| valid |  | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, rule, content} |  | 4.5.20 | 只对 edit-rules 与 edit-render 启用时有效，自定义校验提示模板 |

### vxe-colgroup Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| field | string |  |  |  | 列字段名（注：属性层级越深，渲染性能就越差，例如：aa.bb.cc.dd.ee） |
| title | string |  |  |  | 列标题（支持开启国际化） |
| resizable | boolean | 继承 table.resizable |  |  | 列是否允许拖动列宽调整大小 |
| visible | boolean | true |  |  | 默认是否显示 |
| fixed | string |  | left（冻结左侧）, right（冻结右侧） |  | 将列固定在左侧或者右侧（注意：固定列应该放在左右两侧的位置） |
| align | string | 继承 table.align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 列对齐方式 |
| header-align | string | 继承 align > 继承 table.header-align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 表头列的对齐方式 |
| show-overflow | string \| boolean | 继承 table.show-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 当内容过长时显示为省略号 |
| show-header-overflow | string \| boolean | 继承 table.show-header-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 当表头内容过长时显示为省略号 |
| header-class-name | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  | 给表头的单元格附加 className |

### vxe-colgroup Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| header |  | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex} |  |  | 自定义表头内容的模板 |
