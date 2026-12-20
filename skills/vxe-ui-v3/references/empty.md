---
name: vxe-empty
description: 基于 vxe-pc-ui 3.x（Vue 2）编写空状态代码。当用户要求使用 vxe-empty 显示暂无数据提示、自定义空数据图标或图片，或调整 content、icon、image-url、image-style 等属性时使用。不适用于一般提示场景（使用 vxe-tip）。
---

# vxe-empty 空状态

命名约定与易混点：

- `content` 设置空数据提示文字，未设置时显示默认提示文字「暂无数据」。
- `icon` 设置空数据图标，统一使用 `vxe-icon-*` 前缀，未设置时使用默认图标；`image-url` 设置自定义图片，设置后替代默认图标；`image-style` 设置图片样式（如高度）。
- 默认插槽可自定义提示内容。

## 最小示例

```vue
<template>
  <div>
    <vxe-empty content="没有更多数据了！"></vxe-empty>
  </div>
</template>
```

## 关键用法模式

### 1. 基础内容

`content` 设置空数据提示文字，未设置时使用默认提示文字「暂无数据」：

```vue
<template>
  <div>
    <vxe-empty content="没有更多数据了！"></vxe-empty>
    <vxe-empty></vxe-empty>
  </div>
</template>
```

### 2. 自定义图标

`icon` 设置空数据图标，未设置时使用默认图标：

```vue
<template>
  <div>
    <vxe-empty icon="vxe-icon-error-circle"></vxe-empty>
  </div>
</template>
```

### 3. 自定义图片

`image-url` 设置自定义图片，设置后替代默认图标；`image-style` 设置图片样式：

```vue
<template>
  <div>
    <vxe-empty image-url="https://vxeui.com/resource/img/empty.png"></vxe-empty>
    <vxe-empty image-url="https://vxeui.com/resource/img/empty.png" :image-style="{ height: '200px' }"></vxe-empty>
  </div>
</template>
```

### 4. 状态颜色

`status` 设置状态颜色，值域 `primary/success/info/warning/error`；默认插槽可自定义提示内容：

```vue
<template>
  <div>
    <vxe-empty>默认颜色</vxe-empty>
    <vxe-empty status="primary">主要颜色</vxe-empty>
    <vxe-empty status="success">成功颜色</vxe-empty>
    <vxe-empty status="info">信息颜色</vxe-empty>
    <vxe-empty status="warning">警告颜色</vxe-empty>
    <vxe-empty status="error">错误颜色</vxe-empty>
  </div>
</template>
```

## API

### vxe-empty Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| image-url | VxeEmptyPropTypes.ImageUrl |  |  |  | 图片链接 |
| image-style | VxeEmptyPropTypes.ImageStyle |  |  |  | 图片样式 |
| icon | VxeEmptyPropTypes.Icon |  |  |  | 图标 |
| content | VxeEmptyPropTypes.Content |  |  |  | 内容 |

## 已知差异

- 官方示例使用 `status` 属性设置状态颜色（`primary/success/info/warning/error`），API Props 表未列出该属性，以示例为准。
- 官方示例使用默认插槽自定义提示内容，API 表无 Slots 章节，以示例为准。
