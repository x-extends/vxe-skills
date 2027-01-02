---
name: guide-admin-template
description: vxe-pc-ui 3.x 后台管理系统模板（vxe-admin-template v3，Vue 2）的项目架构与编码规则。覆盖 main.js 全局注册、三层布局（LoginLayout/UserLayout/RouteLayout）、PageView 页面外壳、Vue 2 keep-alive 页签缓存双模式、Vuex store 与后端 routeList 驱动的权限体系（permissionMethod / routePermissionCodeList / checkVisible / permission-code / 路由守卫 / userRoleLevel）、VxeUI.setConfig 全局默认参数、axios 拦截与接口约定、vxe-grid 标准 CRUD 页面模式、全局渲染器与格式化器、VxeUI 全局 API、五种 CRUD 交互范式与新增业务模块流程。当用户要求搭建或改造 vxe 后台管理框架、新增菜单/业务模块、配置页面布局、实现登录/菜单/页签/权限/路由守卫、编写列表增删改查页面，或询问 vxe-admin-template v3 的用法时使用。组件级 API 仍以 references/<组件>.md 的 API 表为准。
---

# vxe 后台管理系统模板（vxe-admin-template v3）

本指南描述一套基于 vxe-pc-ui 3.x + vxe-table 3.x（Vue 2.6 + Vuex 3 + vue-router 3 + vue-cli 5）的**后台管理系统模板约定**（来源项目 `vxe-admin-template` v3，配套后端 `vxe-admin-node`），供 AI 在已有该结构的项目中生成一致的代码；其他 vxe 3.x 项目可将其作为架构范式参考。

命名约定与易混点：

- **本指南只规定项目架构、调用范式与编码规则，不是 vxe 组件 API 白名单**。vxe 组件的 Props/Methods/Events/Slots 一律以 `references/<组件>.md` 的「API」表为准；本指南出现的代码中使用到的组件属性仍须能在对应 API 表（或该文件「已知差异」）中找到。
- 技术栈是 Vue 2：页面一律 `export default { name, data, computed, methods }` 的 Options API，**没有 `<script setup>`、Composition API、Pinia、TypeScript 类型标注**；状态是 Vuex（`mapGetters`/`mapActions`/`mapMutations`，非组件代码用 `store.getters.x` / `store.dispatch('x')`）；路由是 vue-router 3（`new VueRouter`、`RouterView`、`this.$router.push`）。
- 路由表是**静态**的（`router/config.js` 的 `routeConfigs`），菜单、页面与按钮权限全部由后端登录信息里的 `userInfo.routeList` 驱动，**不动态 addRoute**。因此「加页面」不等于「加路由就够了」，必须同步后端权限种子数据。
- 权限码有两套来源：菜单/页面用 `routeName`，按钮用 `code`；二者被拍平成一张码表 `routePermissionCodeList`。
- `utils/index.js` 的两个转换函数是菜单与路由对齐的钥匙：`routeToMenuName(route)` 返回 `String(route.name)`，`routeConfigToMenuName(item)` 返回 `item.routeName`；页签、面包屑、标题、当前菜单高亮都靠它把路由映射回后端菜单的 `name`。
- `permission-code`（模板 kebab-case）与 `permissionCode`（配置对象 camelCase）是同一个能力：模板属性写在标签上，配置项写在 `toolbarConfig.buttons` / `columns` / `formConfig.items` / `vxe-tabs` 的 `options` 里。
- `vxe-layout-container` 默认是**横向**（aside 与内容区左右排布），加 `vertical` 才是垂直（header/body/footer 上下排布）；主框架是「外层横向 container + 内层 vertical container」两级嵌套。
- `VxeUI` 是纯 JS 全局实例（不需注册），承载 `setConfig` / `modal` / `loading` / `permission` / `renderer` / `formats` / `color` / `setTheme` / `setLanguage`；`Vue.use(VxeUIBase)` 与 `Vue.use(VxeUITable)` 注册的是 `<vxe-*>` 标签。
- 环境变量前缀是 `VUE_APP_`（vue-cli），不是 v4 的 `VITE_APP_`；开发代理写在 `vue.config.js` 的 `devServer.proxy`，不是 vite。
- 模板代码风格：`@vue/standard` —— 2 空格缩进、单引号、无分号、无尾逗号、**方法名/关键字与参数括号间保留空格**（`data () {}`、`async removeRow (row) {}`、`function () {}`）；提交前跑 `npm run lint:es`，修复用 `npm run esfix`。

## 适用判定

先检查目标项目是否具备下列特征，再决定「强制遵循」还是「仅作范式参考」：

| 特征 | 典型文件 |
| --- | --- |
| 全局配置与渲染器注册 | `src/plugins/vxe/config.js`、`format.js`、`render.js` |
| 三层布局与页面外壳 | `src/views/layout/UserLayout.vue`、`RouteLayout.vue`、`LoginLayout.vue`、`PageView.vue` |
| 权限码表与菜单树 | `src/store/user.js` 的 `routePermissionCodeList` / `menuTreeList` / `routeTreeList` |
| 静态路由与守卫 | `src/router/config.js`、`src/router/index.js` |
| 统一请求实例 | `src/api/http.js` 导出 `requestAjax` |
| 配置式列表页 | `src/views/**/*List.vue` 使用 `<PageView>` + `<vxe-grid>` + `proxyConfig` |

命中则可**强制遵循**本指南的目录、命名与规则；未命中时只把「关键用法模式」当作可迁移的架构范式，不要凭空创建同名文件。

## 最小示例：新增一个业务模块

以下四段是新增模块必须同时落地的最小骨架（以 `demo` 模块为原型，业务名替换为 `xxx`）。

**1）`src/api/xxx.js`** —— 请求函数，URL 前缀 `/adminapi/api/pub/admin/...`：

```javascript
import { requestAjax } from './http'

export function getPubAdminXxxListPage (params) {
  return requestAjax({
    url: `/adminapi/api/pub/admin/xxx/list/page/${params.pageSize}/${params.currentPage}`,
    method: 'get',
    params
  })
}

export function postPubAdminXxxSaveInfo (data) {
  return requestAjax({
    url: '/adminapi/api/pub/admin/xxx/save/info',
    method: 'post',
    data
  })
}

export function deletePubAdminXxxDelete (data) {
  return requestAjax({
    url: '/adminapi/api/pub/admin/xxx/delete',
    method: 'delete',
    data
  })
}
```

**2）`src/views/xxx/XxxList.vue`** —— `<PageView>` 包 `<vxe-grid>`：

```vue
<template>
  <PageView>
    <vxe-grid ref="gridRef" v-bind="gridOptions">
      <template #action="{ row }">
        <vxe-button mode="text" status="error" icon="vxe-icon-delete" permission-code="xxxActionDelete" @click="removeRow(row)">删除</vxe-button>
      </template>
    </vxe-grid>
  </PageView>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
import { getPubAdminXxxListPage, deletePubAdminXxxDelete } from '@/api/xxx'

export default {
  name: 'XxxList',
  data () {
    const gridOptions = {
      id: 'XxxList',
      height: '100%',
      keepSource: true,
      formConfig: {
        items: [
          { field: 'name', title: '名称', span: 6, itemRender: { name: 'VxeInput' } },
          { span: 24, align: 'center', collapseNode: true, itemRender: { name: 'ListSearchBtn' } }
        ]
      },
      toolbarConfig: {
        buttons: [
          { name: '新增', code: 'ADD', status: 'primary', icon: 'vxe-icon-add', permissionCode: 'xxxActionInsert' }
        ]
      },
      pagerConfig: {},
      columns: [
        { type: 'seq', width: 70 },
        { field: 'name', title: '名称', minWidth: 200 },
        { field: 'action', title: '操作', fixed: 'right', width: 100, permissionCode: 'xxxActionDelete', slots: { default: 'action' } }
      ],
      proxyConfig: {
        form: true,
        sort: true,
        ajax: {
          query ({ page, form, sorts }) {
            const params = {
              ...page,
              ...form,
              orderBy: sorts.map(item => `${item.field}|${item.order}`).join(',')
            }
            return getPubAdminXxxListPage(params)
          }
        }
      }
    }

    return {
      gridOptions
    }
  },
  methods: {
    async removeRow (row) {
      const $grid = this.$refs.gridRef
      const type = await VxeUI.modal.confirm({
        content: `请确认是否删除 “${row.name}”？`
      })
      if (type === 'confirm') {
        deletePubAdminXxxDelete({ _id: row._id }).then(() => {
          if ($grid) {
            $grid.commitProxy('query')
          }
          VxeUI.modal.message({
            content: '删除成功',
            status: 'success'
          })
        })
      }
    }
  }
}
</script>
```

**3）`src/router/config.js`** —— 在 `UserLayout` 的 children 下注册，`name` 必须唯一且等于后端 `routeName`：

```javascript
{
  path: 'xxx',
  component: RouteLayout,
  children: [
    {
      path: 'xxxList',
      name: 'XxxList',
      component: () => import('../views/xxx/XxxList.vue'),
      meta: {
        title: 'XXX 管理'
      }
    }
  ]
}
```

**4）后端权限种子** —— 同步 `vxe-admin-node/src/api/reset.ts` 的 `admin_route` 集合，插入 `type: 'menu'` 的页面节点（`routeName: 'XxxList'`）与 `type: 'action'` 的按钮节点（`code: 'xxxActionInsert'` 等）。前端不写死权限码清单。

## 关键用法模式

### 1. 启动与全局注册（main.js）

```javascript
import Vue from 'vue'
import App from './App.vue'
import router from './router'
import i18n from './i18n'
import store from './store'

import VxeUIBase from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
import 'vxe-table/lib/style.css'

import './style/style.scss'
import './plugins'

import PageView from './views/layout/PageView.vue'

Vue.component('PageView', PageView)

Vue.use(VxeUIBase)
Vue.use(VxeUITable)

Vue.config.productionTip = false

new Vue({
  router,
  i18n,
  store,
  render: h => h(App)
}).$mount('#app')
```

要点：

- **`PageView` 是唯一全局注册的自定义组件**；`ECharts.vue`、`SystemSetting.vue` 等业务组件一律在需要的页面里局部 `import` 并写入 `components`。
- 所有 `<vxe-*>` 标签来自两个 `Vue.use`；`VxeUI` 全局 API 通过 `import { VxeUI } from 'vxe-pc-ui'` 直接使用。
- `import './plugins'` 依次执行 `plugins/index.js` → `plugins/vxe`（`config`/`format`/`render` + `VxeUI.use` 三个官方插件）与 `plugins/nprogress.js`。**注册类文件必须在 `new Vue` 之前被引入才生效**。
- 根实例用 Vue 2 写法 `new Vue({ router, i18n, store, render: h => h(App) }).$mount('#app')`，不能用 `createApp`。

官方插件（`plugins/vxe/index.js`）：

```javascript
import VxeUI from 'vxe-pc-ui'

import VxeUIPluginMenu from '@vxe-ui/plugin-menu'
import VxeUIPluginExportXLSX from '@vxe-ui/plugin-export-xlsx'
import VxeUIPluginRenderWangEditor from '@vxe-ui/plugin-render-wangeditor'
import '@vxe-ui/plugin-render-wangeditor/dist/style.css'

import './config'
// 格式化
import './format'
// 渲染器
import './render'

VxeUI.use(VxeUIPluginMenu)
VxeUI.use(VxeUIPluginExportXLSX)
VxeUI.use(VxeUIPluginRenderWangEditor)
```

### 2. 目录结构与职责

```
src/
  api/            # 后端接口封装，与后端 src/api/admin 一一对应；http.js 是唯一 axios 实例
  components/     # 局部使用的通用组件（ECharts.vue、SystemSetting.vue），非全局注册
  i18n/           # VueI18n 实例 + VxeUI.setI18n('en-US', enUS)
  plugins/vxe/    # config.js 全局参数、format.js 格式化器、table/ 与 form/ 渲染器、render.js 汇总
  router/         # config.js 静态路由表 routeConfigs、index.js 全局守卫
  store/          # Vuex modules：app.js 外观/页签缓存/标题、user.js 登录态/菜单树/权限码/页签/角色切换
  utils/index.js  # routeToMenuName / routeConfigToMenuName
  views/layout/   # UserLayout、LoginLayout、RouteLayout、PageView、Aside/Header/Top/Footer
  views/demoOne~demoFive/  # 五种 CRUD 交互范式
  views/systemManage/      # 用户/角色/权限/路由/字典/日志管理
```

构建与配置：`vue.config.js`（`publicPath` 取 `VUE_APP_BASE_PATH`、`assetsDir: 'static'`、`devServer.port` 取 `VUE_APP_SERVER_PORT`、`/adminapi` 代理到 `VUE_APP_ADMIN_DEV_API_URL` 并 `pathRewrite: { '^/adminapi': '' }`、`externals: { echarts: 'echarts' }` 走 CDN）；`.env` 定义 `VUE_APP_SERVER_PORT`（10083）、`VUE_APP_BASE_PATH`、`VUE_APP_CDN_URL`、`VUE_APP_ADMIN_API_URL`；`.env.development.local` 定义 `VUE_APP_ADMIN_DEV_API_URL`（开发代理目标，不提交）。新增变量必须带 `VUE_APP_` 前缀才能在客户端读到。

### 3. 三层布局

| 布局 | 用途 |
| --- | --- |
| `LoginLayout` | 登录/注册页，`vxe-layout-container vertical`；`layoutMode`（left/center/right）三套模板 + `bgOptions` 5 套背景，经 `:style="bgStyle"` 应用；内含 `<RouterView />` |
| `UserLayout` | 主框架，见下方结构 |
| `RouteLayout` | keep-alive 包裹的纯 `<router-view />` 空壳，用于 `demoXxx`/`systemManage` 分组多一层 URL；`name: 'RouteLayout'` 供 keep-alive 的 `include` 识别 |

`UserLayout.vue` 的骨架（`vxe-layout-container` 两级嵌套，数据来自 `mapGetters`）：

```vue
<template>
  <vxe-layout-container :size="componentsSize">
    <vxe-layout-aside class="page-aside" :width="240" :collapsed="collapseAside">
      <AsideView />
    </vxe-layout-aside>
    <vxe-layout-container vertical>
      <vxe-layout-header>
        <HeaderView />
        <TopView />
      </vxe-layout-header>
      <vxe-layout-body class="page-body" show-backtop>
        <!--方式一：页签缓存功能开启-->
        <keep-alive v-if="isTabsCache" :include="tabRouteNameList">
          <router-view />
        </keep-alive>
        <!--方式二：页签缓存功能关闭-->
        <router-view v-else />
      </vxe-layout-body>
      <vxe-layout-footer>
        <FooterView />
      </vxe-layout-footer>
    </vxe-layout-container>
  </vxe-layout-container>
</template>

<script>
import { mapGetters } from 'vuex'
import HeaderView from './HeaderView.vue'
import AsideView from './AsideView.vue'
import TopView from './TopView.vue'
import FooterView from './FooterView.vue'

export default {
  components: {
    HeaderView,
    AsideView,
    TopView,
    FooterView
  },
  computed: {
    ...mapGetters([
      'isTabsCache',
      'collapseAside',
      'componentsSize',
      'tabRouteNameList'
    ])
  }
}
</script>
```

配套视图职责：

- `AsideView`：`vxe-scrollbar`（`y-config` 自动隐藏、`x-config: { visible: false }`）+ `vxe-menu v-model="currRouteName" :options="menuTreeList" collapse-fixed`；`watch` 监听 `$route` 与 `menuTreeList`、`beforeRouteUpdate` 里 `setTimeout` 调 `updateSelectMenu()`，用 `XEUtils.eachTree` 找 `item.routerLink.name === this.$route.name` 的节点并赋 `routeToMenuName(this.$route)`。
- `HeaderView`：折叠按钮（`toggleCollapseAside()`）、`SystemSetting`（局部注册 + `ref`）、`vxe-radio-group` 主题切换（`currTheme` 计算属性 get/set → `setTheme` 变更）、`vxe-pulldown` 语言下拉（`langOptionClickEvent` → `setLanguage(option.value)`）、`vxe-pulldown` 角色下拉（`roleOptionClickEvent` → `changeUserRole(option.value)` 后跳 `defaultHomeMenu.routerLink`，无菜单跳 `PageError403`）、用户下拉退出登录（`logoutServer()` → `this.$router.push({ name: 'LoginView' })`）。
- `TopView`：`vxe-tabs v-model="selectTab" type="round-card" :options="tabList" :show-body="false" :show-close="tabList.length > 1"`，`tabList` 由 `userTabs` 映射（`title` 取 `menuNameMaps[item.name].title`，`routeLink: { name: item.routeName, query, params }`，`permissionCode: item.routeName`）；`#tab-suffix` 内 `vxe-pulldown` 提供关闭其他/左/右与重新加载；`vxe-breadcrumb :options="navList"` 由 `XEUtils.findTree(menuAllTreeList, item => item.name === routeName, { children: 'children' })` 取 `nodes`。
- `FooterView`：版权行，年份用 `XEUtils.toDateString(new Date(), 'yyyy')`。

布局组件的属性/事件/插槽以 `references/layout.md` 的 API 表为准；菜单以 `references/menu.md`、页签以 `references/tabs.md` 为准。

### 4. PageView 与「只刷新当前页」

`PageView` 是页面外壳：根元素 `:key="currViewKey"` + `<slot>` + `<vxe-loading :modelValue="loading" :text="loadingText">`，props 为 `loading`、`loadingText`、`padding`（默认 true）、`background`（默认 true），带 `is-pg`/`is-bg` 类，样式固定 `height: 100%; min-width: 800px; overflow: auto; border-radius: 6px`。

它与 Vuex 的 `app/pageKey` 配合实现局部刷新：

```javascript
data () {
  const isActived = true
  const currViewKey = 0
  return {
    isActived,
    currViewKey
  }
},
computed: {
  ...mapGetters([
    'pageKey'
  ])
},
watch: {
  /**
   * 只刷新当前显示的路由页面，不刷新其他被缓存挂起的页面
   */
  pageKey () {
    if (this.isActived) {
      this.currViewKey++
    }
  }
},
activated () {
  this.isActived = true
},
deactivated () {
  this.isActived = false
}
```

模板根元素 `:key="currViewKey"`，因此只有当前激活页重新挂载，被 keep-alive 挂起的页面不受影响。触发链路：`TopView` 刷新按钮 → `reloadPage()` action（`commit('setPageKey', pageKey + 1)` 且 `dispatch('updateUserInfo')`）→ `PageView` watch。

### 5. keep-alive 双模式与页签

`UserLayout` 与 `RouteLayout` 都按 `isTabsCache` 切换（`SystemSetting` 里的 `vxe-switch` → `setTabsCache` mutation）：

- 开启：`<keep-alive :include="tabRouteNameList"><router-view /></keep-alive>`（Vue 2 写法：`keep-alive` 直接包 `router-view`，不用 v-slot 作用域插槽）
- 关闭：`<router-view />`

`tabRouteNameList` getter 返回 `['RouteLayout', ...userTabs.map(item => item.name)]`，即**只缓存打开过页签的页面**。页签状态由 Vuex `store/user.js` 维护：`updateUserTabs`（按 `name` 去重 push + `setActiveUserTab`）、`removeUserTab`（关闭时选相邻页签并返回 `nextItem`，由 `TopView` 跳转）、`clearUserTab('closeOther'|'closeLeft'|'closeRight')`、`clearUserTabs`。路由 `afterEach` 在 `store.getters.loginStatus` 为真时 `dispatch('updateUserTabs', { path: to.fullPath, routeName: to.name, name: routeToMenuName(to), query: to.query, params: to.params })`，并 `dispatch('updatePageTitle', to)` 更新 `document.title`。

### 6. 权限体系（核心）

完整链路：`GET /login/info` → `userInfo.routeList` → getter `routePermissionCodeList` → `VxeUI.setConfig({ permissionMethod })`（`config.js` 直接 `import store from '@/store'` 后 `store.getters.routePermissionCodeList`）→ `VxeUI.permission.checkVisible` → 路由守卫 / 组件属性 / 逻辑判断。

#### 6.1 码表来源（store/user.js）

```javascript
routePermissionCodeList (state) {
  const { userInfo } = state
  const codeList = []
  if (userInfo && userInfo.routeList) {
    userInfo.routeList.forEach((item) => {
      codeList.push(item.routeName || item.code)
    })
  }
  return codeList
}
```

`routeTreeList` getter 把后端 `routeList` 映射成 `{ title: item.name, code, name: routeConfigToMenuName(item), parentCode, routeName, icon, type, menuType: 'route', routerLink: routeName ? { name: routeName } : null }`，再用 `XEUtils.toArrayTree(routeList, { key: 'code', parentKey: 'parentCode', children: 'childList' })` 转树；`menuTreeList` 用 `XEUtils.searchTree(routeTreeList, item => item.type === 'menu', { isEvery: true, children: 'childList', mapChildren: 'children' })` 过滤；`menuAllTreeList` 不过滤；`menuNameMaps` 用 `eachTree` 生成 `name → item` 映射；`defaultHomeMenu` 取第一个带 `routerLink` 的菜单。

#### 6.2 全局校验方法（plugins/vxe/config.js）

```javascript
import { VxeUI } from 'vxe-pc-ui'
import store from '@/store'

VxeUI.setConfig({
  permissionMethod ({ code }) {
    if (code) {
      const visible = store.getters.routePermissionCodeList.includes(code)
      return {
        // 是否可视
        visible,
        // 是否禁用
        disabled: false
      }
    }
    return {
      visible: true,
      disabled: false
    }
  }
})
```

#### 6.3 `checkVisible` 与 `|` 或语义

`VxeUI.permission.checkVisible(code)` 内部把 `permissionCode` 按 `|` 拆分后**逐个**调用 `permissionMethod`，任一 `visible` 为真即整体可视（`checkDisable` 则是任一禁用即禁用）。因此 `'xxxActionInsert|xxxActionUpdate'` 表示「有任一权限即可见」，`permissionMethod` 收到的是拆分后的单个 code。完整 API 见 `references/guide-permission.md`。

#### 6.4 页面级权限（router/index.js）

```javascript
const publicRouteList = [
  'PageError404',
  'PageError403',
  'LoginView',
  'RegisterView'
]

router.beforeEach((to, from, next) => {
  NProgress.start()

  // 如果为白名单
  if (publicRouteList.includes(String(to.name))) {
    next()
    return
  }
  // 判断是否登录状态
  if (store.getters.loginStatus) {
    handleRoutePermission(to, from, next)
    return
  }
  store.dispatch('initServer').then(() => {
    handleRoutePermission(to, from, next)
  }).catch(() => {
    next({
      name: 'LoginView'
    })
  })
})
```

`handleRoutePermission`：`to.path === '/'` 时重定向到 `store.getters.defaultHomeMenu.routerLink`（无菜单则 `PageError403`）；否则 `VxeUI.permission.checkVisible(to.name)`，失败跳 `PageError403`。`loginStatus` getter = `!!(state.token && state.userInfo)`；`initServer` action 有 token 才 `dispatch('updateUserInfo')`（拉 `/login/info`），否则 `Promise.reject(false)`。路由表另在顶层配置 `/` → `{ name: 'HomeList' }` 的静态 redirect 与 `/:pathMatch(.*)*` → `PageError404`；`router.push`/`replace` 被包一层 `.catch(err => err)` 吞掉重复导航报错。

#### 6.5 按钮级权限（组件属性）

```vue
<vxe-link status="primary" icon="vxe-icon-association-form" :router-link="{ name: 'DemoOneDetails', query: { id: row._id } }" permission-code="DemoOneDetails">详情</vxe-link>
<vxe-button mode="text" status="error" icon="vxe-icon-delete" @click="removeRow(row)" permission-code="demoOneActionDelete">删除</vxe-button>
```

配置对象里用 camelCase：`toolbarConfig.buttons[].permissionCode`、`columns[].permissionCode`、`formConfig.items[].permissionCode`、`vxe-tabs` 的 `options[].permissionCode`。支持权限码的组件由 vxe 内部 `usePermission` 自动调用 `handleCheckInfo`，**不要自己写 `v-if` 去重复判断模板属性**。

#### 6.6 逻辑判断与 editConfig

配置值（非组件 prop）或需要分支渲染时用 JS 校验：

```javascript
editConfig: {
  mode: 'row',
  showStatus: true,
  enabled: VxeUI.permission.checkVisible('demoOneActionInsert|demoOneActionUpdate')
}
```

```vue
<vxe-button v-if="VxeUI.permission.checkVisible('demoThreeActionUpdate')" mode="text" status="primary" @click="openRow(row)">{{ row.name }}</vxe-button>
<vxe-upload :readonly="userRoleLevel >= row.roleLevel || VxeUI.permission.checkVisible('userManageActionInsert|userManageActionUpdate')" mode="image" />
```

（Vue 2 模板里用 `VxeUI` 需在 `data () { return { VxeUI, gridOptions } }` 中暴露，模板才能访问；`demoTwo`/`demoThree`/`demoFour`/`demoFive` 都按此写法。）

#### 6.7 数据级越权校验

`userStore` 的 `userRoleLevel` getter（数值越小权限越高，默认 900）独立于权限码，用于「不能操作比自己更高级的角色/用户」：

```vue
<vxe-button v-if="userRoleLevel < row.level" mode="text" status="error" icon="vxe-icon-delete" permission-code="roleManageActionDelete" />
<vxe-button v-if="userRoleLevel < row.roleLevel" mode="text" status="error" icon="vxe-icon-delete" permission-code="userManageActionDelete" />
```

`UserManageList` 还在逻辑方法里判断 `if (this.userRoleLevel >= row.roleLevel) { ... }` 防御越权；`RoleManageList` 用 `const minLevel = this.userRoleLevel + 1` 限制可选级别，并在配置对象里用 `editConfig.beforeEditMethod: ({ row }) => this.userRoleLevel < row.level`、`checkboxConfig.checkMethod: ({ row }) => this.userRoleLevel < row.level` 做行级拦截（配合 `@edit-disabled` 事件）。

#### 6.8 切换角色

`changeUserRole` action（`{ dispatch, state }`）：按 `roleCode` 在 `state.userInfo.roleList` 找 `item` → `VxeUI.loading.open({ text: '正在切换角色' })` → `await postPubAdminUserCurrentChangeRole({ roleCode: item.value })` → `dispatch('clearUserTabs')` → `await dispatch('updateUserInfo')`（刷新码表）→ `VxeUI.loading.close()` → 成功提示；`HeaderView` 的 `roleOptionClickEvent` 随后跳 `defaultHomeMenu.routerLink`（无菜单跳 403）。切换角色后**必须**清页签，否则旧角色页签仍挂在缓存里。

### 7. 全局默认参数（plugins/vxe/config.js）

`VxeUI.setConfig` 一次配好项目级默认值，页面不必重复写：

| 配置 | 模板值 |
| --- | --- |
| `version` / `zIndex` | `0` / `999` |
| `table` | `border: true`、`showOverflow: true`、`autoResize: true`、`columnConfig.resizable`、`customConfig: { mode: 'modal', showSortPutButton: true }`、`editConfig.trigger: 'click'`、`sortConfig.trigger: 'cell'` |
| 虚拟滚动 | `virtualYConfig: { enabled: true, gt: 30 }`、`virtualXConfig: { enabled: true, gt: 28 }` |
| `grid.toolbarConfig` | `custom: true` |
| `grid.proxyConfig` | `showResponseMsg: false`、`showActiveMsg: true`、`response: { total: 'page.total', result: 'data', list: 'data' }` |
| `grid.proxyConfig.ajax` | `deleteSuccess`、`saveSuccess`（按 `response.data` 的 `insertCount/deleteCount/updateCount` 弹成功提示） |
| `upload.uploadMethod` | `FormData` 调 `postPubAdminUploadSingle`，`onUploadProgress` → `updateProgress(percent)`，返回 `{ ...res.data, url: ... }` |
| `pager` | `layouts: ['Home','PrevJump','PrevPage','Jump','PageCount','NextPage','NextJump','End','Sizes','Total']`、`pageSize: 15` |

`setConfig` 的键一律 camelCase（与模板 kebab-case 相反）。完整说明见 `references/guide-config.md`。

外观与语言的模块顶层初始化（`store/app.js`，不在 mutation 内）：`VxeUI.setLanguage(currLanguage)` 同步执行，`setTimeout(() => VxeUI.setTheme(currTheme))` 延迟一次；`updatePrimaryColor(color)` 写 5 个 `--vxe-ui-font-primary-*` CSS 变量（`VxeUI.color.lighten(color, 28/6/15)`、`VxeUI.color.darken(color, 12)`，传空值则 `removeProperty` 重置）。persist 键：主色与尺寸读写的都是 `VXE_DOCS_PRIMARY_COLOR`、`VXE_DOCS_COMPONENTS_SIZE`；**模板现状有键名不一致**——顶层读 `VXE_DOCS_THEME` / `VXE_DOCS_LANGUAGE`，而 `setTheme` 写 `APP_THEME`、`setLanguage` 写 `APP_LANGUAGE`，新项目应统一读写键。`state.apiAdminUrl` 取 `process.env.VUE_APP_ADMIN_API_URL`。`i18n/index.js` 用 `Vue.use(VueI18n)` + `new VueI18n({ locale, messages: {} })`（`locale` 取 `APP_LANGUAGE` 且须在 `['zh-CN','en-US']` 内，否则 `navigator.language` 精确匹配 `['zh-CN','zh-HK','zh-MO','zh-TW']` 取 `zh-CN`，其余 `en-US`），并执行 `VxeUI.setI18n('en-US', enUS)`；`VxeUI.setLanguage` 只切换当前语言，不负责加载语言包。

> 模板现状提醒：`plugins/vxe/config.js` 的 `uploadMethod` 里返回地址拼的是 `process.env.VITE_APP_ADMIN_API_URL`，而 v3 环境变量前缀是 `VUE_APP_`（见 `.env` 的 `VUE_APP_ADMIN_API_URL`），照搬会导致 URL 前缀为 `undefined`，改造时应修正为 `process.env.VUE_APP_ADMIN_API_URL`。

### 8. HTTP 层与接口约定（src/api/http.js）

- `createHttp(baseUrl)` 创建实例，`timeout: 20000`，`baseURL` 取 `process.env.VUE_APP_ADMIN_API_URL`；导出唯一实例 `requestAjax`。
- 请求拦截：`config.headers = Object.assign({}, { token: store.getters.token }, config.headers)`。
- 响应拦截：`handleResponse(response)` 里 `switch (status)`，`401` → `store.dispatch('clearLogin')` 并 reject；`data.code === 200` → **返回整个** `{ code, data, msg, page?, status }`；否则 `VxeUI.modal.message({ id: 'httpErr', content: data.msg || '操作失败', status: 'error' })` 并 reject。错误分支先取 `err.response` 再走 `handleResponse`，无 response 时 `console.error(err)` 后 reject。
- 因此**页面只写成功分支**，错误提示已全局兜底，不要重复弹错。
- 接口 URL 一律以 `/adminapi/` 开头；开发时 `vue.config.js` 的 `devServer.proxy['/adminapi']` 代理到 `VUE_APP_ADMIN_DEV_API_URL`（默认 `http://localhost:24000`）并 `pathRewrite` 去掉前缀。
- 命名：`getPubAdminXxx` / `postPubAdminXxx` / `deletePubAdminXxx`，与后端 `src/api/admin/xxx.ts` 语义对应。
- 分页路径 `/list/page/${pageSize}/${currentPage}`（分页参数走 path），查询条件走 query；排序 `orderBy=field|asc,field|desc`（由 `proxyConfig` 的 sorts 拼接）。
- 登录信息返回 `roleList`（角色选项）与 `routeList`（菜单/权限码树）；响应结构 `{ code: 200, data, msg, page?: { pageSize, currentPage, total }, status }`。

### 9. vxe-grid 标准页面模式

页面统一 `<PageView>` + `<vxe-grid ref="gridRef" v-bind="gridOptions" @toolbar-button-click="toolbarButtonClickEvent">`，配置集中在 `data ()` 里的 `gridOptions` 普通对象，类型提示靠 JSDoc（无 TS）：

| 配置块 | 模板约定 |
| --- | --- |
| `id` / `height` / `keepSource` | `id` 与路由 name 一致（用于列个性化持久化），`height: '100%'`、`keepSource: true` |
| `rowConfig` / `customConfig` | `rowConfig: { isHover: true }`、`customConfig: { storage: true }`（配合全局 `custom: true`） |
| `sortConfig` | `{ remote: true, multiple: true }` 配合远程排序 |
| `formConfig.items` | 查询表单，`titleWidth: 80`、`titleAlign: 'right'`、`span: 6`，折叠项加 `folding: true`，末项 `{ span: 24, align: 'center', collapseNode: true, itemRender: { name: 'ListSearchBtn' } }` |
| `toolbarConfig` | `refresh: true`、`zoom: true`、`buttons`（`code` 供事件分发，`status`/`icon` + `permissionCode`；可带 `routerLink: { name: 'XxxAdd' }` 跳独立页） |
| `columns` | `editRender: { name: 'VxeInput' }`、`formatter: 'FormatDateTime'`、`sortable: true`、操作列 `fixed: 'right'` + `slots: { default: 'action' }` + `permissionCode` |
| `pagerConfig` | `{}` 即可（默认值在 setConfig 配好） |
| `editConfig` | `{ mode: 'row' | 'cell', showStatus: true, enabled: VxeUI.permission.checkVisible(...) }`（`demoFive` 用 `mode: 'cell'` + `trigger: 'dblclick'`） |
| `proxyConfig` | `form: true`、`sort: true`、`ajax.query/save/delete/beforeSave` |

`query` 的固定写法（把 page/form/sorts 合并成后端参数）：

```javascript
query ({ page, form, sorts }) {
  const params = {
    ...page,
    ...form,
    orderBy: sorts.map(item => `${item.field}|${item.order}`).join(',')
  }
  return getPubAdminXxxListPage(params)
}
```

批量保存范式（`demoOne` 行内编辑）：`beforeSave ({ body })` 里对 `removeRecords`/`pendingRecords` 用 `await VxeUI.modal.confirm(...)`，确认返回 `true`，否则 `false`；`save ({ body })` 调 `postPubAdminXxxSaveBatch({ ...body })`；保存成功提示已由 `setConfig` 的 `saveSuccess` 兜底。删除单行：`const $grid = this.$refs.gridRef`，`$grid.isInsertByRow(row)` 为真直接 `$grid.remove(row)`，否则 `VxeUI.modal.confirm` 后调 api 并 `$grid.commitProxy('query')`。

工具栏事件分发（Vue 2 用 `@toolbar-button-click` 或 `v-on` 绑定）：

```javascript
methods: {
  toolbarButtonClickEvent ({ code }) {
    switch (code) {
      case 'ADD':
        this.$refs.editRef.add()
        break
    }
  }
}
```

grid 的完整 API 白名单见 `references/grid.md`，列能力见 `references/table.md`，工具栏见 `references/toolbar.md`。

### 10. 五种 CRUD 交互范式

| 范式 | 参考目录 | 特征 |
| --- | --- | --- |
| 行内编辑 | `views/demoOne/` | `editConfig.mode: 'row'` + `keepSource` + 工具栏 `insert_edit`/`mark_cancel`/`save` + `proxyConfig.ajax.save` 批量提交；详情页 `DemoOneDetails.vue` |
| 独立页面 | `views/demoTwo/` | 列表/详情/新增/编辑各自路由（`DemoTwoAdd`/`DemoTwoEdit` 复用 `DemoTwoEdit.vue`）；`toolbarConfig.buttons[].routerLink` 跳转；编辑页 `vxe-form` + `EditSubmitBtn` 渲染器，`@submit="saveEvent"` |
| 弹窗编辑 | `views/demoThree/` | `components/EditPopup.vue`（`vxe-modal`）+ `DetailsPopup.vue`；父组件 `this.$refs.editRef.add()` / `.edit(row._id)` 调用子组件方法 |
| 抽屉编辑 | `views/demoFour/` | `components/EditDrawer.vue` / `DetailsDrawer.vue`（`vxe-drawer`） |
| 按键编辑 + 详情页 | `views/demoFive/` | `editConfig: { mode: 'cell', trigger: 'dblclick' }` + 独立详情页 |

弹窗/抽屉子组件通用范式：`<EditPopup ref="editRef" @save="saveEvent" @add="addEvent" />`，子组件 `data ()` 内维护 `showPopup`/`loading`/`detailId`/`formOptions`（`formOptions.data` 用 `XEUtils.clone(defaultData, true)` 初始化/重置），`methods` 暴露 `add()`/`edit(id)` 直接改 `this.showPopup = true`；保存成功后 `VxeUI.modal.message({ content: '保存成功', status: 'success' })` 并 `this.$emit(this.detailId ? 'save' : 'add')`；父组件 `saveEvent`/`addEvent` 里 `this.$refs.gridRef` 有值则 `commitProxy('query')` / `commitProxy('reload')`。`vxe-form` 用 `v-bind="formOptions"`。

### 11. 全局扩展与 VxeUI 全局 API

`plugins/vxe/render.js` 汇总引入 `./table` 与 `./form`；渲染器用 `VxeUI.renderer.add(name, { renderTableDefault / renderFormItemContent ... })` 注册（`.jsx`），格式化器用 `VxeUI.formats.add(name, { tableCellFormatMethod })`：

| 名称 | 类型 | 用法 |
| --- | --- | --- |
| `ListSearchBtn` | form 渲染器 | `itemRender: { name: 'ListSearchBtn' }`，输出查询/重置按钮（`type="submit"` / `type="reset"`） |
| `DetailsBackBtn` | form 渲染器 | 详情页 `itemRender: { name: 'DetailsBackBtn' }`，`router.back()`（`router` 从 `@/router` 导入） |
| `EditSubmitBtn` | form 渲染器 | 编辑页 `itemRender: { name: 'EditSubmitBtn' }`，取消（`router.back()`）/重置/保存 |
| `MyTableCellLink` | table 渲染器 | `renderTableDefault` 返回 `<vxe-link href="https://vxeui.com" ...>` 的示例 |
| `FormatDateDefault` | 格式化器 | 列 `formatter: 'FormatDateDefault'`（`yyyy-MM-dd`，空值 `-`） |
| `FormatDateTime` | 格式化器 | 列 `formatter: 'FormatDateTime'`（`yyyy-MM-dd HH:mm:ss`，空值 `-`） |

内置渲染器名（无需注册）：`VxeInput`、`VxeNumberInput`、`VxeDatePicker`、`VxeTextarea`、`VxePasswordInput`。扩展机制详见 `references/guide-extend.md`。

`VxeUI` 全局 API 在模板中的调用点：

| API | 典型用途 |
| --- | --- |
| `VxeUI.modal.message` / `modal.confirm` | 操作成功提示、删除/批量保存前确认（配置里 `deleteSuccess`/`saveSuccess` 已兜底部分） |
| `VxeUI.loading.open/close` | 退出登录、切换角色、登录/注册等异步过程 |
| `VxeUI.permission.checkVisible` | 路由守卫、`editConfig.enabled`、`v-if`、`:readonly` |
| `VxeUI.setConfig` | 全局默认参数与 `permissionMethod`（`plugins/vxe/config.js`） |
| `VxeUI.setTheme` / `setLanguage` / `setI18n` | 主题/语言切换（`store/app.js` 顶层初始化 + mutation；`i18n/index.js` 注册英文包） |
| `VxeUI.color.lighten/darken` | 主色派生 CSS 变量 `--vxe-ui-font-primary-*` |
| `VxeUI.renderer.add` / `formats.add` / `use` | 渲染器、格式化器、官方插件注册 |

### 12. Vuex 状态管理速查（`src/store/index.js` 注册 `modules: { app, user }`，非命名空间）

| 模块 | 关键内容 |
| --- | --- |
| `store/user.js` | state：`token`/`refreshToken`（localStorage `TOKEN`/`REFRESH_TOKEN`）、`userInfo`、`userTabs`/`activeUserTab`；getters：`token`、`refreshToken`、`userTabs`、`userInfo`、`activeUserTab`、`loginStatus`、`userRoleLevel`、`routeConfigList`、`routeTreeList`、`menuTreeList`、`menuAllTreeList`、`menuNameMaps`、`defaultHomeMenu`、`routePermissionCodeList`、`tabRouteNameList`；mutations：`setToken`/`setRefreshToken`/`setUserInfo`/`setUserTabs`/`setActiveUserTab`；actions：`loginServer`、`logoutServer`、`initServer`、`setToken`（写 localStorage）、`clearToken`、`clearUserInfo`、`clearLogin`、`updateUserInfo`、`changeUserRole`、`clearUserTabs`/`updateUserTabs`/`removeUserTab`/`clearUserTab`、`refreshTokenServer`（空实现） |
| `store/app.js` | state：`theme`、`primaryColor`、`componentsSize`、`language`、`collapseAside`、`apiAdminUrl`、`isTabsCache`、`pageKey`；外观项从 localStorage 恢复（另见第 7 节键名现状）；mutations：`setTheme`、`setPrimaryColor`、`setComponentsSize`、`setLanguage`、`setCollapseAside`、`setTabsCache`、`setPageKey`；actions：`setCollapseAside`、`toggleCollapseAside`、`reloadPage`、`updatePageTitle` |

组件内用 `...mapGetters([...])` / `...mapActions([...])` / `...mapMutations([...])` 取用；非组件代码（`router/index.js`、`api/http.js`、`plugins/vxe/config.js`）直接 `import store from '@/store'` 后 `store.getters.x` / `store.dispatch('x')`。

## 强制规则（生成代码前逐条自检）

1. **先读再写**：涉及 vxe 组件时先读 `references/<组件>.md` 的 API 表；涉及架构/布局/权限/接口约定时读本指南；涉及全局扩展读 `references/guide-extend.md`、权限 API 读 `references/guide-permission.md`、全局参数读 `references/guide-config.md`。
2. **不动态 addRoute、不硬编码权限清单**：路由写进 `router/config.js` 的 `routeConfigs`，权限码只来自后端 `routeList`；新增页面必须同步后端 `admin_route` 种子数据。
3. **页面结构固定**：业务页面一律 `<PageView>` 包裹；列表页一律 `<vxe-grid ref="gridRef" v-bind="gridOptions">` 配置式写法，`gridOptions` 写在 `data ()` 内，操作实例用 `this.$refs.gridRef`。
4. **权限三选一，不重复判断**：模板属性用 `permission-code`，配置对象用 `permissionCode`，逻辑值/分支用 `VxeUI.permission.checkVisible`；多个码用 `|`（OR），`permissionMethod` 只处理单个 code。模板里用到 `VxeUI` 需在 `data ()` 中返回。
5. **只写成功分支**：不在页面重复弹 HTTP 业务错误；删除/批量保存前用 `VxeUI.modal.confirm`，成功提示优先依赖 `setConfig` 的 `saveSuccess`/`deleteSuccess` 或 `VxeUI.modal.message`。
6. **接口约定**：`src/api/xxx.js` 用 `requestAjax`，URL 前缀 `/adminapi/api/pub/admin/...`，函数命名 `getPubAdminXxx`/`postPubAdminXxx`/`deletePubAdminXxx`，分页参数走 path、查询条件走 query、排序拼 `orderBy`。
7. **全局注册克制**：只有 `PageView` 全局注册（`Vue.component('PageView', PageView)`）；其余组件局部注册；注册类文件必须经 `main.js` → `plugins/index.js` 链路引入。
8. **缓存一致**：使用页签缓存时保证 `RouteLayout` 的 `name: 'RouteLayout'` 与 `tabRouteNameList` 的存在；`keep-alive` 按 Vue 2 写法直接包 `<router-view />`；切换角色必须 `clearUserTabs()` 并重新 `updateUserInfo()`。
9. **配置值 camelCase、模板 kebab-case**：`setConfig`、`gridOptions` 用 camelCase，模板属性用 kebab-case；`status` 用 `error` 不用 `danger`，图标用 `vxe-icon-*`。
10. **Vue 2 语法与代码风格**：Options API + Vuex + vue-router 3，禁止 `<script setup>`/Composition API/Pinia/TS 类型标注；2 空格、单引号、无分号、方法名与括号间留空格；提交前 `npm run lint:es`，修复用 `npm run esfix`。

## 常见误用

| 误用 | 正确做法 |
| --- | --- |
| 把 v4 写法搬进 v3 项目（`<script setup>`、`createApp`、`useUserStore()`、Pinia、`defineExpose`） | Vue 2 Options API + Vuex `mapGetters`/`store.getters`；根实例 `new Vue({ router, i18n, store, render: h => h(App) }).$mount('#app')`；子组件方法直接 `this.$refs.xxx.add()` |
| 用 `router.addRoute` 按后端菜单动态注册路由 | 路由静态写 `router/config.js`，权限靠 `checkVisible(to.name)` + `permission-code` |
| 在前端维护一份权限码常量表 | 码表来自 `store.getters.routePermissionCodeList`（后端 `routeList`） |
| 认为 `permissionMethod` 收到的是 `'a|b'` 整个字符串 | 内核按 `|` 拆分后逐个传入，`checkVisible` 是 OR 语义 |
| 对已有 `permission-code` 的按钮再加 `v-if="checkVisible(...)"` | 组件内部已自动校验，重复判断多余；分支渲染才用 JS 校验 |
| 模板里直接用 `VxeUI.permission.checkVisible` 但 `data` 没返回 `VxeUI` | 在 `data ()` 返回 `{ VxeUI, ... }`，或改用 `permission-code` 属性 |
| 在页面里重复弹 `data.msg` 错误 | `api/http.js` 响应拦截已全局兜底，页面只处理成功分支 |
| 把 `ECharts`/`SystemSetting` 用 `Vue.component` 全局注册 | 它们是局部组件，在需要的页面 import 并写入 `components` |
| `PageView` 之外再套一层带 padding 的容器 | `PageView` 已有 `padding`/`background` 控制，避免双重内边距 |
| 切换角色后保留旧页签 | `changeUserRole` 必须清页签并重新拉用户信息 |
| 分页参数放 query、排序参数单独传对象 | 分页走 path `/list/page/${pageSize}/${currentPage}`，排序拼 `orderBy=field|asc,...` |
| 页面 `height` 用固定像素 | 与 `PageView` 配合用 `height: '100%'` |
| 直接操作 DOM 绕过组件能力 | 用 `this.$refs.gridRef.commitProxy('query')` / `remove` 等实例方法 |
| 新增模块只加前端路由不同步后端 | 同步 `vxe-admin-node/src/api/reset.ts` 的 `admin_route`（menu 用 routeName，action 用 code） |
| 照搬 `VITE_APP_ADMIN_API_URL`（v4 变量名） | v3 环境变量前缀 `VUE_APP_`，应使用 `process.env.VUE_APP_ADMIN_API_URL` |

## 参考索引

| 主题 | 文件 |
| --- | --- |
| 全局参数、主题、滚动条、z-index | references/guide-config.md |
| 权限码 API（permissionMethod / checkVisible / checkDisable / getCheckInfo） | references/guide-permission.md |
| 渲染器、格式化器、校验器、命令、菜单、拦截器 | references/guide-extend.md |
| 国际化 / 图标 | references/guide-i18n.md、references/guide-icon.md |
| 布局容器与 aside/header/body/footer | references/layout.md |
| 配置式高级表格（formConfig/toolbarConfig/proxyConfig/pagerConfig） | references/grid.md |
| 表格列能力 / 工具栏 / 分页 | references/table.md、references/toolbar.md、references/pager.md |
| 菜单 / 页签 / 面包屑 / 链接 / 下拉容器 | references/menu.md、references/tabs.md、references/breadcrumb.md、references/link.md、references/pulldown.md |
| 弹窗与全局方法（modal.confirm/message） | references/modal.md |
| 表单与校验 | references/form.md |
| 按钮、输入框、日期、数值、文本域 | references/button.md、references/input.md、references/date-picker.md、references/number-input.md、references/textarea.md |
