---
name: vxe-cascader
description: 基于 vxe-pc-ui 的 Vue 3 级联选择代码。当用户要求从层级选项列表中选择值时使用，支持选项配置（options、option-props）、多选（multiple）、复选框/单选框（show-checkbox、show-radio）、搜索（filterable、filter-config）、完整路径（show-full-label）及操作按钮（show-checked-button、show-clear-button）。不适用于树形结构下拉选择（使用 vxe-tree-select）。
---

# vxe-cascader 级联选择

用于从层级选项列表中选择值。

命名约定与易混点：

- `options` 使用 `label`、`value`、`children` 结构；`option-props` 可自定义字段名（如 `{ label: 'title', value: 'id' }`）。
- `multiple` 多选（绑定值为数组），`clearable` 有值时显示清除按钮，`placeholder` 空值占位符。
- `show-checkbox`、`show-radio` 显示复选框、单选框（官方示例配合 `tree-config` 的 `transform` 扁平数据使用）。
- `filterable` 启用搜索，`filter-config` 配置 `filterMethod` 等；`autoExpandMode` 值域 `first`、`last`。
- `show-full-label` 输入框中显示选中值的完整路径（默认 `true`，注意与 `vxe-tree-select` 默认 `false` 不同）；`separator` 分隔字符，默认 `/`。
- 操作按钮：`show-total-button`（已选数量）、`show-checked-button`（全选）、`show-clear-button`（清除），配合 `checked-closable`、`clear-closable` 点击后自动关闭面板。
- `popup-config` 配置面板 `placement`、`trigger`、`width`、`height`、`transfer` 等；官方示例还使用了 `tree-config.transform` 扁平结构（API 文档未列出该字段）。
- `size` 值域 `xlarge/large/default/medium/small/mini`。
- 易混：树形结构下拉选择使用 `vxe-tree-select`；页面内树形结构展示使用 `vxe-tree`。

## 最小示例

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" placeholder="多选" :options="treeList" clearable multiple></vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCascaderPropTypes } from 'vxe-pc-ui'

const val1 = ref([])

const treeList = ref<VxeCascaderPropTypes.Options>([
  { label: '节点2', value: '2' },
  {
    label: '节点3',
    value: '3',
    children: [
      { label: '节点3-1', value: '31' },
      { label: '节点3-2', value: '32' }
    ]
  },
  { label: '节点4', value: '4' }
])
</script>
```

## 关键用法模式

### 1. 基础用法（层级选项与自定义字段）

`options` 使用 `label`、`value`、`children` 结构；数据字段不同时用 `option-props` 与 `tree-config` 自定义：

```vue
<template>
  <div>
    <vxe-cascader
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
    </vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeCascaderPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  children?: NodeVO[]
}

const val1 = ref('321')

const treeConfig = reactive<VxeCascaderPropTypes.TreeConfig>({
  keyField: 'id',
  childrenField: 'children'
})

const treeList = ref<NodeVO[]>([
  { title: '节点3', id: '3', children: [
    { title: '节点3-2', id: '32', children: [
      { title: '节点3-2-1', id: '321' },
      { title: '节点3-2-2', id: '322' }
    ] },
    { title: '节点3-3', id: '33' }
  ] },
  { title: '节点4', id: '4' },
  { title: '节点5', id: '5' }
])
</script>
```

### 2. 多选与清除

`multiple` 开启多选（绑定值为数组），`clearable` 显示清除按钮：

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" placeholder="多选" :options="treeList" clearable multiple></vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCascaderPropTypes } from 'vxe-pc-ui'

const val1 = ref([])

const treeList = ref<VxeCascaderPropTypes.Options>([
  { label: '节点2', value: '2' },
  {
    label: '节点3',
    value: '3',
    children: [
      { label: '节点3-1', value: '31' },
      { label: '节点3-2', value: '32' },
      {
        label: '节点3-3',
        value: '33',
        children: [
          { label: '节点3-3-1', value: '331' },
          { label: '节点3-3-2', value: '332' }
        ]
      }
    ]
  },
  { label: '节点4', value: '4' }
])
</script>
```

### 3. 复选框模式

`multiple` 配合 `showCheckbox` 显示复选框；官方示例使用 `treeConfig.transform` 扁平数据（`keyField`、`parentField`）：

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeCascaderProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref(['值321'])
const cascaderOptions = reactive<VxeCascaderProps<NodeVO>>({
  multiple: true,
  showCheckbox: true,
  treeConfig: {
    transform: true,
    keyField: 'value',
    parentField: 'parentId'
  },
  options: [
    { label: '节点2', value: '值2', parentId: null },
    { label: '节点3', value: '值3', parentId: null },
    { label: '节点3-1', value: '值31', parentId: '值3' },
    { label: '节点3-2', value: '值32', parentId: '值3' },
    { label: '节点3-2-1', value: '值321', parentId: '值32' },
    { label: '节点3-2-2', value: '值322', parentId: '值32' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点5', value: '值5', parentId: null }
  ]
})
</script>
```

### 4. 单选框模式

`showRadio` 显示单选框（官方示例同样使用 `treeConfig.transform` 扁平数据）：

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeCascaderProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref('值321')
const cascaderOptions = reactive<VxeCascaderProps<NodeVO>>({
  showRadio: true,
  treeConfig: {
    transform: true,
    keyField: 'value',
    parentField: 'parentId'
  },
  options: [
    { label: '节点2', value: '值2', parentId: null },
    { label: '节点3', value: '值3', parentId: null },
    { label: '节点3-1', value: '值31', parentId: '值3' },
    { label: '节点3-2', value: '值32', parentId: '值3' },
    { label: '节点3-2-1', value: '值321', parentId: '值32' },
    { label: '节点3-2-2', value: '值322', parentId: '值32' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点5', value: '值5', parentId: null }
  ]
})
</script>
```

### 5. 搜索

`filterable` 启用过滤功能，配合 `option-props` 自定义字段与 `treeConfig.transform` 扁平数据：

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeCascaderProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const cascaderOptions = reactive<VxeCascaderProps<NodeVO>>({
  filterable: true,
  showRadio: true,
  optionProps: {
    label: 'title',
    value: 'id'
  },
  treeConfig: {
    transform: true,
    keyField: 'id',
    parentField: 'parentId'
  },
  options: [
    { title: 'Node22', id: '2', parentId: null },
    { title: 'Node23', id: '3', parentId: null },
    { title: 'Node23-1', id: '31', parentId: '3' },
    { title: 'Node23-2', id: '32', parentId: '3' },
    { title: 'Node23-2-1', id: '321', parentId: '32' },
    { title: 'Node23-2-2', id: '322', parentId: '32' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

### 6. 操作按钮

`showTotalButton`（已选数量）、`showCheckedButton`（全选）、`showClearButton`（清除）显示操作按钮，配合 `multiple`、`clearable`、`showCheckbox` 使用（官方示例还使用了 `showCloseButton`，API 文档未列出该属性）：

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeCascaderProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const cascaderOptions = reactive<VxeCascaderProps<NodeVO>>({
  multiple: true,
  clearable: true,
  showCheckbox: true,
  showTotalButton: true,
  showCheckedButton: true,
  showClearButton: true,
  optionProps: {
    label: 'title',
    value: 'id'
  },
  treeConfig: {
    transform: true,
    keyField: 'id',
    parentField: 'parentId'
  },
  options: [
    { title: '节点2', id: '2', parentId: null },
    { title: '节点3', id: '3', parentId: null },
    { title: '节点3-1', id: '31', parentId: '3' },
    { title: '节点3-2', id: '32', parentId: '3' },
    { title: '节点3-2-1', id: '321', parentId: '32' },
    { title: '节点3-2-2', id: '322', parentId: '32' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

### 7. 尺寸大小

`size` 设置尺寸，值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" :options="treeList"></vxe-cascader>
    <vxe-cascader v-model="val2" :options="treeList" size="medium"></vxe-cascader>
    <vxe-cascader v-model="val3" :options="treeList" size="small"></vxe-cascader>
    <vxe-cascader v-model="val4" :options="treeList" size="mini"></vxe-cascader>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCascaderPropTypes } from 'vxe-pc-ui'

const val1 = ref()
const val2 = ref()
const val3 = ref()
const val4 = ref()

const treeList = ref<VxeCascaderPropTypes.Options>([
  { label: '节点2', value: '2' },
  {
    label: '节点3',
    value: '3',
    children: [
      { label: '节点3-1', value: '31' },
      { label: '节点3-2', value: '32' }
    ]
  },
  { label: '节点4', value: '4' }
])
</script>
```

## API

### vxe-cascader Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| multiple | boolean |  | false |  | 是否多选 |
| clearable | boolean |  | false |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string | 请选择 |  |  | 当值为空时，显示的占位符 |
| show-total-button | boolean | false |  |  | 是否显示已选数量按钮 |
| show-checked-button | boolean | false |  |  | 是否显示全选按钮 |
| show-clear-button | boolean | false |  |  | 是否显示清除按钮 |
| class-name | string \| (({}) => string) |  |  |  | 附加 className |
| disabled | boolean | false |  |  | 是否禁用 |
| show-radio | boolean | false |  | 4.15.1 | 是否显示单选框 |
| show-checkbox | boolean | false |  | 4.15.1 | 是否显示复选框 |
| show-full-label | boolean | true |  |  | 输入框中是否显示选中值的完整路径 |
| separator | string | / |  |  | 用于分隔选项的字符 |
| options | any[] |  |  |  | 下拉选项列表 |
| option-props | any | { value, label, children } |  |  | 选项属性参数配置 |
| filterable | boolean | false |  | 4.15.4 | 是否启用过滤功能 |
| filter-config | object |  |  | 4.15.4 | 搜索配置项 |
| filter-config.autoExpandMode | string | first | first,last |  | 过滤后是否自动展开节点的方式 |
| filter-config.filterMethod | (params: { node, filterValue }) => boolean |  |  |  | 自定义查找方法，当触发过滤时会调用该函数，返回是否有效 |
| filter-config.beforeFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之前的方法 |
| filter-config.afterFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之后的方法 |
| popup-config | any |  |  |  | 下拉面板配置项 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom |  | 默认显示下拉面板的方向 |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |
| popup-config.nodeWidth | number \| string |  |  |  | 节点宽度 |
| popup-config.nodeHeight | number \| string |  |  |  | 节点高度 |
| popup-config.zIndex | number \| string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.className | string \| (({}) => string) |  |  |  | 附加 className |
| tree-config | any |  |  |  | 树形结构配置项 |
| tree-config.slots |  |  |  |  | 自定义树节点插槽模板 |
| tree-config.slots.title |  | { node, isExpand } |  |  | 自定义树节点标题的模板 |
| tree-config.slots.icon |  | { node, isExpand } |  |  | 自定义树节点图标模板 |
| checked-closable | boolean | false |  |  | 点击全选按钮是否自动关闭下拉面板 |
| clear-closable | boolean | false |  |  | 点击清除按钮是否自动关闭下拉面板 |

## 已知差异

- `show-close-button` 在官方示例（cascader/operBtn/checked/Demo1）中作为操作按钮使用，API Props 表未列出（仅列出 `show-total-button`、`show-checked-button`、`show-clear-button`）；组件 TS 类型中存在 `showCloseButton?: VxeCascaderPropTypes.ShowCloseButton`（`boolean`），以示例为准。
- 官方 checkbox、radio、search、operBtn 系列示例通过 `tree-config` 的 `transform: true` + `keyField`/`parentField` 使用扁平数据结构；API Props 表中 `tree-config` 类型为 `any` 且未展开子键，组件 TS 类型中存在 `transform?: boolean`、`keyField?: string`、`parentField?: string`，以示例为准。
- cascader 的 API 数据中 Events、Slots 章节为空，官方示例也未监听事件、未使用插槽，正文未列事件/插槽内容。
