---
name: vxe-rate
description: 基于 vxe-pc-ui 3.x（Vue 2）编写评分代码。当用户要求使用 vxe-rate 创建星星评分组件，或调整 model-value、readonly、disabled、size、status 等属性，或监听 change 评分事件时使用。不适用于非星星类评分场景。
---

# vxe-rate 评分

命名约定与易混点：

- `model-value`（即 `v-model`）绑定评分值，点击星星修改评分并触发 `change` 事件。
- `readonly` 只读，评分不能修改；`disabled` 禁用，评分不能点击修改。
- `size` 值域 `xlarge/large/default/medium/small/mini`；`status` 值域 `primary/success/info/warning/error`（危险语义用 `error` 不用 `danger`）。

## 最小示例

```vue
<template>
  <div>
    <vxe-rate v-model="val"></vxe-rate>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: 2
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法与评分事件

`model-value`（v-model）绑定评分值，点击星星即可评分并触发 `change` 事件：

```vue
<template>
  <div>
    <vxe-rate v-model="val" @change="changeEvent"></vxe-rate>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import type { VxeRateDefines } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val: 2
    }
  },
  methods: {
    changeEvent (params: VxeRateDefines.RateEventParams & { value: number }) {
      VxeUI.modal.message({ content: `当前评分：${params.value}`, status: 'info' })
    }
  }
})
</script>
```

### 2. 只读与禁用

`readonly` 只读，评分不能修改；`disabled` 禁用，评分不能点击修改：

```vue
<template>
  <div>
    <vxe-rate v-model="val" readonly></vxe-rate>
    <vxe-rate v-model="val" disabled></vxe-rate>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: 3
    }
  }
})
</script>
```

### 3. 尺寸

`size` 值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <div>
      <vxe-rate v-model="val1"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val2" size="medium"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val3" size="small"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val4" size="mini"></vxe-rate>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 1,
      val2: 2,
      val3: 3,
      val4: 4
    }
  }
})
</script>
```

### 4. 状态颜色

`status` 设置状态颜色，值域 `primary/success/info/warning/error`：

```vue
<template>
  <div>
    <div>
      <vxe-rate v-model="val1"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val2" status="primary"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val3" status="success"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val4" status="info"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val5" status="warning"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val6" status="error"></vxe-rate>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: 1,
      val3: 2,
      val4: 3,
      val5: 4,
      val6: 5
    }
  }
})
</script>
```

## API

### vxe-rate Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | number \| string |  |  |  | v-model 绑定值 |
| disabled | boolean | false |  |  | 是否禁用 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |

## 已知差异

- 官方示例使用 `readonly` 属性设置只读状态，API Props 表未列出该属性，以示例为准。
- 官方示例使用 `status` 属性设置状态颜色（`primary/success/info/warning/error`），API Props 表未列出该属性，以示例为准。
- 官方示例使用 `change` 评分事件（回调参数为 `VxeRateDefines.RateEventParams & { value: number }`），API 表无 Events 章节，以示例为准。
