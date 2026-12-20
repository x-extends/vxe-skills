---
name: vxe-tree
description: 基于 vxe-pc-ui 的 Vue 3 树形组件代码。当用户要求使用 vxe-tree 创建层级树结构时使用，支持扁平数据转换（transform、parent-field）、字段映射（title-field、key-field）、展开控制（expand-all、expand-node-keys、accordion）、懒加载（lazy、load-method）、复选/单选（show-checkbox、show-radio、check-node-keys、check-node-key）、当前节点、节点拖拽（drag、drag-config）、右键菜单（menu-config）、搜索过滤（filter-value）及自定义插槽（title、icon、extra）。不适用于单列滚动列表（使用 vxe-list）或多列表格（使用 vxe-table）。
---

# vxe-tree 树

用于展示层级树形结构，支持复选、单选、拖拽、懒加载等能力。

命名约定与易混点：

- 配置集中在对象中并通过 `v-bind="treeOptions"` 绑定，类型为 `VxeTreeProps<NodeVO>`；实例类型 `VxeTreeInstance`，事件类型 `VxeTreeListeners`。
- `transform: true` 时 `data` 为扁平数组（按 `parent-field` 父子关系，默认 `parentId`），组件自动构建树；不启用 `transform` 时按嵌套 `children` 结构读取（`children-field` 默认 `children`）。
- 字段映射：`title-field`（默认 `title`）、`key-field`（默认 `id`）、`parent-field`（默认 `parentId`）、`children-field`（默认 `children`）、`has-child-field`（默认 `hasChild`，懒加载判断子节点用）。
- 复选选择用 `show-checkbox` + `v-model:check-node-keys`（复数，数组）；单选选择用 `show-radio` + `v-model:check-node-key`（单数）。注意树用 `node` 命名（list 用 `row`）。
- 展开相关：`expand-all` 展开所有、`expand-node-keys` 指定展开节点、`accordion` 手风琴模式；拖拽用顶层 `drag` 开关 + `drag-config` 细节配置。
- 树形结构用 `vxe-tree`，单列滚动列表用 `vxe-list`，多列表格用 `vxe-table`，三者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  data: [
    { title: '节点1', id: '1', parentId: null },
    { title: '节点1-1', id: '11', parentId: '1' },
    { title: '节点1-2', id: '12', parentId: '1' },
    { title: '节点2', id: '2', parentId: null }
  ]
})
</script>
```

## 关键用法模式

### 1. 基础用法与字段映射

`transform: true` 将扁平数据（`id`/`parentId`）转换为树；通过 `title-field`、`key-field`、`parent-field` 映射自定义字段名（默认 `title`/`id`/`parentId`）：

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  name: string
  key: string
  parentId?: string | null
}

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  titleField: 'name',
  keyField: 'key',
  parentField: 'parentId',
  data: [
    { name: '节点1', key: '1', parentId: null },
    { name: '节点1-1', key: '11', parentId: '1' },
    { name: '节点1-2', key: '12', parentId: '1' },
    { name: '节点2', key: '2', parentId: null }
  ]
})
</script>
```

### 2. 节点展开控制

`expand-all` 展开所有节点、`expand-node-keys` 指定初始展开的节点 key 数组、`accordion` 手风琴模式（每次仅展开一个分支）、`trigger` 设置展开触发方式；方法 `setExpandByNodeId(nodeKeys, expanded)`、`setAllExpandNode(expanded)`、`getExpandNodeIds()`、`clearExpandNode()`、`clearAllExpandNode()`、`toggleExpandByNodeId(nodeKeys)`；`node-expand` 事件监听展开/关闭：

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="expandEvent">展开节点3</vxe-button>
      <vxe-button status="primary" @click="expandAllEvent">展开所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">关闭所有</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeInstance, VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeRef = ref<VxeTreeInstance<NodeVO>>()

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  expandNodeKeys: ['3'],
  data: [
    { title: '节点2', id: '2', parentId: null },
    { title: '节点3', id: '3', parentId: null },
    { title: '节点3-1', id: '31', parentId: '3' },
    { title: '节点3-2', id: '32', parentId: '3' },
    { title: '节点4', id: '4', parentId: null }
  ]
})

const expandEvent = () => {
  const $tree = treeRef.value
  if ($tree) {
    $tree.setExpandByNodeId(['3'], true)
  }
}

const expandAllEvent = () => {
  const $tree = treeRef.value
  if ($tree) {
    $tree.setAllExpandNode(true)
  }
}

const clearAllEvent = () => {
  const $tree = treeRef.value
  if ($tree) {
    $tree.clearAllExpandNode()
  }
}
</script>
```

### 3. 懒加载

`lazy` 开启懒加载，`load-method` 在节点展开时加载子级数据（返回 Promise）；根节点数据用 `has-child-field` 字段（默认 `hasChild`）标记是否含子节点；`load-success`、`load-error` 事件监听加载结果：

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  hasChild?: boolean
}

const getNodeListApi = (node: any) => {
  return new Promise<NodeVO[]>(resolve => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { title: `${node.title}-1`, id: `${node.id}1`, hasChild: Math.random() * 10 < 6 },
        { title: `${node.title}-2`, id: `${node.id}2`, hasChild: Math.random() * 10 < 6 }
      ])
    }, 500)
  })
}

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  lazy: true,
  loadMethod ({ node }) {
    return getNodeListApi(node)
  },
  data: [
    { title: '节点1', id: '1', hasChild: true },
    { title: '节点2', id: '2', hasChild: true },
    { title: '节点3', id: '3', hasChild: false }
  ]
})
</script>
```

### 4. 复选框选择

`show-checkbox` 开启复选列，`v-model:check-node-keys` 双向绑定选中节点 key 数组（须配 `key-field`）；`checkbox-config` 配置细节：`checkStrictly`（父子节点不关联）、`checkMethod`（控制某节点是否可选）、`highlight` 等；方法 `getCheckboxNodes()`、`getCheckboxRecords()`、`setCheckboxNode(nodeList, checked)`、`clearCheckboxNode()`；`checkbox-change` 事件监听选择变化：

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" v-model:check-node-keys="checkNodeKeys"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreePropTypes, VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const checkNodeKeys = ref<VxeTreePropTypes.CheckNodeKeys>([])

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  showCheckbox: true,
  keyField: 'id',
  checkboxConfig: {
    checkStrictly: true
  },
  data: [
    { title: '节点1', id: '1', parentId: null },
    { title: '节点1-1', id: '11', parentId: '1' },
    { title: '节点1-2', id: '12', parentId: '1' },
    { title: '节点2', id: '2', parentId: null }
  ]
})
</script>
```

### 5. 单选

`show-radio` 开启单选列，`v-model:check-node-key` 双向绑定选中节点 key（单数）；`radio-config` 配置细节；方法 `getRadioNode()`、`getRadioNodeId()`、`setRadioNodeId(nodeKey)`、`clearRadioNode()`；`radio-change` 事件监听变化：

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" v-model:check-node-key="checkNodeKey"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const checkNodeKey = ref('1')

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  showRadio: true,
  keyField: 'id',
  data: [
    { title: '节点1', id: '1', parentId: null },
    { title: '节点1-1', id: '11', parentId: '1' },
    { title: '节点1-2', id: '12', parentId: '1' },
    { title: '节点2', id: '2', parentId: null }
  ]
})
</script>
```

### 6. 当前节点与悬浮高亮

`node-config.isCurrent` 开启当前节点、`node-config.isHover` 开启悬浮高亮（也可用顶层 `is-current`/`is-hover`）；方法 `setCurrentNode(node)`、`setCurrentNodeId(nodeKey)`、`getCurrentNode()`、`getCurrentNodeId()`、`clearCurrentNode()`；`current-change` 事件监听当前节点变化：

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCurrentEvent">选中节点2</vxe-button>
      <vxe-button status="success" @click="getCurrentEvent">获取当前节点</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeUI, VxeTreeInstance, VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeRef = ref<VxeTreeInstance<NodeVO>>()

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  nodeConfig: {
    isHover: true,
    isCurrent: true
  },
  data: [
    { title: '节点1', id: '1', parentId: null },
    { title: '节点1-1', id: '11', parentId: '1' },
    { title: '节点2', id: '2', parentId: null }
  ]
})

const selectCurrentEvent = () => {
  const $tree = treeRef.value
  if ($tree) {
    $tree.setCurrentNodeId('2')
  }
}

const getCurrentEvent = () => {
  const $tree = treeRef.value
  if ($tree) {
    const nodeId = $tree.getCurrentNodeId()
    VxeUI.modal.alert(`${nodeId}`)
  }
}
</script>
```

### 7. 节点拖拽

顶层 `drag` 开启拖拽；`drag-config` 配置细节：`isCrossDrag`（跨级拖拽）、`isPeerDrag`（同级拖拽）、`isToChildDrag`（拖入子节点）、`isCrossTreeDrag`（跨树拖拽）、`disabledMethod`（禁止拖拽的节点）、`visibleMethod`（是否显示拖拽图标）、`tooltipMethod`（拖拽提示文本）等；事件 `node-dragstart`、`node-dragover`、`node-dragend`、`node-insert-dragend`、`node-remove-dragend`；`#drag-tip` 插槽自定义拖拽提示；拖拽完成后用 `getFullData()` 获取最新数据：

```vue
<template>
  <div>
    <vxe-button status="primary" @click="resultEvent">获取数据</vxe-button>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeTreeInstance, VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeRef = ref<VxeTreeInstance<NodeVO>>()

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  drag: true,
  dragConfig: {
    isCrossDrag: true
  },
  data: [
    { title: '节点1', id: '1', parentId: null },
    { title: '节点1-1', id: '11', parentId: '1' },
    { title: '节点1-2', id: '12', parentId: '1' },
    { title: '节点2', id: '2', parentId: null },
    { title: '节点2-1', id: '21', parentId: '2' }
  ]
})

const resultEvent = () => {
  const $tree = treeRef.value
  if ($tree) {
    console.log($tree.getFullData())
  }
}
</script>
```

### 8. 右键菜单

`menu-config` 配置右键菜单：`options` 菜单项（支持 `code`、`name`、`children` 子菜单、`visible`、`disabled`、`loading`、`icon`）、`visibleMethod`（控制菜单是否显示）、`enabled`；点击菜单项触发 `menu-click` 事件（作用域参数含 `node`、`menu`）；`node-menu` 事件在右键菜单显示前触发：

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" v-on="treeEvents"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeUI, VxeTreeProps, VxeTreeListeners } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  nodeConfig: {
    isHover: true,
    isCurrent: true
  },
  menuConfig: {
    options: [
      [
        { code: '1', name: '新增' },
        { code: '2', name: '删除' },
        {
          code: '3',
          name: '审批',
          children: [
            { code: '4', name: '通过' },
            { code: '5', name: '不通过' }
          ]
        }
      ]
    ]
  },
  data: [
    { title: '节点1', id: '1', parentId: null },
    { title: '节点1-1', id: '11', parentId: '1' },
    { title: '节点2', id: '2', parentId: null }
  ]
})

const treeEvents: VxeTreeListeners<NodeVO> = {
  menuClick ({ node, menu }) {
    VxeUI.modal.message({
      content: `点击了${node.title} - code=${menu.code}`,
      status: 'success'
    })
  }
}
</script>
```

### 9. 搜索过滤与排序

`filter-value` 绑定搜索关键字过滤节点；`filter-config` 配置：`filterMethod`（自定义过滤方法，作用域参数含 `node`、`filterValue`）、`autoExpandAll`（过滤时展开所有匹配分支）、`beforeFilterMethod`/`afterFilterMethod`。`sort-config` 配置排序：`defaultSort`（默认按某字段排序，`field` + `order`）、`sortMethod`（自定义排序方法）、`enabled`：

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="treeOptions.filterValue" type="search" clearable></vxe-input>
    </div>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  filterValue: '',
  sortConfig: {
    defaultSort: {
      field: 'title',
      order: 'asc'
    }
  },
  data: [
    { title: '数据2', id: '2', parentId: null },
    { title: '数据3', id: '3', parentId: null },
    { title: '数据3-1', id: '31', parentId: '3' },
    { title: '数据1', id: '1', parentId: null },
    { title: '数据1-1', id: '11', parentId: '1' }
  ]
})
</script>
```

### 10. 自定义插槽

`#title`、`#icon`、`#extra` 插槽作用域参数为 `{ node }`，分别自定义节点标题、图标与行尾操作区；`#header`、`#footer` 渲染树头部与底部；`#empty` 自定义空数据提示；`#drag-tip` 自定义拖拽提示：

```vue
<template>
  <div>
    <vxe-tree transform :data="treeList">
      <template #title="{ node }">
        <vxe-icon status="success" name="chart-bar-y"></vxe-icon>
        <span>{{ node.title }}</span>
      </template>

      <template #extra="{ node }">
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill" @click="removeEvent(node)">删除</vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTreePropTypes } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeList = ref<VxeTreePropTypes.Data<NodeVO>>([
  { title: '节点1', id: '1', parentId: null },
  { title: '节点1-1', id: '11', parentId: '1' },
  { title: '节点2', id: '2', parentId: null }
])

const removeEvent = (node: NodeVO) => {
  console.log('删除：', node.title)
}
</script>
```

### 11. 连接线、滚动条与 Tooltip

`show-line` 显示节点连接线，`line-config` 配置样式：`showRootLine`（显示根节点线）、`lineType`（线型，默认 `solid`）、`lineWidth`、`lineColor`。`use-scrollbar` 使用内置滚动条，`scrollbar-config` 配置其样式（`width`、`autoHide`、`fluentOverlay` 等）。`tooltip-config` 配置节点文本提示：`mode`（默认 `tooltip`）、`showAll`（总是显示）、`contentMethod`（自定义内容）、`theme`、宽高属性：

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeTreeProps } from 'vxe-pc-ui'

interface NodeVO {
  title: string
  id: string
  parentId?: string | null
}

const treeOptions = reactive<VxeTreeProps<NodeVO>>({
  transform: true,
  showLine: true,
  lineConfig: {
    showRootLine: true
  },
  useScrollbar: true,
  scrollbarConfig: {
    width: 6
  },
  tooltipConfig: {
    showAll: true
  },
  data: [
    { title: '节点1超长文本内容超长文本内容超长文本内容', id: '1', parentId: null },
    { title: '节点1-1', id: '11', parentId: '1' },
    { title: '节点2', id: '2', parentId: null }
  ]
})
</script>
```

## API

### vxe-tree Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| data | any[] |  |  |  | 数据 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.0.58 | 尺寸 |
| show-overflow | boolean | true |  |  | 当内容过长时显示为省略号，该功能目前只能是 true 不支持关闭 |
| empty-text | string |  |  | 4.16.9 | 空数据时显示的内容 |
| height | number |  |  | 4.0.62 | 树的高度 |
| min-height | number |  |  | 4.0.62 | 树最小高度 |
| max-height | number |  |  | 4.7.6 | 树的最大高度 |
| title-field | string | title |  |  | 节点标题字段 |
| value-field | string |  |  | 4.0.94 | 节点选定值字段 |
| key-field | string | id |  |  | 节点主键字段 |
| children-field | string | children |  |  | 子节点字段 |
| parent-field | string | parentId |  |  | 用于 transform，父节点字段 |
| has-child-field | string | hasChild |  | 4.0.63 | 只对 lazy 有效，是否懒加载子节点字段 |
| transform | boolean | false |  | 4.0.63 | 自动将列表转为树结构 |
| drag | boolean | false |  | 4.11.0 | 行拖拽配置项 |
| is-current | boolean | false |  |  | 已废弃，请使用 node-config.isCurrent |
| is-hover | boolean | false |  |  | 已废弃，请使用 node-config.isHover |
| show-line | boolean | false |  |  | 是否显示连接线 |
| line-config | VxeTreePropTypes.LineConfig |  |  | 4.21.1 | 连接线配置项 |
| line-config.showRootLine | boolean | true |  |  | 是否显示树的根节点连接线 |
| line-config.lineType | string | solid | solid,dashed,dotted |  | 连接线的样式（实线、虚线、点线） |
| line-config.lineWidth | number |  |  |  | 连接线的宽度（单位 px） |
| line-config.lineColor | string |  |  |  | 连接线的颜色 |
| accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |
| trigger | string | default | default,node | 4.0.60 | 树节点触发方式 |
| indent | number | 20 |  |  | 树节点的缩进 |
| expand-all | boolean | false |  | 4.5.21 | 默认展开所有节点（只会在初始化时被触发一次） |
| expand-node-keys | string[] |  |  | 4.9.32 | 默认展开指定节点（只会在初始化时被触发一次） |
| node-config | any |  |  | 4.0.93 | 节点配置项 |
| node-config.isHover | boolean | false |  |  | 当鼠标移到节点时，是否要高亮当前节点 |
| node-config.isCurrent | boolean | false |  |  | 当鼠标点击节点时，是否要高亮当前节点 |
| node-config.currentMethod | ({ node }) => boolean |  |  |  | 是否允许选中当前节点的方法，该方法，的返回值用来决定这一节点是否可以选中 |
| node-config.trigger | string | default | default, parent, child |  | 触发方式，支持父节点（parent），子节点（child） |
| sort-config | VxeTreePropTypes.SortConfig |  |  | 4.20.39 | 排序配置项 |
| sort-config.enabled | boolean | false |  |  | 是否启用 |
| sort-config.defaultSort |  |  |  |  | 默认排序 |
| sort-config.defaultSort.field | string |  |  |  | 列字段名 |
| sort-config.defaultSort.order | string |  | asc,desc |  | 排序方式 |
| sort-config.sortMethod | ({ data }) => any[] |  |  |  | 自定义排序方法，当触发排序时会调用该函数，返回排序后的列表 |
| drag-config | any |  |  | 4.11.0 | 行拖拽配置项 |
| drag-config.showIcon | boolean | true |  |  | 显示触发按钮图标 |
| drag-config.showDragTip | boolean | true |  |  | 显示拖拽提示，拖拽过程中显示信息 |
| drag-config.trigger | string | default | default,node |  | 触发方式，支持默认default、节点node |
| drag-config.isPeerDrag | boolean | false |  |  | 是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |
| drag-config.isCrossDrag | boolean | false |  |  | 是否跨节点拖拽，用于树结构，启用后允许跨级拖拽到其他的节点的子节点，除自身相邻节点之外 |
| drag-config.isToChildDrag | boolean | false |  |  | 是否允许拖拽成目标节点的子级 |
| drag-config.isSelfToChildDrag | boolean | false |  |  | 是否允许将自己拖拽到子孙节点中 |
| drag-config.isCrossTreeDrag | boolean | false |  |  | 是否允许在不同树之间进行拖拽 |
| drag-config.isAutoLazyLoadToChild | boolean | false |  | 3.21.10 | 需要 isToChildDrag 启用有效，只对 lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级；如果已设置 isAutoExpandToChild 则该属性会被忽略 |
| drag-config.isAutoExpandToChild | boolean | false |  | 3.21.10 | 需要 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |
| drag-config.showGuidesStatus | boolean | true |  |  | 是否显示拖拽辅助状态显示 |
| drag-config.disabledMethod | ({ node }) => boolean |  |  |  | 是否禁用拖拽按钮，该返回值决定是否为拖拽按钮禁用状态 |
| drag-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否显示拖拽按钮，该返回值决定该行是否显示拖拽按钮 |
| drag-config.animation | boolean | true |  |  | 是否显示拖拽动画 |
| drag-config.dragStartMethod | ({ node }) => boolean |  |  |  | 拖拽开始时，可以通过返回值是否允许拖拽 |
| drag-config.dragEndMethod | ({ newNode, oldNode, dragNode, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  | 拖拽结束时，可以通过返回值是否插入目标位置 |
| drag-config.dragToChildMethod | ({ newNode, oldNode, dragNode, dragPos, dragToChild }) => boolean |  |  | 3.12.10 | 用于 isToChildDrag，在拖拽完成后，该方法的返回值用于决定是否拖拽成子级 |
| drag-config.tooltipMethod | ({ node }) => string |  |  |  | 自定义提示内容 |
| show-radio | boolean | false |  |  | 是否显示单选框 |
| check-node-key | string |  |  | 4.0.60 | 双向绑定单选框值 |
| radio-config | any |  |  | 4.0.60 | 单选框配置项 |
| radio-config.strict | boolean |  |  |  | 严格模式，选中后不能取消 |
| radio-config.highlight | boolean |  |  |  | 高亮选中行 |
| radio-config.showIcon | boolean |  |  |  | 显示图标 |
| radio-config.trigger | string |  | default,node |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| radio-config.visibleMode | string | 4.14.21 | all,first,last |  | 节点显示方式 |
| radio-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 radio 是否显示 |
| radio-config.checkMode | string | 4.14.21 | all,first,last |  | 节点可选中方式 |
| radio-config.checkMethod | ({ node }) => boolean |  |  |  | 是否允许选中的方法，该方法，的返回值用来决定这一行的 radio 是否可以选中 |
| show-checkbox | boolean | false |  |  | 是否显示复选框 |
| check-node-keys | any[] |  |  | 4.0.60 | 双向绑定复选框值 |
| checkbox-config | any |  |  | 4.0.60 | 复选框配置项 |
| checkbox-config.checkStrictly | boolean | false |  |  | 是否严格的遵循父子不互相关联的做法 |
| checkbox-config.highlight | boolean | false |  |  | 高亮勾选行 |
| checkbox-config.showIcon | boolean |  |  |  | 显示图标 |
| checkbox-config.trigger | string |  | default,node |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| checkbox-config.visibleMode | string | 4.14.21 | all,first,last |  | 节点显示方式 |
| checkbox-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否显示 |
| checkbox-config.checkMode | string | 4.14.21 | all,first,last |  | 节点可选中方式 |
| checkbox-config.checkMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否可以勾选 |
| checkbox-config.nodeStyle |  |  |  | 4.14.9 | 设置节点的样式 |
| checkbox-config.nodeStyle.indeterminateColor | string |  |  |  | 设置半选节点的字体颜色 |
| checkbox-config.nodeStyle.checkedColor | string |  |  |  | 设置选中节点的字体颜色 |
| root-values | (string \| number)[] |  |  | 4.14.6 | 用于 transform 模式，指定根节点的值 |
| root-parent-value | string \| number |  |  | 4.14.6 | 用于 transform 模式，指定根节点的父级节点值 |
| lazy | boolean | false |  | 4.0.63 | 是否使用懒加载（启用后只有指定 hasChildField 字段的节点才允许被点击） |
| visible-method | ({ node }) => boolean |  |  | 4.15.27 | 该方法的返回值用来决定该树节点图标是否显示 |
| toggle-method | (params: { node }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |
| tooltip-config | any | 继承 setConfig.table.tooltipConfig |  |  | tooltip 配置项 |
| tooltip-config.mode | string | tooltip | ellipsis,title,tooltip |  | 当设置 show-overflow=true 的默认值 |
| tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| tooltip-config.contentMethod | (params: { node }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |
| tooltip-config.theme | string |  | dark, light | 4.20.7 |  |
| tooltip-config.width | number \| string |  |  |  |  |
| tooltip-config.height | number \| string |  |  |  |  |
| tooltip-config.minWidth | number \| string |  |  |  |  |
| tooltip-config.minHeight | number \| string |  |  |  |  |
| tooltip-config.maxWidth | number \| string |  |  |  |  |
| tooltip-config.maxHeight | number \| string |  |  |  |  |
| load-method | (params: { node }) => Promise<any[]> |  |  | 4.0.63 | 只对 lazy 有效，该方法用于异步加载子节点 |
| show-icon | boolean |  |  |  | 是否显示图标按钮 |
| icon-open | string |  |  |  | 自定义展开后显示的图标 |
| icon-close | string |  |  |  | 自定义收起后显示的图标 |
| icon-loaded | string |  |  |  | 只对 lazy 有效，自定义懒加载中显示的图标 |
| filter-value | string |  |  | 4.7.6 | 根据指定值对树节点进行过滤 |
| filter-config | object |  |  | 4.7.6 | 搜索配置项 |
| filter-config.autoExpandAll | boolean | false |  |  | 触发过滤时是否自动展开与收起全部节点 |
| filter-config.filterMethod | (params: { node, filterValue }) => boolean |  |  |  | 自定义查找方法，当触发过滤时会调用该函数，返回是否有效 |
| filter-config.beforeFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之前的方法 |
| filter-config.afterFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之后的方法 |
| menu-config | VxeTreePropTypes.MenuConfig |  |  | 4.12.0 | 右键菜单配置项 |
| menu-config.enabled | boolean | false |  |  | 是否启用 |
| menu-config.options |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 4.21.26 |  |
| menu-config.options.prefixConfig |  |  |  |  |  |
| menu-config.options.prefixConfig.icon | string |  |  |  |  |
| menu-config.options.prefixConfig.content | string |  |  |  |  |
| menu-config.options.prefixConfig.className | string |  |  |  |  |
| menu-config.options.prefixIcon | string |  |  |  |  |
| menu-config.options.suffixConfig |  |  |  |  |  |
| menu-config.options.suffixConfig.icon | string |  |  |  |  |
| menu-config.options.suffixConfig.content | string |  |  |  |  |
| menu-config.options.suffixConfig.className | string |  |  |  |  |
| menu-config.options.suffixIcon | string |  |  |  |  |
| menu-config.options.className | string |  |  |  |  |
| menu-config.options.loading | boolean | false |  |  |  |
| menu-config.options.visible | boolean | true |  |  |  |
| menu-config.options.disabled | boolean | false |  |  |  |
| menu-config.options.children | array |  |  |  |  |
| menu-config.options.children[].code | string |  |  |  |  |
| menu-config.options.children[].name | string |  |  |  |  |
| menu-config.options.children[].permissionCode | string |  |  | 4.21.26 |  |
| menu-config.options.children[].prefixConfig |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.icon | string |  |  |  |  |
| menu-config.options.children[].prefixConfig.content | string |  |  |  |  |
| menu-config.options.children[].prefixConfig.className | string |  |  |  |  |
| menu-config.options.children[].prefixIcon | string |  |  |  |  |
| menu-config.options.children[].suffixConfig |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.icon | string |  |  |  |  |
| menu-config.options.children[].suffixConfig.content | string |  |  |  |  |
| menu-config.options.children[].suffixConfig.className | string |  |  |  |  |
| menu-config.options.children[].suffixIcon | string |  |  |  |  |
| menu-config.options.children[].className | string |  |  |  |  |
| menu-config.options.children[].loading | boolean | false |  |  |  |
| menu-config.options.children[].visible | boolean | true |  |  |  |
| menu-config.options.children[].disabled | boolean | false |  |  |  |
| menu-config.options.children[].params | any |  |  |  |  |
| menu-config.options.children[].slots |  |  |  |  |  |
| menu-config.options.children[].slots.content |  | { option } |  |  |  |
| menu-config.options.params | any |  |  |  |  |
| menu-config.options.slots |  |  |  |  |  |
| menu-config.options.slots.content |  | { option } |  |  |  |
| menu-config.visibleMethod | ({ node, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |
| virtual-y-config | any |  |  | 4.7.6 | 纵向虚拟滚动配置项 |
| virtual-y-config.enabled | boolean | true |  |  | 是否启用 |
| virtual-y-config.gt | number | 50 |  |  | 指定大于指定节点时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| virtual-y-config.oSize | number | 2 |  |  | 指定每次渲染更多的数据，值越大渲染耗时就越久 |
| use-scrollbar | boolean | false |  | 4.20.1 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeTreePropTypes.ScrollbarConfig |  |  | 4.20.1 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  | 4.20.1 | 滚动条宽度 |
| scrollbar-config.height | number \| string |  |  | 4.20.1 | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 4.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 4.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.20.12 |  |
| scrollbar-config.visible | boolean | true |  | 4.20.1 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 4.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.threshold | number | 1 |  |  |  |

### vxe-tree Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | { node, isExpand } |  | 4.0.60 | 自定义标题模板 |
| icon |  | { node, isExpand } |  | 4.5.19 | 自定义图标插槽 |
| extra |  | { node, isExpand } |  | 4.0.62 | 自定义标题右侧模板 |
| loading |  | {} |  | 4.0.62 | 自定义加载中模板 |
| tooltip |  | { node } |  |  | 用于 show-overflow=tooltip，自定义单元格提示内容模板 |
| empty |  | {} |  | 4.16.9 | 自定义空数据时显示模板 |
| drag-tip |  | { node, tipContent } |  | 4.21.11 | 自定义拖拽提示模板 |
| header |  | {} |  |  | 自定义头部模板 |

### vxe-tree Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| node-click |  | { node, $event } |  | 4.0.60 | 树节点被单击时会触发该事件 |
| current-change |  | { node, checked, $event } |  | 4.0.94 | 用于 node-config.isCurrent 树节点被选中时会触发该事件 |
| checkbox-change |  | { node, checked, $event } |  | 4.0.94 | 用于 show-checkbox 复选框值被改变时会触发该事件 |
| radio-change |  | { node, checked, $event } |  | 4.0.94 | 用于 show-radio 单选框值被改变时会触发该事件 |
| node-dblclick |  | { node, $event } |  | 4.0.60 | 树节点被双击时会触发该事件 |
| load-success |  | { node, data } |  | 4.0.65 | 只对 lazy 有效，懒加载完成时会触发该事件 |
| load-error |  | { node, data } |  | 4.0.65 | 只对 lazy 有效，懒加载失败时会触发该事件 |
| node-expand |  | { node, expanded, $event } |  | 4.11.33 | 在节点展开活收起时会触发该事件 |
| node-menu |  | { node, $event } |  | 4.11.33 | 在该节点中右键时会触发该事件 |
| menu-click |  | { node, menu, $event } |  | 4.11.33 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |
| node-dragstart |  | { item, $event } |  | 4.12.0 | 用于 drag-config，当节点拖拽开始时会触发改事 |
| node-dragover |  | { oldNode, targetNode, dragNode, dragPos, $event } |  | 4.12.0 | 用于 drag-config，当节点拖拽过程中时会触发改事 |
| node-dragend |  | { oldNode, targetNode, dragNode, dragPos, _index: {newIndex, oldIndex}, $event } |  | 4.12.0 | 用于 drag-config，当节点拖拽结束时会触发改事 |
| node-remove-dragend |  | { node, $event } |  | 4.15.24 | 用于 drag-config.isCrossTreeeDrag，当行被跨表拖拽到新表格被移除时会触发改事 |
| node-insert-dragend |  | { oldNode, targetNode, dragNode, dragPos, _index: {newIndex, oldIndex}, $event } |  | 4.15.24 | 用于 drag-config.isCrossTreeDrag，当行被跨表拖拽到新表格插入时会触发改事 |

### vxe-tree Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadData(data) |  | data: any[] |  | 4.7.6 |  |
| reloadData(data) |  | data: any[] |  | 4.7.6 |  |
| getFullData() | any[] |  |  | 4.10.50 | 获取全量数据 |
| recalculate() |  |  |  | 4.7.6 | 重新计算样式 |
| getNodeId(node) | string | node: any |  | 4.7.6 |  |
| getNodeById(nodeKey) | any | nodeKey: string |  | 4.7.25 |  |
| scrollTo(x, y) |  | x: { top, left } \| number \| null, y?: number |  | 4.7.6 |  |
| scrollToNode(node) |  | node: any |  | 4.8.1 |  |
| scrollToNodeId(nodeKey) |  | nodeKey: string \| number |  | 4.8.1 |  |
| clearScroll() |  |  |  | 4.7.6 | 手动清除滚动相关信息，还原到初始状态 |
| getCurrentNode() | any |  |  | 4.6.0 | 获取当前选中节点 |
| getCurrentNodeId() | string \| null |  |  | 4.6.0 | 获取当前选中节点的主键 |
| clearCurrentNode() | Promise<any> |  |  | 4.6.0 | 清除当前选中节点 |
| setCurrentNode(node) | Promise<any> | node: any |  | 4.6.0 |  |
| setCurrentNodeId(nodeKey) | Promise<any> | nodeKey: string |  | 4.6.0 |  |
| getRadioNodeId() | string \| null |  |  | 4.3.14 | 只对 show-radio 有效，获取单选框的节点对应的键值 |
| getRadioNode() | any \| null |  |  | 4.3.14 | 只对 show-radio 有效，获取单选框的节点 |
| clearRadioNode() | Promise<any> |  |  | 4.0.65 | 用于 showRadio，手动清空单选框的 |
| getCheckboxNodeIds() | string |  |  | 4.3.14 | 只对 show-checkbox 有效，获取复选框的节点对应的键值 |
| getCheckboxNodes() | any[] |  |  | 4.3.14 | 只对 show-checkbox 有效，获取复选框的节点 |
| getCheckboxRecords() | any[] |  |  | 4.16.6 | 只对 show-checkbox 有效，获取复选框的节点 |
| clearCheckboxNode() | Promise<{ checkNodeKeys, checkNodes }> |  |  | 4.0.65 | 用于 showCheckbox，手动清空复选框的 |
| setRadioNodeId(nodeKey) | Promise<any> | nodeKey: string |  | 4.3.14 |  |
| setRadioNode(node) | Promise<any> | node: any |  | 4.0.65 |  |
| setAllCheckboxNode(checked) | Promise<{ checkNodeKeys, checkNodes }> | checked: boolean |  | 4.0.65 |  |
| setCheckboxNode(nodeList, checked) | Promise<any> | nodeList: any \| any[], checked: boolean |  | 4.0.65 |  |
| setCheckboxByNodeId(nodeList, checked) | Promise<any> | nodeList: any \| any[], checked: boolean |  | 4.0.65 |  |
| clearExpandNode() | Promise<any> |  |  | 4.0.65 | 已废弃，请使用 clearAllExpandNode() |
| clearAllExpandNode() | Promise<any> |  |  | 4.1.8 | 手动清除所有树节点的展开状态 |
| setExpandByNodeId(nodeKeys, expanded) | Promise<any> | nodeKeys: any \| any[], expanded: boolean |  | 4.0.65 |  |
| getExpandNodeIds() | string[] |  |  | 4.3.14 | 获取已展开的节点对应的键值 |
| getExpandNodes() | any[] |  |  | 4.3.14 | 获取已展开的节点 |
| reloadExpandNode() | Promise<any> |  |  | 4.3.14 | 重新懒加载展开节点 |
| setExpandNode(nodeList, expanded) | Promise<any> | nodeList: any \| any[], expanded: boolean |  | 4.0.65 |  |
| toggleExpandByNodeId(nodeKeys) | Promise<any> | nodeKeys: any \| any[] |  | 4.0.65 |  |
| toggleExpandNode(nodeList) | Promise<any> | nodeList: any \| any[] |  | 4.0.65 |  |
| setAllExpandNode(expanded) | Promise<any> | expanded: boolean |  | 4.0.65 |  |
| clearExpandLoaded(node) | Promise<any> | node: any |  | 4.0.65 |  |
| isExpandByNode(node) | boolean | node: any |  | 4.0.65 |  |
| isCheckedByRadioNodeId(nodeKey) | boolean | nodeKey: any |  | 4.0.65 |  |
| isCheckedByRadioNode(node) | boolean | node: any |  | 4.0.65 |  |
| isCheckedByCheckboxNodeId(nodeKey) | boolean | nodeKey: any |  | 4.0.65 |  |
| isIndeterminateByCheckboxNode(node) | boolean | node: any |  | 4.0.65 |  |
| isCheckedByCheckboxNode(node) | boolean | node: any |  | 4.0.65 |  |
| getCheckboxIndeterminateNodes() | any[] |  |  | 4.5.25 | 用于 show-checkbox，获取半选状态的节点 |
| insert(records) | {node,nodes} | records: any |  | 4.15.16 |  |
| insertAt(records, targetNodeOrNodeid) | {node,nodes} | records: any, targetNodeOrNodeid?: any \| -1 |  | 4.15.16 |  |
| insertNextAt(records, targetNodeOrNodeid) | {node,nodes} | records: any, targetNodeOrNodeid?: any \| -1 |  | 4.15.16 |  |
| insertChild(records, parentNodeOrParentId) | {node,nodes} | records: any, parentNodeOrParentId: any |  | 4.15.16 |  |
| insertChildAt(records, parentNodeOrParentId, targetNodeOrNodeid) | {node,nodes} | records: any, parentNodeOrParentId: any, targetNodeOrNodeid: any \| -1 |  | 4.15.16 |  |
| insertChildNextAt(records, parentNodeOrParentId, targetNodeOrNodeid) | {node,nodes} | records: any, parentNodeOrParentId: any, targetNodeOrNodeid: any \| -1 |  | 4.15.16 |  |
| isInsertByNode(node) | boolean | node: any |  | 4.15.16 |  |
| getInsertRecords() | any[] |  |  | 4.15.16 | 用于 transform 模式，获取插入的临时数据 |
| remove(nodes) | {node,nodes} | nodes: any \| any[] |  | 4.15.16 |  |
| getRemoveRecords() | any[] |  |  | 4.15.16 | 获取已删除的数据 |
| isRemoveByNode() | any[] |  |  | 4.15.16 | 判断数据是否被删除 |
| closeTooltip() | Promise<void> |  |  | 4.15.17 | 手动关闭 tooltip 提示 |
| getRecordset() | {insertRecords,removeRecords} |  |  | 4.15.26 | 获取树数据集（获取插入、删除的数据） |
