---
name: vxe-upload
description: 基于 vxe-pc-ui 的 Vue 2 上传代码。当用户要求使用 vxe-upload 选择并上传文件时使用，支持文件/图片两种模式（mode）、多选（multiple）、单选（single-mode）、自定义上传方法（upload-method）、数量与大小限制（limit-count/limit-size）、拖拽与粘贴上传、手动提交（auto-submit）及上传进度。不适用于单纯的图片预览（使用 vxe-image）。
---

# vxe-upload 上传

用于选择文件并上传，支持文件列表与图片缩略图两种形态。

命名约定与易混点：

- 通过 `v-model` 绑定文件列表（数组，项含 `name`/`url`；单选模式 `single-mode` 时为单个对象）。
- `mode="image"` 切换为图片上传模式，配合 `image-config` 配置图片宽高与圆形（`circle`）；API Props 表未列出 `mode`，差异见文末说明。
- `upload-method` 自定义上传逻辑（参数含 `file`、`updateProgress`，返回 Promise）；`multiple` 开启多选（默认 `false`），`show-progress` 显示进度（默认 `false`）。
- `limit-count`/`limit-size` 限制数量与大小（单位 M），`show-tip` 显示提示文字（默认 `false`）。
- `single-mode` 单选模式，新文件替换原文件；`auto-submit` 自动上传（默认 `true`），设为 `false` 时用实例方法 `submit()` 手动触发。
- `drag-to-upload` 开启拖拽上传，`paste-to-upload` 开启粘贴上传。
- 实例方法：`choose()` 打开文件选择框、`clear()` 清空列表、`getPendingFiles()` 获取未上传文件列表、`remove(urlOrItem)` 删除指定文件。
- 全局函数：`VxeUI.readFile({})` 读取本地文件，`VxeUI.saveFile({})` 保存文件到本地。
- `url-args`（URL 模式自动拼接参数）、`drag-sort`（拖拽调整顺序）、`show-submit-button`（显示提交按钮）在示例中使用但 API Props 表未列出，差异见文末说明。
- 上传用 `vxe-upload`，图片预览用 `vxe-image`，二者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="fileList1"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="fileList2">
        <template #default>
          <vxe-button>自定义插槽的按钮</vxe-button>
        </template>
      </vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data () {
    const fileList1 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }
    ]

    const fileList2 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }
    ]
    return {
      fileList1,
      fileList2
    }
  }
}
</script>
```

## 关键用法模式

### 1. 全局调用

#### 读取文件

**读取本地文件**：演示 `upload` 的读取本地文件

**调用读取文件**：调用读取文件：VxeUI.readFile({ multiple?: boolean types?: string[] })

```vue
<template>
  <div>
    <p>
      <vxe-button @click="readFile1Event">读取文件</vxe-button>
    </p>
    <p>
      <vxe-button @click="readFile21Event">读取多文件</vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    readFile1Event() {
      VxeUI.readFile().then(({ file }) => {
        console.log(file)
      })
    },
    readFile21Event() {
      VxeUI.readFile({
        multiple: true
      }).then(({ files }) => {
        console.log(files)
      })
    }
  }
}
</script>
```

#### 下载文件

**下载文件**：演示 `upload` 的下载文件

**调用下载文件**：调用下载文件：VxeUI.saveFile({ filename: string type?: string content: string | blob })

```vue
<template>
  <div>
    <p>
      <vxe-button @click="saveFile1Event">保存并下载</vxe-button>
      <vxe-button @click="saveFile2Event">下载文件流</vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    saveFile1Event() {
      VxeUI.saveFile({
        filename: '文件名',
        type: 'html',
        content: '<div style="color:red;">内容</div>'
      })
    },
    saveFile2Event() {
      fetch('https://vxeui.com/resource/avatarImg/avatar1.jpeg')
        .then((response) => response.blob())
        .then((blob) => {
          VxeUI.saveFile({
            filename: 'avatar1.jpeg',
            content: blob
          })
        })
    }
  }
}
</script>
```

### 2. 文件上传

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

**全局函数对象**：全局函数对象： 读取本地文件：VxeUI.readFile({}) 保存文件到本地：VxeUI.saveFile({})

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="fileList1" size="xlarge"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="fileList2" size="large"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="fileList3"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="fileList4" size="medium"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="fileList5" size="small"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="fileList6" size="mini"></vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const fileList1 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const fileList2 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const fileList3 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const fileList4 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const fileList5 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const fileList6 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      fileList1,
      fileList2,
      fileList3,
      fileList4,
      fileList5,
      fileList6
    }
  }
}
</script>
```

#### 单选模式

**文件上传**：默认单选模式下，新选择的文件将会替换旧的文件。

**注意事项**：建议将上传方法配置成全局的，这样就可以实现全配置化

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="fileList1"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="fileList2">
        <template #default>
          <vxe-button>自定义插槽的按钮</vxe-button>
        </template>
      </vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const fileList1 = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    const fileList2 = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList1,
      fileList2
    }
  }
}
</script>
```

#### 只读状态

**只读状态**：通过 readonly 设置为只读状态，不显示操作按钮

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" readonly></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      fileList
    }
  }
}
</script>
```

#### 禁用状态

**禁用状态**：通过 `disabled` 设置为禁用状态，会显示新增按钮并且为禁用状态

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" disabled></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      fileList
    }
  }
}
</script>
```

#### 自定义预览

**自定义预览**：默认可以通过参数 `show-preview` 启用或关闭预览，也可以通过 `preview-method` 来自定义预览

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" :preview-method="previewMethod"></vxe-upload>

    <vxe-modal v-model="showPopup" title="预览" width="400" height="440" resize>
      <template #default>
        <img v-if="selectImg" :src="selectImg" style="width: 100%; height: 100%" />
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'avatar1.jpg', url: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' }]
    const showPopup = false
    const selectImg = ''
    return {
      fileList,
      showPopup,
      selectImg
    }
  },
  methods: {
    previewMethod({ option }) {
      return new Promise((resolve) => {
        this.showPopup = true
        this.selectImg = option.url
        resolve()
      })
    }
  }
}
</script>
```

#### 上传方法

**上传方法**：演示 `upload` 的上传方法

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file }) => {
      // 模拟后台接口
      return new Promise((resolve) => {
        setTimeout(() => {
          // 接收 { url: '' }
          resolve({
            name: file.name,
            url: `${file.name}`
          })
        }, 500)
      })
    }
    return {
      fileList,
      uploadMethod
    }
  }
}
</script>
```

#### 阻止上传

**阻止上传**：通过 `before-select-method` 设置选择前方法

```vue
<template>
  <div>
    <vxe-upload show-progress multiple v-model="fileList" :limit-count="6" :limit-size="5" :upload-method="uploadMethod" :before-select-method="beforeSelectMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    const beforeSelectMethod = ({ file }) => {
      if (!file.name) {
        VxeUI.modal.message({
          content: '文件名为空',
          status: 'error'
        })
        return false
      }
      if (!/png|jpg|jpeg/.test(file.name)) {
        VxeUI.modal.message({
          content: '仅支持 png,jpeg 格式',
          status: 'error'
        })
        return false
      }
      return true
    }
    return {
      fileList,
      uploadMethod,
      beforeSelectMethod
    }
  }
}
</script>
```

#### 下载文件

**显示下载按钮**：通过 `show-download-button` 设置显示下载按钮，配合 `download-method` 来自定义实现下载方法

```vue
<template>
  <div>
    <vxe-upload show-download-button readonly v-model="fileList" :download-method="downloadMethod"> </vxe-upload>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const downloadMethod = async ({ option }) => {
      try {
        const blob = await fetch(option.url).then((response) => response.blob())
        await VxeUI.saveFile({
          filename: option.name,
          content: blob
        })
        VxeUI.modal.message({
          content: '下载成功',
          status: 'success'
        })
      } catch (e) {
        VxeUI.modal.message({
          content: '下载失败',
          status: 'error'
        })
        console.error(e)
      }
    }
    return {
      fileList,
      downloadMethod
    }
  }
}
</script>
```

#### 阻止下载

**阻止下载**：通过 `before-download-method` 设置下载前方法

```vue
<template>
  <div>
    <vxe-upload show-download-button readonly v-model="fileList" :download-method="downloadMethod" :before-download-method="beforeDownloadMethod"> </vxe-upload>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const downloadMethod = async ({ option }) => {
      try {
        const blob = await fetch(option.url).then((response) => response.blob())
        await VxeUI.saveFile({
          filename: option.name,
          content: blob
        })
        VxeUI.modal.message({
          content: '下载成功',
          status: 'success'
        })
      } catch (e) {
        VxeUI.modal.message({
          content: '下载失败',
          status: 'error'
        })
        console.error(e)
      }
    }
    const beforeDownloadMethod = ({ option }) => {
      if (option.type === 'jpeg') {
        VxeUI.modal.message({
          content: '不支持下载',
          status: 'error'
        })
        return false
      }
      return true
    }
    return {
      fileList,
      downloadMethod,
      beforeDownloadMethod
    }
  }
}
</script>
```

#### 多选模式

**允许上传多个文件**：通过 `multiple` 开启多选模式

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList
    }
  }
}
</script>
```

#### 文件夹上传

**允许上传文件夹**：通过 `directory` 开启文件夹上传，需配合 `multiple` 使用；开启后选择框改为选择文件夹，拖拽文件夹会递归读取内部文件

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple directory></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList
    }
  }
}
</script>
```

#### 显示列表

**显示列表**：通过 `show-list` 设置是否显示列表

```vue
<template>
  <div>
    <vxe-switch v-model="showList"></vxe-switch>

    <vxe-upload v-model="fileList" :show-list="showList" multiple></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const showList = true
    return {
      fileList,
      showList
    }
  }
}
</script>
```

#### 提示

**自定义提示语**：通过自定义插槽实现提示语，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-switch v-model="showTip" status="primary"></vxe-switch>

    <vxe-upload v-model="fileList" multiple tip-text="自定义提示语" :show-tip="showTip"></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const showTip = false
    const fileList = [
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj187.jpg', url: 'https://vxeui.com/resource/img/fj187.jpg' }
    ]
    return {
      showTip,
      fileList
    }
  }
}
</script>
```

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple show-tip>
      <template #tip>
        <span>自定义插槽提示语</span>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj187.jpg', url: 'https://vxeui.com/resource/img/fj187.jpg' }
    ]
    return {
      fileList
    }
  }
}
</script>
```

#### 拖拽上传

**拖拽上传**：通过参数 `drag-to-upload` 开启拖拽上传功能

```vue
<template>
  <div>
    <span>是否启用：</span>
    <vxe-switch v-model="dragToUpload"></vxe-switch>
    <vxe-upload multiple v-model="fileList" :drag-to-upload="dragToUpload" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = [{ name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }]
    const dragToUpload = true
    return {
      fileList,
      dragToUpload
    }
  },
  methods: {
    uploadMethod({ file }) {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
  }
}
</script>
```

#### 粘贴上传

**粘贴上传**：通过参数 `paste-to-upload` 开启粘贴上传功能

```vue
<template>
  <div>
    <span>是否启用：</span>
    <vxe-switch v-model="pasteToUpload"></vxe-switch>
    <vxe-upload multiple v-model="fileList" :paste-to-upload="pasteToUpload" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = [{ name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }]
    const pasteToUpload = true
    return {
      fileList,
      pasteToUpload
    }
  },
  methods: {
    uploadMethod({ file }) {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
  }
}
</script>
```

**显示更多**：通过 `paste-to-upload` 设置粘贴上传

```vue
<template>
  <div>
    <vxe-upload multiple paste-to-upload v-model="fileList" :more-config="moreConfig" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = [
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }
    ]
    const moreConfig = {
      maxCount: 1
    }
    return {
      fileList,
      moreConfig
    }
  },
  methods: {
    uploadMethod({ file }) {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
  }
}
</script>
```

#### 上传进度

**显示上传进度**：演示 `upload` 的显示上传进度

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple show-progress :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      fileList,
      uploadMethod
    }
  }
}
</script>
```

#### 唯一值模式

**唯一值模式**：默认情况下绑定的值是数组，可以通过设置 single-mode 设置唯一值模式

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="selectFile" single-mode show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const selectFile = {
      name: 'fj577.jpg',
      url: 'https://vxeui.com/resource/img/fj577.jpg'
    }
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      selectFile,
      uploadMethod
    }
  }
}
</script>
```

**自动隐藏按钮**：通过 `single-mode` 设置自动隐藏按钮

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="selectFile" single-mode auto-hidden-button show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const selectFile = {
      name: 'fj577.jpg',
      url: 'https://vxeui.com/resource/img/fj577.jpg'
    }
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      selectFile,
      uploadMethod
    }
  }
}
</script>
```

#### URL 模式

**URL模式**：默认情况下绑定的值是对象数组，可以通过设置 `url-mode` 设置 URL 模式

**注意事项**：URL 模式的 name 是以路径末端或者参数形式读取的，可以通过参数参数 `url-args` 设置自动拼接

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="fileList1" url-mode url-args show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList1 = ['https://vxeui.com/resource/img/fj577.jpg']
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: 'https://xxx' } 当设置 url-args 后会自动拼接 https://xxx?name=ooo ，也可以自行拼接
        return {
          ...res.data
        }
      })
    }
    return {
      fileList1,
      uploadMethod
    }
  }
}
</script>
```

**多选模式**：通过 `url-mode` 设置地址模式

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="fileList1" url-mode multiple show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList1 = ['https://vxeui.com/resource/img/fj577.jpg?name=图片1.jpg']
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      fileList1,
      uploadMethod
    }
  }
}
</script>
```

**唯一值模式**：通过 `url-mode` 设置地址模式

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="fileList1" url-mode single-mode show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList1 = 'https://vxeui.com/resource/img/fj577.jpg?name=图片1.jpg'
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      fileList1,
      uploadMethod
    }
  }
}
</script>
```

#### 指定文件类型

**自定义文件格式**：通过自定义插槽实现文件格式，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple :file-types="['pdf', 'xlsx']" :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      fileList,
      uploadMethod
    }
  }
}
</script>
```

#### 限制上传数量

**限制文件数量**：支持限制上传文件的最大数量

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple :limit-count="6" show-progress :upload-method="uploadMethod" show-tip></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      fileList,
      uploadMethod
    }
  }
}
</script>
```

#### 限制附件大小

**限制文件大小**：支持限制上传文件的大小，单位是 M

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple :limit-count="6" :limit-size="5" show-progress :upload-method="uploadMethod" show-tip></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      fileList,
      uploadMethod
    }
  }
}
</script>
```

#### 删除文件

**删除附件**：当文件上传到服务器时，在前端点击删除除了本地删除之外，服务端也需要一起删除，这时候可以用 `remove-method` 自定义删除方法来处理

```vue
<template>
  <div>
    <vxe-upload show-progress multiple v-model="fileList" :limit-count="6" :limit-size="5" :upload-method="uploadMethod" :remove-method="removeMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
    ]
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    const removeMethod = async ({ option }) => {
      if (option.id) {
        // 本地删除的同时，服务端也一起删除
        await axios.delete(`/publicapi/api/pub/delete/${option.id}`)
      }
    }
    return {
      fileList,
      uploadMethod,
      removeMethod
    }
  }
}
</script>
```

#### 阻止删除

**阻止删除**：通过 `before-remove-method` 设置移除前方法

```vue
<template>
  <div>
    <vxe-upload show-progress multiple v-model="fileList" :limit-count="6" :limit-size="5" :upload-method="uploadMethod" :remove-method="removeMethod" :before-remove-method="beforeRemoveMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    const removeMethod = async ({ option }) => {
      if (option.id) {
        // 本地删除的同时，服务端也一起删除
        await axios.delete(`/publicapi/api/pub/delete/${option.id}`)
      }
    }
    const beforeRemoveMethod = ({ option }) => {
      if (option.type === 'jpeg') {
        VxeUI.modal.message({
          content: '不允许删除',
          status: 'error'
        })
        return false
      }
      return true
    }
    return {
      fileList,
      uploadMethod,
      removeMethod,
      beforeRemoveMethod
    }
  }
}
</script>
```

#### 自动隐藏上传按钮

**自动隐藏上传按钮**：自动隐藏按钮，通过参数 `auto-hidden-button` 启用，当达到最大数量时，自动隐藏上传按钮

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple :limit-count="6" :limit-size="5" show-progress auto-hidden-button :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      fileList,
      uploadMethod
    }
  }
}
</script>
```

#### 显示更多

**缩略模式，显示更多**：对于某些场景中，可能不需要全部展示出来，可以通过 `more-config`.`maxCount` 指定显示数量，通过更多按钮来显示全部

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" :more-config="moreConfig" multiple></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const moreConfig = {
      maxCount: 1
    }
    return {
      fileList,
      moreConfig
    }
  }
}
</script>
```

**只读模式**：通过 `readonly` 开启只读状态

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" :more-config="moreConfig" readonly></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const moreConfig = {
      maxCount: 1
    }
    return {
      fileList,
      moreConfig
    }
  }
}
</script>
```

**显示横向布局**：演示 `upload` 的显示横向布局

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" :more-config="moreConfig" readonly></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const moreConfig = {
      maxCount: 1,
      layout: 'horizontal'
    }
    return {
      fileList,
      moreConfig
    }
  }
}
</script>
```

**精简模式**：演示 `upload` 的精简模式

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" :more-config="moreConfig" multiple></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const moreConfig = {
      maxCount: 0,
      layout: 'horizontal'
    }
    return {
      fileList,
      moreConfig
    }
  }
}
</script>
```

#### 拖拽调整顺序

**拖拽调整顺序**：演示 `upload` 的拖拽调整顺序

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple drag-sort></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj579.png', url: 'https://vxeui.com/resource/img/fj579.png' },
      { name: 'fj586.png', url: 'https://vxeui.com/resource/img/fj586.png' }
    ]
    return {
      fileList
    }
  }
}
</script>
```

#### 失败重新上传

**重新上传**：自定义重新上传，通过参数 show-error-status 启用，当上传失败时，可以点击重新上传按钮

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple :limit-count="6" :limit-size="50" show-progress show-error-status auto-hidden-button :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single?randomError=1', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      fileList,
      uploadMethod
    }
  }
}
</script>
```

#### 手动上传

**手动上传**：当需要手动批量提交上传时，可以通过 `aotu-submit`=false 关闭自动提交，然后手动调用 `submit`() 方法提交

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">手动上传</vxe-button>
    <vxe-button status="success" @click="getFileEvent">获取未上传文件列表</vxe-button>

    <vxe-upload multiple show-progress v-model="fileList" ref="refUpload" button-text="选择文件或拖拽到此" :auto-submit="false" :limit-count="9" :limit-size="50" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      fileList,
      uploadMethod
    }
  },
  methods: {
    getFileEvent() {
      const $upload = this.$refs.refUpload
      if ($upload) {
        const files = $upload.getPendingFiles()
        console.log(files)
      }
    },
    submitEvent() {
      const $upload = this.$refs.refUpload
      if ($upload) {
        $upload.submit()
      }
    }
  }
}
</script>
```

**上传按钮**：还可以通过 `show-submit-button` 显示上传按钮，单个提交或者手动提交单个。如果上传失败也可以通过 `show-error-status` 显示重新上传按钮

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">点击手动上传</vxe-button>

    <vxe-upload multiple show-progress show-submit-button show-error-status v-model="fileList" ref="refUpload" button-text="选择文件或拖拽到此" :auto-submit="false" :limit-count="9" :limit-size="50" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single?randomError=1', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      fileList,
      uploadMethod
    }
  },
  methods: {
    submitEvent() {
      const $upload = this.$refs.refUpload
      if ($upload) {
        $upload.submit(true)
      }
    }
  }
}
</script>
```

#### 手动操作方法

**手动操作方法**：演示 `upload` 的手动操作方法

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clearEvent1">清除所有1</vxe-button>
    <vxe-button status="success" @click="clearEvent2">清除所有2</vxe-button>

    <vxe-upload ref="uploadRef" v-model="fileList" multiple>
      <template #option="{ option }">
        <span>文件：{{ option.name }}</span>
        <vxe-button status="error" mode="text" @click="removeEvent1(option)">删除1</vxe-button>
        <vxe-button status="error" mode="text" @click="removeEvent2(option)">删除2</vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList
    }
  },
  methods: {
    clearEvent1() {
      const $upload = this.$refs.uploadRef
      if ($upload) {
        $upload.clear()
      }
    },
    clearEvent2() {
      this.fileList = []
    },
    removeEvent1(option) {
      const $upload = this.$refs.uploadRef
      if ($upload) {
        $upload.remove(option)
      }
    },
    removeEvent2(option) {
      this.fileList = this.fileList.filter((item) => item.url !== option.url)
    }
  }
}
</script>
```

#### 事件

**上传事件**：常用上传事件 upload-success、upload-error、upload-end、upload-queue-end、change

```vue
<template>
  <div>
    <vxe-upload multiple show-progress show-error-status v-model="fileList" :upload-method="uploadMethod" @change="changeEvent" @upload-success="uploadSuccessEvent" @upload-error="uploadErrorEvent" @upload-queue-end="uploadQueueEndEvent"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single?randomError=1', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      fileList,
      uploadMethod
    }
  },
  methods: {
    changeEvent() {
      console.log('change')
    },
    uploadSuccessEvent() {
      console.log('upload-success')
    },
    uploadErrorEvent() {
      console.log('upload-error')
    },
    uploadQueueEndEvent() {
      console.log('upload-queue-end')
    }
  }
}
</script>
```

#### 自定义操作按钮

##### 自定义上传按钮模板

**自定义上传按钮模板**：通过自定义插槽实现上传按钮模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="fileList">
      <template #default>
        <vxe-button status="error">自定义插槽的按钮</vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList
    }
  }
}
</script>
```

##### 自定义上传提示模板

**自定义上传提示模板**：通过自定义插槽实现上传提示模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" multiple show-tip>
      <template #tip>
        <span style="color: red">自定义插槽提示语</span>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj187.jpg', url: 'https://vxeui.com/resource/img/fj187.jpg' }
    ]
    return {
      fileList
    }
  }
}
</script>
```

##### 自定义文件名模板

**自定义文件名模板**：通过自定义插槽实现文件名模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="fileList">
      <template #name="{ option }">
        <span style="color: red">{{ option.name }}</span>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList
    }
  }
}
</script>
```

##### 自定义操作按钮模板

**自定义操作按钮模板**：通过自定义插槽实现操作按钮模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload multiple show-progress v-model="fileList">
      <template #action>
        <vxe-button mode="text" icon="vxe-icon-edit" status="primary"></vxe-button>
        <vxe-button mode="text" icon="vxe-icon-question-circle" status="error"></vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      fileList
    }
  }
}
</script>
```

##### 自定义额外操作按钮模板

**自定义额外操作按钮模板**：通过自定义插槽实现额外操作按钮模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload multiple show-progress v-model="fileList">
      <template #corner>
        <vxe-button mode="text" icon="vxe-icon-edit" status="primary"></vxe-button>
        <vxe-button mode="text" icon="vxe-icon-question-circle" status="error"></vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      fileList
    }
  }
}
</script>
```

##### 自定义文件项模板

**自定义文件项模板**：通过自定义插槽实现文件项模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="fileList">
      <template #option="{ option }">
        <span style="color: red">整行自定义：{{ option.name }}</span>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList
    }
  }
}
</script>
```

### 3. 图片上传

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="imgList1" mode="image" size="xlarge"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList2" mode="image" size="large"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList3" mode="image"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList4" mode="image" size="medium"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList5" mode="image" size="small"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList6" mode="image" size="mini"></vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const imgList1 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const imgList2 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const imgList3 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const imgList4 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const imgList5 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const imgList6 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      imgList1,
      imgList2,
      imgList3,
      imgList4,
      imgList5,
      imgList6
    }
  }
}
</script>
```

#### 单选模式

**图片上传**：默认单选模式下，新选择的图片将会替换旧的图片。

**全局函数对象**：全局函数对象： 读取本地文件：VxeUI.readFile({}) 保存文件到本地：VxeUI.saveFile({})

**注意事项**：建议将上传方法配置成全局的，这样就可以实现全配置化

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="imgList1" mode="image"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList2" mode="image">
        <template #default>
          <vxe-button>自定义插槽的按钮</vxe-button>
        </template>
      </vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const imgList1 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const imgList2 = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      imgList1,
      imgList2
    }
  }
}
</script>
```

#### 只读状态

**只读状态**：通过 readonly 设置为只读状态，不显示操作按钮

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" readonly></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      imgList
    }
  }
}
</script>
```

#### 禁用状态

**禁用状态**：通过 `disabled` 设置为禁用状态，会显示新增按钮并且为禁用状态

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" disabled></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      imgList
    }
  }
}
</script>
```

#### 自定义图片宽高

**自定义图片宽高**：通过 `image-config` 来自定义图片宽高，当尺寸过小时，可以通过 `show-button-text` 隐藏按钮文字

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="imgList1" mode="image" :image-config="{ width: 200, height: 200 }"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList1" mode="image" :show-button-text="false" :image-config="{ width: 60, height: 60 }"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList1" mode="image" size="mini" :show-button-text="false" :image-config="{ width: 30, height: 30 }"></vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const imgList1 = [{ name: 'avatar1.jpg', url: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' }]
    return {
      imgList1
    }
  }
}
</script>
```

#### 圆形图片

**圆形图片**：通过 `image-config`.`circle` 来设置为圆形图片

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="imgList1" mode="image" :image-config="{ width: 200, height: 200, circle: true }"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList1" mode="image" :show-button-text="false" :image-config="{ width: 60, height: 60, circle: true }"></vxe-upload>
    </p>
    <p>
      <vxe-upload v-model="imgList1" mode="image" size="mini" :show-button-text="false" :image-config="{ width: 30, height: 30, circle: true }"></vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const imgList1 = [{ name: 'avatar1.jpg', url: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' }]
    return {
      imgList1
    }
  }
}
</script>
```

#### 自定义预览

**自定义预览**：默认可以通过参数 `show-preview` 启用或关闭预览，也可以通过 `preview-method` 来自定义预览

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" :preview-method="previewMethod"></vxe-upload>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const imgList = [{ name: 'avatar1.jpg', url: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' }]
    return {
      imgList
    }
  },
  methods: {
    previewMethod({ option }) {
      return VxeUI.previewImage({
        urlList: [option.url]
      })
    }
  }
}
</script>
```

**自定义预览弹窗**：通过自定义插槽实现预览弹窗，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" :preview-method="previewMethod"></vxe-upload>

    <vxe-modal v-model="showPopup" title="预览" width="400" height="440" resize>
      <template #default>
        <img v-if="selectImg" :src="selectImg" style="width: 100%; height: 100%" />
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [{ name: 'avatar1.jpg', url: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' }]
    const showPopup = false
    const selectImg = ''
    return {
      imgList,
      showPopup,
      selectImg
    }
  },
  methods: {
    previewMethod({ option }) {
      return new Promise((resolve) => {
        this.showPopup = true
        this.selectImg = option.url
        resolve()
      })
    }
  }
}
</script>
```

#### 上传方法

**上传方法**：演示 `upload` 的上传方法

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file }) => {
      // 模拟后台接口
      return new Promise((resolve) => {
        setTimeout(() => {
          // 接收 { url: '' }
          resolve({
            name: file.name,
            url: `${file.name}`
          })
        }, 500)
      })
    }
    return {
      imgList,
      uploadMethod
    }
  }
}
</script>
```

#### 阻止上传

**阻止上传**：通过 `before-select-method` 设置选择前方法

```vue
<template>
  <div>
    <vxe-upload show-progress multiple mode="image" v-model="fileList" :limit-count="6" :limit-size="5" :upload-method="uploadMethod" :before-select-method="beforeSelectMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const fileList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    const beforeSelectMethod = ({ file }) => {
      if (!file.name) {
        VxeUI.modal.message({
          content: '文件名为空',
          status: 'error'
        })
        return false
      }
      if (!/png|jpg|jpeg/.test(file.name)) {
        VxeUI.modal.message({
          content: '仅支持 png,jpeg 格式',
          status: 'error'
        })
        return false
      }
      return true
    }
    return {
      fileList,
      uploadMethod,
      beforeSelectMethod
    }
  }
}
</script>
```

#### 下载文件

**显示下载按钮**：通过 `show-download-button` 设置显示下载按钮，配合 `download-method` 来自定义实现下载方法

```vue
<template>
  <div>
    <vxe-upload show-download-button readonly mode="image" v-model="imgList" :download-method="downloadMethod"> </vxe-upload>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const downloadMethod = async ({ option }) => {
      try {
        const blob = await fetch(option.url).then((response) => response.blob())
        await VxeUI.saveFile({
          filename: option.name,
          content: blob
        })
        VxeUI.modal.message({
          content: '下载成功',
          status: 'success'
        })
      } catch (e) {
        VxeUI.modal.message({
          content: '下载失败',
          status: 'error'
        })
        console.error(e)
      }
    }
    return {
      imgList,
      downloadMethod
    }
  }
}
</script>
```

#### 阻止下载

**阻止下载**：通过 `before-download-method` 设置下载前方法

```vue
<template>
  <div>
    <vxe-upload show-download-button readonly mode="image" v-model="imgList" :download-method="downloadMethod" :before-download-method="beforeDownloadMethod"> </vxe-upload>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const downloadMethod = async ({ option }) => {
      try {
        const blob = await fetch(option.url).then((response) => response.blob())
        await VxeUI.saveFile({
          filename: option.name,
          content: blob
        })
        VxeUI.modal.message({
          content: '下载成功',
          status: 'success'
        })
      } catch (e) {
        VxeUI.modal.message({
          content: '下载失败',
          status: 'error'
        })
        console.error(e)
      }
    }
    const beforeDownloadMethod = ({ option }) => {
      if (option.type === 'jpeg') {
        VxeUI.modal.message({
          content: '不支持下载',
          status: 'error'
        })
        return false
      }
      return true
    }
    return {
      imgList,
      downloadMethod,
      beforeDownloadMethod
    }
  }
}
</script>
```

#### 多选模式

**允许上传多张图片**：通过 `multiple` 开启多选模式

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      imgList
    }
  }
}
</script>
```

#### 文件夹上传

**允许上传文件夹中的图片**：通过 `directory` 开启文件夹上传，需配合 `multiple` 使用；开启后选择框改为选择文件夹，拖拽文件夹会递归读取内部文件

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple directory></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      imgList
    }
  }
}
</script>
```

#### 显示列表

**显示列表**：通过 `show-list` 设置是否显示列表

```vue
<template>
  <div>
    <vxe-switch v-model="showList"></vxe-switch>

    <vxe-upload v-model="imgList" mode="image" :show-list="showList" multiple></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const showList = true
    return {
      imgList,
      showList
    }
  }
}
</script>
```

#### 提示

**自定义提示语**：通过自定义插槽实现提示语，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-switch v-model="showTip" status="primary"></vxe-switch>

    <vxe-upload v-model="imgList" mode="image" tip-text="自定义提示语" :show-tip="showTip"></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const showTip = false
    const imgList = [
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj187.jpg', url: 'https://vxeui.com/resource/img/fj187.jpg' }
    ]
    return {
      showTip,
      imgList
    }
  }
}
</script>
```

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple show-tip>
      <template #tip>
        <span>自定义插槽提示语</span>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj187.jpg', url: 'https://vxeui.com/resource/img/fj187.jpg' }
    ]
    return {
      imgList
    }
  }
}
</script>
```

#### 拖拽上传

**拖拽上传**：通过参数 `drag-to-upload` 开启拖拽上传功能

```vue
<template>
  <div>
    <vxe-switch v-model="dragToUpload"></vxe-switch>
    <vxe-upload multiple mode="image" v-model="imgList" :drag-to-upload="dragToUpload" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = [{ name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }]
    const dragToUpload = true
    return {
      imgList,
      dragToUpload
    }
  },
  methods: {
    uploadMethod({ file }) {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
  }
}
</script>
```

#### 粘贴上传

**粘贴上传**：通过参数 `paste-to-upload` 开启粘贴上传功能

```vue
<template>
  <div>
    <vxe-switch v-model="pasteToUpload"></vxe-switch>
    <vxe-upload multiple mode="image" v-model="imgList" :paste-to-upload="pasteToUpload" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = [{ name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }]
    const pasteToUpload = true
    return {
      imgList,
      pasteToUpload
    }
  },
  methods: {
    uploadMethod({ file }) {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
  }
}
</script>
```

**显示更多**：通过 `paste-to-upload` 设置粘贴上传

```vue
<template>
  <div>
    <vxe-upload multiple paste-to-upload mode="image" v-model="imgList" :more-config="moreConfig" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = [
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }
    ]
    const moreConfig = {
      maxCount: 1
    }
    return {
      imgList,
      moreConfig
    }
  },
  methods: {
    uploadMethod({ file }) {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
  }
}
</script>
```

#### 上传进度

**显示上传进度**：演示 `upload` 的显示上传进度

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple show-progress :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      imgList,
      uploadMethod
    }
  }
}
</script>
```

#### 唯一值模式

**唯一值模式**：默认情况下绑定的值是数组，可以通过设置 `single-mode` 设置唯一值模式

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="selectImg" mode="image" single-mode show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const selectImg = {
      name: 'fj577.jpg',
      url: 'https://vxeui.com/resource/img/fj577.jpg'
    }
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      selectImg,
      uploadMethod
    }
  }
}
</script>
```

**自动隐藏按钮**：通过 `single-mode` 设置自动隐藏按钮

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="selectImg" mode="image" single-mode auto-hidden-button show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const selectImg = {
      name: 'fj577.jpg',
      url: 'https://vxeui.com/resource/img/fj577.jpg'
    }
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      selectImg,
      uploadMethod
    }
  }
}
</script>
```

#### URL 模式

**URL模式**：默认情况下绑定的值是对象数组，可以通过设置 `url-mode` 设置 URL 模式

**注意事项**：URL 模式的 name 是以路径末端或者参数形式读取的，可以通过参数参数 `url-args` 设置自动拼接

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="imgList1" mode="image" url-mode url-args show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList1 = ['https://vxeui.com/resource/img/fj577.jpg']
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: 'https://xxx' } 当设置 url-args 后会自动拼接 https://xxx?name=ooo ，也可以自行拼接
        return {
          ...res.data
        }
      })
    }
    return {
      imgList1,
      uploadMethod
    }
  }
}
</script>
```

**多选模式**：通过 `url-mode` 设置地址模式

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="imgList1" mode="image" url-mode multiple show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList1 = ['https://vxeui.com/resource/img/fj577.jpg?name=图片1.jpg']
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      imgList1,
      uploadMethod
    }
  }
}
</script>
```

**唯一值模式**：通过 `url-mode` 设置地址模式

```vue
<template>
  <div>
    <p>
      <vxe-upload v-model="imgList1" mode="image" url-mode single-mode show-progress :upload-method="uploadMethod"></vxe-upload>
    </p>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList1 = 'https://vxeui.com/resource/img/fj577.jpg?name=图片1.jpg'
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // { url: '' }
        return {
          ...res.data
        }
      })
    }
    return {
      imgList1,
      uploadMethod
    }
  }
}
</script>
```

#### 缩略图链接地址

**缩略图**：默认的地址一般是原图，当显示为缩略图时，可能加载会较慢。可以通过自定义缩略图链接来优化。 通过 `get-thumbnail-url-method` 自定义缩略图链接

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" :get-thumbnail-url-method="getThumbnailUrlMethod" readonly></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const getThumbnailUrlMethod = ({ option }) => {
      // 返回自定义缩略图地址
      return `${option.url}?w=100&h=100`
    }
    return {
      imgList,
      getThumbnailUrlMethod
    }
  }
}
</script>
```

#### 指定文件类型

**自定义图片格式**：自定义图片格式，默认支持 jpg, jpeg, png, gif 图片格式

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" :image-types="['png']" multiple :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      imgList,
      uploadMethod
    }
  }
}
</script>
```

#### 限制上传数量

**限制文件数量**：支持限制上传文件的最大数量

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" :limit-count="3" multiple show-progress :upload-method="uploadMethod" show-tip></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      imgList,
      uploadMethod
    }
  }
}
</script>
```

#### 限制附件大小

**限制文件大小**：支持限制上传文件的大小，单位是 M

```vue
<template>
  <div>
    <vxe-upload multiple show-progress show-tip v-model="imgList" mode="image" :limit-count="3" :limit-size="1" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      imgList,
      uploadMethod
    }
  }
}
</script>
```

#### 删除图片

**删除附件**：当图片上传到服务器时，在前端点击删除除了本地删除之外，服务端也需要一起删除，这时候可以用 `remove-method` 自定义删除方法来处理

```vue
<template>
  <div>
    <vxe-upload show-progress multiple mode="image" v-model="imgList" :limit-count="6" :limit-size="5" :upload-method="uploadMethod" :remove-method="removeMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' }
    ]
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    const removeMethod = async ({ option }) => {
      if (option.id) {
        // 本地删除的同时，服务端也一起删除
        await axios.delete(`/publicapi/api/pub/delete/${option.id}`)
      }
    }
    return {
      imgList,
      uploadMethod,
      removeMethod
    }
  }
}
</script>
```

#### 阻止删除

**阻止删除**：通过 `before-remove-method` 设置移除前方法

```vue
<template>
  <div>
    <vxe-upload show-progress multiple mode="image" v-model="imgList" :limit-count="6" :limit-size="5" :upload-method="uploadMethod" :remove-method="removeMethod" :before-remove-method="beforeRemoveMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    const removeMethod = async ({ option }) => {
      if (option.id) {
        // 本地删除的同时，服务端也一起删除
        await axios.delete(`/publicapi/api/pub/delete/${option.id}`)
      }
    }
    const beforeRemoveMethod = ({ option }) => {
      if (option.type === 'jpeg') {
        VxeUI.modal.message({
          content: '不允许删除',
          status: 'error'
        })
        return false
      }
      return true
    }
    return {
      imgList,
      uploadMethod,
      removeMethod,
      beforeRemoveMethod
    }
  }
}
</script>
```

#### 自动隐藏按钮

**自动隐藏按钮**：通过参数 `auto-hidden-button` 启用，当达到最大数量时，自动隐藏上传按钮

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" :limit-count="3" :limit-size="1" multiple show-progress auto-hidden-button :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      imgList,
      uploadMethod
    }
  }
}
</script>
```

#### 显示更多

**缩略模式，显示更多**：对于某些场景中，可能不需要全部展示出来，可以通过 `more-config`.`maxCount` 指定显示数量，通过更多按钮来显示全部

```vue
<template>
  <div>
    <vxe-upload multiple v-model="imgList" mode="image" :more-config="moreConfig" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const moreConfig = {
      maxCount: 1
    }
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      imgList,
      moreConfig,
      uploadMethod
    }
  }
}
</script>
```

**只读模式**：通过 `readonly` 开启只读状态

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" :more-config="moreConfig" readonly></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const moreConfig = {
      maxCount: 1
    }
    return {
      imgList,
      moreConfig
    }
  }
}
</script>
```

**精简模式**：演示 `upload` 的精简模式

```vue
<template>
  <div>
    <vxe-upload multiple v-model="imgList" mode="image" :more-config="moreConfig" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    const moreConfig = {
      maxCount: 0
    }
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        return {
          ...res.data
        }
      })
    }
    return {
      imgList,
      moreConfig,
      uploadMethod
    }
  }
}
</script>
```

#### 拖拽调整顺序

**拖拽调整顺序**：演示 `upload` 的拖拽调整顺序

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple drag-sort></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' },
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj579.png', url: 'https://vxeui.com/resource/img/fj579.png' },
      { name: 'fj586.png', url: 'https://vxeui.com/resource/img/fj586.png' }
    ]
    return {
      imgList
    }
  }
}
</script>
```

#### 失败重新上传

**重新上传**：自定义重新上传，通过参数 show-error-status 启用，当上传失败时，可以点击重新上传按钮

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple show-progress show-error-status :upload-method="uploadMethod"></vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single?randomError=1', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      imgList,
      uploadMethod
    }
  }
}
</script>
```

#### 手动上传

**手动上传**：当需要手动批量提交上传时，可以通过 `aotu-submit`=false 关闭自动提交，然后手动调用 `submit`() 方法提交

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">点击手动上传</vxe-button>
    <vxe-button status="success" @click="getFileEvent">获取未上传文件列表</vxe-button>

    <vxe-upload multiple show-progress v-model="fileList" ref="refUpload" mode="image" :auto-submit="false" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      fileList,
      uploadMethod
    }
  },
  methods: {
    getFileEvent() {
      const $upload = this.$refs.refUpload
      if ($upload) {
        const files = $upload.getPendingFiles()
        console.log(files)
      }
    },
    submitEvent() {
      const $upload = this.$refs.refUpload
      if ($upload) {
        $upload.submit()
      }
    }
  }
}
</script>
```

**上传按钮**：还可以通过 `show-submit-button` 显示上传按钮，单个提交或者手动提交单个。如果上传失败也可以通过 `show-error-status` 显示重新上传按钮

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">点击手动上传</vxe-button>

    <vxe-upload multiple show-progress show-submit-button show-error-status v-model="fileList" ref="refUpload" mode="image" :auto-submit="false" :upload-method="uploadMethod"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single?randomError=1', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      fileList,
      uploadMethod
    }
  },
  methods: {
    submitEvent() {
      const $upload = this.$refs.refUpload
      if ($upload) {
        $upload.submit(true)
      }
    }
  }
}
</script>
```

#### 手动操作方法

**手动操作方法**：演示 `upload` 的手动操作方法

```vue
<template>
  <div>
    <vxe-button status="primary" @click="clearEvent1">清除所有1</vxe-button>
    <vxe-button status="success" @click="clearEvent2">清除所有2</vxe-button>

    <vxe-upload ref="uploadRef" v-model="imgList" mode="image" multiple>
      <template #option="{ option }">
        <img :src="option.url" style="width: 80px; height: 80px" />
        <div>
          <vxe-button status="error" mode="text" @click="removeEvent1(option)">删除1</vxe-button>
          <vxe-button status="error" mode="text" @click="removeEvent2(option)">删除2</vxe-button>
        </div>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      imgList
    }
  },
  methods: {
    clearEvent1() {
      const $upload = this.$refs.uploadRef
      if ($upload) {
        $upload.clear()
      }
    },
    clearEvent2() {
      this.imgList = []
    },
    removeEvent1(option) {
      const $upload = this.$refs.uploadRef
      if ($upload) {
        $upload.remove(option)
      }
    },
    removeEvent2(option) {
      this.imgList = this.imgList.filter((item) => item.url !== option.url)
    }
  }
}
</script>
```

#### 事件

**上传事件**：常用上传事件 upload-success、upload-error、upload-end、upload-queue-end、change

```vue
<template>
  <div>
    <vxe-upload multiple show-progress show-error-status v-model="imgList" mode="image" :upload-method="uploadMethod" @change="changeEvent" @upload-success="uploadSuccessEvent" @upload-error="uploadErrorEvent" @upload-queue-end="uploadQueueEndEvent"> </vxe-upload>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const imgList = []
    const uploadMethod = ({ file, updateProgress }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios
        .post('/publicapi/api/pub/upload/single?randomError=1', formData, {
          onUploadProgress(progressEvent) {
            const percentCompleted = Math.round((progressEvent.loaded * 100) / (progressEvent.total || 0))
            updateProgress(percentCompleted)
          }
        })
        .then((res) => {
          return {
            ...res.data
          }
        })
    }
    return {
      imgList,
      uploadMethod
    }
  },
  methods: {
    changeEvent() {
      console.log('change')
    },
    uploadSuccessEvent() {
      console.log('upload-success')
    },
    uploadErrorEvent() {
      console.log('upload-error')
    },
    uploadQueueEndEvent() {
      console.log('upload-queue-end')
    }
  }
}
</script>
```

#### 自定义操作按钮

##### 自定义上传按钮模板

**自定义上传按钮模板**：通过自定义插槽实现上传按钮模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image">
      <template #default>
        <vxe-button status="error">自定义插槽的按钮</vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      imgList
    }
  }
}
</script>
```

##### 自定义上传提示模板

**自定义上传提示模板**：通过自定义插槽实现上传提示模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image" multiple show-tip>
      <template #tip>
        <span style="color: red">自定义插槽提示语</span>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj573.jpeg', url: 'https://vxeui.com/resource/img/fj573.jpeg' },
      { name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' },
      { name: 'fj187.jpg', url: 'https://vxeui.com/resource/img/fj187.jpg' }
    ]
    return {
      imgList
    }
  }
}
</script>
```

##### 自定义操作按钮模板

**自定义操作按钮模板**：通过自定义插槽实现操作按钮模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload multiple show-progress mode="image" v-model="imgList">
      <template #action>
        <vxe-button mode="text" icon="vxe-icon-edit" status="primary"></vxe-button>
        <vxe-button mode="text" icon="vxe-icon-question-circle" status="error"></vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      imgList
    }
  }
}
</script>
```

##### 自定义额外操作按钮模板

**自定义额外操作按钮模板**：通过自定义插槽实现额外操作按钮模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload multiple show-progress mode="image" v-model="imgList">
      <template #corner>
        <vxe-button mode="text" icon="vxe-icon-edit" status="primary"></vxe-button>
        <vxe-button mode="text" icon="vxe-icon-question-circle" status="error"></vxe-button>
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [
      { name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' },
      { name: 'fj581.jpeg', url: 'https://vxeui.com/resource/img/fj581.jpeg' }
    ]
    return {
      imgList
    }
  }
}
</script>
```

##### 自定义文件项模板

**自定义文件项模板**：通过自定义插槽实现文件项模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-upload v-model="imgList" mode="image">
      <template #option="{ option }">
        <img :src="option.url" style="width: 100px; height: 100px" />
      </template>
    </vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const imgList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      imgList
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
    <p>
      <vxe-upload v-model="fileList1" permission-code="HomePage" title="有权限"></vxe-upload>
    </p>

    <p>
      <vxe-upload v-model="fileList2" permission-code="AddUserBtn1" title="权限被禁用"></vxe-upload>
    </p>

    <p>
      <vxe-upload v-model="fileList3" permission-code="UserDownloadPage" title="无权限显示"></vxe-upload>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const fileList1 = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    const fileList2 = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    const fileList3 = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    return {
      fileList1,
      fileList2,
      fileList3
    }
  }
}
</script>
```

### 5. 附加类名
**附加类名**：通过 `class-name` 给上传组件根容器附加类名，支持字符串或函数，示例分别演示字符串与函数写法

```vue
<template>
  <div>
    <vxe-upload v-model="fileList" class-name="demo-custom-upload" style="margin-bottom: 12px"></vxe-upload>
    <vxe-upload v-model="fileList2" :class-name="classNameMethod"></vxe-upload>
  </div>
</template>

<script>
export default {
  data() {
    const fileList = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    const fileList2 = [{ name: 'fj577.jpg', url: 'https://vxeui.com/resource/img/fj577.jpg' }]
    const classNameMethod = () => 'demo-custom-upload-fn'
    return {
      fileList,
      fileList2,
      classNameMethod
    }
  }
}
</script>

<style lang="scss" scoped>
.demo-custom-upload {
  padding: 8px;
  border: 1px dashed #dcdcdc;
  border-radius: 4px;
}
.demo-custom-upload-fn {
  padding: 8px;
  border: 1px dashed #7db7ff;
  border-radius: 4px;
}
</style>
```

## API

### vxe-upload Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any[] |  |  |  | v-model 绑定值 |  |
| class-name | string \| ((params: { $upload }) => string) |  |  | 3.22.3 | 附加 className |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| key-field | string | 默认 _X_KEY，继承 setConfig.upload.keyField |  |  | 主键字段名 |  |
| show-list | boolean | true |  |  | 显示已上传的文件列表 |  |
| readonly | boolean | false |  |  | 是否只读 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| drag-placeholder | string |  |  | 3.10.31 | 自定义拖拽时显示的提示语 |  |
| drag-to-upload | boolean | true，继承 setConfig.upload.dragToUpload |  | 3.3.1 | 启用拖拽上传功能 |  |
| paste-to-upload | boolean | true，继承 setConfig.upload.pasteToUpload |  | 3.3.1 | 启用粘贴上传功能 |  |
| directory | boolean | false |  | 3.21.34 | 是否支持文件夹上传，需配合 multiple 使用；开启后选择框改为选择文件夹，拖拽文件夹会递归读取内部文件 |  |
| image-types | string[] | ['jpg', 'jpeg', 'png', 'gif'] |  |  | 用于 mode=image，指定图片的类型列表 |  |
| image-style | object |  |  |  | 已废弃，请使用 image-config | ❌ 已废弃 |
| image-style.width | number, string |  |  |  | 图片宽度 |  |
| image-style.height | number, string |  |  |  | 图片高度 |  |
| image-config | object |  |  | 3.3.35 | 只对 mode=image 有效，图片配置项 |  |
| image-config.circle | boolean | false |  |  | 是否显示圆角图片 |  |
| image-config.width | number, string |  |  |  | 图片宽度 |  |
| image-config.height | number, string |  |  |  | 图片高度 |  |
| preview-image-config | object |  |  | 3.12.36 | 预览图片配置项 |  |
| preview-image-config.value | number |  |  |  |  |  |
| preview-image-config.urlList | string[] |  |  |  |  |  |
| preview-image-config.urlField | string |  |  |  |  |  |
| more-config | VxeUploadPropTypes.MoreConfig |  |  |  | 显示更多的配置项，当文件超过指定数量时，自动收起，显示更多按钮，点击后可以显示全部 |  |
| more-config.maxCount | number |  |  |  | 最大显示数量 |  |
| more-config.showMoreButton | boolean | true |  |  | 是否显示更多按钮 |  |
| more-config.moreButtonText | string |  |  | 3.12.15 | 自动显示“更多”，“文件”，“图片” |  |
| more-config.layout | string |  | vertical,horizontal |  | 排版方式，支持横向和纵向 |  |
| file-types | string[] |  |  |  | 用于 mode=all，指定文件的类型列表 |  |
| multiple | boolean | false |  |  | 是否多选 |  |
| single-mode | boolean | false |  |  | 用于 multiple=false，设置为单一模式后，绑定值由原先对象数组转为单个对象 |  |
| url-mode | boolean | false |  |  | 设置绑定值为字符串模式，直接将值由原先对象数组转为字符数组 |  |
| limit-size | number |  |  |  | 限制上传文件大小 |  |
| show-limit-size | boolean | true |  | 3.5.24 | 是否显示超出文件大小提示语 |  |
| limit-size-text | string \| ({ maxSize }) => string) |  |  | 3.5.24 | 自定义超出文件大小时的提示语 |  |
| limit-count | number |  |  |  | 限制上传文件数量 |  |
| show-limit-count | boolean | true |  | 3.5.24 | 是否显示超出文件数量提示语 |  |
| limit-count-text | string \| ({ maxCount }) => string) |  |  | 3.5.24 | 自定义超出文件数量时的提示语 |  |
| name-field | string |  |  |  | 文件字段名 |  |
| type-field | string |  |  |  | 类型的字段名 |  |
| url-field | string |  |  |  | 路径的字段名 |  |
| size-field | string |  |  |  | 大小的字段名 |  |
| show-error-status | boolean | false |  |  | 显示上传错误状态，当上传失败时，会显示重新上传按钮 |  |
| auto-hidden-button | boolean | false |  |  | 当上传数量超过指定数量时，是否自动隐藏上传按钮 |  |
| show-upload-button | boolean | true |  |  | 显示上传按钮 |  |
| button-text | string \| ({}) => string) | 点击或拖拽上传 |  |  | 自定义上传按钮文字 |  |
| button-icon | string |  |  |  | 自定义上传按钮图标 |  |
| show-button-text | boolean | true |  |  | 显示上传按钮的文字 |  |
| show-button-icon | boolean | true |  |  | 显示上传按钮的图标 |  |
| show-remove-button | boolean | true |  |  | 显示删除按钮 |  |
| show-download-button | boolean | false |  |  | 显示下载按钮 |  |
| show-preview | boolean | true |  |  | 是否允许预览 |  |
| show-progress | boolean | false |  |  | 是否显示上传进度，配合 upload-method 中调用更新进度值来实现 |  |
| progress-text | string \| ({}) => string) | 上传中 {percent}% |  |  | 上传进度中显示的内容 |  |
| show-tip | boolean | false |  | 3.5.14 | 是否显示上传按钮提示语 |  |
| tip-text | string \| ({}) => string) |  |  |  | 自定义上传按钮提示语 |  |
| auto-submit | boolean | true |  | 3.6.47 | 是否自动上传，关闭后可以配合 submit 方法实现手动上传 |  |
| max-simultaneous-uploads | number | 5 |  | 3.6.47 | 用于 multiple，最大同时上传数量 |  |
| before-select-method | (params: { file }): boolean> |  |  | 3.12.23 | 选择文件之前的方法，该方法的返回值用来决定文件是否可以被添加到文件列表 |  |
| upload-method | (params: { file, option, updateProgress }): Promise<any> |  |  |  | 文件上传方法 |  |
| before-remove-method | (params: { file, option }): boolean \| Promise<boolean> |  |  |  | 用于 remove-method ，文件删除之前方法，该方法的返回值用来决定文件是否可以被删除 |  |
| remove-method | (params: { file, option }): Promise<any> |  |  |  | 文件删除方法 |  |
| before-download-method | (params: { file, option }): boolean \| Promise<boolean> |  |  |  | 用于 download-method ，文件下载之前方法，该方法的返回值用来决定文件是否可以被下载 |  |
| download-method | (params: { file, option }): Promise<any> |  |  |  | 自定义文件下载，用于重写默认的下载方法 |  |
| preview-method | (params: { file, option }): Promise<any> |  |  |  | 自定义文件预览，用于重写默认的预览方法 |  |
| get-url-method | (params: { option }): string |  |  |  | 自定义获取文件路径的方法，默认取值 url-field 字段名 |  |
| get-thumbnail-url-method | (params: { option }): string |  |  |  | 用于 mode=image，自定义获取图片缩略图路径的方法，默认取值 url-field 字段名 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-upload Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义上传按钮模板 |
| tip |  | {} |  |  | 自定义上传按钮提示语模板 |
| corner |  | { option, options, isMoreView, readonly } |  |  | 自定义额外的操作按钮模板 |
| action |  | { option, options, isMoreView, readonly } |  | 3.10.25 | 自定义操作按钮模板 |
| name |  | { option, options, isMoreView } |  | 3.10.24 | 自定义文件名称模板 |
| option |  | { option, options, isMoreView } |  | 3.10.24 | 自定义文件项模板 |
| more-button |  | { options } |  | 3.10.24 | 自定义更多按钮模板 |
| more-content |  | { options } |  | 3.10.24 | 自动更多弹窗模版 |

### vxe-upload Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  | 3.15.20 | 在值发生改变时触发该事件 |
| add |  | { option, $event } |  |  | 当点击上传按钮，文件被添加到列表时会触发该事件 |
| remove |  | { option, $event } |  |  | 当点击删除，按钮文件从列表删除时会触发该事件 |
| remove-fail |  | { option, $event } |  |  | 用于 before-remove-method ，当阻止删除时会触发该事件 |
| upload-queue-start |  | { files, $event } |  | 3.15.3 | 当选择附件后，队列的附件上传开始时会触发该事件 |
| upload-queue-end |  | { value, files, results, options, $event } |  | 3.15.3 | 当选择附件后，队列的附件上传结束时（不区分成功或失败）会触发该事件 |
| upload-start |  | { option, $event } |  | 3.15.3 | 当 upload-method 方法上传单个文件开始时会触发该事件 |
| upload-success |  | { option, data, $event } |  |  | 当 upload-method 方法上传单个文件成功时会触发该事件 |
| upload-error |  | { option, data, $event } |  |  | 当 upload-method 方法上传单个文件失败时会触发该事件 |
| upload-end |  | { option, result, $event } |  | 3.15.3 | 当 upload-method 方法上传单个文件结束时（不区分成功或失败）会触发该事件 |
| download |  | { option, $event } |  |  | 当文件被点击下载时会触发该事件 |
| download-fail |  | { option, $event } |  |  | 用于 before-download-method ，当阻止下载时会触发该事件 |
| sort-dragend |  | { option, $event } |  | 3.10.0 | 当对文件进行排序结束时会触发该事件 |
| more-visible |  | { visible, $event } |  | 3.10.24 | 当点击打开更多弹窗或关闭弹窗时会触发该事件 |

### vxe-upload Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| choose() | Promise<{ status, files, file }> |  |  |  | 手动调用选择文件 |
| getPendingFiles() | File[] |  |  | 3.13.6 | 获取未上传的文件对象 |
| clear() | Promise<{ url, status }[]> |  |  | 3.14.28 | 清空所有文件 |
| clearByEvent(event) | Promise<{ url, status }[]> | event: Event |  | 3.14.28 | 清空所有文件，区别就是会触发对应的事件 |
| submit(isFull) | Promise<void> | isFull?: boolean |  | 3.6.47 | 用于 auto-upload 模式，手动调用上传附件；如果传 true，这包含未上传和上传失败的都会重新提交 |
| getMoreVisible() | boolean |  |  | 3.10.24 | 获取更多弹窗的可视状态 |
| openMore() | Promise |  |  | 3.10.24 | 打开更多弹窗 |
| openMoreByEvent(event) | Promise | event: Event |  | 3.10.24 | 打开更多弹窗，区别就是会触发对应的事件 |
| closeMore() | Promise |  |  | 3.10.24 | 关闭更多弹窗 |
| remove(urlOrItem) | Promise<{ url, status }[]> | urlOrItem: string \| VxeUploadDefines.FileObjItem \| string[] \| VxeUploadDefines.FileObjItem[] |  | 3.14.28 | 删除指定文件 |
| removeByEvent(event, urlOrItem) | Promise<{ url, status }[]> | event: Event, urlOrItem: string \| VxeUploadDefines.FileObjItem \| string[] \| VxeUploadDefines.FileObjItem[] |  | 3.14.28 | 删除指定文件，区别就是会触发对应的事件 |

## 已知差异

- `mode`（文件/图片模式，组件 TS 类型 `VxeUploadPropTypes.Mode = null | '' | 'all' | 'image'`）、`url-args`（URL 模式自动拼接参数）、`drag-sort`（拖拽调整顺序）、`show-submit-button`（显示提交按钮）在官方示例中大量使用（如 upload/image/base、upload/file/urlMode/Demo1、upload/file/dragSort、upload/file/manualSubmit/Demo2），但 API Props 表未列出这四个属性；组件 TS 类型中存在对应的 `mode?`、`urlArgs?`、`dragSort?`、`showSubmitButton?`，以示例为准。
- API 表 `file-types` 的说明为「用于 mode=all，指定文件的类型列表」，但官方示例（upload/file/types/Demo1）未设置 mode 而直接使用 `file-types` 限制 pdf、xlsx 格式，以示例为准。
- 官方 manualSubmit 的 tip 文案写作「[aotu-submit]=false」为笔误，实际属性为 `auto-submit`，以示例为准。
- image 组示例与 file 组目录结构相同（action、autoHidden、base、beforeXxx、customReview、disabled、downloadMethod、dragSort、dragToUpload、events、limitCount、limitSize、manualSubmit、moreBtn、multiple、operFn、pasteToUpload、progress、readonly、removeMethod、showError、showList、showUploadButton、singleMode、size、template/*、tip、types、uploadMethod、urlMode），除正文列出的特有示例外，其余用法与文件模式基本一致，仅增加 `mode="image"`。
