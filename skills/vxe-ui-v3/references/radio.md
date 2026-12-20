---
name: vxe-radio
description: 基于 vxe-pc-ui 3.x（Vue 2）编写单选框代码。当用户要求使用 vxe-radio / vxe-radio-group / vxe-radio-button 创建单选框、单选组、单选按钮，或调整 checked-value、strict、options、default-config 等属性时使用。多选场景使用 vxe-checkbox。
---

# vxe-radio 单选框（含 vxe-radio-group、vxe-radio-button）

命名约定与易混点：

- `vxe-radio` 的 `v-model` 绑定选中值（单值），子项用 `checked-value` 标识；`label` 已废弃，被 `checked-value` 替换。
- `vxe-radio-group` 的 `v-model` 同样绑定单值；组上可设 `size`、`status`、`disabled`、`readonly`、`vertical`、`strict`，被子项继承。
- `strict` 默认 `true`（严格模式，选中后不能取消）；设 `:strict="false"` 允许再次点击取消选中。
- 图标用 `vxe-icon-*` 前缀；`status` 值域 `primary/success/info/warning/error`。

## 最小示例

```vue
<template>
  <div>
    <vxe-radio v-model="val" checked-value="1">选项一</vxe-radio>
    <vxe-radio v-model="val" checked-value="2">选项二</vxe-radio>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: '1'
    }
  }
})
</script>
```

## 关键用法模式

### 1. 单选组

`vxe-radio-group` 包裹多个 `vxe-radio`，子项用 `checked-value` 标识，组的 `v-model` 为选中值；组上可设 `readonly`（只读）、`disabled`（禁用）、`vertical`（垂直布局）：

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1">
      <vxe-radio checked-value="1" content="HTML"></vxe-radio>
      <vxe-radio checked-value="2" content="CSS"></vxe-radio>
      <vxe-radio checked-value="3" content="Javascript"></vxe-radio>
    </vxe-radio-group>
    <vxe-radio-group v-model="val2" vertical>
      <vxe-radio checked-value="1" content="HTML"></vxe-radio>
      <vxe-radio checked-value="2" content="CSS"></vxe-radio>
    </vxe-radio-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: undefined,
      val2: undefined
    }
  }
})
</script>
```

### 2. 单选按钮 vxe-radio-button

`vxe-radio-button` 是按钮样式的单选框，放在 `vxe-radio-group` 内；可设 `icon`、`content`、`status`、`disabled`：

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br>
    <vxe-radio-group v-model="val2" status="primary">
      <vxe-radio-button checked-value="1" icon="vxe-icon-align-left"></vxe-radio-button>
      <vxe-radio-button checked-value="2" icon="vxe-icon-align-center"></vxe-radio-button>
      <vxe-radio-button checked-value="3" icon="vxe-icon-align-right"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '1',
      val2: '2'
    }
  }
})
</script>
```

### 3. 配置式选项

`vxe-radio-group` 通过 `options` 配置选项列表（`{ value, label, disabled }`），`option-props` 可自定义取值字段；`#option` 插槽自定义每项内容：

```vue
<template>
  <div>
    <vxe-radio-group v-model="val" :options="btnOptions"></vxe-radio-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    const btnOptions = [
      { value: '1', label: '按钮1' },
      { value: '2', label: '按钮2' },
      { value: '3', label: '按钮3' },
      { value: '4', label: '按钮4' }
    ]
    return {
      val: undefined,
      btnOptions
    }
  }
})
</script>
```

### 4. 严格模式（允许取消选中）

默认 `strict=true` 选中后不能取消；`:strict="false"` 后可以再次点击取消选中：

```vue
<template>
  <div>
    <vxe-radio-group v-model="val" :strict="false">
      <vxe-radio checked-value="1" content="支持取消1"></vxe-radio>
      <vxe-radio checked-value="2" content="支持取消2"></vxe-radio>
      <vxe-radio checked-value="3" content="支持取消3"></vxe-radio>
    </vxe-radio-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: undefined
    }
  }
})
</script>
```

### 5. 尺寸

`size` 值域 `xlarge/large/default/medium/small/mini`，组上设置被子项继承：

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" size="large">
      <vxe-radio checked-value="1" content="大型尺寸"></vxe-radio>
    </vxe-radio-group>
    <vxe-radio-group v-model="val2" size="small">
      <vxe-radio checked-value="1" content="小型尺寸"></vxe-radio>
    </vxe-radio-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '1',
      val2: '1'
    }
  }
})
</script>
```

### 6. 默认值

`default-config.selectMode`（`first/last`）提前设置默认值，只在绑定值为 `null` 或 `undefined` 且首次初始化时触发一次，并触发 `default-change` 事件：

```vue
<template>
  <div>
    <vxe-radio-group v-model="val" :options="btnOptions" :default-config="defaultConfig"></vxe-radio-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeRadioGroupPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const val1 = null

    const defaultConfig: VxeRadioGroupPropTypes.DefaultConfig = {
      selectMode: 'first'
    }

    const btnOptions = [
      { value: '1', label: '按钮1' },
      { value: '2', label: '按钮2' },
      { value: '3', label: '按钮3' }
    ]

    return {
      val1,
      btnOptions,
      defaultConfig
    }
  }
})
</script>
```

## API

### vxe-radio Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| checked-value | string \| number |  |  | 3.9.14 | 值 |
| label | string |  |  |  | 已废弃，被 checked-value 替换 |
| content | string |  |  |  | 内容（支持开启国际化） |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| disabled | boolean | false |  |  | 是否禁用 |
| strict | boolean | true |  |  | 严格模式，选中后不能取消 |
| name | string |  |  |  | 原生 name 属性 |

### vxe-radio Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

### vxe-radio Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, checkedValue, checkedLabel, $event } |  |  | 在值发生改变时触发该事件 |

### vxe-radio-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any[] |  |  |  | v-model 绑定值 |
| type | string |  | default,button |  | 按钮类型 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| vertical | boolean | false |  | 3.21.12 | 使用垂直布局 |
| status | string | 继承 radio-group.status | primary, success, info, warning, error | 3.15.13 | 状态颜色 |
| disabled | boolean | false |  |  | 是否禁用 |
| readonly | boolean | false |  |  | 是否只读 |
| strict | boolean | true |  |  | 严格模式，选中后不能取消 |
| options | { value, label, disabled }[] |  |  |  | 选项列表 |
| option-props | any | { value, label, disabled } |  |  | 选项属性参数配置 |
| default-config | VxeRadioGroupPropTypes.DefaultConfig |  |  | 3.10.41 | 默认值配置项（当值为 null 或 undefined 时且首次初始化时自动触发默认值行为） |
| default-config.selectMode | string |  | first,last |  | 默认选择模式，默认选中行为只会在初始化时触发一次 |

### vxe-radio-group Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option |  | { option, options } |  | 3.21.13 | 自定义每一项的内容模板 |

### vxe-radio-group Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, checkedValue, checkedLabel, $event } |  |  | 在值发生改变时触发该事件 |
| default-change |  | { value, $event } |  | 3.10.41 | 用于 default-config，当触发默认值改变时会触发该事件 |

### vxe-radio-button Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| checked-value | string \| number |  |  | 3.9.14 | 值 |
| label | string \| number |  |  |  | 已废弃，被 checked-value 替换 |
| content | string \| number |  |  |  | 显示内容 |
| disabled | boolean |  |  |  | 是否禁用 |
| strict | boolean | true |  |  | 严格模式，选中后不能取消 |

### vxe-radio-button Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, checkedValue, checkedLabel, $event } |  |  | 在值发生改变时触发该事件 |
