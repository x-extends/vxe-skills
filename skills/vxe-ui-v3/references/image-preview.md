---
name: vxe-image-preview
description: 基于 vxe-pc-ui 3.x（Vue 2）图片预览代码。当用户要求使用 vxe-image-preview 或 VxeUI.previewImage 打开图片预览时使用，支持 url-list 图片链接列表、url-field 链接取值字段、遮罩关闭（mask-closable、esc-closable）、打印/下载按钮（show-print-button、show-download-button）及 change/rotate 事件。不适用于图片缩略图的列表展示（使用 vxe-image-group）。
---

# vxe-image-preview 图片预览

用于打开图片预览浮层，支持多图切换、旋转、打印与下载。

命名约定与易混点：

- 通过 `VxeUI.previewImage(params)` 方法打开预览，`params` 的键用驼峰写法（如 `urlList`、`activeIndex`、`maskClosable`），对应组件的 kebab-case 属性。
- `urlList` 传入字符串数组或对象数组；对象数组默认按 `url` 字段取链接，可通过 `urlField` 自定义字段名（如 `src`）。
- `activeIndex` 指定初始显示的图片位置。
- `maskClosable` 控制点击遮罩是否关闭预览，`escClosable` 控制按 Esc 键是否关闭预览。
- `showPrintButton` 控制打印按钮显隐（默认显示），`showDownloadButton` 控制下载按钮显隐（默认隐藏）；下载需注意图片路径是否允许跨域。
- 预览内快捷键：↑/↓ 放大缩小、Shift + 方向键移动图片、←/→ 切换图片、Ctrl + P 打印、Ctrl + R 顺时针旋转、Ctrl + Shift + R 逆时针旋转、Esc 关闭。
- 事件：`change`（切换图片，参数 `url`、`activeIndex`）、`rotate`（旋转，参数 `url`、`rotateValue`），通过 `params.events` 传入。
- 官方示例通过 `VxeUI.previewImage` 方法打开预览，API 表无 Methods 章节，差异见文末说明。

## 最小示例

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clickEvent">点击预览图片</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'

export default {
  methods: {
    clickEvent () {
      VxeUI.previewImage({
        urlList: [
          'https://vxeui.com/resource/img/fj573.jpeg',
          'https://vxeui.com/resource/img/fj562.png',
          'https://vxeui.com/resource/img/fj187.jpg'
        ]
      })
    }
  }
}
</script>
```

## 关键用法模式

### 1. 基础

**基础**：通过 VxeUI.previewImage 打开图片预览，通过 `url-list` 传入字符串数组，activeIndex 指定初始位置（对应 `model-value`），切换和旋转会触发 `change` 与 `rotate` 事件

            | ArrowUp ↑ | 放大图片 |
            | Shift + ArrowUp ↑ | 向上移动图片 |
            | ArrowDown ↓ | 缩小图片 |
            | Shift + ArrowDown ↓ | 向下移动图片 |
            | ArrowLeft ← | 切换上一张图片 |
            | Shift + ArrowLeft ← | 向左移动图片 |
            | ArrowRight → | 切换下一张图片 |
            | Shift + ArrowRight → | 向右移动图片 |
            | Ctrl + P | 打印图片 |
            | Ctrl + R | 顺时针旋转图片 |
            | Ctrl + Shift + R | 逆时针旋转图片 |
            | Esc | 关闭图片预览 |
          

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clickEvent">点击预览图片</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    clickEvent() {
      VxeUI.previewImage({
        activeIndex: 1,
        urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg'],
        events: {
          change({ url }) {
            console.log(`切换事件 url=${url}`)
          },
          rotate({ url, rotateValue }) {
            console.log(`旋转事件 ${rotateValue}度 url=${url}`)
          }
        }
      })
    }
  }
}
</script>
```

**对象数组**：通过 `url-list` 传入对象数组格式，默认按 `url-field` 指定的字段取图片链接

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clickEvent">点击预览图片</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    clickEvent() {
      VxeUI.previewImage({
        activeIndex: 1,
        urlList: [{ url: 'https://vxeui.com/resource/img/fj573.jpeg' }, { url: 'https://vxeui.com/resource/img/fj562.png' }, { url: 'https://vxeui.com/resource/img/fj187.jpg' }],
        events: {
          change({ url }) {
            console.log(`切换事件 url=${url}`)
          },
          rotate({ url, rotateValue }) {
            console.log(`旋转事件 ${rotateValue}度 url=${url}`)
          }
        }
      })
    }
  }
}
</script>
```

**自定义字段名**：通过 `url-field` 自定义图片链接的字段名

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clickEvent">点击预览图片</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    clickEvent() {
      VxeUI.previewImage({
        activeIndex: 1,
        urlList: [{ src: 'https://vxeui.com/resource/img/fj573.jpeg' }, { src: 'https://vxeui.com/resource/img/fj562.png' }, { src: 'https://vxeui.com/resource/img/fj187.jpg' }],
        urlField: 'src'
      })
    }
  }
}
</script>
```

### 2. 工具栏

**隐藏打印按钮**：通过 `show-print-button` 控制打印按钮显隐，默认显示

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clickEvent">隐藏打印按钮的预览</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    clickEvent() {
      VxeUI.previewImage({
        activeIndex: 1,
        urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg'],
        showPrintButton: false
      })
    }
  }
}
</script>
```

**显示下载按钮**：通过 `show-download-button` 控制下载按钮显隐，默认隐藏

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clickEvent">显示下载按钮的预览</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    clickEvent() {
      VxeUI.previewImage({
        activeIndex: 1,
        urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg'],
        showDownloadButton: true
      })
    }
  }
}
</script>
```

### 3. 遮罩

**遮罩**：通过 `mask-closable` 控制点击遮罩是否关闭预览，默认为 true 点击遮罩会关闭；示例中设为 false，点击遮罩不会关闭

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clickEvent">点击遮罩不关闭的预览</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    clickEvent() {
      VxeUI.previewImage({
        activeIndex: 1,
        urlList: ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg'],
        maskClosable: false
      })
    }
  }
}
</script>
```

### 4. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-image-preview v-model="val1" permission-code="HomePage" title="有权限" :url-list="urlList" style="height: 300px"></vxe-image-preview>
    <vxe-image-preview v-model="val3" permission-code="UserDownloadPage" title="无权限显示" :url-list="urlList" style="height: 300px"></vxe-image-preview>
  </div>
</template>

<script>
export default {
  data() {
    const urlList = ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj187.jpg']
    return {
      val1: 0,
      val3: 0,
      urlList
    }
  }
}
</script>
```

## API

### vxe-image-preview Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | number |  |  |  | v-model 绑定值 |  |
| url-list | string[] |  |  |  | 链接列表 |  |
| url-field | string |  |  |  | 路径取值字段 |  |
| z-index | number |  |  | 3.9.21 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| mask-closable | boolean | 默认 false，继承 setConfig.imagePreview.maskClosable |  |  | 是否允许点击遮罩层关闭预览 |  |
| esc-closable | boolean | 默认 false，继承 setConfig.imagePreview.escClosable |  |  | 是否允许按 Esc 键关闭预览 |  |
| margin-size | number | 默认 16，继承 setConfig.imagePreview.marginSize |  |  | 用于设置图片可拖动界限范围 |  |
| show-print-button | boolean | 默认 true，继承 setConfig.imagePreview.showPrintButton |  |  | 显示打印按钮 |  |
| show-download-button | boolean | 默认 false，继承 setConfig.imagePreview.showDownloadButton |  |  | 显示下载按钮 |  |
| before-download-method | (params: { url, index }): boolean \| Promise<boolean> | 继承 setConfig.imagePreview.beforeDownloadMethod |  |  | 用于 download-method ，图片下载之前方法，该方法的返回值用来决定文件是否可以被下载 |  |
| download-method | (params: { url, index }): Promise<any> | 继承 setConfig.imagePreview.downloadMethod |  |  | 自定义图片下载，用于重写默认的下载方法 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-image-preview Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { url, activeIndex, $event } |  | 3.7.9 | 当有多种图片在切换图片时会触发该事件 |
| rotate |  | { url, rotateValue, $event } |  | 3.7.9 | 在图片旋转时会触发该事件 |

## 已知差异

- 官方示例通过 `VxeUI.previewImage(params)` 方法打开预览（参数为驼峰写法，对应组件的 kebab-case 属性，如 `urlList`、`activeIndex`、`urlField`、`maskClosable`、`showPrintButton`、`showDownloadButton`），API 表无 Methods 章节且未列出该方法，以示例为准。
- 官方示例通过 `previewImage` 的 `events` 参数传入 `change`、`rotate` 事件监听，API 表仅将其列为组件事件，以示例为准。
