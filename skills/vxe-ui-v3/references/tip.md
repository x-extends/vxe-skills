---
name: vxe-tip
description: 基于 vxe-pc-ui 3.x（Vue 2）编写提示代码。当用户要求使用 vxe-tip 在页面中显示提示条、说明文字或小贴士，或调整 status、icon、title、size、content、permission-code 等属性时使用。不适用于鼠标悬停触发的弹出提示（使用 vxe-tooltip）。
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

### 1. 状态颜色

`status` 设置状态颜色，值域 `primary/success/info/warning/error`：

```vue
<template>
  <div>
    <vxe-tip status="primary">主题色</vxe-tip>
    <vxe-tip status="success">成功颜色</vxe-tip>
    <vxe-tip status="info">信息颜色</vxe-tip>
    <vxe-tip status="warning">警告颜色</vxe-tip>
    <vxe-tip status="error">错误颜色</vxe-tip>
  </div>
</template>
```

### 2. 图标

`icon` 设置提示图标；也可以用 `#icon` 插槽自定义图标：

```vue
<template>
  <div>
    <vxe-tip status="primary" icon="vxe-icon-info-circle">主题色</vxe-tip>
    <vxe-tip status="success" icon="vxe-icon-info-circle">成功颜色</vxe-tip>
    <vxe-tip status="warning" icon="vxe-icon-info-circle">警告颜色</vxe-tip>
  </div>
</template>
```

### 3. 标题

`title` 设置提示标题，通常与图标搭配显示；未设置时继承全局 `tips.title`：

```vue
<template>
  <div>
    <vxe-tip title="带图标" status="primary" icon="vxe-icon-info-circle">主题色</vxe-tip>
    <vxe-tip title="带图标" status="success" icon="vxe-icon-info-circle">成功颜色</vxe-tip>
    <vxe-tip title="带图标" status="error" icon="vxe-icon-info-circle">错误颜色</vxe-tip>
  </div>
</template>
```

### 4. 其他属性

`size` 值域 `xlarge/large/default/medium/small/mini`；`content` 属性直接写提示内容（与默认插槽等价）；`permission-code` 设置权限码，会根据全局权限控制自动隐藏：

```vue
<template>
  <div>
    <vxe-tip size="small" content="小型尺寸提示"></vxe-tip>
    <vxe-tip size="mini" content="超小尺寸提示"></vxe-tip>
    <vxe-tip permission-code="UserManagePage" content="权限提示"></vxe-tip>
  </div>
</template>
```

## API

### vxe-tip Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title | string | 继承全局 tips.title |  |  | 标题 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| content | string |  |  |  | 内容 |
| status | string |  | primary, success, info, warning, error |  | 状态颜色 |
| icon | string |  |  |  | 图标 |
| permission-code | string |  |  |  | 权限码 |

### vxe-tip Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容插槽 |
| icon |  | {} |  |  | 自定义图标插槽 |
