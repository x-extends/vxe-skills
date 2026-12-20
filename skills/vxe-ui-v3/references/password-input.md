---
name: vxe-password-input
description: 基于 vxe-pc-ui 3.x（Vue 2）密码输入框代码。当用户要求使用 vxe-password-input 输入密码（默认掩码显示、可切换显示）时使用，支持清除按钮（clearable）、控制按钮（controls）、禁用（disabled）、禁止编辑（editable）、只读（readonly）、浮动标签（float-content、float-align）、前后缀图标（prefix-icon、suffix-icon 及插槽）、工具提示（show-tooltip、tooltip-config）、宽度（width）等。不适用于普通文本输入（使用 vxe-input）。
---

# vxe-password-input 密码输入框

密码输入框用于输入密码，默认掩码显示内容，可通过控制按钮切换明文显示。

命名约定与易混点：

- 官方示例多配合 `vxe-form` / `vxe-form-item` 使用，与 `vxe-input` 组成登录类表单。
- `controls` 默认 `true` 显示控制按钮，设置为 `false` 隐藏控制按钮。
- `clearable` 在值不为空时右侧显示清除按钮。
- `disabled` 禁用；`editable` 设置为 `false` 时禁止输入但保持输入框样式；`readonly` 只读查看模式。
- `float-content` 设置上方浮动标签，`float-align` 设置浮动标签对齐方式（`left`、`center` 默认、`right`）。
- `prefix-icon`、`suffix-icon` 设置前后缀图标，类名用 `vxe-icon-*` 前缀；也可用 `#prefix`、`#suffix` 插槽自定义。
- `show-tooltip` 启用工具提示，`tooltip-config.contentMethod` 可重写提示内容。
- `width` 支持固定数值（如 `300`）与百分比（如 `80%`）；`size` 值域 `xlarge/large/default/medium/small/mini`。
- `toggle-visible` 事件在点击切换显示按钮时触发，回调参数含 `visible`。

## 最小示例

```vue
<template>
  <div>
    <vxe-password-input v-model="val1"></vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: ''
    }
  }
})
</script>
```

## 关键用法模式

### 1. 可清除

配合 `vxe-form` 使用，设置 `clearable` 后可清除：

```vue
<template>
  <div>
    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="userName" placeholder="用户名" clearable></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="val1" placeholder="可清除" clearable></vxe-password-input>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      userName: '',
      val1: ''
    }
  }
})
</script>
```

### 2. 控制按钮

默认显示控制按钮，设置 `:controls="false"` 可隐藏控制按钮：

```vue
<template>
  <div>
    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="userName" placeholder="用户名"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="val1" placeholder="隐藏控制按钮" :controls="false"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      userName: '',
      val1: ''
    }
  }
})
</script>
```

### 3. 禁用

通过 `disabled` 设置为禁用状态：

```vue
<template>
  <div>
    <vxe-switch v-model="isDisabled"></vxe-switch>
    <vxe-password-input v-model="val1" placeholder="禁用" :disabled="isDisabled"></vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 'abc123456',
      isDisabled: true
    }
  }
})
</script>
```

### 4. 编辑模式

通过 `editable` 设置为 `false` 禁止输入：

```vue
<template>
  <div>
    <vxe-switch v-model="isEdit"></vxe-switch>
    <vxe-password-input v-model="val1" placeholder="禁止输入" :editable="isEdit"></vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 'abc123456',
      isEdit: false
    }
  }
})
</script>
```

### 5. 浮动标签

通过 `float-content` 设置上方浮动标签：

```vue
<template>
  <div>
    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="userName" placeholder="用户名" float-content="手机号或邮箱" clearable></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="val1" placeholder="密码" float-content="6-12为字母或数字" clearable></vxe-password-input>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      userName: '',
      val1: ''
    }
  }
})
</script>
```

### 6. 浮动标签对齐方式

通过 `float-align` 设置浮动标签的对齐方式，可选 `left`、`center`、`right`：

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="左对齐" width="300" float-content="6-12为字母或数字" float-align="left"></vxe-password-input>
    <vxe-password-input v-model="val2" placeholder="居中对齐" width="300" float-content="6-12为字母或数字" float-align="center"></vxe-password-input>
    <vxe-password-input v-model="val3" placeholder="右对齐" width="300" float-content="6-12为字母或数字" float-align="right"></vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '',
      val3: ''
    }
  }
})
</script>
```

### 7. 图标

通过 `prefix-icon`、`suffix-icon` 显示前缀和后缀图标，图标类名用 `vxe-icon-*` 前缀：

```vue
<template>
  <div>
    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="userName" placeholder="用户名" prefix-icon="vxe-icon-user-fill"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="val1" placeholder="密码" prefix-icon="vxe-icon-lock-fill" suffix-icon="vxe-icon-question-circle-fill"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      userName: '',
      val1: ''
    }
  }
})
</script>
```

### 8. 只读模式

通过 `readonly` 设置查看模式：

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-password-input v-model="val1" :readonly="isReadonly"></vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 'abc123456',
      isReadonly: true
    }
  }
})
</script>
```

### 9. 显示 Tooltip 提示

通过 `show-tooltip` 启用工具提示；使用 `tooltip-config.contentMethod` 自定义提示内容：

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="实时显示工具提示" show-tooltip></vxe-password-input>
    <vxe-password-input v-model="val2" placeholder="实时显示工具提示" :tooltip-config="tooltipConfig" show-tooltip clearable></vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '',
      tooltipConfig: {
        contentMethod ({ value }) {
          return value ? `密码：${value}` : ''
        }
      }
    }
  }
})
</script>
```

### 10. 尺寸大小

通过 `size` 设置尺寸，官方示例配合 `vxe-form` 演示 `xlarge`、`large`、`default`（未设置时）、`medium`、`small`、`mini` 六种尺寸：

```vue
<template>
  <div>
    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="name1" size="xlarge" placeholder="用户名"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="pawd1" size="xlarge" placeholder="特大尺寸"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>

    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="name2" size="large" placeholder="用户名"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="pawd2" size="large" placeholder="大型尺寸"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>

    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="name3" placeholder="用户名"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="pawd3" placeholder="默认尺寸"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>

    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="name4" size="medium" placeholder="用户名"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="pawd4" size="medium" placeholder="中等尺寸"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>

    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="name5" size="small" placeholder="用户名"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="pawd5" size="small" placeholder="小型尺寸"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>

    <vxe-form>
      <vxe-form-item>
        <vxe-input v-model="name6" size="mini" placeholder="用户名"></vxe-input>
      </vxe-form-item>
      <vxe-form-item>
        <vxe-password-input v-model="pawd6" size="mini" placeholder="超小尺寸"></vxe-password-input>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      name1: 'test1',
      pawd1: 'abc123456',

      name2: 'test2',
      pawd2: 'abc123456',

      name3: 'test3',
      pawd3: 'abc123456',

      name4: 'test4',
      pawd4: 'abc123456',

      name5: 'test5',
      pawd5: 'abc123456',

      name6: 'test6',
      pawd6: 'abc123456'
    }
  }
})
</script>
```

### 11. 自定义前缀与后缀插槽

通过 `#prefix` 插槽自定义前缀内容，通过 `#suffix` 插槽自定义后缀内容：

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="自定义前缀插槽">
      <template #prefix>
        <vxe-icon name="lock-fill"></vxe-icon>
      </template>
    </vxe-password-input>
    <vxe-password-input v-model="val2" placeholder="自定义后缀插槽">
      <template #suffix>
        <vxe-icon name="question-circle-fill"></vxe-icon>
      </template>
    </vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: ''
    }
  }
})
</script>
```

### 12. 宽度

通过 `width` 设置宽度，支持固定数值与百分比：

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="固定宽度 300px" width="300"></vxe-password-input>
    <vxe-password-input v-model="val2" placeholder="百分比宽度 80%" width="80%"></vxe-password-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: ''
    }
  }
})
</script>
```

## API

### vxe-password-input Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| width | string \| number |  |  | 3.18.4 | 宽度 |
| clearable | boolean | 默认 false，继承 setConfig.passwordInput.clearable |  |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string | 请输入 |  |  | 当值为空时，显示的占位符 |
| float-content | string |  |  | 3.17.23 | 在上方显示浮动标签 |
| float-align | string | center | left,right,center | 3.17.26 | 对齐方式 |
| readonly | boolean | false |  |  | 是否只读 |
| editable | boolean | true |  | 3.17.2 | 是否允许编辑，该模式下会保持输入框样式 |
| disabled | boolean | false |  |  | 是否禁用 |
| controls | boolean | true |  | 3.0.15 | 是否显示控制按钮 |
| show-tooltip | boolean | false |  | 3.17.25 | 是否在输入时显示工具提示 |
| tooltip-config | VxePasswordInputPropTypes.TooltipConfig |  |  | 3.17.25 | tooltip 配置项 |
| tooltip-config.theme | string | dark | dark, light |  |  |
| tooltip-config.contentMethod | (params: { type, value, label, inputValue }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |
| tooltip-config.enterable | boolean | true |  |  |  |
| tooltip-config.isArrow | boolean | true |  |  |  |
| tooltip-config.useHtml | boolean | false |  |  |  |
| tooltip-config.enterDelay | number | 0 |  |  |  |
| tooltip-config.leaveDelay | number | 300 |  |  |  |
| prefix-icon | string |  |  |  | 前缀图标 |
| suffix-icon | string |  |  |  | 后缀图标 |

### vxe-password-input Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 前缀图标模板 |
| suffix |  | {} |  |  | 后缀图标模板 |

### vxe-password-input Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| input |  | { value, $event } |  |  | 在输入时触发该事件 |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| lazy-change |  | { value, $event } |  |  | 与 change 的区别是不会实时触发,与原生输入框事件行为一致 |
| click |  | { value, $event } |  |  | 在单击时触发该事件 |
| focus |  | { value, $event } |  |  | 在聚焦时触发该方法 |
| blur |  | { value, $event } |  |  | 在失焦时触发该方法 |
| clear |  | { value, $event } |  |  | 在点击清除按钮时触发该事件 |
| toggle-visible |  | { visible, $event } |  |  | 在点击切换显示按钮时触发该事件 |
| prefix-click |  | { value, $event } |  |  | 在点击前缀图标时触发该事件 |
| suffix-click |  | { value, $event } |  |  | 在点击后缀图标时触发该事件 |

## 已知差异

- 官方示例使用 `size` 属性设置尺寸（`xlarge/large/default/medium/small/mini`），API Props 表未列出该属性，以示例为准。
