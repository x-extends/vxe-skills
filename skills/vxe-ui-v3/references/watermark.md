---
name: vxe-watermark
description: 基于 vxe-pc-ui 的 Vue 2 水印代码。当用户要求使用 vxe-watermark 在页面或容器中添加水印时使用，支持水印文字（content，含数组多行形式）、宽高（width、height）、旋转角度（rotate）、偏移（offset）、间距（gap）、字体样式（font）、堆叠顺序（z-index）及全局加载/清除（VxeUI.watermark.load、VxeUI.watermark.clear）。不适用于表格组件本身的数据展示（使用 vxe-table 配合本组件实现表格水印）。
---

# vxe-watermark 水印

用于在页面或容器中显示水印，默认铺满父容器。

命名约定与易混点：

- 水印默认铺满父容器，父容器需设置 `position: relative`（如 `<div style="position: relative;height: 400px;">`）。
- `content` 设置水印文字；也可传入数组实现多行文字，每项可为字符串或含 `textContent` 的配置对象（类型 `VxeWatermarkPropTypes.Content[]`）。
- `width`、`height` 设置水印宽高，不设置时默认铺满父容器。
- `rotate` 设置旋转角度，单位为度，默认 -30；设置为 0 时水平显示、不旋转。
- `offset` 设置水印内容偏移量，支持数字与数组（数组分别控制水平与垂直方向）。
- `gap` 设置水印间距，支持数字或数组，默认 `[100, 100]`。
- `font` 设置字体样式：`fontSize` 字体大小、`color` 字体颜色（默认 `rgba(0, 0, 0, 0.15)`）、`fontWeight` 字体加粗、`fontStyle` 字体样式、`fontFamily` 字体类型；用 `VxeWatermarkPropTypes.Font` 类型约束。
- `z-index` 设置堆叠顺序。
- 全局方法 `VxeUI.watermark.load(params)` 加载水印、`VxeUI.watermark.clear()` 清除水印。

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
  </div>
</template>
```

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" :rotate="0"></vxe-watermark>
  </div>
</template>
```

### 4. 偏移

通过 `offset` 设置水印内容偏移量，支持数字与数组，数组时分别控制水平与垂直方向偏移量：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" :offset="20"></vxe-watermark>
  </div>
</template>
```

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" :offset="[10, 40]"></vxe-watermark>
  </div>
</template>
```

### 5. 间距

通过 `gap` 设置水印间距，支持数字与数组：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe Table 企业级表格解决方案" :gap="watermarkGap"></vxe-watermark>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeWatermarkPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const watermarkGap: VxeWatermarkPropTypes.Gap = [20, 20]

    return {
      watermarkGap
    }
  }
})
</script>
```

### 6. 字体样式

通过 `font` 设置字体颜色、字体大小等，用 `VxeWatermarkPropTypes.Font` 类型约束：

字体颜色：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" :font="watermarkFont"></vxe-watermark>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeWatermarkPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const watermarkFont: VxeWatermarkPropTypes.Font = {
      color: '#ff0000'
    }

    return {
      watermarkFont
    }
  }
})
</script>
```

字体大小：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark content="Vxe UI" :font="watermarkFont"></vxe-watermark>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeWatermarkPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const watermarkFont: VxeWatermarkPropTypes.Font = {
      fontSize: 36
    }

    return {
      watermarkFont
    }
  }
})
</script>
```

### 7. 多行文字

通过 `content` 设置数组形式的水印内容，支持多行文字，每项可为字符串或含 `textContent` 的配置对象：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-watermark :content="watermarkContent"></vxe-watermark>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeWatermarkPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const watermarkContent: VxeWatermarkPropTypes.Content[] = [
      { textContent: 'Vxe UI' },
      { textContent: '企业级组件库' }
    ]

    return {
      watermarkContent
    }
  }
})
</script>
```

### 8. 覆盖在内容之上

水印铺满父容器并覆盖在内容之上，可与表单、表格等内容放在同一容器中：

表单水印：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-form
      ref="formRef"
      :data="formData"
      @submit="submitEvent"
      @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>

    <vxe-watermark content="Vxe UI"></vxe-watermark>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeFormInstance } from 'vxe-pc-ui'

interface FormDataVO {
  name: string
  nickname: string
  sex: string
  age: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }

    return {
      formData
    }
  },
  methods: {
    changeEvent (params: any) {
      const $form = this.$refs.formRef as VxeFormInstance<FormDataVO>
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent () {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent () {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
})
</script>
```

表格水印：

```vue
<template>
  <div style="position: relative;height: 400px;">
    <vxe-table
      height="100%"
      :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="Name"></vxe-column>
      <vxe-column field="sex" title="Sex"></vxe-column>
      <vxe-column field="age" title="Age"></vxe-column>
    </vxe-table>

    <vxe-watermark content="Vxe UI"></vxe-watermark>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface RowVO {
  id: number
  name: string
  role: string
  sex: string
  age: number
  address: string
}

export default Vue.extend({
  data () {
    const tableData: RowVO[] = [
      { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]

    return {
      tableData
    }
  }
})
</script>
```

### 9. 全局水印

通过 `VxeUI.watermark.load` 与 `VxeUI.watermark.clear` 全局加载与清除水印：

```vue
<template>
  <div>
    <vxe-button @click="loadWatermark">加载水印</vxe-button>
    <vxe-button @click="clearWatermark">清除水印</vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    loadWatermark () {
      VxeUI.watermark.load({
        content: 'Vxe Table 专业表格'
      })
    },
    clearWatermark  () {
      VxeUI.watermark.clear()
    }
  }
})
</script>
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
