---
name: vxe-carousel
description: 基于 vxe-pc-ui 的 Vue 3 编写轮播图代码。当用户要求使用 vxe-carousel / vxe-carousel-item 创建轮播图，通过子项（name/url）或配置式 options 设置图片列表，设置高度（height）、自动切换（auto-play/interval）、指示器（show-indicators）、纵向排版（vertical）、图片预览（show-preview）或双向绑定当前项（v-model）时使用。不适用于普通图片浏览或图片墙场景。
---

# vxe-carousel 轮播图（含 vxe-carousel-item）

命名约定与易混点：

- 图片可通过 `vxe-carousel-item` 子项声明：`name` 为唯一标识、`url` 为图片路径、`class-name` 自定义 class；也可通过默认插槽自定义内容（如 `<img class="carousel-img">`）。
- 配置式使用 `options` 设置图片列表，列表项为 `{ name, url, className }`，类型可用 `VxeCarouselPropTypes.Options`。
- `height` 默认 `200`，`width` 设置宽度；`vertical` 启用纵向滚动，纵向排版时插槽内的图片通常需设置 `height: 100%`。
- `auto-play` 启用自动切换，官方示例通过 `:interval` 指定切换时间间隔（毫秒）；`loop` 控制是否循环切换（默认 `true`）。
- `show-indicators` 显示指示器（默认 `false`）；`show-preview`（默认 `true`）、`show-print-button`、`show-download-button` 控制图片预览与打印、下载按钮（4.21.9 及以上）。
- `v-model` 绑定当前显示项的 name；值改变时触发 `change` 事件（携带 `value`、`$event`）；实例方法 `prev()`、`next()` 手动切换上一张、下一张。

## 最小示例

```vue
<template>
  <div>
    <vxe-carousel>
      <vxe-carousel-item name="1" url="https://vxeui.com/resource/img/fj577.jpg"></vxe-carousel-item>
      <vxe-carousel-item name="2" url="https://vxeui.com/resource/img/fj581.jpeg"></vxe-carousel-item>
      <vxe-carousel-item name="3" url="https://vxeui.com/resource/img/fj573.jpeg"></vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**基础**：演示 `carousel` 的轮播图

```vue
<template>
  <div>
    <vxe-carousel>
      <vxe-carousel-item name="1" url="https://vxeui.com/resource/img/fj577.jpg"></vxe-carousel-item>
      <vxe-carousel-item name="2" url="https://vxeui.com/resource/img/fj581.jpeg"></vxe-carousel-item>
      <vxe-carousel-item name="3" url="https://vxeui.com/resource/img/fj573.jpeg"></vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>
```

### 2. 高度

**高度**：通过 `height` 设置高度

```vue
<template>
  <div>
    <vxe-carousel height="400">
      <vxe-carousel-item name="1" url="https://vxeui.com/resource/img/fj577.jpg"></vxe-carousel-item>
      <vxe-carousel-item name="2" url="https://vxeui.com/resource/img/fj581.jpeg"></vxe-carousel-item>
      <vxe-carousel-item name="3" url="https://vxeui.com/resource/img/fj573.jpeg"></vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>
```

### 3. 纵向排版

**纵向排版**：通过 `vertical` 设置纵向排版

```vue
<template>
  <div>
    <vxe-carousel height="400" auto-play vertical>
      <vxe-carousel-item name="1" url="https://vxeui.com/resource/img/fj577.jpg"></vxe-carousel-item>
      <vxe-carousel-item name="2" url="https://vxeui.com/resource/img/fj581.jpeg"></vxe-carousel-item>
      <vxe-carousel-item name="3" url="https://vxeui.com/resource/img/fj573.jpeg"></vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>
```

### 4. 配置式

**配置式**：可以通过 `options` 配置数据列表

```vue
<template>
  <div>
    <vxe-carousel :options="imgList" height="400" auto-play></vxe-carousel>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCarouselPropTypes } from 'vxe-pc-ui'

const imgList = ref<VxeCarouselPropTypes.Options>([
  { name: '1', url: 'https://vxeui.com/resource/img/fj577.jpg' },
  { name: '2', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
  { name: '3', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
])
</script>
```

**纵向排版**：通过 `vertical` 设置纵向排版

```vue
<template>
  <div>
    <vxe-carousel :options="imgList" height="400" auto-play vertical></vxe-carousel>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCarouselPropTypes } from 'vxe-pc-ui'

const imgList = ref<VxeCarouselPropTypes.Options>([
  { name: '1', url: 'https://vxeui.com/resource/img/fj577.jpg' },
  { name: '2', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
  { name: '3', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
])
</script>
```

### 5. 绑定值

**绑定值**：通过 v-model 绑定当前显示的图片，切换时同步更新绑定值

```vue
<template>
  <div>
    <vxe-carousel v-model="activeName" :options="imgList" height="400" auto-play></vxe-carousel>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCarouselPropTypes } from 'vxe-pc-ui'

const activeName = ref('2')

const imgList = ref<VxeCarouselPropTypes.Options>([
  { name: '1', url: 'https://vxeui.com/resource/img/fj577.jpg' },
  { name: '2', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
  { name: '3', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
])
</script>
```

**纵向排版**：通过 `vertical` 设置纵向排版

```vue
<template>
  <div>
    <vxe-carousel v-model="activeName" :options="imgList" height="400" auto-play vertical></vxe-carousel>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCarouselPropTypes } from 'vxe-pc-ui'

const activeName = ref('2')

const imgList = ref<VxeCarouselPropTypes.Options>([
  { name: '1', url: 'https://vxeui.com/resource/img/fj577.jpg' },
  { name: '2', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
  { name: '3', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
])
</script>
```

### 6. 预览图片

**预览图片**：可以通过 `show-preview` 启用点击图片预览功能

```vue
<template>
  <div>
    <vxe-carousel v-model="activeName" :options="imgList" height="400" auto-play show-preview></vxe-carousel>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCarouselPropTypes } from 'vxe-pc-ui'

const activeName = ref('2')

const imgList = ref<VxeCarouselPropTypes.Options>([
  { name: '1', url: 'https://vxeui.com/resource/img/fj577.jpg' },
  { name: '2', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
  { name: '3', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
])
</script>
```

**纵向排版**：通过 `vertical` 设置纵向排版

```vue
<template>
  <div>
    <vxe-carousel v-model="activeName" :options="imgList" height="400" auto-play vertical show-preview></vxe-carousel>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCarouselPropTypes } from 'vxe-pc-ui'

const activeName = ref('2')

const imgList = ref<VxeCarouselPropTypes.Options>([
  { name: '1', url: 'https://vxeui.com/resource/img/fj577.jpg' },
  { name: '2', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
  { name: '3', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
])
</script>
```

### 7. 自定义插槽模板

**自定义插槽模板**：通过默认插槽自定义轮播项内容，示例中使用 img 图片替换 url 属性的默认渲染

```vue
<template>
  <div>
    <vxe-carousel height="400">
      <vxe-carousel-item name="1">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj577.jpg">
      </vxe-carousel-item>
      <vxe-carousel-item name="2">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj581.jpeg">
      </vxe-carousel-item>
      <vxe-carousel-item name="3">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj573.jpeg">
      </vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>

<style lang="scss" scoped>
.carousel-img {
  width: 100%;
}
</style>
```

### 8. 自动切换

**自动切换**：通过 `auto-play` 开启自动播放，通过 `interval` 指定自动切换的时间间隔

```vue
<template>
  <div>
    <vxe-carousel height="400" auto-play :interval="5000">
      <vxe-carousel-item name="1" url="https://vxeui.com/resource/img/fj577.jpg"></vxe-carousel-item>
      <vxe-carousel-item name="2" url="https://vxeui.com/resource/img/fj581.jpeg"></vxe-carousel-item>
      <vxe-carousel-item name="3" url="https://vxeui.com/resource/img/fj573.jpeg"></vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>
```

**纵向排版**：通过 `vertical` 设置纵向排版

```vue
<template>
  <div>
    <vxe-carousel height="400" auto-play vertical :interval="8000">
      <vxe-carousel-item name="1" url="https://vxeui.com/resource/img/fj577.jpg"></vxe-carousel-item>
      <vxe-carousel-item name="2" url="https://vxeui.com/resource/img/fj581.jpeg"></vxe-carousel-item>
      <vxe-carousel-item name="3" url="https://vxeui.com/resource/img/fj573.jpeg"></vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>
```

### 9. 指示器

**指示器**：可以通过 `show-indicators` 来显示指示器

```vue
<template>
  <div>
    <vxe-carousel height="400" auto-play show-indicators>
      <vxe-carousel-item name="1">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj577.jpg">
      </vxe-carousel-item>
      <vxe-carousel-item name="2">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj581.jpeg">
      </vxe-carousel-item>
      <vxe-carousel-item name="3">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj573.jpeg">
      </vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>

<style lang="scss" scoped>
.carousel-img {
  width: 100%;
}
</style>
```

**纵向排版**：通过 `vertical` 设置纵向排版

```vue
<template>
  <div>
    <vxe-carousel height="400" auto-play show-indicators vertical>
      <vxe-carousel-item name="1">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj577.jpg">
      </vxe-carousel-item>
      <vxe-carousel-item name="2">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj581.jpeg">
      </vxe-carousel-item>
      <vxe-carousel-item name="3">
        <img class="carousel-img" src="https://vxeui.com/resource/img/fj573.jpeg">
      </vxe-carousel-item>
    </vxe-carousel>
  </div>
</template>

<style lang="scss" scoped>
.carousel-img {
  height: 100%;
}
</style>
```

## API

### vxe-carousel Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string \| number |  |  |  | v-model 绑定值 |  |
| options | any[] |  |  |  | 图片列表配置 |  |
| options[].name | string \| number |  |  |  | 用来标识这一项 |  |
| options[].url | string |  |  |  | 图片链接 |  |
| options[].className | string |  |  |  | 给图片附加 className |  |
| height | string \| number | 200 |  |  | 高度 |  |
| width | string \| number |  |  |  | 宽度 |  |
| show-indicators | boolean | false |  |  | 是否显示指示器 |  |
| auto-play | boolean | false |  |  | 是否自动切换 |  |
| vertical | boolean | false |  |  | 纵向滚动 |  |
| loop | boolean | true |  |  | 是否循环切换 |  |
| show-preview | boolean | true |  | 4.21.9 | 是否开启图片预览 |  |
| show-print-button | boolean | true |  | 4.21.9 | 是否显示打印按钮 |  |
| show-download-button | boolean | true |  | 4.21.9 | 是否显示下载按钮 |  |

### vxe-carousel Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 值改变时触发该事件 |

### vxe-carousel Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prev() |  |  |  | 4.1.2 | 手动切换上一张 |
| next() |  |  |  | 4.1.2 | 手动切换下一张 |

### vxe-carousel-item Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| name | string \| number |  |  |  | 唯一 name |  |
| url | string |  |  |  | 图片路径 |  |
| class-name | string |  |  |  | 自定义 class |  |

### vxe-carousel-item Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 自定义内容模板 |

## 已知差异

- 官方示例使用 `interval` 属性指定自动切换的时间间隔（`:interval="5000"`、`:interval="8000"`），API 表未列出该属性；库类型 `VxeCarouselPropTypes` 中存在 `interval?: number | string`，以示例为准。
