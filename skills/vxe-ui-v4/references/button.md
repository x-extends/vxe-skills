---
name: vxe-button
description: 基于 vxe-pc-ui 的 Vue 3 编写按钮代码。当用户要求使用 vxe-button / vxe-button-group 创建按钮、按钮组、下拉按钮、带图标/加载/禁用/权限码状态的按钮，或调整 mode、status、size、trigger、router-link 等属性时使用。不适用于表格单元格内的操作按钮列配置。
---

# vxe-button 按钮（含 vxe-button-group）

命名约定与易混点：

- `mode` 是按钮模式（`button` 实体样式 / `text` 文本样式），`type` 是原生按钮类型（仅 `submit`、`reset`，作为表单提交/重置按钮），`status` 是状态颜色（`primary/success/info/warning/error`，危险语义用 `error` 不用 `danger`）。
- `content` 属性是按钮文本（支持开启国际化），与 `#default` 插槽内容等价；`icon` 是 `prefix-icon` 的简写。
- 下拉按钮两种写法：`options` 配置（推荐），或 `#dropdowns` 插槽放置子按钮。
- 在 `vxe-button-group` 上设置的 `mode`、`status`、`size`、`round`、`circle`、`disabled` 等会被子按钮继承，子按钮自身的同名属性优先。

## 最小示例

```vue
<template>
  <div>
    <vxe-button status="primary" icon="vxe-icon-add">新增</vxe-button>
    <vxe-button status="success" content="保存"></vxe-button>
    <vxe-button mode="text" status="error" content="删除"></vxe-button>
  </div>
</template>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 来设置尺寸大小

```vue
<template>
  <div>
    <vxe-button mode="text" size="xlarge">特大尺寸</vxe-button>
    <vxe-button mode="text" size="large">大型尺寸</vxe-button>
    <vxe-button mode="text">默认尺寸</vxe-button>
    <vxe-button mode="text" size="medium">中等尺寸</vxe-button>
    <vxe-button mode="text" size="small">小型尺寸</vxe-button>
    <vxe-button mode="text" size="mini">超小尺寸</vxe-button>
  </div>
</template>
```

**普通按钮尺寸**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-button size="xlarge" content="特大尺寸"></vxe-button>
    <vxe-button size="large" content="大型尺寸"></vxe-button>
    <vxe-button content="默认尺寸"></vxe-button>
    <vxe-button size="medium" content="中等尺寸"></vxe-button>
    <vxe-button size="small" content="小型尺寸"></vxe-button>
    <vxe-button size="mini" content="超小尺寸"></vxe-button>
  </div>
</template>
```

**下拉按钮尺寸**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-button size="xlarge" transfer>
      <template #default>特大尺寸</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
    <vxe-button size="large" transfer>
      <template #default>大型尺寸</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
    <vxe-button transfer>
      <template #default>默认尺寸</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
    <vxe-button size="medium" transfer>
      <template #default>中等尺寸</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
    <vxe-button size="small" transfer>
      <template #default>小型尺寸</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
    <vxe-button size="mini" transfer>
      <template #default>超小尺寸</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
  </div>
</template>
```

### 2. 状态颜色

**状态颜色**：演示 `button` 的状态颜色

```vue
<template>
  <div>
    <vxe-button mode="text" content="默认颜色"></vxe-button>
    <vxe-button mode="text" status="primary" content="主要颜色"></vxe-button>
    <vxe-button mode="text" status="success" content="成功颜色"></vxe-button>
    <vxe-button mode="text" status="info" content="信息颜色"></vxe-button>
    <vxe-button mode="text" status="warning" content="警告颜色"></vxe-button>
    <vxe-button mode="text" status="error" content="错误颜色"></vxe-button>
  </div>
</template>
```

**普通按钮的状态颜色**：演示 `button` 的普通按钮

```vue
<template>
  <div>
    <vxe-button content="默认颜色"></vxe-button>
    <vxe-button status="primary" content="主要颜色"></vxe-button>
    <vxe-button status="success" content="成功颜色"></vxe-button>
    <vxe-button status="info" content="信息颜色"></vxe-button>
    <vxe-button status="warning" content="警告颜色"></vxe-button>
    <vxe-button status="error" content="错误颜色"></vxe-button>
  </div>
</template>
```

### 3. 圆角

**圆角**：通过 `round` 开启圆角样式

```vue
<template>
  <div>
    <vxe-button content="圆角按钮" round></vxe-button>
    <vxe-button content="圆角按钮" loading round></vxe-button>
    <vxe-button content="主要颜色" status="primary" round></vxe-button>
    <vxe-button content="成功颜色" status="success" round></vxe-button>
    <vxe-button content="信息颜色" status="info" round></vxe-button>
    <vxe-button content="警告颜色" status="warning" round></vxe-button>
    <vxe-button content="错误颜色" status="error" round></vxe-button>
  </div>
</template>
```

### 4. 圆形

**圆形**：通过 `circle` 开启圆形按钮

```vue
<template>
  <div>
    <vxe-button icon="vxe-icon-add" circle></vxe-button>
    <vxe-button status="primary" icon="vxe-icon-save" circle></vxe-button>
    <vxe-button status="success" icon="vxe-icon-print" circle></vxe-button>
    <vxe-button status="info" icon="vxe-icon-question-circle" circle></vxe-button>
    <vxe-button status="warning" icon="vxe-icon-search" circle></vxe-button>
    <vxe-button status="error" icon="vxe-icon-delete" circle></vxe-button>
  </div>
</template>
```

### 5. 图标

**图标**：图标参数 `icon` 是 prefix-icon 的简写

```vue
<template>
  <div>
    <vxe-button mode="text" icon="vxe-icon-add"></vxe-button>
    <vxe-button mode="text" status="primary" icon="vxe-icon-delete"></vxe-button>
    <vxe-button mode="text" status="success" icon="vxe-icon-print"></vxe-button>
    <vxe-button mode="text" status="info" icon="vxe-icon-question-circle"></vxe-button>
    <vxe-button mode="text" status="warning" icon="vxe-icon-search"></vxe-button>
    <vxe-button mode="text" status="error" icon="vxe-icon-save"></vxe-button>
  </div>
</template>
```

**文本按钮的前后缀图标**：通过 `mode` 设置显示模式，通过 `prefix-icon` 设置前缀图标

```vue
<template>
  <div>
    <div>
      <vxe-button mode="text" content="默认颜色" prefix-icon="vxe-icon-add"></vxe-button>
      <vxe-button mode="text" status="primary" content="主要颜色" prefix-icon="vxe-icon-delete"></vxe-button>
      <vxe-button mode="text" status="success" content="成功颜色" prefix-icon="vxe-icon-print"></vxe-button>
      <vxe-button mode="text" status="info" content="信息颜色" prefix-icon="vxe-icon-question-circle"></vxe-button>
      <vxe-button mode="text" status="warning" content="警告颜色" prefix-icon="vxe-icon-search"></vxe-button>
      <vxe-button mode="text" status="error" content="错误颜色" prefix-icon="vxe-icon-save"></vxe-button>
    </div>
    <div style="margin-top: 16px;">
      <vxe-button mode="text" content="默认颜色" suffix-icon="vxe-icon-add"></vxe-button>
      <vxe-button mode="text" status="primary" content="主要颜色" suffix-icon="vxe-icon-delete"></vxe-button>
      <vxe-button mode="text" status="success" content="成功颜色" suffix-icon="vxe-icon-print"></vxe-button>
      <vxe-button mode="text" status="info" content="信息颜色" suffix-icon="vxe-icon-question-circle"></vxe-button>
      <vxe-button mode="text" status="warning" content="警告颜色" suffix-icon="vxe-icon-search"></vxe-button>
      <vxe-button mode="text" status="error" content="错误颜色" suffix-icon="vxe-icon-save"></vxe-button>
    </div>
  </div>
</template>
```

**普通按钮的前后缀图标**：通过 `prefix-icon` 设置前缀图标，通过 `suffix-icon` 设置后缀图标

```vue
<template>
  <div>
    <div>
      <vxe-button content="默认颜色" prefix-icon="vxe-icon-add"></vxe-button>
      <vxe-button status="primary" content="主要颜色" prefix-icon="vxe-icon-delete"></vxe-button>
      <vxe-button status="success" content="成功颜色" prefix-icon="vxe-icon-print"></vxe-button>
      <vxe-button status="info" content="信息颜色" prefix-icon="vxe-icon-question-circle"></vxe-button>
      <vxe-button status="warning" content="警告颜色" prefix-icon="vxe-icon-search"></vxe-button>
      <vxe-button status="error" content="错误颜色" prefix-icon="vxe-icon-save"></vxe-button>
    </div>
    <div style="margin-top: 16px;">
      <vxe-button content="默认颜色" suffix-icon="vxe-icon-add"></vxe-button>
      <vxe-button status="primary" content="主要颜色" suffix-icon="vxe-icon-delete"></vxe-button>
      <vxe-button status="success" content="成功颜色" suffix-icon="vxe-icon-print"></vxe-button>
      <vxe-button status="info" content="信息颜色" suffix-icon="vxe-icon-question-circle"></vxe-button>
      <vxe-button status="warning" content="警告颜色" suffix-icon="vxe-icon-search"></vxe-button>
      <vxe-button status="error" content="错误颜色" suffix-icon="vxe-icon-save"></vxe-button>
    </div>
  </div>
</template>
```

**前后缀插槽**：通过 prefix、suffix 插槽自定义前后缀内容

```vue
<template>
  <div>
    <div>
      <vxe-button content="自定义前缀">
        <template #prefix>
          <i class="vxe-icon-add"></i>
        </template>
      </vxe-button>
      <vxe-button content="自定义后缀">
        <template #suffix>
          <i class="vxe-icon-delete"></i>
        </template>
      </vxe-button>
    </div>
    <div style="margin-top: 16px;">
      <vxe-button mode="text" status="primary" content="文本按钮前缀">
        <template #prefix>
          <i class="vxe-icon-print"></i>
        </template>
      </vxe-button>
      <vxe-button mode="text" status="success" content="文本按钮后缀">
        <template #suffix>
          <i class="vxe-icon-search"></i>
        </template>
      </vxe-button>
    </div>
  </div>
</template>
```

### 6. 提示图标

**提示图标**：演示 `button` 的前缀、后缀提示

```vue
<template>
  <div>
    <p>
      <vxe-button :prefix-tooltip="prefixTooltip1">前缀提示</vxe-button>
      <vxe-button :suffix-tooltip="suffixTooltip1">后缀提示</vxe-button>
    </p>
    <p>
      <vxe-button prefix-icon="vxe-icon-add" :prefix-tooltip="prefixTooltip2">前缀提示</vxe-button>
      <vxe-button prefix-icon="vxe-icon-add" :suffix-tooltip="suffixTooltip2">后缀提示</vxe-button>
    </p>
    <p>
      <vxe-button suffix-icon="vxe-icon-add" :prefix-tooltip="prefixTooltip3">前缀提示</vxe-button>
      <vxe-button suffix-icon="vxe-icon-add" :suffix-tooltip="suffixTooltip3">后缀提示</vxe-button>
    </p>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeButtonPropTypes } from 'vxe-pc-ui'

const prefixTooltip1 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-warning-circle-fill'
})

const suffixTooltip1 = reactive<VxeButtonPropTypes.SuffixTooltip>({
  content: '提示内容222',
  icon: 'vxe-icon-warning-triangle-fill'
})

const prefixTooltip2 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-warning-circle-fill'
})

const suffixTooltip2 = reactive<VxeButtonPropTypes.SuffixTooltip>({
  content: '提示内容222',
  icon: 'vxe-icon-warning-triangle-fill'
})

const prefixTooltip3 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '点击查看官网：<a href="https://vxetable.cn/" style="color: #ffffff;">vxe-table</a>',
  icon: 'vxe-icon-warning-circle-fill',
  useHtml: true
})

const suffixTooltip3 = reactive<VxeButtonPropTypes.SuffixTooltip>({
  content: '点击查看官网：<a href="https://vxetable.cn/" style="color: #ffffff;">vxe-table</a>',
  icon: 'vxe-icon-warning-triangle-fill',
  useHtml: true
})
</script>
```

**文本按钮的前后缀提示**：通过 `mode` 设置显示模式，通过 `prefix-tooltip` 设置前缀提示

```vue
<template>
  <div>
    <p>
      <vxe-button mode="text" :prefix-tooltip="prefixTooltip1">前缀提示</vxe-button>
      <vxe-button mode="text" :suffix-tooltip="suffixTooltip1">后缀提示</vxe-button>
    </p>
    <p>
      <vxe-button mode="text" prefix-icon="vxe-icon-add" :prefix-tooltip="prefixTooltip2">前缀提示</vxe-button>
      <vxe-button mode="text" prefix-icon="vxe-icon-add" :suffix-tooltip="suffixTooltip2">后缀提示</vxe-button>
    </p>
    <p>
      <vxe-button mode="text" suffix-icon="vxe-icon-add" :prefix-tooltip="prefixTooltip3">前缀提示</vxe-button>
      <vxe-button mode="text" suffix-icon="vxe-icon-add" :suffix-tooltip="suffixTooltip3">后缀提示</vxe-button>
    </p>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeButtonPropTypes } from 'vxe-pc-ui'

const prefixTooltip1 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-warning-circle-fill'
})

const suffixTooltip1 = reactive<VxeButtonPropTypes.SuffixTooltip>({
  content: '提示内容222',
  icon: 'vxe-icon-warning-triangle-fill'
})

const prefixTooltip2 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-warning-circle-fill'
})

const suffixTooltip2 = reactive<VxeButtonPropTypes.SuffixTooltip>({
  content: '提示内容222',
  icon: 'vxe-icon-warning-triangle-fill'
})

const prefixTooltip3 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '点击查看官网：<a href="https://vxetable.cn/" style="color: #ffffff;">vxe-table</a>',
  icon: 'vxe-icon-warning-circle-fill',
  useHtml: true
})

const suffixTooltip3 = reactive<VxeButtonPropTypes.SuffixTooltip>({
  content: '点击查看官网：<a href="https://vxetable.cn/" style="color: #ffffff;">vxe-table</a>',
  icon: 'vxe-icon-warning-triangle-fill',
  useHtml: true
})
</script>
```

### 7. 加载中

**加载中**：通过 `loading` 开启加载状态

```vue
<template>
  <div>
    <vxe-button mode="text" content="默认颜色" loading></vxe-button>
    <vxe-button mode="text" status="primary" content="主要颜色" loading></vxe-button>
    <vxe-button mode="text" status="success" content="成功颜色" loading></vxe-button>
    <vxe-button mode="text" status="info" content="信息颜色" loading></vxe-button>
    <vxe-button mode="text" status="warning" content="警告颜色" loading></vxe-button>
    <vxe-button mode="text" status="error" content="错误颜色" loading></vxe-button>
  </div>
</template>
```

**普通按钮的加载状态**：通过 `loading` 开启加载状态

```vue
<template>
  <div>
    <vxe-button content="默认颜色" loading></vxe-button>
    <vxe-button status="primary" content="主要颜色" loading></vxe-button>
    <vxe-button status="success" content="成功颜色" loading></vxe-button>
    <vxe-button status="info" content="信息颜色" loading></vxe-button>
    <vxe-button status="warning" content="警告颜色" loading></vxe-button>
    <vxe-button status="error" content="错误颜色" loading></vxe-button>
  </div>
</template>
```

### 8. 路由模式

**路由模式**：通过 `router-link` 设置路由参数进行跳转

```vue
<template>
  <div>
    <vxe-button :router-link="{name: 'StartUIInstall'}">点击跳转</vxe-button>
    <vxe-button :router-link="{name: 'StartUIInstall'}" icon="vxe-icon-file" status="primary">点击跳转</vxe-button>
  </div>
</template>
```

**文本模式**：演示 `button` 的文本模式

```vue
<template>
  <div>
    <vxe-button mode="text" :router-link="{name: 'StartUIInstall'}">点击跳转</vxe-button>
    <vxe-button mode="text" :router-link="{name: 'StartUIInstall'}" icon="vxe-icon-file" status="primary">点击跳转</vxe-button>
  </div>
</template>
```

### 9. 按钮组

**按钮组**：通过 `mode` 设置显示模式

```vue
<template>
  <div>
    <p>
      <vxe-button-group mode="text">
        <vxe-button content="文本按钮1"></vxe-button>
        <vxe-button content="文本按钮2"></vxe-button>
        <vxe-button content="文本按钮3"></vxe-button>
      </vxe-button-group>
    </p>
    <p>
      <vxe-button-group mode="text" status="primary">
        <vxe-button content="文本按钮1"></vxe-button>
        <vxe-button content="文本按钮2"></vxe-button>
        <vxe-button content="文本按钮3"></vxe-button>
      </vxe-button-group>
    </p>
    <p>
      <vxe-button-group mode="text">
        <vxe-button content="文本按钮1" status="warning"></vxe-button>
        <vxe-button content="文本按钮2" status="success"></vxe-button>
        <vxe-button content="文本按钮3" status="error"></vxe-button>
      </vxe-button-group>
    </p>
  </div>
</template>
```

**圆角按钮组**：通过 `round` 开启圆角样式

```vue
<template>
  <div>
    <p>
      <vxe-button-group>
        <vxe-button content="按钮1"></vxe-button>
        <vxe-button content="按钮2"></vxe-button>
        <vxe-button content="按钮3"></vxe-button>
      </vxe-button-group>
    </p>
    <p>
      <vxe-button-group status="primary">
        <vxe-button content="按钮1"></vxe-button>
        <vxe-button content="按钮2"></vxe-button>
        <vxe-button content="按钮3"></vxe-button>
      </vxe-button-group>
    </p>
    <p>
      <vxe-button-group round>
        <vxe-button content="按钮1" status="warning"></vxe-button>
        <vxe-button content="按钮2" status="success"></vxe-button>
        <vxe-button content="按钮3" status="error"></vxe-button>
      </vxe-button-group>
    </p>
  </div>
</template>
```

**配置式按钮组**：通过 `options` 配置按钮组

```vue
<template>
  <div>
    <p>
      <vxe-button-group mode="text" :options="btnList"></vxe-button-group>
    </p>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonGroupPropTypes } from 'vxe-pc-ui'

const btnList = ref<VxeButtonGroupPropTypes.Options>([
  { content: '按钮1', status: 'warning', name: 1 },
  { content: '按钮1', status: 'success', name: 2 },
  { content: '按钮1', status: 'error', name: 3 }
])
</script>
```

### 10. 排版方式

**排版方式**：通过 `vertical` 设置为垂直排版

```vue
<template>
  <div>
    <div>
      <vxe-button-group>
        <vxe-button content="文本按钮1"></vxe-button>
        <vxe-button content="文本按钮2"></vxe-button>
        <vxe-button content="文本按钮3"></vxe-button>
      </vxe-button-group>
    </div>

    <div>
      <vxe-button-group vertical>
        <vxe-button content="文本按钮1"></vxe-button>
        <vxe-button content="文本按钮2"></vxe-button>
        <vxe-button content="文本按钮3"></vxe-button>
      </vxe-button-group>
    </div>
  </div>
</template>
```

**文本按钮组的纵向排版**：通过 `vertical` 开启纵向排列，通过 `mode` 设置显示模式

```vue
<template>
  <div>
    <div>
      <vxe-button-group mode="text">
        <vxe-button content="文本按钮1"></vxe-button>
        <vxe-button content="文本按钮2"></vxe-button>
        <vxe-button content="文本按钮3"></vxe-button>
      </vxe-button-group>
    </div>

    <div>
      <vxe-button-group mode="text" vertical>
        <vxe-button content="文本按钮1"></vxe-button>
        <vxe-button content="文本按钮2"></vxe-button>
        <vxe-button content="文本按钮3"></vxe-button>
      </vxe-button-group>
    </div>
  </div>
</template>
```

### 11. 对齐方式

**对齐方式**：纵向按钮组中按钮会拉伸至同宽，通过 `align` 参数控制按钮内容的对齐方式

```vue
<template>
  <div>
    <div style="margin-bottom: 12px;">
      <vxe-button-group vertical align="left">
        <vxe-button content="按钮1"></vxe-button>
        <vxe-button content="这是一个较长的按钮"></vxe-button>
        <vxe-button content="按钮3"></vxe-button>
      </vxe-button-group>
    </div>
    <div style="margin-bottom: 12px;">
      <vxe-button-group vertical align="center">
        <vxe-button content="按钮1"></vxe-button>
        <vxe-button content="这是一个较长的按钮"></vxe-button>
        <vxe-button content="按钮3"></vxe-button>
      </vxe-button-group>
    </div>
    <div>
      <vxe-button-group vertical align="right">
        <vxe-button content="按钮1"></vxe-button>
        <vxe-button content="这是一个较长的按钮"></vxe-button>
        <vxe-button content="按钮3"></vxe-button>
      </vxe-button-group>
    </div>
  </div>
</template>
```

**按钮的对齐方式**：通过 `align` 设置按钮自身的对齐方式，配合固定宽度展示效果

```vue
<template>
  <div>
    <div style="margin-bottom: 12px;">
      <vxe-button align="left" style="width: 200px;" content="左对齐"></vxe-button>
    </div>
    <div style="margin-bottom: 12px;">
      <vxe-button align="center" style="width: 200px;" content="居中对齐"></vxe-button>
    </div>
    <div>
      <vxe-button align="right" style="width: 200px;" content="右对齐"></vxe-button>
    </div>
  </div>
</template>
```

### 12. 表单按钮

**表单按钮**：`type` 参数为 submit、reset 时按钮作为表单按钮，点击会触发表单的提交、重置事件

```vue
<template>
  <div>
    <form @submit.prevent="submitEvent" @reset.prevent="resetEvent">
      <div style="margin-bottom: 12px;">
        <vxe-input v-model="inputVal" placeholder="请输入内容"></vxe-input>
      </div>
      <vxe-button type="submit" status="primary" content="提交"></vxe-button>
      <vxe-button type="reset" content="重置"></vxe-button>
    </form>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI } from 'vxe-pc-ui'

const inputVal = ref('')

const submitEvent = () => {
  VxeUI.modal.message({ content: `提交了表单：${inputVal.value || '（空）'}`, status: 'success' })
}

const resetEvent = () => {
  inputVal.value = ''
  VxeUI.modal.message({ content: '重置了表单', status: 'info' })
}
</script>
```

### 13. 下拉按钮

#### 下拉按钮

**下拉按钮**：通过 `options` 设置选项配置

```vue
<template>
  <div>
    <vxe-button :options="downBtns" @dropdown-click="dropdownClickEvent">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeButtonPropTypes, VxeButtonEvents } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])

const dropdownClickEvent: VxeButtonEvents.DropdownClick = (params) => {
  VxeUI.modal.message({
    content: `点击了 ${params.name}`
  })
}
</script>
```

**文本模式下拉按钮**：通过 `options` 设置选项配置，通过 `mode` 设置显示模式

```vue
<template>
  <div>
    <vxe-button mode="text" :options="downBtns" @dropdown-click="dropdownClickEvent">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeButtonPropTypes, VxeButtonEvents } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])

const dropdownClickEvent: VxeButtonEvents.DropdownClick = (params) => {
  VxeUI.modal.message({
    content: `点击了 ${params.name}`
  })
}
</script>
```

**不显示下拉图标**：通过 `show-dropdown-icon` 设置是否显示下拉按钮图标

```vue
<template>
  <div>
    <vxe-button mode="text" :options="downBtns" :show-dropdown-icon="false" @dropdown-click="dropdownClickEvent">...</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeButtonPropTypes, VxeButtonEvents } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])

const dropdownClickEvent: VxeButtonEvents.DropdownClick = (params) => {
  VxeUI.modal.message({
    content: `点击了 ${params.name}`
  })
}
</script>
```

**自定义下拉图标**：通过 `dropdown-open-icon`、`dropdown-close-icon` 自定义下拉图标

```vue
<template>
  <div>
    <vxe-button :options="downBtns" dropdown-open-icon="vxe-icon-caret-up" dropdown-close-icon="vxe-icon-caret-down" @dropdown-click="dropdownClickEvent">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeButtonPropTypes, VxeButtonEvents } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])

const dropdownClickEvent: VxeButtonEvents.DropdownClick = (params) => {
  VxeUI.modal.message({
    content: `点击了 ${params.name}`
  })
}
</script>
```

#### 状态颜色

**状态颜色**：演示 `button` 的状态颜色

```vue
<template>
  <div>
    <vxe-button status="primary" :options="downBtns">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1', status: 'warning' },
  { name: '2', content: '下拉按钮2', status: 'error' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

**文本按钮的状态颜色**：通过 `mode` 设置显示模式，通过 `status` 设置状态颜色

```vue
<template>
  <div>
    <vxe-button mode="text" status="primary" :options="downBtns">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1', status: 'warning' },
  { name: '2', content: '下拉按钮2', status: 'error' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

#### 触发方式

**触发方式**：Hover 方式触发

```vue
<template>
  <div>
    <vxe-button trigger="hover" :options="downBtns">Hover 触发</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

**点击触发**：通过 `trigger` 设置触发方式

```vue
<template>
  <div>
    <vxe-button trigger="click" :options="downBtns">点击触发</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

**手动触发**：通过 `trigger` 设置触发方式

```vue
<template>
  <div>
    <vxe-button ref="buttonRef" trigger="manual" :options="downBtns">手动模式</vxe-button>
    <vxe-button @click="openEvent">打开</vxe-button>
    <vxe-button @click="closeEvent">关闭</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonInstance, VxeButtonPropTypes } from 'vxe-pc-ui'

const buttonRef = ref<VxeButtonInstance>()

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])

const openEvent = () => {
  const $button = buttonRef.value
  if ($button) {
    $button.openPanel()
  }
}

const closeEvent = () => {
  const $button = buttonRef.value
  if ($button) {
    $button.closePanel()
  }
}
</script>
```

#### 提示图标

**提示图标**：演示 `button` 的前缀、后缀提示图标

```vue
<template>
  <div>
    <vxe-button status="primary" :options="downBtns" :prefix-tooltip="prefixTooltip1">下拉按钮+前缀图标</vxe-button>
    <vxe-button status="primary" :options="downBtns" :suffix-tooltip="suffixTooltip1">下拉按钮+后缀图标</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const prefixTooltip1 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-user-fill'
})

const suffixTooltip1 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-user-fill'
})

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

**文本按钮的提示图标**：通过 `mode` 设置显示模式，通过 `prefix-tooltip`、`suffix-tooltip` 设置前缀、后缀提示图标

```vue
<template>
  <div>
    <vxe-button mode="text" status="primary" :options="downBtns" :prefix-tooltip="prefixTooltip1">下拉按钮+前缀图标</vxe-button>
    <vxe-button mode="text" status="primary" :options="downBtns" :suffix-tooltip="suffixTooltip1">下拉按钮+后缀图标</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const prefixTooltip1 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-user-fill'
})

const suffixTooltip1 = reactive<VxeButtonPropTypes.PrefixTooltip>({
  content: '提示内容111',
  icon: 'vxe-icon-user-fill'
})

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1', status: 'warning' },
  { name: '2', content: '下拉按钮2', status: 'error' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

#### 固定方向

**固定方向**：通过 `placement` 设置弹出方向

```vue
<template>
  <div>
    <vxe-button :options="downBtns" placement="top">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

**文本模式的固定方向**：通过 `placement` 设置弹出方向，通过 `mode` 设置显示模式

```vue
<template>
  <div>
    <vxe-button mode="text" :options="downBtns" placement="top">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

**弹出面板配置**：通过 `popup-config` 配置弹出面板，示例设置弹出方向为 top 并自定义面板类名

```vue
<template>
  <div>
    <vxe-button :options="downBtns" :popup-config="popupConfig">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])

const popupConfig = ref<VxeButtonPropTypes.PopupConfig>({
  placement: 'top',
  className: 'demo-dropdown-panel'
})
</script>

<style lang="scss" scoped>
:deep(.demo-dropdown-panel) {
  min-width: 200px;
}
</style>
```

#### 下拉面板挂载 Body

**下拉面板挂载 Body**：通过 `transfer` 开启挂载到 Body

```vue
<template>
  <div>
    <vxe-button :options="downBtns" transfer>下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

**文本按钮挂载 Body**：通过 `mode` 设置显示模式，通过 `transfer` 开启挂载到 Body

```vue
<template>
  <div>
    <vxe-button mode="text" :options="downBtns" transfer>下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1' },
  { name: '2', content: '下拉按钮2' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-button @dropdown-click="dropdownClickEvent">
      <template #default>下拉按钮</template>
      <template #dropdowns>
        <vxe-button name="1" mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button name="2" mode="text" content="下拉按钮2"></vxe-button>
        <vxe-button name="3" mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { VxeUI, VxeButtonEvents } from 'vxe-pc-ui'

const dropdownClickEvent: VxeButtonEvents.DropdownClick = (params) => {
  VxeUI.modal.message({
    content: `点击了 ${params.name}`
  })
}
</script>
```

**文本模式的插槽模板**：通过 `mode` 设置显示模式

```vue
<template>
  <div>
    <vxe-button mode="text" @dropdown-click="dropdownClickEvent">
      <template #default>下拉按钮</template>
      <template #dropdowns>
        <vxe-button name="1" mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button name="2" mode="text" content="下拉按钮2"></vxe-button>
        <vxe-button name="3" mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { VxeUI, VxeButtonEvents } from 'vxe-pc-ui'

const dropdownClickEvent: VxeButtonEvents.DropdownClick = (params) => {
  VxeUI.modal.message({
    content: `点击了 ${params.name}`
  })
}
</script>
```

#### 权限码

**权限码**：会根据权限自动隐藏

**权限控制**：查看全局权限控制

```vue
<template>
  <div>
    <vxe-button permission-code="HomePage" :options="downBtns">下拉按钮</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonPropTypes } from 'vxe-pc-ui'

const downBtns = ref<VxeButtonPropTypes.Options>([
  { name: '1', content: '下拉按钮1', permissionCode: 'UserManagePage' },
  { name: '2', content: '下拉按钮2（无权限显示）', permissionCode: 'UserDownloadPage' },
  { name: '3', content: '下拉按钮3' }
])
</script>
```

### 14. 禁用

**禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <p>
      <vxe-button content="默认禁用颜色" disabled></vxe-button>
      <vxe-button status="primary" content="主要禁用颜色" disabled></vxe-button>
      <vxe-button status="success" content="成功禁用颜色" disabled></vxe-button>
      <vxe-button status="info" content="信息禁用颜色" disabled></vxe-button>
      <vxe-button status="warning" content="警告禁用颜色" disabled></vxe-button>
      <vxe-button status="error" content="错误禁用颜色" disabled></vxe-button>
    </p>
    <p>
      <vxe-button mode="text" content="默认禁用颜色" disabled></vxe-button>
      <vxe-button mode="text" status="primary" content="主要禁用颜色" disabled></vxe-button>
      <vxe-button mode="text" status="success" content="成功禁用颜色" disabled></vxe-button>
      <vxe-button mode="text" status="info" content="信息禁用颜色" disabled></vxe-button>
      <vxe-button mode="text" status="warning" content="警告禁用颜色" disabled></vxe-button>
      <vxe-button mode="text" status="error" content="错误禁用颜色" disabled></vxe-button>
    </p>
  </div>
</template>
```

**下拉按钮的禁用状态**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-button disabled transfer>
      <template #default>禁用状态</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮2"></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>

    <vxe-button transfer>
      <template #default>禁用选项</template>
      <template #dropdowns>
        <vxe-button mode="text" content="下拉按钮1"></vxe-button>
        <vxe-button mode="text" content="下拉按钮2" disabled></vxe-button>
        <vxe-button mode="text" content="下拉按钮3"></vxe-button>
      </template>
    </vxe-button>
  </div>
</template>
```

### 15. 使用右键菜单

**使用右键菜单**：演示 `button` 的使用右键菜单

```vue
<template>
  <div>
    <vxe-button status="primary" @contextmenu="showMenuEvent">弹出右键菜单</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { VxeUI, VxeButtonEvents } from 'vxe-pc-ui'

const showMenuEvent: VxeButtonEvents.Contextmenu = ({ $event }) => {
  VxeUI.contextMenu.openByEvent($event, {
    options: [
      [
        { code: '11', name: '新增' },
        { code: '22', name: '删除' },
        {
          code: '33',
          name: '审批',
          children: [
            { code: '44', name: '通过' },
            { code: '55', name: '不通过' }
          ]
        },
        { code: '66', name: '查看' }
      ],
      [
        {
          code: '111',
          name: '更多操作',
          children: [
            { code: '113', name: '编辑' },
            { code: '114', name: '取消' }
          ]
        },
        { code: '110', name: '驳回' }
      ]
    ],
    events: {
      optionClick ({ option }) {
        VxeUI.modal.message({
          content: `点击了 ${option.code}`,
          status: 'success'
        })
      }
    }
  })
}
</script>
```

### 16. 权限码

**权限码**：会根据权限自动隐藏

**权限控制**：查看全局权限控制

```vue
<template>
  <div>
    <p>
      <vxe-button mode="text" permission-code="HomePage">文本按钮</vxe-button>
    </p>
    <p>
      <vxe-button permission-code="UserManagePage">普通按钮</vxe-button>
    </p>
    <p>
      <vxe-button-group :options="btnList" permission-code="HomePage"></vxe-button-group>
    </p>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonGroupPropTypes } from 'vxe-pc-ui'

const btnList = ref<VxeButtonGroupPropTypes.Options>([
  { content: '按钮1', status: 'warning', name: 1, permissionCode: 'HomePage' },
  { content: '按钮1（无权限显示）', status: 'success', name: 2, permissionCode: 'UserDownloadPage' },
  { content: '按钮1', status: 'error', name: 3, permissionCode: 'UserManagePage' }
])
</script>
```

### 17. 其他

**其他**：通过 `shadow` 设置按钮阴影

```vue
<template>
  <div>
    <div>
      <vxe-button shadow content="默认颜色"></vxe-button>
      <vxe-button shadow status="primary" content="主要颜色"></vxe-button>
      <vxe-button shadow status="success" content="成功颜色"></vxe-button>
      <vxe-button shadow status="warning" content="警告颜色"></vxe-button>
      <vxe-button shadow status="error" content="错误颜色"></vxe-button>
    </div>
    <div style="margin-top: 16px;">
      <vxe-button shadow round content="圆角"></vxe-button>
      <vxe-button shadow circle prefix-icon="vxe-icon-add"></vxe-button>
    </div>
  </div>
</template>
```

**原生标题与自定义类名**：`title` 设置原生标题提示，`class-name` 设置自定义类名

```vue
<template>
  <div>
    <div>
      <vxe-button title="这是原生标题提示" content="title 参数"></vxe-button>
    </div>
    <div style="margin-top: 16px;">
      <vxe-button class-name="demo-custom-button" content="自定义类名"></vxe-button>
      <vxe-button class-name="demo-custom-button" status="primary" content="主要颜色"></vxe-button>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.demo-custom-button {
  border-style: dashed;
}
</style>
```

**鼠标移入移出事件**：鼠标移入、移出按钮会触发 `mouseenter`、`mouseleave` 事件

```vue
<template>
  <div>
    <vxe-button content="鼠标移入移出" @mouseenter="mouseenterEvent" @mouseleave="mouseleaveEvent"></vxe-button>
    <span style="margin-left: 12px;">{{ statusText }}</span>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const statusText = ref('')

const mouseenterEvent = () => {
  statusText.value = '鼠标移入了按钮'
}

const mouseleaveEvent = () => {
  statusText.value = '鼠标移出了按钮'
}
</script>
```

**焦点控制**：调用 `focus`、`blur` 方法控制按钮焦点

```vue
<template>
  <div>
    <vxe-button ref="buttonRef" content="焦点按钮"></vxe-button>
    <div style="margin-top: 12px;">
      <vxe-button status="primary" content="聚焦" @click="focusEvent"></vxe-button>
      <vxe-button status="warning" content="失焦" @click="blurEvent"></vxe-button>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeButtonInstance } from 'vxe-pc-ui'

const buttonRef = ref<VxeButtonInstance>()

const focusEvent = () => {
  const $button = buttonRef.value
  if ($button) {
    $button.focus()
  }
}

const blurEvent = () => {
  const $button = buttonRef.value
  if ($button) {
    $button.blur()
  }
}
</script>
```

## 扩展插件（官方）

官方扩展插件示例取自官方文档仓库 `other4`，按目标组件归集；每个插件先给出安装要点，再按官方导航分组给出场景示例。示例一律照抄官方编译产物（TS 版），不重写语法。

### 使用第三方 iconfont 图标（other-iconfont）

#### Font class

**button**

支持使用任意第三方字体图标，例如 iconfont ，在官网创建图标后，引入对应的 Font class 的 css 文件。

```vue
<template>
  <div>
    <div>
      <vxe-button mode="text" icon="mytesticonfont mytest-customer-outline"></vxe-button>
      <vxe-button mode="text" status="primary" icon="mytesticonfont mytest-assets"></vxe-button>
      <vxe-button mode="text" status="success" icon="mytesticonfont mytest-link"></vxe-button>
      <vxe-button mode="text" status="info" icon="mytesticonfont mytest-calendar"></vxe-button>
      <vxe-button mode="text" status="warning" icon="mytesticonfont mytest-search">按钮1</vxe-button>
      <vxe-button mode="text" status="error" icon="mytesticonfont mytest-Telephone">按钮2</vxe-button>
    </div>

    <div>
      <vxe-button icon="mytesticonfont mytest-customer-outline"></vxe-button>
      <vxe-button status="primary" icon="mytesticonfont mytest-assets"></vxe-button>
      <vxe-button status="success" icon="mytesticonfont mytest-link"></vxe-button>
      <vxe-button status="info" icon="mytesticonfont mytest-calendar"></vxe-button>
      <vxe-button status="warning" icon="mytesticonfont mytest-search">按钮1</vxe-button>
      <vxe-button status="error" icon="mytesticonfont mytest-Telephone">按钮2</vxe-button>
    </div>
  </div>
</template>
```

#### Symbol

**button**

支持使用任意第三方字体图标，例如 iconfont ，在官网创建图标后，引入对应的 Symbol 的 js 文件。

```vue
<template>
  <div>
    <div>
      <vxe-button mode="text" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-customer-outline' }}"></vxe-button>
      <vxe-button mode="text" status="primary" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-assets' }}"></vxe-button>
      <vxe-button mode="text" status="success" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-link' }}"></vxe-button>
      <vxe-button mode="text" status="info" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-calendar' }}"></vxe-button>
      <vxe-button mode="text" status="warning" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-search' }}">按钮1</vxe-button>
      <vxe-button mode="text" status="error" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-Telephone' }}">按钮2</vxe-button>
    </div>

    <div>
      <vxe-button :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-customer-outline' }}"></vxe-button>
      <vxe-button status="primary" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-assets' }}"></vxe-button>
      <vxe-button status="success" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-link' }}"></vxe-button>
      <vxe-button status="info" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-calendar' }}"></vxe-button>
      <vxe-button status="warning" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-search' }}">按钮1</vxe-button>
      <vxe-button status="error" :icon-render="{name: 'MytestIconfontSymbol', props: { name: 'mytest-Telephone' }}">按钮2</vxe-button>
    </div>
  </div>
</template>
```

## API

### vxe-button Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| content | string |  |  |  | 内容（支持开启国际化） |  |
| mode | string | 默认 button，继承 button-group.mode | text,button |  | 按钮模式，支持文本和按钮 |  |
| title | string |  |  |  | 标题 |  |
| type | string |  | submit,reset |  | 原生按钮类型 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| name | string \| number |  |  |  | 用来标识这一项 |  |
| icon | string |  |  |  | 前缀图标，参数 prefix-icon 的简写 |  |
| icon-render | VxeButtonPropTypes.IconRender |  |  | 4.7.4 | 前缀图标，参数 prefix-render 的简写 |  |
| icon-render.name | string |  |  |  | 渲染器名称 |  |
| icon-render.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |  |
| icon-render.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |  |
| prefix-icon | string |  |  | 4.6.42 | 前缀图标 |  |
| prefix-render | VxeButtonPropTypes.PrefixRender |  |  | 4.7.4 | 前缀图标渲染器配置项 |  |
| prefix-render.name | string |  |  |  | 渲染器名称 |  |
| prefix-render.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |  |
| prefix-render.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |  |
| prefix-tooltip | VxeButtonPropTypes.PrefixTooltip |  |  | 4.9.16 | 前缀提示 |  |
| prefix-tooltip.icon | string |  |  |  | 图标 |  |
| prefix-tooltip.iconStatus | string |  | primary, success, info, warning, error |  | 图标状态 |  |
| prefix-tooltip.content | string |  |  |  | 提示内容 |  |
| prefix-tooltip.theme | string | dark | light,dark |  | 主题颜色 |  |
| prefix-tooltip.enterable | boolean | false |  |  | 鼠标是否可进入到 tooltip 中 |  |
| prefix-tooltip.useHTML | boolean | false |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |  |
| suffix-icon | string |  |  | 4.6.42 | 后缀图标 |  |
| suffix-render | VxeButtonPropTypes.SuffixRender |  |  | 4.7.4 | 前缀图标渲染器配置项 |  |
| suffix-render.name | string |  |  |  | 渲染器名称 |  |
| suffix-render.props |  |  |  |  | 渲染的参数（请查看对应组件的 Props） |  |
| suffix-render.events |  |  |  |  | 渲染组件的事件（请查看对应组件的 Events） |  |
| suffix-tooltip | VxeButtonPropTypes.SuffixTooltip |  |  | 4.9.16 | 后缀提示 |  |
| suffix-tooltip.icon | string |  |  |  | 图标 |  |
| suffix-tooltip.iconStatus | string |  | primary, success, info, warning, error |  | 图标状态 |  |
| suffix-tooltip.content | string |  |  |  | 提示内容 |  |
| suffix-tooltip.theme | string | dark | light,dark |  | 主题颜色 |  |
| suffix-tooltip.enterable | boolean | false |  |  | 鼠标是否可进入到 tooltip 中 |  |
| suffix-tooltip.useHTML | boolean | false |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |  |
| round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| status | string | 继承 button-group.status | primary, success, info, warning, error |  | 按钮的状态 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| permission-code | string |  |  | 4.0.40 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |
| router-link | {name,query,params} |  |  | 4.0.89 | 对应 vue-router 路由配置 |  |
| class-name | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| popup-class-name | string \| (({}) => string) |  |  |  | 不建议使用，请使用 popup-config.className | ⚠️不建议使用 |
| loading | boolean | false |  |  | 是否加载中 |  |
| placement | string | bottom | top, bottom |  | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| destroy-on-close | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| trigger | string | hover | manual,hover,click | 4.0.79 | 触发方式 |  |
| z-index | number |  |  | 4.9.21 | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| popup-config | VxeButtonPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |  |
| popup-config.placement | string | bottom | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |  |
| show-dropdown-icon | boolean | true |  | 4.11.31 | 是否显示下拉按钮的图标 |  |
| dropdown-open-icon | string |  |  | 4.18.3 | 自定义下拉按钮打开时的图标 |  |
| dropdown-close-icon | string |  |  | 4.18.3 | 自定义下拉按钮关闭时的图标 |  |
| transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  | 不建议使用，请使用 popup-config.transfer | ⚠️不建议使用 |
| options | array |  |  | 4.6.6 | 下拉按钮列表 |  |
| options[].content | string |  |  |  | 内容（支持开启国际化） |  |
| options[].mode | string |  | text,button |  | 按钮模式，支持文本和按钮 |  |
| options[].title | string |  |  |  | 标题 |  |
| options[].type | string |  | submit,reset |  | 原生按钮类型 |  |
| options[].name | string \| number |  |  |  | 用来标识这一项 |  |
| options[].icon | string |  |  |  | 图标 |  |
| options[].round | boolean |  |  |  | 圆角边框 |  |
| options[].circle | boolean |  |  |  | 圆角按钮 |  |
| options[].status | string |  | primary, success, info, warning, error |  | 按钮的状态 |  |
| options[].disabled | boolean | false |  |  | 是否禁用 |  |
| options[].permissionCode | string |  |  |  | 权限码 |  |
| options[].routerLink | {name,query,params} |  |  |  | 对应 vue-router 路由配置 |  |
| options[].className | string \| (({}) => string) |  |  |  | 附加 className |  |
| options[].loading | boolean | false |  |  | 是否加载中 |  |

### vxe-button Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 按钮内容 |
| icon |  | {} |  |  | 被 prefix 替换 |
| prefix |  | {} |  | 4.6.42 | 自定义前缀模板 |
| suffix |  | {} |  | 4.6.42 | 自定义后缀模板 |
| dropdowns |  | {} |  |  | 下拉按钮 |

### vxe-button Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { $event } |  |  | 在单击按钮时触发该事件 |
| dropdown-click |  | { name, option, $event } |  |  | 下拉列表按钮点击时会触发该事件 |

### vxe-button Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| focus() | Promise |  |  |  | 使按钮获取焦点 |
| blur() | Promise |  |  |  | 使按钮失去焦点 |

### vxe-button-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| mode | string | button | text,button |  | 按钮模式，支持文本和按钮 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| status | string |  | primary, success, info, warning, error |  | 按钮的状态 |  |
| round | boolean | false |  |  | 圆角边框 |  |
| circle | boolean | false |  |  | 圆角按钮 |  |
| vertical | boolean | false |  | 4.3.62 | 使用垂直布局 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| permission-code | string |  |  | 4.0.40 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |
| class-name | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| options | array |  |  |  | 按钮列表 |  |
| options[].content | string |  |  |  |  |  |
| options[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| options[].title | string |  |  |  |  |  |
| options[].type | string |  | submit,reset |  |  |  |
| options[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| options[].name | string \| number |  |  |  |  |  |
| options[].icon | string |  |  |  |  |  |
| options[].iconRender |  |  |  |  |  |  |
| options[].iconRender.name | string |  |  |  |  |  |
| options[].iconRender.props |  |  |  |  |  |  |
| options[].iconRender.events |  |  |  |  |  |  |
| options[].prefixIcon | string |  |  |  |  |  |
| options[].prefixRender |  |  |  |  |  |  |
| options[].prefixRender.name | string |  |  |  |  |  |
| options[].prefixRender.props |  |  |  |  |  |  |
| options[].prefixRender.events |  |  |  |  |  |  |
| options[].prefixTooltip |  |  |  |  |  |  |
| options[].prefixTooltip.icon | string |  |  |  |  |  |
| options[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| options[].prefixTooltip.content | string |  |  |  |  |  |
| options[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| options[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| options[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| options[].suffixIcon | string |  |  |  |  |  |
| options[].suffixRender |  |  |  |  |  |  |
| options[].suffixRender.name | string |  |  |  |  |  |
| options[].suffixRender.props |  |  |  |  |  |  |
| options[].suffixRender.events |  |  |  |  |  |  |
| options[].suffixTooltip |  |  |  |  |  |  |
| options[].suffixTooltip.icon | string |  |  |  |  |  |
| options[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| options[].suffixTooltip.content | string |  |  |  |  |  |
| options[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| options[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| options[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| options[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| options[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| options[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| options[].disabled | boolean | false |  |  |  |  |
| options[].permissionCode | string |  |  |  |  |  |
| options[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  |  |  |  |
| options[].routerLink | {name,query,params} |  |  |  |  |  |
| options[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| options[].loading | boolean | false |  |  |  |  |
| options[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| options[].zIndex | number |  |  |  |  | ⚠️不建议使用 |
| options[].showDropdownIcon | boolean | true |  |  |  |  |
| options[].dropdownOpenIcon | string |  |  |  |  |  |
| options[].dropdownCloseIcon | string |  |  |  |  |  |

### vxe-button-group Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { option, name, $event } |  |  | 在单击按钮时触发该事件 |

## 已知差异

- 官方示例使用 `shadow` 属性设置按钮阴影，API 表未列出该属性，以示例为准。
- 官方示例使用 `mouseenter`、`mouseleave`、`contextmenu` 事件（右键菜单场景配合 `VxeUI.contextMenu.openByEvent`），API Events 表仅列出 `click`、`dropdown-click`，以示例为准。
- 下拉按钮手动模式（`trigger="manual"`）示例调用 `openPanel()`、`closePanel()` 方法，API Methods 表仅列出 `focus()`、`blur()`，以示例为准。
- API 表列出 `prefix-tooltip.useHTML`、`suffix-tooltip.useHTML`，官方示例代码中写为 `useHtml`，以示例为准。
