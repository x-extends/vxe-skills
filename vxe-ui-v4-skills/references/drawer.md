---
name: vxe-drawer
description: 基于 vxe-pc-ui 的 Vue 3 抽屉代码。当用户要求使用 vxe-drawer 从页面边缘滑出面板时使用，支持滑出方向（position：top/bottom/left/right）、尺寸（size、width、height）、标题与确认/取消按钮、关闭前拦截（before-hide-method）、遮罩与 ESC 关闭、拖拽调整尺寸（resize）及自定义插槽。不适用于模态对话框（使用 vxe-modal）。
---

# vxe-drawer 抽屉

用于从页面边缘滑出展示内容，支持四个方向与确认/取消操作。

命名约定与易混点：

- 通过 `v-model` 控制显隐；`position` 设置滑出方向，可选 `top`、`bottom`、`left`、`right`（默认 `right`）。
- `title` 设置标题，`show-footer` 显示底部栏，`show-confirm-button`/`show-cancel-button` 显示确认/取消按钮，`confirm-button-text`/`cancel-button-text` 设置按钮文字。
- `size` 设置尺寸（`xlarge`/`large`/`default`/`medium`/`small`/`mini`，默认继承上下文），`width`/`height` 设置具体宽高。
- `before-hide-method` 在关闭前拦截（返回 Promise，`reject` 阻止关闭），配合 `loading` 显示加载态。
- `mask-closable` 点击遮罩关闭（默认 `false`）、`esc-closable` 按 ESC 关闭（默认 `false`）、`show-close` 显示右上角关闭图标（默认 `true`）。
- `resize` 开启边缘拖拽调整尺寸；`padding` 控制内容区内边距（官方示例使用，API Props 表未列出，差异见文末说明）。
- `transfer` + `append-to` 将抽屉挂载到指定元素（`append-to` 选择器需在该组件渲染前已存在）。
- 抽屉用 `vxe-drawer`，模态对话框用 `vxe-modal`，二者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题" :width="600">
      <template #default>
        <div>内容</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showPopup = ref(false)
</script>
```

## 关键用法模式

### 1. 基础用法

通过 `v-model` 控制显隐，`position` 设置滑出方向（`left`/`right`/`top`/`bottom`，默认 `right`）：

```vue
<template>
  <div>
    <vxe-button content="左侧打开" @click="showDrawer1 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer1" position="left">
      <template #default>
        <div>内容</div>
      </template>
    </vxe-drawer>

    <vxe-button content="右侧打开" @click="showDrawer2 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer2" position="right">
      <template #default>
        <div>内容</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showDrawer1 = ref(false)
const showDrawer2 = ref(false)
</script>
```

### 2. 标题与按钮

通过 `title` 设置标题，`show-footer` 显示底部栏，`show-confirm-button`/`show-cancel-button` 显示确认/取消按钮：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题" :width="600" show-footer show-confirm-button show-cancel-button>
      <template #default>
        <div>内容</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showPopup = ref(false)
</script>
```

### 3. 尺寸与宽高

通过 `size` 设置预设尺寸（`medium`/`small`/`mini` 等），或用 `width`/`height` 设置具体宽高：

```vue
<template>
  <div>
    <vxe-button content="中等尺寸" @click="val1 = true"></vxe-button>
    <vxe-drawer v-model="val1" :width="600" size="medium" show-footer show-confirm-button>
      <template #default>
        <div>中等尺寸</div>
      </template>
    </vxe-drawer>

    <vxe-button content="指定宽度" @click="val2 = true"></vxe-button>
    <vxe-drawer v-model="val2" :width="800" show-footer show-confirm-button>
      <template #default>
        <div>指定宽度 800</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const val1 = ref(false)
const val2 = ref(false)
</script>
```

### 4. 关闭前拦截

通过 `before-hide-method` 在关闭前拦截（返回 Promise，`reject` 阻止关闭），配合 `loading` 显示加载态：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题" :width="600" :loading="loading" :before-hide-method="beforeHideMethod" esc-closable>
      <template #default>
        <div>阻止关闭</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'
import { VxeUI, VxeDrawerPropTypes } from 'vxe-pc-ui'

const showPopup = ref(false)
const loading = ref(false)

const beforeHideMethod: VxeDrawerPropTypes.BeforeHideMethod = () => {
  loading.value = true
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      loading.value = false
      VxeUI.modal.confirm('您确定要关闭吗？').then(type => {
        if (type === 'confirm') {
          resolve(null)
        } else {
          // 返回 Error 禁止关闭
          reject(new Error())
        }
      })
    }, 300)
  })
}
</script>
```

### 5. 自定义插槽

通过 `#title`、`#footer`、`#default` 插槽自定义标题、底部与内容区：

```vue
<template>
  <div>
    <vxe-drawer v-model="showPopup" title="标题" :width="600" show-footer>
      <template #title>
        <div style="background: turquoise">标题</div>
      </template>
      <template #default>
        <div style="height: 400px; background: beige">内容区</div>
      </template>
      <template #footer>
        <div style="background: burlywood">底部区</div>
      </template>
    </vxe-drawer>
    <vxe-button content="打开" @click="showPopup = true"></vxe-button>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showPopup = ref(false)
</script>
```

### 6. 无边距与 iframe

通过 `:padding="false"` 去除内容区内边距，常配合 iframe 使用：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题" :width="1000" :padding="false">
      <iframe src="https://vxeui.com/iframe/iframe1.html" style="display: block; width: 100%; height: 100%; border: 0;"></iframe>
    </vxe-drawer>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showPopup = ref(false)
</script>
```

### 7. 拖拽调整尺寸

通过 `resize` 开启边缘拖拽调整尺寸，拖拽触发 `resize` 事件：

```vue
<template>
  <div>
    <vxe-button content="左侧打开" @click="showDrawer1 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer1" position="left" resize>
      <template #default>
        <div>右侧边缘点击拖拽调整宽度</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts" setup>
import { ref } from 'vue'

const showDrawer1 = ref(false)
</script>
```

## API

### vxe-drawer Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| loading | boolean | false |  |  | 是否加载中 |
| border | boolean | true |  | 4.17.28 | 显示边框 |
| show-title-background | boolean | false |  | 4.17.28 | 显示标题背景 |
| title | string | 消息提示 |  |  | 抽屉的标题（支持开启国际化） |
| class-name | string |  |  |  | 给抽屉附加 className |
| use-html | boolean | false |  | 4.14.10 | 显示为 HTML 标签 |
| content | string |  |  |  | 显示的文本（支持开启国际化） |
| preload | boolean | false |  | 4.15.3 | 是否预加载 |
| show-cancel-button | boolean | 默认false（如果 type=confirm 则默认 true） |  |  | 是否显示取消按钮 |
| cancel-button-text | string | 取消 |  |  | 只对 type=confirm 有效，取消按钮的文本内容 |
| show-confirm-button | boolean | 默认false（如果 type=alert\|confirm 则默认 true） |  |  | 是否显示取消按钮 |
| confirm-button-text | string | 确定 |  |  | 只对 type=alert,confirm 有效，确定按钮的文本内容 |
| show-header | boolean | true |  |  | 是否显示头部 |
| show-footer | boolean | false |  |  | 是否显示底部 |
| lock-view | boolean | true |  |  | 是否锁住页面，不允许抽屉之外的任何操作 |
| lock-scroll | boolean | true |  |  | 是否锁住滚动条，不允许页面滚动 |
| mask | boolean | true |  |  | 是否显示遮罩层 |
| mask-closable | boolean | false |  |  | 是否允许点击遮罩层关闭抽屉 |
| resize | { type, $event } |  |  | 4.3.19 | 是否允许抽屉边缘拖动调整抽屉大小 |
| esc-closable | boolean | false |  |  | 是否允许按 Esc 键关闭抽屉 |
| confirm-closable | boolean | true |  | 4.2.1 | 点击确认按钮时自动关闭抽屉 |
| cancel-closable | boolean | true |  | 4.2.1 | 点击取消按钮时自动关闭抽屉 |
| show-close | Boolean | true |  |  | 是否显示关闭按钮 |
| width | number |  |  |  | 抽屉的宽度 |
| height | number |  |  |  | 抽屉的高度 |
| min-width | number | 40 |  | 4.17.29 | 抽屉最小宽度 |
| min-height | number | 40 |  | 4.17.29 | 抽屉最小高度 |
| position | any | right | top,bottom,left,right |  | 只对 type=modal 有效，抽屉的默认位置，可以设置为 center 居中显示 |
| z-index | number | 继承 setConfig.zIndex |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| show-title-overflow | boolean | true |  |  | 设置标题内容过长时显示为省略号 |
| transfer | boolean | 默认 false，继承 setConfig.modal.transfer |  |  | 是否将弹框容器插入于 body 内 |
| append-to | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 4.16.18 | 挂载到指定元素下，默认 body |
| is-within-append-to | boolean | false |  | 4.17.29 | 是否在指定元素 append-to 的范围内显示 |
| destroy-on-close | boolean | false |  |  | 在抽屉关闭时销毁内容 |
| before-hide-method | ({ type }) => Error \| Promise<any> |  |  |  | 在抽屉隐藏之前执行，可以返回 Error 阻止关闭，支持异步 |
| use-scrollbar | boolean | false |  | 4.20.2 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeDrawerPropTypes.ScrollbarConfig |  |  | 4.20.2 | 滚动条配置项 |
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

### vxe-drawer Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 抽屉内容模板 |
| left |  | {} |  | 4.0.72 | 自定义左侧模板 |
| right |  | {} |  | 4.0.72 | 自定义右侧模板 |
| aside |  | {} |  | 4.0.74 | 抽屉侧边栏的模板 |
| header |  |  |  |  | 抽屉头部的模板（如果使用了，则 slots.title 无效） |
| title |  |  |  |  | 抽屉标题的模板 |
| corner |  |  |  |  | 抽屉右上角的模板 |
| footer |  | {} |  |  | 抽屉底部的模板 |
| leftfoot |  | {} |  | 4.0.72 | 抽屉底部左侧的模板 |
| rightfoot |  | {} |  | 4.0.72 | 抽屉底部右侧的模板 |

### vxe-drawer Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| show | { type } |  |  |  | 在抽屉显示时会触发该事件 |
| hide | { type } |  |  |  | 在抽屉隐藏时会触发该事件 |
| confirm | { type, $event } |  |  |  | 点击确定按钮时会触发该事件 |
| cancel | { type, $event } |  |  |  | 点击取消按钮时会触发该事件 |
| close | { type, $event } |  |  |  | 点击关闭按钮时会触发该事件 |
| resize | { type, $event } |  |  | 4.3.19 | 抽屉调整大小时会触发该事件 |

### vxe-drawer Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| open() |  |  |  |  | 手动打开抽屉 |
| close() |  |  |  |  | 手动关闭抽屉 |
| getBox() | Element |  |  |  | 获取当前抽屉元素 |

## 已知差异

- 官方示例使用 `padding` 属性控制内容区内边距（见 drawer/padding、drawer/iframe 示例，`:padding="false"` 去除内边距），API Props 表未列出该属性；库类型 `VxeDrawerPropTypes` 中存在 `padding?: VxeDrawerPropTypes.Padding`，以示例为准。
