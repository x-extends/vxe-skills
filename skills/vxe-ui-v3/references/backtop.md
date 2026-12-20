---
name: vxe-backtop
description: 基于 vxe-pc-ui 3.x（Vue 2）回到顶部代码。当用户要求使用 vxe-backtop 为滚动容器添加回到顶部按钮时使用，支持目标容器（target）、显示阈值（threshold）、定位（position、right、bottom）、圆形（circle）、图标与文字（icon、content）、top/bottom/default 插槽及 click 事件。不适用于页面内锚点导航（使用 vxe-anchor）。
---

# vxe-backtop 回到顶部

用于在滚动容器内添加回到顶部按钮，滚动超过阈值后显示，点击回到顶部。

命名约定与易混点：

- `target` 指定监听滚动的容器，写法如 `#id`；容器需有 `overflow: auto` 等滚动样式，且外层容器建议设置 `position: relative`。
- `threshold` 设置显示按钮的滚动阈值，达到该值后显示按钮。
- `position` 定位类型：`fixed` 相对浏览器窗口定位（页面滚动条建议用 fixed），`absolute` 相对容器定位（默认，页面内滚动条适用）。
- `right`、`bottom` 自定义按钮位置坐标；`circle` 设置为圆形；`icon` 自定义图标类名（`vxe-icon-*` 前缀）。
- `content` 自定义按钮显示的文字，`show-icon`、`show-content` 分别控制图标与文字的显隐。
- 插槽：`default`（自定义按钮内容）、`top`（按钮上方添加内容）、`bottom`（按钮下方添加内容）；`show-top`、`show-bottom` 控制 top/bottom 插槽是否渲染。
- `z-index` 设置堆叠顺序，数值越大越靠上显示；`shadow` 控制是否显示阴影。
- 事件：`click`（单击时触发）。
- 官方示例还使用了 `status`（状态颜色）与 `size`（尺寸）属性：API 表未列出 `status`，且 `size` 的可选值被写为状态颜色，差异见文末说明。

## 最小示例

```vue
<template>
  <div>
    <div style="position: relative;">
      <div id="bBase1" style="height: 400px;overflow: auto;border: 1px solid red;">
        <div style="height: 150px;">内容111</div>
        <div style="height: 150px;">内容222</div>
        <div style="height: 150px;">内容333</div>
        <div style="height: 150px;">内容444</div>
        <div style="height: 150px;">内容555</div>
        <div style="height: 150px;">内容666</div>
        <div style="height: 150px;">内容777</div>
        <div style="height: 150px;">内容888</div>
      </div>
      <vxe-backtop target="#bBase1"></vxe-backtop>
    </div>
  </div>
</template>
```

## 关键用法模式

### 1. 基础用法

通过 `target` 指定监听滚动的容器，滚动超过阈值后显示按钮，点击按钮回到顶部：

```vue
<template>
  <div>
    <div style="position: relative;">
      <div id="bBase1" style="height: 400px;overflow: auto;border: 1px solid red;">
        <div style="height: 150px;">内容111</div>
        <div style="height: 150px;">内容222</div>
        <div style="height: 150px;">内容333</div>
        <div style="height: 150px;">内容444</div>
        <div style="height: 150px;">内容555</div>
        <div style="height: 150px;">内容666</div>
        <div style="height: 150px;">内容777</div>
        <div style="height: 150px;">内容888</div>
      </div>
      <vxe-backtop target="#bBase1"></vxe-backtop>
    </div>
  </div>
</template>
```

### 2. 显示阈值与点击事件

通过 `threshold` 设置显示按钮的滚动阈值；点击按钮触发 `click` 事件，示例中点击后弹出提示信息：

```vue
<template>
  <div>
    <div style="position: relative;">
      <div id="bBase3" style="height: 400px;overflow: auto;border: 1px solid red;">
        <div style="height: 150px;">内容111</div>
        <div style="height: 150px;">内容222</div>
        <div style="height: 150px;">内容333</div>
        <div style="height: 150px;">内容444</div>
        <div style="height: 150px;">内容555</div>
        <div style="height: 150px;">内容666</div>
        <div style="height: 150px;">内容777</div>
        <div style="height: 150px;">内容888</div>
      </div>
      <vxe-backtop target="#bBase3" threshold="100" @click="clickEvent"></vxe-backtop>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    clickEvent () {
      VxeUI.modal.message({ content: '已点击回到顶部按钮', status: 'info' })
    }
  }
})
</script>
```

### 3. 自定义位置与定位模式

通过 `right`、`bottom` 自定义按钮位置；通过 `position` 设置定位模式，`fixed` 相对浏览器窗口定位：

```vue
<template>
  <div>
    <div style="position: relative;">
      <div id="bPos2" style="height: 400px;overflow: auto;border: 1px solid red;">
        <div style="height: 150px;">内容111</div>
        <div style="height: 150px;">内容222</div>
        <div style="height: 150px;">内容333</div>
        <div style="height: 150px;">内容444</div>
        <div style="height: 150px;">内容555</div>
        <div style="height: 150px;">内容666</div>
        <div style="height: 150px;">内容777</div>
        <div style="height: 150px;">内容888</div>
      </div>
      <vxe-backtop target="#bPos2" position="fixed" right="16" bottom="16"></vxe-backtop>
    </div>
  </div>
</template>
```

### 4. 形状与内容

通过 `circle` 设置圆形按钮；通过 `content` 自定义文字、`icon` 自定义图标、`show-icon`/`show-content` 控制图标与文字的显隐：

```vue
<template>
  <div>
    <div style="position: relative;">
      <div id="bCircle1" style="height: 400px;overflow: auto;border: 1px solid red;">
        <div style="height: 150px;">内容111</div>
        <div style="height: 150px;">内容222</div>
        <div style="height: 150px;">内容333</div>
        <div style="height: 150px;">内容444</div>
        <div style="height: 150px;">内容555</div>
        <div style="height: 150px;">内容666</div>
        <div style="height: 150px;">内容777</div>
        <div style="height: 150px;">内容888</div>
      </div>
      <vxe-backtop target="#bCircle1" circle></vxe-backtop>
    </div>
    <div style="position: relative;">
      <div id="bContent1" style="height: 400px;overflow: auto;border: 1px solid red;">
        <div style="height: 150px;">内容111</div>
        <div style="height: 150px;">内容222</div>
        <div style="height: 150px;">内容333</div>
        <div style="height: 150px;">内容444</div>
        <div style="height: 150px;">内容555</div>
        <div style="height: 150px;">内容666</div>
        <div style="height: 150px;">内容777</div>
        <div style="height: 150px;">内容888</div>
      </div>
      <vxe-backtop target="#bContent1" icon="vxe-icon-service" content="UP" :show-icon="false"></vxe-backtop>
    </div>
  </div>
</template>
```

### 5. 插槽模板

通过 `default`、`top`、`bottom` 插槽自定义按钮内容与上下方的附加内容；`show-top`、`show-bottom` 控制 top/bottom 插槽是否渲染：

```vue
<template>
  <div>
    <div style="position: relative;">
      <div id="bTmpl1" style="height: 400px;overflow: auto;border: 1px solid red;">
        <div style="height: 150px;">内容111</div>
        <div style="height: 150px;">内容222</div>
        <div style="height: 150px;">内容333</div>
        <div style="height: 150px;">内容444</div>
        <div style="height: 150px;">内容555</div>
        <div style="height: 150px;">内容666</div>
        <div style="height: 150px;">内容777</div>
        <div style="height: 150px;">内容888</div>
      </div>
      <vxe-backtop target="#bTmpl1" bottom="80">
        <template #bottom>
          <vxe-button icon="vxe-icon-wechat"></vxe-button>
        </template>
      </vxe-backtop>
      <vxe-backtop target="#bTmpl1" right="60" bottom="80">
        <template #top>
          <vxe-button icon="vxe-icon-wechat"></vxe-button>
        </template>
        <template #default>
          <vxe-button icon="vxe-icon-arrows-up"></vxe-button>
        </template>
      </vxe-backtop>
    </div>
  </div>
</template>
```

## API

### vxe-backtop Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| target | string |  |  |  | 目标元素,例如 #id |
| size | string |  | primary, success, info, warning, error |  | 尺寸大小 |
| right | string \| number |  |  |  | 坐标样式 right |
| bottom | string \| number |  |  |  | 坐标样式 bottom |
| circle | boolean | false |  |  | 圆形 |
| icon | string |  |  |  | 图标 |
| show-icon | boolean | true |  |  | 是否显示图标 |
| content | string \| number |  |  |  | 内容 |
| show-content | boolean | true |  |  | 是否显示内容 |
| show-top | boolean | true |  | 3.11.42 | 是否显示顶部 |
| show-bottom | boolean | true |  | 3.11.42 | 是否显示底部 |
| shadow | boolean | true |  | 3.11.42 | 显示阴影 |
| z-index | number | 9 |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| threshold | number | 100 |  |  | 滚动高度达到该值后显示回到顶部按钮 |
| position | string | absolute | absolute,fixed |  | 定位类型,如果是页面滚动条建议设置 fixed 模式,如果是页面内的滚动条可以设置 absolute 模式 |

### vxe-backtop Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 显示的内容 |
| top |  | {} |  | 3.11.42 | 自定义顶部插槽模板 |
| bottom |  | {} |  | 3.11.42 | 自定义底部插槽模板 |

### vxe-backtop Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { $event } |  |  | 在单击时触发该事件 |

## 已知差异

- 官方示例使用 `status` 属性（状态颜色，可选 `primary`、`success`、`info`、`warning`、`error`），API Props 表未列出 `status` 行，以示例为准。
- API Props 表的 `size` 行可选值列被写为状态颜色（`primary, success, info, warning, error`），而官方示例的 `size` 使用尺寸大小（如 `medium`、`small`、`mini`），以示例为准。
