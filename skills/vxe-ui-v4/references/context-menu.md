---
name: vxe-context-menu
description: 基于 vxe-pc-ui 的 Vue 3 右键菜单代码。当用户要求在鼠标右键点击时显示操作菜单时使用，支持坐标定位（x、y）、选项配置（options）、二级菜单（children）、前缀图标（prefixIcon）、禁用（disabled）、显示（visible）及 option-click 事件。不适用于侧边导航菜单栏（使用 vxe-menu）。
---

# vxe-context-menu 右键菜单

用于在鼠标右键点击时显示操作菜单。

命名约定与易混点：

- `v-model` 绑定显示状态（布尔），配合右键事件设置 `x`、`y` 坐标（取 `$event.clientX`、`$event.clientY`）后显示菜单。
- `options` 为二维数组配置菜单选项，`children` 二级菜单最大只支持二级。
- 选项字段：`code`（唯一编码）、`name`（名称）、`prefixIcon`（前缀图标简写，类名用 `vxe-icon-*` 前缀）、`prefixConfig.content`（显示快捷键等提示内容）、`disabled`（禁用）、`visible`（是否显示）、`className`（附加样式类）、`loading`（加载中）。
- 事件 `option-click` 参数为 `{ option }`；`show`、`hide`、`change` 也可监听。
- 嵌入表格或弹窗中可能被遮挡时，需设置 `transfer` 为 `true` 将容器插入 body 内。
- 实例方法 `open()`、`close()` 手动打开、关闭菜单。
- 易混：侧边导航菜单栏使用 `vxe-menu`；普通下拉面板使用 `vxe-pulldown`。

## 最小示例

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions" v-on="menuEvents"></vxe-context-menu>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeUI, VxeContextMenuProps, VxeButtonEvents, VxeContextMenuListeners } from 'vxe-pc-ui'

const showMenu = ref(false)
const menuOptions = reactive<VxeContextMenuProps>({
  x: 0,
  y: 0,
  options: [
    [
      { code: '11', name: '新增' },
      { code: '22', name: '删除' },
      { code: '33', name: '查看' }
    ]
  ]
})

const menuEvents: VxeContextMenuListeners = {
  optionClick ({ option }) {
    VxeUI.modal.message({
      content: `点击了 ${option.code}`,
      status: 'success'
    })
  }
}

const showMenuEvent: VxeButtonEvents.Click = ({ $event }) => {
  $event.preventDefault()
  $event.stopPropagation()
  menuOptions.x = $event.clientX
  menuOptions.y = $event.clientY
  showMenu.value = true
}
</script>
```

## 关键用法模式

### 1. 基础用法（右键显示与点击选项）

监听 `contextmenu` 事件，设置 `x`、`y` 坐标后通过 `v-model` 显示菜单，`optionClick` 监听选项点击：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions" v-on="menuEvents"></vxe-context-menu>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeUI, VxeContextMenuProps, VxeButtonEvents, VxeContextMenuListeners } from 'vxe-pc-ui'

const showMenu = ref(false)
const menuOptions = reactive<VxeContextMenuProps>({
  x: 0,
  y: 0,
  options: [
    [
      { code: '11', name: '新增' },
      { code: '22', name: '删除' },
      { code: '33', name: '查看' }
    ]
  ]
})

const menuEvents: VxeContextMenuListeners = {
  optionClick ({ option }) {
    VxeUI.modal.message({
      content: `点击了 ${option.code}`,
      status: 'success'
    })
  }
}

const showMenuEvent: VxeButtonEvents.Click = ({ $event }) => {
  $event.preventDefault()
  $event.stopPropagation()
  menuOptions.x = $event.clientX
  menuOptions.y = $event.clientY
  showMenu.value = true
}
</script>
```

### 2. 二级菜单

通过 `children` 配置二级菜单（最大只支持二级）：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions" v-on="menuEvents"></vxe-context-menu>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeUI, VxeContextMenuProps, VxeButtonEvents, VxeContextMenuListeners } from 'vxe-pc-ui'

const showMenu = ref(false)
const menuOptions = reactive<VxeContextMenuProps>({
  x: 0,
  y: 0,
  options: [
    [
      { code: '11', name: '新增' },
      { code: '22', name: '删除' },
      {
        code: '33',
        name: '审批',
        children: [
          { code: '44', name: '通过' },
          { code: '55', name: '不通过' }
        ]
      },
      { code: '66', name: '查看' }
    ]
  ]
})

const menuEvents: VxeContextMenuListeners = {
  optionClick ({ option }) {
    VxeUI.modal.message({
      content: `点击了 ${option.code}`,
      status: 'success'
    })
  }
}

const showMenuEvent: VxeButtonEvents.Click = ({ $event }) => {
  $event.preventDefault()
  $event.stopPropagation()
  menuOptions.x = $event.clientX
  menuOptions.y = $event.clientY
  showMenu.value = true
}
</script>
```

### 3. 图标与快捷键提示

`prefixIcon` 设置前缀图标（简写），`prefixConfig.content` 显示快捷键等提示内容：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions"></vxe-context-menu>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeContextMenuProps, VxeButtonEvents } from 'vxe-pc-ui'

const showMenu = ref(false)
const menuOptions = reactive<VxeContextMenuProps>({
  x: 0,
  y: 0,
  options: [
    [
      { code: '11', name: '新增', prefixIcon: 'vxe-icon-add' },
      { code: '22', name: '删除', prefixIcon: 'vxe-icon-delete' },
      {
        code: '33',
        name: '审批',
        prefixIcon: 'vxe-icon-empty',
        children: [
          { code: '44', name: '通过', prefixConfig: { content: 'Ctrl+R' } },
          { code: '55', name: '不通过', prefixConfig: { content: 'Ctrl+X' } }
        ]
      },
      { code: '66', name: '查看', prefixIcon: 'vxe-icon-link' }
    ]
  ]
})

const showMenuEvent: VxeButtonEvents.Click = ({ $event }) => {
  $event.preventDefault()
  $event.stopPropagation()
  menuOptions.x = $event.clientX
  menuOptions.y = $event.clientY
  showMenu.value = true
}
</script>
```

### 4. 禁用与显示控制

选项 `disabled` 禁用该项（不可点击），`visible` 控制该项是否显示：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions" v-on="menuEvents"></vxe-context-menu>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeUI, VxeContextMenuProps, VxeButtonEvents, VxeContextMenuListeners } from 'vxe-pc-ui'

const showMenu = ref(false)
const menuOptions = reactive<VxeContextMenuProps>({
  x: 0,
  y: 0,
  options: [
    [
      { code: '11', name: '新增', disabled: false },
      { code: '22', name: '删除', prefixIcon: 'vxe-icon-delete', disabled: true },
      { code: '33', name: '审批', disabled: false },
      { code: '66', name: '查看', prefixIcon: 'vxe-icon-link', disabled: true, visible: false }
    ]
  ]
})

const menuEvents: VxeContextMenuListeners = {
  optionClick ({ option }) {
    VxeUI.modal.message({
      content: `点击了 ${option.code}`,
      status: 'success'
    })
  }
}

const showMenuEvent: VxeButtonEvents.Click = ({ $event }) => {
  $event.preventDefault()
  $event.stopPropagation()
  menuOptions.x = $event.clientX
  menuOptions.y = $event.clientY
  showMenu.value = true
}
</script>
```

### 5. 加载中状态

选项 `loading` 设置该项为加载中状态：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions"></vxe-context-menu>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeContextMenuProps, VxeButtonEvents } from 'vxe-pc-ui'

const showMenu = ref(false)
const menuOptions = reactive<VxeContextMenuProps>({
  x: 0,
  y: 0,
  options: [
    [
      { code: '11', name: '新增', loading: false },
      { code: '22', name: '删除', prefixIcon: 'vxe-icon-delete', loading: true },
      { code: '66', name: '查看', prefixIcon: 'vxe-icon-link', loading: true }
    ]
  ]
})

const showMenuEvent: VxeButtonEvents.Click = ({ $event }) => {
  $event.preventDefault()
  $event.stopPropagation()
  menuOptions.x = $event.clientX
  menuOptions.y = $event.clientY
  showMenu.value = true
}
</script>
```

### 6. 自定义样式

通过选项 `className` 附加自定义样式类：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions"></vxe-context-menu>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeContextMenuProps, VxeButtonEvents } from 'vxe-pc-ui'

const showMenu = ref(false)
const menuOptions = reactive<VxeContextMenuProps>({
  x: 0,
  y: 0,
  options: [
    [
      { code: '11', name: '新增' },
      { code: '22', name: '删除', prefixIcon: 'vxe-icon-delete', className: 'my-cm-style-red' },
      { code: '66', name: '查看', prefixIcon: 'vxe-icon-link', className: 'my-cm-style-blue' }
    ]
  ]
})

const showMenuEvent: VxeButtonEvents.Click = ({ $event }) => {
  $event.preventDefault()
  $event.stopPropagation()
  menuOptions.x = $event.clientX
  menuOptions.y = $event.clientY
  showMenu.value = true
}
</script>

<style lang="scss">
.my-cm-style-red {
  color: red;
}
.my-cm-style-blue {
  color: blue;
}
</style>
```

## API

### vxe-context-menu Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | boolean |  |  |  | v-model 绑定值 |
| x | number | 0 |  |  | X 坐标 |
| y | number | 0 |  |  | Y 坐标 |
| class-name | string |  |  |  | 附加 className |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| options | any[][] |  |  |  | 右键菜单选项配置 |
| options[].code | string |  |  |  | 唯一编码 |
| options[].name | string |  |  |  | 名称 |
| options[].permissionCode | string |  |  | 4.21.26 | 权限码 |
| options[].prefixConfig |  |  |  |  | 前缀配置项 |
| options[].prefixConfig.icon | string |  |  |  | 图标 |
| options[].prefixConfig.content | string |  |  |  | 显示内容 |
| options[].prefixConfig.className | string |  |  |  | 附加 className |
| options[].prefixIcon | string |  |  |  | 缀图标 prefixConfig.icon 的简写 |
| options[].suffixConfig |  |  |  |  | 后缀配置项 |
| options[].suffixConfig.icon | string |  |  |  | 图标 |
| options[].suffixConfig.content | string |  |  |  | 显示内容 |
| options[].suffixConfig.className | string |  |  |  | 附加 className |
| options[].suffixIcon | string |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| options[].className | string |  |  |  | 给选项附加 className |
| options[].loading | boolean | false |  |  | 是否加载中 |
| options[].visible | boolean | true |  |  | 是否显示 |
| options[].disabled | boolean | false |  |  | 是否禁用 |
| options[].children | array |  |  |  | 二级菜单,最大只支持二级 |
| options[].children[].code | string |  |  |  | 唯一编码 |
| options[].children[].name | string |  |  |  | 名称 |
| options[].children[].permissionCode | string |  |  | 4.21.26 | 权限码 |
| options[].children[].prefixConfig |  |  |  |  | 前缀配置项 |
| options[].children[].prefixConfig.icon | string |  |  |  | 图标 |
| options[].children[].prefixConfig.content | string |  |  |  | 显示内容 |
| options[].children[].prefixConfig.className | string |  |  |  | 附加 className |
| options[].children[].prefixIcon | string |  |  |  | 缀图标 prefixConfig.icon 的简写 |
| options[].children[].suffixConfig |  |  |  |  | 后缀配置项 |
| options[].children[].suffixConfig.icon | string |  |  |  | 图标 |
| options[].children[].suffixConfig.content | string |  |  |  | 显示内容 |
| options[].children[].suffixConfig.className | string |  |  |  | 附加 className |
| options[].children[].suffixIcon | string |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| options[].children[].className | string |  |  |  | 给选项附加 className |
| options[].children[].loading | boolean | false |  |  | 是否加载中 |
| options[].children[].visible | boolean | true |  |  | 是否显示 |
| options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| options[].children[].params | any |  |  |  | 自定义参数 |
| options[].children[].slots |  |  |  |  | 插槽模板 |
| options[].children[].slots.content |  | { option } |  |  | 自定义内容模板 |
| options[].params | any |  |  |  | 自定义参数 |
| options[].slots |  |  |  |  | 插槽模板 |
| options[].slots.content |  | { option } |  |  | 自定义内容模板 |
| position | fixed,absolute | fixed |  |  | 定位类型,支持设置 fixed 模式和置 absolute 模式 |
| z-index | number \| string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| destroy-on-close | boolean | false |  |  | 在右键菜单关闭时销毁内容 |
| transfer | boolean | false |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |

### vxe-context-menu Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| option-click |  | { option, $event } |  |  | 在点击菜单选项是会触发该事件 |
| show |  | { visible, $event } |  |  | 在右键菜单显示时会触发该事件 |
| hide |  | { visible, $event } |  |  | 在右键菜单隐藏时会触发该事件 |

### vxe-context-menu Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| open() | Promise |  |  |  | 手动打开右键菜单 |
| close() | Promise |  |  |  | 手动关闭右键菜单 |
