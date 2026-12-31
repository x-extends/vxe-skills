---
name: vxe-calendar
description: 基于 vxe-pc-ui 3.x（Vue 2）日历代码。当用户要求使用 vxe-calendar 创建日历面板时使用，支持日期类型（type：date/week/month/quarter/year）、多选（multiple）、宽高（height、width）、单元格样式（cell-style）、节日方法（festival-method）、右键菜单（menu-config）及 change/view-change 事件。不适用于日期选择输入框（使用 vxe-date-picker）。
---

# vxe-calendar 日历

用于展示日历面板，支持按日/周/月/季/年切换视图选择日期。

命名约定与易混点：

- 通过 `v-model` 绑定选中值；`type` 设置日期类型，可选 `date`（默认）、`week`、`month`、`quarter`、`year`。
- `height` 设置高度（默认 `540`）、`width` 设置宽度；`multiple` 开启多选（默认 `false`）。
- `cell-style` 自定义单元格样式（函数，参数含 `date`、`viewType`，返回样式对象）。
- `festival-method` 自定义节日/假日显示（函数返回 `{ label, important?, extra? }`），API Props 表未列出，差异见文末说明。
- `menu-config` 设置单元格右键菜单（`options` 菜单项数组），配合 `menu-click` 事件；`cell-menu` 事件在右键菜单显示前触发。
- 事件：`change`（选中值改变，参数 `value`）、`view-change`（视图切换，参数 `viewType`）。
- 日历面板用 `vxe-calendar`，日期选择输入框用 `vxe-date-picker`，二者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <vxe-calendar v-model="val"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data () {
    return {
      val: ''
    }
  }
}
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-calendar size="xlarge"></vxe-calendar>
    <vxe-calendar size="large"></vxe-calendar>
    <vxe-calendar></vxe-calendar>
    <vxe-calendar size="medium"></vxe-calendar>
    <vxe-calendar size="small"></vxe-calendar>
    <vxe-calendar size="mini"></vxe-calendar>
  </div>
</template>
```

### 2. 高度

**高度**：通过 `width`、`height` 设置日历的宽度和高度

```vue
<template>
  <div>
    <div style="margin-bottom: 8px">
      width：
      <vxe-radio-group v-model="width">
        <vxe-radio-button :checked-value="400" content="400px"></vxe-radio-button>
        <vxe-radio-button :checked-value="600" content="600px"></vxe-radio-button>
        <vxe-radio-button :checked-value="800" content="800px"></vxe-radio-button>
      </vxe-radio-group>
      height：
      <vxe-radio-group v-model="height">
        <vxe-radio-button :checked-value="400" content="400px"></vxe-radio-button>
        <vxe-radio-button :checked-value="600" content="600px"></vxe-radio-button>
        <vxe-radio-button :checked-value="800" content="800px"></vxe-radio-button>
      </vxe-radio-group>
    </div>

    <vxe-calendar :height="height" :width="width"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    const width = 400
    const height = 400
    return {
      width,
      height
    }
  }
}
</script>
```

### 3. 日期视图

**日期视图**：演示 `calendar` 的日期视图

```vue
<template>
  <div>
    <vxe-calendar v-model="val"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val: ''
    }
  }
}
</script>
```

### 4. 周视图

**周视图**：通过 `type` 设置为周视图

```vue
<template>
  <div>
    <vxe-calendar v-model="val" type="week"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val: ''
    }
  }
}
</script>
```

### 5. 月度图

**月度图**：通过 `type` 设置为月视图

```vue
<template>
  <div>
    <vxe-calendar v-model="val" type="month"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val: ''
    }
  }
}
</script>
```

### 6. 季度图

**季度图**：通过 `type` 设置为季度视图

```vue
<template>
  <div>
    <vxe-calendar v-model="val" type="quarter"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val: ''
    }
  }
}
</script>
```

### 7. 年度视图

**年度视图**：通过 `type` 设置为年视图

```vue
<template>
  <div>
    <vxe-calendar v-model="val" type="year"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val: ''
    }
  }
}
</script>
```

### 8. 自定义样式

**自定义样式**：通过 `cell-style` 自定义单元格样式，示例中将每月 15 日和 20 日的单元格标记为不同背景色

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :cell-style="cellStyle"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val: ''
    }
  },
  methods: {
    cellStyle(params) {
      const { date, viewType } = params
      if (viewType === 'date' || viewType === 'day') {
        if (date.getDate() === 15) {
          return {
            backgroundColor: '#cbf4d0'
          }
        }
        if (date.getDate() === 20) {
          return {
            backgroundColor: '#f4cbf3'
          }
        }
      }
    }
  }
}
</script>
```

### 9. 显示节假日

**显示节假日**：通过 `festival-method` 设置显示节假日

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :festival-method="festivalCalendarMethod"></vxe-calendar>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const calendarMaps = {
      20200930: {
        label: '十四' // 显示节日名称
      },
      20201001: {
        label: '国庆节,中秋节', // 如果同一天拥有多个节日重叠，用逗号分开
        important: true, // 是否标记为重要节日
        extra: '休' // 右上角额外显示的名称
      },
      20201002: {
        label: '十六',
        extra: '休'
      },
      20201003: {
        label: '十七',
        extra: '休'
      },
      20201004: {
        label: '十八',
        extra: '休'
      },
      20201005: {
        label: '十九',
        extra: '休'
      },
      20201006: {
        label: '二十',
        extra: '休'
      },
      20201007: {
        label: '廿一',
        extra: '休'
      },
      20201008: {
        label: '寒霜',
        important: true,
        extra: '休'
      },
      20201009: {
        label: '廿三'
      },
      20201010: {
        label: '廿四',
        extra: {
          label: '班',
          important: true // 是否标记为重要节日
        }
      }
    }
    return {
      val: '2020-10-01',
      calendarMaps
    }
  },
  methods: {
    festivalCalendarMethod(params) {
      const { date, viewType } = params
      if (viewType === 'date' || viewType === 'day') {
        const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
        return this.calendarMaps[ymd] || { label: '无' }
      }
    }
  }
}
</script>
```

**显示小圆点**：通过 `festival-method` 设置显示小圆点

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :festival-method="festivalNoticeMethod"></vxe-calendar>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const noticeMaps = {
      20200910: {
        notice: true, // 显示小圆点事件通知
        important: true, // 是否标记为重要节日
        label: '活动'
      },
      20201015: {
        notice: true,
        important: true,
        label: '聚餐'
      },
      20201108: {
        notice: true,
        label: '爬山'
      },
      20201222: {
        notice: true,
        label: '游泳'
      }
    }
    return {
      val: '2020-10-01',
      noticeMaps
    }
  },
  methods: {
    festivalNoticeMethod(params) {
      const { date, viewType } = params
      if (viewType === 'date' || viewType === 'day') {
        const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
        return this.noticeMaps[ymd] || { label: '无' }
      }
    }
  }
}
</script>
```

### 10. 事件监听

**事件监听**：选择日期会触发 `change` 事件，切换视图会触发 `view-change` 事件，示例中会打印到控制台

```vue
<template>
  <div>
    <vxe-calendar v-model="val" @change="changeEvent" @view-change="viewChangeEvent"></vxe-calendar>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val: ''
    }
  },
  methods: {
    changeEvent({ value }) {
      console.log('change', value)
    },
    viewChangeEvent({ viewType }) {
      console.log('view-change', viewType)
    }
  }
}
</script>
```

### 11. 右键菜单

#### 配置菜单

**配置菜单**：通过 `menu-config`.`options` 来配置右键菜单

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :menu-config="menuConfig" @menu-click="menuClickEvent"></vxe-calendar>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const menuConfig = {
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
    const val = ''
    return {
      val,
      menuConfig
    }
  },
  methods: {
    menuClickEvent({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 前缀与后缀

**前缀与后缀**：通过 `menu-config`.`options`.`prefixIcon` | `suffixIcon` 来配置前缀与后缀图标

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :menu-config="menuConfig" @menu-click="menuClickEvent"></vxe-calendar>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const menuConfig = {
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
    const val = ''
    return {
      val,
      menuConfig
    }
  },
  methods: {
    menuClickEvent({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 是否禁用

**是否禁用**：通过 `menu-config`.`options`.`disabled` 来配置是否禁用

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :menu-config="menuConfig" @menu-click="menuClickEvent"></vxe-calendar>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const menuConfig = {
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
    const val = ''
    return {
      val,
      menuConfig
    }
  },
  methods: {
    menuClickEvent({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 是否显示

**是否显示**：通过 `menu-config`.`options`.`visible` 来配置是否显示

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :menu-config="menuConfig" @menu-click="menuClickEvent"></vxe-calendar>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const menuConfig = {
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
    const val = ''
    return {
      val,
      menuConfig
    }
  },
  methods: {
    menuClickEvent({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 异步加载中

**异步加载中**：通过 `menu-config`.`options`.`loading` 来配置是否加载中

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :menu-config="menuConfig" @menu-click="menuClickEvent"></vxe-calendar>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const menuConfig = {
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
      visibleMethod({ options }) {
        options.forEach((list) => {
          list.forEach((item) => {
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
          options.forEach((list) => {
            list.forEach((item) => {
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
    const val = ''
    return {
      val,
      menuConfig
    }
  },
  methods: {
    menuClickEvent({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 权限控制

**权限控制**：通过 `menu-config`.`visibleMethod` | `visible` | `disabled` 属性来控制菜单选项的操作权限，可以精确到每一个日期的显示隐藏与禁用控制

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :menu-config="menuConfig" @menu-click="menuClickEvent"></vxe-calendar>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const menuConfig = {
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
      visibleMethod({ date, options }) {
        options.forEach((list) => {
          list.forEach((item) => {
            if (item.code === '1' || item.code === '3') {
              item.disabled = date.getDay() === 1 // 周一
            }
            if (item.code === '4' || item.code === '11') {
              item.visible = date.getDay() === 3 // 周三
            }
          })
        })
        return true
      }
    }
    const val = ''
    return {
      val,
      menuConfig
    }
  },
  methods: {
    menuClickEvent({ menu }) {
      VxeUI.modal.message({
        content: `点击了 code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

## API

### vxe-calendar Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | string \| Date \| number |  |  |  | v-model 绑定值 |  |
| height | string \| number | 540 |  |  | 高度 |  |
| width | string \| number |  |  |  | 宽度 |  |
| type | string | date | date \|  week \|  month \|  quarter \|  year |  | 类型 |  |
| class-name | string |  |  |  | 附加 className |  |
| cell-style | ({ date, type, viewType }) => CSSStyleDeclaration |  |  | 3.10.48 | 给日历单元格附加样式 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| multiple | boolean | false |  |  | 是否多选 |  |
| menu-config | VxeCalendarPropTypes.MenuConfig |  |  | 3.12.1 | 右键菜单配置项 |  |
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
| menu-config.visibleMethod | ({ date, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |  |

### vxe-calendar Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| view-change |  | { viewType, viewDates, $event } |  | 3.3.47 | 在日历视图发生改变时触发该事件 |
| cell-menu |  | { date, viewType, viewDates, $event } |  | 3.12.1 | 只对 menu-config 配置时有效，日历单元格被鼠标右键时触发该事件 |
| menu-click |  | { date, viewType, viewDates, menu, $event } |  | 3.12.1 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

## 已知差异

- 官方示例使用 `festival-method` 属性自定义节日/假日显示（见 calendar/festivalMethod 示例），API Props 表未列出该属性；库类型 `VxeCalendarPropTypes` 中存在 `festivalMethod?: VxeCalendarPropTypes.FestivalMethod`（`(params) => DateFestivalInfo | null | void`，返回 `{ label, important?, extra? }`），以示例为准。
