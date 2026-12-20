---
name: vxe-slider
description: 基于 vxe-pc-ui 3.x（Vue 2）编写滑块代码。当用户要求使用 vxe-slider 创建滑动输入条，绑定数值或范围值（v-model、range、start-value/end-value），设置最小值、最大值（min、max）、实时更新（immediate）、提示显示（show-tooltip）、状态颜色，设置只读、禁用、尺寸时使用。不适用于需要手动输入数值的场景（使用 vxe-input）。
---

# vxe-slider 滑块

命名约定与易混点：

- `value`（即 `v-model`）绑定值，类型为数值或数值数组；启用 `range` 范围拖动时绑定值为数组。
- `start-value`、`end-value`（3.17.21）通过 `:start-value.sync`、`:end-value.sync`（Vue 2 的 `.sync` 修饰符）双向绑定为两个字段值。
- `min`、`max` 设置最小值、最大值，默认 `0`、`100`。
- `immediate`（3.17.20）实时更新绑定值；`show-tooltip`（3.17.30）在拖动时实时显示 tooltip 提示，可配合 `tooltip-config` 配置提示内容。
- `status`（3.18.0）设置状态颜色，值域 `primary/success/info/warning/error`；`disabled` 禁用，`readonly` 只读；`vertical` 使用垂直布局。
- `size` 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1"></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法

`v-model` 绑定值，拖动滑块切换数值：

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1"></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null
    }
  }
})
</script>
```


### 2. 最小值与最大值

`min`、`max` 设置最小值、最大值：

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" min="10" max="20"></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 15
    }
  }
})
</script>
```


### 3. 范围拖动

`range` 启用范围拖动，绑定值为数组类型：

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" range></vxe-slider>
    <div>{{ val2 }}</div>
    <vxe-slider v-model="val2" range></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: [],
      val2: [10, 60]
    }
  }
})
</script>
```


### 4. 绑定值

绑定值为数组类型；也可通过 `start-value` 和 `end-value`（`:start-value.sync`、`:end-value.sync`）绑定为 2 个字段值：

```vue
<template>
  <div>
    <vxe-slider v-model="val1" range></vxe-slider>
    <vxe-slider v-model="val2" range></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: [],
      val2: [10, 30]
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-slider :start-value.sync="startNum1" :end-value.sync="endNum1" range></vxe-slider>
    <vxe-slider :start-value.sync="startNum2" :end-value.sync="endNum2" range></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      startNum1: 0,
      endNum1: 0,
      startNum2: 30,
      endNum2: 70
    }
  }
})
</script>
```


### 5. 实时更新

通过 `immediate` 设置实时更新绑定值，可与 `range` 组合使用：

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" immediate></vxe-slider>
    <div>{{ val2 }}</div>
    <vxe-slider v-model="val2" range immediate></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 40,
      val2: [10, 40]
    }
  }
})
</script>
```


### 6. 显示提示

通过 `show-tooltip` 设置实时显示 tooltip 提示：

```vue
<template>
  <div>
    <div>{{ val1 }}</div>
    <vxe-slider v-model="val1" show-tooltip></vxe-slider>
    <div>{{ val2 }}</div>
    <vxe-slider v-model="val2" range show-tooltip></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 40,
      val2: [10, 40]
    }
  }
})
</script>
```


### 7. 状态颜色

`status` 设置状态颜色，值域 `primary/success/info/warning/error`：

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

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 10,
      val2: 30,
      val3: 50,
      val4: 70,
      val5: 90
    }
  }
})
</script>
```


### 8. 只读

`readonly` 设置只读，可与 `status` 组合使用：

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

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 10,
      val2: 30,
      val3: 50,
      val4: 70,
      val5: 90
    }
  }
})
</script>
```


### 9. 禁用

`disabled` 设置禁用，可与 `status` 组合使用：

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

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 10,
      val2: 30,
      val3: 50,
      val4: 70,
      val5: 90
    }
  }
})
</script>
```


### 10. 尺寸大小

`size` 值域 `xlarge/large/default/medium/small/mini`，未设置时使用默认尺寸：

```vue
<template>
  <div>
    <vxe-slider v-model="val1"></vxe-slider>
    <vxe-slider v-model="val2" size="medium"></vxe-slider>
    <vxe-slider v-model="val3" size="small"></vxe-slider>
    <vxe-slider v-model="val4" size="mini"></vxe-slider>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 10,
      val2: 30,
      val3: 50,
      val4: 70
    }
  }
})
</script>
```

## API

### vxe-slider Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| value | number \| number[] |  |  |  | v-model 绑定值 |
| status | string |  | primary, success, info, warning, error | 3.18.0 | 状态颜色 |
| start-value | number |  |  | 3.17.21 | 双向绑定起始值 |
| end-value | number |  |  | 3.17.21 | 双向绑定结束值 |
| range | boolean | false |  |  | 范围拖动 |
| vertical | boolean | false |  |  | 使用垂直布局 |
| min | number \| string | 0 |  |  | 最小值 |
| max | number \| string | 100 |  |  | 最大值 |
| disabled | boolean | false |  |  | 是否禁用 |
| readonly | boolean | false |  |  | 是否只读 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| immediate | boolean | false |  | 3.17.20 | 是否实时更新 |
| show-tooltip | boolean |  |  | 3.17.30 | 是否在输入时显示工具提示 |
| tooltip-config | VxeSliderPropTypes.TooltipConfig |  |  | 3.17.30 | tooltip 配置项 |
| tooltip-config.theme | string | dark | dark, light |  |  |
| tooltip-config.contentMethod | (params: { value }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |
| tooltip-config.enterable | boolean | true |  |  |  |
| tooltip-config.isArrow | boolean | true |  |  |  |
| tooltip-config.useHTML | boolean | false |  |  |  |
| tooltip-config.enterDelay | number | 0 |  |  |  |
| tooltip-config.leaveDelay | number | 300 |  |  |  |

### vxe-slider Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 值改变时触发该事件 |
| track-dragstart |  | { currentValue, startValue, endValue, $event } |  | 3.9.15 | 在拖拽开始时会触发该事件 |
| track-dragover |  | { currentValue, startValue, endValue, $event } |  | 3.9.15 | 在拖拽过程中时会触发该事件 |
| track-dragend |  | { currentValue, startValue, endValue, $event } |  | 3.9.15 | 在拖拽结束时会触发该事件 |
