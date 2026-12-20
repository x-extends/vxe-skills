---
name: vxe-steps
description: 基于 vxe-pc-ui 的 Vue 3 编写步骤条代码。当用户要求使用 vxe-steps / vxe-step-item 创建步骤条，设置当前进度（v-model）、配置式 options 列表、步骤序号（showNumber）、状态图标（showIcon）、状态颜色（status）、简化样式（type="simple"）或垂直/横向布局（vertical）时使用。不适用于时间线场景（使用 vxe-timeline）。
---

# vxe-steps 步骤条（含 vxe-step-item）

命名约定与易混点：

- 步骤可通过 `vxe-step-item` 子项声明（`title` 标题、`content` 内容、`status` 状态颜色），或通过 `options` 配置列表（`{ title, content }[]`，官方示例中列表项还会附加 `status` 字段）。
- `v-model` 绑定当前进度（步骤序号值），官方示例通常配合上一步、下一步按钮控制进度。
- `showNumber` 显示步骤序号，`showIcon` 显示状态图标；`type` 设置渲染类型（`simple`/`default`）；`separator` 为分隔符。
- `status` 状态颜色值域 `default/process/finish/error`，危险状态为 `status="error"`。
- `vertical` 设置垂直布局，官方示例通过开关切换垂直或横向布局（默认为横向布局）。
- `size` 值域 `xlarge/large/default/medium/small/mini`；`option-props` 配置选项属性参数。
- 插槽：`title`、`content`（均携带 `item`）、`separator`。

## 最小示例

```vue
<template>
  <div>
    <vxe-steps v-model="val1" :options="dataList"></vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
const dataList = ref([
  { title: '提交申请', content: '2024-01-01 09:00 提交' },
  { title: '部门审核', content: '2024-01-01 10:30 审核通过' },
  { title: '财务复核', content: '2024-01-02 09:15 复核中' },
  { title: '完成打款', content: '等待财务处理' }
])
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-steps size="xlarge">
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="large">
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps>
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="medium">
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="small">
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="mini">
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
</script>
```

**横向布局**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-steps size="xlarge" vertical>
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="large" vertical>
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps vertical>
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="medium" vertical>
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="small" vertical>
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
    <vxe-steps size="mini" vertical>
      <vxe-step-item title="步骤一" content="已完成"></vxe-step-item>
      <vxe-step-item title="步骤二" content="进行中"></vxe-step-item>
      <vxe-step-item title="步骤三" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
</script>
```

### 2. 绑定值

**绑定值**：通过 v-model 绑定当前进度

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1">
      <vxe-step-item title="注册账号" content="2024-01-01 已完成"></vxe-step-item>
      <vxe-step-item title="实名认证" content="2024-01-02 已完成"></vxe-step-item>
      <vxe-step-item title="绑定手机" content="处理中"></vxe-step-item>
      <vxe-step-item title="完成" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
</script>
```

**步骤序号**：通过 `show-number` 显示步骤序号

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" show-number>
      <vxe-step-item title="注册账号" content="2024-01-01 已完成"></vxe-step-item>
      <vxe-step-item title="实名认证" content="2024-01-02 已完成"></vxe-step-item>
      <vxe-step-item title="绑定手机" content="处理中"></vxe-step-item>
      <vxe-step-item title="完成" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
</script>
```

**状态图标**：通过 `show-icon` 显示状态图标

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" show-number show-icon>
      <vxe-step-item title="注册账号" content="2024-01-01 已完成"></vxe-step-item>
      <vxe-step-item title="实名认证" content="2024-01-02 已完成"></vxe-step-item>
      <vxe-step-item title="绑定手机" content="处理中"></vxe-step-item>
      <vxe-step-item title="完成" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
</script>
```

### 3. 显示步骤序号

**显示步骤序号**：通过 `show-number` 显示步骤序号

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" show-number>
      <vxe-step-item title="注册账号" content="2024-01-01 已完成"></vxe-step-item>
      <vxe-step-item title="实名认证" content="2024-01-02 已完成"></vxe-step-item>
      <vxe-step-item title="绑定手机" content="处理中"></vxe-step-item>
      <vxe-step-item title="完成" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
</script>
```

### 4. 显示状态图标

**显示状态图标**：通过 `show-icon` 和 `show-number` 显示状态图标

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" show-number show-icon>
      <vxe-step-item title="注册账号" content="2024-01-01 已完成"></vxe-step-item>
      <vxe-step-item title="实名认证" content="2024-01-02 已完成"></vxe-step-item>
      <vxe-step-item title="绑定手机" content="处理中"></vxe-step-item>
      <vxe-step-item title="完成" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
</script>
```

### 5. 布局方式

**布局方式**：通过 `vertical` 设置垂直布局或横向布局

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="isVertical"></vxe-switch>

    <vxe-steps v-model="val1" :vertical="isVertical">
      <vxe-step-item title="注册账号" content="2024-01-01 已完成"></vxe-step-item>
      <vxe-step-item title="实名认证" content="2024-01-02 已完成"></vxe-step-item>
      <vxe-step-item title="绑定手机" content="处理中"></vxe-step-item>
      <vxe-step-item title="完成" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
const isVertical = ref(true)
</script>
```

### 6. 配置式

**配置式**：通过 `options` 配置列表

```vue
<template>
  <div>
    <vxe-steps v-model="val1" :options="dataList"></vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
const dataList = ref([
  { title: '提交申请', content: '2024-01-01 09:00 提交' },
  { title: '部门审核', content: '2024-01-01 10:30 审核通过' },
  { title: '财务复核', content: '2024-01-02 09:15 复核中' },
  { title: '完成打款', content: '等待财务处理' }
])
</script>
```

### 7. 状态颜色

**状态颜色**：通过 `status` 自定义每个步骤的状态颜色

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" :options="dataList"></vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
const dataList = ref([
  { title: '提交申请', content: '2024-01-01 09:00 提交' },
  { title: '部门审核', content: '2024-01-01 10:30 驳回', status: 'error' },
  { title: '财务复核', content: '2024-01-02 09:15 复核中' },
  { title: '完成打款', content: '等待财务处理' }
])
</script>
```

**步骤序号**：通过 `show-number` 显示步骤序号

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" :options="dataList" show-number></vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(2)
const dataList = ref([
  { title: '提交申请', content: '2024-01-01 09:00 提交' },
  { title: '部门审核', content: '2024-01-01 10:30 审核通过' },
  { title: '财务复核', content: '2024-01-02 09:15 复核中', status: 'finish' },
  { title: '完成打款', content: '等待财务处理' }
])
</script>
```

**状态图标**：通过 `show-icon` 显示状态图标

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" :options="dataList" show-number show-icon></vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(3)
const dataList = ref([
  { title: '提交申请', content: '2024-01-01 09:00 提交' },
  { title: '部门审核', content: '2024-01-01 10:30 驳回', status: 'error' },
  { title: '财务复核', content: '2024-01-02 09:15 复核中' },
  { title: '完成打款', content: '等待财务处理', status: 'finish' }
])
</script>
```

### 8. 简化样式

**简化样式**：通过 `type` 设置简化样式的步骤条

```vue
<template>
  <div>
    <vxe-button :disabled="val1 < 1" @click="val1--">上一步</vxe-button>
    <vxe-button :disabled="val1 > 2" @click="val1++">下一步</vxe-button>

    <vxe-steps v-model="val1" type="simple">
      <vxe-step-item title="注册账号" content="2024-01-01 已完成"></vxe-step-item>
      <vxe-step-item title="实名认证" content="2024-01-02 已完成"></vxe-step-item>
      <vxe-step-item title="绑定手机" content="处理中"></vxe-step-item>
      <vxe-step-item title="完成" content="待处理"></vxe-step-item>
    </vxe-steps>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(1)
</script>
```

## API

### vxe-steps Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| vertical | boolean | true |  |  | 是否垂直布局 |  |
| options | {title,content}[] |  |  |  | 配置列表 |  |
| option-props | any | { title, content } |  |  | 选项属性参数配置 |  |
| separator | string |  |  |  | 分隔符 |  |
| show-icon | boolean | false |  |  | 是否显示状态图标 |  |
| show-number | boolean | false |  |  | 是否显示步骤序号 |  |
| type | string | default | simple,default |  | 渲染类型 |  |

### vxe-steps Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | { item } |  |  | 自定义标题插槽模板 |
| content |  | { item } |  |  | 自定义内容插槽模板 |
| separator |  | {} |  |  | 自定义分隔符插槽模板 |

### vxe-step-item Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| title | string \| number |  |  |  | 标题 |  |
| content | string \| number |  |  |  | 内容 |  |
| status | string | default | default,process,finish,error |  | 状态颜色 |  |

## 已知差异

- 官方示例使用 `v-model` 绑定当前进度，API 表未列出该属性；库类型 `VxeStepsPropTypes` 中存在 `modelValue?: string | number | null`，以示例为准。
- 官方示例在 `options` 列表项中附加 `status` 字段（如 `status: 'error'`、`status: 'finish'`）设置单个步骤的状态颜色，API 表的 `options` 类型仅列出 `{ title, content }[]`；子组件 `vxe-step-item` 存在 `status` 属性，以示例为准。
- API 表中 `vertical` 默认值标为 `true`，但源码中该属性默认值读取全局配置 `getConfig().steps.vertical`，而库默认配置里 `steps` 为空对象（未设置，取值 `undefined`）；Vue 3 对带 default 工厂的 Boolean 属性不做 `false` 兜底（仅无 default 且属性缺失时才置 `false`），故未显式传 `vertical` 时属性值为 `undefined`，组件按 `!vertical` 判定方向（`!undefined` 为 `true`），实际默认渲染横向布局；需要纵向时须显式传 `vertical`，以运行时行为为准。
