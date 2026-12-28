---
name: vxe-password-input
description: 基于 vxe-pc-ui 的 Vue 3 密码输入框代码。当用户要求使用 vxe-password-input 输入密码（默认掩码显示、可切换显示）时使用，支持清除按钮（clearable）、控制按钮（controls）、禁用（disabled）、禁止编辑（editable）、只读（readonly）、浮动标签（float-content、float-align）、前后缀图标（prefix-icon、suffix-icon 及插槽）、工具提示（show-tooltip、tooltip-config）、宽度（width）等。不适用于普通文本输入（使用 vxe-input）。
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

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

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

<script lang="ts" setup>
import { ref } from 'vue'

const name1 = ref('test1')
const pawd1 = ref('abc123456')

const name2 = ref('test2')
const pawd2 = ref('abc123456')

const name3 = ref('test3')
const pawd3 = ref('abc123456')

const name4 = ref('test4')
const pawd4 = ref('abc123456')

const name5 = ref('test5')
const pawd5 = ref('abc123456')

const name6 = ref('test6')
const pawd6 = ref('abc123456')
</script>
```

### 2. 可清除

**可清除**：通过 `clearable` 开启可清除状态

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

<script lang="ts" setup>
import { ref } from 'vue'

const userName = ref('')
const val1 = ref('')
</script>
```

### 3. 只读模式

**只读模式**：通过 `readonly` 设置查看模式

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-password-input v-model="val1" :readonly="isReadonly"></vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('abc123456')
const isReadonly = ref(true)
</script>
```

### 4. 不可编辑

**编辑模式**：通过 `editable` 设置禁止输入

```vue
<template>
  <div>
    <vxe-switch v-model="isEdit"></vxe-switch>
    <vxe-password-input v-model="val1" placeholder="禁止输入" :editable="isEdit"></vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('abc123456')
const isEdit = ref(false)
</script>
```

### 5. 禁用

**禁用**：通过 `disabled` 设置为禁用状态

```vue
<template>
  <div>
    <vxe-switch v-model="isDisabled"></vxe-switch>
    <vxe-password-input v-model="val1" placeholder="禁用" :disabled="isDisabled"></vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('abc123456')
const isDisabled = ref(true)
</script>
```

### 6. 宽度

**宽度**：通过 `width` 设置宽度

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="固定宽度 300px" width="300"></vxe-password-input>
    <vxe-password-input v-model="val2" placeholder="百分比宽度 80%" width="80%"></vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
</script>
```

### 7. 图标

**图标**：可以通过 `prefix-icon`, `suffix-icon` 来显示前缀和后缀图标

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

<script lang="ts" setup>
import { ref } from 'vue'

const userName = ref('')
const val1 = ref('')
</script>
```

### 8. 浮动文字

**浮动标签**：通过 `float-content` 设置上方浮动标签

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

<script lang="ts" setup>
import { ref } from 'vue'

const userName = ref('')
const val1 = ref('')
</script>
```

### 9. 对齐方式

**对齐方式**：通过 `float-align` 设置浮动标签的对齐方式，可选 left、center、right

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="左对齐" width="300" float-content="6-12为字母或数字" float-align="left"></vxe-password-input>
    <vxe-password-input v-model="val2" placeholder="居中对齐" width="300" float-content="6-12为字母或数字" float-align="center"></vxe-password-input>
    <vxe-password-input v-model="val3" placeholder="右对齐" width="300" float-content="6-12为字母或数字" float-align="right"></vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref('')
</script>
```

### 10. 控制按钮

**控制按钮**：默认显示控制按钮，可以通过 `controls` 来隐藏控制按钮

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

<script lang="ts" setup>
import { ref } from 'vue'

const userName = ref('')
const val1 = ref('')
</script>
```

### 11. 自定义模板

**自定义前缀插槽**：通过 prefix 插槽自定义前缀内容

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="自定义前缀插槽">
      <template #prefix>
        <vxe-icon name="lock-fill"></vxe-icon>
      </template>
    </vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**自定义后缀插槽**：通过 suffix 插槽自定义后缀内容

```vue
<template>
  <div>
    <vxe-password-input v-model="val1" placeholder="自定义后缀插槽">
      <template #suffix>
        <vxe-icon name="question-circle-fill"></vxe-icon>
      </template>
    </vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 12. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-password-input v-model="pawd1" placeholder="请输入密码" permission-code="HomePage" title="有权限"></vxe-password-input>
    <vxe-password-input v-model="pawd2" placeholder="请输入密码" permission-code="AddUserBtn1" title="权限被禁用"></vxe-password-input>
    <vxe-password-input v-model="pawd3" placeholder="请输入密码" permission-code="UserDownloadPage" title="无权限显示"></vxe-password-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const pawd1 = ref('abc123456')
const pawd2 = ref('abc123456')
const pawd3 = ref('abc123456')
</script>
```

## API

### vxe-password-input Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |  |
| width | string \| number |  |  | 4.18.4 | 宽度 |  |
| clearable | boolean | 默认 false，继承 setConfig.passwordInput.clearable |  |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string | 请输入 |  |  | 当值为空时，显示的占位符 |  |
| float-content | string |  |  | 4.17.23 | 在上方显示浮动标签 |  |
| float-align | string | center | left,right,center | 4.17.26 | 对齐方式 |  |
| readonly | boolean | false |  | 4.0.50 | 是否只读 |  |
| editable | boolean | true |  | 4.17.2 | 是否允许编辑，该模式下会保持输入框样式 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| controls | boolean | true |  | 4.1.29 | 是否显示控制按钮 |  |
| show-tooltip | boolean | false |  | 4.17.25 | 是否在输入时显示工具提示 |  |
| tooltip-config | VxePasswordInputPropTypes.TooltipConfig |  |  | 4.17.25 | tooltip 配置项 |  |
| tooltip-config.theme | string | dark | dark, light |  |  |  |
| tooltip-config.contentMethod | (params: { type, value, label, inputValue }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |  |
| tooltip-config.enterable | boolean | true |  |  |  |  |
| tooltip-config.isArrow | boolean | true |  |  |  |  |
| tooltip-config.useHtml | boolean | false |  |  |  |  |
| tooltip-config.enterDelay | number | 0 |  |  |  |  |
| tooltip-config.leaveDelay | number | 300 |  |  |  |  |
| prefix-icon | string |  |  |  | 前缀图标 |  |
| suffix-icon | string |  |  |  | 后缀图标 |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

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
| lazy-change |  | { value, $event } |  |  | 与 change 的区别是不会实时触发，与原生输入框事件行为一致 |
| click |  | { value, $event } |  |  | 在单击时触发该事件 |
| focus |  | { value, $event } |  |  | 在聚焦时触发该事件 |
| blur |  | { value, $event } |  |  | 在失焦时触发该事件 |
| clear |  | { value, $event } |  |  | 在点击清除按钮时触发该事件 |
| toggle-visible |  | { visible, $event } |  |  | 在点击切换显示按钮时触发该事件 |
| prefix-click |  | { value, $event } |  |  | 在点击前缀图标时触发该事件 |
| suffix-click |  | { value, $event } |  |  | 在点击后缀图标时触发该事件 |

## 已知差异

- 官方示例使用 `size` 属性设置尺寸（`xlarge/large/default/medium/small/mini`），API Props 表未列出该属性，以示例为准。
- 官方示例 showTip Demo2 的 `tooltip-config` 类型标注为 `VxeNumberInputPropTypes.TooltipConfig`（官方文档仓库源码即如此），API 表将 `tooltip-config` 类型列为 `VxePasswordInputPropTypes.TooltipConfig`，以示例为准。
