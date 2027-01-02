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

### 1. 基础

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" size="xlarge"></vxe-icon-picker>
    <vxe-icon-picker v-model="val2" size="large"></vxe-icon-picker>
    <vxe-icon-picker v-model="val3"></vxe-icon-picker>
    <vxe-icon-picker v-model="val4" size="medium"></vxe-icon-picker>
    <vxe-icon-picker v-model="val5" size="small"></vxe-icon-picker>
    <vxe-icon-picker v-model="val6" size="mini"></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('vxe-icon-home')
const val2 = ref('vxe-icon-home')
const val3 = ref('vxe-icon-home')
const val4 = ref('vxe-icon-home')
const val5 = ref('vxe-icon-home')
const val6 = ref('vxe-icon-home')
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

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

#### 只读

**只读**：通过 `readonly` 开启只读状态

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

#### 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-switch v-model="isDisabled"></vxe-switch>
    <vxe-icon-picker v-model="val1" :disabled="isDisabled"></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isDisabled = ref(false)
const val1 = ref('')
</script>
```

#### 内置图标

**内置图标**：支持内置图标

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

**自定义图标配置**：通过自定义图标配置实现个性化展示，可按需替换默认渲染内容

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
  { icon: 'vxe-icon-home', title: 'home' },
  { icon: 'vxe-icon-company', title: 'company' },
  { icon: 'vxe-icon-comment', title: 'comment' },
  { icon: 'vxe-icon-setting', title: 'setting' },
  { icon: 'vxe-icon-send', title: 'send' },
  { icon: 'vxe-icon-envelope', title: 'henvelopeome' },
  { icon: 'vxe-icon-envelope-open', title: 'envelope-open' }
])
</script>
```

#### 自定义图标

**自定义图标**：也可以使用任意自定义的 class 图标

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('vxe-icon-comment')
const iconList = ref([
  { icon: 'vxe-icon-home' },
  { icon: 'vxe-icon-company' },
  { icon: 'vxe-icon-comment' },
  { icon: 'vxe-icon-setting' },
  { icon: 'vxe-icon-send' },
  { icon: 'vxe-icon-envelope' },
  { icon: 'vxe-icon-envelope-open' }
])
</script>
```

#### 显示图标标题

**显示图标标题**：显示图标标题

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

**自定义图标配置**：通过自定义图标配置实现个性化展示，可按需替换默认渲染内容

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
  { icon: 'vxe-icon-envelope', title: 'henvelopeome' },
  { icon: 'vxe-icon-envelope-open', title: 'envelope-open' }
])
</script>
```

#### 图标颜色

**图标颜色**：通过自定义图标类名与 CSS 样式实现图标颜色

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const iconList = ref<VxeIconPickerPropTypes.Icons>([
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

### 2. 可搜索

#### 可搜索

**可搜索**：演示 `icon-picker` 的可搜索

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

#### 自定义查找方法

**自定义查找方法**：通过 `filter-config`.`filterMethod` 实现自定义搜索方法，可按需过滤图标列表

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :popup-config="popupConfig" :filter-config="filterConfig" show-icon-title filterable clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const popupConfig = reactive<VxeIconPickerPropTypes.PopupConfig>({
  width: 400
})
const filterConfig = reactive<VxeIconPickerPropTypes.FilterConfig>({
  filterMethod ({ option, searchValue }) {
    // 实现精确查找
    return option.icon === searchValue
  }
})
</script>
```

### 3. 面板设置

#### 宽高

**宽高**：演示 `icon-picker` 的面板宽高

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

#### 展示数量

**展示数量**：通过 `popup-config`.`chunkSize` 来设置每行显示数量

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" :popup-config="popupConfig" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const popupConfig = reactive<VxeIconPickerPropTypes.PopupConfig>({
  chunkSize: 8,
  width: 800,
  height: 500
})
const iconList = ref<VxeIconPickerPropTypes.Icons>(['add', 'add-sub', 'add-user', 'add-users', 'align-center', 'align-left', 'align-right', 'alipay', 'arrow-double-left', 'arrow-double-right', 'arrow-down', 'arrow-left', 'arrow-right', 'arrow-up', 'arrows-down', 'arrows-left', 'arrows-right', 'arrows-up', 'association-form', 'bell', 'bell-fill', 'bottom', 'calendar', 'caret-down', 'caret-left', 'caret-right', 'caret-up', 'carousel', 'chart-bar-x', 'chart-bar-y', 'chart-line', 'chart-pie', 'chart-radar', 'chat', 'chat-fill', 'check', 'checkbox-checked', 'checkbox-checked-fill', 'checkbox-indeterminate-fill', 'checkbox-unchecked', 'checkbox-unchecked-fill', 'click-button', 'close', 'cloud-download', 'cloud-upload', 'cloudy', 'code', 'comment', 'company', 'copy', 'custom-column', 'cut', 'delete', 'delete-fill', 'dot', 'download', 'drag-handle', 'dropper', 'edit', 'ellipsis-h', 'ellipsis-v', 'empty', 'end-page', 'envelope', 'envelope-fill', 'envelope-open', 'envelope-open-fill', 'error-circle', 'error-circle-fill', 'exclamation', 'eye-fill', 'eye-fill-close', 'feedback', 'file', 'file-excel', 'file-image', 'file-markdown', 'file-pdf', 'file-ppt', 'file-txt', 'file-word', 'file-zip', 'fixed-left', 'fixed-left-fill', 'fixed-right', 'fixed-right-fill', 'flag', 'flag-fill', 'flow-branch', 'folder', 'folder-open', 'fullscreen', 'funnel', 'funnel-clear', 'gitee-fill', 'github-fill', 'goods', 'goods-fill', 'grouping', 'heavy-rain', 'home', 'home-fill', 'home-page', 'indicator', 'info-circle', 'info-circle-fill', 'information', 'input', 'language-switch', 'layout', 'lightning', 'link', 'location', 'location-fill', 'lock', 'lock-fill', 'maximize', 'menu', 'menu-fold', 'menu-unfold', 'merge-cells', 'message-fill', 'microphone', 'microphone-fill', 'minimize', 'minus', 'mobile', 'moon', 'no-drop', 'notice-left-fill', 'notice-right-fill', 'num-list', 'number', 'paste', 'pc', 'pct-1-1', 'pct-full', 'picture', 'picture-fill', 'platform', 'print', 'print-batch', 'question', 'question-circle', 'question-circle-fill', 'radio-checked', 'radio-checked-fill', 'radio-unchecked', 'radio-unchecked-fill', 'recover', 'refresh', 'repeat', 'rich-text', 'rmb', 'rotate-left', 'rotate-right', 'row-col', 'save', 'search', 'search-zoom-in', 'search-zoom-out', 'select', 'send', 'send-fill', 'service', 'setting', 'setting-fill', 'share', 'share-fill', 'signature', 'slider', 'sort', 'sort-alpha-asc', 'sort-alpha-desc', 'sort-asc', 'sort-desc', 'sort-numeric-asc', 'sort-numeric-desc', 'spinner', 'square', 'square-caret-right', 'square-caret-right-fill', 'square-checked', 'square-checked-fill', 'square-close', 'square-close-fill', 'square-down', 'square-down-fill', 'square-fill', 'square-left', 'square-left-fill', 'square-minus', 'square-minus-fill', 'square-plus', 'square-plus-fill', 'square-plus-square', 'square-right', 'square-right-fill', 'square-square', 'square-up', 'square-up-fill', 'star', 'star-fill', 'star-half', 'subtable', 'success-circle', 'success-circle-fill', 'sunny', 'swap', 'swap-down', 'swap-left', 'swap-right', 'swap-up', 'switch', 'table', 'tabs', 'tag', 'text', 'textarea', 'time', 'top', 'tree-select', 'undo', 'unlock', 'unlock-fill', 'upload', 'usd', 'user', 'user-fill', 'values', 'voice', 'voice-fill', 'warning-circle', 'warning-circle-fill', 'warning-triangle', 'warning-triangle-fill', 'wechat', 'zoom-in', 'zoom-out'])
</script>
```

**图标宽度**：通过 `popup-config`.`chunkWidth` 设置图标宽度来控制显示数量

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" :popup-config="popupConfig" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const popupConfig = reactive<VxeIconPickerPropTypes.PopupConfig>({
  chunkWidth: 100,
  width: 800,
  height: 500
})
const iconList = ref<VxeIconPickerPropTypes.Icons>(['add', 'add-sub', 'add-user', 'add-users', 'align-center', 'align-left', 'align-right', 'alipay', 'arrow-double-left', 'arrow-double-right', 'arrow-down', 'arrow-left', 'arrow-right', 'arrow-up', 'arrows-down', 'arrows-left', 'arrows-right', 'arrows-up', 'association-form', 'bell', 'bell-fill', 'bottom', 'calendar', 'caret-down', 'caret-left', 'caret-right', 'caret-up', 'carousel', 'chart-bar-x', 'chart-bar-y', 'chart-line', 'chart-pie', 'chart-radar', 'chat', 'chat-fill', 'check', 'checkbox-checked', 'checkbox-checked-fill', 'checkbox-indeterminate-fill', 'checkbox-unchecked', 'checkbox-unchecked-fill', 'click-button', 'close', 'cloud-download', 'cloud-upload', 'cloudy', 'code', 'comment', 'company', 'copy', 'custom-column', 'cut', 'delete', 'delete-fill', 'dot', 'download', 'drag-handle', 'dropper', 'edit', 'ellipsis-h', 'ellipsis-v', 'empty', 'end-page', 'envelope', 'envelope-fill', 'envelope-open', 'envelope-open-fill', 'error-circle', 'error-circle-fill', 'exclamation', 'eye-fill', 'eye-fill-close', 'feedback', 'file', 'file-excel', 'file-image', 'file-markdown', 'file-pdf', 'file-ppt', 'file-txt', 'file-word', 'file-zip', 'fixed-left', 'fixed-left-fill', 'fixed-right', 'fixed-right-fill', 'flag', 'flag-fill', 'flow-branch', 'folder', 'folder-open', 'fullscreen', 'funnel', 'funnel-clear', 'gitee-fill', 'github-fill', 'goods', 'goods-fill', 'grouping', 'heavy-rain', 'home', 'home-fill', 'home-page', 'indicator', 'info-circle', 'info-circle-fill', 'information', 'input', 'language-switch', 'layout', 'lightning', 'link', 'location', 'location-fill', 'lock', 'lock-fill', 'maximize', 'menu', 'menu-fold', 'menu-unfold', 'merge-cells', 'message-fill', 'microphone', 'microphone-fill', 'minimize', 'minus', 'mobile', 'moon', 'no-drop', 'notice-left-fill', 'notice-right-fill', 'num-list', 'number', 'paste', 'pc', 'pct-1-1', 'pct-full', 'picture', 'picture-fill', 'platform', 'print', 'print-batch', 'question', 'question-circle', 'question-circle-fill', 'radio-checked', 'radio-checked-fill', 'radio-unchecked', 'radio-unchecked-fill', 'recover', 'refresh', 'repeat', 'rich-text', 'rmb', 'rotate-left', 'rotate-right', 'row-col', 'save', 'search', 'search-zoom-in', 'search-zoom-out', 'select', 'send', 'send-fill', 'service', 'setting', 'setting-fill', 'share', 'share-fill', 'signature', 'slider', 'sort', 'sort-alpha-asc', 'sort-alpha-desc', 'sort-asc', 'sort-desc', 'sort-numeric-asc', 'sort-numeric-desc', 'spinner', 'square', 'square-caret-right', 'square-caret-right-fill', 'square-checked', 'square-checked-fill', 'square-close', 'square-close-fill', 'square-down', 'square-down-fill', 'square-fill', 'square-left', 'square-left-fill', 'square-minus', 'square-minus-fill', 'square-plus', 'square-plus-fill', 'square-plus-square', 'square-right', 'square-right-fill', 'square-square', 'square-up', 'square-up-fill', 'star', 'star-fill', 'star-half', 'subtable', 'success-circle', 'success-circle-fill', 'sunny', 'swap', 'swap-down', 'swap-left', 'swap-right', 'swap-up', 'switch', 'table', 'tabs', 'tag', 'text', 'textarea', 'time', 'top', 'tree-select', 'undo', 'unlock', 'unlock-fill', 'upload', 'usd', 'user', 'user-fill', 'values', 'voice', 'voice-fill', 'warning-circle', 'warning-circle-fill', 'warning-triangle', 'warning-triangle-fill', 'wechat', 'zoom-in', 'zoom-out'])
</script>
```

### 4. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" permission-code="HomePage" title="有权限"></vxe-icon-picker>
    <vxe-icon-picker v-model="val2" permission-code="AddUserBtn1" title="权限被禁用"></vxe-icon-picker>
    <vxe-icon-picker v-model="val3" permission-code="UserDownloadPage" title="无权限显示"></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('vxe-icon-home')
const val2 = ref('vxe-icon-home')
const val3 = ref('vxe-icon-home')
</script>
```

### 5. 空状态
**空状态**：通过 `empty-text` 设置空图标时显示的文字，或通过 #empty 插槽自定义空数据模板

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="[]" empty-text="暂无图标" style="margin-bottom: 8px;"></vxe-icon-picker>
    <vxe-icon-picker v-model="val2" :icons="[]">
      <template #empty>
        <div>自定义空数据模板</div>
      </template>
    </vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
</script>
```

## 扩展插件（官方）

官方扩展插件示例取自官方文档仓库 `other4`，按目标组件归集；每个插件先给出安装要点，再按官方导航分组给出场景示例。示例一律照抄官方编译产物（TS 版），不重写语法。

### 使用第三方 iconfont 图标（other-iconfont）

#### Font class

**icon-picker**

支持使用任意第三方字体图标，例如 iconfont ，在官网创建图标后，引入对应的 Font class 的 css 文件。

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('mytesticonfont mytest-customer-outline')
const iconList = ref<VxeIconPickerPropTypes.Icons>([
  { icon: 'mytesticonfont mytest-assets-2' },
  { icon: 'mytesticonfont mytest-carrier-management-outline' },
  { icon: 'mytesticonfont mytest-assets' },
  { icon: 'mytesticonfont mytest-switch' },
  { icon: 'mytesticonfont mytest-camera' },
  { icon: 'mytesticonfont mytest-Clear' },
  { icon: 'mytesticonfont mytest-closure' },
  { icon: 'mytesticonfont mytest-link' },
  { icon: 'mytesticonfont mytest-ransmission' },
  { icon: 'mytesticonfont mytest-calendar' },
  { icon: 'mytesticonfont mytest-customer-outline' },
  { icon: 'mytesticonfont mytest-search' },
  { icon: 'mytesticonfont mytest-Telephone' }
])
</script>
```

#### Symbol

**icon-picker**

支持使用任意第三方字体图标，例如 iconfont ，在官网创建图标后，引入对应的 Symbol 的 js 文件。

```vue
<template>
  <div>
    <vxe-icon-picker v-model="val1" :icons="iconList" clearable></vxe-icon-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeIconPickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('mytest-customer-outline')
const iconList = ref<VxeIconPickerPropTypes.Icons>([
  { icon: 'mytest-assets-2', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-carrier-management-outline', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-assets', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-switch', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-camera', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-Clear', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-closure', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-link', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-ransmission', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-calendar', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-customer-outline', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-search', iconRender: { name: 'MytestIconfontSymbol' } },
  { icon: 'mytest-Telephone', iconRender: { name: 'MytestIconfontSymbol' } }
])
</script>
```

## API

### vxe-icon-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |  |
| clearable | boolean | false |  |  | 当有值时，是否在右侧显示清除按钮 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| filterable | boolean | false |  | 4.15.14 | 是否启用过滤功能 |  |
| filter-config | any |  |  | 4.15.14 | 搜索配置项 |  |
| filter-config.filterMethod | ({ searchValue, option, value }) => boolean |  |  |  | 自定义查找方法 |  |
| icons | string[] \| object[] | 继承 setConfig.iconPicker.icons |  |  | 自定义图标列表 |  |
| icons[].icon | string |  |  |  | 图标名称 |  |
| icons[].title | string |  |  |  | 图标标题 |  |
| icons[].iconRender |  |  |  | 4.7.3 | 图标渲染器配置项 |  |
| icons[].iconRender.name | string |  |  |  | 渲染器名称 |  |
| icons[].iconRender.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |  |
| icons[].iconRender.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |  |
| class-name | string |  |  |  | 附加 className |  |
| popup-class-name | string |  |  |  | 不建议使用，请使用 popup-config.className | ⚠️不建议使用 |
| show-icon-title | boolean | false |  |  | 是否显示图标的标题 |  |
| readonly | boolean | false |  |  | 是否只读 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| placement | string | bottom | top, bottom |  | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| z-index | number |  |  | 4.9.21 | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| popup-config | VxeIconPickerPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.width | number, string |  |  |  | 宽度 |  |
| popup-config.height | number, string |  |  |  | 高度 |  |
| popup-config.maxHeight | number, string |  |  | 4.15.14 | 最大高度 |  |
| popup-config.chunkSize | number | 4 |  | 4.15.14 | 分块显示多少个图标 |  |
| popup-config.chunkWidth | number |  |  | 4.16.5 | 每个图标的宽度 |  |
| popup-config.zIndex | number |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |  |
| transfer | boolean | false |  |  | 不建议使用，请使用 popup-config.transfer | ⚠️不建议使用 |
| empty-text | string |  |  | 4.22.3 | 当没有图标时，显示的文字 |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-icon-picker Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| empty |  | {} |  | 4.22.3 | 自定义空数据时显示模板 |

### vxe-icon-picker Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| clear |  | { $event } |  |  | 在点击右侧清除按钮时触发该事件 |
