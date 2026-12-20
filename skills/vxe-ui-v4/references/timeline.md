---
name: vxe-timeline
description: 基于 vxe-pc-ui 的 Vue 3 编写时间线代码。当用户要求使用 vxe-timeline / vxe-timeline-item 创建时间线，配置式 options 列表、逆序排序（reverse）、垂直/横向布局（vertical）或尺寸大小时使用。不适用于步骤进度场景（使用 vxe-steps）。
---

# vxe-timeline 时间线（含 vxe-timeline-item）

命名约定与易混点：

- 时间线节点通过 `vxe-timeline-item` 子项声明（`title` 标题、`content` 内容），或通过 `options` 配置列表（`{ title, content }[]`）。
- `reverse` 开启逆序排序，官方示例通过开关切换。
- `vertical` 设置垂直布局，官方示例通过开关切换垂直或横向布局（默认为横向布局）。
- `size` 值域 `xlarge/large/default/medium/small/mini`；`option-props` 配置选项属性参数。
- 插槽：`title`、`content`（均携带 `item`）。

## 最小示例

```vue
<template>
  <div>
    <vxe-timeline>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
  </div>
</template>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-timeline size="xlarge">
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="large">
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="medium">
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="small">
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="mini">
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
  </div>
</template>

<script lang="ts" setup>
</script>
```

**横向布局**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-timeline size="xlarge" vertical>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="large" vertical>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline vertical>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="medium" vertical>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="small" vertical>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
    <vxe-timeline size="mini" vertical>
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
  </div>
</template>

<script lang="ts" setup>
</script>
```

### 2. 布局方式

**布局方式**：通过 `vertical` 设置垂直布局或横向布局

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="isVertical"></vxe-switch>

    <vxe-timeline :vertical="isVertical">
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isVertical = ref(true)
</script>
```

### 3. 逆序排序

**逆序排序**：通过 `reverse` 是否逆序排序

```vue
<template>
  <div>
    逆序排序：<vxe-switch v-model="isReverse"></vxe-switch>

    <vxe-timeline :reverse="isReverse">
      <vxe-timeline-item title="2024-01-01" content="项目立项，需求评审"></vxe-timeline-item>
      <vxe-timeline-item title="2024-02-15" content="完成第一版开发"></vxe-timeline-item>
      <vxe-timeline-item title="2024-03-20" content="测试通过，准备上线"></vxe-timeline-item>
    </vxe-timeline>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const isReverse = ref(true)
</script>
```

### 4. 配置式

**配置式**：通过 `options` 配置列表

```vue
<template>
  <div>
    <vxe-timeline :options="dataList"></vxe-timeline>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const dataList = ref([
  { title: '需求', content: '收集并确认需求' },
  { title: '设计', content: '完成交互与视觉' },
  { title: '开发', content: '编码与联调' },
  { title: '测试', content: '功能与回归测试' },
  { title: '上线', content: '发布正式版本' }
])
</script>
```

## API

### vxe-timeline Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| vertical | boolean | true |  |  | 是否垂直布局 |  |
| options | {title,content}[] |  |  |  | 配置列表 |  |
| option-props | any | { title, content } |  |  | 选项属性参数配置 |  |
| reverse | boolean | false |  |  | 是否逆序排序 |  |

### vxe-timeline Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | { item } |  |  | 自定义标题插槽模板 |
| content |  | { item } |  |  | 自定义内容插槽模板 |

### vxe-timeline-item Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| title | string \| number |  |  |  | 标题 |  |
| content | string \| number |  |  |  | 内容 |  |

## 已知差异

- API 表中 `vertical` 默认值标为 `true`，但源码中该属性默认值读取全局配置 `getConfig().timeline.vertical`，而库默认配置里 `timeline` 为空对象（未设置，取值 `undefined`）；Vue 3 对带 default 工厂的 Boolean 属性不做 `false` 兜底（仅无 default 且属性缺失时才置 `false`），故未显式传 `vertical` 时属性值为 `undefined`，组件按 `!vertical` 判定方向（`!undefined` 为 `true`），实际默认渲染横向布局；需要纵向时须显式传 `vertical`，以运行时行为为准。
