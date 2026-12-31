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

<script>
export default {
  data () {
    return {
      showPopup: false
    }
  }
}
</script>
```

## 关键用法模式

### 1. 消息框

#### 全局调用

**全局调用**：提供全局调用方法，可通过 VxeUI.modal.message 弹出消息提示，并支持按 ID 获取或关闭弹框

**调用方式**：弹出消息框：VxeUI.modal.message({}) 根据ID获取指定弹框：VxeUI.modal.get(id) 根据ID关闭指定弹框：VxeUI.modal.close(id) 关闭全部弹框：VxeUI.modal.close()


#### 唯一

**实现唯一消息框**：唯一消息框，通过设置 id 来实现唯一，当 id 相同时，同一时刻只会弹出一个。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.message({
        id: 'myUniqueMsg',
        content: '同一时刻只会弹出一个',
        status: 'success'
      })
    }
  }
}
</script>
```

#### 状态提示

**状态提示**：默认内置多种不同状态，当然也可以任意扩展自定义

```vue
<template>
  <div>
    <p>
      <vxe-button content="info" @click="openMessage('info')"></vxe-button>
      <vxe-button content="warning" @click="openMessage('warning')"></vxe-button>
      <vxe-button content="question" @click="openMessage('question')"></vxe-button>
      <vxe-button content="success" @click="openMessage('success')"></vxe-button>
      <vxe-button content="error" @click="openMessage('error')"></vxe-button>
      <vxe-button content="loading" @click="openMessage('loading')"></vxe-button>
    </p>
    <p>
      <vxe-button content="自定义图标及颜色" @click="openCustomMessage()"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openMessage(status) {
      VxeUI.modal.message({
        content: `状态 ${status}`,
        status
      })
    },
    openCustomMessage() {
      VxeUI.modal.message({
        content: '自定义图标',
        iconStatus: 'vxe-icon-delete-fill my-message-icon-color'
      })
    }
  }
}
</script>

<style lang="scss">
.my-message-icon-color {
  color: blue;
}
</style>
```

#### 显示HTML标签

**显示HTML标签**：通过 `use-html` 属性设置为渲染 HTML 标签

**安全提示**：动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.message({
        content: '<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>',
        useHtml: true
      })
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：自定义插槽模板，可以非常灵活的自定义各种模板

```vue
<template>
  <div>
    <vxe-modal v-model="showMsg" type="message" :mask="false" :lockView="false" :showHeader="false">
      <template #default>
        <span>
          <vxe-icon name="question-circle-fill" />
          <a href="https://vxeui.com/" target="_blank">自定义一个链接</a>
        </span>
      </template>
    </vxe-modal>
    <vxe-button content="自定义插槽模板" @click="openMsgEvent"></vxe-button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showMsg: false
    }
  },
  methods: {
    openMsgEvent() {
      this.showMsg = true
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotMessage()"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openSlotMessage() {
      VxeUI.modal.message({
        slots: {
          default() {
            return (
              <span>
                <vxe-icon name="question-circle-fill" />
                <a href="https://vxeui.com/" target="_blank">
                  自定义一个链接
                </a>
              </span>
            )
          }
        }
      })
    }
  }
}
</script>
```

### 2. 通知框

#### 全局调用

**全局调用**：提供全局调用方法，可通过 VxeUI.modal.notification 弹出通知，并支持按 ID 获取或关闭通知

**调用方式**：弹出通知框：VxeUI.modal.notification({}) 根据ID获取指定弹框：VxeUI.modal.get(id) 根据ID关闭指定弹框：VxeUI.modal.close(id) 关闭全部弹框：VxeUI.modal.close()


#### 唯一

**实现唯一通知框**：唯一通知框，通过设置 id 来实现唯一，当 id 相同时，同一时刻只会弹出一个。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.notification({
        id: 'myUniqueNotification',
        content: '同一时刻只会弹出一个',
        status: 'success'
      })
    }
  }
}
</script>
```

#### 状态提示

**状态提示**：默认内置多种不同状态，当然也可以任意扩展自定义

```vue
<template>
  <div>
    <p>
      <vxe-button content="info" @click="openNotification('info')"></vxe-button>
      <vxe-button content="warning" @click="openNotification('warning')"></vxe-button>
      <vxe-button content="question" @click="openNotification('question')"></vxe-button>
      <vxe-button content="success" @click="openNotification('success')"></vxe-button>
      <vxe-button content="error" @click="openNotification('error')"></vxe-button>
      <vxe-button content="loading" @click="openNotification('loading')"></vxe-button>
    </p>
    <p>
      <vxe-button content="自定义图标及颜色" @click="openCustomNotification()"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openNotification(status) {
      VxeUI.modal.notification({
        content: `状态 ${status}`,
        status
      })
    },
    openCustomNotification() {
      VxeUI.modal.notification({
        content: '自定义图标',
        iconStatus: 'vxe-icon-delete-fill my-notification-icon-color'
      })
    }
  }
}
</script>

<style lang="scss">
.my-notification-icon-color {
  color: blue;
}
</style>
```

#### 显示HTML标签

**显示HTML标签**：通过 `use-html` 属性设置为渲染 HTML 标签

**安全提示**：动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.notification({
        content: '<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>',
        useHtml: true
      })
    }
  }
}
</script>
```

#### 带操作按钮

**显示操作按钮**：演示 `modal` 的显示操作按钮

```vue
<template>
  <div>
    <p>
      <vxe-button @click="openNotificationEvent">点击弹出</vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openNotificationEvent() {
      VxeUI.modal
        .notification({
          content: '带操作按钮',
          status: 'question',
          showFooter: true,
          showConfirmButton: true,
          confirmButtonText: '点击跳转'
        })
        .then((type) => {
          if (type === 'confirm') {
            open('https://vxeui.com')
          }
        })
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：自定义插槽模板，可以非常灵活的自定义各种模板

```vue
<template>
  <div>
    <vxe-modal v-model="showNotify" type="notification" :width="320" position="top-right" :mask="false" :lockView="false" showHeader>
      <template #default>
        <span>
          <vxe-icon name="question-circle-fill" />
          <a href="https://vxeui.com/" target="_blank">自定义一个链接</a>
        </span>
      </template>
    </vxe-modal>
    <vxe-button content="自定义插槽模板" @click="openNotifyEvent"></vxe-button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showNotify: false
    }
  },
  methods: {
    openNotifyEvent() {
      this.showNotify = true
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotMessage()"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openSlotMessage() {
      VxeUI.modal.notification({
        slots: {
          default() {
            return (
              <span>
                <vxe-icon name="question-circle-fill" />
                <a href="https://vxeui.com/" target="_blank">
                  自定义一个链接
                </a>
              </span>
            )
          }
        }
      })
    }
  }
}
</script>
```

### 3. 提示框

#### 全局调用

**全局调用**：提供全局调用方法，可通过 VxeUI.modal.alert 弹出提示框，并支持按 ID 获取或关闭弹框

**调用方式**：弹出提示框：VxeUI.modal.alert({}) 根据ID获取指定弹框：VxeUI.modal.get(id) 根据ID关闭指定弹框：VxeUI.modal.close(id) 关闭全部弹框：VxeUI.modal.close()


#### 显示HTML标签

**显示HTML标签**：通过 `use-html` 属性设置为渲染 HTML 标签

**安全提示**：动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.alert({
        content: '<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>',
        useHtml: true
      })
    }
  }
}
</script>
```

#### 弹出多个

**弹出多个提示框**：通过 mask 关闭遮罩层和 lockView 设置不锁视图可以实现同一时刻弹出多个提示框

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.alert({
        title: '标题1',
        content: `每点击一次弹出一个，第 ${this.num++} 个`,
        mask: false,
        lockView: false
      })
    }
  }
}
</script>
```

**唯一弹框**：唯一弹框，通过设置 id 来实现唯一，当 id 相同时，同一时刻只会弹出一个。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.alert({
        id: 'myUniqueAlert',
        title: '标题2',
        content: '同一时刻只会弹出一个',
        mask: false,
        lockView: false
      })
    }
  }
}
</script>
```

#### 禁止拖动

**禁止拖动**：默认是允许拖动的，可以通过设置 `draggable` 参数关闭拖动

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.alert({
        title: '标题1',
        content: '禁止拖动',
        draggable: false
      })
    }
  }
}
</script>
```

#### 按 Esc 键可关闭

**按 Esc 键可关闭**：可以通过设置 `esc-closable` 参数启用

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.alert({
        title: '标题1',
        content: '按 Esc 键可关闭',
        escClosable: true
      })
    }
  }
}
</script>
```

**Esc 键关闭**：当同时存在多个提示框时，按 Esc 键后会按照层级的先后顺序逐个关闭，最顶级先关闭。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.alert({
        title: '标题2',
        content: `我是第 ${this.num++} 个`,
        mask: false,
        lockView: false,
        escClosable: true
      })
    }
  }
}
</script>
```

#### 状态提示

**状态提示**：默认内置多种不同状态，当然也可以任意扩展自定义

```vue
<template>
  <div>
    <p>
      <vxe-button content="info" @click="openAlert('info')"></vxe-button>
      <vxe-button content="warning" @click="openAlert('warning')"></vxe-button>
      <vxe-button content="question" @click="openAlert('question')"></vxe-button>
      <vxe-button content="success" @click="openAlert('success')"></vxe-button>
      <vxe-button content="error" @click="openAlert('error')"></vxe-button>
      <vxe-button content="loading" @click="openAlert('loading')"></vxe-button>
    </p>
    <p>
      <vxe-button content="自定义图标及颜色" @click="openCustomAlert()"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openAlert(status) {
      VxeUI.modal.alert({
        title: '标题1',
        content: `状态 ${status}`,
        status
      })
    },
    openCustomAlert() {
      VxeUI.modal.alert({
        title: '标题2',
        content: '自定义图标',
        iconStatus: 'vxe-icon-delete-fill my-alert-icon-color'
      })
    }
  }
}
</script>

<style lang="scss">
.my-alert-icon-color {
  color: blue;
}
</style>
```

#### 手动关闭

**手动关闭提示框**：通过给提示框设置 id 来控制。对于某些场景，当提示框弹出后，由于禁止了用户操作关闭，可以手动调用关闭。

```vue
<template>
  <div>
    <vxe-button content="打开提示框" @click="openAlert('myAlert1')"></vxe-button>
    <vxe-button content="手动关闭" @click="closeAlert('myAlert1')"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openAlert(id) {
      VxeUI.modal
        .alert({
          id,
          content: '如果需要手动关闭，通过传id来实现',
          status: 'loading',
          lockView: false,
          mask: false,
          showClose: false,
          showConfirmButton: false
        })
        .then((type) => {
          console.log(`操作类型 ${type}`)
        })
    },
    closeAlert(id) {
      VxeUI.modal.close(id)
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：自定义插槽模板，可以非常灵活的自定义各种模板

```vue
<template>
  <div>
    <vxe-modal v-model="showAlert" type="alert" title="标题" showFooter>
      <template #default>
        <span>
          <vxe-icon name="question-circle-fill" />
          <a href="https://vxeui.com/" target="_blank">自定义一个链接</a>
        </span>
      </template>
    </vxe-modal>
    <vxe-button content="自定义插槽模板" @click="openAlertEvent"></vxe-button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showAlert: false
    }
  },
  methods: {
    openAlertEvent() {
      this.showAlert = true
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotAlert()"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openSlotAlert() {
      VxeUI.modal.alert({
        title: '标题',
        slots: {
          default() {
            return (
              <span>
                <vxe-icon name="question-circle-fill" />
                <a href="https://vxeui.com/" target="_blank">
                  自定义一个链接
                </a>
              </span>
            )
          }
        }
      })
    }
  }
}
</script>
```

### 4. 确认框

#### 全局调用

**全局调用**：提供全局调用方法，可通过 VxeUI.modal.confirm 弹出确认框，并支持按 ID 获取或关闭弹框

**调用方式**：弹出确认框：VxeUI.modal.confirm({}) 根据ID获取指定弹框：VxeUI.modal.get(id) 根据ID关闭指定弹框：VxeUI.modal.close(id) 关闭全部弹框：VxeUI.modal.close()


#### 加载中

**加载中**：通过 `loading` 设置为加载中状态，内容区和确认按钮将不可操作

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    <vxe-modal show-footer show-cancel-button show-confirm-button v-model="showPopup" type="confirm" status="warning" :loading="loading" :height="160">
      <template #default>
        <div>显示加载中11</div>
        <div>显示加载中22</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const showPopup = false
    const loading = false
    return {
      showPopup,
      loading
    }
  },
  methods: {
    openEvent() {
      this.showPopup = true
      this.loading = true
      setTimeout(() => {
        this.loading = false
      }, 3000)
    }
  }
}
</script>
```

#### 显示HTML标签

**显示HTML标签**：通过 `use-html` 属性设置为渲染 HTML 标签

**安全提示**：动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.confirm({
        content: '<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>',
        useHtml: true
      })
    }
  }
}
</script>
```

#### 弹出多个

**弹出多个确认框**：通过 mask 关闭遮罩层和 lockView 设置不锁视图可以实现同一时刻弹出多个确认框

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.confirm({
        title: '标题1',
        content: '每点击一次弹出一个',
        mask: false,
        lockView: false
      })
    }
  }
}
</script>
```

**唯一弹框**：唯一弹框，通过设置 id 来实现唯一，当 id 相同时，同一时刻只会弹出一个。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.confirm({
        id: 'myUniqueConfirm',
        title: '标题2',
        content: '同一时刻只会弹出一个',
        mask: false,
        lockView: false
      })
    }
  }
}
</script>
```

#### 禁止拖动

**禁止拖动**：默认是允许拖动的，可以通过设置 draggable 参数关闭拖动

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.confirm({
        title: '标题1',
        content: '禁止拖动',
        draggable: false
      })
    }
  }
}
</script>
```

#### 按 Esc 键可关闭

**按 Esc 键可关闭**：可以通过设置 escClosable 参数启用

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.confirm({
        title: '标题1',
        content: '按 Esc 键可关闭',
        escClosable: true
      })
    }
  }
}
</script>
```

**Esc 键关闭**：当同时存在多个确认框时，按 Esc 键后会按照层级的先后顺序逐个关闭，最顶级先关闭。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.alert({
        title: '标题2',
        content: `我是第 ${this.num++} 个`,
        mask: false,
        lockView: false,
        escClosable: true
      })
    }
  }
}
</script>
```

#### 手动关闭

**手动关闭确认框**：通过给确认框设置 id 来控制。对于某些场景，当确认框弹出后，由于禁止了用户操作关闭，可以手动调用关闭。

```vue
<template>
  <div>
    <vxe-button content="打开提示框" @click="openAlert('myAlert1')"></vxe-button>
    <vxe-button content="手动关闭" @click="closeAlert('myAlert1')"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openAlert(id) {
      VxeUI.modal
        .confirm({
          id,
          content: '如果需要手动关闭，通过传id来实现',
          status: 'loading',
          lockView: false,
          mask: false,
          showClose: false,
          showConfirmButton: false
        })
        .then((type) => {
          console.log(`操作类型 ${type}`)
        })
    },
    closeAlert(id) {
      VxeUI.modal.close(id)
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：自定义插槽模板，可以非常灵活的自定义各种模板

```vue
<template>
  <div>
    <vxe-modal v-model="showConfirm" type="confirm" title="标题" showFooter>
      <template #default>
        <span>
          <vxe-icon name="question-circle-fill" />
          <a href="https://vxeui.com/" target="_blank">自定义一个链接</a>
        </span>
      </template>
    </vxe-modal>
    <vxe-button content="自定义插槽模板" @click="openConfirmEvent"></vxe-button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showConfirm: false
    }
  },
  methods: {
    openConfirmEvent() {
      this.showConfirm = true
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotConfirm()"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openSlotConfirm() {
      VxeUI.modal.confirm({
        title: '标题',
        slots: {
          default() {
            return (
              <span>
                <vxe-icon name="question-circle-fill" />
                <a href="https://vxeui.com/" target="_blank">
                  自定义一个链接
                </a>
              </span>
            )
          }
        }
      })
    }
  }
}
</script>
```

### 5. 窗口模式

#### 全局调用

**全局调用**：提供全局调用方法，可通过 VxeUI.modal.open 打开弹窗，并支持按 ID 获取或关闭弹窗

**调用方式**：弹出通知框：VxeUI.modal.open({}) 根据ID获取指定弹框：VxeUI.modal.get(id) 根据ID关闭指定弹框：VxeUI.modal.close(id) 关闭全部弹框：VxeUI.modal.close()


#### 弹窗

**基础功能**：可以通过 width 和 height 来设置窗口的宽高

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

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 尺寸大小

**尺寸大小**：演示 `modal` 的尺寸大小

```vue
<template>
  <div>
    <vxe-button content="特大尺寸" size="xlarge" @click="val1 = true"></vxe-button>
    <vxe-modal v-model="val1" :width="600" :height="400" size="xlarge" show-footer show-confirm-button>
      <template #default>
        <div>特大尺寸</div>
      </template>
    </vxe-modal>

    <vxe-button content="大型尺寸" size="large" @click="val2 = true"></vxe-button>
    <vxe-modal v-model="val2" :width="600" :height="400" size="large" show-footer show-confirm-button>
      <template #default>
        <div>大型尺寸</div>
      </template>
    </vxe-modal>

    <vxe-button content="默认尺寸" @click="val3 = true"></vxe-button>
    <vxe-modal v-model="val3" :width="600" :height="400" show-footer show-confirm-button>
      <template #default>
        <div>默认尺寸</div>
      </template>
    </vxe-modal>

    <vxe-button content="中等尺寸" size="medium" @click="val4 = true"></vxe-button>
    <vxe-modal v-model="val4" :width="600" :height="400" size="medium" show-footer show-confirm-button>
      <template #default>
        <div>中等尺寸</div>
      </template>
    </vxe-modal>

    <vxe-button content="小型尺寸" size="small" @click="val5 = true"></vxe-button>
    <vxe-modal v-model="val5" :width="600" :height="400" size="small" show-footer show-confirm-button>
      <template #default>
        <div>小型尺寸</div>
      </template>
    </vxe-modal>

    <vxe-button content="超小尺寸" size="mini" @click="val6 = true"></vxe-button>
    <vxe-modal v-model="val6" :width="600" :height="400" size="mini" show-footer show-confirm-button>
      <template #default>
        <div>超小尺寸</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: false,
      val2: false,
      val3: false,
      val4: false,
      val5: false,
      val6: false
    }
  }
}
</script>
```

#### 自定义模板

**自定义模板**：通过自定义插槽实现模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-modal v-model="showPopup" title="标题" :width="600" :height="400" show-footer>
      <template #title>
        <div style="background: turquoise">标题</div>
      </template>
      <template #default>
        <div style="height: 1600px; background: beige">内容区</div>
      </template>
      <template #footer>
        <div style="background: burlywood">底部区</div>
      </template>
    </vxe-modal>
    <vxe-button content="自定义插槽模板" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  },
  methods: {
    openEvent() {
      this.showPopup = true
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotModal()"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openSlotModal() {
      VxeUI.modal.open({
        title: '标题',
        showFooter: true,
        width: 600,
        height: 400,
        slots: {
          title() {
            return <div style="background: turquoise">标题</div>
          },
          default() {
            return <div style="height:600px;background: beige">内容区</div>
          },
          footer() {
            return <div style="background: burlywood">底部区</div>
          }
        }
      })
    }
  }
}
</script>
```

#### 完整插槽模板

**布局模板**：自定义插槽模板，可以非常灵活的自定义各种模板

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
        <div style="height: 1400px; background: darkorchid">侧边栏</div>
      </template>
      <template #default>
        <div style="height: 1400px; background: burlywood">内容区</div>
      </template>
      <template #left>
        <div style="height: 1600px; background: khaki">左侧区</div>
      </template>
      <template #right>
        <div style="height: 1000px; background: darkcyan">右侧区</div>
      </template>
      <!-- <template #footer>
        <div style="background: red">底部区，覆盖 leftfoot 和 rightfoot</div>
      </template> -->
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

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  },
  methods: {
    openEvent() {
      this.showPopup = true
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotModal()"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openSlotModal() {
      VxeUI.modal.open({
        title: '标题',
        showFooter: true,
        showMaximize: true,
        width: 600,
        height: 400,
        slots: {
          title({ minimized }) {
            if (minimized) {
              return <div style="background: turquoise">窗口最小化</div>
            }
            return <div style="background: turquoise">标题</div>
          },
          corner() {
            return <div style="background: darkkhaki">标题右侧</div>
          },
          aside() {
            return <div style="height:1400px;background: darkorchid">侧边栏</div>
          },
          default() {
            return <div style="height:1400px;background: burlywood">内容区</div>
          },
          left() {
            return <div style="height:800px;background: khaki">左侧区</div>
          },
          right() {
            return <div style="height:1000px;background: darkcyan">右侧区</div>
          },
          // footer () {
          //   return <div style="background: red">底部区，覆盖 leftfoot 和 rightfoot</div>
          // },
          leftfoot() {
            return <div style="background: hotpink">自定义底部左侧</div>
          },
          rightfoot() {
            return <div style="background: orange">自定义底部右侧</div>
          }
        }
      })
    }
  }
}
</script>
```

#### 边框

**边框**：可以通过 `border` 来设置是否显示边框

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" :border="isBorder">
      <template #default>
        <div>是否显示边框<vxe-switch v-model="isBorder"></vxe-switch></div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false,
      isBorder: false
    }
  }
}
</script>
```

#### 标题背景

**标题背景**：可以通过 `show-title-background` 来设置是否显示标题背景

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" :show-title-background="isTitleBg">
      <template #default>
        <div>是否显示标题背景<vxe-switch v-model="isTitleBg"></vxe-switch></div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false,
      isTitleBg: true
    }
  }
}
</script>
```

#### 内边距

**设置内边距**：通过设置 padding 取消内边距

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题1" :width="600" :height="400" :padding="false">
      <template #default>
        <div>显示区无边距</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**全局调用**：使用 JSX 方式全局调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: '标题2',
        width: 600,
        height: 400,
        padding: false,
        slots: {
          default() {
            return <div>显示区无边距</div>
          }
        }
      })
    }
  }
}
</script>
```

#### 加载中

**加载中**：通过 `loading` 设置为加载中状态，内容区和确认按钮将不可操作

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    <vxe-modal show-footer show-cancel-button show-confirm-button v-model="showPopup" :width="600" :height="400" :loading="loading">
      <template #default>
        <div>显示加载中</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false,
      loading: false
    }
  },
  methods: {
    openEvent() {
      this.showPopup = true
      this.loading = true
      setTimeout(() => {
        this.loading = false
      }, 3000)
    }
  }
}
</script>
```

#### 预加载

**预加载**：通过 `preload` 设置为预加载，内容将会被立刻加载而不是等弹出时再加载，对于需要提前加载的场景非常有用

```vue
<template>
  <div>
    <vxe-button content="点击弹出1" @click="showPopup1 = true"></vxe-button>
    <vxe-modal show-footer show-cancel-button show-confirm-button v-model="showPopup1" :width="600" :height="400">
      <template #default>
        <div>{{ myConten1 }}显示内容</div>
      </template>
    </vxe-modal>

    <vxe-button content="点击弹出2（预加载）" @click="showPopup2 = true"></vxe-button>
    <vxe-drawer show-footer show-cancel-button show-confirm-button preload v-model="showPopup2" :width="600" :height="400">
      <template #default>
        <div>{{ myConten2 }}显示内容</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup1: false,
      showPopup2: false
    }
  },
  computed: {
    myConten1() {
      console.log('加载弹窗内容1')
      return '加载弹窗内容1'
    },
    myConten2() {
      console.log('加载弹窗内容2')
      return '加载弹窗内容2'
    }
  }
}
</script>
```

#### 显示HTML标签

**显示HTML标签**：通过 `use-html` 属性设置为渲染 HTML 标签

**安全提示**：动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal use-html v-model="showPopup" :width="600" :height="400" content='<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>'> </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**函数式调用**：演示 `modal` 的函数式调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.open({
        width: 600,
        height: 400,
        content: '<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>',
        useHtml: true
      })
    }
  }
}
</script>
```

#### 遮罩层

**遮罩层**：默认窗口弹出后自动显示遮罩层

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400">
      <template #default>
        <div>显示遮罩层</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**关闭遮罩层**：可以通过 mask 参数关闭遮罩层，但是视图被锁了，不可以操作页面

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" :mask="false">
      <template #default>
        <div>不显示遮罩层</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 锁页面滚动条

**锁定滚动条**：锁定页面滚动条，页面滚动条是指页面 html body 主体，锁定后将不能滚动

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" lock-scroll>
      <template #default>
        <div>如果页面存在滚动条，则会锁滚动条</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 锁定页面操作

**锁定页面视图**：默认窗口弹出后是锁页面的

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400">
      <template #default>
        <div>锁页面</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**不锁定页面视图**：设置不锁定页面视图，同时配合 mask 关闭后将可以同时操作页面

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" :mask="false" :lock-view="false">
      <template #default>
        <div>不显示遮罩层和不锁页面</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 拖动窗口

**拖动窗口**：默认是允许拖动的

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400">
      <template #default>
        <div>鼠标点击头部，按住移动窗口</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**禁止拖动**：默认是允许拖动的，可以通过设置 `draggable` 参数禁止拖动

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" :draggable="false">
      <template #default>
        <div>禁止拖动</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 同时弹出多个窗口

**多窗口**：通过 `mask` 关闭遮罩层和 `lock-view` 设置不锁视图可以实现同一时刻弹出多个窗口

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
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
}
</script>
```

**唯一弹框**：唯一弹框，通过设置 `id` 来实现唯一，当 `id` 相同时，同一时刻只会弹出一个。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.open({
        id: 'myUniqueAlert',
        title: '标题2',
        content: '同一时刻只会弹出一个',
        mask: false,
        lockView: false,
        width: 600,
        height: 400
      })
    }
  }
}
</script>
```

#### 按 Esc 键可关闭

**按 Esc 键可关闭**：可以通过设置 `esc-closable` 参数启用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题" :width="600" :height="400" esc-closable>
      <template #default>
        <div>按 Esc 键可关闭</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**Esc 键关闭**：当同时存在多个窗口时，按 Esc 键后会按照层级的先后顺序逐个关闭，最顶级先关闭。

```vue
<template>
  <div>
    <p>
      <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    </p>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: '标题',
        content: `我是第 ${this.num++} 个`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600,
        height: 400
      })
    }
  }
}
</script>
```

#### 拦截关闭

**拦截窗口关闭**：通过设置 `before-hide-method` 阻止窗口关闭，支持异步，比如在某个异步操作未完成时，禁止关闭窗口。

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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      showPopup: false,
      loading: false
    }
  },
  methods: {
    beforeHideMethod() {
      // 模拟异步
      this.loading = true
      return new Promise((resolve, reject) => {
        setTimeout(() => {
          this.loading = false
          VxeUI.modal.confirm('您确定要关闭吗？').then((type) => {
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
}
</script>
```

**全局调用**：使用 JSX 方式全局调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      loading: false
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: '标题2',
        width: 600,
        height: 400,
        beforeHideMethod: () => {
          // 模拟异步
          this.loading = true
          return new Promise((resolve, reject) => {
            setTimeout(() => {
              this.loading = false
              VxeUI.modal.confirm('您确定要关闭吗？').then((type) => {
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
        },
        slots: {
          default: () => {
            return (
              <div>
                <div>阻止关闭</div>
                <vxe-loading modelValue={this.loading}></vxe-loading>
              </div>
            )
          }
        }
      })
    }
  }
}
</script>
```

#### 操作按钮

**显示操作按钮**：显示确认按钮

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal show-footer show-confirm-button v-model="showPopup" :width="600" :height="400" @confirm="confirmEvent">
      <template #default>
        <div>显示确认按钮</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      showPopup: false
    }
  },
  methods: {
    confirmEvent() {
      VxeUI.modal.message({
        content: '点击确认'
      })
    }
  }
}
</script>
```

**显示取消按钮**：演示 `modal` 的显示取消按钮

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal show-footer show-confirm-button show-cancel-button v-model="showPopup" :width="600" :height="400" @confirm="confirmEvent" @cancel="cancelEvent">
      <template #default>
        <div>显示确认和取消按钮</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      showPopup: false
    }
  },
  methods: {
    confirmEvent() {
      VxeUI.modal.message({
        content: '点击确认'
      })
    },
    cancelEvent() {
      VxeUI.modal.message({
        content: '点击取消'
      })
    }
  }
}
</script>
```

**不显示关闭按钮**：演示 `modal` 的不显示关闭按钮

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" :show-close="false">
      <template #default>
        <vxe-button status="primary" @click="showPopup = false">自定义关闭按钮</vxe-button>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 点击确认按钮不可关闭

**点击确认按钮不可关闭**：默认是开启的，可以通过设置 `confirm-closable` 参数关闭

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal show-footer show-cancel-button show-confirm-button v-model="showPopup" title="标题" :width="600" :height="400" :confirm-closable="false">
      <template #default>
        <div>点击确认按钮不可关闭</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 点击取消按钮不可关闭

**点击取消按钮不可关闭**：默认是开启的，可以通过设置 `cancel-closable` 参数关闭

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal show-footer show-cancel-button show-confirm-button v-model="showPopup" title="标题" :width="600" :height="400" :cancel-closable="false">
      <template #default>
        <div>点击取消按钮不可关闭</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 拖动调整宽高

**调整窗口宽和高**：可以通过设置 resize 开启，鼠标点击窗口边缘，按住边缘拖动调整窗口宽和高

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题1" :width="600" :height="400" resize>
      <template #default>
        <div>鼠标点击窗口边缘，按住边缘拖拽调整窗口宽和高</div>
        <div>按住头部移动！</div>
        <div>按住左边距拖动！</div>
        <div>按住右边距拖动！</div>
        <div>按住底边距拖动！</div>
        <div>按住左下角拖动 ！</div>
        <div>按住右下角拖动！</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**全局调用**：使用 JSX 方式全局调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: '标题2',
        width: 600,
        height: 400,
        resize: true,
        slots: {
          default() {
            return (
              <div>
                <div>鼠标点击窗口边缘，按住边缘拖拽调整窗口宽和高</div>
                <div>按住头部移动！</div>
                <div>按住左边距拖动！</div>
                <div>按住右边距拖动！</div>
                <div>按住底边距拖动！</div>
                <div>按住左下角拖动 ！</div>
                <div>按住右下角拖动！</div>
              </div>
            )
          }
        }
      })
    }
  }
}
</script>
```

#### 全屏展示

**默认全屏**：通过 `fullscreen` 开启窗口打开时默认全屏展示

**注意事项**：需要注意默认行为只会触发一次，如果需要记住上一次位置，可以配合 `remember` 使用

```vue
<template>
  <div>
    <vxe-button content="首次全屏" @click="showPopup1 = true"></vxe-button>
    <vxe-modal v-model="showPopup1" fullscreen show-maximize>
      <template #default>
        <div>全屏展示</div>
      </template>
    </vxe-modal>

    <vxe-button content="每次全屏" @click="showPopup2 = true"></vxe-button>
    <vxe-modal v-model="showPopup2" fullscreen show-maximize remember>
      <template #default>
        <div>全屏展示</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup1: false,
      showPopup2: false
    }
  }
}
</script>
```

**全局调用**：使用 JSX 方式全局调用

```vue
<template>
  <div>
    <vxe-button content="全屏弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: '标题',
        content: `全屏展示 ${this.num}`,
        mask: false,
        lockView: false,
        escClosable: true,
        fullscreen: true,
        showMaximize: true
      })
      this.num++
    }
  }
}
</script>
```

#### 窗口最大化

**窗口最大化**：通过 `show-maximize` 开启窗口最大化

            | MouseLeft | 鼠标左键双击窗口头部可以在全屏与还原直接切换 |
          

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" show-maximize>
      <template #default>
        <div>窗口最大化</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**叠加多窗口**：演示 `modal` 的叠加多窗口

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: `标题 ${this.num}`,
        content: `我是第 ${this.num} 个`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600,
        height: 400,
        showMaximize: true
      })
      this.num++
    }
  }
}
</script>
```

#### 窗口最小化

**窗口最小化**：通过 `show-minimize` 开启窗口最小化功能

**注意事项**：默认最大支持 10 个窗口最小化，可以 `zoom-config`.`minimizeMaxSize` 设置

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" show-minimize>
      <template #default>
        <div>窗口最小化</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**叠加多窗口**：演示 `modal` 的叠加多窗口

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: `标题 ${this.num}`,
        content: `我是第 ${this.num} 个`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600,
        height: 400,
        showMinimize: true
      })
      this.num++
    }
  }
}
</script>
```

#### 最大化与最小化

**窗口最大化与最小化**：通过 `show-maximize` 和 `show-minimize` 开启窗口最大化与最小化功能

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" show-maximize show-minimize>
      <template #default>
        <div>窗口最大化与最小化</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**叠加多窗口**：演示 `modal` 的叠加多窗口

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: `标题 ${this.num}`,
        content: `我是第 ${this.num} 个`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600,
        height: 400,
        showMaximize: true,
        showMinimize: true
      })
      this.num++
    }
  }
}
</script>
```

#### 自定义窗口最小化的排列方式

**自定义窗口最小化的排列方式**：通过 `zoom-config`.`minimizeLayout` 设置窗口最小化的排列方式

```vue
<template>
  <div>
    <vxe-button @click="openVerticalEvent">点击弹出</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openVerticalEvent() {
      VxeUI.modal.open({
        title: `标题 ${this.num}`,
        content: `我是第 ${this.num} 个，点击最小化纵向排列`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600,
        height: 400,
        showMaximize: true,
        showMinimize: true,
        zoomConfig: {
          minimizeLayout: 'vertical'
        }
      })
      this.num++
    }
  }
}
</script>
```

**横向排列方式**：演示 `modal` 的横向排列方式

```vue
<template>
  <div>
    <vxe-button @click="openHorizontalEvent">点击弹出</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openHorizontalEvent() {
      VxeUI.modal.open({
        title: `标题 ${this.num}`,
        content: `我是第 ${this.num} 个，点击最小化横向排列`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600,
        height: 400,
        showMaximize: true,
        showMinimize: true,
        zoomConfig: {
          minimizeLayout: 'horizontal'
        }
      })
      this.num++
    }
  }
}
</script>
```

#### 保留状态

**保留状态**：可以通过设置 `remember` 开启保留状态，会在每次打开时恢复最后一次操作的状态

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题1" :width="600" :height="400" show-maximize resize remember>
      <template #default>
        <div>保留状态，会在每次打开时恢复最后一次操作的状态</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 记忆功能

**记忆功能**：通过配合 `storage` 启用 indexedDB/localStorage 本地储存功能

**注意事项**：用户窗口状态的记忆功能是根据窗口 `id` 进行保存的，必须确保 `id` 是整个全局唯一的。

**数据保存方式**：可以通过 `storeDriver`='indexedDB' 或 `storeDriver`='localStorage' 设置数据保存方式 用户拖动窗口位置后，会在首次打开恢复最后一次操作的状态，如果需要每次打开后自动恢复，可以配合 `remember` 属性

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

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**全局调用**：使用 JSX 方式全局调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      showPopup: false
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        id: 'modalStore2',
        title: '标题2',
        width: 600,
        height: 400,
        resize: true,
        showMaximize: true,
        showMinimize: true,
        storage: true,
        slots: {
          default: () => {
            return <div>记忆功能，会在首次打开恢复最后一次操作的状态</div>
          }
        }
      })
    }
  }
}
</script>
```

#### 显示到挂载区域中

**显示到挂载区域中**：通过设置 `append-to` 和 `is-within-append-to` 来将弹窗挂载到指定区域显示

**小提示**：当使用 append-to 时，必须要保证在该组件渲染之前存在该元素 父元素（挂载元素）需要有定位属性，如：position: relative

```vue
<template>
  <div>
    <vxe-button status="primary" content="点击弹出" @click="showPopup = true"></vxe-button>
    <!--当使用 append-to 时，必须要保证在该组件渲染之前存在该元素-->
    <vxe-modal v-model="showPopup" transfer is-within-append-to mask-closable :width="400" :height="300" append-to=".my-modal-within-demo1-wrapper">
      <template #default>
        <div>显示到挂载区域中</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**完整功能操作**：演示 `modal` 的完整功能操作

```vue
<template>
  <div>
    <vxe-button status="primary" content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" transfer is-within-append-to mask-closable resize show-maximize show-minimize :width="600" :height="360" append-to=".my-modal-within-demo2-wrapper">
      <template #default>
        <vxe-grid v-bind="gridOptions"></vxe-grid>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const gridOptions = {
      showFooter: true,
      border: true,
      height: '100%',
      columns: [
        { field: 'seq', type: 'seq', width: 70 },
        { field: 'name', title: 'Name' },
        {
          title: 'Griup1',
          children: [
            { field: 'sex', title: 'Sex' },
            { field: 'age', title: 'Age' }
          ]
        },
        { field: 'address', title: 'Address' }
      ],
      data: [
        { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
        { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'shenzhen' },
        { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
        { id: 10004, name: 'Test4', role: 'Develop', sex: 'Women', age: 24, address: 'Shanghai' },
        { id: 10005, name: 'Test5', role: 'Develop', sex: 'Man', age: 39, address: 'shenzhen' },
        { id: 10006, name: 'Test6', role: 'Designer', sex: 'Man', age: 42, address: 'shenzhen' },
        { id: 10007, name: 'Test7', role: 'PM', sex: 'Man', age: 48, address: 'Shanghai' },
        { id: 10008, name: 'Test8', role: 'Test', sex: 'Women', age: 38, address: 'shenzhen' }
      ],
      footerData: [{ seq: '合计', name: '777', sex: '333', age: '111' }]
    }
    return {
      showPopup: false,
      gridOptions
    }
  }
}
</script>
```

#### 嵌入 iframe

**嵌入 iframe**：使用插槽模板方式调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" title="标题1" :width="1000" :height="800" :padding="false" show-maximize resize>
      <template #default>
        <iframe src="https://vxeui.com/iframe/iframe1.html" style="display: block; width: 100%; height: 100%; border: 0"></iframe>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**全局调用**：使用 JSX 方式全局调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: '标题2',
        width: 1000,
        height: 800,
        padding: false,
        resize: true,
        showMaximize: true,
        slots: {
          default() {
            return <iframe src="https://vxeui.com/iframe/iframe2.html" style="display: block;width: 100%;height: 100%;border: 0;"></iframe>
          }
        }
      })
    }
  }
}
</script>
```

#### 手动操作

**手动操作**：演示 `modal` 的手动操作

```vue
<template>
  <div>
    <vxe-button content="打开窗口" @click="openEvent"></vxe-button>
    <vxe-button content="关闭窗口" @click="closeEvent"></vxe-button>

    <vxe-modal ref="modalRef" :width="600" :height="400" :mask="false" :lock-view="false" resize show-maximize show-minimize>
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

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  },
  methods: {
    openEvent() {
      const $modal = this.$refs.modalRef
      if ($modal) {
        $modal.open()
      }
    },
    closeEvent() {
      const $modal = this.$refs.modalRef
      if ($modal) {
        $modal.close()
      }
    },
    revertEvent() {
      const $modal = this.$refs.modalRef
      if ($modal) {
        $modal.revert()
      }
    },
    maxEvent() {
      const $modal = this.$refs.modalRef
      if ($modal) {
        $modal.maximize()
      }
    },
    minEvent() {
      const $modal = this.$refs.modalRef
      if ($modal) {
        $modal.minimize()
      }
    }
  }
}
</script>
```

#### 完整功能

**完整功能**：使用插槽模板方式调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal show-footer show-confirm-button show-cancel-button show-maximize resize v-model="showPopup" confirm-button-text="自定义确认" cancel-button-text="自定义取消" :width="600" :height="400">
      <template #default>
        <div>支持移动窗口</div>
        <div>支持调整宽高</div>
        <div>支持最大化、最小化</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

**全局调用**：使用 JSX 方式全局调用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="jsx">
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      num: 1
    }
  },
  methods: {
    openEvent() {
      VxeUI.modal.open({
        title: `我是第 ${this.num++} 个`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600,
        height: 400,
        showMaximize: true,
        resize: true,
        showFooter: true,
        showConfirmButton: true,
        confirmButtonText: '自定义确认',
        showCancelButton: true,
        cancelButtonText: '自定义取消',
        slots: {
          default() {
            return (
              <div>
                <div>支持移动窗口</div>
                <div>支持调整宽高</div>
                <div>支持最大化、最小化</div>
              </div>
            )
          }
        }
      })
    }
  }
}
</script>
```

### 6. 滚动条

#### 原生滚动条

##### 使用滚动条

**原生滚动条**：演示 `modal` 的原生滚动条

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" resize :use-scrollbar="false">
      <template #default>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

#### 虚拟滚动条

##### 使用滚动条

**虚拟滚动条**：默认是使用原生滚动条，可以通过 `use-scrollbar` 使用虚拟滚动条

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-modal v-model="showPopup" :width="600" :height="400" resize use-scrollbar>
      <template #default>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px; height: 300px">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      showPopup: false
    }
  }
}
</script>
```

### 7. 功能示例

#### 弹窗与表单

**在弹窗中使用表单**：与表单配合使用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>

    <vxe-modal v-model="showPopup" v-bind="modalOptions">
      <template #default>
        <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"></vxe-form>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const showPopup = false
    const modalOptions = {
      title: '在弹窗中使用表单',
      width: 800,
      height: 400,
      escClosable: true,
      resize: true,
      showMaximize: true
    }
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions = {
      data: {
        name: '',
        role: '',
        sex: '',
        age: '',
        address: ''
      },
      rules: {
        name: [{ required: true, message: '名称必填' }],
        role: [{ required: true, message: '角色必填' }],
        sex: [{ required: true, message: '性别必选' }],
        age: [
          { required: true, message: '年龄必填' },
          { type: 'number', min: 18, max: 46, message: '年龄范围18~46' }
        ]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
        { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } },
        {
          align: 'center',
          span: 24,
          itemRender: {
            name: 'VxeButtonGroup',
            options: [
              { type: 'submit', content: '提交', status: 'primary' },
              { type: 'reset', content: '重置' }
            ]
          }
        }
      ]
    }
    return {
      showPopup,
      modalOptions,
      sexItemRender,
      formOptions
    }
  },
  methods: {
    submitEvent() {
      console.log('保存成功', JSON.stringify(this.formOptions.data))
    },
    resetEvent() {
      console.log('重置事件')
    }
  }
}
</script>
```

#### 弹窗与表格

**在弹窗中使用表格**：与表单配合使用

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>

    <vxe-modal v-model="showPopup" v-bind="modalOptions" @show="showEvent">
      <template #default>
        <vxe-grid ref="gridRef" v-bind="gridOptions" @page-change="pageChangeEvent">
          <template #toolbarButtons>
            <vxe-button status="primary" icon="vxe-icon-add" @click="addEvent">新增</vxe-button>
            <vxe-button status="success" icon="vxe-icon-save" @click="saveEvent">保存</vxe-button>
          </template>

          <template #action="{ row }">
            <vxe-button mode="text" status="error" icon="vxe-icon-delete" @click="removeRow(row)"></vxe-button>
          </template>
        </vxe-grid>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const showPopup = false
    const modalOptions = {
      title: '在弹窗中使用表格',
      width: 800,
      height: 600,
      escClosable: true,
      resize: true,
      showMaximize: true
    }
    const sexEditRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const pagerConfig = {
      currentPage: 1,
      pageSize: 20,
      total: 0
    }
    const gridOptions = {
      border: true,
      showOverflow: true,
      loading: false,
      keepSource: true,
      height: '100%',
      columnConfig: {
        resizable: true
      },
      editConfig: {
        mode: 'cell',
        trigger: 'click',
        showStatus: true
      },
      editRules: {
        name: [{ required: true, message: '名称必填' }],
        role: [{ required: true, message: '角色必填' }],
        sex: [{ required: true, message: '性别必选' }],
        age: [
          { required: true, message: '年龄必填' },
          { type: 'number', min: 18, max: 46, message: '年龄范围18~46' }
        ]
      },
      pagerConfig: pagerConfig,
      toolbarConfig: {
        custom: true,
        refresh: true,
        refreshOptions: {
          queryMethod: () => {
            return this.loadList()
          }
        },
        slots: {
          buttons: 'toolbarButtons'
        }
      },
      columns: [
        { type: 'seq', width: 70, fixed: 'left' },
        { field: 'name', title: 'Name', minWidth: 200, editRender: { name: 'VxeInput' } },
        { field: 'role', title: 'Role', minWidth: 180, editRender: { name: 'VxeInput' } },
        { field: 'age', title: 'Age', width: 100, editRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
        { field: 'sex', title: 'Sex', width: 100, editRender: sexEditRender },
        { field: 'action', title: '操作', fixed: 'right', width: 100, slots: { default: 'action' } }
      ],
      data: []
    }
    return {
      showPopup,
      modalOptions,
      sexEditRender,
      pagerConfig,
      gridOptions
    }
  },
  methods: {
    showEvent() {
      this.loadList()
    },
    pageChangeEvent({ currentPage, pageSize }) {
      this.pagerConfig.currentPage = currentPage
      this.pagerConfig.pageSize = pageSize
      this.loadList()
    },
    async addEvent() {
      const $grid = this.$refs.gridRef
      if ($grid) {
        const record = {
          name: `Name${Date.now()}`
        }
        const { row: newRow } = await $grid.insert(record)
        $grid.setEditCell(newRow, 'name')
      }
    },
    removeRow(row) {
      const $grid = this.$refs.gridRef
      if ($grid) {
        $grid.remove(row)
      }
    },
    async saveEvent() {
      const $grid = this.$refs.gridRef
      if ($grid) {
        const errMaps = await $grid.validate(true)
        if (!errMaps) {
          const { insertRecords, removeRecords, updateRecords } = $grid.getRecordset()
          console.log(`新增=${insertRecords.length}; 删除=${removeRecords.length}; 修改=${updateRecords.length}`)
          console.log('保存成功')
        }
      }
    },
    loadList() {
      // 模拟后端接口
      this.gridOptions.loading = true
      setTimeout(() => {
        const tableData = [
          { id: 10001, name: 'Test1', role: '', sex: 'Man', age: 28, address: 'test abc' },
          { id: 10002, name: 'Test2', role: 'Test', sex: '', age: null, address: 'Guangzhou' },
          { id: 10003, name: '', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
          { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
          { id: 10005, name: 'Test5', role: '', sex: 'Women', age: 30, address: 'Shanghai' },
          { id: 10006, name: '', role: 'Designer', sex: 'Women', age: 21, address: 'test abc' },
          { id: 10007, name: 'Test7', role: 'Test', sex: 'Man', age: 29, address: 'test abc' },
          { id: 10008, name: 'Test8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
          { id: 10009, name: 'Test9', role: 'Test', sex: 'Man', age: null, address: 'test abc' },
          { id: 10010, name: 'Test10', role: 'Develop', sex: 'Man', age: 38, address: 'test abc' },
          { id: 10011, name: 'Test11', role: 'Test', sex: 'Women', age: 29, address: 'test abc' },
          { id: 10012, name: '', role: '', sex: 'Man', age: 27, address: 'test abc' },
          { id: 10013, name: 'Test13', role: 'Test', sex: 'Women', age: 24, address: 'test abc' },
          { id: 10014, name: 'Test14', role: 'Develop', sex: 'Man', age: 34, address: 'test abc' },
          { id: 10015, name: 'Test15', role: 'Test', sex: 'Man', age: 21, address: 'test abc' },
          { id: 10016, name: 'Test16', role: 'Develop', sex: 'Women', age: 20, address: 'test abc' },
          { id: 10017, name: 'Test17', role: 'Test', sex: 'Man', age: 31, address: 'test abc' },
          { id: 10018, name: 'Test18', role: '', sex: 'Women', age: 32, address: 'test abc' },
          { id: 10019, name: 'Test19', role: 'Test', sex: '', age: null, address: 'test abc' },
          { id: 10020, name: 'Test20', role: 'Develop', sex: 'Man', age: 41, address: 'test abc' }
        ]
        this.gridOptions.loading = false
        this.gridOptions.data = tableData.slice((this.pagerConfig.currentPage - 1) * this.pagerConfig.pageSize, this.pagerConfig.currentPage * this.pagerConfig.pageSize)
        this.pagerConfig.total = tableData.length
      }, 500)
    }
  }
}
</script>
```

#### 弹窗中实现左边树和右边表格

**实现左边树和右边表格**：演示 `modal` 的实现左边树和右边表格

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>

    <vxe-modal v-model="showPopup" v-bind="modalOptions" @show="showEvent">
      <template #default>
        <vxe-splitter height="600" :action-config="actionConfig" border padding>
          <vxe-splitter-panel width="200" min-width="100">
            <template #default>
              <vxe-tree v-bind="treeOptions" @current-change="currentChangeEvent"></vxe-tree>
            </template>
          </vxe-splitter-panel>

          <vxe-splitter-panel min-width="300">
            <template #default>
              <vxe-grid ref="gridRef" v-bind="gridOptions" @page-change="pageChangeEvent">
                <template #toolbarButtons>
                  <vxe-button status="primary" icon="vxe-icon-add" @click="addEvent">新增</vxe-button>
                  <vxe-button status="success" icon="vxe-icon-save" @click="saveEvent">保存</vxe-button>
                </template>

                <template #action="{ row }">
                  <vxe-button mode="text" status="error" icon="vxe-icon-delete" @click="removeRow(row)"></vxe-button>
                </template>
              </vxe-grid>
            </template>
          </vxe-splitter-panel>
        </vxe-splitter>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const actionConfig = {
      showPrevButton: true,
      showNextButton: true
    }
    const showPopup = false
    const modalOptions = {
      title: '在弹窗中使用表格',
      width: 800,
      height: 600,
      escClosable: true,
      resize: true,
      showMaximize: true
    }
    const treeOptions = {
      transform: true,
      keyField: 'id',
      parentField: 'parentId',
      titleField: 'title',
      nodeConfig: {
        isHover: true,
        isCurrent: true
      },
      data: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        { title: '节点3-3', id: '33', parentId: '3' },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: null }
      ]
    }
    const sexEditRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const pagerConfig = {
      currentPage: 1,
      pageSize: 20,
      total: 0
    }
    const gridOptions = {
      border: true,
      showOverflow: true,
      loading: false,
      keepSource: true,
      height: '100%',
      columnConfig: {
        resizable: true
      },
      editConfig: {
        mode: 'cell',
        trigger: 'click',
        showStatus: true
      },
      editRules: {
        name: [{ required: true, message: '名称必填' }],
        role: [{ required: true, message: '角色必填' }],
        sex: [{ required: true, message: '性别必选' }],
        age: [
          { required: true, message: '年龄必填' },
          { type: 'number', min: 18, max: 46, message: '年龄范围18~46' }
        ]
      },
      pagerConfig: pagerConfig,
      toolbarConfig: {
        custom: true,
        refresh: true,
        refreshOptions: {
          queryMethod: () => {
            return this.loadList()
          }
        },
        slots: {
          buttons: 'toolbarButtons'
        }
      },
      columns: [
        { type: 'seq', width: 70, fixed: 'left' },
        { field: 'name', title: 'Name', minWidth: 200, editRender: { name: 'VxeInput' } },
        { field: 'role', title: 'Role', minWidth: 180, editRender: { name: 'VxeInput' } },
        { field: 'age', title: 'Age', width: 100, editRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
        { field: 'sex', title: 'Sex', width: 100, editRender: sexEditRender },
        { field: 'action', title: '操作', fixed: 'right', width: 100, slots: { default: 'action' } }
      ],
      data: []
    }
    return {
      actionConfig,
      showPopup,
      modalOptions,
      treeOptions,
      sexEditRender,
      pagerConfig,
      gridOptions
    }
  },
  methods: {
    showEvent() {
      this.loadList()
    },
    pageChangeEvent({ currentPage, pageSize }) {
      this.pagerConfig.currentPage = currentPage
      this.pagerConfig.pageSize = pageSize
      this.loadList()
    },
    currentChangeEvent() {
      this.loadList()
    },
    async addEvent() {
      const $grid = this.$refs.gridRef
      if ($grid) {
        const record = {
          name: `Name${Date.now()}`
        }
        const { row: newRow } = await $grid.insert(record)
        $grid.setEditCell(newRow, 'name')
      }
    },
    removeRow(row) {
      const $grid = this.$refs.gridRef
      if ($grid) {
        $grid.remove(row)
      }
    },
    async saveEvent() {
      const $grid = this.$refs.gridRef
      if ($grid) {
        const errMaps = await $grid.validate(true)
        if (!errMaps) {
          const { insertRecords, removeRecords, updateRecords } = $grid.getRecordset()
          console.log(`新增=${insertRecords.length}; 删除=${removeRecords.length}; 修改=${updateRecords.length}`)
          console.log('保存成功')
        }
      }
    },
    loadList() {
      // 模拟后端接口
      this.gridOptions.loading = true
      setTimeout(() => {
        const tableData = [
          { id: 10001, name: 'Test1', role: '', sex: 'Man', age: 28, address: 'test abc' },
          { id: 10002, name: 'Test2', role: 'Test', sex: '', age: null, address: 'Guangzhou' },
          { id: 10003, name: '', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
          { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
          { id: 10005, name: 'Test5', role: '', sex: 'Women', age: 30, address: 'Shanghai' },
          { id: 10006, name: '', role: 'Designer', sex: 'Women', age: 21, address: 'test abc' },
          { id: 10007, name: 'Test7', role: 'Test', sex: 'Man', age: 29, address: 'test abc' },
          { id: 10008, name: 'Test8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
          { id: 10009, name: 'Test9', role: 'Test', sex: 'Man', age: null, address: 'test abc' },
          { id: 10010, name: 'Test10', role: 'Develop', sex: 'Man', age: 38, address: 'test abc' },
          { id: 10011, name: 'Test11', role: 'Test', sex: 'Women', age: 29, address: 'test abc' },
          { id: 10012, name: '', role: '', sex: 'Man', age: 27, address: 'test abc' },
          { id: 10013, name: 'Test13', role: 'Test', sex: 'Women', age: 24, address: 'test abc' },
          { id: 10014, name: 'Test14', role: 'Develop', sex: 'Man', age: 34, address: 'test abc' },
          { id: 10015, name: 'Test15', role: 'Test', sex: 'Man', age: 21, address: 'test abc' },
          { id: 10016, name: 'Test16', role: 'Develop', sex: 'Women', age: 20, address: 'test abc' },
          { id: 10017, name: 'Test17', role: 'Test', sex: 'Man', age: 31, address: 'test abc' },
          { id: 10018, name: 'Test18', role: '', sex: 'Women', age: 32, address: 'test abc' },
          { id: 10019, name: 'Test19', role: 'Test', sex: '', age: null, address: 'test abc' },
          { id: 10020, name: 'Test20', role: 'Develop', sex: 'Man', age: 41, address: 'test abc' }
        ]
        this.gridOptions.loading = false
        this.gridOptions.data = tableData.slice((this.pagerConfig.currentPage - 1) * this.pagerConfig.pageSize, this.pagerConfig.currentPage * this.pagerConfig.pageSize)
        this.pagerConfig.total = tableData.length
      }, 500)
    }
  }
}
</script>
```

#### 弹窗中展示多表格

**在弹窗中展示多表格**：在弹窗中渲染多个表格，实现复杂的展示列表

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>

    <vxe-modal v-model="showPopup" title="在弹窗中展示多表格" width="800" height="600" min-width="800" min-height="600" show-maximize esc-closable resize>
      <template #default>
        <vxe-splitter vertical border>
          <vxe-splitter-panel height="50%">
            <vxe-splitter padding>
              <vxe-splitter-panel width="40%">
                <vxe-grid v-bind="gridOptions1"></vxe-grid>
              </vxe-splitter-panel>
              <vxe-splitter-panel>
                <vxe-grid v-bind="gridOptions2"></vxe-grid>
              </vxe-splitter-panel>
            </vxe-splitter>
          </vxe-splitter-panel>
          <vxe-splitter-panel>
            <vxe-splitter padding>
              <vxe-splitter-panel width="60%">
                <vxe-grid v-bind="gridOptions3"></vxe-grid>
              </vxe-splitter-panel>
              <vxe-splitter-panel>
                <vxe-grid v-bind="gridOptions4"></vxe-grid>
              </vxe-splitter-panel>
            </vxe-splitter>
          </vxe-splitter-panel>
        </vxe-splitter>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    const showPopup = false
    const gridOptions1 = {
      border: true,
      height: '100%',
      columns: [
        { type: 'seq', width: 70 },
        { field: 'name', title: 'Name' },
        { field: 'sex', title: 'Sex' },
        { field: 'age', title: 'Age' }
      ],
      data: [
        { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' }
      ]
    }
    const gridOptions2 = {
      border: true,
      height: '100%',
      columns: [
        { type: 'checkbox', width: 70 },
        { field: 'name', title: 'Name', minWidth: 140, editRender: { name: 'VxeInput' } },
        { field: 'sex', title: 'Sex', width: 80, editRender: { name: 'VxeInput' } },
        { field: 'age', title: 'Age', width: 80, editRender: { name: 'VxeInput' } },
        { field: 'address', title: 'Address', width: 200, editRender: { name: 'VxeInput' } },
        { field: 'attr1', title: 'attr1', width: 100, editRender: { name: 'VxeInput' } },
        { field: 'attr2', title: 'attr2', width: 100, editRender: { name: 'VxeInput' } },
        { field: 'attr3', title: 'attr3', width: 140, editRender: { name: 'VxeInput' } },
        { field: 'attr4', title: 'attr4', width: 80, editRender: { name: 'VxeInput' } },
        { field: 'attr5', title: 'attr5', width: 120, editRender: { name: 'VxeInput' } },
        { field: 'attr6', title: 'attr6', width: 100, editRender: { name: 'VxeInput' } },
        { field: 'attr7', title: 'attr7', width: 120, editRender: { name: 'VxeInput' } },
        { field: 'attr8', title: 'attr8', width: 80, editRender: { name: 'VxeInput' } },
        { field: 'attr9', title: 'attr9', width: 100, editRender: { name: 'VxeInput' } },
        { field: 'attr10', title: 'attr10', width: 100, editRender: { name: 'VxeInput' } }
      ],
      data: [
        { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10005, name: 'Test5', role: 'PM', sex: 'Women', age: 24, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10006, name: 'Test6', role: 'Develop', sex: 'Man', age: 32, address: 'Guangzhou', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' }
      ]
    }
    const gridOptions3 = {
      border: true,
      showFooter: true,
      height: '100%',
      columns: [
        { type: 'seq', width: 70 },
        { field: 'name', title: 'Name', minWidth: 140 },
        { field: 'sex', title: 'Sex', width: 80 },
        { field: 'age', title: 'Age', width: 80 },
        { field: 'address', title: 'Address', width: 200 }
      ],
      data: [
        { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10005, name: 'Test5', role: 'PM', sex: 'Women', age: 24, address: 'Shanghai', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10006, name: 'Test6', role: 'Develop', sex: 'Man', age: 32, address: 'test abc', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10007, name: 'Test7', role: 'Test', sex: 'Women', age: 39, address: 'Guangzhou', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10007, name: 'Test8', role: 'PM', sex: 'Man', age: 42, address: 'test abc', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' }
      ],
      footerData: [{ seq: '合计', name: '777', sex: '333', age: '111' }]
    }
    const gridOptions4 = {
      border: true,
      showFooter: true,
      height: '100%',
      columns: [
        { field: 'seq', type: 'seq', width: 70 },
        { field: 'name', title: 'Name' },
        { field: 'sex', title: 'Sex' },
        { field: 'age', title: 'Age' }
      ],
      data: [
        { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' },
        { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou', attr1: '', attr2: '', attr3: '333', attr4: '444', attr5: '', attr6: '666', attr7: '', attr8: '888', attr9: '', attr10: '1010' }
      ],
      footerData: [{ seq: '合计', name: '777', sex: '333', age: '111' }]
    }
    return {
      showPopup,
      gridOptions1,
      gridOptions2,
      gridOptions3,
      gridOptions4
    }
  }
}
</script>
```

### 8. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-button content="点击弹出（有权限）" @click="val1 = true"></vxe-button>
    <vxe-modal v-model="val1" :width="600" :height="400" permission-code="HomePage">
      <template #default>
        <div>基础窗口使用</div>
      </template>
    </vxe-modal>

    <vxe-button content="点击弹出（权限被禁用）" @click="val2 = true"></vxe-button>
    <vxe-modal v-model="val2" :width="600" :height="400" permission-code="AddUserBtn1">
      <template #default>
        <div>基础窗口使用</div>
      </template>
    </vxe-modal>

    <vxe-button content="点击弹出（无权限显示）" @click="val3 = true"></vxe-button>
    <vxe-modal v-model="val3" :width="600" :height="400" permission-code="UserDownloadPage">
      <template #default>
        <div>基础窗口使用</div>
      </template>
    </vxe-modal>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: false,
      val2: false,
      val3: false
    }
  }
}
</script>
```

## API

### vxe-modal Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| loading | boolean | false |  |  | 是否加载中 |  |
| border | boolean | true |  | 3.17.28 | 显示边框 |  |
| show-title-background | boolean | false |  | 3.17.28 | 显示标题背景 |  |
| id | string |  |  |  | 设置唯一的 id（对于 Message 防止重复弹出 或 Storage 拖动状态保存等场景可能会用到） |  |
| title | string | 消息提示 |  |  | 窗口的标题（支持开启国际化） |  |
| type | string |  | alert, confirm, message |  | 窗口类型 |  |
| status | string |  | info, success, warning, error, loading |  | 只对 type=alert,confirm,message 有效，消息状态 |  |
| class-name | string |  |  |  | 给窗口附加 className |  |
| icon-status | string |  |  |  | 自定义状态图标 |  |
| use-html | boolean | false |  | 3.14.10 | 显示为 HTML 标签 |  |
| content | string |  |  |  | 显示的文本（支持开启国际化） |  |
| message | string |  |  |  | 已废弃，请使用 content | ❌ 已废弃 |
| preload | boolean | false |  | 3.15.3 | 是否预加载 |  |
| show-cancel-button | boolean | 默认false（如果 type=confirm 则默认 true） |  |  | 是否显示取消按钮 |  |
| cancel-button-text | string | 取消 |  |  | 只对 type=confirm 有效，取消按钮的文本内容 |  |
| show-confirm-button | boolean | 默认false（如果 type=alert\|confirm 则默认 true） |  |  | 是否显示确认按钮 |  |
| confirm-button-text | string | 确定 |  |  | 只对 type=alert,confirm 有效，确定按钮的文本内容 |  |
| show-header | boolean | true |  |  | 是否显示头部 |  |
| show-footer | boolean | false |  |  | 是否显示底部 |  |
| lock-view | boolean | true |  |  | 是否锁住页面，不允许窗口之外的任何操作 |  |
| lock-scroll | boolean | true |  |  | 是否锁住滚动条，不允许页面滚动 |  |
| mask | boolean | true |  |  | 是否显示遮罩层 |  |
| mask-closable | boolean | false |  |  | 是否允许点击遮罩层关闭窗口 |  |
| esc-closable | boolean | false |  |  | 是否允许按 Esc 键关闭窗口 |  |
| confirm-closable | boolean | true |  | 3.1.1 | 点击确认按钮时自动关闭窗口 |  |
| cancel-closable | boolean | true |  | 3.1.1 | 点击取消按钮时自动关闭窗口 |  |
| show-maximize | Boolean | false |  |  | 是否显示最大化按钮 |  |
| show-minimize | Boolean | false |  |  | 是否显示最小化按钮 |  |
| show-zoom | Boolean | false |  |  | 不建议使用，被 show-maximize 和 show-minimize 替换 | ⚠️不建议使用 |
| zoom-config | object |  |  |  | 缩放配置项 |  |
| zoom-config.minimizeLayout | string | vertical | vertical,horizontal |  | 用于窗口最小化，排列模式，支持窗口最小化后的纵向和横向排列 |  |
| zoom-config.minimizeMaxSize | number | 10 |  |  | 用于窗口最小化，限制最小化窗口的数量 |  |
| zoom-config.minimizeVerticalOffset | any | {top: -24, left: 0} |  |  | 用于窗口最小化，设置窗口纵向排列的偏移量 |  |
| zoom-config.minimizeHorizontalOffset | any | {top: 0, left: 32} |  |  | 用于窗口最小化，设置窗口横向排列的偏移量 |  |
| zoom-config.minimizeOffsetMethod | (params: { top, left }) => {top,left} |  |  |  | 用于窗口最小化，自定义排列位置的方法，返回定位 top 和 left 信息 |  |
| show-close | Boolean | true |  |  | 是否显示关闭按钮 |  |
| resize | boolean | false |  |  | 是否允许窗口边缘拖动调整窗口大小 |  |
| margin-size | number | 默认 0，继承 setConfig.modal.marginSize |  |  | 只对 resize 启用后有效，用于设置可拖动界限范围，如果为负数则允许拖动超出屏幕边界 |  |
| duration | number \| string | 3000 |  |  | 只对 type=message\|notification 有效，自动关闭的延时，如果为 -1 禁用自动关闭 |  |
| width | number \| string |  |  |  | 窗口的宽度 |  |
| height | number \| string |  |  |  | 窗口的高度 |  |
| min-width | number \| string |  |  |  | 窗口的最小宽度 |  |
| min-height | number \| string |  |  |  | 窗口的最小高度 |  |
| top | number \| string | 15 |  |  | 只对 type=message 有效，消息距离顶部的位置 |  |
| position | any |  | center,top-left,top-right |  | 只对 type=modal 有效，窗口的默认位置，可以设置为 center 居中显示 |  |
| position.top | number \| string |  |  |  | 距离顶部的偏移 |  |
| position.left | number \| string |  |  |  | 距离左侧的偏移 |  |
| z-index | number | 继承 setConfig.zIndex |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| show-title-overflow | boolean | true |  |  | 设置标题内容过长时显示为省略号 |  |
| transfer | boolean | 默认 false，继承 setConfig.modal.transfer |  |  | 是否将弹框容器插入于 body 内 |  |
| append-to | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |  |
| is-within-append-to | boolean | false |  | 3.17.27 | 是否在指定元素 append-to 的范围内显示 |  |
| fullscreen | boolean | false |  |  | 窗口打开时默认最大化显示（默认只会在首次打开触发一次，如果需要每次都发可以通过 remember 设置） |  |
| draggable | boolean | 默认 true，继承 setConfig.modal.draggable |  |  | 是否启用窗口拖动 |  |
| dblclick-zoom | boolean | 默认 true，继承 setConfig.modal.dblclickZoom |  |  | 只对 type=modal 有效，是否允许通过双击头部放大或还原窗口 |  |
| remember | boolean | false |  |  | 记忆功能，会记住最后操作状态，再次打开窗口时还原窗口状态 |  |
| destroy-on-close | boolean | false |  |  | 在窗口关闭时销毁内容 |  |
| storage | boolean | false |  |  | 是否启用 localStorage 本地保存，会将窗口拖动的状态保存到本地（需要有 id） |  |
| store-driver | string |  | indexedDB,localStorage | 3.20.33 | 只对 storage 有效，本地保存支持 indexedDB 和 localStorage，如果设置为 indexedDB，当运行环境不支持 indexedDB 时会自动降为 localStorage 模式 |  |
| before-hide-method | ({ type }) => Error \| Promise<any> |  |  |  | 在窗口隐藏之前执行，可以返回 Error 阻止关闭，支持异步 |  |
| use-scrollbar | boolean | false |  | 3.20.2 | 是否使用虚拟滚动条 |  |
| scrollbar-config | VxeModalPropTypes.ScrollbarConfig |  |  | 3.20.2 | 滚动条配置项 |  |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |  |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |  |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |  |
| scrollbar-config.xConfig |  |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 3.19.5 |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.className | string |  |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |  |
| scrollbar-config.viewClassName | string |  |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-modal Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 窗口内容模板 |
| left |  | {} |  |  | 自定义左侧模板 |
| right |  | {} |  |  | 自定义右侧模板 |
| aside |  | {} |  |  | 窗口侧边栏的模板 |
| header |  | {} |  |  | 窗口头部的模板（如果使用了，则 slot title 无效） |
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
