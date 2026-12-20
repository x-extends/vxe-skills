---
name: vxe-tag
description: 基于 vxe-pc-ui 3.x（Vue 2）编写标签代码。当用户要求使用 vxe-tag 创建标签，设置状态颜色、边框、圆角、图标、可关闭、自定义颜色，或调整 visible、closable、close-icon、color 等属性，或监听 click、dblclick、close 事件时使用。不适用于徽标计数显示场景（使用 vxe-badge）。
---

# vxe-tag 标签

命名约定与易混点：

- `content` 是标签文本（与 `#default` 插槽等价）；`icon` 设置图标（类名用 `vxe-icon-*` 前缀），也可用 `#icon` 插槽自定义图标。
- `status` 是状态颜色，值域 `primary/success/info/warning/error`（危险语义用 `error` 不用 `danger`）；`color` 是预设自定义颜色名（`gray/orangered/orange/green/blue/purple/pinkpurple/magenta/chocolate/cyan`），两者是两套不同的取值。
- `closable` 可关闭，`visible` 支持 `:visible.sync` 双向绑定；点击关闭按钮触发 `close` 事件，`close-icon` 自定义关闭图标（也可用 `#close-icon` 插槽）。
- `round` 圆角边框、`border` 显示边框；`loading` 加载中（官方示例使用，API Props 表未列出该属性，见已知差异）。
- `size` 值域 `xlarge/large/default/medium/small/mini`；`title` 是鼠标悬停的原生提示。

## 最小示例

```vue
<template>
  <div>
    <vxe-tag status="primary" content="主要颜色"></vxe-tag>
  </div>
</template>
```

## 关键用法模式

### 1. 状态颜色

`status` 设置状态颜色，值域 `primary/success/info/warning/error`：

```vue
<template>
  <div>
    <vxe-tag content="默认颜色"></vxe-tag>
    <vxe-tag status="primary" content="主要颜色"></vxe-tag>
    <vxe-tag status="success" content="成功颜色"></vxe-tag>
    <vxe-tag status="info" content="信息颜色"></vxe-tag>
    <vxe-tag status="warning" content="警告颜色"></vxe-tag>
    <vxe-tag status="error" content="危险颜色"></vxe-tag>
  </div>
</template>
```

### 2. 尺寸

`size` 值域 `xlarge/large/default/medium/small/mini`，未设置时使用默认尺寸：

```vue
<template>
  <div>
    <vxe-tag status="primary" size="xlarge" content="特大尺寸"></vxe-tag>
    <vxe-tag status="primary" size="large" content="大型尺寸"></vxe-tag>
    <vxe-tag status="primary" content="默认尺寸"></vxe-tag>
    <vxe-tag status="primary" size="medium" content="中等尺寸"></vxe-tag>
    <vxe-tag status="primary" size="small" content="小型尺寸"></vxe-tag>
    <vxe-tag status="primary" size="mini" content="超小尺寸"></vxe-tag>
  </div>
</template>
```

### 3. 图标

`icon` 设置图标，图标颜色跟随 `status` 状态颜色：

```vue
<template>
  <div>
    <vxe-tag content="默认图标颜色" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag status="primary" content="主要图标颜色" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag status="success" content="成功图标颜色" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag status="info" content="信息图标颜色" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag status="warning" content="警告图标颜色" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag status="error" content="危险图标颜色" icon="vxe-icon-info-circle"></vxe-tag>
  </div>
</template>
```

### 4. 边框与圆角

`border` 显示边框，`round` 圆角边框：

```vue
<template>
  <div>
    <vxe-tag content="默认颜色" border></vxe-tag>
    <vxe-tag status="primary" content="主要颜色" border></vxe-tag>
    <vxe-tag status="success" content="成功颜色" border></vxe-tag>
    <vxe-tag content="默认颜色" round></vxe-tag>
    <vxe-tag status="primary" content="主要颜色" round></vxe-tag>
    <vxe-tag status="success" content="成功颜色" round></vxe-tag>
  </div>
</template>
```

### 5. 自定义颜色

`color` 设置预设自定义颜色名；也可以用 `style` 自定义任意文字颜色与背景颜色：

```vue
<template>
  <div>
    <vxe-tag color="gray" content="gray"></vxe-tag>
    <vxe-tag color="orangered" content="orangered"></vxe-tag>
    <vxe-tag color="orange" content="orange"></vxe-tag>
    <vxe-tag color="green" content="green"></vxe-tag>
    <vxe-tag color="blue" content="blue"></vxe-tag>
    <vxe-tag color="purple" content="purple"></vxe-tag>
    <vxe-tag color="pinkpurple" content="pinkpurple" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag color="magenta" content="magenta" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag color="chocolate" content="chocolate" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag color="cyan" content="cyan" icon="vxe-icon-info-circle"></vxe-tag>
    <vxe-tag content="标签1" style="color: #846084;background-color: #f4c9f4;"></vxe-tag>
    <vxe-tag content="标签2" style="color: #627865;background-color: #e7ffea;"></vxe-tag>
  </div>
</template>
```

### 6. 可关闭

`closable` 可关闭，`visible` 支持 `:visible.sync` 双向绑定；`close-icon` 自定义关闭图标；点击关闭按钮触发 `close` 事件：

```vue
<template>
  <div>
    <vxe-tag :visible.sync="val1" content="默认颜色" closable></vxe-tag>
    <vxe-tag content="自定义关闭图标" closable close-icon="vxe-icon-square-close"></vxe-tag>
    <div>
      <vxe-switch v-model="showTag"></vxe-switch>
    </div>
    <vxe-tag v-if="showTag" content="监听 close 事件" closable @close="closeTag"></vxe-tag>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: true,
      showTag: true
    }
  },
  methods: {
    closeTag () {
      this.showTag = false
    }
  }
})
</script>
```

### 7. 加载中

`loading` 显示加载中状态：

```vue
<template>
  <div>
    <vxe-tag content="默认颜色" loading></vxe-tag>
    <vxe-tag status="primary" content="主要颜色" loading></vxe-tag>
    <vxe-tag status="success" content="成功颜色" loading></vxe-tag>
    <vxe-tag status="info" content="信息颜色" icon="vxe-icon-info-circle" loading></vxe-tag>
    <vxe-tag status="warning" content="警告颜色" icon="vxe-icon-info-circle" loading></vxe-tag>
    <vxe-tag status="error" content="危险颜色" icon="vxe-icon-info-circle" loading></vxe-tag>
  </div>
</template>
```

### 8. 点击与双击事件

单击标签触发 `click` 事件，双击触发 `dblclick` 事件：

```vue
<template>
  <div>
    <vxe-tag content="点击标签" @click="clickEvent"></vxe-tag>
    <span style="margin-left: 12px;">{{ statusText }}</span>
    <vxe-tag content="双击标签" @dblclick="dblclickEvent"></vxe-tag>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      statusText: ''
    }
  },
  methods: {
    clickEvent () {
      this.statusText = '点击了标签'
    },
    dblclickEvent () {
      this.statusText = '双击了标签'
    }
  }
})
</script>
```

### 9. 自定义模板

`#default` 插槽自定义内容，`#icon` 插槽自定义图标，`#close-icon` 插槽自定义关闭图标：

```vue
<template>
  <div>
    <vxe-tag>
      <template #default>
        <span>默认标签自定义内容</span>
      </template>
    </vxe-tag>
    <vxe-tag status="primary" content="主要自定义图标">
      <template #icon>
        <vxe-icon name="info-circle-fill"></vxe-icon>
      </template>
    </vxe-tag>
    <vxe-tag content="自定义关闭图标" closable>
      <template #close-icon>
        <vxe-icon name="square-close"></vxe-icon>
      </template>
    </vxe-tag>
  </div>
</template>
```

### 10. 原生提示

`title` 设置原生提示，鼠标悬停查看效果：

```vue
<template>
  <div>
    <vxe-tag title="这是默认标签的原生提示" content="默认颜色"></vxe-tag>
    <vxe-tag title="这是主要标签的原生提示" status="primary" content="主要颜色"></vxe-tag>
    <vxe-tag title="这是成功标签的原生提示" status="success" content="成功颜色"></vxe-tag>
  </div>
</template>
```

## API

### vxe-tag Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| visible | boolean | true |  | 3.9.41 | 是否可视，支持双向绑定 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| status | string |  |  |  | 状态颜色 |
| title | string |  |  |  | 标题 |
| icon | string |  |  |  | 图标 |
| close-icon | string |  |  | 3.9.41 | 自定义关闭图标 |
| closable | boolean | false |  | 3.9.41 | 可关闭 |
| content | string |  |  |  | 内容 |
| round | boolean | false |  | 3.8.25 | 圆角边框 |
| border | boolean | false |  | 3.9.41 | 显示边框 |
| color | string |  | gray,orangered,orange,green,blue,purple,pinkpurple,magenta,chocolate,cyan | 3.9.41 | 自定义颜色 |

### vxe-tag Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |
| icon |  | {} |  |  | 自定义图标模板 |
| close-icon |  | {} |  | 3.9.41 | 自定义关闭图标模板 |

### vxe-tag Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { $event } |  |  | 在单击内容时触发该事件 |
| dblclick |  | { $event } |  |  | 在双击内容时触发该事件 |
| close |  | { visible, $event } |  | 3.9.41 | 在点击关闭按钮时触发该事件 |

## 已知差异

- 官方示例使用 `loading` 属性显示加载中状态（可与 `status`、`icon` 组合使用），API Props 表未列出该属性，以示例为准。
