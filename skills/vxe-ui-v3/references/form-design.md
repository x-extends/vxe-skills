---
name: vxe-form-design
description: 基于 vxe-design 的 Vue 2 表单设计器代码。当用户要求使用 vxe-form-design 创建零代码拖拉拽表单设计器时使用，配套渲染视图组件 vxe-form-view。注意：组件与类型来自独立的 vxe-design 包；收录时官方 v3 文档未提供该组件的示例支持（示例页为占位空 Demo），正文仅为占位说明，API 表保留供参考，生成具体代码前务必以 vxe-design 官方最新文档为准，勿凭空编造属性与用法。
---

# vxe-form-design 表单设计器

vxe-design 提供的零代码表单设计器，拖拉拽直接生成表单 JSON 数据，配套渲染视图组件 vxe-form-view 生成可交互表单。

注意：本技能包收录时，官方 v3 文档中该组件的示例页为占位空 Demo，暂无可参考的官方示例代码；以下仅保留基础说明与官方 API 表，使用前请核对 vxe-design 官方最新文档。

命名约定与易混点：

- 组件与类型来自独立包 `vxe-design`（不是 `vxe-pc-ui`），需 `import VxeUIDesign from 'vxe-design'` 并 `Vue.use(VxeUIDesign)`，样式引入 `vxe-design/lib/style.css`。
- 按需加载：借助 `babel-plugin-import`（`libraryName: 'vxe-design'`）可单独引入 `VxeFormDesign`、`VxeFormView` 并通过 `VxeUI.component(...)` 注册，组件按需加载不带语言包和主题，需手动导入。
- 渲染视图组件为 `vxe-form-view`，与 `vxe-form-design` 配套使用，不要与 `vxe-form` 混淆。
- 本组件暂无官方示例数据，以下章节为占位说明。

## 最小示例

官方 v3 文档暂无该组件的可运行示例数据（示例页为占位空 Demo）。如需使用，请查阅 vxe-design 官方文档的最新说明；请勿凭空编造组件属性、事件与用法。

## 关键用法模式

官方 v3 文档暂无该组件的示例数据，待官方文档补充后再行收录。若需表单设计能力，请先确认目标项目已安装 `vxe-design` 并参照其官方文档；下方 API 表（Props/Slots/Events/Methods）来自官方 API 数据，可作属性参考。

## API

### vxe-form-design Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string |  | "small" \| "medium" \| "mini" |  | 尺寸 |  |
| height | number \| string | 400 |  |  | 高度 |  |
| widgets | any[] |  |  |  | 自定义控件分组列表 |  |
| widgets[].group |  |  |  |  | 使用内置分组 |  |
| widgets[].customGroup |  |  |  |  | 自定义分组名称 |  |
| widgets[].children | string[] |  |  |  | 控件列表 |  |
| show-pc | boolean | true |  |  | 显示电脑端设计 |  |
| show-mobile | boolean | false |  |  | 显示移动端设计 |  |
| show-style-setting | boolean | false |  |  | 是否显示样式设置面板 |  |
| form-render | any |  |  |  | 表单渲染 |  |
| form-render.name | string |  |  |  | 名称 |  |
| menu-config | VxeFormDesignPropTypes.MenuConfig |  |  | 3.12.1 | 右键菜单配置项 |  |
| menu-config.enabled | boolean | false |  |  | 是否启用 |  |
| menu-config.options |  |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 3.21.26 |  |  |
| menu-config.options.prefixConfig |  |  |  |  |  |  |
| menu-config.options.prefixConfig.icon | string |  |  |  |  |  |
| menu-config.options.prefixConfig.content | string |  |  |  |  |  |
| menu-config.options.prefixConfig.className | string |  |  |  |  |  |
| menu-config.options.prefixIcon | string |  |  |  |  |  |
| menu-config.options.suffixConfig |  |  |  |  |  |  |
| menu-config.options.suffixConfig.icon | string |  |  |  |  |  |
| menu-config.options.suffixConfig.content | string |  |  |  |  |  |
| menu-config.options.suffixConfig.className | string |  |  |  |  |  |
| menu-config.options.suffixIcon | string |  |  |  |  |  |
| menu-config.options.className | string |  |  |  |  |  |
| menu-config.options.loading | boolean | false |  |  |  |  |
| menu-config.options.visible | boolean | true |  |  |  |  |
| menu-config.options.disabled | boolean | false |  |  |  |  |
| menu-config.options.children | array |  |  |  |  |  |
| menu-config.options.children[].code | string |  |  |  |  |  |
| menu-config.options.children[].name | string |  |  |  |  |  |
| menu-config.options.children[].permissionCode | string |  |  | 3.21.26 |  |  |
| menu-config.options.children[].prefixConfig |  |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.icon | string |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.content | string |  |  |  |  |  |
| menu-config.options.children[].prefixConfig.className | string |  |  |  |  |  |
| menu-config.options.children[].prefixIcon | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig |  |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.icon | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.content | string |  |  |  |  |  |
| menu-config.options.children[].suffixConfig.className | string |  |  |  |  |  |
| menu-config.options.children[].suffixIcon | string |  |  |  |  |  |
| menu-config.options.children[].className | string |  |  |  |  |  |
| menu-config.options.children[].loading | boolean | false |  |  |  |  |
| menu-config.options.children[].visible | boolean | true |  |  |  |  |
| menu-config.options.children[].disabled | boolean | false |  |  |  |  |
| menu-config.options.children[].params | any |  |  |  |  |  |
| menu-config.options.children[].slots |  |  |  |  |  |  |
| menu-config.options.children[].slots.content |  | { option } |  |  |  |  |
| menu-config.options.params | any |  |  |  |  |  |
| menu-config.options.slots |  |  |  |  |  |  |
| menu-config.options.slots.content |  | { option } |  |  |  |  |
| menu-config.visibleMethod | ({ widget, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |  |

### vxe-form-design Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | {} |  |  | 自定义标题的模板 |
| title-prefix |  | {} |  |  | 自定义标题前缀模板 |
| title-suffix |  | {} |  |  | 自定义标题后缀模板 |
| header |  | {} |  |  | 自定义头部模板 |

### vxe-form-design Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| widget-click |  | { widget, $event } |  | 4.1.0 | 点击选中控件设会触发该事件 |
| widget-add |  | { newWidget, $event } |  | 4.1.0 | 点击新增控件设会触发该事件 |
| widget-copy |  | { widget, newWidget, $event } |  | 4.1.0 | 点击复制控件设会触发该事件 |
| widget-remove |  | { widget, $event } |  | 4.1.0 | 点击删除控件设会触发该事件 |
| widget-drag |  | { widget, $event } |  | 4.1.0 | 拖拽控件设会触发该事件 |
| widget-menu |  | { widget, $event } |  | 3.12.1 | 只对 menu-config 配置时有效，控件被鼠标右键时触发该事件 |
| menu-click |  | { widget, menu, $event } |  | 3.12.1 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

### vxe-form-design Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getConfig() |  |  |  |  | 获取配置 |
| loadConfig(config) |  |  |  |  | 加载配置 |
| clearConfig() |  |  |  |  | 清除配置 |
| openStyleSetting() |  |  |  |  | 手动打开样式设置面板 |
| refreshPreviewView() |  |  |  |  | 手动刷新预览视图 |

### vxe-form-view Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | any |  |  |  | v-model 绑定值 |  |
| config | any |  |  |  | 设计器配置 |  |
| readonly | boolean | false |  |  | 设置表单为只读状态，所有被支持的控件会默认继承该属性，在只读模式中，校验功能将被不会生效 |  |
| disabled | boolean | false |  |  | 设置表单为禁用状态，所有被支持的控件会默认继承该属性，在禁用模式中，校验功能是有效的 |  |
| view-render | boolean | true |  |  | 视图渲染 |  |
| view-render.name | string |  |  |  | 名称 |  |
| create-form-config | (params: {}) => any |  |  |  | 自定义创建表单数据 |  |

### vxe-form-view Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadConfig(config) |  |  |  |  | 加载设计器配置 |
| reloadConfig(config) |  |  |  |  | 重新加载设计器配置 |
| clearConfig() |  |  |  |  | 清除配置 |
| parseConfig(config) | { formConfig, formRules, formData, widgetData } | config: VxeFormDesignDefines.FormDesignConfig |  |  | 解析配置 |
| updateWidgetStatus(updateWidgetStatus) | Promise<any> | widget?: any |  |  | 更新控件状态 |
| reset() | Promise<any> |  |  |  | 重置表单 |
| validate() | Promise<ErrMap> |  |  |  | 对表单进行校验 |
| validateWidget(widget) | Promise<ErrMap> | widget?: any |  |  | 对指定控件进行校验 |
| clearValidate(widget) | Promise | widget?: any |  |  | 手动清除校验 |
