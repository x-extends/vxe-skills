---
name: vxe-layout
description: 基于 vxe-pc-ui 3.x（Vue 2）编写页面布局代码。当用户要求使用 vxe-layout-container / vxe-layout-aside / vxe-layout-header / vxe-layout-body / vxe-layout-footer 创建页面布局，设置固定头部尾部（fixed）、侧边栏折叠（collapsed/collapseWidth/collapse-config）、回到顶部按钮（show-backtop/backtop-config）、内边距（padding）、底部对齐（align）或加载中状态（loading）时使用。不适用于行列网格布局场景（使用 vxe-row / vxe-col）。
---

# vxe-layout 页面布局（含 vxe-layout-container/aside/header/body/footer）

命名约定与易混点：

- 布局通过 `vxe-layout-container` 嵌套组合：默认横向布局（侧边栏与内容区左右排布），加 `vertical` 为垂直布局（头部、内容区、底部上下排布）。典型页面结构为外层 container 包含 `vxe-layout-aside` 与内层 vertical container（header/body/footer）。
- `vxe-layout-header` 的 `fixed` 固定在顶部，`vxe-layout-footer` 的 `fixed` 固定在底部；footer 的 `align` 设置底部内容对齐方式。
- `vxe-layout-aside` 的 `width` 设置宽度，`collapsed` 控制折叠，`collapseWidth` 设置折叠后宽度，`collapse-config.animation` 控制折叠动画（3.14.35）；`loading` 显示加载中。
- `vxe-layout-body` 的 `show-backtop`（3.11.29）显示回到顶部按钮，`backtop-config` 配置按钮（circle/icon/content/position/threshold 等）；`backtop`、`backtop-top`（3.11.42）、`backtop-bottom`（3.11.42）插槽自定义回到顶部内容；`loading` 显示加载中。
- `padding` 显示内边距（aside/body 均可设置）；`use-scrollbar` 配合 `scrollbar-config` 使用虚拟滚动条（3.19.1 及以上）；`size` 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container vertical>
      <vxe-layout-header class="bg1">
        <div style="height: 50px">头部</div>
      </vxe-layout-header>

      <vxe-layout-body class="bg3" show-backtop>
        <div style="height: 400px">内容</div>
        <div style="height: 400px">内容</div>
      </vxe-layout-body>
    </vxe-layout-container>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg1 {
  background-color: #a6c9ed;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
.bg4 {
  background-color: #a6c9ed;
}
</style>
```

## 关键用法模式

### 1. 基础布局

`vxe-layout-container` 加 `vertical` 为垂直布局，整个页面不固定、随滚动条滚动：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container vertical>
      <vxe-layout-header class="bg1">
        <div style="height: 50px">头部</div>
      </vxe-layout-header>

      <vxe-layout-body class="bg3" show-backtop>
        <div style="height: 400px">内容</div>
        <div style="height: 400px">内容</div>
      </vxe-layout-body>
    </vxe-layout-container>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg1 {
  background-color: #a6c9ed;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
.bg4 {
  background-color: #a6c9ed;
}
</style>
```


### 2. 固定头部和底部

通过 header 的 `fixed` 与 footer 的 `fixed` 固定头部和尾部，内容区显示滚动条：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container vertical>
      <vxe-layout-header fixed class="bg1">
        <div style="height: 50px">头部</div>
      </vxe-layout-header>

      <vxe-layout-body class="bg3" show-backtop>
        <div style="height: 400px">内容</div>
        <div style="height: 400px">内容</div>
      </vxe-layout-body>

      <vxe-layout-footer fixed class="bg4">
        <div style="height: 30px">底部</div>
      </vxe-layout-footer>
    </vxe-layout-container>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg1 {
  background-color: #a6c9ed;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
.bg4 {
  background-color: #a6c9ed;
}
</style>
```


### 3. 侧边栏布局

外层 container 包含 `vxe-layout-aside` 与内层 vertical container，通过 aside 的 `collapsed` 控制折叠、`loading` 显示加载中，body 通过 `show-backtop` 显示回到顶部按钮：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container>
      <vxe-layout-aside class="bg2" :loading="loading" :collapsed="!showLeftAside">
        <vxe-button mode="text" status="error" @click="openLoading">点击加载中</vxe-button>
        <div style="height: 400px">菜单</div>
        <div style="height: 400px">菜单</div>
      </vxe-layout-aside>

      <vxe-layout-container vertical>
        <vxe-layout-header fixed class="bg1">
          <div style="height: 50px">头部</div>
        </vxe-layout-header>

        <vxe-layout-body class="bg3" show-backtop>
          <vxe-button mode="text" status="error" @click="toggleLeftAside">点击展开/收起左侧</vxe-button>
          <div style="height: 400px;width: 3000px;">内容</div>
          <div style="height: 400px;width: 3000px;">内容</div>
        </vxe-layout-body>

        <vxe-layout-footer class="bg4">
          <div style="height: 30px">底部</div>
        </vxe-layout-footer>
      </vxe-layout-container>
    </vxe-layout-container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      loading: false,
      showLeftAside: true
    }
  },
  methods: {
    toggleLeftAside () {
      this.showLeftAside = !this.showLeftAside
    },
    openLoading () {
      this.loading = true
      setTimeout(() => {
        this.loading = false
      }, 3000)
    }
  }
})
</script>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg1 {
  background-color: #a6c9ed;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
.bg4 {
  background-color: #a6c9ed;
}
</style>
```


### 4. 侧边栏宽度与折叠动画

通过 aside 的 `width`、`collapseWidth` 自定义宽度与折叠后宽度，`collapse-config.animation` 控制是否显示折叠动画：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container>
      <vxe-layout-aside class="bg2" :width="200" :collapse-width="80" :collapse-config="collapseConfig" :collapsed="collapsed">
        <div style="height: 400px">菜单</div>
        <div style="height: 400px">菜单</div>
      </vxe-layout-aside>

      <vxe-layout-container vertical>
        <vxe-layout-body class="bg3">
          <vxe-button mode="text" status="error" @click="toggleAside">点击展开/收起左侧</vxe-button>
          <vxe-button mode="text" status="error" @click="toggleAnimation">切换折叠动画</vxe-button>
          <div style="height: 400px">内容</div>
          <div style="height: 400px">内容</div>
        </vxe-layout-body>
      </vxe-layout-container>
    </vxe-layout-container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeLayoutAsidePropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const collapseConfig: VxeLayoutAsidePropTypes.CollapseConfig = { animation: true }
    return {
      collapsed: false,
      collapseConfig
    }
  },
  methods: {
    toggleAside () {
      this.collapsed = !this.collapsed
    },
    toggleAnimation () {
      this.collapseConfig = { animation: !this.collapseConfig.animation }
    }
  }
})
</script>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
</style>
```


### 5. 头部区域嵌套布局

头部位于顶部，左侧区与中间内容区滚动，底部位于内容区下方（footer 放在内层 vertical container）；body 通过 `backtop-config` 配置回到顶部按钮：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container vertical>
      <vxe-layout-header class="bg1">
        <div style="height: 50px">头部</div>
      </vxe-layout-header>

      <vxe-layout-container>
        <vxe-layout-aside class="bg2" :collapsed="!showLeftAside">
          <div style="height: 400px">菜单</div>
          <div style="height: 400px">菜单</div>
        </vxe-layout-aside>

        <vxe-layout-container vertical>
          <vxe-layout-body class="bg3" show-backtop :backtop-config="backtopConfig">
            <vxe-button mode="text" status="error" @click="toggleLeftAside">点击展开/收起左侧</vxe-button>
            <div style="height: 400px;width: 3000px;">内容</div>
            <div style="height: 400px;width: 3000px;">内容</div>
          </vxe-layout-body>

          <vxe-layout-footer class="bg4">
            <div style="height: 30px">底部</div>
          </vxe-layout-footer>
        </vxe-layout-container>
      </vxe-layout-container>
    </vxe-layout-container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeLayoutBodyPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const backtopConfig: VxeLayoutBodyPropTypes.BacktopConfig = {
      circle: true,
      status: 'success'
    }

    return {
      showLeftAside: true,
      backtopConfig
    }
  },
  methods: {
    toggleLeftAside () {
      this.showLeftAside = !this.showLeftAside
    }
  }
})
</script>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg1 {
  background-color: #a6c9ed;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
.bg4 {
  background-color: #a6c9ed;
}
</style>
```


### 6. 内容区嵌套布局

左侧区与中间内容区滚动，头部和底部位于上下两侧；body 配合 `backtop-config`、`loading` 使用：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container vertical>
      <vxe-layout-header class="bg1">
        <div style="height: 50px">头部</div>
      </vxe-layout-header>

      <vxe-layout-container>
        <vxe-layout-aside class="bg2" :collapsed="!showLeftAside">
          <div style="height: 400px">菜单</div>
          <div style="height: 400px">菜单</div>
        </vxe-layout-aside>

        <vxe-layout-container vertical>
          <vxe-layout-body class="bg3" show-backtop :backtop-config="backtopConfig" :loading="loading">
            <vxe-button mode="text" status="error" @click="openLoading">点击加载中</vxe-button>
            <vxe-button mode="text" status="error" @click="toggleLeftAside">点击展开/收起左侧</vxe-button>
            <div style="height: 400px;width: 3000px;">内容</div>
            <div style="height: 400px;width: 3000px;">内容</div>
          </vxe-layout-body>
        </vxe-layout-container>
      </vxe-layout-container>

      <vxe-layout-footer class="bg4">
        <div style="height: 30px">底部</div>
      </vxe-layout-footer>
    </vxe-layout-container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeLayoutBodyPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const backtopConfig: VxeLayoutBodyPropTypes.BacktopConfig = {
      circle: true,
      status: 'primary'
    }

    return {
      loading: false,
      showLeftAside: true,
      backtopConfig
    }
  },
  methods: {
    toggleLeftAside () {
      this.showLeftAside = !this.showLeftAside
    },
    openLoading () {
      this.loading = true
      setTimeout(() => {
        this.loading = false
      }, 3000)
    }
  }
})
</script>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg1 {
  background-color: #a6c9ed;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
.bg4 {
  background-color: #a6c9ed;
}
</style>
```


### 7. 底部对齐方式

通过 footer 的 `align` 设置底部内容的对齐方式：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container vertical>
      <vxe-layout-header class="bg1">
        <div style="height: 50px">头部</div>
      </vxe-layout-header>

      <vxe-layout-body class="bg3">
        <div style="height: 400px">内容</div>
        <div style="height: 400px">内容</div>
      </vxe-layout-body>

      <vxe-layout-footer class="bg4" align="center">
        <div style="height: 30px">底部</div>
      </vxe-layout-footer>
    </vxe-layout-container>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg1 {
  background-color: #a6c9ed;
}
.bg3 {
  background-color: #dfedfb;
}
.bg4 {
  background-color: #a6c9ed;
}
</style>
```


### 8. 内边距

通过 aside 与 body 的 `padding` 属性显示内边距：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container>
      <vxe-layout-aside class="bg2" padding>
        <div style="height: 400px">菜单</div>
        <div style="height: 400px">菜单</div>
      </vxe-layout-aside>

      <vxe-layout-container vertical>
        <vxe-layout-body class="bg3" padding>
          <div style="height: 400px">内容</div>
          <div style="height: 400px">内容</div>
        </vxe-layout-body>
      </vxe-layout-container>
    </vxe-layout-container>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg2 {
  background-color: #c0dcf7;
}
.bg3 {
  background-color: #dfedfb;
}
</style>
```


### 9. 自定义回到顶部

通过 body 的 `show-backtop` 显示回到顶部按钮，通过 `backtop-top` 与 `backtop-bottom` 插槽自定义按钮上方和下方的内容；`backtop-config` 可配置按钮样式（如 `circle: true`、`status` 状态颜色）：

```vue
<template>
  <div class="page-wrapper">
    <vxe-layout-container vertical>
      <vxe-layout-body class="bg3" show-backtop>
        <template #backtop-top>
          <vxe-button icon="vxe-icon-wechat"></vxe-button>
        </template>
        <template #backtop-bottom>
          <vxe-button icon="vxe-icon-wechat"></vxe-button>
        </template>
        <div style="height: 400px">内容</div>
        <div style="height: 400px">内容</div>
      </vxe-layout-body>
    </vxe-layout-container>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  height: 300px;
}
.bg3 {
  background-color: #dfedfb;
}
</style>
```

## API

### vxe-layout-container Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| vertical | boolean |  |  |  | 使用垂直布局 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |

### vxe-layout-aside Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| width | number |  |  |  | 宽度 |
| loading | boolan | false |  |  | 加载中 |
| collapsed | boolean |  |  |  | 是否折叠 |
| collapse-width | number \| string |  |  |  | 折叠的宽度 |
| padding | boolean |  |  |  | 显示边距 |
| collapse-config | VxeLayoutAsidePropTypes.CollapseConfig |  |  | 3.14.35 | 折叠配置项 |
| collapse-config.animation | boolean | true |  |  | 是否启用动画 |
| use-scrollbar | boolean | false |  | 3.19.1 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeLayoutAsidePropTypes.ScrollbarConfig |  |  | 3.19.1 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  |  |  |
| scrollbar-config.height | number \| string |  |  |  |  |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.className | string |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |
| scrollbar-config.viewClassName | string |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |

### vxe-layout-header Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| fixed | boolean |  |  |  | 固定在顶部 |

### vxe-layout-body Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| padding | boolean |  |  |  | 显示边距 |
| loading | boolean |  |  |  | 加载中 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| show-backtop | boolean | false |  | 3.11.29 | 是否显示回到顶部按钮 |
| backtop-config | object |  |  | 3.11.29 | 回到顶部配置项 |
| backtop-config.size | string |  | primary, success, info, warning, error |  |  |
| backtop-config.right | string \| number |  |  |  |  |
| backtop-config.bottom | string \| number |  |  |  |  |
| backtop-config.circle | boolean | false |  |  |  |
| backtop-config.icon | string |  |  |  |  |
| backtop-config.showIcon | boolean | true |  |  |  |
| backtop-config.content | string \| number |  |  |  |  |
| backtop-config.showContent | boolean | true |  |  |  |
| backtop-config.showTop | boolean | true |  | 3.11.42 |  |
| backtop-config.showBottom | boolean | true |  | 3.11.42 |  |
| backtop-config.shadow | boolean | true |  | 3.11.42 |  |
| backtop-config.zIndex | number | 9 |  |  |  |
| backtop-config.threshold | number | 100 |  |  |  |
| backtop-config.position | string | absolute | absolute,fixed |  |  |
| use-scrollbar | boolean | false |  | 3.19.1 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeLayoutBodyPropTypes.ScrollbarConfig |  |  | 3.19.1 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  |  |  |
| scrollbar-config.height | number \| string |  |  |  |  |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.className | string |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |
| scrollbar-config.viewClassName | string |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |

### vxe-layout-body Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| backtop |  | {} |  |  | 自定义回到顶部内容模板 |
| backtop-top |  | {} |  | 3.11.42 | 自定义回到顶部顶部模板 |
| backtop-bottom |  | {} |  | 3.11.42 | 自定义回到顶部底部模板 |

### vxe-layout-footer Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| fixed | boolean |  |  |  | 固定在底部 |
| align | string |  |  |  | 对齐方式 |

## 已知差异

- 官方示例使用 `:backtop-config="{ status: 'primary' }"` 设置回到顶部按钮的状态颜色，API 表的 `backtop-config` 未列出 `status` 子项（`size` 子项的可选值栏混入了 status 枚举值）；库类型 `VxeLayoutBodyPropTypes.BacktopConfig extends Omit<VxeBacktopProps, 'target'>`，而 `VxeBacktopProps` 同时包含 `status` 与 `size` 属性，以示例为准。
