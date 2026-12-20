---
name: vxe-form-design
description: 基于 vxe-design 的 Vue 3 表单设计器代码。当用户要求使用 vxe-form-design 创建零代码拖拉拽表单设计器时使用，支持自定义控件分组（widgets）、样式设置面板（show-style-setting）、PC/移动端设计（show-pc、show-mobile）、右键菜单（menu-config）及通过 getConfig/loadConfig 生成与加载表单 JSON，配套渲染视图组件 vxe-form-view。不适用于普通表单渲染（使用 vxe-form）。注意：组件与类型来自独立的 vxe-design 包。
---

# vxe-form-design 表单设计器

vxe-design 提供的零代码表单设计器，拖拉拽直接生成表单 JSON 数据，配套渲染视图组件 vxe-form-view 生成可交互表单。

命名约定与易混点：

- **组件与类型来自独立包 `vxe-design`（不是 `vxe-pc-ui`）**：类型用 `VxeFormDesignPropTypes`、`VxeFormDesignInstance`、`VxeFormViewPropTypes` 从 `vxe-design` 导入；需 `import VxeUIDesign from 'vxe-design'` 并 `app.use(VxeUIDesign)`，样式引入 `vxe-design/lib/style.css`。
- `widgets` 设置控件分组列表：分组用 `group`（内置分组，如 `'base'`）或 `customGroup`（自定义分组名）二者其一，`children` 为控件名数组（如 `'VxeInput'`、`'VxeSelect'`）。
- `height` 设置设计器高度（默认 400）。
- `show-style-setting` 显示样式设置面板；`show-pc`（默认 `true`）、`show-mobile`（默认 `false`）分别控制 PC 端、移动端设计区。
- 通过组件 ref 调用实例方法：`getConfig()` 获取当前表单 JSON，`loadConfig(config)` 加载表单配置。
- 配套渲染视图组件为 `vxe-form-view`（根据表单 JSON 生成表单），不要与 `vxe-form` 混淆。
- 示例中的 `vxe-button` 为 vxe-pc-ui 辅助组件（需另行安装 vxe-pc-ui），非本设计器必需。

## 最小示例

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

## 关键用法模式

### 1. 基础用法

通过 `widgets` 指定可用控件分组、`height` 设置高度，用 ref 调用 `getConfig()` 输出表单 JSON：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput',
      'VxeSelect'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

### 2. 自定义控件分组

分组用 `customGroup` 自定义名称（替代内置 `group`），按用途归类控件：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    customGroup: '输入控件',
    children: [
      'VxeInput'
    ]
  },
  {
    customGroup: '下拉控件',
    children: [
      'VxeSelect'
    ]
  },
  {
    customGroup: '开关控件',
    children: [
      'VxeSwitch'
    ]
  }
])
</script>
```

### 3. 样式设置面板

加 `show-style-setting` 开启样式设置面板，可调整控件样式：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" show-style-setting></vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput',
      'VxeSelect'
    ]
  }
])
</script>
```

### 4. PC 端与移动端设计

`show-pc`（默认 `true`）与 `show-mobile`（默认 `false`）控制设计区；开启 `show-mobile` 后可同时设计 PC 与移动端：

```vue
<template>
  <div>
    <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" show-mobile></vxe-form-design>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput',
      'VxeDatePicker'
    ]
  }
])
</script>
```

### 5. 生成表单视图

设计器产出表单 JSON 后，交给配套渲染视图组件 `vxe-form-view`（类型 `VxeFormViewPropTypes.Config` 来自 `vxe-design`）生成可交互表单：

```vue
<template>
  <div>
    <vxe-form-design ref="formDesignRef" :height="800" show-style-setting></vxe-form-design>
    <vxe-button status="success" @click="formViewEvent">点击生成表单</vxe-button>
    <vxe-form-view v-model="formData" :config="designConfig"></vxe-form-view>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignInstance, VxeFormViewPropTypes } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()
const designConfig = ref<VxeFormViewPropTypes.Config>()
const formData = ref()

const formViewEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    designConfig.value = $formDesign.getConfig()
  }
}
</script>
```

也可用 `loadConfig(config)` 反向加载一份已有的表单配置（配置结构即 `getConfig()` 的输出）。

## API

### vxe-form-design Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| size | string |  | "small" \| "medium" \| "mini" |  | 尺寸 |
| height | number \| string | 400 |  |  | 高度 |
| widgets | any[] |  |  |  | 自定义控件分组列表 |
| widgets[].group |  |  |  |  | 使用内置分组 |
| widgets[].customGroup |  |  |  |  | 自定义分组名称 |
| widgets[].children | string[] |  |  |  | 控件列表 |
| show-pc | boolean | true |  |  | 显示电脑端设计 |
| show-mobile | boolean | false |  |  | 显示移动端设计 |
| show-style-setting | boolean | false |  | 4.1.0 | 是否显示样式设置面板 |
| form-render | any |  |  |  | 表单渲染 |
| form-render.name | string |  |  |  | 名称 |
| menu-config | VxeFormDesignPropTypes.MenuConfig |  |  | 4.12.1 | 右键菜单配置项 |
| menu-config.enabled | boolean | false |  |  | 是否启用 |
| menu-config.options |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 4.21.26 |  |
| menu-config.options.prefixConfig |  |  |  |  |  |
| menu-config.options.prefixConfig.icon | string |  |  |  |  |
| menu-config.options.prefixConfig.content | string |  |  |  |  |
| menu-config.options.prefixConfig.className | string |  |  |  |  |
| menu-config.options.prefixIcon | string |  |  |  |  |
| menu-config.options.suffixConfig |  |  |  |  |  |
| menu-config.options.suffixConfig.icon | string |  |  |  |  |
| menu-config.options.suffixConfig.content | string |  |  |  |  |
| menu-config.options.suffixConfig.className | string |  |  |  |  |
| menu-config.options.suffixIcon | string |  |  |  |  |
| menu-config.options.className | string |  |  |  |  |
| menu-config.options.loading | boolean | false |  |  |  |
| menu-config.options.visible | boolean | true |  |  |  |
| menu-config.options.disabled | boolean | false |  |  |  |
| menu-config.options.children | array |  |  |  |  |
| menu-config.options.children[].code | string |  |  |  |  |
| menu-config.options.children[].name | string |  |  |  |  |
| menu-config.options.children[].permissionCode | string |  |  | 4.21.26 |  |
| menu-config.options.children[].prefixConfig |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.icon | string |  |  |  |  |
| menu-config.options.children[].prefixConfig.content | string |  |  |  |  |
| menu-config.options.children[].prefixConfig.className | string |  |  |  |  |
| menu-config.options.children[].prefixIcon | string |  |  |  |  |
| menu-config.options.children[].suffixConfig |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.icon | string |  |  |  |  |
| menu-config.options.children[].suffixConfig.content | string |  |  |  |  |
| menu-config.options.children[].suffixConfig.className | string |  |  |  |  |
| menu-config.options.children[].suffixIcon | string |  |  |  |  |
| menu-config.options.children[].className | string |  |  |  |  |
| menu-config.options.children[].loading | boolean | false |  |  |  |
| menu-config.options.children[].visible | boolean | true |  |  |  |
| menu-config.options.children[].disabled | boolean | false |  |  |  |
| menu-config.options.children[].params | any |  |  |  |  |
| menu-config.options.children[].slots |  |  |  |  |  |
| menu-config.options.children[].slots.content |  | { option } |  |  |  |
| menu-config.options.params | any |  |  |  |  |
| menu-config.options.slots |  |  |  |  |  |
| menu-config.options.slots.content |  | { option } |  |  |  |
| menu-config.visibleMethod | ({ widget, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |

### vxe-form-design Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | {} |  | 4.0.2 | 自定义标题的模板 |
| title-prefix |  | {} |  | 4.0.2 | 自定义标题前缀模板 |
| title-suffix |  | {} |  | 4.0.2 | 自定义标题后缀模板 |
| header |  | {} |  |  | 自定义头部模板 |

### vxe-form-design Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| widget-click |  | { widget, $event } |  | 4.1.0 | 点击选中控件设会触发该事件 |
| widget-add |  | { newWidget, $event } |  | 4.1.0 | 点击新增控件设会触发该事件 |
| widget-copy |  | { widget, newWidget, $event } |  | 4.1.0 | 点击复制控件设会触发该事件 |
| widget-remove |  | { widget, $event } |  | 4.1.0 | 点击删除控件设会触发该事件 |
| widget-drag |  | { widget, $event } |  | 4.1.0 | 拖拽控件设会触发该事件 |
| widget-menu |  | { widget, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，控件被鼠标右键时触发该事件 |
| menu-click |  | { widget, menu, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

### vxe-form-design Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getConfig() |  |  |  |  | 获取配置 |
| loadConfig(config) |  |  |  |  |  |
| clearConfig() |  |  |  |  | 清除配置 |
| openStyleSetting() |  |  |  |  | 手动打开样式设置面板 |
| refreshPreviewView() |  |  |  |  | 手动刷新预览视图 |

### vxe-form-view Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| config | any |  |  |  | 设计器配置 |
| readonly | boolean | false |  |  | 设置表单为只读状态，所有被支持的控件会默认继承该属性，在只读模式中，校验功能将被不会生效 |
| disabled | boolean | false |  |  | 设置表单为禁用状态，所有被支持的控件会默认继承该属性，在禁用模式中，校验功能是有效的 |
| view-render | boolean | true |  |  | 视图渲染 |
| view-render.name | string |  |  |  | 名称 |
| create-form-config | (params: {}) => any |  |  |  | 自定义创建表单数据 |

### vxe-form-view Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadConfig(config) |  |  |  |  |  |
| reloadConfig(config) |  |  |  |  |  |
| clearConfig() |  |  |  |  | 清除配置 |
| parseConfig(config) | { formConfig, formRules, formData, widgetData } | config: VxeFormDesignDefines.FormDesignConfig |  |  |  |
| updateWidgetStatus(updateWidgetStatus) | Promise<any> | widget?: any |  |  |  |
| reset() | Promise<any> |  |  |  | 重置表单 |
| validate() | Promise<ErrMap> |  |  |  | 对表单进行校验 |
| validateWidget(widget) | Promise<ErrMap> | widget?: any |  |  |  |
| clearValidate(widget) | Promise | widget?: any |  |  |  |
