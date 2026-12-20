---
name: vxe-menu
description: 基于 vxe-pc-ui 3.x（Vue 2）菜单栏组件代码。当用户要求实现侧边导航菜单时使用，支持菜单配置（options）、选中值（v-model）、图标（icon）、手风琴模式（accordion）、展开控制（expand-all、expand-keys）、路由关联（routerLink）、外部链接（linkUrl）、权限码（permissionCode）、加载中（loading）及右键菜单（menu-config）。不适用于鼠标右键操作菜单（使用 vxe-context-menu）。
---

# vxe-menu 菜单栏

用于实现侧边导航菜单。

命名约定与易混点：

- `v-model` 绑定选中菜单项的 `name`，初始值设为已选中的 `name`。
- `options` 配置菜单项，字段为 `name`（唯一标识）、`title`（显示标题）、`icon`（图标，类名用 `vxe-icon-*` 前缀）、`children`（子菜单）、`expanded`（默认是否展开）；`option-props` 可自定义 `name`、`title`、`icon`、`children` 字段名。
- `accordion`（3.7.13）手风琴效果（单一展开模式）；`expand-all` 默认展开全部；`expand-keys`（3.16.11）默认展开指定菜单项（只会在初始化时触发一次）；实例方法 `setExpandByMenuKey`、`clearAllExpandMenu`（3.16.11）手动展开与关闭。
- `routerLink` 关联 vue-router 路由配置（如 `{ name: '...' }`），`linkUrl`、`linkTarget`（`_blank`、`_self`、`_parent`、`_top`，3.16.11）跳转外部链接。
- `permissionCode` 权限码，配合全局权限控制会根据权限自动隐藏。
- `loading` 设置加载中；`size` 尺寸大小；`use-scrollbar`、`scrollbar-config`（3.19.1）使用虚拟滚动条。
- `menu-config`（3.12.1）配置右键菜单，选项子项支持 `code`、`name`、`prefixIcon`、`suffixIcon`、`disabled`、`loading`、`visible`、`params`、`permissionCode`（3.21.26）、`slots`，`visibleMethod` 根据权限控制显示；配合 `menu-click`、`option-menu` 事件。
- 插槽：`#option`（3.4.0，菜单项模板）、`#option-icon`（3.9.4，图标模板）、`#option-title`（3.9.4，标题模板）；`options[].slots`（3.3.47）可为单个菜单项指定 `default`、`icon`、`title` 插槽名。
- 折叠功能必须配合 `vxe-layout-aside` 的 `collapsed` 使用；官方示例还使用了 `collapse-fixed`（鼠标移上去自动展开，API 表未列出）。
- 事件 `click` 参数为 `{ currentOption, ... }`。
- 易混：鼠标右键操作菜单使用 `vxe-context-menu`；下拉面板使用 `vxe-pulldown`。

## 最小示例

```vue
<template>
  <div style="width: 260px">
    <vxe-menu v-model="selectNav" :options="navList"></vxe-menu>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      { name: 'user', title: '个人中心' },
      { name: 'system', title: '系统设置' }
    ]

    return {
      selectNav: 'user',
      navList
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法（选项配置与点击事件）

通过 `options` 配置菜单项（支持 `children` 子菜单），`v-model` 绑定选中项，监听 `click` 事件：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent"></vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```


### 2. 菜单图标

菜单项 `icon` 设置图标，类名用 `vxe-icon-*` 前缀：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent"></vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页', icon: 'vxe-icon-home' },
      {
        name: 'user',
        title: '个人中心',
        icon: 'vxe-icon-user',
        children: [
          { name: 'changePassword', icon: 'vxe-icon-lock', title: '修改密码' }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        icon: 'vxe-icon-setting',
        children: [
          { name: 'menu', icon: 'vxe-icon-menu', title: '菜单配置' },
          { name: 'permission', icon: 'vxe-icon-user', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```


### 3. 手风琴效果

通过 `accordion` 设置单一展开模式：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" accordion @click="clickEvent"></vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```


### 4. 可折叠侧边栏

折叠功能必须配合 `vxe-layout-aside` 组件使用，通过其 `collapsed` 设置折叠状态，左侧栏会自动联动菜单样式；`collapse-fixed` 设置鼠标移上去自动展开：

```vue
<template>
  <div>
    <vxe-button status="primary" @click="collapseEvent">切换折叠</vxe-button>

    <vxe-layout-container>
      <vxe-layout-aside :collapsed="collapsed">
        <vxe-menu v-model="selectNav" :options="navList" accordion @click="clickEvent"></vxe-menu>
      </vxe-layout-aside>
      <vxe-layout-body>
        <div>内容内容内容内容</div>
      </vxe-layout-body>
    </vxe-layout-container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const selectNav = 'user'
    const collapsed = false
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页', icon: 'vxe-icon-home' },
      {
        name: 'user',
        title: '个人中心',
        icon: 'vxe-icon-github-fill',
        children: [
          { name: 'changePassword', title: '修改密码', icon: 'vxe-icon-goods' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        icon: 'vxe-icon-cloud-download',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            icon: 'vxe-icon-chart-pie',
            children: [
              { name: 'notebook', title: '笔记本', icon: 'vxe-icon-bell' },
              { name: 'keyboard', title: '键盘', icon: 'vxe-icon-heavy-rain' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            icon: 'vxe-icon-company',
            children: [
              { name: 'xiaomi', title: '小米', icon: 'vxe-icon-chart-bar-x' },
              { name: 'huawei', title: '华为', icon: 'vxe-icon-sunny' },
              { name: 'oppo', title: 'OPPO', icon: 'vxe-icon-custom-column' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            icon: 'vxe-icon-flag-fill',
            children: [
              { name: 'washingMachine', title: '洗衣机', icon: 'vxe-icon-microphone-fill' },
              { name: 'fridge', title: '冰箱', icon: 'vxe-icon-envelope-open-fill' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        icon: 'vxe-icon-rmb',
        children: [
          { name: 'menu', title: '菜单配置', icon: 'vxe-icon-setting' },
          { name: 'permission', title: '权限配置', icon: 'vxe-icon-question-circle' }
        ]
      }
    ]

    return {
      selectNav,
      collapsed,
      navList
    }
  },
  methods: {
    collapseEvent () {
      this.collapsed = !this.collapsed
    },
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-button status="primary" @click="collapseEvent">切换折叠</vxe-button>

    <vxe-layout-container>
      <vxe-layout-aside :collapsed="collapsed">
        <vxe-menu v-model="selectNav" :options="navList" accordion collapse-fixed @click="clickEvent"></vxe-menu>
      </vxe-layout-aside>
      <vxe-layout-body>
        <div>内容内容内容内容</div>
      </vxe-layout-body>
    </vxe-layout-container>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const selectNav = 'user'
    const collapsed = false
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页', icon: 'vxe-icon-home' },
      {
        name: 'user',
        title: '个人中心',
        icon: 'vxe-icon-github-fill',
        children: [
          { name: 'changePassword', title: '修改密码', icon: 'vxe-icon-goods' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        icon: 'vxe-icon-cloud-download',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            icon: 'vxe-icon-chart-pie',
            children: [
              { name: 'notebook', title: '笔记本', icon: 'vxe-icon-bell' },
              { name: 'keyboard', title: '键盘', icon: 'vxe-icon-heavy-rain' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            icon: 'vxe-icon-company',
            children: [
              { name: 'xiaomi', title: '小米', icon: 'vxe-icon-chart-bar-x' },
              { name: 'huawei', title: '华为', icon: 'vxe-icon-sunny' },
              { name: 'oppo', title: 'OPPO', icon: 'vxe-icon-custom-column' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            icon: 'vxe-icon-flag-fill',
            children: [
              { name: 'washingMachine', title: '洗衣机', icon: 'vxe-icon-microphone-fill' },
              { name: 'fridge', title: '冰箱', icon: 'vxe-icon-envelope-open-fill' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        icon: 'vxe-icon-rmb',
        children: [
          { name: 'menu', title: '菜单配置', icon: 'vxe-icon-setting' },
          { name: 'permission', title: '权限配置', icon: 'vxe-icon-question-circle' }
        ]
      }
    ]

    return {
      selectNav,
      collapsed,
      navList
    }
  },
  methods: {
    collapseEvent () {
      this.collapsed = !this.collapsed
    },
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```


### 5. 路由关联与外部链接

菜单项 `routerLink` 关联 vue-router 路由，或 `linkUrl`、`linkTarget` 跳转外部链接：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList"></vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '开发指南', icon: 'vxe-icon-home', routerLink: { name: 'StartUIInstall' } },
      {
        name: 'formGroup',
        title: '表单文档',
        icon: 'vxe-icon-menu',
        children: [
          { name: 'form', title: '表单', routerLink: { name: 'ComponentFormBasicsBase', query: {} } }
        ]
      },
      {
        name: 'tableGroup',
        title: '表格文档',
        icon: 'vxe-icon-table',
        children: [
          { name: 'table', title: '基础表格', routerLink: { name: 'ComponentTableBaseBasic' } },
          { name: 'grid', title: '配置式表格', routerLink: { name: 'ComponentGridBaseBasic' } }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList"></vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'xx1', title: '组件官网', icon: 'vxe-icon-home', linkUrl: 'https://vxeui.com', linkTarget: '_blank' },
      {
        name: 'xx2',
        title: '菜单1',
        icon: 'vxe-icon-menu',
        children: [
          { name: 'x21', title: '表格官网', linkUrl: 'https://vxetable.cn', linkTarget: '_blank' }
        ]
      },
      {
        name: 'xx3',
        title: '菜单2',
        icon: 'vxe-icon-table',
        children: [
          { name: 'x31', title: '函数库官网', linkUrl: 'https://util.vxeui.com' },
          { name: 'x32', title: '甘特图官网', linkUrl: 'https://gantt.vxeui.com', linkTarget: '_blank' }
        ]
      }
    ]

    return {
      selectNav: 'x21',
      navList
    }
  }
})
</script>
```


### 6. 权限码

菜单项 `permissionCode` 设置权限码，会根据权限自动隐藏（需配合全局权限控制）：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList"></vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '开发指南', permissionCode: 'xxx', routerLink: { name: 'StartUIInstall' } },
      {
        name: 'formGroup',
        title: '表单文档',
        permissionCode: 'xxx',
        children: [
          { name: 'form', title: '表单', permissionCode: 'xxx', routerLink: { name: 'ComponentFormBasicsBase' } }
        ]
      },
      {
        name: 'tableGroup',
        title: '表格文档',
        permissionCode: 'xxx',
        children: [
          { name: 'table', title: '基础表格', permissionCode: 'xxx', routerLink: { name: 'ComponentTableBaseBasic' } },
          { name: 'grid', title: '配置式表格', permissionCode: 'xxx', routerLink: { name: 'ComponentGridBaseBasic' } }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  }
})
</script>
```


### 7. 加载中

通过 `loading` 设置加载中，模拟异步加载菜单数据：

```vue
<template>
  <div>
    <div style="width: 260px;height: 200px;overflow: auto;">
      <vxe-menu v-model="selectNav" :loading="loading" :options="navList" @click="clickEvent"></vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = []

    return {
      loading: false,
      selectNav: 'user',
      navList
    }
  },
  methods: {
    loadList () {
      this.loading = true
      setTimeout(() => {
        this.loading = false
        this.navList = [
          { name: 'home', title: '首页' },
          {
            name: 'user',
            title: '个人中心',
            children: [
              { name: 'changePassword', title: '修改密码' }
            ]
          },
          {
            name: 'system',
            title: '系统设置',
            children: [
              { name: 'menu', title: '菜单配置' },
              { name: 'permission', title: '权限配置' }
            ]
          }
        ]
      }, 3000)
    },
    clickEvent ({ option }) {
      console.log(option.name)
    }
  },
  created () {
    this.loadList()
  }
})
</script>
```


### 8. 右键菜单配置

通过 `menu-config.options` 配置右键菜单选项，监听 `menu-click` 事件：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu
        v-model="selectNav"
        :options="navList"
        :menu-config="menuConfig"
        @menu-click="menuClickEvent">
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    const menuConfig: VxeMenuPropTypes.MenuConfig = {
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
    }

    const selectNav = 'user'

    return {
      selectNav,
      navList,
      menuConfig
    }
  },
  methods: {
    menuClickEvent ({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
})
</script>
```


### 9. 右键菜单图标、禁用与显示

通过 `menu-config.options` 子项的 `prefixIcon`、`suffixIcon` 配置前缀与后缀图标，`disabled` 配置是否禁用，`visible` 配置是否显示：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu
        v-model="selectNav"
        :options="navList"
        :menu-config="menuConfig"
        @menu-click="menuClickEvent">
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    const menuConfig: VxeMenuPropTypes.MenuConfig = {
      options: [
        [
          { code: '1', name: '新增' },
          { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill' },
          {
            code: '3',
            name: '审批',
            children: [
              { code: '4', name: '通过', prefixIcon: 'vxe-icon-check' },
              { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close' }
            ]
          },
          { code: '6', name: '查看', prefixIcon: 'vxe-icon-link' }
        ],
        [
          {
            code: '11',
            name: '更多操作',
            children: [
              { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback' },
              { code: '14', name: '取消' }
            ]
          },
          { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo' }
        ]
      ]
    }

    const selectNav = 'user'

    return {
      selectNav,
      navList,
      menuConfig
    }
  },
  methods: {
    menuClickEvent ({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu
        v-model="selectNav"
        :options="navList"
        :menu-config="menuConfig"
        @menu-click="menuClickEvent">
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    const menuConfig: VxeMenuPropTypes.MenuConfig = {
      options: [
        [
          { code: '1', name: '新增', disabled: false },
          { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', disabled: true },
          {
            code: '3',
            name: '审批',
            children: [
              { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', disabled: false },
              { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', disabled: false }
            ]
          },
          { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', disabled: false }
        ],
        [
          {
            code: '11',
            name: '更多操作',
            disabled: false,
            children: [
              { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', disabled: true },
              { code: '14', name: '取消', disabled: false }
            ]
          },
          { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', disabled: true }
        ]
      ]
    }

    const selectNav = 'user'

    return {
      selectNav,
      navList,
      menuConfig
    }
  },
  methods: {
    menuClickEvent ({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu
        v-model="selectNav"
        :options="navList"
        :menu-config="menuConfig"
        @menu-click="menuClickEvent">
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    const menuConfig: VxeMenuPropTypes.MenuConfig = {
      options: [
        [
          { code: '1', name: '新增', visible: true },
          { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', visible: false },
          {
            code: '3',
            name: '审批',
            visible: true,
            children: [
              { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', visible: true },
              { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', visible: true }
            ]
          },
          { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', visible: false }
        ],
        [
          {
            code: '11',
            name: '更多操作',
            visible: true,
            children: [
              { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', visible: false },
              { code: '14', name: '取消', visible: true }
            ]
          },
          { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', visible: true }
        ]
      ]
    }

    const selectNav = 'user'

    return {
      selectNav,
      navList,
      menuConfig
    }
  },
  methods: {
    menuClickEvent ({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
})
</script>
```


### 10. 右键菜单加载与权限控制

通过 `menu-config.options` 子项的 `loading` 配置加载中；`visibleMethod`、`visible`、`disabled` 组合控制菜单选项的操作权限，可以精确到每一个选项的显示隐藏与禁用控制：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu
        v-model="selectNav"
        :options="navList"
        :menu-config="menuConfig"
        @menu-click="menuClickEvent">
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    const menuConfig: VxeMenuPropTypes.MenuConfig = {
      options: [
        [
          { code: '1', name: '新增', loading: false, visible: true },
          { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', loading: false, visible: true },
          {
            code: '3',
            name: '审批',
            loading: false,
            visible: true,
            children: [
              { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', loading: false, visible: true },
              { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', loading: false, visible: true }
            ]
          },
          { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', loading: false, visible: true }
        ],
        [
          {
            code: '11',
            name: '更多操作',
            loading: false,
            visible: true,
            children: [
              { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', loading: false, visible: true },
              { code: '14', name: '取消' }
            ]
          },
          { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', loading: false, visible: true }
        ]
      ],
      visibleMethod ({ options }) {
        options.forEach(list => {
          list.forEach(item => {
            if (item.code === '1' || item.code === '3') {
              item.visible = true
              item.loading = true
            }
            if (item.code === '4' || item.code === '11') {
              item.visible = true
              item.loading = true
            }
          })
        })

        // 模拟后端异步
        setTimeout(() => {
          options.forEach(list => {
            list.forEach(item => {
              if (item.code === '1' || item.code === '3') {
                item.visible = false
                item.loading = false
              }
              if (item.code === '4' || item.code === '11') {
                item.visible = false
                item.loading = false
              }
            })
          })
        }, 300)
        return true
      }
    }

    const selectNav = 'user'

    return {
      selectNav,
      navList,
      menuConfig
    }
  },
  methods: {
    menuClickEvent ({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu
        v-model="selectNav"
        :options="navList"
        :menu-config="menuConfig"
        @menu-click="menuClickEvent">
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'group',
        title: '商品分类',
        children: [
          {
            name: 'computerOffice',
            title: '电脑办公',
            children: [
              { name: 'notebook', title: '笔记本' },
              { name: 'keyboard', title: '键盘' }
            ]
          },
          {
            name: 'mobile',
            title: '手机',
            children: [
              { name: 'xiaomi', title: '小米' },
              { name: 'huawei', title: '华为' },
              { name: 'oppo', title: 'OPPO' }
            ]
          },
          {
            name: 'homeAppliances',
            title: '家电',
            children: [
              { name: 'washingMachine', title: '洗衣机' },
              { name: 'fridge', title: '冰箱' }
            ]
          }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    const menuConfig: VxeMenuPropTypes.MenuConfig = {
      options: [
        [
          { code: '1', name: '新增', disabled: false, visible: true },
          { code: '2', name: '删除', prefixIcon: 'vxe-icon-delete-fill', disabled: false, visible: true },
          {
            code: '3',
            name: '审批',
            disabled: false,
            visible: true,
            children: [
              { code: '4', name: '通过', prefixIcon: 'vxe-icon-check', disabled: false, visible: true },
              { code: '5', name: '不通过', prefixIcon: 'vxe-icon-close', disabled: false, visible: true }
            ]
          },
          { code: '6', name: '查看', prefixIcon: 'vxe-icon-link', disabled: false, visible: true }
        ],
        [
          {
            code: '11',
            name: '更多操作',
            disabled: false,
            visible: true,
            children: [
              { code: '13', name: '编辑', prefixIcon: 'vxe-icon-feedback', disabled: false, visible: true },
              { code: '14', name: '取消' }
            ]
          },
          { code: '10', name: '驳回', prefixIcon: 'vxe-icon-undo', disabled: false, visible: true }
        ]
      ],
      visibleMethod ({ currentMenu, options }) {
        options.forEach(list => {
          list.forEach(item => {
            if (item.code === '1' || item.code === '3') {
              item.disabled = currentMenu.name === 'home'
            }
            if (item.code === '4' || item.code === '11') {
              item.visible = currentMenu.name === 'system'
            }
          })
        })
        return true
      }
    }

    const selectNav = 'user'

    return {
      selectNav,
      navList,
      menuConfig
    }
  },
  methods: {
    menuClickEvent ({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
})
</script>
```


### 11. 插槽模板

通过 `#option`、`#option-icon`、`#option-title` 插槽自定义菜单项、图标与标题模板；`options[].slots` 可为单个菜单项指定插槽名（如 `slots: { default: 'homeOption' }`、`slots: { icon: 'homeIcon' }`、`slots: { title: 'homeTitle' }`）：

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent">
        <template #option="{ option }">
          <span style="color: red;">无间距：{{ option.title }}</span>
        </template>
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent">
        <template #homeOption="{ option }">
          <span style="color: red">无间距：{{ option.title }}</span>
        </template>

        <template #changePasswordOption="{ option }">
          <span style="color: orange">无间距：{{ option.title }}</span>
        </template>
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页', slots: { default: 'homeOption' } },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码', slots: { default: 'changePasswordOption' } }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent">
        <template #option-title="{ option }">
          <span style="color: red">🔥{{ option.title }}🔥</span>
        </template>
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent">
        <template #homeTitle="{ option }">
          <span style="color: red">🔥{{ option.title }}</span>
        </template>

        <template #changePasswordTitle="{ option }">
          <span style="color: orange">{{ option.title }}🔥</span>
        </template>
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页', slots: { title: 'homeTitle' } },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码', slots: { title: 'changePasswordTitle' } }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent">
        <template #option-icon>
          <svg height="20px" width="20px" version="1.1" id="Layer_1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 512 512" xml:space="preserve" fill="#000000"><g id="SVGRepo_bgCarrier" stroke-width="0"></g><g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round"></g><g id="SVGRepo_iconCarrier"> <path style="fill:#90C8EC;" d="M190.01,503.916h-54.559c-11.287,0-20.438-9.15-20.438-20.438v-2.27 c0-11.288,9.151-20.438,20.438-20.438H376.55c11.287,0,20.438,9.15,20.438,20.438v2.27c0,11.288-9.151,20.438-20.438,20.438H216.96"></path> <path style="fill:#3A5D74;" d="M329.114,252.982h-20.966c-10.653,17.679-30.002,29.521-52.147,29.521s-41.495-11.842-52.147-29.521 h-23.926c-23.922,0-43.316,19.391-43.316,43.313V460.77h235.814V296.295C372.426,272.373,353.036,252.982,329.114,252.982z"></path> <path style="fill:#59C384;" d="M381.504,133.587C381.504,64.273,325.317,8.084,256,8.084c-69.312,0-125.504,56.188-125.504,125.503 c0,49.278,28.406,91.914,69.734,112.45c9.407,21.465,30.832,36.466,55.768,36.466c24.939,0,46.362-15.001,55.772-36.466 C353.097,225.501,381.504,182.865,381.504,133.587z"></path> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M272.438,263.101c-24.937,0-46.362-15.001-55.768-36.466 c-41.329-20.536-69.734-63.172-69.734-112.45c0-26.342,8.122-50.782,21.988-70.969c-23.688,22.828-38.426,54.877-38.426,90.371 c0,49.278,28.406,91.914,69.734,112.45c9.407,21.465,30.832,36.466,55.768,36.466c23.206,0,43.364-12.993,53.636-32.093 C299.35,258.365,286.449,263.101,272.438,263.101z"></path> </g> <g> <path style="fill:#3A5D74;" d="M335.354,111.576c-12.783-9.967-33.887-4.282-47.129,12.703 c-13.244,16.984-13.615,38.834-0.83,48.803c12.783,9.969,33.885,4.282,47.127-12.701 C347.769,143.397,348.139,121.546,335.354,111.576z"></path> <ellipse transform="matrix(-0.7886 0.6149 -0.6149 -0.7886 446.3766 131.2049)" style="fill:#3A5D74;" cx="200.635" cy="142.332" rx="29.351" ry="38.998"></ellipse> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M140.882,483.478v-2.27c0-11.288,9.151-20.438,20.438-20.438h-25.869 c-11.287,0-20.438,9.15-20.438,20.438v2.27c0,11.288,9.151,20.438,20.438,20.438h25.869 C150.034,503.916,140.882,494.766,140.882,483.478z"></path> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M203.882,253.03c-0.009-0.016-0.019-0.032-0.029-0.049h-23.926 c-23.922,0-43.316,19.391-43.316,43.313V460.77h25.869V296.295C162.48,273.016,180.849,254.033,203.882,253.03z"></path> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M313.266,173.082c-12.785-9.968-12.415-31.818,0.83-48.803c5.242-6.723,11.716-11.667,18.417-14.58 c-12.898-7.219-31.983-1.201-44.286,14.58c-13.244,16.984-13.615,38.834-0.83,48.803c7.724,6.024,18.483,6.324,28.712,1.878 C315.125,174.408,314.172,173.788,313.266,173.082z"></path> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M203.347,160.381c-13.242-16.984-13.615-38.835-0.831-48.805c0.907-0.707,1.859-1.326,2.845-1.877 c-10.229-4.445-20.988-4.146-28.714,1.877c-12.783,9.969-12.411,31.821,0.831,48.805c12.303,15.779,31.385,21.798,44.286,14.579 C215.063,172.047,208.59,167.103,203.347,160.381z"></path> </g> <g> <path style="fill:#231F20;" d="M282.425,179.455c5.553,4.332,12.455,6.623,19.956,6.623c0.002,0,0.003,0,0.003,0 c13.996,0,28.396-7.748,38.513-20.726c7.478-9.589,11.699-20.907,11.886-31.867c0.202-11.818-4.223-21.863-12.458-28.285 c-5.554-4.331-12.456-6.62-19.957-6.62c-14,0-28.4,7.749-38.517,20.727c-7.478,9.589-11.698,20.907-11.884,31.866 C269.766,162.992,274.191,173.037,282.425,179.455z M294.602,129.249c6.973-8.944,16.846-14.501,25.767-14.501 c3.92,0,7.29,1.078,10.014,3.202c4.134,3.223,6.348,8.641,6.235,15.259c-0.127,7.475-3.135,15.36-8.47,22.199 c-6.974,8.944-16.845,14.5-25.763,14.5h-0.002c-3.92,0-7.29-1.078-10.015-3.203c-4.133-3.222-6.347-8.641-6.233-15.258 C286.26,143.973,289.266,136.09,294.602,129.249z"></path> <path style="fill:#231F20;" d="M209.622,186.078c7.501,0,14.402-2.289,19.959-6.622c16.277-12.693,16.534-39.676,0.571-60.149 c-10.12-12.979-24.519-20.728-38.517-20.728c-7.501,0-14.402,2.289-19.959,6.621c-16.277,12.694-16.534,39.678-0.572,60.151 C181.222,178.329,195.621,186.078,209.622,186.078L209.622,186.078z M183.854,155.41c-10.304-13.215-11.328-30.369-2.237-37.458 c2.726-2.126,6.095-3.203,10.017-3.203c8.919,0,18.794,5.557,25.767,14.501c10.304,13.215,11.328,30.368,2.237,37.457 c-2.726,2.126-6.097,3.203-10.018,3.203C200.7,169.91,190.827,164.354,183.854,155.41z"></path> <path style="fill:#231F20;" d="M226.696,219.907c-1.963,4.011-0.303,8.852,3.707,10.815l22.044,10.788 c1.123,0.55,2.339,0.822,3.554,0.822c1.374,0,2.746-0.35,3.977-1.047l19.082-10.788c3.887-2.197,5.257-7.129,3.06-11.016 c-2.199-3.887-7.129-5.257-11.016-3.059l-15.376,8.691l-18.219-8.915C233.495,214.235,228.656,215.896,226.696,219.907z"></path> <path style="fill:#231F20;" d="M380.51,452.966V296.294c0-28.1-22.669-50.992-50.678-51.379c15.652-10.393,29.008-24,39.135-40.004 c13.491-21.319,20.621-45.984,20.621-71.326C389.588,59.927,329.661,0,256,0S122.413,59.927,122.413,133.587 c0,25.343,7.13,50.008,20.622,71.326c10.121,15.995,23.469,29.595,39.111,39.986h-2.22c-28.342,0-51.4,23.057-51.4,51.397V453.54 c-12.391,3.102-21.598,14.328-21.598,27.667v2.27c0,15.728,12.795,28.522,28.522,28.522h54.559c4.466,0,8.084-3.62,8.084-8.084 c0-4.465-3.618-8.084-8.084-8.084H135.45c-6.811,0-12.354-5.543-12.354-12.354v-2.27c0-6.811,5.543-12.354,12.354-12.354h1.16 h235.814h4.124c6.811,0,12.354,5.543,12.354,12.354v2.27c0,6.811-5.543,12.354-12.354,12.354H216.96 c-4.466,0-8.084,3.62-8.084,8.084c0,4.465,3.618,8.084,8.084,8.084h159.59c15.728,0,28.522-12.795,28.522-28.522v-2.27 C405.072,466.824,394.369,454.901,380.51,452.966z M138.581,133.587c0-64.745,52.675-117.418,117.419-117.418 S373.42,68.842,373.42,133.587c0,44.898-25,85.212-65.244,105.211c-1.698,0.844-3.045,2.257-3.806,3.994 c-0.876,1.998-1.872,3.918-2.967,5.764c-0.057,0.087-0.124,0.166-0.178,0.255c-2.333,3.871-5.095,7.356-8.195,10.43 c-0.203,0.199-0.403,0.401-0.609,0.597c-0.535,0.513-1.084,1.009-1.638,1.497c-6.531,5.718-14.418,9.781-22.978,11.745 c-0.146,0.033-0.29,0.068-0.435,0.1c-0.573,0.126-1.15,0.247-1.729,0.354c-0.719,0.132-1.443,0.25-2.171,0.352 c-0.372,0.053-0.746,0.1-1.121,0.146c-0.881,0.105-1.763,0.196-2.655,0.257c-0.198,0.014-0.398,0.022-0.596,0.033 c-1.026,0.059-2.058,0.099-3.096,0.099c-1.039,0-2.071-0.041-3.098-0.099c-0.197-0.012-0.396-0.019-0.593-0.032 c-0.891-0.061-1.776-0.152-2.658-0.257c-0.373-0.045-0.745-0.092-1.116-0.144c-0.733-0.102-1.461-0.222-2.186-0.355 c-0.573-0.107-1.144-0.225-1.713-0.35c-0.151-0.032-0.301-0.069-0.452-0.103c-8.556-1.966-16.439-6.028-22.967-11.744 c-0.553-0.487-1.101-0.981-1.635-1.494c-0.209-0.199-0.413-0.404-0.618-0.607c-3.097-3.073-5.858-6.556-8.19-10.424 c-0.049-0.081-0.11-0.153-0.161-0.232c-1.101-1.852-2.101-3.779-2.98-5.786c-0.761-1.736-2.108-3.151-3.806-3.996 C163.583,218.799,138.581,178.484,138.581,133.587z M323.108,452.686V332.463c0-4.465-3.618-8.084-8.084-8.084 s-8.084,3.62-8.084,8.084v120.223H205.063V332.463c0-4.465-3.618-8.084-8.084-8.084c-4.466,0-8.084,3.62-8.084,8.084v120.223h-44.2 V296.295c0-19.425,15.805-35.229,35.232-35.229h19.517c1.496,2.145,3.106,4.192,4.819,6.136c0.174,0.198,0.345,0.398,0.52,0.594 c0.132,0.146,0.264,0.288,0.397,0.432c11.794,12.953,27.992,20.885,45.717,22.167c0.101,0.008,0.202,0.016,0.303,0.023 c0.654,0.044,1.31,0.079,1.967,0.105c0.16,0.007,0.318,0.016,0.478,0.022c0.783,0.026,1.567,0.042,2.354,0.042 s1.572-0.016,2.354-0.042c0.16-0.005,0.318-0.015,0.476-0.022c0.659-0.026,1.315-0.061,1.969-0.106 c0.1-0.008,0.201-0.015,0.3-0.023c17.69-1.279,33.86-9.184,45.649-22.091c0.168-0.183,0.338-0.364,0.504-0.55 c0.119-0.133,0.234-0.267,0.351-0.401c1.764-1.99,3.419-4.087,4.954-6.288h16.554c19.425,0,35.228,15.803,35.228,35.229v156.391 h-41.23V452.686z"></path> </g> </g></svg>
        </template>
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页' },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码' }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <div style="width: 260px">
      <vxe-menu v-model="selectNav" :options="navList" @click="clickEvent">
        <template #homeIcon>
          <vxe-icon name="company" status="error"></vxe-icon>
        </template>

        <template #changePasswordIcon>
          <svg height="20px" width="20px" version="1.1" id="Layer_1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" viewBox="0 0 512 512" xml:space="preserve" fill="#000000"><g id="SVGRepo_bgCarrier" stroke-width="0"></g><g id="SVGRepo_tracerCarrier" stroke-linecap="round" stroke-linejoin="round"></g><g id="SVGRepo_iconCarrier"> <path style="fill:#90C8EC;" d="M190.01,503.916h-54.559c-11.287,0-20.438-9.15-20.438-20.438v-2.27 c0-11.288,9.151-20.438,20.438-20.438H376.55c11.287,0,20.438,9.15,20.438,20.438v2.27c0,11.288-9.151,20.438-20.438,20.438H216.96"></path> <path style="fill:#3A5D74;" d="M329.114,252.982h-20.966c-10.653,17.679-30.002,29.521-52.147,29.521s-41.495-11.842-52.147-29.521 h-23.926c-23.922,0-43.316,19.391-43.316,43.313V460.77h235.814V296.295C372.426,272.373,353.036,252.982,329.114,252.982z"></path> <path style="fill:#59C384;" d="M381.504,133.587C381.504,64.273,325.317,8.084,256,8.084c-69.312,0-125.504,56.188-125.504,125.503 c0,49.278,28.406,91.914,69.734,112.45c9.407,21.465,30.832,36.466,55.768,36.466c24.939,0,46.362-15.001,55.772-36.466 C353.097,225.501,381.504,182.865,381.504,133.587z"></path> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M272.438,263.101c-24.937,0-46.362-15.001-55.768-36.466 c-41.329-20.536-69.734-63.172-69.734-112.45c0-26.342,8.122-50.782,21.988-70.969c-23.688,22.828-38.426,54.877-38.426,90.371 c0,49.278,28.406,91.914,69.734,112.45c9.407,21.465,30.832,36.466,55.768,36.466c23.206,0,43.364-12.993,53.636-32.093 C299.35,258.365,286.449,263.101,272.438,263.101z"></path> </g> <g> <path style="fill:#3A5D74;" d="M335.354,111.576c-12.783-9.967-33.887-4.282-47.129,12.703 c-13.244,16.984-13.615,38.834-0.83,48.803c12.783,9.969,33.885,4.282,47.127-12.701 C347.769,143.397,348.139,121.546,335.354,111.576z"></path> <ellipse transform="matrix(-0.7886 0.6149 -0.6149 -0.7886 446.3766 131.2049)" style="fill:#3A5D74;" cx="200.635" cy="142.332" rx="29.351" ry="38.998"></ellipse> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M140.882,483.478v-2.27c0-11.288,9.151-20.438,20.438-20.438h-25.869 c-11.287,0-20.438,9.15-20.438,20.438v2.27c0,11.288,9.151,20.438,20.438,20.438h25.869 C150.034,503.916,140.882,494.766,140.882,483.478z"></path> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M203.882,253.03c-0.009-0.016-0.019-0.032-0.029-0.049h-23.926 c-23.922,0-43.316,19.391-43.316,43.313V460.77h25.869V296.295C162.48,273.016,180.849,254.033,203.882,253.03z"></path> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M313.266,173.082c-12.785-9.968-12.415-31.818,0.83-48.803c5.242-6.723,11.716-11.667,18.417-14.58 c-12.898-7.219-31.983-1.201-44.286,14.58c-13.244,16.984-13.615,38.834-0.83,48.803c7.724,6.024,18.483,6.324,28.712,1.878 C315.125,174.408,314.172,173.788,313.266,173.082z"></path> </g> <g style="opacity:0.2;"> <path style="fill:#231F20;" d="M203.347,160.381c-13.242-16.984-13.615-38.835-0.831-48.805c0.907-0.707,1.859-1.326,2.845-1.877 c-10.229-4.445-20.988-4.146-28.714,1.877c-12.783,9.969-12.411,31.821,0.831,48.805c12.303,15.779,31.385,21.798,44.286,14.579 C215.063,172.047,208.59,167.103,203.347,160.381z"></path> </g> <g> <path style="fill:#231F20;" d="M282.425,179.455c5.553,4.332,12.455,6.623,19.956,6.623c0.002,0,0.003,0,0.003,0 c13.996,0,28.396-7.748,38.513-20.726c7.478-9.589,11.699-20.907,11.886-31.867c0.202-11.818-4.223-21.863-12.458-28.285 c-5.554-4.331-12.456-6.62-19.957-6.62c-14,0-28.4,7.749-38.517,20.727c-7.478,9.589-11.698,20.907-11.884,31.866 C269.766,162.992,274.191,173.037,282.425,179.455z M294.602,129.249c6.973-8.944,16.846-14.501,25.767-14.501 c3.92,0,7.29,1.078,10.014,3.202c4.134,3.223,6.348,8.641,6.235,15.259c-0.127,7.475-3.135,15.36-8.47,22.199 c-6.974,8.944-16.845,14.5-25.763,14.5h-0.002c-3.92,0-7.29-1.078-10.015-3.203c-4.133-3.222-6.347-8.641-6.233-15.258 C286.26,143.973,289.266,136.09,294.602,129.249z"></path> <path style="fill:#231F20;" d="M209.622,186.078c7.501,0,14.402-2.289,19.959-6.622c16.277-12.693,16.534-39.676,0.571-60.149 c-10.12-12.979-24.519-20.728-38.517-20.728c-7.501,0-14.402,2.289-19.959,6.621c-16.277,12.694-16.534,39.678-0.572,60.151 C181.222,178.329,195.621,186.078,209.622,186.078L209.622,186.078z M183.854,155.41c-10.304-13.215-11.328-30.369-2.237-37.458 c2.726-2.126,6.095-3.203,10.017-3.203c8.919,0,18.794,5.557,25.767,14.501c10.304,13.215,11.328,30.368,2.237,37.457 c-2.726,2.126-6.097,3.203-10.018,3.203C200.7,169.91,190.827,164.354,183.854,155.41z"></path> <path style="fill:#231F20;" d="M226.696,219.907c-1.963,4.011-0.303,8.852,3.707,10.815l22.044,10.788 c1.123,0.55,2.339,0.822,3.554,0.822c1.374,0,2.746-0.35,3.977-1.047l19.082-10.788c3.887-2.197,5.257-7.129,3.06-11.016 c-2.199-3.887-7.129-5.257-11.016-3.059l-15.376,8.691l-18.219-8.915C233.495,214.235,228.656,215.896,226.696,219.907z"></path> <path style="fill:#231F20;" d="M380.51,452.966V296.294c0-28.1-22.669-50.992-50.678-51.379c15.652-10.393,29.008-24,39.135-40.004 c13.491-21.319,20.621-45.984,20.621-71.326C389.588,59.927,329.661,0,256,0S122.413,59.927,122.413,133.587 c0,25.343,7.13,50.008,20.622,71.326c10.121,15.995,23.469,29.595,39.111,39.986h-2.22c-28.342,0-51.4,23.057-51.4,51.397V453.54 c-12.391,3.102-21.598,14.328-21.598,27.667v2.27c0,15.728,12.795,28.522,28.522,28.522h54.559c4.466,0,8.084-3.62,8.084-8.084 c0-4.465-3.618-8.084-8.084-8.084H135.45c-6.811,0-12.354-5.543-12.354-12.354v-2.27c0-6.811,5.543-12.354,12.354-12.354h1.16 h235.814h4.124c6.811,0,12.354,5.543,12.354,12.354v2.27c0,6.811-5.543,12.354-12.354,12.354H216.96 c-4.466,0-8.084,3.62-8.084,8.084c0,4.465,3.618,8.084,8.084,8.084h159.59c15.728,0,28.522-12.795,28.522-28.522v-2.27 C405.072,466.824,394.369,454.901,380.51,452.966z M138.581,133.587c0-64.745,52.675-117.418,117.419-117.418 S373.42,68.842,373.42,133.587c0,44.898-25,85.212-65.244,105.211c-1.698,0.844-3.045,2.257-3.806,3.994 c-0.876,1.998-1.872,3.918-2.967,5.764c-0.057,0.087-0.124,0.166-0.178,0.255c-2.333,3.871-5.095,7.356-8.195,10.43 c-0.203,0.199-0.403,0.401-0.609,0.597c-0.535,0.513-1.084,1.009-1.638,1.497c-6.531,5.718-14.418,9.781-22.978,11.745 c-0.146,0.033-0.29,0.068-0.435,0.1c-0.573,0.126-1.15,0.247-1.729,0.354c-0.719,0.132-1.443,0.25-2.171,0.352 c-0.372,0.053-0.746,0.1-1.121,0.146c-0.881,0.105-1.763,0.196-2.655,0.257c-0.198,0.014-0.398,0.022-0.596,0.033 c-1.026,0.059-2.058,0.099-3.096,0.099c-1.039,0-2.071-0.041-3.098-0.099c-0.197-0.012-0.396-0.019-0.593-0.032 c-0.891-0.061-1.776-0.152-2.658-0.257c-0.373-0.045-0.745-0.092-1.116-0.144c-0.733-0.102-1.461-0.222-2.186-0.355 c-0.573-0.107-1.144-0.225-1.713-0.35c-0.151-0.032-0.301-0.069-0.452-0.103c-8.556-1.966-16.439-6.028-22.967-11.744 c-0.553-0.487-1.101-0.981-1.635-1.494c-0.209-0.199-0.413-0.404-0.618-0.607c-3.097-3.073-5.858-6.556-8.19-10.424 c-0.049-0.081-0.11-0.153-0.161-0.232c-1.101-1.852-2.101-3.779-2.98-5.786c-0.761-1.736-2.108-3.151-3.806-3.996 C163.583,218.799,138.581,178.484,138.581,133.587z M323.108,452.686V332.463c0-4.465-3.618-8.084-8.084-8.084 s-8.084,3.62-8.084,8.084v120.223H205.063V332.463c0-4.465-3.618-8.084-8.084-8.084c-4.466,0-8.084,3.62-8.084,8.084v120.223h-44.2 V296.295c0-19.425,15.805-35.229,35.232-35.229h19.517c1.496,2.145,3.106,4.192,4.819,6.136c0.174,0.198,0.345,0.398,0.52,0.594 c0.132,0.146,0.264,0.288,0.397,0.432c11.794,12.953,27.992,20.885,45.717,22.167c0.101,0.008,0.202,0.016,0.303,0.023 c0.654,0.044,1.31,0.079,1.967,0.105c0.16,0.007,0.318,0.016,0.478,0.022c0.783,0.026,1.567,0.042,2.354,0.042 s1.572-0.016,2.354-0.042c0.16-0.005,0.318-0.015,0.476-0.022c0.659-0.026,1.315-0.061,1.969-0.106 c0.1-0.008,0.201-0.015,0.3-0.023c17.69-1.279,33.86-9.184,45.649-22.091c0.168-0.183,0.338-0.364,0.504-0.55 c0.119-0.133,0.234-0.267,0.351-0.401c1.764-1.99,3.419-4.087,4.954-6.288h16.554c19.425,0,35.228,15.803,35.228,35.229v156.391 h-41.23V452.686z"></path> </g> </g></svg>
        </template>
      </vxe-menu>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeMenuPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const navList: VxeMenuPropTypes.Options = [
      { name: 'home', title: '首页', slots: { icon: 'homeIcon' } },
      {
        name: 'user',
        title: '个人中心',
        children: [
          { name: 'changePassword', title: '修改密码', slots: { icon: 'changePasswordIcon' } }
        ]
      },
      {
        name: 'system',
        title: '系统设置',
        children: [
          { name: 'menu', title: '菜单配置' },
          { name: 'permission', title: '权限配置' }
        ]
      }
    ]

    return {
      selectNav: 'user',
      navList
    }
  },
  methods: {
    clickEvent ({ option }) {
      console.log(option.name)
    }
  }
})
</script>
```

## API

### vxe-menu Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| expand-all | boolean | false |  |  | 默认展开全部 |
| expand-keys | string[] |  |  | 3.16.11 | 默认展开指定菜单项（只会在初始化时被触发一次） |
| accordion | boolean | false |  | 3.7.13 | 手风琴效果，单一展开模式 |
| options | any[] |  |  |  | 菜单配置 |
| options[].title | string |  |  |  | 菜单显示标题 |
| options[].name | string |  |  |  | 菜单唯一 Name |
| options[].icon | string |  |  |  | 菜单图标 |
| options[].linkUrl | string |  |  | 3.16.11 | 链接 |
| options[].linkTarget | string |  | _blank,_self,_parent,_top | 3.16.11 | 链接的打开方式 |
| options[].routerLink | any |  |  |  | 对应 vue-router 路由配置 |
| options[].expanded | boolean | false |  |  | 默认是否展开，如果存在子菜单 |
| options[].permissionCode | string |  |  |  | 权限码 |
| options[].slots |  |  |  | 3.3.47 | 自定义插槽模板 |
| options[].slots.icon |  | { option, collapsed } |  | 3.9.4 | 自定义菜单图标模板 |
| options[].slots.title |  | { option, collapsed } |  | 3.9.4 | 自定义菜单标题模板 |
| options[].slots.default |  | { option, collapsed } |  | 3.4.0 | 自定义菜单项模板 |
| option-props | VxeMenuPropTypes.OptionProps |  |  | 4.16.12 | 属性配置 |
| option-props.name | string | name |  |  | 自定义唯一标识字段名 |
| option-props.title | string | title |  |  | 自定义标题字段名 |
| option-props.icon | string | icon |  |  | 自定义图标字段名 |
| option-props.children | string | children |  |  | 自定义子菜单字段名 |
| loading | boolean | false |  |  | 加载中 |
| menu-config | VxeMenuPropTypes.MenuConfig |  |  | 3.12.1 | 右键菜单配置项 |
| menu-config.enabled | boolean | false |  |  | 是否启用 |
| menu-config.options |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 3.21.26 |  |
| menu-config.options.prefixConfig |  |  |  |  |  |
| menu-config.options.prefixConfig.icon | string |  |  |  |  |
| menu-config.options.prefixConfig.content | string |  |  |  |  |
| menu-config.options.prefixConfig.className | string |  |  |  |  |
| menu-config.options.prefixIcon | string |  |  |  |  |
| menu-config.options.suffixConfig |  |  |  |  |  |
| menu-config.options.suffixConfig.icon | string |  |  |  |  |
| menu-config.options.suffixConfig.content | string |  |  |  |  |
| menu-config.options.suffixConfig.className | string |  |  |  |  |
| menu-config.options.suffixIcon | string |  |  |  |  |
| menu-config.options.className | string |  |  |  |  |
| menu-config.options.loading | boolean | false |  |  |  |
| menu-config.options.visible | boolean | true |  |  |  |
| menu-config.options.disabled | boolean | false |  |  |  |
| menu-config.options.children | array |  |  |  |  |
| menu-config.options.children[].code | string |  |  |  |  |
| menu-config.options.children[].name | string |  |  |  |  |
| menu-config.options.children[].permissionCode | string |  |  | 3.21.26 |  |
| menu-config.options.children[].prefixConfig |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.icon | string |  |  |  |  |
| menu-config.options.children[].prefixConfig.content | string |  |  |  |  |
| menu-config.options.children[].prefixConfig.className | string |  |  |  |  |
| menu-config.options.children[].prefixIcon | string |  |  |  |  |
| menu-config.options.children[].suffixConfig |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.icon | string |  |  |  |  |
| menu-config.options.children[].suffixConfig.content | string |  |  |  |  |
| menu-config.options.children[].suffixConfig.className | string |  |  |  |  |
| menu-config.options.children[].suffixIcon | string |  |  |  |  |
| menu-config.options.children[].className | string |  |  |  |  |
| menu-config.options.children[].loading | boolean | false |  |  |  |
| menu-config.options.children[].visible | boolean | true |  |  |  |
| menu-config.options.children[].disabled | boolean | false |  |  |  |
| menu-config.options.children[].params | any |  |  |  |  |
| menu-config.options.children[].slots |  |  |  |  |  |
| menu-config.options.children[].slots.content |  | { option } |  |  |  |
| menu-config.options.params | any |  |  |  |  |
| menu-config.options.slots |  |  |  |  |  |
| menu-config.options.slots.content |  | { option } |  |  |  |
| menu-config.visibleMethod | ({ currentMenu, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |
| use-scrollbar | boolean | false |  | 3.19.1 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeMenuPropTypes.ScrollbarConfig |  |  | 3.19.1 | 滚动条配置项 |
| scrollbar-config.native | boolean | false |  |  |  |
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
| append-to | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |

### vxe-menu Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option |  | { option, collapsed } |  | 3.4.0 | 自定义菜单项模板 |
| option-icon |  | { option, collapsed } |  | 3.9.4 | 自定义菜单图标模板 |
| option-title |  | { option, collapsed } |  | 3.9.4 | 自定义菜单标题模板 |
| header |  | { collapsed } |  | 4.7.13 | 自定义头部模板 |
| footer |  | { collapsed } |  | 4.7.13 | 窗口底部的模板 |

### vxe-menu Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { currentOption, currentMenu, option, $event } |  |  | 在单击菜单时触发该事件 |
| option-menu |  | { currentOption, currentMenu, option, $event } |  | 3.12.1 | 只对 menu-config 配置时有效，菜单选项被鼠标右键时触发该事件 |
| menu-click |  | { currentOption, currentMenu, menu, $event } |  | 3.12.1 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

### vxe-menu Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| setExpandByMenuKey(menuKeys, expanded) | Promise<void> | menuKeys: string \| string[], expanded: boolean |  | 3.16.11 |  |
| clearAllExpandMenu() | Promise<void> |  |  | 3.16.11 | 手动设置菜单全部展开与关闭 |
