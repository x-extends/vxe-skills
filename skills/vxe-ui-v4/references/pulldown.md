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

### 1. 基础

**下拉容器**：使用 `popup-config`.`trigger` 设置点击触发，点击容器展开下拉菜单，展开与隐藏时触发 `visible-change` 事件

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
          <vxe-link class="my-dropdown-link" @click="clickEvent(4)">菜单4</vxe-link>
          <vxe-link class="my-dropdown-link" @click="clickEvent(5)">菜单5</vxe-link>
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

### 2. 配置列表

**配置下拉选项**：通过 `options` 配置下拉选项列表，配合 `popup-config`.`trigger` 设置触发方式与 `show-popup-shadow` 显示面板阴影，点击选项触发 `option-click` 事件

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
  { label: '选项3', value: '3' },
  { label: '选项4', value: '4' },
  { label: '选项5', value: '5' },
  { label: '选项6', value: '6' }
])

const optionClickEvent: VxePulldownEvents.OptionClick = ({ option }) => {
  VxeUI.modal.message({
    content: `点击了${option.value}`,
    status: 'success'
  })
}
</script>
```

### 3. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸大小，支持 xlarge、large、medium、small、mini，未设置时使用默认尺寸，尺寸影响下拉选项的字号与行高

```vue
<template>
  <div>
    <vxe-pulldown v-model="show1" size="xlarge" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">xlarge 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show2" size="large" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">large 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show3" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">默认尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show4" size="medium" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">medium 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show5" size="small" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">small 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show6" size="mini" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">mini 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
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

const show1 = ref(false)
const show2 = ref(false)
const show3 = ref(false)
const show4 = ref(false)
const show5 = ref(false)
const show6 = ref(false)
</script>
```

### 4. 禁用

**禁用**：通过 `disabled` 设置是否禁用，禁用后点击容器不会展开下拉面板，示例中左侧未禁用可正常展开，右侧已禁用无法展开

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

### 5. 固定方向

**固定方向**：通过 `placement` 固定下拉面板的展示方向，支持 top、bottom，未设置时根据容器位置自动计算，示例中分别演示了上方与下方固定展开

```vue
<template>
  <div style="height: 320px;">
    <div style="margin-top: 120px;">
      <vxe-pulldown v-model="show1" placement="bottom" :options="pullOptions" show-popup-shadow>
        <template #default>
          <vxe-button mode="text">下方展开</vxe-button>
          <vxe-icon name="arrow-down"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
    <div style="position: absolute; top: 10px; left: 300px;">
      <vxe-pulldown v-model="show2" placement="top" :options="pullOptions" show-popup-shadow>
        <template #default>
          <vxe-button mode="text">上方展开</vxe-button>
          <vxe-icon name="arrow-up"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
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

const show1 = ref(false)
const show2 = ref(false)
</script>
```

### 6. 弹出面板配置

**弹出面板配置**：通过 `popup-config` 统一配置弹出面板，支持 `trigger` 设置触发方式、`placement` 设置面板方向、`className` 设置面板样式类，示例中左侧为点击触发并自定义面板边框，右侧为手动触发并配合方法切换面板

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

### 7. 元素挂载

**元素挂载**：通过 `transfer` 将下拉面板插入 body 内，适用于容器内嵌到表格或弹窗中被遮挡的场景，示例中两个容器均设置了裁剪溢出，未开启挂载时面板会被裁剪，开启挂载后面板完整显示

```vue
<template>
  <div>
    <div class="transfer-wrapper">
      <vxe-pulldown v-model="show1" :options="pullOptions" show-popup-shadow>
        <template #default>
          <vxe-button mode="text">未开启元素挂载</vxe-button>
          <vxe-icon name="arrow-down"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
    <div class="transfer-wrapper">
      <vxe-pulldown v-model="show2" :options="pullOptions" transfer show-popup-shadow>
        <template #default>
          <vxe-button mode="text">开启元素挂载</vxe-button>
          <vxe-icon name="arrow-down"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
    <p class="transfer-tip">面板被容器裁剪时，开启元素挂载可将面板插入 body 内完整显示</p>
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

const show1 = ref(false)
const show2 = ref(false)
</script>

<style lang="scss" scoped>
.transfer-wrapper {
  display: inline-block;
  overflow: hidden;
  height: 28px;
  margin-right: 16px;
}
.transfer-tip {
  margin-top: 8px;
  color: #999;
}
</style>
```

### 8. 自定义插槽模板

#### 自定义头部插槽模板

**自定义头部插槽模板**：通过 `popup-config`.`trigger` 设置点击触发，使用 header 插槽自定义面板头部内容，示例中头部放置了两个按钮

```vue
<template>
  <div>
    <vxe-pulldown :popup-config="{ trigger: 'click' }" :options="pullOptions" show-popup-shadow @option-click="optionClickEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>

      <template #header>
        <vxe-row style="background-color: chartreuse;">
          <vxe-col>
            <vxe-button mode="text">按钮1</vxe-button>
          </vxe-col>
          <vxe-col>
            <vxe-button mode="text">按钮2</vxe-button>
          </vxe-col>
        </vxe-row>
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
  { label: '选项3', value: '3' },
  { label: '选项4', value: '4' },
  { label: '选项5', value: '5' },
  { label: '选项6', value: '6' }
])

const optionClickEvent: VxePulldownEvents.OptionClick = ({ option }) => {
  VxeUI.modal.message({
    content: `点击了${option.value}`,
    status: 'success'
  })
}
</script>
```

#### 自定义尾部插槽模板

**自定义尾部插槽模板**：通过 `popup-config`.`trigger` 设置点击触发，使用 footer 插槽自定义面板尾部内容，示例中尾部放置了两个按钮

```vue
<template>
  <div>
    <vxe-pulldown :popup-config="{ trigger: 'click' }" :options="pullOptions" show-popup-shadow @option-click="optionClickEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>

      <template #footer>
        <vxe-row style="background-color: chartreuse;">
          <vxe-col>
            <vxe-button mode="text">按钮1</vxe-button>
          </vxe-col>
          <vxe-col>
            <vxe-button mode="text">按钮2</vxe-button>
          </vxe-col>
        </vxe-row>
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
  { label: '选项3', value: '3' },
  { label: '选项4', value: '4' },
  { label: '选项5', value: '5' },
  { label: '选项6', value: '6' }
])

const optionClickEvent: VxePulldownEvents.OptionClick = ({ option }) => {
  VxeUI.modal.message({
    content: `点击了${option.value}`,
    status: 'success'
  })
}
</script>
```

#### 自定义面板插槽模板

**自定义面板插槽模板**：使用 dropdown 插槽自定义面板内容，通过 `popup-config`.`trigger` 设置点击触发，配合 `show-popup-shadow` 显示面板阴影，示例中面板内容为人员投票列表

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :popup-config="{ trigger: 'click' }" :options="pullOptions" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">选择人员</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>

      <template #dropdown>
        <div class="dropdown-body-wrapper">
          <div v-for="item in pullOptions" :key="item.value" class="dropdown-body-item" @click="selectEvent(item)">
            <div class="dropdown-item-img">
              <vxe-image :src="item.imgUrl" width="40" height="40" :show-preview="false"></vxe-image>
            </div>
            <div class="dropdown-item-wrapper">
              <div class="dropdown-body-label">{{ item.label }}</div>
              <div class="dropdown-body-label">投票：{{ item.count }}</div>
            </div>
          </div>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI } from 'vxe-pc-ui'

interface ItemVO {
  label: string
  value: string
  count: number
  imgUrl: string
}

const showPull = ref(false)
const pullOptions = ref<ItemVO[]>([
  { label: '小明', value: '1', count: 998, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar3.jpeg' },
  { label: '张三', value: '2', count: 1035, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar6.jpeg' },
  { label: '老徐', value: '3', count: 4856, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar9.jpeg' },
  { label: '李四', value: '4', count: 1025, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar14.jpeg' },
  { label: '老六', value: '5', count: 1436, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' },
  { label: '小东', value: '6', count: 4756, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar17.jpeg' }
])

const selectEvent = (item: ItemVO) => {
  VxeUI.modal.message({
    content: `点击了${item.value}`,
    status: 'success'
  })
  showPull.value = false
}
</script>

<style lang="scss" scoped>
.dropdown-body-wrapper {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  width: 600px;
  padding: 8px;
  overflow: auto;
}
.dropdown-body-item {
  display: flex;
  flex-direction: row;
  width: 25%;
  cursor: pointer;
  &:hover {
    background-color: rgba(0, 0, 0, 0.1);
  }
}
.dropdown-item-img {
  padding: 10px;
}
.dropdown-item-wrapper {
  display: flex;
  flex-direction: column;
  flex-grow: 1;
  overflow: hidden;
  justify-content: center;
}
.dropdown-body-label {
  text-overflow: ellipsis;
  white-space: nowrap;
  overflow: hidden;
}
</style>
```

### 9. 可搜索的下拉框

**实现可搜索的下拉选择**：使用 `popup-config`.`trigger` 设置触发方式与 `show-popup-shadow` 显示面板阴影，配合 `model-value` 控制面板展开，下拉内容通过 dropdown 插槽自定义实现搜索选择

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
  { label: '选项5', value: '5', isOnline: true },
  { label: '选项6', value: '6', isOnline: false },
  { label: '选项7', value: '7', isOnline: false },
  { label: '选项8', value: '8', isOnline: true },
  { label: '选项9', value: '9', isOnline: false },
  { label: '选项10', value: '10', isOnline: true },
  { label: '选项11', value: '11', isOnline: false },
  { label: '选项12', value: '12', isOnline: false }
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

### 10. 实现人员选择

**实现人员选择**：使用 `popup-config`.`trigger` 设置点击触发，配合 `show-popup-shadow` 显示面板阴影，下拉内容通过 dropdown 插槽自定义实现人员选择

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :popup-config="{ trigger: 'click' }" :options="pullOptions" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">选择人员</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>

      <template #dropdown>
        <div class="dropdown-body-wrapper">
          <div v-for="item in pullOptions" :key="item.value" class="dropdown-body-item" @click="selectEvent(item)">
            <div class="dropdown-item-img">
              <vxe-image :src="item.imgUrl" width="40" height="40" :show-preview="false"></vxe-image>
            </div>
            <div class="dropdown-item-wrapper">
              <div class="dropdown-body-label">{{ item.label }}</div>
              <div class="dropdown-body-label">投票：{{ item.count }}</div>
            </div>
          </div>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI } from 'vxe-pc-ui'

interface ItemVO {
  label: string
  value: string
  count: number
  imgUrl: string
}

const showPull = ref(false)
const pullOptions = ref<ItemVO[]>([
  { label: '小明', value: '1', count: 998, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar3.jpeg' },
  { label: '张三', value: '2', count: 1035, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar6.jpeg' },
  { label: '老徐', value: '3', count: 4856, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar9.jpeg' },
  { label: '李四', value: '4', count: 1025, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar14.jpeg' },
  { label: '老六', value: '5', count: 1436, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' },
  { label: '小东', value: '6', count: 4756, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar17.jpeg' }
])

const selectEvent = (item: ItemVO) => {
  VxeUI.modal.message({
    content: `点击了${item.value}`,
    status: 'success'
  })
  showPull.value = false
}
</script>

<style lang="scss" scoped>
.dropdown-body-wrapper {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  width: 600px;
  padding: 8px;
  overflow: auto;
}
.dropdown-body-item {
  display: flex;
  flex-direction: row;
  width: 25%;
  cursor: pointer;
  &:hover {
    background-color: rgba(0, 0, 0, 0.1);
  }
}
.dropdown-item-img {
  padding: 10px;
}
.dropdown-item-wrapper {
  display: flex;
  flex-direction: column;
  flex-grow: 1;
  overflow: hidden;
  justify-content: center;
}
.dropdown-body-label {
  text-overflow: ellipsis;
  white-space: nowrap;
  overflow: hidden;
}
</style>
```

### 11. 实现下拉表格

**实现下拉表格**：使用 `transfer` 将面板插入 body 内避免被遮挡，配合 `show-popup-shadow` 显示面板阴影与 `popup-config`.`className` 设置面板样式，下拉内容通过 dropdown 插槽自定义实现分页表格

```vue
<template>
  <div>
    <vxe-pulldown ref="pulldownRef" :popup-config="{ className: 'dropdown-table' }" show-popup-shadow transfer>
      <template #default>
        <vxe-input v-model="searchName" suffix-icon="vxe-icon-table" placeholder="实现下拉分页表格" @keyup="keyupEvent" @focus="focusEvent"></vxe-input>
      </template>

      <template #dropdown>
        <div class="dropdown-table-body">
          <vxe-grid v-bind="gridOptions" v-on="gridEvents"></vxe-grid>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGridProps, VxeGridListeners } from 'vxe-table'
import { VxePulldownInstance, VxeWithRequired } from 'vxe-pc-ui'

interface RowVO {
  name: string
  role: string
  sex: string
}

const searchName = ref('')

const mockList: RowVO[] = [
  { name: 'Test1', role: '前端', sex: '男' },
  { name: 'Test2', role: '后端', sex: '女' },
  { name: 'Test3', role: '测试', sex: '男' },
  { name: 'Test43', role: '设计师', sex: '女' },
  { name: 'Test512', role: '前端', sex: '男' },
  { name: 'Test61', role: '前端', sex: '男' },
  { name: 'Test71', role: '设计师', sex: '女' },
  { name: 'Test58', role: '前端', sex: '男' },
  { name: 'Test77', role: '后端', sex: '女' },
  { name: 'Test916', role: '前端', sex: '男' },
  { name: 'Test28', role: '后端', sex: '女' },
  { name: 'Test121', role: '前端', sex: '男' },
  { name: 'Test834', role: '测试', sex: '女' },
  { name: 'Test316', role: '前端', sex: '女' },
  { name: 'Test97', role: '测试', sex: '男' },
  { name: 'Test41', role: '前端', sex: '女' },
  { name: 'Test27', role: '测试', sex: '男' },
  { name: 'Test3218', role: '测试', sex: '女' }
]

const gridOptions = reactive<VxeWithRequired<VxeGridProps<RowVO>, 'pagerConfig'>>({
  border: true,
  autoResize: true,
  loading: false,
  height: '100%',
  rowConfig: {
    isHover: true
  },
  pagerConfig: {
    total: 0,
    currentPage: 1,
    pageSize: 5,
    pageSizes: [5, 10, 20]
  },
  columns: [
    { field: 'name', title: 'Name' },
    { field: 'role', title: 'Role' },
    { field: 'sex', title: 'Sex' }
  ],
  data: []
})

const pulldownRef = ref<VxePulldownInstance>()

const gridEvents: VxeGridListeners<RowVO> = {
  cellClick ({ row }) {
    const $pulldown = pulldownRef.value
    if ($pulldown) {
      searchName.value = row.name
      $pulldown.hidePanel()
    }
  },
  pageChange ({ currentPage, pageSize }) {
    gridOptions.pagerConfig.currentPage = currentPage
    gridOptions.pagerConfig.pageSize = pageSize
    loadList()
  }
}

// 模拟后端接口
const findList = (currentPage = 1, pageSize = 5) => {
  return new Promise<{
    list: RowVO[]
    total: number
  }>(resolve => {
    setTimeout(() => {
      const list = mockList.filter((row) => row.name.indexOf(searchName.value) > -1)
      const limit = (currentPage - 1) * pageSize
      const result = list.slice(limit, limit + pageSize)
      resolve({
        list: result,
        total: list.length
      })
    }, 200)
  })
}

const loadList = () => {
  gridOptions.loading = true
  findList(gridOptions.pagerConfig.currentPage, gridOptions.pagerConfig.pageSize).then(({ list, total }) => {
    gridOptions.data = list
    gridOptions.loading = false
    gridOptions.pagerConfig.total = total
  })
}

const focusEvent = () => {
  const $pulldown = pulldownRef.value
  if ($pulldown) {
    $pulldown.showPanel()
  }
}

const keyupEvent = () => {
  loadList()
}

loadList()
</script>

<style lang="scss">
.dropdown-table {
  .dropdown-table-body {
    width: 600px;
    height: 300px;
  }
}
</style>
```

### 12. 事件监听

**事件监听**：点击下拉容器会触发 `click` 事件，展开面板触发 `show-panel` 事件，关闭面板触发 `hide-panel` 事件，示例中触发后弹出提示信息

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

**事件监听**：面板展开与隐藏时触发 `visible-change` 事件，点击选项时触发 `option-click` 事件，示例中触发后弹出提示信息

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow @visible-change="visibleChangeEvent" @option-click="optionClickEvent">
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

const visibleChangeEvent: VxePulldownEvents.VisibleChange = ({ visible }) => {
  VxeUI.modal.message({
    content: visible ? '面板已展开' : '面板已隐藏',
    status: 'info'
  })
}

const optionClickEvent: VxePulldownEvents.OptionClick = ({ option }) => {
  VxeUI.modal.message({
    content: `触发了 option-click 事件，点击了${option.value}`,
    status: 'success'
  })
}
</script>
```

### 13. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull1" permission-code="HomePage" :popup-config="{ trigger: 'click' }">
      <template #default>
        <vxe-button mode="text" icon="vxe-icon-arrow-down">下拉菜单（有权限）</vxe-button>
      </template>
      <template #dropdown>
        <div>
          <vxe-link @click="clickEvent(1)">菜单1</vxe-link>
          <vxe-link @click="clickEvent(2)">菜单2</vxe-link>
        </div>
      </template>
    </vxe-pulldown>

    <vxe-pulldown v-model="showPull2" permission-code="AddUserBtn1" :popup-config="{ trigger: 'click' }">
      <template #default>
        <vxe-button mode="text" icon="vxe-icon-arrow-down">下拉菜单（权限被禁用）</vxe-button>
      </template>
      <template #dropdown>
        <div>
          <vxe-link @click="clickEvent(1)">菜单1</vxe-link>
          <vxe-link @click="clickEvent(2)">菜单2</vxe-link>
        </div>
      </template>
    </vxe-pulldown>

    <vxe-pulldown v-model="showPull3" permission-code="UserDownloadPage" :popup-config="{ trigger: 'click' }">
      <template #default>
        <vxe-button mode="text" icon="vxe-icon-arrow-down">下拉菜单（无权限显示）</vxe-button>
      </template>
      <template #dropdown>
        <div>
          <vxe-link @click="clickEvent(1)">菜单1</vxe-link>
          <vxe-link @click="clickEvent(2)">菜单2</vxe-link>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showPull1 = ref(false)
const showPull2 = ref(false)
const showPull3 = ref(false)

const clickEvent = (num: number) => {
  showPull1.value = false
  showPull2.value = false
  showPull3.value = false
  console.log(num)
}
</script>
```

## API

### vxe-pulldown Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | boolean | 4.1.18 |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| options | any[] |  |  | 4.1.0 | 配置列表 |  |
| options[].label | string |  |  |  | 显示内容 |  |
| options[].value | string |  |  |  | 选项值 |  |
| trigger | string | manual | manual,click | 4.0.79 | 触发方式 |  |
| class-name | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| popup-class-name | string \| (({}) => string) |  |  |  | 请使用 popup-config.className |  |
| show-popup-shadow | boolean | false |  | 4.0.79 | 显示阴影 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |  |
| destroy-on-close | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| z-index | number |  |  | 4.9.21 | 请使用 popup-config.placement |  |
| popup-config | VxePulldownPropTypes.PopupConfig |  |  | 4.12.0 | 下拉面板配置项 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 4.13.18 | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.width | number, string |  |  |  | 宽度 |  |
| popup-config.height | number, string |  |  |  | 高度 |  |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  | 4.12.0 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |  |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |  |
| permission-code | string |  |  | 4.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 4.22.1 | 自定义权限判断方法 |  |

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
