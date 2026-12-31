---
name: vxe-date-picker
description: 基于 vxe-pc-ui 的 Vue 3 编写日期选择代码。当用户要求使用 vxe-date-picker / vxe-date-range-picker / vxe-date-panel 选择日期、日期范围、时间，或调整 value-format、label-format、type、multiple、start-date/end-date、shortcut-config、popup-config 等属性时使用。周/月/季/年类型同样使用 vxe-date-picker 的 type 属性切换。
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

<script lang="ts" setup>
import { ref } from 'vue'

const val = ref('')
</script>
```

## 关键用法模式

### 1. 日期类型

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="特大尺寸" size="xlarge"></vxe-date-picker>
    <vxe-date-picker v-model="val2" placeholder="大型尺寸" size="large"></vxe-date-picker>
    <vxe-date-picker v-model="val3" placeholder="默认尺寸"></vxe-date-picker>
    <vxe-date-picker v-model="val4" placeholder="中等尺寸" size="medium"></vxe-date-picker>
    <vxe-date-picker v-model="val5" placeholder="小型尺寸" size="small"></vxe-date-picker>
    <vxe-date-picker v-model="val6" placeholder="超小尺寸" size="mini"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2026-08-15')
const val2 = ref('2026-08-15')
const val3 = ref('2026-08-15')
const val4 = ref('2026-08-15')
const val5 = ref('2026-08-15')
const val6 = ref('2026-08-15')
</script>
```

#### 绑定值格式

**绑定值格式**：绑定值，默认 string 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" clearable></vxe-date-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-picker v-model="val2" clearable></vxe-date-picker>
    <div>{{ val2 }}</div>
    <br>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('2025-06-06')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" value-format="date" clearable></vxe-date-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-picker v-model="val2" value-format="date" clearable></vxe-date-picker>
    <div>{{ val2 }}</div>
    <br>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(new Date())
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" value-format="timestamp" clearable></vxe-date-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-picker v-model="val2" value-format="timestamp" clearable></vxe-date-picker>
    <div>{{ val2 }}</div>
    <br>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(Date.now())
</script>
```

**自定义格式**：通过 `value-format`="dd/MM/yyyy" 设置自定义的格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" value-format="dd/MM/yyyy" clearable></vxe-date-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-picker v-model="val2" value-format="dd/MM/yyyy" clearable></vxe-date-picker>
    <div>{{ val2 }}</div>
    <br>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref('01/01/2025')
</script>
```

#### 显示值格式

**显示值格式**：通过 `label-format`="dd/MM/yyyy" 设置自定义显示的格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" label-format="dd/MM/yyyy" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" label-format="dd/MM/yyyy" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref('2025-01-01')
</script>
```

#### 自定义解析

**自定义解析**：在某些特定的场景，需要同时支持手动输入多种特定格式时，可以通过 `parse-input-method` 来重写解析逻辑

```vue
<template>
  <div>
    <vxe-notice-bar content="同时支持多种解析格式：yyyy-MM-dd，dd/MM/yyyy，yyyyMMdd，timestamp"></vxe-notice-bar>
    <vxe-date-picker v-model="val1" :parse-input-method="parseDateMethod" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import type { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref(null)

const parseDateMethod: VxeDatePickerPropTypes.ParseInputMethod = ({ inputValue }) => {
  if (!inputValue) {
    return null
  }

  // 按顺序优先级解析，返回第一个匹配的日期
  const formats = ['yyyy-MM-dd', 'dd/MM/yyyy', 'yyyyMMdd', 'timestamp']
  for (const format of formats) {
    const date = XEUtils.toStringDate(inputValue, format)
    if (XEUtils.isValidDate(date)) {
      return date
    }
  }
  return null
}
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" clearable show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-switch v-model="isDisabled"></vxe-switch>

    <vxe-date-picker v-model="val1" placeholder="禁用" :disabled="isDisabled"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isDisabled = ref(true)
const val1 = ref('')
</script>
```

#### 查看模式

**查看模式**：通过设置 `readonly` 设置为查看模式，显示为文本

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>

    <vxe-date-picker v-model="val1" :readonly="isReadonly"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isReadonly = ref(true)
const val1 = ref('2025-10-01')
</script>
```

#### 禁用输入

**禁用输入**：通过设置 `editable` 设置是否允许输入日期

**小提示**：该参数是禁止在输入框手动输入日期，并非只读效果

```vue
<template>
  <div>
    <vxe-switch v-model="isEditable"></vxe-switch>

    <vxe-date-picker v-model="val1" :editable="isEditable"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isEditable = ref(false)
const val1 = ref()
</script>
```

**同步关闭下拉面板**：如果希望同时关闭下拉面板选择，可以通过 `popup-config`.`enabled` 来关闭日期面板

```vue
<template>
  <div>
    <vxe-switch v-model="isEditable"></vxe-switch>

    <vxe-date-picker v-model="val1" :editable="isEditable" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const isEditable = ref(false)
const val1 = ref()

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

#### 多选

**多选**：演示 `date-picker` 的多选

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="日期多选" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**限制选择数量**：通过 `limit-count` 限制选择数量

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="日期多选" limit-count="2" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自动关闭

**自动关闭**：通过设置 `auto-close` 日期面板是否自动关闭，关闭后可以通过点击确认按钮关闭日期面板

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" :auto-close="false" show-confirm-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**同时显示清除按钮**：通过 `auto-close` 设置同时显示清除按钮

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" :auto-close="false" clearable show-confirm-button show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 掩码输入

##### 掩码输入

**掩码输入**：通过 `masked-config`.`isMasked` 来启用掩码输入，也可以全局设置 `masked-config`.`enabled` 来启用

            | 0-9 | 数字键输入 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" :masked-config="maskedConfig" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026-06-18')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 方向键操作

**方向键操作**：通过 `masked-config`.`isArrow` 来启用方向键操作，对于全键盘操作时该功能将非常适用

            | Arrow Up ↑ | 当前选择的值递增 |
            | Arrow Down ↓ | 向左移动数值输入区间 |
            | Arrow Left ← | 当前选择的值递减 |
            | Arrow Right → | 向右移动数值输入区间 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026-06-18')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 掩码格式

**掩码格式**：通过 `label-format` 设置自定义显示的格式，会自动识别掩码格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" label-format="dd/MM/yyyy" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" label-format="dd/MM/yyyy" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 自定义占位符

**自定义占位符**：通过 `masked-config`.`maskPlaceholder` 来自定义掩码占位符

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义占位符" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  maskPlaceholder: '_'
})
</script>
```

##### 对齐方式

**对齐方式**：通过 `masked-config`.`align` 来设置对齐方式

```vue
<template>
  <div>
    <vxe-radio-group v-model="maskedConfig.align">
      <vxe-radio-button checked-value="left" content="左对齐"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="右对齐"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-date-picker v-model="val1" placeholder="对齐方式" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  align: 'right',
  maskPlaceholder: '_'
})
</script>
```

#### 快捷按钮

##### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '今天' },
    { code: 'prev', content: '前一天' },
    { code: 'next', content: '后一天' }
  ]
})
</script>
```

##### 按钮状态颜色

**按钮状态颜色**：演示 `date-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '今天', status: 'primary' },
    { code: 'prev', content: '前一天', status: 'success' },
    { code: 'next', content: '后一天', status: 'error' }
  ]
})
</script>
```

##### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-picker v-model="val1" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'now', content: '今天' },
    { code: 'prev', content: '前一天' },
    { code: 'next', content: '后一天' }
  ]
})
</script>
```

##### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '今天',
      clickMethod () {
        val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '昨天',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '明天',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 限制日期范围

**限制日期范围**：通过设置 `start-date` 与 `end-date` 来限制日期可选范围

```vue
<template>
  <div>
    <vxe-date-picker v-model="startVal" :end-date="endVal" placeholder="开始日期" clearable></vxe-date-picker>
    <vxe-date-picker v-model="endVal" :start-date="startVal" placeholder="结束日期" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startVal = ref('')
const endVal = ref('')
</script>
```

#### 禁用指定日期

**禁用指定日期**：通过设置 `disabled-method` 限制指定日期范围外的任意日期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="限制日期范围" :disabled-method="disabledDateMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2020-04-15')

const disabledDateMethod: VxeDatePickerPropTypes.DisabledMethod = (params) => {
  const { date } = params
  const minDate = new Date(2020, 3, 10)
  const maxDate = new Date(2020, 4, 5)
  // 限制只允许选择 2020-04-10 ~ 2020-05-05 之间
  return date < minDate || date > maxDate
}
</script>
```

**限制只能选择周五**：通过 `disabled-method` 开启禁用方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="限制只能选择周五" :disabled-method="disabledDateMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const disabledDateMethod: VxeDatePickerPropTypes.DisabledMethod = (params) => {
  const { date } = params
  // 限制只能选择周五
  return date.getDay() !== 5
}
</script>
```

#### 自定义前缀图标

**自定义前缀图标**：通过 `prefix-icon` 设置前缀图标

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" prefix-icon="vxe-icon-lock-fill" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" clearable>
      <template #prefix>
        <vxe-icon name="lock-fill" status="error"></vxe-icon>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自定义后缀图标

**自定义后缀图标**：通过 `suffix-icon` 设置后缀图标

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" suffix-icon="vxe-icon-lock-fill" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" clearable>
      <template #suffix>
        <vxe-icon name="lock-fill" status="error"></vxe-icon>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 自定义设置

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="面板默认值" default-date="2025-02-01"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 触发方式

**触发方式**：通过设置 `popup-config`.`trigger` 设置下拉面板的触发方式

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="popupConfig.trigger">
        <vxe-radio-button checked-value="default" content="默认"></vxe-radio-button>
        <vxe-radio-button checked-value="icon" content="点击图标"></vxe-radio-button>
        <vxe-radio-button checked-value="manual" content="手动"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-picker v-model="val1" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2025-10-01')
const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  trigger: 'default'
})
</script>
```

#### 小圆点

**小圆点**：可以用于标注出某个日期的行程记录等

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="小圆点" :festival-method="festivalNoticeMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes, VxeDatePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('2020-10-01')

// 渲染日期小圆点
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
  },
  20201108: {
    notice: true,
    label: '爬山'
  },
  20201222: {
    notice: true,
    label: '游泳'
  }
}

const festivalNoticeMethod: VxeDatePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return noticeMaps[ymd] || { label: '无' }
  }
}
</script>
```

#### 农历及节假日

**农历及节假日**：可以很简单的实现农历节日以及对应时间的节假日信息

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="农历及节假日" :festival-method="festivalCalendarMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes, VxeDatePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('2020-10-01')

// 显示日期农历节假日
const calendarMaps: Record<string, VxeDatePickerDefines.DateFestivalInfo> = {
  20200930: {
    label: '十四' // 显示节日名称
  },
  20201001: {
    label: '国庆节,中秋节', // 如果同一天拥有多个节日重叠，用逗号分开
    important: true, // 是否标记为重要节日
    extra: '休' // 右上角额外显示的名称
  },
  20201002: {
    label: '十六',
    extra: '休'
  },
  20201003: {
    label: '十七',
    extra: '休'
  },
  20201004: {
    label: '十八',
    extra: '休'
  },
  20201005: {
    label: '十九',
    extra: '休'
  },
  20201006: {
    label: '二十',
    extra: '休'
  },
  20201007: {
    label: '廿一',
    extra: '休'
  },
  20201008: {
    label: '寒霜',
    important: true,
    extra: '休'
  },
  20201009: {
    label: '廿三'
  },
  20201010: {
    label: '廿四',
    extra: {
      label: '班',
      important: true // 是否标记为重要节日
    }
  }
}

const festivalCalendarMethod: VxeDatePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return calendarMaps[ymd] || { label: '无' }
  }
}
</script>
```

#### 自定义插槽模板

##### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1">
      <template #top>
        <vxe-tag status="primary" @click="selectTodayEvent">选择今天</vxe-tag>
        <vxe-tag status="primary" @click="selectPrevDayEvent">选择昨天</vxe-tag>
        <vxe-tag status="primary" @click="selectNextDayEvent">选择明天</vxe-tag>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

##### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1">
      <template #bottom>
        <vxe-tag status="success" @click="selectTodayEvent">选择今天</vxe-tag>
        <vxe-tag status="success" @click="selectPrevDayEvent">选择昨天</vxe-tag>
        <vxe-tag status="success" @click="selectNextDayEvent">选择明天</vxe-tag>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

##### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectTodayEvent">选择今天</vxe-button>
          <vxe-button mode="text" @click="selectPrevDayEvent">选择昨天</vxe-button>
          <vxe-button mode="text" @click="selectNextDayEvent">选择明天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

##### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectTodayEvent">选择今天</vxe-button>
          <vxe-button mode="text" @click="selectPrevDayEvent">选择昨天</vxe-button>
          <vxe-button mode="text" @click="selectNextDayEvent">选择明天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

### 2. 时间类型

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" placeholder="特大尺寸" size="xlarge"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="time" placeholder="大型尺寸" size="large"></vxe-date-picker>
    <vxe-date-picker v-model="val3" type="time" placeholder="默认尺寸"></vxe-date-picker>
    <vxe-date-picker v-model="val4" type="time" placeholder="中等尺寸" size="medium"></vxe-date-picker>
    <vxe-date-picker v-model="val5" type="time" placeholder="小型尺寸" size="small"></vxe-date-picker>
    <vxe-date-picker v-model="val6" type="time" placeholder="超小尺寸" size="mini"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref('')
const val4 = ref('')
const val5 = ref('')
const val6 = ref('')
</script>
```

#### 绑定值格式

**绑定值格式**：时间类型，设置 `type`=time，默认是 string 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="time" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('10:10:30')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" value-format="date" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="time" value-format="date" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(new Date())
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" value-format="timestamp" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="time" value-format="timestamp" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(Date.now())
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" clearable show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 禁用

**禁用**：演示 `date-picker` 的禁用

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="时间选择" type="time" clearable disabled></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自定义格式

**自定义格式**：显示时分，通过 `value-format` 指定格式化

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="时:分" type="time" value-format="HH:mm" label-format="HH:mm" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**只显示小时**：通过 `value-format` 设置值格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="时" type="time" value-format="HH" label-format="HH" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**显示格式**：通过 `time-format` 指定格式化，只改变显示值，不改变绑定值类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="时" type="time" time-format="HH:mm" label-format="HH:mm" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 掩码输入

##### 掩码输入

**掩码输入**：通过 `masked-config`.`isMasked` 来启用掩码输入，也可以全局设置 `masked-config`.`enabled` 来启用

            | 0-9 | 数字键输入 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" type="time" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" type="time" :masked-config="maskedConfig" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('12:30:40')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 方向键操作

**方向键操作**：通过 `masked-config`.`isArrow` 来启用方向键操作，对于全键盘操作时该功能将非常适用

            | Arrow Up ↑ | 当前选择的值递增 |
            | Arrow Down ↓ | 向左移动数值输入区间 |
            | Arrow Left ← | 当前选择的值递减 |
            | Arrow Right → | 向右移动数值输入区间 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="time" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="time" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('12:30:40')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 掩码格式

**掩码格式**：通过 `label-format` 设置自定义显示的格式，会自动识别掩码格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="time" label-format="HH时mm分ss秒" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="time" label-format="HH时mm分ss秒" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 自定义占位符

**自定义占位符**：通过 `masked-config`.`maskPlaceholder` 来自定义掩码占位符

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义占位符" type="time" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  maskPlaceholder: '_'
})
</script>
```

##### 对齐方式

**对齐方式**：通过 `masked-config`.`align` 来设置对齐方式

```vue
<template>
  <div>
    <vxe-radio-group v-model="maskedConfig.align">
      <vxe-radio-button checked-value="left" content="左对齐"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="右对齐"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-date-picker v-model="val1" placeholder="对齐方式" type="time" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  align: 'right',
  maskPlaceholder: '_'
})
</script>
```

#### 快捷按钮

##### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '此刻',
      clickMethod () {
        val1.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
      }
    }
  ]
})
</script>
```

#### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-time` 自定义设置

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="面板默认值" type="time" default-time="10:30:10"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 禁用时间选项

**禁用时间选项**：通过 `time-config`.`hourDisabledMethod`，`time-config`.`minuteDisabledMethod`，`time-config`.`secondDisabledMethod` 来禁用时间列表选项

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  hourDisabledMethod ({ hour }) {
    return hour % 2 === 0
  },
  minuteDisabledMethod ({ minute }) {
    return minute % 5 === 0
  },
  secondDisabledMethod ({ second }) {
    return second % 10 === 0
  }
})
</script>
```

#### 自定义时间选项

**自定义时间选项**：通过 `time-config`.`hours` 自定义小时选项列表

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18]
})
</script>
```

**自定义分钟选项**：通过 `time-config`.`minutes` 自定义分钟选项列表

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55]
})
</script>
```

**自定义秒选项**：通过 `time-config`.`seconds` 自定义秒选项列表

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

**完整示例**：演示 `date-picker` 的完整示例

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="time" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18],
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55],
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

#### 自定义插槽模板

##### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="time">
      <template #top>
        <vxe-button mode="text" status="primary" @click="selectNowEvent">选择现在</vxe-button>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectNowEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

##### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="time">
      <template #bottom>
        <vxe-button mode="text" status="primary" @click="selectNowEvent">选择现在</vxe-button>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectNowEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

##### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="time">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectNowEvent">选择现在</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectNowEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

##### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="time">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectNowEvent">选择现在</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectNowEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

### 3. 日期带时间类型

#### 绑定值格式

**绑定值格式**：日期带时间类型，设置 `type`=datetime，默认是 string 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="datetime"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('2025-06-06 10:10:30')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" value-format="date"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="datetime" value-format="date"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(new Date())
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" value-format="timestamp"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="datetime" value-format="timestamp"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(Date.now())
</script>
```

**自定义格式**：通过 `value-format`="dd/MM/yyyy HH:mm:ss" 设置自定义的格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" value-format="dd/MM/yyyy HH:mm:ss"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="datetime" value-format="dd/MM/yyyy HH:mm:ss"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref('01/01/2025 12:30:00')
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" clearable show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="禁用" type="datetime" disabled></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 禁用输入

**禁用输入**：通过设置 `editable` 设置是否允许输入日期

```vue
<template>
  <div>
    <vxe-switch v-model="isEditable"></vxe-switch>

    <vxe-date-picker v-model="val1" type="datetime" :editable="isEditable"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isEditable = ref(false)
const val1 = ref()
</script>
```

#### 多选

**多选**：演示 `date-picker` 的多选

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="日期和时间多选" type="datetime" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**限制选择数量**：通过 `limit-count` 限制选择数量

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="日期和时间多选" type="datetime" limit-count="2" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自定义格式

**自定义格式**：显示时分，通过 `value-format`、`label-format` 指定格式化

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="年-月-日 时:分" type="datetime" value-format="yyyy-MM-dd HH:mm" label-format="yyyy-MM-dd HH:mm" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**只显示小时**：通过 `value-format` 设置值格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="年-月-日 时" type="datetime" value-format="yyyy-MM-dd HH" label-format="yyyy-MM-dd HH" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**显示格式**：通过 `time-format` 指定格式化，只改变显示值，不改变绑定值类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="年-月-日 时:分" type="datetime" time-format="HH:mm" label-format="yyyy-MM-dd HH:mm" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自定义解析

**自定义解析**：在某些特定的场景，需要同时支持手动输入多种特定格式时，可以通过 `parse-input-method` 来重写解析逻辑

```vue
<template>
  <div>
    <vxe-notice-bar content="同时支持多种解析格式：yyyy-MM-dd HH:mm:ss，dd/MM/yyyy HH:mm:ss，yyyyMMddHHmmss，timestamp"></vxe-notice-bar>
    <vxe-date-picker v-model="val1" type="datetime" :parse-input-method="parseDateMethod" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import type { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref(null)

const parseDateMethod: VxeDatePickerPropTypes.ParseInputMethod = ({ inputValue }) => {
  if (!inputValue) {
    return null
  }

  // 按顺序优先级解析，返回第一个匹配的日期
  const formats = ['yyyy-MM-dd HH:mm:ss', 'dd/MM/yyyy HH:mm:ss', 'yyyyMMddHHmmss', 'timestamp']
  for (const format of formats) {
    const date = XEUtils.toStringDate(inputValue, format)
    if (XEUtils.isValidDate(date)) {
      return date
    }
  }
  return null
}
</script>
```

#### 掩码输入

##### 掩码输入

**掩码输入**：通过 `masked-config`.`isMasked` 来启用掩码输入，也可以全局设置 `masked-config`.`enabled` 来启用

            | 0-9 | 数字键输入 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" type="datetime" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" :masked-config="maskedConfig" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026-06-18 10:30:40')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 方向键操作

**方向键操作**：通过 `masked-config`.`isArrow` 来启用方向键操作，对于全键盘操作时该功能将非常适用

            | Arrow Up ↑ | 当前选择的值递增 |
            | Arrow Down ↓ | 向左移动数值输入区间 |
            | Arrow Left ← | 当前选择的值递减 |
            | Arrow Right → | 向右移动数值输入区间 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="datetime" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="datetime" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026-06-18 10:30:40')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 掩码格式

**掩码格式**：通过 `label-format` 设置自定义显示的格式，会自动识别掩码格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="datetime" label-format="dd/MM/yyyy HH:mm:ss" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="datetime" label-format="dd/MM/yyyy HH:mm:ss" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 自定义占位符

**自定义占位符**：通过 `masked-config`.`maskPlaceholder` 来自定义掩码占位符

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义占位符" type="datetime" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  maskPlaceholder: '_'
})
</script>
```

##### 对齐方式

**对齐方式**：通过 `masked-config`.`align` 来设置对齐方式

```vue
<template>
  <div>
    <vxe-radio-group v-model="maskedConfig.align">
      <vxe-radio-button checked-value="left" content="左对齐"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="右对齐"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-date-picker v-model="val1" placeholder="对齐方式" type="datetime" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  align: 'right',
  maskPlaceholder: '_'
})
</script>
```

#### 快捷按钮

##### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '今天' },
    { code: 'prev', content: '前一天' },
    { code: 'next', content: '后一天' }
  ]
})
</script>
```

##### 按钮状态颜色

**按钮状态颜色**：演示 `date-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '今天', status: 'primary' },
    { code: 'prev', content: '前一天', status: 'success' },
    { code: 'next', content: '后一天', status: 'error' }
  ]
})
</script>
```

##### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-picker v-model="val1" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'now', content: '今天' },
    { code: 'prev', content: '前一天' },
    { code: 'next', content: '后一天' }
  ]
})
</script>
```

##### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '今天',
      clickMethod () {
        val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
      }
    },
    {
      name: '2',
      content: '昨天',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd HH:mm:ss')
      }
    },
    {
      name: '3',
      content: '明天',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd HH:mm:ss')
      }
    }
  ]
})
</script>
```

#### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 和 `default-time` 分别自定义设置

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="面板默认日期值" type="datetime" default-date="2025-02-01"></vxe-date-picker>
    <vxe-date-picker v-model="val2" placeholder="面板默认时间值" type="datetime" default-time="10:30:10"></vxe-date-picker>
    <vxe-date-picker v-model="val3" placeholder="面板默认日期和时间值" type="datetime" default-date="2025-02-01" default-time="10:30:10"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref('')
</script>
```

#### 禁用时间选项

**禁用时间选项**：通过 `time-config`.`hourDisabledMethod`，`time-config`.`minuteDisabledMethod`，`time-config`.`secondDisabledMethod` 来禁用时间列表选项

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  hourDisabledMethod ({ hour }) {
    return hour % 2 === 0
  },
  minuteDisabledMethod ({ minute }) {
    return minute % 5 === 0
  },
  secondDisabledMethod ({ second }) {
    return second % 10 === 0
  }
})
</script>
```

#### 自定义时间选项

**自定义时间选项**：通过 `time-config`.`hours` 自定义小时选项列表

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18]
})
</script>
```

**自定义分钟选项**：通过 `time-config`.`minutes` 自定义分钟选项列表

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55]
})
</script>
```

**自定义秒选项**：通过 `time-config`.`seconds` 自定义秒选项列表

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

**完整示例**：演示 `date-picker` 的完整示例

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" :time-config="timeConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const timeConfig = reactive<VxeDatePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18],
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55],
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

#### 小圆点

**小圆点**：可以用于标注出某个日期的行程记录等

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" placeholder="小圆点" :festival-method="festivalNoticeMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes, VxeDatePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('2020-10-01 00:00:00')

// 渲染日期小圆点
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
  },
  20201108: {
    notice: true,
    label: '爬山'
  },
  20201222: {
    notice: true,
    label: '游泳'
  }
}

const festivalNoticeMethod: VxeDatePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return noticeMaps[ymd] || { label: '无' }
  }
}
</script>
```

#### 农历及节假日

**农历及节假日**：可以很简单的实现农历节日以及对应时间的节假日信息

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="datetime" placeholder="农历及节假日" :festival-method="festivalCalendarMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes, VxeDatePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('2020-10-01 00:00:00')

// 显示日期农历节假日
const calendarMaps: Record<string, VxeDatePickerDefines.DateFestivalInfo> = {
  20200930: {
    label: '十四' // 显示节日名称
  },
  20201001: {
    label: '国庆节,中秋节', // 如果同一天拥有多个节日重叠，用逗号分开
    important: true, // 是否标记为重要节日
    extra: '休' // 右上角额外显示的名称
  },
  20201002: {
    label: '十六',
    extra: '休'
  },
  20201003: {
    label: '十七',
    extra: '休'
  },
  20201004: {
    label: '十八',
    extra: '休'
  },
  20201005: {
    label: '十九',
    extra: '休'
  },
  20201006: {
    label: '二十',
    extra: '休'
  },
  20201007: {
    label: '廿一',
    extra: '休'
  },
  20201008: {
    label: '寒霜',
    important: true,
    extra: '休'
  },
  20201009: {
    label: '廿三'
  },
  20201010: {
    label: '廿四',
    extra: {
      label: '班',
      important: true // 是否标记为重要节日
    }
  }
}

const festivalCalendarMethod: VxeDatePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return calendarMaps[ymd] || { label: '无' }
  }
}
</script>
```

#### 自定义插槽模板

##### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="datetime">
      <template #top>
        <vxe-button mode="text" status="primary" @click="selectTodayEvent">选择今天</vxe-button>
        <vxe-button mode="text" @click="selectPrevDayEvent">选择昨天</vxe-button>
        <vxe-button mode="text" @click="selectNextDayEvent">选择明天</vxe-button>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd HH:mm:ss')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd HH:mm:ss')
}
</script>
```

##### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="datetime">
      <template #bottom>
        <vxe-button mode="text" status="primary" @click="selectTodayEvent">选择今天</vxe-button>
        <vxe-button mode="text" @click="selectPrevDayEvent">选择昨天</vxe-button>
        <vxe-button mode="text" @click="selectNextDayEvent">选择明天</vxe-button>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd HH:mm:ss')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd HH:mm:ss')
}
</script>
```

##### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="datetime">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectTodayEvent">选择今天</vxe-button>
          <vxe-button mode="text" @click="selectPrevDayEvent">选择昨天</vxe-button>
          <vxe-button mode="text" @click="selectNextDayEvent">选择明天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd HH:mm:ss')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd HH:mm:ss')
}
</script>
```

##### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="datetime">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectTodayEvent">选择今天</vxe-button>
          <vxe-button mode="text" @click="selectPrevDayEvent">选择昨天</vxe-button>
          <vxe-button mode="text" @click="selectNextDayEvent">选择明天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectTodayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
}

const selectPrevDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -1), 'yyyy-MM-dd HH:mm:ss')
}

const selectNextDayEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 1), 'yyyy-MM-dd HH:mm:ss')
}
</script>
```

### 4. 周类型

#### 绑定值格式

**绑定值格式**：周类型，设置 `type`=week，默认是 string 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="week"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('2025-06-06')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week" value-format="date"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="week" value-format="date"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(new Date())
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week" value-format="timestamp"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="week" value-format="timestamp"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(Date.now())
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week" clearable show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="禁用" type="week" disabled></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 多选

**多选**：演示 `date-picker` 的多选

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周多选" type="week" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**限制选择数量**：通过 `limit-count` 限制选择数量

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周多选" type="week" limit-count="2" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自定义周的开始日

**自定义周的开始日**：默认周一开始，通过设置 `start-day` 来自定义一周的开始日

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周选择，周一开始" type="week" :start-day="1"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**周二开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周选择，周二开始" type="week" :start-day="2"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**周三开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周选择，周三开始" type="week" :start-day="3"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**周四开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周选择，周四开始" type="week" :start-day="4" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**周五开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周选择，周五开始" type="week" :start-day="5" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**周六开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周选择，周六开始" type="week" :start-day="6" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**周日开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="周选择，周天开始" type="week" :start-day="0"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自定义返回值

**自定义返回值**：默认返回周一，设置 `select-day` 来自定义返回日期

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="指定返回周五" type="week" :select-day="5"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 快捷按钮

##### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '本周' },
    { code: 'prev', content: '前一周' },
    { code: 'next', content: '后一周' }
  ]
})
</script>
```

##### 按钮状态颜色

**按钮状态颜色**：演示 `date-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '本周', status: 'primary' },
    { code: 'prev', content: '前一周', status: 'success' },
    { code: 'next', content: '后一周', status: 'error' }
  ]
})
</script>
```

##### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-picker v-model="val1" type="week" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'now', content: '本周' },
    { code: 'prev', content: '前一周' },
    { code: 'next', content: '后一周' }
  ]
})
</script>
```

##### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="week" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '本周',
      clickMethod () {
        val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '上周',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), -1), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '下周',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), 1), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 自定义设置

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="面板默认值" type="week" default-date="2025-02-01"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 自定义插槽模板

##### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="week">
      <template #top>
        <vxe-button mode="text" status="primary" @click="selectWeekEvent">选择本周</vxe-button>
        <vxe-button mode="text" @click="selectPrevWeekEvent">选择上一周</vxe-button>
        <vxe-button mode="text" @click="selectNextWeekEvent">选择下一周</vxe-button>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

##### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="week">
      <template #bottom>
        <vxe-button mode="text" status="primary" @click="selectWeekEvent">选择本周</vxe-button>
        <vxe-button mode="text" @click="selectPrevWeekEvent">选择上一周</vxe-button>
        <vxe-button mode="text" @click="selectNextWeekEvent">选择下一周</vxe-button>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

##### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="week">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectWeekEvent">选择本周</vxe-button>
          <vxe-button mode="text" @click="selectPrevWeekEvent">选择上一周</vxe-button>
          <vxe-button mode="text" @click="selectNextWeekEvent">选择下一周</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

##### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-picker ref="datePickerRef" v-model="val1" type="week">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectWeekEvent">选择本周</vxe-button>
          <vxe-button mode="text" @click="selectPrevWeekEvent">选择上一周</vxe-button>
          <vxe-button mode="text" @click="selectNextWeekEvent">选择下一周</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const datePickerRef = ref<VxeDatePickerInstance>()

const val1 = ref('')

const selectWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}

const selectPrevWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), -1), 'yyyy-MM-dd')
}

const selectNextWeekEvent = () => {
  const $datePicker = datePickerRef.value
  if ($datePicker) {
    $datePicker.hidePanel()
  }
  val1.value = XEUtils.toDateString(XEUtils.getWhatWeek(new Date(), 1), 'yyyy-MM-dd')
}
</script>
```

### 5. 月度类型

#### 绑定值格式

**绑定值格式**：月类型，设置 `type`=month，默认是 string 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="month"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('2025-06-06')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month" value-format="date"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="month" value-format="date"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(new Date())
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month" value-format="timestamp"></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="month" value-format="timestamp"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(Date.now())
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month" clearable show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 多选

**多选**：演示 `date-picker` 的多选

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="月份多选" type="month" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**限制选择数量**：通过 `limit-count` 限制选择数量

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="月份多选" type="month" limit-count="2" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 掩码输入

##### 掩码输入

**掩码输入**：通过 `masked-config`.`isMasked` 来启用掩码输入，也可以全局设置 `masked-config`.`enabled` 来启用

            | 0-9 | 数字键输入 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" type="month" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" type="month" :masked-config="maskedConfig" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026-06')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 方向键操作

**方向键操作**：通过 `masked-config`.`isArrow` 来启用方向键操作，对于全键盘操作时该功能将非常适用

            | Arrow Up ↑ | 当前选择的值递增 |
            | Arrow Down ↓ | 向左移动数值输入区间 |
            | Arrow Left ← | 当前选择的值递减 |
            | Arrow Right → | 向右移动数值输入区间 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="month" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="month" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026-06')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 掩码格式

**掩码格式**：通过 `label-format` 设置自定义显示的格式，会自动识别掩码格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="month" label-format="MM/yyyy" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="month" label-format="MM/yyyy" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 自定义占位符

**自定义占位符**：通过 `masked-config`.`maskPlaceholder` 来自定义掩码占位符

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义占位符" type="month" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  maskPlaceholder: '_'
})
</script>
```

##### 对齐方式

**对齐方式**：通过 `masked-config`.`align` 来设置对齐方式

```vue
<template>
  <div>
    <vxe-radio-group v-model="maskedConfig.align">
      <vxe-radio-button checked-value="left" content="左对齐"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="右对齐"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-date-picker v-model="val1" placeholder="对齐方式" type="month" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  align: 'right',
  maskPlaceholder: '_'
})
</script>
```

#### 快捷按钮

##### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '本月' },
    { code: 'prev', content: '前一月' },
    { code: 'next', content: '后一月' }
  ]
})
</script>
```

##### 按钮状态颜色

**按钮状态颜色**：演示 `date-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '本月', status: 'primary' },
    { code: 'prev', content: '前一月', status: 'success' },
    { code: 'next', content: '后一月', status: 'error' }
  ]
})
</script>
```

##### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-picker v-model="val1" type="month" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'now', content: '本月' },
    { code: 'prev', content: '前一月' },
    { code: 'next', content: '后一月' }
  ]
})
</script>
```

##### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="month" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '本月',
      clickMethod () {
        val1.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '上月',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatMonth(new Date(), -1), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '下月',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatMonth(new Date(), 1), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 自定义设置

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="面板默认值" type="month" default-date="2024-02-01"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 6. 季度类型

#### 绑定值格式

**绑定值格式**：季度类型，设置 `type`=quarter，默认是 string 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="quarter" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('2025-01-01')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" value-format="date" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="quarter" value-format="date" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(new Date())
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" value-format="timestamp" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="quarter" value-format="timestamp" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(Date.now())
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" clearable show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 多选

**多选**：演示 `date-picker` 的多选

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="季度多选" type="quarter" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**限制选择数量**：通过 `limit-count` 限制选择数量

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="季度多选" type="quarter" limit-count="2" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 快捷按钮

##### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '本季度' },
    { code: 'prev', content: '前一季度' },
    { code: 'next', content: '后一季度' }
  ]
})
</script>
```

##### 按钮状态颜色

**按钮状态颜色**：演示 `date-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '本季度', status: 'primary' },
    { code: 'prev', content: '前一季度', status: 'success' },
    { code: 'next', content: '后一季度', status: 'error' }
  ]
})
</script>
```

##### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-picker v-model="val1" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'now', content: '本季度' },
    { code: 'prev', content: '前一季度' },
    { code: 'next', content: '后一季度' }
  ]
})
</script>
```

##### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '本季度',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatQuarter(new Date(), 0), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '上季度',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatQuarter(new Date(), -1), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '下季度',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatQuarter(new Date(), 1), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 自定义设置

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="面板默认值" type="quarter" default-date="2024-02-01"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 7. 年度类型

#### 绑定值格式

**绑定值格式**：年类型，设置 `type`=year，默认是 string 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="year" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('2025-01-01')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" value-format="date" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="year" value-format="date" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(new Date())
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" value-format="timestamp" clearable></vxe-date-picker>
    <vxe-date-picker v-model="val2" type="year" value-format="timestamp" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(Date.now())
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" clearable show-clear-button></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 多选

**多选**：演示 `date-picker` 的多选

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="年份多选" type="year" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**限制选择数量**：通过 `limit-count` 限制选择数量

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="年份多选" type="year" limit-count="2" clearable multiple></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

#### 掩码输入

##### 掩码输入

**掩码输入**：通过 `masked-config`.`isMasked` 来启用掩码输入，也可以全局设置 `masked-config`.`enabled` 来启用

            | 0-9 | 数字键输入 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" type="year" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="掩码输入" type="year" :masked-config="maskedConfig" :popup-config="popupConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 方向键操作

**方向键操作**：通过 `masked-config`.`isArrow` 来启用方向键操作，对于全键盘操作时该功能将非常适用

            | Arrow Up ↑ | 当前选择的值递增 |
            | Arrow Down ↓ | 向左移动数值输入区间 |
            | Arrow Left ← | 当前选择的值递减 |
            | Arrow Right → | 向右移动数值输入区间 |
            | Enter | 按回车确认输入 |
          

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="year" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="可方向键操作" type="year" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2026')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 掩码格式

**掩码格式**：通过 `label-format` 设置自定义显示的格式，会自动识别掩码格式

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="year" label-format="yyyy年" :masked-config="maskedConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})
</script>
```

**关闭日期面板**：还可以通过 `popup-config`.`enabled` 来关闭日期面板，也可以全局设置启用和关闭

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义掩码格式" type="year" label-format="yyyy年" :masked-config="maskedConfig" :popup-config="popupConfig" clearable></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true
})

const popupConfig = reactive<VxeDatePickerPropTypes.PopupConfig>({
  enabled: false
})
</script>
```

##### 自定义占位符

**自定义占位符**：通过 `masked-config`.`maskPlaceholder` 来自定义掩码占位符

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="自定义占位符" type="year" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  maskPlaceholder: '_'
})
</script>
```

##### 对齐方式

**对齐方式**：通过 `masked-config`.`align` 来设置对齐方式

```vue
<template>
  <div>
    <vxe-radio-group v-model="maskedConfig.align">
      <vxe-radio-button checked-value="left" content="左对齐"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="右对齐"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-date-picker v-model="val1" placeholder="对齐方式" type="year" :masked-config="maskedConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const maskedConfig = reactive<VxeDatePickerPropTypes.MaskedConfig>({
  isMasked: true,
  isArrow: true,
  align: 'right',
  maskPlaceholder: '_'
})
</script>
```

#### 快捷按钮

##### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '今年' },
    { code: 'prev', content: '前一年' },
    { code: 'next', content: '后一年' }
  ]
})
</script>
```

##### 按钮状态颜色

**按钮状态颜色**：演示 `date-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'now', content: '今年', status: 'primary' },
    { code: 'prev', content: '前一年', status: 'success' },
    { code: 'next', content: '后一年', status: 'error' }
  ]
})
</script>
```

##### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-picker v-model="val1" type="year" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'now', content: '今年' },
    { code: 'prev', content: '前一年' },
    { code: 'next', content: '后一年' }
  ]
})
</script>
```

##### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" type="year" :shortcut-config="shortcutConfig"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('')

const shortcutConfig = reactive<VxeDatePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '今年',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatYear(new Date(), 0), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '去年',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatYear(new Date(), -1), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '明年',
      clickMethod () {
        val1.value = XEUtils.toDateString(XEUtils.getWhatYear(new Date(), 1), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 自定义设置

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="面板默认值" type="year" default-date="2014-01-01"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 8. 功能示例

#### 实现日期带小圆点

**实现日期带小圆点**：可以用于标注出某个日期的行程记录等

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="小圆点" :festival-method="festivalNoticeMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes, VxeDatePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('2020-10-01')

// 渲染日期小圆点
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
  },
  20201108: {
    notice: true,
    label: '爬山'
  },
  20201222: {
    notice: true,
    label: '游泳'
  }
}

const festivalNoticeMethod: VxeDatePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return noticeMaps[ymd] || { label: '无' }
  }
}
</script>
```

#### 实现农历及节假日

**实现农历及节假日**：可以很简单的实现农历节日以及对应时间的节假日信息

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="实现农历及节假日" :festival-method="festivalCalendarMethod"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes, VxeDatePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const val1 = ref('2020-10-01')

// 显示日期农历节假日
const calendarMaps: Record<string, VxeDatePickerDefines.DateFestivalInfo> = {
  20200930: {
    label: '十四' // 显示节日名称
  },
  20201001: {
    label: '国庆节,中秋节', // 如果同一天拥有多个节日重叠，用逗号分开
    important: true, // 是否标记为重要节日
    extra: '休' // 右上角额外显示的名称
  },
  20201002: {
    label: '十六',
    extra: '休'
  },
  20201003: {
    label: '十七',
    extra: '休'
  },
  20201004: {
    label: '十八',
    extra: '休'
  },
  20201005: {
    label: '十九',
    extra: '休'
  },
  20201006: {
    label: '二十',
    extra: '休'
  },
  20201007: {
    label: '廿一',
    extra: '休'
  },
  20201008: {
    label: '寒霜',
    important: true,
    extra: '休'
  },
  20201009: {
    label: '廿三'
  },
  20201010: {
    label: '廿四',
    extra: {
      label: '班',
      important: true // 是否标记为重要节日
    }
  }
}

const festivalCalendarMethod: VxeDatePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return calendarMaps[ymd] || { label: '无' }
  }
}
</script>
```

### 9. 日期区间选择（vxe-date-range-picker）

#### 日期类型

##### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" placeholder="特大尺寸" size="xlarge"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val2" placeholder="大型尺寸" size="large"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val3" placeholder="默认尺寸"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val4" placeholder="中等尺寸" size="medium"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val5" placeholder="小型尺寸" size="small"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val6" placeholder="超小尺寸" size="mini"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2026-08-15,2026-09-02')
const val2 = ref('2026-08-15,2026-09-02')
const val3 = ref('2026-08-15,2026-09-02')
const val4 = ref('2026-08-15,2026-09-02')
const val5 = ref('2026-08-15,2026-09-02')
const val6 = ref('2026-08-15,2026-09-02')
</script>
```

##### 绑定值格式

**绑定值格式**：绑定值，默认 string 类型

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" clearable></vxe-date-range-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-range-picker v-model="val2" clearable></vxe-date-range-picker>
    <div>{{ val2 }}</div>
    <br>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" clearable></vxe-date-range-picker>
    <div>{{ startDate }}</div>
    <div>{{ endDate }}</div>
    <br>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2025-10-10,2025-12-01')
const val2 = ref(['2025-10-10', '2025-12-01'])
const startDate = ref('2025-10-10')
const endDate = ref('2025-12-01')
</script>
```

**Date 类型**：通过 `value-format`="date" 设置为 Date 类型

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val2" value-format="date" clearable></vxe-date-range-picker>
    <div>{{ val2 }}</div>
    <br>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" value-format="date" clearable></vxe-date-range-picker>
    <div>{{ startDate }}</div>
    <div>{{ endDate }}</div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val2 = ref([new Date(2025, 9, 10), new Date(2025, 11, 1)])
const startDate = ref(new Date(2025, 9, 10))
const endDate = ref(new Date(2025, 11, 1))
</script>
```

**时间戳类型**：通过 `value-format`="timestamp" 设置为 number 时间戳

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" value-format="timestamp" clearable></vxe-date-range-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-range-picker v-model="val2" value-format="timestamp" clearable></vxe-date-range-picker>
    <div>{{ val2 }}</div>
    <br>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" value-format="timestamp" clearable></vxe-date-range-picker>
    <div>{{ startDate }}</div>
    <div>{{ endDate }}</div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(`${new Date(2025, 9, 10).getTime()},${new Date(2025, 11, 1).getTime()}`)
const val2 = ref([new Date(2025, 9, 10).getTime(), new Date(2025, 11, 1).getTime()])
const startDate = ref(new Date(2025, 9, 10).getTime())
const endDate = ref(new Date(2025, 11, 1).getTime())
</script>
```

**自定义格式**：通过 `value-format`="dd/MM/yyyy" 设置自定义的格式

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" value-format="dd/MM/yyyy" clearable></vxe-date-range-picker>
    <div>{{ val1 }}</div>
    <br>
    <vxe-date-range-picker v-model="val2" value-format="dd/MM/yyyy" clearable></vxe-date-range-picker>
    <div>{{ val2 }}</div>
    <br>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" value-format="dd/MM/yyyy" clearable></vxe-date-range-picker>
    <div>{{ startDate }}</div>
    <div>{{ endDate }}</div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('10/10/2025,01/12/2025')
const val2 = ref(['10/10/2025', '01/12/2025'])
const startDate = ref('10/10/2025')
const endDate = ref('01/12/2025')
</script>
```

##### 绑定值类型

**绑定值类型**：绑定值，绑定的2个值用逗号分隔

**字符串类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='string' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" valur clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2025-10-10,2025-12-01')
</script>
```

**数组类型**：数组类型，绑定的2个值放数组中

**数组类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='array' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(['2025-10-10', '2025-12-01'])
</script>
```

**数据格式**：数据格式，支持同时绑定2个字段

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('2025-10-10')
const endDate = ref('2025-12-01')
</script>
```

##### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" :show-clear-button="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="禁用" disabled></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 查看模式

**查看模式**：通过设置 `readonly` 设置为查看模式，显示为文本

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>

    <vxe-date-range-picker v-model="val1" :readonly="isReadonly"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isReadonly = ref(true)
const val1 = ref('2025-10-01,2025-10-07')
</script>
```

##### 自动关闭

**自动关闭**：通过设置 `auto-close` 日期面板是否自动关闭，关闭后可以通过点击确认按钮关闭日期面板

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" :auto-close="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 快捷按钮

###### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last7', content: '最近7天' },
    { code: 'last30', content: '最近30天' }
  ]
})
</script>
```

###### 按钮状态颜色

**按钮状态颜色**：演示 `date-range-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last7', content: '最近7天', status: 'primary' },
    { code: 'last30', content: '最近30天', status: 'success' }
  ]
})
</script>
```

###### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'last7', content: '最近7天' },
    { code: 'last30', content: '最近30天' }
  ]
})
</script>
```

###### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '最近7天',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -7), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '最近30天',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -30), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '最近90天',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -90), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

##### 禁用指定日期

**禁用指定日期**：通过设置 `disabled-method` 限制指定日期范围外的任意日期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" placeholder="限制日期范围" :disabled-method="disabledDateMethod"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2020-04-15,2020-04-16')

const disabledDateMethod: VxeDatePickerPropTypes.DisabledMethod = (params) => {
  const { date } = params
  const minDate = new Date(2020, 3, 10)
  const maxDate = new Date(2020, 4, 5)
  // 限制只允许选择 2020-04-10 ~ 2020-05-05 之间
  return date < minDate || date > maxDate
}
</script>
```

**限制只能选择周五**：通过 `disabled-method` 开启禁用方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" placeholder="限制只能选择周五" :disabled-method="disabledDateMethod" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDatePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const disabledDateMethod: VxeDatePickerPropTypes.DisabledMethod = (params) => {
  const { date } = params
  // 限制只能选择周五
  return date.getDay() !== 5
}
</script>
```

##### 自定义前缀图标

**自定义前缀图标**：通过 `prefix-icon` 设置前缀图标

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" prefix-icon="vxe-icon-lock-fill" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" clearable>
      <template #prefix>
        <vxe-icon name="lock-fill" status="error"></vxe-icon>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义后缀图标

**自定义后缀图标**：通过 `suffix-icon` 设置后缀图标

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" suffix-icon="vxe-icon-lock-fill" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" clearable>
      <template #suffix>
        <vxe-icon name="lock-fill" status="error"></vxe-icon>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 自定义设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认值" default-date="2025-02-01"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**默认时间**：字符串类型逗号分隔，分别设置面板不同的默认时间

**注意事项**：需要注意结束时间必须大于或等于开始时间，否则将会出现错误

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认值" default-date="2025-02-01,2025-03-01"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**默认时间**：数组类型逗号，分别设置面板不同的默认时间

**注意事项**：需要注意结束时间必须大于或等于开始时间，否则将会出现错误

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认值" :default-date="['2025-02-01', '2025-03-01']"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 触发方式

**触发方式**：通过设置 `popup-config`.`trigger` 设置下拉面板的触发方式

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="popupConfig.trigger">
        <vxe-radio-button checked-value="default" content="默认"></vxe-radio-button>
        <vxe-radio-button checked-value="icon" content="点击图标"></vxe-radio-button>
        <vxe-radio-button checked-value="manual" content="手动"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-range-picker v-model="val1" :popup-config="popupConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const val1 = ref('2025-10-01,2025-10-07')
const popupConfig = reactive<VxeDateRangePickerPropTypes.PopupConfig>({
  trigger: 'default'
})
</script>
```

##### 日期面板联动

**日期面板联动**：通过设置 `linked-panels` 在两个日期面板之间的联动

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" linked-panels clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义插槽模板

###### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate">
      <template #top>
        <vxe-tag status="primary" @click="selectLastRangeDate(-7)">最近7天</vxe-tag>
        <vxe-tag status="primary" @click="selectLastRangeDate(-30)">最近30天</vxe-tag>
        <vxe-tag status="primary" @click="selectLastRangeDate(-90)">最近90天</vxe-tag>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate">
      <template #bottom>
        <vxe-tag status="success" @click="selectLastRangeDate(-7)">最近7天</vxe-tag>
        <vxe-tag status="success" @click="selectLastRangeDate(-30)">最近30天</vxe-tag>
        <vxe-tag status="success" @click="selectLastRangeDate(-90)">最近90天</vxe-tag>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近7天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-30)">最近30天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-90)">最近90天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近7天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-30)">最近30天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-90)">最近90天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

#### 时间类型

##### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="time" placeholder="特大尺寸" size="xlarge"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val2" type="time" placeholder="大型尺寸" size="large"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val3" type="time" placeholder="默认尺寸"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val4" type="time" placeholder="中等尺寸" size="medium"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val5" type="time" placeholder="小型尺寸" size="small"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val6" type="time" placeholder="超小尺寸" size="mini"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref('')
const val4 = ref('')
const val5 = ref('')
const val6 = ref('')
</script>
```

##### 绑定值格式

**绑定值格式**：绑定值，绑定的2个值用逗号分隔

**字符串类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='string' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="time"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('10:30:10,12:20:30')
</script>
```

**数组类型**：数组类型，绑定的2个值放数组中

**数组类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='array' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="time"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(['10:30:10', '12:20:30'])
</script>
```

**数据格式**：数据格式，支持同时绑定2个字段

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('10:30:10')
const endDate = ref('12:20:30')
</script>
```

##### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" :show-clear-button="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 禁用

**禁用**：演示 `date-range-picker` 的禁用

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="时间选择" type="time" clearable disabled></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义格式

**自定义格式**：显示时分，通过 `value-format` 指定格式化

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="时:分" type="time" value-format="HH:mm" label-format="HH:mm" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**只显示小时**：通过 `value-format` 设置值格式

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="时" type="time" value-format="HH" label-format="HH" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 快捷按钮

###### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '最近1小时',
      clickMethod () {
        startDate.value = XEUtils.toDateString(new Date(Date.now() - 1000 * 60 * 60), 'HH:mm:ss')
        endDate.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
      }
    },
    {
      name: '2',
      content: '最近3小时',
      clickMethod () {
        startDate.value = XEUtils.toDateString(new Date(Date.now() - 1000 * 60 * 60 * 3), 'HH:mm:ss')
        endDate.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
      }
    },
    {
      name: '3',
      content: '最近6小时',
      clickMethod () {
        startDate.value = XEUtils.toDateString(new Date(Date.now() - 1000 * 60 * 60 * 6), 'HH:mm:ss')
        endDate.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
      }
    }
  ]
})
</script>
```

##### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 自定义设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认值" type="time" default-time="10:30:10"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**默认时间**：字符串类型逗号分隔，分别设置面板不同的默认时间

**注意事项**：需要注意结束时间必须大于或等于开始时间，否则将会出现错误

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认值" type="time" default-time="08:30:00,12:30:00"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**默认时间**：数组类型逗号，分别设置面板不同的默认时间

**注意事项**：需要注意结束时间必须大于或等于开始时间，否则将会出现错误

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认值" type="time" :default-time="['08:30:00', '12:30:00']"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 禁用时间选项

**禁用时间选项**：通过 `time-config`.`hourDisabledMethod`，`time-config`.`minuteDisabledMethod`，`time-config`.`secondDisabledMethod` 来禁用时间列表选项

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  hourDisabledMethod ({ hour }) {
    return hour % 2 === 0
  },
  minuteDisabledMethod ({ minute }) {
    return minute % 5 === 0
  },
  secondDisabledMethod ({ second }) {
    return second % 10 === 0
  }
})
</script>
```

##### 自定义时间选项

**自定义时间选项**：通过 `time-config`.`hours` 自定义小时选项列表

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18]
})
</script>
```

**自定义分钟选项**：通过 `time-config`.`minutes` 自定义分钟选项列表

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55]
})
</script>
```

**自定义秒选项**：通过 `time-config`.`seconds` 自定义秒选项列表

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

**完整示例**：演示 `date-range-picker` 的完整示例

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="time" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18],
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55],
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

##### 自定义插槽模板

###### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="time">
      <template #top>
        <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-1)">最近1小时</vxe-button>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(new Date(Date.now() + (1000 * 60 * 60 * offsetNum)), 'HH:mm:ss')
  endDate.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

###### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="time">
      <template #bottom>
        <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-1)">最近1小时</vxe-button>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(new Date(Date.now() + (1000 * 60 * 60 * offsetNum)), 'HH:mm:ss')
  endDate.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

###### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="time">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-1)">最近1小时</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(new Date(Date.now() + (1000 * 60 * 60 * offsetNum)), 'HH:mm:ss')
  endDate.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

###### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="time">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-1)">最近1小时</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(new Date(Date.now() + (1000 * 60 * 60 * offsetNum)), 'HH:mm:ss')
  endDate.value = XEUtils.toDateString(new Date(), 'HH:mm:ss')
}
</script>
```

#### 日期带时间类型

##### 绑定值格式

**绑定值格式**：绑定值，绑定的2个值用逗号分隔

**字符串类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='string' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="datetime"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2025-10-10 10:30:10,2025-12-01 12:20:30')
</script>
```

**数组类型**：数组类型，绑定的2个值放数组中

**数组类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='array' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="datetime"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(['2025-10-10 10:30:10', '2025-12-01 12:20:30'])
</script>
```

**数据格式**：数据格式，支持同时绑定2个字段

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="禁用" type="datetime" disabled></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :show-clear-button="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义格式

**自定义格式**：显示时分，通过 `value-format`、`label-format` 指定格式化

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="年-月-日 时:分" type="datetime" value-format="yyyy-MM-dd HH:mm" label-format="yyyy-MM-dd HH:mm" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**只显示小时**：通过 `value-format` 设置值格式

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="年-月-日 时" type="datetime" value-format="yyyy-MM-dd HH" label-format="yyyy-MM-dd HH" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 快捷按钮

###### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last7', content: '最近7天' },
    { code: 'last30', content: '最近30天' }
  ]
})
</script>
```

###### 按钮状态颜色

**按钮状态颜色**：演示 `date-range-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last7', content: '最近7天', status: 'primary' },
    { code: 'last30', content: '最近30天', status: 'success' }
  ]
})
</script>
```

###### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'last7', content: '最近7天' },
    { code: 'last30', content: '最近30天' }
  ]
})
</script>
```

###### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '最近7天',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -7), 'yyyy-MM-dd HH:mm:ss')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
      }
    },
    {
      name: '2',
      content: '最近30天',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -30), 'yyyy-MM-dd HH:mm:ss')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
      }
    },
    {
      name: '3',
      content: '最近90天',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -90), 'yyyy-MM-dd HH:mm:ss')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd HH:mm:ss')
      }
    }
  ]
})
</script>
```

##### 面板的默认日期

**面板的默认日期**：打开面板时，默认是自适应已选时间或当前时间，也可以通过 `default-date` 和 `default-time` 分别自定义设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认日期值" type="datetime" default-date="2014-01-01"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**面板默认时间值**：演示 `date-range-picker` 的面板默认时间值

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认时间值" type="datetime" default-time="10:30:10"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**面板默认日期和时间值**：演示 `date-range-picker` 的面板默认日期和时间值

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认日期和时间值" type="datetime" default-date="2014-01-01" default-time="10:30:10"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**默认时间**：字符串类型逗号分隔，分别设置面板不同的默认时间

**注意事项**：需要注意结束时间必须大于或等于开始时间，否则将会出现错误

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认日期和时间值" type="datetime" default-date="2014-01-01,2015-01-01" default-time="08:30:00,12:30:00"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**默认时间**：数组类型逗号，分别设置面板不同的默认时间

**注意事项**：需要注意结束时间必须大于或等于开始时间，否则将会出现错误

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="面板默认日期和时间值" type="datetime" :default-date="['2014-01-01', '2015-01-01']" :default-time="['08:30:00', '12:30:00']"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 禁用时间选项

**禁用时间选项**：通过 `time-config`.`hourDisabledMethod`，`time-config`.`minuteDisabledMethod`，`time-config`.`secondDisabledMethod` 来禁用时间列表选项

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  hourDisabledMethod ({ hour }) {
    return hour % 2 === 0
  },
  minuteDisabledMethod ({ minute }) {
    return minute % 5 === 0
  },
  secondDisabledMethod ({ second }) {
    return second % 10 === 0
  }
})
</script>
```

##### 自定义时间选项

**自定义时间选项**：通过 `time-config`.`hours` 自定义小时选项列表

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18]
})
</script>
```

**自定义分钟选项**：通过 `time-config`.`minutes` 自定义分钟选项列表

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55]
})
</script>
```

**自定义秒选项**：通过 `time-config`.`seconds` 自定义秒选项列表

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

**完整示例**：演示 `date-range-picker` 的完整示例

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" :time-config="timeConfig" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const timeConfig = reactive<VxeDateRangePickerPropTypes.TimeConfig>({
  hours: [8, 9, 10, 11, 12, 14, 15, 16, 17, 18],
  minutes: [0, 5, 15, 20, 25, 30, 35, 40, 45, 50, 55],
  seconds: [0, 10, 20, 30, 40, 50]
})
</script>
```

##### 日期面板联动

**日期面板联动**：通过设置 `linked-panels` 在两个日期面板之间的联动

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="datetime" linked-panels clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义插槽模板

###### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="datetime">
      <template #top>
        <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近7天</vxe-button>
        <vxe-button mode="text" @click="selectLastRangeDate(-30)">最近30天</vxe-button>
        <vxe-button mode="text" @click="selectLastRangeDate(-90)">最近60天</vxe-button>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="datetime">
      <template #bottom>
        <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近7天</vxe-button>
        <vxe-button mode="text" @click="selectLastRangeDate(-30)">最近30天</vxe-button>
        <vxe-button mode="text" @click="selectLastRangeDate(-90)">最近90天</vxe-button>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="datetime">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近7天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-30)">最近30天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-90)">最近90天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="datetime">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近7天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-30)">最近30天</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-90)">最近90天</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

#### 周类型

##### 绑定值格式

**绑定值格式**：绑定值，绑定的2个值用逗号分隔

**字符串类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='string' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="week"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2025-01-01,2025-01-16')
</script>
```

**数组类型**：数组类型，绑定的2个值放数组中

**数组类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='array' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="week"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(['2025-01-01', '2025-01-16'])
</script>
```

**数据格式**：数据格式，支持同时绑定2个字段

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('2025-01-01')
const endDate = ref('2025-01-16')
</script>
```

##### 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="禁用" type="week" disabled></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week" :show-clear-button="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义周的开始日

**自定义周的开始日**：默认周一开始，通过设置 `start-day` 来自定义一周的开始日

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="周选择，周一开始" type="week" :start-day="1"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**周二开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="周选择，周二开始" type="week" :start-day="2"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**周三开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="周选择，周三开始" type="week" :start-day="3"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**周四开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="周选择，周四开始" type="week" :start-day="4" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**周五开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="周选择，周五开始" type="week" :start-day="5" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**周六开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="周选择，周六开始" type="week" :start-day="6" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**周日开始**：通过 `start-day` 设置起始星期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="周选择，周天开始" type="week" :start-day="0"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义返回值

**自定义返回值**：默认返回周一，设置 `select-day` 来自定义返回日期

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="指定返回周五" type="week" :select-day="5"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 快捷按钮

###### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1周' }
  ]
})
</script>
```

###### 按钮状态颜色

**按钮状态颜色**：演示 `date-range-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1周', status: 'primary' }
  ]
})
</script>
```

###### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'last1', content: '最近1周' }
  ]
})
</script>
```

###### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '最近1周',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -7), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '最近2周',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -14), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

##### 日期面板联动

**日期面板联动**：通过设置 `linked-panels` 在两个日期面板之间的联动

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="week" linked-panels clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 自定义插槽模板

###### 自定义顶部模板

**自定义顶部模板**：通过自定义插槽实现顶部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="week">
      <template #top>
        <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近1周</vxe-button>
        <vxe-button mode="text" @click="selectLastRangeDate(-14)">最近2周</vxe-button>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义底部模板

**自定义底部模板**：通过自定义插槽实现底部内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="week">
      <template #bottom>
        <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近1周</vxe-button>
        <vxe-button mode="text" @click="selectLastRangeDate(-14)">最近2周</vxe-button>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义左侧模板

**自定义左侧模板**：通过自定义插槽实现左侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="week">
      <template #left>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近1周</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-14)">最近2周</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

###### 自定义右侧模板

**自定义右侧模板**：通过自定义插槽实现右侧内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-date-range-picker ref="dateRangePickerRef" v-model:start-value="startDate" v-model:end-value="endDate" type="week">
      <template #right>
        <vxe-button-group vertical>
          <vxe-button mode="text" status="primary" @click="selectLastRangeDate(-7)">最近1周</vxe-button>
          <vxe-button mode="text" @click="selectLastRangeDate(-14)">最近2周</vxe-button>
        </vxe-button-group>
      </template>
    </vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerInstance } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const dateRangePickerRef = ref<VxeDateRangePickerInstance>()

const startDate = ref('')
const endDate = ref('')

const selectLastRangeDate = (offsetNum: number) => {
  const $dateRangePicker = dateRangePickerRef.value
  if ($dateRangePicker) {
    $dateRangePicker.hidePanel()
  }
  startDate.value = XEUtils.toDateString(XEUtils.getWhatDay(new Date(), offsetNum), 'yyyy-MM-dd')
  endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
}
</script>
```

#### 月度类型

##### 绑定值格式

**绑定值格式**：绑定值，绑定的2个值用逗号分隔

**字符串类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='string' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="month"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2025-10-10,2025-12-01')
</script>
```

**数组类型**：数组类型，绑定的2个值放数组中

**数组类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='array' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="month"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(['2025-10-10', '2025-12-01'])
</script>
```

**数据格式**：数据格式，支持同时绑定2个字段

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="month"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('2025-10-10')
const endDate = ref('2025-12-01')
</script>
```

##### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="month" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="month" :show-clear-button="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 快捷按钮

###### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="month" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1个月' },
    { code: 'last3', content: '最近3个月' }
  ]
})
</script>
```

###### 按钮状态颜色

**按钮状态颜色**：演示 `date-range-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="month" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1个月', status: 'primary' },
    { code: 'last3', content: '最近3个月', status: 'success' }
  ]
})
</script>
```

###### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="month" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'last1', content: '最近1个月' },
    { code: 'last3', content: '最近3个月' }
  ]
})
</script>
```

###### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="month" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '最近1个月',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatMonth(new Date(), -1), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '最近3个月',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatMonth(new Date(), -3), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '最近6个月',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatMonth(new Date(), -6), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 季度类型

##### 绑定值格式

**绑定值格式**：绑定值，绑定的2个值用逗号分隔

**字符串类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='string' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="quarter"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2025-01-01,2025-04-01')
</script>
```

**数组类型**：数组类型，绑定的2个值放数组中

**数组类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='array' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="quarter"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(['2025-01-01', '2025-04-01'])
</script>
```

**数据格式**：数据格式，支持同时绑定2个字段

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="quarter"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('2025-01-01')
const endDate = ref('2025-04-01')
</script>
```

##### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="quarter" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="quarter" :show-clear-button="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 快捷按钮

###### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1个季度' }
  ]
})
</script>
```

###### 按钮状态颜色

**按钮状态颜色**：演示 `date-range-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1个季度', status: 'primary' }
  ]
})
</script>
```

###### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'last1', content: '最近1个季度' }
  ]
})
</script>
```

###### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="quarter" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '最近1个季度',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatQuarter(new Date(), -1), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '最近2个季度',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatQuarter(new Date(), -2), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 年度类型

##### 绑定值格式

**绑定值格式**：绑定值，绑定的2个值用逗号分隔

**字符串类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='string' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="year"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2025-01-01,2027-01-01')
</script>
```

**数组类型**：数组类型，绑定的2个值放数组中

**数组类型**：默认是根据绑定值自动识别，如果需要固定类型，通过 `value-type`='array' 设置

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" type="year"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(['2025-01-01', '2027-01-01'])
</script>
```

**数据格式**：数据格式，支持同时绑定2个字段

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="year"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('2025-01-01')
const endDate = ref('2027-01-01')
</script>
```

##### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="year" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

**清除按钮**：清除按钮，通过 `show-clear-button` 启用或关闭

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="year" :show-clear-button="false" clearable></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startDate = ref('')
const endDate = ref('')
</script>
```

##### 快捷按钮

###### 内置 Code

**内置 Code**：通过 `shortcut-config`.`options` 配置快捷按钮

**快捷按钮指令**：通过 `code` 可以使用内置功能，也可以通过 自定义快捷按钮指令 自定义 code

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="year" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1年' },
    { code: 'last3', content: '最近3年' }
  ]
})
</script>
```

###### 按钮状态颜色

**按钮状态颜色**：演示 `date-range-picker` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="year" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    { code: 'last1', content: '最近1年', status: 'primary' },
    { code: 'last3', content: '最近3年', status: 'success' }
  ]
})
</script>
```

###### 显示位置

**显示位置**：通过 `shortcut-config`.`position` 设置快捷按钮位置

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="shortcutConfig.position">
        <vxe-radio-button checked-value="top" content="顶部"></vxe-radio-button>
        <vxe-radio-button checked-value="bottom" content="底部"></vxe-radio-button>
        <vxe-radio-button checked-value="left" content="左侧"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="右侧"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="year" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  position: 'left',
  options: [
    { code: 'last1', content: '最近1年' },
    { code: 'last3', content: '最近3年' }
  ]
})
</script>
```

###### 自定义快捷按钮

**自定义快捷按钮**：通过 `shortcut-config`.`clickMethod` 自定义处理方法

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" type="year" :shortcut-config="shortcutConfig"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeDateRangePickerPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('')
const endDate = ref('')

const shortcutConfig = reactive<VxeDateRangePickerPropTypes.ShortcutConfig>({
  options: [
    {
      name: '1',
      content: '最近1年',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatYear(new Date(), -1), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '2',
      content: '最近3年',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatYear(new Date(), -3), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    },
    {
      name: '3',
      content: '最近5年',
      clickMethod () {
        startDate.value = XEUtils.toDateString(XEUtils.getWhatYear(new Date(), -5), 'yyyy-MM-dd')
        endDate.value = XEUtils.toDateString(new Date(), 'yyyy-MM-dd')
      }
    }
  ]
})
</script>
```

#### 功能示例

##### 实现日期带小圆点

**实现日期带小圆点**：可以用于标注出某个日期的行程记录等

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="小圆点" :festival-method="festivalNoticeMethod"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerPropTypes, VxeDateRangePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('2020-10-01')
const endDate = ref('2020-10-07')

// 渲染日期小圆点
const noticeMaps: Record<string, VxeDateRangePickerDefines.DateFestivalInfo> = {
  20200910: {
    notice: true, // 显示小圆点事件通知
    important: true, // 是否标记为重要节日
    label: '活动'
  },
  20201015: {
    notice: true,
    important: true,
    label: '聚餐'
  },
  20201108: {
    notice: true,
    label: '爬山'
  },
  20201222: {
    notice: true,
    label: '游泳'
  }
}

const festivalNoticeMethod: VxeDateRangePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return noticeMaps[ymd] || { label: '无' }
  }
}
</script>
```

##### 实现农历及节假日

**实现农历及节假日**：可以很简单的实现农历节日以及对应时间的节假日信息

```vue
<template>
  <div>
    <vxe-date-range-picker v-model:start-value="startDate" v-model:end-value="endDate" placeholder="实现农历及节假日" :festival-method="festivalCalendarMethod"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeDateRangePickerPropTypes, VxeDateRangePickerDefines } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const startDate = ref('2020-10-01')
const endDate = ref('2020-10-07')

// 显示日期农历节假日
const calendarMaps: Record<string, VxeDateRangePickerDefines.DateFestivalInfo> = {
  20200930: {
    label: '十四' // 显示节日名称
  },
  20201001: {
    label: '国庆节,中秋节', // 如果同一天拥有多个节日重叠，用逗号分开
    important: true, // 是否标记为重要节日
    extra: '休' // 右上角额外显示的名称
  },
  20201002: {
    label: '十六',
    extra: '休'
  },
  20201003: {
    label: '十七',
    extra: '休'
  },
  20201004: {
    label: '十八',
    extra: '休'
  },
  20201005: {
    label: '十九',
    extra: '休'
  },
  20201006: {
    label: '二十',
    extra: '休'
  },
  20201007: {
    label: '廿一',
    extra: '休'
  },
  20201008: {
    label: '寒霜',
    important: true,
    extra: '休'
  },
  20201009: {
    label: '廿三'
  },
  20201010: {
    label: '廿四',
    extra: {
      label: '班',
      important: true // 是否标记为重要节日
    }
  }
}

const festivalCalendarMethod: VxeDateRangePickerPropTypes.FestivalMethod = (params) => {
  const { date, viewType } = params
  if (viewType === 'date' || viewType === 'day') {
    const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
    return calendarMaps[ymd] || { label: '无' }
  }
}
</script>
```

### 10. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-date-picker v-model="val1" placeholder="选择日期" permission-code="HomePage" title="有权限"></vxe-date-picker>
    <vxe-date-picker v-model="val2" placeholder="选择日期" permission-code="AddUserBtn1" title="权限被禁用"></vxe-date-picker>
    <vxe-date-picker v-model="val3" placeholder="选择日期" permission-code="UserDownloadPage" title="无权限显示"></vxe-date-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2026-08-15')
const val2 = ref('2026-08-15')
const val3 = ref('2026-08-15')
</script>
```


### 11. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-date-range-picker v-model="val1" placeholder="选择日期范围" permission-code="HomePage" title="有权限"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val2" placeholder="选择日期范围" permission-code="AddUserBtn1" title="权限被禁用"></vxe-date-range-picker>
    <vxe-date-range-picker v-model="val3" placeholder="选择日期范围" permission-code="UserDownloadPage" title="无权限显示"></vxe-date-range-picker>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('2026-08-15,2026-09-02')
const val2 = ref('2026-08-15,2026-09-02')
const val3 = ref('2026-08-15,2026-09-02')
</script>
```

## API

### vxe-date-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |  |
| type | string |  | "date" \| "time" \| "datetime" \| "week" \| "month" \| "quarter" \| "year" |  | 类型 |  |
| clearable | boolean |  |  |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string |  |  |  | 当值为空时，显示的占位符 |  |
| multiple | boolean |  |  |  | 是否多选 |  |
| limit-count | number |  |  | 4.3.95 | 限制选择数量 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| editable | boolean | true |  |  | 是否允许输入 |  |
| readonly | boolean | false |  | 4.0.50 | 是否只读 |  |
| label-format | string |  |  |  | 自定义显示的日期格式 |  |
| value-format | string |  |  |  | 自定义绑定值的返回格式 |  |
| time-format | string |  |  | 4.6.26 | 只对 time,datetime 有效，自定义显示时间的格式 |  |
| default-date | Date \| string |  |  | 4.6.3 | 设置日期面板的默认日期 |  |
| default-time | Date \| string |  |  | 4.10.22 | 设置日期面板的默认时间 |  |
| parse-input-method | (params: {inputValue, type}) => Date \| null |  |  | 4.18.13 | 自定义解析 |  |
| start-date | Date \| string |  |  |  | 限制起始日期 |  |
| end-date | Date \| string |  |  |  | 限制结束日期 |  |
| min-date | Date \| string | new Date(1900, 0, 1) |  |  | 设置日期面板的最小可选日期 |  |
| max-date | Date \| string | new Date(2100, 0, 1) |  |  | 设置日期面板的最大可选日期 |  |
| show-clear-button | boolean | false |  | 4.6.0 | 是否显示重置按钮 |  |
| show-confirm-button | boolean |  |  | 4.6.0 | 是否显示取消按钮 |  |
| time-config | VxeDatePickerPropTypes.TimeConfig |  |  | 4.12.18 |  |  |
| time-config.hours | number[] \| {label, value, disabled}[] |  |  |  |  |  |
| time-config.minutes | number[] \| {label, value, disabled}[] |  |  |  |  |  |
| time-config.seconds | number[] \| {label, value, disabled}[] |  |  |  |  |  |
| time-config.hourDisabledMethod |  | ({ hour }) => boolean |  |  |  |  |
| time-config.minuteDisabledMethod |  | ({ minute }) => boolean |  |  |  |  |
| time-config.secondDisabledMethod |  | ({ second }) => boolean |  |  |  |  |
| masked-config | VxeDatePickerPropTypes.MaskedConfig |  |  | 4.15.3 | 掩码输入配置项 |  |
| masked-config.enabled | boolean | false |  |  | 是否启用 |  |
| masked-config.isArrow | boolean | false |  |  | 是否启用方向键操作 |  |
| masked-config.isMasked | boolean | false |  |  | 是否启用输入掩码 |  |
| masked-config.maskPlaceholder | string | * |  |  | 掩码占位符 |  |
| masked-config.align | string | left | left,right | 4.15.6 | 对齐方式 |  |
| shortcut-config | VxeDatePickerPropTypes.ShortcutConfig |  |  | 4.3.65 | 快捷按钮配置项 |  |
| shortcut-config.enabled |  |  |  |  | 是否启用 |  |
| shortcut-config.position | string | left | top,bottom,left,right,header,footer |  | 显示位置 |  |
| shortcut-config.align |  |  |  |  | 按钮对齐方式 |  |
| shortcut-config.mode |  |  |  |  | 按钮模式 |  |
| shortcut-config.options | array |  |  |  | 按钮列表 |  |
| shortcut-config.options[].content | string |  |  |  |  |  |
| shortcut-config.options[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| shortcut-config.options[].title | string |  |  |  |  |  |
| shortcut-config.options[].type | string |  | submit,reset |  |  |  |
| shortcut-config.options[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| shortcut-config.options[].name | string \| number |  |  |  |  |  |
| shortcut-config.options[].icon | string |  |  |  |  |  |
| shortcut-config.options[].iconRender |  |  |  |  |  |  |
| shortcut-config.options[].iconRender.name | string |  |  |  |  |  |
| shortcut-config.options[].iconRender.props |  |  |  |  |  |  |
| shortcut-config.options[].iconRender.events |  |  |  |  |  |  |
| shortcut-config.options[].prefixIcon | string |  |  |  |  |  |
| shortcut-config.options[].prefixRender |  |  |  |  |  |  |
| shortcut-config.options[].prefixRender.name | string |  |  |  |  |  |
| shortcut-config.options[].prefixRender.props |  |  |  |  |  |  |
| shortcut-config.options[].prefixRender.events |  |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip |  |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.icon | string |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| shortcut-config.options[].prefixTooltip.content | string |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| shortcut-config.options[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| shortcut-config.options[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| shortcut-config.options[].suffixIcon | string |  |  |  |  |  |
| shortcut-config.options[].suffixRender |  |  |  |  |  |  |
| shortcut-config.options[].suffixRender.name | string |  |  |  |  |  |
| shortcut-config.options[].suffixRender.props |  |  |  |  |  |  |
| shortcut-config.options[].suffixRender.events |  |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip |  |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.icon | string |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| shortcut-config.options[].suffixTooltip.content | string |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| shortcut-config.options[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| shortcut-config.options[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| shortcut-config.options[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| shortcut-config.options[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| shortcut-config.options[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| shortcut-config.options[].disabled | boolean | false |  |  |  |  |
| shortcut-config.options[].permissionCode | string |  |  |  |  |  |
| shortcut-config.options[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  |  |  |  |
| shortcut-config.options[].routerLink | {name,query,params} |  |  |  |  |  |
| shortcut-config.options[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| shortcut-config.options[].loading | boolean | false |  |  |  |  |
| shortcut-config.options[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| shortcut-config.options[].zIndex | number |  |  |  |  | ⚠️不建议使用 |
| shortcut-config.options[].popupConfig |  |  |  |  |  |  |
| shortcut-config.options[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| shortcut-config.options[].popupConfig.zIndex | number, string |  |  |  |  |  |
| shortcut-config.options[].popupConfig.transfer | boolean |  |  |  |  |  |
| shortcut-config.options[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 |  |  |
| shortcut-config.options[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| shortcut-config.options[].showDropdownIcon | boolean | true |  |  |  |  |
| shortcut-config.options[].dropdownOpenIcon | string |  |  |  |  |  |
| shortcut-config.options[].dropdownCloseIcon | string |  |  |  |  |  |
| shortcut-config.options[].clickMethod |  | { option } |  |  | 自定义按钮被点击时的方法 |  |
| shortcut-config.options[].code | string |  | now,prev,next,minus,plus | 4.6.0 | 按钮编码，支持全局指令 |  |
| shortcut-config.clickMethod |  | { option } |  |  | 所有按钮点击的处理方法 |  |
| shortcut-config.autoClose |  |  |  |  | 快捷按钮选择后是否关闭日期面板 |  |
| disabled-method | ({ date, viewType }) => boolean |  |  | 4.7.17 | 禁用指定日期，该方法的返回值用来决定该日期是否允许选中 |  |
| festival-method | ({ date, viewType }) => any |  |  |  | 节假日渲染，该方法用于返回对应日期显示的节日 |  |
| popup-config | VxeDatePickerPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |  |
| popup-config.enabled | boolean | true |  | 4.15.2 | 是否启用 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.width | number, string |  |  |  | 宽度 |  |
| popup-config.height | number, string |  |  |  | 高度 |  |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |  |
| transfer | boolean | false |  |  | 不建议使用，请使用 popup-config.transfer | ⚠️不建议使用 |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-date-picker Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 自定义前缀图标插槽模板 |
| suffix |  | {} |  |  | 自定义后缀图标插槽模板 |
| header |  | {} |  | 4.10.1 | 自定义头部插槽模板 |
| footer |  | {} |  | 4.3.62 | 自定义尾部插槽模板 |
| top |  | {} |  | 4.3.62 | 自定义顶部插槽模板 |
| bottom |  | {} |  | 4.3.62 | 自定义底部插槽模板 |
| left |  | {} |  | 4.3.62 | 自定义左侧插槽模板 |
| right |  | {} |  | 4.3.62 | 自定义右侧插槽模板 |

### vxe-date-picker Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| clear |  | { value, $event } |  |  | 在点击清除按钮时触发该事件 |
| confirm |  | { value, $event } |  | 4.10.5 | 点击确定按钮时会触发该事件 |

### vxe-date-picker Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 获取焦点 |
| blur() | Promise |  |  |  | 失去焦点 |
| showPanel() | Promise |  |  |  | 显示下拉面板 |
| hidePanel() | Promise |  |  |  | 隐藏下拉面板 |
| setModelValue(value) | void | value: string \| Date |  | 4.6.0 | 手动修改值 |
| setModelValueByEvent(event, value) | void | event: Event, value: string \| Date |  | 4.6.0 | 区别就是会触发对应的事件 |

### vxe-date-panel Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |  |
| type | string |  | "date" \| "time" \| "datetime" \| "week" \| "month" \| "quarter" \| "year" |  | 类型 |  |
| clearable | boolean |  |  |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string |  |  |  | 当值为空时，显示的占位符 |  |
| multiple | boolean |  |  |  | 是否多选 |  |
| limit-count | number |  |  | 4.3.95 | 限制选择数量 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| readonly | boolean | false |  | 4.0.50 | 是否只读 |  |
| cell-class-name | string \| ({ data, viewType, type }) => string |  |  | 4.14.28 | 给日期面板的单元格附加 className |  |
| label-format | string |  |  |  | 自定义显示的日期格式 |  |
| value-format | string |  |  |  | 自定义绑定值的返回格式 |  |
| time-format | string |  |  | 4.6.26 | 只对 time,datetime 有效，自定义显示时间的格式 |  |
| value-sort | boolean | false |  | 4.15.24 | 用于 multiple 模式，自动将按小到大进行排序 |  |
| default-mode | string | first | first,last | 4.15.24 | 用于 multiple 模式，当选中值时，视图的显示默认，默认以第一个值来展示视图，可以指定 first 或 last |  |
| default-date | Date \| string |  |  |  | 设置日期面板的默认日期 |  |
| default-time | Date \| string |  |  | 4.10.22 | 设置日期面板的默认时间 |  |
| start-date | Date \| string |  |  |  | 限制起始日期 |  |
| end-date | Date \| string |  |  |  | 限制结束日期 |  |
| min-date | Date \| string | new Date(1900, 0, 1) |  |  | 设置日期面板的最小可选日期 |  |
| max-date | Date \| string | new Date(2100, 0, 1) |  |  | 设置日期面板的最大可选日期 |  |
| time-config | VxeDatePanelPropTypes.TimeConfig |  |  | 4.12.18 | 时间配置项 |  |
| time-config.hours | number[] \| {label, value, disabled}[] |  |  |  | 自定义小时选项列表 |  |
| time-config.minutes | number[] \| {label, value, disabled}[] |  |  |  | 自定义分钟选项列表 |  |
| time-config.seconds | number[] \| {label, value, disabled}[] |  |  |  | 自定义秒选项列表 |  |
| time-config.hourDisabledMethod |  | ({ hour }) => boolean |  |  | 禁用小时选项，该方法的返回值用于决定该选项是否允许被选择 |  |
| time-config.minuteDisabledMethod |  | ({ minute }) => boolean |  |  | 禁用分钟选项，该方法的返回值用于决定该选项是否允许被选择 |  |
| time-config.secondDisabledMethod |  | ({ second }) => boolean |  |  | 禁用秒选项，该方法的返回值用于决定该选项是否允许被选择 |  |

### vxe-date-panel Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getModelValue() | string |  |  |  | 获取绑定值 |
| setPanelDate(date) | Promise | date: Date |  |  | 设置面板日期 |
| getPanelDate() |  | Date |  |  | 获取面板日期 |
| checkValue(inputLabel) |  | inputLabel: string |  |  | 检测值 |
| confirmByEvent(event) | Promise | event: Event |  |  | 区别就是会触发对应的事件 |

### vxe-date-range-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string \| array |  |  |  | v-model 绑定值 |  |
| start-value | string \| Date |  |  |  | 双向绑定起始值 |  |
| end-value | string \| Date |  |  |  | 双向绑定结束值 |  |
| type | string |  | "date" \| "time" \| "datetime" \| "week" \| "month" \| "quarter" \| "year" |  | 类型 |  |
| clearable | boolean |  |  |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string |  |  |  | 当值为空时，显示的占位符 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| readonly | boolean | false |  |  | 是否只读 |  |
| label-format | string |  |  |  | 自定义显示的日期格式 |  |
| value-format | string |  |  |  | 自定义绑定值的返回格式 |  |
| time-format | string |  |  | 4.6.26 | 只对 time,datetime 有效，自定义显示时间的格式 |  |
| value-type | string | auto | auto,array,string | 4.9.25 | 绑定值类型，支持字符串和数组，默认自动识别 |  |
| auto-close | boolean | true |  |  | 是否在选择完成后自动关闭日期面板 |  |
| default-date | Date \| string \| Date[] \| string[] |  |  | 4.10.22 | 设置日期面板的默认日期 |  |
| default-time | Date \| string \| Date[] \| string[] |  |  | 4.10.22 | 设置日期面板的默认时间 |  |
| show-clear-button | boolean | true |  |  | 是否显示重置按钮 |  |
| show-confirm-button | boolean |  |  |  | 是否显示取消按钮 |  |
| linked-panels | boolean | false |  | 4.14.29 | 两个日期面板之间是否联动 |  |
| time-config | VxeDateRangePickerPropTypes.TimeConfig |  |  | 4.12.18 |  |  |
| time-config.hours | number[] \| {label, value, disabled}[] |  |  |  |  |  |
| time-config.minutes | number[] \| {label, value, disabled}[] |  |  |  |  |  |
| time-config.seconds | number[] \| {label, value, disabled}[] |  |  |  |  |  |
| time-config.hourDisabledMethod |  | ({ hour }) => boolean |  |  |  |  |
| time-config.minuteDisabledMethod |  | ({ minute }) => boolean |  |  |  |  |
| time-config.secondDisabledMethod |  | ({ second }) => boolean |  |  |  |  |
| shortcut-config | VxeDateRangePickerPropTypes.ShortcutConfig |  |  |  | 快捷按钮配置项 |  |
| shortcut-config.enabled |  |  |  |  | 是否启用 |  |
| shortcut-config.position | string | left | top,bottom,left,right,header,footer |  | 显示位置 |  |
| shortcut-config.align |  |  |  |  | 按钮对齐方式 |  |
| shortcut-config.mode |  |  |  |  | 按钮模式 |  |
| shortcut-config.options | array |  |  |  | 按钮列表 |  |
| shortcut-config.options[].content | string |  |  |  |  |  |
| shortcut-config.options[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| shortcut-config.options[].title | string |  |  |  |  |  |
| shortcut-config.options[].type | string |  | submit,reset |  |  |  |
| shortcut-config.options[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| shortcut-config.options[].name | string \| number |  |  |  |  |  |
| shortcut-config.options[].icon | string |  |  |  |  |  |
| shortcut-config.options[].iconRender |  |  |  |  |  |  |
| shortcut-config.options[].iconRender.name | string |  |  |  |  |  |
| shortcut-config.options[].iconRender.props |  |  |  |  |  |  |
| shortcut-config.options[].iconRender.events |  |  |  |  |  |  |
| shortcut-config.options[].prefixIcon | string |  |  |  |  |  |
| shortcut-config.options[].prefixRender |  |  |  |  |  |  |
| shortcut-config.options[].prefixRender.name | string |  |  |  |  |  |
| shortcut-config.options[].prefixRender.props |  |  |  |  |  |  |
| shortcut-config.options[].prefixRender.events |  |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip |  |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.icon | string |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| shortcut-config.options[].prefixTooltip.content | string |  |  |  |  |  |
| shortcut-config.options[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| shortcut-config.options[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| shortcut-config.options[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| shortcut-config.options[].suffixIcon | string |  |  |  |  |  |
| shortcut-config.options[].suffixRender |  |  |  |  |  |  |
| shortcut-config.options[].suffixRender.name | string |  |  |  |  |  |
| shortcut-config.options[].suffixRender.props |  |  |  |  |  |  |
| shortcut-config.options[].suffixRender.events |  |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip |  |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.icon | string |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| shortcut-config.options[].suffixTooltip.content | string |  |  |  |  |  |
| shortcut-config.options[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| shortcut-config.options[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| shortcut-config.options[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| shortcut-config.options[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| shortcut-config.options[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| shortcut-config.options[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| shortcut-config.options[].disabled | boolean | false |  |  |  |  |
| shortcut-config.options[].permissionCode | string |  |  |  |  |  |
| shortcut-config.options[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  |  |  |  |
| shortcut-config.options[].routerLink | {name,query,params} |  |  |  |  |  |
| shortcut-config.options[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| shortcut-config.options[].loading | boolean | false |  |  |  |  |
| shortcut-config.options[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| shortcut-config.options[].zIndex | number |  |  |  |  | ⚠️不建议使用 |
| shortcut-config.options[].popupConfig |  |  |  |  |  |  |
| shortcut-config.options[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| shortcut-config.options[].popupConfig.zIndex | number, string |  |  |  |  |  |
| shortcut-config.options[].popupConfig.transfer | boolean |  |  |  |  |  |
| shortcut-config.options[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 |  |  |
| shortcut-config.options[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| shortcut-config.options[].showDropdownIcon | boolean | true |  |  |  |  |
| shortcut-config.options[].dropdownOpenIcon | string |  |  |  |  |  |
| shortcut-config.options[].dropdownCloseIcon | string |  |  |  |  |  |
| shortcut-config.options[].clickMethod |  | { option } |  |  | 自定义按钮被点击时的方法 |  |
| shortcut-config.options[].code | string |  | last1,last3,last7,last30,last60,last90,last180 | 4.6.0 | 按钮编码，支持全局指令 |  |
| shortcut-config.clickMethod |  | { option } |  |  | 所有按钮点击的处理方法 |  |
| shortcut-config.autoClose |  |  |  |  | 快捷按钮选择后是否关闭日期面板 |  |
| disabled-method | ({ date, viewType }) => boolean |  |  | 4.7.17 | 禁用指定日期，该方法的返回值用来决定该日期是否允许选中 |  |
| festival-method | ({ date, viewType }) => any |  |  |  | 节假日渲染，该方法用于返回对应日期显示的节日 |  |
| popup-config | VxeDateRangePickerPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |  |
| popup-config.enabled | boolean | true |  | 4.15.2 | 是否启用 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.width | number, string |  |  |  | 宽度 |  |
| popup-config.height | number, string |  |  |  | 高度 |  |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |  |
| transfer | boolean | false |  |  | 不建议使用，请使用 popup-config.transfer | ⚠️不建议使用 |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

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
| partial-change |  | { value, isFinish, startValue, endValue, $event } |  | 4.21.18 | 在日期范围中任意一端发生改变时触发该事件 |
| clear |  | { value, startValue, endValue, $event } |  |  | 在点击清除按钮时触发该事件 |
| confirm |  | { value, startValue, endValue, $event } |  | 4.10.5 | 点击确定按钮时会触发该事件 |

### vxe-date-range-picker Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 获取焦点 |
| blur() | Promise |  |  |  | 失去焦点 |
| showPanel() | Promise |  |  |  | 显示日期面板 |
| hidePanel() | Promise |  |  |  | 隐藏日期面板 |
| setModelValue(startValue, endValue) | void | startValue: string, endValue: string |  |  | 手动修改值 |
| setModelValueByEvent(event, startValue, endValue) | void | event: Event, startValue: string, endValue: string |  |  | 区别就是会触发对应的事件 |
