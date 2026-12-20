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

### 1. 基础

#### 基础

**分割面板**：演示 `splitter` 的分割面板

**注意事项**：建议使用2个面板支持响应式布局，多个面板应该通过嵌套布局实现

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

<script lang="ts" setup>
</script>
```

**支持多个面板**：演示 `splitter` 的支持多个面板

**注意事项**：仅支持部分功能，不建议使用，必须存在一个未设置 width 的面板

```vue
<template>
  <div>
    <vxe-splitter>
      <vxe-splitter-panel width="20%">
        <template #default>
          <div style="background-color: #f3e1e1;">左</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="background-color: #e2f9d8;">中</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel width="30%">
        <template #default>
          <div style="background-color: #d8d8f9;">右</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
</script>
```

#### 高度

**高度**：通过 `height` 设置高度

```vue
<template>
  <div>
    <vxe-splitter height="300">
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
</script>
```

#### 边框

**边框**：通过 `border` 开启边框显示

```vue
<template>
  <div>
    <vxe-splitter height="300" border>
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
</script>
```

#### 边距

**边距**：演示 `splitter` 的边距

```vue
<template>
  <div>
    <vxe-splitter height="300" border padding>
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <template #default>
          <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
</script>
```

#### 纵向排版

**垂直布局**：演示 `splitter` 的垂直布局

```vue
<template>
  <div>
    <vxe-splitter height="300" border vertical>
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

<script lang="ts" setup>
</script>
```

#### 拖拽调整宽度

**拖拽调整宽度**：通过 `resize` 设置是否允许手动拖拽调整宽度

```vue
<template>
  <div>
    <vxe-splitter height="300" border resize>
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

<script lang="ts" setup>
</script>
```

**实时更新**：通过 `resize-config`.`immediate` 设置是否实时更新

**注意事项**：当渲染内容比较复杂时，实时更新可能会导致卡顿

```vue
<template>
  <div>
    <vxe-splitter height="300" :resize-config="resizeConfig" border resize>
      <vxe-splitter-panel>
        <vxe-splitter :resize-config="resizeConfig" border vertical>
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

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterPropTypes } from 'vxe-pc-ui'

const resizeConfig = reactive<VxeSplitterPropTypes.ResizeConfig>({
  immediate: true
})
</script>
```

#### 组合布局

**组合布局**：组合布局使用两两组合，即每层面板上下与左右搭配，按层次堆积，可以非常灵活的组合起来使用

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

<script lang="ts" setup>
</script>
```

**布局二**：演示 `splitter` 的布局二

```vue
<template>
  <div>
    <vxe-splitter height="300" border>
      <vxe-splitter-panel width="200">
        <template #default>
          <div style="height: 100%;background-color: #f3d0ec;">左侧</div>
        </template>
      </vxe-splitter-panel>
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
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
</script>
```

**布局三**：演示 `splitter` 的布局三

```vue
<template>
  <div>
    <vxe-splitter height="300" border vertical>
      <vxe-splitter-panel height="100">
        <template #default>
          <div style="height: 100%;background-color: #f3d0ec;">顶部</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <vxe-splitter border>
          <vxe-splitter-panel width="100">
            <template #default>
              <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
            </template>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <template #default>
              <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
</script>
```

**布局四**：演示 `splitter` 的布局四

```vue
<template>
  <div>
    <vxe-splitter height="300" border vertical>
      <vxe-splitter-panel>
        <vxe-splitter border>
          <vxe-splitter-panel width="100">
            <template #default>
              <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
            </template>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <template #default>
              <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </vxe-splitter-panel>
      <vxe-splitter-panel height="100">
        <template #default>
          <div style="height: 100%;background-color: #f3d0ec;">底部</div>
        </template>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
</script>
```

#### 可折叠

**可折叠**：通过 `action-config`.`show-prev-button` 或 `action-config`.`show-next-button` 设置指定面板是否显示折叠按钮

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

**上下布局**：演示 `splitter` 的上下布局

```vue
<template>
  <div>
    <vxe-button @click="hidePanel">隐藏顶部</vxe-button>
    <vxe-button @click="showPanel">显示顶部</vxe-button>

    <vxe-splitter ref="splitterRef" height="300" :action-config="actionConfig" border vertical>
      <vxe-splitter-panel name="1" height="100">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel name="2">
        <template #default>
          <div style="height: 600px;background-color: #d8d8f9;">底部</div>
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

#### 显示隐藏折叠按钮

**显示隐藏折叠按钮**：灵活的组合布局，方便组合成任意的可折叠面板

```vue
<template>
  <div>
    显示左侧按钮：<vxe-switch v-model="actionConfig.showPrevButton"></vxe-switch>
    显示右侧按钮：<vxe-switch v-model="actionConfig.showNextButton"></vxe-switch>
    自动隐藏：<vxe-switch v-model="actionConfig.autoHideButton"></vxe-switch>

    <vxe-splitter height="300" :action-config="actionConfig" border>
      <vxe-splitter-panel width="100">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <vxe-splitter :action-config="actionConfig" border vertical>
          <vxe-splitter-panel height="100">
            <template #default>
              <div style="height: 100%;background-color: #e1f3e5;">右上角</div>
            </template>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <template #default>
              <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterPropTypes } from 'vxe-pc-ui'

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  autoHideButton: false,
  showPrevButton: true,
  showNextButton: true
})
</script>
```

**上下布局**：通过 `action-config` 设置上下布局

```vue
<template>
  <div>
    显示左侧按钮：<vxe-switch v-model="actionConfig.showPrevButton"></vxe-switch>
    显示右侧按钮：<vxe-switch v-model="actionConfig.showNextButton"></vxe-switch>
    自动隐藏：<vxe-switch v-model="actionConfig.autoHideButton"></vxe-switch>

    <vxe-splitter height="300" :action-config="actionConfig" border vertical>
      <vxe-splitter-panel height="100">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <vxe-splitter :action-config="actionConfig" border>
          <vxe-splitter-panel width="100">
            <template #default>
              <div style="height: 100%;background-color: #e1f3e5;">左下角</div>
            </template>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <template #default>
              <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterPropTypes } from 'vxe-pc-ui'

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  autoHideButton: false,
  showPrevButton: true,
  showNextButton: true
})
</script>
```

#### 修改样式

**修改样式**：通过 `bar-config`.`width` 和 `bar-config`.`height` 修改样式

```vue
<template>
  <div>
    <vxe-splitter height="300" :action-config="actionConfig" :bar-config="barConfig" border>
      <vxe-splitter-panel width="100">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <vxe-splitter :action-config="actionConfig" :bar-config="barConfig" border vertical>
          <vxe-splitter-panel height="100">
            <template #default>
              <div style="height: 100%;background-color: #e1f3e5;">右上角</div>
            </template>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <template #default>
              <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterPropTypes } from 'vxe-pc-ui'

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  showPrevButton: true,
  showNextButton: true
})

const barConfig = reactive<VxeSplitterPropTypes.BarConfig>({
  width: 16,
  height: 16
})
</script>
```

**修改样式**：通过 css 变量修改样式

```vue
<template>
  <div>
    <vxe-switch v-model="actionConfig.showPrevButton"></vxe-switch>
    <vxe-switch v-model="actionConfig.showNextButton"></vxe-switch>

    <vxe-splitter height="300" :style="splitterStyle" :action-config="actionConfig" border vertical>
      <vxe-splitter-panel height="100">
        <template #default>
          <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
        </template>
      </vxe-splitter-panel>
      <vxe-splitter-panel>
        <vxe-splitter :action-config="actionConfig" border>
          <vxe-splitter-panel width="100">
            <template #default>
              <div style="height: 100%;background-color: #e1f3e5;">左下角</div>
            </template>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <template #default>
              <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </vxe-splitter-panel>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeSplitterPropTypes } from 'vxe-pc-ui'

const splitterStyle = ref({
  '--vxe-ui-splitter-handle-bar-horizontal-width': '8px',
  '--vxe-ui-splitter-handle-bar-vertical-height': '8px',
  '--vxe-ui-splitter-handle-bar-horizontal-action-btn-width': '30px',
  '--vxe-ui-splitter-handle-bar-horizontal-action-btn-height': '50px',
  '--vxe-ui-splitter-handle-bar-vertical-action-btn-width': '50px',
  '--vxe-ui-splitter-handle-bar-vertical-action-btn-height': '30px'
})

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  showPrevButton: true,
  showNextButton: true
})
</script>
```

### 2. 配置式

#### 基础

**分割面板**：演示 `splitter` 的分割面板

**注意事项**：建议使用2个面板支持响应式布局，多个面板应该通过嵌套布局实现

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions">
      <template #leftContent>
        <div style="background-color: #f3e1e1;">左侧</div>
      </template>
      <template #rightContent>
        <div style="background-color: #d8d8f9;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions = reactive<VxeSplitterProps>({
  items: [
    { slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

**支持多个面板**：演示 `splitter` 的支持多个面板

**注意事项**：仅支持部分功能，不建议使用，必须存在一个未设置 width 的面板

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions">
      <template #leftContent>
        <div style="background-color: #f3e1e1;">左</div>
      </template>
      <template #centerContent>
        <div style="background-color: #e2f9d8;">中</div>
      </template>
      <template #rightContent>
        <div style="background-color: #d8d8f9;">右</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions = reactive<VxeSplitterProps>({
  items: [
    { width: '20%', slots: { default: 'leftContent' } },
    { slots: { default: 'centerContent' } },
    { width: '30%', slots: { default: 'rightContent' } }
  ]
})
</script>
```

#### 高度

**高度**：演示 `splitter` 的高度

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions">
      <template #leftContent>
        <div style="height: 600px;background-color: #f3e1e1;">左侧</div>
      </template>
      <template #rightContent>
        <div style="height: 400px;background-color: #d8d8f9;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions = reactive<VxeSplitterProps>({
  height: 300,
  items: [
    { slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

#### 边框

**边框**：演示 `splitter` 的边框

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions">
      <template #leftContent>
        <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
      </template>
      <template #rightContent>
        <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  items: [
    { slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

#### 边距

**边距**：演示 `splitter` 的边距

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions">
      <template #leftContent>
        <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
      </template>
      <template #rightContent>
        <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  padding: true,
  items: [
    { slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

#### 纵向排版

**垂直布局**：演示 `splitter` 的垂直布局

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions">
      <template #topContent>
        <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
      </template>
      <template #bottomContent>
        <div style="height: 100%;background-color: #d8d8f9;">底部</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  vertical: true,
  items: [
    { height: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})
</script>
```

#### 拖拽调整宽度

**拖拽调整宽度**：通过 `resize` 设置是否允许手动拖拽调整宽度

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1">
      <template #leftContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #topContent>
            <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
          </template>
          <template #bottomContent>
            <div style="height: 100%;background-color: #d8d8f9;">底部</div>
          </template>
        </vxe-splitter>
      </template>
      <template #rightContent>
        <div style="height: 100%;background-color: #f3d0ec;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  resize: true,
  items: [
    { slots: { default: 'leftContent' } },
    { width: 200, slots: { default: 'rightContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  vertical: true,
  resize: true,
  items: [
    { width: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})
</script>
```

**实时更新**：通过 `resize-config`.`immediate` 设置是否实时更新

**注意事项**：当渲染内容比较复杂时，实时更新可能会导致卡顿

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1">
      <template #leftContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #topContent>
            <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
          </template>
          <template #bottomContent>
            <div style="height: 100%;background-color: #d8d8f9;">底部</div>
          </template>
        </vxe-splitter>
      </template>
      <template #rightContent>
        <div style="height: 100%;background-color: #f3d0ec;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  resize: true,
  resizeConfig: {
    immediate: true
  },
  items: [
    { slots: { default: 'leftContent' } },
    { width: 200, slots: { default: 'rightContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  vertical: true,
  resize: true,
  resizeConfig: {
    immediate: true
  },
  items: [
    { width: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})
</script>
```

#### 组合布局

**组合布局**：组合布局使用两两组合，即每层面板上下与左右搭配，按层次堆积，可以非常灵活的组合起来使用

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1">
      <template #leftContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #topContent>
            <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
          </template>
          <template #bottomContent>
            <div style="height: 100%;background-color: #d8d8f9;">底部</div>
          </template>
        </vxe-splitter>
      </template>
      <template #rightContent>
        <div style="height: 100%;background-color: #f3d0ec;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  items: [
    { slots: { default: 'leftContent' } },
    { width: 200, slots: { default: 'rightContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  vertical: true,
  items: [
    { width: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})
</script>
```

**布局二**：演示 `splitter` 的布局二

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1">
      <template #leftContent>
        <div style="height: 100%;background-color: #f3d0ec;">左侧</div>
      </template>
      <template #rightContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #topContent>
            <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
          </template>
          <template #bottomContent>
            <div style="height: 100%;background-color: #d8d8f9;">底部</div>
          </template>
        </vxe-splitter>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  items: [
    { width: 200, slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  vertical: true,
  items: [
    { height: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})
</script>
```

**布局三**：演示 `splitter` 的布局三

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1">
      <template #topContent>
        <div style="height: 100%;background-color: #f3d0ec;">顶部</div>
      </template>
      <template #bottomContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #leftContent>
            <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
          </template>
          <template #rightContent>
            <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
          </template>
        </vxe-splitter>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  vertical: true,
  items: [
    { height: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  items: [
    { width: 100, slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

**布局四**：演示 `splitter` 的布局四

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1">
      <template #topContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #leftContent>
            <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
          </template>
          <template #rightContent>
            <div style="height: 100%;background-color: #d8d8f9;">右侧</div>
          </template>
        </vxe-splitter>
      </template>
      <template #bottomContent>
        <div style="height: 100%;background-color: #f3d0ec;">底部</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps } from 'vxe-pc-ui'

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  vertical: true,
  items: [
    { slots: { default: 'topContent' } },
    { height: 100, slots: { default: 'bottomContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  items: [
    { width: 100, slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

#### 可折叠

**可折叠**：通过 `action-config`.`show-prev-button` 或 `action-config`.`show-next-button` 设置指定面板是否显示折叠按钮

```vue
<template>
  <div>
    <vxe-button @click="hidePanel">隐藏左侧</vxe-button>
    <vxe-button @click="showPanel">显示左侧</vxe-button>

    <vxe-splitter ref="splitterRef" v-bind="splitOptions">
      <template #leftContent>
        <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
      </template>
      <template #rightContent>
        <div style="height: 600px;background-color: #d8d8f9;">右侧</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeSplitterProps, VxeSplitterInstance } from 'vxe-pc-ui'

const splitterRef = ref<VxeSplitterInstance>()

const splitOptions = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  actionConfig: {
    showPrevButton: true,
    showNextButton: true
  },
  items: [
    { name: '1', width: 100, slots: { default: 'leftContent' } },
    { name: '2', slots: { default: 'rightContent' } }
  ]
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

**上下布局**：演示 `splitter` 的上下布局

```vue
<template>
  <div>
    <vxe-button @click="hidePanel">隐藏顶部</vxe-button>
    <vxe-button @click="showPanel">显示顶部</vxe-button>

    <vxe-splitter ref="splitterRef" v-bind="splitOptions">
      <template #topContent>
        <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
      </template>
      <template #bottomContent>
        <div style="height: 600px;background-color: #d8d8f9;">底部</div>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeSplitterProps, VxeSplitterInstance } from 'vxe-pc-ui'

const splitterRef = ref<VxeSplitterInstance>()

const splitOptions = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  vertical: true,
  actionConfig: {
    showPrevButton: true,
    showNextButton: true
  },
  items: [
    { name: '1', width: 100, slots: { default: 'topContent' } },
    { name: '2', slots: { default: 'bottomContent' } }
  ]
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

#### 显示隐藏折叠按钮

**显示隐藏折叠按钮**：灵活的组合布局，方便组合成任意的可折叠面板

```vue
<template>
  <div>
    显示左侧按钮：<vxe-switch v-model="actionConfig.showPrevButton"></vxe-switch>
    显示右侧按钮：<vxe-switch v-model="actionConfig.showNextButton"></vxe-switch>
    自动隐藏：<vxe-switch v-model="actionConfig.autoHideButton"></vxe-switch>

    <vxe-splitter v-bind="splitOptions1">
      <template #leftContent>
        <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
      </template>
      <template #rightContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #topContent>
            <div style="height: 100%;background-color: #e1f3e5;">右上角</div>
          </template>
          <template #bottomContent>
            <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
          </template>
        </vxe-splitter>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps, VxeSplitterPropTypes } from 'vxe-pc-ui'

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  autoHideButton: false,
  showPrevButton: true,
  showNextButton: true
})

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  actionConfig,
  items: [
    { width: 100, slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  vertical: true,
  actionConfig,
  items: [
    { height: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})
</script>
```

**上下布局**：演示 `splitter` 的上下布局

```vue
<template>
  <div>
    显示左侧按钮：<vxe-switch v-model="actionConfig.showPrevButton"></vxe-switch>
    显示右侧按钮：<vxe-switch v-model="actionConfig.showNextButton"></vxe-switch>
    自动隐藏：<vxe-switch v-model="actionConfig.autoHideButton"></vxe-switch>

    <vxe-splitter v-bind="splitOptions1">
      <template #topContent>
        <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
      </template>
      <template #bottomContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #leftContent>
            <div style="height: 100%;background-color: #e1f3e5;">左下角</div>
          </template>
          <template #rightContent>
            <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
          </template>
        </vxe-splitter>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps, VxeSplitterPropTypes } from 'vxe-pc-ui'

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  autoHideButton: false,
  showPrevButton: true,
  showNextButton: true
})

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  vertical: true,
  actionConfig,
  items: [
    { height: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  actionConfig,
  items: [
    { width: 100, slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

#### 修改样式

**修改样式**：通过 `bar-config`.`width` 和 `bar-config`.`height` 修改样式

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1">
      <template #leftContent>
        <div style="height: 100%;background-color: #f3e1e1;">左侧</div>
      </template>
      <template #rightContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #topContent>
            <div style="height: 100%;background-color: #e1f3e5;">右上角</div>
          </template>
          <template #bottomContent>
            <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
          </template>
        </vxe-splitter>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeSplitterProps, VxeSplitterPropTypes } from 'vxe-pc-ui'

const barConfig = reactive<VxeSplitterPropTypes.BarConfig>({
  width: 16,
  height: 16
})

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  showPrevButton: true,
  showNextButton: true
})

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  barConfig,
  actionConfig,
  items: [
    { width: 100, slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  vertical: true,
  barConfig,
  actionConfig,
  items: [
    { height: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})
</script>
```

**修改样式**：通过 css 变量修改样式，子孙面板的样式会默认继承

```vue
<template>
  <div>
    <vxe-splitter v-bind="splitOptions1" :style="splitterStyle">
      <template #topContent>
        <div style="height: 100%;background-color: #f3e1e1;">顶部</div>
      </template>
      <template #bottomContent>
        <vxe-splitter v-bind="splitOptions2">
          <template #leftContent>
            <div style="height: 100%;background-color: #e1f3e5;">左下角</div>
          </template>
          <template #rightContent>
            <div style="height: 600px;background-color: #d8d8f9;">右下角</div>
          </template>
        </vxe-splitter>
      </template>
    </vxe-splitter>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeSplitterProps, VxeSplitterPropTypes } from 'vxe-pc-ui'

const splitterStyle = ref({
  '--vxe-ui-splitter-handle-bar-horizontal-width': '8px',
  '--vxe-ui-splitter-handle-bar-vertical-height': '8px',
  '--vxe-ui-splitter-handle-bar-horizontal-action-btn-width': '30px',
  '--vxe-ui-splitter-handle-bar-horizontal-action-btn-height': '50px',
  '--vxe-ui-splitter-handle-bar-vertical-action-btn-width': '50px',
  '--vxe-ui-splitter-handle-bar-vertical-action-btn-height': '30px'
})

const actionConfig = reactive<VxeSplitterPropTypes.ActionConfig>({
  showPrevButton: true,
  showNextButton: true
})

const splitOptions1 = reactive<VxeSplitterProps>({
  height: 300,
  border: true,
  vertical: true,
  actionConfig,
  items: [
    { height: 100, slots: { default: 'topContent' } },
    { slots: { default: 'bottomContent' } }
  ]
})

const splitOptions2 = reactive<VxeSplitterProps>({
  border: true,
  actionConfig,
  items: [
    { width: 100, slots: { default: 'leftContent' } },
    { slots: { default: 'rightContent' } }
  ]
})
</script>
```

## API

### vxe-splitter Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| vertical | boolean | false |  |  | 使用垂直布局 |  |
| border | boolean | false |  |  | 是否带有边框 |  |
| width | number \| string |  | px,%,vh,vw | 4.5.1 | 宽度 |  |
| padding | boolean | false |  | 4.5.3 | 显示边距 |  |
| resize | boolean | true |  | 4.5.12 | 是否允许拖拽 |  |
| height | number \| string |  | px,%,vh,vw | 4.5.1 | 高度 |  |
| items | array |  |  | 3.5.5 | 面板列表 |  |
| items[].name | number \| string |  |  |  | 面板唯一 Name |  |
| items[].width | number \| string |  | px,%,vh,vw |  | 面板的宽度 |  |
| items[].height | number \| string |  | px,%,vh,vw |  | 面板的高度 |  |
| items[].minWidth | number \| string |  |  |  | 面板的最小宽度 |  |
| items[].minHeight | number \| string |  |  |  | 面板的最小高度 |  |
| item-config | object |  |  | 4.5.1 | 面板的配置项 |  |
| item-config.minWidth | number \| string | 40 |  |  | 面板默认最小宽度 |  |
| item-config.minHeight | number \| string | 40 |  |  | 面板默认最小高度 |  |
| bar-config | object |  |  | 4.5.3 | 拖动条配置项 |  |
| bar-config.width | number \| string |  |  |  | 宽度 |  |
| bar-config.height | number \| string |  |  |  | 高度 |  |
| action-config | object |  |  | 4.5.3 | 折叠按钮配置项 |  |
| action-config.enabled | boolean |  |  |  | 是否启用 |  |
| action-config.trigger | string | click | click,dblclick |  | 触发方式 |  |
| action-config.autoHideButton | boolean | true |  | 4.16.16 | 是否自动隐藏折叠按钮 |  |
| action-config.showPrevButton | boolean | false |  | 4.9.2 | 显示往向前折叠按钮 |  |
| action-config.showNextButton | boolean | false |  | 4.9.2 | 显示往向后折叠按钮 |  |
| action-config.openIcon | string |  |  |  | 自定义展开时的按钮图标 |  |
| action-config.closeIcon | string |  |  |  | 自定义关闭时的按钮图标 |  |
| resize-config | object |  |  | 4.8.25 | 拖拽可调整配置项 |  |
| resize-config.immediate | boolean | false |  |  | 是否实时同步渲染 |  |
| resize-config.showTip | boolean | false |  |  | 是否显示拖拽提示 |  |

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
| loadItem(items) | Promise<void> | items: any[] |  | 4.5.5 | 加载面板配置 |
| reset() | Promise<void> |  |  | 4.5.4 | 重置面板 |
| recalculate() | Promise<void> |  |  |  | 重新计算样式 |
| setItemExpand(name, expanded) | Promise<void> | name: string, expanded: boolean |  | 4.10.11 | 设置指定面板的展开状态 |
| toggleItemExpand(name) | Promise<void> | name: string |  | 4.10.11 | 切换指定面板的展开状态 |
| getItemExpand(name) | boolean | name: string |  | 4.10.11 | 获取指定面板的展开状态 |

### vxe-splitter-panel Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| name | number \| string |  |  |  | 面板唯一 Name |  |
| width | number \| string |  | px,%,vh,vw |  | 面板的宽度 |  |
| height | number \| string |  | px,%,vh,vw |  | 面板的高度 |  |
| min-width | number \| string |  |  |  | 面板的最小宽度 |  |
| min-height | number \| string |  |  |  | 面板的最小高度 |  |

### vxe-splitter-panel Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { name, isExpand } |  | 4.9.1 | 显示的内容 |

## 已知差异

- 官方示例的 items 配置写法通过 `items[].slots` 关联命名插槽放置面板内容（如 `{ name: '1', width: 100, slots: { default: 'leftContent' } }`），API Props 表仅列出 `items[].name`、`items[].width`、`items[].height`、`items[].minWidth`、`items[].minHeight`，未列出 `items[].slots`，以示例为准。
