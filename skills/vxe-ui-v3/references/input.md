---
name: vxe-input
description: 基于 vxe-pc-ui 3.x（Vue 2）编写输入框代码。当用户要求使用 vxe-input 创建文本输入框、搜索框、带前后缀图标/字数统计/浮动标签/清除按钮的输入框，或调整 type、size、width、clearable、editable、readonly 等属性时使用。密码输入用 vxe-password-input，多行文本用 vxe-textarea，数字输入用 vxe-number-input。
---

# vxe-input 输入框

命名约定与易混点：

- `disabled`、`editable=false`、`readonly` 三种状态语义不同：`disabled` 为禁用样式；`editable=false` 保持输入框样式但不可输入；`readonly` 是只读查看模式，渲染成文本。旧版本用 `readonly` 表示不可编辑的场景，建议改用 `editable`，或通过 `setConfig({ inputReadonly: 'obsolete' })` 兼容。
- `showWordCount`、`countMethod` 在 API 表中为 camelCase，模板中写 kebab-case（`show-word-count`、`count-method`）有效。
- `type` 值域 `text`（默认）、`search`；`size` 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div>
    <vxe-input v-model="val" placeholder="请输入内容"></vxe-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: ''
    }
  }
})
</script>
```

## 关键用法模式

### 1. 尺寸与宽度

`size` 设置尺寸大小；`width` 设置宽度，支持固定数值（px）与百分比字符串：

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="特大尺寸" size="xlarge"></vxe-input>
    <vxe-input v-model="val2" placeholder="默认尺寸"></vxe-input>
    <vxe-input v-model="val3" placeholder="小型尺寸" size="small"></vxe-input>
    <vxe-input v-model="val4" placeholder="固定宽度 300px" width="300"></vxe-input>
    <vxe-input v-model="val5" placeholder="百分比宽度 80%" width="80%"></vxe-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '',
      val3: '',
      val4: '',
      val5: ''
    }
  }
})
</script>
```

### 2. 类型

`type="text"` 为文本类型（默认），`type="search"` 为搜索类型：

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="自定义提示语"></vxe-input>
    <vxe-input v-model="val2" type="search" placeholder="搜索类型"></vxe-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: ''
    }
  }
})
</script>
```

### 3. 可清除、去空格与字数统计

`clearable` 在有值时右侧显示清除按钮；`trim` 输入文本后自动去掉左右空格；`showWordCount` 显示字数统计（仅 `type=text,search` 有效），`countMethod` 可自定义字数计算逻辑：

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="可清除" clearable></vxe-input>
    <vxe-input v-model="val2" placeholder="去掉左右空格" trim></vxe-input>
    <vxe-input v-model="val3" placeholder="显示字数统计" show-word-count clearable></vxe-input>
    <vxe-input v-model="val4" placeholder="自定义字数计算" :count-method="countMethod" show-word-count clearable></vxe-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeInputPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '',
      val3: '',
      val4: ''
    }
  },
  methods: {
    countMethod ({ value }) {
      return value.length * 2
    }
  }
})
</script>
```

### 4. 禁用、不可编辑与只读

`disabled` 禁用；`editable=false` 不可编辑但保持输入框样式；`readonly` 只读查看模式（渲染成文本）：

```vue
<template>
  <div>
    <vxe-switch v-model="isDisabled"></vxe-switch>
    <vxe-input v-model="val1" placeholder="禁用" :disabled="isDisabled"></vxe-input>
    <vxe-switch v-model="isEditable"></vxe-switch>
    <vxe-input v-model="val2" :editable="isEditable"></vxe-input>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-input v-model="val3" :readonly="isReadonly"></vxe-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '内容111',
      val3: '内容111',
      isDisabled: true,
      isEditable: false,
      isReadonly: true
    }
  }
})
</script>
```

### 5. 前后缀图标与文本

`prefix-icon`、`suffix-icon` 直接设置前后缀图标；`prefix-config`、`suffix-config` 配置项支持 `icon`（图标）、`content`（文本）等；复杂内容用 `#prefix`、`#suffix` 插槽：

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="val1" prefix-icon="vxe-icon-user-fill" placeholder="自定义前缀图标"></vxe-input>
      <vxe-input v-model="val2" :prefix-config="prefixConfig" placeholder="自定义前缀图标"></vxe-input>
      <vxe-input v-model="val3" :prefix-config="prefixTextConfig" placeholder="自定义前缀文本"></vxe-input>
    </div>
    <div>
      <vxe-input v-model="val4" suffix-icon="vxe-icon-warning-circle-fill" placeholder="自定义后缀图标"></vxe-input>
      <vxe-input v-model="val5" :suffix-config="suffixTextConfig" placeholder="自定义后缀文本"></vxe-input>
    </div>
    <div>
      <vxe-input v-model="val6">
        <template #prefix>
          <span>Http://</span>
        </template>
        <template #suffix>
          <vxe-button status="primary" content="搜索"></vxe-button>
        </template>
      </vxe-input>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeInputPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '',
      val3: '',
      val4: '',
      val5: '',
      val6: '',
      prefixConfig: {
        icon: 'vxe-icon-user-fill'
      } as VxeInputPropTypes.PrefixConfig,
      prefixTextConfig: {
        content: '￥'
      } as VxeInputPropTypes.PrefixConfig,
      suffixTextConfig: {
        content: 'KG'
      } as VxeInputPropTypes.SuffixConfig
    }
  }
})
</script>
```

### 6. 浮动标签

`floatContent` 在输入框上方显示浮动标签：

```vue
<template>
  <div>
    <vxe-input v-model="val" placeholder="显示浮动标签" float-content="万" clearable></vxe-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: ''
    }
  }
})
</script>
```

## API

### vxe-input Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| title | string |  |  | 3.6.47 | 标题提示 |
| type | string | text | text, search |  | 渲染类型 |
| width | string \| number |  |  | 3.18.4 | 宽度 |
| name | string |  |  |  | 原生 name 属性 |
| form | string |  |  |  | 原生 form 属性 |
| trim | boolean | false |  | 3.3.72 | 自动去掉左右空格 |
| clearable | boolean | 默认 false，继承 setConfig.input.clearable |  |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string | 请输入 |  |  | 当值为空时，显示的占位符 |
| float-content | string |  |  | 3.17.23 | 在上方显示浮动标签 |
| float-align | string | center | left,right,center | 3.17.26 | 对齐方式 |
| maxlength | string \| number |  |  |  | 最大长度 |
| max-length | string \| number |  |  |  | 最大长度 |
| multiple | boolean | false |  |  | 只对 type=date,week,month,quarter,year 有效，是否启用多选 |
| readonly | boolean | false |  |  | 只读查看模式，该模式下会渲染成文本 |
| disabled | boolean | false |  |  | 是否禁用 |
| class-name | string |  |  |  | 附加 className |
| prefix-icon | string |  |  |  | 头部图标 |
| prefix-config | VxeInputPropTypes.PrefixConfig |  |  | 3.12.33 | 前缀配置项 |
| prefix-config.icon | string |  |  |  | 图标 |
| prefix-config.content | string |  |  |  | 文本 |
| prefix-config.status | string |  | primary, success, info, warning, error |  | 状态颜色 |
| suffix-icon | string |  |  |  | 尾部图标 |
| suffix-config | VxeInputPropTypes.SuffixConfig |  |  | 3.12.33 | 后缀配置项 |
| suffix-config.icon | string |  |  |  | 图标 |
| suffix-config.content | string |  |  |  | 文本 |
| suffix-config.status | string |  | primary, success, info, warning, error |  | 状态颜色 |
| min | string \| number |  |  |  | 只对 type=number,integer,float,amount 有效，最小值 |
| max | string \| number |  |  |  | 只对 type=number,integer,float,amount 有效，最大值 |
| step | number \| string | 1 |  |  | 只对 type=number,integer,float,amount 有效，数字间隔 |
| digits | number \| string | 默认 2，继承 setConfig.input.digits |  |  | 只对 type=float,amount 有效，小数位数 |
| align | string | left | left, center, right |  | 内容对齐方式 |
| exponential | boolean | 默认 false，继承 setConfig.input.exponential |  |  | 只对 type=number,integer,float,amount 有效，数值是否允许输入科学计数 |
| controls | boolean | 默认 true，继承 setConfig.input.controls |  |  | 只对 type=number,integer,float,amount 有效，是否显示控制按钮 |
| show-word-count | boolean | false |  |  | 只对 type=text,search 有效，是否显示字数统计 |
| count-method | boolean | false |  |  | 只对 showWordCount 有效，自定义字数计算方法 |
| start-date | number \| string \| Date | 默认 new Date(1900, 0, 1)，继承 setConfig.input.startDate |  |  | 只对 type=date,datetime,week,month,quarter,year 有效，设置面板起始日期 |
| end-date | number \| string \| Date | 默认 new Date(2100, 0, 1)，继承 setConfig.input.endDate |  |  | 只对 type=date,datetime,week,month,quarter,year 有效，设置面板结束日期 |
| start-week | number \| string |  | 0, 1, 2, 3, 4, 5, 6 |  | 即将废弃，请使用 start-day |
| start-day | number \| string | 默认 1，继承 setConfig.input.startDay | 0, 1, 2, 3, 4, 5, 6 |  | 设置每周的起始日期是星期几 |
| select-day | number \| string | 默认 1，继承 setConfig.input.selectDay | 0, 1, 2, 3, 4, 5, 6 |  | 只对 type=week 有效，设置周视图选中后返回星期几 |
| label-format | string | 继承 setConfig.input.labelFormat |  |  | 只对 type=date,datetime,week,month,quarter,year 有效，输入框中显示的日期格式 |
| value-format | string | 继承 setConfig.input.valueFormat |  |  | 只对 type=date,datetime,week,month,quarter,year 有效，绑定值的返回格式，默认返回 Date 类型，如果指定格式则返回字符串 |
| editable | boolean | 默认 true，继承 setConfig.input.editable |  |  | 是否允许编辑，该模式下会保持输入框样式 |
| disabled-method | ({ date, viewType }) => boolean |  |  |  | 只对 type=date,datetime,week,month,quarter,year 有效，该方法的返回值用来决定该日期是否允许选中 |
| festival-method | ({ date, viewType }) => any |  |  |  | 只对 type=date,datetime,week,month,quarter,year 有效，该方法用于返回对应日期显示的节日 |
| transfer | boolean | 默认 false，继承 setConfig.input.transfer |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| show-tooltip | boolean | false |  | 3.17.25 | 是否在输入时显示工具提示 |
| tooltip-config | VxeInputPropTypes.TooltipConfig |  |  | 3.17.25 | tooltip 配置项 |
| tooltip-config.theme | string | dark | dark, light |  |  |
| tooltip-config.contentMethod | (params: { type, value, label, inputValue }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |
| tooltip-config.enterable | boolean | true |  |  |  |
| tooltip-config.isArrow | boolean | true |  |  |  |
| tooltip-config.useHtml | boolean | false |  |  |  |
| tooltip-config.enterDelay | number | 0 |  |  |  |
| tooltip-config.leaveDelay | number | 300 |  |  |  |

### vxe-input Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 前缀图标模板 |
| suffix |  | {} |  |  | 后缀图标模板 |

### vxe-input Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| input |  | { value, $event } |  |  | 在键盘输入时触发该事件 |
| change |  | { value, $event } |  |  | 在键盘输入时值发生变化时触发该事件 |
| lazy-change |  | { value, $event } |  | 4.9.38 | 与 change 的区别是不会实时触发,与原生输入框事件行为一致 |
| keydown |  | { value, $event } |  |  | 在键盘输入按下时触发该事件 |
| keyup |  | { value, $event } |  |  | 在键盘输入按下弹起时触发该事件 |
| click |  | { value, $event } |  |  | 在点击输入框时触发该事件 |
| focus |  | { value, $event } |  |  | 在输入框聚焦时触发该事件 |
| blur |  | { value, $event } |  |  | 在输入框失焦时触发该事件 |
| clear |  | { value, $event } |  |  | 在点击右侧清除按钮时触发该事件 |
| search-click |  | { value, $event } |  |  | 只对 type=search 有效，在点击右侧搜索按钮时触发该事件 |
| toggle-visible |  | { value, visible, $event } |  |  | 只对 type=password 有效，在点击右侧切换按钮时触发该事件 |
| prev-number |  | { value, $event } |  |  | 只对 type=number 有效，在点击右侧向上按钮时触发该事件 |
| next-number |  | { value, $event } |  |  | 只对 type=number 有效，在点击右侧向下按钮时触发该事件 |
| prefix-click |  | { value, $event } |  |  | 在点击头部图标时触发该事件 |
| suffix-click |  | { value, $event } |  |  | 在点击尾部图标时触发该事件 |
| date-prev |  | { viewType, viewDate, value, $event } |  |  | 只对 type=date,datetime,week,month,year 有效，在点击上一个视图按钮时触发该事件 |
| date-today |  | { value, $event } |  |  | 只对 type=date,datetime,week,month,year 有效，在点击到今天视图按钮时触发该事件 |
| date-next |  | { viewType, viewDate, value, $event } |  |  | 只对 type=date,datetime,week,month,year 有效，在点击下一个视图按钮时触发该事件 |

### vxe-input Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 使输入框获取焦点 |
| blur() | Promise |  |  |  | 使输入框失去焦点 |
| select() | Promise |  |  |  | 使输入框选中内容 |
