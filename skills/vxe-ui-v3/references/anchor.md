---
name: vxe-anchor
description: 基于 vxe-pc-ui 3.x（Vue 2）编写锚点导航代码。当用户要求使用 vxe-anchor / vxe-anchor-link 创建锚点导航、通过 href 定位滚动容器内内容、双向绑定当前激活项、配置式 options 及嵌套子级时使用。不适用于面包屑导航、菜单导航等其他导航组件。
---

# vxe-anchor 锚点（含 vxe-anchor-link）

命名约定与易混点：

- 锚点需要配合滚动容器使用：`container` 指定滚动容器（选择器字符串、Element 或返回 Element 的函数），每个 `vxe-anchor-link` 的 `href` 需与容器内元素的 `id` 对应（如 `href="#xxx11"` 对应 `<div id="xxx11">`），点击链接使容器滚动到对应位置。
- `model-value`（v-model）绑定当前激活项的 href（string），点击链接后会同步更新绑定值。
- `options` 为配置式写法，列表项为 `{ href, content, children }`，`children` 可嵌套子级。
- `show-marker` 控制是否显示右侧标记，默认 `true`，设为 `false` 隐藏。
- vxe-anchor-link 属性：`href`（链接）、`content`（内容）、`title`（标题）；官方示例中链接文字通常直接写在默认插槽内。

## 最小示例

```vue
<template>
  <div style="display: flex;">
    <vxe-anchor container="#www1">
      <vxe-anchor-link href="#xxx11">菜单1</vxe-anchor-link>
      <vxe-anchor-link href="#xxx12">菜单2</vxe-anchor-link>
    </vxe-anchor>
    <vxe-scrollbar view-id="www1" height="300">
      <div>内容</div>
      <div id="xxx11">菜单1</div>
      <div>内容</div>
      <div id="xxx12">菜单2</div>
      <div>内容</div>
    </vxe-scrollbar>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**基础**：通过 `container` 指定滚动容器，点击 `href` 链接定位到对应内容

```vue
<template>
  <div>
    <div style="display: flex">
      <vxe-anchor container="#www1">
        <vxe-anchor-link href="#xxx11">菜单1</vxe-anchor-link>
        <vxe-anchor-link href="#xxx12">菜单2</vxe-anchor-link>
        <vxe-anchor-link href="#xxx13">菜单3</vxe-anchor-link>
        <vxe-anchor-link href="#xxx14">菜单4</vxe-anchor-link>
      </vxe-anchor>
      <vxe-scrollbar view-id="www1" height="300">
        <div>内容</div>
        <div>内容</div>
        <div id="xxx11">菜单11111</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容1</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx12">菜单2222</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容2</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx13">菜单33333333333</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容3</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx14">菜单4444444444</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容4</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-scrollbar>
    </div>
  </div>
</template>
```

**双向绑定**：通过 v-model 绑定当前激活项，点击链接后会同步更新绑定值

```vue
<template>
  <div>
    <div style="margin-bottom: 8px">当前激活：{{ activeHref }}</div>
    <div style="display: flex">
      <vxe-anchor v-model="activeHref" container="#www4">
        <vxe-anchor-link href="#xxx41">菜单1</vxe-anchor-link>
        <vxe-anchor-link href="#xxx42">菜单2</vxe-anchor-link>
        <vxe-anchor-link href="#xxx43">菜单3</vxe-anchor-link>
        <vxe-anchor-link href="#xxx44">菜单4</vxe-anchor-link>
      </vxe-anchor>
      <vxe-scrollbar view-id="www4" height="300">
        <div>内容</div>
        <div>内容</div>
        <div id="xxx41">菜单11111</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容1</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx42">菜单2222</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容2</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx43">菜单33333333333</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容3</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx44">菜单4444444444</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容4</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-scrollbar>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      activeHref: '#xxx41'
    }
  }
}
</script>
```

### 2. 显示标记

**显示标记**：通过 `show-marker` 设置是否显示右侧标记，设置为 false 时隐藏标记

```vue
<template>
  <div>
    <div style="display: flex">
      <vxe-anchor container="#www3" :show-marker="false">
        <vxe-anchor-link href="#xxx31">菜单1</vxe-anchor-link>
        <vxe-anchor-link href="#xxx32">菜单2</vxe-anchor-link>
        <vxe-anchor-link href="#xxx33">菜单3</vxe-anchor-link>
        <vxe-anchor-link href="#xxx34">菜单4</vxe-anchor-link>
      </vxe-anchor>
      <vxe-scrollbar view-id="www3" height="300">
        <div>内容</div>
        <div>内容</div>
        <div id="xxx31">菜单11111</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容1</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx32">菜单2222</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容2</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx33">菜单33333333333</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容3</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx34">菜单4444444444</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容4</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-scrollbar>
    </div>
  </div>
</template>
```

### 3. 事件监听

**事件监听**：点击链接会触发 `click` 事件，示例中点击链接后弹出提示信息

```vue
<template>
  <div>
    <div style="display: flex">
      <vxe-anchor container="#www2" @click="clickAnchor">
        <vxe-anchor-link href="#xxx21">菜单1</vxe-anchor-link>
        <vxe-anchor-link href="#xxx22">菜单2</vxe-anchor-link>
        <vxe-anchor-link href="#xxx23">菜单3</vxe-anchor-link>
        <vxe-anchor-link href="#xxx24">菜单4</vxe-anchor-link>
      </vxe-anchor>
      <vxe-scrollbar view-id="www2" height="300">
        <div>内容</div>
        <div>内容</div>
        <div id="xxx21">菜单11111</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容1</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx22">菜单2222</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容2</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx23">菜单33333333333</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容3</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx24">菜单4444444444</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容4</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-scrollbar>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    clickAnchor(params) {
      VxeUI.modal.message({ content: `点击了链接 ${params.href}`, status: 'info' })
    }
  }
}
</script>
```

**切换事件**：锚点切换时会触发 `change` 事件，示例中切换后弹出提示信息

```vue
<template>
  <div>
    <div style="display: flex">
      <vxe-anchor container="#www5" @change="changeEvent">
        <vxe-anchor-link href="#xxx51">菜单1</vxe-anchor-link>
        <vxe-anchor-link href="#xxx52">菜单2</vxe-anchor-link>
        <vxe-anchor-link href="#xxx53">菜单3</vxe-anchor-link>
        <vxe-anchor-link href="#xxx54">菜单4</vxe-anchor-link>
      </vxe-anchor>
      <vxe-scrollbar view-id="www5" height="300">
        <div>内容</div>
        <div>内容</div>
        <div id="xxx51">菜单11111</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容1</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx52">菜单2222</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容2</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx53">菜单33333333333</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容3</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div id="xxx54">菜单4444444444</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容4</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-scrollbar>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    changeEvent() {
      VxeUI.modal.message({ content: '触发了 change 事件', status: 'info' })
    }
  }
}
</script>
```

### 4. 配置式

**配置式**：通过 `options` 配置锚点链接，通过 `children` 配置嵌套子级

```vue
<template>
  <div>
    <div style="display: flex">
      <vxe-anchor :options="options" container="#www2"></vxe-anchor>
      <vxe-scrollbar view-id="www2" height="300">
        <div>内容</div>
        <div>内容</div>
        <div id="yyy1">菜单11111</div>
        <div>内容</div>
        <div>内容</div>
        <div id="yyy11">菜单1-1</div>
        <div>内容</div>
        <div id="yyy12">菜单1-2</div>
        <div>内容</div>
        <div>内容</div>
        <div id="yyy2">菜单2222</div>
        <div>内容</div>
        <div>内容</div>
        <div id="yyy3">菜单33333333333</div>
        <div>内容</div>
        <div id="yyy31">菜单3-1</div>
        <div>内容</div>
        <div>内容</div>
        <div id="yyy4">菜单4444444444</div>
        <div>内容</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-scrollbar>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    const options = [
      {
        href: '#yyy1',
        content: '菜单1',
        children: [
          { href: '#yyy11', content: '菜单1-1' },
          { href: '#yyy12', content: '菜单1-2' }
        ]
      },
      {
        href: '#yyy2',
        content: '菜单2'
      },
      {
        href: '#yyy3',
        content: '菜单3',
        children: [{ href: '#yyy31', content: '菜单3-1' }]
      },
      {
        href: '#yyy4',
        content: '菜单4'
      }
    ]
    return {
      options
    }
  }
}
</script>
```

## API

### vxe-anchor Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |  |
| options | array |  |  |  | 配置列表 |  |
| container | string \| Element \| ((params) => Element) |  |  |  | 指定容器 |  |
| show-marker | boolean | true |  |  | 是否显示锚点标记 |  |

### vxe-anchor-link Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| content | string |  |  |  | 内容 |  |
| title | string |  |  |  | 标题 |  |
| href | string |  |  |  | 链接 |  |

## 已知差异

- 官方示例使用 `@click` 事件处理链接点击、`@change` 事件处理锚点切换，API 表未列出这两个事件；库组件确实 emit `update:modelValue`、`change`、`click`，以示例为准。
- 官方示例在 `options` 列表项中使用 `children` 字段配置嵌套子级（`{ href, content, children: [...] }`），API 表未列出该字段，以示例为准。
