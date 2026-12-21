---
name: vxe-card
description: 基于 vxe-pc-ui 3.x（Vue 2）编写卡片代码。当用户要求使用 vxe-card 创建卡片，设置标题（title）、边框（border）、阴影（shadow）、边距（padding）、宽高（width/height）、虚拟滚动条（use-scrollbar/scrollbar-config）、加载中状态（loading）或通过 title/extra/left/right/footer 等插槽自定义区域时使用。不适用于整页布局场景（使用 vxe-layout）。
---

# vxe-card 卡片

命名约定与易混点：

- `title` 设置卡片标题；`border`（默认 `true`）、`padding`（默认 `true`）分别控制边框与边距的显示；`shadow` 显示边框阴影。
- `width`、`height` 直接设置卡片的宽度、高度（数值或字符串），内容超出时可通过 `use-scrollbar`（默认 `false`）启用虚拟滚动条，`scrollbar-config` 为滚动条配置项。
- `size` 值域 `xlarge/large/default/medium/small/mini`；`show-title-overflow` 控制标题是否溢出隐藏。
- 插槽：`title`（头部标题）、`extra`（头部右上角）、`default`（内容区）、`left`、`right`（内容左右区）、`footer`（尾部）、`header`（自定义头部模板）。
- 官方示例使用 `:loading` 显示加载中状态，并与 `#extra` 插槽中的刷新按钮组合实现「可刷新」卡片。
- 官方示例通常将卡片包裹在 `<p>` 容器中，并用 `.demo-item` 等类名区分内容块。

## 最小示例

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题">
        <div class="demo-item">内容1</div>
        <div class="demo-item">内容2</div>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.demo-item {
  padding: 8px 12px;
  margin-bottom: 8px;
  background-color: #dfedfb;
  &:last-child {
    margin-bottom: 0;
  }
}
</style>
```

## 关键用法模式

### 1. 基础

**基础**：演示 `card` 的基础用法

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题">
        <div class="demo-item">内容1</div>
        <div class="demo-item">内容2</div>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.demo-item {
  padding: 8px 12px;
  margin-bottom: 8px;
  background-color: #dfedfb;
  &:last-child {
    margin-bottom: 0;
  }
}
</style>
```

### 2. 宽度

**宽度**：通过 `width` 设置宽度

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :width="300">
        <div class="demo-item">内容1</div>
        <div class="demo-item">内容2</div>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.demo-item {
  padding: 8px 12px;
  margin-bottom: 8px;
  background-color: #dfedfb;
  &:last-child {
    margin-bottom: 0;
  }
}
</style>
```

### 3. 高度

**高度**：通过 `height` 设置高度

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :height="200" :width="300">
        <div class="demo-item">内容1</div>
        <div class="demo-item">内容2</div>
        <div class="demo-item">内容3</div>
        <div class="demo-item">内容4</div>
        <div class="demo-item">内容5</div>
        <div class="demo-item">内容6</div>
        <div class="demo-item">内容7</div>
        <div class="demo-item">内容8</div>
        <div class="demo-item">内容9</div>
        <div class="demo-item">内容10</div>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.demo-item {
  padding: 8px 12px;
  margin-bottom: 8px;
  background-color: #dfedfb;
  &:last-child {
    margin-bottom: 0;
  }
}
</style>
```

### 4. 加载中

**加载中**：通过 `loading` 开启加载状态

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :loading="loading" :height="200" :width="300"></vxe-card>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      loading: false
    }
  },
  created() {
    this.loading = true
    setTimeout(() => {
      this.loading = false
    }, 3000)
  }
}
</script>
```

### 5. 显示/隐藏边框

**显示/隐藏边框**：通过 `border` 设置边框显示

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" border>
        <vxe-image src="https://vxeui.com/resource/img/fj843.jpg" width="300"></vxe-image>
      </vxe-card>
    </p>
  </div>
</template>
```

**不显示边框**：通过 `border` 关闭边框显示

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :border="false">
        <vxe-image src="https://vxeui.com/resource/img/fj124.jpeg" width="300"></vxe-image>
      </vxe-card>
    </p>
  </div>
</template>
```

### 6. 显示/隐藏边距

**显示/隐藏边距**：默认是显示边距的，可以通过 padding 属性设置间距

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题">
        <vxe-image src="https://vxeui.com/resource/img/fj124.jpeg" width="300"></vxe-image>
      </vxe-card>
    </p>
  </div>
</template>
```

**不显示边距**：通过 `padding` 关闭边距

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :padding="false">
        <vxe-image src="https://vxeui.com/resource/img/fj567.jpeg" width="300"></vxe-image>
      </vxe-card>
    </p>
  </div>
</template>
```

**不显示边距和边框**：通过 `padding` 关闭边距，通过 `border` 关闭边框

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :padding="false" :border="false">
        <vxe-image src="https://vxeui.com/resource/img/fj187.jpg" width="300"></vxe-image>
      </vxe-card>
    </p>
  </div>
</template>
```

### 7. 边框阴影

**边框阴影**：通过 `shadow` 设置边框阴影

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" shadow>
        <vxe-image src="https://vxeui.com/resource/img/fj573.jpeg" width="300"></vxe-image>
      </vxe-card>
    </p>
  </div>
</template>
```

### 8. 自定义模板

**自定义模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :height="200">
        <template #title>
          <div class="bg1">标题</div>
        </template>
        <template #extra>
          <div class="bg3">右上角</div>
        </template>
        <template #left>
          <div class="bg3">内容左侧区1</div>
          <div class="bg3">内容左侧区2</div>
          <div class="bg3">内容左侧区3</div>
          <div class="bg3">内容左侧区4</div>
          <div class="bg3">内容左侧区5</div>
          <div class="bg3">内容左侧区6</div>
        </template>
        <template #default>
          <div class="bg3">内容区1</div>
          <div class="bg3">内容区2</div>
          <div class="bg3">内容区3</div>
          <div class="bg3">内容区4</div>
          <div class="bg3">内容区5</div>
          <div class="bg3">内容区6</div>
          <div class="bg3">内容区7</div>
        </template>
        <template #right>
          <div class="bg3">内容右侧区1</div>
          <div class="bg3">内容右侧区2</div>
          <div class="bg3">内容右侧区3</div>
          <div class="bg3">内容右侧区4</div>
          <div class="bg3">内容右侧区5</div>
          <div class="bg3">内容右侧区6</div>
          <div class="bg3">内容右侧区7</div>
          <div class="bg3">内容右侧区8</div>
        </template>
        <template #footer>
          <div class="bg4">底部区</div>
        </template>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  position: relative;
  height: 100px;
  margin: 20px 0;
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

**自定义模板不显示边距**：在自定义模板的基础上，通过 `padding` 关闭边距

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :padding="false" :height="150">
        <template #title>
          <div class="bg1">标题</div>
        </template>
        <template #extra>
          <div class="bg3">右上角</div>
        </template>
        <template #left>
          <div class="bg3">内容左侧区1</div>
          <div class="bg3">内容左侧区2</div>
          <div class="bg3">内容左侧区3</div>
          <div class="bg3">内容左侧区4</div>
          <div class="bg3">内容左侧区5</div>
          <div class="bg3">内容左侧区6</div>
        </template>
        <template #default>
          <div class="bg3">内容区1</div>
          <div class="bg3">内容区2</div>
          <div class="bg3">内容区3</div>
          <div class="bg3">内容区4</div>
          <div class="bg3">内容区5</div>
          <div class="bg3">内容区6</div>
          <div class="bg3">内容区7</div>
        </template>
        <template #right>
          <div class="bg3">内容右侧区1</div>
          <div class="bg3">内容右侧区2</div>
          <div class="bg3">内容右侧区3</div>
          <div class="bg3">内容右侧区4</div>
          <div class="bg3">内容右侧区5</div>
          <div class="bg3">内容右侧区6</div>
          <div class="bg3">内容右侧区7</div>
          <div class="bg3">内容右侧区8</div>
        </template>
        <template #footer>
          <div class="bg4">底部区</div>
        </template>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.page-wrapper {
  position: relative;
  height: 100px;
  margin: 20px 0;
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

**自定义头部插槽模板**：通过 header 插槽自定义头部区域，替代默认的标题与附加内容渲染

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题">
        <template #header>
          <div class="bg1">自定义头部</div>
        </template>
        <template #default>
          <div class="bg3">内容1</div>
          <div class="bg3">内容2</div>
          <div class="bg3">内容3</div>
        </template>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.bg1 {
  background-color: #a6c9ed;
}
.bg3 {
  background-color: #dfedfb;
}
</style>
```

### 9. 实现可刷新

**实现可刷新**：演示 `card` 的可刷新效果，点击刷新按钮触发 `loading` 加载状态

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :loading="loading" :height="200" :width="300">
        <template #extra>
          <vxe-button mode="text" icon="vxe-icon-refresh" :loading="loading" @click="loadList()"></vxe-button>
        </template>

        <template #default>
          <div class="demo-item">内容1</div>
          <div class="demo-item">内容2</div>
          <div class="demo-item">内容3</div>
        </template>
      </vxe-card>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    return {
      loading: false
    }
  },
  created() {
    this.loadList()
  },
  methods: {
    loadList() {
      this.loading = true
      setTimeout(() => {
        this.loading = false
      }, 500)
    }
  }
}
</script>

<style lang="scss" scoped>
.demo-item {
  padding: 8px 12px;
  margin-bottom: 8px;
  background-color: #dfedfb;
  &:last-child {
    margin-bottom: 0;
  }
}
</style>
```

### 10. 滚动条

#### 原生滚动条

##### 使用滚动条

**使用滚动条**：演示 `card` 的原生滚动条，通过 `use-scrollbar` 关闭虚拟滚动条

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :height="200" :width="300" :use-scrollbar="false">
        <div style="width: 600px" class="demo-item">内容1</div>
        <div class="demo-item">内容2</div>
        <div class="demo-item">内容3</div>
        <div class="demo-item">内容4</div>
        <div class="demo-item">内容5</div>
        <div class="demo-item">内容6</div>
        <div class="demo-item">内容7</div>
        <div class="demo-item">内容8</div>
        <div class="demo-item">内容9</div>
        <div class="demo-item">内容10</div>
        <div class="demo-item">内容11</div>
        <div class="demo-item">内容12</div>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.demo-item {
  padding: 8px 12px;
  margin-bottom: 8px;
  background-color: #dfedfb;
  &:last-child {
    margin-bottom: 0;
  }
}
</style>
```

#### 虚拟滚动条

##### 使用滚动条

**使用滚动条**：默认是使用原生滚动条，可以通过 `use-scrollbar` 使用虚拟滚动条

```vue
<template>
  <div>
    <p>
      <vxe-card title="标题" :height="200" :width="300" use-scrollbar>
        <div style="width: 600px" class="demo-item">内容1</div>
        <div class="demo-item">内容2</div>
        <div class="demo-item">内容3</div>
        <div class="demo-item">内容4</div>
        <div class="demo-item">内容5</div>
        <div class="demo-item">内容6</div>
        <div class="demo-item">内容7</div>
        <div class="demo-item">内容8</div>
        <div class="demo-item">内容9</div>
        <div class="demo-item">内容10</div>
        <div class="demo-item">内容11</div>
        <div class="demo-item">内容12</div>
      </vxe-card>
    </p>
  </div>
</template>

<style lang="scss" scoped>
.demo-item {
  padding: 8px 12px;
  margin-bottom: 8px;
  background-color: #dfedfb;
  &:last-child {
    margin-bottom: 0;
  }
}
</style>
```

## API

### vxe-card Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| title | string |  |  |  | 标题 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 3.9.20 | 尺寸大小 |  |
| show-title-overflow | boolean |  |  |  | 标题是否溢出隐藏 |  |
| width | number \| string |  |  |  | 宽度 |  |
| height | number \| string |  |  |  | 高度 |  |
| border | boolean | true |  |  | 显示边框 |  |
| shadow | boolean |  |  |  | 显示阴影 |  |
| padding | boolean | true |  |  | 显示边距 |  |
| use-scrollbar | boolean | false |  | 3.19.8 | 是否使用虚拟滚动条 |  |
| scrollbar-config | VxeCardPropTypes.ScrollbarConfig |  |  | 3.19.8 | 滚动条配置项 |  |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |  |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |  |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |  |
| scrollbar-config.xConfig |  |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.className | string |  |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |  |
| scrollbar-config.viewClassName | string |  |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |  |

### vxe-card Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 自定义内容模板 |
| header |  |  |  |  | 自定义头部模板 |
| title |  |  |  |  | 自定义头部标题模板 |
| extra |  |  |  |  | 自定义头部右上角模板 |
| footer |  |  |  |  | 自定义尾部模板 |
| left |  |  |  |  | 自定义左侧模板 |
| right |  |  |  |  | 自定义右侧模板 |

## 已知差异

- 官方示例使用 `loading` 属性显示加载中状态（加载中示例与可刷新示例均使用 `:loading`），API 表未列出该属性；库类型 `VxeCardPropTypes` 中存在 `loading?: boolean`，以示例为准。
