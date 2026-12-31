---
name: vxe-tree-select
description: 基于 vxe-pc-ui 的 Vue 3 树形下拉选择代码。当用户要求在下拉面板中选择树形结构节点时使用，支持树形数据（options、tree-config）、多选（multiple）、复选框/单选框（show-checkbox、show-radio）、搜索（filterable）、懒加载（tree-config.lazy）及完整路径显示（show-full-label）。不适用于页面内树形结构展示与拖拽（使用 vxe-tree）。
---

# vxe-tree-select 树形下拉选择

用于在下拉面板中选择树形结构节点。

命名约定与易混点：

- `options` 使用 `label`、`value`、`children` 树形结构；`tree-config` 配置 `keyField`、`childrenField`、`transform`（扁平数据）、`loadMethod`（懒加载）等。
- `option-props` 自定义选项字段名（如 `{ label: 'title', value: 'id' }`）。
- `multiple` 多选（绑定值为数组），`clearable` 清除按钮，`placeholder` 占位符。
- `show-checkbox`、`show-radio` 显示复选框、单选框（官方示例配合 `treeConfig.transform` 扁平数据使用）；`checkbox-config`、`radio-config` 细粒度配置（`checkStrictly`、`checkMethod`、`visibleMethod` 等）。
- `show-full-label` 输入框中显示选中值的完整路径（默认 `false`，注意与 `vxe-cascader` 默认 `true` 不同）；`separator` 分隔字符。
- `filterable` 启用搜索，`filter-config` 配置 `filterMethod`、`clearOnClose` 等。
- 操作按钮：`show-total-button`、`show-checked-button`、`show-clear-button`、`show-expand-button`，配合 `checked-closable`、`clear-closable`。
- `popup-config` 配置面板 `placement`、`trigger`、`width`、`height`、`transfer` 等；`size` 值域 `xlarge/large/default/medium/small/mini`。
- 事件 `change`、`visible-change`；配置 `menu-config` 后支持右键菜单（`menu-click` 事件）。
- 易混：层级级联选择使用 `vxe-cascader`；页面内树形结构展示使用 `vxe-tree`。

## 最小示例

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList" clearable></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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

### 1. 基础

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList"></vxe-tree-select>
    <vxe-tree-select v-model="val2" :options="treeList" size="medium"></vxe-tree-select>
    <vxe-tree-select v-model="val3" :options="treeList" size="small"></vxe-tree-select>
    <vxe-tree-select v-model="val4" :options="treeList" size="mini"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const val1 = ref()
const val2 = ref()
const val3 = ref()
const val4 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

#### 加载中

**加载中**：按钮加载中

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="loading = !loading">切换</vxe-button>
    </div>
    <vxe-tree-select
      v-model="val1"
      :loading="loading"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="optionProps"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref('')
const loading = ref(true)

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId'
})

const optionProps = reactive<VxeTreeSelectPropTypes.OptionProps>({
  label: 'title',
  value: 'id'
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

**树加载中**：通过 `tree-config` 设置树形配置

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="treeConfig.loading = !treeConfig.loading">切换</vxe-button>
    </div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="optionProps"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref('')

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  loading: true,
  transform: true,
  keyField: 'id',
  parentField: 'parentId'
})

const optionProps = reactive<VxeTreeSelectPropTypes.OptionProps>({
  label: 'title',
  value: 'id'
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

#### 层级结构

**层级结构**：支持渲染带有树层级结构的数据，例如 `tree-config`.`title-field`、`tree-config`.`children-field`

**注意事项**：该模式下仅支持部分功能，不支持虚拟滚动，数据量大过时不建议使用

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  children?: NodeVO[]
}

const val1 = ref('321')

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2' },
  {
    title: '节点3',
    id: '3',
    children: [
      { title: '节点3-1', id: '31' },
      {
        title: '节点3-2',
        id: '32',
        children: [
          { title: '节点3-2-1', id: '321' },
          { title: '节点3-2-2', id: '322' }
        ]
      },
      {
        title: '节点3-3',
        id: '33',
        children: [
          { title: '节点3-3-1', id: '331' },
          { title: '节点3-3-2', id: '332' },
          { title: '节点3-3-3', id: '333' },
          { title: '节点3-3-4', id: '334' },
          { title: '节点3-3-5', id: '335' },
          { title: '节点3-3-6', id: '336' },
          { title: '节点3-3-7', id: '337' },
          { title: '节点3-3-8', id: '338' },
          { title: '节点3-3-9', id: '339' }
        ]
      },
      { title: '节点3-4', id: '34' }
    ]
  },
  {
    title: '节点4',
    id: '4',
    children: [
      {
        title: '节点4-1',
        id: '41',
        children: [
          { title: '节点4-1-1', id: '411' },
          { title: '节点4-1-2', id: '412' }
        ]
      },
      { title: '节点4-2', id: '42' },
      {
        title: '节点4-3',
        id: '43',
        children: [
          { title: '节点4-3-1', id: '431' },
          { title: '节点4-3-2', id: '432' }
        ]
      },
      { title: '节点4-4', id: '44' },
      { title: '节点4-5', id: '45' },
      { title: '节点4-6', id: '46' },
      { title: '节点4-7', id: '47' },
      { title: '节点4-8', id: '48' },
      { title: '节点4-9', id: '49' }
    ]
  },
  { title: '节点5', id: '5' },
  { title: '节点6', id: '6' },
  { title: '节点7', id: '7' },
  { title: '节点8', id: '8' },
  {
    title: '节点9',
    id: '9',
    children: [
      { title: '节点9-1', id: '91' },
      { title: '节点9-2', id: '92' },
      { title: '节点9-3', id: '93' },
      { title: '节点9-4', id: '94' },
      { title: '节点9-5', id: '95' },
      { title: '节点9-6', id: '96' },
      { title: '节点9-7', id: '97' },
      { title: '节点9-8', id: '98' },
      { title: '节点9-9', id: '99' }
    ]
  },
  { title: '节点10', id: '10' }
])
</script>
```

#### 平级结构

**平级结构**：支持自动转换带有父子层级字段的平级列表数据，例如 `tree-config`.`title-field`、`tree-config`.`key-field`、`parent-field`。只需要设置 `tree-config`.`transform` 就可以开启自动转换

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref('321')

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId'
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-3-4', id: '334', parentId: '33' },
  { title: '节点3-3-5', id: '335', parentId: '33' },
  { title: '节点3-3-6', id: '336', parentId: '33' },
  { title: '节点3-3-7', id: '337', parentId: '33' },
  { title: '节点3-3-8', id: '338', parentId: '33' },
  { title: '节点3-3-9', id: '339', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点4-4', id: '44', parentId: '4' },
  { title: '节点4-5', id: '45', parentId: '4' },
  { title: '节点4-6', id: '46', parentId: '4' },
  { title: '节点4-7', id: '47', parentId: '4' },
  { title: '节点4-8', id: '48', parentId: '4' },
  { title: '节点4-9', id: '49', parentId: '4' },
  { title: '节点5', id: '5', parentId: null },
  { title: '节点6', id: '6', parentId: null },
  { title: '节点7', id: '7', parentId: null },
  { title: '节点8', id: '8', parentId: null },
  { title: '节点9', id: '9', parentId: null },
  { title: '节点9-1', id: '91', parentId: '9' },
  { title: '节点9-2', id: '92', parentId: '9' },
  { title: '节点9-3', id: '93', parentId: '9' },
  { title: '节点9-4', id: '94', parentId: '9' },
  { title: '节点9-5', id: '95', parentId: '9' },
  { title: '节点9-6', id: '96', parentId: '9' },
  { title: '节点9-7', id: '97', parentId: '9' },
  { title: '节点9-8', id: '98', parentId: '9' },
  { title: '节点9-9', id: '99', parentId: '9' },
  { title: '节点10', id: '10', parentId: null }
])
</script>
```

#### 多选

**多选**：通过 `multiple` 启用多选

**注意事项**：需要注意，value 值不能包含逗号，逗号属于分割值

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" placeholder="多选" :options="treeList" clearable multiple></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const val1 = ref([])

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

#### 自定义图标

**自定义图标**：通过自定义插槽实现图标，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      clearable
      :tree-config="{iconOpen: 'vxe-icon-square-minus', iconClose: 'vxe-icon-square-plus'}"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

#### 自定义字段

**自定义字段**：通过指定 `option-props` 自定义字段

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
      @change="changeEvent"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes, VxeTreeSelectEvents } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId'
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])

const changeEvent: VxeTreeSelectEvents.Change = ({ value, option }) => {
  console.log('选中节点', value, option)
}
</script>
```

#### 显示完整路径

**显示为完整路径**：通过设置 `show-full-label` 显示为哦完整路径的内容

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList" clearable show-full-label></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const val1 = ref('332')

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

#### 自定义宽高

**设置容器宽高**：通过指定 `popup-config` 自定义容器宽高

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :popup-config="popupConfig"
      :option-props="optionProps"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId'
})

const popupConfig = reactive<VxeTreeSelectPropTypes.PopupConfig>({
  width: 500,
  height: 400
})

const optionProps = reactive<VxeTreeSelectPropTypes.OptionProps>({
  label: 'title',
  value: 'id'
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

#### 默认展开

**默认展开**：手风琴展开效果，通过配置 `expand-all`.`expand-all` 属性来设置默认展开所有节点

**注意事项**：需要注意默认行为只会在首次触发一次

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'value',
  parentField: 'parentId',
  expandAll: true
})

const treeList = ref<NodeVO[]>([
  { label: '节点2', value: '2', parentId: null },
  { label: '节点3', value: '3', parentId: null },
  { label: '节点3-1', value: '31', parentId: '3' },
  { label: '节点3-2', value: '32', parentId: '3' },
  { label: '节点3-2-1', value: '321', parentId: '32' },
  { label: '节点3-2-2', value: '322', parentId: '32' },
  { label: '节点3-3', value: '33', parentId: '3' },
  { label: '节点3-3-1', value: '331', parentId: '33' },
  { label: '节点3-3-2', value: '332', parentId: '33' },
  { label: '节点3-3-3', value: '333', parentId: '33' },
  { label: '节点3-4', value: '34', parentId: '3' },
  { label: '节点4', value: '4', parentId: null },
  { label: '节点4-1', value: '41', parentId: '4' },
  { label: '节点4-1-1', value: '411', parentId: '42' },
  { label: '节点4-1-2', value: '412', parentId: '42' },
  { label: '节点4-2', value: '42', parentId: '4' },
  { label: '节点4-3', value: '43', parentId: '4' },
  { label: '节点4-3-1', value: '431', parentId: '43' },
  { label: '节点4-3-2', value: '432', parentId: '43' },
  { label: '节点5', value: '5', parentId: null }
])
</script>
```

#### 选中子节点

**只允许选中子节点**：演示 `tree-select` 的只允许选中子节点

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface RowVO {
  label: string
  value: string
  children?: RowVO[]
}

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig<RowVO>>({
  trigger: 'node',
  radioConfig: {
    visibleMode: 'last',
    checkMode: 'last'
  }
})

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

### 2. 单选框

#### 显示单选框

**显示单选框**：演示 `tree-select` 的显示单选框

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref('值321')
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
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
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-3-4', value: '值334', parentId: '值33' },
    { label: '节点3-3-5', value: '值335', parentId: '值33' },
    { label: '节点3-3-6', value: '值336', parentId: '值33' },
    { label: '节点3-3-7', value: '值337', parentId: '值33' },
    { label: '节点3-3-8', value: '值338', parentId: '值33' },
    { label: '节点3-3-9', value: '值339', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点4-1', value: '值41', parentId: '值4' },
    { label: '节点4-1-1', value: '值411', parentId: '值42' },
    { label: '节点4-1-2', value: '值412', parentId: '值42' },
    { label: '节点4-2', value: '值42', parentId: '值4' },
    { label: '节点4-3', value: '值43', parentId: '值4' },
    { label: '节点4-3-1', value: '值431', parentId: '值43' },
    { label: '节点4-3-2', value: '值432', parentId: '值43' },
    { label: '节点4-4', value: '值44', parentId: '值4' },
    { label: '节点4-5', value: '值45', parentId: '值4' },
    { label: '节点4-6', value: '值46', parentId: '值4' },
    { label: '节点4-7', value: '值47', parentId: '值4' },
    { label: '节点4-8', value: '值48', parentId: '值4' },
    { label: '节点4-9', value: '值49', parentId: '值4' },
    { label: '节点5', value: '值5', parentId: null },
    { label: '节点6', value: '值6', parentId: null },
    { label: '节点7', value: '值7', parentId: null },
    { label: '节点8', value: '值8', parentId: null },
    { label: '节点9', value: '值9', parentId: null },
    { label: '节点9-1', value: '值91', parentId: '值9' },
    { label: '节点9-2', value: '值92', parentId: '值9' },
    { label: '节点9-3', value: '值93', parentId: '值9' },
    { label: '节点9-4', value: '值94', parentId: '值9' },
    { label: '节点9-5', value: '值95', parentId: '值9' },
    { label: '节点9-6', value: '值96', parentId: '值9' },
    { label: '节点9-7', value: '值97', parentId: '值9' },
    { label: '节点9-8', value: '值98', parentId: '值9' },
    { label: '节点9-9', value: '值99', parentId: '值9' },
    { label: '节点10', value: '值10', parentId: null }
  ]
})
</script>
```

#### 是否禁用

**禁用**：通过 `radio-config`.`checkMethod` 来控制是否允许勾选

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  showRadio: true,
  treeConfig: {
    transform: true,
    keyField: 'value',
    parentField: 'parentId'
  },
  radioConfig: {
    checkMethod ({ node }) {
      if (node.label === '节点3' || node.label === '节点5') {
        return false
      }
      return true
    }
  },
  options: [
    { label: '节点2', value: '值2', parentId: null },
    { label: '节点3', value: '值3', parentId: null },
    { label: '节点3-1', value: '值31', parentId: '值3' },
    { label: '节点3-2', value: '值32', parentId: '值3' },
    { label: '节点3-2-1', value: '值321', parentId: '值32' },
    { label: '节点3-2-2', value: '值322', parentId: '值32' },
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-3-4', value: '值334', parentId: '值33' },
    { label: '节点3-3-5', value: '值335', parentId: '值33' },
    { label: '节点3-3-6', value: '值336', parentId: '值33' },
    { label: '节点3-3-7', value: '值337', parentId: '值33' },
    { label: '节点3-3-8', value: '值338', parentId: '值33' },
    { label: '节点3-3-9', value: '值339', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点4-1', value: '值41', parentId: '值4' },
    { label: '节点4-1-1', value: '值411', parentId: '值42' },
    { label: '节点4-1-2', value: '值412', parentId: '值42' },
    { label: '节点4-2', value: '值42', parentId: '值4' },
    { label: '节点4-3', value: '值43', parentId: '值4' },
    { label: '节点4-3-1', value: '值431', parentId: '值43' },
    { label: '节点4-3-2', value: '值432', parentId: '值43' },
    { label: '节点4-4', value: '值44', parentId: '值4' },
    { label: '节点4-5', value: '值45', parentId: '值4' },
    { label: '节点4-6', value: '值46', parentId: '值4' },
    { label: '节点4-7', value: '值47', parentId: '值4' },
    { label: '节点4-8', value: '值48', parentId: '值4' },
    { label: '节点4-9', value: '值49', parentId: '值4' },
    { label: '节点5', value: '值5', parentId: null },
    { label: '节点6', value: '值6', parentId: null },
    { label: '节点7', value: '值7', parentId: null },
    { label: '节点8', value: '值8', parentId: null },
    { label: '节点9', value: '值9', parentId: null },
    { label: '节点9-1', value: '值91', parentId: '值9' },
    { label: '节点9-2', value: '值92', parentId: '值9' },
    { label: '节点9-3', value: '值93', parentId: '值9' },
    { label: '节点9-4', value: '值94', parentId: '值9' },
    { label: '节点9-5', value: '值95', parentId: '值9' },
    { label: '节点9-6', value: '值96', parentId: '值9' },
    { label: '节点9-7', value: '值97', parentId: '值9' },
    { label: '节点9-8', value: '值98', parentId: '值9' },
    { label: '节点9-9', value: '值99', parentId: '值9' },
    { label: '节点10', value: '值10', parentId: null }
  ]
})
</script>
```

#### 是否显示

**禁用**：通过 `radio-config`.`visibleMethod` 来控制是否显示

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  showRadio: true,
  treeConfig: {
    transform: true,
    keyField: 'value',
    parentField: 'parentId'
  },
  radioConfig: {
    visibleMethod ({ node }) {
      if (node.label === '节点3' || node.label === '节点5') {
        return false
      }
      return true
    }
  },
  options: [
    { label: '节点2', value: '值2', parentId: null },
    { label: '节点3', value: '值3', parentId: null },
    { label: '节点3-1', value: '值31', parentId: '值3' },
    { label: '节点3-2', value: '值32', parentId: '值3' },
    { label: '节点3-2-1', value: '值321', parentId: '值32' },
    { label: '节点3-2-2', value: '值322', parentId: '值32' },
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-3-4', value: '值334', parentId: '值33' },
    { label: '节点3-3-5', value: '值335', parentId: '值33' },
    { label: '节点3-3-6', value: '值336', parentId: '值33' },
    { label: '节点3-3-7', value: '值337', parentId: '值33' },
    { label: '节点3-3-8', value: '值338', parentId: '值33' },
    { label: '节点3-3-9', value: '值339', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点4-1', value: '值41', parentId: '值4' },
    { label: '节点4-1-1', value: '值411', parentId: '值42' },
    { label: '节点4-1-2', value: '值412', parentId: '值42' },
    { label: '节点4-2', value: '值42', parentId: '值4' },
    { label: '节点4-3', value: '值43', parentId: '值4' },
    { label: '节点4-3-1', value: '值431', parentId: '值43' },
    { label: '节点4-3-2', value: '值432', parentId: '值43' },
    { label: '节点4-4', value: '值44', parentId: '值4' },
    { label: '节点4-5', value: '值45', parentId: '值4' },
    { label: '节点4-6', value: '值46', parentId: '值4' },
    { label: '节点4-7', value: '值47', parentId: '值4' },
    { label: '节点4-8', value: '值48', parentId: '值4' },
    { label: '节点4-9', value: '值49', parentId: '值4' },
    { label: '节点5', value: '值5', parentId: null },
    { label: '节点6', value: '值6', parentId: null },
    { label: '节点7', value: '值7', parentId: null },
    { label: '节点8', value: '值8', parentId: null },
    { label: '节点9', value: '值9', parentId: null },
    { label: '节点9-1', value: '值91', parentId: '值9' },
    { label: '节点9-2', value: '值92', parentId: '值9' },
    { label: '节点9-3', value: '值93', parentId: '值9' },
    { label: '节点9-4', value: '值94', parentId: '值9' },
    { label: '节点9-5', value: '值95', parentId: '值9' },
    { label: '节点9-6', value: '值96', parentId: '值9' },
    { label: '节点9-7', value: '值97', parentId: '值9' },
    { label: '节点9-8', value: '值98', parentId: '值9' },
    { label: '节点9-9', value: '值99', parentId: '值9' },
    { label: '节点10', value: '值10', parentId: null }
  ]
})
</script>
```

#### 选中子节点

**只允许选中子节点**：通过 `tree-config`.`radio-config`.`visibleMode` 设置单选框是否显示

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      show-radio
      :radio-config="radioConfig"
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface RowVO {
  label: string
  value: string
  children?: RowVO[]
}

const radioConfig = reactive<VxeTreeSelectPropTypes.RadioConfig<RowVO>>({
  visibleMode: 'last',
  checkMode: 'last'
})

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig<RowVO>>({
  trigger: 'node'
})

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

**自定义单选框**：通过 `tree-config`.`radio-config`.`visibleMethod` 自定义单选框是否显示，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      show-radio
      :radio-config="radioConfig"
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface RowVO {
  label: string
  value: string
  children?: RowVO[]
}

const radioConfig = reactive<VxeTreeSelectPropTypes.RadioConfig<RowVO>>({
  visibleMethod ({ node }) {
    return !(node.children && node.children.length)
  },
  checkMethod ({ node }) {
    return !(node.children && node.children.length)
  }
})

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig<RowVO>>({
  trigger: 'node'
})

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

### 3. 复选框

#### 显示复选框

**显示复选框**：演示 `tree-select` 的显示复选框

**注意事项**：需要注意，value 值不能包含逗号，逗号属于分割值

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref(['值321'])
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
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
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-3-4', value: '值334', parentId: '值33' },
    { label: '节点3-3-5', value: '值335', parentId: '值33' },
    { label: '节点3-3-6', value: '值336', parentId: '值33' },
    { label: '节点3-3-7', value: '值337', parentId: '值33' },
    { label: '节点3-3-8', value: '值338', parentId: '值33' },
    { label: '节点3-3-9', value: '值339', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点4-1', value: '值41', parentId: '值4' },
    { label: '节点4-1-1', value: '值411', parentId: '值42' },
    { label: '节点4-1-2', value: '值412', parentId: '值42' },
    { label: '节点4-2', value: '值42', parentId: '值4' },
    { label: '节点4-3', value: '值43', parentId: '值4' },
    { label: '节点4-3-1', value: '值431', parentId: '值43' },
    { label: '节点4-3-2', value: '值432', parentId: '值43' },
    { label: '节点4-4', value: '值44', parentId: '值4' },
    { label: '节点4-5', value: '值45', parentId: '值4' },
    { label: '节点4-6', value: '值46', parentId: '值4' },
    { label: '节点4-7', value: '值47', parentId: '值4' },
    { label: '节点4-8', value: '值48', parentId: '值4' },
    { label: '节点4-9', value: '值49', parentId: '值4' },
    { label: '节点5', value: '值5', parentId: null },
    { label: '节点6', value: '值6', parentId: null },
    { label: '节点7', value: '值7', parentId: null },
    { label: '节点8', value: '值8', parentId: null },
    { label: '节点9', value: '值9', parentId: null },
    { label: '节点9-1', value: '值91', parentId: '值9' },
    { label: '节点9-2', value: '值92', parentId: '值9' },
    { label: '节点9-3', value: '值93', parentId: '值9' },
    { label: '节点9-4', value: '值94', parentId: '值9' },
    { label: '节点9-5', value: '值95', parentId: '值9' },
    { label: '节点9-6', value: '值96', parentId: '值9' },
    { label: '节点9-7', value: '值97', parentId: '值9' },
    { label: '节点9-8', value: '值98', parentId: '值9' },
    { label: '节点9-9', value: '值99', parentId: '值9' },
    { label: '节点10', value: '值10', parentId: null }
  ]
})
</script>
```

#### 节点不关联

**节点不关联**：演示 `tree-select` 的节点不关联

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      multiple
      show-checkbox
      :checkbox-config="checkboxConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface RowVO {
  label: string
  value: string
  children?: RowVO[]
}

const checkboxConfig = reactive<VxeTreeSelectPropTypes.CheckboxConfig<RowVO>>({
  checkStrictly: true
})

const val1 = ref([])

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

#### 是否禁用

**禁用**：通过 `checkbox-config`.`checkMethod` 来控制是否允许勾选

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref([])
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  showCheckbox: true,
  treeConfig: {
    transform: true,
    keyField: 'value',
    parentField: 'parentId'
  },
  checkboxConfig: {
    checkMethod ({ node }) {
      if (node.label === '节点3' || node.label === '节点5') {
        return false
      }
      return true
    }
  },
  options: [
    { label: '节点2', value: '值2', parentId: null },
    { label: '节点3', value: '值3', parentId: null },
    { label: '节点3-1', value: '值31', parentId: '值3' },
    { label: '节点3-2', value: '值32', parentId: '值3' },
    { label: '节点3-2-1', value: '值321', parentId: '值32' },
    { label: '节点3-2-2', value: '值322', parentId: '值32' },
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-3-4', value: '值334', parentId: '值33' },
    { label: '节点3-3-5', value: '值335', parentId: '值33' },
    { label: '节点3-3-6', value: '值336', parentId: '值33' },
    { label: '节点3-3-7', value: '值337', parentId: '值33' },
    { label: '节点3-3-8', value: '值338', parentId: '值33' },
    { label: '节点3-3-9', value: '值339', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点4-1', value: '值41', parentId: '值4' },
    { label: '节点4-1-1', value: '值411', parentId: '值42' },
    { label: '节点4-1-2', value: '值412', parentId: '值42' },
    { label: '节点4-2', value: '值42', parentId: '值4' },
    { label: '节点4-3', value: '值43', parentId: '值4' },
    { label: '节点4-3-1', value: '值431', parentId: '值43' },
    { label: '节点4-3-2', value: '值432', parentId: '值43' },
    { label: '节点4-4', value: '值44', parentId: '值4' },
    { label: '节点4-5', value: '值45', parentId: '值4' },
    { label: '节点4-6', value: '值46', parentId: '值4' },
    { label: '节点4-7', value: '值47', parentId: '值4' },
    { label: '节点4-8', value: '值48', parentId: '值4' },
    { label: '节点4-9', value: '值49', parentId: '值4' },
    { label: '节点5', value: '值5', parentId: null },
    { label: '节点6', value: '值6', parentId: null },
    { label: '节点7', value: '值7', parentId: null },
    { label: '节点8', value: '值8', parentId: null },
    { label: '节点9', value: '值9', parentId: null },
    { label: '节点9-1', value: '值91', parentId: '值9' },
    { label: '节点9-2', value: '值92', parentId: '值9' },
    { label: '节点9-3', value: '值93', parentId: '值9' },
    { label: '节点9-4', value: '值94', parentId: '值9' },
    { label: '节点9-5', value: '值95', parentId: '值9' },
    { label: '节点9-6', value: '值96', parentId: '值9' },
    { label: '节点9-7', value: '值97', parentId: '值9' },
    { label: '节点9-8', value: '值98', parentId: '值9' },
    { label: '节点9-9', value: '值99', parentId: '值9' },
    { label: '节点10', value: '值10', parentId: null }
  ]
})
</script>
```

#### 是否显示

**禁用**：通过 `checkbox-config`.`visibleMethod` 来控制是否显示

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref([])
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  showCheckbox: true,
  treeConfig: {
    transform: true,
    keyField: 'value',
    parentField: 'parentId'
  },
  checkboxConfig: {
    visibleMethod ({ node }) {
      if (node.label === '节点3' || node.label === '节点5') {
        return false
      }
      return true
    }
  },
  options: [
    { label: '节点2', value: '值2', parentId: null },
    { label: '节点3', value: '值3', parentId: null },
    { label: '节点3-1', value: '值31', parentId: '值3' },
    { label: '节点3-2', value: '值32', parentId: '值3' },
    { label: '节点3-2-1', value: '值321', parentId: '值32' },
    { label: '节点3-2-2', value: '值322', parentId: '值32' },
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-3-4', value: '值334', parentId: '值33' },
    { label: '节点3-3-5', value: '值335', parentId: '值33' },
    { label: '节点3-3-6', value: '值336', parentId: '值33' },
    { label: '节点3-3-7', value: '值337', parentId: '值33' },
    { label: '节点3-3-8', value: '值338', parentId: '值33' },
    { label: '节点3-3-9', value: '值339', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '值4', parentId: null },
    { label: '节点4-1', value: '值41', parentId: '值4' },
    { label: '节点4-1-1', value: '值411', parentId: '值42' },
    { label: '节点4-1-2', value: '值412', parentId: '值42' },
    { label: '节点4-2', value: '值42', parentId: '值4' },
    { label: '节点4-3', value: '值43', parentId: '值4' },
    { label: '节点4-3-1', value: '值431', parentId: '值43' },
    { label: '节点4-3-2', value: '值432', parentId: '值43' },
    { label: '节点4-4', value: '值44', parentId: '值4' },
    { label: '节点4-5', value: '值45', parentId: '值4' },
    { label: '节点4-6', value: '值46', parentId: '值4' },
    { label: '节点4-7', value: '值47', parentId: '值4' },
    { label: '节点4-8', value: '值48', parentId: '值4' },
    { label: '节点4-9', value: '值49', parentId: '值4' },
    { label: '节点5', value: '值5', parentId: null },
    { label: '节点6', value: '值6', parentId: null },
    { label: '节点7', value: '值7', parentId: null },
    { label: '节点8', value: '值8', parentId: null },
    { label: '节点9', value: '值9', parentId: null },
    { label: '节点9-1', value: '值91', parentId: '值9' },
    { label: '节点9-2', value: '值92', parentId: '值9' },
    { label: '节点9-3', value: '值93', parentId: '值9' },
    { label: '节点9-4', value: '值94', parentId: '值9' },
    { label: '节点9-5', value: '值95', parentId: '值9' },
    { label: '节点9-6', value: '值96', parentId: '值9' },
    { label: '节点9-7', value: '值97', parentId: '值9' },
    { label: '节点9-8', value: '值98', parentId: '值9' },
    { label: '节点9-9', value: '值99', parentId: '值9' },
    { label: '节点10', value: '值10', parentId: null }
  ]
})
</script>
```

#### 选中子节点

**只允许选中子节点**：通过 `tree-config`.`checkbox-config`.`visibleMode` 设置复选框是否显示

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      multiple
      show-checkbox
      :checkbox-config="checkboxConfig"
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface RowVO {
  label: string
  value: string
  children?: RowVO[]
}

const checkboxConfig = reactive<VxeTreeSelectPropTypes.CheckboxConfig<RowVO>>({
  checkStrictly: true,
  visibleMode: 'last',
  checkMode: 'last'
})

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig<RowVO>>({
  trigger: 'node'
})

const val1 = ref([])

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

**自定义复选框**：通过 `tree-config`.`checkbox-config`.`visibleMethod` 自定义复选框是否显示，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      multiple
      show-checkbox
      :checkbox-config="checkboxConfig"
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface RowVO {
  label: string
  value: string
  children?: RowVO[]
}

const checkboxConfig = reactive<VxeTreeSelectPropTypes.CheckboxConfig<RowVO>>({
  checkStrictly: true,
  visibleMethod ({ node }) {
    return !(node.children && node.children.length)
  },
  checkMethod ({ node }) {
    return !(node.children && node.children.length)
  }
})

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig<RowVO>>({
  trigger: 'node'
})

const val1 = ref([])

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

#### 自定义节点字体颜色

**字体颜色**：通过 `checkbox-config`.`nodeStyle`.`checkedColor` 和 `checkbox-config`.`nodeStyle`.`indeterminateColor` 设置节点半选和选中的节点的字体颜色

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  checkboxConfig: {
    nodeStyle: {
      indeterminateColor: '#5F9EA0',
      checkedColor: '#1E90FF'
    }
  },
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
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '4', parentId: null },
    { label: '节点4-1', value: '41', parentId: '4' },
    { label: '节点4-1-1', value: '411', parentId: '42' },
    { label: '节点4-1-2', value: '412', parentId: '42' },
    { label: '节点4-2', value: '42', parentId: '4' },
    { label: '节点4-3', value: '43', parentId: '4' },
    { label: '节点4-3-1', value: '431', parentId: '43' },
    { label: '节点4-3-2', value: '432', parentId: '43' },
    { label: '节点5', value: '5', parentId: null }
  ]
})
</script>
```

**同时显示复选框**：演示 `tree-select` 的同时显示复选框

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  showCheckbox: true,
  checkboxConfig: {
    nodeStyle: {
      indeterminateColor: '#5F9EA0',
      checkedColor: '#1E90FF'
    }
  },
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
    { label: '节点3-3', value: '值33', parentId: '值3' },
    { label: '节点3-3-1', value: '值331', parentId: '值33' },
    { label: '节点3-3-2', value: '值332', parentId: '值33' },
    { label: '节点3-3-3', value: '值333', parentId: '值33' },
    { label: '节点3-4', value: '值34', parentId: '值3' },
    { label: '节点4', value: '4', parentId: null },
    { label: '节点4-1', value: '41', parentId: '4' },
    { label: '节点4-1-1', value: '411', parentId: '42' },
    { label: '节点4-1-2', value: '412', parentId: '42' },
    { label: '节点4-2', value: '42', parentId: '4' },
    { label: '节点4-3', value: '43', parentId: '4' },
    { label: '节点4-3-1', value: '431', parentId: '43' },
    { label: '节点4-3-2', value: '432', parentId: '43' },
    { label: '节点5', value: '5', parentId: null }
  ]
})
</script>
```

### 4. 连接线

#### 连接线

**显示连接线**：通过 `tree-config`.`show-line` 启用连接线

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      clearable
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  showLine: true
})

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

**单选框与连接线**：通过 `show-radio` 开启单选框

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      clearable
      show-radio
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  showLine: true,
  iconOpen: 'vxe-icon-arrow-right fs-10 rotate-90',
  iconClose: 'vxe-icon-arrow-right fs-10'
})

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

**复选框与连接线**：通过 `show-checkbox` 开启复选框

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      clearable
      multiple
      show-checkbox
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  showLine: true,
  iconOpen: 'vxe-icon-square-minus',
  iconClose: 'vxe-icon-square-plus'
})

const val1 = ref([])

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

#### 线样式类型

**线类型**：通过配置 `tree-config`.`line-config`.`lineType` 来设置连接线的样式类型

```vue
<template>
  <div>
    <vxe-radio-group v-model="treeConfig.lineConfig.lineType">
      <vxe-radio-button checked-value="solid" content="实线"></vxe-radio-button>
      <vxe-radio-button checked-value="dashed" content="虚线"></vxe-radio-button>
      <vxe-radio-button checked-value="dotted" content="点线"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree-select
      v-model="val1"
      clearable
      :tree-config="treeConfig"
      :options="treeList"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeTreeSelectPropTypes, VxeWithRequired } from 'vxe-pc-ui'

const treeConfig = reactive<VxeWithRequired<VxeTreeSelectPropTypes.TreeConfig, 'lineConfig'>>({
  showLine: true,
  lineConfig: {
    lineType: 'dashed'
  }
})

const val1 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

### 5. 本地搜索

#### 过滤节点

**过滤节点**：通过 `filterable` 就可以设置过滤功能

**注意事项**：过滤功能只支持 `tree-config`.`transform` 模式

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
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
    { title: 'Node23-3', id: '33', parentId: '3' },
    { title: 'Node23-3-1', id: '331', parentId: '33' },
    { title: 'Node23-3-2', id: '332', parentId: '33' },
    { title: 'Node23-3-3', id: '333', parentId: '33' },
    { title: 'Node23-4', id: '34', parentId: '3' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点4-1', id: '41', parentId: '4' },
    { title: '节点4-1-1', id: '411', parentId: '42' },
    { title: '节点4-1-2', id: '412', parentId: '42' },
    { title: '节点4-2', id: '42', parentId: '4' },
    { title: '节点4-3', id: '43', parentId: '4' },
    { title: '节点4-3-1', id: '431', parentId: '43' },
    { title: '节点4-3-2', id: '432', parentId: '43' },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

**多选**：演示 `tree-select` 的多选

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref([])
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  filterable: true,
  showCheckbox: true,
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
    { title: 'Node23-3', id: '33', parentId: '3' },
    { title: 'Node23-3-1', id: '331', parentId: '33' },
    { title: 'Node23-3-2', id: '332', parentId: '33' },
    { title: 'Node23-3-3', id: '333', parentId: '33' },
    { title: 'Node23-4', id: '34', parentId: '3' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点4-1', id: '41', parentId: '4' },
    { title: '节点4-1-1', id: '411', parentId: '42' },
    { title: '节点4-1-2', id: '412', parentId: '42' },
    { title: '节点4-2', id: '42', parentId: '4' },
    { title: '节点4-3', id: '43', parentId: '4' },
    { title: '节点4-3-1', id: '431', parentId: '43' },
    { title: '节点4-3-2', id: '432', parentId: '43' },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

#### 自定义过滤方法

**自定义过滤方法**：通过 `filter-config`.`filterMethod` 自定义过滤方法来重写匹配逻辑

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref([])
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  filterable: true,
  showCheckbox: true,
  filterConfig: {
    filterMethod ({ filterValue, node }) {
      // 重写为精确匹配
      return node.title === filterValue
    },
    autoExpandAll: true
  },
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
    { title: '节点3-3', id: '33', parentId: '3' },
    { title: '节点3-3-1', id: '331', parentId: '33' },
    { title: '节点3-3-2', id: '332', parentId: '33' },
    { title: '节点3-3-3', id: '333', parentId: '33' },
    { title: '节点3-4', id: '34', parentId: '3' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点4-1', id: '41', parentId: '4' },
    { title: '节点4-1-1', id: '411', parentId: '42' },
    { title: '节点4-1-2', id: '412', parentId: '42' },
    { title: '节点4-2', id: '42', parentId: '4' },
    { title: '节点4-3', id: '43', parentId: '4' },
    { title: '节点4-3-1', id: '431', parentId: '43' },
    { title: '节点4-3-2', id: '432', parentId: '43' },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

### 6. 远程搜索

#### 自动加载

**远程搜索**：通过设置 `filterable` 和 `remote` 和 `remote-config`.`queryMethod` 配置从服务端自动加载数据源

**注意事项**：需要注意远程搜索是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

// 模拟后端接口
const loadList = (searchValue: string) => {
  const treeList = [
    { title: '节点2', id: '2' },
    {
      title: '节点3',
      id: '3',
      children: [
        { title: '节点3-1', id: '31' },
        { title: '节点3-2', id: '32' },
        {
          title: '节点3-3',
          id: '33',
          children: [
            { title: '节点3-3-1', id: '331' },
            { title: '节点3-3-2', id: '332' },
            { title: '节点3-3-3', id: '333' }
          ]
        },
        { title: '节点3-4', id: '34' }
      ]
    },
    {
      title: '节点4',
      id: '4',
      children: [
        { title: '节点4-1', id: '41' },
        { title: '节点4-2', id: '42' },
        {
          title: '节点4-3',
          id: '43',
          children: [
            { title: '节点4-3-1', id: '431' },
            { title: '节点4-3-2', id: '432' }
          ]
        }
      ]
    },
    { title: '节点5', id: '5' }
  ]
  return new Promise<NodeVO[]>(resolve => {
    setTimeout(() => {
      const treeRest = searchValue
        ? XEUtils.searchTree(treeList, item => `${item.title}`.indexOf(searchValue) > -1, {
          children: 'children'
        })
        : treeList
      const listRest = XEUtils.toTreeArray(treeRest)
      resolve(listRest)
    }, 200)
  })
}

const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  filterable: true,
  remote: true,
  remoteConfig: {
    async queryMethod ({ searchValue }) {
      treeSelectOptions.options = await loadList(searchValue)
    }
  },
  optionProps: {
    label: 'title',
    value: 'id'
  },
  treeConfig: {
    transform: true,
    keyField: 'id',
    parentField: 'parentId'
  },
  options: []
})
</script>
```

### 7. 操作按钮

#### 多选按钮

**多选按钮**：通过 `show-checked-button` 启用全选按钮、`show-clear-button` 清除按钮、`show-close-button`关闭按钮等

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  showTotalButton: true,
  showCheckedButton: true,
  showClearButton: true,
  showCloseButton: true,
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
    { title: '节点3-3', id: '33', parentId: '3' },
    { title: '节点3-3-1', id: '331', parentId: '33' },
    { title: '节点3-3-2', id: '332', parentId: '33' },
    { title: '节点3-3-3', id: '333', parentId: '33' },
    { title: '节点3-4', id: '34', parentId: '3' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点4-1', id: '41', parentId: '4' },
    { title: '节点4-1-1', id: '411', parentId: '42' },
    { title: '节点4-1-2', id: '412', parentId: '42' },
    { title: '节点4-2', id: '42', parentId: '4' },
    { title: '节点4-3', id: '43', parentId: '4' },
    { title: '节点4-3-1', id: '431', parentId: '43' },
    { title: '节点4-3-2', id: '432', parentId: '43' },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

**自动关闭**：通过 `checked-closable`, `clear-closable` 设置点击操作按钮后自动关闭

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  showTotalButton: true,
  showCheckedButton: true,
  showClearButton: true,
  checkedClosable: true,
  clearClosable: true,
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
    { title: '节点3-3', id: '33', parentId: '3' },
    { title: '节点3-3-1', id: '331', parentId: '33' },
    { title: '节点3-3-2', id: '332', parentId: '33' },
    { title: '节点3-3-3', id: '333', parentId: '33' },
    { title: '节点3-4', id: '34', parentId: '3' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点4-1', id: '41', parentId: '4' },
    { title: '节点4-1-1', id: '411', parentId: '42' },
    { title: '节点4-1-2', id: '412', parentId: '42' },
    { title: '节点4-2', id: '42', parentId: '4' },
    { title: '节点4-3', id: '43', parentId: '4' },
    { title: '节点4-3-1', id: '431', parentId: '43' },
    { title: '节点4-3-2', id: '432', parentId: '43' },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

#### 展开收起按钮

**全部按钮**：通过 `show-expand-button` 启用展开与收起按钮

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  filterable: true,
  showTotalButton: true,
  showCheckedButton: true,
  showClearButton: true,
  showExpandButton: true,
  showCloseButton: true,
  showCheckbox: true,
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
    { title: '节点3-3', id: '33', parentId: '3' },
    { title: '节点3-3-1', id: '331', parentId: '33' },
    { title: '节点3-3-2', id: '332', parentId: '33' },
    { title: '节点3-3-3', id: '333', parentId: '33' },
    { title: '节点3-4', id: '34', parentId: '3' },
    { title: '节点4', id: '4', parentId: null },
    { title: '节点4-1', id: '41', parentId: '4' },
    { title: '节点4-1-1', id: '411', parentId: '42' },
    { title: '节点4-1-2', id: '412', parentId: '42' },
    { title: '节点4-2', id: '42', parentId: '4' },
    { title: '节点4-3', id: '43', parentId: '4' },
    { title: '节点4-3-1', id: '431', parentId: '43' },
    { title: '节点4-3-2', id: '432', parentId: '43' },
    { title: '节点5', id: '5', parentId: null }
  ]
})
</script>
```

### 8. 懒加载

#### 加载子节点

**懒加载**：通过 `tree-config`.`lazy` 和 `has-child-field` 指定 当前节点是否使用异步加载，当点击展开时会自动调用 `lazy`.`load-method` 去加载子节点

**注意事项**：需要注意懒加载是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList" :tree-config="treeConfig" clearable></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  hasChild?: boolean
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  lazy: true,
  loadMethod ({ node }) {
    return getNodeListApi(node)
  }
})

const treeList = ref<VxeTreeSelectPropTypes.Options>([
  { label: '节点2', value: '节点2', hasChild: true },
  { label: '节点3', value: '节点3', hasChild: true },
  { label: '节点4', value: '节点4', hasChild: true },
  { label: '节点5', value: '节点5', hasChild: false }
])

let treeKey = 1
const getNodeListApi = (node: any) => {
  return new Promise<NodeVO[]>(resolve => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { label: `节点${node.value}-${treeKey}`, value: `节点${node.value}-${treeKey}`, hasChild: Math.random() * 10 < 6 },
        { label: `节点${node.value}-${treeKey + 1}`, value: `节点${node.value}-${treeKey + 1}`, hasChild: Math.random() * 10 < 6 }
      ])
      treeKey += 2
    }, 500)
  })
}
</script>
```

#### 多选

**多选**：通过 `multiple` 启用多选

**注意事项**：需要注意懒加载是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList" :tree-config="treeConfig" multiple clearable></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  hasChild?: boolean
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  lazy: true,
  loadMethod ({ node }) {
    return getNodeListApi(node)
  }
})

const treeList = ref<VxeTreeSelectPropTypes.Options>([
  { label: '节点2', value: '节点2', hasChild: true },
  { label: '节点3', value: '节点3', hasChild: true },
  { label: '节点4', value: '节点4', hasChild: true },
  { label: '节点5', value: '节点5', hasChild: false }
])

let treeKey = 1
const getNodeListApi = (node: any) => {
  return new Promise<NodeVO[]>(resolve => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { label: `节点${node.value}-${treeKey}`, value: `节点${node.value}-${treeKey}`, hasChild: Math.random() * 10 < 6 },
        { label: `节点${node.value}-${treeKey + 1}`, value: `节点${node.value}-${treeKey + 1}`, hasChild: Math.random() * 10 < 6 }
      ])
      treeKey += 2
    }, 500)
  })
}
</script>
```

#### 处理回显

**处理回显**：当启用懒加载由于数据未被加载无法回显，可以通过设置 `lazy-options` 来将指定节点放入用来回显

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList" :lazy-options="lazyList" :tree-config="treeConfig" multiple clearable></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  label: string
  value: string
  hasChild?: boolean
}

const val1 = ref(['4-2'])

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  lazy: true,
  loadMethod ({ node }) {
    return getNodeListApi(node)
  }
})

const treeList = ref<VxeTreeSelectPropTypes.Options>([
  { label: '节点2', value: '2', hasChild: true },
  { label: '节点3', value: '3', hasChild: true },
  { label: '节点4', value: '4', hasChild: true },
  { label: '节点5', value: '5', hasChild: false }
])

const lazyList = ref<VxeTreeSelectPropTypes.Options>([
  { label: '节点4-2', value: '4-2' }
])

let treeKey = 1
const getNodeListApi = (node: any) => {
  return new Promise<NodeVO[]>(resolve => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { label: `节点${node.value}-${treeKey}`, value: `节点${node.value}-${treeKey}`, hasChild: Math.random() * 10 < 6 },
        { label: `节点${node.value}-${treeKey + 1}`, value: `节点${node.value}-${treeKey + 1}`, hasChild: Math.random() * 10 < 6 }
      ])
      treeKey += 2
    }, 500)
  })
}
</script>
```

### 9. 虚拟滚动 - 海量数据

#### 纵向虚拟滚动

**虚拟滚动**：支持流畅的加载大量数据

**小提示**：由于是可视区渲染，所以可能会造成视觉上宽度忽长忽短，建议设置 `popup-config` 宽度以保持最佳视觉体验

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  name: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  showTotalButton: true,
  showCheckedButton: true,
  showClearButton: true,
  showExpandButton: true,
  optionProps: {
    label: 'name',
    value: 'id'
  },
  treeConfig: {
    transform: true,
    keyField: 'id',
    parentField: 'parentId'
  },
  options: []
})

const loadList = () => {
  treeSelectOptions.loading = true
  fetch('https://vxeui.com/resource/json/provinces_list.json').then(res => res.json()).then((data: NodeVO[]) => {
    treeSelectOptions.loading = false
    treeSelectOptions.options = data
  })
}

loadList()
</script>
```

#### 可过滤

**可过滤**：演示 `tree-select` 的可过滤

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" v-bind="treeSelectOptions"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectProps } from 'vxe-pc-ui'

interface NodeVO {
  name: string
  id: string
  parentId?: string | null
}

const val1 = ref()
const treeSelectOptions = reactive<VxeTreeSelectProps<NodeVO>>({
  multiple: true,
  filterable: true,
  showCheckbox: true,
  showTotalButton: true,
  showCheckedButton: true,
  showClearButton: true,
  showExpandButton: true,
  optionProps: {
    label: 'name',
    value: 'id'
  },
  treeConfig: {
    transform: true,
    keyField: 'id',
    parentField: 'parentId'
  },
  options: []
})

const loadList = () => {
  treeSelectOptions.loading = true
  fetch('https://vxeui.com/resource/json/provinces_list.json').then(res => res.json()).then((data: NodeVO[]) => {
    treeSelectOptions.loading = false
    treeSelectOptions.options = data
  })
}

loadList()
</script>
```

### 10. 自定义插槽模板

#### 自定义头部模板

**自定义头部槽模板**：通过自定义插槽实现头部槽模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
      <template #header>
        <vxe-notice-bar loop style="background: orange;">自定义头部区域</vxe-notice-bar>
      </template>
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId'
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

#### 自定义尾部模板

**自定义尾部槽模板**：通过自定义插槽实现尾部槽模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
      <template #footer>
        <vxe-notice-bar loop style="background: dodgerblue;">自定义尾部区域</vxe-notice-bar>
      </template>
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId'
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

#### 自定义树节点标题模板

**自定义树节点标题插槽模板**：通过 `tree-config`.`slots`.`title` 来定义树节点标题插槽模板

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
      <template #treeTitle="{ node }">
        <vxe-icon status="success" name="chart-bar-y"></vxe-icon>
        <span>{{ node.title }}</span>
        <vxe-icon status="error" name="warning-triangle"></vxe-icon>
      </template>
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId',
  slots: {
    title: 'treeTitle'
  }
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

#### 自定义树节点图标模板

**自定义树节点图标插槽模板**：通过 `tree-config`.`slots`.`icon` 来定义树节点图标插槽模板

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
      <template #treeIcon="{ isExpand }">
        <vxe-icon v-if="isExpand" status="success" name="square-minus"></vxe-icon>
        <vxe-icon v-else status="error" name="square-plus"></vxe-icon>
      </template>
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId',
  slots: {
    icon: 'treeIcon'
  }
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

#### 自定义树节点右侧模板

**自定义树节点右侧插槽模板**：通过 `tree-config`.`slots`.`extra` 来定义树节点右侧插槽模板

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      :tree-config="treeConfig"
      :options="treeList"
      :option-props="{label: 'title', value: 'id'}"
    >
      <template #treeExtra>
        <vxe-link href="https://vxeui.com/" status="primary">详情</vxe-link>
      </template>
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const val1 = ref()

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  transform: true,
  keyField: 'id',
  parentField: 'parentId',
  slots: {
    extra: 'treeExtra'
  }
})

const treeList = ref<NodeVO[]>([
  { title: '节点2', id: '2', parentId: null },
  { title: '节点3', id: '3', parentId: null },
  { title: '节点3-1', id: '31', parentId: '3' },
  { title: '节点3-2', id: '32', parentId: '3' },
  { title: '节点3-2-1', id: '321', parentId: '32' },
  { title: '节点3-2-2', id: '322', parentId: '32' },
  { title: '节点3-3', id: '33', parentId: '3' },
  { title: '节点3-3-1', id: '331', parentId: '33' },
  { title: '节点3-3-2', id: '332', parentId: '33' },
  { title: '节点3-3-3', id: '333', parentId: '33' },
  { title: '节点3-4', id: '34', parentId: '3' },
  { title: '节点4', id: '4', parentId: null },
  { title: '节点4-1', id: '41', parentId: '4' },
  { title: '节点4-1-1', id: '411', parentId: '42' },
  { title: '节点4-1-2', id: '412', parentId: '42' },
  { title: '节点4-2', id: '42', parentId: '4' },
  { title: '节点4-3', id: '43', parentId: '4' },
  { title: '节点4-3-1', id: '431', parentId: '43' },
  { title: '节点4-3-2', id: '432', parentId: '43' },
  { title: '节点5', id: '5', parentId: null }
])
</script>
```

### 11. 功能示例

#### 省市区

**省市区**：演示 `tree-select` 的省市区

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList" :option-props="{value: 'id', label: 'name'}" filterable clearable></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref(1202)
const treeList = ref<VxeTreeSelectPropTypes.Options>([])

const loadList = () => {
  fetch('https://vxeui.com/resource/json/provinces_list.json').then(res => res.json()).then((data) => {
    treeList.value = XEUtils.toArrayTree(data, { key: 'id', parentKey: 'parentId' })
  })
}

loadList()
</script>
```

**只能选择到最后一级**：演示 `tree-select` 的只能选择到最后一级

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      show-radio
      filterable
      clearable
      show-checked-button
      show-clear-button
      show-total-button
      show-close-button
      show-expand-button
      show-full-label
      :options="treeList"
      :tree-config="treeConfig"
      :option-props="{value: 'id', label: 'name'}"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref(1202)
const treeList = ref<VxeTreeSelectPropTypes.Options>([])

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  trigger: 'node',
  radioConfig: {
    checkMode: 'last'
  }
})

const loadList = () => {
  fetch('https://vxeui.com/resource/json/provinces_list.json').then(res => res.json()).then((data) => {
    treeList.value = XEUtils.toArrayTree(data, { key: 'id', parentKey: 'parentId' })
  })
}

loadList()
</script>
```

**多选**：通过 `multiple` 开启多选模式

```vue
<template>
  <div>
    <vxe-tree-select
      v-model="val1"
      multiple
      show-checkbox
      filterable
      clearable
      show-checked-button
      show-clear-button
      show-total-button
      show-close-button
      show-expand-button
      show-full-label
      :options="treeList"
      :tree-config="treeConfig"
      :option-props="{value: 'id', label: 'name'}"
    >
    </vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref([1202])
const treeList = ref<VxeTreeSelectPropTypes.Options>([])

const treeConfig = reactive<VxeTreeSelectPropTypes.TreeConfig>({
  trigger: 'node',
  radioConfig: {
    checkMode: 'last'
  }
})

const loadList = () => {
  fetch('https://vxeui.com/resource/json/provinces_list.json').then(res => res.json()).then((data) => {
    treeList.value = XEUtils.toArrayTree(data, { key: 'id', parentKey: 'parentId' })
  })
}

loadList()
</script>
```

### 12. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" :options="treeList" permission-code="HomePage" title="有权限"></vxe-tree-select>
    <vxe-tree-select v-model="val2" :options="treeList" permission-code="AddUserBtn1" title="权限被禁用"></vxe-tree-select>
    <vxe-tree-select v-model="val3" :options="treeList" permission-code="UserDownloadPage" title="无权限显示"></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const val1 = ref()
const val2 = ref()
const val3 = ref()

const treeList = ref<VxeTreeSelectPropTypes.Options>([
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
          { label: '节点3-3-2', value: '332' },
          { label: '节点3-3-3', value: '333' }
        ]
      },
      { label: '节点3-4', value: '34' }
    ]
  },
  {
    label: '节点4',
    value: '4',
    children: [
      { label: '节点4-1', value: '41' },
      { label: '节点4-2', value: '42' },
      {
        label: '节点4-3',
        value: '43',
        children: [
          { label: '节点4-3-1', value: '431' },
          { label: '节点4-3-2', value: '432' }
        ]
      }
    ]
  },
  { label: '节点5', value: '5' }
])
</script>
```

### 13. 空状态
**空状态**：通过 `empty-text` 设置空数据时显示的文字，或通过 #empty 插槽自定义空数据模板

```vue
<template>
  <div>
    <vxe-tree-select placeholder="请选择" :options="[]" empty-text="暂无数据" style="margin-bottom: 8px;"></vxe-tree-select>
    <vxe-tree-select placeholder="请选择" :options="[]">
      <template #empty>
        <div>自定义空数据模板</div>
      </template>
    </vxe-tree-select>
  </div>
</template>
```


### 14. 最大可选数量
**最大可选数量**：通过 `max` 限制最大可选数量，支持逐项勾选、级联勾选及全选，超出时提示并保留前 max 项

```vue
<template>
  <div>
    <vxe-tree-select v-model="val1" placeholder="最多选择 2 项" :options="treeList" :max="2" multiple show-checkbox show-checked-button clearable></vxe-tree-select>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreeSelectPropTypes } from 'vxe-pc-ui'

const val1 = ref([])

const treeList = ref<VxeTreeSelectPropTypes.Options>([
  { label: '节点2', value: '2' },
  {
    label: '节点3',
    value: '3',
    children: [
      { label: '节点3-1', value: '31' },
      { label: '节点3-2', value: '32' },
      { label: '节点3-3', value: '33' }
    ]
  },
  { label: '节点4', value: '4' },
  { label: '节点5', value: '5' }
])
</script>
```

## API

### vxe-tree-select Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| multiple | boolean |  | false |  | 是否多选 |  |
| clearable | boolean |  | false |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string | 请选择 |  |  | 当值为空时，显示的占位符 |  |
| show-total-button | boolean | false |  | 4.7.6 | 是否显示已选数量按钮 |  |
| show-checked-button | boolean | false |  | 4.7.6 | 是否显示全选按钮 |  |
| show-clear-button | boolean | false |  | 4.7.6 | 是否显示清除按钮 |  |
| show-expand-button | boolean | false |  | 4.7.6 | 是否显示展开与收起按钮 |  |
| class-name | string \| (({}) => string) |  |  |  | 附加 className |  |
| popup-class-name | string \| (({}) => string) |  |  |  | 不建议使用，请使用 popup-config.className | ⚠️不建议使用 |
| disabled | boolean | false |  |  | 是否禁用 |  |
| show-radio | boolean | false |  | 4.15.1 | 是否显示单选框 |  |
| radio-config | object |  |  | 4.15.12 | 单选框配置项 |  |
| radio-config.strict | boolean |  |  |  | 严格模式，选中后不能取消 |  |
| radio-config.highlight | boolean |  |  |  | 高亮选中行 |  |
| radio-config.showIcon | boolean |  |  |  | 显示图标 |  |
| radio-config.trigger | string |  | default,node |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| radio-config.visibleMode | string | 4.14.21 | all,first,last |  | 节点显示方式 |  |
| radio-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 radio 是否显示 |  |
| radio-config.checkMode | string | 4.14.21 | all,first,last |  | 节点可选中方式 |  |
| radio-config.checkMethod | ({ node }) => boolean |  |  |  | 是否允许选中的方法，该方法的返回值用来决定这一行的 radio 是否可以选中 |  |
| show-checkbox | boolean | false |  | 4.15.1 | 是否显示复选框 |  |
| checkbox-config | object |  |  | 4.15.12 | 复选框配置项 |  |
| checkbox-config.checkStrictly | boolean | false |  |  |  |  |
| checkbox-config.highlight | boolean | false |  |  | 高亮勾选行 |  |
| checkbox-config.showIcon | boolean |  |  |  | 显示图标 |  |
| checkbox-config.trigger | string |  | default,node |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| checkbox-config.visibleMode | string | 4.14.21 | all,first,last |  | 节点显示方式 |  |
| checkbox-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 checkbox 是否显示 |  |
| checkbox-config.checkMode | string | 4.14.21 | all,first,last |  | 节点可选中方式 |  |
| checkbox-config.checkMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 checkbox 是否可以勾选 |  |
| checkbox-config.nodeStyle |  |  |  | 4.14.9 | 设置节点的样式 |  |
| checkbox-config.nodeStyle.indeterminateColor | string |  |  |  | 设置半选节点的字体颜色 |  |
| checkbox-config.nodeStyle.checkedColor | string |  |  |  | 设置选中节点的字体颜色 |  |
| show-full-label | boolean | false |  | 4.14.19 | 输入框中是否显示选中值的完整路径 |  |
| separator | string | / |  | 4.14.19 | 用于分隔选项的字符 |  |
| prefix-icon | string |  |  |  | 前缀图标 |  |
| placement | string | bottom | top, bottom |  | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| filterable | boolean | false |  | 4.7.6 | 是否启用过滤功能 |  |
| filter-config | object |  |  | 4.7.6 | 搜索配置项 |  |
| filter-config.clearOnClose | boolean | false |  | 4.16.27 | 是否在关闭下拉面板时自动清空筛选条件 |  |
| filter-config.autoExpandAll | boolean | true |  |  | 触发过滤时是否自动展开与收起全部节点 |  |
| filter-config.filterMethod | (params: { node, filterValue }) => boolean |  |  |  | 自定义查找方法，当触发过滤时会调用该函数，返回是否有效 |  |
| filter-config.beforeFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之前的方法 |  |
| filter-config.afterFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之后的方法 |  |
| lazy-options | any[] |  |  | 4.9.32 | 当使用懒加载或其他方式渲染绑定的值为不存在的数据，无法正确回显时可以使用该参数，允许使用额外的选项列表用来回显数据 |  |
| options | any[] |  |  |  | 下拉选项列表 |  |
| option-props | any | { value, label, children } |  |  | 选项属性参数配置 |  |
| z-index | number |  |  | 4.9.21 | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| popup-config | any |  |  | 4.7.95 | 下拉面板配置项 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.width | number \| string |  |  |  | 宽度 |  |
| popup-config.height | number \| string |  |  |  | 高度 |  |
| popup-config.zIndex | number \| string |  |  | 4.11.45 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  | 4.12.0 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 附加 className |  |
| auto-close | boolean | false |  | 4.7.6 | 已废弃，被 checked-closable, clear-closable 替换 | ❌ 已废弃 |
| checked-closable | boolean | false |  | 4.14.18 | 点击全选按钮是否自动关闭下拉面板 |  |
| clear-closable | boolean | false |  | 4.14.18 | 点击清除按钮是否自动关闭下拉面板 |  |
| tree-config | any |  |  |  | 树形结构配置项 |  |
| tree-config.showOverflow | boolean | true |  |  |  |  |
| tree-config.emptyText | string |  |  | 4.16.9 |  |  |
| tree-config.titleField | string | title |  |  |  |  |
| tree-config.valueField | string |  |  | 4.0.94 |  |  |
| tree-config.keyField | string | id |  |  |  |  |
| tree-config.childrenField | string | children |  |  |  |  |
| tree-config.parentField | string | parentId |  |  |  |  |
| tree-config.hasChildField | string | hasChild |  | 4.0.63 |  |  |
| tree-config.transform | boolean | false |  | 4.0.63 |  |  |
| tree-config.drag | boolean | false |  | 4.11.0 |  |  |
| tree-config.isCurrent | boolean | false |  |  |  | ❌ 已废弃 |
| tree-config.isHover | boolean | false |  |  |  | ❌ 已废弃 |
| tree-config.showLine | boolean | false |  |  |  |  |
| tree-config.lineConfig |  |  |  | 4.21.1 |  |  |
| tree-config.lineConfig.showRootLine | boolean | true |  |  |  |  |
| tree-config.lineConfig.lineType | string | solid | solid,dashed,dotted |  |  |  |
| tree-config.lineConfig.lineWidth | number |  |  |  |  |  |
| tree-config.lineConfig.lineColor | string |  |  |  |  |  |
| tree-config.accordion | boolean | false |  |  |  |  |
| tree-config.trigger | string | default | default,node | 4.0.60 |  |  |
| tree-config.indent | number | 20 |  |  |  |  |
| tree-config.expandAll | boolean | false |  | 4.5.21 |  |  |
| tree-config.expandNodeKeys | string[] |  |  | 4.9.32 |  |  |
| tree-config.nodeConfig | any |  |  | 4.0.93 |  |  |
| tree-config.nodeConfig.isHover | boolean | false |  |  |  |  |
| tree-config.nodeConfig.isCurrent | boolean | false |  |  |  |  |
| tree-config.nodeConfig.currentMethod | ({ node }) => boolean |  |  |  |  |  |
| tree-config.nodeConfig.trigger | string | default | default, parent, child |  |  |  |
| tree-config.sortConfig |  |  |  | 4.20.39 |  |  |
| tree-config.sortConfig.enabled | boolean | false |  |  |  |  |
| tree-config.sortConfig.defaultSort |  |  |  |  |  |  |
| tree-config.sortConfig.defaultSort.field | string |  |  |  |  |  |
| tree-config.sortConfig.defaultSort.order | string |  | asc,desc |  |  |  |
| tree-config.sortConfig.sortMethod | ({ data }) => any[] |  |  |  |  |  |
| tree-config.dragConfig | any |  |  | 4.11.0 |  |  |
| tree-config.dragConfig.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |  |
| tree-config.dragConfig.showDragTip | boolean | true |  |  | 显示拖拽提示，拖拽过程中显示信息 |  |
| tree-config.dragConfig.trigger | string | default | default,node |  | 触发拖拽方式 |  |
| tree-config.dragConfig.isPeerDrag | boolean | false |  |  | 只对 tree-config 启用有效，是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |  |
| tree-config.dragConfig.isCrossDrag | boolean | false |  |  | 只对 tree-config 启用有效，是否允许同级/跨层行拖拽，用于树结构，启用后允许跨层级拖拽（除了上级拖到子级） |  |
| tree-config.dragConfig.isToChildDrag | boolean | false |  |  | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许拖拽成目标行的子级 |  |
| tree-config.dragConfig.isSelfToChildDrag | boolean | false |  |  | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许将自己拖拽到子级行中 |  |
| tree-config.dragConfig.isCrossTreeDrag | boolean | false |  |  | 是否允许在不同树之间进行拖拽 |  |
| tree-config.dragConfig.isAutoLazyLoadToChild | boolean | false |  | 4.21.10 | 需要 isToChildDrag 启用有效，只对 lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级；如果已设置 isAutoExpandToChild 则该属性会被忽略 |  |
| tree-config.dragConfig.isAutoExpandToChild | boolean | false |  | 4.21.10 | 需要 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |  |
| tree-config.dragConfig.showGuidesStatus | boolean | true |  |  | 是否显示拖拽辅助状态显示 |  |
| tree-config.dragConfig.disabledMethod | ({ node }) => boolean |  |  |  | 是否禁用拖拽按钮 |  |
| tree-config.dragConfig.visibleMethod | ({ node }) => boolean |  |  |  | 是否显示拖拽按钮 |  |
| tree-config.dragConfig.animation | boolean | true |  |  | 是否显示拖拽动画 |  |
| tree-config.dragConfig.dragStartMethod | ({ node }) => boolean |  |  |  |  |  |
| tree-config.dragConfig.dragEndMethod | ({ newNode, oldNode, dragNode, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  |  |  |
| tree-config.dragConfig.dragToChildMethod | ({ newNode, oldNode, dragNode, dragPos, dragToChild }) => boolean |  |  | 4.12.10 |  |  |
| tree-config.dragConfig.tooltipMethod | ({ node }) => string |  |  |  |  |  |
| tree-config.showRadio | boolean | false |  |  |  |  |
| tree-config.radioConfig | any |  |  | 4.0.60 |  |  |
| tree-config.radioConfig.strict | boolean |  |  |  |  |  |
| tree-config.radioConfig.highlight | boolean |  |  |  |  |  |
| tree-config.radioConfig.showIcon | boolean |  |  |  |  |  |
| tree-config.radioConfig.trigger | string |  | default,node |  |  |  |
| tree-config.radioConfig.visibleMode | string | 4.14.21 | all,first,last |  |  |  |
| tree-config.radioConfig.visibleMethod | ({ node }) => boolean |  |  |  |  |  |
| tree-config.radioConfig.checkMode | string | 4.14.21 | all,first,last |  |  |  |
| tree-config.radioConfig.checkMethod | ({ node }) => boolean |  |  |  |  |  |
| tree-config.showCheckbox | boolean | false |  |  |  |  |
| tree-config.checkboxConfig | any |  |  | 4.0.60 |  |  |
| tree-config.checkboxConfig.checkStrictly | boolean | false |  |  |  |  |
| tree-config.checkboxConfig.highlight | boolean | false |  |  |  |  |
| tree-config.checkboxConfig.showIcon | boolean |  |  |  |  |  |
| tree-config.checkboxConfig.trigger | string |  | default,node |  |  |  |
| tree-config.checkboxConfig.visibleMode | string | 4.14.21 | all,first,last |  |  |  |
| tree-config.checkboxConfig.visibleMethod | ({ node }) => boolean |  |  |  |  |  |
| tree-config.checkboxConfig.checkMode | string | 4.14.21 | all,first,last |  |  |  |
| tree-config.checkboxConfig.checkMethod | ({ node }) => boolean |  |  |  |  |  |
| tree-config.checkboxConfig.nodeStyle |  |  |  | 4.14.9 |  |  |
| tree-config.checkboxConfig.nodeStyle.indeterminateColor | string |  |  |  |  |  |
| tree-config.checkboxConfig.nodeStyle.checkedColor | string |  |  |  |  |  |
| tree-config.rootValues | (string \| number)[] |  |  | 4.14.6 |  |  |
| tree-config.rootParentValue | string \| number |  |  | 4.14.6 |  |  |
| tree-config.lazy | boolean | false |  | 4.0.63 |  |  |
| tree-config.visibleMethod | ({ node }) => boolean |  |  | 4.15.27 | 该方法的返回值用来决定当节点是否显示树展开按钮 |  |
| tree-config.toggleMethod | (params: { node }) => boolean |  |  |  |  |  |
| tree-config.tooltipConfig | any | 继承 setConfig.table.tooltipConfig |  |  |  |  |
| tree-config.tooltipConfig.mode | string | tooltip | ellipsis,title,tooltip |  |  |  |
| tree-config.tooltipConfig.showAll | boolean | false |  |  |  |  |
| tree-config.tooltipConfig.contentMethod | (params: { node }) => string |  |  |  |  |  |
| tree-config.tooltipConfig.theme | string |  | dark, light | 4.20.7 |  |  |
| tree-config.tooltipConfig.width | number \| string |  |  |  |  |  |
| tree-config.tooltipConfig.height | number \| string |  |  |  |  |  |
| tree-config.tooltipConfig.minWidth | number \| string |  |  |  |  |  |
| tree-config.tooltipConfig.minHeight | number \| string |  |  |  |  |  |
| tree-config.tooltipConfig.maxWidth | number \| string |  |  |  |  |  |
| tree-config.tooltipConfig.maxHeight | number \| string |  |  |  |  |  |
| tree-config.loadMethod | (params: { node }) => Promise<any[]> |  |  | 4.0.63 |  |  |
| tree-config.showIcon | boolean |  |  |  |  |  |
| tree-config.iconOpen | string |  |  |  |  |  |
| tree-config.iconClose | string |  |  |  |  |  |
| tree-config.iconLoaded | string |  |  |  |  |  |
| tree-config.menuConfig |  |  |  | 4.12.0 |  |  |
| tree-config.menuConfig.enabled | boolean | false |  |  |  |  |
| tree-config.menuConfig.options |  |  |  |  |  |  |
| tree-config.menuConfig.options.code | string |  |  |  |  |  |
| tree-config.menuConfig.options.name | string |  |  |  |  |  |
| tree-config.menuConfig.options.permissionCode | string |  |  | 4.21.26 |  |  |
| tree-config.menuConfig.options.prefixConfig |  |  |  |  |  |  |
| tree-config.menuConfig.options.prefixConfig.icon | string |  |  |  |  |  |
| tree-config.menuConfig.options.prefixConfig.content | string |  |  |  |  |  |
| tree-config.menuConfig.options.prefixConfig.className | string |  |  |  |  |  |
| tree-config.menuConfig.options.prefixIcon | string |  |  |  |  |  |
| tree-config.menuConfig.options.suffixConfig |  |  |  |  |  |  |
| tree-config.menuConfig.options.suffixConfig.icon | string |  |  |  |  |  |
| tree-config.menuConfig.options.suffixConfig.content | string |  |  |  |  |  |
| tree-config.menuConfig.options.suffixConfig.className | string |  |  |  |  |  |
| tree-config.menuConfig.options.suffixIcon | string |  |  |  |  |  |
| tree-config.menuConfig.options.className | string |  |  |  |  |  |
| tree-config.menuConfig.options.loading | boolean | false |  |  |  |  |
| tree-config.menuConfig.options.visible | boolean | true |  |  |  |  |
| tree-config.menuConfig.options.disabled | boolean | false |  |  |  |  |
| tree-config.menuConfig.options.children | array |  |  |  |  |  |
| tree-config.menuConfig.options.children[].code | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].name | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].permissionCode | string |  |  | 4.21.26 |  |  |
| tree-config.menuConfig.options.children[].prefixConfig |  |  |  |  |  |  |
| tree-config.menuConfig.options.children[].prefixConfig.icon | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].prefixConfig.content | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].prefixConfig.className | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].prefixIcon | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].suffixConfig |  |  |  |  |  |  |
| tree-config.menuConfig.options.children[].suffixConfig.icon | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].suffixConfig.content | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].suffixConfig.className | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].suffixIcon | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].className | string |  |  |  |  |  |
| tree-config.menuConfig.options.children[].loading | boolean | false |  |  |  |  |
| tree-config.menuConfig.options.children[].visible | boolean | true |  |  |  |  |
| tree-config.menuConfig.options.children[].disabled | boolean | false |  |  |  |  |
| tree-config.menuConfig.options.children[].params | any |  |  |  |  |  |
| tree-config.menuConfig.options.children[].slots |  |  |  |  |  |  |
| tree-config.menuConfig.options.children[].slots.content |  | { option } |  |  |  |  |
| tree-config.menuConfig.options.params | any |  |  |  |  |  |
| tree-config.menuConfig.options.slots |  |  |  |  |  |  |
| tree-config.menuConfig.options.slots.content |  | { option } |  |  |  |  |
| tree-config.menuConfig.visibleMethod | ({ node, options }) => boolean |  |  |  |  |  |
| tree-config.useScrollbar | boolean | false |  | 4.20.1 |  |  |
| tree-config.scrollbarConfig |  |  |  | 4.20.1 |  |  |
| tree-config.scrollbarConfig.width | number \| string |  |  | 4.20.1 |  |  |
| tree-config.scrollbarConfig.height | number \| string |  |  | 4.20.1 |  |  |
| tree-config.scrollbarConfig.padding | boolean | false |  | 4.19.5 |  |  |
| tree-config.scrollbarConfig.autoHide | boolean | false |  | 4.20.1 |  |  |
| tree-config.scrollbarConfig.fluentOverlay | boolean | false |  | 4.20.12 |  |  |
| tree-config.scrollbarConfig.visible | boolean | true |  | 4.20.1 |  |  |
| tree-config.scrollbarConfig.xConfig |  |  |  |  |  |  |
| tree-config.scrollbarConfig.xConfig.height | number |  |  |  |  |  |
| tree-config.scrollbarConfig.xConfig.autoHide | boolean | false |  |  |  |  |
| tree-config.scrollbarConfig.xConfig.visible | boolean | true |  |  |  |  |
| tree-config.scrollbarConfig.xConfig.position | top,bottom | bottom |  | 4.19.5 |  |  |
| tree-config.scrollbarConfig.xConfig.threshold | number | 1 |  |  |  |  |
| tree-config.scrollbarConfig.yConfig |  |  |  |  |  |  |
| tree-config.scrollbarConfig.yConfig.width | number |  |  |  |  |  |
| tree-config.scrollbarConfig.yConfig.autoHide | boolean | false |  |  |  |  |
| tree-config.scrollbarConfig.yConfig.visible | boolean | true |  |  |  |  |
| tree-config.scrollbarConfig.yConfig.position | left,right | right |  | 4.19.5 |  |  |
| tree-config.scrollbarConfig.yConfig.threshold | number | 1 |  |  |  |  |
| tree-config.slots |  |  |  | 4.11.37 | 自定义树节点插槽模板 |  |
| tree-config.slots.title |  | { node, isExpand } |  | 4.0.60 | 自定义树节点标题的模板 |  |
| tree-config.slots.icon |  | { node, isExpand } |  | 4.5.19 | 自定义树节点图标模板 |  |
| tree-config.slots.extra |  | { node, isExpand } |  | 4.0.62 | 自定义树节点右侧模板 |  |
| transfer | boolean | 默认 false，继承 setConfig.treeSelect.transfer |  |  | 不建议使用，请使用 popup-config.transfer | ⚠️不建议使用 |
| menu-config | VxeTreeSelectPropTypes.MenuConfig |  |  | 4.12.0 | 右键菜单配置项 |  |
| menu-config.enabled | boolean | false |  |  | 是否启用 |  |
| menu-config.options |  |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 4.21.26 |  |  |
| menu-config.options.prefixConfig |  |  |  |  |  |  |
| menu-config.options.prefixConfig.icon | string |  |  |  |  |  |
| menu-config.options.prefixConfig.content | string |  |  |  |  |  |
| menu-config.options.prefixConfig.className | string |  |  |  |  |  |
| menu-config.options.prefixIcon | string |  |  |  |  |  |
| menu-config.options.suffixConfig |  |  |  |  |  |  |
| menu-config.options.suffixConfig.icon | string |  |  |  |  |  |
| menu-config.options.suffixConfig.content | string |  |  |  |  |  |
| menu-config.options.suffixConfig.className | string |  |  |  |  |  |
| menu-config.options.suffixIcon | string |  |  |  |  |  |
| menu-config.options.className | string |  |  |  |  |  |
| menu-config.options.loading | boolean | false |  |  |  |  |
| menu-config.options.visible | boolean | true |  |  |  |  |
| menu-config.options.disabled | boolean | false |  |  |  |  |
| menu-config.options.children | array |  |  |  |  |  |
| menu-config.options.children[].code | string |  |  |  |  |  |
| menu-config.options.children[].name | string |  |  |  |  |  |
| menu-config.options.children[].permissionCode | string |  |  | 4.21.26 |  |  |
| menu-config.options.children[].prefixConfig |  |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.icon | string |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.content | string |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.className | string |  |  |  |  |  |
| menu-config.options.children[].prefixIcon | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig |  |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.icon | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.content | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.className | string |  |  |  |  |  |
| menu-config.options.children[].suffixIcon | string |  |  |  |  |  |
| menu-config.options.children[].className | string |  |  |  |  |  |
| menu-config.options.children[].loading | boolean | false |  |  |  |  |
| menu-config.options.children[].visible | boolean | true |  |  |  |  |
| menu-config.options.children[].disabled | boolean | false |  |  |  |  |
| menu-config.options.children[].params | any |  |  |  |  |  |
| menu-config.options.children[].slots |  |  |  |  |  |  |
| menu-config.options.children[].slots.content |  | { option } |  |  |  |  |
| menu-config.options.params | any |  |  |  |  |  |
| menu-config.options.slots |  |  |  |  |  |  |
| menu-config.options.slots.content |  | { option } |  |  |  |  |
| menu-config.visibleMethod | ({ node, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |  |
| empty-text | string |  |  | 4.22.3 | 当没有选项时，显示的文字 |  |
| max | string \| number |  |  | 4.22.3 | 限制最大可选数量，默认无限制 |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-tree-select Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| header |  | {} |  |  | 自定义头部模板 |
| footer |  | {} |  |  | 自定义尾部模板 |
| empty |  | {} |  | 4.22.3 | 自定义空数据时显示模板 |

### vxe-tree-select Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, node, $event } |  |  | 在值发生改变时触发该事件 |
| node-menu |  | { node, $event } |  | 4.11.33 | 在该节点中右键时会触发该事件 |
| menu-click |  | { node, menu, $event } |  | 4.11.33 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |
| visible-change |  | { visible } |  | 4.14.18 | 下拉面板显示或隐藏时会触发该事件 |
