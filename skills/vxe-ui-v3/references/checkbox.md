---
name: vxe-checkbox
description: 基于 vxe-pc-ui 3.x（Vue 2）编写复选框代码。当用户要求使用 vxe-checkbox / vxe-checkbox-group / vxe-checkbox-button 创建复选框、复选组、复选按钮，或调整 checked-value、indeterminate、max、options、default-config 等属性时使用。单选场景使用 vxe-radio。
---

# vxe-checkbox 复选框（含 vxe-checkbox-group、vxe-checkbox-button）

命名约定与易混点：

- 单个 `vxe-checkbox` 的 `v-model` 绑定选中状态（默认 `checked-value=true`、`unchecked-value=false`，可自定义值）；放在 `vxe-checkbox-group` 中时 `v-model` 绑定选中值数组，子项通过 `checked-value` 标识。
- `label` 属性只对 `checkbox-group` 有效（作为选项值），单个复选框用 `checked-value`/`unchecked-value`。
- `vxe-checkbox-group` 上设置的 `size`、`status`、`disabled`、`readonly`、`vertical` 被子项继承。
- 图标用 `vxe-icon-*` 前缀；`status` 值域 `primary/success/info/warning/error`。

## 最小示例

```vue
<template>
  <div>
    <vxe-checkbox v-model="val" content="同意协议"></vxe-checkbox>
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

### 1. 复选组

`vxe-checkbox-group` 包裹多个 `vxe-checkbox`，子项用 `checked-value` 标识，组的 `v-model` 为选中值数组；组上可设 `readonly`（只读）、`disabled`（禁用）：

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup">
      <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
      <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
      <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
    </vxe-checkbox-group>
    <vxe-checkbox-group v-model="valReadonly" readonly>
      <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
      <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
    </vxe-checkbox-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      valGroup: [],
      valReadonly: ['1', '3']
    }
  }
})
</script>
```

### 2. 自定义选中值与半选状态

`checked-value`、`unchecked-value` 自定义选中/未选中的值（支持字符串、数字、布尔）；`indeterminate` 设置半选状态；`disabled` 禁用：

```vue
<template>
  <div>
    <vxe-checkbox v-model="val1" content="复选框1" unchecked-value="0"></vxe-checkbox>
    <vxe-checkbox v-model="val2" content="复选框2" checked-value="Y" unchecked-value="N"></vxe-checkbox>
    <vxe-checkbox v-model="val3" content="半选" indeterminate></vxe-checkbox>
    <vxe-checkbox v-model="val4" content="禁用" disabled></vxe-checkbox>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 0,
      val2: 'N',
      val3: false,
      val4: false
    }
  }
})
</script>
```

### 3. 复选按钮 vxe-checkbox-button

`vxe-checkbox-button` 是按钮样式的复选框，放在 `vxe-checkbox-group` 内；可设 `icon`、`content`、`status`、`disabled`，组上可设 `size`、`vertical`：

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val1">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br>
    <vxe-checkbox-group v-model="val2" status="primary">
      <vxe-checkbox-button checked-value="1" icon="vxe-icon-file-ppt" content="PPT"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" icon="vxe-icon-file-word" content="Word"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br>
    <vxe-checkbox-group v-model="val3" vertical>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
    </vxe-checkbox-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: [],
      val2: ['2'],
      val3: []
    }
  }
})
</script>
```

### 4. 配置式选项

`vxe-checkbox-group` 通过 `options` 配置选项列表（`{ value, label, disabled }`），`option-props` 可自定义取值字段；`#option` 插槽自定义每项内容：

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup" :options="btnOptions"></vxe-checkbox-group>
    <vxe-checkbox-group v-model="valSlot" :options="btnOptions">
      <template #option="{ option }">
        <span style="color: red;">{{ option.label }}</span>
      </template>
    </vxe-checkbox-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      valGroup: [],
      valSlot: [],
      btnOptions: [
        { value: '1', label: '按钮1' },
        { value: '2', label: '按钮2' },
        { value: '3', label: '按钮3' },
        { value: '4', label: '按钮4' }
      ]
    }
  }
})
</script>
```

### 5. 尺寸与垂直布局

`size` 值域 `xlarge/large/default/medium/small/mini`；组的 `vertical` 使用垂直布局：

```vue
<template>
  <div>
    <vxe-checkbox v-model="val1" size="xlarge">特大尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val2">默认尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val3" size="small">小型尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val4" size="mini">超小尺寸</vxe-checkbox>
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
      val4: false
    }
  }
})
</script>
```

### 6. 限制最大选择数量

组的 `max` 限制最大可选数量，默认无限制：

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup" :max="2">
      <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
      <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
      <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
    </vxe-checkbox-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      valGroup: []
    }
  }
})
</script>
```

### 7. 默认值

`default-config.selectMode`（`all/first/last`）提前设置默认值，只在绑定值为 `null` 或 `undefined` 且首次初始化时触发一次，并触发 `default-change` 事件：

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val" :options="btnOptions" :default-config="defaultConfig"></vxe-checkbox-group>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeCheckboxGroupPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val: null as string[] | null,
      defaultConfig: {
        selectMode: 'first'
      } as VxeCheckboxGroupPropTypes.DefaultConfig,
      btnOptions: [
        { value: '1', label: '按钮1' },
        { value: '2', label: '按钮2' },
        { value: '3', label: '按钮3' }
      ]
    }
  }
})
</script>
```

## API

### vxe-checkbox Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string \| number \| boolean |  |  |  | v-model 绑定值 |
| label | string |  |  |  | 只对 checkbox-group 有效，值 |
| content | string |  |  |  | 内容（支持开启国际化） |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| disabled | boolean | false |  |  | 是否禁用 |
| title | string |  |  |  | 标题 |
| indeterminate | boolean | false |  |  | 是否不确定状态 |
| checked-value | string \| number \| boolean | true |  |  | 选中时的值 |
| unchecked-value | string \| number \| boolean | false |  |  | 未选中时的值 |

### vxe-checkbox Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

### vxe-checkbox Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { checked, value, $event } |  |  | 在值发生改变时触发该事件 |

### vxe-checkbox-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any[] |  |  |  | v-model 绑定值 |
| type | string |  | default,button | 3.16.9 | 渲染类型 |
| max | string, number |  |  |  | 限制最大可选数量，默认无限制 |
| vertical | boolean | false |  | 3.21.12 | 使用垂直布局 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| status | string | 继承 checkbox-group.status | primary, success, info, warning, error | 3.15.13 | 状态颜色 |
| disabled | boolean | false |  |  | 是否禁用 |
| readonly | boolean | false |  |  | 是否只读 |
| options | { value, label, disabled }[] |  |  |  | 选项列表 |
| option-props | any | { value, label, disabled } |  |  | 选项属性参数配置 |
| default-config | VxeCheckboxGroupPropTypes.DefaultConfig |  |  | 3.10.41 | 默认值配置项（当值为 null 或 undefined 时且首次初始化时自动触发默认值行为） |
| default-config.selectMode | string |  | all,first,last |  | 默认选择模式，默认选中行为只会在初始化时触发一次 |

### vxe-checkbox-group Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option |  | { option, options } |  | 3.21.13 | 自定义每一项的内容模板 |

### vxe-checkbox-group Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { checked, value, $event } |  |  | 在值发生改变时触发该事件 |
| default-change |  | { value, $event } |  | 3.10.41 | 用于 default-config，当触发默认值改变时会触发该事件 |

### vxe-checkbox-button Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| label | string \| number |  |  |  | 绑定值 |
| checked-value | string \| number |  |  | 3.15.0 | 选中时的值 |
| unchecked-value | string \| number |  |  | 3.15.0 | 未选中时的值 |
| content | string \| number |  |  |  | 显示内容 |
| disabled | boolean |  |  |  | 是否禁用 |

### vxe-checkbox-button Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
