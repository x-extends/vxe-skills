---
name: vxe-slider
description: 基于 vxe-pc-ui 的 Vue 3 编写滑块代码。当用户要求使用 vxe-slider 创建滑动输入条，绑定数值或范围值（v-model、range、start-value/end-value），设置最小值、最大值（min、max）、实时更新（immediate）、提示显示（show-tooltip）、状态颜色，设置只读、禁用、尺寸时使用。不适用于需要手动输入数值的场景（使用 vxe-input）。
---

# vxe-slider 滑块

命名约定与易混点：

- `model-value`（即 `v-model`）绑定值，类型为数值或数值数组；启用 `range` 范围拖动时绑定值为数组。
- `start-value`、`end-value` 支持 `v-model:start-value`、`v-model:end-value` 双向绑定为两个字段值。
- `min`、`max` 设置最小值、最大值，默认 `0`、`100`。
- `immediate` 实时更新绑定值；`show-tooltip` 在拖动时实时显示 tooltip 提示。
- `status` 设置状态颜色，值域 `primary/success/info/warning/error`；`disabled` 禁用，`readonly` 只读。
- `size` 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div>
    <vxe-slider v-model="val"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val = ref(40)
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-slider v-model="val1"></vxe-slider>
    <vxe-slider v-model="val2" size="medium"></vxe-slider>
    <vxe-slider v-model="val3" size="small"></vxe-slider>
    <vxe-slider v-model="val4" size="mini"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(10)
const val2 = ref(30)
const val3 = ref(50)
const val4 = ref(70)
</script>
```

### 2. 基础

**滑动输入**：演示 `slider` 的滑动输入

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref()
</script>
```

**最小值与最大值**：通过 `min` 设置最小值，通过 `max` 设置最大值

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" min="10" max="20"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(15)
</script>
```

### 3. 状态颜色

**状态颜色**：演示 `slider` 的状态颜色

```vue
<template>
  <div>
    <vxe-slider v-model="val1" status="primary"></vxe-slider>
    <vxe-slider v-model="val2" status="success"></vxe-slider>
    <vxe-slider v-model="val3" status="info"></vxe-slider>
    <vxe-slider v-model="val4" status="warning"></vxe-slider>
    <vxe-slider v-model="val5" status="error"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(10)
const val2 = ref(30)
const val3 = ref(50)
const val4 = ref(70)
const val5 = ref(90)
</script>
```

### 4. 只读

**只读**：通过 `readonly` 开启只读状态

```vue
<template>
  <div>
    <vxe-slider v-model="val1" status="primary" readonly></vxe-slider>
    <vxe-slider v-model="val2" status="success" readonly></vxe-slider>
    <vxe-slider v-model="val3" status="info" readonly></vxe-slider>
    <vxe-slider v-model="val4" status="warning" readonly></vxe-slider>
    <vxe-slider v-model="val5" status="error" readonly></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(10)
const val2 = ref(30)
const val3 = ref(50)
const val4 = ref(70)
const val5 = ref(90)
</script>
```

### 5. 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-slider v-model="val1" status="primary" disabled></vxe-slider>
    <vxe-slider v-model="val2" status="success" disabled></vxe-slider>
    <vxe-slider v-model="val3" status="info" disabled></vxe-slider>
    <vxe-slider v-model="val4" status="warning" disabled></vxe-slider>
    <vxe-slider v-model="val5" status="error" disabled></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(10)
const val2 = ref(30)
const val3 = ref(50)
const val4 = ref(70)
const val5 = ref(90)
</script>
```

### 6. 范围滑动

**范围拖动**：通过 `range` 设置范围拖动

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" range></vxe-slider>
    <div>{{ val2 }}</div>
    <vxe-slider v-model="val2" range></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref([])
const val2 = ref([10, 60])
</script>
```

### 7. 绑定值

**绑定值**：绑定值为数组类型

```vue
<template>
  <div>
    <vxe-slider v-model="val1" range></vxe-slider>
    <vxe-slider v-model="val2" range></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref([])
const val2 = ref([10, 30])
</script>
```

**绑定两个字段**：通过 `start-value` 和 `end-value` 绑定为2个字段值

```vue
<template>
  <div>
    <vxe-slider v-model:start-value="startNum1" v-model:end-value="endNum1" range></vxe-slider>
    <vxe-slider v-model:start-value="startNum2" v-model:end-value="endNum2" range></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const startNum1 = ref(0)
const endNum1 = ref(0)

const startNum2 = ref(30)
const endNum2 = ref(70)
</script>
```

### 8. 实时更新

**实时更新**：通过 `immediate` 设置实时更新绑定值

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" immediate></vxe-slider>
    <div>{{ val2 }}</div>
    <vxe-slider v-model="val2" range immediate></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(40)
const val2 = ref([10, 40])
</script>
```

### 9. 显示 Tooltip 提示

**显示提示**：通过 `show-tooltip` 设置实时显示 tooltip 提示

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" show-tooltip></vxe-slider>
    <div>{{ val2 }}</div>
    <vxe-slider v-model="val2" range show-tooltip></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(40)
const val2 = ref([10, 40])
</script>
```

### 10. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-slider v-model="val1" permission-code="HomePage" title="有权限"></vxe-slider>
    <vxe-slider v-model="val2" permission-code="AddUserBtn1" title="权限被禁用"></vxe-slider>
    <vxe-slider v-model="val3" permission-code="UserDownloadPage" title="无权限显示"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(10)
const val2 = ref(30)
const val3 = ref(50)
</script>
```

### 11. 自定义提示
**自定义提示**：通过 `format-tooltip` 自定义提示内容

```vue
<template>
  <div>
    <vxe-slider v-model="val1" show-tooltip :format-tooltip="formatTooltip"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeSliderPropTypes } from 'vxe-pc-ui'

const val1 = ref(40)

const formatTooltip: VxeSliderPropTypes.FormatTooltip = ({ value }) => `${value}%`
</script>
```


### 12. 输入框
**输入框**：通过 `show-input` 在滑块右侧显示输入框，并可通过 `input-config` 配置输入框的宽度、占位符、最小/最大值、步长等

```vue
<template>
  <div>
    <vxe-slider v-model="val1" show-input style="margin-bottom: 12px;"></vxe-slider>
    <vxe-slider v-model="val2" range show-input style="margin-bottom: 12px;"></vxe-slider>
    <vxe-slider v-model="val3" show-input :input-config="{ width: 90, placeholder: '请输入' }" style="margin-bottom: 12px;"></vxe-slider>
    <vxe-slider v-model="val4" show-input :input-config="{ width: 100, min: 0, max: 100, step: 10 }"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(30)
const val2 = ref([10, 60])
const val3 = ref(50)
const val4 = ref(30)
</script>
```


### 13. 刻度标记
**刻度标记**：通过 `marks` 设置刻度标记，键为刻度值，值为文字或包含 label、style 的配置项

```vue
<template>
  <div>
    <vxe-slider v-model="val1" :marks="marks"></vxe-slider>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeSliderPropTypes } from 'vxe-pc-ui'

const val1 = ref(30)

const marks = reactive<VxeSliderPropTypes.Marks>({
  0: '0%',
  25: '25%',
  50: {
    label: '50%',
    style: {
      color: '#f56c6c'
    }
  },
  100: '100%'
})
</script>
```

## API

### vxe-slider Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | number \| number[] |  |  |  | v-model 绑定值 |  |
| status | string |  | primary, success, info, warning, error | 4.18.0 | 状态颜色 |  |
| start-value | number |  |  | 4.17.21 | 双向绑定起始值 |  |
| end-value | number |  |  | 4.17.21 | 双向绑定结束值 |  |
| range | boolean | false |  |  | 范围拖动 |  |
| vertical | boolean | false |  |  | 使用垂直布局 |  |
| min | number \| string | 0 |  |  | 最小值 |  |
| max | number \| string | 100 |  |  | 最大值 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| readonly | boolean | false |  |  | 是否只读 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| immediate | boolean | false |  | 4.17.20 | 是否实时更新 |  |
| show-tooltip | boolean |  |  | 4.17.30 | 是否在输入时显示工具提示 |  |
| tooltip-config | VxeSliderPropTypes.TooltipConfig |  |  | 4.17.30 | tooltip 配置项 |  |
| tooltip-config.theme | string | dark | dark, light |  |  |  |
| tooltip-config.contentMethod | (params: { value }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |  |
| tooltip-config.enterable | boolean | true |  |  |  |  |
| tooltip-config.isArrow | boolean | true |  |  |  |  |
| tooltip-config.useHTML | boolean | false |  |  |  |  |
| tooltip-config.enterDelay | number | 0 |  |  |  |  |
| tooltip-config.leaveDelay | number | 300 |  |  |  |  |
| show-input | boolean | false |  | 4.22.3 | 是否在滑块右侧显示输入框 |  |
| input-config | VxeSliderPropTypes.InputConfig |  |  | 4.22.3 | 输入框配置项 |  |
| input-config.width | number \| string |  |  | 4.22.3 | 输入框宽度 |  |
| input-config.size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.22.3 | 输入框尺寸 |  |
| input-config.placeholder | string |  |  | 4.22.3 | 占位符 |  |
| input-config.min | number \| string |  |  | 4.22.3 | 最小值 |  |
| input-config.max | number \| string |  |  | 4.22.3 | 最大值 |  |
| input-config.step | number \| string |  |  | 4.22.3 | 步长 |  |
| format-tooltip | ({ $slider, value }) => string \| number |  |  | 4.22.3 | 自定义提示内容 |  |
| marks | { [key]: string \| number \| { label, style } } |  |  | 4.22.3 | 刻度标记 |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-slider Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 值改变时触发该事件 |
| track-dragstart |  | { currentValue, startValue, endValue, $event } |  | 4.9.15 | 在拖拽开始时会触发该事件 |
| track-dragover |  | { currentValue, startValue, endValue, $event } |  | 4.9.15 | 在拖拽过程中会触发该事件 |
| track-dragend |  | { currentValue, startValue, endValue, $event } |  | 4.9.15 | 在拖拽结束时会触发该事件 |
