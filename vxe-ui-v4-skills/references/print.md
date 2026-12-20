---
name: vxe-print
description: 基于 vxe-pc-ui 的 Vue 3 打印代码。当用户要求使用 vxe-print 打印页面内容或表格时使用，支持自定义页眉页脚（header-html/footer-html）、标题（title）、分页（vxe-print-page-break/page-breaks）、自定义样式（custom-style/style-urls）及打印前后钩子（before-method/before-print-method/print-method/after-print-method）。不适用于直接调用浏览器打印（使用 window.print）。
---

# vxe-print 打印

用于打印页面内容或表格，支持自定义页眉、页脚、标题与分页。

命名约定与易混点：

- 组件模式用 `<vxe-print>` 包裹内容，配合 `<vxe-print-page-break>` 标记分页；也可用全局方法 `VxeUI.print(options)` 直接打印。
- 模板属性用 kebab-case（如 `show-page-number`、`custom-layout`、`header-html`），全局方法配置对象用 camelCase（如 `showPageNumber`、`customLayout`、`pageBreaks`）。
- `title` 设置标题，`show-page-number` 显示页码，`header-align`/`footer-align` 设置页眉页脚对齐方式。
- `custom-style` 设置自定义样式（字符串 CSS），`style-urls` 引入外部样式地址（`string[]`）。
- `custom-layout` 开启自定义分页模式，配合 `page-breaks` 数组实现任意分页。
- 打印钩子：`before-method`（打印前处理 HTML）、`before-print-method`（打印前校验，返回 boolean）、`print-method`（自定义打印）、`after-print-method`（打印后回调）。
- 表格打印用 `vxe-table` 的 `getPrintHtml()` 获取 HTML，再交给 `VxeUI.print` 打印。

## 最小示例

```vue
<template>
  <div>
    <vxe-print ref="printRef">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent">打印</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxePrintInstance } from 'vxe-pc-ui'

const printRef = ref<VxePrintInstance>()

const printEvent = () => {
  const $print = printRef.value
  if ($print) {
    $print.print()
  }
}
</script>
```

## 关键用法模式

### 1. 基础用法

组件模式用 `<vxe-print>` 包裹内容，`<vxe-print-page-break>` 标记分页；调用实例 `print()` 方法打印：

```vue
<template>
  <div>
    <vxe-print ref="printRef">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent">打印</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxePrintInstance } from 'vxe-pc-ui'

const printRef = ref<VxePrintInstance>()

const printEvent = () => {
  const $print = printRef.value
  if ($print) {
    $print.print()
  }
}
</script>
```

### 2. 全局方法打印

无需组件实例，直接用 `VxeUI.print(options)` 打印；配置对象键用 camelCase：

```vue
<template>
  <div>
    <vxe-button @click="printEvent">打印</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { VxeUI } from 'vxe-pc-ui'

const printEvent = () => {
  VxeUI.print({
    html: '<div>内容1</div><div>内容2</div>'
  })
}
</script>
```

### 3. 标题与页码

通过 `title` 设置标题、`show-page-number` 显示页码；全局方法中对应键为 `title`、`showPageNumber`：

```vue
<template>
  <div>
    <vxe-print ref="printRef" title="标题" show-page-number>
      <vxe-print-page-break>
        <div>第一页</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent">打印</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxePrintInstance } from 'vxe-pc-ui'

const printRef = ref<VxePrintInstance>()

const printEvent = () => {
  VxeUI.print({
    title: '标题',
    showPageNumber: true,
    pageBreaks: [
      { bodyHtml: '<div>第一页</div>' }
    ]
  })
}
</script>
```

### 4. 自定义分页

通过 `custom-layout` 开启自定义分页模式，配合 `pageBreaks` 数组（`bodyHtml` 为每页内容）放弃内置自动分页：

```vue
<template>
  <div>
    <vxe-print ref="printRef" custom-layout>
      <div>自定义内容</div>
    </vxe-print>
    <vxe-button @click="printEvent">打印</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxePrintInstance } from 'vxe-pc-ui'

const printRef = ref<VxePrintInstance>()

const printEvent = () => {
  VxeUI.print({
    pageBreaks: [
      { bodyHtml: '<div>第一页</div>' },
      { bodyHtml: '<div>第二页</div>' }
    ]
  })
}
</script>
```

### 5. 自定义样式

通过 `custom-style` 设置样式字符串，或 `style-urls` 引入外部样式地址：

```vue
<template>
  <div>
    <vxe-print ref="printRef" :custom-style="customStyle">
      <vxe-print-page-break>
        <div class="my-title">第一页</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent">打印</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxePrintInstance } from 'vxe-pc-ui'

const printRef = ref<VxePrintInstance>()

const customStyle = ref(`
  .my-title {
    font-size: 30px;
  }
`)

const printEvent = () => {
  const $print = printRef.value
  if ($print) {
    $print.print()
  }
}
</script>
```

### 6. 表格打印

表格打印用 `vxe-table` 的 `getPrintHtml()` 获取 HTML（返回 Promise，解构出 `html`），再交给 `VxeUI.print` 打印：

```vue
<template>
  <div>
    <vxe-button @click="printEvent">打印表格</vxe-button>
    <vxe-table
      ref="tableRef"
      border
      height="500"
      :data="tableData"
    >
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="Name"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import { VxeTableInstance } from 'vxe-table'

interface RowVO {
  id: number
  name: string
}

const tableRef = ref<VxeTableInstance>()

const list: RowVO[] = []
for (let i = 0; i < 10; i++) {
  list.push({ id: 10000 + i, name: 'Test1' })
}

const tableData = ref(list)

const printEvent = () => {
  const $table = tableRef.value
  if ($table) {
    $table.getPrintHtml().then(({ html }) => {
      VxeUI.print({ html })
    })
  }
}
</script>
```

## API

### vxe-print Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| align | string |  |  |  | 对齐方式 |
| title | string |  |  |  | 标题 |
| header-align | string |  |  |  | 页眉对齐方式 |
| footer-align | string |  |  |  | 页尾对应方式 |
| show-page-number | boolean |  |  |  | 显示页码 |
| custom-layout | boolean |  |  |  | 是否使用自定义布局 |
| page-breaks | any[] |  |  |  | 分页打印配置项 |
| html | string |  |  |  | 自定义内容 Html 代码 |
| header-html | string |  |  |  | 自定义页眉 Html 代码 |
| footer-html | string |  |  |  | 自定义页尾 Html 代码 |
| left-html | string |  |  |  | 自定义左侧 Html 代码 |
| right-html | string |  |  |  | 自定义右侧 Html 代码 |
| show-all-page-title | boolean |  |  |  | 每一页都显示页面标题 |
| page-style | VxePrintPropTypes.PageStyle |  |  | 4.6.0 | 页面样式 |
| page-style.margin | number \| string |  |  |  | 边距 |
| page-style.marginTop | number \| string |  |  |  | 上边距 |
| page-style.marginBottom | number \| string |  |  |  | 下边距 |
| page-style.marginLeft | number \| string |  |  |  | 左边距 |
| page-style.marginRight | number \| string |  |  |  | 右边距 |
| page-style.header |  |  |  | 4.6.4 | 页眉样式 |
| page-style.header.height | number \| string |  |  |  | 高度 |
| page-style.header.textAlign | string | center | left,center,right |  | 对齐方式 |
| page-style.textAlign | string | left | left,center,right | 4.6.4 | 对齐方式 |
| page-style.title |  |  |  | 4.6.4 | 标题样式 |
| page-style.title.fontSize | number \| string |  |  |  | 字体大小 |
| page-style.title.color | string |  |  |  | 字体颜色 |
| page-style.footer |  |  |  | 4.6.4 | 页尾样式 |
| page-style.footer.height | number \| string |  |  |  | 高度 |
| page-style.footer.textAlign | string | center | left,center,right |  | 对齐方式 |
| page-style.pageNumber |  |  |  | 4.6.4 | 分页样式 |
| page-style.pageNumber.fontSize | number \| string |  |  |  | 字体大小 |
| page-style.pageNumber.color | string |  |  |  | 字体颜色 |
| custom-style | string |  |  |  | 自定义样式 |
| style-urls | string[] |  |  | 4.11.31 | 引入样式文件 |
| before-method | (params: {}) => string |  |  |  | 打印之前方法 |
| before-print-method | (params: { html, options }) => boolean |  |  | 4.17.4 | 打印之前的方法，可以返回 false 阻止打印行为 |
| print-method | (params: { html, options }) => string |  |  | 4.17.4 | 自定义打印方法，可以通过返回自定义打印的内容 |
| after-print-method | (params: { html, options }) => void |  |  | 4.17.4 | 打印之后的方法 |
