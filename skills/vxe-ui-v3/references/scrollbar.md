---
name: vxe-scrollbar
description: 基于 vxe-pc-ui 3.x（Vue 2）滚动条组件代码。当用户要求使用 vxe-scrollbar 创建自定义滚动条容器时使用，支持容器宽高（width、height）、原生滚动条（native）、自动隐藏（autoHide）、悬浮叠加滚动条（fluentOverlay）、内边距（padding）、横向/纵向滚动条的宽度、位置、显隐与边界阈值（xConfig、yConfig）、滚动事件（scroll）、边界阈值加载更多（threshold 配合 scroll-boundary 事件）、加载中（loading）及手动滚动（scrollTo 方法）。不适用于表格内滚动（使用 vxe-grid / vxe-table 自带的滚动配置）。
---

# vxe-scrollbar 滚动条

滚动条组件用于创建自定义滚动条容器，通过默认插槽包裹超出容器的内容，支持横向与纵向滚动条配置。

命名约定与易混点：

- `height`、`width` 设置容器宽高，内容超出容器时出现滚动条。
- `native` 设置为原生滚动条；`padding` 设置滚动条是否占用内边距，用于控制滚动条是否悬浮在内容之上。
- `autoHide` 滚动条自动隐藏；`fluentOverlay` 悬浮叠加滚动条，默认细线，鼠标悬浮上去滑块变宽，两者可配合使用。
- `visible` 是否显示（3.20.1）。
- `xConfig` 横向滚动条配置项：`height` 滚动条高度、`position` 显示位置（`top`/`bottom`，默认 `bottom`）、`visible` 是否显示、`autoHide` 自动隐藏、`threshold` 滚动到边界触发 `scroll-boundary` 事件的阈值。
- `yConfig` 纵向滚动条配置项：`width` 滚动条宽度、`position` 显示位置（`left`/`right`，默认 `right`）、`visible` 是否显示、`autoHide` 自动隐藏、`threshold` 滚动到边界触发 `scroll-boundary` 事件的阈值。
- `loading` 设置加载中。
- `scroll` 事件在滚动时触发，`scroll-boundary` 事件在滚动到边界时触发，回调参数含 `direction`、`isTop`、`isBottom`、`isLeft`、`isRight`、`scrollTop`、`scrollLeft` 等；配合 `threshold` 可实现边界加载更多。
- 键盘操作：Arrow Up ↑ / Arrow Down ↓ 匀速向上/向下滚动数据，Arrow Left ← / Arrow Right → 匀速向左/向右滚动数据；Page Up / Page Down 翻页滚动，Spacebar 翻页滚动；Home 滚动到顶部，End 滚动到底部。
- 官方示例使用 scoped 样式 `.my-scrollbar-item`（含 `width: 6000px`）制造内容溢出，是演示滚动条效果所必需的，因此保留。

## 最小示例

通过 `height` 设置容器高度，内容超出容器时出现滚动条：

```vue
<template>
  <div>
    <vxe-scrollbar height="300">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {}
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```

## 关键用法模式

### 1. 基础用法

通过 `height`、`width` 设置容器宽高，内容超出容器时出现滚动条，也可通过键盘匀速或翻页滚动：

```vue
<template>
  <div>
    <vxe-scrollbar height="300">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {}
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 2. 纵向与横向滚动条

纵向滚动条演示内容较短、仅纵向溢出的场景；横向滚动条演示不设置高度、依靠内容横向溢出出现滚动条的场景：

```vue
<template>
  <div>
    <vxe-scrollbar height="300">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>内容 {{ item }}</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {}
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  text-align: center;
}
</style>
```

```vue
<template>
  <div>
    <vxe-scrollbar>
      <div v-for="item in 5" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {}
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 3. 自动隐藏

通过 `auto-hide` 设置滚动条自动隐藏，配合 `vxe-switch` 切换：

```vue
<template>
  <div>
    自动隐藏:<vxe-switch v-model="isAutoHide"></vxe-switch>

    <vxe-scrollbar height="300" :auto-hide="isAutoHide">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      isAutoHide: true
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 4. 滚动条宽度

通过 `xConfig.height` 和 `yConfig.width` 设置任意一个都会同步滚动条宽度和高度，也可单独设置；官方示例配合 `vxe-slider`（`immediate`、`show-tooltip`）实时调整，`padding` 控制边距：

```vue
<template>
  <div>
    滚动条宽度：<vxe-slider v-model="yConfig.width" immediate show-tooltip></vxe-slider>
    边距：<vxe-switch v-model="isPadding"></vxe-switch>

    <vxe-scrollbar height="300" :padding="isPadding" :y-config="yConfig">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeScrollbarPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const yConfig: VxeScrollbarPropTypes.YConfig = {
      width: 6
    }

    return {
      yConfig,
      isPadding: false
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```

```vue
<template>
  <div>
    X：<vxe-slider v-model="xConfig.height" immediate show-tooltip></vxe-slider>
    Y：<vxe-slider v-model="yConfig.width" immediate show-tooltip></vxe-slider>
    边距：<vxe-switch v-model="isPadding"></vxe-switch>

    <vxe-scrollbar height="300" :padding="isPadding" :x-config="xConfig" :y-config="yConfig">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeScrollbarPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const xConfig: VxeScrollbarPropTypes.XConfig = {
      height: 6
    }

    const yConfig: VxeScrollbarPropTypes.YConfig = {
      width: 6
    }

    return {
      xConfig,
      yConfig,
      isPadding: false
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 5. 显示位置

通过 `xConfig.position` 和 `yConfig.position` 设置滚动条显示位置，横向滚动条可选 `top`/`bottom`，纵向滚动条可选 `left`/`right`：

```vue
<template>
  <div>
    X：<vxe-radio-group v-model="xConfig.position">
      <vxe-radio-button checked-value="top" content="top"></vxe-radio-button>
      <vxe-radio-button checked-value="bottom" content="bottom"></vxe-radio-button>
    </vxe-radio-group>
    Y：<vxe-radio-group v-model="yConfig.position">
      <vxe-radio-button checked-value="left" content="left"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="right"></vxe-radio-button>
    </vxe-radio-group>
    边距：<vxe-switch v-model="isPadding"></vxe-switch>

    <vxe-scrollbar height="300" :padding="isPadding" :x-config="xConfig" :y-config="yConfig">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeScrollbarPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const xConfig: VxeScrollbarPropTypes.XConfig = {
      position: 'top'
    }

    const yConfig: VxeScrollbarPropTypes.YConfig = {
      position: 'left'
    }

    return {
      xConfig,
      yConfig,
      isPadding: false
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 6. 禁用滚动条

通过 `xConfig.visible` 和 `yConfig.visible` 来禁用滚动条：

```vue
<template>
  <div>
    X:<vxe-switch v-model="xConfig.visible"></vxe-switch>
    Y:<vxe-switch v-model="yConfig.visible"></vxe-switch>

    <vxe-scrollbar height="300" :x-config="xConfig" :y-config="yConfig">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeScrollbarPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const xConfig: VxeScrollbarPropTypes.XConfig = {
      visible: false
    }

    const yConfig: VxeScrollbarPropTypes.YConfig = {
      visible: false
    }

    return {
      xConfig,
      yConfig
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 7. 原生滚动条

通过 `native` 设置为原生滚动条：

```vue
<template>
  <div>
    <vxe-switch v-model="isNative"></vxe-switch>

    <vxe-scrollbar height="300" :native="isNative">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      isNative: true
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 8. 悬浮滚动条

通过 `fluent-overlay` 启用悬浮叠加滚动条，默认细线，鼠标悬浮上去滑块变宽；也可配合 `auto-hide` 自动隐藏使用：

```vue
<template>
  <div>
    启用:<vxe-switch v-model="isFluentOverlay"></vxe-switch>

    <vxe-scrollbar height="300" :fluent-overlay="isFluentOverlay">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      isFluentOverlay: true
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```

```vue
<template>
  <div>
    <vxe-scrollbar height="300" fluent-overlay auto-hide>
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 9. 内边距

通过 `padding` 设置滚动条是否占用内边距，用于控制滚动条是否悬浮在内容之上：

```vue
<template>
  <div>
    <vxe-switch v-model="isPadding"></vxe-switch>

    <vxe-scrollbar height="300" :padding="isPadding">
      <div v-for="item in 20" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      isPadding: true
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 10. 滚动事件

监听 `scroll` 可以获取滚动信息，回调参数含 `direction`、`isTop`、`isBottom`、`isLeft`、`isRight` 等：

```vue
<template>
  <div>
    <vxe-scrollbar height="300" @scroll="scrollEvent">
      <div v-for="item in rowSize" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeScrollbarDefines } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      rowSize: 20
    }
  },
  methods: {
    scrollEvent (eventParams: VxeScrollbarDefines.ScrollEventParams) {
      console.log(`direction：${eventParams.direction} isTop：${eventParams.isTop} isBottom：${eventParams.isBottom} isLeft：${eventParams.isLeft} isRight：${eventParams.isRight}`)
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 11. 边界阈值与加载更多

通过 `y-config.threshold` 设置阈值，当滚动到边缘指定阈值时触发 `scroll-boundary` 事件，从而实现加载：

```vue
<template>
  <div>
    <vxe-scrollbar height="300" :loading="loading" :y-config="yConfig" @scroll-boundary="scrollBoundaryEvent">
      <div v-for="item in myList" :key="item.id" class="my-scrollbar-item">
        <div>{{ item.name }} 这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeScrollbarPropTypes, VxeScrollbarDefines } from 'vxe-pc-ui'

interface RowVO {
  id: number
  name: string
}

let rowKey = 1000000

export default Vue.extend({
  data () {
    const loading = false
    const myList: RowVO[] = []

    const yConfig: VxeScrollbarPropTypes.YConfig = {
      threshold: 40
    }

    return {
      yConfig,
      loading,
      myList
    }
  },
  created () {
    this.loadList(20)
  },
  methods: {
    loadList (size: number) {
      if (this.loading) {
        return
      }
      // 模拟后端接口
      this.loading = true
      setTimeout(() => {
        const dataList: RowVO[] = []
        for (let i = 0; i < size; i++) {
          rowKey++
          dataList.push({
            id: rowKey,
            name: 'Test' + rowKey
          })
        }
        this.myList = [...this.myList, ...dataList]
        this.loading = false
      }, 300)
    },
    scrollBoundaryEvent (eventParams: VxeScrollbarDefines.ScrollEventParams) {
      console.log(`direction：${eventParams.direction} isTop：${eventParams.isTop} isBottom：${eventParams.isBottom} isLeft：${eventParams.isLeft} isRight：${eventParams.isRight}`)
      switch (eventParams.direction) {
        case 'top':
          console.log('触发顶部阈值范围')
          break
        case 'bottom':
          console.log('触发底部阈值范围')
          this.loadList(20)
          break
        case 'left':
          console.log('触发左侧阈值范围')
          break
        case 'right':
          console.log('触发右侧阈值范围')
          break
      }
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```


### 12. 加载中

设置 `loading` 显示加载中，配合按钮模拟加载不同数量数据：

```vue
<template>
  <div>
    <vxe-button @click="loadList(3)">加载3</vxe-button>
    <vxe-button @click="loadList(5)">加载5</vxe-button>
    <vxe-button @click="loadList(20)">加载20</vxe-button>
    <vxe-button @click="loadList(100)">加载100</vxe-button>
    <vxe-button @click="loadList(500)">加载500</vxe-button>
    <vxe-button @click="loadList(2000)">加载2000</vxe-button>

    <vxe-scrollbar height="300" :loading="loading">
      <div v-for="item in myList" :key="item.id" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface RowVO {
  id: number
  name: string
}

let rowKey = 1000000

export default Vue.extend({
  data () {
    const loading = false
    const myList: RowVO[] = []

    return {
      loading,
      myList
    }
  },
  created () {
    this.loadList(20)
  },
  methods: {
    loadList (size: number) {
      if (this.loading) {
        return
      }
      // 模拟后端接口
      this.loading = true
      setTimeout(() => {
        const dataList: RowVO[] = []
        for (let i = 0; i < size; i++) {
          rowKey++
          dataList.push({
            id: rowKey,
            name: 'Test' + rowKey
          })
        }
        this.myList = dataList
        this.loading = false
      }, 300)
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
}
</style>
```


### 13. 手动滚动

通过组件实例调用 `scrollTo` 方法将滚动条滚动到指定位置，可分别传入 `top`、`left` 或两者：

```vue
<template>
  <div>
    <vxe-button @click="handleScrollLeft(200)">滚动x=200</vxe-button>
    <vxe-button @click="handleScrollLeft(500)">滚动x=500</vxe-button>
    <vxe-button @click="handleScrollTop(100)">滚动y=100</vxe-button>
    <vxe-button @click="handleScrollTop(400)">滚动y=400</vxe-button>
    <vxe-button @click="handleScroll(800, 800)">滚动x=800y=800</vxe-button>

    <vxe-scrollbar ref="scrollbarRef" height="400">
      <div v-for="item in 40" :key="item" class="my-scrollbar-item">
        <div>{{ item }}这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容这是一段很长的内容</div>
      </div>
    </vxe-scrollbar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeScrollbarInstance } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    handleScrollTop (top: number) {
      const $scrollbar = this.$refs.scrollbarRef as VxeScrollbarInstance
      if ($scrollbar) {
        $scrollbar.scrollTo({
          top
        })
      }
    },
    handleScrollLeft (left: number) {
      const $scrollbar = this.$refs.scrollbarRef as VxeScrollbarInstance
      if ($scrollbar) {
        $scrollbar.scrollTo({
          left
        })
      }
    },
    handleScroll (left: number, top: number) {
      const $scrollbar = this.$refs.scrollbarRef as VxeScrollbarInstance
      if ($scrollbar) {
        $scrollbar.scrollTo({
          left,
          top
        })
      }
    }
  }
})
</script>

<style lang="scss" scoped>
.my-scrollbar-item {
  margin: 10px 0;
  line-height: 30px;
  width: 6000px;
}
</style>
```

## API

### vxe-scrollbar Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| id | number \| string | 3.20.0 |  |  | 容器ID |
| view-id | number \| string | 3.20.1 |  |  | 容器视图ID |
| theme | string |  | dark, light | 3.20.7 | 主题色 |
| width | number \| string |  |  |  | 容器宽度 |
| height | number \| string |  |  |  | 容器高度 |
| min-width | number \| string |  |  |  | 容器最小宽度 |
| min-height | number \| string |  |  |  | 容器最小高度 |
| max-width | number \| string |  |  |  | 容器最大宽度 |
| max-height | number \| string |  |  |  | 容器最大高度 |
| loading | boolean | false |  |  | 加载中 |
| native | boolean | false |  |  | 是否原生滚动条 |
| padding | boolean | false |  | 3.19.5 | 滚动条是否需要边距 |
| auto-hide | boolean | false |  | 3.20.1 | 是否自动隐藏 |
| fluent-overlay | boolean | false |  | 3.20.12 | 是否悬浮叠加滚动条，默认细线，鼠标悬浮上去滑块变宽 |
| visible | boolean | true |  | 3.20.1 | 是否显示 |
| x-config | VxeScrollbarPropTypes.XConfig |  |  |  | 横向滚动条配置项 |
| x-config.height | number |  |  |  | 滚动条高度 |
| x-config.autoHide | boolean | false |  |  | 是否自动隐藏 |
| x-config.visible | boolean | true |  |  | 滚动条可视类型 |
| x-config.position | top,bottom | bottom |  | 3.19.5 | 显示位置 |
| x-config.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| y-config | VxeScrollbarPropTypes.YConfig |  |  |  | 纵向滚动条配置项 |
| y-config.width | number |  |  |  | 滚动条宽度 |
| y-config.visible | boolean | true |  |  | 滚动条可视类型 |
| y-config.position | left,right | right |  | 4.19.5 | 显示位置 |
| y-config.autoHide | boolean | false |  |  | 是否自动隐藏 |
| class-name | string |  |  |  | 给容器附加 className |
| view-attrs | string |  |  | 3.19.0 | 给视图元素附加属性 |
| view-style | string |  |  | 3.20.7 | 给视图元素附加样式 |
| view-class-name | string |  |  |  | 给视图附加 className |
| view-inner-class-name | string |  |  |  | 给视图内元素附加 class |

### vxe-scrollbar Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

### vxe-scrollbar Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| scroll |  | { direction, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, clientWidth, clientHeight, scrollHeight, scrollWidth, $event } |  |  | 滚动条滚动时会触发该事件 |
| scroll-boundary |  | { direction, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, clientWidth, clientHeight, scrollHeight, scrollWidth, $event } |  |  | 当滚动条滚动到边界时会触发该事件 |

### vxe-scrollbar Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| setScrollTop(top) | void | top: number |  | 3.19.2 |  |
| setScrollLeft(top) | void | top: number |  | 3.19.2 |  |
| getScrollTop() | number |  |  | 3.19.2 | 获取顶部滚动距离 |
| getScrollLeft() | number |  |  | 3.19.2 | 获取左侧滚动距离 |
| clearScroll() | void |  |  | 3.19.2 | 清除滚动条距离 |
| scrollTo(options) | void | options: ScrollToOptions |  |  |  |
| scrollIntoView() | void |  |  |  | 滚动元素到可见位置 |
| recalculate() | Promise<void> |  |  |  | 重新计算样式（对于某些特殊场景可能会用到，比如更新内容） |
