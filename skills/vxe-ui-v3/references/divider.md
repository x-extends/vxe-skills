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

不设置任何属性时默认渲染水平分割线：

```vue
<template>
  <div>
    <span>这是一段内容</span>
    <vxe-divider></vxe-divider>
    <span>这是一段内容</span>
    <vxe-divider></vxe-divider>
    <span>这是一段内容</span>
  </div>
</template>
```

### 2. 垂直分割线

`vertical` 渲染垂直分割线，适用于行内内容的分隔：

```vue
<template>
  <div>
    <span>首页</span>
    <vxe-divider vertical></vxe-divider>
    <span>用户中心</span>
    <vxe-divider vertical></vxe-divider>
    <span>系统管理</span>
    <vxe-divider vertical></vxe-divider>
    <span>配置中心</span>
  </div>
</template>
```

### 3. 尺寸

`size` 值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-divider size="xlarge" title-content="特大尺寸"></vxe-divider>
    <vxe-divider size="large" title-content="大型尺寸"></vxe-divider>
    <vxe-divider title-content="默认尺寸"></vxe-divider>
    <vxe-divider size="medium" title-content="中等尺寸"></vxe-divider>
    <vxe-divider size="small" title-content="小型尺寸"></vxe-divider>
    <vxe-divider size="mini" title-content="超小尺寸"></vxe-divider>
  </div>
</template>
```

### 4. 标题与对齐

`title-content` 显示标题文字在分割线中间；`title-align` 设置标题对齐方式，值域 `left/center/right`：

```vue
<template>
  <div>
    <span>这是一段内容</span>
    <vxe-divider title-content="分类1"></vxe-divider>
    <span>这是一段内容</span>
    <vxe-divider title-content="分类2" title-align="left"></vxe-divider>
    <span>这是一段内容</span>
    <vxe-divider title-content="分类3" title-align="center"></vxe-divider>
    <span>这是一段内容</span>
    <vxe-divider title-content="分类4" title-align="right"></vxe-divider>
  </div>
</template>
```

### 5. 自定义标题插槽

`#title` 插槽自定义标题内容，插槽内容会替代 `title-content` 显示的文字：

```vue
<template>
  <div>
    <span>这是一段内容</span>
    <vxe-divider title-content="分类1">
      <template #title>
        <span>自定义标题内容</span>
      </template>
    </vxe-divider>
    <span>这是一段内容</span>
    <vxe-divider title-content="分类2">
      <template #title>
        <span>
          <vxe-icon name="star-fill"></vxe-icon>
          自定义图标标题
        </span>
      </template>
    </vxe-divider>
    <span>这是一段内容</span>
    <vxe-divider title-content="分类3">
      <template #title>
        <a href="https://vxeui.com/" target="_blank">自定义链接标题</a>
      </template>
    </vxe-divider>
  </div>
</template>
```

## API

### vxe-divider Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| vertical | boolean | false |  |  | 垂直分割线 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| title-content | string |  |  |  | 标题 |
| title-align | string | center | left,center,right |  | 标题对齐方式 |

### vxe-divider Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | {} |  |  | 自定义标题模板 |
