---
name: vxe-watermark
description: 基于 vxe-pc-ui 的 Vue 3 水印代码。当用户要求使用 vxe-watermark 在页面或容器中添加水印时使用，支持水印文字（content）、宽高（width、height）、旋转角度（rotate）、间距（gap）、字体样式（font）及堆叠顺序（z-index）。不适用于表格组件本身的数据展示（使用 vxe-table 配合本组件实现表格水印）。
---

# vxe-watermark 水印

用于在页面或容器中显示水印，默认铺满父容器。

命名约定与易混点：

- 水印默认铺满父容器，父容器需设置 `position: relative`（如 `<div style="position: relative;height: 400px;">`）。
- `content` 设置水印文字；`width`、`height` 设置水印宽高，不设置时默认铺满父容器。
- `rotate` 设置旋转角度，单位为度，默认 -30；设置为 0 时水平显示、不旋转。
- `gap` 设置水印间距，支持数字或数组，默认 `[100, 100]`。
- `font` 设置字体样式：`fontSize` 字体大小、`color` 字体颜色（默认 `rgba(0, 0, 0, 0.15)`）、`fontWeight` 字体加粗、`fontStyle` 字体样式、`fontFamily` 字体类型；用 `VxeWatermarkPropTypes.Font` 类型约束。
- `z-index` 设置堆叠顺序。
- 官方示例还使用了 `offset` 属性（内容偏移）、`content` 数组形式（多行文字）与全局方法 `VxeUI.watermark.load`/`VxeUI.watermark.clear`，API 表未覆盖，差异见文末说明。

## 最小示例

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI 基础组件库"></vxe-watermark>
  </div>
</template>
```

## 关键用法模式

### 1. 基础用法

通过 `content` 设置水印文字，水印默认铺满父容器，只需要调整父容器宽高就可以改变大小：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI 基础组件库"></vxe-watermark>
  </div>
</template>
```

### 2. 宽高

通过 `width`、`height` 设置水印宽高，不设置时默认铺满父容器：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" width="300px" height="200px"></vxe-watermark>
  </div>
</template>
```

### 3. 旋转角度

通过 `rotate` 设置水印旋转角度，单位为度，默认 -30；设置为 0 时水平显示：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" :rotate="-30"></vxe-watermark>
    <vxe-watermark content="Vxe UI" :rotate="0"></vxe-watermark>
  </div>
</template>
```

### 4. 间距

通过 `gap` 设置水印间距，支持数字与数组：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe Table 企业级表格解决方案" :gap="watermarkGap"></vxe-watermark>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeWatermarkPropTypes } from 'vxe-pc-ui'

const watermarkGap = ref<VxeWatermarkPropTypes.Gap>([20, 20])
</script>
```

### 5. 字体样式

通过 `font` 设置字体颜色、字体大小等，用 `VxeWatermarkPropTypes.Font` 类型约束：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" :font="watermarkFont"></vxe-watermark>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeWatermarkPropTypes } from 'vxe-pc-ui'

const watermarkFont = reactive<VxeWatermarkPropTypes.Font>({
  color: '#ff0000',
  fontSize: 36
})
</script>
```

### 6. 覆盖在内容之上

水印铺满父容器并覆盖在内容之上，可与表单、表格等内容放在同一容器中（官方示例即在表单、表格容器内放置水印）：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <div style="height: 100%;padding: 20px;">
      <p>这里是内容区域，水印会覆盖在本容器内容之上。</p>
      <p>水印默认铺满父容器，不需要额外的定位设置。</p>
    </div>
    <vxe-watermark content="Vxe UI"></vxe-watermark>
  </div>
</template>
```

## API

### vxe-watermark Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| width | number \| string |  |  |  | 宽度 |
| height | number \| string |  |  |  | 高度 |
| content | number \| string |  |  |  | 内容 |
| rotate | number \| string | -30 |  |  | 旋转角度 |
| gap | number \| number[] |  | [100, 100] |  | 间隔 |
| font | object |  |  |  | 字体配置 |
| font.fontSize | number |  |  |  | 字体大小 |
| font.color | string | rgba(0, 0, 0, 0.15) |  |  | 字体颜色 |
| font.fontWeight | string | normal | "normal" \| "bolder" \| "bold" \| "lighter" |  | 字体加粗 |
| font.fontStyle | string |  | "none" \| "normal" \| "italic" \| "oblique" |  | 字体样式 |
| font.fontFamily | string | sans-serif |  |  | 字体类型 |
| z-index | number \| string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |

## 已知差异

- 官方示例使用 `offset` 属性（水印内容偏移量，支持数字与数组，如 `20`、`[10, 40]`），API Props 表未列出该属性，以示例为准。
- 官方示例的 `content` 也可传入数组（多行文字，每项可为字符串或含 `textContent` 的配置对象，类型 `VxeWatermarkPropTypes.Content[]`），API Props 表类型仅列出 `number | string`，以示例为准。
- 官方示例使用全局方法 `VxeUI.watermark.load(params)` 加载水印、`VxeUI.watermark.clear()` 清除水印，API 表无 Methods 章节且未列出，以示例为准。
