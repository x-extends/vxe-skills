---
name: guide-permission
description: vxe-pc-ui 3.x 组件权限码控制。通过 VxeUI.setConfig 的 permissionMethod 设置全局权限校验方法，组件加 permission-code 属性无权限时自动隐藏或禁用，JS 中用 VxeUI.permission.checkVisible/checkDisable/getCheckInfo 校验。当用户要求按钮权限控制、路由权限、操作权限码时使用。
---

# vxe 权限码（permission）

命名约定与易混点：

- 只对支持权限码的组件有效，不是全局指令；具体以各组件 API 表的 `permission-code` / `permission-method` 为准（3.22.1 起已覆盖 alert、button、input、select、table-select 等 26 个以上组件）。
- `permission-code` 支持多个权限码，分隔符为 `|`（或）：`checkVisible` 任意一个为可视则可视；`checkDisable` 任意一个禁用则禁用。
- permissionMethod 返回 `{ visible, disabled }`：visible 控制是否可视，disabled 控制是否禁用；无权限时组件被自动隐藏。

## 最小示例

```javascript
import { VxeUI } from 'vxe-pc-ui'
// VxeUI 是 Vxe 库通用全局实例

// 模拟 pinia 或 vuex 的用户路由权限数据
const userRouteMaps = {
  HomePage: true,
  UserManagePage: true
}

VxeUI.setConfig({
  // 全局权限码控制方法
  permissionMethod ({ code }) {
    return {
      // 是否可视
      visible: !!userRouteMaps[code],
      // 是否禁用
      disabled: false
    }
  }
})
```

## 关键用法模式

### 1. 全局权限码控制方法（permissionMethod）

路由权限与操作权限分开校验的完整写法（路由权限返回可视、按钮权限返回禁用，官方示例原文）：

```javascript
import { VxeUI } from 'vxe-pc-ui'
// VxeUI 是 Vxe 库通用全局实例

// 模拟 pinia 或 vuex 的用户路由权限数据
const userRouteMaps = {
  HomePage: true,
  UserManagePage: true,
  SystemManagePage: true
}
// 模拟 pinia 或 vuex 的用户无操作权限数据
const userBtnMaps = {
  AddUserBtn1: true,
  DeleteUserBtn1: true
}

VxeUI.setConfig({
  // 全局权限码控制方法
  permissionMethod ({ code }) {
    if (userRouteMaps[code]) {
      return {
        // 是否可视
        visible: true,
        // 是否禁用
        disabled: false
      }
    }
    if (userBtnMaps[code]) {
      return {
        // 是否可视
        visible: true,
        // 是否禁用
        disabled: true
      }
    }
    return {
      visible: false,
      disabled: false
    }
  }
})
```

### 2. 在组件中使用（permission-code）

指定 permissionCode 权限码，当无权限时会被自动隐藏：

```html
<vxe-button permission-code="HomePage">按钮</vxe-button>
<vxe-link permission-code="HomePage">链接</vxe-link>
```

### 3. 多个权限码（| 或）

多个权限码用 `|` 隔开（任意一个满足即生效）：

```html
<vxe-button permission-code="UserManagePage|SystemManagePage">按钮</vxe-button>
<vxe-link permission-code="HomePage|UserManagePage" href="#/home">链接</vxe-link>
```

### 4. 在 js 中使用（VxeUI.permission）

js 中判断权限用 `VxeUI.permission`：

```javascript
if (VxeUI.permission.checkVisible('HomePage')) {
  // 判断是否有可视权限
}
if (VxeUI.permission.checkVisible('HomePage|UserManagePage')) {
  // 使用 | 隔开，任意一个为可视，则可视
}

if (VxeUI.permission.checkDisable('HomePage')) {
  // 判断是否被禁用
}
if (VxeUI.permission.checkDisable('HomePage|UserManagePage')) {
  // 使用 | 隔开，任意一个禁用，则禁用
}

const permissionInfo = VxeUI.permission.getCheckInfo('HomePage')
// const permissionInfo = VxeUI.permission.getCheckInfo('HomePage|UserManagePage')
if (permissionInfo.visible) {
  // 判断是否有可视权限
}
if (permissionInfo.disabled) {
  // 判断是否被禁用
}
```

## API

| 方法 | 说明 |
| --- | --- |
| VxeUI.setConfig({ permissionMethod }) | 全局权限码控制方法，`(params: { code }) => { visible, disabled }` |
| VxeUI.permission.checkVisible(code) | 判断是否有可视权限；多个权限码用 `\|` 隔开，任意一个为可视则可视 |
| VxeUI.permission.checkDisable(code) | 判断是否被禁用；多个权限码用 `\|` 隔开，任意一个禁用则禁用 |
| VxeUI.permission.getCheckInfo(code) | 获取权限校验信息 `{ visible, disabled }` |

组件模板属性：`permission-code="HomePage"` 或 `permission-code="UserManagePage|SystemManagePage"`（支持权限码的组件）。
