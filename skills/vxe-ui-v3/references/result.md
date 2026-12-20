---
name: vxe-result
description: 基于 vxe-pc-ui 3.x（Vue 2）结果提示代码。当用户要求使用 vxe-result 展示操作结果页面（如 404、成功、失败、警告等提示）时使用，支持标题（title）、内容（content）、图标（icon、type）、状态颜色（status）、结果图片（image-url、image-style）及 extra 插槽自定义操作按钮。不适用于加载状态（使用 vxe-loading）。
---

# vxe-result 结果

结果组件用于展示操作结果页面，典型场景如 404 页面、操作成功/失败提示。

命名约定与易混点：

- `title` 设置标题、`content` 设置内容，未设置图标时显示默认图标。
- `icon` 设置自定义图标类名，类名用 `vxe-icon-*` 前缀（如 `vxe-icon-error-circle`）。
- `type` 设置内置类型，可选 `success`、`error`、`info`、`warning`、`question`、`loading`，自动渲染对应图标与主题色。
- `status` 设置状态颜色，可选 `primary`、`success`、`info`、`warning`、`error`，影响图标颜色。
- `type` 与 `status` 同时设置时以 `status` 为准。
- `image-url` 设置结果图片，设置后替代默认图标；`image-style` 设置图片样式（如高度）。
- `#extra` 插槽自定义操作按钮区域。
- 组件为无状态展示，示例均不需要脚本代码。

## 最小示例

```vue
<template>
  <div>
    <vxe-result title="404" content="找不到页面了！"></vxe-result>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**基础**：通过 `title` 设置标题、`content` 设置内容，未设置图标时显示默认图标

```vue
<template>
  <div>
    <vxe-result title="404" content="找不到页面了！"></vxe-result>
  </div>
</template>
```

### 2. 自定义图标

**自定义图标**：通过 `icon` 设置自定义图标类名，示例中使用错误圆形图标

```vue
<template>
  <div>
    <vxe-result title="404" content="找不到页面了！" icon="vxe-icon-error-circle"></vxe-result>
  </div>
</template>
```

### 3. 内置类型

**内置类型**：通过 `type` 设置内置类型，可选 success、error、info、warning、question、loading，自动渲染对应图标与主题色

```vue
<template>
  <div>
    <vxe-result type="success" title="操作成功" content="已完成"></vxe-result>
    <vxe-result type="error" title="操作失败" content="请重试"></vxe-result>
    <vxe-result type="info" title="提示" content="这是提示信息"></vxe-result>
    <vxe-result type="warning" title="警告" content="请注意风险"></vxe-result>
    <vxe-result type="question" title="疑问" content="是否需要帮助"></vxe-result>
    <vxe-result type="loading" title="加载中" content="请稍候"></vxe-result>
  </div>
</template>
```

**类型优先级**：`type` 与 `status` 同时设置时以 `status` 为准，示例中 type 为 success、status 为 error 时显示 error 主题

```vue
<template>
  <div>
    <vxe-result type="success" title="操作成功" content="type 与 status 同时设置，以 status 为准"></vxe-result>
    <vxe-result type="success" status="error" title="操作成功" content="type 为 success，status 为 error"></vxe-result>
  </div>
</template>
```

### 4. 状态颜色

**状态颜色**：通过 `status` 设置状态颜色，可选 primary、success、info、warning、error，影响图标颜色

```vue
<template>
  <div>
    <vxe-result title="404" content="找不到页面了！" icon="vxe-icon-error-circle"></vxe-result>
    <vxe-result title="404" content="找不到页面了！" status="primary" icon="vxe-icon-error-circle"></vxe-result>
    <vxe-result title="404" content="找不到页面了！" status="success" icon="vxe-icon-error-circle"></vxe-result>
    <vxe-result title="404" content="找不到页面了！" status="info" icon="vxe-icon-error-circle"></vxe-result>
    <vxe-result title="404" content="找不到页面了！" status="warning" icon="vxe-icon-error-circle"></vxe-result>
    <vxe-result title="404" content="找不到页面了！" status="error" icon="vxe-icon-error-circle"></vxe-result>
  </div>
</template>
```

### 5. 自定义图片

**自定义图片**：通过 `image-url` 设置结果图片，设置后替代默认图标

```vue
<template>
  <div>
    <vxe-result title="404" content="请刷新后重试！" image-url="https://vxeui.com/resource/img/empty.png"></vxe-result>
  </div>
</template>
```

**设置图片大小**：通过 `image-style` 设置图片样式，示例中设置高度为 200px

```vue
<template>
  <div>
    <vxe-result title="404" content="请刷新后重试！" image-url="https://vxeui.com/resource/img/empty.png" :image-style="{ height: '200px' }"></vxe-result>
  </div>
</template>
```

### 6. 自定义操作按钮

**自定义操作按钮**：通过 extra 插槽自定义操作按钮区域，配合 `image-url` 设置结果图片，示例中放置了返回与刷新页面按钮

```vue
<template>
  <div>
    <vxe-result title="404" content="找不到页面了！" image-url="https://vxeui.com/resource/img/empty.png">
      <template #extra>
        <vxe-button>返回</vxe-button>
        <vxe-button status="primary">刷新页面</vxe-button>
      </template>
    </vxe-result>
  </div>
</template>
```

## API

### vxe-result Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| image-url | VxeResultPropTypes.ImageUrl |  |  |  | 图片链接 |  |
| image-style | VxeResultPropTypes.ImageStyle |  |  |  | 图片样式 |  |
| icon | VxeResultPropTypes.Icon |  |  |  | 图标 |  |
| type | VxeResultPropTypes.Type |  |  |  | 类型 |  |
| status | VxeResultPropTypes.Status |  |  |  | 状态颜色 |  |
| title | VxeResultPropTypes.Title |  |  |  | 标题 |  |
| content | VxeResultPropTypes.Content |  |  |  | 内容 |  |

### vxe-result Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| extra |  | {} |  |  | 自定义额外模板模板 |
