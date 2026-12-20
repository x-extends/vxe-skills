---
name: vxe-text
description: 基于 vxe-pc-ui 的 Vue 3 编写文本显示代码。当用户要求使用 vxe-text 显示文本内容，设置前缀/后缀图标、加载状态、状态颜色，或点击复制内容（click-to-copy、copy-config），或调整 size、title、icon、prefix-icon、suffix-icon 等属性时使用。不适用于可编辑输入场景（使用 vxe-input / vxe-textarea）。
---

# vxe-text 文本

命名约定与易混点：

- `content` 是文本内容（与 `#default` 插槽等价）。
- `icon` 是 `prefix-icon` 的简写；`prefix-icon`、`suffix-icon` 分别设置前缀、后缀图标，图标类名用 `vxe-icon-*` 前缀。
- `click-to-copy` 启用点击自动复制内容到剪贴板；`copy-config` 进一步自定义复制按钮（`icon`、`layout`、`trigger`、`showMessage`），复制成功触发 `copy-success`、失败触发 `copy-error`。
- `status` 设置状态颜色（官方示例使用 `primary/success/info/warning/error`）；`loading` 显示加载中。
- `size` 值域 `xlarge/large/default/medium/small/mini`；`title` 是鼠标悬停的原生提示。

## 最小示例

```vue
<template>
  <div>
    <vxe-text content="默认颜色"></vxe-text>
  </div>
</template>
```

## 关键用法模式

### 1. 状态颜色

`status` 设置状态颜色：

```vue
<template>
  <div>
    <vxe-text>默认颜色</vxe-text>
    <vxe-text status="primary">主要颜色</vxe-text>
    <vxe-text status="success">成功颜色</vxe-text>
    <vxe-text status="info">信息颜色</vxe-text>
    <vxe-text status="warning">警告颜色</vxe-text>
    <vxe-text status="error">错误颜色</vxe-text>
  </div>
</template>
```

### 2. 尺寸

`size` 值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-text>默认尺寸</vxe-text>
    <vxe-text size="medium">中等尺寸</vxe-text>
    <vxe-text size="small">小型尺寸</vxe-text>
    <vxe-text size="mini">超小尺寸</vxe-text>
  </div>
</template>
```

### 3. 前缀图标

`icon` 是 `prefix-icon` 的简写，图标颜色跟随 `status` 状态颜色：

```vue
<template>
  <div>
    <p>
      <vxe-text icon="vxe-icon-warning-circle-fill">文本</vxe-text>
      <vxe-text icon="vxe-icon-warning-circle-fill" status="primary">文本</vxe-text>
      <vxe-text icon="vxe-icon-warning-circle-fill" status="success">文本</vxe-text>
      <vxe-text prefix-icon="vxe-icon-warning-circle-fill" status="info">文本</vxe-text>
      <vxe-text prefix-icon="vxe-icon-warning-circle-fill" status="warning">文本</vxe-text>
      <vxe-text prefix-icon="vxe-icon-warning-circle-fill" status="error">文本</vxe-text>
    </p>
  </div>
</template>
```

### 4. 后缀图标

`suffix-icon` 设置后缀图标：

```vue
<template>
  <div>
    <p>
      <vxe-text suffix-icon="vxe-icon-warning-circle-fill">文本</vxe-text>
      <vxe-text suffix-icon="vxe-icon-warning-circle-fill" status="primary">文本</vxe-text>
      <vxe-text suffix-icon="vxe-icon-warning-circle-fill" status="success">文本</vxe-text>
      <vxe-text suffix-icon="vxe-icon-warning-circle-fill" status="info">文本</vxe-text>
      <vxe-text suffix-icon="vxe-icon-warning-circle-fill" status="warning">文本</vxe-text>
      <vxe-text suffix-icon="vxe-icon-warning-circle-fill" status="error">文本</vxe-text>
    </p>
  </div>
</template>
```

### 5. 加载中

`loading` 显示加载中状态：

```vue
<template>
  <div>
    <vxe-text loading>默认颜色</vxe-text>
    <vxe-text status="primary" loading>主要颜色</vxe-text>
    <vxe-text status="success" loading>成功颜色</vxe-text>
    <vxe-text status="info" loading>信息颜色</vxe-text>
    <vxe-text status="warning" loading>警告颜色</vxe-text>
    <vxe-text status="error" loading>错误颜色</vxe-text>
  </div>
</template>
```

### 6. 点击复制

`click-to-copy` 启用点击自动复制内容到剪贴板；`copy-config` 自定义复制按钮：`icon` 自定义按钮图标，`layout` 设置按钮显示位置（默认 `left`，可设 `right`），`trigger` 设置触发方式（默认 `click`，可设 `dblclick`），`status` 设置按钮状态颜色：

```vue
<template>
  <div>
    <p>
      <vxe-text content="点击图标复制内容123" click-to-copy></vxe-text>
      <vxe-text content="点击图标复制内容456" :copy-config="{icon: 'vxe-icon-cut'}" click-to-copy></vxe-text>
      <vxe-text content="点击图标复制内容789" :copy-config="{layout: 'right'}" click-to-copy></vxe-text>
      <vxe-text content="双击图标复制内容111" :copy-config="{status: 'primary'}" click-to-copy></vxe-text>
      <vxe-text content="双击图标复制内容666" :copy-config="{trigger: 'dblclick'}" click-to-copy></vxe-text>
    </p>
  </div>
</template>
```

## API

### vxe-text Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.0.58 | 尺寸 |
| loading | boolean |  |  |  | 加载中 |
| status | string |  |  |  | 状态颜色 |
| title | string |  |  |  | 标题 |
| icon | string |  |  |  | 前缀图标 prefix-icon 的缩写 |
| prefix-icon | string |  |  | 4.9.16 | 前缀图标 |
| suffix-icon | string |  |  | 4.9.16 | 后缀图标 |
| content | string |  |  |  | 内容 |
| click-to-copy | boolean | false |  |  | 点击自动将内容复制到剪贴板 |
| copy-config | object |  |  | 4.9.18 | 复制按钮配置项 |
| copy-config.icon | string |  |  |  | 自定义按钮图标 |
| copy-config.showMessage | boolean |  |  |  | 是否显示复制提示 |
| copy-config.layout | string | left | left,right |  | 按钮显示位置 |
| copy-config.trigger | string | click | click,dblclick |  | 按钮的触发方式 |

### vxe-text Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

### vxe-text Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { $event } |  |  | 在单击内容时触发该事件 |
| dblclick |  | { $event } |  | 4.9.18 | 在双击内容时触发该事件 |
| prefix-click |  | { $event } |  | 4.9.16 | 在点击前缀图标时触发该事件 |
| suffix-click |  | { $event } |  | 4.9.16 | 在点击后缀图标时触发该事件 |
| copy-success |  | { $event } |  | 4.9.18 | 用于 click-to-copy，当复制识成功会触发该事件 |
| copy-error |  | { $event } |  | 4.9.18 | 用于 click-to-copy，当复制失败时会触发该事件 |

## 已知差异

- 官方示例使用 `copy-config.status` 设置复制按钮的状态颜色，API 表的 `copy-config` 子项只列出 `icon`、`showMessage`、`layout`、`trigger`，以示例为准。
