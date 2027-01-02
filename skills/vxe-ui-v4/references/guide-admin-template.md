---
name: guide-admin-template
description: vxe-pc-ui 4.x 后台管理系统模板（vxe-admin-template v4）的项目架构与编码规则。覆盖 main.ts 全局注册、三层布局（LoginLayout/UserLayout/RouteLayout）、PageView 页面外壳、keep-alive 页签缓存双模式、后端 routeList 驱动的权限体系（permissionMethod / routePermissionCodeList / checkVisible / permission-code / 路由守卫 / userRoleLevel）、VxeUI.setConfig 全局默认参数、axios 拦截与接口约定、vxe-grid 标准 CRUD 页面模式（formConfig/toolbarConfig/columns/proxyConfig）、全局渲染器与格式化器、VxeUI 全局 API、五种 CRUD 交互范式与新增业务模块流程。当用户要求搭建或改造 vxe 后台管理框架、新增菜单/业务模块、配置页面布局、实现登录/菜单/页签/权限/路由守卫、编写列表增删改查页面，或询问 vxe-admin-template 的用法时使用。组件级 API 仍以 references/<组件>.md 的 API 表为准。
---

# vxe 后台管理系统模板（vxe-admin-template v4）

本指南描述一套基于 vxe-pc-ui 4.x + vxe-table 4.x 的**后台管理系统模板约定**（来源项目 `vxe-admin-template` v4，配套后端 `vxe-admin-node`），供 AI 在已有该结构的项目中生成一致的代码；其他 vxe 4.x 项目可将其作为架构范式参考。

命名约定与易混点：

- **本指南只规定项目架构、调用范式与编码规则，不是 vxe 组件 API 白名单**。vxe 组件的 Props/Methods/Events/Slots 一律以 `references/<组件>.md` 的「API」表为准；本指南出现的代码中使用到的组件属性仍须能在对应 API 表（或该文件「已知差异」）中找到。
- 路由表是**静态**的（`router/config.ts`），菜单、页面与按钮权限全部由后端登录信息里的 `userInfo.routeList` 驱动，**不动态 addRoute**。因此「加页面」不等于「加路由就够了」，必须同步后端权限种子数据。
- 权限码有两套来源：菜单/页面用 `routeName`，按钮用 `code`；二者被拍平成一张码表 `routePermissionCodeList`。
- `utils/index.ts` 的两个转换函数是菜单与路由对齐的钥匙：`routeToMenuName(route)` 返回 `String(route.name)`，`routeConfigToMenuName(item)` 返回 `item.routeName`；页签、面包屑、标题、当前菜单高亮都靠它把路由映射回后端菜单的 `name`。
- `permission-code`（模板 kebab-case）与 `permissionCode`（配置对象 camelCase）是同一个能力：模板属性写在标签上，配置项写在 `toolbarConfig.buttons` / `columns` / `formConfig.items` / `vxe-tabs` 的 `options` 里。
- `vxe-layout-container` 默认是**横向**（aside 与内容区左右排布），加 `vertical` 才是垂直（header/body/footer 上下排布）；主框架是「外层横向 container + 内层 vertical container」两级嵌套。
- `VxeUI` 是纯 JS 全局实例（不需 `app.use` 注册），承载 `setConfig` / `modal` / `loading` / `permission` / `renderer` / `formats` / `color` / `setTheme` / `setLanguage`；`app.use(VxeUIBase)` 与 `app.use(VxeUITable)` 注册的是 `<vxe-*>` 标签。
- 模板代码风格：2 空格缩进、单引号、无分号、箭头函数参数带括号、LF 换行、`<script lang="ts" setup>`；提交前跑 `pnpm lint:es`。

## 适用判定

先检查目标项目是否具备下列特征，再决定「强制遵循」还是「仅作范式参考」：

| 特征 | 典型文件 |
| --- | --- |
| 全局配置与渲染器注册 | `src/plugins/vxe/config.ts`、`format.ts`、`render.ts` |
| 三层布局与页面外壳 | `src/views/layout/UserLayout.vue`、`RouteLayout.vue`、`LoginLayout.vue`、`PageView.vue` |
| 权限码表与菜单树 | `src/store/user.ts` 的 `routePermissionCodeList` / `menuTreeList` / `routeTreeList` |
| 静态路由与守卫 | `src/router/config.ts`、`src/router/index.ts` |
| 统一请求实例 | `src/api/http.ts` 导出 `requestAjax` |
| 配置式列表页 | `src/views/**/*List.vue` 使用 `<PageView>` + `<vxe-grid>` + `proxyConfig` |

命中则可**强制遵循**本指南的目录、命名与规则；未命中时只把「关键用法模式」当作可迁移的架构范式，不要凭空创建同名文件。

## 最小示例：新增一个业务模块

以下四段是新增模块必须同时落地的最小骨架（以 `demo` 模块为原型，业务名替换为 `xxx`）。

**1）`src/api/xxx.ts`** —— VO + 请求函数，URL 前缀 `/adminapi/api/pub/admin/...`：

```typescript
import { requestAjax } from './http'

export interface XxxVO {
  _id: string
  name: string
}

export function getPubAdminXxxListPage (params?: any) {
  return requestAjax({
    url: `/adminapi/api/pub/admin/xxx/list/page/${params.pageSize}/${params.currentPage}`,
    method: 'get',
    params
  })
}

export function postPubAdminXxxSaveInfo (data?: any) {
  return requestAjax({
    url: '/adminapi/api/pub/admin/xxx/save/info',
    method: 'post',
    data
  })
}

export function deletePubAdminXxxDelete (data?: any) {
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

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeGridInstance, VxeGridProps } from 'vxe-table'
import { VxeUI } from 'vxe-pc-ui'
import { XxxVO, getPubAdminXxxListPage, deletePubAdminXxxDelete } from '@/api/xxx'

const gridRef = ref<VxeGridInstance<XxxVO>>()

const gridOptions = reactive<VxeGridProps<XxxVO>>({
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
        return getPubAdminXxxListPage({
          ...page,
          ...form,
          orderBy: sorts.map(item => `${item.field}|${item.order}`).join(',')
        })
      }
    }
  }
})

const removeRow = async (row: XxxVO) => {
  const type = await VxeUI.modal.confirm({ content: `请确认是否删除 “${row.name}”？` })
  if (type === 'confirm') {
    deletePubAdminXxxDelete({ _id: row._id }).then(() => {
      gridRef.value?.commitProxy('query')
      VxeUI.modal.message({ content: '删除成功', status: 'success' })
    })
  }
}
</script>
```

**3）`src/router/config.ts`** —— 在对应布局 children 下注册，`name` 必须唯一且等于后端 `routeName`：

```typescript
{
  path: 'xxx',
  component: RouteLayout,
  children: [
    {
      path: 'xxxList',
      name: 'XxxList',
      component: () => import('../views/xxx/XxxList.vue'),
      meta: { title: 'XXX 管理' }
    }
  ]
}
```

**4）后端权限种子** —— 同步 `vxe-admin-node/src/api/reset.ts` 的 `admin_route` 集合，插入 `type: 'menu'` 的页面节点（`routeName: 'XxxList'`）与 `type: 'action'` 的按钮节点（`code: 'xxxActionInsert'` 等）。前端不写死权限码清单。

## 关键用法模式

### 1. 启动与全局注册（main.ts）

```typescript
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'
import i18n from './i18n'
import pinia from './store'
import VxeUIBase from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
import 'vxe-table/lib/style.css'
import './style/style.scss'
import './plugins'
import PageView from './views/layout/PageView.vue'

const app = createApp(App)
app.component('PageView', PageView)
app.use(router).use(i18n).use(pinia).use(VxeUIBase).use(VxeUITable).mount('#app')
```

要点：

- **`PageView` 是唯一全局注册的自定义组件**；`ECharts.vue`、`SystemSetting.vue` 等业务组件一律在需要的页面里局部 `import`。
- 所有 `<vxe-*>` 标签来自两个 `app.use`；`VxeUI` 全局 API 通过 `import { VxeUI } from 'vxe-pc-ui'` 直接使用。
- `import './plugins'` 依次执行 `plugins/index.ts` → `plugins/vxe`（`config`/`format`/`render` + `VxeUI.use` 三个官方插件）与 `plugins/nprogress.ts`。**注册类文件必须在 main.ts 之前/之内被引入才生效**。

官方插件（`plugins/vxe/index.ts`）：

```typescript
import VxeUI from 'vxe-pc-ui'
import VxeUIPluginMenu from '@vxe-ui/plugin-menu'
import VxeUIPluginExportXLSX from '@vxe-ui/plugin-export-xlsx'
import VxeUIPluginRenderWangEditor from '@vxe-ui/plugin-render-wangeditor'
import '@vxe-ui/plugin-render-wangeditor/dist/style.css'
import './config'
import './format'
import './render'

VxeUI.use(VxeUIPluginMenu)
VxeUI.use(VxeUIPluginExportXLSX)
VxeUI.use(VxeUIPluginRenderWangEditor)
```

### 2. 目录结构与职责

```
src/
  api/            # 后端接口封装，与后端 src/api/admin 一一对应；http.ts 是唯一 axios 实例
  components/     # 局部使用的通用组件（ECharts.vue、SystemSetting.vue），非全局注册
  i18n/           # vue-i18n 实例 + VxeUI.setI18n('en-US', enUS)
  plugins/vxe/    # config.ts 全局参数、format.ts 格式化器、table/ 与 form/ 渲染器、render.ts 汇总
  router/         # config.ts 静态路由表、index.ts 全局守卫
  store/          # app.ts 外观/页签缓存/标题，user.ts 登录态/菜单树/权限码/页签/角色切换
  utils/index.ts  # routeToMenuName / routeConfigToMenuName
  views/layout/   # UserLayout、LoginLayout、RouteLayout、PageView、Aside/Header/Top/Footer
  views/demoOne~demoFive/  # 五种 CRUD 交互范式
  views/systemManage/      # 用户/角色/权限/路由/字典/日志管理
```

### 3. 三层布局

| 布局 | 用途 |
| --- | --- |
| `LoginLayout` | 登录/注册页，内置 `layoutMode`（left/center/right）与 `bgOptions` 背景切换，内含 `<RouterView />` |
| `UserLayout` | 主框架，见下方结构 |
| `RouteLayout` | 纯 `router-view` 空壳，用于 `demoXxx`/`systemManage` 等分组多一层 URL；`defineOptions({ name: 'RouteLayout' })` 供 keep-alive 识别 |

`UserLayout.vue` 的骨架（`vxe-layout-container` 两级嵌套）：

```vue
<template>
  <vxe-layout-container :size="appStore.componentsSize">
    <vxe-layout-aside class="page-aside" :width="240" :collapsed="appStore.collapseAside">
      <AsideView />
    </vxe-layout-aside>
    <vxe-layout-container vertical>
      <vxe-layout-header>
        <HeaderView />
        <TopView />
      </vxe-layout-header>
      <vxe-layout-body class="page-body" show-backtop>
        <router-view v-if="appStore.isTabsCache" v-slot="{ Component }">
          <keep-alive :include="userStore.tabRouteNameList">
            <component :is="Component" />
          </keep-alive>
        </router-view>
        <router-view v-else />
      </vxe-layout-body>
      <vxe-layout-footer>
        <FooterView />
      </vxe-layout-footer>
    </vxe-layout-container>
  </vxe-layout-container>
</template>
```

配套视图职责：

- `AsideView`：`vxe-scrollbar` + `vxe-menu v-model="currRouteName" :options="userStore.menuTreeList" collapse-fixed`；通过 `watch(route)`、`watch(menuTreeList)`、`onBeforeRouteUpdate` 调 `XEUtils.eachTree` 同步选中项。
- `HeaderView`：折叠按钮（`appStore.toggleCollapseAside()`）、`SystemSetting`（局部 import + `ref`）、主题单选、语言下拉、角色切换下拉、用户下拉退出登录。
- `TopView`：`vxe-tabs type="round-card"` 页签（数据源 `userStore.userTabs`，每项带 `permissionCode: item.routeName`）、`#tab-suffix` 下拉（关闭其他/左/右、重新加载）、`vxe-breadcrumb`（`XEUtils.findTree(menuAllTreeList)` 取节点路径）。
- `FooterView`：版权信息，用 `XEUtils.toDateString(new Date(), 'yyyy')`。

布局组件的属性/事件/插槽以 `references/layout.md` 的 API 表为准；菜单以 `references/menu.md`、页签以 `references/tabs.md` 为准。

### 4. PageView 与「只刷新当前页」

`PageView` 是页面外壳：`<slot>` + `vxe-loading`，props 为 `loading`、`loadingText`、`padding`（默认 true）、`background`（默认 true），样式固定 `height: 100%; min-width: 800px; overflow: auto`。

它与 `appStore.pageKey` 配合实现局部刷新：

```typescript
const isActived = ref(true)
const currViewKey = ref(0)
watch(() => appStore.pageKey, () => {
  if (isActived.value) {
    currViewKey.value++
  }
})
onActivated(() => { isActived.value = true })
onDeactivated(() => { isActived.value = false })
```

模板根元素 `<div :key="currViewKey">`，因此只有当前激活页重新挂载，被 keep-alive 挂起的页面不受影响。触发链路：`TopView` 刷新按钮 → `appStore.reloadPage()`（`this.pageKey++` 且 `userStore.updateUserInfo()`）→ `PageView` watch。

### 5. keep-alive 双模式与页签

`UserLayout` 与 `RouteLayout` 都实现两套 `router-view`，按 `appStore.isTabsCache`（由 `SystemSetting` 里的 `vxe-switch` 控制）切换：

- 开启：`<keep-alive :include="userStore.tabRouteNameList"><component :is="Component" /></keep-alive>`
- 关闭：`<router-view />`

`tabRouteNameList` getter 返回 `['RouteLayout', ...userTabs.map(item => item.name)]`，即**只缓存打开过页签的页面**。页签状态由 `store/user.ts` 维护：`updateUserTabs`（去重 push + 设 `activeUserTab`）、`removeUserTab`（关闭时选相邻页签）、`clearUserTab('closeOther'|'closeLeft'|'closeRight')`、`clearUserTabs`。路由 `afterEach` 在已登录时调 `updateUserTabs`，并调 `appStore.updatePageTitle(to)` 更新 `document.title`。

### 6. 权限体系（核心）

完整链路：`GET /login/info` → `userInfo.routeList` → getter `routePermissionCodeList` → `VxeUI.setConfig({ permissionMethod })` → `VxeUI.permission.checkVisible` → 路由守卫 / 组件属性 / 逻辑判断。

#### 6.1 码表来源（store/user.ts）

```typescript
routePermissionCodeList (state) {
  const codeList: string[] = []
  if (userInfo && userInfo.routeList) {
    userInfo.routeList.forEach(item => {
      codeList.push(item.routeName || item.code)
    })
  }
  return codeList
}
```

`UserRouteConfigVO` 字段：`name / code / parentCode / routeName / type: 'menu' | 'action' / icon / sort`。`routeTreeList` 用 `XEUtils.toArrayTree(routeList, { key: 'code', parentKey: 'parentCode', children: 'childList' })` 转树；`menuTreeList` 再 `searchTree` 过滤 `type === 'menu'`；`menuAllTreeList` 不过滤；`menuNameMaps` 用 `eachTree` 生成 `name → item` 映射；`defaultHomeMenu` 取第一个带 `routerLink` 的菜单。

#### 6.2 全局校验方法（plugins/vxe/config.ts）

```typescript
VxeUI.setConfig({
  permissionMethod ({ code }) {
    const userStore = useUserStore()
    if (code) {
      return {
        visible: userStore.routePermissionCodeList.includes(code as string),
        disabled: false
      }
    }
    return { visible: true, disabled: false }
  }
})
```

#### 6.3 `checkVisible` 与 `|` 或语义

`VxeUI.permission.checkVisible(code)` 内部把 `permissionCode` 按 `|` 拆分后**逐个**调用 `permissionMethod`，任一 `visible` 为真即整体可视（`checkDisable` 则是任一禁用即禁用）。因此 `'xxxActionInsert|xxxActionUpdate'` 表示「有任一权限即可见」，`permissionMethod` 收到的是拆分后的单个 code。完整 API 见 `references/guide-permission.md`。

#### 6.4 页面级权限（router/index.ts）

```typescript
const publicRouteList = ['PageError404', 'PageError403', 'LoginView', 'RegisterView']

router.beforeEach((to, from, next) => {
  NProgress.start()
  if (publicRouteList.includes(String(to.name))) { next(); return }
  if (userStore.loginStatus) { handleRoutePermission(to, from, next); return }
  userStore.initServer().then(() => {
    handleRoutePermission(to, from, next)
  }).catch(() => { next({ name: 'LoginView' }) })
})
```

`handleRoutePermission`：`to.path === '/'` 时重定向到 `defaultHomeMenu.routerLink`（无菜单则 403）；否则 `VxeUI.permission.checkVisible(to.name)`，失败跳 403。`loginStatus` getter = `!!(token && userInfo)`；`initServer()` 有 token 才 `updateUserInfo()`（拉 `/login/info`），否则 reject。`afterEach` 更新页签与标题、`NProgress.done()`。

#### 6.5 按钮级权限（组件属性）

```vue
<vxe-link permission-code="DemoOneDetails" :router-link="{ name: 'DemoOneDetails', query: { id: row._id } }">详情</vxe-link>
<vxe-button permission-code="demoOneActionDelete" @click="removeRow(row)">删除</vxe-button>
```

配置对象里用 camelCase：`toolbarConfig.buttons[].permissionCode`、`columns[].permissionCode`、`formConfig.items[].permissionCode`、`vxe-tabs` 的 `options[].permissionCode`。支持权限码的组件由 vxe 内部 `usePermission` 自动调用 `handleCheckInfo`，**不要自己写 `v-if` 去重复判断模板属性**。

#### 6.6 逻辑判断与 editConfig

配置值（非组件 prop）或需要分支渲染时用 JS 校验：

```typescript
editConfig: {
  mode: 'row',
  enabled: VxeUI.permission.checkVisible('demoOneActionInsert|demoOneActionUpdate')
}
```

```vue
<vxe-button v-if="VxeUI.permission.checkVisible('demoThreeActionUpdate')" @click="openRow(row)">{{ row.name }}</vxe-button>
<vxe-link :readonly="!VxeUI.permission.checkVisible('userManageActionInsert|userManageActionUpdate')" />
```

#### 6.7 数据级越权校验

`userStore.userRoleLevel`（数值越小权限越高，默认 900）独立于权限码，用于「不能操作比自己更高级的角色/用户」：

```vue
<vxe-button v-if="userStore.userRoleLevel < row.roleLevel" permission-code="userManageActionDelete" />
```

#### 6.8 切换角色

`changeUserRole(roleCode)`：`clearUserTabs()` → `postPubAdminUserCurrentChangeRole` → `updateUserInfo()`（刷新码表）→ 提示；`HeaderView` 的 `roleOptionClickEvent` 随后跳到 `defaultHomeMenu.routerLink`，无菜单跳 403。切换角色后**必须**清页签，否则旧角色页签仍挂在缓存里。

### 7. 全局默认参数（plugins/vxe/config.ts）

`VxeUI.setConfig` 一次配好项目级默认值，页面不必重复写：

| 配置 | 模板值 |
| --- | --- |
| `version` / `zIndex` | `0` / `999` |
| `table` | `border: true`、`showOverflow: true`、`autoResize: true`、`columnConfig.resizable`、`customConfig.mode: 'modal'`、`editConfig.trigger: 'click'`、`sortConfig.trigger: 'cell'` |
| 虚拟滚动 | `virtualYConfig: { enabled: true, gt: 30 }`、`virtualXConfig: { enabled: true, gt: 28 }` |
| `grid.toolbarConfig` | `custom: true` |
| `grid.proxyConfig` | `showResponseMsg: false`、`showActiveMsg: true`、`response: { total: 'page.total', result: 'data', list: 'data' }` |
| `grid.proxyConfig.ajax` | `deleteSuccess`、`saveSuccess`（按 `response.data` 的 `insertCount/deleteCount/updateCount` 弹成功提示） |
| `upload.uploadMethod` | `FormData` 调 `postPubAdminUploadSingle`，`onUploadProgress` → `updateProgress(percent)`，返回 `{ ...res.data, url: \`${VITE_APP_ADMIN_API_URL}/myResource/upload/${res.data.id}\` }` |
| `pager` | `layouts: ['Home','PrevJump','PrevPage','Jump','PageCount','NextPage','NextJump','End','Sizes','Total']`、`pageSize: 15` |

`setConfig` 的键一律 camelCase（与模板 kebab-case 相反）。完整说明见 `references/guide-config.md`。

外观与语言的启动初始化位置（`store/app.ts` 模块顶层，非 action 内）：`VxeUI.setLanguage(currLanguage)` 同步执行，`setTimeout(() => VxeUI.setTheme(currTheme))` 延迟一次，`updatePrimaryColor(primaryColor)` 写 5 个 `--vxe-ui-font-primary-*` CSS 变量（用 `VxeUI.color.lighten/darken` 派生）；主题、主色、尺寸、语言的持久化键依次为 `APP_THEME`、`VXE_DOCS_PRIMARY_COLOR`、`VXE_DOCS_COMPONENTS_SIZE`、`APP_LANGUAGE`。`i18n/index.ts` 负责 `createI18n`（locale 取 `APP_LANGUAGE` 且须在 `['zh-CN','en-US']` 内，否则 `navigator.language` 精确匹配 `zh-CN/zh-HK/zh-MO/zh-TW` 时取 `zh-CN`，其余取 `en-US`）并执行 `VxeUI.setI18n('en-US', enUS)` 注册英文包；`VxeUI.setLanguage` 只切换当前语言，不负责加载语言包。

### 8. HTTP 层与接口约定（src/api/http.ts）

- `createHttp(baseUrl?)` 创建实例，`timeout: 20000`，`baseURL` 取 `VITE_APP_ADMIN_API_URL`；导出唯一实例 `requestAjax`。
- 请求拦截：`config.headers` 合并 `{ token: userStore.token }`。
- 响应拦截：`status === 401` → `userStore.clearLogin()` 并 reject；`data.code === 200` → **返回整个** `{ code, data, msg, page?, status }`；否则 `VxeUI.modal.message({ id: 'httpErr', content: data.msg || '操作失败', status: 'error' })` 并 reject。网络错误无 response 时 `console.error` 后 reject。
- 因此**页面只写成功分支**，错误提示已全局兜底，不要重复弹错。
- 接口 URL 一律以 `/adminapi/` 开头；开发时 vite 代理 `/adminapi/` → `VITE_APP_ADMIN_DEV_API_URL`（默认 `http://localhost:24000`）并 rewrite 去掉前缀。
- 命名：`getPubAdminXxx` / `postPubAdminXxx` / `deletePubAdminXxx`，与后端 `src/api/admin/xxx.ts` 语义对应。
- 分页路径 `/list/page/${pageSize}/${currentPage}`（分页参数走 path），查询条件走 query；排序 `orderBy=field|asc,field|desc`（由 `proxyConfig` 的 sorts 拼接）。
- 登录信息返回 `roleList`（角色选项）与 `routeList`（菜单/权限码树）；响应结构 `{ code: 200, data, msg, page?: { pageSize, currentPage, total }, status }`。

### 9. vxe-grid 标准页面模式

页面统一 `<PageView>` + `<vxe-grid ref="gridRef" v-bind="gridOptions" v-on="gridEvents">`，配置集中在 `reactive<VxeGridProps<VO>>`，类型从 `vxe-table` 导入：

| 配置块 | 模板约定 |
| --- | --- |
| `id` / `height` / `keepSource` | `id` 与路由 name 一致（用于列个性化持久化），`height: '100%'`、`keepSource: true` |
| `formConfig.items` | 查询表单，`span: 6`，`folding: true` 折叠项，末项 `{ span: 24, align: 'center', collapseNode: true, itemRender: { name: 'ListSearchBtn' } }` |
| `toolbarConfig.buttons` | `code` 供 `toolbarButtonClick` 分发，`status`/`icon` + `permissionCode`；可带 `routerLink: { name: 'XxxAdd' }` 跳独立页 |
| `columns` | `editRender: { name: 'VxeInput' }`、`formatter: 'FormatDateTime'`、`sortable: true`、操作列 `fixed: 'right'` + `slots: { default: 'action' }` + `permissionCode` |
| `pagerConfig` | `{}` 即可（默认值在 setConfig 配好） |
| `sortConfig` | `{ remote: true, multiple: true }` 配合远程排序 |
| `editConfig` | `{ mode: 'row', showStatus: true, enabled: VxeUI.permission.checkVisible(...) }` |
| `proxyConfig` | `form: true`、`sort: true`、`ajax.query/save/delete/beforeSave` |

`query` 的固定写法（把 page/form/sorts 合并成后端参数）：

```typescript
query ({ page, form, sorts }) {
  const params = {
    ...page,
    ...form,
    orderBy: sorts.map(item => `${item.field}|${item.order}`).join(',')
  }
  return getPubAdminXxxListPage(params)
}
```

批量保存范式（`demoOne` 行内编辑）：`beforeSave({ body })` 里对 `removeRecords`/`pendingRecords` 用 `VxeUI.modal.confirm` 确认后返回 `true`/`false`；`save({ body })` 调 `postPubAdminXxxSaveBatch({ ...body })`；保存成功提示已由 `setConfig` 的 `saveSuccess` 兜底。删除单行：`$grid.isInsertByRow(row)` 为真直接 `$grid.remove(row)`，否则 `VxeUI.modal.confirm` 后调 api 并 `$grid.commitProxy('query')`。

工具栏事件分发：

```typescript
const gridEvents: VxeGridListeners = {
  toolbarButtonClick ({ code }) {
    switch (code) {
      case 'ADD': editRef.value?.add(); break
    }
  }
}
```

grid 的完整 API 白名单见 `references/grid.md`，列能力见 `references/table.md`，工具栏见 `references/toolbar.md`。

### 10. 五种 CRUD 交互范式

| 范式 | 参考目录 | 特征 |
| --- | --- | --- |
| 行内编辑 | `views/demoOne/` | `editConfig.mode: 'row'` + `keepSource` + 工具栏 `insert_edit`/`mark_cancel`/`save` + `proxyConfig.ajax.save` 批量提交 |
| 独立页面 | `views/demoTwo/` | 列表/详情/新增/编辑各自路由；`toolbarConfig.buttons[].routerLink` 跳转；编辑页用 `EditSubmitBtn` 渲染器 |
| 弹窗编辑 | `views/demoThree/` | `components/EditPopup.vue`（`vxe-modal`）+ `DetailsPopup.vue`；`defineExpose({ add, edit })`，`ref.value?.add()` 调用 |
| 抽屉编辑 | `views/demoFour/` | `components/EditDrawer.vue` / `DetailsDrawer.vue`（`vxe-drawer`） |
| 按键编辑 + 详情页 | `views/demoFive/` | 按键触发编辑 + 独立详情页 |

弹窗/抽屉子组件通用范式：`<EditPopup ref="editRef" @save="saveEvent" @add="addEvent" />`，子组件 `defineExpose({ add() {...}, edit(id) {...} })`，父组件 `ref<ComponentInstance<typeof EditPopup>>()` + `editRef.value?.edit(row._id)`；保存成功后 `emit('save')` 让父组件 `$grid.commitProxy('query'/'reload')`。`vxe-form` 用 `v-bind="formOptions"`，`formOptions.data` 用 `XEUtils.clone(defaultData, true)` 初始化/重置。

### 11. 全局扩展与 VxeUI 全局 API

`plugins/vxe/render.ts` 汇总引入 `./table` 与 `./form`；渲染器用 `VxeUI.renderer.add(name, { renderXxx })` 注册（`.tsx`），格式化器用 `VxeUI.formats.add(name, { tableCellFormatMethod })`：

| 名称 | 类型 | 用法 |
| --- | --- | --- |
| `ListSearchBtn` | form 渲染器 | `itemRender: { name: 'ListSearchBtn' }`，输出查询/重置按钮 |
| `DetailsBackBtn` | form 渲染器 | 详情页 `itemRender: { name: 'DetailsBackBtn' }`，`router.back()` |
| `EditSubmitBtn` | form 渲染器 | 编辑页 `itemRender: { name: 'EditSubmitBtn' }`，取消/重置/保存 |
| `MyTableCellLink` | table 渲染器 | `cellRender: { name: 'MyTableCellLink' }` 的自定义渲染示例 |
| `FormatDateDefault` | 格式化器 | 列 `formatter: 'FormatDateDefault'`（`yyyy-MM-dd`，空值 `-`） |
| `FormatDateTime` | 格式化器 | 列 `formatter: 'FormatDateTime'`（`yyyy-MM-dd HH:mm:ss`，空值 `-`） |

内置渲染器名（无需注册）：`VxeInput`、`VxeNumberInput`、`VxeDatePicker`、`VxeTextarea`、`VxePasswordInput`。扩展机制详见 `references/guide-extend.md`。

`VxeUI` 全局 API 在模板中的调用点：

| API | 典型用途 |
| --- | --- |
| `VxeUI.modal.message` / `modal.confirm` | 操作成功提示、删除/批量保存前确认（配置里 `deleteSuccess`/`saveSuccess` 已兜底部分） |
| `VxeUI.loading.open/close` | 退出登录、切换角色、登录/注册等异步过程 |
| `VxeUI.permission.checkVisible` | 路由守卫、`editConfig.enabled`、`v-if`、`:readonly` |
| `VxeUI.setConfig` | 全局默认参数与 `permissionMethod`（`plugins/vxe/config.ts`） |
| `VxeUI.setTheme` / `setLanguage` / `setI18n` | 主题/语言切换（`store/app.ts` 顶层初始化 + action；`i18n/index.ts` 注册英文包） |
| `VxeUI.color.lighten/darken` | 主色派生 CSS 变量 `--vxe-ui-font-primary-*` |
| `VxeUI.renderer.add` / `formats.add` / `use` | 渲染器、格式化器、官方插件注册 |

### 12. 状态管理速查

| Store | 关键内容 |
| --- | --- |
| `store/user.ts` | `token`/`refreshToken`（localStorage `TOKEN`/`REFRESH_TOKEN`）、`userInfo`、`userTabs`/`activeUserTab`；getters：`loginStatus`、`userRoleLevel`、`routeConfigList`、`routeTreeList`、`menuTreeList`、`menuAllTreeList`、`menuNameMaps`、`defaultHomeMenu`、`routePermissionCodeList`、`tabRouteNameList`；actions：`loginServer`、`logoutServer`、`initServer`、`setToken`、`clearToken`/`clearUserInfo`/`clearLogin`、`updateUserInfo`、`changeUserRole`、`clearUserTabs`/`updateUserTabs`/`removeUserTab`/`clearUserTab` |
| `store/app.ts` | `theme`、`primaryColor`、`componentsSize`、`language`、`collapseAside`、`apiAdminUrl`、`isTabsCache`、`pageKey`；外观项从 localStorage 恢复（`APP_THEME`/`VXE_DOCS_PRIMARY_COLOR`/`VXE_DOCS_COMPONENTS_SIZE`/`APP_LANGUAGE`）；actions：`setTheme`、`setPrimaryColor`、`setComponentsSize`、`setLanguage`、`setTabsCache`、`setCollapseAside`、`toggleCollapseAside`、`reloadPage`、`updatePageTitle` |

## 强制规则（生成代码前逐条自检）

1. **先读再写**：涉及 vxe 组件时先读 `references/<组件>.md` 的 API 表；涉及架构/布局/权限/接口约定时读本指南；涉及全局扩展读 `references/guide-extend.md`、权限 API 读 `references/guide-permission.md`、全局参数读 `references/guide-config.md`。
2. **不动态 addRoute、不硬编码权限清单**：路由写进 `router/config.ts`，权限码只来自后端 `routeList`；新增页面必须同步后端 `admin_route` 种子数据。
3. **页面结构固定**：业务页面一律 `<PageView>` 包裹；列表页一律 `<vxe-grid v-bind="gridOptions">` 配置式写法；`gridOptions` 用 `reactive<VxeGridProps<VO>>`，`gridRef` 用 `ref<VxeGridInstance<VO>>()`，类型从 `vxe-table` 导入。
4. **权限三选一，不重复判断**：模板属性用 `permission-code`，配置对象用 `permissionCode`，逻辑值/分支用 `VxeUI.permission.checkVisible`；多个码用 `|`（OR），`permissionMethod` 只处理单个 code。
5. **只写成功分支**：不在页面重复弹 HTTP 业务错误；删除/批量保存前用 `VxeUI.modal.confirm`，成功提示优先依赖 `setConfig` 的 `saveSuccess`/`deleteSuccess` 或 `VxeUI.modal.message`。
6. **接口约定**：`src/api/xxx.ts` 用 `requestAjax`，URL 前缀 `/adminapi/api/pub/admin/...`，函数命名 `getPubAdminXxx`/`postPubAdminXxx`/`deletePubAdminXxx`，分页参数走 path、查询条件走 query、排序拼 `orderBy`。
7. **全局注册克制**：只有 `PageView` 全局注册；其余组件局部 import；注册类文件必须经 `main.ts` → `plugins/index.ts` 链路引入。
8. **缓存一致**：使用页签缓存时保证 `RouteLayout` 的 `name` 与 `tabRouteNameList` 的存在；切换角色必须 `clearUserTabs()` 并重新 `updateUserInfo()`。
9. **配置值 camelCase、模板 kebab-case**：`setConfig` 与 `gridOptions` 用 camelCase，模板属性用 kebab-case；`status` 用 `error` 不用 `danger`，图标用 `vxe-icon-*`。
10. **代码风格**：2 空格、单引号、无分号、`<script lang="ts" setup>`、无尾逗号、箭头函数参数带括号；提交前 `pnpm lint:es`，修复用 `pnpm esfix`。

## 常见误用

| 误用 | 正确做法 |
| --- | --- |
| 用 `router.addRoute` 按后端菜单动态注册路由 | 路由静态写 `router/config.ts`，权限靠 `checkVisible(to.name)` + `permission-code` |
| 在前端维护一份权限码常量表 | 码表来自 `userStore.routePermissionCodeList`（后端 `routeList`） |
| 认为 `permissionMethod` 收到的是 `'a|b'` 整个字符串 | 内核按 `|` 拆分后逐个传入，`checkVisible` 是 OR 语义 |
| 对已有 `permission-code` 的按钮再加 `v-if="checkVisible(...)"` | 组件内部已自动校验，重复判断多余；分支渲染才用 JS 校验 |
| 在页面里重复弹 `data.msg` 错误 | `api/http.ts` 响应拦截已全局兜底，页面只处理成功分支 |
| 把 `ECharts`/`SystemSetting` 用 `app.component` 全局注册 | 它们是局部组件，在需要的页面 import |
| `PageView` 之外再套一层带 padding 的容器 | `PageView` 已有 `padding`/`background` 控制，避免双重内边距 |
| 切换角色后保留旧页签 | `changeUserRole` 必须清页签并重新拉用户信息 |
| 分页参数放 query、排序参数单独传对象 | 分页走 path `/list/page/${pageSize}/${currentPage}`，排序拼 `orderBy=field|asc,...` |
| 页面 `height` 用固定像素 | 与 `PageView` 配合用 `height: '100%'` |
| 直接操作 DOM 绕过组件能力 | 用 `gridRef.value?.commitProxy('query')` / `remove` 等实例方法 |
| 新增模块只加前端路由不同步后端 | 同步 `vxe-admin-node/src/api/reset.ts` 的 `admin_route`（menu 用 routeName，action 用 code） |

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
