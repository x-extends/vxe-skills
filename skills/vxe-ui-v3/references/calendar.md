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

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: ''
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法

通过 `v-model` 绑定选中值，默认 `date` 类型按日选择：

```vue
<template>
  <div>
    <vxe-calendar v-model="val"></vxe-calendar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: ''
    }
  }
})
</script>
```

### 2. 日期类型

通过 `type` 设置日期类型，可选 `week`、`month`、`quarter`、`year`（默认 `date`）：

```vue
<template>
  <div>
    <vxe-calendar v-model="val1" type="week"></vxe-calendar>
    <vxe-calendar v-model="val2" type="month"></vxe-calendar>
    <vxe-calendar v-model="val3" type="quarter"></vxe-calendar>
    <vxe-calendar v-model="val4" type="year"></vxe-calendar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: '',
      val2: '',
      val3: '',
      val4: ''
    }
  }
})
</script>
```

### 3. 宽高

通过 `height`、`width` 设置日历宽高（`height` 默认 `540`），官方示例通过单选按钮组切换宽高：

```vue
<template>
  <div>
    <div style="margin-bottom: 8px;">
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

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    const width = 400
    const height = 400

    return {
      width,
      height
    }
  }
})
</script>
```

### 4. 事件监听

监听 `change`（选中值改变）与 `view-change`（视图切换）事件：

```vue
<template>
  <div>
    <vxe-calendar v-model="val" @change="changeEvent" @view-change="viewChangeEvent"></vxe-calendar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: ''
    }
  },
  methods: {
    changeEvent ({ value }) {
      console.log('change', value)
    },
    viewChangeEvent ({ viewType }) {
      console.log('view-change', viewType)
    }
  }
})
</script>
```

### 5. 单元格样式

通过 `cell-style` 自定义单元格样式，函数参数含 `date`、`viewType`，返回样式对象：

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :cell-style="cellStyle"></vxe-calendar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val: ''
    }
  },
  methods: {
    cellStyle (params) {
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
})
</script>
```

### 6. 节日方法

通过 `festival-method` 自定义节日/假日显示，函数返回 `{ label, important?, extra? }`（`label` 节日名、`important` 是否重要节日、`extra` 右上角额外文字）：

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :festival-method="festivalCalendarMethod"></vxe-calendar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import XEUtils from 'xe-utils'

export default Vue.extend({
  data () {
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
    festivalCalendarMethod (params) {
      const { date, viewType } = params
      if (viewType === 'date' || viewType === 'day') {
        const ymd = XEUtils.toDateString(date, 'yyyyMMdd')
        return this.calendarMaps[ymd] || { label: '无' }
      }
    }
  }
})
</script>
```

### 7. 右键菜单

通过 `menu-config` 设置单元格右键菜单（`options` 为菜单项数组，支持 `children` 子菜单、`prefixIcon` 图标），点击菜单项触发 `menu-click` 事件：

```vue
<template>
  <div>
    <vxe-calendar v-model="val" :menu-config="menuConfig" @menu-click="menuClickEvent"></vxe-calendar>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeCalendarPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const menuConfig: VxeCalendarPropTypes.MenuConfig = {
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

## API

### vxe-calendar Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | string \| Date \| number |  |  |  | v-model 绑定值 |
| height | string \| number | 540 |  |  | 高度 |
| width | string \| number |  |  |  | 宽度 |
| type | string | date | date \|  week \|  month \|  quarter \|  year |  | 类型 |
| class-name | string |  |  |  | 附加 className |
| cell-style | ({ date, type, viewType }) => CSSStyleDeclaration |  |  | 3.10.48 | 给日历单元格附加样式 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| multiple | boolean | false |  |  | 是否多选 |
| menu-config | VxeCalendarPropTypes.MenuConfig |  |  | 3.12.1 | 右键菜单配置项 |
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
| menu-config.visibleMethod | ({ date, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |

### vxe-calendar Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| view-change |  | { viewType, viewDates, $event } |  | 3.3.47 | 在日历视图发生改变时触发该事件 |
| cell-menu |  | { date, viewType, viewDates, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，日历单元格被鼠标右键时触发该事件 |
| menu-click |  | { date, viewType, viewDates, menu, $event } |  | 4.12.1 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

## 已知差异

- 官方示例使用 `festival-method` 属性自定义节日/假日显示（见 calendar/festivalMethod 示例），API Props 表未列出该属性；库类型 `VxeCalendarPropTypes` 中存在 `festivalMethod?: VxeCalendarPropTypes.FestivalMethod`（`(params) => DateFestivalInfo | null | void`，返回 `{ label, important?, extra? }`），以示例为准。
