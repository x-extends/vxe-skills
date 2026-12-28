---
name: vxe-tooltip
description: 基于 vxe-pc-ui 的 Vue 3 文字提示代码。当用户要求在鼠标悬停、点击等交互时显示提示气泡时使用，支持提示内容（content）、触发方式（trigger）、鼠标可进入（enterable）、HTML 内容（use-html）、内容宽高（width、height、max-width、max-height）、方向（placement）及 open/close 方法。不适用于鼠标右键操作菜单（使用 vxe-context-menu）。
---

# vxe-tooltip 文字提示

用于在鼠标悬停或点击等交互时显示提示气泡。

命名约定与易混点：

- `content` 设置提示内容，也可用 `#default` 插槽自定义显示内容。
- `trigger` 值域 `manual`、`hover`、`click`，默认 `hover`；`manual` 需配合 `v-model` 控制显示。
- `enterable` 允许鼠标进入到提示框中，配合 `use-html` 可展示可点击的 HTML 内容（官方示例两者同时使用）。
- `use-html` 将 `content` 显示为 HTML 标签。
- `theme` 值域 `dark`、`light`；`placement`、`default-placement` 值域 `top`、`bottom`，用于固定提示方向。
- `width`、`height`、`min-width`、`min-height`、`max-width`、`max-height` 设置提示内容宽高。
- 实例方法 `open(target, message)`、`close()` 可手动打开、关闭提示框，官方示例用多个目标共用一个实例；也可用全局 `VxeUI.tooltip.open/close`。
- 事件 `show`、`hide` 在提示框显示、隐藏时触发。
- 官方 style 示例还使用了 `#content` 插槽自定义提示内容，API Slots 章节只列出 `default` 插槽。
- 易混：鼠标右键操作菜单使用 `vxe-context-menu`；需要选择数据时使用 `vxe-select`、`vxe-cascader`。

## 最小示例

```vue
<template>
  <div>
    <vxe-tooltip content="hover 提示内容">
      <vxe-button>Hover 触发</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

## 关键用法模式

### 1. 全局调用

#### 单例模式

**全局单例工具提示**：高性能的单例提示，全局共享一个实例，渲染性能达到最高优化

**调用方式**：打开：VxeUI.tooltip.open(target, options) 关闭：VxeUI.tooltip.close() 销毁：VxeUI.tooltip.destroy()

```vue
<template>
  <div>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示1</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示2</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示3</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { VxeUI, VxeButtonEvents } from 'vxe-pc-ui'

const mouseenterEvent: VxeButtonEvents.Mouseenter = ({ $event }) => {
  VxeUI.tooltip.open($event.target, {
    content: '提示内容111'
  })
}

const mouseleaveEvent = () => {
  VxeUI.tooltip.close()
}
</script>
```

**更多参数**：演示 `tooltip` 的更多参数

```vue
<template>
  <div>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示1</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示2</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示3</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { VxeUI, VxeButtonEvents } from 'vxe-pc-ui'

const mouseenterEvent: VxeButtonEvents.Mouseenter = ({ $event }) => {
  VxeUI.tooltip.open($event.target, {
    content: '鼠标可进入，官网地址：<a class="link" href="https://vxeui.com" target="_blank">https://vxeui.com</a>',
    enterable: true,
    useHtml: true
  })
}

const mouseleaveEvent = () => {
  VxeUI.tooltip.close()
}
</script>
```

### 2. 触发方式

**触发方式**：默认 Hover 触发

```vue
<template>
  <div>
    <vxe-tooltip content="hover 提示内容">
      <vxe-button>Hover 触发</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

**点击触发**：通过 `trigger` 设置触发方式

```vue
<template>
  <div>
    <vxe-tooltip content="除了点击之外不会自动消息" trigger="click">
      <vxe-button>点击触发</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

### 3. 可操作

**鼠标可操作内容**：通过 `tooltip` 设置鼠标可操作内容

```vue
<template>
  <div>
    <vxe-tooltip content="鼠标可以进入到 tooltip 中" enterable>
      <vxe-button>鼠标可以进入</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

### 4. 设置宽高

**设置宽高**：当内容很多时，还可以通过 `width`、`height`、`min-width`、`min-height`、`max-width`、`max-height` 设置容器宽高

```vue
<template>
  <div>
    <vxe-tooltip width="800" height="600" content="固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高固定内容宽高" enterable>
      <vxe-button>固定宽高</vxe-button>
    </vxe-tooltip>

    <vxe-tooltip max-width="300" max-height="200" content="最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高最大内容宽高" enterable>
      <vxe-button>最大宽高</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-tooltip width="800" height="600" enterable>
      <template #default>
        <vxe-button>固定宽高</vxe-button>
      </template>

      <template #content>
        <div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
          <div style="color: orange">固定宽高</div>
        </div>
      </template>
    </vxe-tooltip>

    <vxe-tooltip max-width="300" max-height="200" enterable>
      <template #default>
        <vxe-button>最大宽高</vxe-button>
      </template>

      <template #content>
        <div style="width: 400px;">
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
          <div style="color: palegreen">最大宽高</div>
        </div>
      </template>
    </vxe-tooltip>
  </div>
</template>
```

### 5. 显示HTML标签

**显示HTML标签**：通过 `use-html` 属性设置为渲染 HTML 标签

**安全提示**：动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的

```vue
<template>
  <div>
    <vxe-tooltip content="<div style=&quot;color: red;&quot;>内容11111111111111111</div><div><a href=&quot;https://vxeui.com&quot; style=&quot;color: #409eff&quot;>点击查看官网</a></div>" use-html enterable>
      <vxe-button>HTML提示</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

### 6. 手动模式

**手动模式**：演示 `tooltip` 的手动模式

```vue
<template>
  <div>
    <vxe-tooltip v-model="val1" content="自定义提示内容" trigger="manual">
      <vxe-button @click="val1 = !val1">手动模式，点击切换</vxe-button>
    </vxe-tooltip>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(false)
</script>
```

### 7. 单例模式

**单例模式**：演示 `tooltip` 的单例模式

```vue
<template>
  <div>
    <vxe-tooltip ref="tooltipRef"></vxe-tooltip>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">共用一个实例1</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">共用一个实例2</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">共用一个实例3</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTooltipInstance, VxeButtonEvents } from 'vxe-pc-ui'

const tooltipRef = ref<VxeTooltipInstance>()

const mouseenterEvent: VxeButtonEvents.Mouseenter = ({ $event }) => {
  const $tooltip = tooltipRef.value
  if ($tooltip) {
    $tooltip.open($event.target, '自定义提示内容')
  }
}

const mouseleaveEvent: VxeButtonEvents.Mouseleave = () => {
  const $tooltip = tooltipRef.value
  if ($tooltip) {
    $tooltip.close()
  }
}
</script>
```

### 8. 在表格中使用

```vue
<template>
  <div>
    <vxe-tooltip ref="tooltipRef"></vxe-tooltip>
    <vxe-table
      border
      height="200"
      :tooltip-config="{}"
      :data="tableData"
      @cell-mouseenter="cellMouseenterEvent"
      @cell-mouseleave="cellMouseleaveEvent"
    >
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="Name"></vxe-column>
      <vxe-column field="sex" title="Sex"></vxe-column>
      <vxe-column field="age" title="Age"></vxe-column>
    </vxe-table>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTooltipInstance } from 'vxe-pc-ui'

interface RowVO {
  id: number
  name: string
  role: string
  sex: string
  age: number
  address: string
}

const tooltipRef = ref<VxeTooltipInstance>()

const tableData = ref<RowVO[]>([
  { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
  { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
  { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
  { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
])

const cellMouseenterEvent: any = ({ cell }) => {
  const $tooltip = tooltipRef.value
  if ($tooltip) {
    $tooltip.open(cell, `自定义提示内容：${cell.innerText}`)
  }
}

const cellMouseleaveEvent: any = () => {
  const $tooltip = tooltipRef.value
  if ($tooltip) {
    $tooltip.close()
  }
}
</script>
```

### 9. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-tooltip content="hover 提示内容" permission-code="HomePage">
      <vxe-button>Hover 触发（有权限）</vxe-button>
    </vxe-tooltip>
    <vxe-tooltip content="hover 提示内容" permission-code="AddUserBtn1">
      <vxe-button>Hover 触发（权限被禁用）</vxe-button>
    </vxe-tooltip>
    <vxe-tooltip content="hover 提示内容" permission-code="UserDownloadPage">
      <vxe-button>Hover 触发（无权限显示）</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

## API

### vxe-tooltip Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | boolean | false |  |  | 是否显示 |  |
| content | string \| number |  |  |  | 显示内容 |  |
| use-html | boolean | false |  | 4.14.10 | 显示为 HTML 标签 |  |
| width | number |  |  | 4.9.19 | 宽度 |  |
| height | number |  |  | 4.9.19 | 高度 |  |
| min-width | number |  |  | 4.9.19 | 最小宽度 |  |
| min-height | number |  |  | 4.9.19 | 最小高度 |  |
| max-width | number | 600 |  | 4.9.19 | 最大宽度 |  |
| max-height | number | 800 |  | 4.9.19 | 最大高度 |  |
| trigger | string | hover | manual, hover, click |  | 触发方式 |  |
| theme | string | dark | dark, light |  | 主题样式 |  |
| popup-class-name | string \| (({}) => string) |  |  |  | 给下拉容器附加 className |  |
| placement | string |  | top, bottom | 4.13.18 | 固定方向 |  |
| default-placement | string | top | top, bottom | 4.13.18 | 默认方向 |  |
| z-index | number | 继承 setConfig.zIndex |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| is-arrow | boolean | true |  |  | 是否显示箭头 |  |
| enterable | boolean | false |  |  | 鼠标是否可进入到 tooltip 中 |  |
| enter-delay | number | 500 |  |  | 鼠标移入后延时多少才显示 tooltip |  |
| leave-delay | number | 300 |  |  | 鼠标移出后延时多少才隐藏 tooltip |  |
| append-to | string \| HTMLElement | body |  | 4.17.8 | 挂载到指定元素下，默认 body |  |
| use-scrollbar | boolean | false |  | 4.20.7 | 是否使用虚拟滚动条 |  |
| scrollbar-config | VxeTooltipPropTypes.ScrollbarConfig |  |  | 4.20.7 | 滚动条配置项 |  |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |  |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |  |
| scrollbar-config.padding | boolean | false |  | 4.19.5 |  |  |
| scrollbar-config.autoHide | boolean | false |  | 4.20.1 |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.20.12 |  |  |
| scrollbar-config.xConfig |  |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 4.19.5 |  |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |  |
| scrollbar-config.yConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.className | string |  |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 4.19.0 |  |  |
| scrollbar-config.viewClassName | string |  |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-tooltip Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 自定义显示内容模板 |

### vxe-tooltip Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| show | {} |  |  | 4.17.25 | 在提示框显示时会触发该事件 |
| hide | {} |  |  | 4.17.25 | 在提示框隐藏时会触发该事件 |

### vxe-tooltip Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| open(target, message) | Promise | target?: HTMLElement, message?: string \| number |  |  | 手动打开提示框 |
| close() | Promise |  |  |  | 手动关闭提示框 |

## 已知差异

- 官方示例（tooltip/style/Demo2）使用 `#content` 插槽自定义提示内容，API Slots 章节仅列出 `default` 插槽；组件 TS 类型 `VxeTooltipSlots` 中同时存在 `default` 与 `content`（参数均为 `DefaultSlotParams`），以示例为准。
