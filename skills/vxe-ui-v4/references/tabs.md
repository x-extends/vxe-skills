---
name: vxe-tabs
description: 基于 vxe-pc-ui 的 Vue 3 编写页签切换代码。当用户要求使用 vxe-tabs / vxe-tab-pane 创建标签页（含卡片、圆角卡片、边框卡片风格），或调整 type、position、options、close-config、refresh-config、before-change-method、trigger 等属性时使用。
---

# vxe-tabs 页签（含 vxe-tab-pane）

命名约定与易混点：

- 页签两种写法：**模板式**（`vxe-tabs` 内写 `vxe-tab-pane`，内容用 `#default` 插槽）与**数据式**（`options` 数组 + `slots.default` 映射具名插槽 `#defaultN`）。
- `type` 取值默认（无）/`card`/`border-card`/`round-card`；`position` 取值 `top/bottom/left/right`；`padding` 显示边距。
- 关闭页签用 `close-config`（`enabled`、`before-method`、`visible-method`），监听 `@tab-close`/`@tab-close-fail`；旧属性 `show-close`、`before-close-method` 已废弃。
- 切换拦截用 `before-change-method`（返回 boolean/ Promise<boolean>），拦截失败触发 `@tab-change-fail`。
- `trigger="manual"` 时不响应点击切换，用实例方法 `prev()/next()` 手动切换。
- 图标统一 `vxe-icon-*` 前缀。

## 最小示例

```vue
<template>
  <div>
    <vxe-tabs>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>
```

## 关键用法模式

### 1. 页签风格与尺寸

`type` 切换风格：`card`（卡片）、`border-card`（边框卡片）、`round-card`（圆角卡片）；`padding` 显示内容边距；`height`、`width` 固定整体尺寸（内容超出时滚动）；`size` 值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-tabs type="card" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
    </vxe-tabs>
    <vxe-tabs type="border-card" :height="140" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>
          <div>内容1</div>
          <div>内容1</div>
          <div>内容1</div>
        </template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>
          <div>内容2</div>
          <div>内容2</div>
          <div>内容2</div>
        </template>
      </vxe-tab-pane>
    </vxe-tabs>
    <vxe-tabs v-model="selectTab" type="round-card" :height="140" padding>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const selectTab = ref('1')
</script>
```

### 2. 页签位置 position

`position` 取值 `top`（默认）/`bottom`/`left`/`right`，控制页签栏相对内容的位置：

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" :position="tabPosition">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题3" name="3">
        <template #default>内容3</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

### 3. 数据式页签 options

`options` 数组每项配置 `name`、`title`、`icon`、`slots`（`slots.default` 映射 `vxe-tabs` 上的具名插槽，如 `#default1`）；`vxe-tab-pane` 的 `#title` 插槽自定义标题内容（参数 `{ title }`）：

```vue
<template>
  <div>
    <vxe-tabs :height="140" :options="tabList">
      <template #default1>
        <div>内容1</div>
      </template>
      <template #default2>
        <div>内容2</div>
      </template>
      <template #default3>
        <div>内容3</div>
      </template>
    </vxe-tabs>

    <vxe-tabs v-model="selectTab">
      <vxe-tab-pane title="标题1" name="1">
        <template #title="{ title }">
          <span style="color: red">{{ title }}</span>
        </template>
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', icon: 'vxe-icon-home', slots: { default: 'default1' } },
  { name: '2', title: '标题2', icon: 'vxe-icon-envelope', slots: { default: 'default2' } },
  { name: '3', title: '标题3', icon: 'vxe-icon-setting', slots: { default: 'default3' } }
])
</script>
```

### 4. 关闭页签 close-config

`close-config.enabled` 启用关闭按钮；`before-method` 关闭前确认（返回 boolean/Promise<boolean>，支持同步或异步）；`visible-method` 控制某些页签是否显示关闭按钮；`@tab-close` 参数 `{ name, nextName }` 中移除数据并切换选中；拦截失败触发 `@tab-close-fail`：

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      type="round-card"
      :height="140"
      :options="tabList"
      :close-config="closeConfig"
      @tab-close="tabCloseEvent"
      @tab-close-fail="tabCloseFailEvent"
    >
      <template #default1>
        <div>内容1</div>
      </template>
      <template #default2>
        <div>内容2</div>
      </template>
      <template #default3>
        <div>内容3</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const closeConfig = ref<VxeTabsPropTypes.CloseConfig>({
  enabled: true,
  beforeMethod () {
    // 支持同步或异步
    return VxeUI.modal.confirm({
      content: '请确认是否关闭？'
    }).then(type => {
      if (type === 'confirm') {
        return true
      }
      return false
    })
  },
  visibleMethod ({ name }) {
    if (name === '1' || name === '3') {
      return false
    }
    return true
  }
})

const tabCloseEvent: VxeTabsEvents.TabClose = ({ name, nextName }) => {
  VxeUI.modal.message({
    content: '已关闭',
    status: 'success'
  })
  tabList.value = tabList.value.filter(item => item.name !== name)
  selectTab.value = nextName
}

const tabCloseFailEvent: VxeTabsEvents.TabCloseFail = () => {
  VxeUI.modal.message({
    content: '阻止关闭',
    status: 'warning'
  })
}
</script>
```

### 5. 切换拦截 before-change-method

`before-change-method` 返回 boolean/Promise<boolean> 决定当前页签是否允许切换；切换成功触发 `@tab-change`（参数 `{ name, oldName, newName }`），被拦截触发 `@tab-change-fail`：

```vue
<template>
  <div>
    <vxe-tabs
      v-model="selectTab"
      padding
      :height="140"
      :options="tabList"
      :before-change-method="beforeChangeMethod"
      @tab-change="tabChangeEvent"
      @tab-change-fail="tabChangeFailEvent"
    >
      <template #default1>
        <div>内容1</div>
      </template>
      <template #default2>
        <div>内容2</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeTabsPropTypes, VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref<VxeTabsPropTypes.ModelValue>('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } }
])

const beforeChangeMethod: VxeTabsPropTypes.BeforeChangeMethod = () => {
  // 支持同步或异步
  return VxeUI.modal.confirm({
    content: '请确认是否切换？'
  }).then(type => {
    if (type === 'confirm') {
      return true
    }
    return false
  })
}

const tabChangeEvent: VxeTabsEvents.TabChange = ({ name }) => {
  VxeUI.modal.message({
    content: `已切换到新页签 name=${name}`,
    status: 'success'
  })
}

const tabChangeFailEvent: VxeTabsEvents.TabChangeFail = ({ name }) => {
  VxeUI.modal.message({
    content: `阻止切换 ${name}`,
    status: 'warning'
  })
}
</script>
```

### 6. 手动触发 trigger 与刷新

`trigger="manual"` 时点击页签不切换，用实例方法 `prev()/next()` 手动切换（配合上一步/下一步按钮）；`refresh-config.enabled` 启用页签刷新按钮，`queryMethod` 为刷新时调用的异步方法，`showLoading` 控制刷新时是否显示加载中：

```vue
<template>
  <div>
    <vxe-tabs ref="tabsRef" v-model="selectTab" :height="140" :options="tabList" trigger="manual">
      <template #default1>
        <div>内容1</div>
      </template>
      <template #default2>
        <div>内容2</div>
      </template>
      <template #default3>
        <div>内容3</div>
      </template>
    </vxe-tabs>

    <div>
      <vxe-button status="primary" :disabled="selectTab === '1'" @click="prevEvent">上一步</vxe-button>
      <vxe-button status="primary" :disabled="selectTab === '3'" @click="nextEvent">下一步</vxe-button>
    </div>

    <vxe-tabs v-model="selectTab2" :height="140" :options="tabList" :refresh-config="refreshConfig">
      <template #default1>
        <div>内容1</div>
      </template>
      <template #default2>
        <div>内容2</div>
      </template>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes, VxeTabsInstance } from 'vxe-pc-ui'

const tabsRef = ref<VxeTabsInstance>()

const selectTab = ref('1')
const selectTab2 = ref('1')

const tabList = ref<VxeTabsPropTypes.Options>([
  { name: '1', title: '标题1', slots: { default: 'default1' } },
  { name: '2', title: '标题2', slots: { default: 'default2' } },
  { name: '3', title: '标题3', slots: { default: 'default3' } }
])

const refreshConfig = ref<VxeTabsPropTypes.RefreshConfig>({
  enabled: true,
  queryMethod () {
    // 模拟后台接口
    return new Promise<void>(resolve => {
      setTimeout(() => {
        resolve()
      }, 500)
    })
  }
})

const prevEvent = () => {
  const $tabs = tabsRef.value
  if ($tabs) {
    $tabs.prev()
  }
}

const nextEvent = () => {
  const $tabs = tabsRef.value
  if ($tabs) {
    $tabs.next()
  }
}
</script>
```

### 7. 权限码、预加载与内容显隐

`vxe-tab-pane` 的 `permission-code` 设置权限码（无权限时页签不可见/不可切换）；`preload` 预加载页签内容；`show-body` 为 `false` 时只显示页签栏不显示面板内容：

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" padding>
      <vxe-tab-pane title="标题1" name="1" permission-code="xxx">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
    </vxe-tabs>

    <vxe-tabs v-model="selectTab" :position="tabPosition" :show-body="false">
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsPropTypes } from 'vxe-pc-ui'

const selectTab = ref('1')
const tabPosition = ref<VxeTabsPropTypes.Position>('top')
</script>
```

### 8. 插槽与事件

`vxe-tabs` 插槽：`#header`/`#footer`（参数 `{ name }`，面板头/尾）、`#tab-prefix`/`#tab-suffix`（参数 `{ name }`，页签前/后缀）；`vxe-tab-pane` 插槽：`#title`、`#title-prefix`、`#title-suffix`（参数 `{ name, title }`）。事件：`@tab-change`、`@tab-close`、`@tab-click`（参数 `{ name }`）、`@tab-load`（页签加载时）：

```vue
<template>
  <div>
    <vxe-tabs v-model="selectTab" @tab-click="tabClickEvent" @tab-load="tabLoadEvent">
      <template #header="{ name }">
        <span>头部 {{ name }}</span>
      </template>
      <template #footer="{ name }">
        <span>底部 {{ name }}</span>
      </template>
      <vxe-tab-pane title="标题1" name="1">
        <template #default>内容1</template>
      </vxe-tab-pane>
      <vxe-tab-pane title="标题2" name="2">
        <template #default>内容2</template>
      </vxe-tab-pane>
    </vxe-tabs>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeTabsEvents } from 'vxe-pc-ui'

const selectTab = ref('1')

const tabClickEvent: VxeTabsEvents.TabClick = ({ name }) => {
  console.log('点击页签:', name)
}

const tabLoadEvent: VxeTabsEvents.TabLoad = ({ name }) => {
  console.log('加载页签:', name)
}
</script>
```

## API

### vxe-tabs Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini | 4.9.20 | 尺寸大小 |
| options | VxeTabsPropTypes.Options |  |  |  | 配置页签列表 |
| options.title | string |  |  |  | 页签标题 |
| options.name | string |  |  |  | 页签唯一 Name |
| options.icon | string |  |  |  | 图标 |
| options.titleWidth | string |  |  |  | 标题宽度 |
| options.titleAlign | string |  |  |  | 对齐方式 |
| options.preload | boolean | false |  | 4.0.90 | 是否预加载 |
| options.permissionCode | string |  |  | 4.0.40 | 权限码 |
| width | number \| string |  |  | 4.6.36 | 宽度 |
| height | number \| string |  |  |  | 高度 |
| destroy-on-close | string |  |  |  | 页签关闭时销毁内容 |
| title-width | number \| string |  |  |  | 标题宽度 |
| title-align | string |  |  |  | 标题对齐方式 |
| type | string |  | "card" \| "border-card" \| "round-card" |  | 类型 |
| position | string | top | top,bottom,left,right | 4.6.36 | 页签显示位置 |
| show-body | boolean | true |  | 4.6.37 | 是否显示面板内容 |
| padding | boolean |  |  |  | 显示边距 |
| trigger | string | click | manual,click | 4.0.90 | 触发方式 |
| before-change-method | ({ name }) => boolean \| Promise<boolean> |  |  | 4.1.0 | 页签切换方法，该方法的返回值用来决定当前页签是否允许切换 |
| show-close | boolean | false |  | 4.1.0 | 已废弃，请使用 close-config |
| before-close-method | ({ name }) => boolean |  |  | 4.1.0 | 已废弃，请使用 close-config.beforeMethod |
| close-config | any | 继承 setConfig.tabs.closeConfig |  | 4.7.23 | 关闭配置项 |
| close-config.enabled | boolean | false |  |  | 是否启用 |
| close-config.visibleMethod | ({ name }) => boolean |  |  |  | 显示关闭按钮方法，该方法的返回值用来决定当前页签的关闭按钮是否显示 |
| close-config.beforeMethod | ({ name }) => boolean \| Promise<boolean> |  |  |  | 页签关闭之前方法，该方法的返回值用来决定当前页签是否允许关闭 |
| refresh-config | any | 继承 setConfig.tabs.refreshConfig |  | 4.7.23 | 刷新配置项 |
| refresh-config.enabled | boolean | false |  |  | 是否启用 |
| refresh-config.showLoading | boolean | true |  | 4.6.38 | 点击页签刷新后是否显示加载中 |
| refresh-config.visibleMethod | ({ name }) => boolean |  |  |  | 显示刷新按钮方法，该方法的返回值用来决定当前页签的刷新按钮是否显示 |
| refresh-config.queryMethod | ({ name }) => Promise<any> |  |  |  | 查询方法 |
| use-scrollbar | boolean | false |  | 4.19.8 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeTabsPropTypes.ScrollbarConfig |  |  | 4.19.8 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 4.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 4.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.20.12 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 4.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.className | string |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 4.19.0 |  |
| scrollbar-config.viewClassName | string |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |

### vxe-tabs Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| tab-prefix |  | { name } |  | 4.6.45 | 自定义页签前缀模板 |
| tab-suffix |  | { name } |  | 4.6.45 | 自定义页签后缀模板 |
| header |  | { name } |  | 4.6.36 | 自定义面板头部模板 |
| footer |  | { name } |  | 4.6.36 | 自定义面板底部模板 |

### vxe-tabs Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, name, oldName, newName, $event } |  |  | 在点击页签发生改变时触发该事件 |
| tab-change |  | { value, name, oldName, newName, $event } |  | 4.2.15 | 在点击页签发生改变时触发该事件 |
| tab-change-fail |  | { value, name, oldName, newName, $event } |  |  | 用于 beforeChangeMethod，在点击页签切换失败是会触发该事件 |
| tab-close |  | { value, name, nextNam, $event } |  |  | 在点击页签关闭时触发该事件 |
| tab-close-fail |  | { value, name, nextName, $event } |  |  | 用于 beforeCloseMethod，在点击页签关闭失败是会触发该事件 |
| tab-click |  | { name, $event } |  |  | 当页签被点击时会触发改事件 |
| tab-load |  | { name } |  |  | 当页签被加载时会触发改事件 |

### vxe-tabs Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prev() |  |  |  | 4.1.2 | 手动切换上一个页签 |
| next() |  |  |  | 4.1.2 | 手动切换下一个页签 |

### vxe-tab-pane Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title | string |  |  |  | 页签标题 |
| name | string |  |  |  | 页签唯一 Name |
| icon | string |  |  |  | 图标 |
| title-width | string |  |  |  | 标题宽度 |
| title-align | string |  |  |  | 标题对齐方式 |
| preload | boolean | false |  | 4.0.90 | 是否预加载 |
| permission-code | string |  |  | 4.0.40 | 权限码 |

### vxe-tab-pane Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | {} |  |  | 自定义标题模板 |
| title-prefix |  | { name, title } |  | 4.6.45 | 自定义标题前缀模板 |
| title-suffix |  | { name, title } |  | 4.6.45 | 自定义标题后缀模板 |
