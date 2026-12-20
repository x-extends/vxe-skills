---
name: vxe-upload
description: 基于 vxe-pc-ui 的 Vue 3 上传代码。当用户要求使用 vxe-upload 选择并上传文件时使用，支持文件/图片两种模式（mode）、多选（multiple）、单选（single-mode）、自定义上传方法（upload-method）、数量与大小限制（limit-count/limit-size）、拖拽与粘贴上传、手动提交（auto-submit）及上传进度。不适用于单纯的图片预览（使用 vxe-image）。
---

# vxe-upload 上传

用于选择文件并上传，支持文件列表与图片缩略图两种形态。

命名约定与易混点：

- 通过 `v-model` 绑定文件列表（数组，项含 `name`/`url`；单选模式 `single-mode` 时为单个对象）。
- `mode="image"` 切换为图片上传模式，配合 `image-config` 配置图片宽高与圆形（`circle`）；API Props 表未列出 `mode`，差异见文末说明。
- `upload-method` 自定义上传逻辑（参数含 `file`、`updateProgress`，返回 Promise）；`multiple` 开启多选（默认 `false`），`show-progress` 显示进度（默认 `false`）。
- `limit-count`/`limit-size` 限制数量与大小（MB），`show-tip` 显示提示文字（默认 `false`）。
- `single-mode` 单选模式，新文件替换原文件；`auto-submit` 自动上传（默认 `true`），设为 `false` 时用实例方法 `submit()` 手动触发。
- `drag-to-upload` 开启拖拽上传，`paste-to-upload` 开启粘贴上传。
- 实例方法：`choose()` 打开文件选择框、`clear()` 清空列表、`getPendingFiles()` 获取未上传文件列表。
- 上传用 `vxe-upload`，图片预览用 `vxe-image`，二者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <vxe-upload v-model="fileList"></vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const fileList = ref([
  { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }
])
</script>
```

## 关键用法模式

### 1. 基础用法

通过 `v-model` 绑定文件列表；用 `#default` 插槽自定义上传按钮：

```vue
<template>
  <div>
    <vxe-upload v-model="fileList1"></vxe-upload>
    <vxe-upload v-model="fileList2">
      <template #default>
        <vxe-button>自定义插槽的按钮</vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const fileList1 = ref([
  { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }
])
const fileList2 = ref([
  { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
])
</script>
```

### 2. 图片上传

通过 `mode="image"` 切换为图片上传，`image-config` 配置图片宽高与圆形（`circle`）：

```vue
<template>
  <div>
    <vxe-upload v-model="imgList1" mode="image" :image-config="{ width: 200, height: 200 }"></vxe-upload>
    <vxe-upload v-model="imgList2" mode="image" :show-button-text="false" :image-config="{ width: 60, height: 60, circle: true }"></vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const imgList1 = ref([
  { name: 'avatar1.jpg', url: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' }
])
const imgList2 = ref([])
</script>
```

### 3. 自定义上传方法

通过 `upload-method` 自定义上传逻辑（参数含 `file`、`updateProgress`，返回 Promise），`multiple` 开启多选，`show-progress` 显示进度：

```vue
<template>
  <div>
    <vxe-upload
      v-model="fileList"
      multiple
      show-progress
      :upload-method="uploadMethod"
    ></vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUploadPropTypes } from 'vxe-pc-ui'

const fileList = ref([])

const uploadMethod: VxeUploadPropTypes.UploadMethod = ({ file, updateProgress }) => {
  const formData = new FormData()
  formData.append('file', file)
  // 示例：替换为真实上传接口地址
  return fetch('/publicapi/api/pub/upload/single', {
    method: 'POST',
    body: formData
  }).then(res => res.json())
}
</script>
```

### 4. 限制数量与大小

通过 `limit-count` 限制数量、`limit-size` 限制大小（MB），`show-tip` 显示提示文字：

```vue
<template>
  <div>
    <vxe-upload
      v-model="fileList"
      multiple
      :limit-count="6"
      :limit-size="50"
      show-progress
      show-tip
      :upload-method="uploadMethod"
    ></vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUploadPropTypes } from 'vxe-pc-ui'

const fileList = ref([])

const uploadMethod: VxeUploadPropTypes.UploadMethod = ({ file }) => {
  const formData = new FormData()
  formData.append('file', file)
  return fetch('/publicapi/api/pub/upload/single', {
    method: 'POST',
    body: formData
  }).then(res => res.json())
}
</script>
```

### 5. 单选模式

通过 `single-mode` 开启单选模式，新选择的文件替换原文件（`v-model` 为单个对象）：

```vue
<template>
  <div>
    <vxe-upload v-model="selectFile" single-mode show-progress :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUploadPropTypes } from 'vxe-pc-ui'

const selectFile = ref({
  name: 'fj577.jpg',
  url: 'https://vxeui.com/resource/img/fj577.jpg'
})

const uploadMethod: VxeUploadPropTypes.UploadMethod = ({ file }) => {
  const formData = new FormData()
  formData.append('file', file)
  return fetch('/publicapi/api/pub/upload/single', {
    method: 'POST',
    body: formData
  }).then(res => res.json())
}
</script>
```

### 6. 手动上传

通过 `:auto-submit="false"` 关闭自动上传，用实例方法 `submit()` 手动触发、`getPendingFiles()` 获取未上传列表：

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">点击手动上传</vxe-button>
    <vxe-upload
      ref="refUpload"
      v-model="fileList"
      multiple
      show-progress
      :auto-submit="false"
      :limit-count="9"
      :upload-method="uploadMethod"
    ></vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUploadPropTypes, VxeUploadInstance } from 'vxe-pc-ui'

const refUpload = ref<VxeUploadInstance>()

const fileList = ref([])

const uploadMethod: VxeUploadPropTypes.UploadMethod = ({ file }) => {
  const formData = new FormData()
  formData.append('file', file)
  return fetch('/publicapi/api/pub/upload/single', {
    method: 'POST',
    body: formData
  }).then(res => res.json())
}

const submitEvent = () => {
  const $upload = refUpload.value
  if ($upload) {
    $upload.submit()
  }
}
</script>
```

### 7. 拖拽上传

通过 `drag-to-upload` 开启拖拽上传，可拖拽文件到组件区域：

```vue
<template>
  <div>
    <vxe-upload
      v-model="fileList"
      multiple
      drag-to-upload
      :upload-method="uploadMethod"
    ></vxe-upload>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUploadPropTypes } from 'vxe-pc-ui'

const fileList = ref([
  { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
])

const uploadMethod: VxeUploadPropTypes.UploadMethod = ({ file }) => {
  const formData = new FormData()
  formData.append('file', file)
  return fetch('/publicapi/api/pub/upload/single', {
    method: 'POST',
    body: formData
  }).then(res => res.json())
}
</script>
```

## API

### vxe-upload Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any[] |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.0.78 | 尺寸 |
| key-field | string | 默认 _X_KEY，继承 setConfig.upload.keyField |  | 4.1.15 | 主键字段名 |
| show-list | boolean | true |  | 4.0.24 | 显示已上传的文件列表 |
| readonly | boolean | false |  |  | 是否只读 |
| disabled | boolean | false |  |  | 是否禁用 |
| drag-placeholder | string |  |  | 3.10.31 | 自定义拖拽时显示的提示语 |
| drag-to-upload | boolean | true，继承 setConfig.upload.dragToUpload |  | 4.3.1 | 启用拖拽上传功能 |
| paste-to-upload | boolean | true，继承 setConfig.upload.pasteToUpload |  | 4.3.1 | 启用粘贴上传功能 |
| image-types | string[] | ['jpg', 'jpeg', 'png', 'gif'] |  |  | 用于 mode=image，指定图片的类型列表 |
| image-style | object |  |  | 4.0.78 | 已废弃，请使用 image-config |
| image-style.width | number, string |  |  |  | 图片宽度 |
| image-style.height | number, string |  |  |  | 图片高度 |
| image-config | object |  |  | 4.3.32 | 只对 mode=image 有效，图片配置项 |
| image-config.circle | boolean | false |  |  | 是否显示圆角图片 |
| image-config.width | number, string |  |  |  | 图片宽度 |
| image-config.height | number, string |  |  |  | 图片高度 |
| preview-image-config | object |  |  | 4.12.36 | 预览图片配置项 |
| preview-image-config.zIndex | number |  |  | 4.9.21 |  |
| preview-image-config.maskClosable | boolean | 默认 false，继承 setConfig.imagePreview.maskClosable |  |  |  |
| preview-image-config.escClosable | boolean | 默认 false，继承 setConfig.imagePreview.escClosable |  |  |  |
| preview-image-config.marginSize | number | 默认 16，继承 setConfig.imagePreview.marginSize |  |  |  |
| preview-image-config.showPrintButton | boolean | 默认 true，继承 setConfig.imagePreview.showPrintButton |  |  |  |
| preview-image-config.showDownloadButton | boolean | 默认 false，继承 setConfig.imagePreview.showDownloadButton |  |  |  |
| preview-image-config.beforeDownloadMethod | (params: { url, index }): boolean \| Promise<boolean> | 继承 setConfig.imagePreview.beforeDownloadMethod |  | 4.1.9 |  |
| preview-image-config.downloadMethod | (params: { url, index }): Promise<any> | 继承 setConfig.imagePreview.downloadMethod |  | 4.1.0 |  |
| preview-image-config.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| more-config | VxeUploadPropTypes.MoreConfig |  |  | 4.1.0 | 显示更多的配置项，当文件超过指定数量时，自动收起，显示更多按钮，点击后可以显示全部 |
| more-config.maxCount | number |  |  |  | 最大显示数量 |
| more-config.showMoreButton | boolean | true |  |  | 是否显示更多按钮 |
| more-config.moreButtonText | string |  |  | 4.12.15 | 自动显示“更多”，“文件”，“图片” |
| more-config.layout | string |  | vertical,horizontal |  | 排版方式，支持横向和纵向 |
| file-types | string[] |  |  |  | 用于 mode=all，指定文件的类型列表 |
| multiple | boolean | false |  |  | 是否多选 |
| single-mode | boolean | false |  | 4.0.78 | 用于 multiple=false，设置为单一模式后，绑定值由原先对象数组转为单个对象 |
| url-mode | boolean | false |  | 4.0.78 | 设置绑定值为字符串模式，直接将值由原先对象数组转为字符数组 |
| limit-size | number |  |  |  | 限制上传文件大小 |
| show-limit-size | boolean | true |  | 4.5.24 | 是否显示超出文件大小提示语 |
| limit-size-text | string \| ({ maxSize }) => string) |  |  | 4.5.24 | 自定义超出文件大小时的提示语 |
| limit-count | number |  |  |  | 限制上传文件数量 |
| show-limit-count | boolean | true |  | 4.5.24 | 是否显示超出文件数量提示语 |
| limit-count-text | string \| ({ maxCount }) => string) |  |  | 4.5.24 | 自定义超出文件数量时的提示语 |
| name-field | string |  |  |  | 文件字段名 |
| type-field | string |  |  |  | 类型的字段名 |
| url-field | string |  |  |  | 路径的字段名 |
| size-field | string |  |  |  | 大小的字段名 |
| show-error-status | boolean | false |  |  | 显示上传错误状态，当上传失败时，会显示重新上传按钮 |
| auto-hidden-button | boolean | false |  |  | 当上传数量超过指定数量时，是否自动隐藏上传按钮 |
| show-upload-button | boolean | true |  |  | 显示上传按钮 |
| button-text | string \| ({}) => string) | 点击或拖拽上传 |  |  | 自定义上传按钮文字 |
| button-icon | string |  |  | 4.0.78 | 自定义上传按钮图标 |
| show-button-text | boolean | true |  | 4.0.78 | 显示上传按钮的文字 |
| show-button-icon | boolean | true |  | 4.0.78 | 显示上传按钮的图标 |
| show-remove-button | boolean | true |  | 4.0.78 | 显示删除按钮 |
| show-download-button | boolean | false |  | 4.1.0 | 显示下载按钮 |
| show-preview | boolean | true |  | 4.1.0 | 是否允许预览 |
| show-progress | boolean | false |  | 4.1.0 | 是否显示上传进度，配合 upload-method 中调用更新进度值来实现 |
| progress-text | string \| ({}) => string) | 上传中 {percent}% |  | 4.1.14 | 上传进度中显示的内容 |
| show-tip | boolean | false |  | 4.5.14 | 是否显示上传按钮提示语 |
| tip-text | string \| ({}) => string) |  |  | 4.0.3 | 自定义上传按钮提示语 |
| auto-submit | boolean | true |  | 4.6.47 | 是否自动上传，关闭后可以配合 submit 方法实现手动上传 |
| max-simultaneous-uploads | number | 5 |  | 4.6.47 | 用于 multiple，最大同时上传数量 |
| before-select-method | (params: { file }): boolean> |  |  | 4.12.23 | 选择文件之前的方法，该方法的返回值用来决定文件是否可以被添加到文件列表 |
| upload-method | (params: { file, option, updateProgress }): Promise<any> |  |  |  | 文件上传方法 |
| before-remove-method | (params: { file, option }): boolean \| Promise<boolean> |  |  | 4.1.9 | 用于 remove-method ，文件删除之前方法，该方法的返回值用来决定文件是否可以被删除 |
| remove-method | (params: { file, option }): Promise<any> |  |  |  | 文件删除方法 |
| before-download-method | (params: { file, option }): boolean \| Promise<boolean> |  |  | 4.1.9 | 用于 download-method ，文件下载之前方法，该方法的返回值用来决定文件是否可以被下载 |
| download-method | (params: { file, option }): Promise<any> |  |  | 4.1.0 | 自定义文件下载，用于重写默认的下载方法 |
| preview-method | (params: { file, option }): Promise<any> |  |  |  | 自定义文件预览，用于重写默认的预览方法 |
| get-url-method | (params: { option }): string |  |  |  | 自定义获取文件路径的方法，默认取值 url-field 字段名 |
| get-thumbnail-url-method | (params: { option }): string |  |  | 4.0.83 | 用于 mode=image，自定义获取图片缩略图路径的方法，默认取值 url-field 字段名 |

### vxe-upload Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { isMoreView, options } |  |  | 自定义上传按钮模板 |
| tip |  | { isMoreView, options } |  | 4.0.3 | 自定义上传按钮提示语模板 |
| corner |  | { option, options, isMoreView, readonly } |  | 4.1.3 | 自定义额外的操作按钮模板 |
| action |  | { option, options, isMoreView, readonly } |  | 4.10.25 | 自定义操作按钮模板 |
| name |  | { option, options, isMoreView } |  | 4.10.24 | 自定义文件名称模板 |
| option |  | { option, options, isMoreView } |  | 4.10.24 | 自定义文件项模板 |
| more-button |  | { options } |  | 4.10.24 | 自定义更多按钮模板 |
| more-content |  | { options } |  | 4.10.24 | 自动更多弹窗模版 |

### vxe-upload Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  | 4.15.20 | 在值发生改变时触发该事件 |
| add |  | { option, $event } |  |  | 当点击上传按钮，文件被添加到列表时会触发该事件 |
| remove |  | { option, $event } |  |  | 当点击删除，按钮文件从列表删除时会触发该事件 |
| remove-fail |  | { option, $event } |  | 4.1.9 | 用于 before-remove-method ，当阻止删除时会触发该事件 |
| upload-queue-start |  | { files, $event } |  | 4.15.3 | 当选择附件后，队列的附件上传开始时会触发该事件 |
| upload-queue-end |  | { value, files, results, options, $event } |  | 4.15.3 | 当选择附件后，队列的附件上传结束时（不区分成功或失败）会触发该事件 |
| upload-start |  | { option, $event } |  | 4.15.3 | 当 upload-method 方法上传单个文件开始时会触发该事件 |
| upload-success |  | { option, data, $event } |  |  | 当 upload-method 方法上传单个文件成功时会触发该事件 |
| upload-error |  | { option, data, $event } |  |  | 当 upload-method 方法上传单个文件失败时会触发该事件 |
| upload-end |  | { option, result, $event } |  | 4.15.3 | 当 upload-method 方法上传单个文件结束时（不区分成功或失败）会触发该事件 |
| download |  | { option, $event } |  |  | 当文件被点击下载时会触发该事件 |
| download-fail |  | { option, $event } |  | 4.1.9 | 用于 before-download-method ，当阻止下载时会触发该事件 |
| sort-dragend |  | { option, $event } |  | 4.10.0 | 当对文件进行排序结束时会触发该事件 |
| more-visible |  | { visible, $event } |  | 4.10.24 | 当点击打开更多弹窗或关闭弹窗时会触发该事件 |

### vxe-upload Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| choose() | Promise<{ status, files, file }> |  |  | 4.1.12 | 手动调用选择文件 |
| getPendingFiles() | File[] |  |  | 4.13.6 | 获取未上传的文件对象 |
| clear() | Promise<{ url, status }[]> |  |  | 4.14.28 | 清空所有文件 |
| clearByEvent(event) | Promise<{ url, status }[]> | event: Event |  | 4.14.28 |  |
| submit(isFull) | Promise<any> | isFull?: boolean |  | 4.6.47 |  |
| getMoreVisible() | boolean |  |  | 4.10.24 | 获取更多弹窗的可视状态 |
| openMore() | Promise |  |  | 4.10.24 | 打开更多弹窗 |
| openMoreByEvent(event) | Promise | event: Event |  | 4.10.24 |  |
| closeMore() | Promise |  |  | 4.10.24 | 关闭更多弹窗 |
| remove(urlOrItem) | Promise<{ url, status }[]> | urlOrItem: string \| VxeUploadDefines.FileObjItem \| string[] \| VxeUploadDefines.FileObjItem[] |  | 4.14.28 |  |
| removeByEvent(event, urlOrItem) | Promise<{ url, status }[]> | event: Event, urlOrItem: string \| VxeUploadDefines.FileObjItem \| string[] \| VxeUploadDefines.FileObjItem[] |  | 4.14.28 |  |

## 已知差异

- 官方示例使用 `mode` 属性切换文件/图片上传模式（见 upload/image 示例，`mode="image"` 为图片模式），API Props 表未列出该属性；库类型 `VxeUploadPropTypes` 中存在 `mode?: VxeUploadPropTypes.Mode`（`Mode = null | '' | 'all' | 'image'`），以示例为准。
