---
name: vxe-form-design
description: 基于 vxe-design 的 Vue 3 表单设计器代码。当用户要求使用 vxe-form-design 创建零代码拖拉拽表单设计器时使用，支持自定义控件分组（widgets）、样式设置面板（show-style-setting）、PC/移动端设计（show-pc、show-mobile）、右键菜单（menu-config）及通过 getConfig/loadConfig 生成与加载表单 JSON，配套渲染视图组件 vxe-form-view。不适用于普通表单渲染（使用 vxe-form）。注意：组件与类型来自独立的 vxe-design 包。
---

# vxe-form-design 表单设计器

vxe-design 提供的零代码表单设计器，拖拉拽直接生成表单 JSON 数据，配套渲染视图组件 vxe-form-view 生成可交互表单。

命名约定与易混点：

- **组件与类型来自独立包 `vxe-design`（不是 `vxe-pc-ui`）**：类型用 `VxeFormDesignPropTypes`、`VxeFormDesignInstance`、`VxeFormViewPropTypes` 从 `vxe-design` 导入；需 `import VxeUIDesign from 'vxe-design'` 并 `app.use(VxeUIDesign)`，样式引入 `vxe-design/lib/style.css`。
- `widgets` 设置控件分组列表：分组用 `group`（内置分组，如 `'base'`）或 `customGroup`（自定义分组名）二者其一，`children` 为控件名数组（如 `'VxeInput'`、`'VxeSelect'`）。
- `height` 设置设计器高度（默认 400）。
- `show-style-setting` 显示样式设置面板；`show-pc`（默认 `true`）、`show-mobile`（默认 `false`）分别控制 PC 端、移动端设计区。
- 通过组件 ref 调用实例方法：`getConfig()` 获取当前表单 JSON，`loadConfig(config)` 加载表单配置。
- 配套渲染视图组件为 `vxe-form-view`（根据表单 JSON 生成表单），不要与 `vxe-form` 混淆。
- 示例中的 `vxe-button` 为 vxe-pc-ui 辅助组件（需另行安装 vxe-pc-ui），非本设计器必需。

## 最小示例

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

## 关键用法模式

### 1. 使用设计器

#### 基础配置

##### 内置控件配置

**内置控件配置**：通过 `widgets` 配置内置控件，拖拽设计表单，点击按钮获取表单 JSON 数据

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

##### 自定义控件分组

**自定义控件分组**：通过 `widgets`.`customGroup` 自定义左侧控件分组名称

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" />
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    customGroup: '输入控件',
    children: [
      'VxeInput'
    ]
  },
  {
    customGroup: '下拉控件',
    children: [
      'VxeSelect'
    ]
  },
  {
    customGroup: '开关控件',
    children: [
      'VxeSwitch'
    ]
  },
  {
    customGroup: '其他控件',
    children: [
      'VxeRadioGroup'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

##### 显示样式配置

**显示样式配置**：通过 `show-style-setting` 来启用样式设置面板

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" show-style-setting></vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput',
      'VxeSelect'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

#### 右键菜单

##### 右键菜单

**右键菜单**：通过 `menu-config`.`options` 来配置右键菜单

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :menu-config="menuConfig" :height="800" show-style-setting></vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive, nextTick } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])

const menuConfig = reactive<VxeFormDesignPropTypes.MenuConfig>({
  options: [
    [
      { code: '1', name: '新增' },
      { code: '2', name: '删除' },
      {
        code: '3',
        name: '审批',
        children: [
          { code: '4', name: '通过' },
          { code: '5', name: '不通过' }
        ]
      },
      { code: '6', name: '查看' }
    ],
    [
      {
        code: '11',
        name: '更多操作',
        children: [
          { code: '13', name: '编辑' },
          { code: '14', name: '取消' }
        ]
      },
      { code: '10', name: '驳回' }
    ]
  ]
})

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}

nextTick(() => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    const defaultConfigJSON = { formConfig: { title: '', pcVisible: true, pcVertical: true, pcTitleBold: false, pcTitleColon: false, pcTitleAlign: '', pcTitleWidth: '', pcTitleWidthUnit: '', mobileVisible: true, mobileVertical: true, mobileTitleBold: false, mobileTitleColon: false, mobileTitleAlign: '', mobileTitleWidth: '', mobileTitleWidthUnit: '' }, widgetData: [{ id: 100109, field: 'input100109', title: '输入框', name: 'input', required: false, hidden: false, options: { placeholder: '' }, children: [], model: { update: false, value: null } }, { id: 100110, field: 'textarea100110', title: '文本域', name: 'textarea', required: false, hidden: false, options: { placeholder: '' }, children: [], model: { update: false, value: null } }, { id: 100111, field: 'VxeInput100111', title: '输入框', name: 'VxeInput', required: false, hidden: false, options: { placeholder: '' }, children: [], model: { update: false, value: null } }, { id: 100112, field: 'VxeDatePicker100112', title: '日期', name: 'VxeDatePicker', required: false, hidden: false, options: { placeholder: '', defaultValue: { type: '', value: '' } }, children: [], model: { update: false, value: null } }] }
    $formDesign.loadConfig(defaultConfigJSON)
  }
})
</script>
```

#### 多端配置

##### 仅移动端

**仅移动端**：通过 `show-pc` 和 `show-mobile` 只显示移动端设计器

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" :show-pc="false" show-mobile show-style-setting></vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'layout',
    children: [
      'row'
    ]
  },
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

##### 同时配置 PC 端和移动端

**同时配置 PC 端和移动端**：通过 `show-mobile` 开启移动端设计器，与 PC 端设计器同时显示

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-button status="primary" @click="clickEvent">获取json</vxe-button>
      <vxe-form-design ref="formDesignRef" :widgets="formDesignWidgets" :height="800" show-mobile show-style-setting></vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes, VxeFormDesignInstance } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'layout',
    children: [
      'row'
    ]
  },
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])

const clickEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    console.log(JSON.stringify($formDesign.getConfig()))
  }
}
</script>
```

#### 视图转换

##### 生成表单视图

**生成表单视图**：点击按钮，通过 `getConfig` 获取表单设计器的 JSON 数据，传给 vxe-form-view 渲染表单

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-tip status="success" title="表单设计器步骤">
        <div>第一步，拖拽创建可视化表单 JSON，再传给列表设计器</div>
        <div>第二步，根据 Form JSON 生成表单视图</div>
      </vxe-tip>

      <vxe-tabs v-model="selectTab" padding>
        <vxe-tab-pane title="第一步，创建JSON" name="1">
          <vxe-form-design ref="formDesignRef" :height="800" show-mobile show-style-setting></vxe-form-design>
        </vxe-tab-pane>

        <vxe-tab-pane title="第二步，生成视图" name="2">
          <vxe-button status="success" @click="formViewEvent">点击生成表单</vxe-button>
          <vxe-form-view v-model="formData" :config="designConfig" @submit="submitEvent">
            <template #footer>
              <div v-if="designConfig">
                <vxe-button type="submit" status="primary" content="提交"></vxe-button>
                <vxe-button type="reset" content="重置"></vxe-button>
              </div>
            </template>
          </vxe-form-view>
        </vxe-tab-pane>
      </vxe-tabs>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref, nextTick } from 'vue'
import { VxeFormDesignInstance, VxeFormViewPropTypes } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()
const designConfig = ref<VxeFormViewPropTypes.Config>()
const formData = ref()

const selectTab = ref('1')

const formViewEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    designConfig.value = $formDesign.getConfig()
    console.log(JSON.stringify(designConfig.value))
  }
}

const submitEvent = () => {
  console.log('提交表单', formData.value)
}

nextTick(() => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    const defaultConfigJSON = { formConfig: { title: '', pcVisible: true, pcVertical: true, pcTitleBold: false, pcTitleColon: false, pcTitleAlign: '', pcTitleWidth: '', pcTitleWidthUnit: '', mobileVisible: true, mobileVertical: true, mobileTitleBold: false, mobileTitleColon: false, mobileTitleAlign: '', mobileTitleWidth: '', mobileTitleWidthUnit: '' }, widgetData: [{ id: 100109, field: 'input100109', title: '输入框', name: 'input', required: false, hidden: false, options: { placeholder: '' }, children: [], model: { update: false, value: null } }, { id: 100110, field: 'textarea100110', title: '文本域', name: 'textarea', required: false, hidden: false, options: { placeholder: '' }, children: [], model: { update: false, value: null } }, { id: 100111, field: 'VxeInput100111', title: '输入框', name: 'VxeInput', required: false, hidden: false, options: { placeholder: '' }, children: [], model: { update: false, value: null } }, { id: 100112, field: 'VxeDatePicker100112', title: '日期', name: 'VxeDatePicker', required: false, hidden: false, options: { placeholder: '', defaultValue: { type: '', value: '' } }, children: [], model: { update: false, value: null } }] }
    $formDesign.loadConfig(defaultConfigJSON)
  }
})
</script>
```

#### 自定义插槽模板

##### 自定义标题模板

**自定义标题模板**：通过自定义插槽实现标题模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-form-design :widgets="formDesignWidgets" :height="800" show-style-setting>
        <template #title>
          <vxe-notice-bar speed="fast" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </template>
      </vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes } from 'vxe-design'

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])
</script>
```

##### 自定义标题前缀模板

**自定义标题前缀模板**：通过自定义插槽实现标题前缀模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-form-design :widgets="formDesignWidgets" :height="800" show-style-setting>
        <template #title-prefix>
          <vxe-button status="primary">按钮1</vxe-button>
          <vxe-button status="success">按钮2</vxe-button>
          <vxe-button status="error">按钮3</vxe-button>
        </template>
      </vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes } from 'vxe-design'

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])
</script>
```

##### 自定义标题后缀模板

**自定义标题后缀模板**：通过自定义插槽实现标题后缀模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-form-design :widgets="formDesignWidgets" :height="800" show-style-setting>
        <template #title-suffix>
          <vxe-button status="primary">按钮1</vxe-button>
          <vxe-button status="success">按钮2</vxe-button>
          <vxe-button status="error">按钮3</vxe-button>
        </template>
      </vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes } from 'vxe-design'

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])
</script>
```

##### 自定义头部模板

**自定义头部模板**：通过自定义插槽实现头部模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-form-design :widgets="formDesignWidgets" :height="800" show-style-setting>
        <template #header>
          <vxe-notice-bar speed="fast" content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
        </template>
      </vxe-form-design>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignPropTypes } from 'vxe-design'

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'VxeInput'
    ]
  }
])
</script>
```

## 扩展插件（官方）

官方扩展插件示例取自官方文档仓库 `other4`，按目标组件归集；每个插件先给出安装要点，再按官方导航分组给出场景示例。示例一律照抄官方编译产物（TS 版），不重写语法。

### 渲染 ant-design-vue 组件（plugin-render-antd）

**插件说明**：该插件提供了在表格中渲染第三方组件，用于兼容 ant-design-vue 组件库

**安装（NPM）**

```shell
npm install vxe-pc-ui vxe-table @vxe-ui/plugin-render-antd
# 或者
yarn add vxe-pc-ui vxe-table @vxe-ui/plugin-render-antd
# 或者
pnpm add vxe-pc-ui vxe-table @vxe-ui/plugin-render-antd
```

**使用（方式一）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderAntd from '@vxe-ui/plugin-render-antd'
import '@vxe-ui/plugin-render-antd/dist/style.css'
// ...

VxeUI.use(VxeUIPluginRenderAntd, {
  // prefixCls: 'ant'
})

createApp(App).use(VxeUIBase).use(VxeUITable).mount('#app')
// ...
```

**使用（方式二）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderAntd from '@vxe-ui/plugin-render-antd'
import '@vxe-ui/plugin-render-antd/dist/style.css'
// ...

import { AInput, AInputNumber, ASelect, ACascader, ADatePicker, ATimePicker } from 'ant-design-vue'
// ...
VxeUIPluginRenderAntd.component(AInput)
VxeUIPluginRenderAntd.component(AInputNumber)
VxeUIPluginRenderAntd.component(ASelect)
VxeUIPluginRenderAntd.component(ACascader)
VxeUIPluginRenderAntd.component(ADatePicker)
VxeUIPluginRenderAntd.component(ATimePicker)
// ...

VxeUI.use(VxeUIPluginRenderAntd)

createApp(App).use(VxeUIBase).use(VxeUITable).mount('#app')
// ...
```

**CDN 安装**：官方示例页 `https://vxeui.com/resource/useCdn/plugin-render-antd-v4.html`；生产环境建议自托管并锁定版本号。

**注意事项**
- 兼容性提示：适配插件用于解决使用第三方组件时无法选中的问题，比如下拉框等无法选中被自动关闭的问题
- 对应的第三方组件库 ant-design-vue 需自行去安装，安装完成对应的组件库后就可以在表格中使用了
- 使用 NPM 安装
- 自行去安装对应的第三方组件；如果需要使用配置式，则需要全局安装
- 使用了自动导入的插件
- 由于是通过插件自动注入的，所以无法识别到组件，需手动注册组件
- 不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号，锁定版本的方法请查看第三方的说明。

#### FormDesign 表单设计器

**渲染视图**

在表单设计器中渲染 ant-design-vue 的组件

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-tip status="success" title="表单设计器步骤">
        <div>第一步，拖拽创建可视化表单 JSON，再传给列表设计器</div>
        <div>第二步，根据 Form JSON 生成表单视图</div>
      </vxe-tip>

      <vxe-tabs v-model="selectTab" padding>
        <vxe-tab-pane title="第一步，创建JSON" name="1">
          <vxe-form-design ref="formDesignRef" :height="800" :widgets="formDesignWidgets" show-mobile />
        </vxe-tab-pane>

        <vxe-tab-pane title="第二步，生成视图" name="2">
          <vxe-button status="success" @click="formViewEvent">点击生成表单</vxe-button>
          <vxe-form-view v-model="formData" :config="designConfig" @submit="submitEvent">
            <template #footer>
              <div v-if="designConfig">
                <vxe-button type="submit" status="primary" content="提交"></vxe-button>
                <vxe-button type="reset" content="重置"></vxe-button>
              </div>
            </template>
          </vxe-form-view>
        </vxe-tab-pane>
      </vxe-tabs>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignInstance, VxeFormDesignPropTypes, VxeFormViewPropTypes } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()
const designConfig = ref<VxeFormViewPropTypes.Config>()
const formData = ref()

const selectTab = ref('1')

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'AInputWidget',
      'ATextareaWidget',
      'ANumberInputWidget',
      'ADatePickerWidget',
      'ASelectWidget',
      'ARadioWidget',
      'ACheckboxWidget',
      'ASwitchWidget'
    ]
  },
  {
    group: 'layout',
    children: [
      'title',
      'row',
      'subtable'
    ]
  }
])

const formViewEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    designConfig.value = $formDesign.getConfig()
  }
}

const submitEvent = () => {
  console.log('提交表单', formData.value)
}
</script>
```

### 渲染 element 组件（plugin-render-element）

**插件说明**：该插件提供了在表格中渲染第三方组件，用于兼容 element-plus 组件库

**安装（NPM）**

```shell
npm install vxe-pc-ui vxe-table @vxe-ui/plugin-render-element
# 或者
yarn add vxe-pc-ui vxe-table @vxe-ui/plugin-render-element
# 或者
pnpm add vxe-pc-ui vxe-table @vxe-ui/plugin-render-element
```

**使用（方式一）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderElement from '@vxe-ui/plugin-render-element'
import '@vxe-ui/plugin-render-element/dist/style.css'
// ...

VxeUI.use(VxeUIPluginRenderElement)

createApp(App).use(VxeUIBase).use(VxeUITable).mount('#app')
// ...
```

**使用（方式二）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderElement from '@vxe-ui/plugin-render-element'
import '@vxe-ui/plugin-render-element/dist/style.css'
// ...

import { ElInput, ElInputNumber, ElSelect, ElCascader, ElDatePicker, ElTimeSelect } from 'element-plus'
// ...
VxeUIPluginRenderElement.component(ElInput)
VxeUIPluginRenderElement.component(ElInputNumber)
VxeUIPluginRenderElement.component(ElSelect)
VxeUIPluginRenderElement.component(ElCascader)
VxeUIPluginRenderElement.component(ElDatePicker)
VxeUIPluginRenderElement.component(ElTimeSelect)
// ...

VxeUI.use(VxeUIPluginRenderElement)

createApp(App).use(VxeUIBase).use(VxeUITable).mount('#app')
// ...
```

**CDN 安装**：官方示例页 `https://vxeui.com/resource/useCdn/plugin-render-element-v4.html`；生产环境建议自托管并锁定版本号。

**注意事项**
- 兼容性提示：适配插件用于解决使用第三方组件时无法选中的问题，比如下拉框等无法选中被自动关闭的问题
- 对应的第三方组件库 element-plus 需自行去安装，安装完成对应的组件库后就可以在表格中使用了
- 使用 NPM 安装，全局安装方式
- 自行去安装对应的第三方组件；如果需要使用配置式，则需要全局安装
- 使用了自动导入的插件
- 由于是通过插件自动注入的，所以无法识别到组件，需手动注册组件
- 不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号，锁定版本的方法请查看第三方的说明。

#### FormDesign 表单设计器

**渲染视图**

在表单设计器中渲染 element-plus 的组件

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-tip status="success" title="表单设计器步骤">
        <div>第一步，拖拽创建可视化表单 JSON，再传给列表设计器</div>
        <div>第二步，根据 Form JSON 生成表单视图</div>
      </vxe-tip>

      <vxe-tabs v-model="selectTab" padding>
        <vxe-tab-pane title="第一步，创建JSON" name="1">
          <vxe-form-design ref="formDesignRef" :height="800" :widgets="formDesignWidgets" show-mobile />
        </vxe-tab-pane>

        <vxe-tab-pane title="第二步，生成视图" name="2">
          <vxe-button status="success" @click="formViewEvent">点击生成表单</vxe-button>
          <vxe-form-view v-model="formData" :config="designConfig" @submit="submitEvent">
            <template #footer>
              <div v-if="designConfig">
                <vxe-button type="submit" status="primary" content="提交"></vxe-button>
                <vxe-button type="reset" content="重置"></vxe-button>
              </div>
            </template>
          </vxe-form-view>
        </vxe-tab-pane>
      </vxe-tabs>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignInstance, VxeFormDesignPropTypes, VxeFormViewPropTypes } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()
const designConfig = ref<VxeFormViewPropTypes.Config>()
const formData = ref()

const selectTab = ref('1')

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'ElInputWidget',
      'ElTextareaWidget',
      'ElNumberInputWidget',
      'ElDatePickerWidget',
      'ElSelectWidget',
      'ElRadioWidget',
      'ElCheckboxWidget',
      'ElSwitchWidget'
    ]
  },
  {
    group: 'layout',
    children: [
      'title',
      'row',
      'subtable'
    ]
  }
])

const formViewEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    designConfig.value = $formDesign.getConfig()
  }
}

const submitEvent = () => {
  console.log('提交表单', formData.value)
}
</script>
```

### 渲染 wangEditor 富文本（plugin-render-wangeditor）

**插件说明**：该插件提供了在 Vxe 组件中适配渲染第三方组件，用于兼容 wangEditor 富文本编辑器

**安装（NPM）**

```shell
npm install vxe-pc-ui vxe-table @vxe-ui/plugin-render-wangeditor @wangeditor/editor
# 或者
yarn add vxe-pc-ui vxe-table @vxe-ui/plugin-render-wangeditor @wangeditor/editor
# 或者
pnpm add vxe-pc-ui vxe-table @vxe-ui/plugin-render-wangeditor @wangeditor/editor
```

**使用（方式一（推荐））**

文件 `index.html`：

```html
            %3Clink%20rel%3D%22stylesheet%22%20href%3D%22https%3A%2F%2Fcdn.jsdelivr.net%2Fnpm%2F%40wangeditor%2Feditor%405.1.23%2Fdist%2Fcss%2Fstyle.css%22%3E
            <!--引入 js-->
            %3Cscript%20type%3D%22text%2Fjavascript%22%20src%3D%22https%3A%2F%2Fcdn.jsdelivr.net%2Fnpm%2F%40wangeditor%2Feditor%405.1.23%2Fdist%2Findex.js%22%3E%3C%2Fscript%3E
            "
>
```

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderWangEditor, { WangEditor } from '@vxe-ui/plugin-render-wangeditor'
import '@vxe-ui/plugin-render-wangeditor/dist/style.css'
// ...

// 确保 window.wangEditor 变量存在即表示安装完成
VxeUI.use(VxeUIPluginRenderWangEditor, {
  // 自定义上传图片方法
  uploadImageMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  },
  // 自定义上传视频方法
  uploadVideoMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  }
})

// （可选组件）安装后可以独立使用
app.use(WangEditor)
// app.component('CustomWangEditor', WangEditor)

createApp(App).use(VxeUIBase).use(VxeUITable).mount('#app')
// ...
```

**使用（方式二）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderWangEditor, { WangEditor } from '@vxe-ui/plugin-render-wangeditor'
import '@vxe-ui/plugin-render-wangeditor/dist/style.css'
import * as wangEditor from '@wangeditor/editor'
// ...

VxeUI.use(VxeUIPluginRenderWangEditor, {
  wangEditor,
  // 自定义上传图片方法
  uploadImageMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  },
  // 自定义上传视频方法
  uploadVideoMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  }
})

// （可选组件）安装后可以独立使用
app.use(WangEditor)
// app.component('CustomWangEditor', WangEditor)

createApp(App).use(VxeUIBase).use(VxeUITable).mount('#app')
// ...
```

**CDN 安装**：官方示例页 `https://vxeui.com/resource/useCdn/plugin-render-wangeditor-v4.html`；生产环境建议自托管并锁定版本号。

**注意事项**
- 在 html 引入插件库，使用第三方 CDN 方式记得锁定版本号，避免受到非兼容性更新的影响
- 不建议将第三方的 CDN 地址用于正式环境，因为该连接随时都可能会失效，建议将对应的包下载到本地后在引入
- 使用 NPM 安装
- 不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号，锁定版本的方法请查看第三方的说明。

#### FormDesign 表单设计器

**渲染视图**

在表单设计器中渲染 wangEditor 的组件

```vue
<template>
  <div>
    <div class="row-wrapper">
      <vxe-tip status="success" title="表单设计器步骤">
        <div>第一步，拖拽创建可视化表单 JSON，再传给列表设计器</div>
        <div>第二步，根据 Form JSON 生成表单视图</div>
      </vxe-tip>

      <vxe-tabs v-model="selectTab" padding>
        <vxe-tab-pane title="第一步，创建JSON" name="1">
          <vxe-form-design ref="formDesignRef" :height="800" :widgets="formDesignWidgets" show-mobile />
        </vxe-tab-pane>

        <vxe-tab-pane title="第二步，生成视图" name="2">
          <vxe-button status="success" @click="formViewEvent">点击生成表单</vxe-button>
          <vxe-form-view v-model="formData" :config="designConfig" @submit="submitEvent">
            <template #footer>
              <div v-if="designConfig">
                <vxe-button type="submit" status="primary" content="提交"></vxe-button>
                <vxe-button type="reset" content="重置"></vxe-button>
              </div>
            </template>
          </vxe-form-view>
        </vxe-tab-pane>
      </vxe-tabs>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeFormDesignInstance, VxeFormDesignPropTypes, VxeFormViewPropTypes } from 'vxe-design'

const formDesignRef = ref<VxeFormDesignInstance>()
const designConfig = ref<VxeFormViewPropTypes.Config>()
const formData = ref()

const selectTab = ref('1')

const formDesignWidgets = ref<VxeFormDesignPropTypes.Widgets>([
  {
    group: 'base',
    children: [
      'WangEditorWidget'
    ]
  },
  {
    group: 'layout',
    children: [
      'title',
      'row',
      'subtable'
    ]
  }
])

const formViewEvent = () => {
  const $formDesign = formDesignRef.value
  if ($formDesign) {
    designConfig.value = $formDesign.getConfig()
  }
}

const submitEvent = () => {
  console.log('提交表单', formData.value)
}
</script>
```

## API

### vxe-form-design Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string |  | "small" \| "medium" \| "mini" |  | 尺寸 |  |
| height | number \| string | 400 |  |  | 高度 |  |
| widgets | any[] |  |  |  | 自定义控件分组列表 |  |
| widgets[].group |  |  |  |  | 使用内置分组 |  |
| widgets[].customGroup |  |  |  |  | 自定义分组名称 |  |
| widgets[].children | string[] |  |  |  | 控件列表 |  |
| show-pc | boolean | true |  |  | 显示电脑端设计 |  |
| show-mobile | boolean | false |  |  | 显示移动端设计 |  |
| show-style-setting | boolean | false |  | 4.1.0 | 是否显示样式设置面板 |  |
| form-render | any |  |  |  | 表单渲染 |  |
| form-render.name | string |  |  |  | 名称 |  |
| menu-config | VxeFormDesignPropTypes.MenuConfig |  |  | 4.12.1 | 右键菜单配置项 |  |
| menu-config.enabled | boolean | false |  |  | 是否启用 |  |
| menu-config.options |  |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 4.21.26 |  |  |
| menu-config.options.prefixConfig |  |  |  |  |  |  |
| menu-config.options.prefixConfig.icon | string |  |  |  |  |  |
| menu-config.options.prefixConfig.content | string |  |  |  |  |  |
| menu-config.options.prefixConfig.className | string |  |  |  |  |  |
| menu-config.options.prefixIcon | string |  |  |  |  |  |
| menu-config.options.suffixConfig |  |  |  |  |  |  |
| menu-config.options.suffixConfig.icon | string |  |  |  |  |  |
| menu-config.options.suffixConfig.content | string |  |  |  |  |  |
| menu-config.options.suffixConfig.className | string |  |  |  |  |  |
| menu-config.options.suffixIcon | string |  |  |  |  |  |
| menu-config.options.className | string |  |  |  |  |  |
| menu-config.options.loading | boolean | false |  |  |  |  |
| menu-config.options.visible | boolean | true |  |  |  |  |
| menu-config.options.disabled | boolean | false |  |  |  |  |
| menu-config.options.children | array |  |  |  |  |  |
| menu-config.options.children[].code | string |  |  |  |  |  |
| menu-config.options.children[].name | string |  |  |  |  |  |
| menu-config.options.children[].permissionCode | string |  |  | 4.21.26 |  |  |
| menu-config.options.children[].prefixConfig |  |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.icon | string |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.content | string |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.className | string |  |  |  |  |  |
| menu-config.options.children[].prefixIcon | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig |  |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.icon | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.content | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.className | string |  |  |  |  |  |
| menu-config.options.children[].suffixIcon | string |  |  |  |  |  |
| menu-config.options.children[].className | string |  |  |  |  |  |
| menu-config.options.children[].loading | boolean | false |  |  |  |  |
| menu-config.options.children[].visible | boolean | true |  |  |  |  |
| menu-config.options.children[].disabled | boolean | false |  |  |  |  |
| menu-config.options.children[].params | any |  |  |  |  |  |
| menu-config.options.children[].slots |  |  |  |  |  |  |
| menu-config.options.children[].slots.content |  | { option } |  |  |  |  |
| menu-config.options.params | any |  |  |  |  |  |
| menu-config.options.slots |  |  |  |  |  |  |
| menu-config.options.slots.content |  | { option } |  |  |  |  |
| menu-config.visibleMethod | ({ widget, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |  |

### vxe-form-design Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | {} |  | 4.0.2 | 自定义标题的模板 |
| title-prefix |  | {} |  | 4.0.2 | 自定义标题前缀模板 |
| title-suffix |  | {} |  | 4.0.2 | 自定义标题后缀模板 |
| header |  | {} |  |  | 自定义头部模板 |

### vxe-form-design Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| widget-click |  | { widget, $event } |  | 4.1.0 | 点击选中控件设会触发该事件 |
| widget-add |  | { newWidget, $event } |  | 4.1.0 | 点击新增控件设会触发该事件 |
| widget-copy |  | { widget, newWidget, $event } |  | 4.1.0 | 点击复制控件设会触发该事件 |
| widget-remove |  | { widget, $event } |  | 4.1.0 | 点击删除控件设会触发该事件 |
| widget-drag |  | { widget, $event } |  | 4.1.0 | 拖拽控件设会触发该事件 |
| widget-menu |  | { widget, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，控件被鼠标右键时触发该事件 |
| menu-click |  | { widget, menu, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

### vxe-form-design Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getConfig() |  |  |  |  | 获取配置 |
| loadConfig(config) |  |  |  |  | 加载配置 |
| clearConfig() |  |  |  |  | 清除配置 |
| openStyleSetting() |  |  |  |  | 手动打开样式设置面板 |
| refreshPreviewView() |  |  |  |  | 手动刷新预览视图 |

### vxe-form-view Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |  |
| config | any |  |  |  | 设计器配置 |  |
| readonly | boolean | false |  |  | 设置表单为只读状态，所有被支持的控件会默认继承该属性，在只读模式中，校验功能将被不会生效 |  |
| disabled | boolean | false |  |  | 设置表单为禁用状态，所有被支持的控件会默认继承该属性，在禁用模式中，校验功能是有效的 |  |
| view-render | boolean | true |  |  | 视图渲染 |  |
| view-render.name | string |  |  |  | 名称 |  |
| create-form-config | (params: {}) => any |  |  |  | 自定义创建表单数据 |  |

### vxe-form-view Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadConfig(config) |  |  |  |  | 加载设计器配置 |
| reloadConfig(config) |  |  |  |  | 重新加载设计器配置 |
| clearConfig() |  |  |  |  | 清除配置 |
| parseConfig(config) | { formConfig, formRules, formData, widgetData } | config: VxeFormDesignDefines.FormDesignConfig |  |  | 解析配置 |
| updateWidgetStatus(updateWidgetStatus) | Promise<any> | widget?: any |  |  | 更新控件状态 |
| reset() | Promise<any> |  |  |  | 重置表单 |
| validate() | Promise<ErrMap> |  |  |  | 对表单进行校验 |
| validateWidget(widget) | Promise<ErrMap> | widget?: any |  |  | 对指定控件进行校验 |
| clearValidate(widget) | Promise | widget?: any |  |  | 手动清除校验 |
