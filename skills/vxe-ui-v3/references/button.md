---
name: vxe-button
description: 基于 vxe-pc-ui 3.x（Vue 2）编写按钮代码。当用户要求使用 vxe-button / vxe-button-group 创建按钮、按钮组、下拉按钮、带图标/加载/禁用/权限码状态的按钮，或调整 mode、status、size、trigger、router-link 等属性时使用。不适用于表格单元格内的操作按钮列配置。
---

# vxe-button 按钮（含 vxe-button-group）

命名约定与易混点：

- `mode` 是按钮模式（`button` 实体样式 / `text` 文本样式），`type` 是原生按钮类型（仅 `submit`、`reset`，作为表单提交/重置按钮），`status` 是状态颜色（`primary/success/info/warning/error`，危险语义用 `error` 不用 `danger`）。
- `content` 属性是按钮文本（支持开启国际化），与 `#default` 插槽内容等价；`icon` 是 `prefix-icon` 的简写。
- 下拉按钮两种写法：`options` 配置（推荐），或 `#dropdowns` 插槽放置子按钮。
- 在 `vxe-button-group` 上设置的 `mode`、`status`、`size`、`round`、`circle`、`disabled` 等会被子按钮继承，子按钮自身的同名属性优先。

## 最小示例

```vue
<template>
  <div>
    <vxe-button status="primary" icon="vxe-icon-add">新增</vxe-button>
    <vxe-button status="success" content="保存"></vxe-button>
    <vxe-button mode="text" status="error" content="删除"></vxe-button>
  </div>
</template>
```

## 关键用法模式

### 1. 尺寸

通过 `size` 设置尺寸大小，值域 `xlarge/large/default/medium/small/mini`，默认继承上下文：

```vue
<template>
  <div>
    <vxe-button mode="text" size="xlarge">特大尺寸</vxe-button>
    <vxe-button mode="text" size="large">大型尺寸</vxe-button>
    <vxe-button mode="text">默认尺寸</vxe-button>
    <vxe-button mode="text" size="medium">中等尺寸</vxe-button>
    <vxe-button mode="text" size="small">小型尺寸</vxe-button>
    <vxe-button mode="text" size="mini">超小尺寸</vxe-button>
  </div>
</template>
```

也可以用 `content` 属性代替插槽写内容：`<vxe-button size="small" content="小型尺寸"></vxe-button>`。

### 2. 模式、状态颜色与表单按钮

`mode="text"` 为文本按钮；`status` 控制颜色；`type="submit"`、`type="reset"` 使按钮作为表单按钮，点击触发表单的提交、重置事件：

```vue
<template>
  <div>
    <p>
      <vxe-button mode="text" content="默认颜色"></vxe-button>
      <vxe-button mode="text" status="primary" content="主要颜色"></vxe-button>
      <vxe-button mode="text" status="success" content="成功颜色"></vxe-button>
      <vxe-button mode="text" status="info" content="信息颜色"></vxe-button>
      <vxe-button mode="text" status="warning" content="警告颜色"></vxe-button>
      <vxe-button mode="text" status="error" content="错误颜色"></vxe-button>
    </p>
    <form @submit.prevent="submitEvent" @reset.prevent="resetEvent">
      <vxe-input v-model="inputVal" placeholder="请输入内容"></vxe-input>
      <vxe-button type="submit" status="primary" content="提交"></vxe-button>
      <vxe-button type="reset" content="重置"></vxe-button>
    </form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      inputVal: ''
    }
  },
  methods: {
    submitEvent () { /* 提交逻辑 */ },
    resetEvent () {
      this.inputVal = ''
    }
  }
})
</script>
```

### 3. 图标

`icon` 参数是 `prefix-icon` 的简写；`prefix-icon`、`suffix-icon` 分别设置前缀、后缀图标；需要自定义前后缀内容时用 `#prefix`、`#suffix` 插槽。图标统一使用 `vxe-icon-*` 前缀：

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" icon="vxe-icon-delete"></vxe-button>
      <vxe-button status="success" prefix-icon="vxe-icon-print" content="打印"></vxe-button>
      <vxe-button status="warning" content="搜索" suffix-icon="vxe-icon-search"></vxe-button>
    </div>
    <div>
      <vxe-button content="自定义前缀">
        <template #prefix>
          <i class="vxe-icon-add"></i>
        </template>
      </vxe-button>
      <vxe-button content="自定义后缀">
        <template #suffix>
          <i class="vxe-icon-delete"></i>
        </template>
      </vxe-button>
    </div>
  </div>
</template>
```

### 4. 圆角、圆形、加载与禁用

`round` 圆角边框，`circle` 圆形按钮（通常配合纯图标使用），`loading` 加载中，`disabled` 禁用（对 `mode="text"` 与普通按钮分别生效）：

```vue
<template>
  <div>
    <p>
      <vxe-button content="圆角按钮" round></vxe-button>
      <vxe-button status="primary" content="主要圆角" round></vxe-button>
      <vxe-button icon="vxe-icon-add" circle></vxe-button>
      <vxe-button status="error" icon="vxe-icon-delete" circle></vxe-button>
    </p>
    <p>
      <vxe-button status="primary" content="加载中" loading></vxe-button>
      <vxe-button status="success" content="禁用" disabled></vxe-button>
      <vxe-button mode="text" status="primary" content="文本禁用" disabled></vxe-button>
    </p>
  </div>
</template>
```

### 5. 下拉按钮

下拉按钮通过 `options` 配置下拉列表，`@dropdown-click` 接收 `{ name, option, $event }` 参数；`trigger` 取值 `hover`（默认）/`click`/`manual`；`placement`、`popup-config` 控制弹出面板；`transfer` 将面板挂载到 body 避免被遮挡；`show-dropdown-icon`、`dropdown-open-icon`、`dropdown-close-icon` 控制下拉图标：

```vue
<template>
  <div>
    <vxe-button :options="downBtns" @dropdown-click="dropdownClickEvent">下拉按钮</vxe-button>
    <vxe-button trigger="hover" :options="downBtns">Hover 触发</vxe-button>
    <vxe-button :options="downBtns" placement="top" transfer>固定方向并挂载 Body</vxe-button>
    <vxe-button :options="downBtns" :show-dropdown-icon="false" content="..."></vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeButtonPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const downBtns: VxeButtonPropTypes.Options = [
      { name: '1', content: '下拉按钮1' },
      { name: '2', content: '下拉按钮2' },
      { name: '3', content: '下拉按钮3' }
    ]
    return {
      downBtns
    }
  },
  methods: {
    dropdownClickEvent (params) {
      VxeUI.modal.message({ content: `点击了 ${params.name}` })
    }
  }
})
</script>
```

手动模式（`trigger="manual"`）通过实例方法 `openPanel()`/`closePanel()` 控制面板开关：

```vue
<template>
  <div>
    <vxe-button ref="buttonRef" trigger="manual" :options="downBtns">手动模式</vxe-button>
    <vxe-button status="primary" content="打开" @click="openEvent"></vxe-button>
    <vxe-button status="warning" content="关闭" @click="closeEvent"></vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeButtonInstance } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openEvent () {
      const $button = this.$refs.buttonRef as VxeButtonInstance
      if ($button) {
        $button.openPanel()
      }
    },
    closeEvent () {
      const $button = this.$refs.buttonRef as VxeButtonInstance
      if ($button) {
        $button.closePanel()
      }
    }
  }
})
</script>
```

不用 `options` 时，也可以用 `#dropdowns` 插槽自定义下拉内容，插槽内放置普通 `vxe-button`，点击同样触发 `dropdown-click`：

```vue
<template>
  <div>
    <vxe-button @dropdown-click="dropdownClickEvent">
      <template #default>下拉按钮</template>
      <template #dropdowns>
        <vxe-button name="1" mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button name="2" mode="text" content="下拉按钮2"></vxe-button>
      </template>
    </vxe-button>
  </div>
</template>
```

弹出面板可用 `popup-config` 配置（`placement`、`className`、`transfer`、`appendTo`、`zIndex` 等）；`prefix-tooltip`、`suffix-tooltip` 可为前后缀图标添加提示（`content`、`icon`、`useHtml` 等）。

### 6. 按钮组 vxe-button-group

`vxe-button-group` 包裹子按钮，`mode`、`status`、`size`、`round`、`circle`、`disabled` 等统一设置在组上被子按钮继承；`vertical` 垂直布局（子按钮拉伸至同宽，配合 `align` 控制对齐）；也支持 `options` 配置式写法：

```vue
<template>
  <div>
    <p>
      <vxe-button-group>
        <vxe-button content="按钮1"></vxe-button>
        <vxe-button content="按钮2"></vxe-button>
        <vxe-button content="按钮3"></vxe-button>
      </vxe-button-group>
    </p>
    <p>
      <vxe-button-group mode="text" status="primary">
        <vxe-button content="文本按钮1"></vxe-button>
        <vxe-button content="文本按钮2"></vxe-button>
      </vxe-button-group>
    </p>
    <p>
      <vxe-button-group vertical align="center">
        <vxe-button content="按钮1"></vxe-button>
        <vxe-button content="这是一个较长的按钮"></vxe-button>
      </vxe-button-group>
    </p>
    <p>
      <vxe-button-group mode="text" :options="btnList"></vxe-button-group>
    </p>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeButtonGroupPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const btnList: VxeButtonGroupPropTypes.Options = [
      { content: '按钮1', status: 'warning', name: 1 },
      { content: '按钮2', status: 'success', name: 2 },
      { content: '按钮3', status: 'error', name: 3 }
    ]
    return {
      btnList
    }
  }
})
</script>
```

### 7. 路由与权限码

`router-link` 设置对应 vue-router 路由配置（`{ name, query, params }`）实现点击跳转；`permission-code` 设置权限码，会根据全局权限控制自动隐藏（下拉项的 `permissionCode` 同理）：

```vue
<template>
  <div>
    <vxe-button :router-link="{ name: 'StartUIInstall' }" status="primary" icon="vxe-icon-file">点击跳转</vxe-button>
    <vxe-button permission-code="UserManagePage">普通按钮</vxe-button>
    <vxe-button-group :options="btnList" permission-code="HomePage"></vxe-button-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeButtonGroupPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const btnList: VxeButtonGroupPropTypes.Options = [
      { content: '按钮1', status: 'warning', name: 1, permissionCode: 'HomePage' },
      { content: '按钮2（无权限显示）', status: 'success', name: 2, permissionCode: 'UserDownloadPage' }
    ]
    return {
      btnList
    }
  }
})
</script>
```

### 8. 其他属性与方法

`title` 设置原生标题提示；`class-name` 给展示容器附加自定义类名；实例方法 `focus()`、`blur()` 控制按钮焦点：

```vue
<template>
  <div>
    <vxe-button title="这是原生标题提示" content="title 参数"></vxe-button>
    <vxe-button ref="buttonRef" content="焦点按钮"></vxe-button>
    <vxe-button status="primary" content="聚焦" @click="focusEvent"></vxe-button>
    <vxe-button status="warning" content="失焦" @click="blurEvent"></vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeButtonInstance } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    focusEvent () {
      const $button = this.$refs.buttonRef as VxeButtonInstance
      if ($button) {
        $button.focus()
      }
    },
    blurEvent () {
      const $button = this.$refs.buttonRef as VxeButtonInstance
      if ($button) {
        $button.blur()
      }
    }
  }
})
</script>
```

## API

### vxe-button Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| content | string |  |  |  | 内容（支持开启国际化） |
| mode | string | 默认 button，继承 button-group.mode | text,button |  | 按钮模式,支持文本和按钮 |
| title | string |  |  |  | 标题 |
| type | string |  | submit,reset |  | 原生按钮类型 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| name | string \| number |  |  |  | 用来标识这一项 |
| icon | string |  |  |  | 前缀图标，参数 prefix-icon 的简写 |
| icon-render | VxeButtonPropTypes.IconRender |  |  | 3.7.4 | 前缀图标，参数 prefix-render 的简写 |
| icon-render.name | string |  |  |  | 渲染器名称 |
| icon-render.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |
| icon-render.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |
| prefix-icon | string |  |  | 3.6.42 | 前缀图标 |
| prefix-render | VxeButtonPropTypes.PrefixRender |  |  | 3.7.4 | 前缀图标渲染器配置项 |
| prefix-render.name | string |  |  |  | 渲染器名称 |
| prefix-render.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |
| prefix-render.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |
| prefix-tooltip | VxeButtonPropTypes.PrefixTooltip |  |  | 3.9.16 | 前缀提示 |
| prefix-tooltip.icon | string |  |  |  | 图标 |
| prefix-tooltip.iconStatus | string |  | primary, success, info, warning, error |  | 图标状态 |
| prefix-tooltip.content | string |  |  |  | 提示内容 |
| prefix-tooltip.theme | string | dark | light,dark |  | 主题颜色 |
| prefix-tooltip.enterable | boolean | false |  |  | 鼠标是否可进入到 tooltip 中 |
| prefix-tooltip.useHTML | boolean | false |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| suffix-icon | string |  |  | 3.6.42 | 后缀图标 |
| suffix-render | VxeButtonPropTypes.SuffixRender |  |  | 3.7.4 | 前缀图标渲染器配置项 |
| suffix-render.name | string |  |  |  | 渲染器名称 |
| suffix-render.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |
| suffix-render.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |
| suffix-tooltip | VxeButtonPropTypes.SuffixTooltip |  |  | 3.9.16 | 后缀提示 |
| suffix-tooltip.icon | string |  |  |  | 图标 |
| suffix-tooltip.iconStatus | string |  | primary, success, info, warning, error |  | 图标状态 |
| suffix-tooltip.content | string |  |  |  | 提示内容 |
| suffix-tooltip.theme | string | dark | light,dark |  | 主题颜色 |
| suffix-tooltip.enterable | boolean | false |  |  | 鼠标是否可进入到 tooltip 中 |
| suffix-tooltip.useHTML | boolean | false |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| status | string | 继承 button-group.status | primary, success, info, warning, error |  | 按钮的图标 |
| disabled | boolean | false |  |  | 是否禁用 |
| permission-code | string |  |  |  | 权限码 |
| router-link | {name,query,params} |  |  |  | 对应 vue-router 路由配置 |
| class-name | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| popup-class-name | string \| (({}) => string) |  |  |  | 请使用 popup-config.className |
| loading | boolean | false |  |  | 是否加载中 |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |
| destroy-on-close | boolean | false |  |  | 在下拉容器关闭时销毁内容 |
| trigger | string | hover | manual,hover,click |  | 触发方式 |
| z-index | number |  |  | 3.9.21 | 请使用 popup-config.placement |
| popup-config | VxeButtonPropTypes.PopupConfig |  |  | 3.12.0 | 下拉面板配置项 |
| popup-config.placement | string | bottom | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |
| show-dropdown-icon | boolean | true |  | 3.11.31 | 是否显示下拉按钮的图标 |
| dropdown-open-icon | string |  |  | 3.18.3 | 自定义下拉按钮打开时的图标 |
| dropdown-close-icon | string |  |  | 3.18.3 | 自定义下拉按钮关闭时的图标 |
| transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  | 请使用 popup-config.transfer |
| options | array |  |  | 3.6.6 | 下拉按钮列表 |
| options[].content | string |  |  |  | 内容（支持开启国际化） |
| options[].mode | string |  | text,button |  | 按钮模式,支持文本和按钮 |
| options[].title | string |  |  |  | 标题 |
| options[].type | string |  | submit,reset |  | 原生按钮类型 |
| options[].name | string \| number |  |  |  | 用来标识这一项 |
| options[].icon | string |  |  |  | 图标 |
| options[].round | boolean |  |  |  | 圆角边框 |
| options[].circle | boolean |  |  |  | 圆角按钮 |
| options[].status | string |  | primary, success, info, warning, error |  | 按钮的状态 |
| options[].disabled | boolean | false |  |  | 是否禁用 |
| options[].permissionCode | string |  |  |  | 权限码 |
| options[].routerLink | {name,query,params} |  |  |  | 对应 vue-router 路由配置 |
| options[].className | string \| (({}) => string) |  |  |  | 附加 className |
| options[].loading | boolean | false |  |  | 是否加载中 |

### vxe-button Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 按钮内容 |
| icon |  | {} |  |  | 被 prefix 替换 |
| prefix | string | {} |  | 3.6.42 | 自定义前缀模板 |
| suffix | string | {} |  | 3.6.42 | 自定义后缀模板 |
| dropdowns |  | {} |  |  | 下拉按钮 |

### vxe-button Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { $event } |  |  | 在单击按钮时触发该事件 |
| dropdown-click |  | { name, option, $event } |  |  | 下拉列表按钮点击时会触发该事件 |

### vxe-button Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 使按钮获取焦点 |
| blur() | Promise |  |  |  | 使按钮失去焦点 |

### vxe-button-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| mode | string | button | text,button |  | 按钮模式,支持文本和按钮 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| status | string |  | primary, success, info, warning, error |  | 按钮的状态 |
| round | boolean | false |  |  | 圆角边框 |
| circle | boolean | false |  |  | 圆角按钮 |
| vertical | boolean | false |  | 3.3.66 | 使用垂直布局 |
| disabled | boolean | false |  |  | 是否禁用 |
| permission-code | string |  |  |  | 权限码 |
| class-name | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| options | array |  |  |  | 按钮列表 |
| options[].content | string |  |  |  |  |
| options[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |
| options[].title | string |  |  |  |  |
| options[].type | string |  | submit,reset |  |  |
| options[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| options[].name | string \| number |  |  |  |  |
| options[].icon | string |  |  |  |  |
| options[].iconRender |  |  |  |  |  |
| options[].iconRender.name | string |  |  |  |  |
| options[].iconRender.props |  |  |  |  |  |
| options[].iconRender.events |  |  |  |  |  |
| options[].prefixIcon | string |  |  |  |  |
| options[].prefixRender |  |  |  |  |  |
| options[].prefixRender.name | string |  |  |  |  |
| options[].prefixRender.props |  |  |  |  |  |
| options[].prefixRender.events |  |  |  |  |  |
| options[].prefixTooltip |  |  |  |  |  |
| options[].prefixTooltip.icon | string |  |  |  |  |
| options[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| options[].prefixTooltip.content | string |  |  |  |  |
| options[].prefixTooltip.theme | string | dark | light,dark |  |  |
| options[].prefixTooltip.enterable | boolean | false |  |  |  |
| options[].prefixTooltip.useHTML | boolean | false |  |  |  |
| options[].suffixIcon | string |  |  |  |  |
| options[].suffixRender |  |  |  |  |  |
| options[].suffixRender.name | string |  |  |  |  |
| options[].suffixRender.props |  |  |  |  |  |
| options[].suffixRender.events |  |  |  |  |  |
| options[].suffixTooltip |  |  |  |  |  |
| options[].suffixTooltip.icon | string |  |  |  |  |
| options[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| options[].suffixTooltip.content | string |  |  |  |  |
| options[].suffixTooltip.theme | string | dark | light,dark |  |  |
| options[].suffixTooltip.enterable | boolean | false |  |  |  |
| options[].suffixTooltip.useHTML | boolean | false |  |  |  |
| options[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| options[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| options[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |
| options[].disabled | boolean | false |  |  |  |
| options[].permissionCode | string |  |  |  |  |
| options[].routerLink | {name,query,params} |  |  |  |  |
| options[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| options[].loading | boolean | false |  |  |  |
| options[].trigger | string | hover | manual,hover,click |  | 触发方式 |
| options[].zIndex | number |  |  |  |  |
| options[].showDropdownIcon | boolean | true |  |  |  |
| options[].dropdownOpenIcon | string |  |  |  |  |
| options[].dropdownCloseIcon | string |  |  |  |  |

### vxe-button-group Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { option, name, $event } |  |  | 在单击按钮时触发该事件 |

## 已知差异

- 官方示例使用 `shadow` 属性设置按钮阴影，API 表未列出该属性，以示例为准。
- 官方示例使用 `mouseenter`、`mouseleave`、`contextmenu` 事件（右键菜单场景配合 `VxeUI.contextMenu.openByEvent`），API Events 表仅列出 `click`、`dropdown-click`，以示例为准。
- 下拉按钮手动模式（`trigger="manual"`）示例调用 `openPanel()`、`closePanel()` 方法，API Methods 表仅列出 `focus()`、`blur()`，以示例为准。
- API 表列出 `prefix-tooltip.useHTML`、`suffix-tooltip.useHTML`，官方示例代码中写为 `useHtml`，以示例为准。
