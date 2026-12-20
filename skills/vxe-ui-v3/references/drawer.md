---
name: vxe-drawer
description: 基于 vxe-pc-ui 3.x（Vue 2）抽屉代码。当用户要求使用 vxe-drawer 从页面边缘滑出面板时使用，支持滑出方向（position：top/bottom/left/right）、尺寸（size、width、height）、标题与确认/取消按钮、关闭前拦截（before-hide-method）、遮罩与 ESC 关闭、拖拽调整尺寸（resize）及自定义插槽。不适用于模态对话框（使用 vxe-modal）。
---

# vxe-drawer 抽屉

用于从页面边缘滑出展示内容，支持四个方向与确认/取消操作。

命名约定与易混点：

- 通过 `v-model` 控制显隐；`position` 设置滑出方向，可选 `top`、`bottom`、`left`、`right`（默认 `right`）。
- `title` 设置标题，`show-footer` 显示底部栏，`show-confirm-button`/`show-cancel-button` 显示确认/取消按钮，`confirm-button-text`/`cancel-button-text` 设置按钮文字；`confirm-closable`/`cancel-closable`（3.1.1）控制点击确认/取消按钮是否自动关闭（默认 `true`）。
- `size` 设置尺寸（`xlarge`/`large`/`default`/`medium`/`small`/`mini`，默认继承上下文），`width`/`height` 设置具体宽高（支持 `vw`/`vh` 等），`min-width`/`min-height`（3.17.29）设置最小宽高。
- `before-hide-method` 在关闭前拦截（返回 Promise，`reject` 阻止关闭），配合 `loading` 显示加载态（内容区和确认按钮将不可操作）。
- `mask-closable` 点击遮罩关闭（默认 `false`）、`esc-closable` 按 ESC 关闭（默认 `false`）、`show-close` 显示右上角关闭图标（默认 `true`）；`mask`/`lock-view` 控制遮罩层与锁视图。
- `resize` 开启边缘拖拽调整尺寸（`resize` 事件 3.3.22）；`padding` 控制内容区内边距（官方示例使用，API Props 表未列出，差异见文末说明）。
- `border`（3.17.28）显示边框，`show-title-background`（3.17.28）显示标题背景。
- `use-html`（3.14.10）配合 `content` 渲染 HTML 标签（动态渲染任意 HTML 有 XSS 风险，确保内容可信）；`preload`（3.15.3）预加载内容。
- `transfer` + `append-to`（3.16.18）将抽屉挂载到指定元素，`is-within-append-to`（3.17.29）在挂载元素范围内显示；`append-to` 选择器需在该组件渲染前已存在，父元素需有定位属性（如 `position: relative`）。
- `use-scrollbar`（3.20.2）使用虚拟滚动条，配合 `scrollbar-config`。
- 全局方法 `VxeUI.drawer.open(options)` 函数式调用，`slots` 支持 JSX 模板；同时存在多个抽屉时按 Esc 会按层级先后顺序逐个关闭，最顶级先关闭。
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

### 1. 基础用法

通过 `v-model` 控制显隐，`position` 设置滑出方向（`left`/`right`/`top`/`bottom`，默认 `right`）：

```vue
<template>
  <div>
    <vxe-button content="左侧打开" @click="showDrawer1 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer1" position="left">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="右侧打开" @click="showDrawer2 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer2" position="right">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="顶部打开" @click="showDrawer3 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer3" position="top">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="底部打开" @click="showDrawer4 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer4" position="bottom">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showDrawer1: false,
      showDrawer2: false,
      showDrawer3: false,
      showDrawer4: false
    }
  }
})
</script>
```


### 2. 拦截抽屉关闭

通过设置 `before-hide-method` 阻止抽屉关闭，支持异步，比如在某个异步操作未完成时，禁止关闭抽屉；也可用 JSX 方式全局调用：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题1" :loading="loading" :width="600" :before-hide-method="beforeHideMethod" esc-closable>
      <template #default>
        <div>阻止关闭</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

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

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="tsx">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      loading: false
    }
  },
  methods: {
    openEvent  () {
      VxeUI.drawer.open({
        title: '标题2',
        width: 600,
        beforeHideMethod: () => {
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
        },
        slots: {
          default: () => {
            return <div>
              <div>阻止关闭</div>
              <vxe-loading modelValue={this.loading}></vxe-loading>
            </div>
          }
        }
      })
    }
  }
})
</script>
```


### 3. 边框

可以通过 `border`（3.17.28）来设置是否显示边框：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" :border="isBorder">
      <template #default>
        <div>是否显示边框<vxe-switch v-model="isBorder"></vxe-switch></div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false,
      isBorder: false
    }
  }
})
</script>
```


### 4. 显示操作按钮

`show-footer` 显示底部栏，`show-confirm-button`/`show-cancel-button` 显示确认/取消按钮；`:show-close="false"` 不显示关闭按钮，可自定义关闭按钮：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" :width="600" show-footer show-confirm-button>
      <div>显示确认按钮</div>
    </vxe-drawer>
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

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" :width="600" show-footer show-confirm-button show-cancel-button>
      <div>显示确认和取消按钮</div>
    </vxe-drawer>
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

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" :width="600" :show-close="false">
      <vxe-button status="primary" @click="showPopup = false">自定义关闭按钮</vxe-button>
    </vxe-drawer>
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


### 5. 点击取消按钮不可关闭

`cancel-closable` 默认是开启的，可以通过设置 `:cancel-closable="false"` 关闭（3.1.1）：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer
      show-footer
      show-cancel-button
      show-confirm-button
      v-model="showPopup"
      title="标题"
      :width="600"
      :cancel-closable="false">
      <div>点击取消按钮不可关闭</div>
    </vxe-drawer>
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


### 6. 点击确认按钮不可关闭

`confirm-closable` 默认是开启的，可以通过设置 `:confirm-closable="false"` 关闭（3.1.1）：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer
      show-footer
      show-cancel-button
      show-confirm-button
      v-model="showPopup"
      title="标题"
      :width="600"
      :confirm-closable="false">
      <div>点击确认按钮不可关闭</div>
    </vxe-drawer>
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


### 7. 按 Esc 键可关闭

通过设置 `esc-closable` 启用按 Esc 键关闭；当同时存在多个抽屉时，按 Esc 键后会按照层级的先后顺序逐个关闭，最顶级先关闭：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题" :width="600" esc-closable>
      <div>按 Esc 键可关闭</div>
    </vxe-drawer>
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
    openEvent  () {
      VxeUI.drawer.open({
        title: '标题',
        content: `我是第 ${this.num++} 个`,
        mask: false,
        lockView: false,
        escClosable: true,
        width: 600
      })
    }
  }
})
</script>
```


### 8. 显示 HTML 标签

通过 `use-html`（3.14.10）属性设置为渲染 HTML 标签，配合 `content` 显示内容。注意：动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    <vxe-drawer
      show-footer
      show-cancel-button
      show-confirm-button
      use-html
      v-model="showPopup"
      :width="600"
      content='<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>'>
    </vxe-drawer>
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

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openEvent () {
      VxeUI.drawer.open({
        showFooter: true,
        showCancelButton: true,
        showConfirmButton: true,
        useHtml: true,
        width: 600,
        content: '<div style="color: red;">内容11111111111111111</div><div><a href="https://vxeui.com" style="color: #409eff">点击查看官网</a></div>'
      })
    }
  }
})
</script>
```


### 9. 嵌入 iframe

使用插槽模板方式嵌入 iframe，配合 `:padding="false"` 去除内边距；也可使用 JSX 方式全局调用：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题1" :width="1000" :padding="false">
      <iframe src="https://vxeui.com/iframe/iframe1.html" style="display: block;width: 100%;height: 100%;border: 0;"></iframe>
    </vxe-drawer>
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

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="tsx">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openEvent  () {
      VxeUI.drawer.open({
        title: '标题2',
        width: 1000,
        padding: false,
        slots: {
          default () {
            return <iframe src="https://vxeui.com/iframe/iframe2.html" style="display: block;width: 100%;height: 100%;border: 0;"></iframe>
          }
        }
      })
    }
  }
})
</script>
```


### 10. 加载中

通过 `loading` 设置为加载中状态，内容区和确认按钮将不可操作：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
    <vxe-drawer
      show-footer
      show-cancel-button
      show-confirm-button
      v-model="showPopup"
      :width="600"
      :loading="loading">
      <div>显示加载中</div>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      showPopup: false,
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


### 11. 点击遮罩层自动关闭

通过设置 `mask-closable` 允许点击遮罩层关闭抽屉：

```vue
<template>
  <div>
    <vxe-button content="左侧打开" @click="showDrawer1 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer1" position="left" mask-closable>
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="右侧打开" @click="showDrawer2 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer2" position="right" mask-closable>
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="顶部打开" @click="showDrawer3 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer3" position="top" mask-closable>
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="底部打开" @click="showDrawer4 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer4" position="bottom" mask-closable>
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showDrawer1: false,
      showDrawer2: false,
      showDrawer3: false,
      showDrawer4: false
    }
  }
})
</script>
```


### 12. 多抽屉

通过设置 `mask: false` 关闭遮罩层和 `lockView: false` 设置不锁视图可以实现同一时刻弹出多个抽屉；唯一弹框通过设置 `id` 来实现唯一，当 `id` 相同时，同一时刻只会弹出一个：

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
    openEvent  () {
      VxeUI.drawer.open({
        title: '标题1',
        content: `每点击一次弹出一个，第 ${this.num++} 个`,
        mask: false,
        lockView: false,
        width: 600
      })
    }
  }
})
</script>
```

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
  methods: {
    openEvent  () {
      VxeUI.drawer.open({
        id: 'myUniqueAlert',
        title: '标题2',
        content: '同一时刻只会弹出一个',
        mask: false,
        lockView: false,
        width: 600
      })
    }
  }
})
</script>
```


### 13. 设置内边距

通过设置 `:padding="false"` 取消内边距；也可使用 JSX 方式全局调用：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" title="标题1" :width="600" :padding="false">
      <div>显示区无边距</div>
    </vxe-drawer>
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

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="openEvent"></vxe-button>
  </div>
</template>

<script lang="tsx">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openEvent  () {
      VxeUI.drawer.open({
        title: '标题2',
        width: 600,
        padding: false,
        slots: {
          default () {
            return <div>
              <div>显示区无边距</div>
            </div>
          }
        }
      })
    }
  }
})
</script>
```


### 14. 预加载

通过 `preload`（3.15.3）设置为预加载，内容将会被立刻加载而不是等弹出时再加载，对于需要提前加载的场景非常有用：

```vue
<template>
  <div>
    <vxe-button content="点击弹出1" @click="showPopup1 = true"></vxe-button>
    <vxe-drawer
      show-footer
      show-cancel-button
      show-confirm-button
      v-model="showPopup1"
      :width="600">
      <template #default>
        <div>{{ myConten1 }}显示内容</div>
      </template>
    </vxe-drawer>

    <vxe-button content="点击弹出2（预加载）" @click="showPopup2 = true"></vxe-button>
    <vxe-drawer
      show-footer
      show-cancel-button
      show-confirm-button
      preload
      v-model="showPopup2"
      :width="600">
      <template #default>
        <div>{{ myConten2 }}显示内容</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup1: false,
      showPopup2: false
    }
  },
  computed: {
    myConten1 () {
      console.log('加载弹窗内容1')
      return '加载弹窗内容1'
    },
    myConten2 () {
      console.log('加载弹窗内容2')
      return '加载弹窗内容2'
    }
  }
})
</script>
```


### 15. 拖拽调整大小

通过 `resize` 开启边缘拖拽调整抽屉大小，拖拽触发 `resize` 事件：

```vue
<template>
  <div>
    <vxe-button content="左侧打开" @click="showDrawer1 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer1" position="left" resize>
      <template #default>
        <div>右侧边缘点击拖拽调整宽度</div>
      </template>
    </vxe-drawer>

    <vxe-button content="右侧打开" @click="showDrawer2 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer2" position="right" resize>
      <template #default>
        <div>左侧边缘点击拖拽调整宽度</div>
      </template>
    </vxe-drawer>

    <vxe-button content="顶部打开" @click="showDrawer3 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer3" position="top" resize>
      <template #default>
        <div>底部边缘点击拖拽调整宽度</div>
      </template>
    </vxe-drawer>

    <vxe-button content="底部打开" @click="showDrawer4 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer4" position="bottom" resize>
      <template #default>
        <div>顶部边缘点击拖拽调整宽度</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showDrawer1: false,
      showDrawer2: false,
      showDrawer3: false,
      showDrawer4: false
    }
  }
})
</script>
```


### 16. 尺寸大小

`size` 值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-button content="默认尺寸" @click="val1 = true"></vxe-button>
      <vxe-drawer v-model="val1" :width="600" show-footer show-confirm-button>
        <template #default>
          <div>默认尺寸</div>
        </template>
      </vxe-drawer>

      <vxe-button content="中等尺寸" @click="val2 = true" size="medium"></vxe-button>
      <vxe-drawer v-model="val2" :width="600" size="medium" show-footer show-confirm-button>
        <template #default>
          <div>中等尺寸</div>
        </template>
      </vxe-drawer>

      <vxe-button content="小型尺寸" @click="val3 = true" size="small"></vxe-button>
      <vxe-drawer v-model="val3" :width="600" size="small" show-footer show-confirm-button>
        <template #default>
          <div>小型尺寸</div>
        </template>
      </vxe-drawer>

      <vxe-button content="超小尺寸" @click="val4 = true" size="mini"></vxe-button>
      <vxe-drawer v-model="val4" :width="600" size="mini" show-footer show-confirm-button>
        <template #default>
          <div>超小尺寸</div>
        </template>
      </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: false,
      val2: false,
      val3: false,
      val4: false
    }
  }
})
</script>
```


### 17. 自定义模板

通过 `#title`、`#default`、`#footer` 插槽自定义标题、内容区与底部；也可用 JSX 方式自定义模板：

```vue
<template>
  <div>
    <vxe-drawer v-model="showPopup" title="标题" :width="600" show-footer>
      <template #title>
        <div style="background: turquoise">标题</div>
      </template>
      <template #default>
        <div style="height:1600px;background: beige">内容区</div>
      </template>
      <template #footer>
        <div style="background: burlywood">底部区</div>
      </template>
    </vxe-drawer>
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
    openEvent  () {
      this.showPopup = true
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotDrawer()"></vxe-button>
  </div>
</template>

<script lang="tsx">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openSlotDrawer () {
      VxeUI.drawer.open({
        title: '标题',
        showFooter: true,
        width: 600,
        slots: {
          title () {
            return <div style="background: turquoise">标题</div>
          },
          default () {
            return <div style="height:1600px;background: beige">内容区</div>
          },
          footer () {
            return <div style="background: burlywood">底部区</div>
          }
        }
      })
    }
  }
})
</script>
```


### 18. 布局模板

自定义插槽模板（`#corner`、`#aside`、`#left`、`#right`、`#leftfoot`、`#rightfoot`），可以非常灵活的自定义各种模板；也可用 JSX 方式自定义：

```vue
<template>
  <div>
    <vxe-drawer v-model="showPopup" title="标题" :width="600" show-footer>
      <template #title>
        <div style="background: turquoise">标题</div>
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
      <!-- <template #footer>
        <div style="background: red">底部区，覆盖 leftfoot 和 rightfoot</div>
      </template> -->
      <template #leftfoot>
        <div style="background: hotpink">自定义底部左侧</div>
      </template>
      <template #rightfoot>
        <div style="background: orange">自定义底部右侧</div>
      </template>
    </vxe-drawer>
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
    openEvent  () {
      this.showPopup = true
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-button content="自定义JSX模板" @click="openSlotDrawer()"></vxe-button>
  </div>
</template>

<script lang="tsx">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  methods: {
    openSlotDrawer  () {
      VxeUI.drawer.open({
        title: '标题',
        showFooter: true,
        width: 600,
        slots: {
          title () {
            return <div style="background: turquoise">标题</div>
          },
          corner () {
            return <div style="background: darkkhaki">标题右侧</div>
          },
          aside () {
            return <div style="height:1400px;background: darkorchid">侧边栏</div>
          },
          default () {
            return <div style="height:1400px;background: burlywood">内容区</div>
          },
          left () {
            return <div style="height:1600px;background: khaki">左侧区</div>
          },
          right () {
            return <div style="height:1000px;background: darkcyan">右侧区</div>
          },
          // footer () {
          //   return <div style="background: red">底部区，覆盖 leftfoot 和 rightfoot</div>
          // },
          leftfoot () {
            return <div style="background: hotpink">自定义底部左侧</div>
          },
          rightfoot () {
            return <div style="background: orange">自定义底部右侧</div>
          }
        }
      })
    }
  }
})
</script>
```


### 19. 标题背景

可以通过 `show-title-background`（3.17.28）来设置是否显示标题背景：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" :show-title-background="isTitleBg">
      <template #default>
        <div>是否显示标题背景<vxe-switch v-model="isTitleBg"></vxe-switch></div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPopup: false,
      isTitleBg: true
    }
  }
})
</script>
```


### 20. 虚拟滚动条

默认是使用原生滚动条，可以通过 `use-scrollbar`（3.20.2）使用虚拟滚动条：

```vue
<template>
  <div>
    <vxe-button content="点击弹出" @click="showPopup = true"></vxe-button>
    <vxe-drawer v-model="showPopup" resize use-scrollbar>
      <template #default>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
        <div style="width: 1000px;height: 300px;">内容11111内容11111内容11111内容11111内容11111内容11111内容11111内容11111</div>
      </template>
    </vxe-drawer>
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


### 21. 宽度与高度

通过 `width`/`height` 设置抽屉宽高，支持 `vw`/`vh` 单位：

```vue
<template>
  <div>
    <vxe-button content="左侧打开" @click="showDrawer1 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer1" position="left" width="80vw">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="右侧打开" @click="showDrawer2 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer2" position="right" width="80vw">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="顶部打开" @click="showDrawer3 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer3" position="top" height="80vh">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>

    <vxe-button content="底部打开" @click="showDrawer4 = true"></vxe-button>
    <vxe-drawer v-model="showDrawer4" position="bottom" height="80vh">
      <template #default>
        <div>内容1</div>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showDrawer1: false,
      showDrawer2: false,
      showDrawer3: false,
      showDrawer4: false
    }
  }
})
</script>
```


### 22. 显示到挂载区域中

通过设置 `append-to`（3.16.18）和 `is-within-append-to`（3.17.29）来将弹窗挂载到指定区域显示。注意：当使用 `append-to` 时，必须要保证在该组件渲染之前存在该元素，父元素（挂载元素）需要有定位属性，如 `position: relative`。官方示例页的挂载区域元素如下：

```vue
<template>
  <div>
    <vxe-button status="primary" content="点击弹出" @click="showPopup = true"></vxe-button>
    <!--当使用 append-to 时，必须要保证在该组件渲染之前存在该元素-->
    <vxe-drawer
      v-model="showPopup"
      transfer
      is-within-append-to
      mask-closable
      append-to=".my-drawer-within-demo1-wrapper"
    >
      <template #default>
        <div>显示到挂载区域中</div>
      </template>
    </vxe-drawer>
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


```html
<div class="my-drawer-within-demo1-wrapper" style="height: 100%;height: 600px;position: relative;overflow: auto;background-color: var(--vxe-ui-status-info-tinge-color);"></div>
```

### 23. 挂载区域内完整功能操作

挂载到指定区域后可配合 `position`、`resize` 等实现完整功能操作：

```vue
<template>
  <div>
    <vxe-radio-group v-model="position">
      <vxe-radio-button checked-value="top" content="上"></vxe-radio-button>
      <vxe-radio-button checked-value="bottom" content="下"></vxe-radio-button>
      <vxe-radio-button checked-value="left" content="左"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="右"></vxe-radio-button>
    </vxe-radio-group>
    <div>
      <vxe-button status="primary" content="点击弹出" @click="showPopup = true"></vxe-button>
    </div>

    <vxe-drawer
      v-model="showPopup"
      transfer
      is-within-append-to
      mask-closable
      resize
      width="400"
      height="300"
      append-to=".my-drawer-within-demo2-wrapper"
      :position="position"
    >
      <template #default>
        <vxe-grid v-bind="gridOptions"></vxe-grid>
      </template>
    </vxe-drawer>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeGridProps } from 'vxe-table'
import type { VxeDrawerPropTypes } from 'vxe-pc-ui'

interface RowVO {
  id: number
  name: string
  role: string
  sex: string
  age: number
  address: string
}

export default Vue.extend({
  data () {
    const gridOptions: VxeGridProps<RowVO> = {
      showFooter: true,
      border: true,
      height: '100%',
      columns: [
        { field: 'seq', type: 'seq', width: 70 },
        { field: 'name', title: 'Name' },
        { field: 'sex', title: 'Sex' },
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
        { id: 10008, name: 'Test8', role: 'Test', sex: 'Women', age: 38, address: 'test abc' },
        { id: 10009, name: 'Test9', role: 'Develop', sex: 'Man', age: 52, address: 'test abc' },
        { id: 100010, name: 'Test10', role: 'Develop', sex: 'Women', age: 47, address: 'shenzhen' },
        { id: 100011, name: 'Test11', role: 'PM', sex: 'Man', age: 33, address: 'Shanghai' },
        { id: 100012, name: 'Test12', role: 'Test', sex: 'Women', age: 35, address: 'shenzhen' }
      ],
      footerData: [
        { seq: '合计', name: '777', sex: '333', age: '111' }
      ]
    }
    const position: VxeDrawerPropTypes.Position = 'right'

    return {
      showPopup: false,
      position,
      gridOptions
    }
  }
})
</script>
```

## API

### vxe-drawer Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| loading | boolean | false |  |  | 是否加载中 |
| border | boolean | true |  | 3.17.28 | 显示边框 |
| show-title-background | boolean | false |  | 3.17.28 | 显示标题背景 |
| title | string | 消息提示 |  |  | 抽屉的标题（支持开启国际化） |
| class-name | string |  |  |  | 给抽屉附加 className |
| use-html | boolean | false |  | 3.14.10 | 显示为 HTML 标签 |
| content | string |  |  |  | 显示的文本（支持开启国际化） |
| preload | boolean | false |  | 3.15.3 | 是否预加载 |
| show-cancel-button | boolean | 默认false（如果 type=confirm 则默认 true） |  |  | 是否显示取消按钮 |
| cancel-button-text | string | 取消 |  |  | 只对 type=confirm 有效，取消按钮的文本内容 |
| show-confirm-button | boolean | 默认false（如果 type=alert\|confirm 则默认 true） |  |  | 是否显示取消按钮 |
| confirm-button-text | string | 确定 |  |  | 只对 type=alert,confirm 有效，确定按钮的文本内容 |
| show-header | boolean | true |  |  | 是否显示头部 |
| show-footer | boolean | false |  |  | 是否显示底部 |
| lock-view | boolean | true |  |  | 是否锁住页面，不允许抽屉之外的任何操作 |
| lock-scroll | boolean | true |  |  | 是否锁住滚动条，不允许页面滚动 |
| mask | boolean | true |  |  | 是否显示遮罩层 |
| resize | { type, $event } |  |  | 4.3.19 | 是否允许抽屉边缘拖动调整抽屉大小 |
| mask-closable | boolean | false |  |  | 是否允许点击遮罩层关闭抽屉 |
| esc-closable | boolean | false |  |  | 是否允许按 Esc 键关闭抽屉 |
| confirm-closable | boolean | true |  | 3.1.1 | 点击确认按钮时自动关闭抽屉 |
| cancel-closable | boolean | true |  | 3.1.1 | 点击取消按钮时自动关闭抽屉 |
| show-close | Boolean | true |  |  | 是否显示关闭按钮 |
| width | number |  |  |  | 抽屉的宽度 |
| height | number |  |  |  | 抽屉的高度 |
| min-width | number | 40 |  | 3.17.29 | 抽屉最小宽度 |
| min-height | number | 40 |  | 3.17.29 | 抽屉最小高度 |
| position | any | right | top,bottom,left,right |  | 只对 type=modal 有效，抽屉的默认位置，可以设置为 center 居中显示 |
| z-index | number | 继承 setConfig.zIndex |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| show-title-overflow | boolean | true |  |  | 设置标题内容过长时显示为省略号 |
| transfer | boolean | 默认 false，继承 setConfig.modal.transfer |  |  | 是否将弹框容器插入于 body 内 |
| append-to | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |
| is-within-append-to | boolean | false |  | 3.17.29 | 是否在指定元素 append-to 的范围内显示 |
| destroy-on-close | boolean | false |  |  | 在抽屉关闭时销毁内容 |
| before-hide-method | ({ type }) => Error \| Promise<any> |  |  |  | 在抽屉隐藏之前执行，可以返回 Error 阻止关闭，支持异步 |
| use-scrollbar | boolean | false |  | 3.20.2 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeDrawerPropTypes.ScrollbarConfig |  |  | 3.20.2 | 滚动条配置项 |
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

### vxe-drawer Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 抽屉内容模板 |
| left |  | {} |  |  | 自定义左侧模板 |
| right |  | {} |  |  | 自定义右侧模板 |
| aside |  | {} |  |  | 抽屉侧边栏的模板 |
| header |  |  |  |  | 抽屉头部的模板（如果使用了，则 slots.title 无效） |
| title |  |  |  |  | 抽屉标题的模板 |
| corner |  |  |  |  | 抽屉右上角的模板 |
| footer |  | {} |  |  | 抽屉底部的模板 |
| leftfoot |  | {} |  |  | 抽屉底部左侧的模板 |
| rightfoot |  | {} |  |  | 抽屉底部右侧的模板 |

### vxe-drawer Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| show | { type } |  |  |  | 在抽屉显示时会触发该事件 |
| hide | { type } |  |  |  | 在抽屉隐藏时会触发该事件 |
| confirm | { type, $event } |  |  |  | 点击确定按钮时会触发该事件 |
| cancel | { type, $event } |  |  |  | 点击取消按钮时会触发该事件 |
| close | { type, $event } |  |  |  | 点击关闭按钮时会触发该事件 |
| resize | { type, $event } |  |  | 3.3.22 | 抽屉调整大小时会触发该事件 |

### vxe-drawer Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| open() |  |  |  |  | 手动打开抽屉 |
| close() |  |  |  |  | 手动关闭抽屉 |
| getBox() | Element |  |  |  | 获取当前抽屉元素 |

## 已知差异

- 官方示例使用 `padding` 属性控制内容区内边距（见 drawer/padding、drawer/iframe 示例，`:padding="false"` 去除内边距），API Props 表未列出该属性；库类型 `VxeDrawerPropTypes` 中存在 `padding?: VxeDrawerPropTypes.Padding`，以示例为准。
