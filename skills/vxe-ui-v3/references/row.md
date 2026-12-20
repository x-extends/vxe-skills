---
name: vxe-row
description: 基于 vxe-pc-ui 3.x（Vue 2）编写行列布局代码。当用户要求使用 vxe-row / vxe-col 进行行列布局，设置间距（gutter）、24 栅格占比（span）、对齐方式（align）、固定列宽（width）、铺满剩余宽度（fill）、超出隐藏（ellipsis）、自动换行（wrap）、Grid 布局（grid-layout）或垂直布局（vertical）时使用。不适用于页面级骨架布局场景（使用 vxe-layout）。
---

# vxe-row 行列布局（含 vxe-col）

命名约定与易混点：

- `vxe-row` 与 `vxe-col` 用于行列布局，支持 24 栅格：`span` 对应 24 栅格的值（如 `span="8"` 占三分之一）。
- `gutter` 设置间距；官方示例还使用数组形式 `:gutter="[10, 10]"` 设置上下间距（配合 `wrap` 使用）。
- `wrap` 使内容超出时自动换行；`vertical` 为垂直布局；`grid-layout` 使用 Grid 样式布局（3.19.7 及以上），可解决边距突出问题，但 Grid 布局下 `wrap` 仅支持自动换行、不支持自定义列宽，仅支持 `span`。
- `vxe-col` 的 `align` 设置对齐方式（`left/center/right`），`width` 指定宽度，`fill` 自适应剩余宽度，`ellipsis` 超出隐藏。
- 官方示例通常用 `.row-wrapper` 容器包裹 row，并用 `.mybg` 类名设置列内容样式。

## 最小示例

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-row gutter="10">
        <vxe-col>
          <div class="mybg">内容1</div>
        </vxe-col>
        <vxe-col>
          <div class="mybg">内容2</div>
        </vxe-col>
        <vxe-col>
          <div class="mybg">内容3</div>
        </vxe-col>
      </vxe-row>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.row-wrapper {
  padding: 10px;
}
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

## 关键用法模式

### 1. 基础用法

`vxe-row` 与 `vxe-col` 组合进行行列布局，`span` 设置 24 栅格占比：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-row gutter="10">
        <vxe-col>
          <div class="mybg">内容1</div>
        </vxe-col>
        <vxe-col>
          <div class="mybg">内容2</div>
        </vxe-col>
        <vxe-col>
          <div class="mybg">内容3</div>
        </vxe-col>
      </vxe-row>
    </div>

    <div class="row-wrapper">
      <vxe-row gutter="10">
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
      </vxe-row>
    </div>

    <div class="row-wrapper">
      <vxe-row gutter="10">
        <vxe-col span="6">
          <div class="mybg">占比6</div>
        </vxe-col>
        <vxe-col span="4">
          <div class="mybg">占比4</div>
        </vxe-col>
        <vxe-col span="14">
          <div class="mybg">占比14</div>
        </vxe-col>
      </vxe-row>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.row-wrapper {
  padding: 10px;
}
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

### 2. 间距

通过 `gutter` 设置左右间距；数组形式 `:gutter="[10, 10]"` 可同时设置上下间距：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-row gutter="10">
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
      </vxe-row>
    </div>

    <div class="row-wrapper">
      <vxe-row wrap :gutter="[10, 10]">
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
      </vxe-row>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.row-wrapper {
  padding: 10px;
}
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

### 3. 自动换行

通过 `wrap` 设置内容超出时自动换行：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-row :gutter="[10, 10]" wrap>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
      </vxe-row>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.row-wrapper {
  padding: 10px;
}
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

### 4. 对齐方式

通过 `vxe-col` 的 `align` 设置内容对齐方式（`left`、`center`、`right`）：

```vue
<template>
  <div>
    <vxe-row gutter="10">
      <vxe-col span="8" align="left">
        <div class="mybg">居左</div>
      </vxe-col>
      <vxe-col span="8" align="center">
        <div class="mybg">居中</div>
      </vxe-col>
      <vxe-col span="8" align="right">
        <div class="mybg">居右</div>
      </vxe-col>
    </vxe-row>
  </div>
</template>

<style lang="scss" scoped>
.mybg {
  line-height: 30px;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

### 5. 固定列宽

通过 `vxe-col` 的 `width` 指定固定宽度：

```vue
<template>
  <div>
    <vxe-row gutter="10">
      <vxe-col width="100">
        <div class="mybg">宽度100</div>
      </vxe-col>
      <vxe-col>
        <div class="mybg">内容1</div>
      </vxe-col>
      <vxe-col>
        <div class="mybg">内容2</div>
      </vxe-col>
    </vxe-row>
  </div>
</template>

<style lang="scss" scoped>
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

### 6. 铺满宽度

通过 `vxe-col` 的 `fill` 自适应铺满剩余宽度：

```vue
<template>
  <div>
    <vxe-row gutter="10">
      <vxe-col width="100">
        <div class="mybg">宽度100</div>
      </vxe-col>
      <vxe-col fill>
        <div class="mybg">铺满剩余宽度</div>
      </vxe-col>
      <vxe-col width="200">
        <div class="mybg">宽度200</div>
      </vxe-col>
    </vxe-row>
  </div>
</template>

<style lang="scss" scoped>
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

### 7. 超出隐藏

通过 `vxe-col` 的 `ellipsis` 设置超出隐藏：

```vue
<template>
  <div>
    <vxe-row gutter="10">
      <vxe-col span="4" ellipsis>
        <span>超出隐藏超出隐藏超出隐藏超出隐藏超出隐藏超出隐藏超出隐藏超出隐藏</span>
      </vxe-col>
      <vxe-col span="10">
        <span>内容1</span>
      </vxe-col>
      <vxe-col span="10">
        <span>内容2</span>
      </vxe-col>
    </vxe-row>
  </div>
</template>
```

### 8. Grid 布局

通过 `grid-layout` 设置为 Grid 样式布局，可解决边距突出问题。注意 Grid 布局下 `wrap` 仅支持自动换行、不支持自定义列宽，仅支持 `span`：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-row gutter="10" grid-layout wrap>
        <vxe-col span="24">
          <div class="mybg">占比24</div>
        </vxe-col>
        <vxe-col span="12">
          <div class="mybg">占比12</div>
        </vxe-col>
        <vxe-col span="12">
          <div class="mybg">占比12</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
      </vxe-row>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.row-wrapper {
  padding: 10px;
}
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

### 9. 垂直布局

通过 `vertical` 设置垂直布局：

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-row gutter="10" vertical>
        <vxe-col span="8">
          <div class="mybg">占比8</div>
        </vxe-col>
        <vxe-col span="12">
          <div class="mybg">占比12</div>
        </vxe-col>
        <vxe-col span="4">
          <div class="mybg">占比4</div>
        </vxe-col>
      </vxe-row>
    </div>
  </div>
</template>

<style lang="scss" scoped>
.row-wrapper {
  padding: 10px;
}
.mybg {
  line-height: 30px;
  text-align: center;
  color: #ffffff;
  background-color: #409eff;
}
</style>
```

## API

### vxe-row Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| gutter | number \| string |  |  |  | 间距 |
| grid-layout | boolean | false |  | 3.19.7 | 使用 Grid 样式布局 |
| wrap | boolean | false |  |  | 是否自动换行 |
| vertical | boolean | false |  |  | 垂直布局 |

### vxe-col Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| span | number |  |  |  | 对应 24 栅格的值 |
| align | string |  | left, center, right |  | 对齐方式 |
| width | number |  |  |  | 指定宽度 |
| fill | boolean |  |  |  | 自适应剩余宽度 |
| ellipsis | boolean |  |  |  | 超出隐藏 |

## 已知差异

- 官方示例使用数组形式 `:gutter="[10, 10]"` 同时设置左右与上下间距（配合 `wrap` 换行使用），API 表的 `gutter` 类型仅列出 `number | string`；库类型 `Gutter = string | number | (string | number)[]`，以示例为准。
