---
name: vxe-number-input
description: 基于 vxe-pc-ui 的 Vue 2 数字输入框代码。当用户要求使用 vxe-number-input 输入数值时使用，支持类型（type：number/integer/float/amount）、步长（step）、小数位数（digits）、舍入方式（rounding-mode）、最小最大值（min、max）、控制按钮（control-config、plus-icon、minus-icon）、对齐（align）、宽度（width）、浮动标签（float-content）、前后缀图标（prefix-icon、suffix-icon 及插槽）、货币符号（show-currency）、工具提示（show-tooltip）等。不适用于普通文本输入（使用 vxe-input）。
---

# vxe-number-input 数字输入框

数字输入框用于输入数值，支持 `number`（数值，默认）、`integer`（整数）、`float`（小数）、`amount`（金额）四种类型，输出为 `Number` 类型、支持 `null`。

命名约定与易混点：

- `type` 取值 `number/integer/float/amount`，默认 `number`；`amount` 金额类型默认 2 位小数，`float`/`amount` 支持自动补 0（`auto-fill`）。
- `step` 设置数字间隔（步数），`digits` 设置小数位数（默认 2）。
- `rounding-mode` 设置小数位数处理时的舍入方式，可选 `default`（默认截取，不做精度处理）、`round`（四舍五入）、`ceil`（向上舍入）、`floor`（向下舍去）。
- `min`、`max` 限制最小值与最大值；`negative` 设置是否允许输入负数（默认 `true`）。
- `readonly` 只读查看模式；`editable` 禁止输入但仍可通过点击控制按钮调整数值；两者作用不同。
- `control-config` 配置控制按钮：`enabled` 总开关、`showButton` 操作按钮、`layout` 布局（`right` 默认、`left`、`default` 左右）、`isWheel` 鼠标滚轮、`isArrow` 方向键；`controls` 属性也可控制是否显示控制按钮。
- `plus-icon`、`minus-icon` 自定义增减按钮图标；`#prefix`、`#suffix` 插槽自定义前后缀图标模板。
- `prefix-icon`/`prefix-config.icon`、`suffix-icon`/`suffix-config.icon` 设置前后缀图标，类名用 `vxe-icon-*` 前缀。
- `show-currency`、`currency-symbol` 只对 `type=amount` 有效；`float-content` 设置上方浮动标签（`float-align` 控制浮动标签对齐方式）。
- `show-tooltip` 启用工具提示，`tooltip-config.contentMethod` 可重写提示内容。
- `align` 对齐方式 `left`（默认）/`center`/`right`；`width` 支持固定宽度（如 `300`）与百分比（如 `80%`）；`size` 值域 `xlarge/large/default/medium/small/mini`（官方示例使用，API 表未列出，以示例为准）。
- `exponential` 设置是否允许输入科学计数；`disabled` 设置是否禁用。

## 最小示例

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="数值类型"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法（类型）

通过 `type` 设置类型：数值（默认 `number`）、`integer` 整数、`float` 小数、`amount` 金额，输出为 `Number` 类型、支持 `null`：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="数值类型"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="整数类型" type="integer"></vxe-number-input>
    <vxe-number-input v-model="val3" placeholder="小数类型" type="float"></vxe-number-input>
    <vxe-number-input v-model="val4" placeholder="金额类型" type="amount"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: 123,
      val3: 123.67,
      val4: 100000000.88
    }
  }
})
</script>
```

### 2. 带清除按钮

设置 `clearable` 后，当有值时在右侧显示清除按钮，所有类型均可使用：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="可清除" clearable></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null
    }
  }
})
</script>
```

### 3. 控制按钮

右侧箭头以及鼠标滚轮、方向键操作，通过 `control-config` 分别关闭：`showButton` 关闭操作按钮（保留鼠标滚轮）、`isWheel` 关闭鼠标滚轮、`isArrow` 关闭方向键、`enabled` 全部关闭：

```vue
<template>
  <div>
    <!-- 关闭控制按钮，保留鼠标滚轮 -->
    <vxe-number-input v-model="val1" placeholder="关闭控制按钮" :control-config="controlConfig1"></vxe-number-input>
    <!-- 鼠标滚轮前后操作，关闭方向键 -->
    <vxe-number-input v-model="val2" placeholder="鼠标滚轮前后操作" :control-config="controlConfig2"></vxe-number-input>
    <!-- 方向键上下操作，关闭鼠标滚轮 -->
    <vxe-number-input v-model="val3" placeholder="方向键上下操作" :control-config="controlConfig3"></vxe-number-input>
    <!-- 关闭全部控制 -->
    <vxe-number-input v-model="val4" placeholder="关闭全部控制" :control-config="controlConfig4"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeNumberInputPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const controlConfig1: VxeNumberInputPropTypes.ControlConfig = {
      showButton: false
    }
    const controlConfig2: VxeNumberInputPropTypes.ControlConfig = {
      isWheel: true,
      isArrow: false
    }
    const controlConfig3: VxeNumberInputPropTypes.ControlConfig = {
      isWheel: false,
      isArrow: true
    }
    const controlConfig4: VxeNumberInputPropTypes.ControlConfig = {
      enabled: false,
      showButton: false,
      isWheel: false,
      isArrow: false
    }

    return {
      val1: null,
      val2: null,
      val3: null,
      val4: null,
      controlConfig1,
      controlConfig2,
      controlConfig3,
      controlConfig4
    }
  }
})
</script>
```

### 4. 按钮布局

通过 `control-config.layout` 设置操作按钮布局：`default` 左右布局、`left` 显示到左侧、`right` 显示到右侧：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="左右布局" :control-config="controlConfig1"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="显示到左侧" :control-config="controlConfig2"></vxe-number-input>
    <vxe-number-input v-model="val3" placeholder="显示到右侧" :control-config="controlConfig3"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeNumberInputPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const controlConfig1: VxeNumberInputPropTypes.ControlConfig = {
      layout: 'default'
    }
    const controlConfig2: VxeNumberInputPropTypes.ControlConfig = {
      layout: 'left'
    }
    const controlConfig3: VxeNumberInputPropTypes.ControlConfig = {
      layout: 'right'
    }

    return {
      val1: null,
      val2: null,
      val3: null,
      controlConfig1,
      controlConfig2,
      controlConfig3
    }
  }
})
</script>
```

### 5. 自定义按钮图标

通过 `plus-icon` 与 `minus-icon` 自定义增减按钮图标，第二个示例配合 `control-config.layout` 显示到右侧：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="自定义图标" type="amount" plus-icon="vxe-icon-caret-up" minus-icon="vxe-icon-caret-down"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="自定义图标" type="amount" plus-icon="vxe-icon-arrow-up" minus-icon="vxe-icon-arrow-down" :control-config="controlConfig"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeNumberInputPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const controlConfig: VxeNumberInputPropTypes.ControlConfig = {
      layout: 'right'
    }

    return {
      val1: null,
      val2: null,
      controlConfig
    }
  }
})
</script>
```

### 6. 小数位数

通过 `digits` 设置小数位数，默认 2 位：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="默认2为小数" type="amount"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="设置为4为小数" type="amount" digits="4"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null
    }
  }
})
</script>
```

### 7. 舍入方式

通过 `rounding-mode` 设置小数位数处理时的舍入方式：`default` 默认截取（不进行任何精度处理）、`round` 四舍五入（多数金融/数学教材采用此规则）、`ceil` 向上舍入、`floor` 向下舍去。官方示例使用 `3.154`、`3.155`、`3.156`、`-3.154`、`-3.155`、`-3.156` 六个值对比（`float` 类型的示例与 `amount` 相同），并用开关切换只读状态：

默认截取：

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="isReadonly"></vxe-switch>
    </div>

    <vxe-number-input v-model="val1" placeholder="默认截取数值" type="amount" digits="2" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val2" type="amount" digits="2" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val3" type="amount" digits="2" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val4" type="amount" digits="2" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val5" type="amount" digits="2" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val6" type="amount" digits="2" :readonly="isReadonly"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    const isReadonly = false

    return {
      isReadonly,
      val1: 3.154,
      val2: 3.155,
      val3: 3.156,
      val4: -3.154,
      val5: -3.155,
      val6: -3.156
    }
  }
})
</script>
```

四舍五入（`rounding-mode="round"`）：

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="isReadonly"></vxe-switch>
    </div>

    <vxe-number-input v-model="val1" placeholder="设置四舍五入" type="amount" digits="2" rounding-mode="round" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val2" type="amount" digits="2" rounding-mode="round" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val3" type="amount" digits="2" rounding-mode="round" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val4" type="amount" digits="2" rounding-mode="round" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val5" type="amount" digits="2" rounding-mode="round" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val6" type="amount" digits="2" rounding-mode="round" :readonly="isReadonly"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    const isReadonly = false

    return {
      isReadonly,
      val1: 3.154,
      val2: 3.155,
      val3: 3.156,
      val4: -3.154,
      val5: -3.155,
      val6: -3.156
    }
  }
})
</script>
```

向上舍入（`rounding-mode="ceil"`）：

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="isReadonly"></vxe-switch>
    </div>

    <vxe-number-input v-model="val1" placeholder="设置向上舍入" type="amount" digits="2" rounding-mode="ceil" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val2" type="amount" digits="2" rounding-mode="ceil" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val3" type="amount" digits="2" rounding-mode="ceil" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val4" type="amount" digits="2" rounding-mode="ceil" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val5" type="amount" digits="2" rounding-mode="ceil" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val6" type="amount" digits="2" rounding-mode="ceil" :readonly="isReadonly"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    const isReadonly = false

    return {
      isReadonly,
      val1: 3.154,
      val2: 3.155,
      val3: 3.156,
      val4: -3.154,
      val5: -3.155,
      val6: -3.156
    }
  }
})
</script>
```

向下舍去（`rounding-mode="floor"`）：

```vue
<template>
  <div>
    <div>
      <vxe-switch v-model="isReadonly"></vxe-switch>
    </div>

    <vxe-number-input v-model="val1" placeholder="设置向下舍去" type="amount" digits="2" rounding-mode="floor" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val2" type="amount" digits="2" rounding-mode="floor" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val3" type="amount" digits="2" rounding-mode="floor" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val4" type="amount" digits="2" rounding-mode="floor" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val5" type="amount" digits="2" rounding-mode="floor" :readonly="isReadonly"></vxe-number-input>
    <br>
    <vxe-number-input v-model="val6" type="amount" digits="2" rounding-mode="floor" :readonly="isReadonly"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    const isReadonly = false

    return {
      isReadonly,
      val1: 3.154,
      val2: 3.155,
      val3: 3.156,
      val4: -3.154,
      val5: -3.155,
      val6: -3.156
    }
  }
})
</script>
```

### 8. 允许输入负数

通过 `negative` 设置是否允许输入负数，默认允许：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="可输入负数" type="amount" negative></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="禁止输入负数" type="amount" :negative="false"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null
    }
  }
})
</script>
```

### 9. 最小值与最大值

通过 `min`、`max` 限制最小值与最大值：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="最小值" type="amount" min="5"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="最大值" type="amount" max="50"></vxe-number-input>
    <vxe-number-input v-model="val3" placeholder="最小值与最大值" type="amount" min="10" max="100"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null,
      val3: null
    }
  }
})
</script>
```

### 10. 只读与禁止编辑

`readonly` 设置只读查看模式；`editable` 设置为 `false` 时禁止输入，但依然可以通过点击控制按钮调整数值：

```vue
<template>
  <div>
    <vxe-switch v-model="isReadonly"></vxe-switch>
    <vxe-number-input v-model="val1" type="amount" :readonly="isReadonly"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 123.67,
      isReadonly: true
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="禁止输入" type="amount" :editable="isEdit"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 123.67,
      isEdit: false
    }
  }
})
</script>
```

### 11. 自动补 0

`auto-fill` 只对 `type=float`、`amount` 有效，当输入的小数位数不足时自动给小数后面补 0，默认开启；设置 `:auto-fill="false"` 可关闭：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="默认自动补0" type="amount"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="默认自动补0" type="amount"></vxe-number-input>
    <vxe-number-input v-model="val3" placeholder="关闭自动补0" type="amount" :auto-fill="false"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: 0,
      val3: null
    }
  }
})
</script>
```

### 12. 浮动标签

通过 `float-content` 设置上方浮动标签：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="显示浮动标签" type="amount" float-content="万" clearable></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null
    }
  }
})
</script>
```

### 13. 自定义前后缀图标（属性）

通过 `prefix-icon` 或 `prefix-config.icon` 自定义前缀图标，通过 `suffix-icon` 或 `suffix-config.icon` 自定义后缀图标，图标类名用 `vxe-icon-*` 前缀：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="自定义前缀图标" prefix-icon="vxe-icon-usd"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="自定义前缀图标" :prefix-config="prefixConfig"></vxe-number-input>
    <vxe-number-input v-model="val3" placeholder="自定义后缀图标" suffix-icon="vxe-icon-rmb"></vxe-number-input>
    <vxe-number-input v-model="val4" placeholder="自定义后缀图标" :suffix-config="suffixConfig"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeNumberInputPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const prefixConfig: VxeNumberInputPropTypes.PrefixConfig = {
      icon: 'vxe-icon-usd'
    }
    const suffixConfig: VxeNumberInputPropTypes.SuffixConfig = {
      icon: 'vxe-icon-rmb'
    }

    return {
      val1: null,
      val2: null,
      val3: null,
      val4: null,
      prefixConfig,
      suffixConfig
    }
  }
})
</script>
```

### 14. 自定义前后缀图标（插槽）

通过 `#prefix`、`#suffix` 插槽自定义前后缀图标模板：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="自定义前缀图标">
      <template #prefix>
        <vxe-icon name="usd" status="success"></vxe-icon>
      </template>
    </vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="自定义后缀图标">
      <template #suffix>
        <vxe-icon name="rmb" status="error"></vxe-icon>
      </template>
    </vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null
    }
  }
})
</script>
```

### 15. 显示货币符号

`show-currency` 只对 `type=amount` 有效，显示前缀货币符号；也可用 `currency-symbol` 自定义货币符号：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" type="amount" show-currency clearable></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 100000000
    }
  }
})
</script>
```

### 16. 工具提示

通过 `show-tooltip` 启用工具提示；通过 `tooltip-config.contentMethod` 自定义提示内容，该方法根据输入值实时重写提示内容。金额类型的官方示例还配合本地工具函数 `amountToChinese`（位于 `demo2.util.ts`，通过 `extra-imports` 声明）实时显示中文金额大写，数值类型示例如下：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="实时显示工具提示" show-tooltip></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="实时显示工具提示" :tooltip-config="tooltipConfig" show-tooltip clearable></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeNumberInputPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const tooltipConfig: VxeNumberInputPropTypes.TooltipConfig = {
      contentMethod ({ value }) {
        return value ? `金额：${value}元` : ''
      }
    }

    return {
      val1: null,
      val2: null,
      tooltipConfig
    }
  }
})
</script>
```

### 17. 改变步数

通过 `step` 设置步数，支持整数与小数步数：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="设置步数" step="5"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="整数步数 1" type="float" step="4"></vxe-number-input>
    <vxe-number-input v-model="val3" placeholder="小数步数 5.5" type="float" step="3.5"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null,
      val3: null
    }
  }
})
</script>
```

### 18. 尺寸大小

通过 `size` 设置尺寸，支持 `xlarge`、`large`、`default`（未设置时）、`medium`、`small`、`mini`：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" size="xlarge" placeholder="特大尺寸"></vxe-number-input>
    <vxe-number-input v-model="val2" size="large" placeholder="大型尺寸"></vxe-number-input>
    <vxe-number-input v-model="val3" placeholder="默认尺寸"></vxe-number-input>
    <vxe-number-input v-model="val4" size="medium" placeholder="中等尺寸"></vxe-number-input>
    <vxe-number-input v-model="val5" size="small" placeholder="小型尺寸"></vxe-number-input>
    <vxe-number-input v-model="val6" size="mini" placeholder="超小尺寸"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 999,
      val2: 999,
      val3: 999,
      val4: 999,
      val5: 999,
      val6: 999
    }
  }
})
</script>
```

### 19. 宽度

通过 `width` 设置宽度，支持固定数值与百分比：

```vue
<template>
  <div>
    <vxe-number-input v-model="val1" placeholder="固定宽度 300px" width="300"></vxe-number-input>
    <vxe-number-input v-model="val2" placeholder="百分比宽度 80%" width="80%"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null
    }
  }
})
</script>
```

### 20. 对齐方式

通过 `align` 设置对齐方式，可选 `left`（默认）、`center`、`right`：

```vue
<template>
  <div>
    <div>
      <vxe-radio-group v-model="align">
        <vxe-radio-button checked-value="left" content="居左"></vxe-radio-button>
        <vxe-radio-button checked-value="center" content="居中"></vxe-radio-button>
        <vxe-radio-button checked-value="right" content="居右"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-number-input v-model="val1" type="amount" :align="align"></vxe-number-input>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: 123,
      align: 'left'
    }
  }
})
</script>
```

## API

### vxe-number-input Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | number |  |  |  | v-model 绑定值 |
| type | string | number | number,integer,float,amount | 3.3.26 | 类型 |
| width | string \| number |  |  | 3.18.4 | 宽度 |
| align | string | left | left,right,center | 3.3.26 | 对齐方式 |
| clearable | boolean | 默认 false，继承 setConfig.numberInput.clearable |  |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string | 请输入 |  |  | 当值为空时，显示的占位符 |
| float-content | string |  |  | 3.17.23 | 在上方显示浮动标签 |
| float-align | string | center | left,right,center | 3.17.26 | 对齐方式 |
| editable | boolean | true |  | 3.4.12 | 是否允许编辑，该模式下会保持输入框样式 |
| readonly | boolean | false |  |  | 是否只读 |
| disabled | boolean | false |  |  | 是否禁用 |
| min | string \| number |  |  |  | 最小值 |
| max | string \| number |  |  |  | 最大值 |
| step | number \| string | 1 |  |  | 数字间隔 |
| digits | number \| string | 默认 2，继承 setConfig.numberInput.digits |  |  | 小数位数 |
| rounding-mode | string | 默认 default，继承 setConfig.numberInput.roundingMode | default,round,ceil,floor | 3.14.39 | 小数位数处理时的舍入方式 |
| auto-fill | boolean | 默认 true，继承 setConfig.numberInput.autoFill |  | 3.3.46 | 只对 type=float,amount 有效，当输入的小数位数不足时，自动给小数后面补 0 |
| negative | boolean | 默认 true，继承 setConfig.numberInput.negative |  | 3.17.17 | 是否允许输入负数 |
| exponential | boolean | 默认 false，继承 setConfig.numberInput.exponential |  |  | 是否允许输入科学计数 |
| controls | boolean |  |  |  | 是否显示控制按钮 |
| control-config | VxeNumberInputPropTypes.ControlConfig |  |  | 3.5.34 | 控制按钮配置项 |
| control-config.enabled | boolean | true |  |  | 是否启用 |
| control-config.showButton | boolean | true |  |  | 是否显示操作按钮 |
| control-config.layout | string | right | left,right,default |  | 操作按钮布局方式 |
| control-config.isWheel | boolean | true |  |  | 是否启用鼠标滚轮操作 |
| control-config.isArrow | boolean | true |  | 3.8.10 | 是否启用方向键操作 |
| show-tooltip | boolean | false |  | 3.17.25 | 是否在输入时显示工具提示 |
| tooltip-config | VxeNumberInputPropTypes.TooltipConfig |  |  | 3.17.25 | tooltip 配置项 |
| tooltip-config.theme | string | dark | dark, light |  |  |
| tooltip-config.contentMethod | (params: { type, value, label, inputValue }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容 |
| tooltip-config.enterable | boolean | true |  |  |  |
| tooltip-config.isArrow | boolean | true |  |  |  |
| tooltip-config.useHtml | boolean | false |  |  |  |
| tooltip-config.enterDelay | number | 0 |  |  |  |
| tooltip-config.leaveDelay | number | 300 |  |  |  |
| show-currency | boolean | 默认 false，继承 setConfig.numberInput.showCurrency |  | 3.3.39 | 只对 type=amount 有效，是否显示前缀货币符号 |
| currency-symbol | string | 默认当前，继承 setConfig.numberInput.currencySymbol |  | 3.3.39 | 只对 type=amount 有效，自定义货币符号 |
| plus-icon | string |  |  | 3.5.34 | 自定义增值法图标 |
| minus-icon | string |  |  | 3.5.34 | 自定义减值图标 |
| prefix-icon | string |  |  |  | 前缀图标 |
| prefix-config | VxeNumberInputPropTypes.PrefixConfig |  |  | 3.12.33 | 前缀配置项 |
| prefix-config.icon | string |  |  |  | 图标 |
| prefix-config.content | string |  |  |  | 文本 |
| prefix-config.status | string |  | primary, success, info, warning, error |  | 状态颜色 |
| suffix-icon | string |  |  |  | 后缀图标 |
| suffix-config | VxeNumberInputPropTypes.SuffixConfig |  |  | 3.12.33 | 后缀配置项 |
| suffix-config.icon | string |  |  |  | 图标 |
| suffix-config.content | string |  |  |  | 文本 |
| suffix-config.status | string |  | primary, success, info, warning, error |  | 状态颜色 |

### vxe-number-input Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 前缀图标模板 |
| suffix |  | {} |  |  | 后缀图标模板 |

### vxe-number-input Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| input |  | { value, $event } |  |  | 在输入时触发该方法 |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| lazy-change |  | { value, $event } |  |  | 与 change 的区别是不会实时触发,与原生输入框事件行为一致 |
| wheel |  | { value, $event } |  |  | 鼠标滚轮滚动时会触发该事件 |
| plus-number |  | { value, $event } |  | 3.5.34 | 在点击增值按钮时触发该事件 |
| minus-number |  | { value, $event } |  | 3.5.34 | 在点击减值按钮时触发该事件 |
| prefix-click |  | { value, $event } |  |  | 在点击前缀图标时触发该事件 |
| suffix-click |  | { value, $event } |  |  | 在点击后缀图标时触发该事件 |

## 已知差异

- 官方示例使用 `size` 属性设置尺寸（`xlarge/large/default/medium/small/mini`），API Props 表未列出该属性，以示例为准。
- 官方示例中 `number-input\amount\controls\Demo3`、`number-input\number\controls\Demo4` 的 placeholder 文案「关闭鼠标滚轮」与其配置（`enabled: false` 全部关闭）不符，正文按实际配置写为「关闭全部控制」。
