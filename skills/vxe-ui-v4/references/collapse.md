---
name: vxe-collapse
description: 基于 vxe-pc-ui 的 Vue 3 编写折叠面板代码。当用户要求使用 vxe-collapse / vxe-collapse-pane 创建折叠面板，设置面板标题（title）与唯一 name、图标（icon）、预加载（preload）、展开项双向绑定（v-model）、边框（border）与边距（padding）、配置式 options 或自定义标题/内容模板时使用。不适用于树形导航等其他折叠展示场景。
---

# vxe-collapse 折叠面板（含 vxe-collapse-pane）

命名约定与易混点：

- 每个面板是 `vxe-collapse-pane`，`title` 设置标题、`name` 为唯一标识，内容写在默认插槽中。
- `v-model` 绑定当前展开面板的 name 数组（string[]），展开/收起会同步更新绑定值。
- 展开收起面板时触发 `change` 事件（携带 `name`、`value`、`$event`）和 `toggle-expand` 事件（携带 `expanded`、`name`、`$event`）。
- `padding`（默认 `true`）控制边距显示，`border`（默认 `false`）控制边框显示；`size` 值域 `xlarge/large/default/medium/small/mini`。
- 配置式使用 `options`（类型 `VxeCollapsePropTypes.Options`），列表项支持 `title`、`name`、`icon`、`titleWidth`、`titleAlign`、`preload`、`permissionCode`。
- 官方示例还使用 `expand-config` 属性配置面板展开行为（如 `showIcon: false` 不显示图标），以及 `vxe-collapse-pane` 的 `preload` 属性预加载内容。

## 最小示例

```vue
<template>
  <div>
    <vxe-collapse>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**基础**：演示 `collapse` 的基础用法

```vue
<template>
  <div>
    <vxe-collapse>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          这是一段内容内容2这是一段内容内容2
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3">
        <template #default>
          这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">
        <template #default>
          这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">
        <template #default>
          这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

**不显示图标**：通过 `expand-config`.`showIcon` 控制是否显示图标，示例中设置为 false 不显示图标

```vue
<template>
  <div>
    <vxe-collapse :expand-config="expandConfig">
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          这是一段内容内容2这是一段内容内容2
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3">
        <template #default>
          这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">
        <template #default>
          这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">
        <template #default>
          这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeCollapsePropTypes } from 'vxe-pc-ui'

const expandConfig = reactive<VxeCollapsePropTypes.ExpandConfig>({
  showIcon: false
})
</script>
```

### 2. 绑定值

**绑定值**：通过 v-model 绑定当前展开的面板，展开或收起时同步更新绑定值

```vue
<template>
  <div>
    <div>{{ vals }}</div>
    <vxe-collapse v-model="vals" padding>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          这是一段内容内容2这是一段内容内容2
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3">
        <template #default>
          这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">
        <template #default>
          这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">
        <template #default>
          这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const vals = ref([])
</script>
```

### 3. 边距

**边距**：通过 `padding` 关闭边距

```vue
<template>
  <div>
    <vxe-collapse :padding="false">
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          这是一段内容内容2这是一段内容内容2
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3">
        <template #default>
          这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">
        <template #default>
          这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">
        <template #default>
          这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

### 4. 边框

**边框**：通过 `border` 显示边框

```vue
<template>
  <div>
    <vxe-collapse padding border>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          这是一段内容内容2这是一段内容内容2
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3">
        <template #default>
          这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">
        <template #default>
          这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">
        <template #default>
          这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

### 5. 图标

**图标**：通过 `icon` 设置面板图标

```vue
<template>
  <div>
    <vxe-collapse padding>
      <vxe-collapse-pane title="标题1" name="1" icon="vxe-icon-home">内容1</vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">内容2</vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3" icon="vxe-icon-setting">内容3</vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">内容4</vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">内容5</vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

### 6. 预加载

**预加载**：通过 `preload` 设置为预加载，内容将会被立刻加载而不是等展开时再加载，对于需要提前加载的场景非常有用

```vue
<template>
  <div>
    <vxe-collapse>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          {{ myCollapse1 }}这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1这是一段内容内容1
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          {{ myCollapse2 }}这是一段内容内容2这是一段内容内容2
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3（预加载）" name="3" preload>
        <template #default>
          {{ myCollapse3 }}这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3这是一段内容内容3
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">
        <template #default>
          {{ myCollapse4 }}这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4这是一段内容内容4
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">
        <template #default>
          {{ myCollapse5 }}这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5这是一段内容内容5
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>

<script lang="ts" setup>
import { computed } from 'vue'

const myCollapse1 = computed(() => {
  console.log('加载面板1')
  return '加载面板1'
})

const myCollapse2 = computed(() => {
  console.log('加载面板2')
  return '加载面板2'
})

const myCollapse3 = computed(() => {
  console.log('加载面板3')
  return '加载面板3'
})

const myCollapse4 = computed(() => {
  console.log('加载面板4')
  return '加载面板4'
})

const myCollapse5 = computed(() => {
  console.log('加载面板5')
  return '加载面板5'
})
</script>
```

### 7. 配置式

**配置式**：通过 `options` 设置选项配置

```vue
<template>
  <div>
    <vxe-collapse :options="itemList" padding border>
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
        <div>内容2</div>
      </template>

      <template #default3>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
        <div>内容3</div>
      </template>
    </vxe-collapse>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeCollapsePropTypes } from 'vxe-pc-ui'

const itemList = ref<VxeCollapsePropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])
</script>
```

### 8. 自定义标题模板

**自定义标题模板**：通过自定义插槽实现标题模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-collapse padding border>
      <vxe-collapse-pane name="1">
        <template #title>
          <div style="color:red">标题1</div>
        </template>

        <template #default>
          <div>内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane name="2">
        <template #title>
          <div>标题2</div>
        </template>

        <template #default>
          <div>内容2</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane name="3">
        <template #title>
          <div style="color:blue">标题3</div>
        </template>

        <template #default>
          <div>内容3</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane name="4">
        <template #title>
          <div>标题4</div>
        </template>

        <template #default>
          <div>内容4</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane name="5">
        <template #title>
          <div>标题5</div>
        </template>

        <template #default>
          <div>内容5</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

### 9. 自定义内容模板

**自定义内容模板**：通过自定义插槽实现内容模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-collapse padding border>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          <div style="color:red">内容2</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3">
        <template #default>
          <div>内容3</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题4" name="4">
        <template #default>
          <div style="color:blue">内容4</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题5" name="5">
        <template #default>
          <div>内容5</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

## API

### vxe-collapse Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string[] |  |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| padding | boolean | true |  |  | 显示边距 |  |
| border | boolean | false |  | 4.15.5 | 显示边框 |  |
| options | VxeCollapsePropTypes.Options |  |  |  | 列表配置 |  |
| options.title | string |  |  |  | 标题 |  |
| options.name | string |  |  |  | 唯一 Name |  |
| options.icon | string |  |  |  | 图标 |  |
| options.titleWidth | string |  |  |  | 标题宽度 |  |
| options.titleAlign | string |  |  |  | 对齐方式 |  |
| options.preload | boolean | false |  | 4.0.90 | 是否预加载 |  |
| options.disabled | boolean | false |  | 4.22.0 |  |  |
| options.permissionCode | string |  |  | 4.0.40 | 权限码 |  |

### vxe-collapse Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change | { name, value, $event } |  |  | 4.4.19 | 在展开关闭面板时会触发该事件 |
| toggle-expand |  | { expanded, name, $event } |  | 4.5.5 | 模板被展开或折叠时会触发该事件 |

### vxe-collapse-pane Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| title | string |  |  |  | 标题 |  |
| name | string |  |  |  | 唯一 Name |  |
| icon | string |  |  |  | 图标 |  |
| permission-code | string |  |  |  | 权限码 |  |

## 已知差异

- 官方示例使用 `expand-config` 属性配置面板展开行为（如 `:expand-config="expandConfig"` 设置 `showIcon: false` 不显示图标），API 表未列出该属性；库类型 `VxeCollapsePropTypes.ExpandConfig` 存在，以示例为准。
- 官方示例使用 `vxe-collapse-pane` 的 `preload` 属性预加载内容，API 表仅在 `options.preload` 列出预加载，未列出面板组件的 `preload` 属性；库类型中存在 `preload?: boolean`，以示例为准。
- 官方配置式示例在 `options` 列表项中使用 `slots: { default: 'defaultN' }` 关联面板上的 `#defaultN` 具名插槽模板，API 表的 options 字段未列出 `slots` 字段，以示例为准。
- 官方示例通过 `vxe-collapse-pane` 的 `#title` 具名插槽自定义标题内容，API 表无 Slots 章节、未列出该插槽，以示例为准。
