---
name: vxe-space
description: 基于 vxe-pc-ui 3.x（Vue 2）编写布局代码。当用户要求使用 vxe-space 排列子元素，设置间距（gap）、对齐方式（align）、垂直布局（vertical）、自动换行（wrap）、宽度（width）、项宽度（item-width、item-min-width、item-max-width）、分隔符（separator 或 #separator 插槽）、填充铺满（fill）或尺寸时使用。不适用于需要行列划分的复杂表格布局场景（使用 vxe-table / vxe-grid）。
---

# vxe-space 布局

命名约定与易混点：

- 子元素直接放入默认插槽（也可用 `#default` 插槽模板），`separator` 设置文本分隔符，`#separator` 插槽可自定义分隔符内容（如图标）。
- `gap` 自定义间距（默认 12，支持 `rowGap`、`columGap` 子项）；`size` 影响整体尺寸，值域 `xlarge/large/default/medium/small/mini`。
- `vertical` 垂直布局；`wrap` 自动换行；`align` 设置对齐方式，官方示例使用 `start/center/end`。
- `item-width`、`item-min-width`、`item-max-width` 分别设置每一项的宽度、最小宽度、最大宽度；`width` 设置整体宽度；`fill` 设置子项填充铺满（官方示例使用，API Props 表未列出该属性，见已知差异）。
- 类型导入：对齐方式用 `VxeSpacePropTypes.Align`，尺寸用 `VxeComponentSizeType`。

## 最小示例

```vue
<template>
  <div>
    <vxe-space>
      <vxe-button>按钮1</vxe-button>
      <vxe-button>按钮2</vxe-button>
      <vxe-button>按钮3</vxe-button>
    </vxe-space>
  </div>
</template>
```

## 关键用法模式

### 1. 基础用法

子元素放入 `vxe-space`，默认间距排列：

```vue
<template>
  <div>
    <vxe-space>
      <vxe-card title="卡片1" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>
    </vxe-space>
  </div>
</template>
```

### 2. 垂直布局

`vertical` 设置垂直布局：

```vue
<template>
  <div>
    <vxe-space vertical>
      <vxe-button>按钮1</vxe-button>
      <vxe-button>按钮2</vxe-button>
      <vxe-button>按钮3</vxe-button>
    </vxe-space>
  </div>
</template>
```

### 3. 自动换行

`wrap` 设置自动换行：

```vue
<template>
  <div>
    <vxe-space wrap>
      <vxe-card title="卡片1" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="200"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="300"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片4" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="140"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片5" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="250"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片6" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="360"></vxe-image>
      </vxe-card>
    </vxe-space>
  </div>
</template>
```

### 4. 宽度

`width` 设置整体宽度：

```vue
<template>
  <div>
    <vxe-space width="100%">
      <vxe-card title="卡片1" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>
    </vxe-space>
  </div>
</template>
```

### 5. 自定义间距

`gap` 自定义间距：

```vue
<template>
  <div>
    <vxe-slider v-model="customGap" show-tooltip immediate></vxe-slider>

    <vxe-space :gap="customGap">
      <vxe-card title="卡片1" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="140"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="140"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="140"></vxe-image>
      </vxe-card>
    </vxe-space>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      customGap: 12
    }
  }
})
</script>
```

### 6. 对齐方式

`align` 设置对齐方式，官方示例使用 `start/center/end`，类型用 `VxeSpacePropTypes.Align`：

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="customAlign">
        <vxe-radio-button checked-value="start" content="起始对齐"></vxe-radio-button>
        <vxe-radio-button checked-value="center" content="居中对齐"></vxe-radio-button>
        <vxe-radio-button checked-value="end" content="终点对齐"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-space :align="customAlign">
      <vxe-card title="卡片1" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="80"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="200"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="140"></vxe-image>
      </vxe-card>
    </vxe-space>

    <vxe-space :align="customAlign" vertical>
      <vxe-card title="卡片1" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="80"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="200"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="140"></vxe-image>
      </vxe-card>
    </vxe-space>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeSpacePropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const customAlign: VxeSpacePropTypes.Align = 'center'
    return {
      customAlign
    }
  }
})
</script>
```

### 7. 项宽度

`item-width` 设置每一项的宽度，还可配合 `item-min-width`、`item-max-width` 设置最小、最大宽度，并与 `fill` 组合铺满容器：

```vue
<template>
  <div>
    <vxe-slider v-model="customWidth" show-tooltip immediate></vxe-slider>

    <vxe-space :item-width="customWidth + '%'" wrap fill>
      <vxe-card title="卡片1" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" max-width="100%"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" max-width="100%"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" max-width="100%"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片4" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" max-width="100%"></vxe-image>
      </vxe-card>
    </vxe-space>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      customWidth: 25
    }
  }
})
</script>
```

### 8. 填充容器

`fill` 设置子项填充铺满：

```vue
<template>
  <div>
    <vxe-space :fill="isFill" wrap>
      <vxe-card title="卡片1" width="100%" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片2" width="100%" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>

      <vxe-card title="卡片3" width="100%" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="160"></vxe-image>
      </vxe-card>
    </vxe-space>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      isFill: true
    }
  }
})
</script>
```

### 9. 分隔符

`separator` 设置文本分隔符；`#separator` 插槽自定义分隔符内容：

```vue
<template>
  <div>
    <vxe-switch v-model="isVertical"></vxe-switch>

    <vxe-space separator="🔥" :vertical="isVertical">
      <vxe-button>按钮1</vxe-button>
      <vxe-button>按钮2</vxe-button>
      <vxe-button>按钮3</vxe-button>
    </vxe-space>

    <vxe-space>
      <template #default>
        <vxe-button>按钮1</vxe-button>
        <vxe-button>按钮2</vxe-button>
        <vxe-button>按钮3</vxe-button>
      </template>

      <template #separator>
        <vxe-icon name="link"></vxe-icon>
      </template>
    </vxe-space>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      isVertical: false
    }
  }
})
</script>
```

### 10. 尺寸大小

`size` 值域 `xlarge/large/default/medium/small/mini`，类型用 `VxeComponentSizeType`：

```vue
<template>
  <div>
    <vxe-radio-group v-model="customSize">
      <vxe-radio-button checked-value="xlarge" content="特大尺寸"></vxe-radio-button>
      <vxe-radio-button checked-value="large" content="大型尺寸"></vxe-radio-button>
      <vxe-radio-button checked-value="" content="默认尺寸"></vxe-radio-button>
      <vxe-radio-button checked-value="medium" content="中等尺寸"></vxe-radio-button>
      <vxe-radio-button checked-value="small" content="小型尺寸"></vxe-radio-button>
      <vxe-radio-button checked-value="mini" content="超小尺寸"></vxe-radio-button>
    </vxe-radio-group>

    <div>
      <vxe-space :size="customSize">
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="200"></vxe-image>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="200"></vxe-image>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="200"></vxe-image>
      </vxe-space>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeComponentSizeType } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const customSize = '' as VxeComponentSizeType
    return {
      customSize
    }
  }
})
</script>
```

## API

### vxe-space Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| width | string \| number |  |  | 3.18.4 | 宽度 |
| vertical | boolean | false |  |  | 是否垂直布局 |
| gap | number \| string \| number[] \| object |  |  |  | 自定义间距 |
| gap.rowGap | number \| string | 12 |  |  | 行边距 |
| gap.columGap | number \| string | 12 |  |  | 列边距 |
| wrap | boolean | false |  |  | 是否自动换行 |
| class-name | string |  |  |  | 附加 className |
| item-class-name | string |  |  |  | 给子项附加 className |
| separator | string |  |  | 3.17.21 | 分隔符 |
| align | string |  | stretch,start,end,center,baseline | 3.17.21 | 对齐方式 |
| item-width | string \| number |  |  | 3.17.30 | 每一项的宽度 |
| item-min-width | string \| number |  |  | 3.17.30 | 每一项的最小宽度 |
| item-max-width | string \| number |  |  | 3.17.30 | 每一项的最大宽度 |
| separator-width | string \| number |  |  | 3.17.30 | 分隔符宽度 |

### vxe-space Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容插槽模板 |
| separator |  | {} |  | 4.17.21 | 自定义分隔符插槽模板 |

## 已知差异

- 官方示例使用 `fill` 属性设置子项填充铺满（`space/fill/Demo1.vue` 的 `:fill="isFill"`、`space/itemWidth/Demo2.vue` 的 `fill`），API Props 表未列出该属性，以示例为准。
