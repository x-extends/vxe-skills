---
name: vxe-rate
description: 基于 vxe-pc-ui 的 Vue 3 编写评分代码。当用户要求使用 vxe-rate 创建星星评分组件，或调整 model-value、readonly、disabled、size、status 等属性，或监听 change 评分事件时使用。不适用于非星星类评分场景。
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
    <vxe-rate v-model="val" />
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val = ref(2)
</script>
```

## 关键用法模式

### 1. 基础

**基础**：通过 `model-value` 设置评分值，点击星星即可评分

```vue
<template>
  <div>
    <vxe-rate v-model="val1"></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(2)
</script>
```

**只读状态**：通过 `readonly` 设置只读，评分不能修改

```vue
<template>
  <div>
    <vxe-rate v-model="val1" readonly></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(3)
</script>
```

**评分事件**：点击星星会触发 `change` 事件，示例中点击后弹出提示信息

```vue
<template>
  <div>
    <vxe-rate v-model="val1" @change="changeEvent"></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import type { VxeRateDefines } from 'vxe-pc-ui'

const val1 = ref(2)

const changeEvent = (params: VxeRateDefines.RateEventParams & { value: number }) => {
  VxeUI.modal.message({ content: `当前评分：${params.value}`, status: 'info' })
}
</script>
```

### 2. 尺寸大小

**尺寸大小**：通过 `size` 设置评分组件的尺寸大小

```vue
<template>
  <div>
    <div>
      <vxe-rate v-model="val1" size="xlarge"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val2" size="large"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val3"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val4" size="medium"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val5" size="small"></vxe-rate>
    </div>
    <div>
      <vxe-rate v-model="val6" size="mini"></vxe-rate>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
const val2 = ref(2)
const val3 = ref(1)
const val4 = ref(2)
const val5 = ref(3)
const val6 = ref(4)
</script>
```

### 3. 状态颜色

**状态颜色**：通过 `status` 设置评分组件的状态颜色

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

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(null)
const val2 = ref(1)
const val3 = ref(2)
const val4 = ref(3)
const val5 = ref(4)
const val6 = ref(5)
</script>
```

### 4. 禁用状态

**禁用状态**：通过 `disabled` 禁用评分组件，评分不能点击修改

```vue
<template>
  <div>
    <vxe-rate v-model="val1" disabled></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(2)
</script>
```

### 5. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-rate v-model="val1" permission-code="HomePage" title="有权限"></vxe-rate>
    <vxe-rate v-model="val2" permission-code="AddUserBtn1" title="权限被禁用"></vxe-rate>
    <vxe-rate v-model="val3" permission-code="UserDownloadPage" title="无权限显示"></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(2)
const val2 = ref(2)
const val3 = ref(2)
</script>
```

### 6. 允许半选
**允许半选**：通过 `allow-half` 开启半选，可配合 `max` 使用，示例中为 10 颗星、3.5 分

```vue
<template>
  <div>
    <vxe-rate v-model="val1" allow-half :max="10"></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(3.5)
</script>
```


### 7. 可清空
**可清空**：通过 `clearable` 设置可清空，再次点击当前分值即可清空评分

```vue
<template>
  <div>
    <vxe-rate v-model="val1" clearable></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(3)
</script>
```


### 8. 星星总数
**星星总数**：通过 `max` 设置星星总数，默认 5 颗，示例中为 10 颗

```vue
<template>
  <div>
    <vxe-rate v-model="val1" :max="10"></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(3)
</script>
```


### 9. 显示分数文本
**显示分数文本**：通过 `show-text` 显示当前分数文本

```vue
<template>
  <div>
    <vxe-rate v-model="val1" show-text></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(3)
</script>
```

**自定义文本**：通过 `format-method` 自定义分数文本内容

```vue
<template>
  <div>
    <vxe-rate v-model="val2" show-text :format-method="formatMethod"></vxe-rate>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val2 = ref(4)

const formatMethod = ({ value }: { value: number }) => `${value} 分`
</script>
```

## API

### vxe-rate Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | number \| string |  |  |  | v-model 绑定值 |  |
| max | number \| string | 5 |  | 4.22.3 | 星星总数 |  |
| allow-half | boolean | false |  | 4.22.3 | 是否允许半选 |  |
| clearable | boolean | false |  | 4.22.3 | 是否可清空 |  |
| show-text | boolean | false |  | 4.22.3 | 是否显示当前分数文本 |  |
| format-method | ({ $rate, value }) => string \| number |  |  | 4.22.3 | 自定义分数文本内容 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

## 已知差异

- 官方示例使用 `readonly` 属性设置只读状态，API Props 表未列出该属性，以示例为准。
- 官方示例使用 `status` 属性设置状态颜色（`primary/success/info/warning/error`），API Props 表未列出该属性，以示例为准。
- 官方示例使用 `change` 评分事件（回调参数为 `VxeRateDefines.RateEventParams & { value: number }`），API 表无 Events 章节，以示例为准。
