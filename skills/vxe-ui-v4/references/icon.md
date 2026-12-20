---
name: vxe-icon
description: 基于 vxe-pc-ui 的 Vue 3 编写图标代码。当用户要求使用 vxe-icon 显示字体图标，设置图标名称（name）、尺寸、状态颜色、旋转动画（roll），或直接使用 vxe-icon-* class 方式渲染图标时使用。不适用于需要自定义 SVG 或扩展图标库的场景。
---

# vxe-icon 图标

命名约定与易混点：

- `name` 设置图标名称（如 `print`、`refresh`、`user`），组件方式渲染等价于直接使用 class `vxe-icon-<name>`（如 `<i class="vxe-icon-print"></i>`）。
- `status` 设置状态颜色，值域 `primary/success/info/warning/error`。
- `size` 值域 `xlarge/large/default/medium/small/mini`。
- `roll` 设置旋转动画效果。
- 官方示例在图标组件内放置文字内容（默认插槽），API 表无 Slots 章节，以示例为准（见已知差异）。

## 最小示例

```vue
<template>
  <div>
    <vxe-icon name="print"></vxe-icon>
  </div>
</template>
```

## 关键用法模式

### 1. 基础用法

支持通过组件方式渲染，也支持直接使用 class 方式：

```vue
<template>
  <div>
    <vxe-icon name="print"></vxe-icon>
    <i class="vxe-icon-print"></i>
  </div>
</template>
```

### 2. 尺寸大小

`size` 值域 `xlarge/large/default/medium/small/mini`，未设置时使用默认尺寸：

```vue
<template>
  <div>
    <p>
      <vxe-icon name="home" size="xlarge">特大尺寸</vxe-icon>
      <vxe-icon name="home" size="large">大型尺寸</vxe-icon>
      <vxe-icon name="home">默认尺寸</vxe-icon>
      <vxe-icon name="home" size="medium">中等尺寸</vxe-icon>
      <vxe-icon name="home" size="small">小型尺寸</vxe-icon>
      <vxe-icon name="home" size="mini">超小尺寸</vxe-icon>
    </p>
  </div>
</template>
```

### 3. 状态颜色

`status` 设置状态颜色，值域 `primary/success/info/warning/error`：

```vue
<template>
  <div>
    <vxe-icon name="question-circle-fill"></vxe-icon>
    <vxe-icon name="question-circle-fill" status="primary"></vxe-icon>
    <vxe-icon name="question-circle-fill" status="success"></vxe-icon>
    <vxe-icon name="question-circle-fill" status="info"></vxe-icon>
    <vxe-icon name="question-circle-fill" status="warning"></vxe-icon>
    <vxe-icon name="question-circle-fill" status="error"></vxe-icon>
  </div>
</template>
```

### 4. 旋转动画

`roll` 设置旋转动画效果，可与 `status` 组合：

```vue
<template>
  <div>
    <vxe-icon name="refresh" status="success" roll></vxe-icon>
  </div>
</template>
```

## API

### vxe-icon Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.0.58 | 尺寸 |
| name | string |  |  |  | 图标名称 |
| status | string |  | primary, success, info, warning, error |  | 状态颜色 |
| roll | boolean | false |  |  | 旋转动画 |

## 已知差异

- 官方示例在图标组件内放置文字内容（如 `<vxe-icon name="home" size="xlarge">特大尺寸</vxe-icon>`，见 `icon/size/Demo1.vue`），API 表无 Slots 章节，以示例为准。
