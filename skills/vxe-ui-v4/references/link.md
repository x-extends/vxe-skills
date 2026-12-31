---
name: vxe-link
description: 基于 vxe-pc-ui 的 Vue 3 编写文字链接代码。当用户要求使用 vxe-link 创建超链接、带图标/状态颜色/尺寸的文字链接，或调整 href、target、underline、disabled、router-link 等属性时使用。不适用于按钮类操作（使用 vxe-button）。
---

# vxe-link 文字链接

命名约定与易混点：

- `vxe-link` 是文字链接，渲染为 `<a>` 行为；需要按钮样式时使用 `vxe-button`。
- `content` 属性是链接文本（与 `#default` 插槽等价）；`icon` 是图标参数，也可用 `#icon` 插槽自定义图标。
- `href` 为超链接地址，`router-link` 为 vue-router 路由配置（`{ name, query, params }`），两者都未设置时链接不可跳转。
- `status` 值域 `primary/success/info/warning/error`（危险语义用 `error` 不用 `danger`）；图标用 `vxe-icon-*` 前缀。

## 最小示例

```vue
<template>
  <div>
    <vxe-link href="https://vxeui.com" target="_blank" status="primary">Vxe UI 官网</vxe-link>
  </div>
</template>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸大小

```vue
<template>
  <div>
    <vxe-link href="https://vxeui.com" size="xlarge">特大尺寸</vxe-link>
    <vxe-link href="https://vxeui.com" size="large">大型尺寸</vxe-link>
    <vxe-link href="https://vxeui.com">默认尺寸</vxe-link>
    <vxe-link href="https://vxeui.com" size="medium">中等尺寸</vxe-link>
    <vxe-link href="https://vxeui.com" size="small">小型尺寸</vxe-link>
    <vxe-link href="https://vxeui.com" size="mini">超小尺寸</vxe-link>
  </div>
</template>
```

### 2. 状态颜色

**状态**：通过 `status` 设置状态颜色

```vue
<template>
  <div>
    <p>
      <vxe-link href="https://vxeui.com" content="默认颜色"></vxe-link>
      <vxe-link href="https://vxeui.com" status="primary" content="主要颜色"></vxe-link>
      <vxe-link href="https://vxeui.com" status="success" content="成功颜色"></vxe-link>
      <vxe-link href="https://vxeui.com" status="info" content="信息颜色"></vxe-link>
      <vxe-link href="https://vxeui.com" status="warning" content="警告颜色"></vxe-link>
      <vxe-link href="https://vxeui.com" status="error" content="错误颜色"></vxe-link>
    </p>
  </div>
</template>
```

### 3. 图标

**图标**：通过 `icon` 自定义图标

```vue
<template>
  <div>
    <vxe-link href="https://vxeui.com" icon="vxe-icon-file">链接</vxe-link>
    <vxe-link href="https://vxeui.com" icon="vxe-icon-file" status="primary">链接</vxe-link>
    <vxe-link href="https://vxeui.com" icon="vxe-icon-file" status="success">链接</vxe-link>
    <vxe-link href="https://vxeui.com" icon="vxe-icon-file" status="info">链接</vxe-link>
    <vxe-link href="https://vxeui.com" icon="vxe-icon-file" status="warning">链接</vxe-link>
    <vxe-link href="https://vxeui.com" icon="vxe-icon-file" status="error">链接</vxe-link>
  </div>
</template>
```

### 4. 下划线

**下划线**：通过 `underline` 设置是否显示下划线

```vue
<template>
  <div>
    <p>
      <vxe-link href="https://vxeui.com">有下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="primary">有下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="success">有下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="info">有下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="warning">有下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="error">有下划线</vxe-link>
    </p>
    <p>
      <vxe-link href="https://vxeui.com" :underline="false">无下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="primary" :underline="false">无下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="success" :underline="false">无下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="info" :underline="false">无下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="warning" :underline="false">无下划线</vxe-link>
      <vxe-link href="https://vxeui.com" status="error" :underline="false">无下划线</vxe-link>
    </p>
  </div>
</template>
```

### 5. 禁用

**禁用**：通过 `disabled` 禁用链接，禁用后不可点击

```vue
<template>
  <div>
    <p>
      <vxe-link href="https://vxeui.com" content="默认颜色" disabled></vxe-link>
      <vxe-link href="https://vxeui.com" status="primary" content="主要颜色" disabled></vxe-link>
      <vxe-link href="https://vxeui.com" status="success" content="成功颜色" disabled></vxe-link>
      <vxe-link href="https://vxeui.com" status="info" content="信息颜色" disabled></vxe-link>
      <vxe-link href="https://vxeui.com" status="warning" content="警告颜色" disabled></vxe-link>
      <vxe-link href="https://vxeui.com" status="error" content="错误颜色" disabled></vxe-link>
    </p>
  </div>
</template>
```

### 6. 超链接

**超链接**：通过 `href` 设置链接地址，通过 `target` 设置打开方式

```vue
<template>
  <div>
    <p>
      <vxe-link href="https://vxeui.com">当前页面跳转</vxe-link>
    </p>
    <p>
      <vxe-link href="https://vxeui.com" target="_blank">弹出页面跳转</vxe-link>
    </p>
  </div>
</template>
```

**悬停提示**：通过 `title` 设置鼠标悬停提示

```vue
<template>
  <div>
    <p>
      <vxe-link href="https://vxeui.com" title="鼠标悬停显示提示">内容111</vxe-link>
    </p>
    <p>
      <vxe-link href="https://vxeui.com" status="primary" title="鼠标悬停显示提示">内容222</vxe-link>
    </p>
  </div>
</template>
```

### 7. 路由模式

**路由模式**：通过 `router-link` 设置路由参数进行跳转

```vue
<template>
  <div>
    <p>
      <vxe-link :router-link="{name: 'StartUIInstall'}">点击跳转</vxe-link>
    </p>
    <p>
      <vxe-link :router-link="{name: 'StartUIInstall'}" icon="vxe-icon-file" status="primary">点击跳转</vxe-link>
    </p>
  </div>
</template>
```

### 8. 权限码

**权限码**：通过 `permission-code` 设置权限码，会根据权限自动隐藏

**权限控制**：查看全局权限控制

```vue
<template>
  <div>
    <vxe-link href="https://vxeui.com" target="_blank" permission-code="xxx">链接</vxe-link>
  </div>
</template>
```

### 9. 事件监听

**事件监听**：点击链接会触发 `click` 事件，示例中点击后弹出提示信息，禁用后不会触发点击事件

```vue
<template>
  <div>
    <vxe-link href="https://vxeui.com" content="内容111" @click="clickEvent"></vxe-link>
    <vxe-link href="https://vxeui.com" content="内容222" disabled @click="clickEvent"></vxe-link>
  </div>
</template>

<script lang="ts" setup>
import { VxeUI, VxeLinkEvents } from 'vxe-pc-ui'

const clickEvent: VxeLinkEvents.Click = () => {
  VxeUI.modal.message({ content: '点击了链接', status: 'info' })
}
</script>
```

### 10. 自定义插槽模板

**默认插槽**：通过默认插槽自定义链接内容

```vue
<template>
  <div>
    <vxe-link href="https://vxeui.com">
      <template #default>
        <span>内容111</span>
      </template>
    </vxe-link>
    <vxe-link href="https://vxeui.com" status="primary">
      <template #default>
        <span>内容222</span>
      </template>
    </vxe-link>
  </div>
</template>
```

**图标插槽**：通过 icon 插槽自定义链接图标

```vue
<template>
  <div>
    <vxe-link href="https://vxeui.com" content="内容111">
      <template #icon>
        <vxe-icon name="file"></vxe-icon>
      </template>
    </vxe-link>
    <vxe-link href="https://vxeui.com" status="primary" content="内容222">
      <template #icon>
        <vxe-icon name="file"></vxe-icon>
      </template>
    </vxe-link>
  </div>
</template>
```

## API

### vxe-link Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.0.58 | 尺寸 |  |
| href | string |  |  |  | 链接 |  |
| target | string |  | _blank,_self,_parent,_top |  | 打开方式 |  |
| status | string |  | primary, success, info, warning, error |  | 状态颜色 |  |
| disabled | boolean | false |  | 4.7.15 | 是否禁用 |  |
| title | string |  |  |  | 标题 |  |
| icon | string |  |  |  | 图标 |  |
| router-link | {name,query,params} |  |  |  | 对应 vue-router 路由配置 |  |
| underline | boolean | true |  |  | 下划线 |  |
| content | string |  |  |  | 内容 |  |
| permission-code | string |  |  | 4.0.40 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-link Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

## 已知差异

- 官方示例使用 `#icon` 插槽自定义链接图标，API Slots 表仅列出 `default`，以示例为准。
- 官方示例使用 `click` 事件（类型为 `VxeLinkEvents.Click`），API 表未列出 Events 分组，以示例为准。
