---
name: vxe-notice-bar
description: 基于 vxe-pc-ui 3.x（Vue 2）通知滚动条代码。当用户要求使用 vxe-notice-bar 展示滚动公告通知时使用，支持滚动内容（content）、滚动方向（direction）、循环滚动（loop）、滚动速度（speed）、动画时间（duration）、尺寸（size）及 prefix、suffix、default 插槽自定义内容。不适用于消息提示弹窗（使用 VxeUI.modal）。
---

# vxe-notice-bar 通知滚动条

通知滚动条用于展示滚动公告通知，典型场景如系统公告、版本说明。

命名约定与易混点：

- 官方示例用 `content` 属性直接设置滚动内容（长文本），也可用 `#default` 插槽自定义内容；`content` 属性未在 API 表列出，以示例为准。
- `direction` 设置滚动方向，可选 `left`（默认，向左滚动）、`right`（向右滚动）。
- `loop` 设置是否循环滚动。
- `speed` 设置滚动速度，可选 `slow`（低速）、`default`（默认，未设置时）、`fast`（快速）。
- `duration` 自定义动画时间，如 `'30'`、`'80s'`，设置越长时间，滚动速度就越慢。
- `size` 值域 `default/medium/small/mini`，未设置时使用默认尺寸。
- `#prefix`、`#suffix` 插槽分别自定义前缀、后缀内容（官方示例放置图标）。
- `start`、`end` 事件在动画滚动开始、结束时触发，回调参数含 `status`、`$event`。
- 组件为无状态滚动展示，示例均不需要脚本代码。

## 最小示例

```vue
<template>
  <div>
    <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

## 关键用法模式

### 1. 滚动方向

通过 `direction` 属性设置滚动方向，`left` 向左滚动（默认）、`right` 向右滚动：

```vue
<template>
  <div>
    <vxe-notice-bar direction="left" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar direction="right" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

### 2. 动画时间

通过 `duration` 属性自定义动画时间来自定义控制速度，设置越长时间，滚动速度就越慢：

```vue
<template>
  <div>
    <vxe-notice-bar duration="30" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar duration="80s" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

### 3. 横向滚动

横向滚动即默认的滚动展示，直接设置 `content` 即可：

```vue
<template>
  <div>
    <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

### 4. 循环滚动

通过 `loop` 属性设置是否循环滚动，可与 `direction` 组合使用：

```vue
<template>
  <div>
    <vxe-notice-bar loop content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar loop direction="right" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

### 5. 尺寸大小

通过 `size` 属性设置尺寸，官方示例演示默认、`medium`、`small`、`mini` 四种尺寸：

```vue
<template>
  <div>
    <vxe-notice-bar content="默认尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar size="medium" content="中等尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar size="small" content="小型尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar size="mini" content="超小尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

### 6. 滚动速度

通过 `speed` 属性设置滚动速度，可选 `slow`（低速）、默认速度（未设置时）、`fast`（快速）：

```vue
<template>
  <div>
    <vxe-notice-bar speed="slow" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
    <vxe-notice-bar speed="fast" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

### 7. 自定义内容（默认插槽）

通过 `#default` 插槽自定义内容：

```vue
<template>
  <div>
    <vxe-notice-bar>
      <template #default>
        <span>vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。</span>
      </template>
    </vxe-notice-bar>
  </div>
</template>
```

### 8. 自定义前缀

通过 `#prefix` 插槽自定义前缀内容，官方示例放置了图标：

```vue
<template>
  <div>
    <vxe-notice-bar direction="right">
      <template #prefix>
        <vxe-icon name="notice-right-fill"></vxe-icon>
      </template>

      <template #default>
        <span>vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。</span>
      </template>
    </vxe-notice-bar>
  </div>
</template>
```

### 9. 自定义后缀

通过 `#suffix` 插槽自定义后缀内容，官方示例放置了图标：

```vue
<template>
  <div>
    <vxe-notice-bar>
      <template #default>
        <span>vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。</span>
      </template>

      <template #suffix>
        <vxe-icon name="notice-left-fill"></vxe-icon>
      </template>
    </vxe-notice-bar>
  </div>
</template>
```

## API

### vxe-notice-bar Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| direction | boolean | "left" | "left" \| "right" |  | 滚动方向 |
| loop | boolean | false |  |  | 是否循环滚动 |
| speed | string |  | "default" \| "fast" \| "slow" |  | 滚动速度 |
| duration | string \| number |  |  |  | 自定义动画时间（例如：'15s'） |

### vxe-notice-bar Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容插槽模板 |
| prefix |  | {} |  |  | 自定义前缀模板 |
| suffix |  | {} |  |  | 自定义后缀模板 |

### vxe-notice-bar Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| start |  | { status, $event } |  | 3.9.28 | 在动画滚动开始时会触发该事件 |
| end |  | { status, $event } |  | 3.9.28 | 在动画滚动结束时会触发该事件 |

## 已知差异

- 官方示例使用 `content` 属性设置滚动内容（长文本公告），API Props 表未列出该属性，以示例为准。
