---
name: vxe-collapse
description: 基于 vxe-pc-ui 3.x（Vue 2）编写折叠面板代码。当用户要求使用 vxe-collapse / vxe-collapse-pane 创建折叠面板，设置面板标题（title）与唯一 name、图标（icon）、预加载（preload）、展开项双向绑定（v-model）、边框（border）与边距（padding）、配置式 options 或自定义标题/内容模板时使用。不适用于树形导航等其他折叠展示场景。
---

# vxe-collapse 折叠面板（含 vxe-collapse-pane）

命名约定与易混点：

- 每个面板是 `vxe-collapse-pane`，`title` 设置标题、`name` 为唯一标识，内容写在默认插槽中。
- `v-model` 绑定当前展开面板的 name 数组（string[]），展开/收起会同步更新绑定值。
- 展开收起面板时触发 `change` 事件（携带 `name`、`value`、`$event`）和 `toggle-expand` 事件（携带 `expanded`、`name`、`$event`）。
- `padding`（默认 `true`）控制边距显示，`border`（默认 `false`）控制边框显示；`size` 值域 `xlarge/large/default/medium/small/mini`。
- 配置式使用 `options`（类型 `VxeCollapsePropTypes.Options`），列表项支持 `title`、`name`、`icon`、`titleWidth`、`titleAlign`、`preload`、`permissionCode`。
- 官方示例还使用 `expand-config` 属性配置面板展开行为（如 `showIcon: false` 不显示图标），以及 `vxe-collapse-pane` 的 `preload` 属性预加载内容。

## 最小示例

```vue
<template>
  <div>
    <vxe-collapse>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

## 关键用法模式

### 1. 基础用法

通过 `vxe-collapse-pane` 声明面板，`title` 设置标题、`name` 设置唯一标识，默认插槽放置内容：

```vue
<template>
  <div>
    <vxe-collapse>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>这是一段内容内容1这是一段内容内容1这是一段内容内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          <div>这是一段内容内容2这是一段内容内容2</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3">
        <template #default>
          <div>这是一段内容内容3这是一段内容内容3</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

### 2. 不显示图标

通过 `expand-config` 配置 `showIcon: false` 隐藏面板图标：

```vue
<template>
  <div>
    <vxe-collapse :expand-config="expandConfig">
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>这是一段内容内容1这是一段内容内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          <div>这是一段内容内容2</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeCollapsePropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const expandConfig: VxeCollapsePropTypes.ExpandConfig = {
      showIcon: false
    }

    return {
      expandConfig
    }
  }
})
</script>
```

### 3. 边框与边距

通过 `padding`、`border` 属性控制边距与边框的显示（`padding` 默认显示，`border` 默认不显示）：

```vue
<template>
  <div>
    <vxe-collapse padding border>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>这是一段内容内容1这是一段内容内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          <div>这是一段内容内容2</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
    <vxe-collapse :padding="false">
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>这是一段内容内容1这是一段内容内容1</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

### 4. 图标

通过 `vxe-collapse-pane` 的 `icon` 属性设置面板图标：

```vue
<template>
  <div>
    <vxe-collapse padding>
      <vxe-collapse-pane title="标题1" name="1" icon="vxe-icon-home">内容1</vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">内容2</vxe-collapse-pane>
      <vxe-collapse-pane title="标题3" name="3" icon="vxe-icon-setting">内容3</vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

### 5. 绑定值

通过 `v-model` 绑定展开面板的 name 数组，展开收起时同步更新：

```vue
<template>
  <div>
    <div>{{ vals }}</div>
    <vxe-collapse v-model="vals" padding>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          <div>这是一段内容内容1这是一段内容内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题2" name="2">
        <template #default>
          <div>这是一段内容内容2</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      vals: []
    }
  }
})
</script>
```

### 6. 预加载

通过 `vxe-collapse-pane` 的 `preload` 属性设置为预加载，内容将立刻加载而不是等展开时再加载：

```vue
<template>
  <div>
    <vxe-collapse>
      <vxe-collapse-pane title="标题1" name="1">
        <template #default>
          {{ myCollapse1 }}这是一段内容内容1这是一段内容内容1
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane title="标题3（预加载）" name="3" preload>
        <template #default>
          {{ myCollapse3 }}这是一段内容内容3这是一段内容内容3
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  computed: {
    myCollapse1 () {
      console.log('加载面板1')
      return '加载面板1'
    },
    myCollapse3 () {
      console.log('加载面板3')
      return '加载面板3'
    }
  }
})
</script>
```

### 7. 配置式

通过 `options` 配置面板列表，列表项用 `slots: { default: '插槽名' }` 关联面板上的具名插槽模板：

```vue
<template>
  <div>
    <vxe-collapse :options="itemList" padding border>
      <template #default1>
        <div>内容1</div>
        <div>内容1</div>
      </template>

      <template #default2>
        <div>内容2</div>
        <div>内容2</div>
      </template>
    </vxe-collapse>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeCollapsePropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const itemList: VxeCollapsePropTypes.Options = [
      { name: '1', title: '标题1', slots: { default: 'default1' } },
      { name: '2', title: '标题2', slots: { default: 'default2' } }
    ]

    return {
      itemList
    }
  }
})
</script>
```

### 8. 自定义标题模板

通过 `vxe-collapse-pane` 的 `#title` 插槽自定义标题内容：

```vue
<template>
  <div>
    <vxe-collapse padding border>
      <vxe-collapse-pane name="1">
        <template #title>
          <div style="color:red">标题1</div>
        </template>

        <template #default>
          <div>内容1</div>
        </template>
      </vxe-collapse-pane>
      <vxe-collapse-pane name="2">
        <template #title>
          <div style="color:blue">标题2</div>
        </template>

        <template #default>
          <div>内容2</div>
        </template>
      </vxe-collapse-pane>
    </vxe-collapse>
  </div>
</template>
```

## API

### vxe-collapse Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string[] |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| padding | boolean | true |  |  | 显示边距 |
| border | boolean | false |  | 4.15.5 | 显示边框 |
| options | VxeCollapsePropTypes.Options |  |  |  | 列表配置 |
| options.title | string |  |  |  | 标题 |
| options.name | string |  |  |  | 唯一 Name |
| options.icon | string |  |  |  | 图标 |
| options.titleWidth | string |  |  |  | 标题宽度 |
| options.titleAlign | string |  |  |  | 对齐方式 |
| options.preload | boolean | false |  |  | 是否预加载 |
| options.permissionCode | string |  |  |  | 权限码 |

### vxe-collapse Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change | { name, value, $event } |  |  | 3.4.19 | 在展开关闭面板时会触发该事件 |
| toggle-expand |  | { expanded, name, $event } |  | 3.5.5 | 模板被展开或折叠时会触发该事件 |

### vxe-collapse-pane Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title | string |  |  |  | 标题 |
| name | string |  |  |  | 唯一 Name |
| icon | string |  |  |  | 图标 |
| permission-code | string |  |  |  | 权限码 |

## 已知差异

- 官方示例使用 `expand-config` 属性配置面板展开行为（如 `:expand-config="expandConfig"` 设置 `showIcon: false` 不显示图标），API 表未列出该属性；库类型 `VxeCollapsePropTypes.ExpandConfig` 存在，以示例为准。
- 官方示例使用 `vxe-collapse-pane` 的 `preload` 属性预加载内容，API 表仅在 `options.preload` 列出预加载，未列出面板组件的 `preload` 属性；库类型中存在 `preload?: boolean`，以示例为准。
- 官方配置式示例在 `options` 列表项中使用 `slots: { default: 'defaultN' }` 关联面板上的 `#defaultN` 具名插槽模板，API 表的 options 字段未列出 `slots` 字段，以示例为准。
- 官方示例通过 `vxe-collapse-pane` 的 `#title` 具名插槽自定义标题内容，API 表无 Slots 章节、未列出该插槽，以示例为准。
