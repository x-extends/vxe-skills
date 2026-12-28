---
name: vxe-input
description: 基于 vxe-pc-ui 的 Vue 3 编写输入框代码。当用户要求使用 vxe-input 创建文本输入框、搜索框、带前后缀图标/字数统计/浮动标签/清除按钮的输入框，或调整 type、size、width、clearable、editable、readonly 等属性时使用。密码输入用 vxe-password-input，多行文本用 vxe-textarea，数字输入用 vxe-number-input。
---

# vxe-input 输入框

命名约定与易混点：

- `disabled`、`editable=false`、`readonly` 三种状态语义不同：`disabled` 为禁用样式；`editable=false` 保持输入框样式但不可输入；`readonly` 是只读查看模式，渲染成文本。旧版本用 `readonly` 表示不可编辑的场景，建议改用 `editable`，或通过 `setConfig({ inputReadonly: 'obsolete' })` 兼容。
- `showWordCount`、`countMethod` 在 API 表中为 camelCase，模板中写 kebab-case（`show-word-count`、`count-method`）有效。
- `type` 值域 `text`（默认）、`search`；`size` 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div>
    <vxe-input v-model="val" placeholder="请输入内容"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val = ref('')
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="特大尺寸" size="xlarge"></vxe-input>
    <vxe-input v-model="val2" placeholder="大型尺寸" size="large"></vxe-input>
    <vxe-input v-model="val3" placeholder="默认尺寸"></vxe-input>
    <vxe-input v-model="val4" placeholder="中等尺寸" size="medium"></vxe-input>
    <vxe-input v-model="val5" placeholder="小型尺寸" size="small"></vxe-input>
    <vxe-input v-model="val6" placeholder="超小尺寸" size="mini"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref('')
const val4 = ref('')
const val5 = ref('')
const val6 = ref('')
</script>
```

### 2. 类型

**类型**：文本类型，设置 type=text

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="自定义提示语"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**搜索类型**：搜索类型，设置 type=search

```vue
<template>
  <div>
    <vxe-input v-model="val1" type="search" placeholder="搜索类型"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 3. 查看模式

**只读查看模式**：通过 `readonly` 设置为只读查看模式，该模式下会渲染成文本

**兼容性提示**：对于历史旧版本如果使用 `readonly` 来设置为不可编辑模式时，建议使用新参数 `editable` 替换，也可以通过全局参数 setConfig({ inputReadonly: 'obsolete' }) 来兼容已废弃的旧版本代码

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-input v-model="val1" :readonly="isReadonly"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('内容111')
const isReadonly = ref(true)
</script>
```

### 4. 不可编辑

**不可编辑模式**：通过 `editable`=false 设置为不可编辑，该模式下会保持输入框当不可输入

```vue
<template>
  <div>
    <vxe-switch v-model="isEditable"></vxe-switch>
    <vxe-input v-model="val1" :editable="isEditable"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('内容111')
const isEditable = ref(false)
</script>
```

### 5. 禁用

**只读查看模式**：通过 `disabled` 设置为禁用状态，该模式下会保持输入框并显示禁用状态

```vue
<template>
  <div>
    <vxe-switch v-model="isDisabled"></vxe-switch>
    <vxe-input v-model="val1" placeholder="禁用" :disabled="isDisabled"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const isDisabled = ref(true)
</script>
```

### 6. 可清除

**可清除**：通过 `clearable` 设置为当有值时，是否在右侧显示清除按钮

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="可清除" clearable></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 7. 宽度

**宽度**：通过 `width` 设置宽度

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="固定宽度 300px" width="300"></vxe-input>
    <vxe-input v-model="val2" placeholder="百分比宽度 80%" width="80%"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
</script>
```

### 8. 自动去掉左右空格

**自动去掉左右空格**：通过 `trim` 启用输入文本后自动去掉左右空格

```vue
<template>
  <div>
    <vxe-switch v-model="isTrim"></vxe-switch>
    <vxe-input v-model="val1" placeholder="去掉左右空格" :trim="isTrim"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const isTrim = ref(true)
</script>
```

### 9. 显示浮动标签

**浮动标签**：通过 `float-content` 设置上方浮动标签

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="显示浮动标签" float-content="万" clearable></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

### 10. 显示字数统计

**显示字数统计**：演示 `input` 的显示字数统计

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="显示字数统计" show-word-count clearable></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
</script>
```

**自定义字数计算逻辑**：通过自定义插槽实现字数计算逻辑，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="显示字数统计" :count-method="countMethod" show-word-count clearable></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeInputPropTypes } from 'vxe-pc-ui'

const val1 = ref('')

const countMethod: VxeInputPropTypes.CountMethod = ({ value }) => {
  return value.length * 2
}
</script>
```

### 11. 前缀

**自定义前缀图标**：通过 `prefix-icon` 或 `prefix-config`.`icon` 自定义前缀图标

```vue
<template>
  <div>
    <vxe-input v-model="val1" prefix-icon="vxe-icon-user-fill" placeholder="自定义前缀图标"></vxe-input>
    <vxe-input v-model="val2" :prefix-config="prefixConfig" placeholder="自定义前缀图标"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeInputPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const val2 = ref('')
const prefixConfig = reactive<VxeInputPropTypes.PrefixConfig>({
  icon: 'vxe-icon-user-fill'
})
</script>
```

**自定义前缀文本**：通过 `prefix-config`.`content` 自定义前缀文本

```vue
<template>
  <div>
    <vxe-input v-model="val1" :prefix-config="prefixConfig" placeholder="自定义前缀文本"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeInputPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const prefixConfig = reactive<VxeInputPropTypes.PrefixConfig>({
  content: '￥'
})
</script>
```

### 12. 后缀

**自定义后缀图标**：通过 `suffix-icon` 或 `suffix-config`.`icon` 自定义后缀图标

```vue
<template>
  <div>
    <vxe-input v-model="val1" suffix-icon="vxe-icon-warning-circle-fill" placeholder="自定义后缀图标"></vxe-input>
    <vxe-input v-model="val2" :suffix-config="suffixConfig" placeholder="自定义后缀图标"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeInputPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const val2 = ref('')
const suffixConfig = reactive<VxeInputPropTypes.SuffixConfig>({
  icon: 'vxe-icon-warning-circle-fill'
})
</script>
```

**自定义后缀文本**：通过 `suffix-config`.`content` 自定义后缀文本

```vue
<template>
  <div>
    <vxe-input v-model="val1" :suffix-config="suffixConfig" placeholder="自定义后缀文本"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeInputPropTypes } from 'vxe-pc-ui'

const val1 = ref('')
const suffixConfig = reactive<VxeInputPropTypes.SuffixConfig>({
  content: 'KG'
})
</script>
```

### 13. 自定义插槽模板

#### 前缀插槽模板

**自定义前缀插槽模板**：通过自定义插槽实现前缀内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="val1">
        <template #prefix>
          <span>Http://</span>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val2">
        <template #prefix>
          <vxe-switch v-model="val3"></vxe-switch>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val4">
        <template #prefix>
          <vxe-button statys="primary">搜索</vxe-button>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val5">
        <template #prefix>
          <vxe-icon name="add-user"></vxe-icon>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val6">
        <template #prefix>
          <span>￥</span>
        </template>
      </vxe-input>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref(false)
const val4 = ref('')
const val5 = ref('')
const val6 = ref('')
</script>
```

#### 后缀插槽模板

**自定义后缀插槽模板**：通过自定义插槽实现后缀内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div>
      <vxe-input v-model="val1">
        <template #suffix>
          <span>Http://</span>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val2">
        <template #suffix>
          <vxe-switch v-model="val3"></vxe-switch>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val4">
        <template #suffix>
          <vxe-button statys="primary">搜索</vxe-button>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val5">
        <template #suffix>
          <vxe-icon name="add-user"></vxe-icon>
        </template>
      </vxe-input>
    </div>

    <div>
      <vxe-input v-model="val6">
        <template #suffix>
          <span>KG</span>
        </template>
      </vxe-input>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref(false)
const val4 = ref('')
const val5 = ref('')
const val6 = ref('')
</script>
```

### 14. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-input v-model="val1" placeholder="请输入内容" permission-code="HomePage" title="有权限"></vxe-input>
    <vxe-input v-model="val2" placeholder="请输入内容" permission-code="AddUserBtn1" title="权限被禁用"></vxe-input>
    <vxe-input v-model="val3" placeholder="请输入内容" permission-code="UserDownloadPage" title="无权限显示"></vxe-input>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref('')
const val2 = ref('')
const val3 = ref('')
</script>
```

## API

### vxe-input Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| title | string |  |  | 4.6.47 | 标题提示 |  |
| type | string | text | text, search |  | 渲染类型 |  |
| width | string \| number |  |  | 4.18.4 | 宽度 |  |
| name | string |  |  |  | 原生 name 属性 |  |
| form | string |  |  |  | 原生 form 属性 |  |
| trim | boolean | false |  | 4.3.67 | 自动去掉左右空格 |  |
| clearable | boolean | 默认 false，继承 setConfig.input.clearable |  |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string | 请输入 |  |  | 当值为空时，显示的占位符 |  |
| float-content | string |  |  | 4.17.23 | 在上方显示浮动标签 |  |
| float-align | string | center | left,right,center | 4.17.26 | 对齐方式 |  |
| autocomplete | string | off |  |  | 已废弃，请使用 auto-complete | ❌ 已废弃 |
| auto-complete | string | off |  |  |  |  |
| maxlength | string \| number |  |  |  | 已废弃，请使用 max-length | ❌ 已废弃 |
| max-length | string \| number |  |  | 4.1.0 | 最大长度 |  |
| multiple | boolean | false |  |  | 已废弃，请使用组件 vxe-date-picker 对应 multiple | ❌ 已废弃 |
| readonly | boolean | false |  |  | 只读查看模式，该模式下会渲染成文本 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| class-name | string |  |  |  | 附加 className |  |
| prefix-icon | string |  |  |  | 头部图标 |  |
| prefix-config | VxeInputPropTypes.PrefixConfig |  |  | 4.12.33 | 前缀配置项 |  |
| prefix-config.icon | string |  |  |  | 图标 |  |
| prefix-config.content | string |  |  |  | 文本 |  |
| prefix-config.status | string |  | primary, success, info, warning, error |  | 状态颜色 |  |
| suffix-icon | string |  |  |  | 尾部图标 |  |
| suffix-config | VxeInputPropTypes.SuffixConfig |  |  | 4.12.33 | 后缀配置项 |  |
| suffix-config.icon | string |  |  |  | 图标 |  |
| suffix-config.content | string |  |  |  | 文本 |  |
| suffix-config.status | string |  | primary, success, info, warning, error |  | 状态颜色 |  |
| min | string \| number |  |  |  | 已废弃，请使用组件 vxe-number-input 对应 min | ❌ 已废弃 |
| max | string \| number |  |  |  | 已废弃，请使用组件 vxe-number-input 对应 max | ❌ 已废弃 |
| step | number \| string | 1 |  |  | 已废弃，请使用组件 vxe-number-input 对应 step | ❌ 已废弃 |
| digits | number \| string | 默认 2，继承 setConfig.input.digits |  |  | 已废弃，请使用组件 vxe-number-input 对应 digits | ❌ 已废弃 |
| align | string | left | left, center, right |  | 内容对齐方式 |  |
| exponential | boolean | 默认 false，继承 setConfig.input.exponential |  |  | 已废弃，请使用组件 vxe-number-input 对应 exponential | ❌ 已废弃 |
| controls | boolean | 默认 true，继承 setConfig.input.controls |  |  | 已废弃，请使用组件 vxe-number-input 对应 controls | ❌ 已废弃 |
| show-word-count | boolean | false |  |  | 只对 type=text,search 有效，是否显示字数统计 |  |
| count-method | boolean | false |  |  | 只对 showWordCount 有效，自定义字数计算方法 |  |
| start-date | number \| string \| Date | 默认 new Date(1900, 0, 1)，继承 setConfig.input.startDate |  |  | 已废弃，请使用组件 vxe-date-picker 对应 start-date | ❌ 已废弃 |
| end-date | number \| string \| Date | 默认 new Date(2100, 0, 1)，继承 setConfig.input.endDate |  |  | 已废弃，请使用组件 vxe-date-picker 对应 end-date | ❌ 已废弃 |
| start-week | number \| string |  | 0, 1, 2, 3, 4, 5, 6 |  | 已废弃，请使用 start-day | ❌ 已废弃 |
| start-day | number \| string | 默认 1，继承 setConfig.input.startDay | 0, 1, 2, 3, 4, 5, 6 |  | 已废弃，请使用组件 vxe-date-picker 对应 start-day | ❌ 已废弃 |
| select-day | number \| string | 默认 1，继承 setConfig.input.selectDay | 0, 1, 2, 3, 4, 5, 6 |  | 已废弃，请使用组件 vxe-date-picker 对应 select-day | ❌ 已废弃 |
| label-format | string | 继承 setConfig.input.labelFormat |  |  | 已废弃，请使用组件 vxe-date-picker 对应 label-format | ❌ 已废弃 |
| value-format | string | 继承 setConfig.input.valueFormat |  |  | 已废弃，请使用组件 vxe-date-picker 对应 value-format | ❌ 已废弃 |
| editable | boolean | 默认 true，继承 setConfig.input.editable |  |  | 是否允许编辑，该模式下会保持输入框样式 |  |
| disabled-method | ({ date, viewType }) => boolean |  |  |  | 已废弃，请使用组件 vxe-date-picker 对应 disabled-method | ❌ 已废弃 |
| festival-method | ({ date, viewType }) => any |  |  |  | 已废弃，请使用组件 vxe-date-picker 对应 festival-method | ❌ 已废弃 |
| transfer | boolean | 默认 false，继承 setConfig.input.transfer |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| show-tooltip | boolean | false |  | 4.17.25 | 是否在输入时显示工具提示 |  |
| tooltip-config | VxeInputPropTypes.TooltipConfig |  |  | 4.17.25 | tooltip 配置项 |  |
| tooltip-config.theme | string | dark | dark, light |  |  |  |
| tooltip-config.contentMethod | (params: { type, value, label, inputValue }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |  |
| tooltip-config.enterable | boolean | true |  |  |  |  |
| tooltip-config.isArrow | boolean | true |  |  |  |  |
| tooltip-config.useHtml | boolean | false |  |  |  |  |
| tooltip-config.enterDelay | number | 0 |  |  |  |  |
| tooltip-config.leaveDelay | number | 300 |  |  |  |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

### vxe-input Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 前缀图标模板 |
| suffix |  | {} |  |  | 后缀图标模板 |

### vxe-input Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| input |  | { value, $event } |  |  | 在键盘输入时触发该事件 |
| change |  | { value, $event } |  |  | 在键盘输入时值发生变化时触发该事件 |
| lazy-change |  | { value, $event } |  | 4.9.38 | 与 change 的区别是不会实时触发，与原生输入框事件行为一致 |
| keydown |  | { value, $event } |  |  | 在键盘输入按下时触发该事件 |
| keyup |  | { value, $event } |  |  | 在键盘输入按下弹起时触发该事件 |
| click |  | { value, $event } |  |  | 在点击输入框时触发该事件 |
| focus |  | { value, $event } |  |  | 在输入框聚焦时触发该事件 |
| blur |  | { value, $event } |  |  | 在输入框失焦时触发该事件 |
| clear |  | { value, $event } |  |  | 在点击右侧清除按钮时触发该事件 |
| search-click |  | { value, $event } |  |  | 只对 type=search 有效，在点击右侧搜索按钮时触发该事件 |
| toggle-visible |  | { value, visible, $event } |  |  | 已废弃，请使用组件 vxe-password-input 对应 toggle-visible |
| prev-number |  | { value, $event } |  |  | 已废弃，请使用组件 vxe-number-input 对应 prev-number |
| next-number |  | { value, $event } |  |  | 已废弃，请使用组件 vxe-number-input 对应 next-number |
| prefix-click |  | { value, $event } |  |  | 在点击头部图标时触发该事件 |
| suffix-click |  | { value, $event } |  |  | 在点击尾部图标时触发该事件 |
| date-prev |  | { viewType, viewDate, value, $event } |  |  | 已废弃，请使用组件 vxe-date-picker 对应 date-prev |
| date-today |  | { value, $event } |  |  | 已废弃，请使用组件 vxe-date-picker 对应 date-today |
| date-next |  | { viewType, viewDate, value, $event } |  |  | 已废弃，请使用组件 vxe-date-picker 对应 date-next |

### vxe-input Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 使输入框获取焦点 |
| blur() | Promise |  |  |  | 使输入框失去焦点 |
| select() | Promise |  |  |  | 使输入框选中内容 |
