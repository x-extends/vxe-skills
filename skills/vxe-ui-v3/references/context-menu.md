---
name: vxe-context-menu
description: 基于 vxe-pc-ui 3.x（Vue 2）右键菜单代码。当用户要求在鼠标右键点击时显示操作菜单时使用，支持坐标定位（x、y）、选项配置（options）、二级菜单（children）、前缀图标（prefixIcon）、禁用（disabled）、显示（visible）及 option-click 事件。不适用于侧边导航菜单栏（使用 vxe-menu）。
---

# vxe-context-menu 右键菜单

用于在鼠标右键点击时显示操作菜单。

命名约定与易混点：

- `v-model` 绑定显示状态（布尔），配合右键事件设置 `x`、`y` 坐标（取 `$event.clientX`、`$event.clientY`）后显示菜单。
- `options` 为二维数组配置菜单选项，`children` 二级菜单最大只支持二级。
- 选项字段：`code`（唯一编码）、`name`（名称）、`prefixIcon`（前缀图标简写，类名用 `vxe-icon-*` 前缀）、`prefixConfig.content`（显示快捷键等提示内容）、`suffixIcon`/`suffixConfig.content`（后缀图标与提示内容）、`disabled`（禁用）、`visible`（是否显示）、`className`（附加样式类）、`loading`（加载中）、`permissionCode`（权限码，3.21.26+）。
- 事件 `option-click` 参数为 `{ option }`；`show`、`hide`、`change` 也可监听。
- 嵌入表格或弹窗中可能被遮挡时，需设置 `transfer` 为 `true` 将容器插入 body 内。
- 实例方法 `open()`、`close()` 手动打开、关闭菜单；也可不放置组件，用全局方法 `VxeUI.contextMenu.open()`、`VxeUI.contextMenu.openByEvent()` 直接打开。
- 易混：侧边导航菜单栏使用 `vxe-menu`；普通下拉面板使用 `vxe-pulldown`。

## 最小示例

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions" @option-click="optionClickEvent"></vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增' },
          { code: '22', name: '删除' },
          { code: '33', name: '查看' }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了 ${option.code}`,
        status: 'success'
      })
    },
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法（右键显示与点击选项）

监听 `contextmenu` 事件，设置 `x`、`y` 坐标后通过 `v-model` 显示菜单，`option-click` 监听选项点击；`options` 支持多组菜单，`children` 配置二级菜单（官方示例）：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu
      v-model="showMenu"
      v-bind="menuOptions"
      @option-click="optionClickEvent">
    </vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增' },
          { code: '22', name: '删除' },
          {
            code: '33',
            name: '审批',
            children: [
              { code: '44', name: '通过' },
              { code: '55', name: '不通过' }
            ]
          },
          { code: '66', name: '查看' }
        ],
        [
          {
            code: '111',
            name: '更多操作',
            children: [
              { code: '113', name: '编辑' },
              { code: '114', name: '取消' }
            ]
          },
          { code: '110', name: '驳回' }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了 ${option.code}`,
        status: 'success'
      })
    },
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

### 2. 图标与快捷键提示

`prefixIcon` 设置前缀图标（简写），`prefixConfig.content` 显示快捷键等提示内容；`suffixConfig.content` 显示后缀提示内容：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions"></vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增', prefixIcon: 'vxe-icon-add' },
          { code: '22', name: '删除', prefixIcon: 'vxe-icon-delete' },
          {
            code: '33',
            name: '审批',
            prefixIcon: 'vxe-icon-empty',
            children: [
              { code: '44', name: '通过', prefixConfig: { content: 'Ctrl+R' } },
              { code: '55', name: '不通过', prefixConfig: { content: 'Ctrl+X' } }
            ]
          },
          { code: '66', name: '查看', prefixIcon: 'vxe-icon-link' }
        ],
        [
          {
            code: '111',
            name: '更多操作',
            children: [
              { code: '113', name: '编辑', prefixConfig: { content: 'Ctrl+V' } },
              { code: '114', name: '取消', prefixConfig: { content: 'Ctrl+C' } }
            ]
          },
          { code: '110', name: '驳回', prefixIcon: 'vxe-icon-add' }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu v-model="showMenu" v-bind="menuOptions"></vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增', suffixConfig: { content: 'Ctrl+R' } },
          { code: '22', name: '删除', suffixConfig: { content: 'Ctrl+V' } },
          {
            code: '33',
            name: '审批',
            children: [
              { code: '44', name: '通过', prefixIcon: 'vxe-icon-check' },
              { code: '55', name: '不通过', prefixIcon: 'vxe-icon-close' }
            ]
          },
          { code: '66', name: '查看', suffixConfig: { content: 'Ctrl+Y' } }
        ],
        [
          {
            code: '111',
            name: '更多操作',
            children: [
              { code: '113', name: '编辑', prefixIcon: 'vxe-icon-edit' },
              { code: '114', name: '取消', prefixIcon: 'vxe-icon-undo' }
            ]
          },
          { code: '110', name: '驳回', suffixConfig: { content: 'Ctrl+Z' } }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

### 3. 禁用与显示控制

选项 `disabled` 禁用该项（不可点击），`visible` 控制该项是否显示：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu
      v-model="showMenu"
      v-bind="menuOptions"
      @option-click="optionClickEvent">
    </vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增(Ctrl+V)', disabled: false },
          { code: '22', name: '删除(Ctrl+T)', prefixIcon: 'vxe-icon-delete', disabled: true },
          {
            code: '33',
            name: '审批',
            disabled: false,
            children: [
              { code: '44', name: '通过', prefixIcon: 'vxe-icon-check', disabled: false },
              { code: '55', name: '不通过', prefixIcon: 'vxe-icon-close', disabled: false }
            ]
          },
          { code: '66', name: '查看(Ctrl+X)', prefixIcon: 'vxe-icon-link', disabled: true }
        ],
        [
          {
            code: '111',
            name: '更多操作',
            disabled: false,
            children: [
              { code: '113', name: '编辑(Ctrl+Y)', disabled: true },
              { code: '114', name: '取消(Ctrl+B)', disabled: false }
            ]
          },
          { code: '110', name: '驳回(Ctrl+Z)', disabled: true }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了 ${option.code}`,
        status: 'success'
      })
    },
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu
      v-model="showMenu"
      v-bind="menuOptions"
      @option-click="optionClickEvent">
    </vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增(Ctrl+V)', visible: true },
          { code: '22', name: '删除(Ctrl+T)', prefixIcon: 'vxe-icon-delete', visible: false },
          {
            code: '33',
            name: '审批',
            visible: true,
            children: [
              { code: '44', name: '通过', prefixIcon: 'vxe-icon-check', visible: true },
              { code: '55', name: '不通过', prefixIcon: 'vxe-icon-close', visible: true }
            ]
          },
          { code: '66', name: '查看(Ctrl+X)', prefixIcon: 'vxe-icon-link', visible: false }
        ],
        [
          {
            code: '111',
            name: '更多操作',
            visible: true,
            children: [
              { code: '113', name: '编辑(Ctrl+Y)', visible: false },
              { code: '114', name: '取消(Ctrl+B)', visible: true }
            ]
          },
          { code: '110', name: '驳回(Ctrl+Z)', visible: false }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了 ${option.code}`,
        status: 'success'
      })
    },
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

### 4. 加载中状态

选项 `loading` 设置该项为加载中状态：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu
      v-model="showMenu"
      v-bind="menuOptions"
      @option-click="optionClickEvent">
    </vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增(Ctrl+V)', loading: false },
          { code: '22', name: '删除(Ctrl+T)', prefixIcon: 'vxe-icon-delete', loading: true },
          {
            code: '33',
            name: '审批',
            loading: false,
            children: [
              { code: '44', name: '通过', prefixIcon: 'vxe-icon-check', loading: false },
              { code: '55', name: '不通过', prefixIcon: 'vxe-icon-close', loading: false }
            ]
          },
          { code: '66', name: '查看(Ctrl+X)', prefixIcon: 'vxe-icon-link', loading: true }
        ],
        [
          {
            code: '111',
            name: '更多操作',
            loading: false,
            children: [
              { code: '113', name: '编辑(Ctrl+Y)', loading: true },
              { code: '114', name: '取消(Ctrl+B)', loading: false }
            ]
          },
          { code: '110', name: '驳回(Ctrl+Z)', loading: true }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了 ${option.code}`,
        status: 'success'
      })
    },
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

### 5. 权限码

选项 `permissionCode` 设置权限码（3.21.26+），配合权限控制使用：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu
      v-model="showMenu"
      v-bind="menuOptions"
      @option-click="optionClickEvent">
    </vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增', permissionCode: 'UserManagePage' },
          { code: '22', name: '删除（无权限操作）', permissionCode: 'DeleteUserBtn1' },
          {
            code: '33',
            name: '审批',
            children: [
              { code: '44', name: '通过（无权限显示）', permissionCode: 'CopyUserBtn1' },
              { code: '55', name: '不通过' }
            ]
          },
          { code: '66', name: '查看' }
        ],
        [
          {
            code: '111',
            name: '更多操作（无权限显示）',
            permissionCode: 'UserDownloadPage',
            children: [
              { code: '113', name: '编辑' },
              { code: '114', name: '取消' }
            ]
          },
          { code: '110', name: '驳回' }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了 ${option.code}`,
        status: 'success'
      })
    },
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>
```

### 6. 自定义样式

通过选项 `className` 附加自定义样式类：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent">右键显示</vxe-button>
    <vxe-context-menu
      v-model="showMenu"
      v-bind="menuOptions"
      @option-click="optionClickEvent">
    </vxe-context-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeContextMenuProps } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const showMenu = false
    const menuOptions: VxeContextMenuProps = {
      x: 0,
      y: 0,
      options: [
        [
          { code: '11', name: '新增(Ctrl+V)' },
          { code: '22', name: '删除(Ctrl+T)', prefixIcon: 'vxe-icon-delete', className: 'my-cm-style-red' },
          {
            code: '33',
            name: '审批',
            children: [
              { code: '44', name: '通过', prefixIcon: 'vxe-icon-check', className: 'my-cm-style-blue' },
              { code: '55', name: '不通过', prefixIcon: 'vxe-icon-close' }
            ]
          },
          { code: '66', name: '查看(Ctrl+X)', prefixIcon: 'vxe-icon-link' }
        ],
        [
          {
            code: '111',
            name: '更多操作',
            children: [
              { code: '113', name: '编辑(Ctrl+Y)' },
              { code: '114', name: '取消(Ctrl+B)' }
            ]
          },
          { code: '110', name: '驳回(Ctrl+Z)', className: 'my-cm-style-orange' }
        ]
      ]
    }

    return {
      showMenu,
      menuOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了 ${option.code}`,
        status: 'success'
      })
    },
    showMenuEvent ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      this.menuOptions.x = $event.clientX
      this.menuOptions.y = $event.clientY
      this.showMenu = true
    }
  }
})
</script>

<style lang="scss">
.my-cm-style-red {
  color: red;
}
.my-cm-style-blue {
  color: blue;
}
.my-cm-style-orange {
  color: orange;
}
</style>
```

### 7. 全局方法调用

不放置 `vxe-context-menu` 组件，通过 `VxeUI.contextMenu.open()` 传入坐标与配置直接打开菜单；`VxeUI.contextMenu.openByEvent()` 直接从鼠标事件打开：

```vue
<template>
  <div>
    <vxe-button @contextmenu="showMenuEvent1">open 显示</vxe-button>
    <vxe-button @contextmenu="showMenuEvent2">openByEvent 显示</vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {}
  },
  methods: {
    showMenuEvent1 ({ $event }) {
      $event.preventDefault()
      $event.stopPropagation()
      const x = $event.clientX
      const y = $event.clientY
      VxeUI.contextMenu.open({
        x,
        y,
        options: [
          [
            { code: '11', name: '新增' },
            { code: '22', name: '删除' },
            {
              code: '33',
              name: '审批',
              children: [
                { code: '44', name: '通过' },
                { code: '55', name: '不通过' }
              ]
            },
            { code: '66', name: '查看' }
          ],
          [
            {
              code: '111',
              name: '更多操作',
              children: [
                { code: '113', name: '编辑' },
                { code: '114', name: '取消' }
              ]
            },
            { code: '110', name: '驳回' }
          ]
        ],
        events: {
          optionClick ({ option }) {
            VxeUI.modal.message({
              content: `点击了 ${option.code}`,
              status: 'success'
            })
          }
        }
      })
    },
    showMenuEvent2 ({ $event }) {
      VxeUI.contextMenu.openByEvent($event, {
        options: [
          [
            { code: '11', name: '新增' },
            { code: '22', name: '删除' },
            {
              code: '33',
              name: '审批',
              children: [
                { code: '44', name: '通过' },
                { code: '55', name: '不通过' }
              ]
            },
            { code: '66', name: '查看' }
          ],
          [
            {
              code: '111',
              name: '更多操作',
              children: [
                { code: '113', name: '编辑' },
                { code: '114', name: '取消' }
              ]
            },
            { code: '110', name: '驳回' }
          ]
        ],
        events: {
          optionClick ({ option }) {
            VxeUI.modal.message({
              content: `点击了 ${option.code}`,
              status: 'success'
            })
          }
        }
      })
    }
  }
})
</script>
```

## API

### vxe-context-menu Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | boolean |  |  |  | v-model 绑定值 |
| x | number | 0 |  |  | X 坐标 |
| y | number | 0 |  |  | Y 坐标 |
| class-name | string |  |  |  | 附加 className |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| options | any[][] |  |  |  | 右键菜单选项配置 |
| options[].code | string |  |  |  | 唯一编码 |
| options[].name | string |  |  |  | 名称 |
| options[].permissionCode | string |  |  | 3.21.26 | 权限码 |
| options[].prefixConfig |  |  |  |  | 前缀配置项 |
| options[].prefixConfig.icon | string |  |  |  | 图标 |
| options[].prefixConfig.content | string |  |  |  | 显示内容 |
| options[].prefixConfig.className | string |  |  |  | 附加 className |
| options[].prefixIcon | string |  |  |  | 缀图标 prefixConfig.icon 的简写 |
| options[].suffixConfig |  |  |  |  | 后缀配置项 |
| options[].suffixConfig.icon | string |  |  |  | 图标 |
| options[].suffixConfig.content | string |  |  |  | 显示内容 |
| options[].suffixConfig.className | string |  |  |  | 附加 className |
| options[].suffixIcon | string |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| options[].className | string |  |  |  | 给选项附加 className |
| options[].loading | boolean | false |  |  | 是否加载中 |
| options[].visible | boolean | true |  |  | 是否显示 |
| options[].disabled | boolean | false |  |  | 是否禁用 |
| options[].children | array |  |  |  | 二级菜单,最大只支持二级 |
| options[].children[].code | string |  |  |  | 唯一编码 |
| options[].children[].name | string |  |  |  | 名称 |
| options[].children[].permissionCode | string |  |  | 3.21.26 | 权限码 |
| options[].children[].prefixConfig |  |  |  |  | 前缀配置项 |
| options[].children[].prefixConfig.icon | string |  |  |  | 图标 |
| options[].children[].prefixConfig.content | string |  |  |  | 显示内容 |
| options[].children[].prefixConfig.className | string |  |  |  | 附加 className |
| options[].children[].prefixIcon | string |  |  |  | 缀图标 prefixConfig.icon 的简写 |
| options[].children[].suffixConfig |  |  |  |  | 后缀配置项 |
| options[].children[].suffixConfig.icon | string |  |  |  | 图标 |
| options[].children[].suffixConfig.content | string |  |  |  | 显示内容 |
| options[].children[].suffixConfig.className | string |  |  |  | 附加 className |
| options[].children[].suffixIcon | string |  |  |  | 后缀图标 suffixConfig.icon 的简写 |
| options[].children[].className | string |  |  |  | 给选项附加 className |
| options[].children[].loading | boolean | false |  |  | 是否加载中 |
| options[].children[].visible | boolean | true |  |  | 是否显示 |
| options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| options[].children[].params | any |  |  |  | 自定义参数 |
| options[].children[].slots |  |  |  |  | 插槽模板 |
| options[].children[].slots.content |  | { option } |  |  | 自定义内容模板 |
| options[].params | any |  |  |  | 自定义参数 |
| options[].slots |  |  |  |  | 插槽模板 |
| options[].slots.content |  | { option } |  |  | 自定义内容模板 |
| position | fixed,absolute | fixed |  |  | 定位类型,支持设置 fixed 模式和置 absolute 模式 |
| z-index | number \| string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| destroy-on-close | boolean | false |  |  | 在右键菜单关闭时销毁内容 |
| transfer | boolean | false |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |

### vxe-context-menu Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| option-click |  | { option, $event } |  |  | 在点击菜单选项是会触发该事件 |
| show |  | { visible, $event } |  |  | 在右键菜单显示时会触发该事件 |
| hide |  | { visible, $event } |  |  | 在右键菜单隐藏时会触发该事件 |

### vxe-context-menu Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| open() | Promise |  |  |  | 手动打开右键菜单 |
| close() | Promise |  |  |  | 手动关闭右键菜单 |
