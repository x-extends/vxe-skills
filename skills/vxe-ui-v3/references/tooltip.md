---
name: vxe-tooltip
description: 基于 vxe-pc-ui 3.x（Vue 2）的文字提示代码。当用户要求在鼠标悬停、点击等交互时显示提示气泡时使用，支持提示内容（content）、触发方式（trigger）、鼠标可进入（enterable）、HTML 内容（use-html）、内容宽高（width、height、max-width、max-height）、方向（placement）及 open/close 方法。不适用于鼠标右键操作菜单（使用 vxe-context-menu）。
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

### 1. 基础用法（hover 触发）

默认 `hover` 触发，通过 `content` 设置提示内容：

```vue
<template>
  <div>
    <vxe-tooltip content="hover 提示内容">
      <vxe-button>Hover 触发</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

### 2. 点击触发与手动模式

`trigger` 设为 `click` 时点击触发；设为 `manual` 时配合 `v-model` 手动控制显示：

```vue
<template>
  <div>
    <vxe-tooltip content="除了点击之外不会自动消失" trigger="click">
      <vxe-button>点击触发</vxe-button>
    </vxe-tooltip>
    <vxe-tooltip v-model="val1" content="自定义提示内容" trigger="manual">
      <vxe-button @click="val1 = !val1">手动模式，点击切换</vxe-button>
    </vxe-tooltip>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: false
    }
  }
})
</script>
```

### 3. HTML 内容与鼠标可进入

`use-html` 将内容渲染为 HTML，配合 `enterable` 鼠标可以进入提示框内点击链接：

```vue
<template>
  <div>
    <vxe-tooltip content='<div style="color: red;">HTML 提示内容</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>' use-html enterable>
      <vxe-button>HTML提示</vxe-button>
    </vxe-tooltip>
    <vxe-tooltip content="鼠标可以进入到提示框中" enterable>
      <vxe-button>鼠标可以进入</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

### 4. 内容宽高

通过 `width`、`height` 固定内容宽高，或通过 `max-width`、`max-height` 限制最大宽高：

```vue
<template>
  <div>
    <vxe-tooltip width="800" height="600" content="固定内容宽高固定内容宽高固定内容宽高固定内容宽高" enterable>
      <vxe-button>固定宽高</vxe-button>
    </vxe-tooltip>
    <vxe-tooltip max-width="300" max-height="200" content="最大内容宽高最大内容宽高最大内容宽高最大内容宽高" enterable>
      <vxe-button>最大宽高</vxe-button>
    </vxe-tooltip>
  </div>
</template>
```

### 5. 多个目标共用一个实例

通过实例方法 `open(target, message)`、`close()` 手动控制提示框，多个元素共用一个实例：

```vue
<template>
  <div>
    <vxe-tooltip ref="tooltipRef"></vxe-tooltip>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">共用一个实例1</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">共用一个实例2</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">共用一个实例3</vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeTooltipInstance } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    mouseenterEvent ({ $event }) {
      const $tooltip = this.$refs.tooltipRef as VxeTooltipInstance
      if ($tooltip) {
        $tooltip.open($event.target, '自定义提示内容')
      }
    },
    mouseleaveEvent () {
      const $tooltip = this.$refs.tooltipRef as VxeTooltipInstance
      if ($tooltip) {
        $tooltip.close()
      }
    }
  }
})
</script>
```

### 6. 全局提示

使用全局 `VxeUI.tooltip.open/close` 方法，无需组件实例：

```vue
<template>
  <div>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示1</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示2</vxe-button>
    <vxe-button @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent">全局提示3</vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeButtonDefines } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    mouseenterEvent ({ $event }: VxeButtonDefines.MouseenterEventParams) {
      VxeUI.tooltip.open($event.target, {
        content: '提示内容111'
      })
    },
    mouseleaveEvent () {
      VxeUI.tooltip.close()
    }
  }
})
</script>
```

## API

### vxe-tooltip Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | boolean | false |  |  | 是否显示 |
| content | string \| number |  |  |  | 显示内容 |
| use-html | boolean | false |  | 4.14.10 | 显示为 HTML 标签 |
| width | number |  |  | 3.9.19 | 宽度 |
| height | number |  |  | 3.9.19 | 高度 |
| min-width | number |  |  | 3.9.19 | 最小宽度 |
| min-height | number |  |  | 3.9.19 | 最小高度 |
| max-width | number | 600 |  | 3.9.19 | 最大宽度 |
| max-height | number | 800 |  | 3.9.19 | 最大高度 |
| trigger | string | hover | manual, hover, click |  | 触发方式 |
| theme | string | dark | dark, light |  | 主题样式 |
| popup-class-name | string \| (({}) => string) |  |  |  | 给下拉容器附加 className |
| placement | string |  | top, bottom | 3.13.18 | 固定方向 |
| default-placement | string | top | top, bottom | 3.13.18 | 默认方向 |
| z-index | number | 继承 setConfig.zIndex |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| is-arrow | boolean | true |  |  | 是否显示箭头 |
| enterable | boolean | false |  |  | 鼠标是否可进入到 tooltip 中 |
| enter-delay | number | 500 |  |  | 鼠标移入后延时多少才显示 tooltip |
| leave-delay | number | 300 |  |  | 鼠标移出后延时多少才隐藏 tooltip |
| append-to | string \| HTMLElement | body |  | 3.17.8 | 挂载到指定元素下，默认 body |
| use-scrollbar | boolean | false |  | 3.20.7 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeTooltipPropTypes.ScrollbarConfig |  |  | 3.20.7 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.className | string |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |
| scrollbar-config.viewClassName | string |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |

### vxe-tooltip Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 自定义显示内容模板 |

### vxe-tooltip Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| show | {} |  |  | 3.17.25 | 在提示框显示时会触发该事件 |
| hide | {} |  |  | 3.17.25 | 在提示框隐藏时会触发该事件 |

### vxe-tooltip Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| open(target, message) | Promise | target?: HTMLElement, message?: string \| number |  |  | 手动打开提示框 |
| close() | Promise |  |  |  | 手动关闭提示框 |

## 已知差异

- 官方示例（tooltip/style/Demo2）使用 `#content` 插槽自定义提示内容，API Slots 章节仅列出 `default` 插槽；组件 TS 类型 `VxeTooltipSlots` 中同时存在 `default` 与 `content`（参数均为 `DefaultSlotParams`），以示例为准。
