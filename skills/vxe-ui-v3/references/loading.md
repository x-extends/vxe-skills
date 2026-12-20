---
name: vxe-loading
description: 基于 vxe-pc-ui 3.x（Vue 2）的加载状态代码。当用户要求使用 vxe-loading 显示加载中效果（局部加载、全屏加载、加载文字、加载图标、隐藏图标、加载尺寸、状态颜色、自定义图标/文字/内容插槽）时使用。不适用于进度条、步骤条场景（使用 vxe-progress / vxe-step）。
---

# vxe-loading 加载

加载组件用于在数据请求或处理期间显示加载效果，支持局部加载与全屏加载两种形态。

命名约定与易混点：

- `model-value`（即 `v-model`）控制是否显示加载状态，示例中设置为 `true` 显示加载中。
- `text` 设置加载提示文字；`icon` 设置加载图标，类名用 `vxe-icon-*` 前缀，可附加动画类 `roll`（如 `vxe-icon-indicator roll`），未设置时使用默认图标。
- `show-icon` 控制是否显示图标，设为 `false` 时显示默认加载动画；即使设置了 `icon`，`show-icon` 为 `false` 也不显示图标。
- `status` 控制状态颜色，官方示例演示 `default`、`primary`、`success`、`info`、`warning`、`error` 六种状态，以示例为准。
- `size` 值域 `xlarge/large/default/medium/small/mini`，未设置时使用默认尺寸。
- 自定义加载内容使用 `#icon`、`#text` 插槽，或使用 `#default` 插槽完全替换默认加载效果（官方示例放置 GIF 动画图片）。
- 全屏加载通过 `VxeUI.loading.open()` / `VxeUI.loading.close()` 打开、关闭。
- 局部加载示例统一用 `<div style="height: 200px; position: relative;">` 包裹（尺寸演示为 `height: 120px`），因为 `vxe-loading` 是绝对定位、需要有尺寸的定位父容器。

## 最小示例

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading"></vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法

通过 `v-model` 绑定 `loading` 为 `true` 即可显示加载状态：

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading"></vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 2. 加载文字

通过 `text` 属性设置加载提示文字，未设置时使用默认提示：

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" text="正则加载中，请稍后..."></vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 3. 加载图标

通过 `icon` 属性设置加载图标，未设置时使用默认图标：

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" icon="vxe-icon-indicator roll"></vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 4. 隐藏图标

设置 `:show-icon="false"` 后显示默认加载动画。即使同时设置 `icon`，`show-icon` 为 `false` 时也不显示图标：

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false"></vxe-loading>
    </div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false" icon="vxe-icon-indicator roll"></vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 5. 状态颜色

通过 `status` 属性设置状态颜色，官方示例演示默认、`primary`、`success`、`info`、`warning`、`error` 六种状态：

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading"></vxe-loading>
    </div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" status="primary"></vxe-loading>
    </div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" status="success"></vxe-loading>
    </div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" status="info"></vxe-loading>
    </div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" status="warning"></vxe-loading>
    </div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading" status="error"></vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 6. 尺寸大小

通过 `size` 属性设置尺寸，支持 `xlarge`、`large`、`default`（未设置时）、`medium`、`small`、`mini`，官方示例配合 `:show-icon="false"` 演示各尺寸下的加载动画大小：

```vue
<template>
  <div>
    <div style="height: 120px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false" size="xlarge"></vxe-loading>
    </div>
    <div style="height: 120px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false" size="large"></vxe-loading>
    </div>
    <div style="height: 120px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false"></vxe-loading>
    </div>
    <div style="height: 120px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false" size="medium"></vxe-loading>
    </div>
    <div style="height: 120px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false" size="small"></vxe-loading>
    </div>
    <div style="height: 120px; position: relative;">
      <vxe-loading v-model="loading" :show-icon="false" size="mini"></vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 7. 自定义图标和提示（插槽）

通过 `#icon` 插槽自定义加载图标，通过 `#text` 插槽自定义提示文字：

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading">
        <template #icon>
          <vxe-icon name="indicator" roll></vxe-icon>
        </template>
        <template #text>
          <span>正则加载中，请稍后...</span>
        </template>
      </vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 8. 自定义插槽模板

通过 `#default` 插槽完全自定义加载内容，官方示例显示为图片和提示文字：

```vue
<template>
  <div>
    <div style="height: 200px; position: relative;">
      <vxe-loading v-model="loading">
        <template #default>
          <span>
            <img src="https://vxeui.com/resource/img/546.gif" />
            <div>请稍后...</div>
          </span>
        </template>
      </vxe-loading>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: true
    }
  }
})
</script>
```

### 9. 全屏加载

全屏加载通过 `VxeUI.loading` 全局方法：`VxeUI.loading.open({})` 打开，`VxeUI.loading.close()` 关闭，示例中 1 秒后自动关闭：

```vue
<template>
  <div>
    <p>
      <vxe-button @click="open1Event">加载中</vxe-button>
    </p>
    <p>
      <vxe-button @click="open2Event">自定义文字</vxe-button>
    </p>
    <p>
      <vxe-button @click="open3Event">自定义图标</vxe-button>
    </p>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    open1Event () {
      VxeUI.loading.open()
      setTimeout(() => {
        VxeUI.loading.close()
      }, 1000)
    },
    open2Event () {
      VxeUI.loading.open({
        text: '正则加载中，请稍后...'
      })
      setTimeout(() => {
        VxeUI.loading.close()
      }, 1000)
    },
    open3Event () {
      VxeUI.loading.open({
        icon: 'vxe-icon-indicator roll',
        text: '正则拼命加载中...'
      })
      setTimeout(() => {
        VxeUI.loading.close()
      }, 1000)
    }
  }
})
</script>
```

## API

### vxe-loading Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | boolean |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| icon | string |  |  |  | 图标 |
| text | string | 加载中 |  |  | 内容 |
| status | string |  | info, success, warning, error, loading |  | 状态颜色 |

## 已知差异

- 官方示例使用 `show-icon` 属性控制是否显示加载图标（设为 `false` 时显示默认加载动画），API Props 表未列出该属性，以示例为准。
- 官方示例使用 `#icon`、`#text` 插槽分别自定义加载图标与提示文字，API 表无 Slots 章节，以示例为准。
- 官方示例使用 `#default` 插槽完全自定义加载内容（图片 + 提示文字），API 表无 Slots 章节，以示例为准。
- 官方示例 `status` 使用 `default`、`primary` 值，API 表可选值列为 `info/success/warning/error/loading`，以示例为准。
