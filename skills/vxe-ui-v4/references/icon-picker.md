---
name: vxe-icon-picker
description: 基于 vxe-pc-ui 的 Vue 3 图标选择器代码。当用户要求从图标列表中选择图标时使用，支持图标列表（icons）、图标标题（show-icon-title）、清除（clearable）、搜索（filterable、filter-config）、只读（readonly）及面板宽高（popup-config.width、popup-config.height）。不适用于颜色选择（使用 vxe-color-picker）。
---

# vxe-icon-picker 图标选择器

用于从图标列表中选择图标。

命名约定与易混点：

- `v-model` 绑定图标类名字符串（如 `vxe-icon-home`），图标列表项简写时组件会自动加 `vxe-icon-` 前缀（官方字符串列表示例用 `'home'`，对象列表示例用 `'vxe-icon-home'`）。
- `icons` 支持字符串数组或对象数组（`{ icon, title, iconRender }`）；默认继承 `VxeUI.setConfig({ iconPicker: { icons: [...] } })` 的全局图标列表。
- `show-icon-title` 显示图标标题（配合带 `title` 的对象列表或字符串列表）。
- `filterable` 启用搜索（4.15.14+），`filter-config.filterMethod` 自定义查找方法（`({ searchValue, option, value }) => boolean`）。
- `clearable` 清除按钮，`readonly` 只读，`disabled` 禁用。
- `popup-config` 配置面板：`width`、`height`、`maxHeight`、`chunkSize`（每块显示图标数，4.15.14+）、`chunkWidth`、`placement`、`trigger`（`default`、`icon`、`manual`）、`transfer`（嵌入表格或弹窗被遮挡时设为 `true`）等；顶层 `placement`、`z-index`、`transfer`、`popup-class-name` 已废弃。
- `size` 值域 `xlarge/large/default/medium/small/mini`。
- 事件 `change`（`{ value, $event }`）、`clear`（`{ $event }`）。
- 易混：选择颜色使用 `vxe-color-picker`；展示单个图标使用 `vxe-icon`。

## 最小示例

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

## 关键用法模式

### 1. 基础用法（图标列表）

`icons` 传字符串数组（简写，自动加 `vxe-icon-` 前缀），`clearable` 显示清除按钮：

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('vxe-icon-comment')
const iconList = ref<VxeIconPickerPropTypes.Icons>([
  'home',
  'company',
  'comment',
  'setting',
  'send',
  'envelope',
  'envelope-open'
])
</script>
```

### 2. 对象列表与图标标题

`icons` 传对象数组（`icon`、`title`），`show-icon-title` 显示图标标题：

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" show-icon-title clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('vxe-icon-comment')
const iconList = ref<VxeIconPickerPropTypes.Icons>([
  { icon: 'vxe-icon-home', title: 'home' },
  { icon: 'vxe-icon-company', title: 'company' },
  { icon: 'vxe-icon-comment', title: 'comment' },
  { icon: 'vxe-icon-setting', title: 'setting' },
  { icon: 'vxe-icon-send', title: 'send' },
  { icon: 'vxe-icon-envelope', title: 'envelope' },
  { icon: 'vxe-icon-envelope-open', title: 'envelope-open' }
])
</script>
```

### 3. 图标颜色样式

图标字符串列表后可附加自定义类名，配合样式改变图标颜色（官方示例用附加类名 + scss）：

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const iconList = ref([
  'home my-icon-red', 'company my-icon-blue', 'comment my-icon-orange', 'setting my-icon-green', 'send', 'envelope', 'envelope-open', 'bell', 'search', 'print', 'pc', 'goods', 'chart-line', 'edit', 'delete', 'save', 'sunny', 'rmb', 'usd', 'user'
])
</script>

<style lang="scss">
.my-icon-red {
  color: red;
}
.my-icon-blue {
  color: blue;
}
.my-icon-orange {
  color: orange;
}
.my-icon-green {
  color: green;
}
</style>
```

### 4. 搜索

`filterable` 启用搜索（4.15.14+），配合 `popup-config.width` 展示搜索面板；`filter-config.filterMethod` 可自定义查找方法：

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :popup-config="popupConfig" show-icon-title filterable clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const popupConfig = reactive<VxeIconPickerPropTypes.PopupConfig>({
  width: 400
})
</script>
```

### 5. 面板宽高

`popup-config.width`、`height` 自定义面板尺寸：

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :popup-config="popupConfig" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const popupConfig = reactive<VxeIconPickerPropTypes.PopupConfig>({
  width: 500,
  height: 400
})
</script>
```

### 6. 只读模式

`readonly` 只读（不能修改，仅可查看），配合 `vxe-switch` 切换（官方示例）：

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-icon-picker v-model="val1" :readonly="isReadonly" clearable></vxe-icon-picker>

    <div>
      <span>查看：</span>
      <i :class="val1"></i>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isReadonly = ref(false)
const val1 = ref('')
</script>
```

### 7. 尺寸大小

`size` 设置尺寸，值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1"></vxe-icon-picker>
    <vxe-icon-picker v-model="val2" size="medium"></vxe-icon-picker>
    <vxe-icon-picker v-model="val3" size="small"></vxe-icon-picker>
    <vxe-icon-picker v-model="val4" size="mini"></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('vxe-icon-home')
const val2 = ref('vxe-icon-home')
const val3 = ref('vxe-icon-home')
const val4 = ref('vxe-icon-home')
</script>
```

## API

### vxe-icon-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| clearable | boolean | false |  |  | 当有值时，是否在右侧显示清除按钮 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| filterable | boolean | false |  | 4.15.14 | 是否启用过滤功能 |
| filter-config | any |  |  | 4.15.14 | 搜索配置项 |
| filter-config.filterMethod | ({ searchValue, option, value }) => boolean |  |  |  | 自定义查找方法 |
| icons | string[] \| object[] | 继承 setConfig.iconPicker.icons |  |  | 自定义图标列表 |
| icons[].icon | string |  |  |  | 图标名称 |
| icons[].title | string |  |  |  | 图标标题 |
| icons[].iconRender |  |  |  | 4.7.3 | 图标渲染器配置项 |
| icons[].iconRender.name | string |  |  |  | 渲染器名称 |
| icons[].iconRender.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |
| icons[].iconRender.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |
| class-name | string |  |  |  | 附加 className |
| popup-class-name | string |  |  |  | 请使用 popup-config.className |
| show-icon-title | boolean | false |  |  | 是否显示图标的标题 |
| readonly | boolean | false |  |  | 是否只读 |
| disabled | boolean | false |  |  | 是否禁用 |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |
| z-index | number |  |  | 4.9.21 | 请使用 popup-config.placement |
| popup-config | VxeIconPickerPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |
| popup-config.width | number, string |  |  |  | 宽度 |
| popup-config.height | number, string |  |  |  | 高度 |
| popup-config.maxHeight | number, string |  |  | 4.15.14 | 最大高度 |
| popup-config.chunkSize | number | 4 |  | 4.15.14 | 分块显示多少个图标 |
| popup-config.chunkWidth | number |  |  | 4.16.5 | 每个图标的宽度 |
| popup-config.zIndex | number |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |

### vxe-icon-picker Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| clear |  | { $event } |  |  | 在点击右侧清除按钮时触发该事件 |
