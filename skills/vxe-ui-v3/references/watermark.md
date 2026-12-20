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

### 1. 全局调用

**全局水印**：通过 VxeUI.watermark.load 与 VxeUI.watermark.clear 全局加载与清除水印，示例中点击按钮加载与清除水印

**调用方式**：加载水印：VxeUI.watermark.load({}) 清除水印：VxeUI.watermark.clear()

```vue
<template>
  <div>
    <vxe-button @click="loadWatermark">加载水印</vxe-button>
    <vxe-button @click="clearWatermark">清除水印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    loadWatermark() {
      VxeUI.watermark.load({
        content: 'Vxe Table 专业表格'
      })
    },
    clearWatermark() {
      VxeUI.watermark.clear()
    }
  }
}
</script>
```

### 2. 基础

**水印**：水印默认会铺满父容器，通过 `content` 设置水印文字，只需要调整父容器宽高就可以改变大小

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI 基础组件库"></vxe-watermark>
  </div>
</template>
```

### 3. 字体颜色

**字体颜色**：通过 `font`.`color` 设置水印文字颜色，示例中为红色

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI" :font="watermarkFont"></vxe-watermark>
  </div>
</template>

<script>
export default {
  data() {
    const watermarkFont = {
      color: '#ff0000'
    }
    return {
      watermarkFont
    }
  }
}
</script>
```

### 4. 字体大小

**字体大小**：通过 `font`.`fontSize` 设置水印文字大小，示例中为 36px

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI" :font="watermarkFont"></vxe-watermark>
  </div>
</template>

<script>
export default {
  data() {
    const watermarkFont = {
      fontSize: 36
    }
    return {
      watermarkFont
    }
  }
}
</script>
```

### 5. 间距

**间距**：通过 `gap` 设置水印间距，支持数字与数组，示例中为 [20, 20]

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe Table 企业级表格解决方案" :gap="watermarkGap"></vxe-watermark>
  </div>
</template>

<script>
export default {
  data() {
    const watermarkGap = [20, 20]
    return {
      watermarkGap
    }
  }
}
</script>
```

### 6. 旋转角度

**旋转角度**：通过 `rotate` 设置水印旋转角度，单位为度，默认 -30，示例中为 -30 度倾斜效果

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI" :rotate="-30"></vxe-watermark>
  </div>
</template>
```

**旋转角度**：设置 `rotate` 为 0 时水印水平显示，不旋转

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI" :rotate="0"></vxe-watermark>
  </div>
</template>
```

### 7. 偏移

**偏移**：通过 `offset` 设置水印内容偏移量，支持数字与数组，示例中为 20，水印文字在默认位置基础上偏移

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI" :offset="20"></vxe-watermark>
  </div>
</template>
```

**偏移**：设置 `offset` 为数组 [10, 40] 时分别控制水平与垂直方向偏移量

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI" :offset="[10, 40]"></vxe-watermark>
  </div>
</template>
```

### 8. 宽高

**宽高**：通过 `width` 与 `height` 设置水印宽高，不设置时默认铺满父容器，示例中水印区域为 300px × 200px

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark content="Vxe UI" width="300px" height="200px"></vxe-watermark>
  </div>
</template>
```

### 9. 多行文字

**多行文字**：通过 `content` 设置数组形式的水印内容，支持多行文字，每项可为字符串或含 `textContent` 的配置对象，示例中为两行文字

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-watermark :content="watermarkContent"></vxe-watermark>
  </div>
</template>

<script>
export default {
  data() {
    const watermarkContent = [{ textContent: 'Vxe UI' }, { textContent: '企业级组件库' }]
    return {
      watermarkContent
    }
  }
}
</script>
```

### 10. 表格水印

**表格水印**：在表格容器内放置水印，通过 `content` 设置水印文字，水印铺满父容器覆盖在表格之上

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-table height="100%" :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="Name"></vxe-column>
      <vxe-column field="sex" title="Sex"></vxe-column>
      <vxe-column field="age" title="Age"></vxe-column>
    </vxe-table>

    <vxe-watermark content="Vxe UI"></vxe-watermark>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      tableData
    }
  }
}
</script>
```

### 11. 表单水印

**表单水印**：在表单容器内放置水印，通过 `content` 设置水印文字，水印铺满父容器覆盖在表单之上

```vue
<template>
  <div style="position: relative; height: 400px">
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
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
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

## API

### vxe-watermark Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| width | number \| string |  |  |  | 宽度 |  |
| height | number \| string |  |  |  | 高度 |  |
| content | number \| string |  |  |  | 内容 |  |
| rotate | number \| string | -30 |  |  | 旋转角度 |  |
| gap | number \| number[] |  | [100, 100] |  | 间隔 |  |
| font | object |  |  |  | 字体配置 |  |
| font.fontSize | number |  |  |  | 字体大小 |  |
| font.color | string | rgba(0, 0, 0, 0.15) |  |  | 字体颜色 |  |
| font.fontWeight | string | normal | "normal" \| "bolder" \| "bold" \| "lighter" |  | 字体加粗 |  |
| font.fontStyle | string |  | "none" \| "normal" \| "italic" \| "oblique" |  | 字体样式 |  |
| font.fontFamily | string | sans-serif |  |  | 字体类型 |  |
| z-index | number \| string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |

## 已知差异

- 官方示例使用 `offset` 属性（水印内容偏移量，支持数字与数组，如 `20`、`[10, 40]`），API Props 表未列出该属性，以示例为准。
- 官方示例的 `content` 也可传入数组（多行文字，每项可为字符串或含 `textContent` 的配置对象，类型 `VxeWatermarkPropTypes.Content[]`），API Props 表类型仅列出 `number | string`，以示例为准。
- 官方示例使用全局方法 `VxeUI.watermark.load(params)` 加载水印、`VxeUI.watermark.clear()` 清除水印，API 表无 Methods 章节且未列出，以示例为准。
