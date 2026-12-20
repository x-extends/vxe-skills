---
name: vxe-modal
description: 基于 vxe-pc-ui 3.x（Vue 2）编写窗口弹窗代码。当用户要求使用 vxe-modal 创建窗口，或调用 VxeUI.modal.open/alert/confirm/message/notification 全局弹窗方法，或调整 mask、esc-closable、show-maximize、resize、draggable、before-hide-method、storage 等属性时使用。
---

# vxe-modal 窗口（含全局弹窗方法）

命名约定与易混点：

- 两种用法：**模板式** `vxe-modal`（`v-model` 控制显隐，内容写 `#default` 插槽）与**全局方法** `VxeUI.modal.open/alert/confirm/message/notification`（无需在模板中声明组件）。
- 模板属性一律 kebab-case（`show-confirm-button`、`use-html`、`lock-view`、`esc-closable`）；全局方法参数一律 camelCase（`showConfirmButton`、`useHtml`、`lockView`、`escClosable`）。
- `status` 取值 `info/success/warning/error/loading`，危险语义用 `error` 不用 `danger`。
- `VxeUI.modal.alert/confirm` 返回 Promise，`.then(type)` 的参数为 `confirm`/`cancel`；需要手动关闭时传 `id`，再调用 `VxeUI.modal.close(id)`。
- `type` 区分窗口形态：默认（普通窗口）/`alert`/`confirm`/`message`；`type=message` 用 `duration` 控制自动关闭（`-1` 禁用），`top` 控制距顶部位置。
- `storage` 记忆拖动状态需要配合 `id`；`remember` 记住最后一次操作状态（最大化/最小化等），再次打开时还原。
- 使用 `append-to` 时目标元素必须在组件渲染前已存在；配合 `is-within-append-to` 可限制在指定元素范围内显示。

## 最小示例

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400">
      <template #default>
        <div>基础窗口使用</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false
    }
  }
})
</script>
```

## 关键用法模式

### 1. 底部按钮 confirm/cancel

`show-footer` 显示底部区；`show-confirm-button`、`show-cancel-button` 显示确认/取消按钮（`type=alert`/`confirm` 时默认显示）；按钮文本用 `confirm-button-text`/`cancel-button-text`；监听 `@confirm`、`@cancel`。点击确认/取消默认自动关闭（`confirm-closable`/`cancel-closable`）。隐藏右上角关闭按钮用 `:show-close="false"`：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal
      v-model="showPopup"
      show-footer
      show-confirm-button
      show-cancel-button
      :width="600"
      :height="400"
      @confirm="confirmEvent"
      @cancel="cancelEvent"
    >
      <template #default>
        <div>显示确认和取消按钮</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      showPopup: false
    }
  },
  methods: {
    confirmEvent () {
      VxeUI.modal.message({
        content: '点击确认'
      })
    },
    cancelEvent () {
      VxeUI.modal.message({
        content: '点击取消'
      })
    }
  }
})
</script>
```

### 2. 遮罩与关闭交互

`mask` 默认 `true` 显示遮罩层；`mask-closable` 允许点击遮罩关闭；`esc-closable` 允许按 Esc 键关闭；`lock-view` 锁住页面不允许窗口外操作；`lock-scroll` 锁住页面滚动：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" esc-closable mask-closable>
      <template #default>
        <div>按 Esc 键或点击遮罩层可关闭</div>
      </template>
    </vxe-modal>

    <vxe-button content="无遮罩" @click="showPopup2 = true"></vxe-button>
    <vxe-modal v-model="showPopup2" :width="600" :height="400" :mask="false" :lock-view="false">
      <template #default>
        <div>不显示遮罩层，不锁住页面</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false,
      showPopup2: false
    }
  }
})
</script>
```

### 3. 缩放与加载中

`show-maximize`、`show-minimize` 显示最大化/最小化按钮；`fullscreen` 打开时默认最大化（只触发一次，配合 `remember` 可每次全屏）；`loading` 显示加载中；`dblclickZoom` 允许双击头部放大或还原：

```vue
<template>
  <div>
    <vxe-button content="每次全屏" @click="showPopup2 = true"></vxe-button>
    <vxe-modal v-model="showPopup2" fullscreen show-maximize remember>
      <template #default>
        <div>全屏展示</div>
      </template>
    </vxe-modal>

    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    <vxe-modal
      v-model="showPopup"
      show-footer
      show-cancel-button
      show-confirm-button
      :width="600"
      :height="400"
      :loading="loading"
    >
      <template #default>
        <div>显示加载中</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false,
      showPopup2: false,
      loading: false
    }
  },
  methods: {
    openEvent () {
      this.showPopup = true
      this.loading = true
      setTimeout(() => {
        this.loading = false
      }, 3000)
    }
  }
})
</script>
```

### 4. 拖动与调整大小

`draggable` 默认 `true`，鼠标按住头部移动窗口，设 `:draggable="false"` 禁止；`resize` 允许窗口边缘拖动调整大小；`margin-size` 设置可拖动界限范围（负数允许超出屏幕边界）：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题1" :width="600" :height="400" resize>
      <template #default>
        <div>鼠标点击窗口边缘，按住边缘拖拽调整窗口宽和高</div>
        <div>按住头部移动！</div>
      </template>
    </vxe-modal>

    <vxe-button content="禁止拖动" @click="showPopup2 = true"></vxe-button>
    <vxe-modal v-model="showPopup2" :width="600" :height="400" :draggable="false">
      <template #default>
        <div>禁止拖动</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false,
      showPopup2: false
    }
  }
})
</script>
```

### 5. 关闭前拦截 before-hide-method

`before-hide-method` 在窗口隐藏之前执行，返回 `Error` 或 reject 可阻止关闭，支持异步：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题1" :loading="loading" :width="600" :height="400" :before-hide-method="beforeHideMethod" esc-closable resize>
      <template #default>
        <div>阻止关闭</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeModalPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      showPopup: false,
      loading: false
    }
  },
  methods: {
    beforeHideMethod () {
      // 模拟异步
      this.loading = true
      return new Promise((resolve, reject) => {
        setTimeout(() => {
          this.loading = false
          VxeUI.modal.confirm('您确定要关闭吗？').then(type => {
            if (type === 'confirm') {
              VxeUI.modal.message({
                content: `允许关闭 ${type}`,
                status: 'success'
              })
              resolve(null)
            } else {
              VxeUI.modal.message({
                content: `禁止关闭 ${type}`,
                status: 'error'
              })
              // 返回 Error 禁止关闭
              reject(new Error())
            }
          })
        }, 300)
      })
    }
  }
})
</script>
```

### 6. 布局插槽

`vxe-modal` 插槽：`#default`（内容）、`#title`（参数 `{ minimized }`，最小化时可用于替换标题）、`#corner`（右上角）、`#footer`（底部）、`#left`/`#right`/`#aside`（左/右/侧边栏区域）、`#leftfoot`/`#rightfoot`（底部左右，`#footer` 会覆盖它们）：

```vue
<template>
  <div>
    <vxe-modal v-model="showPopup" title="标题" :width="600" :height="400" show-maximize>
      <template #title="{ minimized }">
        <div v-if="minimized" style="background: turquoise">窗口最小化</div>
        <div v-else style="background: turquoise">标题</div>
      </template>
      <template #corner>
        <div style="background: darkkhaki">标题右侧</div>
      </template>
      <template #aside>
        <div style="height:1400px;background: darkorchid">侧边栏</div>
      </template>
      <template #default>
        <div style="height:1400px;background: burlywood">内容区</div>
      </template>
      <template #left>
        <div style="height:1600px;background: khaki">左侧区</div>
      </template>
      <template #right>
        <div style="height:1000px;background: darkcyan">右侧区</div>
      </template>
      <template #leftfoot>
        <div style="background: hotpink">自定义底部左侧</div>
      </template>
      <template #rightfoot>
        <div style="background: orange">自定义底部右侧</div>
      </template>
    </vxe-modal>
    <vxe-button content="自定义插槽模板" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false
    }
  },
  methods: {
    openEvent () {
      this.showPopup = true
    }
  }
})
</script>
```

### 7. HTML 内容与 iframe

`use-html` 将 `content` 渲染为 HTML 标签；嵌入 iframe 时用 `:padding="false"` 去掉内容区内边距，iframe 设 `width: 100%; height: 100%` 填满窗口：

```vue
<template>
  <div>
    <vxe-button content="HTML 内容" @click="showHtml = true"></vxe-button>
    <vxe-modal
      v-model="showHtml"
      use-html
      :width="600"
      :height="400"
      content="<div style=&quot;color: red;&quot;>内容内容内容</div><div><a href=&quot;https://vxeui.com&quot; style=&quot;color: #409eff&quot;>点击查看官网</a></div>"
    >
    </vxe-modal>

    <vxe-button content="iframe" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题1" :width="1000" :height="800" :padding="false" show-maximize resize>
      <template #default>
        <iframe src="https://vxeui.com/iframe/iframe1.html" style="display: block;width: 100%;height: 100%;border: 0;"></iframe>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showHtml: false,
      showPopup: false
    }
  }
})
</script>
```

### 8. 实例方法手动调用

通过 `ref` 获取 `VxeModalInstance`，调用 `open()/close()/revert()/maximize()/minimize()/zoom()`；`getPosition()/setPosition(top, left)` 获取或设置窗口位置：

```vue
<template>
  <div>
    <vxe-button content="打开窗口" @click="openEvent"></vxe-button>
    <vxe-button content="关闭窗口" @click="closeEvent"></vxe-button>

    <vxe-modal
      ref="modalRef"
      :width="600"
      :height="400"
      :mask="false"
      :lock-view="false"
      resize
      show-maximize
      show-minimize
    >
      <template #default>
        <div>手动调用窗口方法</div>
        <div>
          <vxe-button content="还原" @click="revertEvent"></vxe-button>
          <vxe-button content="最小化" @click="minEvent"></vxe-button>
          <vxe-button content="最大化" @click="maxEvent"></vxe-button>
        </div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeModalInstance } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      showPopup: false
    }
  },
  methods: {
    openEvent () {
      const $modal = this.$refs.modalRef as VxeModalInstance
      if ($modal) {
        $modal.open()
      }
    },
    closeEvent () {
      const $modal = this.$refs.modalRef as VxeModalInstance
      if ($modal) {
        $modal.close()
      }
    },
    revertEvent () {
      const $modal = this.$refs.modalRef as VxeModalInstance
      if ($modal) {
        $modal.revert()
      }
    },
    maxEvent () {
      const $modal = this.$refs.modalRef as VxeModalInstance
      if ($modal) {
        $modal.maximize()
      }
    },
    minEvent () {
      const $modal = this.$refs.modalRef as VxeModalInstance
      if ($modal) {
        $modal.minimize()
      }
    }
  }
})
</script>
```

### 9. 状态记忆 storage/remember

`storage` 启用本地保存（需要 `id`），将窗口拖动的状态保存到本地，首次打开恢复最后一次操作的状态；`remember` 记住最大化/最小化等操作状态：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal id="modalStore1" v-model="showPopup" title="标题1" :width="600" :height="400" show-maximize show-minimize resize storage>
      <template #default>
        <div>记忆功能，会在首次打开恢复最后一次操作的状态</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false
    }
  }
})
</script>
```

### 10. 全局方法 VxeUI.modal.open

无需组件声明直接弹出窗口；多窗口并存时用 `mask: false`、`lockView: false`；传相同 `id` 时同一时刻只会弹出一个（防重复）：

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      num: 1
    }
  },
  methods: {
    openEvent () {
      VxeUI.modal.open({
        title: '标题1',
        content: `每点击一次弹出一个，第 ${this.num++} 个`,
        mask: false,
        lockView: false,
        width: 600,
        height: 400
      })
    }
  }
})
</script>
```

### 11. 提示框 alert/confirm

`VxeUI.modal.alert`/`VxeUI.modal.confirm` 弹出提示框，`status` 设置消息状态（`info/success/warning/error/loading`），`iconStatus` 自定义状态图标；返回 Promise，`.then(type)` 中 `type` 为 `confirm`/`cancel`；需要手动关闭时传 `id` 并调用 `VxeUI.modal.close(id)`；`useHtml` 渲染 HTML 内容：

```vue
<template>
  <div>
    <vxe-button content="info" @click="openAlert('info')"></vxe-button>
    <vxe-button content="success" @click="openAlert('success')"></vxe-button>
    <vxe-button content="warning" @click="openAlert('warning')"></vxe-button>
    <vxe-button content="error" @click="openAlert('error')"></vxe-button>
    <vxe-button content="打开提示框" @click="openMyAlert('myAlert1')"></vxe-button>
    <vxe-button content="手动关闭" @click="closeMyAlert('myAlert1')"></vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeModalPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openAlert (status: VxeModalPropTypes.Status) {
      VxeUI.modal.alert({
        title: '标题1',
        content: `状态 ${status}`,
        status
      })
    },
    openMyAlert (id: string) {
      VxeUI.modal.alert({
        id,
        content: '如果需要手动关闭，通过传id来实现',
        status: 'loading',
        lockView: false,
        mask: false,
        showClose: false,
        showConfirmButton: false
      }).then(type => {
        console.log(`操作类型 ${type}`)
      })
    },
    closeMyAlert (id: string) {
      VxeUI.modal.close(id)
    }
  }
})
</script>
```

自定义内容用 `slots.default`（JSX）：

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotAlert()"></vxe-button>
  </div>
</template>

<script lang="tsx">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openSlotAlert () {
      VxeUI.modal.alert({
        title: '标题',
        slots: {
          default () {
            return <span>
              <vxe-icon name="question-circle-fill" />
              <a href="https://vxeui.com/" target="_blank">自定义一个链接</a>
            </span>
          }
        }
      })
    }
  }
})
</script>
```

### 12. 消息提示 message 与通知 notification

`VxeUI.modal.message` 顶部消息提示，`duration` 控制自动关闭延时（默认 3000，`-1` 禁用），`top` 控制距顶部位置；`VxeUI.modal.notification` 右上角通知，`position` 可设置位置（如 `top-right`）。两者均支持 `status` 与 `iconStatus`：

```vue
<template>
  <div>
    <p>
      <vxe-button content="info" @click="openMessage('info')"></vxe-button>
      <vxe-button content="success" @click="openMessage('success')"></vxe-button>
      <vxe-button content="warning" @click="openMessage('warning')"></vxe-button>
      <vxe-button content="error" @click="openMessage('error')"></vxe-button>
      <vxe-button content="loading" @click="openMessage('loading')"></vxe-button>
    </p>
    <p>
      <vxe-button content="通知" @click="openNotification()"></vxe-button>
    </p>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeModalPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openMessage (status: VxeModalPropTypes.Status) {
      VxeUI.modal.message({
        content: `状态 ${status}`,
        status
      })
    },
    openNotification () {
      VxeUI.modal.notification({
        title: '通知标题',
        content: '通知内容',
        status: 'success'
      })
    }
  }
})
</script>
```

## API

### vxe-modal Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| loading | boolean | false |  |  | 是否加载中 |
| border | boolean | true |  | 3.17.28 | 显示边框 |
| show-title-background | boolean | false |  | 3.17.28 | 显示标题背景 |
| id | string |  |  |  | 设置唯一的 id（对于 Message 防止重复弹出 或 Storage 拖动状态保存等场景可能会用到） |
| title | string | 消息提示 |  |  | 窗口的标题（支持开启国际化） |
| type | string |  | alert, confirm, message |  | 窗口类型 |
| status | string |  | info, success, warning, error, loading |  | 只对 type=alert,confirm,message 有效，消息状态 |
| class-name | string |  |  |  | 给窗口附加 className |
| icon-status | string |  |  |  | 自定义状态图标 |
| use-html | boolean | false |  | 3.14.10 | 显示为 HTML 标签 |
| content | string |  |  |  | 显示的文本（支持开启国际化） |
| message | string |  |  |  | 请使用 content |
| preload | boolean | false |  | 3.15.3 | 是否预加载 |
| show-cancel-button | boolean | 默认false（如果 type=confirm 则默认 true） |  |  | 是否显示取消按钮 |
| cancel-button-text | string | 取消 |  |  | 只对 type=confirm 有效，取消按钮的文本内容 |
| show-confirm-button | boolean | 默认false（如果 type=alert\|confirm 则默认 true） |  |  | 是否显示确认按钮 |
| confirm-button-text | string | 确定 |  |  | 只对 type=alert,confirm 有效，确定按钮的文本内容 |
| show-header | boolean | true |  |  | 是否显示头部 |
| show-footer | boolean | false |  |  | 是否显示底部 |
| lock-view | boolean | true |  |  | 是否锁住页面，不允许窗口之外的任何操作 |
| lock-scroll | boolean | true |  |  | 是否锁住滚动条，不允许页面滚动 |
| mask | boolean | true |  |  | 是否显示遮罩层 |
| mask-closable | boolean | false |  |  | 是否允许点击遮罩层关闭窗口 |
| esc-closable | boolean | false |  |  | 是否允许按 Esc 键关闭窗口 |
| confirm-closable | boolean | true |  | 3.1.1 | 点击确认按钮时自动关闭窗口 |
| cancel-closable | boolean | true |  | 3.1.1 | 点击取消按钮时自动关闭窗口 |
| show-maximize | Boolean | false |  |  | 是否显示最大化按钮 |
| show-minimize | Boolean | false |  |  | 是否显示最小化按钮 |
| show-zoom | Boolean | false |  |  | 不建议使用，被 show-maximize 和 show-minimize 替换 |
| zoom-config | object |  |  |  | 缩放配置项 |
| zoom-config.minimizeLayout | string | vertical | vertical,horizontal |  | 用于窗口最小化，排列模式，支持窗口最小化后的纵向和横向排列 |
| zoom-config.minimizeMaxSize | number | 10 |  |  | 用于窗口最小化，限制最小化窗口的数量 |
| zoom-config.minimizeVerticalOffset | any | {top: -24, left: 0} |  |  | 用于窗口最小化，设置窗口纵向排列的偏移量 |
| zoom-config.minimizeHorizontalOffset | any | {top: 0, left: 32} |  |  | 用于窗口最小化，设置窗口横向排列的偏移量 |
| zoom-config.minimizeOffsetMethod | (params: { top, left }) => {top,left} |  |  |  | 用于窗口最小化，自定义排列位置的方法，返回定位 top 和 left 信息 |
| show-close | Boolean | true |  |  | 是否显示关闭按钮 |
| resize | boolean | false |  |  | 是否允许窗口边缘拖动调整窗口大小 |
| margin-size | number | 默认 0，继承 setConfig.modal.marginSize |  |  | 只对 resize 启用后有效，用于设置可拖动界限范围，如果为负数则允许拖动超出屏幕边界 |
| duration | number \| string | 3000 |  |  | 只对 type=message 有效，自动关闭的延时，如果为 -1 禁用自动关闭 |
| width | number \| string |  |  |  | 窗口的宽度 |
| height | number \| string |  |  |  | 窗口的高度 |
| min-width | number \| string |  |  |  | 窗口的最小宽度 |
| min-height | number \| string |  |  |  | 窗口的最小高度 |
| top | number \| string | 15 |  |  | 只对 type=message 有效，消息距离顶部的位置 |
| position | any |  | center,top-left,top-right |  | 只对 type=modal 有效，窗口的默认位置，可以设置为 center 居中显示 |
| position.top | number \| string |  |  |  | 距离顶部的偏移 |
| position.left | number \| string |  |  |  | 距离左侧的偏移 |
| z-index | number | 继承 setConfig.zIndex |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| show-title-overflow | boolean | true |  |  | 设置标题内容过长时显示为省略号 |
| transfer | boolean | 默认 false，继承 setConfig.modal.transfer |  |  | 是否将弹框容器插入于 body 内 |
| append-to | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |
| is-within-append-to | boolean | false |  | 3.17.27 | 是否在指定元素 append-to 的范围内显示 |
| fullscreen | boolean | false |  |  | 窗口打开时默认最大化显示（默认只会在首次打开触发一次，如果需要每次都发可以通过 remember 设置） |
| draggable | boolean | 默认 true，继承 setConfig.modal.draggable |  |  | 是否启用窗口拖动 |
| dblclick-zoom | boolean | 默认 true，继承 setConfig.modal.dblclickZoom |  |  | 只对 type=modal 有效，是否允许通过双击头部放大或还原窗口 |
| remember | boolean | false |  |  | 记忆功能，会记住最后操作状态，再次打开窗口时还原窗口状态 |
| destroy-on-close | boolean | false |  |  | 在窗口关闭时销毁内容 |
| storage | boolean | false |  |  | 是否启用 localStorage 本地保存，会将窗口拖动的状态保存到本地（需要有 id） |
| store-driver | string |  | indexedDB,localStorage | 3.20.33 | 只对 storage 有效，本地保存支持 indexedDB 和 localStorage，如果设置为 indexedDB，当运行环境不支持 indexedDB 时会自动降为 localStorage 模式 |
| before-hide-method | ({ type }) => Error \| Promise<any> |  |  |  | 在窗口隐藏之前执行，可以返回 Error 阻止关闭，支持异步 |
| use-scrollbar | boolean | false |  | 3.20.2 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeModalPropTypes.ScrollbarConfig |  |  | 3.20.2 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.className | string |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |
| scrollbar-config.viewClassName | string |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |

### vxe-modal Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 窗口内容模板 |
| left |  | {} |  |  | 自定义左侧模板 |
| right |  | {} |  |  | 自定义右侧模板 |
| aside |  | {} |  |  | 窗口侧边栏的模板 |
| header |  | {} |  |  | 窗口头部的模板（如果使用了，则 solt title 无效） |
| title |  | {} |  |  | 窗口标题的模板 |
| corner |  | {} |  |  | 窗口右上角的模板 |
| footer |  | {} |  |  | 窗口底部的模板 |
| leftfoot |  | {} |  |  | 窗口底部左侧的模板 |
| rightfoot |  | {} |  |  | 窗口底部右侧的模板 |

### vxe-modal Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| show | { type } |  |  |  | 在窗口显示时会触发该事件 |
| hide | { type } |  |  |  | 在窗口隐藏时会触发该事件 |
| confirm | { type, $event } |  |  |  | 点击确定按钮时会触发该事件 |
| cancel | { type, $event } |  |  |  | 点击取消按钮时会触发该事件 |
| close | { type, $event } |  |  |  | 点击关闭按钮时会触发该事件 |
| zoom | { type, $event } |  |  |  | 窗口缩放时会触发该事件 |
| resize | { type, $event } |  |  |  | 窗口调整大小时会触发该事件 |
| move | { type, $event } |  |  |  | 窗口移动时会触发该事件 |

### vxe-modal Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| open() |  |  |  |  | 手动打开窗口 |
| close() |  |  |  |  | 手动关闭窗口 |
| getBox() | Element |  |  |  | 获取当前窗口元素 |
| getPosition() | {top,left} |  |  |  | 只对 type=modal 有效，获取窗口位置 |
| setPosition(top, left) | Promise | top?: number, left?: number |  |  | 只对 type=modal 有效，设置窗口位置 |
| isMaximized() | Boolean |  |  |  | 判断是否最大化显示 |
| zoom() | Promise<status> |  |  |  | 切换窗口最大化/还原 |
| minimize() | Promise |  |  |  | 最小化窗口 |
| maximize() | Promise |  |  |  | 最大化窗口 |
| revert() | Promise |  |  |  | 还原窗口 |
