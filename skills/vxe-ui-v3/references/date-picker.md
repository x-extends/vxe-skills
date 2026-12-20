---
name: vxe-date-picker
description: 基于 vxe-pc-ui 3.x（Vue 2）编写日期选择代码。当用户要求使用 vxe-date-picker / vxe-date-range-picker / vxe-date-panel 选择日期、日期范围、时间，或调整 value-format、label-format、type、multiple、start-date/end-date、shortcut-config、popup-config 等属性时使用。周/月/季/年类型同样使用 vxe-date-picker 的 type 属性切换。
---

# vxe-date-picker 日期选择（含 vxe-date-range-picker、vxe-date-panel）

命名约定与易混点：

- `type` 是面板类型（`date/time/datetime/week/month/quarter/year`），默认 `date`；`vxe-date-range-picker` 与 `vxe-date-panel` 同样支持 `type`。
- `value-format` 自定义绑定值的返回格式（如 `date`、`timestamp`、`dd/MM/yyyy`），`label-format` 自定义显示的日期格式；两者独立，`label-format` 不影响绑定值。
- `start-date`、`end-date` 限制可选择的起始/结束日期（联动限制用两个组件互相传值）；`min-date`、`max-date` 设置面板最小/最大可选日期；`disabled-method` 按日期动态禁用。
- `popup-config.trigger` 取值 `default`（默认）/`icon`（点击图标）/`manual`（手动控制）；`transfer` 将面板挂载到 body 避免被表格/弹窗遮挡（嵌入场景必设，推荐用 `popup-config.transfer`）。
- 图标统一 `vxe-icon-*` 前缀；日期计算使用 `XEUtils`（`toDateString`、`getWhatDay` 等）。

## 最小示例

```vue
<template>
  <div>
    <vxe-date-picker v-model="val" placeholder="请选择日期" clearable></vxe-date-picker>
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

### 1. 绑定值格式（value-format / label-format）

默认绑定值与显示格式均为 `yyyy-MM-dd` 字符串；`value-format="date"` 绑定 `Date` 对象，`value-format="timestamp"` 绑定时间戳，也可传入自定义格式（如 `dd/MM/yyyy`）；`label-format` 只改显示不改绑定值：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" value-format="date" clearable></vxe-date-picker>
    <div>{{ val1 }}</div>
    <vxe-date-picker v-model="val2" value-format="timestamp" clearable></vxe-date-picker>
    <div>{{ val2 }}</div>
    <vxe-date-picker v-model="val3" value-format="dd/MM/yyyy" clearable></vxe-date-picker>
    <div>{{ val3 }}</div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: new Date(),
      val2: Date.now(),
      val3: '01/01/2025'
    }
  }
})
</script>
```

### 2. 日期范围 vxe-date-range-picker

`v-model` 绑定字符串（`'2025-10-10,2025-12-01'`）或数组（`['2025-10-10', '2025-12-01']`）；也可用 `v-model:start-value`、`v-model:end-value` 双向绑定起止值；`value-type="auto|array|string"` 控制绑定值类型：

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" clearable></vxe-date-range-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" clearable></vxe-date-range-picker>
    <div>{{ startDate }}</div>
    <div>{{ endDate }}</div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '2025-10-10,2025-12-01',
      startDate: '2025-10-10',
      endDate: '2025-12-01'
    }
  }
})
</script>
```

`linked-panels` 让两个日期面板联动显示；`auto-close` 默认选择完成后自动关闭面板，`show-confirm-button` 开启确认按钮（配合 `@confirm` 事件）。

### 3. 限制日期范围

`start-date`、`end-date` 互相传值限制两个选择器的可选范围；`min-date`、`max-date` 设置面板最小/最大可选日期；`disabled-method` 按日期返回 `true` 禁用（返回值决定该日期是否允许选中）：

```vue
<template>
  <div>
    <vxe-date-picker v-model="startVal" :end-date="endVal" placeholder="开始日期" clearable></vxe-date-picker>
    <vxe-date-picker v-model="endVal" :start-date="startVal" placeholder="结束日期" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      startVal: '',
      endVal: ''
    }
  }
})
</script>
```

`disabled-method` 限制指定日期区间：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="限制日期范围" :disabled-method="disabledDateMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const val1 = '2020-04-15'

    const disabledDateMethod: VxeDatePickerPropTypes.DisabledMethod = (params) => {
      const { date } = params
      const minDate = new Date(2020, 3, 10)
      const maxDate = new Date(2020, 4, 5)
      // 限制只允许选择 2020-04-10 ~ 2020-05-05 之间
      return date < minDate || date > maxDate
    }

    return {
      val1,
      disabledDateMethod
    }
  }
})
</script>
```

### 4. 多选与数量限制

`multiple` 开启日期多选，`limit-count` 限制选择数量，`value-sort`（date-panel）自动将选中值按大小排序，`default-mode` 控制多选模式下面板默认以第一个或最后一个值展示：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="日期多选" clearable multiple></vxe-date-picker>
    <vxe-date-picker v-model="val2" placeholder="限制数量" limit-count="2" clearable multiple></vxe-date-picker>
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

### 5. 快捷按钮 shortcut-config

`shortcut-config.options` 配置快捷按钮列表（`content`、`clickMethod`）；`position` 取值 `top/bottom/left/right/header/footer`（默认 `left`）；`options.code` 支持内置编码（如 `now/prev/minus/plus`，范围选择为 `last1/last7/last30` 等）：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

export default Vue.extend({
  data () {
    const shortcutConfig: VxeDatePickerPropTypes.ShortcutConfig = {
      options: []
    }
    return {
      val1: '',
      shortcutConfig
    }
  },
  created () {
    this.shortcutConfig.options = [
      {
        name: '1',
        content: '今天',
        clickMethod: () => {
          this.val1 = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
        }
      },
      {
        name: '2',
        content: '昨天',
        clickMethod: () => {
          this.val1 = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd')
        }
      },
      {
        name: '3',
        content: '明天',
        clickMethod: () => {
          this.val1 = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd')
        }
      }
    ]
  }
})
</script>
```

也可以用 `#top`、`#bottom`、`#left`、`#right` 插槽自定义面板内容（按钮内操作后可用 `hidePanel()` 关闭面板）：

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1">
      <template #top>
        <vxe-tag status="primary" @click="selectTodayEvent">选择今天</vxe-tag>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

export default Vue.extend({
  data () {
    return {
      val1: ''
    }
  },
  methods: {
    selectTodayEvent () {
      const $datePicker = this.$refs.datePickerRef as VxeDatePickerInstance
      if ($datePicker) {
        $datePicker.hidePanel()
      }
      this.val1 = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
    }
  }
})
</script>
```

### 6. 节假日与小圆点 festival-method

`festival-method` 返回 `{ notice, important, label, extra }`：`notice` 显示小圆点，`important` 标记重要节日，`label` 显示节日名称，`extra` 右上角额外文字；配合 `VxeDatePickerDefines.DateFestivalInfo` 类型：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="小圆点" :festival-method="festivalNoticeMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeDatePickerPropTypes, VxeDatePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

export default Vue.extend({
  data () {
    const val1 = '2020-10-01'

    const noticeMaps: Record<string, VxeDatePickerDefines.DateFestivalInfo> = {
      20200910: {
        notice: true, // 显示小圆点事件通知
        important: true, // 是否标记为重要节日
        label: '活动'
      },
      20201015: {
        notice: true,
        important: true,
        label: '聚餐'
      }
    }

    const festivalNoticeMethod: VxeDatePickerPropTypes.FestivalMethod = (params) => {
      const { date, viewType } = params
      if (viewType === 'date' || viewType === 'day') {
        const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
        return noticeMaps[ymd] || { label: '无' }
      }
    }

    return {
      val1,
      festivalNoticeMethod
    }
  }
})
</script>
```

### 7. 禁用、只读与默认值

`disabled` 禁用，`readonly` 只读（保持值但不可修改）；`default-date` 设置日期面板默认日期（打开面板时的定位日期），`default-time` 设置默认时间；`editable` 控制是否允许输入，`placeholder` 设置占位符：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="禁用" disabled></vxe-date-picker>
    <vxe-date-picker v-model="val2" :readonly="true"></vxe-date-picker>
    <vxe-date-picker v-model="val3" placeholder="面板默认值" default-date="2025-02-01"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '2025-10-01',
      val3: ''
    }
  }
})
</script>
```

### 8. 弹出面板配置 popup-config

`popup-config.trigger` 取值 `default`/`icon`/`manual`；`placement`、`defaultPlacement` 控制面板方向；`transfer` 挂载到 body（嵌入表格/弹窗时防遮挡）；`width`、`height`、`zIndex`、`appendTo`、`className` 自定义面板：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: '2025-10-01',
      popupConfig: {
        trigger: 'default'
      } as VxeDatePickerPropTypes.PopupConfig
    }
  }
})
</script>
```

### 9. 掩码输入 masked-config

`masked-config.isMasked` 启用输入掩码（按格式自动填充占位符），`isArrow` 启用方向键操作，`maskPlaceholder` 设置掩码占位符（默认 `*`），`align` 设置对齐方式：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: '',
      maskedConfig: {
        isMasked: true
      } as VxeDatePickerPropTypes.MaskedConfig
    }
  }
})
</script>
```

### 10. 时间配置 time-config

`type="datetime"` 或 `type="time"` 时，`time-config.hours/minutes/seconds` 自定义可选时/分/秒列表（数字数组或 `{ label, value, disabled }` 数组）；`hourDisabledMethod`/`minuteDisabledMethod`/`secondDisabledMethod` 按值禁用选项；`time-format` 自定义显示时间格式：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :time-config="timeConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: '',
      timeConfig: {
        hours: [9, 10, 11, 14, 15, 16],
        minuteDisabledMethod ({ minute }) {
          return minute % 10 !== 0
        }
      } as VxeDatePickerPropTypes.TimeConfig
    }
  }
})
</script>
```

### 11. 尺寸、图标与事件

`size` 值域 `xlarge/large/default/medium/small/mini`；`prefix-icon`/`suffix-icon` 设置前后缀图标（或 `#prefix`/`#suffix` 插槽自定义）；事件 `@change`（值改变）、`@clear`（点击清除按钮）、`@confirm`（点击确定按钮，4.10.5+）；实例方法 `focus()`、`blur()`、`showPanel()`、`hidePanel()`、`setModelValue(value)`：

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" size="small" prefix-icon="vxe-icon-lock-fill" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" clearable>
      <template #prefix>
        <vxe-icon name="lock-fill" status="error"></vxe-icon>
      </template>
    </vxe-date-picker>
    <vxe-date-picker v-model="val3" @change="changeEvent" @clear="clearEvent"></vxe-date-picker>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '',
      val3: ''
    }
  },
  methods: {
    changeEvent ({ value }) {
      VxeUI.modal.message({ content: `值变为 ${value}` })
    },
    clearEvent () {
      VxeUI.modal.message({ content: '清除值' })
    }
  }
})
</script>
```

### 12. 面板组件 vxe-date-panel

`vxe-date-panel` 是不带输入框的纯日期面板，`v-model` 绑定值；`getModelValue()`/`setPanelDate(date)`/`getPanelDate()` 获取/设置面板日期；`checkValue(inputLabel)` 校验输入值；`confirmByEvent(event)` 模拟确认；适合嵌入自定义容器（如弹窗、侧栏）：

```vue
<template>
  <div>
    <vxe-date-panel v-model="val" type="date"></vxe-date-panel>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: '2025-06-06'
    }
  }
})
</script>
```

## API

### vxe-date-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| type | string |  | "date" \| "time" \| "datetime" \| "week" \| "month" \| "quarter" \| "year" |  | 类型 |
| clearable | boolean |  |  |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string |  |  |  | 当值为空时，显示的占位符 |
| multiple | boolean |  |  |  | 是否多选 |
| limit-count | number |  |  | 3.3.99 | 限制选择数量 |
| disabled | boolean | false |  |  | 是否禁用 |
| editable | boolean | true |  |  | 是否允许输入 |
| readonly | boolean | false |  |  | 是否只读 |
| label-format | string |  |  |  | 自定义显示的日期格式 |
| value-format | string |  |  |  | 自定义绑定值的返回格式 |
| time-format | string |  |  | 3.6.26 | 只对 time,datetime 有效，自定义显示时间的格式 |
| default-date | Date \| string |  |  | 3.6.3 | 设置日期面板的默认日期 |
| default-time | Date \| string |  |  | 3.10.22 | 设置日期面板的默认时间 |
| parse-input-method | (params: {inputValue, type}) => Date \| null |  |  | 3.18.13 | 自定义解析 |
| start-date | Date \| string |  |  |  | 限制起始日期 |
| end-date | Date \| string |  |  |  | 限制结束日期 |
| min-date | Date \| string | new Date(1900, 0, 1) |  |  | 设置日期面板的最小可选日期 |
| max-date | Date \| string | new Date(2100, 0, 1) |  |  | 设置日期面板的最大可选日期 |
| show-clear-button | boolean | false |  | 3.6.0 | 是否显示重置按钮 |
| show-confirm-button | boolean |  |  | 3.6.0 | 是否显示取消按钮 |
| time-config | VxeDatePickerPropTypes.TimeConfig |  |  | 3.12.18 |  |
| time-config.hours | number[] \| {label, value, disabled}[] |  |  |  |  |
| time-config.minutes | number[] \| {label, value, disabled}[] |  |  |  |  |
| time-config.seconds | number[] \| {label, value, disabled}[] |  |  |  |  |
| time-config.hourDisabledMethod |  | ({ hour }) => boolean |  |  |  |
| time-config.minuteDisabledMethod |  | ({ minute }) => boolean |  |  |  |
| time-config.secondDisabledMethod |  | ({ second }) => boolean |  |  |  |
| masked-config | VxeDatePickerPropTypes.MaskedConfig |  |  | 3.15.3 | 掩码输入配置项 |
| masked-config.enabled | boolean | false |  |  | 是否启用 |
| masked-config.isArrow | boolean | false |  |  | 是否启用方向键操作 |
| masked-config.isMasked | boolean | false |  |  | 是否启用输入掩码 |
| masked-config.maskPlaceholder | string | * |  |  | 掩码占位符 |
| masked-config.align | string | left | left,right | 3.15.6 | 对齐方式 |
| shortcut-config | VxeDatePickerPropTypes.ShortcutConfig |  |  | 3.3.70 | 快捷按钮配置项 |
| shortcut-config.enabled |  |  |  |  | 是否启用 |
| shortcut-config.position | string | left | top,bottom,left,right,header,footer |  | 显示位置 |
| shortcut-config.align |  |  |  |  | 按钮对齐方式 |
| shortcut-config.mode |  |  |  |  | 按钮模式 |
| shortcut-config.options | array |  |  |  | 按钮列表 |
| shortcut-config.options[].content | string |  |  |  |  |
| shortcut-config.options[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |
| shortcut-config.options[].title | string |  |  |  |  |
| shortcut-config.options[].type | string |  | submit,reset |  |  |
| shortcut-config.options[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| shortcut-config.options[].name | string \| number |  |  |  |  |
| shortcut-config.options[].icon | string |  |  |  |  |
| shortcut-config.options[].iconRender |  |  |  |  |  |
| shortcut-config.options[].iconRender.name | string |  |  |  |  |
| shortcut-config.options[].iconRender.props |  |  |  |  |  |
| shortcut-config.options[].iconRender.events |  |  |  |  |  |
| shortcut-config.options[].prefixIcon | string |  |  |  |  |
| shortcut-config.options[].prefixRender |  |  |  |  |  |
| shortcut-config.options[].prefixRender.name | string |  |  |  |  |
| shortcut-config.options[].prefixRender.props |  |  |  |  |  |
| shortcut-config.options[].prefixRender.events |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.icon | string |  |  |  |  |
| shortcut-config.options[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| shortcut-config.options[].prefixTooltip.content | string |  |  |  |  |
| shortcut-config.options[].prefixTooltip.theme | string | dark | light,dark |  |  |
| shortcut-config.options[].prefixTooltip.enterable | boolean | false |  |  |  |
| shortcut-config.options[].prefixTooltip.useHTML | boolean | false |  |  |  |
| shortcut-config.options[].suffixIcon | string |  |  |  |  |
| shortcut-config.options[].suffixRender |  |  |  |  |  |
| shortcut-config.options[].suffixRender.name | string |  |  |  |  |
| shortcut-config.options[].suffixRender.props |  |  |  |  |  |
| shortcut-config.options[].suffixRender.events |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.icon | string |  |  |  |  |
| shortcut-config.options[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| shortcut-config.options[].suffixTooltip.content | string |  |  |  |  |
| shortcut-config.options[].suffixTooltip.theme | string | dark | light,dark |  |  |
| shortcut-config.options[].suffixTooltip.enterable | boolean | false |  |  |  |
| shortcut-config.options[].suffixTooltip.useHTML | boolean | false |  |  |  |
| shortcut-config.options[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| shortcut-config.options[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| shortcut-config.options[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |
| shortcut-config.options[].disabled | boolean | false |  |  |  |
| shortcut-config.options[].permissionCode | string |  |  |  |  |
| shortcut-config.options[].routerLink | {name,query,params} |  |  |  |  |
| shortcut-config.options[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| shortcut-config.options[].loading | boolean | false |  |  |  |
| shortcut-config.options[].trigger | string | hover | manual,hover,click |  | 触发方式 |
| shortcut-config.options[].zIndex | number |  |  |  |  |
| shortcut-config.options[].popupConfig |  |  |  |  |  |
| shortcut-config.options[].popupConfig.placement | string | bottom | top, bottom |  |  |
| shortcut-config.options[].popupConfig.zIndex | number, string |  |  |  |  |
| shortcut-config.options[].popupConfig.transfer | boolean |  |  |  |  |
| shortcut-config.options[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |
| shortcut-config.options[].popupConfig.className | string \| (({}) => string) |  |  |  |  |
| shortcut-config.options[].showDropdownIcon | boolean | true |  |  |  |
| shortcut-config.options[].dropdownOpenIcon | string |  |  |  |  |
| shortcut-config.options[].dropdownCloseIcon | string |  |  |  |  |
| shortcut-config.options[].clickMethod |  | { option } |  |  | 自定义按钮被点击时的方法 |
| shortcut-config.options[].code | string |  | now,prev,next,minus,plus | 3.6.0 | 按钮编码，支持全局指令 |
| shortcut-config.clickMethod |  | { option } |  |  | 所有按钮点击的处理方法 |
| shortcut-config.autoClose |  |  |  |  | 快捷按钮选择后是否关闭日期面板 |
| disabled-method | ({ date, viewType }) => boolean |  |  | 3.7.17 | 禁用指定日期，该方法的返回值用来决定该日期是否允许选中 |
| festival-method | ({ date, viewType }) => any |  |  |  | 节假日渲染，该方法用于返回对应日期显示的节日 |
| popup-config | VxeDatePickerPropTypes.PopupConfig |  |  | 3.12.0 | 下拉面板配置项 |
| popup-config.enabled | boolean | true |  | 3.15.2 | 是否启用 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom | 3.13.18 | 默认显示下拉面板的方向 |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |
| popup-config.width | number, string |  |  |  | 宽度 |
| popup-config.height | number, string |  |  |  | 高度 |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |

### vxe-date-picker Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 自定义前缀图标插槽模板 |
| suffix |  | {} |  |  | 自定义后缀图标插槽模板 |
| header |  | {} |  | 3.3.65 | 自定义自定义头部插槽模板 |
| footer |  | {} |  | 3.3.65 | 自定义自定义尾部插槽模板 |
| top |  | {} |  | 3.3.65 | 自定义顶部插槽模板 |
| bottom |  | {} |  | 3.3.65 | 自定义底部插槽模板 |
| left |  | {} |  | 3.3.65 | 自定义左侧插槽模板 |
| right |  | {} |  | 3.3.65 | 自定义右侧插槽模板 |

### vxe-date-picker Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| clear |  | { value, $event } |  |  | 在点击清除按钮时触发该事件 |
| confirm |  | { value, $event } |  | 3.10.5 | 点击确定按钮时会触发该事件 |

### vxe-date-picker Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 获取焦点 |
| blur() | Promise |  |  |  | 失去焦点 |
| showPanel() | Promise |  |  |  | 显示下拉面板 |
| hidePanel() | Promise |  |  |  | 隐藏下拉面板 |
| setModelValue(value) | void | value: string \| Date |  | 3.6.0 |  |
| setModelValueByEvent(event, value) | void | event: Event, value: string \| Date |  | 3.6.0 |  |

### vxe-date-panel Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| type | string |  | "date" \| "time" \| "datetime" \| "week" \| "month" \| "quarter" \| "year" |  | 类型 |
| clearable | boolean |  |  |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string |  |  |  | 当值为空时，显示的占位符 |
| multiple | boolean |  |  |  | 是否多选 |
| limit-count | number |  |  | 4.3.95 | 限制选择数量 |
| disabled | boolean | false |  |  | 是否禁用 |
| readonly | boolean | false |  | 4.0.50 | 是否只读 |
| cell-class-name | string \| ({ data, viewType, type }) => string |  |  | 3.14.28 | 给日期面板的单元格附加 className |
| label-format | string |  |  |  | 自定义显示的日期格式 |
| value-format | string |  |  |  | 自定义绑定值的返回格式 |
| time-format | string |  |  | 3.6.26 | 只对 time,datetime 有效，自定义显示时间的格式 |
| value-sort | boolean | false |  | 3.15.24 | 用于 multiple 模式，自动将按小到大进行排序 |
| default-mode | string | first | first,last | 3.15.24 | 用于 multiple 模式，当选中值时，视图的显示默认，默认以第一个值来展示视图，可以指定 first 或 last |
| default-date | Date \| string |  |  |  | 设置日期面板的默认日期 |
| default-time | Date \| string |  |  | 3.10.22 | 设置日期面板的默认时间 |
| start-date | Date \| string |  |  |  | 限制起始日期 |
| end-date | Date \| string |  |  |  | 限制结束日期 |
| min-date | Date \| string | new Date(1900, 0, 1) |  |  | 设置日期面板的最小可选日期 |
| max-date | Date \| string | new Date(2100, 0, 1) |  |  | 设置日期面板的最大可选日期 |
| time-config | VxeDatePanelPropTypes.TimeConfig |  |  | 3.12.18 | 时间配置项 |
| time-config.hours | number[] \| {label, value, disabled}[] |  |  |  | 自定义小时选项列表 |
| time-config.minutes | number[] \| {label, value, disabled}[] |  |  |  | 自定义分钟选项列表 |
| time-config.seconds | number[] \| {label, value, disabled}[] |  |  |  | 自定义秒选项列表 |
| time-config.hourDisabledMethod |  | ({ hour }) => boolean |  |  | 禁用小时选项，该方法的返回值用于决定该选项是否允许被选择 |
| time-config.minuteDisabledMethod |  | ({ minute }) => boolean |  |  | 禁用分钟选项，该方法的返回值用于决定该选项是否允许被选择 |
| time-config.secondDisabledMethod |  | ({ second }) => boolean |  |  | 禁用秒选项，该方法的返回值用于决定该选项是否允许被选择 |

### vxe-date-panel Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getModelValue() | string |  |  |  | 获取绑定值 |
| setPanelDate(date) | Promise | date: Date |  |  |  |
| getPanelDate() |  | Date |  |  | 获取面板日期 |
| checkValue(inputLabel) |  | inputLabel: string |  |  |  |
| confirmByEvent(event) | Promise | event: Event |  |  |  |

### vxe-date-range-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string \| array |  |  |  | v-model 绑定值 |
| start-value | string \| Date |  |  |  | 双向绑定起始值 |
| end-value | string \| Date |  |  |  | 双向绑定结束值 |
| type | string |  | "date" \| "time" \| "datetime" \| "week" \| "month" \| "quarter" \| "year" |  | 类型 |
| clearable | boolean |  |  |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string |  |  |  | 当值为空时，显示的占位符 |
| disabled | boolean | false |  |  | 是否禁用 |
| readonly | boolean | false |  |  | 是否只读 |
| label-format | string |  |  |  | 自定义显示的日期格式 |
| value-format | string |  |  |  | 自定义绑定值的返回格式 |
| time-format | string |  |  | 3.6.26 | 只对 time,datetime 有效，自定义显示时间的格式 |
| value-type | string | auto | auto,array,string | 4.9.25 | 绑定值类型，支持字符串和数组，默认自动识别 |
| auto-close | boolean | true |  |  | 是否在选择完成后自动关闭日期面板 |
| default-date | Date \| string \| Date[] \| string[] |  |  | 3.10.22 | 设置日期面板的默认日期 |
| default-time | Date \| string \| Date[] \| string[] |  |  | 3.10.22 | 设置日期面板的默认时间 |
| show-clear-button | boolean | true |  |  | 是否显示重置按钮 |
| show-confirm-button | boolean |  |  |  | 是否显示取消按钮 |
| linked-panels | boolean | false |  | 3.14.29 | 是否在两个日期面板之间的联动 |
| time-config | VxeDateRangePickerPropTypes.TimeConfig |  |  | 3.12.18 |  |
| time-config.hours | number[] \| {label, value, disabled}[] |  |  |  |  |
| time-config.minutes | number[] \| {label, value, disabled}[] |  |  |  |  |
| time-config.seconds | number[] \| {label, value, disabled}[] |  |  |  |  |
| time-config.hourDisabledMethod |  | ({ hour }) => boolean |  |  |  |
| time-config.minuteDisabledMethod |  | ({ minute }) => boolean |  |  |  |
| time-config.secondDisabledMethod |  | ({ second }) => boolean |  |  |  |
| shortcut-config | VxeDateRangePickerPropTypes.ShortcutConfig |  |  |  | 快捷按钮配置项 |
| shortcut-config.enabled |  |  |  |  | 是否启用 |
| shortcut-config.position | string | left | top,bottom,left,right,header,footer |  | 显示位置 |
| shortcut-config.align |  |  |  |  | 按钮对齐方式 |
| shortcut-config.mode |  |  |  |  | 按钮模式 |
| shortcut-config.options | array |  |  |  | 按钮列表 |
| shortcut-config.options[].content | string |  |  |  |  |
| shortcut-config.options[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |
| shortcut-config.options[].title | string |  |  |  |  |
| shortcut-config.options[].type | string |  | submit,reset |  |  |
| shortcut-config.options[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| shortcut-config.options[].name | string \| number |  |  |  |  |
| shortcut-config.options[].icon | string |  |  |  |  |
| shortcut-config.options[].iconRender |  |  |  |  |  |
| shortcut-config.options[].iconRender.name | string |  |  |  |  |
| shortcut-config.options[].iconRender.props |  |  |  |  |  |
| shortcut-config.options[].iconRender.events |  |  |  |  |  |
| shortcut-config.options[].prefixIcon | string |  |  |  |  |
| shortcut-config.options[].prefixRender |  |  |  |  |  |
| shortcut-config.options[].prefixRender.name | string |  |  |  |  |
| shortcut-config.options[].prefixRender.props |  |  |  |  |  |
| shortcut-config.options[].prefixRender.events |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.icon | string |  |  |  |  |
| shortcut-config.options[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| shortcut-config.options[].prefixTooltip.content | string |  |  |  |  |
| shortcut-config.options[].prefixTooltip.theme | string | dark | light,dark |  |  |
| shortcut-config.options[].prefixTooltip.enterable | boolean | false |  |  |  |
| shortcut-config.options[].prefixTooltip.useHTML | boolean | false |  |  |  |
| shortcut-config.options[].suffixIcon | string |  |  |  |  |
| shortcut-config.options[].suffixRender |  |  |  |  |  |
| shortcut-config.options[].suffixRender.name | string |  |  |  |  |
| shortcut-config.options[].suffixRender.props |  |  |  |  |  |
| shortcut-config.options[].suffixRender.events |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.icon | string |  |  |  |  |
| shortcut-config.options[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| shortcut-config.options[].suffixTooltip.content | string |  |  |  |  |
| shortcut-config.options[].suffixTooltip.theme | string | dark | light,dark |  |  |
| shortcut-config.options[].suffixTooltip.enterable | boolean | false |  |  |  |
| shortcut-config.options[].suffixTooltip.useHTML | boolean | false |  |  |  |
| shortcut-config.options[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| shortcut-config.options[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| shortcut-config.options[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |
| shortcut-config.options[].disabled | boolean | false |  |  |  |
| shortcut-config.options[].permissionCode | string |  |  |  |  |
| shortcut-config.options[].routerLink | {name,query,params} |  |  |  |  |
| shortcut-config.options[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| shortcut-config.options[].loading | boolean | false |  |  |  |
| shortcut-config.options[].trigger | string | hover | manual,hover,click |  | 触发方式 |
| shortcut-config.options[].zIndex | number |  |  |  |  |
| shortcut-config.options[].popupConfig |  |  |  |  |  |
| shortcut-config.options[].popupConfig.placement | string | bottom | top, bottom |  |  |
| shortcut-config.options[].popupConfig.zIndex | number, string |  |  |  |  |
| shortcut-config.options[].popupConfig.transfer | boolean |  |  |  |  |
| shortcut-config.options[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |
| shortcut-config.options[].popupConfig.className | string \| (({}) => string) |  |  |  |  |
| shortcut-config.options[].showDropdownIcon | boolean | true |  |  |  |
| shortcut-config.options[].dropdownOpenIcon | string |  |  |  |  |
| shortcut-config.options[].dropdownCloseIcon | string |  |  |  |  |
| shortcut-config.options[].clickMethod |  | { option } |  |  | 自定义按钮被点击时的方法 |
| shortcut-config.options[].code | string |  | last1,last3,last7,last30,last60,last90,last180 |  | 按钮编码，支持全局指令 |
| shortcut-config.clickMethod |  | { option } |  |  | 所有按钮点击的处理方法 |
| shortcut-config.autoClose |  |  |  |  | 快捷按钮选择后是否关闭日期面板 |
| disabled-method | ({ date, viewType }) => boolean |  |  | 3.7.17 | 禁用指定日期，该方法的返回值用来决定该日期是否允许选中 |
| festival-method | ({ date, viewType }) => any |  |  |  | 节假日渲染，该方法用于返回对应日期显示的节日 |
| popup-config | VxeDateRangePickerPropTypes.PopupConfig |  |  | 3.12.0 | 下拉面板配置项 |
| popup-config.enabled | boolean | true |  | 3.15.2 | 是否启用 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom | 3.13.18 | 默认显示下拉面板的方向 |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |
| popup-config.width | number, string |  |  |  | 宽度 |
| popup-config.height | number, string |  |  |  | 高度 |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |

### vxe-date-range-picker Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 自定义前缀图标模板 |
| suffix |  | {} |  |  | 自定义后缀图标模板 |
| header |  | {} |  |  | 自定义头部模板 |
| footer |  | {} |  |  | 自定义尾部模板 |
| top |  | {} |  |  | 自定义顶部插槽模板 |
| bottom |  | {} |  |  | 自定义底部插槽模板 |
| left |  | {} |  |  | 自定义左侧插槽模板 |
| right |  | {} |  |  | 自定义右侧插槽模板 |

### vxe-date-range-picker Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, isFinish, startValue, endValue, $event } |  |  | 在值发生改变时触发该事件 |
| partial-change |  | { value, isFinish, startValue, endValue, $event } |  | 3.21.18 | 在日期范围中任意一端发生改变时触发该事件 |
| clear |  | { value, startValue, endValue, $event } |  |  | 在点击清除按钮时触发该事件 |
| confirm |  | { value, startValue, endValue, $event } |  | 3.10.5 | 点击确定按钮时会触发该事件 |

### vxe-date-range-picker Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 获取焦点 |
| blur() | Promise |  |  |  | 失去焦点 |
| showPanel() | Promise |  |  |  | 显示日期面板 |
| hidePanel() | Promise |  |  |  | 隐藏日期面板 |
| setModelValue(startValue, endValue) | void | startValue: string, endValue: string |  |  |  |
| setModelValueByEvent(event, startValue, endValue) | void | event: Event, startValue: string, endValue: string |  |  |  |
