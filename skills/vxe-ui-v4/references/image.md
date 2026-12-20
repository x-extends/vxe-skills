---
name: vxe-image
description: 基于 vxe-pc-ui 的 Vue 3 图片显示代码。当用户要求使用 vxe-image 显示图片时使用，支持 src 单张/多张图片、宽高（width/height）、圆形（circle）、懒加载（loading）、图片预览（show-preview、mask-closable）、预览工具栏（toolbar-config）、缩略图（get-thumbnail-url-method）及 click/change/rotate 事件。不适用于批量展示一组图片（使用 vxe-image-group）。
---

# vxe-image 图片

用于显示单张或多张图片，点击后默认打开图片预览。

命名约定与易混点：

- `src` 可以是字符串（单张）或字符串数组（多张，点击可切换预览）。
- `width`、`height` 设置宽度、高度（数值或字符串）；另有 `min-width`/`min-height`/`max-width`/`max-height` 设置最小、最大值。
- `circle` 显示圆形图片。
- `loading="lazy"` 开启懒加载，图片滚动到可视区才请求加载。
- `show-preview` 默认 `true`，点击图片后打开预览，设为 `false` 关闭；`mask-closable` 控制是否允许点击遮罩层关闭预览。
- `toolbar-config` 自定义预览工具栏按钮（`zoomOut`、`zoomIn`、`pctFull`、`pct11`、`rotateLeft`、`rotateRight`、`print`、`download`），启用下载需注意图片路径是否允许跨域。
- `get-thumbnail-url-method` 自定义获取缩略图路径的方法，高清大图场景下预览只加载轻量小图。
- 事件：`click`（单击）、`change`（多图切换，参数 `url`、`activeIndex`）、`rotate`（旋转，参数 `url`、`rotateValue`）、`dragstart`/`drag`/`dragend`（拖拽）。
- 官方示例还使用了 `show-print-button` 属性（控制预览打印按钮显隐），API 表未列出，差异见文末说明。

## 最小示例

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :width="100"></vxe-image>
  </div>
</template>
```

## 关键用法模式

### 1. 设置宽高

**设置宽度**：通过 `width` 设置宽度

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :width="100"></vxe-image>
  </div>
</template>
```

**设置高度**：通过 `height` 设置高度

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :height="300"></vxe-image>
  </div>
</template>
```

### 2. 圆形图片

**圆形图片**：通过 `circle` 开启圆形按钮

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" :width="200" circle></vxe-image>
    <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" :width="100" circle></vxe-image>
    <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" :width="50" circle></vxe-image>
  </div>
</template>
```

### 3. 预览链接

**预览链接**：当加载高清图片时，会比较慢，这时预览不需要加载大图，只需要加载轻量级的小图预览，可以通过 `get-thumbnail-url-method` 来设置

```vue
<template>
  <div>
    <vxe-image :src="imgUrl" :get-thumbnail-url-method="getThumbnailUrlMethod" :width="100"></vxe-image>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeImagePropTypes } from 'vxe-pc-ui'

const imgUrl = ref('https://vxeui.com/resource/img/fj577.jpg')
const getThumbnailUrlMethod: VxeImagePropTypes.GetThumbnailUrlMethod = ({ url }) => {
  // 返回对应预览图片的链接
  return url ? `${url}?w=100&h=100` : url
}
</script>
```

### 4. 预览多张图片

**预览多张图片**：演示 `image` 的预览多张图片

```vue
<template>
  <div>
    <vxe-image :src="imgList1" :width="200"></vxe-image>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const imgList1 = ref([
  'https://vxeui.com/resource/img/fj577.jpg',
  'https://vxeui.com/resource/img/fj581.jpeg',
  'https://vxeui.com/resource/img/fj573.jpeg'
])
</script>
```

### 5. 懒加载

**懒加载**：开启懒加载后只有当图片被滚动到可视区时，才会请求加载图片

```vue
<template>
  <div>
    <p>
      <vxe-image src="https://vxeui.com/resource/img/fj581.jpeg" loading="lazy" :width="600"></vxe-image>
    </p>
    <p style="margin-top: 500px;">
      <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" loading="lazy" :width="600"></vxe-image>
    </p>
    <p style="margin-top: 500px;">
      <vxe-image src="https://vxeui.com/resource/img/fj562.png" loading="lazy" :width="600"></vxe-image>
    </p>
    <p style="margin-top: 500px;">
      <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" loading="lazy" :width="600"></vxe-image>
    </p>
    <p style="margin-top: 500px;">
      <vxe-image src="https://vxeui.com/resource/img/fj187.jpg" loading="lazy" :width="600"></vxe-image>
    </p>
    <p style="margin-top: 500px;">
      <vxe-image src="https://vxeui.com/resource/img/fj573.jpeg" loading="lazy" :width="600"></vxe-image>
    </p>
    <p style="margin-top: 500px;">
      <vxe-image src="https://vxeui.com/resource/img/fj567.jpeg" loading="lazy" :width="600"></vxe-image>
    </p>
  </div>
</template>
```

### 6. 预览

**图片预览**：默认开启图片预览，通过设置 `show-preview` 关闭图片预览

```vue
<template>
  <div>
    <vxe-button @click="showPreview = !showPreview">切换预览 {{ showPreview }}</vxe-button>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :width="200" :show-preview="showPreview"></vxe-image>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showPreview = ref(true)
</script>
```

### 7. 点击遮罩层关闭

**点击遮罩层关闭**：通过 `mask-closable` 设置点击遮罩关闭

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :width="100" mask-closable></vxe-image>
  </div>
</template>
```

### 8. 工具栏按钮

**自定义工具栏按钮**：通过设置 `toolbar-config` 来自定义

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :width="200" :toolbar-config="toolbarConfig"></vxe-image>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeImagePropTypes } from 'vxe-pc-ui'

const toolbarConfig = reactive<VxeImagePropTypes.ToolbarConfig>({
  zoomOut: true,
  zoomIn: true,
  pctFull: false,
  pct11: false,
  rotateLeft: true,
  rotateRight: true,
  print: false,
  download: false
})
</script>
```

**下载按钮**：演示 `image` 的下载按钮

**注意事项**：如果启用下载功能，则需要注意图片路径是否允许跨域请求，如果不支持跨域则无法下载

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :width="200" :toolbar-config="toolbarConfig"></vxe-image>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeImagePropTypes } from 'vxe-pc-ui'

const toolbarConfig = reactive<VxeImagePropTypes.ToolbarConfig>({
  zoomOut: true,
  zoomIn: true,
  pctFull: true,
  pct11: true,
  rotateLeft: true,
  rotateRight: true,
  print: true,
  download: true
})
</script>
```

### 9. 工具栏图标

**自定义工具栏按钮图标**：通过自定义插槽实现工具栏按钮图标，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-image src="https://vxeui.com/resource/img/fj577.jpg" :width="200" :toolbar-config="toolbarConfig"></vxe-image>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeImagePropTypes } from 'vxe-pc-ui'

const toolbarConfig = reactive<VxeImagePropTypes.ToolbarConfig>({
  zoomOut: {
    icon: 'vxe-icon-square-minus'
  },
  zoomIn: {
    icon: 'vxe-icon-square-plus'
  },
  pctFull: {
    icon: 'vxe-icon-mobile'
  },
  pct11: {
    icon: 'vxe-icon-minimize'
  },
  rotateLeft: {
    icon: 'vxe-icon-swap-left'
  },
  rotateRight: {
    icon: 'vxe-icon-swap-right'
  },
  print: {
    icon: 'vxe-icon-envelope'
  },
  download: {
    icon: 'vxe-icon-cloud-upload'
  }
})
</script>
```

### 10. 事件监听

**事件监听**：演示 `image` 的事件监听

```vue
<template>
  <div>
    <vxe-image :src="imgList1" :width="100" @change="changeEvent" @rotate="rotateEvent"></vxe-image>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeImageEvents } from 'vxe-pc-ui'

const imgList1 = ref([
  'https://vxeui.com/resource/img/fj577.jpg',
  'https://vxeui.com/resource/img/fj581.jpeg',
  'https://vxeui.com/resource/img/fj573.jpeg'
])

const changeEvent: VxeImageEvents.Change = ({ url }) => {
  console.log(`切换事件 url=${url}`)
}

const rotateEvent: VxeImageEvents.Rotate = ({ url, rotateValue }) => {
  console.log(`旋转事件 ${rotateValue}度 url=${url}`)
}
</script>
```

## API

### vxe-image Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| src | string \| string[] |  |  |  | 路径 |  |
| get-thumbnail-url-method | (params: { url }) => string |  |  | 4.7.9 | 自定义获取图片缩略图路径的方法 |  |
| alt | string |  |  |  | 当图像无法显示时的替代文本 |  |
| loading | string |  | lazy |  | 懒加载 |  |
| title | string |  |  |  | 标题 |  |
| width | number \| string |  |  |  | 宽度 |  |
| height | number \| string |  |  |  | 高度 |  |
| min-width | number \| string |  |  | 4.14.1 | 最小宽度 |  |
| min-height | number \| string |  |  | 4.14.1 | 最小高度 |  |
| max-width | number \| string |  |  | 4.14.1 | 最大宽度 |  |
| max-height | number \| string |  |  | 4.14.1 | 最大高度 |  |
| draggable | boolean | false |  | 4.3.32 | 是否允许拖拽 |  |
| circle | boolean |  |  | 4.12.26 | 圆形 |  |
| z-index | number |  |  | 4.9.21 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| show-preview | boolean | 默认 true，继承 setConfig.image.showPreview |  |  | 点击图片后打开预览 |  |
| mask-closable | boolean | 默认 true，继承 setConfig.image.maskClosable |  | 4.2.39 | 是否允许点击遮罩层关闭图片预览 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| toolbar-config | VxeImagePropTypes.ToolbarConfig |  |  | 4.6.9 | 工具栏配置 |  |
| toolbar-config.zoomOut |  |  |  |  | 缩小按钮 |  |
| toolbar-config.zoomOut.icon |  |  |  |  | 自定义图标 |  |
| toolbar-config.zoomIn |  |  |  |  | 放大按钮 |  |
| toolbar-config.zoomIn.icon |  |  |  |  | 自定义图标 |  |
| toolbar-config.pctFull |  |  |  |  | 全屏等比例按钮 |  |
| toolbar-config.pctFull.icon |  |  |  |  | 自定义图标 |  |
| toolbar-config.pct11 |  |  |  |  | 原始比例按钮 |  |
| toolbar-config.pct11.icon |  |  |  |  | 自定义图标 |  |
| toolbar-config.rotateLeft |  |  |  |  | 向左旋转按钮 |  |
| toolbar-config.rotateLeft.icon |  |  |  |  | 自定义图标 |  |
| toolbar-config.rotateRight |  |  |  |  | 向右旋转按钮 |  |
| toolbar-config.rotateRight.icon |  |  |  |  | 自定义图标 |  |
| toolbar-config.print |  |  |  |  | 打印按钮 |  |
| toolbar-config.print.icon |  |  |  |  | 自定义图标 |  |
| toolbar-config.download |  |  |  |  | 下载按钮 |  |
| toolbar-config.download.icon |  |  |  |  | 自定义图标 |  |

### vxe-image Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { url, $event } |  |  | 在单击图片时触发该事件 |
| change |  | { url, activeIndex, $event } |  | 4.7.9 | 当有多种图片在切换图片时会触发该事件 |
| rotate |  | { url, rotateValue, $event } |  | 4.7.9 | 在图片旋转是会触发该事件 |
| dragstart |  | { $event } |  | 4.12.26 | 在图片拖拽开始时会触发该事件 |
| drag |  | { $event } |  | 4.12.26 | 在图片拖拽过程中会触发该事件 |
| dragend |  | { $event } |  | 4.12.26 | 在图片拖拽结束时会触发该事件 |

## 已知差异

- 官方示例使用 `show-print-button` 属性（默认显示打印按钮，设置为 `false` 隐藏），API Props 表未列出该属性，以示例为准。
