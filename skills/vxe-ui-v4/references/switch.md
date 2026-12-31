---
name: vxe-switch
description: 基于 vxe-pc-ui 的 Vue 3 编写开关代码。当用户要求使用 vxe-switch 创建开关，绑定开关值（v-model）、自定义打开/关闭文字（open-label、close-label）、值（open-value、close-value）、图标（open-icon、close-icon、open-active-icon、close-active-icon），设置只读（readonly）、禁用（disabled）、尺寸，或监听 change 事件时使用。不适用于复选框、单选框场景（使用 vxe-checkbox / vxe-radio-group）。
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

<script lang="ts" setup>
import { ref } from 'vue'

const val = ref(false)
</script>
```

## 关键用法模式

### 1. 基础

**基础**：通过 `model-value` 绑定开关值，点击开关即可切换状态

```vue
<template>
  <div>
    <vxe-switch v-model="val1"></vxe-switch>
    <vxe-switch v-model="val2"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(true)
const val2 = ref(false)
</script>
```

**只读状态**：通过 `readonly` 设置只读，只显示文字内容且不能切换

```vue
<template>
  <div>
    <vxe-switch v-model="val1" readonly></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(true)
</script>
```

**开关事件**：点击开关会触发 `change` 事件，示例中切换后弹出提示信息

```vue
<template>
  <div>
    <vxe-switch v-model="val1" @change="changeEvent"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import type { VxeSwitchDefines } from 'vxe-pc-ui'

const val1 = ref(true)

const changeEvent = (params: VxeSwitchDefines.ChangeEventParams & { value: string | number | boolean }) => {
  VxeUI.modal.message({ content: `开关状态：${params.value}`, status: 'info' })
}
</script>
```

### 2. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸大小

            | Tab | 切换到上一个 |
            | Shift Tab | 切换到下一个 |
            | Spacebar | 按下点击 |
            | Enter | 点击 |
          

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

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(false)
const val2 = ref(false)
const val3 = ref(false)
const val4 = ref(false)
const val5 = ref(false)
const val6 = ref(false)
</script>
```

### 3. 禁用状态

**禁用状态**：通过 `disabled` 设置禁用，禁用后不能点击切换

```vue
<template>
  <div>
    <vxe-switch v-model="val1" disabled></vxe-switch>
    <vxe-switch v-model="val2" size="medium" disabled></vxe-switch>
    <vxe-switch v-model="val3" size="small" disabled></vxe-switch>
    <vxe-switch v-model="val4" size="mini" disabled></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(true)
const val2 = ref(false)
const val3 = ref(true)
const val4 = ref(false)
</script>
```

### 4. 自定义显示值

**自定义名称**：通过 `open-label` 和 `close-label` 自定义打开和关闭状态显示的文字

```vue
<template>
  <div>
    <vxe-switch v-model="val1" open-label="开" close-label="关"></vxe-switch>
    <vxe-switch v-model="val2" size="medium" open-label="是" close-label="否"></vxe-switch>
    <vxe-switch v-model="val3" size="small" open-label="启用" close-label="禁用"></vxe-switch>
    <vxe-switch v-model="val4" size="mini" open-label="打开" close-label="关闭"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(false)
const val2 = ref(false)
const val3 = ref(true)
const val4 = ref(false)
</script>
```

### 5. 自定义实际值

**自定义值**：通过 `open-value` 和 `close-value` 自定义打开和关闭状态对应的值

```vue
<template>
  <div>
    <vxe-switch v-model="val1" open-value="Y"></vxe-switch>
    <vxe-switch v-model="val2" size="medium" close-value="N"></vxe-switch>
    <vxe-switch v-model="val3" size="small" open-value="1" close-value="0"></vxe-switch>
    <vxe-switch v-model="val4" size="mini" open-value="是" close-value="否"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('Y')
const val2 = ref('N')
const val3 = ref('0')
const val4 = ref('否')
</script>
```

### 6. 自定义图标

**自定义图标**：通过 `open-icon` 和 `close-icon` 自定义打开和关闭状态的图标

```vue
<template>
  <div>
    <vxe-switch v-model="val1" open-icon="vxe-icon-check" close-icon="vxe-icon-close"></vxe-switch>
    <vxe-switch v-model="val2" size="medium" open-icon="vxe-icon-fixed-fill" close-icon="vxe-icon-fixed"></vxe-switch>
    <vxe-switch v-model="val3" size="small" open-icon="vxe-icon-swap-left" close-icon="vxe-icon-swap-right" class="my-switch1"></vxe-switch>
    <vxe-switch v-model="val4" size="mini" open-icon="vxe-icon-star-fill" close-icon="vxe-icon-star" class="my-switch2"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(false)
const val2 = ref(false)
const val3 = ref(true)
const val4 = ref(false)
</script>

<style lang="scss">
.my-switch1.vxe-switch .vxe-switch--button {
  background-color: #13ce66;
}
.my-switch2.vxe-switch.is--on .vxe-switch--button {
  background-color: #13ce66;
}
.my-switch2.vxe-switch.is--off .vxe-switch--button {
  background-color: #ff4949;
}
</style>
```

**滑块图标**：通过 `open-active-icon` 和 `close-active-icon` 自定义打开和关闭状态下滑块上显示的图标

```vue
<template>
  <div>
    <vxe-switch v-model="val1" open-active-icon="vxe-icon-check" close-active-icon="vxe-icon-close"></vxe-switch>
    <vxe-switch v-model="val2" open-active-icon="vxe-icon-star-fill" close-active-icon="vxe-icon-star"></vxe-switch>
    <vxe-switch v-model="val3" open-active-icon="vxe-icon-fixed-fill" close-active-icon="vxe-icon-fixed"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(false)
const val2 = ref(true)
const val3 = ref(false)
</script>
```

### 7. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-switch v-model="val1" permission-code="HomePage" title="有权限"></vxe-switch>
    <vxe-switch v-model="val2" permission-code="AddUserBtn1" title="权限被禁用"></vxe-switch>
    <vxe-switch v-model="val3" permission-code="UserDownloadPage" title="无权限显示"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(true)
const val2 = ref(false)
const val3 = ref(false)
</script>
```

### 8. 切换前拦截
**切换前拦截**：通过 `before-change-method` 在切换前进行拦截，返回 false 或 Promise.resolve(false) 时阻止切换

```vue
<template>
  <div>
    <vxe-switch v-model="val1" :before-change-method="beforeChangeMethod"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeSwitchPropTypes } from 'vxe-pc-ui'

const val1 = ref(false)

const beforeChangeMethod: VxeSwitchPropTypes.BeforeChangeMethod = ({ value }) => {
  return VxeUI.modal.confirm({
    content: value ? '请确认是否打开？' : '请确认是否关闭？'
  }).then(type => {
    if (type === 'confirm') {
      return true
    }
    return false
  })
}
</script>
```


### 9. 加载状态
**加载状态**：通过 `loading` 设置加载状态，加载中时显示加载图标并禁止切换

```vue
<template>
  <div>
    <vxe-switch v-model="val1" loading></vxe-switch>
    <vxe-switch v-model="val2" loading></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(true)
const val2 = ref(false)
</script>
```


### 10. 状态颜色
**状态颜色**：通过 `status` 设置开关的状态颜色

```vue
<template>
  <div>
    <vxe-switch v-model="val1" status="primary"></vxe-switch>
    <vxe-switch v-model="val2" status="success"></vxe-switch>
    <vxe-switch v-model="val3" status="info"></vxe-switch>
    <vxe-switch v-model="val4" status="warning"></vxe-switch>
    <vxe-switch v-model="val5" status="error"></vxe-switch>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(true)
const val2 = ref(true)
const val3 = ref(true)
const val4 = ref(true)
const val5 = ref(true)
</script>
```

## API

### vxe-switch Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string \| number \| boolean |  |  |  | v-model 绑定值 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| readonly | boolean | false |  | 4.0.50 | 是否只读 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| open-label | string |  |  |  | 打开时显示的文字 |  |
| close-label | string |  |  |  | 关闭时显示的文字 |  |
| open-value | string \| number \| boolean | true |  |  | 打开时的值 |  |
| close-value | string \| number \| boolean | false |  |  | 关闭时的值 |  |
| open-icon | string |  |  |  | 打开时的图标 |  |
| close-icon | string |  |  |  | 关闭时的图标 |  |
| open-active-icon | string |  |  |  | 自定义打开时动作图标 |  |
| close-active-icon | string |  |  |  | 自定义关闭时动作图标 |  |
| loading | boolean | false |  | 4.22.3 | 是否加载中 |  |
| status | string |  | primary, success, info, warning, error | 4.22.3 | 状态颜色 |  |
| before-change-method | ({ $switch, value, oldValue }) => boolean \| Promise<boolean> |  |  | 4.22.3 | 切换前回调方法，返回 false 或 Promise.resolve(false) 时阻止切换 |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-switch Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 值改变时触发该事件 |
