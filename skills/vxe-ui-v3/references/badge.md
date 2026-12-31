---
name: vxe-badge
description: 基于 vxe-pc-ui 3.x（Vue 2）编写徽标计数代码。当用户要求使用 vxe-badge 创建徽标显示数量、小圆点或自定义文字，或嵌套图标、按钮等内容添加数量提示，或调整 content、count、max、dot、size、text 等属性时使用。不适用于消息通知场景。
---

# vxe-badge 徽标计数

命名约定与易混点：

- `content` 设置徽标内容，`count` 设置数量，数量显示在内容右上角。
- `max` 限制最大数量（默认 99，只对 `count` 有效），数量超过最大值时显示 `{max}+`。
- `dot` 显示小圆点样式，适用于只需提示、无需显示具体数量的场景；`text` 自定义徽标显示的文字，设置后将替代 `count` 显示的数字。
- 默认插槽可自定义徽标内容（图标、按钮等），数量仍显示在插槽内容右上角。

## 最小示例

```vue
<template>
  <div>
    <vxe-badge content="项目数" count="8"></vxe-badge>
  </div>
</template>
```

## 关键用法模式

### 1. 基础

**基础**：通过 `content` 设置徽章内容，通过 `count` 设置数量，数量显示在内容右上角

```vue
<template>
  <div>
    <vxe-badge content="项目数" count="8"></vxe-badge>
  </div>
</template>
```

**最大值**：通过 content 设置内容，通过 count 设置数量，数量超过 `max` 指定的最大值时显示最大值加号，未设置时默认按 99 处理；示例中第一个徽章显示 99+，第二个徽章设置 max 为 10，显示 10+

```vue
<template>
  <div>
    <vxe-badge content="项目数" count="1000"></vxe-badge>
    <vxe-badge content="项目数" count="1000" :max="10"></vxe-badge>
  </div>
</template>
```

### 2. 尺寸大小

**尺寸大小**：通过 content 和 count 设置徽章内容与数量，通过 `size` 设置尺寸大小，示例中演示了 xlarge、large、medium、small、mini 五种尺寸，未设置时使用默认尺寸

```vue
<template>
  <div>
    <vxe-badge content="项目数" count="8" size="xlarge"></vxe-badge>
    <vxe-badge content="项目数" count="8" size="large"></vxe-badge>
    <vxe-badge content="项目数" count="8"></vxe-badge>
    <vxe-badge content="项目数" count="8" size="medium"></vxe-badge>
    <vxe-badge content="项目数" count="8" size="small"></vxe-badge>
    <vxe-badge content="项目数" count="8" size="mini"></vxe-badge>
  </div>
</template>
```

**按钮**：通过默认插槽在徽章内嵌套按钮，配合 `size` 和 count 演示不同尺寸下的效果

```vue
<template>
  <div>
    <vxe-badge count="8" size="xlarge">
      <vxe-button>操作</vxe-button>
    </vxe-badge>
    <vxe-badge count="8" size="large">
      <vxe-button>操作</vxe-button>
    </vxe-badge>
    <vxe-badge count="8">
      <vxe-button>操作</vxe-button>
    </vxe-badge>
    <vxe-badge count="8" size="medium">
      <vxe-button>操作</vxe-button>
    </vxe-badge>
    <vxe-badge count="8" size="small">
      <vxe-button>操作</vxe-button>
    </vxe-badge>
    <vxe-badge count="8" size="mini">
      <vxe-button>操作</vxe-button>
    </vxe-badge>
  </div>
</template>
```

### 3. 图标

**图标**：通过默认插槽自定义徽章内容，示例中嵌入图标，徽标数量通过 `count` 设置

```vue
<template>
  <div>
    <vxe-badge count="8">
      <vxe-icon name="user"></vxe-icon>
    </vxe-badge>
  </div>
</template>
```

**徽标图标**：通过 `icon` 设置徽标显示的图标

```vue
<template>
  <div>
    <vxe-badge icon="vxe-icon-bell"></vxe-badge>
    <vxe-badge icon="vxe-icon-user"></vxe-badge>
  </div>
</template>
```

### 4. 小圆点

**小圆点**：通过 `dot` 显示小圆点样式，通过 content 设置徽章内容，适用于只需提示、无需显示具体数量的场景

```vue
<template>
  <div>
    <vxe-badge content="项目数" dot></vxe-badge>
  </div>
</template>
```

### 5. 自定义文字

**自定义文字**：通过 content 设置徽章内容，通过 `text` 自定义徽标显示的文字，设置后将替代 count 显示的数字；示例中第一个徽章同时设置 count 和 text，徽标显示 text 的内容，第二个徽章未设置 count，直接显示 text

```vue
<template>
  <div>
    <vxe-badge content="项目数" count="8" text="新"></vxe-badge>
    <vxe-badge content="项目数" text="热"></vxe-badge>
  </div>
</template>
```

### 6. 徽标偏移
**徽标偏移**：通过 `offset` 设置徽标偏移量，支持 [x, y] 或 { x, y } 格式

```vue
<template>
  <div>
    <vxe-badge content="项目数" :count="5" :offset="[8, 4]"></vxe-badge>
    <vxe-badge content="项目数" :count="5" :offset="{ x: -4, y: -4 }"></vxe-badge>
  </div>
</template>
```


### 7. 徽标位置
**徽标位置**：通过 `placement` 设置徽标的位置

```vue
<template>
  <div>
    <vxe-badge content="项目数" :count="5" placement="top-left"></vxe-badge>
    <vxe-badge content="项目数" :count="5" placement="top-right"></vxe-badge>
    <vxe-badge content="项目数" :count="5" placement="bottom-left"></vxe-badge>
    <vxe-badge content="项目数" :count="5" placement="bottom-right"></vxe-badge>
  </div>
</template>
```


### 8. 显示零值
**显示零值**：通过 `show-zero` 设置数量为 0 时是否显示徽标

```vue
<template>
  <div>
    <vxe-badge content="项目数" :count="0"></vxe-badge>
    <vxe-badge content="项目数" :count="0" show-zero></vxe-badge>
  </div>
</template>
```


### 9. 状态颜色
**状态颜色**：通过 `status` 设置徽标的状态颜色

```vue
<template>
  <div>
    <vxe-badge content="项目数" :count="5" status="primary"></vxe-badge>
    <vxe-badge content="项目数" :count="5" status="success"></vxe-badge>
    <vxe-badge content="项目数" :count="5" status="info"></vxe-badge>
    <vxe-badge content="项目数" :count="5" status="warning"></vxe-badge>
    <vxe-badge content="项目数" :count="5" status="error"></vxe-badge>
  </div>
</template>
```

## API

### vxe-badge Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| content | string \| number |  |  |  | 内容 |  |
| count | number |  |  |  | 显示徽标数量 |  |
| dot | boolean | false |  |  | 显示小圆点 |  |
| max | number | 99 |  | 3.20.16 | 只对 count 有效，最大值，超过最大值会显示 {max}+ |  |
| icon | string |  |  | 3.22.3 | 徽标图标 |  |
| show-zero | boolean | false |  | 3.22.3 | 数量为 0 时是否显示徽标 |  |
| status | string |  | primary, success, info, warning, error | 3.22.3 | 状态颜色 |  |
| placement | string | top-right | top-right, top-left, bottom-right, bottom-left | 3.22.3 | 徽标位置 |  |
| offset | [x, y] \| { x, y } |  |  | 3.22.3 | 徽标偏移量，[x, y] 或 { x, y } |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |

## 已知差异

- 官方示例使用 `text` 属性自定义徽标显示的文字（设置后替代 `count` 显示的数字），API Props 表未列出该属性，以示例为准。
- 官方示例使用默认插槽自定义徽标内容（嵌入图标、按钮），API 表无 Slots 章节，以示例为准。
