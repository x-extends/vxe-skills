---
name: vxe-textarea
description: 基于 vxe-pc-ui 3.x（Vue 2）编写多行文本输入代码。当用户要求使用 vxe-textarea 创建多行输入框，或设置自适应高度（auto-size）、调节方式（resize）、只读、不可编辑、禁用、可清除、自动去掉空格、最大长度、字数统计（show-word-count、count-position、count-method），或监听 input、change、lazy-change、focus、blur 事件时使用。不适用于单行输入场景（使用 vxe-input）。
---

# vxe-textarea 文本输入框

命名约定与易混点：

- `value`（即 `v-model`）绑定值；`readonly` 只读查看模式会渲染成文本，`editable`（默认 true）设为 false 时保持输入框样式但不可输入，`disabled` 禁用。
- `auto-size`（`:auto-size="{ minRows, maxRows }"`）自适应文本高度；`resize` 值域 `none/both/horizontal/vertical` 控制手动调节宽高。
- `show-word-count` 显示字数统计，配合 `max-length` 限制最大长度；`count-position`（3.21.23）值域 `inside-top/inside-bottom/outside-top/outside-bottom` 设置统计显示位置，`count-method` 自定义字数计算。
- `trim`（3.12.19）自动去掉左右空格；`clearable`（3.17.15）有值时在右侧显示清除按钮。
- `size` 值域 `xlarge/large/default/medium/small/mini`；实例方法 `focus()`、`blur()` 控制焦点。

## 最小示例

```vue
<template>
  <div>
    <vxe-textarea v-model="val"></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: ''
    }
  }
})
</script>
```

## 关键用法模式

### 1. 自适应文本高度

通过 `auto-size` 设置默认行高以及最大最小行高：

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="2行高度" :auto-size="{ minRows: 2, maxRows: 2 }"></vxe-textarea>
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

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="自适应高度" :auto-size="{ minRows: 2, maxRows: 6 }"></vxe-textarea>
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


### 2. 调节方式

`resize` 值域 `none/both/horizontal/vertical`，控制是否可手动调节元素的高度、宽度：

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="关闭调节元素" resize="none"></vxe-textarea>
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

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="可以调节元素的高度" resize="vertical"></vxe-textarea>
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

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="可以调节元素的宽度" resize="horizontal"></vxe-textarea>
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

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="可以调节元素的宽度和高度" resize="both"></vxe-textarea>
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


### 3. 只读查看模式

通过 `readonly` 设置为只读查看模式，该模式下会渲染成文本，默认情况下是自适应高度；也可通过 `auto-size` 设置指定行高：

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-textarea v-model="val1" :readonly="isReadonly"></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本',
      isReadonly: true
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-textarea v-model="val1" :readonly="isReadonly" :auto-size="{ minRows: 2, maxRows: 4 }"></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本',
      isReadonly: true
    }
  }
})
</script>
```


### 4. 不可编辑模式

通过 `editable`=false 设置为不可编辑，该模式下会保持输入框但不可输入：

```vue
<template>
  <div>
    <vxe-switch v-model="isEditable"></vxe-switch>
    <vxe-textarea v-model="val1" :editable="isEditable"></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本',
      isEditable: false
    }
  }
})
</script>
```


### 5. 禁用

通过 `disabled` 设置为禁用状态，该模式下会保持输入框并显示禁用状态：

```vue
<template>
  <div>
    <vxe-switch v-model="isDisabled"></vxe-switch>
    <vxe-textarea v-model="val1" placeholder="禁用" :disabled="isDisabled"></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本',
      isDisabled: true
    }
  }
})
</script>
```


### 6. 可清除

通过 `clearable`（3.17.15）设置为当有值时，在右侧显示清除按钮：

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="可清除" clearable></vxe-textarea>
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


### 7. 字数统计

`show-word-count` 显示字数统计，配合 `max-length` 限制最大长度；`count-method` 自定义字数计算逻辑，`count-position`（3.21.23）自定义显示位置（值域 `inside-top/inside-bottom/outside-top/outside-bottom`）：

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="字数统计" max-length="100" show-word-count></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本'
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" placeholder="字数统计" max-length="100" :count-method="countMethod" show-word-count></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeTextareaPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const countMethod: VxeTextareaPropTypes.CountMethod = ({ value }) => {
      return value.length * 2
    }

    return {
      val1: '这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本',
      countMethod
    }
  }
})
</script>
```

```vue
<template>
  <div>
    位置：<vxe-radio-group v-model="countPosition">
      <vxe-radio-button checked-value="inside-top" content="inside-top"></vxe-radio-button>
      <vxe-radio-button checked-value="inside-bottom" content="inside-bottom"></vxe-radio-button>
      <vxe-radio-button checked-value="outside-top" content="outside-top"></vxe-radio-button>
      <vxe-radio-button checked-value="outside-bottom" content="outside-bottom"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-textarea v-model="val1" placeholder="字数统计" max-length="500" :count-position="countPosition" show-word-count></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeTextareaPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const countPosition: VxeTextareaPropTypes.CountPosition = 'outside-bottom'

    return {
      val1: '这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本\n这是一段多行文本',
      countPosition
    }
  }
})
</script>
```


### 8. 尺寸大小

`size` 值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-textarea v-model="val1" size="xlarge" placeholder="特大尺寸"></vxe-textarea>
    <vxe-textarea v-model="val2" size="large" placeholder="大型尺寸"></vxe-textarea>
    <vxe-textarea v-model="val3" placeholder="默认尺寸"></vxe-textarea>
    <vxe-textarea v-model="val4" size="medium" placeholder="中等尺寸"></vxe-textarea>
    <vxe-textarea v-model="val5" size="small" placeholder="小型尺寸"></vxe-textarea>
    <vxe-textarea v-model="val6" size="mini" placeholder="超小尺寸"></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本',
      val2: '这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本',
      val3: '这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本',
      val4: '这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本',
      val5: '这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本',
      val6: '这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本这是一段多行文本'
    }
  }
})
</script>
```


### 9. 自动去掉左右空格

通过 `trim`（3.12.19）启用输入文本后自动去掉左右空格：

```vue
<template>
  <div>
    <vxe-switch v-model="isTrim"></vxe-switch>
    <vxe-textarea v-model="val1" placeholder="去掉左右空格" :trim="isTrim"></vxe-textarea>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      isTrim: true
    }
  }
})
</script>
```

## API

### vxe-textarea Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |
| clearable | boolean | 默认 false，继承 setConfig.textarea.clearable |  | 3.17.15 | 当有值时，是否在右侧显示清除按钮 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| name | string |  |  |  | 原生 name 属性 |
| form | string |  |  |  | 原生 form 属性 |
| placeholder | string | 请输入 |  |  | 当值为空时，显示的占位符 |
| class-name | string |  |  |  | 附加 className |
| rows | string \| number |  |  |  | 原生 rows 属性 |
| maxlength | string \| number |  |  |  | 最大长度 |
| max-length | string \| number |  |  |  | 最大长度 |
| readonly | boolean | false |  |  | 只读查看模式，该模式下会渲染成文本 |
| disabled | boolean | false |  |  | 是否禁用 |
| editable | boolean | 默认 true，继承 setConfig.textarea.editable |  |  | 是否允许编辑，该模式下会保持输入框样式 |
| trim | boolean | false |  | 3.12.19 | 自动去掉左右空格 |
| resize | string |  | none, both, horizontal, vertical |  | 调整文本域大小的方式 |
| autosize | boolean \| object | 继承 setConfig.textarea.autosize |  |  | 自适应文本高度 |
| autosize.minRows | number | 1 |  |  | 最小行 |
| autosize.maxRows | number | 10 |  |  | 最大行 |
| show-word-count | boolean | false |  |  | 是否显示字数统计 |
| count-position | string | inside-bottom | inside-top,inside-bottom,outside-top,outside-bottom | 3.21.23 | 只对 showWordCount 有效，字数统计的显示位置 |
| count-method | ({ value }) => number |  |  |  | 只对 showWordCount 有效，自定义字数计算方法 |

### vxe-textarea Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| input |  | { value, $event } |  |  | 在输入时触发该方法 |
| keydown |  | { value, $event } |  |  | 在键盘输入按下时触发该事件 |
| keyup |  | { value, $event } |  |  | 在键盘输入按下弹起时触发该事件 |
| change |  | { value, $event } |  |  | 在值发生改变时触发该方法 |
| lazy-change |  | { value, $event } |  | 4.9.38 | 与 change 的区别是不会实时触发,与原生输入框事件行为一致 |
| focus |  | { value, $event } |  |  | 在聚焦时触发该方法 |
| blur |  | { value, $event } |  |  | 在失焦时触发该方法 |

### vxe-textarea Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 使输入框获取焦点 |
| blur() | Promise |  |  |  | 使输入框失去焦点 |
