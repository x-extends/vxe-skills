---
name: vxe-switch
description: 基于 vxe-pc-ui 3.x（Vue 2）编写开关代码。当用户要求使用 vxe-switch 创建开关，绑定开关值（v-model）、自定义打开/关闭文字（open-label、close-label）、值（open-value、close-value）、图标（open-icon、close-icon、open-active-icon、close-active-icon），设置只读（readonly）、禁用（disabled）、尺寸，或监听 change 事件时使用。不适用于复选框、单选框场景（使用 vxe-checkbox / vxe-radio-group）。
---

# vxe-switch 开关

命名约定与易混点：

- `model-value`（即 `v-model`）绑定开关值，默认为 `true`/`false`；`open-value`、`close-value` 可自定义打开、关闭状态对应的值（如 `'Y'`/`'N'`、`'1'`/`'0'`、`'是'`/`'否'`）。
- `open-label`、`close-label` 自定义打开、关闭状态显示的文字；`open-icon`、`close-icon` 自定义打开、关闭状态的图标，图标类名用 `vxe-icon-*` 前缀。
- `open-active-icon`、`close-active-icon` 自定义打开、关闭状态下滑块上显示的图标，与 `open-icon`、`close-icon` 是两组不同的图标属性。
- `readonly` 只读，只显示文字内容且不能切换；`disabled` 禁用，禁用后不能点击切换。
- `size` 值域 `xlarge/large/default/medium/small/mini`；点击开关触发 `change` 事件，回调参数含 `value`。

## 最小示例

```vue
<template>
  <div>
    <vxe-switch v-model="val"></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: false
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法

`model-value` 绑定开关值，点击开关即可切换状态：

```vue
<template>
  <div>
    <vxe-switch v-model="val1"></vxe-switch>
    <vxe-switch v-model="val2"></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: true,
      val2: false
    }
  }
})
</script>
```

### 2. 只读状态

`readonly` 设置只读，只显示文字内容且不能切换：

```vue
<template>
  <div>
    <vxe-switch v-model="val1" readonly></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: true
    }
  }
})
</script>
```

### 3. 禁用状态

`disabled` 设置禁用，禁用后不能点击切换：

```vue
<template>
  <div>
    <vxe-switch v-model="val1" disabled></vxe-switch>
    <vxe-switch v-model="val2" size="medium" disabled></vxe-switch>
    <vxe-switch v-model="val3" size="small" disabled></vxe-switch>
    <vxe-switch v-model="val4" size="mini" disabled></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: true,
      val2: false,
      val3: true,
      val4: false
    }
  }
})
</script>
```

### 4. 自定义文字

`open-label`、`close-label` 自定义打开、关闭状态显示的文字：

```vue
<template>
  <div>
    <vxe-switch v-model="val1" open-label="开" close-label="关"></vxe-switch>
    <vxe-switch v-model="val2" size="medium" open-label="是" close-label="否"></vxe-switch>
    <vxe-switch v-model="val3" size="small" open-label="启用" close-label="禁用"></vxe-switch>
    <vxe-switch v-model="val4" size="mini" open-label="打开" close-label="关闭"></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: false,
      val2: false,
      val3: true,
      val4: false
    }
  }
})
</script>
```

### 5. 自定义图标

`open-icon`、`close-icon` 自定义打开、关闭状态的图标；`open-active-icon`、`close-active-icon` 自定义打开、关闭状态下滑块上显示的图标：

```vue
<template>
  <div>
    <vxe-switch v-model="val1" open-icon="vxe-icon-check" close-icon="vxe-icon-close"></vxe-switch>
    <vxe-switch v-model="val2" size="medium" open-icon="vxe-icon-fixed-fill" close-icon="vxe-icon-fixed"></vxe-switch>
    <vxe-switch v-model="val3" size="small" open-icon="vxe-icon-swap-left" close-icon="vxe-icon-swap-right"></vxe-switch>
    <vxe-switch v-model="val4" size="mini" open-icon="vxe-icon-star-fill" close-icon="vxe-icon-star"></vxe-switch>
    <vxe-switch v-model="val5" open-active-icon="vxe-icon-check" close-active-icon="vxe-icon-close"></vxe-switch>
    <vxe-switch v-model="val6" open-active-icon="vxe-icon-star-fill" close-active-icon="vxe-icon-star"></vxe-switch>
    <vxe-switch v-model="val7" open-active-icon="vxe-icon-fixed-fill" close-active-icon="vxe-icon-fixed"></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: false,
      val2: false,
      val3: true,
      val4: false,
      val5: false,
      val6: true,
      val7: false
    }
  }
})
</script>
```

### 6. 自定义值

`open-value`、`close-value` 自定义打开、关闭状态对应的值：

```vue
<template>
  <div>
    <vxe-switch v-model="val1" open-value="Y"></vxe-switch>
    <vxe-switch v-model="val2" size="medium" close-value="N"></vxe-switch>
    <vxe-switch v-model="val3" size="small" open-value="1" close-value="0"></vxe-switch>
    <vxe-switch v-model="val4" size="mini" open-value="是" close-value="否"></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 'Y',
      val2: 'N',
      val3: '0',
      val4: '否'
    }
  }
})
</script>
```

### 7. 尺寸大小

`size` 值域 `xlarge/large/default/medium/small/mini`，未设置时使用默认尺寸：

```vue
<template>
  <div>
    <vxe-switch v-model="val1" size="xlarge"></vxe-switch>
    <vxe-switch v-model="val2" size="large"></vxe-switch>
    <vxe-switch v-model="val3"></vxe-switch>
    <vxe-switch v-model="val4" size="medium"></vxe-switch>
    <vxe-switch v-model="val5" size="small"></vxe-switch>
    <vxe-switch v-model="val6" size="mini"></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: false,
      val2: false,
      val3: false,
      val4: false,
      val5: false,
      val6: false
    }
  }
})
</script>
```

### 8. 开关事件

点击开关触发 `change` 事件，回调参数含 `value`：

```vue
<template>
  <div>
    <vxe-switch v-model="val1" @change="changeEvent"></vxe-switch>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import type { VxeSwitchDefines } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: true
    }
  },
  methods: {
    changeEvent (params: VxeSwitchDefines.ChangeEventParams & { value: string | number | boolean }) {
      VxeUI.modal.message({ content: `开关状态：${params.value}`, status: 'info' })
    }
  }
})
</script>
```

## API

### vxe-switch Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string \| number \| boolean |  |  |  | v-model 绑定值 |
| disabled | boolean | false |  |  | 是否禁用 |
| readonly | boolean | false |  |  | 是否只读 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| open-label | string |  |  |  | 打开时显示的文字 |
| close-label | string |  |  |  | 关闭时显示的文字 |
| open-value | string \| number \| boolean | true |  |  | 打开时的值 |
| close-value | string \| number \| boolean | false |  |  | 关闭时的值 |
| open-icon | string |  |  |  | 打开时的图标 |
| close-icon | string |  |  |  | 关闭时的图标 |
| open-active-icon | string |  |  |  | 自定义打开时动作图标 |
| close-active-icon | string |  |  |  | 自定义关闭时动作图标 |

### vxe-switch Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 值改变时触发该事件 |
