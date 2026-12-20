---
name: vxe-divider
description: 基于 vxe-pc-ui 3.x（Vue 2）编写分割线代码。当用户要求使用 vxe-divider 创建水平或垂直分割线分隔内容、在分割线上显示标题，或调整 title-content、title-align、size、vertical 等属性时使用。不适用于可拖拽调整的复杂布局分隔（使用 vxe-splitter）。
---

# vxe-divider 分割线

命名约定与易混点：

- 不设置任何属性时默认渲染水平分割线，用于在上下内容之间添加分隔线；`vertical` 渲染垂直分割线，适用于行内内容的分隔。
- `title-content` 在分割线中间显示标题文字；`#title` 插槽可自定义标题内容，插槽内容会替代 `title-content` 显示的文字。
- `title-align` 值域 `left/center/right`（默认 `center`）；`size` 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div>
    <span>上方内容</span>
    <vxe-divider></vxe-divider>
    <span>下方内容</span>
  </div>
</template>
```

## 关键用法模式

### 1. 水平分割线

**水平分割线**：不设置任何属性时，默认渲染水平分割线，用于在上下内容之间添加分隔线

```vue
<template>
  <div>
    <div>
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider />
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider />
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider />
      <span>这是一段内容这是一段内容这是一段内容</span>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {}
  }
}
</script>
```

### 2. 尺寸大小

**尺寸大小**：通过 `size` 来设置尺寸大小

```vue
<template>
  <div>
    <div>
      <vxe-divider size="xlarge" title-content="特大尺寸" />
      <vxe-divider size="large" title-content="大型尺寸" />
      <vxe-divider title-content="默认尺寸" />
      <vxe-divider size="medium" title-content="中等尺寸" />
      <vxe-divider size="small" title-content="小型尺寸" />
      <vxe-divider size="mini" title-content="超小尺寸" />
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {}
  }
}
</script>
```

### 3. 垂直分隔线

**垂直分割线**：通过 `vertical` 渲染垂直分割线，适用于行内内容的分隔

```vue
<template>
  <div>
    <div>
      <span>首页</span>
      <vxe-divider vertical />
      <span>用户中心</span>
      <vxe-divider vertical />
      <span>系统管理</span>
      <vxe-divider vertical />
      <span>配置中心</span>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {}
  }
}
</script>
```

### 4. 显示标题

**显示标题**：通过 `title-content` 来显示标题，标题文本显示在分割线中间

```vue
<template>
  <div>
    <div>
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类1" />
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类2" />
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类3" />
      <span>这是一段内容这是一段内容这是一段内容</span>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {}
  }
}
</script>
```

**标题对齐**：通过 `title-content` 显示标题，再通过 `title-align` 设置标题对齐方式，示例中演示了 left、center、right 三种对齐效果

```vue
<template>
  <div>
    <div>
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类2" title-align="left" />
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类3" title-align="center" />
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类4" title-align="right" />
      <span>这是一段内容这是一段内容这是一段内容</span>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {}
  }
}
</script>
```

### 5. 标题插槽模板

**标题插槽模板**：通过 title 插槽自定义分割线的标题内容，插槽内容会替代 `title-content` 显示的文字

```vue
<template>
  <div>
    <div>
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类1">
        <template #title>
          <span>自定义标题内容</span>
        </template>
      </vxe-divider>
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类2">
        <template #title>
          <span>
            <vxe-icon name="star-fill"></vxe-icon>
            自定义图标标题
          </span>
        </template>
      </vxe-divider>
      <span>这是一段内容这是一段内容这是一段内容</span>
      <vxe-divider title-content="分类3">
        <template #title>
          <a href="https://vxeui.com/" target="_blank">自定义链接标题</a>
        </template>
      </vxe-divider>
      <span>这是一段内容这是一段内容这是一段内容</span>
    </div>
  </div>
</template>
```

## API

### vxe-divider Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| vertical | boolean | false |  |  | 垂直分割线 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| title-content | string |  |  |  | 标题 |  |
| title-align | string | center | left,center,right |  | 标题对齐方式 |  |

### vxe-divider Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | {} |  |  | 自定义标题模板 |
