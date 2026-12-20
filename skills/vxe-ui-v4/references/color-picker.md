---
name: vxe-color-picker
description: 基于 vxe-pc-ui 的 Vue 3 颜色选择器代码。当用户要求选择颜色值时使用，支持颜色类型（type：hex、rgb）、默认色值（default-color）、颜色列表（colors）、透明度（show-alpha）、取色器（show-eye-dropper）、清除（clearable）、只读（readonly）及 change、clear 事件。不适用于图标选择（使用 vxe-icon-picker）。
---

# vxe-color-picker 颜色选择器

用于选择颜色值。

命名约定与易混点：

- `type` 值域 `hex`、`rgb`，默认 `rgb`，决定色值格式。
- `show-alpha` 默认 `true`，显示透明度设置面板；关闭后色值不含透明度。
- `default-color` 设置默认色值（4.17.7+），初始值为空时展示面板显示该颜色。
- `colors` 自定义颜色列表，配合 `type="hex"` 使用官方示例较多。
- `show-eye-dropper` 显示取色器（4.4.0+，依赖浏览器 EyeDropper API）；`show-color-extractor`、`show-quick` 默认 `true`，分别控制取色器面板与快捷选择面板。
- `clearable` 有值时显示清除按钮，`readonly` 只读，`disabled` 禁用，`click-to-copy` 默认 `true` 点击色值自动复制到剪贴板。
- 顶层 `placement`、`z-index`、`transfer`、`popup-class-name` 已废弃，请使用 `popup-config` 对应字段（`popup-config.placement`、`defaultPlacement` 值域 `top`、`bottom`）。
- `size` 值域 `xlarge/large/default/medium/small/mini`。
- 事件 `change`（`{ value, $event }`）、`clear`（`{ $event }`）。
- 全局 `VxeUI.color.lighten/darken` 等方法可对色值做加深、变浅处理。
- 易混：选择图标使用 `vxe-icon-picker`。

## 最小示例

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" clearable></vxe-color-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

## 关键用法模式

### 1. 基础用法（清除按钮）

`v-model` 绑定色值字符串，`clearable` 有值时显示清除按钮：

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" clearable></vxe-color-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 2. 颜色类型 hex 与 rgb

`type` 设为 `hex` 或 `rgb`（默认 `rgb`），配合 `show-alpha` 控制透明度面板：

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" type="rgb" :show-alpha="false" clearable></vxe-color-picker>
    <div>{{ val1 }}</div>
    <vxe-color-picker v-model="val2" type="rgb" show-alpha clearable></vxe-color-picker>
    <div>{{ val2 }}</div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('rgb(0, 0, 139, 0.8)')
</script>
```

### 3. 颜色列表与默认色值

`colors` 自定义颜色列表，`default-color` 设置默认色值（4.17.7+）：

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" :colors="colorList" type="hex" clearable></vxe-color-picker>
    <vxe-color-picker v-model="val2" default-color="#e8f3ff" clearable></vxe-color-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const colorList = ref([
  '#DC143C', '#FF1493', '#FF00FF', '#9932CC', '#6A5ACD',
  '#0000FF', '#00008B', '#778899', '#1E90FF', '#00BFFF',
  '#5F9EA0', '#00FFFF', '#008080', '#7FFFAA', '#3CB371',
  '#8FBC8F', '#008000', '#7CFC00', '#556B2F', '#FFFFE0',
  '#FFFF00', '#808000', '#EEE8AA', '#FFD700', '#FFA500',
  '#FF4500', '#FA8072', '#FF0000', '#800000', '#C0C0C0'
])
</script>
```

### 4. 取色器

`show-eye-dropper` 显示取色器（4.4.0+）：

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" type="rgb" show-eye-dropper clearable></vxe-color-picker>
    <vxe-color-picker v-model="val2" :colors="colorList" type="hex" show-eye-dropper clearable></vxe-color-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('#FF00FF')
const colorList = ref([
  '#DC143C', '#FF1493', '#FF00FF', '#9932CC', '#6A5ACD',
  '#0000FF', '#00008B', '#778899', '#1E90FF', '#00BFFF',
  '#5F9EA0', '#00FFFF', '#008080', '#7FFFAA', '#3CB371',
  '#8FBC8F', '#008000', '#7CFC00', '#556B2F', '#FFFFE0',
  '#FFFF00', '#808000', '#EEE8AA', '#FFD700', '#FFA500',
  '#FF4500', '#FA8072', '#FF0000', '#800000', '#C0C0C0'
])
</script>
```

### 5. 尺寸大小

`size` 设置尺寸，值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1"></vxe-color-picker>
    <vxe-color-picker v-model="val2" size="medium"></vxe-color-picker>
    <vxe-color-picker v-model="val3" size="small"></vxe-color-picker>
    <vxe-color-picker v-model="val4" size="mini"></vxe-color-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('rgb(255,0,0)')
const val2 = ref('rgba(255,0,0,1)')
const val3 = ref('#ff0000')
const val4 = ref('#ff0000')
</script>
```

### 6. 全局颜色工具方法

使用全局 `VxeUI.color.lighten/darken` 等方法处理色值（官方示例用 `lighten` 变浅）：

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" clearable></vxe-color-picker>
    <div>
      <span :style="{background: val1}">{{ val1 }}</span>
      <vxe-icon name="arrow-double-right"></vxe-icon>
      <span :style="{background: txt1}">{{ txt1 }}</span>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, computed } from 'vue'
import { VxeUI } from 'vxe-pc-ui'

const val1 = ref('#5467D6')

const txt1 = computed(() => {
  return VxeUI.color.lighten(val1.value, 10)
})
</script>
```

## API

### vxe-color-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| default-color | string |  |  | 4.17.7 | 默认值 |
| clearable | boolean | false |  |  | 当有值时，是否在右侧显示清除按钮 |
| type | string | rgb | hex,rgb |  | 颜色类型，支持 hex 和 rgb |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| class-name | string |  |  |  | 给展示选择器附加 className |
| popup-class-name | string |  |  |  | 请使用 popup-config.className |
| colors | any[] |  |  |  | 颜色列表 |
| show-alpha | boolean | true |  |  | 是否显示透明度设置面板 |
| show-eye-dropper | boolean | false |  | 4.4.0 | 显示取色器 |
| show-color-extractor | boolean | true |  |  | 是否显示取色器面板 |
| show-quick | boolean | true |  |  | 是否显示快捷选择颜色面板 |
| readonly | boolean | false |  |  | 是否只读 |
| disabled | boolean | false |  |  | 是否禁用 |
| click-to-copy | boolean | true |  |  | 是否允许点击当前颜色按钮，自动将色值复制到剪贴板 |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |
| z-index | number |  |  | 4.9.21 | 请使用 popup-config.placement |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |
| popup-config | VxeColorPickerPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |

### vxe-color-picker Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| clear |  | { $event } |  |  | 在点击右侧清除按钮时触发该事件 |
