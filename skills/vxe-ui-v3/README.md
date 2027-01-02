# vxe-ui-v3 组件库技能包

基于 vxe-pc-ui 3.x（Vue 2）的 Agent 技能包，覆盖 72 个组件与 6 个全局功能指南（含后台管理系统模板指南 guide-admin-template，整理 vxe-admin-template v3 的 Vue 2 布局、Vuex 权限体系、页签缓存、CRUD 页面与新增业务模块规则），提供最小示例、关键用法模式与完整 API 表，供 AI 生成可运行的 vxe 组件代码；vxe-table/vxe-grid/vxe-gantt 文件内含「扩展插件（企业版）」章节，收录 单元格区域扩展、透视表、组合筛选、复杂输入筛选、下拉文本框编辑、甘特图扩展 6 个企业扩展插件的官方示例与安装授权说明；table/grid/form/button/icon-picker/toolbar 等文件含「扩展插件（官方）」章节，收录 第三方 iconfont 图标、导出 PDF、导入/导出 XLSX、右键菜单、渲染 ant-design-vue 组件、轻量级图表、渲染 element 组件、渲染 wangEditor 富文本、数据校验 9 个官方扩展插件示例。

以 3.22.4 为参考版本，兼容 3.x 系列更早次版本。依赖参考版本（package.json 官方建议用 `~` 锁定次版本）：`vxe-pc-ui ~3.22.4`、`vxe-table ~3.26.18`、`vxe-gantt ~3.10.2`、`vxe-design ~3.0.3`、`vue 2.6.14`、`xe-utils ^4.4.2`。

## 组件清单

| 组件 | 说明 | 参考文件 |
| --- | --- | --- |
| vxe-alert | Alert 警告提示：页面提示消息、警告/成功/错误提示框 | references/alert.md |
| vxe-anchor | Anchor 锚点：页面内锚点导航、滚动监听定位 | references/anchor.md |
| vxe-avatar | Avatar 头像：用户头像、图标/文字头像、徽标计数 | references/avatar.md |
| vxe-backtop | Backtop 回到顶部：页面滚动后回到顶部按钮 | references/backtop.md |
| vxe-badge | Badge 徽标：图标/数字右上角徽标计数、小红点 | references/badge.md |
| vxe-breadcrumb | Breadcrumb 面包屑：页面路径面包屑导航 | references/breadcrumb.md |
| vxe-button | Button 按钮：按钮、按钮组、下拉按钮、图标/加载/禁用按钮 | references/button.md |
| vxe-calendar | Calendar 日历：日历面板、日期展示、日程标记 | references/calendar.md |
| vxe-card | Card 卡片：卡片容器、标题/操作/内容区块 | references/card.md |
| vxe-carousel | Carousel 轮播图：轮播图、走马灯、自动切换 | references/carousel.md |
| vxe-cascader | Cascader 级联选择：级联下拉选择、多级联动 | references/cascader.md |
| vxe-checkbox | Checkbox 复选框：复选框、复选框组、按钮式复选 | references/checkbox.md |
| vxe-collapse | Collapse 折叠面板：折叠面板、手风琴展开收起 | references/collapse.md |
| vxe-color-picker | ColorPicker 颜色选择：颜色选择器、取色面板 | references/color-picker.md |
| vxe-context-menu | ContextMenu 右键菜单：自定义右键上下文菜单 | references/context-menu.md |
| vxe-countdown | Countdown 倒计时：倒计时、动态时间展示 | references/countdown.md |
| vxe-date-picker | DatePicker 日期选择：日期/日期范围选择器、时间面板 | references/date-picker.md |
| vxe-divider | Divider 分割线：内容分割线、水平/垂直分割 | references/divider.md |
| vxe-drawer | Drawer 抽屉：侧边抽屉弹出面板 | references/drawer.md |
| vxe-empty | Empty 空状态：列表/页面无数据空状态提示 | references/empty.md |
| vxe-form | Form 表单：表单、表单项、表单分组、校验 | references/form.md |
| vxe-form-design | FormDesign 表单设计器：表单设计器、低代码表单搭建 | references/form-design.md |
| vxe-flow-design | FlowDesign 流程设计器：流程图设计器（本版本占位组件，官方 v3 文档无示例与 API 数据） | references/flow-design.md |
| vxe-grid | Grid 配置式高级表格（表单/工具栏/代理/分页/导出集成） | references/grid.md |
| vxe-gantt | Gantt 甘特图：甘特图、项目排期、任务条、里程碑 | references/gantt.md |
| vxe-icon | Icon 图标：vxe 图标、图标字体展示 | references/icon.md |
| vxe-icon-picker | IconPicker 图标选择：图标选择器面板 | references/icon-picker.md |
| vxe-image | Image 图片：图片展示、预览、加载失败占位 | references/image.md |
| vxe-image-group | ImageGroup 图片组：图片组、多图排列 | references/image-group.md |
| vxe-image-preview | ImagePreview 图片预览：图片预览、大图查看 | references/image-preview.md |
| vxe-input | Input 单行输入框：单行文本输入框、可清空/图标输入 | references/input.md |
| vxe-layout | Layout 页面布局：页面布局容器、aside/header/body/footer | references/layout.md |
| vxe-link | Link 链接：文字链接、跳转链接 | references/link.md |
| vxe-list | List 列表：虚拟列表、大数据量列表 | references/list.md |
| vxe-list-design | ListDesign 列表设计器：列表设计器、低代码列表搭建 | references/list-design.md |
| vxe-loading | Loading 加载中：加载遮罩、加载状态 | references/loading.md |
| vxe-menu | Menu 菜单：导航菜单、菜单项、子菜单 | references/menu.md |
| vxe-modal | Modal 弹窗：模态弹窗、全局 open/alert/confirm/message/notification | references/modal.md |
| vxe-notice-bar | NoticeBar 通知栏：通知栏、公告滚动提示 | references/notice-bar.md |
| vxe-number-input | NumberInput 数值输入：数值输入框、步进增减 | references/number-input.md |
| vxe-pager | Pager 分页：分页器、页码切换 | references/pager.md |
| vxe-password-input | PasswordInput 密码输入：密码输入框、可见切换 | references/password-input.md |
| vxe-print | Print 打印：打印区域、分页打印 | references/print.md |
| vxe-progress | 展示进度状态的进度条 | references/progress.md |
| vxe-pulldown | Pulldown 下拉容器：下拉弹出容器、点击展开面板 | references/pulldown.md |
| vxe-radio | Radio 单选框：单选框、单选组、按钮式单选 | references/radio.md |
| vxe-rate | Rate 评分：星级评分、打分 | references/rate.md |
| vxe-result | Result 结果：操作成功/失败结果页 | references/result.md |
| vxe-row | Row 行 Col 列：栅格布局、Row 行 Col 列划分 | references/row.md |
| vxe-scrollbar | Scrollbar 滚动条：自定义滚动条容器 | references/scrollbar.md |
| vxe-segmented | Segmented 分段器：分段控制器、选项切换 | references/segmented.md |
| vxe-select | Select 下拉框：下拉选择、多选、远程搜索、分组 | references/select.md |
| vxe-slider | Slider 滑块：滑块、区间选择、刻度 | references/slider.md |
| vxe-space | Space 间距：间距布局、元素间隔排列 | references/space.md |
| vxe-splitter | Splitter 分割面板：可拖拽分割面板 | references/splitter.md |
| vxe-steps | Steps 步骤条：步骤条、流程进度 | references/steps.md |
| vxe-switch | Switch 开关：开关切换、状态切换 | references/switch.md |
| vxe-table | Table 表格：数据表格、列定义、排序/筛选/编辑/树/展开 | references/table.md |
| vxe-table-select | TableSelect 下拉表格选择：下拉表格选择、表格型下拉 | references/table-select.md |
| vxe-tabs | Tabs 页签：页签切换、选项卡 | references/tabs.md |
| vxe-tag | Tag 标签：标签、状态标记、可关闭标签 | references/tag.md |
| vxe-text | Text 文本：文本展示、复制、高亮 | references/text.md |
| vxe-text-ellipsis | TextEllipsis 文本溢出省略：文本溢出省略、展开收起 | references/text-ellipsis.md |
| vxe-textarea | Textarea 多行文本输入：多行文本输入框、自适应高度 | references/textarea.md |
| vxe-timeline | Timeline 时间轴：时间轴、动态事件 | references/timeline.md |
| vxe-tip | Tip 提示：提示说明、信息提示框 | references/tip.md |
| vxe-toolbar | Toolbar 工具栏：表格工具栏（vxe-table 内置按钮/工具） | references/toolbar.md |
| vxe-tooltip | Tooltip 文字提示：鼠标悬停文字提示、气泡卡片 | references/tooltip.md |
| vxe-tree | Tree 树：树形控件、树节点、懒加载 | references/tree.md |
| vxe-tree-select | TreeSelect 下拉树选择：下拉树选择、树形下拉 | references/tree-select.md |
| vxe-upload | Upload 上传：文件上传、拖拽上传、图片上传 | references/upload.md |
| vxe-watermark | Watermark 水印：水印文字/图片、防截图 | references/watermark.md |

## 全局功能指南

非单一组件的全局能力参考文件：

| 指南 | 说明 | 参考文件 |
| --- | --- | --- |
| guide-config | 全局参数：setConfig 默认参数（含各组件默认值）、全局公共参数（size/zIndex/version/useScrollbar）、主题切换（setTheme 与 CSS 变量改色）、虚拟滚动条、z-index（dom-zindex） | references/guide-config.md |
| guide-i18n | 国际化：内置语言包注册与切换（setI18n/setLanguage/getLanguage）、vue-i18n 集成（Vue 2 写法）、字段级翻译（translate）、CDN 语言包 | references/guide-i18n.md |
| guide-icon | 全局图标：setIcon 全组件图标映射表替换内置图标 | references/guide-icon.md |
| guide-permission | 权限码：permissionMethod 全局校验、permission-code 属性、VxeUI.permission 的 js 校验 | references/guide-permission.md |
| guide-extend | 全局扩展：formats 格式化、validators 校验器、commands 命令、menus 右键菜单、interceptor 拦截器、renderer 渲染器（table/form/form-design/button/icon-picker） | references/guide-extend.md |
| guide-admin-template | 后台管理系统模板（vxe-admin-template v3，Vue 2）：main.js 全局注册、三层布局（Login/User/Route）、PageView、Vue 2 keep-alive 页签缓存、Vuex 与 routeList 权限体系、VxeUI.setConfig 全局参数、axios 拦截与 VUE_APP_ 接口约定、vxe-grid 标准 CRUD 页面、五种交互范式、新增业务模块流程 | references/guide-admin-template.md |

## 使用方式

1. 将本目录（`vxe-ui-v3/`）放入 Agent 技能目录。
2. Agent 加载 `SKILL.md` 作为入口：先定位组件（含子组件归并映射），再读取对应 `references/<组件>.md`；全局功能（参数/主题/国际化/图标/权限/扩展）与后台管理模板（guide-admin-template）读 `references/guide-*.md`。
3. 每个 reference 含 frontmatter（name/description）、最小示例、关键用法模式、完整 API 表、已知差异（如有）；table/grid/gantt 另含「扩展插件（企业版）」章节，相关组件另含「扩展插件（官方）」章节（均置于 API 表之前）。API 表即 vxe 组件 API 的白名单：只用表中列出的 Props/Methods/Events/Slots，禁止猜测或套用其他 vxe 组件的 API，不通过 DOM 绕过 vxe 组件自身功能（非 vxe 部分的常规 DOM/JS 不受限）；不限制其他组件库共存，其他库 API 不受本白名单约束。
4. 生成代码遵循全局约定：模板 kebab-case、类型从对应包导入、status 用 `error` 表危险、size 值域 xlarge/large/default/medium/small/mini、图标 `vxe-icon-*`、2 空格缩进/单引号/无分号。
5. v3 示例为纯 JS + `Vue.extend` + Options API，挂载用 `new Vue(App).$mount('#app')`；禁止混入 v4 的 `<script setup>`/Composition API、TS 类型标注或 `import Vue`。若目标项目是 Vue 3 / vxe-pc-ui 4.x，改用 vxe-ui-v4 技能包。
6. 官方提供 AI Skill 技能包，可在项目中通过 npx 局部或全局导入：安装执行 `npx skills add https://github.com/x-extends/vxe-skills --skill vxe-ui-v3`，更新执行 `npx skills update vxe-ui-v3`；详情查看官方 GitHub 仓库 x-extends/vxe-skills。

## 数据来源

- API 表数据取自官方 API 数据仓库 `xe-api-create/dist/vxe-pc-ui-v3/api/vxe-*.json`，由脚本展开嵌套项、按同层去重生成；说明文案按 i18n `zh-CN.json` → 条目 `desc` → 留空的顺序取值，未编造。版本列保留官方原始值，为空表示官方未提供。
- 示例取自官方文档仓库编译产物 `vxe-ui-docs/v3/dist/example/js/`，按功能归类照抄官方 Demo（纯 JS 版，经 oxfmt 格式化），不重写语法；场景标题与说明参考 `CodeExample.vue` 的 `#tip` 与导航配置。
- 全局功能指南（guide-*.md）内容取自官方文档仓库 `v3/dist/example/js/start/`（config/i18n/i18nCDN/translate/icon/permission/theme/scrollbar/z-index）与 `v3/dist/example/js/global/`（formats/validators/commands/menus/interceptor/renderer），代码块原样提取自官方 `CodeExample.vue`，API 表取自对应 `global/*/api/CodeExample.vue` 与 `config.ts`。
- 企业扩展插件示例取自官方插件文档仓库 `vxe-plugin-docs/v3/dist/example/js/`（extend-cell-area、extend-pivot-table、filters-combination、filters-complex-input、edit-down-textarea、extend-gantt-chart），按插件文档导航整合进 table/grid/gantt 的「扩展插件（企业版）」章节，每插件附安装与授权说明。
- 官方扩展插件与 iconfont 示例取自官方文档仓库 `vxe-ui-docs/other3/dist/example/js/`（other-iconfont、plugin-export-pdf、plugin-export-xlsx、plugin-menu、plugin-render-antd、plugin-render-chart、plugin-render-element、plugin-render-wangeditor、plugin-validator），按官方导航与 i18n 归类整合进 table/grid/form/button/icon-picker/toolbar 的「扩展插件（官方）」章节，安装代码取自各插件 `start/*/NpmInstall.vue`。仅提供安装指南、无示例场景的插件（plugin-render-arco、plugin-render-iview、plugin-render-naive、plugin-render-tdesign、plugin-shortcut-key）不单独收录。
- 安装/按需引入/CDN 信息取自官方文档仓库 `v3/src/views/start/`（useUI/useTable/useGantt/useDesign 安装页）、`v3/package.json` 与官方站点 CDN 示例资源（vxeui.com/resource/useCdn/*.html）。
- 版本数据截至 `vxe-pc-ui ~3.22.4` / `vxe-table ~3.26.18`（2026-12）。

## 已知差异与说明

示例与 API 表冲突时以示例为准。以下为各组件已核实的差异汇总（API 表未列出但示例使用的属性/事件/插槽/方法）：

### vxe-alert

- 官方示例使用 `close` 事件（点击关闭按钮后触发，配合 `v-if` 控制显示隐藏），API Props 表无 Events 章节，以示例为准。
- 官方示例使用 `default`（内容区）、`title`（标题）、`icon`（图标）插槽自定义内容、图标与标题，API 表无 Slots 章节，以示例为准。

### vxe-anchor

- 官方示例使用 `@click` 事件处理链接点击、`@change` 事件处理锚点切换，API 表未列出这两个事件；库组件确实 emit `update:modelValue`、`change`、`click`，以示例为准。
- 官方示例在 `options` 列表项中使用 `children` 字段配置嵌套子级（`{ href, content, children: [...] }`），API 表未列出该字段，以示例为准。

### vxe-backtop

- 官方示例使用 `status` 属性（状态颜色，可选 `primary`、`success`、`info`、`warning`、`error`），API Props 表未列出 `status` 行，以示例为准。
- API Props 表的 `size` 行可选值列被写为状态颜色（`primary, success, info, warning, error`），而官方示例的 `size` 使用尺寸大小（如 `medium`、`small`、`mini`），以示例为准。

### vxe-badge

- 官方示例使用 `text` 属性自定义徽标显示的文字（设置后替代 `count` 显示的数字），API Props 表未列出该属性，以示例为准。
- 官方示例使用默认插槽自定义徽标内容（嵌入图标、按钮），API 表无 Slots 章节，以示例为准。

### vxe-breadcrumb

- 官方示例通过 `vxe-breadcrumb-item` 的默认插槽自定义条目内容（图标与文字组合），API 表未列出该插槽，以示例为准。
- 官方示例的路由链接使用文档站路由名 `StartUIInstall`，技能示例中改为占位路由名 `Home`，实际使用时需替换为项目中真实存在的路由 name。

### vxe-button

- 官方示例使用 `shadow` 属性设置按钮阴影，API 表未列出该属性，以示例为准。
- 官方示例使用 `mouseenter`、`mouseleave`、`contextmenu` 事件（右键菜单场景配合 `VxeUI.contextMenu.openByEvent`），API Events 表仅列出 `click`、`dropdown-click`，以示例为准。
- 下拉按钮手动模式（`trigger="manual"`）示例调用 `openPanel()`、`closePanel()` 方法，API Methods 表仅列出 `focus()`、`blur()`，以示例为准。
- API 表列出 `prefix-tooltip.useHTML`、`suffix-tooltip.useHTML`，官方示例代码中写为 `useHtml`，以示例为准。

### vxe-calendar

- 官方示例使用 `festival-method` 属性自定义节日/假日显示（见 calendar/festivalMethod 示例），API Props 表未列出该属性；库类型 `VxeCalendarPropTypes` 中存在 `festivalMethod?: VxeCalendarPropTypes.FestivalMethod`（`(params) => DateFestivalInfo | null | void`，返回 `{ label, important?, extra? }`），以示例为准。

### vxe-card

- 官方示例使用 `loading` 属性显示加载中状态（加载中示例与可刷新示例均使用 `:loading`），API 表未列出该属性；库类型 `VxeCardPropTypes` 中存在 `loading?: boolean`，以示例为准。

### vxe-carousel

- 官方示例使用 `interval` 属性指定自动切换的时间间隔（`:interval="5000"`、`:interval="8000"`），API 表未列出该属性；库类型 `VxeCarouselPropTypes` 中存在 `interval?: number | string`，以示例为准。

### vxe-cascader

- `show-close-button` 在官方示例（cascader/operBtn/checked/Demo1、cascader/operBtn/close/Demo1、cascader/other/region/Demo1、Demo2）中作为操作按钮使用，API Props 表未列出；组件 TS 类型中存在 `showCloseButton?: VxeCascaderPropTypes.ShowCloseButton`（`boolean`），以示例为准。
- `checkbox-config`、`radio-config` 在官方示例（cascader/checkbox/checkStrictly、cascader/checkbox/trigger、cascader/radio/trigger）中使用，API Props 表未列出这两个属性；组件 TS 类型中存在 `VxeCascaderPropTypes.CheckboxConfig`（`checkStrictly`、`visibleMode`、`visibleMethod`、`checkMode`、`checkMethod`、`trigger`）、`RadioConfig`（`strict`、`visibleMode`、`visibleMethod`、`checkMode`、`checkMethod`、`trigger`），以示例为准。
- 官方 checkbox、radio、search、operBtn 系列示例通过 `tree-config` 的 `transform: true` + `keyField`/`parentField` 使用扁平数据结构；API Props 表中 `tree-config` 类型为 `any` 且仅展开 `slots` 子键，组件 TS 类型中存在 `transform`、`keyField`、`parentField`、`childrenField`、`trigger`、`iconOpen`、`iconClose` 等，以示例为准。
- 官方示例 cascader/base/optionProps/Demo1 监听了 `change` 事件（作用域参数 `{ value, option }`）；API 数据无 Events 章节，组件 TS 类型中存在 `change`、`clear`、`focus`、`blur`、`click`、`visibleChange` 事件，以示例为准。
- `filterable` 在 API 表中的版本记为 4.15.4、`popup-config` 记为 4.7.95，与 v3 版本区间不符，正文未引用这两个版本号。

### vxe-collapse

- 官方示例使用 `expand-config` 属性配置面板展开行为（如 `:expand-config="expandConfig"` 设置 `showIcon: false` 不显示图标），API 表未列出该属性；库类型 `VxeCollapsePropTypes.ExpandConfig` 存在，以示例为准。
- 官方示例使用 `vxe-collapse-pane` 的 `preload` 属性预加载内容，API 表仅在 `options.preload` 列出预加载，未列出面板组件的 `preload` 属性；库类型中存在 `preload?: boolean`，以示例为准。
- 官方配置式示例在 `options` 列表项中使用 `slots: { default: 'defaultN' }` 关联面板上的 `#defaultN` 具名插槽模板，API 表的 options 字段未列出 `slots` 字段，以示例为准。
- 官方示例通过 `vxe-collapse-pane` 的 `#title` 具名插槽自定义标题内容，API 表无 Slots 章节、未列出该插槽，以示例为准。

### vxe-countdown

- 官方示例使用 `@start`、`@end` 事件监听倒计时开始与结束，API 表无 Events 章节，以示例为准。
- 官方示例使用 `prefix-config`、`suffix-config` 属性设置前缀、后缀配置（`content` 文字、`icon` 图标），API Props 表未列出这两个属性，以示例为准。
- 官方示例使用 `#prefix`、`#suffix` 插槽自定义前缀与后缀内容，API Slots 表只列出 `default` 插槽，以示例为准。
- 官方示例 `v-model` 绑定数字毫秒值（如 `40000`），API 表将 `model-value` 类型列为 `string`，以示例为准。

### vxe-drawer

- 官方示例使用 `padding` 属性控制内容区内边距（见 drawer/padding、drawer/iframe 示例，`:padding="false"` 去除内边距），API Props 表未列出该属性；库类型 `VxeDrawerPropTypes` 中存在 `padding?: VxeDrawerPropTypes.Padding`，以示例为准。

### vxe-empty

- 官方示例使用 `status` 属性设置状态颜色（`primary/success/info/warning/error`），API Props 表未列出该属性，以示例为准。
- 官方示例使用默认插槽自定义提示内容，API 表无 Slots 章节，以示例为准。

### vxe-grid

- `columns[].row-group-node`（列属性，设置为分组节点，配合 `aggregate-config` 使用，如 rowGroup/basic/Demo1、rowGroup/groupFields/Demo1、rowGroup/count/Demo1～Demo2、rowGroup/mode/Demo1、rowGroup/checkbox/base/Demo1、rowGroup/radio/base/Demo1 等共 36 个示例）在官方示例中使用，但 API 表未列出；组件 TS 类型的 ColumnPropTypes 中存在对应的 `rowGroupNode?` 列属性，以示例为准。
- `columns[].rowResize`（列属性，行高拖拽触发，如 rowResizable/base/Demo1、rowResizable/rowResize/Demo1、rowResizable/tree/Demo1、base/resizableHeight/Demo1～Demo2、rowResizable/fixed/Demo1 等共 11 个示例）在官方示例中使用，但 API 表未列出（表中仅有 `columns[].resizable` 与 `row-config.resizable`）；组件 TS 类型的 ColumnPropTypes 中存在对应的 `rowResize?` 列属性，以示例为准。

### vxe-gantt

- `columns[].rowResize`（列属性，行高拖拽，如 gantt/base/resizableHeight/Demo1～Demo2、gantt/rowResizable/base/Demo1、gantt/rowResizable/fixed/Demo1 等）在官方示例中使用，但 API 表未列出（表中仅有 `columns[].resizable` 与 `row-config.resizable`）；组件 TS 类型中存在对应的 `rowResize?` 列属性，以示例为准。
- `checkbox-config.showReserveStatus`（分页显示保留选中状态，如 gantt/checkbox/showReserveStatus/Demo1）在官方示例中使用，但 API 表未列出；组件 TS 类型的 CheckboxConfig 中存在对应的 `showReserveStatus?`，以示例为准。
- `task-view-config.scales[].titleFormat`（自定义时间轴标题日期格式，如 gantt/scales/titleFormat/Demo1、gantt/scales/default/Demo2）在官方示例中使用，但 API 表未列出（表中仅有 `titleMethod`）；组件 TS 类型中存在对应的 `titleFormat?`，以示例为准。
- `task-config.typeField`（任务类型字段，如 gantt/subview/inline/Demo1、gantt/other/doubleBar/Demo1～Demo2、gantt/other/multiBar/Demo1～Demo3 等示例中用于标识 milestone/subview 类型）在官方示例中使用，但 API 表未列出；组件 TS 类型中存在对应的 `typeField?`，以示例为准。

### vxe-icon

- 官方示例在图标组件内放置文字内容（如 `<vxe-icon name="home" size="xlarge">特大尺寸</vxe-icon>`，见 `icon/size/Demo1.vue`），API 表无 Slots 章节，以示例为准。

### vxe-image

- 官方示例使用 `show-print-button` 属性（默认显示打印按钮，设置为 `false` 隐藏），API Props 表未列出该属性，以示例为准。

### vxe-image-group

- 官方示例的 `url-list` 也可传入对象数组（默认按 `url` 字段取图片链接），API Props 表类型仅列出 `string[]`，以示例为准。
- 官方示例使用 `show-print-button` 属性（默认显示打印按钮，设置为 `false` 隐藏），API Props 表未列出该属性，以示例为准。

### vxe-image-preview

- 官方示例通过 `VxeUI.previewImage(params)` 方法打开预览（参数为驼峰写法，对应组件的 kebab-case 属性，如 `urlList`、`activeIndex`、`urlField`、`maskClosable`、`showPrintButton`、`showDownloadButton`），API 表无 Methods 章节且未列出该方法，以示例为准。
- 官方示例通过 `previewImage` 的 `events` 参数传入 `change`、`rotate` 事件监听，API 表仅将其列为组件事件，以示例为准。

### vxe-layout

- 官方示例使用 `:backtop-config="{ status: 'primary' }"` 设置回到顶部按钮的状态颜色，API 表的 `backtop-config` 未列出 `status` 子项（`size` 子项的可选值栏混入了 status 枚举值）；库类型 `VxeLayoutBodyPropTypes.BacktopConfig extends Omit<VxeBacktopProps, 'target'>`，而 `VxeBacktopProps` 同时包含 `status` 与 `size` 属性，以示例为准。

### vxe-link

- 官方示例使用 `#icon` 插槽自定义链接图标，API Slots 表仅列出 `default`，以示例为准。
- 官方示例使用 `click` 事件（类型为 `VxeLinkEvents.Click`），API 表未列出 Events 分组，以示例为准。

### vxe-list

- `max-height`（列表最大高度，如 list/base/maxHeight/Demo1）、`show-seq`（显示行序号，如 list/base/showSeq/Demo1）、`row-config.isCurrent` 与 `row-config.currentMethod`（当前行，如 list/current/base/Demo1、list/current/currentMethod/Demo1、list/menu/* 多个示例）、`drag-config.icon`（自定义拖拽按钮图标，如 list/drag/icon/Demo1）在官方示例中使用，但 API Props 表未列出；组件 TS 类型中存在对应的 `maxHeight?`、`showSeq?`、`isCurrent?`、`currentMethod?`、`icon?`，以示例为准。
- 官方示例中复选/单选的双向绑定使用 Vue 2 的 `.sync` 写法（`:check-row-keys.sync`、`:check-row-key.sync`），与 API 表「支持双向同步」的说明一致。

### vxe-loading

- 官方示例使用 `show-icon` 属性控制是否显示加载图标（设为 `false` 时显示默认加载动画），API Props 表未列出该属性，以示例为准。
- 官方示例使用 `#icon`、`#text` 插槽分别自定义加载图标与提示文字，API 表无 Slots 章节，以示例为准。
- 官方示例使用 `#default` 插槽完全自定义加载内容（图片 + 提示文字），API 表无 Slots 章节，以示例为准。
- 官方示例 `status` 使用 `default`、`primary` 值，API 表可选值列为 `info/success/warning/error/loading`，以示例为准。

### vxe-notice-bar

- 官方示例使用 `content` 属性设置滚动内容（长文本公告），API Props 表未列出该属性，以示例为准。

### vxe-number-input

- 官方示例使用 `size` 属性设置尺寸（`xlarge/large/default/medium/small/mini`），API Props 表未列出该属性，以示例为准。
- 官方示例中 `number-input\amount\controls\Demo3`、`number-input\number\controls\Demo4` 的 placeholder 文案「关闭鼠标滚轮」与其配置（`enabled: false` 全部关闭）不符，正文按实际配置写为「关闭全部控制」。

### vxe-password-input

- 官方示例使用 `size` 属性设置尺寸（`xlarge/large/default/medium/small/mini`），API Props 表未列出该属性，以示例为准。

### vxe-pulldown

- 官方示例（pulldown/events/Demo1）监听 `@click` 事件（处理器类型 `VxePulldownEvents.Click`），API Events 章节仅列出 `option-click`、`show-panel`、`hide-panel`、`visible-change`；组件 TS 类型 `VxePulldownEmits` 中包含 `'click'`，以示例为准。

### vxe-rate

- 官方示例使用 `readonly` 属性设置只读状态，API Props 表未列出该属性，以示例为准。
- 官方示例使用 `status` 属性设置状态颜色（`primary/success/info/warning/error`），API Props 表未列出该属性，以示例为准。
- 官方示例使用 `change` 评分事件（回调参数为 `VxeRateDefines.RateEventParams & { value: number }`），API 表无 Events 章节，以示例为准。

### vxe-row

- 官方示例使用数组形式 `:gutter="[10, 10]"` 同时设置左右与上下间距（配合 `wrap` 换行使用），API 表的 `gutter` 类型仅列出 `number | string`；库类型 `Gutter = string | number | (string | number)[]`，以示例为准。

### vxe-segmented

- 官方示例使用 `size` 属性（尺寸大小，如 `medium`、`small`、`mini`），API Props 表未列出该属性，以示例为准。
- 官方示例的默认插槽使用作用域参数 `option`（含 `iconName` 等自定义字段），API 表 Slots 章节未描述插槽作用域内容，以示例为准。

### vxe-select

- v3 的 API 表中 v-model 绑定值属性名为 `value`（v4 为 `model-value`），模板中 `v-model` 用法不变。
- 其余属性、事件、方法与 v4 一致，仅版本号为 3.x 系列（如 `show-radio` 为 3.14.18、`popup-config` 为 3.11.0）。
- 已废弃属性同 v4：`filter-method`、`remote-method`、`scroll-y`、`option-id`、`option-key`、`placement`、`transfer`、`z-index`，新代码不要使用。

### vxe-space

- 官方示例使用 `fill` 属性设置子项填充铺满（`space/fill/Demo1.vue` 的 `:fill="isFill"`、`space/itemWidth/Demo2.vue` 的 `fill`），API Props 表未列出该属性，以示例为准。

### vxe-splitter

- 官方示例的 items 配置写法通过 `items[].slots` 关联命名插槽放置面板内容（如 `{ name: '1', width: 100, slots: { default: 'leftContent' } }`），API Props 表仅列出 `items[].name`、`items[].width`、`items[].height`、`items[].minWidth`、`items[].minHeight`，未列出 `items[].slots`，以示例为准。

### vxe-steps

- 官方示例使用 `v-model` 绑定当前进度，API 表未列出该属性；库类型 `VxeStepsPropTypes` 中存在 `modelValue?: string | number | null`，以示例为准。
- 官方示例在 `options` 列表项中附加 `status` 字段（如 `status: 'error'`、`status: 'finish'`）设置单个步骤的状态颜色，API 表的 `options` 类型仅列出 `{ title, content }[]`；子组件 `vxe-step-item` 存在 `status` 属性，以示例为准。

### vxe-table

- `columns[].row-group-node`（列属性，设置为分组节点，配合 `aggregate-config` 使用，如 rowGroup/basic/Demo1、rowGroup/count/Demo1～Demo2、rowGroup/groupFields/Demo1、rowGroup/handleSet/Demo1、rowGroup/spanMethod/Demo1、rowGroup/template/groupContent/Demo1、rowGroup/template/groupValues/Demo1、rowGroup/total/Demo1～Demo2 共 10 个示例）在官方示例中使用，但 API 表未列出；组件 TS 类型的 ColumnPropTypes 中存在对应的 `rowGroupNode?` 列属性，以示例为准。

### vxe-table-select

- 顶层 `loading`（按钮加载中）、`remote`、`remote-config` 在官方示例（table-select/base/loading/Demo1、table-select/remote/autoLoad/Demo1）中使用，API Props 表未列出这三个属性；组件 TS 类型中存在 `loading?: VxeTableSelectPropTypes.Loading`、`remote?: VxeTableSelectPropTypes.Remote`、`remoteConfig?: VxeTableSelectPropTypes.RemoteConfig`（含 `queryMethod`），以示例为准。
- 官方 proxy/pager 的 tip 文案写「多加一个分页配置项 page-config」，但示例与 API 表实际均为 `grid-config.pager-config`，正文以示例为准写作 pager-config。
- API 数据无 Slots/Methods 章节；Events 为 `change`、`clear`、`blur`、`focus`、`visible-change`（3.21.27）、`page-change`（3.4.26）、`form-submit`（3.4.26）、`form-reset`（3.4.26）。
- `grid-config` 的组件 TS 类型定义为 `Omit<VxeGridProps, 'data' | 'height' | 'maxHeight' | 'minHeight' | 'size'>`，即继承 vxe-grid 的全部配置（API 表已展开 grid-config 子键）；`filterable`、`filter-config` 自 3.20.17 起提供。

### vxe-tag

- 官方示例使用 `loading` 属性显示加载中状态（可与 `status`、`icon` 组合使用），API Props 表未列出该属性，以示例为准。

### vxe-text

- 官方示例使用 `copy-config.status` 设置复制按钮的状态颜色，API 表的 `copy-config` 子项只列出 `icon`、`showMessage`、`layout`、`trigger`，以示例为准。

### vxe-tooltip

- 官方示例（tooltip/style/Demo2）使用 `#content` 插槽自定义提示内容，API Slots 章节仅列出 `default` 插槽；组件 TS 类型 `VxeTooltipSlots` 中同时存在 `default` 与 `content`（参数均为 `DefaultSlotParams`），以示例为准。

### vxe-tree

- `loading`（加载中状态）与 `loading-config.icon`、`loading-config.text`（加载配置，如 tree/base/loading/Demo1～Demo3）在官方示例中使用，但 API Props 表未列出（表中仅有 loading 插槽）；组件 TS 类型中存在对应的 `loading?`、`loadingConfig?`，以示例为准。
- `drag-config.icon`（自定义拖拽按钮图标，如 tree/drag/icon/Demo1）在官方示例中使用，但 API Props 表未列出；组件 TS 类型的 DragConfig 中存在对应的 `icon?`，以示例为准。
- API Props 表中复选框配置为 `checkbox-config.strict`（严格模式），与官方示例不符：示例（tree/checkbox/checkStrictly/Demo1）与组件 TS 类型的 CheckboxConfig 均使用 `checkStrictly`（TS 类型中 `strict` 属于 RadioConfig），以示例为准。
- `footer` 插槽（自定义树底部区域，如 tree/template/footer/Demo1）在官方示例中使用，但 API Slots 表未列出；组件 TS 类型中存在对应的 `footer?` 插槽，以示例为准。
- `tooltip-config.enterable`（是否允许鼠标进入提示框内，如 tree/tooltip/enterable/Demo1）在官方示例中使用，但 API Props 表未列出；组件 TS 类型中存在对应的 `enterable?`，以示例为准。

### vxe-tree-select

- `loading`（组件属性，如 tree-select/base/loading/Demo1）、`tree-config.loading`（tree-select/base/loading/Demo2）、`show-close-button`（tree-select/operBtn/all/Demo1、tree-select/operBtn/checked/Demo1、tree-select/other/region/Demo2 等）、`remote` 与 `remote-config`（tree-select/remote/autoLoad/Demo1）在官方示例中使用，但 API Props 表未列出；组件 TS 类型中存在对应的 `loading?`、`showCloseButton?`、`remote?`、`remoteConfig?`（含 `queryMethod`），以示例为准。
- API 表列出 `checkbox-config.strict`，但官方示例（tree-select/checkbox/checkStrictly/Demo1）与组件 TS 类型 `VxeTreePropTypes.CheckboxConfig.checkStrictly` 均使用 `checkStrictly`，以示例为准。
- 官方 search/filterMethod 的 tip 文案写作「通过 [tree-method] 自定义过滤方法」，示例实际使用 `filter-config.filter-method`（API 表已列出），以示例为准。

### vxe-upload

- `mode`（文件/图片模式，组件 TS 类型 `VxeUploadPropTypes.Mode = null | '' | 'all' | 'image'`）、`url-args`（URL 模式自动拼接参数）、`drag-sort`（拖拽调整顺序）、`show-submit-button`（显示提交按钮）在官方示例中大量使用（如 upload/image/base、upload/file/urlMode/Demo1、upload/file/dragSort、upload/file/manualSubmit/Demo2），但 API Props 表未列出这四个属性；组件 TS 类型中存在对应的 `mode?`、`urlArgs?`、`dragSort?`、`showSubmitButton?`，以示例为准。
- API 表 `file-types` 的说明为「用于 mode=all，指定文件的类型列表」，但官方示例（upload/file/types/Demo1）未设置 mode 而直接使用 `file-types` 限制 pdf、xlsx 格式，以示例为准。
- 官方 manualSubmit 的 tip 文案写作「[aotu-submit]=false」为笔误，实际属性为 `auto-submit`，以示例为准。
- image 组示例与 file 组目录结构相同（action、autoHidden、base、beforeXxx、customReview、disabled、downloadMethod、dragSort、dragToUpload、events、limitCount、limitSize、manualSubmit、moreBtn、multiple、operFn、pasteToUpload、progress、readonly、removeMethod、showError、showList、showUploadButton、singleMode、size、template/*、tip、types、uploadMethod、urlMode），除正文列出的特有示例外，其余用法与文件模式基本一致，仅增加 `mode="image"`。

### vxe-watermark

- 官方示例使用 `offset` 属性（水印内容偏移量，支持数字与数组，如 `20`、`[10, 40]`），API Props 表未列出该属性，以示例为准。
- 官方示例的 `content` 也可传入数组（多行文字，每项可为字符串或含 `textContent` 的配置对象，类型 `VxeWatermarkPropTypes.Content[]`），API Props 表类型仅列出 `number | string`，以示例为准。
- 官方示例使用全局方法 `VxeUI.watermark.load(params)` 加载水印、`VxeUI.watermark.clear()` 清除水印，API 表无 Methods 章节且未列出，以示例为准。

### 其他说明

- **modal**：`VxeUI.modal.open/alert/confirm/message/notification` 为全局方法，不在组件 API 表内，用法详见 modal reference 正文（全局方法参数一律 camelCase）。
- **tabs**：v3 的 v-model 绑定值为 `value`（v4 为 `model-value`）。
- **flow-design / flow-view**：官方 v3 文档无该组件示例与 API 数据（vxe-design 包导出 VxeFlowDesign/VxeFlowView，官方 useDesign 安装页有提及），reference 为占位说明。
- **image / image-group / image-preview**：三者各自独立成文件；**toolbar** 为 vxe-table 内置工具栏，独立成文件。
- **官方 useTable 安装页笔误**：该页示例的注册行为 `createApp(App).use(VxeUITable).mount('#app')`（Vue 3 语法），v3 实际应使用 `Vue.use(VxeUITable)`；本技能包正文采用 Vue 2 写法。
