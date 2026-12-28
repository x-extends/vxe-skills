---
name: vxe-tabs
description: 基于 vxe-pc-ui 的 Vue 3 编写页签切换代码。当用户要求使用 vxe-tabs / vxe-tab-pane 创建标签页（含卡片、圆角卡片、边框卡片风格），或调整 type、position、options、close-config、refresh-config、before-change-method、trigger 等属性时使用。
---

# vxe-tabs 页签（含 vxe-tab-pane）

命名约定与易混点：

- 页签两种写法：**模板式**（`vxe-tabs` 内写 `vxe-tab-pane`，内容用 `#default` 插槽）与**数据式**（`options` 数组 + `slots.default` 映射具名插槽 `#defaultN`）。
- `type` 取值默认（无）/`card`/`border-card`/`round-card`；`position` 取值 `top/bottom/left/right`；`padding` 显示边距。
- 关闭页签用 `close-config`（`enabled`、`before-method`、`visible-method`），监听 `@tab-close`/`@tab-close-fail`；旧属性 `show-close`、`before-close-method` 已废弃。
- 切换拦截用 `before-change-method`（返回 boolean/ Promise<boolean>），拦截失败触发 `@tab-change-fail`。
- `trigger="manual"` 时不响应点击切换，用实例方法 `prev()/next()` 手动切换。
- 图标统一 `vxe-icon-*` 前缀。

## 最小示例

```vue
<template>
  <div>
    <vxe-tabs>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**页签**：演示 `tabs` 的页签

```vue
<template>
  <div>
    <vxe-tabs>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>内容4</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>内容5</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

**带间距**：演示 `tabs` 的带间距

```vue
<template>
  <div>
    <vxe-tabs padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>内容4</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>内容5</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

### 2. 样式 - 卡片风格

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <vxe-tabs type="card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>内容4</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>内容5</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

**带间距**：演示 `tabs` 的带间距

```vue
<template>
  <div>
    <vxe-tabs type="card" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>内容4</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>内容5</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

### 3. 样式 - 边框背景

**带有边框背景的卡片风格页签**：演示 `tabs` 的带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <vxe-tabs type="border-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>内容4</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>内容5</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

**带间距**：演示 `tabs` 的带间距

```vue
<template>
  <div>
    <vxe-tabs type="border-card" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>内容4</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>内容5</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

### 4. 样式 - 圆角边框背景

**带有圆角边框背景的卡片风格页签**：演示 `tabs` 的带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" type="round-card" :height="140">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const selectTab = ref('1')
</script>
```

**带间距**：演示 `tabs` 的带间距

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" type="round-card" :height="140" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const selectTab = ref('1')
</script>
```

### 5. 设置高度

**固定高度**：可以实现头部固定

```vue
<template>
  <div>
    <vxe-tabs type="border-card" :height="140" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

**自适应父容器高度**：通过 `height` 设置高度

```vue
<template>
  <div>
    <vxe-radio-group v-model="customHeight">
      <vxe-radio-button checked-value="100px" content="100px"></vxe-radio-button>
      <vxe-radio-button checked-value="200px" content="200px"></vxe-radio-button>
      <vxe-radio-button checked-value="300px" content="300px"></vxe-radio-button>
    </vxe-radio-group>

    <div :style="{height: customHeight}">
      <vxe-tabs type="border-card" height="100%" padding>
        <vxe-tab-pane title="标题1" name="1">
          <template #default>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
            <div>内容1</div>
          </template>
        </vxe-tab-pane>
        <vxe-tab-pane title="标题2" name="2">
          <template #default>
            <div>内容2</div>
            <div>内容2</div>
            <div>内容2</div>
            <div>内容2</div>
            <div>内容2</div>
            <div>内容2</div>
          </template>
        </vxe-tab-pane>
        <vxe-tab-pane title="标题3" name="3">
          <template #default>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
            <div>内容3</div>
          </template>
        </vxe-tab-pane>
      </vxe-tabs>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const customHeight = ref('300px')
</script>
```

### 6. 配置式

**配置式**：通过 `options` 设置选项配置

```vue
<template>
  <div>
    <vxe-tabs :height="140" :options="tabList">
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])
</script>
```

### 7. 页签图标

**页签图标**：通过 `icon` 来自定义页签图标

```vue
<template>
  <div>
    <vxe-tabs :height="140" :options="tabList">
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', icon: 'vxe-icon-home', slots: { default: 'default1' } },
  { name: '2', title: '标题2', icon: 'vxe-icon-envelope', slots: { default: 'default2' } },
  { name: '3', title: '标题3', icon: 'vxe-icon-setting', slots: { default: 'default3' } }
])
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <vxe-tabs :height="140" :options="tabList" type="card">
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', icon: 'vxe-icon-home', slots: { default: 'default1' } },
  { name: '2', title: '标题2', icon: 'vxe-icon-envelope', slots: { default: 'default2' } },
  { name: '3', title: '标题3', icon: 'vxe-icon-setting', slots: { default: 'default3' } }
])
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <vxe-tabs :height="140" :options="tabList" type="border-card">
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', icon: 'vxe-icon-home', slots: { default: 'default1' } },
  { name: '2', title: '标题2', icon: 'vxe-icon-envelope', slots: { default: 'default2' } },
  { name: '3', title: '标题3', icon: 'vxe-icon-setting', slots: { default: 'default3' } }
])
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <vxe-tabs :height="140" :options="tabList" type="round-card">
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', icon: 'vxe-icon-home', slots: { default: 'default1' } },
  { name: '2', title: '标题2', icon: 'vxe-icon-envelope', slots: { default: 'default2' } },
  { name: '3', title: '标题3', icon: 'vxe-icon-setting', slots: { default: 'default3' } }
])
</script>
```

### 8. 页签触发方式

**页签触发方式**：默认点击页签会自动切换，对于某些情况下不希望被点击时，通过设置 `trigger`=manual 手动模式可以自定义控制

```vue
<template>
  <div>
    <vxe-tabs ref="tabsRef" v-model="selectTab" :height="140" :options="tabList" trigger="manual">
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
      </template>

      <template #default4>
        <div>内容4</div>
        <div>内容4</div>
      </template>
    </vxe-tabs>

    <div>
      <vxe-button status="primary" :disabled="selectTab === '1'" @click="prevEvent">上一步</vxe-button>
      <vxe-button status="primary" :disabled="selectTab === '4'" @click="nextEvent">下一步</vxe-button>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes, VxeTabsInstance } from 'vxe-pc-ui'

const tabsRef = ref<VxeTabsInstance>()

const selectTab = ref('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } },
  { name: '4', title: '标题4', slots: { default: 'default4' } }
])

const prevEvent = () => {
  const $tabs = tabsRef.value
  if ($tabs) {
    $tabs.prev()
  }
}

const nextEvent = () => {
  const $tabs = tabsRef.value
  if ($tabs) {
    $tabs.next()
  }
}
</script>
```

### 9. 页签显示位置

**页签显示位置**：通过 `position` 来设置页签显示位置

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：通过 `position` 设置位置

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="border-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="round-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')
</script>
```

### 10. 是否显示面板内容

**是否显示面板内容**：通过 `show-body`=false 来关闭面板内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" :show-body="false">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="card" :show-body="false">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="border-card" :show-body="false">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="round-card" :show-body="false">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')
</script>
```

### 11. 预加载页签

**实现页签的预加载**：默认只加载激活后的的页签，可以通过设置 `preload` 指定额外加载的页签

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" :height="140" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2" preload>
        <template #default>
          <div>无需激活页签，默认也会被预加载出来</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>默认不会被加载，只有激活页签后才会被加载出来</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const selectTab = ref('1')
</script>
```

### 12. 页签超出可滚动

**当页签超出宽度是，会自动显示左右滚动箭头**：通过 `width` 设置宽度

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" height="200" width="400" :position="tabPosition" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题6" name="6">
        <template #default>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题7" name="7">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题8" name="8">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题9" name="9">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" height="200" width="400" :position="tabPosition" type="card" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题6" name="6">
        <template #default>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题7" name="7">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题8" name="8">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题9" name="9">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" height="200" width="400" :position="tabPosition" type="border-card" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题6" name="6">
        <template #default>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题7" name="7">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题8" name="8">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题9" name="9">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" height="200" width="400" :position="tabPosition" type="round-card" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
          <div>内容4</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
          <div>内容5</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题6" name="6">
        <template #default>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
          <div>内容6</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题7" name="7">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题8" name="8">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题9" name="9">
        <template #default>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
          <div>内容7</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')
</script>
```

### 13. 拦截页签切换

**切换逻辑控制**：切换页签逻辑控制， `before-change-method` 方法拦截页签是否允许切换

**支持同步或异步**：通过 `before-change-method` 设置支持同步或异步

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="round-card"
      :height="140"
      :options="tabList"
      :before-change-method="beforeChangeMethod"
      @tab-change="tabChangeEvent"
      @tab-change-fail="tabChangeFailEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const beforeChangeMethod: VxeTabsPropTypes.BeforeChangeMethod = () => {
  // 支持同步或异步
  return VxeUI.modal.confirm({
    content: '请确认是否关闭？'
  }).then(type => {
    if (type === 'confirm') {
      return true
    }
    return false
  })
}

const tabChangeEvent: VxeTabsEvents.TabChange = ({ name }) => {
  VxeUI.modal.message({
    content: `已切换到新页签 name=${name}`,
    status: 'success'
  })
}

const tabChangeFailEvent: VxeTabsEvents.TabChangeFail = ({ name }) => {
  VxeUI.modal.message({
    content: `阻止切换 ${name}`,
    status: 'warning'
  })
}
</script>
```

### 14. 可关闭

**页签可关闭**：通过 `close-config` 设置关闭按钮配置

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}
</script>
```

**关闭逻辑控制**：关闭逻辑控制， `close-config`.`before-method` 方法拦截该页签是否允许关闭，支持异步

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="round-card"
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
      @tab-close-fail="tabCloseFailEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true,
  beforeMethod () {
    // 支持同步或异步
    return VxeUI.modal.confirm({
      content: '请确认是否关闭？'
    }).then(type => {
      if (type === 'confirm') {
        return true
      }
      return false
    })
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  VxeUI.modal.message({
    content: '已关闭',
    status: 'success'
  })
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}

const tabCloseFailEvent: VxeTabsEvents.TabCloseFail = () => {
  VxeUI.modal.message({
    content: '阻止关闭',
    status: 'warning'
  })
}
</script>
```

**显示逻辑控制**：显示逻辑控制， `close-config`.`visible-method` 方法判断该页签是否显示关闭按钮

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="round-card"
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true,
  visibleMethod ({ name }) {
    if (name === '1' || name === '3') {
      return false
    }
    return true
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}
</script>
```

### 15. 拦截页签关闭

**关闭逻辑控制**：关闭逻辑控制， `close-config`.`before-method` 方法拦截该页签是否允许关闭

**支持同步或异步**：演示 `tabs` 的支持同步或异步

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
      @tab-close-fail="tabCloseFailEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true,
  beforeMethod () {
    // 支持同步或异步
    return VxeUI.modal.confirm({
      content: '请确认是否关闭？'
    }).then(type => {
      if (type === 'confirm') {
        return true
      }
      return false
    })
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  VxeUI.modal.message({
    content: '已关闭',
    status: 'success'
  })
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}

const tabCloseFailEvent: VxeTabsEvents.TabCloseFail = () => {
  VxeUI.modal.message({
    content: '阻止关闭',
    status: 'warning'
  })
}
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="card"
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
      @tab-close-fail="tabCloseFailEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true,
  beforeMethod () {
    // 支持同步或异步
    return VxeUI.modal.confirm({
      content: '请确认是否关闭？'
    }).then(type => {
      if (type === 'confirm') {
        return true
      }
      return false
    })
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  VxeUI.modal.message({
    content: '已关闭',
    status: 'success'
  })
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}

const tabCloseFailEvent: VxeTabsEvents.TabCloseFail = () => {
  VxeUI.modal.message({
    content: '阻止关闭',
    status: 'warning'
  })
}
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="border-card"
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
      @tab-close-fail="tabCloseFailEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true,
  beforeMethod () {
    // 支持同步或异步
    return VxeUI.modal.confirm({
      content: '请确认是否关闭？'
    }).then(type => {
      if (type === 'confirm') {
        return true
      }
      return false
    })
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  VxeUI.modal.message({
    content: '已关闭',
    status: 'success'
  })
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}

const tabCloseFailEvent: VxeTabsEvents.TabCloseFail = () => {
  VxeUI.modal.message({
    content: '阻止关闭',
    status: 'warning'
  })
}
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="round-card"
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
      @tab-close-fail="tabCloseFailEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true,
  beforeMethod () {
    // 支持同步或异步
    return VxeUI.modal.confirm({
      content: '请确认是否关闭？'
    }).then(type => {
      if (type === 'confirm') {
        return true
      }
      return false
    })
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  VxeUI.modal.message({
    content: '已关闭',
    status: 'success'
  })
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}

const tabCloseFailEvent: VxeTabsEvents.TabCloseFail = () => {
  VxeUI.modal.message({
    content: '阻止关闭',
    status: 'warning'
  })
}
</script>
```

### 16. 可刷新

**页签可关闭**：通过 `refresh-config` 设置页签可关闭

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="round-card"
      :height="140"
      :options="tabList"
      :refresh-config="refreshConfig"
      @tab-close="tabCloseEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const refreshConfig = ref<VxeTabsPropTypes.RefreshConfig>({
  enabled: true,
  queryMethod () {
    // 模拟后台接口
    return new Promise<void>(resolve => {
      setTimeout(() => {
        resolve()
      }, 500)
    })
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}
</script>
```

**显示逻辑控制**：显示逻辑控制， `refresh-config`.`visible-method` 方法判断该页签是否显示刷新按钮

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="round-card"
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      :refresh-config="refreshConfig"
      @tab-close="tabCloseEvent"
    >
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>

      <template #default4>
        <div>内容4</div>
        <div>内容4</div>
        <div>内容4</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } },
  { name: '4', title: '标题4', slots: { default: 'default4' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true
})

const refreshConfig = ref<VxeTabsPropTypes.RefreshConfig>({
  enabled: true,
  queryMethod () {
    // 模拟后台接口
    return new Promise<void>(resolve => {
      setTimeout(() => {
        resolve()
      }, 3000)
    })
  },
  visibleMethod ({ name }) {
    if (name === '2') {
      return false
    }
    return true
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}
</script>
```

### 17. 滚动条

#### 原生滚动条

##### 使用滚动条

**原生滚动条**：演示 `tabs` 的原生滚动条

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" :height="200" padding :use-scrollbar="false">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div style="width: 2000px;">内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div style="width: 1200px;">内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const selectTab = ref('1')
</script>
```

#### 虚拟滚动条

##### 使用滚动条

**虚拟滚动条**：默认是使用原生滚动条，可以通过 `use-scrollbar` 使用虚拟滚动条

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" :height="200" padding use-scrollbar>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div style="width: 2000px;">内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div style="width: 1200px;">内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const selectTab = ref('1')
</script>
```

### 18. 自定义插槽模板

#### 自定义标题

**自定义标题模板**：通过自定义插槽实现标题模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition">
      <vxe-tab-pane title="标题1" name="1">
        <template #title="{ title }">
          <span style="color: red">{{ title }}</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title="{ title }">
          <span style="color: blue">{{ title }}</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title="{ title }">
          <span style="color: orange">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title="{ title }">
          <span style="color: green">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：通过 `title` 设置标题

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title="{ title }">
          <span style="color: red">{{ title }}</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title="{ title }">
          <span style="color: blue">{{ title }}</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title="{ title }">
          <span style="color: orange">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title="{ title }">
          <span style="color: green">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="border-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title="{ title }">
          <span style="color: red">{{ title }}</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title="{ title }">
          <span style="color: blue">{{ title }}</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title="{ title }">
          <span style="color: orange">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title="{ title }">
          <span style="color: green">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="round-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title="{ title }">
          <span style="color: red">{{ title }}</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title="{ title }">
          <span style="color: blue">{{ title }}</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title="{ title }">
          <span style="color: orange">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title="{ title }">
          <span style="color: green">{{ title }}</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')
</script>
```

#### 自定义标题前缀

**自定义标题前缀模板**：通过自定义插槽实现标题前缀模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="border-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="round-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-prefix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')
</script>
```

#### 自定义标题后缀

**自定义标题后缀模板**：通过自定义插槽实现标题后缀模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="border-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="round-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #title-suffix>
          <span>🔥</span>
        </template>

        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')
</script>
```

#### 自定义页签前缀

**自定义页签前缀模板**：通过自定义插槽实现页签前缀模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition">
      <template #tab-prefix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-v"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition" type="card">
      <template #tab-prefix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-v"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition" type="border-card">
      <template #tab-prefix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-h"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition" type="round-card">
      <template #tab-prefix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-h"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

#### 自定义页签后缀

**自定义页签后缀模板**：通过自定义插槽实现页签后缀模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition">
      <template #tab-suffix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-v"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition" type="card">
      <template #tab-suffix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-v"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition" type="border-card">
      <template #tab-suffix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-h"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :options="tabList" :position="tabPosition" type="round-card">
      <template #tab-suffix>
        <vxe-pulldown
          :options="tabOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow transfer
          @option-click="tabOptionClickEvent"
        >
          <template #default>
            <vxe-button mode="text" icon="vxe-icon-ellipsis-h"></vxe-button>
          </template>
        </vxe-pulldown>
      </template>

      <template #myTab="{ name }">
        <div>当前 {{ name }}</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import XEUtils from 'xe-utils'
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('right')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'myTab' } },
  { name: '2', title: '标题2', slots: { default: 'myTab' } },
  { name: '3', title: '标题3', slots: { default: 'myTab' } },
  { name: '4', title: '标题4', slots: { default: 'myTab' } },
  { name: '5', title: '标题5', slots: { default: 'myTab' } },
  { name: '6', title: '标题6', slots: { default: 'myTab' } }
])

const tabOptions = ref([
  { label: '关闭其他页签', value: 'closeOther' },
  { label: '关闭左侧页签', value: 'closeLeft' },
  { label: '关闭右侧页签', value: 'closeRight' },
  { label: '刷新页面', value: 'refresh' }
])

const tabOptionClickEvent = ({ option }) => {
  const index = XEUtils.findIndexOf(tabList.value, item => item.name === selectTab.value)
  switch (option.value) {
    case 'closeOther':
      tabList.value = tabList.value.filter(item => item.name === selectTab.value)
      break
    case 'closeLeft':
      tabList.value = tabList.value.slice(index)
      break
    case 'closeRight':
      tabList.value = tabList.value.slice(0, index + 1)
      break
    case 'refresh':
      VxeUI.modal.message({
        content: '刷新页面',
        status: 'success'
      })
      break
  }
}
</script>
```

#### 自定义面板头部模板

**自定义面板头部模板**：通过自定义插槽实现面板头部模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #header>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #header>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="border-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #header>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="round-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #header>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

#### 自定义面板底部模板

**自定义面板底部模板**：通过自定义插槽实现面板底部模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #footer>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

**卡片风格的页签**：演示 `tabs` 的卡片风格的页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #footer>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('bottom')
</script>
```

**卡片风格**：带有边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="border-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #footer>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

**圆角边框背景**：带有圆角边框背景的卡片风格页签

```vue
<template>
  <div>
    <div style="margin-bottom: 16px;">
      <vxe-radio-group v-model="tabPosition">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-tabs v-model="selectTab" :position="tabPosition" type="round-card">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4" name="4">
        <template #default>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
          <div>内容3</div>
        </template>
      </vxe-tab-pane>

      <template #footer>
        <div>
          <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('left')
</script>
```

### 19. 权限码

**权限码**：会根据权限自动隐藏

**权限控制**：查看全局权限控制

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" padding>
      <vxe-tab-pane title="标题1" name="1" permission-code="xxx">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2" permission-code="xxx">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3" permission-code="xxx">
        <template #default>内容3</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const selectTab = ref('1')
</script>
```

**配置式**：演示 `tabs` 的配置式

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" :options="tabList" padding>
      <template #default1>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', permissionCode: 'xxx', slots: { default: 'default1' } },
  { name: '2', title: '标题2', permissionCode: 'xxx', slots: { default: 'default2' } },
  { name: '3', title: '标题3', permissionCode: 'xxx', slots: { default: 'default3' } }
])
</script>
```

### 20. 禁用
**禁用**：通过 `disabled` 设置页签禁用

```vue
<template>
  <div>
    <vxe-tabs>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2（禁用）" name="2" disabled>
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题4（禁用）" name="4" disabled>
        <template #default>内容4</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题5" name="5">
        <template #default>内容5</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

**配置式**：演示 的配置式禁用页签

```vue
<template>
  <div>
    <vxe-tabs :options="tabList">
      <template #default1>内容1</template>
      <template #default2>内容2</template>
      <template #default3>内容3</template>
      <template #default4>内容4</template>
      <template #default5>内容5</template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2（禁用）', disabled: true, slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } },
  { name: '4', title: '标题4（禁用）', disabled: true, slots: { default: 'default4' } },
  { name: '5', title: '标题5', slots: { default: 'default5' } }
])
</script>
```

## API

### vxe-tabs Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.9.20 | 尺寸大小 |  |
| options | VxeTabsPropTypes.Options |  |  |  | 配置页签列表 |  |
| options.title | string |  |  |  | 页签标题 |  |
| options.name | string |  |  |  | 页签唯一 Name |  |
| options.icon | string |  |  |  | 图标 |  |
| options.titleWidth | string |  |  |  | 标题宽度 |  |
| options.titleAlign | string |  |  |  | 对齐方式 |  |
| options.preload | boolean | false |  | 4.0.90 | 是否预加载 |  |
| options.disabled | boolean | false |  | 4.22.0 |  |  |
| options.permissionCode | string |  |  | 4.0.40 | 权限码 |  |
| width | number \| string |  |  | 4.6.36 | 宽度 |  |
| height | number \| string |  |  |  | 高度 |  |
| destroy-on-close | string |  |  |  | 页签关闭时销毁内容 |  |
| title-width | number \| string |  |  |  | 标题宽度 |  |
| title-align | string |  |  |  | 标题对齐方式 |  |
| type | string |  | "card" \| "border-card" \| "round-card" |  | 类型 |  |
| position | string | top | top,bottom,left,right | 4.6.36 | 页签显示位置 |  |
| show-body | boolean | true |  | 4.6.37 | 是否显示面板内容 |  |
| padding | boolean |  |  |  | 显示边距 |  |
| trigger | string | click | manual,click | 4.0.90 | 触发方式 |  |
| before-change-method | ({ name }) => boolean \| Promise<boolean> |  |  | 4.1.0 | 页签切换方法，该方法的返回值用来决定当前页签是否允许切换 |  |
| show-close | boolean | false |  | 4.1.0 | 已废弃，请使用 close-config | ❌ 已废弃 |
| before-close-method | ({ name }) => boolean |  |  | 4.1.0 | 已废弃，请使用 close-config.beforeMethod | ❌ 已废弃 |
| close-config | any | 继承 setConfig.tabs.closeConfig |  | 4.7.23 | 关闭配置项 |  |
| close-config.enabled | boolean | false |  |  | 是否启用 |  |
| close-config.visibleMethod | ({ name }) => boolean |  |  |  | 显示关闭按钮方法，该方法的返回值用来决定当前页签的关闭按钮是否显示 |  |
| close-config.beforeMethod | ({ name }) => boolean \| Promise<boolean> |  |  |  | 页签关闭之前方法，该方法的返回值用来决定当前页签是否允许关闭 |  |
| refresh-config | any | 继承 setConfig.tabs.refreshConfig |  | 4.7.23 | 刷新配置项 |  |
| refresh-config.enabled | boolean | false |  |  | 是否启用 |  |
| refresh-config.showLoading | boolean | true |  | 4.6.38 | 点击页签刷新后是否显示加载中 |  |
| refresh-config.visibleMethod | ({ name }) => boolean |  |  |  | 显示刷新按钮方法，该方法的返回值用来决定当前页签的刷新按钮是否显示 |  |
| refresh-config.queryMethod | ({ name }) => Promise<any> |  |  |  | 查询方法 |  |
| use-scrollbar | boolean | false |  | 4.19.8 | 是否使用虚拟滚动条 |  |
| scrollbar-config | VxeTabsPropTypes.ScrollbarConfig |  |  | 4.19.8 | 滚动条配置项 |  |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |  |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |  |
| scrollbar-config.padding | boolean | false |  | 4.19.5 |  |  |
| scrollbar-config.autoHide | boolean | false |  | 4.20.1 |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.20.12 |  |  |
| scrollbar-config.xConfig |  |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 4.19.5 |  |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |  |
| scrollbar-config.yConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.className | string |  |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 4.19.0 |  |  |
| scrollbar-config.viewClassName | string |  |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |  |

### vxe-tabs Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| tab-prefix |  | { name } |  | 4.6.45 | 自定义页签前缀模板 |
| tab-suffix |  | { name } |  | 4.6.45 | 自定义页签后缀模板 |
| header |  | { name } |  | 4.6.36 | 自定义面板头部模板 |
| footer |  | { name } |  | 4.6.36 | 自定义面板底部模板 |

### vxe-tabs Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, name, oldName, newName, $event } |  |  | 在点击页签发生改变时触发该事件 |
| tab-change |  | { value, name, oldName, newName, $event } |  | 4.2.15 | 在点击页签发生改变时触发该事件 |
| tab-change-fail |  | { value, name, oldName, newName, $event } |  |  | 用于 beforeChangeMethod，在点击页签切换失败时会触发该事件 |
| tab-close |  | { value, name, nextNam, $event } |  |  | 在点击页签关闭时触发该事件 |
| tab-close-fail |  | { value, name, nextName, $event } |  |  | 用于 beforeCloseMethod，在点击页签关闭失败时会触发该事件 |
| tab-click |  | { name, $event } |  |  | 当页签被点击时会触发该事件 |
| tab-load |  | { name } |  |  | 当页签被加载时会触发该事件 |

### vxe-tabs Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prev() |  |  |  | 4.1.2 | 手动切换上一个页签 |
| next() |  |  |  | 4.1.2 | 手动切换下一个页签 |

### vxe-tab-pane Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| title | string |  |  |  | 页签标题 |  |
| name | string |  |  |  | 页签唯一 Name |  |
| icon | string |  |  |  | 图标 |  |
| title-width | string |  |  |  | 标题宽度 |  |
| title-align | string |  |  |  | 标题对齐方式 |  |
| preload | boolean | false |  | 4.0.90 | 是否预加载 |  |
| disabled | boolean | false |  | 4.22.0 | 是否禁用 |  |
| permission-code | string |  |  | 4.0.40 | 权限码 |  |

### vxe-tab-pane Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | {} |  |  | 自定义标题模板 |
| title-prefix |  | { name, title } |  | 4.6.45 | 自定义标题前缀模板 |
| title-suffix |  | { name, title } |  | 4.6.45 | 自定义标题后缀模板 |
