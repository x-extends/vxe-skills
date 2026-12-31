---
name: vxe-text
description: 基于 vxe-pc-ui 3.x（Vue 2）编写文本显示代码。当用户要求使用 vxe-text 显示文本内容，设置前缀/后缀图标、加载状态、状态颜色，或点击复制内容（click-to-copy、copy-config），或调整 size、title、icon、prefix-icon、suffix-icon 等属性时使用。不适用于可编辑输入场景（使用 vxe-input / vxe-textarea）。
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

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-text size="xlarge">特大尺寸</vxe-text>
    <vxe-text size="large">大型尺寸</vxe-text>
    <vxe-text>默认尺寸</vxe-text>
    <vxe-text size="medium">中等尺寸</vxe-text>
    <vxe-text size="small">小型尺寸</vxe-text>
    <vxe-text size="mini">超小尺寸</vxe-text>
  </div>
</template>
```

### 2. 状态颜色

**状态颜色**：演示 `text` 的状态颜色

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

### 3. 加载中

**加载中**：通过 `loading` 开启加载状态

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

### 4. 前缀图标

**前缀图标**：参数 `icon` 是 `prefix-icon` 的简写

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

### 5. 后缀图标

**后缀图标**：通过 `suffix-icon` 设置后缀图标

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

### 6. 点击复制内容

**点击复制内容**：通过 `click-to-copy` 启用点击图标后可以将内容复制到剪贴板

```vue
<template>
  <div>
    <p>
      <vxe-text content="点击图标复制内容123" click-to-copy></vxe-text>
    </p>
    <p>
      <vxe-text click-to-copy>点击图标复制内容321</vxe-text>
    </p>
  </div>
</template>
```

**自定义图标**：通过 `copy-config`.`icon` 自定义复制功能的图标

```vue
<template>
  <div>
    <p>
      <vxe-text content="点击图标复制内容456" :copy-config="{ icon: 'vxe-icon-cut' }" click-to-copy></vxe-text>
    </p>
  </div>
</template>
```

**图标位置**：通过 `copy-config`.`layout` 设置复制图标位置显示在右边

```vue
<template>
  <div>
    <p>
      <vxe-text content="点击图标复制内容789" :copy-config="{ layout: 'right' }" click-to-copy></vxe-text>
    </p>
  </div>
</template>
```

**按钮状态颜色**：通过 `copy-config`.`status` 设置按钮状态颜色

```vue
<template>
  <div>
    <p>
      <vxe-text content="双击图标复制内容111" :copy-config="{ status: 'primary' }" click-to-copy></vxe-text>
      <vxe-text content="双击图标复制内容222" :copy-config="{ status: 'success' }" click-to-copy></vxe-text>
      <vxe-text content="双击图标复制内容333" :copy-config="{ status: 'error' }" click-to-copy></vxe-text>
    </p>
  </div>
</template>
```

**触发方式**：通过 `copy-config`.`trigger` 设置单击还是双击触发

```vue
<template>
  <div>
    <p>
      <vxe-text content="双击图标复制内容666" :copy-config="{ trigger: 'dblclick' }" click-to-copy></vxe-text>
    </p>
  </div>
</template>
```

## API

### vxe-text Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| loading | boolean |  |  |  | 加载中 |  |
| status | string |  |  |  | 状态颜色 |  |
| title | string |  |  |  | 标题 |  |
| icon | string |  |  |  | 前缀图标 prefix-icon 的缩写 |  |
| prefix-icon | string |  |  | 3.9.16 | 前缀图标 |  |
| suffix-icon | string |  |  | 3.9.16 | 后缀图标 |  |
| content | string |  |  |  | 内容 |  |
| click-to-copy | boolean | false |  |  | 点击自动将内容复制到剪贴板 |  |
| copy-config | object |  |  | 3.9.18 | 复制按钮配置项 |  |
| copy-config.icon | string |  |  |  | 自定义按钮图标 |  |
| copy-config.showMessage | boolean |  |  |  | 是否显示复制提示 |  |
| copy-config.layout | string | left | left,right |  | 按钮显示位置 |  |
| copy-config.trigger | string | click | click,dblclick |  | 按钮的触发方式 |  |

### vxe-text Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

### vxe-text Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { $event } |  |  | 在单击内容时触发该事件 |
| dblclick |  | { $event } |  | 3.9.18 | 在双击内容时触发该事件 |
| prefix-click |  | { $event } |  | 3.9.16 | 在点击前缀图标时触发该事件 |
| suffix-click |  | { $event } |  | 3.9.16 | 在点击后缀图标时触发该事件 |
| copy-success |  | { $event } |  | 3.9.18 | 用于 click-to-copy，当复制识成功会触发该事件 |
| copy-error |  | { $event } |  | 3.9.18 | 用于 click-to-copy，当复制失败时会触发该事件 |

## 已知差异

- 官方示例使用 `copy-config.status` 设置复制按钮的状态颜色，API 表的 `copy-config` 子项只列出 `icon`、`showMessage`、`layout`、`trigger`，以示例为准。
