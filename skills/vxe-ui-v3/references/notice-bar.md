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

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-notice-bar
      content="默认尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
    <vxe-notice-bar
      size="medium"
      content="中等尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
    <vxe-notice-bar
      size="small"
      content="小型尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
    <vxe-notice-bar
      size="mini"
      content="超小尺寸，vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

### 2. 横向滚动

**横向滚动**：演示 `notice-bar` 的横向滚动

```vue
<template>
  <div>
    <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

### 3. 滚动方向

**滚动方向**：向左滚动

```vue
<template>
  <div>
    <vxe-notice-bar
      direction="left"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

**向右滚动**：通过 `direction` 设置排列方向

```vue
<template>
  <div>
    <vxe-notice-bar
      direction="right"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

### 4. 滚动速度

**滚动速度**：低速模式

```vue
<template>
  <div>
    <vxe-notice-bar
      speed="slow"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

**默认速度**：演示 `notice-bar` 的默认速度

```vue
<template>
  <div>
    <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

**快速模式**：通过 `speed` 设置播放速度

```vue
<template>
  <div>
    <vxe-notice-bar
      speed="fast"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

### 5. 动画时间

**动画时间**：可以通过 `duration`='15s' 设置动画时间来自定义控制速度

```vue
<template>
  <div>
    <vxe-notice-bar
      duration="30"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

**滚动速度**：设置越长时间，滚动速度就越慢

```vue
<template>
  <div>
    <vxe-notice-bar
      duration="80s"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

### 6. 循环滚动

**循环滚动**：通过设置 `loop` 是否循环滚动

```vue
<template>
  <div>
    <vxe-notice-bar loop content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
  </div>
</template>
```

**向右滚动**：通过 `loop` 设置循环播放

```vue
<template>
  <div>
    <vxe-notice-bar
      loop
      direction="right"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

### 7. 自定义插槽模板

#### 自定义内容模板

**自定义内容**：通过自定义插槽实现内容，可按需替换默认渲染内容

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

#### 自定义前缀模板

**自定义前缀**：通过自定义插槽实现前缀，可按需替换默认渲染内容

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

#### 自定义后缀模板

**自定义后缀**：通过自定义插槽实现后缀，可按需替换默认渲染内容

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

### 8. 向上滚动
**小提示**：横向支持左右滚动
**小提示**：垂直支持上下滚动
**向上滚动**：通过 `vertical` 和 `direction` 设置向上滚动

```vue
<template>
  <div>
    <vxe-notice-bar
      vertical
      direction="top"
      style="height: 80px"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

**向下滚动**：通过 `vertical` 和 `direction` 设置向下滚动

```vue
<template>
  <div>
    <vxe-notice-bar
      vertical
      direction="bottom"
      style="height: 80px"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```


### 9. 向上滚动
**向上滚动**：通过 `loop` 和 `vertical` 设置向上循环滚动

```vue
<template>
  <div>
    <vxe-notice-bar
      loop
      vertical
      direction="top"
      style="height: 80px"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

**向下滚动**：通过 `loop` 和 `vertical` 设置向下循环滚动

```vue
<template>
  <div>
    <vxe-notice-bar
      loop
      vertical
      direction="bottom"
      style="height: 80px"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```


### 10. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-notice-bar content="这是一段内容提示（有权限）" permission-code="HomePage"></vxe-notice-bar>
    <vxe-notice-bar content="这是一段内容提示（无权限显示）" permission-code="UserDownloadPage"></vxe-notice-bar>
  </div>
</template>
```


### 11. 垂直滚动
**垂直滚动**：通过 `vertical` 开启垂直滚动

```vue
<template>
  <div>
    <vxe-notice-bar
      vertical
      style="height: 80px"
      content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"
    ></vxe-notice-bar>
  </div>
</template>
```

### 12. 关闭按钮
**关闭按钮**：通过 `show-close` 显示关闭按钮，点击后隐藏并触发 close 事件

```vue
<template>
  <div>
    <vxe-notice-bar v-if="visible" show-close content="点击右侧关闭按钮可关闭通知栏并触发 close 事件。" @close="closeEvent"></vxe-notice-bar>
    <div v-else>通知栏已关闭</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      visible: true
    }
  },
  methods: {
    closeEvent() {
      this.visible = false
    }
  }
}
</script>
```


### 13. 状态颜色
**状态颜色**：通过 `status` 设置状态颜色

```vue
<template>
  <div>
    <vxe-notice-bar status="primary" content="主要颜色，vxe-table 企业级表格组件库，高性能实现表格的复杂功能。"></vxe-notice-bar>
    <vxe-notice-bar status="success" content="成功颜色，vxe-table 企业级表格组件库，高性能实现表格的复杂功能。"></vxe-notice-bar>
    <vxe-notice-bar status="info" content="信息颜色，vxe-table 企业级表格组件库，高性能实现表格的复杂功能。"></vxe-notice-bar>
    <vxe-notice-bar status="warning" content="警告颜色，vxe-table 企业级表格组件库，高性能实现表格的复杂功能。"></vxe-notice-bar>
    <vxe-notice-bar status="error" content="错误颜色，vxe-table 企业级表格组件库，高性能实现表格的复杂功能。"></vxe-notice-bar>
  </div>
</template>
```

## API

### vxe-notice-bar Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| vertical | boolean | false |  | 3.22.0 | 是否垂直滚动 |  |
| direction | boolean | "left" | "left" \| "right" |  | 滚动方向 |  |
| loop | boolean | false |  |  | 是否循环滚动 |  |
| speed | string |  | "default" \| "fast" \| "slow" |  | 滚动速度 |  |
| duration | string \| number |  |  |  | 自定义动画时间（例如：'15s'） |  |
| status | string |  | primary, success, info, warning, error | 3.22.3 | 状态颜色 |  |
| show-close | boolean | false |  | 3.22.3 | 是否显示关闭按钮 |  |
| closable | boolean | false |  | 3.22.3 | 已废弃，请使用 show-close |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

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
| close |  | { $event } |  | 3.22.3 | 在关闭时会触发该事件 |

## 已知差异

- 官方示例使用 `content` 属性设置滚动内容（长文本公告），API Props 表未列出该属性，以示例为准。
