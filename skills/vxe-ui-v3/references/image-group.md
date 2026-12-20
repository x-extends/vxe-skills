---
name: vxe-image-group
description: 基于 vxe-pc-ui 3.x（Vue 2）图片组代码。当用户要求使用 vxe-image-group 显示一组图片时使用，支持 url-list 图片链接列表、image-style 图片样式、图片预览（show-preview）、显示下载按钮（show-download-button）。不适用于单张图片显示（使用 vxe-image）。
---

# vxe-image-group 图片组

用于显示一组图片，点击后打开图片预览。

命名约定与易混点：

- `url-list` 传入图片链接列表，支持字符串数组或对象数组（对象默认按 `url` 字段取链接）。
- `image-style` 设置每张图片的样式（如 `width`、`height`）。
- `show-preview` 默认 `true`，点击图片后打开预览，设为 `false` 关闭。
- `show-download-button` 显示下载按钮，默认 `false`；启用下载需注意图片路径是否允许跨域请求，不支持则无法下载。
- 事件：`click`（单击，参数 `url`）、`change`（切换图片，参数 `url`、`activeIndex`）、`rotate`（旋转，参数 `url`、`rotateValue`）。
- 官方示例的 `url-list` 还支持对象数组（按 `url` 字段取链接），并使用 `show-print-button` 属性，API 表未覆盖，差异见文末说明。

## 最小示例

```vue
<template>
  <div>
    <vxe-image-group :url-list="urlList" :image-style="{width: 60, height: 60}"></vxe-image-group>
  </div>
</template>

<script>
export default {
  data () {
    return {
      urlList: [
        'https://vxeui.com/resource/img/fj573.jpeg',
        'https://vxeui.com/resource/img/fj562.png',
        'https://vxeui.com/resource/img/fj187.jpg'
      ]
    }
  }
}
</script>
```

## 关键用法模式

### 1. 设置宽高

**图片组**：用于显示一组图片

```vue
<template>
  <div>
    <vxe-image-group :url-list="urlList" :image-style="{ width: 60, height: 60 }"></vxe-image-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg']
    }
  }
}
</script>
```

**对象格式**：演示 `image-group` 的对象格式

```vue
<template>
  <div>
    <vxe-image-group :url-list="urlList" :image-style="{ width: 200, height: 200 }"></vxe-image-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      urlList: [{ url: 'https://vxeui.com/resource/img/fj573.jpeg' }, { url: 'https://vxeui.com/resource/img/fj562.png' }, { url: 'https://vxeui.com/resource/img/fj187.jpg' }]
    }
  }
}
</script>
```

### 2. 预览

**图片预览**：默认开启图片预览，通过设置 `show-preview` 关闭图片预览

```vue
<template>
  <div>
    <vxe-button @click="showPreview = !showPreview">切换预览 {{ showPreview }}</vxe-button>
    <vxe-image-group :url-list="urlList" :image-style="{ width: 100, height: 100 }" :show-preview="showPreview"></vxe-image-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPreview: true,
      urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg']
    }
  }
}
</script>
```

### 3. 打印按钮

**显示打印按钮**：默认显示打印按钮，通过设置 `show-preview` 和 `show-print-button` 关闭打印按钮

```vue
<template>
  <div>
    <vxe-image-group :url-list="urlList" :image-style="{ width: 100, height: 100 }" :show-print-button="false"></vxe-image-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg']
    }
  }
}
</script>
```

### 4. 下载按钮

**显示下载按钮**：通过设置 `show-preview` 和 `show-download-button` 显示下载按钮

**注意事项**：需要注意图片路径是否允许跨域请求，如果不支持则无法下载

```vue
<template>
  <div>
    <vxe-image-group :url-list="urlList" :image-style="{ width: 100, height: 100 }" show-download-button></vxe-image-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg']
    }
  }
}
</script>
```

## API

### vxe-image-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| url-list | string[] |  |  |  | 链接列表 |  |
| show-preview | boolean | 默认 true，继承 setConfig.imageGroup.showPreview |  |  | 点击图片后打开预览 |  |
| image-style | object | 继承 setConfig.imageGroup.imageStyle |  |  | 图片样式 |  |
| image-style.width | number \| string |  |  |  | 图片宽度 |  |
| image-style.height | number \| string |  |  |  | 图片高度 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| z-index | number |  |  | 3.9.21 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| show-download-button | boolean | 默认 false，继承 setConfig.imageGroup.showDownloadButton |  |  | 显示下载按钮 |  |

### vxe-image-group Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { url, $event } |  |  | 在单击图片时触发该事件 |
| change |  | { url, activeIndex, $event } |  | 3.7.9 | 当有多种图片在切换图片时会触发该事件 |
| rotate |  | { url, rotateValue, $event } |  | 3.7.9 | 在图片旋转是会触发该事件 |

## 已知差异

- 官方示例的 `url-list` 也可传入对象数组（默认按 `url` 字段取图片链接），API Props 表类型仅列出 `string[]`，以示例为准。
- 官方示例使用 `show-print-button` 属性（默认显示打印按钮，设置为 `false` 隐藏），API Props 表未列出该属性，以示例为准。
