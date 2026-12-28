---
name: vxe-progress
description: 基于 vxe-pc-ui 的 Vue 3 编写进度条代码。当用户要求使用 vxe-progress 展示线形、环形、仪表盘或垂直进度，或调整 model-value、type、status、size、stroke-width、striped、indeterminate、format-method 等属性，或监听 click 事件时使用。不适用于复杂图表类进度可视化。
---

# vxe-progress 进度条

命名约定与易混点：

- `model-value`（即 `v-model`）绑定进度百分比（0–100）；`type` 值域 `line/circle/dashboard`，默认 `line`。
- `status` 值域 `primary/success/info/warning/danger/error/perfect`；`size` 值域 `xlarge/large/default/medium/small/mini`。
- `show-text` 控制是否显示进度文本，`text-inside` 控制文本是否显示在进度条内，`format-method` 自定义文本内容；`striped`/`animated` 用于条纹动画，`indeterminate` 用于不确定进度。

## 最小示例

```vue
<template>
  <div>
    <vxe-progress v-model="val1"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(40)
</script>
```

## 关键用法模式

### 1. 基础
**基础**：通过 `model-value` 设置进度值，默认显示为线形进度条

```vue
<template>
  <div>
    <vxe-progress v-model="val1"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(40)
</script>
```

**点击事件**：点击进度条会触发 `click` 事件，示例中点击后弹出提示信息

```vue
<template>
  <div>
    <vxe-progress v-model="val1" @click="clickEvent"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import type { VxeProgressDefines } from 'vxe-pc-ui'

const val1 = ref(40)

const clickEvent = (params: VxeProgressDefines.ClickEventParams) => {
  VxeUI.modal.message({ content: `当前进度：${params.percentage}%`, status: 'info' })
}
</script>
```


### 2. 不确定进度
**不确定进度**：通过 `indeterminate` 设置为不确定进度状态，进度条会来回移动

```vue
<template>
  <div>
    <vxe-progress v-model="val1" indeterminate></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(30)
</script>
```


### 3. 尺寸大小
**尺寸大小**：通过 `size` 设置尺寸大小，影响进度文本的字号

```vue
<template>
  <div>
    <vxe-progress v-model="val1" size="xlarge"></vxe-progress>
    <br />
    <vxe-progress v-model="val2" size="large"></vxe-progress>
    <br />
    <vxe-progress v-model="val3"></vxe-progress>
    <br />
    <vxe-progress v-model="val4" size="medium"></vxe-progress>
    <br />
    <vxe-progress v-model="val5" size="small"></vxe-progress>
    <br />
    <vxe-progress v-model="val6" size="mini"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(90)
const val2 = ref(80)
const val3 = ref(70)
const val4 = ref(60)
const val5 = ref(50)
const val6 = ref(40)
</script>
```


### 4. 状态颜色
**状态颜色**：通过 `status` 设置状态颜色，可选 primary、success、info、warning、error

```vue
<template>
  <div>
    <vxe-progress v-model="val1" status="primary"></vxe-progress>
    <br />
    <vxe-progress v-model="val2" status="success"></vxe-progress>
    <br />
    <vxe-progress v-model="val3" status="info"></vxe-progress>
    <br />
    <vxe-progress v-model="val4" status="warning"></vxe-progress>
    <br />
    <vxe-progress v-model="val5" status="error"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(30)
const val2 = ref(45)
const val3 = ref(60)
const val4 = ref(75)
const val5 = ref(90)
</script>
```


### 5. 条纹动画
**条纹动画**：通过 `striped` 和 `animated` 显示动态条纹效果

```vue
<template>
  <div>
    <vxe-progress v-model="val1" striped></vxe-progress>
    <br />
    <vxe-progress v-model="val2" striped animated></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(40)
const val2 = ref(60)
</script>
```


### 6. 样式
**样式**：通过 `color` 设置进度条颜色

```vue
<template>
  <div>
    <vxe-progress v-model="val1" color="#722ed1"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(60)
</script>
```

**轨道颜色**：通过 `rail-color` 设置进度条轨道颜色

```vue
<template>
  <div>
    <vxe-progress v-model="val1" rail-color="#d9ecff"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(60)
</script>
```

**线宽**：通过 `stroke-width` 设置进度条线宽

```vue
<template>
  <div>
    <vxe-progress v-model="val1" :stroke-width="16"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(60)
</script>
```

**宽度**：通过 `width` 设置进度条宽度

```vue
<template>
  <div>
    <vxe-progress v-model="val1" :width="240"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(60)
</script>
```


### 7. 自定义内容模板
**自定义内容模板**：通过默认插槽自定义进度文本内容

```vue
<template>
  <div>
    <vxe-progress v-model="val1">
      <template #default="{ percentage }">
        <span>已完成 {{ percentage }}%</span>
      </template>
    </vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(55)
</script>
```


### 8. 进度文本
**进度文本**：通过 `show-text` 控制是否显示进度文本，默认显示

```vue
<template>
  <div>
    <vxe-progress v-model="val1"></vxe-progress>
    <br />
    <vxe-progress v-model="val2" :show-text="false"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(40)
const val2 = ref(60)
</script>
```

**文本内部显示**：通过 `text-inside` 将进度文本显示在进度条内部

```vue
<template>
  <div>
    <vxe-progress v-model="val1" :width="240" :stroke-width="16" text-inside></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(60)
</script>
```

**格式化文本**：通过 `format-method` 自定义进度文本内容

```vue
<template>
  <div>
    <vxe-progress v-model="val1" :format-method="formatMethod"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(65)

const formatMethod = ({ percentage }: { percentage: number }) => `进度 ${percentage}%`
</script>
```


### 9. 环形进度条
**环形进度条**：设置 `type` 为 circle，显示为环形进度条

```vue
<template>
  <div>
    <vxe-progress v-model="val1" type="circle"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(50)
</script>
```

**仪表盘进度条**：设置 `type` 为 dashboard，显示为仪表盘进度条

```vue
<template>
  <div>
    <vxe-progress v-model="val1" type="dashboard"></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(75)
</script>
```


### 10. 垂直布局
**垂直布局**：通过 `vertical` 设置垂直布局，此时 `width` 作为高度使用

```vue
<template>
  <div>
    <vxe-progress v-model="val1" vertical :width="160"></vxe-progress>
    <vxe-progress v-model="val2" vertical :width="160" striped animated></vxe-progress>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(45)
const val2 = ref(65)
</script>
```

## API

### vxe-progress Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | number \| string | 0 |  |  | v-model 绑定值 |  |
| type | string | line | line,circle,dashboard |  | 进度条类型 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| status | string |  | primary,success,info,warning,danger,error,perfect |  | 状态颜色 |  |
| show-text | boolean | true |  |  | 是否显示进度文本 |  |
| text-inside | boolean | false |  |  | 进度文本是否显示在进度条内 |  |
| format-method | (params: { percentage }) => string \| number |  |  |  | 自定义进度文本内容 |  |
| vertical | boolean | false |  |  | 使用垂直布局 |  |
| stroke-width | number \| string | 12px |  |  | 进度条线宽 |  |
| width | number \| string | 120 |  |  | 进度条宽度 |  |
| height | number \| string |  |  |  |  |  |
| color | string |  |  |  | 进度条颜色 |  |
| rail-color | string |  |  |  | 进度条轨道颜色 |  |
| striped | boolean | false |  |  | 是否显示条纹 |  |
| animated | boolean | false |  |  | 是否显示动态条纹 |  |
| indeterminate | boolean | false |  |  | 是否处于不确定进度状态 |  |

### vxe-progress Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { percentage, status } |  |  | 自定义显示内容 |

### vxe-progress Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { $progress, percentage, $event } |  |  | 单击时触发该事件 |
