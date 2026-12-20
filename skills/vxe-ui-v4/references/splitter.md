---
name: vxe-splitter
description: 基于 vxe-pc-ui 的 Vue 3 分割面板代码。当用户要求使用 vxe-splitter 与 vxe-splitter-panel 创建可拖拽调整的分割面板布局时使用，支持垂直布局（vertical）、边框（border）、边距（padding）、拖拽（resize）、折叠按钮（action-config）、面板列表（items）、拖动条配置（bar-config）及面板展开/折叠方法。不适用于整页骨架布局（使用 vxe-layout）。
---

# vxe-splitter 分割面板

用于创建可拖拽调整面板大小的分割布局，面板内可嵌套其他分割面板实现复杂组合布局。

命名约定与易混点：

- 面板有两种写法：子组件写法（`vxe-splitter-panel` 作为子节点）与配置写法（`items` 面板列表 + 命名插槽）。建议使用 2 个面板，多个面板通过嵌套布局实现。
- `vertical` 使用垂直（上下）布局，默认左右布局；面板尺寸用 `width`/`height` 设置（支持 px、%、vh、vw）。
- `border` 显示边框、`padding` 显示边距、`resize` 是否允许拖拽（默认 `true`）。
- 折叠按钮通过 `action-config` 配置：`showPrevButton`/`showNextButton` 显示前/后折叠按钮，`trigger` 触发方式（click/dblclick），`autoHideButton` 是否自动隐藏按钮；面板展开/折叠可用 `setItemExpand`、`toggleItemExpand`、`getItemExpand` 方法控制。
- `item-config` 设置面板默认最小宽高（`minWidth`/`minHeight`，默认 40）；`bar-config` 设置拖动条宽高；`resize-config.immediate` 控制拖拽是否实时同步渲染（内容复杂时可能导致卡顿）。
- 事件：`action-click`/`action-dblclick`（折叠按钮点击）、`toggle-expand`（面板展开/折叠）、`resize-start`/`resize-drag`/`resize-end`（拖拽过程）。
- `vxe-splitter-panel` 通过 `name` 设置面板唯一标识，`width`/`height`/`min-width`/`min-height` 设置尺寸。
- 官方示例的 items 配置写法通过 `items[].slots` 关联命名插槽，API 表未列出该字段，差异见文末说明。

## 最小示例

```vue
<template>
  <div>
    <vxe-splitter>
      <vxe-splitter-panel>
        <template #default>
          <div style="background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="background-color: #d8d8f9;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>
```

## 关键用法模式

### 1. 基础用法

`vxe-splitter` 内放置 `vxe-splitter-panel` 面板，通过默认插槽放置面板内容：

```vue
<template>
  <div>
    <vxe-splitter>
      <vxe-splitter-panel>
        <template #default>
          <div style="background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="background-color: #d8d8f9;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>
```

### 2. 边框、边距与垂直布局

通过 `border` 显示边框、`padding` 显示边距、`height` 设置高度、`vertical` 改为上下布局：

```vue
<template>
  <div>
    <vxe-splitter height="300" border padding vertical>
      <vxe-splitter-panel height="100">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 100%;background-color: #d8d8f9;">底部</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>
```

### 3. 嵌套组合布局

面板内嵌套 `vxe-splitter` 实现两两组合的复杂布局，每层面板上下与左右搭配、按层次堆积：

```vue
<template>
  <div>
    <vxe-splitter height="300" border>
      <vxe-splitter-panel>
        <vxe-splitter border vertical>
          <vxe-splitter-panel height="100">
            <template #default>
              <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
            </template>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <template #default>
              <div style="height: 100%;background-color: #d8d8f9;">底部</div>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </vxe-splitter-panel>
      <vxe-splitter-panel width="200">
        <template #default>
          <div style="height: 100%;background-color: #f3d0ec;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>
```

### 4. 可折叠面板

通过 `action-config` 的 `showPrevButton`/`showNextButton` 显示折叠按钮；通过实例方法 `setItemExpand` 展开/折叠指定面板：

```vue
<template>
  <div>
    <vxe-button @click="hidePanel">隐藏左侧</vxe-button>
    <vxe-button @click="showPanel">显示左侧</vxe-button>

    <vxe-splitter ref="splitterRef" height="300" :action-config="actionConfig" border>
      <vxe-splitter-panel name="1" width="100">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel name="2">
        <template #default>
          <div style="height: 600px;background-color: #d8d8f9;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeSplitterPropTypes, VxeSplitterInstance } from 'vxe-pc-ui'

const splitterRef = ref<VxeSplitterInstance>()

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  showPrevButton: true,
  showNextButton: true
})

const showPanel = () => {
  const $splitterRef = splitterRef.value
  if ($splitterRef) {
    $splitterRef.setItemExpand('1', true)
  }
}

const hidePanel = () => {
  const $splitterRef = splitterRef.value
  if ($splitterRef) {
    $splitterRef.setItemExpand('1', false)
  }
}
</script>
```

### 5. 拖动条与最小尺寸

通过 `bar-config` 调整拖动条宽高；面板的 `min-width`/`min-height` 设置单个面板的最小宽高（`item-config` 设置所有面板的默认最小宽高，默认 40）：

```vue
<template>
  <div>
    <vxe-splitter height="300" :bar-config="barConfig" border>
      <vxe-splitter-panel width="100" min-width="80">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 600px;background-color: #d8d8f9;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterPropTypes } from 'vxe-pc-ui'

const barConfig = reactive<VxeSplitterPropTypes.BarConfig>({
  width: 16,
  height: 16
})
</script>
```

### 6. 拖拽调整

通过 `resize` 允许手动拖拽调整面板大小；`resize-config.immediate` 控制是否实时同步渲染（内容复杂时可能导致卡顿）：

```vue
<template>
  <div>
    <vxe-splitter height="300" border resize :resize-config="resizeConfig">
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 600px;background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 400px;background-color: #d8d8f9;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterPropTypes } from 'vxe-pc-ui'

const resizeConfig = reactive<VxeSplitterPropTypes.ResizeConfig>({
  immediate: true
})
</script>
```

## API

### vxe-splitter Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| vertical | boolean | false |  |  | 使用垂直布局 |
| border | boolean | false |  |  | 是否带有边框 |
| width | number \| string |  | px,%,vh,vw | 4.5.1 | 宽度 |
| padding | boolean | false |  | 4.5.3 | 显示边距 |
| resize | boolean | true |  | 4.5.12 | 是否允许拖拽 |
| height | number \| string |  | px,%,vh,vw | 4.5.1 | 高度 |
| items | array |  |  | 3.5.5 | 面板列表 |
| items[].name | number \| string |  |  |  | 面板唯一 Name |
| items[].width | number \| string |  | px,%,vh,vw |  | 面板的宽度 |
| items[].height | number \| string |  | px,%,vh,vw |  | 面板的高度 |
| items[].minWidth | number \| string |  |  |  | 面板的最小宽度 |
| items[].minHeight | number \| string |  |  |  | 面板的最小高度 |
| item-config | object |  |  | 4.5.1 | 面板的配置项 |
| item-config.minWidth | number \| string | 40 |  |  | 面板默认最小宽度 |
| item-config.minHeight | number \| string | 40 |  |  | 面板默认最小高度 |
| bar-config | object |  |  | 4.5.3 | 拖动条配置项 |
| bar-config.width | number \| string |  |  |  | 宽度 |
| bar-config.height | number \| string |  |  |  | 高度 |
| action-config | object |  |  | 4.5.3 | 折叠按钮配置项 |
| action-config.enabled | boolean |  |  |  | 是否启用 |
| action-config.trigger | string | click | click,dblclick |  | 触发方式 |
| action-config.autoHideButton | boolean | true |  | 4.16.16 | 是否自动隐藏折叠按钮 |
| action-config.showPrevButton | boolean | false |  | 4.9.2 | 显示往向前折叠按钮 |
| action-config.showNextButton | boolean | false |  | 4.9.2 | 显示往向后折叠按钮 |
| action-config.openIcon | string |  |  |  | 自定义展开时的按钮图标 |
| action-config.closeIcon | string |  |  |  | 自定义关闭时的按钮图标 |
| resize-config | object |  |  | 4.8.25 | 拖拽可调整配置项 |
| resize-config.immediate | boolean | false |  |  | 是否实时同步渲染 |
| resize-config.showTip | boolean | false |  |  | 是否显示拖拽提示 |

### vxe-splitter Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| action-click |  | { prevItem, nextItem, $event } |  | 4.9.1 | 折叠按钮被点击时触发 |
| action-dblclick |  | { prevItem, nextItem, $event } |  | 4.9.1 | 折叠按钮被双击点击时触发 |
| toggle-expand |  | { expanded, prevItem, nextItem, item, $event } |  | 4.9.1 | 模板被展开或折叠时会触发该事件 |
| resize-start |  | { prevItem, nextItem, $event } |  | 4.9.1 | 面板拖拽开始时会触发该事件 |
| resize-drag |  | { prevItem, nextItem, offsetHeight, offsetWidth, $event } |  | 4.9.1 | 面板拖拽过程中会触发该事件 |
| resize-end |  | { prevItem, nextItem, offsetHeight, offsetWidth, $event } |  | 4.9.1 | 面板拖拽结束时会触发该事件 |

### vxe-splitter Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadItem(items) | Promise<void> | items: any[] |  | 4.5.5 |  |
| reset() | Promise<void> |  |  | 4.5.4 | 重置面板 |
| recalculate() | Promise<void> |  |  |  | 重新计算样式 |
| setItemExpand(name, expanded) | Promise<void> | name: string, expanded: boolean |  | 4.10.11 |  |
| toggleItemExpand(name) | Promise<void> | name: string |  | 4.10.11 |  |
| getItemExpand(name) | boolean | name: string |  | 4.10.11 |  |

### vxe-splitter-panel Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| name | number \| string |  |  |  | 面板唯一 Name |
| width | number \| string |  | px,%,vh,vw |  | 面板的宽度 |
| height | number \| string |  | px,%,vh,vw |  | 面板的高度 |
| min-width | number \| string |  |  |  | 面板的最小宽度 |
| min-height | number \| string |  |  |  | 面板的最小高度 |

### vxe-splitter-panel Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { name, isExpand } |  | 4.9.1 | 显示的内容 |

## 已知差异

- 官方示例的 items 配置写法通过 `items[].slots` 关联命名插槽放置面板内容（如 `{ name: '1', width: 100, slots: { default: 'leftContent' } }`），API Props 表仅列出 `items[].name`、`items[].width`、`items[].height`、`items[].minWidth`、`items[].minHeight`，未列出 `items[].slots`，以示例为准。
