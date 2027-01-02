---
name: vxe-ui-v3
description: 基于 vxe-pc-ui 3.x（Vue 2，配套 vxe-table / vxe-gantt / vxe-design）编写组件代码，覆盖 72 个组件：vxe-alert、vxe-anchor、vxe-avatar、vxe-backtop、vxe-badge、vxe-breadcrumb、vxe-button、vxe-calendar、vxe-card、vxe-carousel、vxe-cascader、vxe-checkbox、vxe-collapse、vxe-color-picker、vxe-context-menu、vxe-countdown、vxe-date-picker、vxe-divider、vxe-drawer、vxe-empty、vxe-form、vxe-form-design、vxe-flow-design、vxe-grid、vxe-gantt、vxe-icon、vxe-icon-picker、vxe-image、vxe-image-group、vxe-image-preview、vxe-input、vxe-layout、vxe-link、vxe-list、vxe-list-design、vxe-loading、vxe-menu、vxe-modal、vxe-notice-bar、vxe-number-input、vxe-pager、vxe-password-input、vxe-print、vxe-progress、vxe-pulldown、vxe-radio、vxe-rate、vxe-result、vxe-row、vxe-scrollbar、vxe-segmented、vxe-select、vxe-slider、vxe-space、vxe-splitter、vxe-steps、vxe-switch、vxe-table、vxe-table-select、vxe-tabs、vxe-tag、vxe-text、vxe-text-ellipsis、vxe-textarea、vxe-timeline、vxe-tip、vxe-toolbar、vxe-tooltip、vxe-tree、vxe-tree-select、vxe-upload、vxe-watermark；另含 6 个全局功能指南（guide-config 全局参数/主题/滚动条/z-index、guide-i18n 国际化翻译、guide-icon 全局图标、guide-permission 权限码、guide-extend 全局格式化/校验/命令/菜单/拦截器/渲染器、guide-admin-template 后台管理系统模板）、6 个企业扩展插件示例（vxe-table/vxe-grid/vxe-gantt 内的「扩展插件（企业版）」章节，收录单元格区域扩展、透视表、组合筛选、复杂输入筛选、下拉文本框编辑、甘特图扩展）与 9 个官方扩展插件示例（table/grid/form/button/icon-picker/toolbar 等组件内的「扩展插件（官方）」章节，收录第三方 iconfont 图标、导出 PDF、导入/导出 XLSX、右键菜单、渲染 ant-design-vue 组件、轻量级图表、渲染 element 组件、渲染 wangEditor 富文本、数据校验，目录名 other-iconfont、plugin-export-pdf、plugin-export-xlsx、plugin-menu、plugin-render-antd、plugin-render-chart、plugin-render-element、plugin-render-wangeditor、plugin-validator）。当用户要求使用这些 vxe-* 组件创建或修改 UI 代码（属性、事件、插槽、方法、配置式 options），或要求调整 vxe 全局参数、主题、国际化、图标、权限、全局扩展功能，或搭建/改造 vxe 后台管理框架（vxe-admin-template：Vue 2 Options API 启动注册、三层布局、PageView 页面外壳、keep-alive 页签缓存、Vuex routeList 权限体系、vxe-grid 标准增删改查页面、接口约定与新增业务模块）时使用。不适用于本技能未列出的组件、v4（Vue 3）版本（改用 vxe-ui-v4 技能包），以及未收录的其他扩展插件（仅提供安装指南的插件与范围外插件）。
---

# vxe-ui-v3 组件库技能

基于 vxe-pc-ui 3.x（Vue 2）的组件代码生成技能，以 3.22.4 为参考版本，兼容 3.x 系列更早次版本。依赖参考版本：`vxe-pc-ui ~3.22.4`、`vxe-table ~3.26.18`、`vxe-gantt ~3.10.2`、`vxe-design ~3.0.3`、`vue 2.6.14`、`xe-utils ^4.4.2`。

## 工作流程

1. **定位组件**：根据用户需求确定组件短名，查下方 References 表。子组件归入主组件文件，映射关系：
   - button ← button-group；select ← option、optgroup；checkbox ← checkbox-group、checkbox-button；radio ← radio-group、radio-button；form ← form-item、form-group；date-picker ← date-range-picker、date-panel；tabs ← tab-pane；anchor ← anchor-link；breadcrumb ← breadcrumb-item；carousel ← carousel-item；collapse ← collapse-pane；row ← col；layout ← layout-container、layout-aside、layout-header、layout-body、layout-footer；print ← print-page-break；splitter ← splitter-panel；steps ← step-item；timeline ← timeline-item；table ← column、colgroup；form-design ← form-view；list-design ← list-view；flow-design ← flow-view。
   - modal 的全局方法 `VxeUI.modal.open/alert/confirm/message/notification` 不是独立 API 表组件，用法写在 modal.md 正文。
   - image、image-group、image-preview 各自独立成文件；toolbar 独立成文件（vxe-table 内置）。
2. **定位全局功能**：需求不落在单一组件上时查「全局功能指南」表——全局参数/主题/滚动条/z-index 读 `references/guide-config.md`；国际化/翻译读 `references/guide-i18n.md`；全局图标替换读 `references/guide-icon.md`；权限码读 `references/guide-permission.md`；全局格式化/校验/命令/菜单/拦截器/渲染器读 `references/guide-extend.md`；后台管理系统模板（vxe-admin-template 的启动注册、三层布局、PageView、keep-alive 页签缓存、routeList 权限体系、vxe-grid 标准 CRUD 页面、HTTP 拦截与新增业务模块流程）读 `references/guide-admin-template.md`。
3. **加载文档**：读取对应 `references/<组件>.md` 或 `references/guide-*.md`，重点看「最小示例」「关键用法模式」「API」表。table/grid/gantt 含「扩展插件（企业版）」章节（单元格区域扩展、透视表、组合筛选、复杂输入筛选、下拉文本框编辑、甘特图扩展）；table/grid/form/button/icon-picker/toolbar 等组件含「扩展插件（官方）」章节（第三方 iconfont 图标、导出 PDF、导入/导出 XLSX、右键菜单、渲染 ant-design-vue 组件、轻量级图表、渲染 element 组件、渲染 wangEditor 富文本、数据校验，v4 另含 form-design 渲染器插件示例），插件需求优先读取对应插件章节。
4. **核对版本**：确认目标项目为 Vue 2 + vxe-pc-ui 3.x。若目标项目是 Vue 3 / vxe-pc-ui 4.x，停止生成并提示改用 vxe-ui-v4 技能包，禁止混写两版语法。
5. **生成代码**：按「关键用法模式」改写为可运行代码，遵循「全局约定」（kebab-case 模板、Vue.extend Options API、类型导入、status/size 值域、图标前缀）。
6. **自检**：核对所用 vxe 组件的 Props/Methods/Events/Slots 均在 API 表白名单内；模板 kebab-case；无编造 vxe API；代码风格 2 空格、单引号、无分号。

### API 白名单（vxe 组件强制）

- 使用 vxe 组件时，只能使用 references/<组件>.md「## API」表中列出的 Props、Methods、Events、Slots，禁止猜测 vxe API、禁止套用其他 vxe 组件的 API。
- 不通过直接操作 DOM 绕过 vxe 组件自身已提供的功能；非 vxe 部分的常规 DOM/JS 处理不受此限。
- 本技能提供的是 vxe 组件使用能力，不限制其他组件库或原生 HTML 的使用：vxe 组件可与其他组件库在同一项目中共存，其他库的 API 不受本白名单约束。
- API 表路径中 `.` 表示对象嵌套（如 `popupConfig.placement`），`[]` 表示数组项（如 `options[].content`）。
- 示例与 API 表冲突时，以示例为准，并在该文件「已知差异」标注。

### 核心原则

- 配置式组件（grid、table、form、tabs 等）优先用 `options`/`v-bind` 配置对象写法；简单交互用模板式写法。
- 类型从对应包导入：vxe-pc-ui 组件用 `vxe-pc-ui`，table/grid/toolbar 用 `vxe-table`，gantt 用 `vxe-gantt`，design 用 `vxe-design`。避免无必要的 `any`。
- 响应式状态用 Vue 2 Options API（`data`/`methods`/`computed`）；组件实例通过 `this.$refs.xxx` 获取。
- 数据量大时优先虚拟滚动/虚拟列表配置，而非一次性渲染。

## 安装与导入

依赖参考版本（以 3.22.4 为参考版本；package.json 官方建议用 `~` 锁定次版本，将 `^` 改成 `~` 避免自动升级，`xe-utils` 按官方声明保留 `^`）：

```json
{
  "vxe-pc-ui": "~3.22.4",
  "vxe-table": "~3.26.18",
  "vxe-gantt": "~3.10.2",
  "vxe-design": "~3.0.3",
  "vue": "2.6.14",
  "xe-utils": "^4.4.2"
}
```

### 全局注册

```shell
npm install vxe-pc-ui vxe-table
# 需要甘特图（依赖 vxe-table v3.24+）
npm install vxe-gantt
# 需要设计器（表单设计器/列表设计器；vxe-design 包同时导出流程设计器 VxeFlowDesign/VxeFlowView，本技能包未收录其示例数据）
npm install vxe-design
```

```javascript
import Vue from 'vue'
import VxeUIBase from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'

import VxeUITable from 'vxe-table'
import 'vxe-table/lib/style.css'

Vue.use(VxeUIBase)
Vue.use(VxeUITable)
```

官方甘特图/设计器安装页对 vxe-gantt/vxe-design 样式同样用 `lib/style.css`，并分别 `Vue.use(VxeUIGantt)` / `Vue.use(VxeUIDesign)` 注册。可用 `console.log(\`UI=${VxeUI.uiVersion} Table=${VxeUI.tableVersion} Gantt=${VxeUI.ganttVersion} Design=${VxeUI.designVersion}\`)` 打印各库版本号。仅表格安装（`npm install vxe-table @vxe-ui/core`）依赖 core 核心库，不包含任何 UI 基础组件，不能使用高级功能；需要注意 core 和 vxe-pc-ui 不能同时安装，vxe-pc-ui 本身已包含 core，两者二选一即可。TS 项目可改装 `vxe-pc-ui` 代替 `@vxe-ui/core` 获得类型提示（两者二选一，安装后自动加载类型，本身不导入任何 UI 组件代码）。

### 按需引入

v3 官方按需加载基于 webpack 的 `babel-plugin-import` 插件：

```javascript
// 修改文件 babel.config.js

// ...
plugins: [
  ['import', { libraryName: 'vxe-pc-ui', style: true }, 'vxe-pc-ui'],
  ['import', { libraryName: 'vxe-table', style: true }, 'vxe-table']
]
// ...
```

按需加载不带语言包和主题，需手动导入主题变量与语言包：

```javascript
import 'vxe-pc-ui/styles/cssvar.scss'
import 'vxe-table/styles/cssvar.scss'
import zhCN from 'vxe-pc-ui/lib/language/zh-CN'
VxeUI.setI18n('zh-CN', zhCN)
VxeUI.setLanguage('zh-CN')
```

全局使用方式：官方示例定义注册函数（如 `function lazyVxeUI (app) { app.use(VxeAlert); /* ... */ }`）后 `Vue.use(lazyVxeUI)`；局部手动导入方式：模板中显性导入的组件无需注册，配置式（未在模板显性导入）的组件需逐个 `VxeUI.component(VxeXxx)` 注册。设计器按需引入从 `vxe-design` 导入 `VxeFlowDesign/VxeFlowView/VxeFormDesign/VxeFormView/VxeListDesign/VxeListView` 并逐个 `VxeUI.component(...)` 注册，主题变量用 `vxe-design/styles/cssvar.scss`。

### CDN

引入锁定版本的 JS/CSS（官方 CDN 示例；CDN 场景组件标签与属性一律 kebab-case；注意 CSS 文件名是 `style.mini.css`）：

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/vxe-pc-ui@3.22.4/lib/style.mini.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/vxe-table@3.26.18/lib/style.mini.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/vxe-gantt@3.10.2/lib/style.mini.css">
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/vxe-design@3.0.3/lib/style.mini.css">
<script src="https://cdn.jsdelivr.net/npm/vue@2.6.14/dist/vue.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/xe-utils/lib/index.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/vxe-pc-ui@3.22.4/lib/index.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/vxe-table@3.26.18/lib/index.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/vxe-gantt@3.10.2/lib/index.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/vxe-design@3.0.3/lib/index.umd.min.js"></script>
```

UMD 全局对象为 `VxeUIBase`（vxe-pc-ui）、`VxeUITable`（vxe-table）、`VxeUIGantt`（vxe-gantt）、`VxeUIDesign`（vxe-design），`VxeUI` 全局实例可直接使用（如 `VxeUI.setConfig`、`VxeUI.modal.message`）；挂载用 Vue 2 写法 `new Vue(App).$mount('#app')`（按需取用各库脚本）。生产环境务必锁定依赖版本号，建议将静态资源自托管以降低外部 CDN 可用性风险。

## 全局约定

- **模板命名**：一律 kebab-case（`<vxe-button>`、`prefix-icon`、`show-overflow`）；SFC 中 camelCase 也有效，CDN 场景必须 kebab-case。全局方法参数相反，一律 camelCase（`showConfirmButton`、`useHtml`）。
- **类型导入**：`VxeXxxProps`、`VxeXxxInstance`、`VxeXxxPropTypes.Options` 等，从对应包导入。
- **status 值域**：`primary/success/info/warning/error`（危险语义用 `error` 不用 `danger`）；个别组件值域更窄，以 API 表「可选值」列为准。
- **size 值域**：`xlarge/large/default/medium/small/mini`。
- **图标**：用 `vxe-icon-*` 前缀类名。
- **代码风格**：2 空格缩进、单引号、无分号，与官方示例一致。v3 示例用纯 JS（`Vue.extend` + Options API + `new Vue(App).$mount('#app')`），组件实例通过 `this.$refs.xxx` 获取；官方 `<script lang="jsx">` 演示原样保留；禁止 `<script setup>`、Composition API、TS 类型标注与 `import Vue`。
- **v-model**：Vue 2 的 `v-model` 绑定 `value` prop（如 tabs 的 `value`），不是 v4 的 `model-value`。

## 常见误用

| 误用 | 正确做法 |
| --- | --- |
| v4 语法（`<script setup>`、Composition API、`createApp`）写入 v3 项目 | v3 用 `Vue.extend` + Options API，挂载用 `new Vue(App).$mount('#app')` |
| 危险按钮用 `status="danger"` | 用 `status="error"` |
| 模板写 camelCase 属性（CDN 场景） | 模板一律 kebab-case |
| 猜测未列出的 vxe API / 套用其他 vxe 组件的 API / 操作 DOM 绕过 vxe 组件功能 | 只用 API 表白名单内项，不通过 DOM 绕过 vxe 组件自身功能（非 vxe 部分不受限）；不限制其他组件库共存 |
| table/grid/toolbar 类型从 `vxe-pc-ui` 导入 | table/grid/toolbar 类型从 `vxe-table` 导入，gantt 从 `vxe-gantt`，form-design/list-design/flow-design 从 `vxe-design` 导入 |
| 版本号用 `^` 或 latest | 官方建议用 `~` 锁定次版本更可控（`xe-utils` 例外，按官方声明用 `^`） |
| 大数据量一次性渲染 | 用虚拟滚动/虚拟列表配置 |

## References

读取下方对应文件获取组件的最小示例、关键用法模式与完整 API 表。

| 组件名 | 文件 | 何时读取 |
| --- | --- | --- |
| vxe-alert | references/alert.md | Alert 警告提示：页面提示消息、警告/成功/错误提示框 |
| vxe-anchor | references/anchor.md | Anchor 锚点：页面内锚点导航、滚动监听定位 |
| vxe-avatar | references/avatar.md | Avatar 头像：用户头像、图标/文字头像、徽标计数 |
| vxe-backtop | references/backtop.md | Backtop 回到顶部：页面滚动后回到顶部按钮 |
| vxe-badge | references/badge.md | Badge 徽标：图标/数字右上角徽标计数、小红点 |
| vxe-breadcrumb | references/breadcrumb.md | Breadcrumb 面包屑：页面路径面包屑导航 |
| vxe-button | references/button.md | Button 按钮：按钮、按钮组、下拉按钮、图标/加载/禁用按钮 |
| vxe-calendar | references/calendar.md | Calendar 日历：日历面板、日期展示、日程标记 |
| vxe-card | references/card.md | Card 卡片：卡片容器、标题/操作/内容区块 |
| vxe-carousel | references/carousel.md | Carousel 轮播图：轮播图、走马灯、自动切换 |
| vxe-cascader | references/cascader.md | Cascader 级联选择：级联下拉选择、多级联动 |
| vxe-checkbox | references/checkbox.md | Checkbox 复选框：复选框、复选框组、按钮式复选 |
| vxe-collapse | references/collapse.md | Collapse 折叠面板：折叠面板、手风琴展开收起 |
| vxe-color-picker | references/color-picker.md | ColorPicker 颜色选择：颜色选择器、取色面板 |
| vxe-context-menu | references/context-menu.md | ContextMenu 右键菜单：自定义右键上下文菜单 |
| vxe-countdown | references/countdown.md | Countdown 倒计时：倒计时、动态时间展示 |
| vxe-date-picker | references/date-picker.md | DatePicker 日期选择：日期/日期范围选择器、时间面板 |
| vxe-divider | references/divider.md | Divider 分割线：内容分割线、水平/垂直分割 |
| vxe-drawer | references/drawer.md | Drawer 抽屉：侧边抽屉弹出面板 |
| vxe-empty | references/empty.md | Empty 空状态：列表/页面无数据空状态提示 |
| vxe-form | references/form.md | Form 表单：表单、表单项、表单分组、校验 |
| vxe-form-design | references/form-design.md | FormDesign 表单设计器：表单设计器、低代码表单搭建 |
| vxe-flow-design | references/flow-design.md | FlowDesign 流程设计器：流程图设计器（本版本占位组件，官方 v3 文档无示例与 API 数据） |
| vxe-grid | references/grid.md | Grid 配置式高级表格（表单/工具栏/代理/分页/导出集成） |
| vxe-gantt | references/gantt.md | Gantt 甘特图：甘特图、项目排期、任务条、里程碑 |
| vxe-icon | references/icon.md | Icon 图标：vxe 图标、图标字体展示 |
| vxe-icon-picker | references/icon-picker.md | IconPicker 图标选择：图标选择器面板 |
| vxe-image | references/image.md | Image 图片：图片展示、预览、加载失败占位 |
| vxe-image-group | references/image-group.md | ImageGroup 图片组：图片组、多图排列 |
| vxe-image-preview | references/image-preview.md | ImagePreview 图片预览：图片预览、大图查看 |
| vxe-input | references/input.md | Input 单行输入框：单行文本输入框、可清空/图标输入 |
| vxe-layout | references/layout.md | Layout 页面布局：页面布局容器、aside/header/body/footer |
| vxe-link | references/link.md | Link 链接：文字链接、跳转链接 |
| vxe-list | references/list.md | List 列表：虚拟列表、大数据量列表 |
| vxe-list-design | references/list-design.md | ListDesign 列表设计器：列表设计器、低代码列表搭建 |
| vxe-loading | references/loading.md | Loading 加载中：加载遮罩、加载状态 |
| vxe-menu | references/menu.md | Menu 菜单：导航菜单、菜单项、子菜单 |
| vxe-modal | references/modal.md | Modal 弹窗：模态弹窗、全局 open/alert/confirm/message/notification |
| vxe-notice-bar | references/notice-bar.md | NoticeBar 通知栏：通知栏、公告滚动提示 |
| vxe-number-input | references/number-input.md | NumberInput 数值输入：数值输入框、步进增减 |
| vxe-pager | references/pager.md | Pager 分页：分页器、页码切换 |
| vxe-password-input | references/password-input.md | PasswordInput 密码输入：密码输入框、可见切换 |
| vxe-print | references/print.md | Print 打印：打印区域、分页打印 |
| vxe-progress | references/progress.md | 进度条：展示任务进度，支持线形/环形/仪表盘、条纹动画、不确定进度、自定义文本与点击回调 |
| vxe-pulldown | references/pulldown.md | Pulldown 下拉容器：下拉弹出容器、点击展开面板 |
| vxe-radio | references/radio.md | Radio 单选框：单选框、单选组、按钮式单选 |
| vxe-rate | references/rate.md | Rate 评分：星级评分、打分 |
| vxe-result | references/result.md | Result 结果：操作成功/失败结果页 |
| vxe-row | references/row.md | Row 行 Col 列：栅格布局、Row 行 Col 列划分 |
| vxe-scrollbar | references/scrollbar.md | Scrollbar 滚动条：自定义滚动条容器 |
| vxe-segmented | references/segmented.md | Segmented 分段器：分段控制器、选项切换 |
| vxe-select | references/select.md | Select 下拉框：下拉选择、多选、远程搜索、分组 |
| vxe-slider | references/slider.md | Slider 滑块：滑块、区间选择、刻度 |
| vxe-space | references/space.md | Space 间距：间距布局、元素间隔排列 |
| vxe-splitter | references/splitter.md | Splitter 分割面板：可拖拽分割面板 |
| vxe-steps | references/steps.md | Steps 步骤条：步骤条、流程进度 |
| vxe-switch | references/switch.md | Switch 开关：开关切换、状态切换 |
| vxe-table | references/table.md | Table 表格：数据表格、列定义、排序/筛选/编辑/树/展开 |
| vxe-table-select | references/table-select.md | TableSelect 下拉表格选择：下拉表格选择、表格型下拉 |
| vxe-tabs | references/tabs.md | Tabs 页签：页签切换、选项卡 |
| vxe-tag | references/tag.md | Tag 标签：标签、状态标记、可关闭标签 |
| vxe-text | references/text.md | Text 文本：文本展示、复制、高亮 |
| vxe-text-ellipsis | references/text-ellipsis.md | TextEllipsis 文本溢出省略：文本溢出省略、展开收起 |
| vxe-textarea | references/textarea.md | Textarea 多行文本输入：多行文本输入框、自适应高度 |
| vxe-timeline | references/timeline.md | Timeline 时间轴：时间轴、动态事件 |
| vxe-tip | references/tip.md | Tip 提示：提示说明、信息提示框 |
| vxe-toolbar | references/toolbar.md | Toolbar 工具栏：表格工具栏（vxe-table 内置按钮/工具） |
| vxe-tooltip | references/tooltip.md | Tooltip 文字提示：鼠标悬停文字提示、气泡卡片 |
| vxe-tree | references/tree.md | Tree 树：树形控件、树节点、懒加载 |
| vxe-tree-select | references/tree-select.md | TreeSelect 下拉树选择：下拉树选择、树形下拉 |
| vxe-upload | references/upload.md | Upload 上传：文件上传、拖拽上传、图片上传 |
| vxe-watermark | references/watermark.md | Watermark 水印：水印文字/图片、防截图 |

### 全局功能指南

非单一组件的全局能力，按需读取对应文件：

| 指南 | 文件 | 何时读取 |
| --- | --- | --- |
| guide-config | references/guide-config.md | 全局参数：setConfig 默认参数（含各组件默认值）、全局公共参数（size/zIndex/version/useScrollbar）、主题切换（setTheme 与 CSS 变量改色）、虚拟滚动条、z-index（dom-zindex） |
| guide-i18n | references/guide-i18n.md | 国际化：内置语言包注册与切换（setI18n/setLanguage/getLanguage）、vue-i18n 集成（Vue 2 写法）、字段级翻译（translate）、CDN 语言包 |
| guide-icon | references/guide-icon.md | 全局图标：setIcon 全组件图标映射表替换内置图标 |
| guide-permission | references/guide-permission.md | 权限码：permissionMethod 全局校验、permission-code 属性、VxeUI.permission 的 js 校验 |
| guide-extend | references/guide-extend.md | 全局扩展：formats 格式化、validators 校验器、commands 命令、menus 右键菜单、interceptor 拦截器、renderer 渲染器（table/form/form-design/button/icon-picker） |
| guide-admin-template | references/guide-admin-template.md | 后台管理系统模板（vxe-admin-template v3，Vue 2）：main.js 全局注册与全局调用、三层布局（Login/User/Route）、PageView 页面外壳与局部刷新、Vue 2 keep-alive 页签缓存双模式、Vuex store 与 routeList 权限体系（permissionMethod / routePermissionCodeList / checkVisible / permission-code / 路由守卫 / userRoleLevel）、VxeUI.setConfig 全局参数、axios 拦截与 VUE_APP_ 接口约定、vxe-grid 标准 CRUD 页面、五种交互范式、新增业务模块流程 |
