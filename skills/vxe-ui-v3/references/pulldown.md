---
name: vxe-pulldown
description: 基于 vxe-pc-ui 的 Vue 3 下拉菜单代码。当用户要求点击按钮展开下拉面板时使用，支持下拉内容（#dropdown 插槽或 options 配置）、显示状态（v-model）、面板配置（popup-config）、阴影（show-popup-shadow）、禁用（disabled）及 option-click、visible-change 事件。不适用于输入框选择数据（使用 vxe-select）。
---

# vxe-pulldown 下拉菜单

用于点击按钮展开下拉面板。

命名约定与易混点：

- `v-model` 绑定面板显示状态（布尔），配合事件处理函数控制面板开关。
- `#default` 插槽放置触发按钮，`#dropdown` 插槽自定义面板内容；也可以用 `options`（`label`、`value` 字段）配置选项列表，配合 `option-click` 事件。
- `popup-config.trigger` 值域 `default`、`icon`、`manual`，默认 `manual`；旧的顶层 `trigger`、`placement`、`z-index`、`transfer`、`popup-class-name` 属性已废弃，请使用 `popup-config` 对应字段。
- `popup-config.placement`、`popup-config.defaultPlacement` 值域 `top`、`bottom`；`popup-config.width`、`height`、`className`、`transfer` 配置面板外观与挂载。
- `show-popup-shadow` 显示阴影，`disabled` 禁用，`size` 值域 `xlarge/large/default/medium/small/mini`。
- 事件：`option-click`（`{ option }`）、`show-panel`、`hide-panel`、`visible-change`（`{ visible }`）；官方示例还使用了 `@click` 事件。
- 实例方法：`showPanel()`、`hidePanel()`、`togglePanel()`、`isPanelVisible()`。
- 易混：输入框选择数据使用 `vxe-select`；树形数据下拉选择使用 `vxe-tree-select`。

## 最小示例

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :popup-config="{ trigger: 'click' }">
      <template #default>
        <vxe-button mode="text" icon="vxe-icon-arrow-down">下拉菜单</vxe-button>
      </template>
      <template #dropdown>
        <div>
          <vxe-link>菜单1</vxe-link>
          <vxe-link>菜单2</vxe-link>
          <vxe-link>菜单3</vxe-link>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showPull = ref(false)
</script>
```

## 关键用法模式

### 1. 基础用法（插槽自定义内容）

`#default` 插槽放置触发按钮，`#dropdown` 插槽自定义面板内容，`v-model` 控制显示：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :popup-config="{ trigger: 'click' }" @visible-change="visibleChangeEvent">
      <template #default>
        <vxe-button mode="text" icon="vxe-icon-arrow-down">下拉菜单</vxe-button>
      </template>
      <template #dropdown>
        <div>
          <vxe-link class="my-dropdown-link" @click="clickEvent(1)">菜单1</vxe-link>
          <vxe-link class="my-dropdown-link" @click="clickEvent(2)">菜单2</vxe-link>
          <vxe-link class="my-dropdown-link" @click="clickEvent(3)">菜单3</vxe-link>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxePulldownEvents } from 'vxe-pc-ui'

const showPull = ref(false)

const clickEvent = (num: number) => {
  showPull.value = false
  console.log(num)
}

const visibleChangeEvent: VxePulldownEvents.VisibleChange = ({ visible }) => {
  console.log('展开/隐藏', visible)
}
</script>

<style lang="scss" scoped>
.my-dropdown-link {
  display: block;
  text-align: center;
  line-height: 28px;
}
</style>
```

### 2. options 配置与选项点击

用 `options`（`label`、`value`）配置选项列表，监听 `option-click` 事件：

```vue
<template>
  <div>
    <vxe-pulldown :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow @option-click="optionClickEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxePulldownPropTypes, VxePulldownEvents } from 'vxe-pc-ui'

const pullOptions = ref<VxePulldownPropTypes.Options>([
  { label: '选项1', value: '1' },
  { label: '选项2', value: '2' },
  { label: '选项3', value: '3' }
])

const optionClickEvent: VxePulldownEvents.OptionClick = ({ option }) => {
  VxeUI.modal.message({
    content: `点击了${option.value}`,
    status: 'success'
  })
}
</script>
```

### 3. 事件监听

监听 `show-panel`、`hide-panel`、`visible-change` 事件（官方示例同时使用了 `click` 事件）：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow @click="clickEvent" @show-panel="showPanelEvent" @hide-panel="hidePanelEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxePulldownPropTypes, VxePulldownEvents } from 'vxe-pc-ui'

const pullOptions = ref<VxePulldownPropTypes.Options>([
  { label: '选项1', value: '1' },
  { label: '选项2', value: '2' },
  { label: '选项3', value: '3' }
])

const showPull = ref(false)

const clickEvent: VxePulldownEvents.Click = () => {
  VxeUI.modal.message({
    content: '触发了 click 事件',
    status: 'info'
  })
}

const showPanelEvent: VxePulldownEvents.ShowPanel = () => {
  VxeUI.modal.message({
    content: '触发了 show-panel 事件',
    status: 'success'
  })
}

const hidePanelEvent: VxePulldownEvents.HidePanel = () => {
  VxeUI.modal.message({
    content: '触发了 hide-panel 事件',
    status: 'warning'
  })
}
</script>
```

### 4. 面板配置 popup-config

通过 `popup-config` 配置触发方式（`click`、`manual`）、方向、附加样式类；`manual` 模式下可用实例方法 `togglePanel()` 切换面板：

```vue
<template>
  <div>
    <vxe-pulldown ref="pulldownRef" v-model="show1" :popup-config="popupConfig" :options="pullOptions">
      <template #default>
        <vxe-button mode="text">点击触发</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show2" :popup-config="manualConfig" :options="pullOptions" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">手动触发</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-button style="margin-left: 16px;" mode="text" @click="toggleEvent">切换面板</vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxePulldownPropTypes } from 'vxe-pc-ui'

const pullOptions = ref<VxePulldownPropTypes.Options>([
  { label: '选项1', value: '1' },
  { label: '选项2', value: '2' },
  { label: '选项3', value: '3' }
])

const popupConfig = ref<VxePulldownPropTypes.PopupConfig>({
  trigger: 'click',
  placement: 'bottom',
  className: 'demo-pulldown-popup'
})

const manualConfig = ref<VxePulldownPropTypes.PopupConfig>({
  trigger: 'manual',
  placement: 'bottom'
})

const pulldownRef = ref()

const show1 = ref(false)
const show2 = ref(false)

const toggleEvent = () => {
  pulldownRef.value.togglePanel()
}
</script>

<style lang="scss">
.demo-pulldown-popup {
  border: 1px solid #409eff;
}
</style>
```

### 5. 禁用与阴影

`disabled` 禁用下拉，`show-popup-shadow` 显示阴影：

```vue
<template>
  <div>
    <vxe-pulldown v-model="show1" :options="pullOptions" show-popup-shadow @visible-change="visibleChangeEvent">
      <template #default>
        <vxe-button mode="text">未禁用</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show2" disabled :options="pullOptions" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">已禁用</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxePulldownPropTypes, VxePulldownEvents } from 'vxe-pc-ui'

const pullOptions = ref<VxePulldownPropTypes.Options>([
  { label: '选项1', value: '1' },
  { label: '选项2', value: '2' },
  { label: '选项3', value: '3' }
])

const show1 = ref(false)
const show2 = ref(false)

const visibleChangeEvent: VxePulldownEvents.VisibleChange = ({ visible }) => {
  VxeUI.modal.message({
    content: visible ? '面板已展开' : '面板已隐藏',
    status: 'info'
  })
}
</script>
```

### 6. 可搜索的下拉面板

`#dropdown` 插槽配合输入框可实现可搜索的下拉选择（官方 select 示例）：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" show-popup-shadow>
      <template #default>
        <vxe-input v-model="searchName" placeholder="可搜索的下拉框" @focus="focusEvent" @keyup="keyupEvent"></vxe-input>
      </template>
      <template #dropdown>
        <div class="dropdown-select">
          <div v-for="item in list" :key="item.value" class="list-item1" @click="selectEvent(item)">
            <i class="vxe-icon-user-fill"></i>
            <span>{{ item.label }}</span>
            <vxe-tag v-if="item.isOnline" class="is-online" status="success">在线</vxe-tag>
          </div>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

interface ItemVO {
  label: string
  value: string
  isOnline: boolean
}

const mockData: ItemVO[] = [
  { label: '选项1', value: '1', isOnline: false },
  { label: '选项2', value: '2', isOnline: true },
  { label: '选项3', value: '3', isOnline: true },
  { label: '选项4', value: '4', isOnline: false },
  { label: '选项5', value: '5', isOnline: true }
]

const showPull = ref(false)
const searchName = ref('')
const list = ref<ItemVO[]>(mockData)

const focusEvent = () => {
  showPull.value = true
}

const keyupEvent = () => {
  list.value = searchName.value ? mockData.filter((item) => item.label.indexOf(searchName.value) > -1) : mockData
}

const selectEvent = (item: ItemVO) => {
  searchName.value = item.label
  showPull.value = false
  list.value = mockData
}
</script>

<style lang="scss" scoped>
.dropdown-select {
  height: 200px;
  overflow: auto;
  border-radius: 4px;
  border: 1px solid #dcdfe6;
}
.list-item1 {
  position: relative;
  padding: 6px 4px;
  cursor: pointer;
  &:hover {
    background-color: rgba(0, 0, 0, 0.1);
  }
  .is-online {
    position: absolute;
    top: 0;
    font-size: 12px;
  }
}
</style>
```

## API

### vxe-pulldown Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | boolean | 4.1.18 |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| options | any[] |  |  | 4.1.0 | 配置列表 |
| options[].label | string |  |  |  | 显示内容 |
| options[].value | string |  |  |  | 选项值 |
| trigger | string | manual | manual,click | 4.0.79 | 触发方式 |
| class-name | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| popup-class-name | string \| (({}) => string) |  |  |  | 请使用 popup-config.className |
| show-popup-shadow | boolean | false |  | 4.0.79 | 显示阴影 |
| disabled | boolean | false |  |  | 是否禁用 |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |
| destroy-on-close | boolean | false |  |  | 在下拉容器关闭时销毁内容 |
| z-index | number |  |  | 4.9.21 | 请使用 popup-config.placement |
| popup-config | VxePulldownPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |
| popup-config.width | number, string |  |  |  | 宽度 |
| popup-config.height | number, string |  |  |  | 高度 |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  | 4.12.0 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |

### vxe-pulldown Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 显示的内容 |
| header |  | {} |  |  | 自定义弹窗容器头部模板 |
| dropdown |  |  |  |  | 下拉面板显示的内容 |
| footer |  | {} |  |  | 自定义弹窗容器底部模板 |

### vxe-pulldown Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option-click |  | { option, $event } |  | 4.1.0 | 用于 options，在下拉选项被点击时触发该事件 |
| show-panel |  | { $event } |  | 4.3.16 | 在下拉面板被点击显示时触发该事件 |
| hide-panel |  | { $event } |  |  | 在下拉面板被点击隐藏时触发该事件 |
| visible-change |  | { visible } |  | 4.3.34 | 下拉面板显示或隐藏时会触发该事件 |

### vxe-pulldown Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| isPanelVisible() | Promise |  |  |  | 判断下拉面板是否可视 |
| togglePanel() | Promise |  |  |  | 切换下拉面板 |
| showPanel() | Promise |  |  |  | 显示下拉面板 |
| hidePanel() | Promise |  |  |  | 隐藏下拉面板 |

## 已知差异

- 官方示例（pulldown/events/Demo1）监听 `@click` 事件（处理器类型 `VxePulldownEvents.Click`），API Events 章节仅列出 `option-click`、`show-panel`、`hide-panel`、`visible-change`；组件 TS 类型 `VxePulldownEmits` 中包含 `'click'`，以示例为准。
