---
name: vxe-tip
description: 基于 vxe-pc-ui 的 Vue 3 编写提示代码。当用户要求使用 vxe-tip 在页面中显示提示条、说明文字或小贴士，或调整 status、icon、title、size、content、permission-code 等属性时使用。不适用于鼠标悬停触发的弹出提示（使用 vxe-tooltip）。
---

# vxe-tip 提示

命名约定与易混点：

- `vxe-tip` 是行内提示条，适合在正文中放置提示说明；鼠标悬停触发的弹出提示使用 `vxe-tooltip`。
- 默认插槽内容为提示正文，`title` 是提示标题（未设置时继承全局 `tips.title`），`content` 属性与默认插槽内容等价。
- `icon` 设置图标，统一使用 `vxe-icon-*` 前缀，也可用 `#icon` 插槽自定义图标。
- `status` 值域 `primary/success/info/warning/error`（危险语义用 `error` 不用 `danger`）。

## 最小示例

```vue
<template>
  <div>
    <vxe-tip status="primary" title="提示">
      用于在页面中显示各种提示
    </vxe-tip>
  </div>
</template>
```

## 关键用法模式

### 1. 状态

**提示**：用于在页面中显示各种提示

```vue
<template>
  <div>
    <vxe-tip status="primary" title="主题色"></vxe-tip>
    <vxe-tip status="success" title="成功颜色"></vxe-tip>
    <vxe-tip status="info" title="信息颜色"></vxe-tip>
    <vxe-tip status="warning" title="警告颜色"></vxe-tip>
    <vxe-tip status="error" title="错误颜色"></vxe-tip>
  </div>
</template>
```

### 2. 图标

**小贴士**：用于在页面中显示各种提示

```vue
<template>
  <div>
    <vxe-tip status="primary" title="主题色" icon="vxe-icon-info-circle"></vxe-tip>
    <vxe-tip status="success" title="成功颜色" icon="vxe-icon-info-circle"></vxe-tip>
    <vxe-tip status="info" title="信息颜色" icon="vxe-icon-info-circle"></vxe-tip>
    <vxe-tip status="warning" title="警告颜色" icon="vxe-icon-info-circle"></vxe-tip>
    <vxe-tip status="error" title="错误颜色" icon="vxe-icon-info-circle"></vxe-tip>
  </div>
</template>
```

### 3. 带标题

**小贴士**：用于在页面中显示各种提示

```vue
<template>
  <div>
    <vxe-tip title="带图标" status="primary" icon="vxe-icon-info-circle">
      主题色
    </vxe-tip>
    <vxe-tip title="带图标" status="success" icon="vxe-icon-info-circle">
      成功颜色
    </vxe-tip>
    <vxe-tip title="带图标" status="info" icon="vxe-icon-info-circle">
      信息颜色
    </vxe-tip>
    <vxe-tip title="带图标" status="warning" icon="vxe-icon-info-circle">
      警告颜色
    </vxe-tip>
    <vxe-tip title="带图标" status="error" icon="vxe-icon-info-circle">
      错误颜色
    </vxe-tip>
  </div>
</template>
```

### 4. 基础
**基础**：用于在页面中显示各种提示

```vue
<template>
  <div>
    <vxe-tip title="标题"></vxe-tip>
  </div>
</template>
```

**设置内容**：通过 `content` 设置提示内容

```vue
<template>
  <div>
    <vxe-tip title="标题" content="这是一段内容提示"></vxe-tip>
  </div>
</template>
```


### 5. 可关闭
**可关闭**：通过 `show-close` 显示关闭按钮，通过开关控制显示隐藏

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="showClose"></vxe-switch>
    </div>
    <vxe-tip title="标题" :show-close="showClose">
      显示关闭按钮
    </vxe-tip>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showClose = ref(true)
</script>
```

**状态颜色**：同时显示状态，通过 `status` 设置状态颜色

```vue
<template>
  <div>
    <vxe-tip title="带标题" status="success" show-icon show-close>成功颜色</vxe-tip>
    <vxe-tip title="带标题" status="info" show-icon show-close>信息颜色</vxe-tip>
    <vxe-tip title="带标题" status="warning" show-icon show-close>警告颜色</vxe-tip>
    <vxe-tip title="带标题" status="error" show-icon show-close>错误颜色</vxe-tip>
  </div>
</template>
```

**关闭事件**：监听 `close` 事件，通过开关控制显示隐藏

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="showTip"></vxe-switch>
    </div>
    <vxe-tip v-if="showTip" title="标题" status="info" show-icon show-close @close="closeTip">
      监听 close 事件后，通过开关控制显示隐藏
    </vxe-tip>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showTip = ref(true)

const closeTip = () => {
  showTip.value = false
}
</script>
```


### 6. 图标显隐
**图标显隐**：通过 `show-icon` 控制图标显示隐藏

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="showIcon"></vxe-switch>
    </div>
    <vxe-tip status="primary" title="主题色" :show-icon="showIcon">
      通过开关控制图标显示
    </vxe-tip>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showIcon = ref(true)
</script>
```

## API

### vxe-tip Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| title | string | 继承全局 tips.title |  |  | 标题 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.0.58 | 尺寸大小 |  |
| content | string |  |  |  | 内容 |  |
| status | string |  | primary, success, info, warning, error |  | 状态颜色 |  |
| icon | string |  |  |  | 图标 |  |
| show-icon | boolean | true |  | 4.22.0 | 是否显示图标 |  |
| show-close | boolean | false |  | 4.22.0 | 是否显示关闭按钮 |  |
| permission-code | string |  |  | 4.0.87 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-tip Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容插槽 |
| title |  | {} |  |  | 自定义标题插槽 |
| icon |  | {} |  |  | 自定义图标插槽 |

### vxe-tip Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| close | {} |  |  | 4.22.0 | 点击关闭按钮时会触发该事件 |
