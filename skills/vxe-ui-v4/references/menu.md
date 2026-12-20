---
name: vxe-menu
description: 基于 vxe-pc-ui 的 Vue 3 菜单栏代码。当用户要求实现侧边导航菜单时使用，支持菜单配置（options）、选中值（v-model）、图标（icon）、手风琴模式（accordion）、展开控制（expand-all、expand-keys）、路由关联（routerLink）、外部链接（linkUrl）及右键菜单（menu-config）。不适用于鼠标右键操作菜单（使用 vxe-context-menu）。
---

# vxe-menu 菜单栏

用于实现侧边导航菜单。

命名约定与易混点：

- `v-model` 绑定选中菜单项的 `name`，初始值设为已选中的 `name`。
- `options` 配置菜单项，字段为 `name`（唯一标识）、`title`（显示标题）、`icon`（图标，类名用 `vxe-icon-*` 前缀）、`children`（子菜单）。
- `accordion` 手风琴效果（单一展开模式）；`expand-all` 默认展开全部；`expand-keys` 默认展开指定菜单项（只会在初始化时触发一次）。
- `routerLink` 关联 vue-router 路由配置（如 `{ name: '...' }`），`linkUrl`、`linkTarget`（`_blank`、`_self`、`_parent`、`_top`）跳转外部链接。
- `menu-config` 配置右键菜单，配合 `menu-click` 事件；`option-props` 可自定义 `name`、`title`、`icon`、`children` 字段名。
- 插槽：`#option`（菜单项模板）、`#option-icon`（图标模板）、`#option-title`（标题模板）。
- 事件 `click` 参数为 `{ currentOption, ... }`。
- 易混：鼠标右键操作菜单使用 `vxe-context-menu`；下拉面板使用 `vxe-pulldown`。

## 最小示例

```vue
<template>
  <div style="width: 260px">
    <vxe-menu v-model="selectNav" :options="navList"></vxe-menu>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

const selectNav = ref('user')
const navList = ref<VxeMenuPropTypes.Options>([
  { name: 'home', title: '首页' },
  { name: 'user', title: '个人中心' },
  { name: 'system', title: '系统设置' }
])
</script>
```

## 关键用法模式

### 1. 基础用法（选项配置与点击事件）

通过 `options` 配置菜单项（支持 `children` 子菜单），`v-model` 绑定选中项，监听 `click` 事件：

```vue
<template>
  <div style="width: 260px">
    <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent"></vxe-menu>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeMenuPropTypes, VxeMenuEvents } from 'vxe-pc-ui'

const selectNav = ref('user')
const navList = ref<VxeMenuPropTypes.Options>([
  { name: 'home', title: '首页' },
  {
    name: 'user',
    title: '个人中心',
    children: [
      { name: 'changePassword', title: '修改密码' }
    ]
  },
  {
    name: 'system',
    title: '系统设置',
    children: [
      { name: 'menu', title: '菜单配置' },
      { name: 'permission', title: '权限配置' }
    ]
  }
])

const clickEvent: VxeMenuEvents.Click = ({ currentOption }) => {
  console.log(currentOption.name)
}
</script>
```

### 2. 菜单图标

菜单项 `icon` 设置图标，类名用 `vxe-icon-*` 前缀：

```vue
<template>
  <div style="width: 260px">
    <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent"></vxe-menu>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeMenuPropTypes, VxeMenuEvents } from 'vxe-pc-ui'

const selectNav = ref('user')
const navList = ref<VxeMenuPropTypes.Options>([
  { name: 'home', title: '首页', icon: 'vxe-icon-home' },
  {
    name: 'user',
    title: '个人中心',
    icon: 'vxe-icon-user',
    children: [
      { name: 'changePassword', icon: 'vxe-icon-lock', title: '修改密码' }
    ]
  },
  {
    name: 'system',
    title: '系统设置',
    icon: 'vxe-icon-setting',
    children: [
      { name: 'menu', icon: 'vxe-icon-menu', title: '菜单配置' },
      { name: 'permission', icon: 'vxe-icon-user', title: '权限配置' }
    ]
  }
])

const clickEvent: VxeMenuEvents.Click = ({ currentOption }) => {
  console.log(currentOption.name)
}
</script>
```

### 3. 手风琴与折叠侧边栏

`accordion` 开启手风琴效果（单一展开）；配合 `vxe-layout-container`、`vxe-layout-aside` 的 `collapsed` 可实现折叠侧边栏：

```vue
<template>
  <div>
    <vxe-button status="primary" @click="collapseEvent">切换折叠</vxe-button>

    <vxe-layout-container>
      <vxe-layout-aside :collapsed="collapsed">
        <vxe-menu v-model="selectNav" :options="navList" accordion @click="clickEvent"></vxe-menu>
      </vxe-layout-aside>
      <vxe-layout-body>
        <div>内容内容内容内容</div>
      </vxe-layout-body>
    </vxe-layout-container>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeMenuPropTypes, VxeMenuEvents } from 'vxe-pc-ui'

const selectNav = ref('user')
const collapsed = ref(false)
const navList = ref<VxeMenuPropTypes.Options>([
  { name: 'home', title: '首页', icon: 'vxe-icon-home' },
  {
    name: 'user',
    title: '个人中心',
    icon: 'vxe-icon-user',
    children: [
      { name: 'changePassword', title: '修改密码', icon: 'vxe-icon-lock' }
    ]
  },
  {
    name: 'system',
    title: '系统设置',
    icon: 'vxe-icon-setting',
    children: [
      { name: 'menu', title: '菜单配置', icon: 'vxe-icon-menu' },
      { name: 'permission', title: '权限配置', icon: 'vxe-icon-user' }
    ]
  }
])

const collapseEvent = () => {
  collapsed.value = !collapsed.value
}

const clickEvent: VxeMenuEvents.Click = ({ currentOption }) => {
  console.log(currentOption.name)
}
</script>
```

### 4. 路由关联与外部链接

菜单项 `routerLink` 关联 vue-router 路由，或 `linkUrl`、`linkTarget` 跳转外部链接：

```vue
<template>
  <div style="width: 260px">
    <vxe-menu v-model="selectNav" :options="navList"></vxe-menu>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

const selectNav = ref('form')
const navList = ref<VxeMenuPropTypes.Options>([
  { name: 'home', title: '组件官网', icon: 'vxe-icon-home', linkUrl: 'https://vxeui.com', linkTarget: '_blank' },
  {
    name: 'formGroup',
    title: '表单文档',
    icon: 'vxe-icon-menu',
    children: [
      { name: 'form', title: '表单', routerLink: { name: 'ComponentFormBasicsBase' } }
    ]
  },
  {
    name: 'tableGroup',
    title: '表格文档',
    icon: 'vxe-icon-table',
    children: [
      { name: 'table', title: '基础表格', routerLink: { name: 'ComponentTableBaseBasic' } }
    ]
  }
])
</script>
```

### 5. 右键菜单配置

通过 `menu-config` 配置右键菜单选项，监听 `menu-click` 事件：

```vue
<template>
  <div style="width: 260px">
    <vxe-menu
      v-model="selectNav"
      :options="navList"
      :menu-config="menuConfig"
      @menu-click="menuClickEvent"
    >
    </vxe-menu>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeUI, VxeMenuPropTypes, VxeMenuEvents } from 'vxe-pc-ui'

const selectNav = ref('user')
const navList = ref<VxeMenuPropTypes.Options>([
  { name: 'home', title: '首页' },
  {
    name: 'user',
    title: '个人中心',
    children: [
      { name: 'changePassword', title: '修改密码' }
    ]
  }
])

const menuConfig = reactive<VxeMenuPropTypes.MenuConfig>({
  options: [
    [
      { code: '1', name: '新增' },
      { code: '2', name: '删除' },
      {
        code: '3',
        name: '审批',
        children: [
          { code: '4', name: '通过' },
          { code: '5', name: '不通过' }
        ]
      }
    ]
  ]
})

const menuClickEvent: VxeMenuEvents.MenuClick = ({ menu }) => {
  VxeUI.modal.message({
    content: `点击了 code=${menu.code}`,
    status: 'success'
  })
}
</script>
```

### 6. 插槽模板

通过 `#option`、`#option-icon` 插槽自定义菜单项与图标模板：

```vue
<template>
  <div style="width: 260px">
    <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent">
      <template #option="{ option }">
        <span style="color: red">{{ option.title }}</span>
      </template>
      <template #option-icon>
        <vxe-icon name="star-fill"></vxe-icon>
      </template>
    </vxe-menu>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeMenuPropTypes, VxeMenuEvents } from 'vxe-pc-ui'

const selectNav = ref('user')
const navList = ref<VxeMenuPropTypes.Options>([
  { name: 'home', title: '首页' },
  {
    name: 'user',
    title: '个人中心',
    children: [
      { name: 'changePassword', title: '修改密码' }
    ]
  },
  {
    name: 'system',
    title: '系统设置',
    children: [
      { name: 'menu', title: '菜单配置' },
      { name: 'permission', title: '权限配置' }
    ]
  }
])

const clickEvent: VxeMenuEvents.Click = ({ option }) => {
  console.log(option.name)
}
</script>
```

## API

### vxe-menu Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| expand-all | boolean | false |  | 4.0.42 | 默认展开全部 |
| expand-keys | string[] |  |  | 4.16.11 | 默认展开指定菜单项（只会在初始化时被触发一次） |
| accordion | boolean | false |  | 4.7.13 | 手风琴效果，单一展开模式 |
| options | any[] |  |  |  | 菜单配置 |
| options[].title | string |  |  |  | 菜单显示标题 |
| options[].name | string |  |  |  | 菜单唯一 Name |
| options[].icon | string |  |  |  | 菜单图标 |
| options[].linkUrl | string |  |  | 4.16.11 | 链接 |
| options[].linkTarget | string |  | _blank,_self,_parent,_top | 4.16.11 | 链接的打开方式 |
| options[].routerLink | any |  |  |  | 对应 vue-router 路由配置 |
| options[].expanded | boolean | false |  | 4.0.42 | 默认是否展开，如果存在子菜单 |
| options[].permissionCode | string |  |  | 4.0.40 | 权限码 |
| options[].slots |  |  |  | 4.3.44 | 自定义插槽模板 |
| options[].slots.icon |  | { option, collapsed } |  | 4.9.4 | 自定义菜单图标模板 |
| options[].slots.title |  | { option, collapsed } |  | 4.9.4 | 自定义菜单标题模板 |
| options[].slots.default |  | { option, collapsed } |  | 4.4.0 | 自定义菜单项模板 |
| option-props | VxeMenuPropTypes.OptionProps |  |  | 4.16.12 | 属性配置 |
| option-props.name | string | name |  |  | 自定义唯一标识字段名 |
| option-props.title | string | title |  |  | 自定义标题字段名 |
| option-props.icon | string | icon |  |  | 自定义图标字段名 |
| option-props.children | string | children |  |  | 自定义子菜单字段名 |
| loading | boolean | false |  | 4.1.0 | 加载中 |
| menu-config | VxeMenuPropTypes.MenuConfig |  |  | 4.12.1 | 右键菜单配置项 |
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
| menu-config.visibleMethod | ({ currentMenu, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |
| use-scrollbar | boolean | false |  | 4.19.1 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeMenuPropTypes.ScrollbarConfig |  |  | 4.19.1 | 滚动条配置项 |
| scrollbar-config.native | boolean | false |  |  |  |
| scrollbar-config.padding | boolean | false |  | 4.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 4.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.20.12 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 4.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.className | string |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 4.19.0 |  |
| scrollbar-config.viewClassName | string |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |
| append-to | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |

### vxe-menu Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option |  | { option, collapsed } |  | 4.4.0 | 自定义菜单项模板 |
| option-icon |  | { option, collapsed } |  | 4.9.4 | 自定义菜单图标模板 |
| option-title |  | { option, collapsed } |  | 4.9.4 | 自定义菜单标题模板 |
| header |  | { collapsed } |  | 4.7.13 | 自定义头部模板 |
| footer |  | { collapsed } |  | 4.7.13 | 窗口底部的模板 |

### vxe-menu Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { currentOption, currentMenu, option, $event } |  |  | 在单击菜单时触发该事件 |
| option-menu |  | { currentOption, currentMenu, option, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，菜单选项被鼠标右键时触发该事件 |
| menu-click |  | { currentOption, currentMenu, menu, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

### vxe-menu Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| setExpandByMenuKey(menuKeys, expanded) | Promise<void> | menuKeys: string \| string[], expanded: boolean |  | 4.16.11 |  |
| clearAllExpandMenu() | Promise<void> |  |  | 4.16.11 | 手动设置菜单全部展开与关闭 |
