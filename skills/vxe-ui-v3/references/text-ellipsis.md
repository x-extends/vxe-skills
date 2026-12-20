---
name: vxe-text-ellipsis
description: 基于 vxe-pc-ui 3.x（Vue 2）编写文本省略代码。当用户要求使用 vxe-text-ellipsis 实现单行或多行文本溢出省略显示，或调整 line-clamp、size、status、offset-length、href、router-link 等属性时使用。不适用于需要展开查看全部文本的场景（超出部分会被隐藏不显示）。
---

# vxe-text-ellipsis 文本省略

命名约定与易混点：

- `content` 设置文本内容；未设置 `line-clamp` 时默认按单行溢出省略，设置后指定显示行数，超出行数自动截断并显示省略号，未超出则显示全部文本。
- 溢出省略依赖容器宽度，示例统一用 `style="width: 400px"` 限制宽度。
- `status` 值域 `primary/success/info/warning/error`（危险语义用 `error` 不用 `danger`）。

## 最小示例

```vue
<template>
  <div style="width: 400px;">
    <vxe-text-ellipsis content="这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
  </div>
</template>
```

## 关键用法模式

### 1. 单行省略

未设置 `line-clamp` 时默认单行溢出省略，超出一行自动截断并显示省略号：

```vue
<template>
  <div style="width: 400px;">
    <vxe-text-ellipsis content="这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
  </div>
</template>
```

### 2. 多行省略

`line-clamp` 指定显示行数，文字超出指定行数时自动截断省略，未超出时显示全部：

```vue
<template>
  <div style="width: 400px;">
    <vxe-text-ellipsis line-clamp="3" content="这是一个多行的文本溢出省略组件，用于实现多行文本溢出省略，这将非常有用，如果没有超出，则显示全部文本，如超出指定行数之后，文字会被会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis line-clamp="4" content="这是一个多行的文本溢出省略组件，用于实现多行文本溢出省略，这将非常有用，如果没有超出，则显示全部文本，如超出指定行数之后，文字会被会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
  </div>
</template>
```

### 3. 尺寸

`size` 值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div style="width: 400px;">
    <vxe-text-ellipsis size="xlarge" content="特大尺寸，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis size="large" content="大型尺寸，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis content="默认尺寸，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis size="medium" content="中等尺寸，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis size="small" content="小型尺寸，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis size="mini" content="超小尺寸，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
  </div>
</template>
```

### 4. 状态颜色

`status` 设置状态颜色，值域 `primary/success/info/warning/error`：

```vue
<template>
  <div style="width: 400px;">
    <vxe-text-ellipsis content="默认颜色，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis status="primary" content="主要颜色，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis status="success" content="成功颜色，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis status="info" content="信息颜色，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis status="warning" content="警告颜色，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
    <vxe-text-ellipsis status="error" content="错误颜色，这是一个单行文本，超出一行之后会自动截断，并且会出现省略，后面文字会被隐藏将不会被显示出来。"></vxe-text-ellipsis>
  </div>
</template>
```

### 5. 其他属性

`title` 设置标题；`offset-length` 为省略字数偏移量，可用于给末端预留指定字数宽度；3.3.90 起新增 `href`（链接）、`target`（打开方式）、`router-link`（对应 vue-router 路由配置）、`underline`（下划线，默认 `true`）、`permission-code`（权限码）属性。

## API

### vxe-text-ellipsis Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| line-clamp | number |  |  |  | 指定显示行数，当文字超出指定行数时自动截断省略 |
| status | string |  |  |  | 状态颜色 |
| title | string |  |  |  | 标题 |
| content | string |  |  |  | 内容 |
| offset-length | number |  |  |  | 省略字数偏移量，可用于给末端预留指定字数宽度 |
| href | string |  |  | 3.3.90 | 链接 |
| target | string |  |  | 3.3.90 | 打开方式 |
| router-link | {name,query,params} |  |  | 3.3.90 | 对应 vue-router 路由配置 |
| underline | boolean | true |  | 3.3.90 | 下划线 |
| permission-code | string |  |  | 3.3.90 | 权限码 |
