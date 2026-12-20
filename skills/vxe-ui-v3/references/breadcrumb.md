---
name: vxe-breadcrumb
description: 基于 vxe-pc-ui 3.x（Vue 2）编写面包屑导航代码。当用户要求使用 vxe-breadcrumb / vxe-breadcrumb-item 创建面包屑导航，设置条目标题（title）、自定义分隔符（separator）、路由链接（routerLink）、点击事件或配置式 options 时使用。不适用于锚点定位导航（使用 vxe-anchor）或菜单导航场景。
---

# vxe-breadcrumb 面包屑导航（含 vxe-breadcrumb-item）

命名约定与易混点：

- 面包屑的每个条目是 `vxe-breadcrumb-item`，通过 `title` 属性设置条目标题，官方示例通常将面包屑包裹在 `<p>` 容器中。
- `separator` 自定义分隔符，如 `separator=" > "`。
- `router-link` 设置对应 vue-router 路由配置 `{ name, query, params }`，点击条目跳转到对应页面，路由 name 需在项目中真实存在。
- `options` 为配置式写法，列表项为 `{ title }` 对象。
- 点击条目会触发 `click` 事件，回调参数类型为 `VxeBreadcrumbDefines.ClickEventParams`（携带 `option`、`$event`）。
- `vxe-breadcrumb-item` 可通过默认插槽自定义条目内容，官方示例中图标与文字组合使用。

## 最小示例

```vue
<template>
  <div>
    <p>
      <vxe-breadcrumb>
        <vxe-breadcrumb-item title="首页"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="系统设置"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="菜单设置"></vxe-breadcrumb-item>
      </vxe-breadcrumb>
    </p>
  </div>
</template>
```

## 关键用法模式

### 1. 基础用法

通过 `title` 设置每个面包屑条目的标题：

```vue
<template>
  <div>
    <p>
      <vxe-breadcrumb>
        <vxe-breadcrumb-item title="首页"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="系统设置"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="菜单设置"></vxe-breadcrumb-item>
      </vxe-breadcrumb>
    </p>
  </div>
</template>
```

### 2. 分隔符

通过 `separator` 自定义分隔符：

```vue
<template>
  <div>
    <p>
      <vxe-breadcrumb separator=" > ">
        <vxe-breadcrumb-item title="首页"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="系统设置"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="菜单设置"></vxe-breadcrumb-item>
      </vxe-breadcrumb>
    </p>
  </div>
</template>
```

### 3. 点击事件

点击条目会触发 `click` 事件，回调参数携带被点击的条目信息，示例中点击后弹出提示信息：

```vue
<template>
  <div>
    <p>
      <vxe-breadcrumb @click="clickBreadcrumb">
        <vxe-breadcrumb-item title="首页"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="系统设置"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="菜单设置"></vxe-breadcrumb-item>
      </vxe-breadcrumb>
    </p>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeBreadcrumbDefines } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    clickBreadcrumb (params: VxeBreadcrumbDefines.ClickEventParams) {
      VxeUI.modal.message({ content: `点击了 ${params.option.title}`, status: 'info' })
    }
  }
})
</script>
```

### 4. 路由链接

通过 `router-link` 配置路由链接，点击条目跳转到对应页面（示例中的路由 name 需替换为项目中实际存在的路由）：

```vue
<template>
  <div>
    <p>
      <vxe-breadcrumb>
        <vxe-breadcrumb-item title="首页" :router-link="{ name: 'Home' }"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="系统设置" :router-link="{ name: 'Home' }"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="菜单设置"></vxe-breadcrumb-item>
      </vxe-breadcrumb>
    </p>
  </div>
</template>
```

### 5. 自定义内容

通过默认插槽自定义条目内容，可与图标组合：

```vue
<template>
  <div>
    <p>
      <vxe-breadcrumb>
        <vxe-breadcrumb-item>
          <span>
            <vxe-icon name="home"></vxe-icon>
            首页
          </span>
        </vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="系统设置"></vxe-breadcrumb-item>
        <vxe-breadcrumb-item title="菜单设置"></vxe-breadcrumb-item>
      </vxe-breadcrumb>
    </p>
  </div>
</template>
```

### 6. 配置式

通过 `options` 配置面包屑条目：

```vue
<template>
  <div>
    <p>
      <vxe-breadcrumb :options="navList"></vxe-breadcrumb>
    </p>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      navList: [
        { title: '首页' },
        { title: '系统设置' },
        { title: '菜单设置' }
      ]
    }
  }
})
</script>
```

## API

### vxe-breadcrumb Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| separator | string |  |  |  | 分隔符 |
| options | any[] |  |  |  | 配置列表 |

### vxe-breadcrumb Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { option, $event } |  |  | 在点击时触发该事件 |

### vxe-breadcrumb-item Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title | string |  |  |  | 标题 |
| router-link | {name,query,params} |  |  |  | 对应 vue-router 路由配置 |

## 已知差异

- 官方示例通过 `vxe-breadcrumb-item` 的默认插槽自定义条目内容（图标与文字组合），API 表未列出该插槽，以示例为准。
- 官方示例的路由链接使用文档站路由名 `StartUIInstall`，技能示例中改为占位路由名 `Home`，实际使用时需替换为项目中真实存在的路由 name。
