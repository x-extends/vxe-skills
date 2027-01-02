# vxe-ui-v4 组件库技能包

基于 vxe-pc-ui 4.x（Vue 3）的 Agent 技能包，覆盖 72 个组件与 6 个全局功能指南（含后台管理系统模板指南 guide-admin-template，整理 vxe-admin-template v4 的布局、权限、页签缓存、CRUD 页面与新增业务模块规则），提供最小示例、关键用法模式与完整 API 表，供 AI 生成可运行的 vxe 组件代码；vxe-table/vxe-grid/vxe-gantt 文件内含「扩展插件（企业版）」章节，收录 单元格区域扩展、透视表、组合筛选、复杂输入筛选、下拉文本框编辑、甘特图扩展 6 个企业扩展插件的官方示例与安装授权说明；table/grid/form/button/icon-picker/toolbar 等文件含「扩展插件（官方）」章节，收录 第三方 iconfont 图标、导出 PDF、导入/导出 XLSX、右键菜单、渲染 ant-design-vue 组件、轻量级图表、渲染 element 组件、渲染 wangEditor 富文本、数据校验 9 个官方扩展插件示例。

以 vxe-pc-ui 4.22.4 为参考版本，API 与示例适用于 4.x 系列更早次版本。依赖参考版本（package.json 官方建议用 `~` 锁定次版本）：`vxe-pc-ui ~4.22.4`、`vxe-table ~4.24.17`、`vxe-gantt ~4.10.2`、`vxe-design ~4.1.15`、`vue 3.5.16`、`xe-utils ^4.4.2`。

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
| vxe-flow-design | FlowDesign 流程设计器：流程图设计器（本版本占位组件，无详细 API/示例） | references/flow-design.md |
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
| guide-i18n | 国际化：内置语言包注册与切换（setI18n/setLanguage/getLanguage）、vue-i18n 集成、字段级翻译（translate）、CDN 语言包 | references/guide-i18n.md |
| guide-icon | 全局图标：setIcon 全组件图标映射表替换内置图标 | references/guide-icon.md |
| guide-permission | 权限码：permissionMethod 全局校验、permission-code 属性、VxeUI.permission 的 js 校验 | references/guide-permission.md |
| guide-extend | 全局扩展：formats 格式化、validators 校验器、commands 命令、menus 右键菜单、interceptor 拦截器、renderer 渲染器（table/form/form-design/button/icon-picker） | references/guide-extend.md |
| guide-admin-template | 后台管理系统模板（vxe-admin-template v4）：启动注册、三层布局（Login/User/Route）、PageView、keep-alive 页签缓存、routeList 权限体系、VxeUI.setConfig 全局参数、axios 拦截与接口约定、vxe-grid 标准 CRUD 页面、五种交互范式、新增业务模块流程 | references/guide-admin-template.md |

## 使用方式

1. 将本目录（`vxe-ui-v4/`）放入 Agent 技能目录；产出目录即技能包本体，不打包 zip。
2. Agent 加载 `SKILL.md` 作为入口：先定位组件（含子组件归并映射），再读取对应 `references/<组件>.md`；全局功能（参数/主题/国际化/图标/权限/扩展）与后台管理模板（guide-admin-template）读 `references/guide-*.md`。
3. 每个 reference 含 frontmatter（name/description）、最小示例、关键用法模式、完整 API 表、已知差异（如有）；table/grid/gantt 另含「扩展插件（企业版）」章节，相关组件另含「扩展插件（官方）」章节（均置于 API 表之前）。API 表即 vxe 组件 API 的白名单：只用表中列出的 Props/Methods/Events/Slots，禁止猜测或套用其他 vxe 组件的 API，不通过 DOM 绕过 vxe 组件自身功能（非 vxe 部分的常规 DOM/JS 不受限）；不限制其他组件库共存，其他库 API 不受本白名单约束。
4. 生成代码遵循全局约定：模板 kebab-case、类型从对应包导入、status 用 `error` 表危险、size 值域 xlarge/large/default/medium/small/mini、图标 `vxe-icon-*`、2 空格缩进/单引号/无分号。
5. v4 语法为 `<script lang="ts" setup>` + Composition API；禁止混入 v3 的 `Vue.extend`/Options API。若目标项目是 Vue 2 / vxe-pc-ui 3.x，改用 vxe-ui-v3 技能包。
6. 官方提供 AI Skill 技能包，可在项目中通过 npx 局部或全局导入：安装执行 `npx skills add https://github.com/x-extends/vxe-skills --skill vxe-ui-v4`，更新执行 `npx skills update vxe-ui-v4`；详情查看官方 GitHub 仓库 x-extends/vxe-skills。

## 数据来源

- API 表数据取自官方 API 数据仓库 `xe-api-create/dist/vxe-pc-ui-v4/api/vxe-*.json`，由脚本展开嵌套项、按同层去重生成；说明文案按 i18n `zh-CN.json` → 条目 `desc` → 留空的顺序取值，未编造。版本列保留官方原始值，为空表示官方未提供。
- 示例取自官方文档仓库编译产物 `vxe-ui-docs/v4/dist/example/ts/`，按功能归类照抄官方 Demo（TS 版），不重写语法；场景标题与说明参考 `CodeExample.vue` 的 `#tip` 与导航配置。
- 全局功能指南（guide-*.md）内容取自官方文档仓库 `v4/dist/example/ts/start/`（config/i18n/i18nCDN/translate/icon/permission/theme/scrollbar/z-index）与 `v4/dist/example/ts/global/`（formats/validators/commands/menus/interceptor/renderer），代码块原样提取自官方 `CodeExample.vue`，API 表取自对应 `global/*/api/CodeExample.vue` 与 `config.ts`。
- 企业扩展插件示例取自官方插件文档仓库 `vxe-plugin-docs/v4/dist/example/ts/`（extend-cell-area、extend-pivot-table、filters-combination、filters-complex-input、edit-down-textarea、extend-gantt-chart），按插件文档导航整合进 table/grid/gantt 的「扩展插件（企业版）」章节，每插件附安装与授权说明。
- 官方扩展插件与 iconfont 示例取自官方文档仓库 `vxe-ui-docs/other4/dist/example/ts/`（other-iconfont、plugin-export-pdf、plugin-export-xlsx、plugin-menu、plugin-render-antd、plugin-render-chart、plugin-render-element、plugin-render-wangeditor、plugin-validator），按官方导航与 i18n 归类整合进 table/grid/form/form-design/button/icon-picker/toolbar 的「扩展插件（官方）」章节，安装代码取自各插件 `start/*/NpmInstall.vue`。仅提供安装指南、无示例场景的插件（plugin-render-arco、plugin-render-iview、plugin-render-naive、plugin-render-tdesign、plugin-shortcut-key）不单独收录。
- 版本数据截至 `vxe-pc-ui ~4.22.4` / `vxe-table ~4.24.17`（2026-12）。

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

- `show-close-button` 在官方示例（cascader/operBtn/checked/Demo1）中作为操作按钮使用，API Props 表未列出（仅列出 `show-total-button`、`show-checked-button`、`show-clear-button`）；组件 TS 类型中存在 `showCloseButton?: VxeCascaderPropTypes.ShowCloseButton`（`boolean`），以示例为准。
- 官方 checkbox、radio、search、operBtn 系列示例通过 `tree-config` 的 `transform: true` + `keyField`/`parentField` 使用扁平数据结构；API Props 表中 `tree-config` 类型为 `any` 且未展开子键，组件 TS 类型中存在 `transform?: boolean`、`keyField?: string`、`parentField?: string`，以示例为准。
- cascader 的 API 数据中 Events、Slots 章节为空，官方示例也未监听事件、未使用插槽，正文未列事件/插槽内容。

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

- 官方示例使用 `:backtop-config="{ status: 'primary' }"` 设置回到顶部按钮的状态颜色，API 表的 `backtop-config` 仅列出 `size` 子项（且其可选值栏混入了 status 枚举值）；库类型 `VxeLayoutBodyPropTypes.BacktopConfig extends Omit<VxeBacktopProps, 'target'>`，而 `VxeBacktopProps` 同时包含 `status` 与 `size` 属性，以示例为准。

### vxe-link

- 官方示例使用 `#icon` 插槽自定义链接图标，API Slots 表仅列出 `default`，以示例为准。
- 官方示例使用 `click` 事件（类型为 `VxeLinkEvents.Click`），API 表未列出 Events 分组，以示例为准。

### vxe-list

- `max-height` 与 `show-seq` 在官方示例（列表 base/maxHeight、base/showSeq）中作为顶层属性使用，但 API Props 表未列出二者；组件 TS 类型中存在 `maxHeight?: VxeListPropTypes.MaxHeight`（`number | string`）与 `showSeq?: VxeListPropTypes.ShowSeq`（`boolean`），可正常使用。

### vxe-loading

- 官方示例使用 `show-icon` 属性控制是否显示加载图标（设为 `false` 时显示默认加载动画），API Props 表未列出该属性，以示例为准。
- 官方示例使用 `#icon`、`#text` 插槽分别自定义加载图标与提示文字，API 表无 Slots 章节，以示例为准。
- 官方示例使用 `#default` 插槽完全自定义加载内容（图片 + 提示文字），API 表无 Slots 章节，以示例为准。
- 官方示例 `status` 使用 `default`、`primary` 值，API 表可选值列为 `info/success/warning/error/loading`，以示例为准。

### vxe-notice-bar

- 官方示例使用 `content` 属性设置滚动内容（长文本公告），API Props 表未列出该属性，以示例为准。

### vxe-number-input

- 官方示例使用 `size` 属性设置尺寸（`xlarge/large/default/medium/small/mini`），API Props 表未列出该属性，以示例为准。

### vxe-password-input

- 官方示例使用 `size` 属性设置尺寸（`xlarge/large/default/medium/small/mini`），API Props 表未列出该属性，以示例为准。
- 官方示例 showTip Demo2 的 `tooltip-config` 类型标注为 `VxeNumberInputPropTypes.TooltipConfig`（官方文档仓库源码即如此），API 表将 `tooltip-config` 类型列为 `VxePasswordInputPropTypes.TooltipConfig`，以示例为准。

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

- 以下属性已废弃，API 表中标注了替代项，新代码不要使用：`filter-method`（用 `filter-config.filterMethod`）、`remote-method`（用 `remote-config.queryMethod`）、`scroll-y`（用 `virtual-y-config`）、`option-id`/`option-key`（用 `option-config.keyField`/`option-config.useKey`）、`placement`/`transfer`/`z-index`（用 `popup-config.placement`/`popup-config.transfer`/`popup-config.zIndex`）。部分官方示例仍使用 `transfer`，仅为兼容保留。

### vxe-space

- 官方示例使用 `fill` 属性设置子项填充铺满（`space/fill/Demo1.vue` 的 `:fill="isFill"`、`space/itemWidth/Demo2.vue` 的 `fill`），API Props 表未列出该属性，以示例为准。

### vxe-splitter

- 官方示例的 items 配置写法通过 `items[].slots` 关联命名插槽放置面板内容（如 `{ name: '1', width: 100, slots: { default: 'leftContent' } }`），API Props 表仅列出 `items[].name`、`items[].width`、`items[].height`、`items[].minWidth`、`items[].minHeight`，未列出 `items[].slots`，以示例为准。

### vxe-steps

- 官方示例使用 `v-model` 绑定当前进度，API 表未列出该属性；库类型 `VxeStepsPropTypes` 中存在 `modelValue?: string | number | null`，以示例为准。
- 官方示例在 `options` 列表项中附加 `status` 字段（如 `status: 'error'`、`status: 'finish'`）设置单个步骤的状态颜色，API 表的 `options` 类型仅列出 `{ title, content }[]`；子组件 `vxe-step-item` 存在 `status` 属性，以示例为准。
- API 表中 `vertical` 默认值标为 `true`，但源码中该属性默认值读取全局配置 `getConfig().steps.vertical`，而库默认配置里 `steps` 为空对象（未设置，取值 `undefined`）；Vue 3 对带 default 工厂的 Boolean 属性不做 `false` 兜底（仅无 default 且属性缺失时才置 `false`），故未显式传 `vertical` 时属性值为 `undefined`，组件按 `!vertical` 判定方向（`!undefined` 为 `true`），实际默认渲染横向布局；需要纵向时须显式传 `vertical`，以运行时行为为准。

### vxe-tag

- 官方示例使用 `loading` 属性显示加载中状态（可与 `status`、`icon` 组合使用），API Props 表未列出该属性，以示例为准。

### vxe-text

- 官方示例使用 `copy-config.status` 设置复制按钮的状态颜色，API 表的 `copy-config` 子项只列出 `icon`、`showMessage`、`layout`、`trigger`，以示例为准。

### vxe-timeline

- API 表中 `vertical` 默认值标为 `true`，但源码中该属性默认值读取全局配置 `getConfig().timeline.vertical`，而库默认配置里 `timeline` 为空对象（未设置，取值 `undefined`）；Vue 3 对带 default 工厂的 Boolean 属性不做 `false` 兜底（仅无 default 且属性缺失时才置 `false`），故未显式传 `vertical` 时属性值为 `undefined`，组件按 `!vertical` 判定方向（`!undefined` 为 `true`），实际默认渲染横向布局；需要纵向时须显式传 `vertical`，以运行时行为为准。

### vxe-tooltip

- 官方示例（tooltip/style/Demo2）使用 `#content` 插槽自定义提示内容，API Slots 章节仅列出 `default` 插槽；组件 TS 类型 `VxeTooltipSlots` 中同时存在 `default` 与 `content`（参数均为 `DefaultSlotParams`），以示例为准。

### vxe-upload

- 官方示例使用 `mode` 属性切换文件/图片上传模式（见 upload/image 示例，`mode="image"` 为图片模式），API Props 表未列出该属性；库类型 `VxeUploadPropTypes` 中存在 `mode?: VxeUploadPropTypes.Mode`（`Mode = null | '' | 'all' | 'image'`），以示例为准。

### vxe-watermark

- 官方示例使用 `offset` 属性（水印内容偏移量，支持数字与数组，如 `20`、`[10, 40]`），API Props 表未列出该属性，以示例为准。
- 官方示例的 `content` 也可传入数组（多行文字，每项可为字符串或含 `textContent` 的配置对象，类型 `VxeWatermarkPropTypes.Content[]`），API Props 表类型仅列出 `number | string`，以示例为准。
- 官方示例使用全局方法 `VxeUI.watermark.load(params)` 加载水印、`VxeUI.watermark.clear()` 清除水印，API 表无 Methods 章节且未列出，以示例为准。

### 其他说明

- **modal**：`VxeUI.modal.open/alert/confirm/message/notification` 为全局方法，不在组件 API 表内，用法详见 modal reference 正文（全局方法参数一律 camelCase）。
- **tabs**：v4 的 v-model 绑定值为 `model-value`（v3 为 `value`）；v4 API 表版本列正常，无需特殊处理。
- **flow-design / flow-view**：本版本为占位组件，官方 API 数据为空、无示例，reference 仅保留基础说明。
- **image / image-group / image-preview**：三者各自独立成文件；**toolbar** 为 vxe-table 内置工具栏，独立成文件。
