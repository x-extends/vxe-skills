---
name: vxe-avatar
description: 基于 vxe-pc-ui 3.x（Vue 2）编写头像代码。当用户要求使用 vxe-avatar 创建头像，设置图片（src）、文字（content）、图标（icon）头像，显示徽标数量（count，超过 99 显示 99+）或小圆点（dot），设置圆形（circle）、状态颜色、尺寸、宽高时使用。不适用于无头像的徽标计数展示场景（使用 vxe-badge）。
---

# vxe-avatar 头像

命名约定与易混点：

- 头像内容三选一：`src` 图片链接、`content` 文字内容、`icon` 图标，图标类名用 `vxe-icon-*` 前缀。
- `count` 显示徽标数量，超过 99 显示 `99+`；`dot` 显示小圆点标记，两者均可与 `circle` 圆形头像组合使用。
- `circle` 设置圆形头像；`status` 设置状态颜色，值域 `primary/success/info/warning/error`。
- `size` 值域 `xlarge/large/default/medium/small/mini`；`width`、`height` 直接设置头像的宽度、高度（像素值）。

## 最小示例

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png"></vxe-avatar>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**基础**：通过 `src` 设置头像图片

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png"></vxe-avatar>
  </div>
</template>
```

### 2. 尺寸大小

**尺寸大小**：通过 `size` 来设置尺寸大小

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="xlarge"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="large"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="medium"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="small"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="mini"></vxe-avatar>
  </div>
</template>
```

**圆形头像**：通过 `size` 设置尺寸大小，`circle` 设置为圆形头像

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="xlarge" circle></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="large" circle></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" circle></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="medium" circle></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="small" circle></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" size="mini" circle></vxe-avatar>
  </div>
</template>
```

### 3. 图标

**图标**：通过 `icon` 设置图标头像

```vue
<template>
  <div>
    <vxe-avatar icon="vxe-icon-user"></vxe-avatar>
  </div>
</template>
```

### 4. 圆形

**圆形**：通过 `circle` 设置头像为圆形

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" circle></vxe-avatar>
  </div>
</template>
```

### 5. 状态颜色

**状态颜色**：通过 `status` 设置状态颜色

```vue
<template>
  <div>
    <vxe-avatar content="X"></vxe-avatar>
    <vxe-avatar status="primary" content="X"></vxe-avatar>
    <vxe-avatar status="success" content="X"></vxe-avatar>
    <vxe-avatar status="info" content="X"></vxe-avatar>
    <vxe-avatar status="warning" content="X"></vxe-avatar>
    <vxe-avatar status="error" content="X"></vxe-avatar>
  </div>
</template>
```

**圆形**：通过 `status` 设置状态颜色，`circle` 设置为圆形头像

```vue
<template>
  <div>
    <vxe-avatar content="X" circle></vxe-avatar>
    <vxe-avatar status="primary" content="X" circle></vxe-avatar>
    <vxe-avatar status="success" content="X" circle></vxe-avatar>
    <vxe-avatar status="info" content="X" circle></vxe-avatar>
    <vxe-avatar status="warning" content="X" circle></vxe-avatar>
    <vxe-avatar status="error" content="X" circle></vxe-avatar>
  </div>
</template>
```

**图标**：通过 `status` 设置状态颜色，通过 `icon` 设置图标头像

```vue
<template>
  <div>
    <vxe-avatar icon="vxe-icon-user" circle></vxe-avatar>
    <vxe-avatar status="primary" icon="vxe-icon-user" circle></vxe-avatar>
    <vxe-avatar status="success" icon="vxe-icon-user" circle></vxe-avatar>
    <vxe-avatar status="info" icon="vxe-icon-user" circle></vxe-avatar>
    <vxe-avatar status="warning" icon="vxe-icon-user" circle></vxe-avatar>
    <vxe-avatar status="error" icon="vxe-icon-user" circle></vxe-avatar>
  </div>
</template>
```

### 6. 小圆点

**小圆点**：通过 `dot` 在头像上显示小圆点标记

```vue
<template>
  <div>
    <vxe-avatar icon="vxe-icon-user" dot></vxe-avatar>
  </div>
</template>
```

**图片头像**：通过 `dot` 在图片头像上显示小圆点标记

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" dot></vxe-avatar>
  </div>
</template>
```

**圆形头像**：通过 `dot` 显示小圆点标记，`circle` 设置为圆形头像

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" dot circle></vxe-avatar>
  </div>
</template>
```

### 7. 徽标数量

**徽标数量**：通过 `count` 设置徽标数量，超过 99 显示 99+

```vue
<template>
  <div>
    <vxe-avatar icon="vxe-icon-user" count="8"></vxe-avatar>
    <vxe-avatar icon="vxe-icon-user" count="66"></vxe-avatar>
    <vxe-avatar icon="vxe-icon-user" count="135"></vxe-avatar>
  </div>
</template>
```

**图片头像**：通过 `count` 在图片头像上设置徽标数量

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" count="8"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" count="66"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" count="135"></vxe-avatar>
  </div>
</template>
```

**圆形头像**：通过 `count` 设置徽标数量，`circle` 设置为圆形头像

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" count="8" circle></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" count="66" circle></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" count="135" circle></vxe-avatar>
  </div>
</template>
```

### 8. 文字内容

**文字内容**：通过 `content` 设置文字内容头像

```vue
<template>
  <div>
    <vxe-avatar content="A"></vxe-avatar>
    <vxe-avatar content="B"></vxe-avatar>
    <vxe-avatar content="C"></vxe-avatar>
  </div>
</template>
```

### 9. 宽高

**宽高**：通过 `width` 设置头像宽度

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" :width="32"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" :width="48"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" :width="64"></vxe-avatar>
  </div>
</template>
```

**高度**：通过 `height` 设置头像高度

```vue
<template>
  <div>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" :height="32"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" :height="48"></vxe-avatar>
    <vxe-avatar src="https://vxeui.com/resource/img/user-square.png" :height="64"></vxe-avatar>
  </div>
</template>
```

## API

### vxe-avatar Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| content | string \| number |  |  |  | 内容 |  |
| icon | string |  |  |  | 图标 |  |
| count | number |  |  |  | 显示徽标数量 |  |
| dot | boolean | false |  |  | 显示小圆点 |  |
| src | string |  |  |  | 图片链接 |  |
| circle | string | 继承 avatar.circle |  |  | 圆形 |  |
| status | string | 继承 avatar.status | primary, success, info, warning, error |  | 状态颜色 |  |
| width | number \| string |  |  |  | 宽度 |  |
| height | number \| string |  |  |  | 高度 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
