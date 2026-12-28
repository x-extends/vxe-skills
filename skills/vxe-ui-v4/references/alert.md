---
name: vxe-alert
description: 基于 vxe-pc-ui 的 Vue 3 警告提示代码。当用户要求使用 vxe-alert 在页面中显示警示信息时使用，支持标题（title）、内容（content）、尺寸（size）、状态颜色（status）、显示图标（show-icon、icon）、显示关闭按钮（show-close）及 title/icon/default 插槽与 close 事件。不适用于长文本通知栏内容（使用 vxe-notice-bar）。
---

# vxe-alert 警告提示

用于在页面中显示警示信息。

命名约定与易混点：

- `title` 设置标题、`content` 设置内容，默认插槽也可放置内容，三者配合使用。
- `status` 设置状态颜色，可选 `primary`、`success`、`info`、`warning`、`error`。
- `show-icon` 配合 `status` 显示对应状态的图标；`icon` 设置自定义图标类名，类名用 `vxe-icon-*` 前缀（如 `vxe-icon-envelope-fill`）；`#icon` 插槽也可自定义图标，无需设置 `show-icon` 也能显示。
- `show-close` 显示关闭按钮，点击后触发 `close` 事件，需配合 `v-if` 控制显示隐藏。
- `size` 值域 `xlarge/large/default/medium/small/mini`。
- 插槽：`default`（内容区）、`title`（标题）、`icon`（图标）。
- 官方示例还使用了 `close` 事件与上述插槽，API 表无 Events/Slots 章节，差异见文末说明。

## 最小示例

```vue
<template>
  <div>
    <vxe-alert content="这是一段内容提示">
    </vxe-alert>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**基础**：用于在页面中显示警示信息

```vue
<template>
  <div>
    <vxe-alert>
      这是一段内容提示
    </vxe-alert>
  </div>
</template>
```

**设置内容**：通过 `content` 设置提示内容

```vue
<template>
  <div>
    <vxe-alert content="这是一段内容提示">
    </vxe-alert>
  </div>
</template>
```

### 2. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸大小

```vue
<template>
  <div>
    <vxe-alert size="xlarge">
      特大尺寸
    </vxe-alert>
    <vxe-alert size="large">
      大型尺寸
    </vxe-alert>
    <vxe-alert>
      默认尺寸
    </vxe-alert>
    <vxe-alert size="medium">
      中等尺寸
    </vxe-alert>
    <vxe-alert size="small">
      小型尺寸
    </vxe-alert>
    <vxe-alert size="mini">
      超小尺寸
    </vxe-alert>
  </div>
</template>
```

### 3. 状态颜色

**状态颜色**：通过 `status` 设置状态颜色

```vue
<template>
  <div>
    <vxe-alert status="primary">
      主题色
    </vxe-alert>
    <vxe-alert status="success">
      成功颜色
    </vxe-alert>
    <vxe-alert status="info">
      信息颜色
    </vxe-alert>
    <vxe-alert status="warning">
      警告颜色
    </vxe-alert>
    <vxe-alert status="error">
      错误颜色
    </vxe-alert>
  </div>
</template>
```

### 4. 图标

**图标**：通过 `show-icon` 配合 status 显示对应状态的图标

```vue
<template>
  <div>
    <vxe-alert title="成功颜色" status="success" show-icon></vxe-alert>
    <vxe-alert title="信息颜色" status="info" show-icon></vxe-alert>
    <vxe-alert title="警告颜色" status="warning" show-icon></vxe-alert>
    <vxe-alert title="错误颜色" status="error" show-icon></vxe-alert>
  </div>
</template>
```

**自定义图标**：通过 `icon` 自定义图标

```vue
<template>
  <div>
    <vxe-alert status="primary" icon="vxe-icon-envelope-fill">
      自定义图标
    </vxe-alert>
  </div>
</template>
```

### 5. 标题

**标题**：通过 `title` 显示标题

```vue
<template>
  <div>
    <vxe-alert title="带标题" status="success" show-icon>
      成功颜色
    </vxe-alert>
    <vxe-alert title="带标题" status="info" show-icon>
      信息颜色
    </vxe-alert>
    <vxe-alert title="带标题" status="warning" show-icon>
      警告颜色
    </vxe-alert>
    <vxe-alert title="带标题" status="error" show-icon>
      错误颜色
    </vxe-alert>
  </div>
</template>
```

### 6. 可关闭

**可关闭**：通过 `show-close` 显示关闭按钮，通过开关控制显示隐藏

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="showClose"></vxe-switch>
    </div>
    <vxe-alert title="标题" :show-close="showClose">
      显示关闭按钮
    </vxe-alert>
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
    <vxe-alert title="带标题" status="success" show-icon show-close>
      成功颜色
    </vxe-alert>
    <vxe-alert title="带标题" status="info" show-icon show-close>
      信息颜色
    </vxe-alert>
    <vxe-alert title="带标题" status="warning" show-icon show-close>
      警告颜色
    </vxe-alert>
    <vxe-alert title="带标题" status="error" show-icon show-close>
      错误颜色
    </vxe-alert>
  </div>
</template>
```

**关闭事件**：监听 `close` 事件，通过开关控制显示隐藏

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="showAlert"></vxe-switch>
    </div>
    <vxe-alert v-if="showAlert" title="标题" status="info" show-icon show-close @close="closeAlert">
      监听 close 事件后，通过开关控制显示隐藏
    </vxe-alert>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showAlert = ref(true)

const closeAlert = () => {
  showAlert.value = false
}
</script>
```

### 7. 自定义插槽模板

#### 标题插槽模板

**标题插槽模板**：通过 title 插槽自定义标题内容，支持放置图标、链接等复杂内容

```vue
<template>
  <div>
    <div>
      <vxe-alert status="success" show-icon>
        <template #title>
          <span>自定义标题插槽模板</span>
        </template>
        自定义内容
      </vxe-alert>
    </div>

    <div>
      <vxe-alert status="warning" show-close>
        <template #title>
          <span>
            <vxe-icon name="question-circle-fill"></vxe-icon>
            自定义图标标题
          </span>
        </template>
        自定义内容
      </vxe-alert>
    </div>

    <div>
      <vxe-alert status="info">
        <template #title>
          <a href="https://vxeui.com/" target="_blank">自定义链接标题</a>
        </template>
        自定义内容
      </vxe-alert>
    </div>
  </div>
</template>
```

#### 内容插槽模板

**内容插槽模板**：通过默认插槽自定义内容，支持放置链接、图标等复杂内容

```vue
<template>
  <div>
    <div>
      <vxe-alert status="info">
        <template #default>
          <span>
            自定义内容插槽模板，
            <a href="https://vxeui.com/" target="_blank">自定义链接</a>
          </span>
        </template>
      </vxe-alert>
    </div>

    <div>
      <vxe-alert title="标题" status="error" show-icon>
        <template #default>
          <span>
            <vxe-icon name="question-circle-fill"></vxe-icon>
            默认插槽可以放置复杂的自定义内容
          </span>
        </template>
      </vxe-alert>
    </div>
  </div>
</template>
```

#### 图标插槽模板

**图标插槽模板**：通过 icon 插槽自定义图标，无需设置 show-icon 也可显示图标

```vue
<template>
  <div>
    <div>
      <vxe-alert status="success" show-icon>
        <template #icon>
          <vxe-icon name="star-fill"></vxe-icon>
        </template>
        自定义图标插槽模板
      </vxe-alert>
    </div>

    <div>
      <vxe-alert status="info">
        <template #icon>
          <vxe-icon name="star-fill"></vxe-icon>
        </template>
        未设置 show-icon 时，通过图标插槽同样可以显示图标
      </vxe-alert>
    </div>
  </div>
</template>
```

### 8. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-alert permission-code="HomePage">这是一段内容提示（有权限）</vxe-alert>
    <vxe-alert permission-code="UserDownloadPage">这是一段内容提示（无权限显示）</vxe-alert>
  </div>
</template>
```

## API

### vxe-alert Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| title | string |  |  |  | 标题 |  |
| content | string |  |  |  | 内容 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| status | string |  |  |  | 状态颜色 |  |
| show-icon | boolean |  |  |  | 是否显示图标 |  |
| show-close | boolean |  |  |  | 是否显示关闭按钮 |  |
| icon | string |  |  |  | 图标 |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

## 已知差异

- 官方示例使用 `close` 事件（点击关闭按钮后触发，配合 `v-if` 控制显示隐藏），API Props 表无 Events 章节，以示例为准。
- 官方示例使用 `default`（内容区）、`title`（标题）、`icon`（图标）插槽自定义内容、图标与标题，API 表无 Slots 章节，以示例为准。
