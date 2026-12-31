---
name: vxe-tree
description: 基于 vxe-pc-ui 的 Vue 2 树形组件代码。当用户要求使用 vxe-tree 创建树形结构时使用，支持数据渲染（data、transform、key-field、title-field、parent-field、children-field）、展开控制（expand-all、expand-node-keys、accordion、setExpandByNodeId、setAllExpandNode）、懒加载（lazy、load-method）、复选/单选（show-checkbox、show-radio、check-node-keys、check-node-key）、当前节点（node-config.isCurrent）、节点拖拽（drag、drag-config）、右键菜单（menu-config）、搜索过滤（filter-value、filter-config）、排序（sort-config）、连接线（show-line、line-config）、虚拟滚动（virtual-y-config）与自定义插槽（title、icon、extra、header、footer、empty、loading、drag-tip）。不适用于多列表格数据（使用 vxe-table 或 vxe-grid）与树形下拉选择（使用 vxe-tree-select）。
---

# vxe-tree 树

用于展示树形结构，支持平级列表自动转换（transform）与层级嵌套（children）两种数据形态。

命名约定与易混点：

- 配置集中在对象中并通过 `v-bind="treeOptions"` 绑定；Vue 2 示例在 `data` 中返回配置对象。
- 平级列表数据（带 `parentId`）开启 `transform` 自动转换为树；层级嵌套数据通过 `children-field` 指定的子节点字段直接渲染。拖拽、插入删除、排序、过滤等功能仅支持 `transform` 模式。
- 复选选择用 `show-checkbox` + `check-node-keys`（复数，数组），Vue 2 中用 `:check-node-keys.sync` 双向绑定；单选选择用 `show-radio` + `check-node-key`（单数），用 `:check-node-key.sync` 绑定。两者都要配 `key-field` 指定主键字段。
- 当前节点用 `node-config.isCurrent` 配合 `setCurrentNodeId`/`clearCurrentNode`/`getCurrentNodeId` 方法；已废弃的顶层 `is-current`、`is-hover` 请改用 `node-config.isCurrent`、`node-config.isHover`。
- 节点拖拽配置 `drag` + `drag-config`；右键菜单配置 `menu-config`（`options` 菜单项）；搜索过滤用 `filter-value` + `filter-config`；排序用 `sort-config`。
- `loading`、`loading-config`（加载中状态与配置）、`footer` 插槽、`tooltip-config.enterable`、`drag-config.icon`、`checkbox-config.checkStrictly` 在示例中使用但 API 表未列出或部分不一致，差异见文末说明。
- 树形下拉选择请使用 `vxe-tree-select`，多列表格数据请使用 `vxe-table`/`vxe-grid`，不要与本组件混淆。

## 最小示例

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="openExpandEvent">展开节点3</vxe-button>
      <vxe-button status="primary" @click="clearExpandEvent">关闭节点3</vxe-button>
      <vxe-button status="primary" @click="expandAllEvent">展开所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">关闭所有</vxe-button>
      <vxe-button status="success" @click="getExpansionEvent">获取已展开</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'

export default {
  data () {
    const treeOptions = {
      transform: true,
      data: [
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
    }

    return {
      treeOptions
    }
  },
  methods: {
    getExpansionEvent () {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const expandIds = $tree.getExpandNodeIds()
        VxeUI.modal.alert(expandIds.length)
      }
    },
    openExpandEvent () {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setExpandByNodeId('3', true)
      }
    },
    clearExpandEvent () {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setExpandByNodeId('3', false)
      }
    },
    expandAllEvent () {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(true)
      }
    },
    clearAllEvent () {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(false)
      }
    }
  }
}
</script>
```

## 关键用法模式

### 1. 基础

#### 基础

**基础使用**：通过 `data` 设置树数据，示例数据为带有父子层级字段的平级列表，开启 `transform` 后自动转换为树形结构 通过按钮分别调用 `setExpandByNodeId`、`setAllExpandNode`、`getExpandNodeIds` 方法，展开与关闭节点 3、展开与关闭所有节点、获取已展开的节点主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="openExpandEvent">展开节点3</vxe-button>
      <vxe-button status="primary" @click="clearExpandEvent">关闭节点3</vxe-button>
      <vxe-button status="primary" @click="expandAllEvent">展开所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">关闭所有</vxe-button>
      <vxe-button status="success" @click="getExpansionEvent">获取已展开</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    getExpansionEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const expandIds = $tree.getExpandNodeIds()
        VxeUI.modal.alert(expandIds.length)
      }
    },
    openExpandEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setExpandByNodeId('3', true)
      }
    },
    clearExpandEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setExpandByNodeId('3', false)
      }
    },
    expandAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(true)
      }
    },
    clearAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(false)
      }
    }
  }
}
</script>
```

#### 尺寸大小

**尺寸大小**：默认尺寸

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**尺寸大小**：设置 `size` 为 medium

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      size: 'medium',
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**尺寸大小**：设置 `size` 为 small

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      size: 'small',
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**尺寸大小**：设置 `size` 为 mini

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      size: 'mini',
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**尺寸大小**：设置 `size` 为 xlarge

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      size: 'xlarge',
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**尺寸大小**：设置 `size` 为 large

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      size: 'large',
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 层级结构

**层级结构**：通过 `data` 设置树数据，节点数据内部通过 children 嵌套子节点，即可渲染出树层级结构 通过 `node-config`.`isHover` 设置节点悬停时的高亮效果

```vue
<template>
  <div>
    <vxe-tree :node-config="nodeConfig" :data="treeList"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const nodeConfig = {
      isHover: true
    }
    const treeList = [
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
          }
        ]
      },
      { title: '节点5', id: '5' }
    ]
    return {
      nodeConfig,
      treeList
    }
  }
}
</script>
```

#### 平级结构

**平级结构**：支持自动转换带有父子层级字段的平级列表数据，例如 `title-field`、`key-field`、`parent-field`。只需要设置 transform 就可以开启自动转换

```vue
<template>
  <div>
    <vxe-tree transform title-field="title" key-field="id" parent-field="parentId" :node-config="nodeConfig" :data="treeList"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const nodeConfig = {
      isHover: true
    }
    const treeList = [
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
    return {
      nodeConfig,
      treeList
    }
  }
}
</script>
```

#### 空数据

**空数据显示内容**：通过 `empty-text` 来自定义空数据的显示内容

```vue
<template>
  <div>
    <vxe-tree transform title-field="title" key-field="id" parent-field="parentId" empty-text="已经没有更多数据了！" :data="treeList"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = []
    return {
      treeList
    }
  }
}
</script>
```

#### 高度

**高度**：通过 `height` 设置树组件的高度，节点内容超出高度范围时会在内部滚动

```vue
<template>
  <div>
    <vxe-tree transform height="400" :node-config="nodeConfig" :data="treeList"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const nodeConfig = {
      isHover: true
    }
    const treeList = [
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
    return {
      nodeConfig,
      treeList
    }
  }
}
</script>
```

#### 加载中

**加载中**：通过 `loading` 设置树的加载中状态，数据加载完成前会显示加载效果，示例中 3 秒后加载完成

```vue
<template>
  <div>
    <vxe-tree transform height="300" :loading="loading" :node-config="nodeConfig" :data="treeList"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = []
    const nodeConfig = {
      isHover: true
    }
    return {
      loading: false,
      nodeConfig,
      treeList
    }
  },
  created() {
    this.loading = true
    setTimeout(() => {
      this.treeList = [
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
      this.loading = false
    }, 3000)
  }
}
</script>
```

**加载配置**：通过 `loading-config`.`icon` 修改加载中图标，通过 `loading-config`.`text` 修改加载中文字，示例中 7 秒后加载完成

```vue
<template>
  <div>
    <vxe-tree transform height="300" :loading="loading" :loading-config="{ icon: 'vxe-icon-indicator roll', text: '正在拼命加载中...' }" :node-config="nodeConfig" :data="treeList"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = []
    const nodeConfig = {
      isHover: true
    }
    return {
      loading: false,
      nodeConfig,
      treeList
    }
  },
  created() {
    this.loading = true
    setTimeout(() => {
      this.treeList = [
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
      this.loading = false
    }, 7000)
  }
}
</script>
```

**加载中插槽**：通过 loading 插槽自定义加载中的显示内容，示例中使用了图片与文字提示，10 秒后加载完成

```vue
<template>
  <div>
    <vxe-tree transform height="300" :loading="loading" :node-config="nodeConfig" :data="treeList">
      <template #loading>
        <img src="https://vxeui.com/resource/img/546.gif" style="width: 100px" />
        <div>正在加载中，请稍后...</div>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = []
    const nodeConfig = {
      isHover: true
    }
    return {
      loading: false,
      nodeConfig,
      treeList
    }
  },
  created() {
    this.loading = true
    setTimeout(() => {
      this.treeList = [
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
      this.loading = false
    }, 10000)
  }
}
</script>
```

#### 自定义字段

**自定义字段**：可以通过 `key-field`、`title-field`、`parent-field` 来自定义字段

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      titleField: 'name',
      keyField: 'key',
      parentField: 'parentId',
      nodeConfig: {
        isHover: true
      },
      data: [
        { name: '节点2', key: '2', parentId: null },
        { name: '节点3', key: '3', parentId: null },
        { name: '节点3-1', key: '31', parentId: '3' },
        { name: '节点3-2', key: '32', parentId: '3' },
        { name: '节点3-2-1', key: '321', parentId: '32' },
        { name: '节点3-2-2', key: '322', parentId: '32' },
        { name: '节点3-3', key: '33', parentId: '3' },
        { name: '节点3-3-1', key: '331', parentId: '33' },
        { name: '节点3-3-2', key: '332', parentId: '33' },
        { name: '节点3-3-3', key: '333', parentId: '33' },
        { name: '节点3-4', key: '34', parentId: '3' },
        { name: '节点4', key: '4', parentId: null },
        { name: '节点4-1', key: '41', parentId: '4' },
        { name: '节点4-1-1', key: '411', parentId: '42' },
        { name: '节点4-1-2', key: '412', parentId: '42' },
        { name: '节点4-2', key: '42', parentId: '4' },
        { name: '节点4-3', key: '43', parentId: '4' },
        { name: '节点4-3-1', key: '431', parentId: '43' },
        { name: '节点4-3-2', key: '432', parentId: '43' },
        { name: '节点5', key: '5', parentId: null }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 触发方式

**触发方式**：默认点击展开按钮

```vue
<template>
  <div>
    <vxe-tree :data="treeList" :node-config="nodeConfig" transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const nodeConfig = {
      isHover: true
    }
    const treeList = [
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
    return {
      nodeConfig,
      treeList
    }
  }
}
</script>
```

**触发方式**：通过 `trigger` 设置为点击行展开模式，点击节点行即可展开或收起节点

```vue
<template>
  <div>
    <vxe-tree :data="treeList" trigger="node" :node-config="nodeConfig" transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const nodeConfig = {
      isHover: true
    }
    const treeList = [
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
    return {
      nodeConfig,
      treeList
    }
  }
}
</script>
```

#### 隐藏图标

**隐藏图标**：树的展开图标按钮可以通过 `show-icon` 来全部显示或全部隐藏。

```vue
<template>
  <div>
    <vxe-switch v-model="showIcon"></vxe-switch>
    <vxe-tree :data="treeList" :show-icon="showIcon" transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      showIcon: true,
      treeList
    }
  }
}
</script>
```

**隐藏指定节点图标**：通过 `visible-method` 来隐藏指定节点的树展开图标

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      visibleMethod({ node }) {
        if (node.id === '3' || node.id === '42') {
          return false
        }
        return true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 自定义图标

**自定义图标**：通过 `icon-open`、`icon-close` 自定义展开与收起状态的图标，示例中分别设置为减号与加号图标

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      iconOpen: 'vxe-icon-square-minus',
      iconClose: 'vxe-icon-square-plus',
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**自定义标题图标**：通过 `icon-open`、`icon-close` 自定义展开与收起状态的图标，通过 title 插槽自定义节点标题的显示内容

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions">
      <template #title="{ node }">
        <vxe-icon name="user"></vxe-icon>
        <span>{{ node.title }}</span>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      iconOpen: 'vxe-icon-arrow-right rotate-90',
      iconClose: 'vxe-icon-arrow-right',
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 手风琴展开效果

**手风琴展开效果**：手风琴展开效果，通过配置 `accordion` 属性来开启同一级的节点，限制只能展开一个

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      accordion: true,
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 默认展开全部节点

**默认展开全部节点**：默认展开全部节点，通过配置 `expand-all` 属性来设置默认展开所有节点

**注意事项**：需要注意默认行为只会在首次触发一次，如果需要多次执行，通过调用 `setAllExpandNode` 方法来手动控制

```vue
<template>
  <div>
    <p>
      <vxe-button status="primary" @click="expandAllEvent">展开所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">关闭所有</vxe-button>
    </p>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      titleField: 'title',
      keyField: 'id',
      parentField: 'parentId',
      expandAll: true,
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    expandAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(true)
      }
    },
    clearAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(false)
      }
    }
  }
}
</script>
```

#### 默认展开指定节点

**默认展开指定节点**：通过配置 `expand-node-keys` 属性来设置默认展开的节点

**注意事项**：需要注意默认行为只会在首次触发一次，如果需要多次执行，通过调用 `setExpandByNodeId` 方法来手动控制

```vue
<template>
  <div>
    <p>
      <vxe-button status="primary" @click="expandEvent">展开节点4</vxe-button>
      <vxe-button status="primary" @click="clearExpandEvent">关闭节点4</vxe-button>
    </p>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      titleField: 'title',
      keyField: 'id',
      parentField: 'parentId',
      expandNodeKeys: ['3', '32'],
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    expandEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setExpandByNodeId(['4'], true)
      }
    },
    clearExpandEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setExpandByNodeId(['4'], false)
      }
    }
  }
}
</script>
```

### 2. 溢出隐藏

#### 文本超出提示

**文本超出提示**：通过 `tooltip-config`.`mode` 设置提示类型，默认 mode 为 tooltip，节点文本超出时显示工具提示

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      tooltipConfig: {
        // mode: 'tooltip' // 默认
      },
      data: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        {
          title:
            '节点3-3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长超长文本内容超长文本内容文本内容超长文本内容',
          id: '33',
          parentId: '3'
        },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '5', parentId: null }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**显示原生 title**：通过 `tooltip-config`.`mode` 设置为 title，鼠标悬停时显示浏览器原生 title 提示

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      tooltipConfig: {
        mode: 'title'
      },
      data: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        {
          title:
            '节点3-3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长超长文本内容超长文本内容文本内容超长文本内容',
          id: '33',
          parentId: '3'
        },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '5', parentId: null }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**超出截取不显示提示**：通过 `tooltip-config`.`mode` 设置为 ellipsis，文本超出时自动截取，不显示提示

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      tooltipConfig: {
        mode: 'ellipsis'
      },
      data: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        {
          title:
            '节点3-3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长超长文本内容超长文本内容文本内容超长文本内容',
          id: '33',
          parentId: '3'
        },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '5', parentId: null }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 鼠标可进入

**鼠标可进入**：通过 `tooltip-config`.`enterable` 设置是否允许鼠标进入提示框内，示例中通过开关动态切换

```vue
<template>
  <div>
    <vxe-switch v-model="tooltipConfig.enterable"></vxe-switch>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const tooltipConfig = {
      enterable: true
    }
    const treeOptions = {
      transform: true,
      tooltipConfig,
      data: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        {
          title:
            '节点3-3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长超长文本内容超长文本内容文本内容超长文本内容',
          id: '33',
          parentId: '3'
        },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '5', parentId: null }
      ]
    }
    return {
      treeOptions,
      tooltipConfig
    }
  }
}
</script>
```

#### 显示全部提示

**全部显示提示**：通过 `tooltip-config`.`showAll` 设置全部显示提示，不管文本是否溢出都会显示，示例中通过开关动态切换

```vue
<template>
  <div>
    <vxe-switch v-model="tooltipConfig.showAll"></vxe-switch>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const tooltipConfig = {
      showAll: true
    }
    const treeOptions = {
      transform: true,
      tooltipConfig,
      data: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        {
          title:
            '节点3-3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长超长文本内容超长文本内容文本内容超长文本内容',
          id: '33',
          parentId: '3'
        },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '5', parentId: null }
      ]
    }
    return {
      treeOptions,
      tooltipConfig
    }
  }
}
</script>
```

#### 自定义显示内容

**来自定义显示内容**：通过 `tooltip-config`.`contentMethod` 自定义提示内容，示例中根据 node.id 返回「自定义内容：xxx」

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      tooltipConfig: {
        contentMethod({ node }) {
          return `自定义内容：${node.id}`
        }
      },
      data: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        {
          title:
            '节点3-3超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长超长文本内容超长文本内容文本内容超长文本内容',
          id: '33',
          parentId: '3'
        },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容超长文本内容', id: '5', parentId: null }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

### 3. 自定义根节点

#### 指定根节点的父级节点

**指定根节点的父级节点**：指定根节点的父级节点，通过配置 `root-parent-value` 来配置。例如当前根节点的 parentId 不为空时，就可以自定义指定，示例中通过按钮切换根父节点

```vue
<template>
  <div>
    <vxe-button status="primary" @click="treeOptions.rootParentValue = 'root'">设置 'root'</vxe-button>
    <vxe-button status="primary" @click="treeOptions.rootParentValue = 'top'">设置 'top'</vxe-button>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      accordion: true,
      rootParentValue: 'root',
      nodeConfig: {
        isHover: true
      },
      data: [
        { title: '节点2', id: '2', parentId: 'top' },
        { title: '节点3', id: '3', parentId: 'root' },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        { title: '节点3-3', id: '33', parentId: '3' },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: 'top' },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: 'root' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 指定根节点

**指定根节点**：指定根节点，通过配置 `root-values` 来指定需要显示的根节点。比如在一个多个根节点的树中，只希望显示部分节点时就可能会用到，示例中通过按钮切换需要显示的根节点

```vue
<template>
  <div>
    <vxe-button status="primary" @click="treeOptions.rootValues = ['3', '5']">设置 ['3', '5']</vxe-button>
    <vxe-button status="primary" @click="treeOptions.rootValues = ['2', '3', '4']">设置 ['2', '3', '4']</vxe-button>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      accordion: true,
      rootValues: ['3', '5'],
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

### 4. 高亮节点

#### 当前节点

**高亮当前节点**：通过 `node-config`.`isCurrent` 开启当前节点功能，通过 `node-config`.`isHover` 开启节点悬停时的高亮效果 示例中通过按钮分别调用 `setCurrentNodeId`、`clearCurrentNode`、`getCurrentNodeId` 方法，实现选中节点 4、取消选中、获取当前选中的节点主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCurrentEvent">选中节点4</vxe-button>
      <vxe-button status="primary" @click="clearCurrentEvent">取消节点4</vxe-button>
      <vxe-button status="success" @click="getCurrentEvent">获取已选</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    selectCurrentEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setCurrentNodeId('4')
      }
    },
    clearCurrentEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.clearCurrentNode()
      }
    },
    getCurrentEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const selectId = $tree.getCurrentNodeId()
        VxeUI.modal.alert(`${selectId}`)
      }
    }
  }
}
</script>
```

#### 触发方式

**只允许选中父节点**：通过 `node-config`.`isCurrent` 开启当前节点功能，通过 `node-config`.`trigger` 设置选中触发方式，设置为 parent 时只允许选中拥有子节点的父节点

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true,
        trigger: 'parent'
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**只允许选中子节点**：通过 `node-config`.`isCurrent` 开启当前节点功能，通过 `node-config`.`trigger` 设置选中触发方式，设置为 child 时只允许选中没有子节点的节点 同时通过 `trigger` 设置为 node，点击节点本身即可展开或收起节点

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      trigger: 'node',
      nodeConfig: {
        isHover: true,
        isCurrent: true,
        trigger: 'child'
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 禁用

**禁止节点被选中**：通过 `node-config`.`isCurrent` 开启当前节点功能，通过 `node-config`.`currentMethod` 自定义节点是否允许被选中，返回 false 时禁止选中，示例中主键为 3 与 411 的节点无法被选中

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true,
        currentMethod({ node }) {
          return node.id !== '3' && node.id !== '411'
        }
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

### 5. 单选框

#### 单选

**单选**：通过 `show-radio` 开启单选框，通过 `key-field` 指定主键字段名，选中的节点主键通过 `check-node-key` 双向绑定

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    return {
      checkNodeKey: null,
      treeOptions
    }
  }
}
</script>
```

#### 手动操作

**手动操作**：直接修改 `check-node-key` 绑定的变量就可以双向同步

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectRadioEvent">选中节点3</vxe-button>
      <vxe-button status="primary" @click="clearRadioEvent">取消节点3</vxe-button>
      <vxe-button status="success" @click="getRadioEvent">获取已选</vxe-button>
    </div>

    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    const checkNodeKey = null
    return {
      treeOptions,
      checkNodeKey
    }
  },
  methods: {
    selectRadioEvent() {
      this.checkNodeKey = '值3'
    },
    clearRadioEvent() {
      this.checkNodeKey = null
    },
    getRadioEvent() {
      VxeUI.modal.alert(`${this.checkNodeKey}`)
    }
  }
}
</script>
```

**调用方法**：通过调用 `setRadioNodeId`、`clearRadioNode`、`getRadioNodeId` 方法来选中、取消与获取选中的节点

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectRadioEvent">选中节点3</vxe-button>
      <vxe-button status="primary" @click="clearRadioEvent">取消节点3</vxe-button>
      <vxe-button status="success" @click="getRadioEvent">获取已选</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions" :check-node-key.sync="checkNodeKey"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    const checkNodeKey = null
    return {
      treeOptions,
      checkNodeKey
    }
  },
  methods: {
    selectRadioEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setRadioNodeId('值3')
      }
    },
    clearRadioEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.clearRadioNode()
      }
    },
    getRadioEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const selectId = $tree.getRadioNodeId()
        VxeUI.modal.alert(`${selectId}`)
      }
    }
  }
}
</script>
```

#### 高亮选中节点

**高亮选中节点**：通过 `radio-config`.`highlight` 高亮选中节点所在行，示例中默认选中了节点3

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      radioConfig: {
        highlight: true
      },
      nodeConfig: {
        isHover: true
      },
      data: []
    }
    return {
      checkNodeKey: 3,
      treeOptions
    }
  },
  created() {
    // 模拟后端接口
    this.treeOptions.loading = true
    setTimeout(() => {
      this.treeOptions.data = [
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
      this.treeOptions.loading = false
    }, 350)
  }
}
</script>
```

#### 默认选中

**默认选中**：通过 `check-node-key` 指定默认选中的节点主键，示例中模拟后端接口返回数据后自动选中了节点3

**注意事项**：需要注意默认行为只会触发一次，如果需要每次选中，可以配合 `setRadioNode`、`setRadioNodeId` 使用

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      radioConfig: {
        highlight: true
      },
      nodeConfig: {
        isHover: true
      },
      data: []
    }
    return {
      checkNodeKey: '3',
      treeOptions
    }
  },
  created() {
    // 模拟后端接口
    this.treeOptions.loading = true
    setTimeout(() => {
      this.treeOptions.data = [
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
      this.treeOptions.loading = false
    }, 350)
  }
}
</script>
```

#### 禁用

**禁用选择**：通过 `radio-config`.`checkMode` 设置单选框是否允许被选择

```vue
<template>
  <div>
    <vxe-radio-group v-model="treeOptions.radioConfig.checkMode">
      <vxe-radio-button checked-value="all" content="全部"></vxe-radio-button>
      <vxe-radio-button checked-value="first" content="第一级"></vxe-radio-button>
      <vxe-radio-button checked-value="last" content="最后一级"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      radioConfig: {
        checkMode: 'first'
      },
      data: [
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
    }
    return {
      checkNodeKey: null,
      treeOptions
    }
  }
}
</script>
```

**自定义判断**：通过 `radio-config`.`checkMethod` 自定义单选框是否允许被选择，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      radioConfig: {
        checkMethod({ node }) {
          return node.id !== '3'
        }
      },
      data: [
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
    }
    return {
      checkNodeKey: null,
      treeOptions
    }
  }
}
</script>
```

#### 显示隐藏

**显示隐藏单选框**：通过 `radio-config`.`visibleMode` 设置单选框是否显示，示例中通过按钮组切换全部、第一级与最后一级

```vue
<template>
  <div>
    <vxe-radio-group v-model="radioConfig.visibleMode">
      <vxe-radio-button checked-value="all" content="全部"></vxe-radio-button>
      <vxe-radio-button checked-value="first" content="第一级"></vxe-radio-button>
      <vxe-radio-button checked-value="last" content="最后一级"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const radioConfig = {
      visibleMode: 'last'
    }
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      radioConfig,
      data: [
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
    }
    return {
      checkNodeKey: null,
      radioConfig,
      treeOptions
    }
  }
}
</script>
```

**自定义判断**：通过 `radio-config`.`visibleMethod` 自定义单选框是否显示，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      radioConfig: {
        visibleMethod({ node }) {
          return node.id !== '3'
        }
      },
      data: [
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
    }
    return {
      checkNodeKey: null,
      treeOptions
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：通过 title 插槽自定义节点标题内容，通过 extra 插槽自定义节点右侧的附加内容

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-key.sync="checkNodeKey">
      <template #title="{ node }">
        <span>{{ node.title }}</span>
        <vxe-icon status="error" name="warning-triangle"></vxe-icon>
      </template>
      <template #extra>
        <vxe-link href="https://vxeui.com/" status="primary">查看</vxe-link>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill">删除</vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      showRadio: true,
      keyField: 'id',
      radioConfig: {
        highlight: true
      },
      data: [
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
    }
    return {
      checkNodeKey: null,
      treeOptions
    }
  }
}
</script>
```

### 6. 复选框

#### 多选

**多选**：通过 `show-checkbox` 开启树节点的复选框功能，通过 `check-node-keys` 双向绑定选中的节点主键

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  }
}
</script>
```

#### 手动操作

**手动操作**：直接修改绑定的变量就可以双向同步

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCheckboxEvent">选中节点</vxe-button>
      <vxe-button status="primary" @click="clearCheckboxEvent">取消节点5</vxe-button>
      <vxe-button status="primary" @click="selectAllEvent">选中所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">取消所有</vxe-button>
      <vxe-button status="success" @click="getCheckboxEvent">获取已选中</vxe-button>
    </div>

    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    const checkNodeKeys = []
    return {
      treeOptions,
      checkNodeKeys
    }
  },
  methods: {
    selectCheckboxEvent() {
      this.checkNodeKeys = ['值31', '5']
    },
    clearCheckboxEvent() {
      this.checkNodeKeys = this.checkNodeKeys.filter((val) => val !== '5')
    },
    selectAllEvent() {
      this.checkNodeKeys = this.treeOptions.data.map((item) => item.id)
    },
    clearAllEvent() {
      this.checkNodeKeys = []
    },
    getCheckboxEvent() {
      VxeUI.modal.alert(this.checkNodeKeys.length)
    }
  }
}
</script>
```

**调用方法**：通过调用树实例的方法操作复选状态，示例中调用 `setCheckboxByNodeId` 按主键选中与取消、`setAllCheckboxNode` 全选与取消所有、`getCheckboxNodeIds` 获取已选主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCheckboxEvent">选中节点</vxe-button>
      <vxe-button status="primary" @click="clearCheckboxEvent">取消节点5</vxe-button>
      <vxe-button status="primary" @click="selectAllEvent">选中所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">取消所有</vxe-button>
      <vxe-button status="success" @click="getCheckboxEvent">获取已选中</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    const checkNodeKeys = []
    return {
      treeOptions,
      checkNodeKeys
    }
  },
  methods: {
    selectCheckboxEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setCheckboxByNodeId(['值31', '5'], true)
      }
    },
    clearCheckboxEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setCheckboxByNodeId('5', false)
      }
    },
    selectAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllCheckboxNode(true)
      }
    },
    clearAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllCheckboxNode(false)
      }
    },
    getCheckboxEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const selectIds = $tree.getCheckboxNodeIds()
        VxeUI.modal.alert(selectIds.length)
      }
    }
  }
}
</script>
```

#### 高亮选中节点

**高亮选中节点**：通过 `checkbox-config`.`highlight` 高亮显示选中的节点

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = [5]
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      checkboxConfig: {
        highlight: true
      },
      nodeConfig: {
        isHover: true
      },
      data: []
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  },
  created() {
    // 模拟后端接口
    this.treeOptions.loading = true
    setTimeout(() => {
      this.treeOptions.data = [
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
      this.treeOptions.loading = false
    }, 350)
  }
}
</script>
```

#### 默认选中

**默认选中**：通过 `check-node-keys` 设置默认选中的节点主键

**注意事项**：需要注意默认行为只会触发一次，如果需要每次选中，可以配合 `getCheckboxNodes`、`setCheckboxByNodeId` 使用

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = [31, 331, 5]
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      checkboxConfig: {
        highlight: true
      },
      nodeConfig: {
        isHover: true
      },
      data: []
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  },
  created() {
    // 模拟后端接口
    this.treeOptions.loading = true
    setTimeout(() => {
      this.treeOptions.data = [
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
      this.treeOptions.loading = false
    }, 350)
  }
}
</script>
```

#### 节点不关联

**父节点不关联**：通过 `checkbox-config`.`check-strictly` 设置为节点不关联之后，可以选择任意节点

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      checkboxConfig: {
        checkStrictly: true
      },
      data: [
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
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  }
}
</script>
```

#### 禁用

**禁用选择**：通过 `checkbox-config`.`checkMode` 设置复选框是否允许被选择

```vue
<template>
  <div>
    <vxe-radio-group v-model="checkboxConfig.checkMode">
      <vxe-radio-button checked-value="all" content="全部"></vxe-radio-button>
      <vxe-radio-button checked-value="first" content="第一级"></vxe-radio-button>
      <vxe-radio-button checked-value="last" content="最后一级"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const checkboxConfig = {
      checkMode: 'last'
    }
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      checkboxConfig,
      data: [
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
    }
    return {
      checkNodeKeys,
      checkboxConfig,
      treeOptions
    }
  }
}
</script>
```

**自定义方法**：通过 `checkbox-config`.`checkMethod` 自定义复选框是否允许被选择，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      checkboxConfig: {
        checkMethod({ node }) {
          return node.id !== '3'
        }
      },
      data: [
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
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  }
}
</script>
```

#### 显示隐藏

**显示隐藏复选框**：通过 `checkbox-config`.`visibleMode` 设置复选框是否显示

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const checkboxConfig = {
      visibleMode: 'last'
    }
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      checkboxConfig,
      data: [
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
    }
    return {
      checkNodeKeys,
      checkboxConfig,
      treeOptions
    }
  }
}
</script>
```

**自定义方法**：通过 `checkbox-config`.`visibleMethod` 自定义复选框是否显示，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      checkboxConfig: {
        visibleMethod({ node }) {
          return node.id !== '3'
        }
      },
      data: [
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
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  }
}
</script>
```

#### 自定义节点字体颜色

**字体颜色**：通过 `checkbox-config`.`nodeStyle`.`checkedColor` 和 `checkbox-config`.`nodeStyle`.`indeterminateColor` 设置节点半选和选中的节点的字体颜色

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      checkboxConfig: {
        nodeStyle: {
          indeterminateColor: '#5F9EA0',
          checkedColor: '#1E90FF'
        }
      },
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  }
}
</script>
```

**CSS 变量**：通过 css 变量设置

```vue
<template>
  <div>
    <vxe-color-picker v-model="indeterminateColor" :colors="colorList" clearable></vxe-color-picker>
    <vxe-color-picker v-model="checkedColor" :colors="colorList" clearable></vxe-color-picker>

    <vxe-tree
      v-bind="treeOptions"
      :check-node-keys.sync="checkNodeKeys"
      :style="{
        '--vxe-ui-tree-node-checkbox-indeterminate-color': indeterminateColor,
        '--vxe-ui-tree-node-checkbox-checked-color': checkedColor
      }"
    >
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const indeterminateColor = '#5F9EA0'
    const checkedColor = '#1E90FF'
    const colorList = [
      '#DC143C',
      '#FF1493',
      '#FF00FF',
      '#9932CC',
      '#6A5ACD',
      '#0000FF',
      '#00008B',
      '#778899',
      '#1E90FF',
      '#00BFFF',
      '#5F9EA0',
      '#00FFFF',
      '#008080',
      '#7FFFAA',
      '#3CB371',
      '#8FBC8F',
      '#008000',
      '#7CFC00',
      '#556B2F',
      '#FFFFE0',
      '#FFFF00',
      '#808000',
      '#EEE8AA',
      '#FFD700',
      '#FFA500',
      '#FF4500',
      '#FA8072',
      '#FF0000',
      '#800000',
      '#C0C0C0'
    ]
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      data: [
        { title: '节点2', id: '值2', parentId: null },
        { title: '节点3', id: '值3', parentId: null },
        { title: '节点3-1', id: '值31', parentId: '值3' },
        { title: '节点3-2', id: '值32', parentId: '值3' },
        { title: '节点3-2-1', id: '值321', parentId: '值32' },
        { title: '节点3-2-2', id: '值322', parentId: '值32' },
        { title: '节点3-3', id: '值33', parentId: '值3' },
        { title: '节点3-3-1', id: '值331', parentId: '值33' },
        { title: '节点3-3-2', id: '值332', parentId: '值33' },
        { title: '节点3-3-3', id: '值333', parentId: '值33' },
        { title: '节点3-4', id: '值34', parentId: '值3' },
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
    }
    return {
      checkNodeKeys,
      indeterminateColor,
      checkedColor,
      colorList,
      treeOptions
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：通过 title 插槽与 extra 插槽自定义节点标题与右侧内容，示例中在标题后显示了警告图标，右侧添加了查看链接与删除按钮

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" :check-node-keys.sync="checkNodeKeys">
      <template #title="{ node }">
        <span>{{ node.title }}</span>
        <vxe-icon status="error" name="warning-triangle"></vxe-icon>
      </template>
      <template #extra>
        <vxe-link href="https://vxeui.com/" status="primary">查看</vxe-link>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill">删除</vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const checkNodeKeys = []
    const treeOptions = {
      transform: true,
      showCheckbox: true,
      keyField: 'id',
      data: [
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
    }
    return {
      checkNodeKeys,
      treeOptions
    }
  }
}
</script>
```

### 7. 连接线

#### 连接线

**显示连接线**：通过 `show-line` 启用连接线 通过 `line-config`.`showRootLine` 控制是否显示根节点线

```vue
<template>
  <div>
    显示连接线：<vxe-switch v-model="showLine"></vxe-switch> 显示根节点线：<vxe-switch v-model="lineConfig.showRootLine"></vxe-switch>

    <vxe-tree :data="treeList" :show-line="showLine" :line-config="lineConfig" transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const showLine = true
    const lineConfig = {
      showRootLine: true
    }
    const treeList = [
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
    return {
      showLine,
      lineConfig,
      treeList
    }
  }
}
</script>
```

**单选框与连接线**：通过 `show-radio` 显示单选框，配合 `show-line` 显示连接线 同时通过 `icon-open`、`icon-close` 自定义展开与收起状态的图标

```vue
<template>
  <div>
    <vxe-tree :data="treeList" icon-open="vxe-icon-arrow-right fs-10 rotate-90" icon-close="vxe-icon-arrow-right fs-10" show-radio show-line transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      treeList
    }
  }
}
</script>
```

**复选框与连接线**：通过 `show-checkbox` 显示复选框，配合 `show-line` 显示连接线 同时通过 `icon-open`、`icon-close` 自定义展开与收起状态的图标

```vue
<template>
  <div>
    <vxe-tree :data="treeList" icon-open="vxe-icon-square-minus" icon-close="vxe-icon-square-plus" transform show-checkbox show-line></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      treeList
    }
  }
}
</script>
```

#### 节点缩进

**节点缩进**：通过 `show-line` 开启连接线后，通过 css 变量来全局设置

```vue
<template>
  <div>
    缩进：<vxe-radio-group v-model="nodeIndent">
      <vxe-radio-button checked-value="20px" content="20px"></vxe-radio-button>
      <vxe-radio-button checked-value="30px" content="30px"></vxe-radio-button>
      <vxe-radio-button checked-value="40px" content="40px"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree
      :data="treeList"
      show-line
      transform
      :style="{
        '--vxe-ui-tree-node-indent': nodeIndent
      }"
    ></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const nodeIndent = '20px'
    const treeList = [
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
    return {
      nodeIndent,
      treeList
    }
  }
}
</script>
```

**节点缩进配置**：配合 `indent` 来设置节点缩进

```vue
<template>
  <div>
    缩进：<vxe-radio-group v-model="indent">
      <vxe-radio-button :checked-value="20" content="20px"></vxe-radio-button>
      <vxe-radio-button :checked-value="30" content="30px"></vxe-radio-button>
      <vxe-radio-button :checked-value="40" content="40px"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree :data="treeList" :indent="indent" show-line transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const indent = 20
    const treeList = [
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
    return {
      indent,
      treeList
    }
  }
}
</script>
```

#### 线宽度

**线宽度**：通过 `show-line` 开启连接线后，通过 css 变量来全局设置

```vue
<template>
  <div>
    线宽度：<vxe-radio-group v-model="lineWidth">
      <vxe-radio-button checked-value="1px" content="1px"></vxe-radio-button>
      <vxe-radio-button checked-value="2px" content="2px"></vxe-radio-button>
      <vxe-radio-button checked-value="3px" content="3px"></vxe-radio-button>
      <vxe-radio-button checked-value="4px" content="4px"></vxe-radio-button>
      <vxe-radio-button checked-value="5px" content="5px"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree
      :data="treeList"
      show-line
      transform
      :style="{
        '--vxe-ui-tree-node-line-width': lineWidth
      }"
    ></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const lineWidth = '3px'
    const treeList = [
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
    return {
      lineWidth,
      treeList
    }
  }
}
</script>
```

#### 线样式类型

**线类型**：通过配置 `line-config`.`lineType` 来设置连接线的样式类型

```vue
<template>
  <div>
    <vxe-radio-group v-model="lineConfig.lineType">
      <vxe-radio-button checked-value="solid" content="实线"></vxe-radio-button>
      <vxe-radio-button checked-value="dashed" content="虚线"></vxe-radio-button>
      <vxe-radio-button checked-value="dotted" content="点线"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-tree :data="treeList" :line-config="lineConfig" show-line transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const lineConfig = {
      lineType: 'dashed'
    }
    const treeList = [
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
    return {
      lineConfig,
      treeList
    }
  }
}
</script>
```

#### 线颜色

**线颜色**：通过 `show-line` 开启连接线后，通过 css 变量来全局设置

```vue
<template>
  <div>
    线颜色：<vxe-color-picker v-model="lineColor" :colors="colorList" clearable></vxe-color-picker>

    <vxe-tree
      :data="treeList"
      show-line
      transform
      :style="{
        '--vxe-ui-tree-node-line-color': lineColor
      }"
    ></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const lineColor = '#FF0000'
    const treeList = [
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
    const colorList = [
      '#DC143C',
      '#FF1493',
      '#FF00FF',
      '#9932CC',
      '#6A5ACD',
      '#0000FF',
      '#00008B',
      '#778899',
      '#1E90FF',
      '#00BFFF',
      '#5F9EA0',
      '#00FFFF',
      '#008080',
      '#7FFFAA',
      '#3CB371',
      '#8FBC8F',
      '#008000',
      '#7CFC00',
      '#556B2F',
      '#FFFFE0',
      '#FFFF00',
      '#808000',
      '#EEE8AA',
      '#FFD700',
      '#FFA500',
      '#FF4500',
      '#FA8072',
      '#FF0000',
      '#800000',
      '#C0C0C0'
    ]
    return {
      lineColor,
      treeList,
      colorList
    }
  }
}
</script>
```

**线颜色配置**：还可以通过 `line-config`.`lineColor` 来设置连接线颜色

```vue
<template>
  <div>
    线颜色：<vxe-color-picker v-model="lineConfig.lineColor" :colors="colorList" clearable></vxe-color-picker>

    <vxe-tree :data="treeList" :line-config="lineConfig" show-line transform></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const lineConfig = {
      lineColor: '#FF0000'
    }
    const treeList = [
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
    const colorList = [
      '#DC143C',
      '#FF1493',
      '#FF00FF',
      '#9932CC',
      '#6A5ACD',
      '#0000FF',
      '#00008B',
      '#778899',
      '#1E90FF',
      '#00BFFF',
      '#5F9EA0',
      '#00FFFF',
      '#008080',
      '#7FFFAA',
      '#3CB371',
      '#8FBC8F',
      '#008000',
      '#7CFC00',
      '#556B2F',
      '#FFFFE0',
      '#FFFF00',
      '#808000',
      '#EEE8AA',
      '#FFD700',
      '#FFA500',
      '#FF4500',
      '#FA8072',
      '#FF0000',
      '#800000',
      '#C0C0C0'
    ]
    return {
      lineConfig,
      treeList,
      colorList
    }
  }
}
</script>
```

### 8. 排序

#### 排序

**排序**：通过 `sort-config`.`defaultSort` 来配置默认排序，示例中默认按 title 升序，通过按钮动态切换升序与倒序

**注意事项**：排序功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <vxe-button @click="titleAscEvent">title升序</vxe-button>
    <vxe-button @click="titleDescEvent">title倒序</vxe-button>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      sortConfig: {
        defaultSort: {
          field: 'title',
          order: 'asc'
        }
      },
      data: [
        { title: '数据4-1-1', id: '411', parentId: '42' },
        { title: '数据2', id: '2', parentId: null },
        { title: '数据3-4', id: '34', parentId: '3' },
        { title: '数据3-3-3', id: '333', parentId: '33' },
        { title: '数据3-2', id: '32', parentId: '3' },
        { title: '数据4-2', id: '42', parentId: '4' },
        { title: '数据5', id: '5', parentId: null },
        { title: '数据3-2-1', id: '321', parentId: '32' },
        { title: '数据3-3-1', id: '331', parentId: '33' },
        { title: '数据3-3-2', id: '332', parentId: '33' },
        { title: '数据4', id: '4', parentId: null },
        { title: '数据3-3', id: '33', parentId: '3' },
        { title: '数据4-3-1', id: '431', parentId: '43' },
        { title: '数据4-1-2', id: '412', parentId: '42' },
        { title: '数据4-3', id: '43', parentId: '4' },
        { title: '数据4-3-2', id: '432', parentId: '43' },
        { title: '数据3-1', id: '31', parentId: '3' },
        { title: '数据3', id: '3', parentId: null },
        { title: '数据4-1', id: '41', parentId: '4' },
        { title: '数据3-2-2', id: '322', parentId: '32' }
      ]
    }
    return {
      treeOptions
    }
  },
  methods: {
    titleAscEvent() {
      this.treeOptions.sortConfig.defaultSort = {
        field: 'title',
        order: 'asc'
      }
    },
    titleDescEvent() {
      this.treeOptions.sortConfig.defaultSort = {
        field: 'title',
        order: 'desc'
      }
    }
  }
}
</script>
```

#### 多字段排序

**多字段排序**：通过 `sort-config`.`defaultSort` 支持配置多个字段进行组合排序，示例中通过按钮切换两组排序配置

**注意事项**：排序功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <vxe-button @click="sort1Event">title asc + createTime desc</vxe-button>
    <vxe-button @click="sort2Event">sort asc + status desc</vxe-button>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      sortConfig: {
        defaultSort: [
          { field: 'title', order: 'asc' },
          { field: 'createTime', order: 'desc' }
        ]
      },
      data: [
        { id: '1', parentId: null, title: '研发部', age: 0, score: 88, sort: 1, status: 1, type: 'A', createTime: '2023-01-01 10:00:00' },
        { id: '1-1', parentId: '1', title: '张三', age: 28, score: 90, sort: 2, status: 1, type: 'A', createTime: '2023-03-15 09:00:00' },
        { id: '1-2', parentId: '1', title: '李四', age: 32, score: 85, sort: 1, status: 1, type: 'B', createTime: '2023-02-20 14:30:00' },
        { id: '1-3', parentId: '1', title: '王五', age: 26, score: 90, sort: 2, status: 0, type: 'A', createTime: '2023-05-10 11:20:00' },
        { id: '1-4', parentId: '1', title: '赵六', age: 32, score: 85, sort: 1, status: 2, type: 'C', createTime: '2023-02-20 14:30:00' },
        { id: '1-4-1', parentId: '1-4', title: '孙七', age: 24, score: 78, sort: 1, status: 1, type: 'A', createTime: '2024-01-05 08:45:00' },
        { id: '1-4-2', parentId: '1-4', title: '周八', age: 24, score: 78, sort: 2, status: 1, type: 'B', createTime: '2024-01-05 08:45:00' },
        { id: '2', parentId: null, title: '市场部', age: 0, score: 92, sort: 2, status: 1, type: 'B', createTime: '2023-01-01 10:00:00' },
        { id: '2-1', parentId: '2', title: '吴九', age: 30, score: 92, sort: 3, status: 1, type: 'A', createTime: '2022-12-01 10:10:10' },
        { id: '2-2', parentId: '2', title: '郑十', age: 30, score: 92, sort: 1, status: 1, type: 'A', createTime: '2022-12-01 10:10:10' },
        { id: '2-3', parentId: '2', title: '钱十一', age: 35, score: 70, sort: 2, status: 0, type: 'C', createTime: '2023-07-07 07:07:07' },
        { id: '3', parentId: null, title: '财务部', age: 0, score: 95, sort: 3, status: 1, type: 'C', createTime: '2023-01-01 10:00:00' },
        { id: '3-1', parentId: '3', title: '冯十二', age: 40, score: 95, sort: 1, status: 1, type: 'B', createTime: '2021-06-01 09:00:00' },
        { id: '3-2', parentId: '3', title: '陈十三', age: 40, score: 95, sort: 1, status: 1, type: 'A', createTime: '2021-06-01 09:00:00' }
      ]
    }
    return {
      treeOptions
    }
  },
  methods: {
    sort1Event() {
      this.treeOptions.sortConfig.defaultSort = [
        { field: 'title', order: 'asc' },
        { field: 'createTime', order: 'desc' }
      ]
    },
    sort2Event() {
      this.treeOptions.sortConfig.defaultSort = [
        { field: 'sort', order: 'asc' },
        { field: 'status', order: 'desc' }
      ]
    }
  }
}
</script>
```

#### 自定义排序方法

**自定义排序**：通过 `sort-config`.`sortMethod` 来自定义实现排序方法，示例中使用 localeCompare 按 title 排序

**注意事项**：排序功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      sortConfig: {
        sortMethod({ data }) {
          return [...data].toSorted((a, b) => a.title.localeCompare(b.title))
        }
      },
      data: [
        { title: '数据4-1-1', id: '411', parentId: '42' },
        { title: '数据2', id: '2', parentId: null },
        { title: '数据3-4', id: '34', parentId: '3' },
        { title: '数据3-3-3', id: '333', parentId: '33' },
        { title: '数据3-2', id: '32', parentId: '3' },
        { title: '数据4-2', id: '42', parentId: '4' },
        { title: '数据5', id: '5', parentId: null },
        { title: '数据3-2-1', id: '321', parentId: '32' },
        { title: '数据3-3-1', id: '331', parentId: '33' },
        { title: '数据3-3-2', id: '332', parentId: '33' },
        { title: '数据4', id: '4', parentId: null },
        { title: '数据3-3', id: '33', parentId: '3' },
        { title: '数据4-3-1', id: '431', parentId: '43' },
        { title: '数据4-1-2', id: '412', parentId: '42' },
        { title: '数据4-3', id: '43', parentId: '4' },
        { title: '数据4-3-2', id: '432', parentId: '43' },
        { title: '数据3-1', id: '31', parentId: '3' },
        { title: '数据3', id: '3', parentId: null },
        { title: '数据4-1', id: '41', parentId: '4' },
        { title: '数据3-2-2', id: '322', parentId: '32' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

### 9. 搜索

#### 过滤节点

**过滤节点**：通过 `filter-value` 就可以设置过滤功能

**注意事项**：过滤功能只支持 `transform` 模式，其他模式仅支持一级节点的过滤

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="treeOptions.filterValue" type="search" clearable></vxe-input>
    </div>

    <vxe-tree ref="treeRef" class="mytree-list" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      filterValue: '',
      data: [
        { title: 'Node2', id: '2', parentId: null },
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**过滤后自动展开**：通过 `filter-config`.`autoExpandAll` 来设置过滤后自动展开与收起，示例中输入关键字过滤后匹配的节点会自动展开，清除后自动收起

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="treeOptions.filterValue" type="search" clearable></vxe-input>
    </div>

    <vxe-tree ref="treeRef" class="mytree-list" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      filterValue: '',
      filterConfig: {
        autoExpandAll: true
      },
      data: [
        { title: 'Node2', id: '2', parentId: null },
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 自定义过滤方法

**自定义过滤方法**：通过 `filter-config`.`filterMethod` 自定义过滤方法来重写匹配逻辑，示例中重写为精确匹配 开启 `filter-config`.`autoExpandAll` 后，过滤后自动展开所有节点，清除过滤时自动收起

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="treeOptions.filterValue" type="search" clearable></vxe-input>
    </div>

    <vxe-tree ref="treeRef" class="mytree-list" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      filterValue: '',
      filterConfig: {
        filterMethod({ filterValue, node }) {
          // 重写为精确匹配
          return node.title === filterValue
        },
        autoExpandAll: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 实现关键字高亮

**实现关键字高亮**：示例通过 XEUtils.searchTree 搜索节点，并将匹配的关键字替换为高亮标签，再结合树的 title 插槽渲染 设置 `children-field` 为 childList 来映射搜索结果的子节点 搜索后通过 `setAllExpandNode` 展开所有节点，清除搜索后收起所有节点

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="filterName" type="search" clearable @change="searchEvent"></vxe-input>
    </div>

    <vxe-tree ref="treeRef" class="mytree-list" v-bind="treeOptions">
      <template #title="{ node }">
        <span v-html="node.title"></span>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
const allData = [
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
      }
    ]
  },
  { title: '节点5', id: '5' }
]
export default {
  data() {
    const filterName = ''
    const treeOptions = {
      childrenField: 'childList',
      data: []
    }
    return {
      filterName,
      treeOptions
    }
  },
  methods: {
    handleSearch() {
      const filterVal = XEUtils.toValueString(this.filterName).trim().toLowerCase()
      if (filterVal) {
        const filterRE = new RegExp(filterVal, 'gi')
        const rest = XEUtils.searchTree(
          allData,
          (item) => {
            return String(item.title).toLowerCase().indexOf(filterVal) > -1
          },
          { children: 'children', mapChildren: 'childList', isEvery: true }
        )
        XEUtils.eachTree(
          rest,
          (item) => {
            item.title = String(item.title).replace(filterRE, (match) => `<span class="keyword-highlight">${match}</span>`)
          },
          { children: 'childList' }
        )
        this.treeOptions.data = rest
      } else {
        const rest = XEUtils.searchTree(allData, () => true, { children: 'children', mapChildren: 'childList', isEvery: true })
        this.treeOptions.data = rest
      }
      // 搜索之后默认展开所有子节点。清除搜索之后默认收起所有子节点
      this.$nextTick(() => {
        const $tree = this.$refs.treeRef
        if ($tree) {
          $tree.setAllExpandNode(!!filterVal)
        }
      })
    },
    // 节流函数,间隔500毫秒触发搜索
    searchEvent: XEUtils.throttle(
      function () {
        this.handleSearch()
      },
      500,
      { trailing: true, leading: true }
    )
  },
  created() {
    this.handleSearch()
  }
}
</script>

<style lang="scss" scoped>
.mytree-list {
  ::v-deep(.keyword-highlight) {
    background-color: #ffff00;
  }
}
</style>
```

### 10. 右键菜单

#### 配置菜单

**右键菜单**：通过 `menu-config`.`options` 来配置右键菜单，通过 `menu-click` 事件监听菜单的点击

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @menu-click="menuClickEvent"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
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
            },
            { code: '6', name: '查看' }
          ],
          [
            {
              code: '11',
              name: '更多操作',
              children: [
                { code: '13', name: '编辑' },
                { code: '14', name: '取消' }
              ]
            },
            { code: '10', name: '驳回' }
          ]
        ]
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    menuClickEvent({ node, menu }) {
      VxeUI.modal.message({
        content: `点击了${node.title} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 前缀与后缀

**前缀图标**：通过 `menu-config`.`options`.`prefixIcon` 来配置前缀图标

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @menu-click="menuClickEvent"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
        options: [
          [
            { code: '1', name: '新增' },
            { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill' },
            {
              code: '3',
              name: '审批',
              children: [
                { code: '4', name: '通过', prefixIcon: 'vxe-icon-check' },
                { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close' }
              ]
            },
            { code: '6', name: '查看', prefixIcon: 'vxe-icon-link' }
          ],
          [
            {
              code: '11',
              name: '更多操作',
              children: [
                { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback' },
                { code: '14', name: '取消' }
              ]
            },
            { code: '10', name: '驳回', suffixIcon: 'vxe-icon-undo' }
          ]
        ]
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    menuClickEvent({ node, menu }) {
      VxeUI.modal.message({
        content: `点击了${node.title} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 是否禁用

**是否禁用**：通过 `menu-config`.`options`.`disabled` 来配置是否禁用

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @menu-click="menuClickEvent"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
        options: [
          [
            { code: '1', name: '新增', disabled: false },
            { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', disabled: true },
            {
              code: '3',
              name: '审批',
              children: [
                { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', disabled: false },
                { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', disabled: false }
              ]
            },
            { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', disabled: false }
          ],
          [
            {
              code: '11',
              name: '更多操作',
              disabled: false,
              children: [
                { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', disabled: true },
                { code: '14', name: '取消', disabled: false }
              ]
            },
            { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', disabled: true }
          ]
        ]
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    menuClickEvent({ node, menu }) {
      VxeUI.modal.message({
        content: `点击了${node.title} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 是否显示

**是否显示**：通过 `menu-config`.`options`.`visible` 来配置是否显示

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @menu-click="menuClickEvent"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
        options: [
          [
            { code: '1', name: '新增', visible: true },
            { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', visible: false },
            {
              code: '3',
              name: '审批',
              visible: true,
              children: [
                { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', visible: true },
                { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', visible: true }
              ]
            },
            { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', visible: false }
          ],
          [
            {
              code: '11',
              name: '更多操作',
              visible: true,
              children: [
                { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', visible: false },
                { code: '14', name: '取消', visible: true }
              ]
            },
            { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', visible: true }
          ]
        ]
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    menuClickEvent({ node, menu }) {
      VxeUI.modal.message({
        content: `点击了${node.title} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 异步加载中

**加载中**：通过 `menu-config`.`options`.`loading` 来配置是否加载中，示例中通过 `menu-config`.`visibleMethod` 模拟后端异步返回

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @menu-click="menuClickEvent"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
        options: [
          [
            { code: '1', name: '新增', loading: false, visible: true },
            { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', loading: false, visible: true },
            {
              code: '3',
              name: '审批',
              loading: false,
              visible: true,
              children: [
                { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', loading: false, visible: true },
                { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', loading: false, visible: true }
              ]
            },
            { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', loading: false, visible: true }
          ],
          [
            {
              code: '11',
              name: '更多操作',
              loading: false,
              visible: true,
              children: [
                { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', loading: false, visible: true },
                { code: '14', name: '取消' }
              ]
            },
            { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', loading: false, visible: true }
          ]
        ],
        visibleMethod({ options }) {
          options.forEach((list) => {
            list.forEach((item) => {
              if (item.code === '1' || item.code === '3') {
                item.visible = true
                item.loading = true
              }
              if (item.code === '4' || item.code === '11') {
                item.visible = true
                item.loading = true
              }
            })
          })
          // 模拟后端异步
          setTimeout(() => {
            options.forEach((list) => {
              list.forEach((item) => {
                if (item.code === '1' || item.code === '3') {
                  item.visible = false
                  item.loading = false
                }
                if (item.code === '4' || item.code === '11') {
                  item.visible = false
                  item.loading = false
                }
              })
            })
          }, 300)
          return true
        }
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    menuClickEvent({ node, menu }) {
      VxeUI.modal.message({
        content: `点击了${node.title} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 权限控制

**权限控制**：通过 `menu-config`.`visibleMethod` | `visible` | `disabled` 属性来控制菜单选项的操作权限，可以精确到每一个节点的显示隐藏与禁用控制

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @menu-click="menuClickEvent"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
        options: [
          [
            { code: '1', name: '新增', disabled: false, visible: true },
            { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', disabled: false, visible: true },
            {
              code: '3',
              name: '审批',
              disabled: false,
              visible: true,
              children: [
                { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', disabled: false, visible: true },
                { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', disabled: false, visible: true }
              ]
            },
            { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', disabled: false, visible: true }
          ],
          [
            {
              code: '11',
              name: '更多操作',
              disabled: false,
              visible: true,
              children: [
                { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', disabled: false, visible: true },
                { code: '14', name: '取消' }
              ]
            },
            { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', disabled: false, visible: true }
          ]
        ],
        visibleMethod({ node, options }) {
          options.forEach((list) => {
            list.forEach((item) => {
              if (item.code === '1' || item.code === '3') {
                item.disabled = node.title === '节点2'
              }
              if (item.code === '4' || item.code === '11') {
                item.visible = node.title === '节点3'
              }
            })
          })
          return true
        }
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    menuClickEvent({ node, menu }) {
      VxeUI.modal.message({
        content: `点击了${node.title} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

### 11. 拖拽

#### 拖拽调整节点顺序

**拖拽调整顺序**：通过 `drag` 启用行拖拽排序功能

**注意事项**：拖拽功能仅支持 `transform` 模式 拖拽排序树的数据是不会改变数据源的，如果需要改变数据可以放弃内置拖拽功能自行去实现排序功能

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="resultEvent">获取数据</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    resultEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const treeData = $tree.getFullData()
        console.log(treeData)
      }
    }
  }
}
</script>
```

#### 自定义图标

**自定义图标**：通过 `drag-config`.`icon` 设置自定义图标

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        icon: 'vxe-icon-sort'
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 拖拽辅助样式

**拖拽辅助样式**：通过 `drag-config`.`showGuidesStatus` 关闭拖拽辅助样式

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        showGuidesStatus: false
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 触发方式

**触发方式**：通过 `drag-config`.`trigger` 设置触发方式为图标按钮或节点，示例中同时开启了 `drag-config`.`showGuidesStatus` 显示拖拽辅助状态

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        trigger: 'default',
        showGuidesStatus: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**节点触发拖拽**：通过 `drag-config`.`trigger` 设置为 node 后拖拽整个节点即可调整顺序，示例中同时开启了 `drag-config`.`showGuidesStatus` 显示拖拽辅助状态

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        trigger: 'node',
        showGuidesStatus: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 拖拽事件

**节点拖拽事件**：通过 `node-dragstart`、`node-dragend` 事件监听拖拽开始与拖拽完成

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @node-dragstart="nodeDragstartEvent" @node-dragend="nodeDragendEvent"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    nodeDragstartEvent({ node }) {
      console.log(`拖拽开始 ${node.title}`)
    },
    nodeDragendEvent({ newNode, oldNode, dragPos }) {
      console.log(`拖拽完成，被拖拽行：${oldNode.title} 目标行：${newNode.title} 目标位置：${dragPos}`)
    }
  }
}
</script>
```

#### 自定义提示

**自定义提示**：通过 `drag-config`.`tooltipMethod` 自定义拖拽提示内容

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        tooltipMethod({ node }) {
          return `正在移动行：${node.title}`
        }
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**自定义提示插槽**：自定义 drag-tip 插槽模板，拖拽时显示自定义提示内容

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions">
      <template #drag-tip="{ node }">
        <div class="my-tree-drag-tip">
          <div class="my-tree-drag-text">移动行：{{ node.title }}</div>
          <div class="my-tree-drag-hint">（按 Ctrl / Command 键移动到子级）</div>
        </div>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isSelfToChildDrag: true,
        isToChildDrag: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-tree-drag-tip {
  display: flex;
  flex-direction: row;
  align-items: center;
}
.my-tree-drag-hint {
  color: red;
  font-size: 12px;
  padding-left: 16px;
}
</style>
```

#### 禁用拖拽按钮

**禁用拖拽按钮**：通过 `drag-config`.`disabledMethod` 控制拖拽按钮是否禁用

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        disabledMethod({ node }) {
          if (node.title === '节点4') {
            return true
          }
          return false
        }
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 拖拽按钮可视

**拖拽按钮可视**：通过 `drag-config`.`visibleMethod` 控制拖拽按钮是否允许显示

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        visibleMethod({ node }) {
          if (node.title === '节点4') {
            return true
          }
          return false
        }
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 同层级拖拽

**同层级拖拽**：通过 `drag-config`.`isPeerDrag` 启用同层级拖拽

**注意事项**：拖拽功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isPeerDrag: true
      },
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 跨层级拖拽

**跨层级拖拽**：通过 `drag-config`.`isCrossDrag` 启用跨层级拖拽

**注意事项**：拖拽功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true
      },
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 自己拖拽给自己子级

**自己拖拽给自己子级**：通过 `drag-config`.`isSelfToChildDrag` 启用允许自己拖拽给自己的子级

**注意事项**：拖拽功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isSelfToChildDrag: true
      },
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 拖拽转成子节点

**拖拽转成子节点**：通过 `drag-config`.`isToChildDrag` 启用便捷拖拽成子节点，拖拽的同时按住 Ctrl 键可以自动拖放到该节点的子级

**注意事项**：拖拽功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <vxe-tip status="primary" title="操作说明" icon="vxe-icon-question-circle-fill">
      <div>拖拽排序：鼠标拖拽可以将数据拖拽移动到任意节点中</div>
      <div>拖拽到子级：鼠标拖拽的同时按住 Ctrl 键或 Command 键移动到子级</div>
    </vxe-tip>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isSelfToChildDrag: true,
        isToChildDrag: true
      },
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 拖拽拦截

**拖拽拦截**：通过 `drag-config`.`dragStartMethod` 可以自定义处理拖拽开始时的拖动

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        showGuidesStatus: true,
        dragStartMethod({ node }) {
          if (node.title === '节点3') {
            VxeUI.modal.message({
              content: '该数据不允许拖拽调整顺序',
              status: 'warning'
            })
            return false
          }
          return true
        }
      },
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**拖拽结束确认**：通过 `drag-config`.`dragEndMethod` 可以自定义处理拖拽结束时的拖动

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        showGuidesStatus: true,
        async dragEndMethod() {
          const type = await VxeUI.modal.confirm({
            content: '请是否确认调整顺序？'
          })
          if (type === 'confirm') {
            return true
          }
          VxeUI.modal.message({
            content: '操作已取消',
            status: 'warning'
          })
          return false
        }
      },
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 懒加载

**懒加载**：配合懒加载实现任意层级拖拽排序

**小提示**：拖拽功能仅支持 `transform` 模式

**说明**：当启用 `drag-config`.`isToChildDrag` 允许拖拽到子节点时，懒加载的行默认需要先展开过后才允许拖拽 如果需要启用允许拖拽到未被懒加载的节点，可以通过 `drag-config`.`isAutoLazyLoadToChild` 或 `drag-config`.`isAutoExpandToChild` 启用

```vue
<template>
  <div>
    <vxe-tip status="primary" title="操作说明" icon="vxe-icon-question-circle-fill">
      <div>拖拽排序：鼠标拖拽可以将数据拖拽移动到任意节点中</div>
      <div>拖拽到子级：鼠标拖拽的同时按住 Ctrl 键或 Command 键移动到子级</div>
    </vxe-tip>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
const getNodeListApi = (node) => {
  return new Promise((resolve) => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { title: `${node.title}-1`, id: `${node.id}1`, hasChild: Math.random() * 10 < 6 },
        { title: `${node.title}-2`, id: `${node.id}2`, hasChild: Math.random() * 10 < 6 }
      ])
    }, 500)
  })
}
export default {
  data() {
    const treeOptions = {
      transform: true,
      lazy: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isSelfToChildDrag: true,
        isToChildDrag: true
      },
      nodeConfig: {
        isHover: true
      },
      loadMethod({ node }) {
        return getNodeListApi(node)
      },
      data: [
        { title: '节点2', id: '2', hasChild: true },
        { title: '节点3', id: '3', hasChild: true },
        { title: '节点4', id: '4', hasChild: true },
        { title: '节点5', id: '5', hasChild: false }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**自动展开子级**：通过 `drag-config`.`isAutoExpandToChild` 设置在拖拽到子级时自动展开父级，如果是懒加载行则自动触发加载

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
const getNodeListApi = (node) => {
  return new Promise((resolve) => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { title: `${node.title}-1`, id: `${node.id}1`, hasChild: Math.random() * 10 < 6 },
        { title: `${node.title}-2`, id: `${node.id}2`, hasChild: Math.random() * 10 < 6 }
      ])
    }, 500)
  })
}
export default {
  data() {
    const treeOptions = {
      transform: true,
      lazy: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isSelfToChildDrag: true,
        isToChildDrag: true,
        isAutoExpandToChild: true
      },
      nodeConfig: {
        isHover: true
      },
      loadMethod({ node }) {
        return getNodeListApi(node)
      },
      data: [
        { title: '节点2', id: '2', hasChild: true },
        { title: '节点3', id: '3', hasChild: true },
        { title: '节点4', id: '4', hasChild: true },
        { title: '节点5', id: '5', hasChild: false }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 跨树拖拽

**跨树拖拽**：`drag-config`.`isCrossTreeDrag` 启用跨树组件、多树组件互相拖拽

**注意事项**：拖拽功能仅支持 `transform` 模式

```vue
<template>
  <div>
    <div style="display: flex; flex-direction: row">
      <div style="flex-grow: 1; border: 1px solid red; margin: 0 8px; padding: 8px">
        <vxe-button status="success" @click="resultEvent1">获取数据1</vxe-button>
        <vxe-tree ref="treeRef1" v-bind="treeOptions1"></vxe-tree>
      </div>
      <div style="flex-grow: 1; border: 1px solid red; margin: 0 8px; padding: 8px">
        <vxe-button status="success" @click="resultEvent2">获取数据2</vxe-button>
        <vxe-tree ref="treeRef2" v-bind="treeOptions2"></vxe-tree>
      </div>
      <div style="flex-grow: 1; border: 1px solid red; margin: 0 8px; padding: 8px">
        <vxe-button status="success" @click="resultEvent3">获取数据3</vxe-button>
        <vxe-tree ref="treeRef3" v-bind="treeOptions3"></vxe-tree>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions1 = {
      height: 400,
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isCrossTreeDrag: true
      },
      data: [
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
        { title: '节点3-4', id: '34', parentId: '3' }
      ]
    }
    const treeOptions2 = {
      height: 400,
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isCrossTreeDrag: true
      },
      data: [
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' }
      ]
    }
    const treeOptions3 = {
      height: 400,
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isCrossTreeDrag: true
      },
      data: [{ title: '节点5', id: '5', parentId: null }]
    }
    return {
      treeOptions1,
      treeOptions2,
      treeOptions3
    }
  },
  methods: {
    resultEvent1() {
      const $tree = this.$refs.treeRef1
      if ($tree) {
        const treeData = $tree.getFullData()
        console.log(treeData)
      }
    },
    resultEvent2() {
      const $tree = this.$refs.treeRef2
      if ($tree) {
        const treeData = $tree.getFullData()
        console.log(treeData)
      }
    },
    resultEvent3() {
      const $tree = this.$refs.treeRef3
      if ($tree) {
        const treeData = $tree.getFullData()
        console.log(treeData)
      }
    }
  }
}
</script>
```

### 12. 懒加载

#### 懒加载子节点

**懒加载节点**：通过 `lazy` 和 `has-child-field` 指定当前节点是否使用异步加载，当点击展开时会自动调用 `load-method` 去加载子节点

**异步加载**：当节点被勾选时，异步加载后的子节点也会被自动选中

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
function getNodeListApi(node) {
  return new Promise((resolve) => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { title: `${node.title}-1`, id: `${node.id}1`, hasChild: Math.random() * 10 < 6 },
        { title: `${node.title}-2`, id: `${node.id}2`, hasChild: Math.random() * 10 < 6 }
      ])
    }, 500)
  })
}
export default {
  data() {
    const treeOptions = {
      transform: true,
      lazy: true,
      showCheckbox: true,
      hasChildField: 'hasChild',
      nodeConfig: {
        isHover: true
      },
      loadMethod({ node }) {
        return getNodeListApi(node)
      },
      data: [
        { title: '节点2', id: '2', hasChild: true },
        { title: '节点3', id: '3', hasChild: true },
        { title: '节点4', id: '4', hasChild: true },
        { title: '节点5', id: '5', hasChild: false }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 加载失败

**加载失败**：当调用 `load-method` 加载子节点失败时，可以继续点击重新加载

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions" @load-success="loadSuccess" @load-error="loadError"> </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
const getNodeListApi = (node) => {
  return new Promise((resolve, reject) => {
    // 模拟后端接口
    setTimeout(() => {
      if (Math.random() * 10 < 4) {
        resolve([
          { title: `${node.title}-1`, id: `${node.id}1` },
          { title: `${node.title}-2`, id: `${node.id}2` }
        ])
      } else {
        reject(new Error())
      }
    }, 500)
  })
}
export default {
  data() {
    const treeOptions = {
      transform: true,
      lazy: true,
      showCheckbox: true,
      nodeConfig: {
        isHover: true
      },
      loadMethod({ node }) {
        return getNodeListApi(node)
      },
      data: [
        { title: '节点2', id: '2', hasChild: true },
        { title: '节点3', id: '3', hasChild: true },
        { title: '节点4', id: '4', hasChild: true },
        { title: '节点5', id: '5', hasChild: false }
      ]
    }
    return {
      treeOptions
    }
  },
  methods: {
    loadSuccess() {
      VxeUI.modal.message({
        content: '加载成功',
        status: 'success'
      })
    },
    loadError() {
      VxeUI.modal.message({
        content: '加载失败',
        status: 'error'
      })
    }
  }
}
</script>
```

#### 显示连接线

**显示连接线**：通过 `show-line` 开启连接线显示，示例中懒加载树展开子节点后同样会显示连接线

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
const getNodeListApi = (node) => {
  return new Promise((resolve) => {
    // 模拟后端接口
    setTimeout(() => {
      resolve([
        { title: `${node.title}-1`, id: `${node.id}1`, hasChild: Math.random() * 10 < 6 },
        { title: `${node.title}-2`, id: `${node.id}2`, hasChild: Math.random() * 10 < 6 }
      ])
    }, 500)
  })
}
export default {
  data() {
    const treeOptions = {
      transform: true,
      lazy: true,
      showCheckbox: true,
      showLine: true,
      hasChildField: 'hasChild',
      iconOpen: 'vxe-icon-square-minus',
      iconClose: 'vxe-icon-square-plus',
      nodeConfig: {
        isHover: true
      },
      loadMethod({ node }) {
        return getNodeListApi(node)
      },
      data: [
        { title: '节点2', id: '2', hasChild: true },
        { title: '节点3', id: '3', hasChild: true },
        { title: '节点4', id: '4', hasChild: true },
        { title: '节点5', id: '5', hasChild: false }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

### 13. 增删节点

#### 新增节点

**插入节点**：通过调用 `insert`、`insertAt`、`insertNextAt`、`insertChild` 方法新增临时节点，示例中通过按钮分别实现顶部、底部、当前节点、下一行、子节点插入 插入子节点后调用 `setExpandNode` 方法展开该节点，调用 `getInsertRecords` 方法获取新增的记录

**小提示**：插入临时节点只支持 `transform` 模式

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="insertEvent">顶部插入</vxe-button>
      <vxe-button status="primary" @click="insertAtEvent">底部插入</vxe-button>
      <vxe-button status="success" @click="getInsertEvent">获取新增</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions">
      <template #extra="{ node }">
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNodeEvent(node)">当前插入</vxe-button>
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNextNodeEvent(node)">下一行插入</vxe-button>
        <vxe-button mode="text" status="primary" icon="vxe-icon-add-sub" @click="insertChildEvent(node)">插入子节点</vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    insertEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          title: `标题 ${Date.now()}`
        }
        $tree.insert(record)
      }
    },
    insertAtEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          title: `标题 ${Date.now()}`
        }
        $tree.insertAt(record, -1)
      }
    },
    insertNodeEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          parentId: node.parentId,
          title: `标题 ${Date.now()}`
        }
        $tree.insertAt(record, node)
      }
    },
    insertNextNodeEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          parentId: node.parentId,
          title: `标题 ${Date.now()}`
        }
        $tree.insertNextAt(record, node)
      }
    },
    async insertChildEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          title: `标题 ${Date.now()}`
        }
        await $tree.insertChild(record, node)
        $tree.setExpandNode(node, true)
      }
    },
    getInsertEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const insertRecords = $tree.getInsertRecords()
        VxeUI.modal.message({
          content: `新增节点：${insertRecords.length}个`,
          status: 'success'
        })
        console.log('新增：', insertRecords)
      }
    }
  }
}
</script>
```

#### 删除节点

**删除节点**：通过调用 `remove` 方法临时删除，调用 `getRemoveRecords` 方法获取删除的记录

**小提示**：删除时节点只支持 `transform` 模式

```vue
<template>
  <div>
    <div>
      <vxe-button status="error" @click="getRemoveEvent">获取删除</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions">
      <template #extra="{ node }">
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill" @click="removeEvent(node)">删除</vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    removeEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.remove(node)
      }
    },
    getRemoveEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const removeRecords = $tree.getRemoveRecords()
        VxeUI.modal.message({
          content: `删除节点：${removeRecords.length}个`,
          status: 'success'
        })
        console.log('删除：', removeRecords)
      }
    }
  }
}
</script>
```

#### 增删操作

**增删操作**：实现增加、删除节点操作，示例中通过按钮分别调用 `insert`、`insertAt`、`insertNextAt`、`insertChild` 方法在顶部、底部、当前节点、下一行、子节点插入新节点，插入子节点后调用 `setExpandNode` 方法展开该节点 调用 `remove` 方法临时删除节点，调用 `getInsertRecords`、`getRemoveRecords` 方法获取新增与删除的记录

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="insertEvent">顶部插入</vxe-button>
      <vxe-button status="primary" @click="insertAtEvent">底部插入</vxe-button>
      <vxe-button status="success" @click="getInsertEvent">获取新增</vxe-button>
      <vxe-button status="error" @click="getRemoveEvent">获取删除</vxe-button>
    </div>

    <vxe-tree ref="treeRef" v-bind="treeOptions">
      <template #extra="{ node }">
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNodeEvent(node)">当前插入</vxe-button>
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNextNodeEvent(node)">下一行插入</vxe-button>
        <vxe-button mode="text" status="primary" icon="vxe-icon-add-sub" @click="insertChildEvent(node)">插入子节点</vxe-button>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill" @click="removeEvent(node)">删除</vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  },
  methods: {
    insertEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          title: `标题 ${Date.now()}`
        }
        $tree.insert(record)
      }
    },
    insertAtEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          title: `标题 ${Date.now()}`
        }
        $tree.insertAt(record, -1)
      }
    },
    insertNodeEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          parentId: node.parentId,
          title: `标题 ${Date.now()}`
        }
        $tree.insertAt(record, node)
      }
    },
    insertNextNodeEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          parentId: node.parentId,
          title: `标题 ${Date.now()}`
        }
        $tree.insertNextAt(record, node)
      }
    },
    async insertChildEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const record = {
          id: Date.now(),
          title: `标题 ${Date.now()}`
        }
        await $tree.insertChild(record, node)
        $tree.setExpandNode(node, true)
      }
    },
    getInsertEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const insertRecords = $tree.getInsertRecords()
        VxeUI.modal.message({
          content: `新增节点：${insertRecords.length}个`,
          status: 'success'
        })
        console.log('新增：', insertRecords)
      }
    },
    removeEvent(node) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.remove(node)
      }
    },
    getRemoveEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        const removeRecords = $tree.getRemoveRecords()
        VxeUI.modal.message({
          content: `删除节点：${removeRecords.length}个`,
          status: 'success'
        })
        console.log('删除：', removeRecords)
      }
    }
  }
}
</script>
```

### 14. 滚动条

#### 原生滚动条

##### 使用滚动条

**原生滚动条**：设置 `use-scrollbar` 为 false 时使用原生滚动条

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: false,
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 虚拟滚动条

##### 使用滚动条

**虚拟滚动条**：默认使用原生滚动条，开启 `use-scrollbar` 后会使用虚拟滚动条

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**是否显示滚动条**：通过 `scrollbar-config`.`visible` 来禁用滚动条，示例中通过开关动态切换

```vue
<template>
  <div>
    是否显示:<vxe-switch v-model="treeOptions.scrollbarConfig.visible"></vxe-switch>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      scrollbarConfig: {
        visible: false
      },
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

##### 滚动条宽度

**滚动条宽度**：通过 `scrollbar-config`.`width` 设置纵向滚动条的厚度，通过 height 设置横向滚动条的厚度，示例中通过滑块动态调整滚动条厚度

```vue
<template>
  <div>
    滚动条宽度：<vxe-slider v-model="treeOptions.scrollbarConfig.width" immediate show-tooltip></vxe-slider>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      scrollbarConfig: {
        width: 6
      },
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

##### 滚动条颜色

**滚动条背景色**：可以通过 CSS 变量修改滚动条背景色，示例中在树容器上设置 --vxe-ui-scrollbar-track-background-color、--vxe-ui-scrollbar-thumb-background-color 等变量，通过取色器动态调整轨道背景色与滑块背景色

```vue
<template>
  <div>
    轨道背景色：<vxe-color-picker v-model="trackBgColor" :colors="colorList" show-eye-dropper clearable></vxe-color-picker> 滑块背景色：<vxe-color-picker v-model="thumbBgColor" :colors="colorList" show-eye-dropper></vxe-color-picker>

    <vxe-tree
      v-bind="treeOptions"
      :style="{
        '--vxe-ui-scrollbar-track-background-color': trackBgColor,
        '--vxe-ui-scrollbar-thumb-background-color': thumbBgColor,
        '--vxe-ui-scrollbar-thumb-hover-background-color': thumbHoverBgColor,
        '--vxe-ui-scrollbar-thumb-active-background-color': thumbActiveBgColor
      }"
    ></vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    const trackBgColor = 'transparent'
    const thumbBgColor = '#00BFFF'
    const colorList = [
      '#DC143C',
      '#FF1493',
      '#FF00FF',
      '#9932CC',
      '#6A5ACD',
      '#0000FF',
      '#00008B',
      '#778899',
      '#1E90FF',
      '#00BFFF',
      '#5F9EA0',
      '#00FFFF',
      '#008080',
      '#7FFFAA',
      '#3CB371',
      '#8FBC8F',
      '#008000',
      '#7CFC00',
      '#556B2F',
      '#FFFFE0',
      '#FFFF00',
      '#808000',
      '#EEE8AA',
      '#FFD700',
      '#FFA500',
      '#FF4500',
      '#FA8072',
      '#FF0000',
      '#800000',
      '#C0C0C0'
    ]
    return {
      treeOptions,
      trackBgColor,
      thumbBgColor,
      colorList
    }
  },
  computed: {
    thumbHoverBgColor() {
      return VxeUI.color.darken(this.thumbBgColor, 5)
    },
    thumbActiveBgColor() {
      return VxeUI.color.darken(this.thumbBgColor, 10)
    }
  }
}
</script>
```

##### 显示位置

**显示位置**：通过 `scrollbar-config`.`yConfig`.`position` 设置纵向滚动条的显示位置（left/right），示例中通过单选按钮动态切换 开启 `scrollbar-config`.`padding` 后，滚动区域会预留出滚动条的边距，内容不会与滚动条重叠，示例中通过开关动态切换

```vue
<template>
  <div>
    Y：<vxe-radio-group v-model="scrollbarConfig.yConfig.position">
      <vxe-radio-button checked-value="left" content="left"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="right"></vxe-radio-button>
    </vxe-radio-group>
    边距：<vxe-switch v-model="scrollbarConfig.padding"></vxe-switch>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const scrollbarConfig = {
      padding: false,
      yConfig: {
        position: 'left'
      }
    }
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      scrollbarConfig,
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      scrollbarConfig,
      treeOptions
    }
  }
}
</script>
```

##### 自动隐藏

**自动隐藏**：开启 `scrollbar-config`.`autoHide` 后，滚动条会在不悬浮时自动隐藏，鼠标悬浮到树上时再显示，示例中通过开关动态切换

```vue
<template>
  <div>
    自动隐藏:<vxe-switch v-model="treeOptions.scrollbarConfig.autoHide"></vxe-switch>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      scrollbarConfig: {
        autoHide: true
      },
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

##### 悬浮滚动条

**悬浮滚动条**：开启 `scrollbar-config`.`fluent-overlay` 后会使用悬浮叠加滚动条，默认显示为细线，鼠标悬浮到滚动条上时滑块变宽，示例中通过开关动态切换自动隐藏

```vue
<template>
  <div>
    自动隐藏:<vxe-switch v-model="treeOptions.scrollbarConfig.autoHide"></vxe-switch>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      scrollbarConfig: {
        fluentOverlay: true
      },
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

**配合自动隐藏**：在悬浮叠加滚动条的基础上开启 `scrollbar-config`.`autoHide` 后，滚动条会在不悬浮时自动隐藏，示例中通过开关动态切换

```vue
<template>
  <div>
    自动隐藏:<vxe-switch v-model="treeOptions.scrollbarConfig.autoHide"></vxe-switch>

    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      height: 300,
      transform: true,
      useScrollbar: true,
      scrollbarConfig: {
        autoHide: true,
        fluentOverlay: true
      },
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点10', id: '10', parentId: null },
        { title: '节点10-1', id: '101', parentId: '10' },
        { title: '节点10-1', id: '102', parentId: '10' },
        { title: '节点11', id: '11', parentId: null },
        { title: '节点12', id: '12', parentId: null },
        { title: '节点13', id: '13', parentId: null },
        { title: '节点14', id: '14', parentId: null },
        { title: '节点14-1', id: '141', parentId: '14' },
        { title: '节点14-1', id: '142', parentId: '14' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

### 15. 虚拟滚动 - 海量数据

#### 纵向虚拟滚动

**虚拟滚动**：通过 `virtual-y-config`.`enabled` 与 `virtual-y-config`.`gt` 组合开启，其中 `enabled` 为总开关，`gt` 是指当总行数大于指定节点数时自动开启。

**理论上限**：理论上限：最大可以支持 80w 个节点，当 gt 为 0 时为总是启用。

**小提示**：启用纵向虚拟滚动必须要有 `height` 或 `max-height`

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      height: 400,
      virtualYConfig: {
        enabled: true,
        gt: 0
      },
      data: [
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
        { title: '节点5', id: '5', parentId: null },
        { title: '节点6', id: '6', parentId: null },
        { title: '节点7', id: '7', parentId: null },
        { title: '节点7-1', id: '71', parentId: '7' },
        { title: '节点7-2', id: '72', parentId: '7' },
        { title: '节点7-3', id: '73', parentId: '7' },
        { title: '节点7-4', id: '74', parentId: '7' },
        { title: '节点7-5', id: '75', parentId: '7' },
        { title: '节点8', id: '8', parentId: null },
        { title: '节点9', id: '9', parentId: null },
        { title: '节点9-1', id: '91', parentId: '9' },
        { title: '节点9-2', id: '92', parentId: '9' },
        { title: '节点9-3', id: '93', parentId: '9' },
        { title: '节点9-3-1', id: '931', parentId: '93' },
        { title: '节点9-3-2', id: '932', parentId: '93' },
        { title: '节点9-3-3', id: '933', parentId: '93' },
        { title: '节点9-3-4', id: '934', parentId: '93' },
        { title: '节点9-4', id: '94', parentId: '9' },
        { title: '节点9-5', id: '95', parentId: '9' },
        { title: '节点9-6', id: '96', parentId: '9' },
        { title: '节点9-7', id: '97', parentId: '9' },
        { title: '节点9-8', id: '98', parentId: '9' },
        { title: '节点9-9', id: '99', parentId: '9' }
      ]
    }
    return {
      treeOptions
    }
  }
}
</script>
```

#### 连接线

**连接线**：节点连接线支持虚拟滚动，通过 `show-line` 显示节点连接线。示例中开启了虚拟滚动 `virtual-y-config`.`enabled`，并通过按钮调用 `setAllExpandNode` 展开或关闭所有节点

```vue
<template>
  <div>
    显示连接线：<vxe-switch v-model="treeOptions.showLine"></vxe-switch>

    <vxe-button status="primary" @click="expandAllEvent">展开所有</vxe-button>
    <vxe-button status="primary" @click="clearAllEvent">关闭所有</vxe-button>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      loading: false,
      height: 800,
      transform: true,
      showLine: true,
      showCheckbox: true,
      titleField: 'name',
      virtualYConfig: {
        enabled: true,
        gt: 0
      },
      data: []
    }
    return {
      treeOptions
    }
  },
  mounted() {
    this.loadList()
  },
  methods: {
    loadList() {
      this.treeOptions.loading = true
      fetch('https://vxeui.com/resource/json/provinces_list.json')
        .then((res) => res.json())
        .then((data) => {
          this.treeOptions.loading = false
          this.treeOptions.data = data
        })
    },
    expandAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(true)
      }
    },
    clearAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(false)
      }
    }
  }
}
</script>
```

#### 函数式加载

**函数式加载**：当数据量达到上万时，通过数据双向绑定将会影响性能，可以通过调用 `reloadData` 来加载数据，示例中通过按钮调用 `setAllExpandNode` 展开或关闭所有节点

```vue
<template>
  <div>
    <vxe-button status="primary" @click="expandAllEvent">展开所有</vxe-button>
    <vxe-button status="primary" @click="clearAllEvent">关闭所有</vxe-button>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      loading: false,
      height: 800,
      transform: true,
      showCheckbox: true,
      titleField: 'name',
      virtualYConfig: {
        enabled: true,
        gt: 0
      }
    }
    return {
      treeOptions
    }
  },
  methods: {
    loadList() {
      this.treeOptions.loading = true
      fetch('/resource/json/provinces_list.json')
        .then((res) => res.json())
        .then((data) => {
          this.treeOptions.loading = false
          const $tree = this.$refs.treeRef
          if ($tree) {
            $tree.reloadData(data)
          }
        })
    },
    expandAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(true)
      }
    },
    clearAllEvent() {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.setAllExpandNode(false)
      }
    }
  },
  mounted() {
    this.loadList()
  }
}
</script>
```

#### 滚动到指定位置

**滚动到指定位置**：可以通过 `scrollToNodeId` 将滚动条滚动到指定的节点，如果该节点未展开，则会自动展开，示例中通过按钮定位到指定节点

```vue
<template>
  <div>
    <vxe-button @click="scrollEvent('527')">定位-深圳南山区</vxe-button>
    <vxe-button @click="scrollEvent('30')">定位-上海虹口区</vxe-button>
    <vxe-button @click="scrollEvent('92')">定位-重庆市云阳县</vxe-button>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      loading: false,
      height: 600,
      transform: true,
      titleField: 'name',
      virtualYConfig: {
        enabled: true,
        gt: 0
      }
    }
    return {
      treeOptions
    }
  },
  created() {
    this.loadList()
  },
  methods: {
    loadList() {
      this.treeOptions.loading = true
      fetch('/resource/json/provinces_list.json')
        .then((res) => res.json())
        .then((data) => {
          this.treeOptions.loading = false
          const $tree = this.$refs.treeRef
          if ($tree) {
            $tree.reloadData(data)
          }
        })
    },
    scrollEvent(nodeId) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.scrollToNodeId(nodeId)
      }
    }
  }
}
</script>
```

### 16. 自定义插槽模板

#### 自定义标题模板

**自定义标题插槽模板**：通过 title 插槽自定义节点标题内容，示例中标题前后分别添加了图标

```vue
<template>
  <div>
    <vxe-tree transform :data="treeList">
      <template #title="{ node }">
        <vxe-icon status="success" name="chart-bar-y"></vxe-icon>
        <span>{{ node.title }}</span>
        <vxe-icon status="error" name="warning-triangle"></vxe-icon>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      treeList
    }
  }
}
</script>
```

#### 自定义图标模板

**自定义图标插槽模板**：通过 icon 插槽自定义节点展开/收起图标，示例中根据 isExpand 参数分别显示减号与加号图标

```vue
<template>
  <div>
    <vxe-tree transform :data="treeList">
      <template #icon="{ isExpand }">
        <vxe-icon v-if="isExpand" status="success" name="square-minus"></vxe-icon>
        <vxe-icon v-else status="error" name="square-plus"></vxe-icon>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      treeList
    }
  }
}
</script>
```

#### 自定义右侧模板

**自定义右侧插槽模板**：通过 extra 插槽在节点右侧自定义扩展内容，示例中放置了查看链接与删除按钮

```vue
<template>
  <div>
    <vxe-tree transform :data="treeList">
      <template #extra>
        <vxe-link href="https://vxeui.com/" status="primary">查看</vxe-link>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill">删除</vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      treeList
    }
  }
}
</script>
```

#### 自定义头部模板

**自定义头部插槽模板**：通过 header 插槽自定义树头部区域，示例中放置了公告栏提示

```vue
<template>
  <div>
    <vxe-tree transform height="300" :data="treeList">
      <template #header>
        <vxe-notice-bar style="background: burlywood">自定义头部区域</vxe-notice-bar>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      treeList
    }
  }
}
</script>
```

#### 自定义尾部模板

**自定义尾部插槽模板**：通过 footer 插槽自定义树底部区域，示例中放置了公告栏提示

```vue
<template>
  <div>
    <vxe-tree transform height="300" :data="treeList">
      <template #footer>
        <vxe-notice-bar style="background: burlywood">自定义尾部区域</vxe-notice-bar>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = [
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
    return {
      treeList
    }
  }
}
</script>
```

#### 自定义空数据模板

**自定义空数据插槽模板**：通过 empty 插槽自定义空数据时的提示内容，示例中树数据为空时显示「没有更多数据了！」

```vue
<template>
  <div>
    <vxe-tree transform height="300" :data="treeList">
      <template #empty>
        <vxe-empty content="没有更多数据了！"></vxe-empty>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeList = []
    return {
      treeList
    }
  }
}
</script>
```

#### 自定义拖拽提示模板

**自定义拖拽提示模板**：通过 drag-tip 插槽自定义拖拽提示模板，示例中显示当前移动行的名称 示例开启 `drag` 与 `drag-config`.`isToChildDrag`，拖拽时按住 Ctrl 键可移动到子级，提示文案中对此做了说明

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions">
      <template #drag-tip="{ node }">
        <div class="my-tree-drag-tip">
          <div class="my-tree-drag-text">移动行：{{ node.title }}</div>
          <div class="my-tree-drag-hint">（按 Ctrl / Command 键移动到子级）</div>
        </div>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      transform: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isSelfToChildDrag: true,
        isToChildDrag: true
      },
      data: [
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
    }
    return {
      treeOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-tree-drag-tip {
  display: flex;
  flex-direction: row;
  align-items: center;
}
.my-tree-drag-hint {
  color: red;
  font-size: 12px;
  padding-left: 16px;
}
</style>
```

### 17. 功能示例

#### 实现右侧下拉按钮

**实现右侧下拉按钮**：通过 extra 插槽自定义节点右侧的显示内容，示例中在节点右侧放置了带下拉菜单的按钮

```vue
<template>
  <div>
    <vxe-tree v-bind="treeOptions">
      <template #extra>
        <vxe-button mode="text" :options="downBtns" :show-dropdown-icon="false" @dropdown-click="dropdownClickEvent">
          <vxe-icon name="ellipsis-h"></vxe-icon>
        </vxe-button>
      </template>
    </vxe-tree>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions = {
      transform: true,
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      data: [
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
    }
    const downBtns = [
      { name: '3', content: '查看' },
      { name: '1', content: '插入' },
      { name: '2', content: '删除' },
      { name: '3', content: '编辑' }
    ]
    return {
      treeOptions,
      downBtns
    }
  },
  methods: {
    dropdownClickEvent(params) {
      VxeUI.modal.message({
        content: `点击了 ${params.name}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 滚动到节点

**定位节点**：通过调用 `scrollToNodeId` 方法滚动到对应的节点。该功能对于很多场景都非常有用，调用定位可以使节点始终保持在可视区内 示例中通过 `height` 设置固定高度，点击按钮实现定位到对应节点

```vue
<template>
  <div>
    <div>
      <vxe-button @click="scrollNodeEvent('3')">定位节点3</vxe-button>
      <vxe-button @click="scrollNodeEvent('332')">定位节点3-3-1</vxe-button>
      <vxe-button @click="scrollNodeEvent('432')">定位节点4-3-2</vxe-button>
      <vxe-button @click="scrollNodeEvent('5')">定位节点5</vxe-button>
    </div>

    <vxe-tree transform ref="treeRef" height="300" title-field="title" key-field="id" parent-field="parentId" :node-config="nodeConfig" :data="treeList"> </vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const nodeConfig = {
      isHover: true
    }
    const treeList = [
      { title: '节点1', id: '1', parentId: null },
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
      { title: '节点5', id: '5', parentId: null },
      { title: '节点6', id: '6', parentId: null }
    ]
    return {
      nodeConfig,
      treeList
    }
  },
  methods: {
    scrollNodeEvent(nodeId) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.scrollToNodeId(nodeId)
      }
    }
  }
}
</script>
```

**虚拟滚动**：启用 `virtual-y-config`.`enabled` 虚拟滚动后，同样可以通过调用 `scrollToNodeId` 方法定位到对应的节点

```vue
<template>
  <div>
    <vxe-button @click="scrollEvent('527')">定位-深圳南山区</vxe-button>
    <vxe-button @click="scrollEvent('30')">定位-上海虹口区</vxe-button>
    <vxe-button @click="scrollEvent('92')">定位-重庆市云阳县</vxe-button>

    <vxe-tree ref="treeRef" v-bind="treeOptions"></vxe-tree>
  </div>
</template>

<script>
export default {
  data() {
    const treeOptions = {
      loading: false,
      height: 400,
      transform: true,
      titleField: 'name',
      virtualYConfig: {
        enabled: true,
        gt: 0
      }
    }
    return {
      treeOptions
    }
  },
  created() {
    this.loadList()
  },
  methods: {
    loadList() {
      this.treeOptions.loading = true
      fetch('/resource/json/provinces_list.json')
        .then((res) => res.json())
        .then((data) => {
          this.treeOptions.loading = false
          const $tree = this.$refs.treeRef
          if ($tree) {
            $tree.reloadData(data)
          }
        })
    },
    scrollEvent(nodeId) {
      const $tree = this.$refs.treeRef
      if ($tree) {
        $tree.scrollToNodeId(nodeId)
      }
    }
  }
}
</script>
```

#### 实现树穿梭框选择

**实现树穿梭框选择**：实现树穿梭框选择，通过 `show-checkbox` 勾选节点后点击按钮调用 `getCheckboxRecords`、`clearCheckboxNode`、`remove`、`insertAt` 方法实现两棵树之间的节点穿梭 通过 `getRecordset`、`getFullData` 方法获取新增、删除与现有的数据 也支持通过 `drag-config`.`isCrossTreeDrag` 跨树直接拖拽

**跨树拖拽**：跨树拖拽需要确保数据主键不重复，通过 `key-field` 指定主键字段名

```vue
<template>
  <div>
    <vxe-button status="success" @click="resultEvent1">获取数据1</vxe-button>
    <vxe-button status="success" @click="resultEvent2">获取数据2</vxe-button>
    <div class="my-tree-transfer">
      <div class="my-tree-transfer-left">
        <vxe-tree ref="treeRef1" v-bind="treeOptions1"></vxe-tree>
      </div>
      <div class="my-tree-transfer-handle">
        <vxe-button-group vertical>
          <vxe-button status="primary" icon="vxe-icon-arrow-double-right" style="width: 100%" @click="addEvent"></vxe-button>
          <vxe-button status="error" icon="vxe-icon-arrow-double-left" style="width: 100%" @click="delEvent"></vxe-button>
        </vxe-button-group>
      </div>
      <div class="my-tree-transfer-right">
        <vxe-tree ref="treeRef2" v-bind="treeOptions2"></vxe-tree>
      </div>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const treeOptions1 = {
      height: '100%',
      transform: true,
      titleField: 'title',
      keyField: 'id',
      parentField: 'parentId',
      showCheckbox: true,
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isCrossTreeDrag: true
      },
      data: [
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
    }
    const treeOptions2 = {
      height: '100%',
      transform: true,
      titleField: 'title',
      keyField: 'id',
      parentField: 'parentId',
      showCheckbox: true,
      emptyText: '请从左侧选择数据',
      drag: true,
      dragConfig: {
        isCrossDrag: true,
        isCrossTreeDrag: true
      },
      data: []
    }
    return {
      treeOptions1,
      treeOptions2
    }
  },
  methods: {
    addEvent() {
      const $tree1 = this.$refs.treeRef1
      const $tree2 = this.$refs.treeRef2
      if ($tree1 && $tree2) {
        const selectRecords = $tree1.getCheckboxRecords()
        if (selectRecords.length) {
          $tree1.clearCheckboxNode()
          $tree1.remove(selectRecords)
          $tree2.insertAt(selectRecords, -1)
        } else {
          VxeUI.modal.message({
            content: '请勾选左侧数据',
            status: 'warning'
          })
        }
      }
    },
    delEvent() {
      const $tree1 = this.$refs.treeRef1
      const $tree2 = this.$refs.treeRef2
      if ($tree1 && $tree2) {
        const selectRecords = $tree2.getCheckboxRecords()
        if (selectRecords.length) {
          $tree2.clearCheckboxNode()
          $tree2.remove(selectRecords)
          $tree1.insertAt(selectRecords, -1)
        } else {
          VxeUI.modal.message({
            content: '请勾选右侧数据',
            status: 'warning'
          })
        }
      }
    },
    resultEvent1() {
      const $tree1 = this.$refs.treeRef1
      if ($tree1) {
        const { insertRecords, removeRecords } = $tree1.getRecordset()
        const treeData = $tree1.getFullData()
        VxeUI.modal.message({
          content: `新增：${insertRecords.length} 删除：${removeRecords.length} 现有：${treeData.length}`,
          status: 'success'
        })
      }
    },
    resultEvent2() {
      const $tree2 = this.$refs.treeRef2
      if ($tree2) {
        const { insertRecords, removeRecords } = $tree2.getRecordset()
        const treeData = $tree2.getFullData()
        VxeUI.modal.message({
          content: `新增：${insertRecords.length} 删除：${removeRecords.length} 现有：${treeData.length}`,
          status: 'success'
        })
      }
    }
  }
}
</script>

<style lang="scss" scoped>
.my-tree-transfer {
  display: flex;
  height: 400px;
  overflow: hidden;
}
.my-tree-transfer-handle {
  display: flex;
  flex-direction: column;
  justify-content: center;
  flex-shrink: 0;
  padding: 0 5px;
  width: 50px;
}
.my-tree-transfer-left,
.my-tree-transfer-right {
  width: 50%;
  padding: 8px;
  border-radius: 4px;
  border: 1px solid #999999;
  overflow: hidden;
}
</style>
```

## API

### vxe-tree Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| data | any[] |  |  |  | 数据 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| show-overflow | boolean | true |  |  | 当内容过长时显示为省略号，该功能目前只能是 true 不支持关闭 |  |
| empty-text | string |  |  | 3.16.9 | 空数据时显示的内容 |  |
| height | number |  |  | 3.0.62 | 树的高度 |  |
| min-height | number |  |  | 3.0.62 | 树最小高度 |  |
| max-height | number |  |  | 3.7.6 | 树的最大高度 |  |
| title-field | string | title |  |  | 节点标题字段 |  |
| value-field | string |  |  |  | 节点选定值字段 |  |
| key-field | string | id |  |  | 节点主键字段 |  |
| children-field | string | children |  |  | 子节点字段 |  |
| parent-field | string | parentId |  |  | 用于 transform，父节点字段 |  |
| has-child-field | string | hasChild |  |  | 只对 lazy 有效，是否懒加载子节点字段 |  |
| transform | boolean | false |  |  | 自动将列表转为树结构 |  |
| drag | boolean | false |  | 3.11.0 | 行拖拽配置项 |  |
| is-current | boolean | false |  |  | 已废弃，请使用 node-config.isCurrent | ❌ 已废弃 |
| is-hover | boolean | false |  |  | 已废弃，请使用 node-config.isHover | ❌ 已废弃 |
| show-line | boolean | false |  |  | 是否显示连接线 |  |
| line-config | VxeTreePropTypes.LineConfig |  |  | 3.21.1 | 连接线配置项 |  |
| line-config.showRootLine | boolean | true |  |  | 是否显示树的根节点连接线 |  |
| line-config.lineType | string | solid | solid,dashed,dotted |  | 连接线的样式（实线、虚线、点线） |  |
| line-config.lineWidth | number |  |  |  | 连接线的宽度（单位 px） |  |
| line-config.lineColor | string |  |  |  | 连接线的颜色 |  |
| accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |  |
| trigger | string | default | default,node |  | 树节点触发方式 |  |
| indent | number | 20 |  |  | 树节点的缩进 |  |
| expand-all | boolean | false |  | 3.5.21 | 默认展开所有节点（只会在初始化时被触发一次） |  |
| expand-node-keys | string[] |  |  | 3.9.32 | 默认展开指定节点（只会在初始化时被触发一次） |  |
| node-config | any |  |  |  | 节点配置项 |  |
| node-config.isHover | boolean | false |  |  | 当鼠标移到节点时，是否要高亮当前节点 |  |
| node-config.isCurrent | boolean | false |  |  | 当鼠标点击节点时，是否要高亮当前节点 |  |
| node-config.currentMethod | ({ node }) => boolean |  |  |  | 是否允许选中当前节点的方法，该方法的返回值用来决定这一节点是否可以选中 |  |
| node-config.trigger | string | default | default, parent, child |  | 触发方式，支持父节点（parent），子节点（child） |  |
| sort-config | VxeTreePropTypes.SortConfig |  |  | 3.20.39 | 排序配置项 |  |
| sort-config.enabled | boolean | false |  |  | 是否启用 |  |
| sort-config.defaultSort |  |  |  |  | 默认排序 |  |
| sort-config.defaultSort.field | string |  |  |  | 列字段名 |  |
| sort-config.defaultSort.order | string |  | asc,desc |  | 排序方式 |  |
| sort-config.sortMethod | ({ data }) => any[] |  |  |  | 自定义排序方法，当触发排序时会调用该函数，返回排序后的列表 |  |
| drag-config | any |  |  | 3.11.0 | 行拖拽配置项 |  |
| drag-config.showIcon | boolean | true |  |  | 显示触发按钮图标 |  |
| drag-config.showDragTip | boolean | true |  |  | 显示拖拽提示，拖拽过程中显示信息 |  |
| drag-config.trigger | string | default | default,node |  | 触发方式，支持默认default、节点node |  |
| drag-config.isPeerDrag | boolean | false |  |  | 是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |  |
| drag-config.isCrossDrag | boolean | false |  |  | 是否跨节点拖拽，用于树结构，启用后允许跨级拖拽到其他的节点的子节点，除自身相邻节点之外 |  |
| drag-config.isToChildDrag | boolean | false |  |  | 是否允许拖拽成目标节点的子级 |  |
| drag-config.isSelfToChildDrag | boolean | false |  |  | 是否允许将自己拖拽到子孙节点中 |  |
| drag-config.isCrossTreeDrag | boolean | false |  |  | 是否允许在不同树之间进行拖拽 |  |
| drag-config.isAutoLazyLoadToChild | boolean | false |  | 3.21.10 | 需要 isToChildDrag 启用有效，只对 lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级；如果已设置 isAutoExpandToChild 则该属性会被忽略 |  |
| drag-config.isAutoExpandToChild | boolean | false |  | 3.21.10 | 需要 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |  |
| drag-config.showGuidesStatus | boolean | true |  |  | 是否显示拖拽辅助状态显示 |  |
| drag-config.disabledMethod | ({ node }) => boolean |  |  |  | 是否禁用拖拽按钮，该返回值决定是否为拖拽按钮禁用状态 |  |
| drag-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否显示拖拽按钮，该返回值决定该行是否显示拖拽按钮 |  |
| drag-config.animation | boolean | true |  |  | 是否显示拖拽动画 |  |
| drag-config.dragStartMethod | ({ node }) => boolean |  |  |  | 拖拽开始时，可以通过返回值是否允许拖拽 |  |
| drag-config.dragEndMethod | ({ newNode, oldNode, dragNode, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  | 拖拽结束时，可以通过返回值是否插入目标位置 |  |
| drag-config.dragToChildMethod | ({ newNode, oldNode, dragNode, dragPos, dragToChild }) => boolean |  |  | 3.12.10 | 用于 isToChildDrag，在拖拽完成后，该方法的返回值用于决定是否拖拽成子级 |  |
| drag-config.tooltipMethod | ({ node }) => string |  |  |  | 自定义提示内容 |  |
| show-radio | boolean | false |  |  | 是否显示单选框 |  |
| check-node-key | string |  |  |  | 双向绑定单选框值 |  |
| radio-config | any |  |  |  | 单选框配置项 |  |
| radio-config.checkStrictly | boolean | false |  |  |  |  |
| radio-config.highlight | boolean | false |  |  | 高亮选中行 |  |
| radio-config.showIcon | boolean |  |  |  | 显示图标 |  |
| radio-config.trigger | string |  | default,node |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| radio-config.visibleMode | string | 3.14.21 | all,first,last |  | 节点显示方式 |  |
| radio-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 radio 是否显示 |  |
| radio-config.checkMode | string | 3.14.21 | all,first,last |  | 节点可选中方式 |  |
| radio-config.checkMethod | ({ node }) => boolean |  |  |  | 是否允许选中的方法，该方法的返回值用来决定这一行的 radio 是否可以选中 |  |
| show-checkbox | boolean | false |  |  | 是否显示复选框 |  |
| check-node-keys | any[] |  |  |  | 双向绑定复选框值 |  |
| checkbox-config | any |  |  |  | 复选框配置项 |  |
| checkbox-config.strict | boolean |  |  |  | 严格模式，当数据为空或全部禁用时，列头的复选框为禁用状态 |  |
| checkbox-config.highlight | boolean |  |  |  | 高亮勾选行 |  |
| checkbox-config.showIcon | boolean |  |  |  | 显示图标 |  |
| checkbox-config.trigger | string |  | default,node |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| checkbox-config.visibleMode | string | 3.14.21 | all,first,last |  | 节点显示方式 |  |
| checkbox-config.visibleMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 checkbox 是否显示 |  |
| checkbox-config.checkMode | string | 3.14.21 | all,first,last |  | 节点可选中方式 |  |
| checkbox-config.checkMethod | ({ node }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 checkbox 是否可以勾选 |  |
| checkbox-config.nodeStyle |  |  |  | 3.14.9 | 设置节点的样式 |  |
| checkbox-config.nodeStyle.indeterminateColor | string |  |  |  | 设置半选节点的字体颜色 |  |
| checkbox-config.nodeStyle.checkedColor | string |  |  |  | 设置选中节点的字体颜色 |  |
| root-values | (string \| number)[] |  |  | 3.14.6 | 用于 transform 模式，指定根节点的值 |  |
| root-parent-value | string \| number |  |  | 3.14.6 | 用于 transform 模式，指定根节点的父级节点值 |  |
| lazy | boolean | false |  |  | 是否使用懒加载（启用后只有指定 hasChildField 字段的节点才允许被点击） |  |
| visible-method | ({ node }) => boolean |  |  | 3.15.27 | 该方法的返回值用来决定该树节点图标是否显示 |  |
| toggle-method | (params: { node }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |  |
| tooltip-config | any | 继承 setConfig.table.tooltipConfig |  |  | tooltip 配置项 |  |
| tooltip-config.mode | string | tooltip | ellipsis,title,tooltip |  | 当设置 show-overflow=true 的默认值 |  |
| tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |  |
| tooltip-config.contentMethod | (params: { node }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |  |
| tooltip-config.theme | string |  | dark, light | 3.20.7 |  |  |
| tooltip-config.width | number \| string |  |  |  |  |  |
| tooltip-config.height | number \| string |  |  |  |  |  |
| tooltip-config.minWidth | number \| string |  |  |  |  |  |
| tooltip-config.minHeight | number \| string |  |  |  |  |  |
| tooltip-config.maxWidth | number \| string |  |  |  |  |  |
| tooltip-config.maxHeight | number \| string |  |  |  |  |  |
| load-method | (params: { node }) => Promise<any[]> |  |  |  | 只对 lazy 有效，该方法用于异步加载子节点 |  |
| show-icon | boolean |  |  |  | 是否显示图标按钮 |  |
| icon-open | string |  |  |  | 自定义展开后显示的图标 |  |
| icon-close | string |  |  |  | 自定义收起后显示的图标 |  |
| icon-loaded | string |  |  |  | 只对 lazy 有效，自定义懒加载中显示的图标 |  |
| filter-value | string |  |  | 3.7.6 | 根据指定值对树节点进行过滤 |  |
| filter-config | object |  |  | 3.7.6 | 搜索配置项 |  |
| filter-config.autoExpandAll | boolean | false |  |  | 触发过滤时是否自动展开与收起全部节点 |  |
| filter-config.filterMethod | (params: { node, filterValue }) => boolean |  |  |  | 自定义查找方法，当触发过滤时会调用该函数，返回是否有效 |  |
| filter-config.beforeFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之前的方法 |  |
| filter-config.afterFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之后的方法 |  |
| menu-config | VxeTreePropTypes.MenuConfig |  |  | 3.12.0 | 右键菜单配置项 |  |
| menu-config.enabled | boolean | false |  |  | 是否启用 |  |
| menu-config.options |  |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 3.21.26 |  |  |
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
| menu-config.options.children[].permissionCode | string |  |  | 3.21.26 |  |  |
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
| virtual-y-config | any |  |  | 3.7.6 | 纵向虚拟滚动配置项 |  |
| virtual-y-config.enabled | boolean | true |  |  | 是否启用 |  |
| virtual-y-config.gt | number | 50 |  |  | 指定大于指定节点时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| virtual-y-config.oSize | number | 2 |  |  | 指定每次渲染更多的数据，值越大渲染耗时就越久 |  |
| use-scrollbar | boolean | false |  | 3.20.1 | 是否使用虚拟滚动条 |  |
| scrollbar-config | VxeTreePropTypes.ScrollbarConfig |  |  | 3.20.1 | 滚动条配置项 |  |
| scrollbar-config.width | number \| string |  |  | 3.20.1 | 滚动条宽度 |  |
| scrollbar-config.height | number \| string |  |  | 3.20.1 | 滚动条高度 |  |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |  |
| scrollbar-config.visible | boolean | true |  | 3.20.1 |  |  |
| scrollbar-config.xConfig |  |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 3.19.5 |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |  |

### vxe-tree Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | { node, isExpand } |  |  | 自定义标题模板 |
| icon |  | { node, isExpand } |  | 3.5.19 | 自定义图标插槽 |
| extra |  | { node, isExpand } |  |  | 自定义标题右侧模板 |
| loading |  | {} |  |  | 自定义加载中模板 |
| tooltip |  | { node } |  |  | 用于 show-overflow=tooltip，自定义单元格提示内容模板 |
| empty |  | {} |  | 3.16.9 | 自定义空数据时显示模板 |
| drag-tip |  | { node, tipContent } |  | 3.21.11 | 自定义拖拽提示模板 |
| header |  | {} |  |  | 自定义头部模板 |

### vxe-tree Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| node-click |  | { node, $event } |  |  | 树节点被单击时会触发该事件 |
| current-change |  | { node, checked, $event } |  |  | 用于 node-config.isCurrent 树节点被选中时会触发该事件 |
| checkbox-change |  | { node, checked, $event } |  |  | 用于 show-checkbox 复选框值被改变时会触发该事件 |
| radio-change |  | { node, checked, $event } |  |  | 用于 show-radio 单选框值被改变时会触发该事件 |
| node-dblclick |  | { node, $event } |  |  | 树节点被双击时会触发该事件 |
| load-success |  | { node, data } |  |  | 只对 lazy 有效，懒加载完成时会触发该事件 |
| load-error |  | { node, data } |  |  | 只对 lazy 有效，懒加载失败时会触发该事件 |
| node-expand |  | { node, expanded, $event } |  | 3.11.33 | 在节点展开活收起时会触发该事件 |
| node-menu |  | { node, $event } |  | 3.11.33 | 在该节点中右键时会触发该事件 |
| menu-click |  | { node, menu, $event } |  | 3.11.33 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |
| node-dragstart |  | { item, $event } |  | 3.12.0 | 用于 drag-config，当节点拖拽开始时会触发该事件 |
| node-dragover |  | { oldNode, targetNode, dragNode, dragPos, $event } |  | 3.12.0 | 用于 drag-config，当节点拖拽过程中会触发该事件 |
| node-dragend |  | { oldNode, targetNode, dragNode, dragPos, _index: {newIndex, oldIndex}, $event } |  | 3.12.0 | 用于 drag-config，当节点拖拽结束时会触发该事件 |
| node-remove-dragend |  | { node, $event } |  | 3.15.24 | 用于 drag-config.isCrossTreeDrag，当节点被跨树拖拽到新树被移除时会触发该事件 |
| node-insert-dragend |  | { oldNode, targetNode, dragNode, dragPos, _index: {newIndex, oldIndex}, $event } |  | 3.15.24 | 用于 drag-config.isCrossTreeDrag，当节点被跨树拖拽到新树插入时会触发该事件 |

### vxe-tree Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadData(data) |  | data: any[] |  | 3.7.6 | 加载数据 |
| reloadData(data) |  | data: any[] |  | 3.7.6 | 加载数据并清除所有状态 |
| getFullData() | any[] |  |  | 3.10.50 | 获取全量数据 |
| recalculate() |  |  |  | 3.7.6 | 重新计算样式 |
| getNodeId(node) | string | node: any |  | 3.7.6 | 根据节点获取的主键 |
| getNodeById(nodeKey) | any | nodeKey: string |  | 3.7.25 | 根据唯一主键获取节点 |
| scrollTo(x, y) |  | x: { top, left } \| number \| null, y?: number |  | 3.7.6 | 如果有滚动条，则滚动到对应的位置 |
| scrollToNode(node) |  | node: any |  | 3.8.1 | 如果有滚动条，则滚动到指定的节点位置 |
| scrollToNodeId(nodeKey) |  | nodeKey: string \| number |  | 3.8.1 | 如果有滚动条，则根据节点主键滚动到对应的节点位置 |
| clearScroll() |  |  |  | 3.7.6 | 手动清除滚动相关信息，还原到初始状态 |
| getCurrentNode() | any |  |  | 3.6.0 | 获取当前选中节点 |
| getCurrentNodeId() | string \| null |  |  | 3.6.0 | 获取当前选中节点的主键 |
| clearCurrentNode() | Promise<any> |  |  | 3.6.0 | 清除当前选中节点 |
| setCurrentNode(node) | Promise<any> | node: any |  | 3.6.0 | 根据节点设置当前节点是否被选中 |
| setCurrentNodeId(nodeKey) | Promise<any> | nodeKey: string |  | 3.6.0 | 根据主键设置当前节点是否被选中 |
| getRadioNodeId() | string \| null |  |  | 3.3.17 | 只对 show-radio 有效，获取单选框的节点对应的键值 |
| getRadioNode() | any \| null |  |  | 3.3.17 | 只对 show-radio 有效，获取单选框的节点 |
| clearRadioNode() | Promise<any> |  |  |  | 用于 showRadio，手动清空单选框的 |
| getCheckboxNodeIds() | string |  |  | 3.3.17 | 只对 show-checkbox 有效，获取复选框的节点对应的键值 |
| getCheckboxRecords() | any[] |  |  | 3.16.6 | 只对 show-checkbox 有效，获取复选框的节点 |
| getCheckboxNodes() | any[] |  |  | 3.3.17 | 只对 show-checkbox 有效，获取复选框的节点 |
| clearCheckboxNode() | Promise<{ checkNodeKeys, checkNodes }> |  |  |  | 用于 showCheckbox，手动清空复选框的 |
| setRadioNodeId(nodeKey) | Promise<any> | nodeKey: string |  | 3.3.17 | 只对 show-radio 有效，通过键值设置节点是否被选中 |
| setRadioNode(node) | Promise<any> | node: any |  |  | 用于 showRadio 单选框，设置指定节点为选中状态 |
| setAllCheckboxNode(checked) | Promise<{ checkNodeKeys, checkNodes }> | checked: boolean |  |  | 用于 showCheckbox，设置所有节点的选中状态 |
| setCheckboxNode(nodeList, checked) | Promise<any> | nodeList: any \| any[], checked: boolean |  |  | 用于 showCheckbox 复选框，设置指定节点为选中状态，第二个参数为选中与否 |
| setCheckboxByNodeId(nodeList, checked) | Promise<any> | nodeList: any \| any[], checked: boolean |  |  | 用于 showCheckbox 复选框，设置指定节点 key 为选中状态，第二个参数为选中与否 |
| clearExpandNode() | Promise<any> |  |  |  | 已废弃，请使用 clearAllExpandNode() |
| clearAllExpandNode() | Promise<any> |  |  |  | 手动清除所有树节点的展开状态 |
| setExpandByNodeId(nodeKeys, expanded) | Promise<any> | nodeKeys: any \| any[], expanded: boolean |  |  | 设置指定节点 key 为展开状态，第二个参数为选中与否 |
| getExpandNodeIds() | string[] |  |  | 3.3.17 | 获取已展开的节点对应的键值 |
| getExpandNodes() | any[] |  |  | 3.3.17 | 获取已展开的节点 |
| reloadExpandNode() | Promise<any> |  |  | 3.3.17 | 重新懒加载展开节点 |
| setExpandNode(nodeList, expanded) | Promise<any> | nodeList: any \| any[], expanded: boolean |  |  | 设置指定节点为展开状态 |
| toggleExpandByNodeId(nodeKeys) | Promise<any> | nodeKeys: any \| any[] |  |  | 根据节点主键切换指定节点为展开状态 |
| toggleExpandNode(nodeList) | Promise<any> | nodeList: any \| any[] |  |  | 切换指定节点为展开状态 |
| setAllExpandNode(expanded) | Promise<any> | expanded: boolean |  |  | 设置全部节点为展开状态 |
| clearExpandLoaded(node) | Promise<any> | node: any |  |  | 清除指定节点的懒加载状态，恢复成未加载之前状态 |
| isExpandByNode(node) | boolean | node: any |  |  | 判断指定节点是否为展开状态 |
| isCheckedByRadioNodeId(nodeKey) | boolean | nodeKey: any |  |  | 用于 show-radio，根据节点主键判断指定节点是否为选中状态 |
| isCheckedByRadioNode(node) | boolean | node: any |  |  | 用于 show-radio，判断指定节点是否为选中状态 |
| isCheckedByCheckboxNodeId(nodeKey) | boolean | nodeKey: any |  |  | 用于 show-checkbox，根据节点主键判断指定节点是否为选中状态 |
| isIndeterminateByCheckboxNode(node) | boolean | node: any |  |  | 用于 show-checkbox，判断指定节点是否为半选状态 |
| isCheckedByCheckboxNode(node) | boolean | node: any |  |  | 用于 show-checkbox，判断指定节点是否为选中状态 |
| getCheckboxIndeterminateNodes() | any[] |  |  | 3.5.25 | 用于 show-checkbox，获取半选状态的节点 |
| insert(records) | {node,nodes} | records: any |  | 3.15.16 | 用于 transform 模式，往树插入临时数据，从第一行插入一行或多行新数据 |
| insertAt(records, targetNodeOrNodeid) | {node,nodes} | records: any, targetNodeOrNodeid?: any \| -1 |  | 3.15.16 | 用于 transform 模式，往树插入临时数据，从指定位置插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| insertNextAt(records, targetNodeOrNodeid) | {node,nodes} | records: any, targetNodeOrNodeid?: any \| -1 |  | 3.15.16 | 用于 transform 模式，往树插入临时数据，从指定位置的下一行插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| insertChild(records, parentNodeOrParentId) | {node,nodes} | records: any, parentNodeOrParentId: any |  | 3.15.16 | 用于 transform 模式，往指定节点插入子级临时数据，从子级的第一行新增一行或多行新数据 |
| insertChildAt(records, parentNodeOrParentId, targetNodeOrNodeid) | {node,nodes} | records: any, parentNodeOrParentId: any, targetNodeOrNodeid: any \| -1 |  | 3.15.16 | 用于 transform 模式，往指定节点插入子级临时数据 |
| insertChildNextAt(records, parentNodeOrParentId, targetNodeOrNodeid) | {node,nodes} | records: any, parentNodeOrParentId: any, targetNodeOrNodeid: any \| -1 |  | 3.15.16 | 与 insertChildAt 行为一致，区别就是会插入指定目标子级的到下一行 |
| isInsertByNode(node) | boolean | node: any |  | 3.15.16 | 判断行是否为新增的临时数据 |
| getInsertRecords() | any[] |  |  | 3.15.16 | 用于 transform 模式，获取插入的临时数据 |
| remove(nodes) | {node,nodes} | nodes: any \| any[] |  | 3.15.16 | 删除指定节点，指定 node 或 [node, ...] 删除多条数据 |
| getRemoveRecords() | any[] |  |  | 3.15.16 | 获取已删除的数据 |
| isRemoveByNode() | any[] |  |  | 3.15.16 | 判断数据是否被删除 |
| closeTooltip() | Promise<void> |  |  | 3.15.17 | 手动关闭 tooltip 提示 |
| getRecordset() | {insertRecords,removeRecords} |  |  | 3.15.26 | 获取树数据集（获取插入、删除的数据） |

## 已知差异

- `loading`（加载中状态）与 `loading-config.icon`、`loading-config.text`（加载配置，如 tree/base/loading/Demo1～Demo3）在官方示例中使用，但 API Props 表未列出（表中仅有 loading 插槽）；组件 TS 类型中存在对应的 `loading?`、`loadingConfig?`，以示例为准。
- `drag-config.icon`（自定义拖拽按钮图标，如 tree/drag/icon/Demo1）在官方示例中使用，但 API Props 表未列出；组件 TS 类型的 DragConfig 中存在对应的 `icon?`，以示例为准。
- API Props 表中复选框配置为 `checkbox-config.strict`（严格模式），与官方示例不符：示例（tree/checkbox/checkStrictly/Demo1）与组件 TS 类型的 CheckboxConfig 均使用 `checkStrictly`（TS 类型中 `strict` 属于 RadioConfig），以示例为准。
- `footer` 插槽（自定义树底部区域，如 tree/template/footer/Demo1）在官方示例中使用，但 API Slots 表未列出；组件 TS 类型中存在对应的 `footer?` 插槽，以示例为准。
- `tooltip-config.enterable`（是否允许鼠标进入提示框内，如 tree/tooltip/enterable/Demo1）在官方示例中使用，但 API Props 表未列出；组件 TS 类型中存在对应的 `enterable?`，以示例为准。
