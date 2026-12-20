---
name: vxe-gantt
description: 基于 vxe-gantt 的 Vue 3 编写甘特图代码。当用户要求使用 vxe-gantt 创建甘特图/项目排期图，涉及任务条、时间轴刻度（scales）、任务视图、里程碑、任务拖拽、行分组、树结构、当前时间线、视图拆分等甘特能力时使用。左侧任务表格的通用列能力（排序/筛选/冻结/编辑）与 vxe-table/vxe-grid 一致，普通数据表格不要用本组件（见 table/grid 文件）。
---

# vxe-gantt 甘特图

命名约定与易混点：

- `vxe-gantt` 来自 `vxe-gantt` 包（不是 `vxe-pc-ui`），是「左侧任务表格 + 右侧时间轴任务视图」的组合组件；普通数据表格用 `vxe-table`/`vxe-grid`，不要用甘特图。
- 配置驱动写法：`columns` 是**数组**（不是 `vxe-column` 标签），配合 `data` 与 `taskConfig`；类型 `VxeGanttProps`/`VxeGanttInstance`/`VxeGanttPropTypes` 从 `'vxe-gantt'` 导入，列类型 `VxeColumnPropTypes`、表类型 `VxeTablePropTypes` 从 `'vxe-table'` 导入。
- 复杂配置集中在对象参数：`taskConfig`（任务字段）、`taskViewConfig`（任务视图/时间轴）、`taskBarConfig`（任务条）、`taskSplitConfig`（视图拆分）、`columnConfig`、`rowConfig`、`cellConfig`、`headerCellConfig`、`footerCellConfig`、`loadingConfig`、`treeConfig`、`editConfig`、`menuConfig`、`toolbarConfig`、`pagerConfig`、`proxyConfig`、`formConfig`、`checkboxConfig`、`radioConfig`、`validConfig`、`scrollbarConfig`、`customConfig`、`taskBarSubviewConfig`、`taskBarMilestoneConfig`、`taskNowLineConfig` 等。
- 甘特图实例方法通过 `ref` 获取：`const $gantt = ganttRef.value`，常用 `insert`/`refreshTaskView`/`getFullData`/`moveRowTo`/`scrollToRow`/`scrollToDateView`/`setRowHeight`/`sort`/`clearSort`/`getColumnByField`/`setColumnFixed` 等。
- 危险语义状态用 `error`（不用 `danger`）；图标用 `vxe-icon-*` 前缀；size 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  name: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  taskConfig: {
    startField: 'start',
    endField: 'end',
    progressField: 'progress'
  },
  columns: [
    { field: 'name', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: [
    { id: 10001, name: '项目立项', start: '2024-03-01', end: '2024-03-04', progress: 3 },
    { id: 10002, name: '需求确认', start: '2024-03-03', end: '2024-03-08', progress: 76 },
    { id: 10003, name: '方案设计', start: '2024-03-03', end: '2024-03-11', progress: 71 },
    { id: 10004, name: '方案评审', start: '2024-03-05', end: '2024-03-11', progress: 95 }
  ]
})
</script>
```

## 关键用法模式

### 1. 基础结构：columns + data + taskConfig

`vxe-gantt` 用 `columns` 数组定义左侧任务表格列，`data` 提供任务数据，`taskConfig` 指定任务日期/进度字段：

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  name: string
  owner: string
  status: string
  startDate: string
  endDate: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  taskConfig: {
    startField: 'startDate',
    endField: 'endDate',
    progressField: 'progress'
  },
  columns: [
    { field: 'name', title: '任务名称' },
    { field: 'owner', title: '负责人', width: 100 },
    { field: 'status', title: '状态', width: 100 },
    { field: 'startDate', title: '开始时间', width: 100 },
    { field: 'endDate', title: '结束时间', width: 100 }
  ],
  data: [
    { id: 10001, owner: '张伟', status: '进行中', name: '项目立项', startDate: '2024-03-01', endDate: '2024-03-04', progress: 3 },
    { id: 10002, owner: '李娜', status: '已完成', name: '需求确认', startDate: '2024-03-03', endDate: '2024-03-08', progress: 10 }
  ]
})
</script>
```

- 列定义与 `vxe-table` 一致：`field`/`title`/`width`/`minWidth`/`fixed`/`sortable`/`filters`/`type`（`seq`/`checkbox`/`radio`/`expand` 等），支持 `children` 分组表头。
- 序号列写 `{ type: 'seq', field: 'seq', width: 70, fixed: 'left' }`。
- 不写 `taskConfig` 时默认按 `start`/`end`/`progress` 字段解析（示例中最常见的字段名）。

### 2. 日期格式与数据类型

日期字段支持三种类型：**字符串日期、Date 类型、Number 时间戳**。字符串格式用 `taskConfig.dateFormat` 自定义解析格式：

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  taskConfig: {
    dateFormat: 'yyyy-MM-dd HH:mm:ss'
  },
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: [
    { id: 10001, title: '项目立项', start: '2024-01-01 00:00:00', end: '2024-01-01 00:00:00', progress: 3 },
    { id: 10002, title: '需求确认', start: '2024-01-03 01:12:00', end: '2024-01-03 08:30:40', progress: 10 }
  ]
})
</script>
```

- 时间轴按天展示时默认按天解析；需要精确到时分秒时用 `'yyyy-MM-dd HH:mm:ss'`，更细精度用 `'yyyy-MM-dd HH:mm:ss.SSS'`。
- 其他格式如 `'dd/MM/yyyy'` 同样支持；Date 类型与时间戳直接传入即可，组件按 `dateFormat` 解析。

### 3. 边框、尺寸与斑马线

`border` 控制边框；`size` 设置整体尺寸（`xlarge/large/default/medium/small/mini`）；`stripe` 开启斑马线：

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  height: 500,
  stripe: true,
  taskBarConfig: {
    showProgress: true,
    showContent: true
  },
  taskViewConfig: {
    tableStyle: {
      width: 480
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

### 4. 自动高度与响应式

`height` 支持数字、`'100%'`、`'auto'`、百分比；配合 `autoResize`（父元素监听）或 `syncResize`（属性监听）实现响应式，父容器需设置 `overflow: hidden` 并用样式控制宽高：

```vue
<template>
  <div>
    <div class="demo-content-box">
      <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
    </div>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: '100%',
  autoResize: true,
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>

<style lang="scss" scoped>
.demo-content-box {
  overflow: hidden;
  height: 300px;
}
</style>
```

- `autoResize: true` 自动跟随父容器宽、高动态变化；只需通过样式控制父容器高度即可实现响应式。

### 5. 表格列能力（分组表头/排序/筛选/冻结）

左侧任务表格的列能力与 `vxe-table` 一致：

- **分组表头**：列定义用 `children` 嵌套，`fixed` 冻结必须按整组冻结（写在分组列上）。
- **排序**：列属性 `sortable: true`、`sortBy`（可传函数返回自定义比较值）、`sortType`；实例方法 `sort({ field, order })`、`clearSort()`。
- **筛选**：列属性 `filters`（选项数组）、`filterMultiple`；服务端筛选 `filterConfig: { remote: true }` + `filterChange` 事件 + `setFilterByEvent`；选项 `checked: true` 设默认选中。
- **冻结列**：列属性 `fixed: 'left'|'right'`；动态切换用 `getColumnByField` + `setColumnFixed`；冻结列场景建议开启 `showOverflow`。
- **列宽拖拽**：`columnConfig: { resizable: true }`。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  name: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showOverflow: true,
  columnConfig: {
    resizable: true
  },
  columns: [
    { type: 'seq', field: 'seq', width: 70, fixed: 'left' },
    {
      title: '任务信息',
      children: [
        { field: 'name', title: '任务名称', minWidth: 120 },
        { field: 'progress', title: '进度(%)', width: 100 }
      ]
    },
    { field: 'start', title: '开始时间', width: 120, sortable: true },
    { field: 'end', title: '结束时间', width: 120, sortable: true }
  ],
  data: []
})
</script>
```

### 6. 列宽与行高拖拽

- **列宽拖拽**：`columnConfig.resizable: true`。
- **行高拖拽**：`rowConfig.resizable: true` + 列上 `rowResize: true`（两者缺一不可）。动态切换行高拖拽开关用 `VxeWithRequired<VxeGanttProps<RowVO>, 'rowConfig'>` 保证深层响应式：

```vue
<template>
  <div>
    <vxe-switch v-model="ganttOptions.rowConfig.resizable"></vxe-switch>

    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps, VxeWithRequired } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeWithRequired<VxeGanttProps<RowVO>, 'rowConfig'>>({
  rowConfig: {
    resizable: true
  },
  taskBarConfig: {
    showProgress: true,
    showContent: true
  },
  columns: [
    { type: 'seq', width: 70, rowResize: true },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

### 7. 分割条与视图宽度

甘特图由左侧表格区与右侧任务视图区组成，`taskSplitConfig` 控制分割条：

- `resize: true` 启用拖拽分割条调整视图宽度。
- `enabled: false` 禁用分割条。
- `showCollapseTableButton`/`showCollapseTaskButton` 控制左侧表格、右侧任务视图的折叠按钮。

左侧表格区域宽度用 `taskViewConfig.tableStyle.width` 设置，任务视图区域自动适配剩余宽度：

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  name: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 300,
  taskSplitConfig: {
    resize: true,
    showCollapseTableButton: true,
    showCollapseTaskButton: true
  },
  taskViewConfig: {
    tableStyle: {
      width: 400
    }
  },
  columns: [
    { field: 'name', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

`taskSplitConfig` 还支持 `animation` 动画配置（见「视图拆分」一节）。

### 8. 加载中

`loading` 属性控制加载状态；`loadingConfig` 修改加载图标与文字；`#loading` 插槽完全自定义：

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions">
      <template #loading>
        <img src="https://vxeui.com/resource/img/546.gif" style="width: 100px;">
        <div>正在加载中，请稍后...</div>
      </template>
    </vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  loading: true,
  height: 300,
  loadingConfig: {
    icon: 'vxe-icon-indicator roll',
    text: '正在拼命加载中...'
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

异步加载完成后把 `loading` 置回 `false` 并赋值 `data`。

### 9. 单元格样式（高度/边距）

- `cellConfig.height` 设置所有单元格高度；`cellConfig.padding: false` 去掉单元格默认边距。
- `headerCellConfig`/`footerCellConfig` 同理控制表头/表尾单元格。
- 配合 `showOverflow`/`showHeaderOverflow`/`showFooterOverflow` 控制超出省略。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showOverflow: true,
  cellConfig: {
    height: 80
  },
  showHeaderOverflow: true,
  headerCellConfig: {
    height: 80
  },
  footerCellConfig: {
    padding: false
  },
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

### 10. 任务视图 taskViewConfig

`taskViewConfig` 是右侧时间轴视图的核心配置：

- `tableStyle: { width, border }`：左侧表格区宽度与边框（`'outer'`/`'inner'`）。
- `viewStyle`：任务视图样式——`border: 'outer'|'inner'`、`cellWidth`（单元格宽度）、`cellStyle({ dateObj })`/`cellClassName({ dateObj })` 自定义单元格、`rowStyle({ row })`/`rowClassName({ row })` 自定义行。
- `gridding: { leftSpacing, rightSpacing }`：网格线左右间距。
- `showNowLine: true`：显示当前时间线（见「当前时间线」一节）。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  taskViewConfig: {
    viewStyle: {
      border: 'outer',
      cellWidth: 50,
      cellStyle ({ dateObj }) {
        // dateObj 包含当前单元格的日期信息（y/M/d/e 等）
        return {}
      },
      cellClassName ({ dateObj }) {
        return dateObj.d === 1 ? 'first-day-cell' : ''
      },
      rowStyle ({ row }) {
        return {}
      },
      rowClassName ({ row }) {
        return ''
      }
    },
    gridding: {
      leftSpacing: 0,
      rightSpacing: 0
    }
  },
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

### 11. 时间轴刻度 scales

`taskViewConfig.scales` 定义时间轴刻度，支持两种写法：

- **字符串简写**：`scales: ['year', 'month']`。
- **对象配置**：`{ type, step, titleFormat, titleMethod, slots: { title }, headerCellStyle, startDay }`。

`type` 值域：`year`（年）、`quarter`（季度）、`month`（月）、`week`（周）、`day`（星期几）、`date`（天）、`hour`（时）、`minute`（分）、`second`（秒）。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  taskViewConfig: {
    scales: [
      { type: 'month', titleFormat: 'yyyy/MM' },
      { type: 'date', titleFormat: 'dd' }
    ]
  },
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

刻度进阶配置：

- **titleFormat**：格式化标题日期，如 `'yyyy/MM'`、`'dd'`。
- **titleMethod**：自定义标题。无 `step` 时参数为 `{ dateObj }`；配合 `step` 时参数为 `{ startDateObj, endDateObj }`：

```ts
scales: [
  { type: 'month', titleMethod ({ dateObj }) { return `第${dateObj.M}月份` } },
  { type: 'date', step: 3, titleMethod ({ startDateObj, endDateObj }) { return `${startDateObj.M}月${startDateObj.d}日~${endDateObj.M}月${endDateObj.d}日` } }
]
```

- **step**：设置日期跨度。数据日期列较多时，设置跨度可以更好显示日期密度，使显示效果更紧凑更直观（如 `{ type: 'date', step: 3 }` 每 3 天一个单元格）。
- **slots.title**：用 JSX 插槽自定义标题（需 `<script lang="tsx" setup>`），参数 `{ dateObj }`，可渲染图标等富内容。
- **headerCellStyle**：`({ dateObj }) => CSS 对象` 自定义列头样式；`dateObj.e` 为星期几（0=周日、6=周六）。
- **startDay**：周视图自定义一周开始日，默认周一（`1`）；`0`=周日、`2`~`6`=周二至周六。

```ts
scales: [{ type: 'week', startDay: 0 }, { type: 'day' }, { type: 'date' }]
```

**性能注意**：天视图应控制渲染范围（官方建议约 2 个月内），月视图约 1 年内，季视图约 2 年内，小时视图约 1 天内，分钟视图约 1 小时内，秒视图约 1 分钟内；渲染月份数过大时复杂度倍数增长，越渲染越慢。

### 12. 时间维度组合与切换

常用维度组合（字符串简写即可）：

- 日期维度：`['year']`、`['year', 'quarter']`、`['year', 'month']`、`['year', 'week']`、`['year', 'month', 'date']`、`['year', 'week', 'date']`、`['month', 'day', 'date']`。
- 时间维度：`['date']`、`['date', 'hour']`、`['hour', 'minute']`、`['minute', 'second']`。

需要精确到时分秒时配合 `taskConfig.dateFormat`（如 `'yyyy-MM-dd HH:mm:ss'`、`'yyyy-MM-dd HH:mm:ss.SSS'`）。

动态切换维度：把 `taskViewConfig` 单独抽成 `reactive`，在 `vxe-radio-group` 的 `@change` 中修改 `scales`：

```vue
<template>
  <div>
    <vxe-radio-group v-model="scaleType" @change="onChangeScale">
      <vxe-radio label="year">年</vxe-radio>
      <vxe-radio label="yearQuarter">年季度</vxe-radio>
      <vxe-radio label="yearMonth">年月</vxe-radio>
      <vxe-radio label="yearWeekDate">年周天</vxe-radio>
      <vxe-radio label="monthDayDate">月星期</vxe-radio>
    </vxe-radio-group>

    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive, ref } from 'vue'
import { VxeGanttProps, VxeGanttPropTypes } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const scaleType = ref('yearMonth')
const taskViewConfig = reactive<VxeGanttPropTypes.TaskViewConfig>({
  scales: ['year', 'month']
})

const scaleMap: Record<string, VxeGanttPropTypes.Scale[]> = {
  year: [{ type: 'year' }],
  yearQuarter: ['year', 'quarter'],
  yearMonth: ['year', 'month'],
  yearWeekDate: ['year', 'week', 'date'],
  monthDayDate: ['month', 'day', 'date']
}

function onChangeScale () {
  taskViewConfig.scales = scaleMap[scaleType.value]
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  taskConfig: {
    dateFormat: 'yyyy-MM-dd'
  },
  taskViewConfig,
  columns: [
    { type: 'seq', field: 'seq', width: 70 },
    { field: 'title', title: '任务名称', minWidth: 140 },
    { field: 'start', title: '开始时间', width: 160 },
    { field: 'end', title: '结束时间', width: 160 }
  ],
  data: []
})
</script>
```

技巧：小时视图可用 `scales: ['date']` + `gridding: { leftSpacing: 0, rightSpacing: 0 }` + 大 `cellWidth`（如 800）按天渲染小时。

### 13. 任务条 taskBarConfig

`taskBarConfig` 控制右侧任务条外观：

- `showProgress: true` 显示任务进度（已完成部分用 `completedBgColor`）。
- `showContent: true` 在任务条上显示内容；`contentMethod({ row })` 自定义内容（如返回 `${row.progress}%`）。
- `showTooltip: true` 悬停显示任务提示信息；`#task-bar-tooltip` 插槽自定义提示内容。
- `barStyle` 对象：`{ bgColor, completedBgColor, round }` 自定义颜色与圆角；也可写**函数** `barStyle({ row })` 按行动态返回颜色。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions">
      <template #task-bar="{ row }">
        <div class="custom-task-bar" :style="{ backgroundColor: row.bgColor }">
          <div>
            <vxe-image :src="row.imgUrl" height="30" circle></vxe-image>
          </div>
          <div>
            <div>{{ row.title }}</div>
            <div>已完成：{{ row.progress }}%</div>
          </div>
        </div>
      </template>

      <template #task-bar-tooltip="{ row }">
        <div>
          <div>任务名称：{{ row.title }}</div>
          <div>开始时间：{{ row.start }}</div>
          <div>结束时间：{{ row.end }}</div>
          <div>进度：{{ row.progress }}%</div>
        </div>
      </template>
    </vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
  imgUrl: string
  bgColor: string
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  taskViewConfig: {
    tableStyle: {
      width: 380
    }
  },
  taskBarConfig: {
    showProgress: true,
    showTooltip: true,
    barStyle ({ row }) {
      return {
        round: true,
        bgColor: row.bgColor
      }
    }
  },
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>

<style lang="scss" scoped>
.custom-task-bar {
  display: flex;
  flex-direction: row;
  padding: 2px 6px;
  width: 100%;
  font-size: 12px;
}
</style>
```

按行颜色函数示例（不写 `#task-bar` 插槽时）：

```ts
taskBarConfig: {
  barStyle ({ row }) {
    if (row.progress < 10) {
      return { bgColor: '#fd9393' }
    }
    if (row.progress < 30) {
      return { bgColor: '#fad06c' }
    }
    if (row.progress < 80) {
      return { bgColor: '#65c16f' }
    }
    return { bgColor: '#4aeaf2' }
  }
}
```

### 14. 树结构 treeConfig

树结构由 `treeConfig` + 列 `treeNode: true` 开启，支持两种数据形态：

- **嵌套结构**：`{ id, children: [] }`，配 `treeConfig: { rowField: 'id', childrenField: 'children' }`。
- **平级结构**：`{ id, parentId }`，配 `treeConfig: { transform: true, rowField: 'id', parentField: 'parentId' }` 自动转换层级。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  parentId: number | null
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  stripe: true,
  treeConfig: {
    transform: true,
    rowField: 'id',
    parentField: 'parentId'
  },
  taskBarConfig: {
    showProgress: true,
    showContent: true
  },
  taskViewConfig: {
    tableStyle: {
      width: 480
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称', treeNode: true },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: [
    { id: 10001, parentId: null, title: '项目立项', start: '2024-03-01', end: '2024-03-04', progress: 88 },
    { id: 10002, parentId: 10001, title: '需求确认', start: '2024-03-03', end: '2024-03-08', progress: 82 },
    { id: 10003, parentId: null, title: '方案设计', start: '2024-03-03', end: '2024-03-11', progress: 78 },
    { id: 10004, parentId: 10003, title: '方案评审', start: '2024-03-05', end: '2024-03-11', progress: 85 }
  ]
})
</script>
```

树节点细节：

- **展开图标**：`treeConfig.showIcon` 控制全部显示/隐藏（可绑 `vxe-switch` 动态切换）；`iconOpen`/`iconClose` 自定义图标，如 `iconOpen: 'vxe-icon-arrow-right rotate-90'`、`iconClose: 'vxe-icon-arrow-right'`，或 `iconOpen: 'vxe-icon-square-minus'`、`iconClose: 'vxe-icon-square-plus'`。`visibleMethod({ row })` 返回 false 可隐藏指定行的展开图标。
- **连接线**：`showLine: true` 开启节点连接线，`showRootLine` 控制是否显示根节点连接线；`lineType: 'solid' | 'dashed' | 'dotted'` 设置线型；`lineColor` 或 CSS 变量 `--vxe-ui-table-tree-node-line-color` 设置线颜色；节点缩进用 `indent`，线宽用 CSS 变量 `--vxe-ui-table-tree-node-line-width`。
- **序号**：`type: 'seq'` 列默认按层级显示（如 1.1.1）；`treeConfig.seqMode: 'increasing'` 自增序号、`'fixed'` 固定序号。
- **斑马线**：`stripe: true` 仅支持 `transform` 平级结构；hover 高亮配 `rowConfig: { isHover: true }`。
- **限制**：层级（嵌套 children）模式不支持虚拟滚动，数据量大时不建议使用。

### 15. 行拖拽 rowConfig.drag + rowDragConfig

`rowConfig.drag: true` + 列 `dragSort: true` 启用行拖拽排序（`dragSort` 可放在 `type: 'seq'` 列或右侧冻结列上）：

```vue
<template>
  <div>
    <vxe-gantt ref="ganttRef" v-bind="ganttOptions" v-on="ganttEvents"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGanttInstance, VxeGanttProps, VxeGanttListeners } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttRef = ref<VxeGanttInstance<RowVO>>()

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  rowConfig: {
    drag: true,
    keyField: 'id'
  },
  rowDragConfig: {
    icon: 'vxe-icon-sort'
  },
  taskBarConfig: {
    showProgress: true,
    showContent: true
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称', minWidth: 200, dragSort: true },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})

const ganttEvents: VxeGanttListeners<RowVO> = {
  rowDragstart () {
    // 拖拽开始
  },
  rowDragend ({ newRow, oldRow, dragPos }) {
    // 拖拽结束，newRow 新行、oldRow 旧行、dragPos 目标位置
  }
}
</script>
```

`rowDragConfig` 进阶配置：

- **拖拽拦截**：`dragStartMethod({ row })` 返回 `false` 阻止本次拖拽；`async dragEndMethod` 配合 `VxeUI.modal.confirm` 可在拖拽结束后做二次确认或异步处理。
- **自定义图标**：`icon: 'vxe-icon-sort'`；`showIcon: false` 隐藏拖拽按钮（改用外部按钮手动移动）；`#rowDragIcon` 插槽完全自定义图标模板。
- **跨表拖拽**：`isCrossTableDrag: true` 支持多表格互相拖拽（需要 `rowConfig.keyField` 保证主键不重复），`getRecordset()` 返回 `{ insertRecords, removeRecords }` 分析数据变动。
- **树结构拖拽**：默认只能拖第一级；`isCrossDrag: true` 跨层级拖拽、`isPeerDrag: true` 同层级拖拽、`isSelfToChildDrag: true` 允许拖到自己的子级、`isToChildDrag: true` 拖拽时按住 Ctrl 键自动放置为该节点的子级（事件 `rowDragend({ dragToChild })` 可拿到是否拖成子级）。
- **手动移动**：`moveRowTo(row, 1)` 下移、`moveRowTo(row, -1)` 上移、`moveRowTo(row, targetRow)` 移动到指定行，常配 `#action` 插槽按钮使用。

冻结列场景下仍可拖拽调整行顺序。

### 16. 子任务总览 subview

父任务类型设为 `subview` 可把子任务渲染到父级任务条中：

- `taskConfig: { typeField: 'type' }` 指定类型字段。
- 父任务数据 `type: 'subview'`（或枚举 `VxeGanttTaskType.Subview`），子任务正常挂 `parentId`/`children`。
- 树节点列加 `treeNode: true`。
- `taskBarSubviewConfig: {}` 行内展示子任务；`{ showOverview: true }` 子任务展开后显示任务总览条。
- `taskBarConfig.barStyle.overviewBgColor` 自定义总览条颜色；`#task-bar-overview` 插槽自定义总览模板。

```ts
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  treeConfig: {
    transform: true,
    rowField: 'id',
    parentField: 'parentId'
  },
  taskConfig: {
    typeField: 'type'
  },
  taskBarSubviewConfig: {
    showOverview: true
  },
  taskBarConfig: {
    showProgress: true,
    showContent: true,
    barStyle: {
      overviewBgColor: '#54a9ff'
    }
  },
  columns: [
    { field: 'title', title: '任务名称', treeNode: true },
    { field: 'start', title: '开始时间', width: 100 }
  ],
  data: [
    { id: 10001, parentId: null, type: 'subview', title: '项目立项', start: '2024-03-01' },
    { id: 10002, parentId: 10001, type: 'task', title: '需求确认', start: '2024-03-03' }
  ]
})
```

### 17. 里程碑 milestone

里程碑用菱形图标标识关键节点，区别于时间跨度任务条：

- 任务 `type: 'milestone'`（或枚举 `VxeGanttTaskType.Milestone`）+ `taskBarMilestoneConfig: {}` 开启。
- `taskBarMilestoneConfig.icon` 自定义图标：字符串或函数 `icon({ row })` 按行返回。
- `iconStatus` 图标状态颜色：字符串（如 `'warning'`）或函数返回 `'error' | 'success' | 'warning'` 等。
- `iconStyle({ row })` 返回 CSS 对象自定义图标样式。
- 常配合 `taskViewConfig.gridding: { leftSpacing: 1, rightSpacing: 4 }` 调整网格间隔。

```ts
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  taskConfig: {
    typeField: 'type'
  },
  taskBarMilestoneConfig: {
    icon ({ row }) {
      return row.icon || 'vxe-icon-stop'
    },
    iconStatus ({ row }) {
      return row.progress >= 100 ? 'success' : 'warning'
    }
  },
  taskViewConfig: {
    gridding: {
      leftSpacing: 1,
      rightSpacing: 4
    }
  },
  columns: [
    { field: 'title', title: '任务名称', treeNode: true },
    { field: 'start', title: '关键日期', width: 120 }
  ],
  data: []
})
```

### 18. 编辑 editConfig

左侧任务表格支持单元格/整行编辑，修改后同步更新右侧任务条：

- `editConfig: { trigger: 'click', mode: 'cell' | 'row', showStatus: true }`：`mode: 'cell'` 单元格编辑、`'row'` 整行编辑。
- 列上配 `editRender`：`{ name: 'VxeInput' }`、`{ name: 'VxeDatePicker' }`、`{ name: 'VxeNumberInput', props: { type: 'integer', min: 0, max: 100 } }`。
- `editRules` 定义校验规则（见「表单校验」一节）。
- `keepSource: true` 保留原始数据（校验变动对比需要）。
- 新增行用 `insert(record)` 方法。
- **重要**：修改任务日期后必须调用 `refreshTaskView()` 刷新任务视图，通常放在 `editClosed` 事件中。

```vue
<template>
  <div>
    <vxe-button status="primary" @click="addEvent">新增</vxe-button>

    <vxe-gantt ref="ganttRef" v-bind="ganttOptions" v-on="ganttEvents"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeGanttInstance, VxeGanttProps, VxeGanttListeners } from 'vxe-gantt'

interface RowVO {
  id: number
  name: string
  startDate: string
  endDate: string
  progress: number
}

const ganttRef = ref<VxeGanttInstance<RowVO>>()

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  taskConfig: {
    titleField: 'name',
    startField: 'startDate',
    endField: 'endDate',
    progressField: 'progress'
  },
  editConfig: {
    mode: 'cell',
    trigger: 'click'
  },
  editRules: {
    name: [
      { required: true, message: '任务名称必填' }
    ],
    startDate: [
      { required: true, message: '开始时间必填' }
    ],
    endDate: [
      { required: true, message: '结束时间必填' }
    ],
    progress: [
      { required: true, message: '进度必填' }
    ]
  },
  columns: [
    { field: 'name', title: '任务名称', minWidth: 160, editRender: { name: 'VxeInput' } },
    { field: 'startDate', title: '开始时间', width: 140, editRender: { name: 'VxeDatePicker' } },
    { field: 'endDate', title: '结束时间', width: 140, editRender: { name: 'VxeDatePicker' } },
    { field: 'progress', title: '进度', width: 110, editRender: { name: 'VxeNumberInput', props: { type: 'integer', min: 0, max: 100 } } }
  ],
  data: []
})

const ganttEvents: VxeGanttListeners<RowVO> = {
  editClosed () {
    const $gantt = ganttRef.value
    if ($gantt) {
      // 修改任务时间后刷新视图
      $gantt.refreshTaskView()
    }
  }
}

const addEvent = () => {
  const $gantt = ganttRef.value
  if ($gantt) {
    $gantt.insert({ name: `新任务_${new Date().getTime()}` })
  }
}
</script>
```

任务条编辑两种方式：

- **直接拖拽**：默认支持拖拽任务条调整任务日期与进度，数据实时同步到左侧表格，无需额外配置。
- **弹窗表单**：监听 `taskBarClick({ row })` 事件，把行数据赋给 `vxe-form`（放 `vxe-modal` 中），确认校验通过后写回行数据并调用 `refreshTaskView()`。

### 19. 此刻线 taskNowLineConfig

- `taskViewConfig.showNowLine: true` 高亮此刻线（可用 `vxe-switch` 动态开关）。
- `taskNowLineConfig`（类型 `VxeGanttPropTypes.TaskNowLineConfig`）自定义样式：
  - `bgColor`/`fontColor` 线的背景色与颜色（可配 `vxe-color-picker` 动态选择）。
  - `width` 线宽度（数字，如 1/3/5）。
  - `mode` 显示方式：`'start'` 靠左、`'center'` 居中、`'end'` 靠右、`'progress'` 实际进度位置。
- `#task-now-line` 插槽完全自定义此刻线模板。

```vue
<template>
  <div>
    <vxe-radio-group v-model="taskNowLineConfig.mode">
      <vxe-radio-button checked-value="start" content="靠左"></vxe-radio-button>
      <vxe-radio-button checked-value="center" content="居中"></vxe-radio-button>
      <vxe-radio-button checked-value="end" content="靠右"></vxe-radio-button>
      <vxe-radio-button checked-value="progress" content="实际进度"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps, VxeGanttPropTypes } from 'vxe-gantt'
import XEUtils from 'xe-utils'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const taskNowLineConfig = reactive<VxeGanttPropTypes.TaskNowLineConfig>({
  mode: 'start',
  width: 3,
  fontColor: '#FF0000'
})

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 300,
  taskNowLineConfig,
  taskViewConfig: {
    scales: ['month', 'week'],
    showNowLine: true,
    tableStyle: {
      width: 480
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 160 },
    { field: 'end', title: '结束时间', width: 160 }
  ],
  data: [
    { id: 10001, title: '项目立项', start: XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -6)), end: XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 6)), progress: 75 },
    { id: 10002, title: '需求确认', start: XEUtils.toDateString(XEUtils.getWhatDay(new Date(), -3)), end: XEUtils.toDateString(XEUtils.getWhatDay(new Date(), 3)), progress: 92 }
  ]
})
</script>
```

### 20. 单元格合并 merge

- **合并表体单元格**：`mergeCells` 数组，规则 `{ row: 第几行开始, col: 第几列开始, rowspan: 合并多少行, colspan: 合并多少列 }`，行列合并写法相同。
- **合并列头**：`mergeHeaderCells` 数组，规则同上；`getMergeHeaderCells()` 方法获取当前合并规则。
- **自定义分组合并**：默认列头是树形分组表头，设置 `showCustomHeader: true` 转为自定义列头，配合 `children` 多级表头实现灵活的列头合并。
- **动态调整**：直接给 `ganttOptions.mergeHeaderCells`/`mergeCells` 赋新数组即可；由于临时合并的特性，列更新时可监听 `columns-change` 事件重新计算合并规则。

```ts
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 400,
  showCustomHeader: true,
  mergeHeaderCells: [
    { row: 0, col: 0, rowspan: 2, colspan: 1 },
    { row: 0, col: 1, rowspan: 2, colspan: 1 },
    { row: 1, col: 2, rowspan: 1, colspan: 2 },
    { row: 0, col: 4, rowspan: 2, colspan: 1 }
  ],
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { title: '开始时间', children: [
      { field: 'start', title: '日期', width: 100 }
    ] },
    { title: '结束时间', children: [
      { field: 'end', title: '', width: 100 }
    ] },
    { field: 'progress', title: '进度(%)', width: 100 }
  ],
  data: []
})
```

表体合并示例（第 1 列第 2 行起合并 3 行）：`mergeCells: [{ row: 1, col: 1, rowspan: 3, colspan: 1 }]`。

### 21. 复选框选择 checkboxConfig

列加 `type: 'checkbox'`，配合 `checkboxConfig`：

```vue
<template>
  <div>
    <vxe-button @click="selectAllEvent">全选</vxe-button>
    <vxe-button @click="clearEvent">清除选中</vxe-button>

    <vxe-gantt ref="ganttRef" v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGanttInstance, VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttRef = ref<VxeGanttInstance<RowVO>>()

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  checkboxConfig: {
    highlight: true,
    checkField: 'isChecked',
    checkMethod ({ row }) {
      return row.progress < 50
    }
  },
  columns: [
    { type: 'checkbox', width: 60 },
    { field: 'title', title: '任务名称', minWidth: 140 },
    { field: 'start', title: '开始时间', width: 100 }
  ],
  data: []
})

const selectAllEvent = () => {
  ganttRef.value?.setAllCheckboxRow(true)
}

const clearEvent = () => {
  ganttRef.value?.clearCheckboxRow()
}
</script>
```

`checkboxConfig` 完整能力：

- **基础**：`checkMethod({ row })` 返回 false 禁用手动勾选（禁用后仍可用 `setCheckboxRow`/`setAllCheckboxRow`/`clearCheckboxRow`/`toggleCheckboxRow`/`toggleAllCheckboxRow` 方法设置）；`checkField: 'isChecked'` 用字段绑定勾选状态，配合 `getCheckboxRecords()` 获取选中行。
- **高亮/触发**：`highlight: true` 高亮选中行；`trigger: 'cell' | 'row'` 指定点击单元格还是整行触发。
- **显示控制**：`visibleMethod({ row })` 返回 false 隐藏该行复选框。
- **Shift 批量**：`isShiftKey: true` 按住 Shift 键批量范围选择，事件 `checkboxRangeSelect({ rangeRecords })` 拿到范围数据。
- **滑动范围选择**：`range: true` 鼠标按住复选框列上下滑动选取，事件 `checkboxRangeStart`/`checkboxRangeEnd({ records })`；不支持树模式。
- **分页保留**：`reserve: true` 配合 `pagerConfig` 分页时不清除勾选；`getCheckboxReserveRecords()` 获取保留记录、`clearCheckboxReserve()` 清除；`showReserveStatus: true` 存在保留记录时未勾选当前页也显示半选状态。
- **给未知数据赋值**：`setCheckboxRowByKey([ids], true)` 可对尚未加载的页赋值，通常在 `initRendered` 事件中处理（未知数据只有主键，加载过后才转成实际行）。
- **树形注意**：树结构禁用复选框时，如果父节点被禁用，会失去父子联动能力。

### 22. 单选 radioConfig

列加 `type: 'radio'`，配合 `radioConfig`（用法与 checkboxConfig 类似，但只允许选中一行）：

- `labelField: 'title'` 指定单选框旁显示的文本字段。
- `checkMethod({ row })` 返回 false 禁用该行手动勾选，禁用后仍可调用 `setRadioRow(row)` 方法设置选中。
- `highlight: true` 高亮选中行。
- `trigger: 'cell' | 'row'` 指定触发方式。
- `visibleMethod({ row })` 控制是否显示单选框。
- `clearRadioRow()` 清除所有行选中。

```ts
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 300,
  radioConfig: {
    labelField: 'title',
    highlight: true
  },
  columns: [
    { type: 'radio', title: '请选择' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})

// 设置第一行选中 / 清除选中
const $gantt = ganttRef.value
$gantt.setRadioRow(ganttOptions.data[0])
$gantt.clearRadioRow()
```

### 23. 当前行 currentRow

- **高亮当前行**：`rowConfig: { isCurrent: true }`，点击行后高亮，事件 `currentRowChange({ rowIndex })` 监听变化。
- **方法控制**：`setCurrentRow(row)` 设置当前行、`clearCurrentRow()` 清除、`getCurrentRecord()` 获取当前行。
- **手动模式**：`currentRowConfig: { trigger: 'manual' }` 关闭自动触发，在 `cellClick`/`taskCellClick` 等事件中手动调用 `setCurrentRow` 控制。

```ts
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  rowConfig: {
    isCurrent: true,
    isHover: true
  },
  columns: [/* ... */],
  data: []
})

const ganttEvents: VxeGanttListeners<RowVO> = {
  currentRowChange ({ rowIndex }) {
    console.log('当前行索引', rowIndex)
  }
}
```

### 24. 行分组 rowGroup

通过 `aggregateConfig.groupFields` 指定分组字段，列加 `rowGroupNode: true` 显示分组节点：

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="handleRowGroup(['start'])">设置start分组</vxe-button>
      <vxe-button status="primary" @click="handleRowGroup(['title', 'start'])">设置title,start分组</vxe-button>
      <vxe-button @click="cancelRowGroup()">取消分组</vxe-button>
    </div>

    <vxe-gantt ref="ganttRef" v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGanttInstance, VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttRef = ref<VxeGanttInstance<RowVO>>()

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showOverflow: true,
  aggregateConfig: {},
  columns: [
    { field: 'title', title: '任务名称', rowGroupNode: true },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})

const handleRowGroup = (fields: string[]) => {
  ganttRef.value?.setRowGroups(fields)
}

const cancelRowGroup = () => {
  ganttRef.value?.clearRowGroups()
}
</script>
```

- 静态分组直接写 `aggregateConfig: { groupFields: ['start'] }`，支持多字段分组。
- 展开控制：`setRowGroupExpandByField('start', true)` 展开指定字段分组、`setAllRowGroupExpand(true)` 展开全部、`clearRowGroupExpand()` 关闭全部。

### 25. 行高拖拽增强 rowResizable

基础配置（`rowConfig.resizable` + 列 `rowResize`）见「列宽与行高拖拽」一节，进阶能力在 `resizableConfig`：

- `isAllRowDrag: true` 所有单元格都允许拖拽调整行高（不局限 `rowResize` 列）。
- `isDblclickAutoHeight: true` 双击单元格自适应行高。
- 冻结列场景下仍可拖拽调整行高。
- **手动操作**：`setRowHeight(rowOrId, height)` 设置行高（参数支持行对象或主键值，配 `rowConfig.keyField`）、`setRowHeightConf({ 10001: 60, 10003: 90 })` 批量设置、`getRowHeight(rowOrId)` 获取行高。

```ts
const ganttOptions = reactive<VxeWithRequired<VxeGanttProps<RowVO>, 'data'>>({
  border: true,
  cellConfig: {
    height: 80
  },
  rowConfig: {
    resizable: true
  },
  resizableConfig: {
    isAllRowDrag: true,
    isDblclickAutoHeight: true
  },
  columns: [/* ... */],
  data: []
})
```

### 26. 表尾 showFooter/footerData

- `showFooter: true` 开启表尾（可用 `vxe-switch` 动态开关）。
- `footerData` 设置表尾数据，结构与 `data` 一致；单行传对象，多行传数组；与 `data` 一样是响应式的。

```vue
<template>
  <div>
    <vxe-switch v-model="ganttOptions.showFooter">显示表尾</vxe-switch>

    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showFooter: true,
  footerData: {
    title: '合计',
    progress: 85
  },
  columns: [
    { type: 'seq', field: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 },
    { field: 'progress', title: '进度(%)', width: 100 }
  ],
  data: []
})
</script>
```

### 27. 内置表单 formConfig

甘特图可集成查询表单，由 `formConfig.items` 与 `formConfig.data` 渲染：

- `items` 每项 `{ field, title, span, itemRender }`；`itemRender.name` 用 `'VxeInput'`/`'VxeDatePicker'`/`'VxeNumberInput'`/`'VxeButtonGroup'` 等，按钮组通过 `options: [{ type: 'submit' | 'reset', content, status }]` 配置。
- `folding: true` 的表单项默认折叠不显示；配 `collapseNode: true` 的按钮项作为折叠开关。
- 表单事件用 `formSubmit`/`formReset` 监听。
- 按需加载时，表单功能需要导入 form 组件。

```ts
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  formConfig: {
    data: {
      name: '',
      startDate: ''
    },
    items: [
      { field: 'name', title: '任务名称', span: 6, itemRender: { name: 'VxeInput' } },
      { field: 'startDate', title: '开始时间', span: 6, itemRender: { name: 'VxeDatePicker' } },
      { span: 12, itemRender: { name: 'VxeButtonGroup', options: [
        { type: 'submit', content: '查询', status: 'primary' },
        { type: 'reset', content: '重置' }
      ] } }
    ]
  },
  columns: [/* ... */],
  data: []
})

const ganttEvents: VxeGanttListeners<RowVO> = {
  formSubmit () {
    // 按 formConfig.data 查询
  },
  formReset () {
    // 重置后查询
  }
}
```

### 28. 表单校验 validConfig/editRules

配合编辑功能（`editConfig` + `editRules` + `keepSource: true`）使用：

- **校验方法**：`validate()` 校验变动数据、`validate(true)` 校验全量数据；返回错误 map（非空即不通过），是异步方法。
- **错误提示模式**：`validConfig.msgMode: 'full'` 同时显示多个错误提示，此时调用 `fullValidate()`/`fullValidate(true)` 校验（用法一样）。
- **错误提示样式**：`validConfig.theme: 'beautify'` 高亮样式（默认简化样式）；建议通过全局参数设置保持统一。
- **校验指定单元格**：`validateField(row, 'name')` 或 `validateField(row, ['name', 'progress'])`；传入数组（如 `getFullData()`）可校验一整列；`msgMode: 'full'` 模式下对应 `fullValidateField`。
- `#valid` 插槽自定义校验提示模板。

```ts
const validEvent = async () => {
  const $gantt = ganttRef.value
  if ($gantt) {
    const errMap = await $gantt.validate()
    if (errMap) {
      VxeUI.modal.message({ status: 'error', content: '校验不通过！' })
    } else {
      VxeUI.modal.message({ status: 'success', content: '校验成功！' })
    }
  }
}

const validField = async (row: RowVO) => {
  const $gantt = ganttRef.value
  if ($gantt) {
    const errMap = await $gantt.validateField(row, ['name', 'progress'])
    // ...
  }
}
```

### 29. 工具栏 toolbarConfig

`toolbarConfig` 配置甘特图顶部工具栏：

- `buttons`：左侧按钮数组 `[{ name, code, status, round }]`，`status` 为按钮状态（如 `'primary'`/`'error'`/`'success'`），`round: true` 圆形按钮。
- `tools`：右侧工具按钮数组，结构与 `buttons` 一致。
- 事件 `toolbarButtonClick` / `toolbarToolClick`，处理函数中取 `params.code` 判断点击了哪个按钮。
- 内置 code 功能：`refresh` 刷新（配合 `proxyConfig` 重新查询）、`zoom` 最大化。开启方式有三种：`refresh: true` / `zoom: true` 开关，或在 `buttons`/`tools` 中添加同 `code` 项（可自定义 name/round/status）。
- `slots: { buttons: 'toolbarButtons', tools: 'toolbarTools' }` 用插槽自定义工具栏左右区域（见「模板插槽」一节）。
- `custom: true` 开启列个性化设置（见「列个性化」一节）。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions" v-on="ganttEvents"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps, VxeGanttListeners } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showOverflow: true,
  height: 400,
  toolbarConfig: {
    // 左侧按钮
    buttons: [
      { name: '新增', code: 'myAdd', status: 'primary' },
      { name: '删除', code: 'myDel', status: 'error' },
      { name: '保存', code: 'mySave', status: 'success' }
    ],
    // 右侧工具按钮
    tools: [
      { name: '筛选', code: 'filter', status: 'primary' },
      { name: '设置', code: 'setting' }
    ],
    // 内置功能：方式1 开关
    refresh: true,
    zoom: true
    // 方式2/3：在 buttons 或 tools 中加同 code 项
    // buttons: [{ name: '自定义刷新按钮', code: 'refresh', round: true, status: 'primary' }]
    // tools: [{ name: '自定义刷新按钮', code: 'refresh', status: 'success' }]
  },
  taskBarConfig: {
    showProgress: true,
    showContent: true
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})

const ganttEvents: VxeGanttListeners = {
  toolbarButtonClick (params) {
    console.log(params.code)
  },
  toolbarToolClick (params) {
    console.log(params.code)
  }
}
</script>
```

### 30. 代理查询 proxyConfig

`proxyConfig.ajax.query` 配置查询接口，组件自动处理加载中状态：

- **列表模式**：query 返回 `Promise<RowVO[]>`，不配 `pagerConfig`。
- **分页模式**：额外配置 `pagerConfig: {}`，query 接收 `({ page })`，默认返回 `Promise<{ result: [], page: { total: 100 } }>`。
- `response` 映射响应字段：`response: { result: 'result', total: 'page.total' }`（按接口实际结构调整）。
- `showLoading: false` 关闭加载中效果。

```ts
// 列表模式
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 500,
  proxyConfig: {
    // showLoading: false, // 关闭加载中
    ajax: {
      query: () => {
        // 默认接收 Promise<any[]>
        return findList()
      }
    }
  },
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ]
})

// 分页模式
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 500,
  pagerConfig: {},
  proxyConfig: {
    // showLoading: false, // 关闭加载中
    // response: {
    //   result: 'result', // 配置响应结果列表字段
    //   total: 'page.total' // 配置响应结果总页数字段
    // },
    ajax: {
      query: ({ page }) => {
        // 默认接收 Promise<{ result: [], page: { total: 100 } }>
        return findPageList(page.pageSize, page.currentPage)
      }
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ]
})
```

### 31. 分页 pagerConfig

分页配置独立于代理查询，也可纯前端分页：

- `pagerConfig: {}` 即可开启分页；完整对象 `reactive<VxeGanttPropTypes.PagerConfig>({ total, currentPage, pageSize, layouts })`（`VxeGanttPropTypes` 从 `'vxe-gantt'` 导入）。
- `layouts` 自定义分页布局，可选值：`'Home' | 'PrevJump' | 'PrevPage' | 'Number' | 'NextPage' | 'NextJump' | 'End' | 'Sizes' | 'FullJump' | 'Total'`。
- **前端分页**：不配代理，监听 `pageChange ({ pageSize, currentPage })` 事件，手动切片 `data` 并配合 `loading` 状态。
- 分页后序号默认每页从 1 开始，用 `seqConfig.seqMethod({ rowIndex })` 实现跨页连续序号。
- **注意**：按需加载方式引入时，分页功能需要导入 `vxe-pc-ui` 的 pager 组件。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions" v-on="ganttEvents"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeGanttProps, VxeGanttPropTypes, VxeGanttListeners } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const allList = [
  { id: 10001, title: '项目立项', start: '2024-03-01', end: '2024-03-04', progress: 98 },
  { id: 10002, title: '需求确认', start: '2024-03-03', end: '2024-03-08', progress: 83 },
  { id: 10003, title: '方案设计', start: '2024-03-03', end: '2024-03-11', progress: 77 },
  { id: 10004, title: '方案评审', start: '2024-03-05', end: '2024-03-11', progress: 76 },
  { id: 10005, title: '界面设计', start: '2024-03-08', end: '2024-03-15', progress: 72 }
  // ...更多数据
]

// 前端分页
const handlePageData = () => {
  ganttOptions.loading = true
  setTimeout(() => {
    const { pageSize = 10, currentPage = 1 } = pagerVO
    pagerVO.total = allList.length
    ganttOptions.data = allList.slice((currentPage - 1) * pageSize, currentPage * pageSize)
    ganttOptions.loading = false
  }, 100)
}

const pagerVO = reactive<VxeGanttPropTypes.PagerConfig>({
  total: 0,
  currentPage: 1,
  pageSize: 10,
  layouts: ['Home', 'PrevJump', 'PrevPage', 'Number', 'NextPage', 'NextJump', 'End', 'Sizes', 'FullJump', 'Total']
})

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  showOverflow: true,
  border: true,
  loading: false,
  height: 500,
  pagerConfig: pagerVO,
  // 跨页连续序号
  seqConfig: {
    seqMethod ({ rowIndex }) {
      return (pagerVO.currentPage - 1) * pagerVO.pageSize + rowIndex + 1
    }
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})

const ganttEvents: VxeGanttListeners = {
  pageChange ({ pageSize, currentPage }) {
    pagerVO.currentPage = currentPage
    pagerVO.pageSize = pageSize
    handlePageData()
  }
}

handlePageData()
</script>
```

### 32. 列个性化 customConfig

`toolbarConfig.custom: true` 开启列个性化设置入口（工具栏出现设置按钮），`customConfig` 控制面板行为：

- `mode: 'drawer'` 抽屉模式 / `'modal'` 弹窗模式。
- `immediate: true` 勾选后立即生效（默认点击确认后才生效）。
- 支持分组列头（columns 带 `children`）的个性化。

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  columnConfig: {
    resizable: true
  },
  toolbarConfig: {
    custom: true
  },
  customConfig: {
    mode: 'modal',
    immediate: true
  },
  taskBarConfig: {
    showProgress: true,
    showContent: true
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称' },
    {
      field: 'group1',
      title: '分组1',
      children: [
        { field: 'start', title: '开始时间', width: 100 },
        { field: 'end', title: '结束时间', width: 100 }
      ]
    }
  ],
  data: []
})
</script>
```

### 33. 右键菜单 menuConfig

`menuConfig: { header, body, footer }` 分别配置表头/内容/表尾右键菜单，类型为 `VxeTablePropTypes.MenuConfig`（从 `'vxe-table'` 导入）：

- 每个区域 `options` 是二维数组，每个子数组是一组菜单项；菜单项 `{ code, name, prefixConfig, suffixConfig, visible, disabled, permissionCode, children }`。
- `children` 生成二级菜单；`prefixConfig: { icon: 'vxe-icon-download' }` 或 `prefixConfig: { content: 'Ctrl+S' }` 前缀，`suffixConfig` 同理后缀（`icon` 也可为返回 JSX 的函数，需 `<script lang="tsx" setup>`）。
- `permissionCode: 'xxx'` 按权限编码控制显隐；`visible`/`disabled` 静态控制；`visibleMethod({ options, row, column })` 动态控制——遍历 `options` 按 `row`/`column` 修改每项的 `visible`/`disabled`，返回 `true`。
- 表格被放置在滚动容器中可能导致菜单面板被遮挡，设置 `transfer: true` 解决。
- 事件：`cellMenu({ row })` 右键单元格（常配合 `setCurrentRow`），`menuClick({ menu, row, column })` 点击菜单项。
- 支持键盘操作：↑/↓ 移动选项、← 关闭二级菜单、→ 打开二级菜单、Esc 关闭、Enter/Space 选中当前项。

```vue
<template>
  <div>
    <vxe-gantt ref="ganttRef" v-bind="ganttOptions" v-on="ganttEvents"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import type { VxeGanttInstance, VxeGanttProps, VxeGanttListeners } from 'vxe-gantt'
import type { VxeTablePropTypes } from 'vxe-table'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttRef = ref<VxeGanttInstance<RowVO>>()

const menuConfig = reactive<VxeTablePropTypes.MenuConfig<RowVO>>({
  enabled: true,
  header: {
    options: [
      [
        { code: 'exportAll', name: '导出所有.csv', prefixConfig: { icon: 'vxe-icon-download' }, visible: true, disabled: false }
      ]
    ]
  },
  body: {
    options: [
      [
        { code: 'copy', name: '复制内容（Ctrl+C）', prefixConfig: { icon: 'vxe-icon-copy' }, visible: true, disabled: false },
        { code: 'clear', name: '清除内容', visible: true, disabled: false },
        { code: 'reload', name: '刷新表格', visible: true, disabled: false }
      ],
      [
        {
          code: 'fixed',
          name: '冻结列',
          children: [
            { code: 'cancelFixed', name: '取消冻结' },
            { code: 'fixedLeft', name: '冻结在左侧', prefixConfig: { icon: 'vxe-icon-fixed-left' } },
            { code: 'fixedRight', name: '冻结在右侧', prefixConfig: { icon: 'vxe-icon-fixed-right' } }
          ]
        }
      ],
      [
        { code: 'myPrint', name: '打印（Ctrl+P）', prefixConfig: { icon: 'vxe-icon-print' } },
        { code: 'myExport', name: '导出.csv', prefixConfig: { icon: 'vxe-icon-download' } }
      ]
    ]
  },
  footer: {
    options: [
      [
        { code: 'exportAll', name: '导出所有.csv', prefixConfig: { icon: 'vxe-icon-download' } }
      ]
    ]
  },
  visibleMethod ({ options, row, column }) {
    // 示例：只有 title 列允许清除操作，按行进度控制打印/导出显隐
    const isCopyDisabled = !column || column.field !== 'title'
    const isClearVisible = column && column.field === 'title'
    const isMyPrintVisible = row && row.progress < 30
    const isMyExportVisible = row && row.progress > 80
    options.forEach(list => {
      list.forEach(item => {
        if (item.code === 'copy') {
          item.disabled = isCopyDisabled
        }
        if (item.code === 'clear') {
          item.visible = isClearVisible
        }
        if (item.code === 'myPrint') {
          item.visible = isMyPrintVisible
        }
        if (item.code === 'myExport') {
          item.visible = isMyExportVisible
        }
      })
    })
    return true
  }
})

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showFooter: true,
  height: 400,
  rowConfig: {
    isCurrent: true
  },
  columnConfig: {
    resizable: true
  },
  menuConfig,
  columns: [
    { field: 'title', title: '任务名称' },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: [],
  footerData: [
    { title: '合计', start: 111, end: 222 }
  ]
})

const ganttEvents: VxeGanttListeners<RowVO> = {
  cellMenu ({ row }) {
    const $gantt = ganttRef.value
    if ($gantt) {
      $gantt.setCurrentRow(row)
    }
  },
  menuClick ({ menu, row, column }) {
    const $gantt = ganttRef.value
    if ($gantt) {
      switch (menu.code) {
        case 'copy':
          VxeUI.modal.message({ content: `点击了 "${menu.name}"`, status: 'info' })
          break
        case 'clear':
          $gantt.clearData(row, column.field)
          break
        case 'myPrint':
          $gantt.print()
          break
        case 'myExport':
          $gantt.exportData()
          break
      }
    }
  }
}
</script>
```

### 34. 虚拟滚动 virtualYConfig

大数据量甘特图用纵向虚拟滚动，行为与虚拟列表一致：

- `virtualYConfig: { enabled: true, gt: 0 }`：`enabled` 总开关，`gt` 为自动开启阈值（总行数大于 gt 时开启），`gt: 0` 表示总是启用。
- **树结构**：启用子任务纵向虚拟滚动需设置 `treeConfig.transform: true` 自动将列表转成树结构（平级数据 `parentId`），与虚拟列表行为完全一致。
- 理论上限：纵向最大 30w 行，横向平均上限 8w 列（最大上限 20w 列）。
- 渲染量限制：纵向可视区最大 60 行（总最大 30 万行），横向可视区最大 40 列（总最大 3 万列）。可视区数量指实际渲染的单元格数量（行×列）。
- 流畅度参考：渲染量小于 160 极致流畅、小于 400 流畅、大于 400 影响流畅度、大于 600 卡顿、大于 1400 严重卡顿。
- 键盘操作：↑/↓/←/→ 匀速滚动数据、PageUp/PageDown 翻页滚动、Space 翻页滚动、Home 滚动到顶部、End 滚动到底部。

```ts
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showOverflow: true,
  showHeaderOverflow: true,
  showFooterOverflow: true,
  height: 600,
  // 树结构虚拟滚动需 transform 平级结构
  treeConfig: {
    transform: true,
    rowField: 'id',
    parentField: 'parentId'
  },
  virtualYConfig: {
    enabled: true,
    gt: 0
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称', treeNode: true },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
```

### 35. 滚动条 scrollbarConfig

甘特图默认使用原生滚动条（`useScrollbar: false`），也可切换为自定义滚动条：

**原生滚动条**：

- `scrollbarConfig.width` / `scrollbarConfig.height` 设置任意一个都会同步滚动条宽度和高度。
- `scrollbarConfig.xConfig.position`（`'top' | 'bottom'`）、`scrollbarConfig.yConfig.position`（`'left' | 'right'`）调整滚动条位置。
- 外观通过 CSS 变量与 `::-webkit-scrollbar` 伪元素自定义：`--vxe-ui-table-view-scrollbar-width` / `--vxe-ui-table-view-scrollbar-height`。
- 需要 `xConfig`/`yConfig` 时类型写 `VxeWithRequired<VxeTablePropTypes.ScrollbarConfig, 'xConfig' | 'yConfig'>`（`VxeTablePropTypes` 从 `'vxe-table'` 导入）。

**自定义滚动条**（`useScrollbar: true`）：

- `scrollbarConfig.autoHide: true` 自动隐藏。
- `scrollbarConfig.fluentOverlay: true` 悬浮叠加显示（默认细线悬浮变宽），可与 `autoHide` 叠加。
- `scrollbarConfig.visible` 控制显隐；`scrollbarConfig.width` 宽度。
- 颜色通过 CSS 变量：`--vxe-ui-scrollbar-track-background-color`（轨道）、`--vxe-ui-scrollbar-thumb-background-color`（滑块）、`--vxe-ui-scrollbar-thumb-hover-background-color`、`--vxe-ui-scrollbar-thumb-active-background-color`；hover/active 色可用 `VxeUI.color.darken(color, 5)` / `darken(color, 10)` 派生。

```vue
<template>
  <div>
    X：<vxe-radio-group v-model="scrollbarConfig.xConfig.position">
      <vxe-radio-button checked-value="top" content="top"></vxe-radio-button>
      <vxe-radio-button checked-value="bottom" content="bottom"></vxe-radio-button>
    </vxe-radio-group>
    Y：<vxe-radio-group v-model="scrollbarConfig.yConfig.position">
      <vxe-radio-button checked-value="left" content="left"></vxe-radio-button>
      <vxe-radio-button checked-value="right" content="right"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-gantt v-bind="ganttOptions"></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps, VxeWithRequired } from 'vxe-gantt'
import type { VxeTablePropTypes } from 'vxe-table'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const scrollbarConfig = reactive<VxeWithRequired<VxeTablePropTypes.ScrollbarConfig, 'xConfig' | 'yConfig'>>({
  xConfig: {
    position: 'top'
  },
  yConfig: {
    position: 'left'
  }
})

// 原生滚动条宽度（width/height 设任一即同步宽高）
// scrollbarConfig.width = 12

// 自定义滚动条：useScrollbar: true + scrollbarConfig: { autoHide: true, fluentOverlay: true }
const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 400,
  useScrollbar: false,
  scrollbarConfig,
  taskBarConfig: {
    showProgress: true,
    showContent: true
  },
  columns: [
    { type: 'seq', width: 70 },
    { field: 'title', title: '任务名称', minWidth: 300 },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

自定义滚动条颜色（CSS 变量方式）：

```vue
<template>
  <div>
    <vxe-gantt
      v-bind="ganttOptions"
      :style="{
        '--vxe-ui-scrollbar-track-background-color': trackBgColor,
        '--vxe-ui-scrollbar-thumb-background-color': thumbBgColor,
        '--vxe-ui-scrollbar-thumb-hover-background-color': thumbHoverBgColor,
        '--vxe-ui-scrollbar-thumb-active-background-color': thumbActiveBgColor
      }"
    ></vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive, computed } from 'vue'
import { VxeUI } from 'vxe-pc-ui'
import type { VxeGanttProps } from 'vxe-gantt'

const trackBgColor = ref('transparent')
const thumbBgColor = ref('#00BFFF')
const thumbHoverBgColor = computed(() => VxeUI.color.darken(thumbBgColor.value, 5))
const thumbActiveBgColor = computed(() => VxeUI.color.darken(thumbBgColor.value, 10))

const ganttOptions = reactive<VxeGanttProps>({
  border: true,
  height: 400,
  useScrollbar: true,
  columns: [],
  data: []
})
</script>
```

### 36. 模板插槽

甘特图插槽分三类：列插槽（`${field}_${slotName}`）、布局插槽、甘特专属插槽。

**列插槽**：列上 `slots: { default, header, edit, filter, footer, valid, checkbox, radio }` 指定插槽名，模板名约定为 `${field}_${slotName}`（如 `title_edit`、`title_valid`、`imgUrl_default`）。插槽作用域参数随类型不同：`default/edit/footer` 为 `{ row, column }`，`filter` 为 `{ column }`（遍历 `column.filters`），`valid` 为 `{ content }`。

**JSX 写法**：把 `slots` 值从字符串改为函数，需 `<script lang="tsx" setup>`：

```ts
slots: {
  default ({ row }) {
    return <vxe-image src={row.imgUrl} width="36" height="30"></vxe-image>
  }
}
```

**渲染性能排序**：提前转换好数据给 `data=[{...}]`（最优） > 列 `formatter` 格式化（优，field 值变化时调用） > 列 `slots` 自定义插槽模板（差，实时响应调用）。大数据量优先用 formatter 或预转换数据。

**布局插槽**：`#form` 表单区域、`#toolbarButtons` 工具栏左侧、`#toolbarTools` 工具栏右侧、`#top` 顶部、`#bottom` 底部、`#left`/`#right` 表格左右边、`#asideLeft`/`#asideRight` 组件左右侧、`#pager` 分页区域。工具栏左右区域需配合 `toolbarConfig.slots: { buttons: 'toolbarButtons', tools: 'toolbarTools' }`。

**layouts 自定义布局**：二维数组 `[[头部], [主体+支持侧边栏], [尾部]]`，任意拼接。`Gantt` 为甘特图主体占位符：

```ts
// 三段式：头（Top+Form）、主体（Toolbar+Pager+Gantt）、尾（Bottom）
layouts: [
  ['Top', 'Form'],
  ['Toolbar', 'Pager', 'Gantt'],
  ['Bottom']
]

// 单行平铺，去掉左右侧边栏
layouts: [
  ['Form', 'Toolbar', 'Top', 'Gantt', 'Bottom', 'Pager']
]
```

**提示插槽**：`#header-tooltip`（表头）、`#tooltip`（单元格）、`#footer-tooltip`（表尾）自定义溢出提示内容，需分别开启 `showHeaderOverflow`/`showOverflow`/`showFooterOverflow`。内容较多时用 `tooltipConfig`/`headerTooltipConfig`/`footerTooltipConfig` 设置容器尺寸 `{ maxWidth, maxHeight }`（还有 `width`/`height`）。

**scales 标题插槽**：时间轴刻度标题用 tsx 插槽自定义，`dateObj` 提供日期信息（`M` 月、`d` 日等）：

```tsx
taskViewConfig: {
  scales: [
    {
      type: 'month',
      slots: {
        title: ({ dateObj }) => {
          return <span style="color: red;">{`自定义内容：第${dateObj.M}月份`}</span>
        }
      }
    },
    {
      type: 'date',
      slots: {
        title: ({ dateObj }) => {
          return <span style="color: blue;">{dateObj.d}</span>
        }
      }
    }
  ]
}
```

布局插槽完整示例：

```vue
<template>
  <div>
    <vxe-gantt v-bind="ganttOptions">
      <template #form>
        <vxe-notice-bar direction="right" style="background: dodgerblue;">自定义表单区域</vxe-notice-bar>
      </template>

      <template #toolbarButtons>
        <vxe-notice-bar direction="left" style="background: cadetblue;width: 100%;">自定义工具栏左侧</vxe-notice-bar>
      </template>

      <template #toolbarTools>
        <vxe-notice-bar direction="right" style="background: orange;">自定义工具栏右侧</vxe-notice-bar>
      </template>

      <template #top>
        <vxe-notice-bar direction="right" content="自定义顶部区域" style="background: green;color: #fff;"></vxe-notice-bar>
      </template>

      <template #bottom>
        <vxe-notice-bar direction="right" content="自定义底部区域" style="background: palegreen;"></vxe-notice-bar>
      </template>

      <template #pager>
        <vxe-notice-bar direction="left" style="background: red;">自定义分页区域</vxe-notice-bar>
      </template>
    </vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import type { VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  height: 400,
  showOverflow: true,
  toolbarConfig: {
    slots: {
      buttons: 'toolbarButtons',
      tools: 'toolbarTools'
    }
  },
  columns: [
    { field: 'title', title: '任务名称', minWidth: 140 },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: []
})
</script>
```

### 37. 选择、筛选、校验与表尾插槽定制

复选/单选/筛选/校验/表尾都可通过列插槽完全自定义外观，配合实例方法操作状态：

**复选框模板**：`{ type: 'checkbox', slots: { header: 'checkbox_header', checkbox: 'checkbox_cell' } }`，插槽作用域 `{ checked, indeterminate }`；点击时 `@click.stop` 后调用 `$gantt.toggleAllCheckboxRow()`（表头）、`$gantt.toggleCheckboxRow(row)`（单元格）、`$gantt.setCheckboxRow(row, checked)`（指定选中状态）。

**单选框模板**：`{ type: 'radio', slots: { radio: 'radio_cell' } }`，作用域 `{ row, checked }`，点击调用 `$gantt.setRadioRow(row)`。

**筛选模板**：列上 `filters: [{ data: '' }]` 定义筛选项 + `filterMethod({ option, cellValue })` 过滤逻辑 + `slots: { filter: 'xxx_filter' }`；插槽中 `v-for` 遍历 `column.filters` 绑定 `option.data`，变更时调用 `$gantt.updateFilterOptionStatus(option, !!option.data)`。

**表尾模板**：`showFooter: true` + `footerData` + 列 `slots: { footer: 'title_footer' }`，作用域 `{ row }`（row 为表尾数据行）。

**校验提示模板**：`editRules` + 列 `slots: { valid: 'title_valid' }`，作用域 `{ content }`（错误信息）；触发校验调用 `$gantt.validate(true)`。

```vue
<template>
  <div>
    <vxe-gantt ref="ganttRef" v-bind="ganttOptions">
      <template #title_filter="{ column }">
        <vxe-input v-for="(option, index) in column.filters" :key="index" v-model="option.data" @change="changeFilterEvent(option)"></vxe-input>
      </template>

      <template #checkbox_header="{ checked, indeterminate }">
        <span @click.stop="toggleAllCheckboxEvent">
          <i v-if="indeterminate" class="vxe-icon-square-minus-fill"></i>
          <i v-else-if="checked" class="vxe-icon-square-checked-fill"></i>
          <i v-else class="vxe-icon-checkbox-unchecked"></i>
        </span>
      </template>

      <template #checkbox_cell="{ row, checked, indeterminate }">
        <span @click.stop="toggleCheckboxEvent(row)">
          <i v-if="indeterminate" class="vxe-icon-square-minus-fill"></i>
          <i v-else-if="checked" class="vxe-icon-square-checked-fill"></i>
          <i v-else class="vxe-icon-checkbox-unchecked"></i>
        </span>
      </template>

      <template #title_valid="{ content }">
        <span style="color: blue;">
          <vxe-icon name="warning-circle-fill"></vxe-icon>
          <span>错误：{{ content }}</span>
        </span>
      </template>

      <template #title_footer="{ row }">
        <span style="color: red">平均进度：{{ row.progress }}%</span>
      </template>
    </vxe-gantt>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import type { VxeGanttInstance, VxeGanttProps } from 'vxe-gantt'

interface RowVO {
  id: number
  title: string
  start: string
  end: string
  progress: number
}

const ganttRef = ref<VxeGanttInstance<RowVO>>()

const ganttOptions = reactive<VxeGanttProps<RowVO>>({
  border: true,
  showOverflow: true,
  showFooter: true,
  editConfig: {
    mode: 'cell',
    trigger: 'click'
  },
  editRules: {
    title: [
      { required: true, message: '必须填写' }
    ]
  },
  columns: [
    { type: 'checkbox', width: 60, slots: { header: 'checkbox_header', checkbox: 'checkbox_cell' } },
    {
      field: 'title',
      title: '任务名称',
      minWidth: 140,
      editRender: { name: 'input' },
      filters: [
        { data: '' }
      ],
      filterMethod ({ option, cellValue }) {
        return `${cellValue}`.indexOf(option.data) > -1
      },
      slots: {
        filter: 'title_filter',
        valid: 'title_valid',
        footer: 'title_footer'
      }
    },
    { field: 'start', title: '开始时间', width: 100 },
    { field: 'end', title: '结束时间', width: 100 }
  ],
  data: [],
  footerData: [
    { progress: 85 }
  ]
})

const changeFilterEvent = (option: any) => {
  const $gantt = ganttRef.value
  if ($gantt) {
    $gantt.updateFilterOptionStatus(option, !!option.data)
  }
}

const toggleAllCheckboxEvent = () => {
  const $gantt = ganttRef.value
  if ($gantt) {
    $gantt.toggleAllCheckboxRow()
  }
}

const toggleCheckboxEvent = (row: RowVO) => {
  const $gantt = ganttRef.value
  if ($gantt) {
    $gantt.toggleCheckboxRow(row)
  }
}
</script>
```

### 38. 甘特专属插槽与多任务条

**任务条插槽**：

- `#task-bar="{ row }"` 完全自定义任务条内容（替代默认条渲染）。
- `#task-bar-tooltip="{ row }"` 自定义任务条悬浮提示（配合 `taskBarConfig.showTooltip: true`）。
- `#task-bar-overview` 自定义子任务总览条（见「子任务总览」一节）。
- `#task-now-line` 自定义此刻线标记，插槽内容用绝对定位自绘（如 `position: absolute; top: 0; left: 0`）。
- `#task-cell-title` 相关：任务视图单元格标题通过 `taskViewConfig.scales[].slots.title`（tsx）自定义（见「模板插槽」一节）。

**多任务条（计划/实际双进度）**：通过构造结构数据，用行内子视图（subview）在一个父行内展示多条任务条：

- `handleMultiTask` 把每条业务数据拆成 3 行：分组行（`flag: 3`，`type: VxeGanttTaskType.Subview`，`newId: 'g' + id`）、计划行（`flag: 1`，`newParentId: 'g' + id`）、实际行（`flag: 2`，`newParentId: 'g' + id`）。
- `treeConfig: { transform: true, rowField: 'newId', parentField: 'newParentId', showIcon: false }` 平级转树、隐藏展开图标。
- `taskConfig: { titleField, startField, endField, progressField, typeField: 'type' }` 指定拆分后的任务字段。
- `taskBarSubviewConfig: { showOverview: true, barStyle({ row }) }` 中用 `barStyle` 返回 `{ style: { top: '-12px' / '12px' } }` 偏移计划/实际条避免重叠；该参数只作用于父级行内子视图。
- `taskBarConfig.barStyle({ row })` 按 `flag` 返回不同颜色区分计划/实际。
- 类型写法 `VxeWithRequired<VxeGanttProps<DoubleRowVO>, 'treeConfig'>`（`VxeWithRequired` 从 `'vxe-gantt'` 导入）。
- 注意：混合模式（子任务+行内子视图同时用）时，父级任务无法显示双进度条，子任务可以完整显示双进度条。

```ts
// 将实际和计划一分二
const handleMultiTask = (list: RowVO[]) => {
  const multiRest: DoubleRowVO[] = []
  list.forEach((item) => {
    const groupRow: DoubleRowVO = {
      ...item,
      newTitle: `${item.title}`,
      flag: 3,
      newId: `g${item.id}`,
      newParentId: null,
      start: '',
      end: '',
      progress: 97,
      type: VxeGanttTaskType.Subview
    }
    // 计划
    const planRow: DoubleRowVO = {
      ...item,
      newTitle: `计划：${item.title}`,
      flag: 1,
      newId: `p${item.id}`,
      newParentId: `g${item.id}`,
      start: item.planStartDate,
      end: item.planEndDate,
      progress: item.planProgress
    }
    // 实际
    const actualRow: DoubleRowVO = {
      ...item,
      newTitle: `实际：${item.title}`,
      flag: 2,
      newId: `a${item.id}`,
      newParentId: `g${item.id}`,
      start: item.actualStartDate,
      end: item.actualEndDate,
      progress: item.actualProgress
    }
    multiRest.push(groupRow, planRow, actualRow)
  })
  return multiRest
}

const ganttOptions = reactive<VxeWithRequired<VxeGanttProps<DoubleRowVO>, 'treeConfig'>>({
  border: true,
  height: 500,
  treeConfig: {
    transform: true, // 自动将列表转为树结构
    rowField: 'newId', // 自定义树节点关联的主键
    parentField: 'newParentId', // 自定义树节点关联的父节点的字段名
    showIcon: false // 是否显示展开按钮
  },
  taskConfig: {
    titleField: 'newTitle',
    startField: 'start',
    endField: 'end',
    progressField: 'progress',
    typeField: 'type'
  },
  taskBarSubviewConfig: {
    showOverview: true,
    // 自定义子任务视图任务条的样式，该参数只作用于父级行内子视图
    barStyle ({ row }) {
      if (row.flag === 1) {
        return {
          style: {
            top: '-12px' // 偏移位置，计划与实际不重叠
          }
        }
      }
      if (row.flag === 2) {
        return {
          style: {
            top: '12px' // 偏移位置，计划与实际不重叠
          }
        }
      }
    }
  },
  taskBarConfig: {
    showProgress: true,
    showContent: true,
    barStyle ({ row }) {
      return {
        round: true,
        bgColor: row.flag === 1 ? '#40d9ef' : (row.flag === 2 ? '#31d231' : ''),
        completedBgColor: row.flag === 1 ? '#409eff' : (row.flag === 2 ? '#14ae14' : '')
      }
    }
  },
  columns: [
    { field: 'newTitle', title: '任务名称', minWidth: 160, treeNode: true },
    { field: 'planStartDate', title: '计划开始日期', width: 140 },
    { field: 'planEndDate', title: '计划结束日期', width: 140 },
    { field: 'actualStartDate', title: '实际开始日期', width: 140 },
    { field: 'actualEndDate', title: '实际结束日期', width: 140 }
  ],
  data: []
})
```

## API

### vxe-gantt Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| id | string |  |  |  |  |
| columns | array |  |  |  |  |
| columns[].type | string |  |  |  |  |
| columns[].type.seq |  |  |  |  |  |
| columns[].type.checkbox |  |  |  |  |  |
| columns[].type.radio |  |  |  |  |  |
| columns[].type.expand |  |  |  |  |  |
| columns[].type.html |  |  |  |  |  |
| columns[].field | string |  |  |  |  |
| columns[].title | string |  |  |  |  |
| columns[].permissionCode | string |  |  |  |  |
| columns[].width | number \| string | 继承 table.column-config.width | auto, px, % |  |  |
| columns[].minWidth | number \| string | 继承 table.column-config.minWidth | auto, px, % |  |  |
| columns[].maxWidth | number \| string | 继承 table.column-config.maxWidth | px, % |  |  |
| columns[].resizable | boolean | 继承 table.resizable |  |  |  |
| columns[].visible | boolean | true |  |  |  |
| columns[].fixed | string |  | left（冻结左侧）, right（冻结右侧） |  |  |
| columns[].align | string | 继承 table.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| columns[].headerAlign | string | 继承 align > 继承 table.header-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| columns[].footerAlign | string | 继承 align > 继承 table.footer-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| columns[].showOverflow | string \| boolean | 继承 table.show-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| columns[].showHeaderOverflow | string \| boolean | 继承 table.show-header-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| columns[].showFooterOverflow | boolean \| string | 继承 table.show-footer-overflow | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| columns[].className | string \| (({row, rowIndex, $rowIndex, column, columnIndex, $columnIndex}) => any) |  |  |  |  |
| columns[].headerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |
| columns[].footerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |
| columns[].padding | boolean | 继承 cell-config.padding |  |  |  |
| columns[].padding.top | boolean |  |  |  |  |
| columns[].padding.bottom | boolean |  |  |  |  |
| columns[].padding.left | boolean |  |  |  |  |
| columns[].padding.right | boolean |  |  |  |  |
| columns[].dragSort | boolean | false |  |  |  |
| columns[].verticalAlign | string | 继承 cell-config.verticalAlign | top, center |  |  |
| columns[].formatter | (({ cellValue, row, column }) => string) \| any[] \| string |  |  |  |  |
| columns[].headerFormatter | (({ cellValue, column, cellTitle }) => string) \| any[] \| string |  |  |  |  |
| columns[].footerFormatter | (({ cellValue, row, column, itemValue, items }) => string) \| any[] \| string |  |  |  |  |
| columns[].sortable | boolean | false |  |  |  |
| columns[].sortBy | string \| (({ row, column }) => string \| number) |  |  |  |  |
| columns[].sortType | string | auto | auto, number, string |  |  |
| columns[].filters | any[] |  |  |  |  |
| columns[].filters[].label | string |  |  |  | 显示的值 |
| columns[].filters[].value | any |  |  |  | 实际的值 |
| columns[].filters[].checked | boolean | false |  |  | 默认是否选中 |
| columns[].filters[].resetValue | any |  |  |  | 重置时的默认值 |
| columns[].filters[].data | any |  |  |  | 自定义渲染的数据值（当使用自定义模板时可能会用到） |
| columns[].floatingFilters | boolean | false |  |  |  |
| columns[].filterMultiple | boolean | true |  |  |  |
| columns[].filterMethod | ({ value, option, cellValue, row, column }) => boolean |  |  |  |  |
| columns[].filterResetMethod | ({ options, column }) => void |  |  |  |  |
| columns[].filterRecoverMethod | ({ option, column }) => void |  |  |  |  |
| columns[].filterRender | any |  |  |  |  |
| columns[].filterRender.name | String |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect |  | 渲染器名称 |
| columns[].filterRender.props | Object |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].filterRender.events | Object | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].filterRender.content | String |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| columns[].headerExportMethod | ({ column, options }) => string |  |  |  | 自定义表头单元格数据导出方法，返回自定义的标题 |
| columns[].exportMethod | ({ row, column, options }) => string |  |  |  | 自定义单元格数据导出方法，返回自定义的值 |
| columns[].footerExportMethod | ({ items, _columnIndex, options }) => string |  |  |  | 自定义表尾单元格数据导出方法，返回自定义的值 |
| columns[].titleHelp | any |  |  |  | 即将废弃，请使用 title.prefix |
| columns[].titleHelp.content | string |  |  |  | 提示消息（支持开启国际化） |
| columns[].titleHelp.message | string |  |  |  | 请使用 content |
| columns[].titleHelp.icon | string |  |  |  | 自定义图标 |
| columns[].titlePrefix | any |  |  |  | 标题前缀图标配置项 |
| columns[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| columns[].titlePrefix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| columns[].titlePrefix.icon | string |  |  |  | 自定义图标 |
| columns[].titleSuffix | any |  |  |  | 标题后缀图标配置项 |
| columns[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| columns[].titleSuffix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |
| columns[].titleSuffix.icon | string |  |  |  | 自定义图标 |
| columns[].aggFunc | boolean \| string |  | sum,max,count,avg,min,max,first,last |  |  |
| columns[].copyMethod | (params: { isCut, row, column, cellValue }) => string |  |  |  |  |
| columns[].cutMethod | (params: { row, column, cellValue, clipData }) => void |  |  |  |  |
| columns[].pasteMethod | (params: { isCut, row, column, cellValue, clipData }) => void |  |  |  |  |
| columns[].cellType | string | auto | auto（默认自动转换），number（数值）, string（字符串） |  |  |
| columns[].cellRender | any |  |  |  |  |
| columns[].cellRender.name | string |  | VxeText, VxeLink, VxeButton, VxeButtonGroup, VxeSwitch, VxeTextEllipsis, VxeImage, VxeImageGroup, VxeRate, VxeUpload, FormatSelect, FormatTreeSelect, FormatNumberInput |  | 渲染器名称 |
| columns[].cellRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].cellRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |
| columns[].cellRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |
| columns[].cellRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |
| columns[].cellRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |
| columns[].cellRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].cellRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| columns[].cellRender.showNegativeStatus | boolean | false |  |  | 当值为负数时，自动显示为红色（仅用于特殊组件） |
| columns[].rules | array |  |  |  |  |
| columns[].rules[].field | string |  |  |  |  |
| columns[].rules[].required | boolean | false |  |  | 是否必填 |
| columns[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| columns[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| columns[].rules[].type | string | string | number, string, array |  | 数据校验的类型 |
| columns[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| columns[].rules[].validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| columns[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| columns[].rules[].trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） |
| columns[].rules[].maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| columns[].editRender | any |  |  |  |  |
| columns[].editRender.name | string |  | input, textarea, select, VxeInput, VxeSelect, VxeSwitch, VxeDatePicker, VxeDateRangePicker, VxeNumberInput, VxeTreeSelect, VxeTableSelect, VxeIconPicker, VxeColorPicker |  | 渲染器名称 |
| columns[].editRender.enabled | boolean | true |  |  | 是否启用 |
| columns[].editRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].editRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |
| columns[].editRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |
| columns[].editRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |
| columns[].editRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |
| columns[].editRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].editRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| columns[].editRender.autofocus | String |  |  |  | 请使用 autoFocus |
| columns[].editRender.autoFocus | boolean \| string |  |  |  | 如果是自定义渲染可以指定聚焦的选择器,例如 .my-input |
| columns[].editRender.autoselect | boolean | false |  |  | 请使用 autoSelect |
| columns[].editRender.autoSelect | boolean | false |  |  | 是否在激活编辑之后自动选中输入框内容 |
| columns[].editRender.defaultValue | any \| ({ column }) => any | null |  |  | 默认值（插入数据时列的默认值） |
| columns[].editRender.immediate | boolean | false |  |  | 输入值实时同步更新（默认情况下单元格编辑的值只会在被触发时同步，如果需要实时同步可以设置为 true） |
| columns[].editRender.placeholder | string |  |  |  | 单元格占位符，但单元格为空值时显示的占位符 |
| columns[].editRender.showNegativeStatus | boolean | false |  |  | 当值为负数时，自动显示为红色（仅用于特殊组件） |
| columns[].contentRender | any |  |  |  |  |
| columns[].contentRender.name | string |  |  |  | 渲染器名称 |
| columns[].contentRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| columns[].contentRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| columns[].treeNode | boolean | false |  |  |  |
| columns[].params | any |  |  |  |  |
| columns[].colId | string \| number |  |  |  | 自定义列的唯一主键（注：列主键必须确保唯一，操作不正确将导致出现问题） |
| columns[].children | Array<ColumnConfig> |  |  |  | 表头分组 |
| columns[].slots |  |  |  |  |  |
| columns[].slots.default | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 自定义显示内容模板 |
| columns[].slots.header | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, firstFilterOption, fixed} |  |  | 自定义表头内容的模板 |
| columns[].slots.footer | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, items, fixed} |  |  | 自定义表尾内容的模板（只有传 footerData 才有对应参数 row, rowIndex, $rowIndex） |
| columns[].slots.title | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, fixed} |  |  | 只对 type=checkbox,radio 有效，自定义标题模板 |
| columns[].slots.checkbox | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, indeterminate, fixed} |  |  | 只对 type=checkbox 有效，自定义复选框模板 |
| columns[].slots.radio | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, fixed} |  |  | 只对 type=radio 有效，自定义单选框模板 |
| columns[].slots.content | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, fixed} |  |  | 只对 type=expand 有效，自定义展开后的内容模板 |
| columns[].slots.groupContent | string \| ((params) => JSX) | { groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  |  |  |
| columns[].slots.groupValues | string \| ((params) => JSX) | { aggValue, groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  |  |  |
| columns[].slots.filter | string \| ((params) => JSX) | {option, column, columnIndex, $columnIndex, fixed} |  |  | 只对 filter-render 启用时有效，自定义筛选模板 |
| columns[].slots.edit | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 只对 edit-render 启用时有效，自定义可编辑组件模板 |
| columns[].slots.valid | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, rule, content} |  |  | 只对 edit-rules 与 edit-render 启用时有效，自定义校验提示模板 |
| data | any[] |  |  |  |  |
| height | number \| string |  | %, px |  |  |
| min-height | number \| string | 默认 144，继承 setConfig.table.minHeight | %, px |  | 表格最小高度 |
| max-height | number \| string |  | %, px |  |  |
| auto-resize | boolean | 默认 true，继承 setConfig.table.autoResize |  |  |  |
| sync-resize | boolean \| string \| number |  |  |  |  |
| stripe | boolean | 默认 false，继承 setConfig.table.stripe |  |  |  |
| border | boolean \| string | 默认 false，继承 setConfig.table.border | default（默认）, full（完整边框）, outer（外边框）, inner（内边框）, none（无边框） |  |  |
| round | boolean | 默认 false，继承 setConfig.table.round |  |  |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| loading | boolean | true |  |  |  |
| align | string | left | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| header-align | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| footer-align | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| show-header | boolean | false |  |  |  |
| row-class-name | string \| (({ row, rowIndex, $rowIndex }) => any) |  |  |  |  |
| cell-class-name | string \| (({ row, rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| header-row-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| header-cell-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| footer-row-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| footer-cell-class-name | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| cell-style | any \| (({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| header-cell-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| footer-cell-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| row-style | any \| (({ row, rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| header-row-style | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |
| footer-row-style | any \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |
| show-footer | boolean | false |  |  |  |
| footer-data | any[] |  |  |  |  |
| footer-method | ({ columns, data }) => any[][] |  |  |  |  |
| show-custom-header | boolean | false |  |  |  |
| merge-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |
| merge-header-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |
| merge-footer-cells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |
| merge-footer-items | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |
| span-method | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  |
| footer-span-method | ({ $rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  |
| show-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| show-header-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| show-footer-overflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |
| keep-source | boolean | 默认 false，继承 setConfig.table.keepSource |  |  |  |
| column-config | any | 继承 setConfig.table.columnConfig |  |  | 列配置信息 |
| column-config.useKey | boolean | false |  |  | 是否需要为每一列的 VNode 设置 key 属性 |
| column-config.isCurrent | boolean | false |  |  | 当鼠标点击列头时，是否要高亮当前列 |
| column-config.currentMethod | ({ column }) => boolean |  |  |  | 已废弃，请使用 current-column-config.beforeSelectMethod |
| column-config.isHover | boolean | false |  |  | 当鼠标移到列头时，是否要高亮当前头 |
| column-config.resizable | boolean |  | false |  | 每一列是否启用列宽调整 |
| column-config.width | number, string |  | auto, px, % |  | 每一列的宽度 |
| column-config.minWidth | number, string |  | auto, px, % |  | 每一列的最小宽度 |
| column-config.autoOptions | object |  |  |  | 用于 column.width=auto \| column.min-width=auto 自适应单元格宽度参数 |
| column-config.autoOptions.isCalcHeader | boolean | true |  |  |  |
| column-config.autoOptions.isCalcBody | boolean | true |  |  |  |
| column-config.autoOptions.isCalcFooter | boolean | true |  |  |  |
| column-config.maxFixedSize | number | 4 |  |  | 冻结列允许设置的最大数量（如果是分组，则一个分组算一个） |
| column-config.maxWidth | number, string |  | px, % |  | 每一列的最大宽度 |
| column-config.drag | boolean | false |  |  |  |
| column-config.headerExportMethod | ({ column, options }) => string |  |  |  | 每一列的自定义表头单元格数据导出方法，返回自定义的标题 |
| column-config.exportMethod | ({ row, column }) => string |  |  |  | 每一列的自定义单元格数据导出方法，返回自定义的值 |
| column-config.footerExportMethod | ({ items, _columnIndex }) => string |  |  |  | 每一列的自定义表尾单元格数据导出方法，返回自定义的值 |
| current-column-config | any | 继承 setConfig.table.currentColumnConfig |  |  | 当前列配置信息 |
| current-column-config.trigger | string | default | default,header,cell,manual |  | 触发方式 |
| current-column-config.strict | boolean | true |  |  |  |
| current-column-config.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮列 |
| current-column-config.beforeSelectMethod | ({ selected, column }) => boolean |  |  |  |  |
| cell-config | any | 继承 setConfig.table.cellConfig |  |  |  |
| cell-config.padding | boolean | true |  |  |  |
| cell-config.padding.top | boolean |  |  |  |  |
| cell-config.padding.bottom | boolean |  |  |  |  |
| cell-config.padding.left | boolean |  |  |  |  |
| cell-config.padding.right | boolean |  |  |  |  |
| cell-config.height | number |  |  |  |  |
| cell-config.minHeight | number |  |  |  |  |
| cell-config.maxHeight | number |  |  |  |  |
| cell-config.verticalAlign | string | center | top, center |  |  |
| header-cell-config | any | 继承 setConfig.table.headerCellConfig |  |  |  |
| header-cell-config.padding | boolean | true |  |  |  |
| header-cell-config.padding.top | boolean |  |  |  |  |
| header-cell-config.padding.bottom | boolean |  |  |  |  |
| header-cell-config.padding.left | boolean |  |  |  |  |
| header-cell-config.padding.right | boolean |  |  |  |  |
| header-cell-config.height | number |  |  |  |  |
| footer-cell-config | any | 继承 setConfig.table.footerCellConfig |  |  |  |
| footer-cell-config.padding | boolean | true |  |  |  |
| footer-cell-config.padding.top | boolean |  |  |  |  |
| footer-cell-config.padding.bottom | boolean |  |  |  |  |
| footer-cell-config.padding.left | boolean |  |  |  |  |
| footer-cell-config.padding.right | boolean |  |  |  |  |
| footer-cell-config.height | number |  |  |  |  |
| row-config | any | 继承 setConfig.table.rowConfig |  |  | 行配置信息 |
| row-config.useKey | boolean | false |  |  | 是否需要为每一行的 VNode 设置 key 属性 |
| row-config.keyField | string | _X_ROW_KEY |  |  | 自定义行数据唯一主键的字段名（默认自动生成） |
| row-config.createKeyMethod | ({ row, keyField }) => string |  |  |  |  |
| row-config.isCurrent | boolean | false |  |  | 当鼠标点击行时，是否要高亮当前行 |
| row-config.currentMethod | ({ row }) => boolean |  |  |  | 已废弃，请使用 current-row-config.beforeSelectMethod |
| row-config.isHover | boolean | false |  |  | 当鼠标移到行时，是否要高亮当前行 |
| row-config.height | number |  |  |  | 只对 show-overflow 有效，每一行的高度 |
| row-config.drag | boolean | false |  |  |  |
| row-config.resizable | boolean | false |  |  |  |
| current-row-config | any | 继承 setConfig.table.currentRowConfig |  |  | 当前行配置信息 |
| current-row-config.trigger | string | default | default,row,manual |  | 触发方式 |
| current-row-config.strict | boolean | true |  |  |  |
| current-row-config.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮行 |
| current-row-config.beforeSelectMethod | ({ selected, row }) => boolean |  |  |  |  |
| aggregate-config | any | 继承 setConfig.table.aggregateConfig |  |  | 数据聚合配置项 |
| aggregate-config.groupFields | string[] |  |  |  |  |
| aggregate-config.placement | string | left | left,right,top,bottom |  |  |
| aggregate-config.padding | boolean | true |  |  |  |
| aggregate-config.accordion | boolean | false |  |  |  |
| aggregate-config.rowField | string | id |  |  |  |
| aggregate-config.mode | string | default | default,column,combined |  |  |
| aggregate-config.trigger | string | default | default,cell,row,manual |  |  |
| aggregate-config.indent | number |  |  |  |  |
| aggregate-config.expandAll | boolean | false |  |  |  |
| aggregate-config.expandGroupFields | string[] |  |  |  |  |
| aggregate-config.showIcon | boolean | true |  |  |  |
| aggregate-config.showAggFuncTitle | boolean | true |  |  |  |
| aggregate-config.initialAggFuncMethod | ({ column }) => string |  |  |  |  |
| aggregate-config.maxGroupSize | number | 4 |  |  |  |
| aggregate-config.includeGroupFields | string[] |  |  |  |  |
| aggregate-config.excludeGroupFields | string[] |  |  |  |  |
| aggregate-config.includeValuesFields | string[] |  |  |  |  |
| aggregate-config.excludeValuesFields | string[] |  |  |  |  |
| aggregate-config.showTotal | boolean | false |  |  |  |
| aggregate-config.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => number |  |  |  |  |
| aggregate-config.calcValuesMethod | ({ groupField, groupColumn, groupValue, aggValue, childCount, children }) => number |  |  |  |  |
| aggregate-config.formatValuesMethod | ({ aggValue, groupField, groupColumn, groupValue, aggValue, childCount, children }) => number \| string |  |  |  |  |
| aggregate-config.contentMethod | ({ groupField, groupColumn, groupValue, children }) => number \| string |  |  |  |  |
| resize-config | Object | 继承 setConfig.table.resizeConfig |  |  | 响应式布局配置项 |
| resize-config.refreshDelay | number | 250 |  |  | 只对 auto-resize 有效，刷新延时，当父容器发生变化时，至少多少毫秒刷新布局 |
| resizable-config | Object | 继承 setConfig.table.resizableConfig |  |  |  |
| resizable-config.dragMode | string | auto | auto,fixed |  | 拖拽模式，如果是列宽拖拽，则支持自适应和固定模式 |
| resizable-config.isAllRowDrag | boolean | false |  |  | 所有单元格默认允许拖拽调整行高 |
| resizable-config.isAllColumnDrag | boolean | false |  |  | 所有单元格默认允许拖拽调整列宽 |
| resizable-config.showDragTip | boolean | false |  |  | 显示列宽拖拽提示，拖拽过程中实时显示列宽 |
| resizable-config.isDblclickAutoWidth | boolean | false |  |  | 双击自适应列宽，启用后双击拖拽线，自动根据整列的内容自适应调整列宽 |
| resizable-config.isDblclickAutoHeight | boolean | false |  |  | 双击自适应行高，启用后双击拖拽线，自动根据整列的内容自适应调整行高 |
| resizable-config.isSyncAutoWidth | boolean | true |  |  | 当拖拽调整列宽时，是否自动同步更新所选区域的所有列宽 |
| resizable-config.isSyncAutoHeight | boolean | true |  |  | 当拖拽调整行高时，是否自动同步更新所选区域的所有行高 |
| resizable-config.minWidth | number \| string \| (({ $table, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  |  | 列宽拖动的最小宽度 |
| resizable-config.maxWidth | number \| string \| (({ $table, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  |  | 列宽拖动的最大宽度 |
| resizable-config.minHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  |  |  |
| resizable-config.maxHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  |  |  |
| seq-config | any | 继承 setConfig.table.seqConfig |  |  |  |
| seq-config.startIndex | number | 0 |  |  | 已废弃，请使用 seqMethod |
| seq-config.seqMethod | ({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, $columnIndex, $table }) => string\| number |  |  |  | 自定义序号的方法，返回处理后的值 |
| sort-config | any | 继承 setConfig.table.sortConfig |  |  |  |
| sort-config.ascTitle | string |  |  |  | 个性化列头升级按钮的 title 提示语 |
| sort-config.descTitle | string |  |  |  | 个性化列头倒序按钮的 title 提示语 |
| sort-config.defaultSort | any \| any[] |  |  |  | 默认排序（只会在初始化时被触发一次） |
| sort-config.defaultSort.field | string |  |  |  | 列字段名 |
| sort-config.defaultSort.order | string |  | asc（升序）,desc（降序）, null |  | 排序方式 |
| sort-config.orders | string[] | ['asc', 'desc', 'null'] | asc, desc, null |  | 自定义轮转顺序 |
| sort-config.sortMethod | ({ data, sortList, $table }) => any[] |  |  |  | 全局排序方法，当触发排序时会调用该函数，返回排序后的列表 |
| sort-config.multiple | boolean | false |  |  | 是否启用多列组合筛选 |
| sort-config.chronological | boolean | false |  |  | 只对 multiple 有效，是否按照先后触发顺序进行排序 |
| sort-config.remote | boolean | false |  |  | 所有列是否使用服务端排序，如果设置为 true 则不会对数据进行处理 |
| sort-config.allowClear | boolean | true |  |  | 只对 allowBtn 有效，是否启用当点击排序图标时，如果与当前一致，则取消排序 |
| sort-config.trigger | string | default | default（点击按钮触发）, cell（点击表头触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| sort-config.allowBtn | boolean | true |  |  | 是否允许点击排序图标进行操作 |
| sort-config.isDeep | boolean | true |  |  |  |
| sort-config.showIcon | boolean | true |  |  | 是否显示列头排序图标 |
| sort-config.iconVisibleMethod | ({ column }) => boolean |  |  |  | 排序按钮图标的显示方法，该方法的返回值用于决定该列是否显示排序按钮图标 |
| sort-config.iconLayout | string | vertical | vertical,horizontal |  | 图标布局方式，支持纵向和横向 |
| sort-config.iconAsc | string |  |  |  | 自定义升序的图标 |
| sort-config.iconDesc | string |  |  |  | 自定义降序的图标 |
| row-drag-config | any | 继承 setConfig.table.rowDragConfig |  |  | 行拖拽配置信息 |
| row-drag-config.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |
| row-drag-config.showDragTip | boolean | true |  |  | 显示拖拽提示，拖拽过程中显示信息 |
| row-drag-config.trigger | string | default | default,cell |  | 触发拖拽方式 |
| row-drag-config.isPeerDrag | boolean | false |  |  | 只对 tree-config 启用有效，是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |
| row-drag-config.isCrossDrag | boolean | false |  |  | 只对 tree-config 启用有效，是否允许同级/跨层行拖拽，用于树结构，启用后允许跨层级拖拽（除了上级拖到子级） |
| row-drag-config.isToChildDrag | boolean | false |  |  | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许拖拽成目标行的子级 |
| row-drag-config.isSelfToChildDrag | boolean | false |  |  | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许将自己拖拽到子级行中 |
| row-drag-config.isAutoLazyLoadToChild | boolean | false |  |  | 只对 tree-config 和 tree-config.lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级 |
| row-drag-config.isAutoExpandToChild | boolean | false |  |  | 需要 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |
| row-drag-config.isCrossTableDrag | boolean | false |  |  | 是否允许在不同表格之间进行拖拽 |
| row-drag-config.showGuidesStatus | boolean | true |  |  | 是否显示拖拽辅助状态显示 |
| row-drag-config.disabledMethod | ({ row }) => boolean |  |  |  | 是否禁用拖拽按钮 |
| row-drag-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否显示拖拽按钮 |
| row-drag-config.animation | boolean | true |  |  | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |
| row-drag-config.dragStartMethod | ({ row, column }) => boolean |  |  |  |  |
| row-drag-config.dragEndMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  |  |
| row-drag-config.dragToChildMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => boolean |  |  |  |  |
| column-drag-config | any | 继承 setConfig.table.columnDragConfig |  |  | 拖拽配置信息 |
| column-drag-config.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |
| column-drag-config.showDragTip | boolean | true |  |  | 显示拖拽提示，拖拽过程中显示信息 |
| column-drag-config.trigger | string | default | default,cell |  | 触发拖拽方式 |
| column-drag-config.isPeerDrag | boolean | false |  |  | 用于分组表头，是否允许同级列拖拽，启用后允许同层级列之间进行拖拽 |
| column-drag-config.isCrossDrag | boolean | false |  |  | 需要 isCrossDrag，用于分组表头，是否同级/跨层列拖拽，启用后允许跨拖拽列拖拽（除了上级拖到子级） |
| column-drag-config.isToChildDrag | boolean | false |  |  | 需要 isCrossDrag，是否允许拖拽成目标列的子级 |
| column-drag-config.isSelfToChildDrag | boolean | false |  |  | 用于分组表头，是否允许将自己拖拽到子孙列中 |
| column-drag-config.showGuidesStatus | boolean | true |  |  | 是否显示拖拽辅助状态显示 |
| column-drag-config.disabledMethod | ({ column }) => boolean |  |  |  | 是否禁用拖拽按钮 |
| column-drag-config.visibleMethod | ({ column }) => boolean |  |  |  | 是否显示拖拽按钮 |
| column-drag-config.animation | boolean | true |  |  | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |
| column-drag-config.dragStartMethod | ({ column }) => boolean |  |  |  |  |
| column-drag-config.dragEndMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  |  |
| column-drag-config.dragToChildMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => boolean |  |  |  |  |
| filter-config | any | 继承 setConfig.table.filterConfig |  |  |  |
| filter-config.isEvery | boolean | true |  |  | 是否精确筛选到每一行，默认情况下是父级被匹配到则所有子级也被匹配；如果传 true 则会对每一行进行筛选 |
| filter-config.remote | boolean |  |  |  | 所有列是否使用服务端筛选，如果设置为 true 则不会对数据进行处理 |
| filter-config.filterMethod | ({ options, values, cellValue, row, column }) => boolean |  |  |  | 全局筛选方法，当触发筛选时会调用该函数，返回是否有效 |
| filter-config.showIcon | boolean | true |  |  | 是否显示列头筛选图标 |
| filter-config.isDeep | boolean | true |  |  |  |
| filter-config.iconVisibleMethod | ({ column }) => boolean |  |  |  | 筛选按钮图标的显示方法，该方法的返回值用于决定该列是否显示筛选按钮图标 |
| filter-config.iconNone | string |  |  |  | 自定义无条件时显示的图标 |
| filter-config.iconMatch | string |  |  |  | 自定义带条件时显示的图标 |
| filter-config.confirmButtonText | string |  |  |  | 自定义确认按钮文本 |
| filter-config.resetButtonText | string |  |  |  | 自定义重置按钮文本 |
| filter-config.className | string |  |  |  |  |
| filter-config.destroyOnClose | boolean | true |  |  | 在筛选面板被关闭时是否销毁内容 |
| filter-config.maxHeight | number | 320 |  |  |  |
| filter-config.zIndex | number |  |  |  |  |
| filter-config.transfer | boolean | false |  |  |  |
| floating-filter-config | any | 继承 setConfig.table.floatingFilterConfig |  |  |  |
| floating-filter-config.enabled | boolean | false |  |  |  |
| floating-filter-config.floatingFilters | boolean | false |  |  |  |
| floating-filter-config.position | string | bottom | top,bottom |  |  |
| floating-filter-config.rowClassName | string |  |  |  |  |
| floating-filter-config.cellClassName | string |  |  |  |  |
| export-config | any | 继承 setConfig.table.exportConfig |  |  |  |
| export-config.enabled | boolean | false |  |  |  |
| export-config.filename | string \| (({ options, $table }) => string) |  |  |  | 文件名 |
| export-config.sheetName | string \| (({ options, $table }) => string) |  |  |  | 表名（只对支持的文档类型有效） |
| export-config.type | string | csv | csv, html, xml, txt |  | 文件类型 |
| export-config.types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |
| export-config.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| export-config.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |
| export-config.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| export-config.message | boolean | true |  |  | 是否显示内置的消息提示 |
| export-config.isHeader | boolean | true |  |  | 是否需要表头 |
| export-config.isTitle | boolean | true |  |  | 是否显示列标题 |
| export-config.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| export-config.isFooter | boolean | true |  |  | 是否需要表尾 |
| export-config.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| export-config.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| export-config.isTreeAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有树层级 |
| export-config.isRowGroupAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有分组层级 |
| export-config.download | boolean | true |  |  | 是否马上下载，如果设置为 false 则通过返回结果为内容的 Promise |
| export-config.data | any[] |  |  |  | 指定数据 |
| export-config.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| export-config.extraFields | string[] |  |  |  |  |
| export-config.includeFields | string[] |  |  |  | 用于指定哪些列 |
| export-config.excludeFields | string[] |  |  |  | 用于排除指定列 |
| export-config.checkMethod | ({ column }) => boolean |  |  |  | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| export-config.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| export-config.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| export-config.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| export-config.remote | boolean | false |  |  | 是否服务端导出 |
| export-config.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| export-config.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| export-config.sheetMethod | ({ options, workbook, worksheet }) => void |  |  |  | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |
| export-config.exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |
| export-config.beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |
| export-config.afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |
| export-config.modelOptions |  |  |  |  |  |
| export-config.modelOptions.title | string | 消息提示 |  |  |  |
| export-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| export-config.modelOptions.showFooter | boolean | false |  |  |  |
| export-config.modelOptions.mask | boolean | true |  |  |  |
| export-config.modelOptions.resize | boolean | false |  |  |  |
| export-config.modelOptions.width | number \| string |  |  |  |  |
| export-config.modelOptions.height | number \| string |  |  |  |  |
| export-config.modelOptions.position | any |  | center,top-left,top-right |  |  |
| export-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| export-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| export-config.modelOptions.fullscreen | boolean | false |  |  |  |
| export-config.modelOptions.remember | boolean | false |  |  |  |
| export-config.settingOptions |  |  |  |  |  |
| export-config.settingOptions.showFileName | boolean |  |  |  |  |
| export-config.settingOptions.showSheet | boolean |  |  |  |  |
| export-config.settingOptions.showType | boolean |  |  |  |  |
| export-config.settingOptions.showMode | boolean |  |  |  |  |
| export-config.settingOptions.showColumn | boolean |  |  |  |  |
| export-config.settingOptions.showWidthMode | boolean |  |  |  |  |
| export-config.settingOptions.showParameter | boolean |  |  |  |  |
| export-config.params | any |  |  |  |  |
| export-config.slots |  |  |  |  |  |
| export-config.slots.top |  | { options, params } |  |  |  |
| export-config.slots.bottom |  | { options, params } |  |  |  |
| export-config.slots.footer |  | { options, params } |  |  |  |
| export-config.slots.parameter |  | { options, params } |  |  |  |
| export-config.slots.default |  | { options, params } |  |  |  |
| import-config | any | 继承 setConfig.table.importConfig |  |  |  |
| import-config.enabled | boolean | false |  |  |  |
| import-config.mode | string | insertTop | covering, insertBottom, insertTop |  | 导入数据的方式 |
| import-config.message | boolean | true |  |  | 是否显示内置的消息提示 |
| import-config.types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |
| import-config.encoding | string | utf-8 |  |  | 导入的文件的编码类型 |
| import-config.remote | boolean | false |  |  | 是否服务端导入 |
| import-config.importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |
| import-config.beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |
| import-config.afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |
| import-config.modelOptions |  |  |  |  |  |
| import-config.modelOptions.title | string | 消息提示 |  |  |  |
| import-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| import-config.modelOptions.showFooter | boolean | false |  |  |  |
| import-config.modelOptions.mask | boolean | true |  |  |  |
| import-config.modelOptions.resize | boolean | false |  |  |  |
| import-config.modelOptions.width | number \| string |  |  |  |  |
| import-config.modelOptions.height | number \| string |  |  |  |  |
| import-config.modelOptions.position | any |  | center,top-left,top-right |  |  |
| import-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| import-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| import-config.modelOptions.fullscreen | boolean | false |  |  |  |
| import-config.modelOptions.remember | boolean | false |  |  |  |
| import-config.settingOptions |  |  |  |  |  |
| import-config.settingOptions.showMode | boolean |  |  |  |  |
| import-config.params | any |  |  |  |  |
| import-config.slots |  |  |  |  |  |
| import-config.slots.top |  | { options, params } |  |  |  |
| import-config.slots.bottom |  | { options, params } |  |  |  |
| import-config.slots.footer |  | { options, params } |  |  |  |
| import-config.slots.default |  | { options, params } |  |  |  |
| print-config | any | 继承 setConfig.table.printConfig |  |  |  |
| print-config.enabled | boolean | false |  |  |  |
| print-config.sheetName | string \| (({ options, $table }) => string) |  |  |  | 表名（只对支持的文档类型有效） |
| print-config.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| print-config.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |
| print-config.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| print-config.isHeader | boolean | true |  |  | 是否需要表头 |
| print-config.isTitle | boolean | true |  |  | 是否显示列标题 |
| print-config.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| print-config.isFooter | boolean | true |  |  | 是否需要表尾 |
| print-config.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| print-config.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| print-config.isTreeAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有树层级 |
| print-config.isRowGroupAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有分组层级 |
| print-config.data | any[] |  |  |  | 指定数据 |
| print-config.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| print-config.extraFields | string[] |  |  |  |  |
| print-config.includeFields | string[] |  |  |  | 用于指定哪些列 |
| print-config.excludeFields | string[] |  |  |  | 用于排除指定列 |
| print-config.checkMethod | ({ column }) => boolean |  |  |  | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| print-config.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| print-config.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| print-config.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| print-config.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| print-config.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| print-config.modelOptions |  |  |  |  |  |
| print-config.modelOptions.title | string | 消息提示 |  |  |  |
| print-config.modelOptions.className | string |  |  |  | 给窗口附加 className |
| print-config.modelOptions.showFooter | boolean | false |  |  |  |
| print-config.modelOptions.mask | boolean | true |  |  |  |
| print-config.modelOptions.resize | boolean | false |  |  |  |
| print-config.modelOptions.width | number \| string |  |  |  |  |
| print-config.modelOptions.height | number \| string |  |  |  |  |
| print-config.modelOptions.position | any |  | center,top-left,top-right |  |  |
| print-config.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |
| print-config.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |
| print-config.modelOptions.fullscreen | boolean | false |  |  |  |
| print-config.modelOptions.remember | boolean | false |  |  |  |
| print-config.settingOptions |  |  |  |  |  |
| print-config.settingOptions.showFileName | boolean |  |  |  |  |
| print-config.settingOptions.showSheet | boolean |  |  |  |  |
| print-config.settingOptions.showType | boolean |  |  |  |  |
| print-config.settingOptions.showMode | boolean |  |  |  |  |
| print-config.settingOptions.showColumn | boolean |  |  |  |  |
| print-config.settingOptions.showWidthMode | boolean |  |  |  |  |
| print-config.settingOptions.showParameter | boolean |  |  |  |  |
| print-config.params | any |  |  |  |  |
| print-config.slots |  |  |  |  |  |
| print-config.slots.top |  | { options, params } |  |  |  |
| print-config.slots.bottom |  | { options, params } |  |  |  |
| print-config.slots.footer |  | { options, params } |  |  |  |
| print-config.slots.parameter |  | { options, params } |  |  |  |
| print-config.slots.default |  | { options, params } |  |  |  |
| print-config.widthMode | string | default | default,auto,scale |  |  |
| print-config.content | string |  |  |  | 自定义打印的内容 |
| print-config.beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| print-config.printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| print-config.afterPrintMethod | ({ content, options }) => string |  |  |  | 该函数会在打印之后触发 |
| radio-config | any | 继承 setConfig.table.radioConfig |  |  |  |
| radio-config.strict | boolean | true |  |  | 严格模式，选中后不能取消 |
| radio-config.reserve | boolean | false |  |  | 是否保留勾选状态，例如：数据被刷新或者分页之后还保留之前选中的状态（需要有 row-config.keyField） |
| radio-config.labelField | string |  |  |  | 单选框显示的字段名，可以直接显示在单选框中 |
| radio-config.checkRowKey | string |  |  |  | 默认选中指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| radio-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 radio 是否显示 |
| radio-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许选中的方法，该方法，的返回值用来决定这一行的 radio 是否可以选中 |
| radio-config.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| radio-config.highlight | boolean | false |  |  | 高亮选中行 |
| checkbox-config | any | 继承 setConfig.table.checkboxConfig |  |  |  |
| checkbox-config.headerTitle | string |  |  |  | 个性化列头复选框的 title 提示语 |
| checkbox-config.labelField | string |  |  |  | 复选框显示的字段名，可以直接显示在复选框中 |
| checkbox-config.checkField | string |  |  |  | 绑定选中属性（行数据中必须存在该字段，否则无效） |
| checkbox-config.indeterminateField | string |  |  |  | 绑定半选属性（行数据中必须存在该字段，否则无效） |
| checkbox-config.showHeader | boolean | true |  |  | 是否显示全选按钮（如果 checkStrictly=true 则默认为 false） |
| checkbox-config.checkAll | boolean | false |  |  | 默认勾选所有（只会在初始化时被触发一次） |
| checkbox-config.checkRowKeys | string[] |  |  |  | 默认勾选指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| checkbox-config.checkStrictly | boolean | false |  |  | 是否严格的遵循父子不互相关联的做法 |
| checkbox-config.strict | boolean | true |  |  | 严格模式，当数据为空或全部禁用时，列头的复选框为禁用状态 |
| checkbox-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否显示 |
| checkbox-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否可以勾选 |
| checkbox-config.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| checkbox-config.highlight | boolean | false |  |  | 高亮勾选行 |
| checkbox-config.reserve | boolean | false |  |  | 是否保留勾选状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前选中的状态（需要有 row-config.keyField） |
| checkbox-config.range | boolean | false |  |  | 开启复选框范围选择功能（启用后通过鼠标在复选框的列内滑动选中或取消指定行） |
| checkbox-config.isShiftKey | boolean | false |  |  | 开启复选框指定行选择功能（启用后通过鼠标点击和 shift 键选取指定范围的行） |
| tooltip-config | any | 继承 setConfig.table.tooltipConfig |  |  |  |
| tooltip-config.mode | string | tooltip | ellipsis,title,tooltip |  |  |
| tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| tooltip-config.width | number |  |  |  |  |
| tooltip-config.height | number |  |  |  |  |
| tooltip-config.minWidth | number |  |  |  |  |
| tooltip-config.minHeight | number |  |  |  |  |
| tooltip-config.maxWidth | number | 600 |  |  |  |
| tooltip-config.maxHeight | number | 800 |  |  |  |
| tooltip-config.placement | number |  |  |  |  |
| tooltip-config.defaultPlacement | number |  |  |  |  |
| tooltip-config.popupClassName | number |  |  |  |  |
| tooltip-config.contentMethod | ({ row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| header-tooltip-config | any | 继承 setConfig.table.headerTooltipConfig |  |  |  |
| header-tooltip-config.mode | string | tooltip | ellipsis,title,tooltip |  |  |
| header-tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| header-tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| header-tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| header-tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| header-tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| header-tooltip-config.width | number |  |  |  |  |
| header-tooltip-config.height | number |  |  |  |  |
| header-tooltip-config.minWidth | number |  |  |  |  |
| header-tooltip-config.minHeight | number |  |  |  |  |
| header-tooltip-config.maxWidth | number | 600 |  |  |  |
| header-tooltip-config.maxHeight | number | 800 |  |  |  |
| header-tooltip-config.contentMethod | ({ $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| footer-tooltip-config | any | 继承 setConfig.table.footerTooltipConfig |  |  |  |
| footer-tooltip-config.mode | string | tooltip | ellipsis,title,tooltip |  |  |
| footer-tooltip-config.showAll | boolean | false |  |  | 所有单元格开启工具提示 |
| footer-tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| footer-tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| footer-tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| footer-tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| footer-tooltip-config.width | number |  |  |  |  |
| footer-tooltip-config.height | number |  |  |  |  |
| footer-tooltip-config.minWidth | number |  |  |  |  |
| footer-tooltip-config.minHeight | number |  |  |  |  |
| footer-tooltip-config.maxWidth | number | 600 |  |  |  |
| footer-tooltip-config.maxHeight | number | 800 |  |  |  |
| footer-tooltip-config.contentMethod | ({ items, row, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |
| expand-config | any | 继承 setConfig.table.expandConfig |  |  |  |
| expand-config.labelField | string |  |  |  | 展开列显示的字段名，可以直接显示在单元格中 |
| expand-config.expandAll | boolean | false |  |  | 默认展开所有行（只会在初始化时被触发一次） |
| expand-config.expandRowKeys | string[] |  |  |  | 默认展开指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |
| expand-config.accordion | boolean | false |  |  | 每次只能展开一行 |
| expand-config.height | number |  |  |  | 展开内容的高度，默认自适应高度 |
| expand-config.padding | boolean | false |  |  | 展开内容的内间距 |
| expand-config.indent | number |  |  |  |  |
| expand-config.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| expand-config.lazy | boolean | false |  |  | 是否使用懒加载 |
| expand-config.loadMethod | ({ row, rowIndex?, $rowIndex? }) => Promise<any[]> |  |  |  | 该方法用于异步加载展开后的内容 |
| expand-config.toggleMethod | ({ expanded, column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |
| expand-config.visibleMethod | ({ column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示展开按钮 |
| expand-config.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |
| expand-config.showIcon | boolean | true |  |  | 是否显示图标按钮 |
| expand-config.iconOpen | string |  |  |  | 自定义展开后显示的图标 |
| expand-config.iconClose | string |  |  |  | 自定义收起后显示的图标 |
| expand-config.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |
| tree-config | any | 继承 setConfig.table.treeConfig |  |  |  |
| tree-config.transform | string | false |  |  | 自动将列表转为树结构（支持虚拟滚动） |
| tree-config.rowField | string | id |  |  | 用于 tree-config.transform，树节点的字段名 |
| tree-config.parentField | string | parentId |  |  | 用于 tree-config.transform，树父节点的字段名 |
| tree-config.childrenField | string | children |  |  | 树子节点的字段名 |
| tree-config.children | string | children |  |  | 已废弃，请使用 childrenField |
| tree-config.padding | boolean | true |  |  |  |
| tree-config.seqMode | string | default | default,increasing,fixed |  |  |
| tree-config.indent | number |  |  |  | 树节点的缩进 |
| tree-config.showLine | boolean | false |  |  | 树节点的连接线 |
| tree-config.line | boolean | false |  |  | 已废弃，请使用 showLine |
| tree-config.showRootLine | boolean | true |  |  | 只对 showLine 有效，显示树的根节点连接线 |
| tree-config.lineType | string | solid | solid,dashed,dotted |  |  |
| tree-config.lineColor | string |  |  |  |  |
| tree-config.lineWidth | number | 1 |  |  |  |
| tree-config.expandAll | boolean | false |  |  | 默认展开所有子孙树节点（只会在初始化时被触发一次） |
| tree-config.expandRowKeys | string[] |  |  |  | 默认展开指定树节点（只会在初始化时被触发一次，需要有 row-config.keyField） |
| tree-config.accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |
| tree-config.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |
| tree-config.lazy | boolean | false |  |  | 是否使用懒加载（启用后只有指定 hasChild 字段的节点才允许被点击） |
| tree-config.hasChildField | string | hasChild |  |  | 只对 lazy 启用后有效，标识是否存在子节点，从而控制是否允许被点击 |
| tree-config.hasChild | string | hasChild |  |  | 已废弃，请使用 hasChildField |
| tree-config.loadMethod | ({ row }) => Promise<any[]> |  |  |  | 该方法用于异步加载子节点 |
| tree-config.visibleMethod | ({ row }) => boolean |  |  |  | 该方法的返回值用来决定该树节点图标是否显示 |
| tree-config.toggleMethod | ({ expanded, row, column, columnIndex }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |
| tree-config.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |
| tree-config.showIcon | boolean | true |  |  | 是否显示图标按钮 |
| tree-config.iconOpen | string |  |  |  | 自定义展开后显示的图标 |
| tree-config.iconClose | string |  |  |  | 自定义收起后显示的图标 |
| tree-config.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |
| menu-config | any | 继承 setConfig.table.menuConfig |  |  |  |
| menu-config.enabled | boolean | true |  |  | 是否启用 |
| menu-config.header | any |  |  |  | 表头的右键菜单 |
| menu-config.header.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.header.options | any[][] |  |  |  | 菜单配置 |
| menu-config.header.options[].code | string |  |  |  | 菜单键值 |
| menu-config.header.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.header.options[].permissionCode | string |  |  |  |  |
| menu-config.header.options[].prefixConfig | string |  |  |  | 前缀配置项 |
| menu-config.header.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].prefixConfig.content | string |  |  |  |  |
| menu-config.header.options[].prefixConfig.className | string |  |  |  |  |
| menu-config.header.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].suffixConfig | string |  |  |  | 后缀配置项 |
| menu-config.header.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].suffixConfig.content | string |  |  |  |  |
| menu-config.header.options[].suffixConfig.className | string |  |  |  |  |
| menu-config.header.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.header.options[].loading | boolean | false |  |  | 加载中 |
| menu-config.header.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.header.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.header.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.header.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.header.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.header.options[].children[].permissionCode | string |  |  |  |  |
| menu-config.header.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |
| menu-config.header.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].prefixConfig.content | string |  |  |  |  |
| menu-config.header.options[].children[].prefixConfig.className | string |  |  |  |  |
| menu-config.header.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |
| menu-config.header.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].suffixConfig.content | string |  |  |  |  |
| menu-config.header.options[].children[].suffixConfig.className | string |  |  |  |  |
| menu-config.header.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.header.options[].children[].loading | boolean | false |  |  | 加载中 |
| menu-config.header.options[].children[].visible | boolean | true |  |  | 是否可视 |
| menu-config.header.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.body | any |  |  |  | 内容的右键菜单 |
| menu-config.body.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.body.options | any[][] |  |  |  | 菜单配置 |
| menu-config.body.options[].code | string |  |  |  | 菜单键值 |
| menu-config.body.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.body.options[].permissionCode | string |  |  |  |  |
| menu-config.body.options[].prefixConfig | string |  |  |  | 前缀配置项 |
| menu-config.body.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].prefixConfig.content | string |  |  |  |  |
| menu-config.body.options[].prefixConfig.className | string |  |  |  |  |
| menu-config.body.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].suffixConfig | string |  |  |  | 后缀配置项 |
| menu-config.body.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].suffixConfig.content | string |  |  |  |  |
| menu-config.body.options[].suffixConfig.className | string |  |  |  |  |
| menu-config.body.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.body.options[].loading | boolean | false |  |  | 加载中 |
| menu-config.body.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.body.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.body.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.body.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.body.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.body.options[].children[].permissionCode | string |  |  |  |  |
| menu-config.body.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |
| menu-config.body.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].prefixConfig.content | string |  |  |  |  |
| menu-config.body.options[].children[].prefixConfig.className | string |  |  |  |  |
| menu-config.body.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |
| menu-config.body.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].suffixConfig.content | string |  |  |  |  |
| menu-config.body.options[].children[].suffixConfig.className | string |  |  |  |  |
| menu-config.body.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.body.options[].children[].loading | boolean | false |  |  | 加载中 |
| menu-config.body.options[].children[].visible | boolean | true |  |  | 是否可视 |
| menu-config.body.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.footer | any |  |  |  | 表尾的右键菜单 |
| menu-config.footer.disabled | boolean | false |  |  | 是否禁用右键 |
| menu-config.footer.options | any[][] |  |  |  | 菜单配置 |
| menu-config.footer.options[].code | string |  |  |  | 菜单键值 |
| menu-config.footer.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |
| menu-config.footer.options[].permissionCode | string |  |  |  |  |
| menu-config.footer.options[].prefixConfig | string |  |  |  | 前缀配置项 |
| menu-config.footer.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].prefixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].prefixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].suffixConfig | string |  |  |  | 后缀配置项 |
| menu-config.footer.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].suffixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].suffixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].className | string |  |  |  | 菜单项的 className |
| menu-config.footer.options[].loading | boolean | false |  |  | 加载中 |
| menu-config.footer.options[].visible | boolean | true |  |  | 是否可视 |
| menu-config.footer.options[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.footer.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |
| menu-config.footer.options[].children[].code | string |  |  |  | 菜单键值 |
| menu-config.footer.options[].children[].name | string |  |  |  | 菜单名称 |
| menu-config.footer.options[].children[].permissionCode | string |  |  |  |  |
| menu-config.footer.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |
| menu-config.footer.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].prefixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].children[].prefixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |
| menu-config.footer.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].suffixConfig.content | string |  |  |  |  |
| menu-config.footer.options[].children[].suffixConfig.className | string |  |  |  |  |
| menu-config.footer.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |
| menu-config.footer.options[].children[].loading | boolean | false |  |  | 加载中 |
| menu-config.footer.options[].children[].visible | boolean | true |  |  | 是否可视 |
| menu-config.footer.options[].children[].disabled | boolean | false |  |  | 是否禁用 |
| menu-config.trigger | string | default | default（默认右键表格触发）, cell（右键单元格触发） |  | 触发方式 |
| menu-config.visibleMethod | ({ type, options, columns, row?, rowIndex?, column?, columnIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |
| menu-config.className | string |  |  |  | 菜单面板的 className |
| menu-config.zIndex | number |  |  |  |  |
| menu-config.transfer | boolean | false |  |  |  |
| menu-config.destroyOnClose | boolean | true |  |  |  |
| clip-config | any | 继承 setConfig.table.clipConfig |  |  |  |
| clip-config.isCopy | boolean | true |  |  | 是否启用复制功能 |
| clip-config.isCut | boolean | true |  |  | 是否启用剪贴功能 |
| clip-config.isPaste | boolean | true |  |  | 是否启用粘贴功能 |
| clip-config.isCopyHeader | boolean | false |  |  |  |
| clip-config.isColgroup | boolean | false |  |  |  |
| clip-config.isDeepPaste | boolean | false |  |  | 只对 tree-config 启用有效，是否深层粘贴，用于树结构，启用后粘贴时会覆盖到子级数据进行粘贴 |
| clip-config.isAcrossRow | boolean | false |  |  | 只对 area-config.multiple 有效，对相同列数的跨行选取多区域进行复制 |
| clip-config.isAcrossColumn | boolean | false |  |  | 只对 area-config.multiple 有效，对相同行数的跨列选取多区域进行复制 |
| clip-config.isFillPaste | boolean | false |  |  | 是否填充粘贴，如果启用了，当被选取的粘贴单元格与粘贴单元格的行与列数量不匹配时，会将内容强制粘贴所选的单元格 |
| clip-config.isRowIncrement | boolean | false |  |  | 是否启用行自增，当粘贴的行数超出表格时自动插入新行 |
| clip-config.isColumnIncrement | boolean | false |  |  | 是否启用列自增，当粘贴的列数超出表格时自动插入新列（需要注意自增的列自字段是否定义，否则将无法响应） |
| clip-config.includeFields | string[] |  |  |  | 用于指定哪些列允许被复制粘贴 |
| clip-config.excludeFields | string[] |  |  |  | 用于排除指定列允许不允许被复制粘贴 |
| clip-config.copyToLabel | boolean | false |  |  |  |
| clip-config.isCopyToContent | boolean | false |  |  |  |
| clip-config.isTrimCopyContent | boolean | false |  |  |  |
| clip-config.trailingNewline | boolean | true |  |  |  |
| clip-config.copyHeaderMethod | ({ isCut, column, cellTitle }) => string |  |  |  | 重写表头单元格复制取值的方法，将表头单元格复制到剪贴板 |
| clip-config.copyMethod | ({ isCut, row, column, cellValue }) => string |  |  |  | 重写单元格复制取值的方法，将单元格复制到剪贴板 |
| clip-config.beforeCopyMethod | ({ isCut, activeArea, targetAreas }) => boolean |  |  |  | 自定义单元格复制取值之前的方法，可以通过返回 false 阻止复制行为 |
| clip-config.afterCopyMethod | ({ isCut, targetAreas }) => void |  |  |  | 自定义单元格复制到剪贴板之后的方法 |
| clip-config.cutMethod | ({ row, column, cellValue, clipData }) => void |  |  |  | 重写单元格剪贴值清除的方法，将剪贴单元格的值清除 |
| clip-config.beforeCutMethod | ({ cutAreas, activeArea, currentAreas, clipData }) => boolean |  |  |  | 自定义单元格剪贴值清除之前的方法，可以通过返回 false 阻止清除行为 |
| clip-config.afterCutMethod | ({ cutAreas, currentAreas }) => void |  |  |  | 自定义单元格剪贴值清除之后的方法 |
| clip-config.pasteMethod | ({ isCut, row, column, cellValue, clipData }) => void |  |  |  | 重写单元格粘贴赋值的方法，从剪贴板赋值到单元格 |
| clip-config.beforePasteMethod | ({ isCut, activeArea, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, clipData }) => boolean |  |  |  | 自定义单元格粘贴赋值之前的方法，可以通过返回 false 阻止复制行为 |
| clip-config.afterPasteMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows, insertColumns }) => void |  |  |  | 自定义单元格粘贴赋值之后的方法 |
| clip-config.createRowsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows }) => any[] |  |  |  | 只对 isRowIncrement 有效，自定义创建自增行数据的方法 |
| clip-config.createColumnsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertColumns }) => any[] |  |  |  | 只对 isColumnIncrement 有效，自定义创建自增列配置的方法 |
| fnr-config | any | 继承 setConfig.table.fnrConfig |  |  |  |
| fnr-config.isFind | boolean | true |  |  | 是否启用查找功能 |
| fnr-config.findMethod | ({ cellValue, row, column, isWhole, isRE, isSensitive, findValue, findRE }) => boolean |  |  |  | 自定义单元格查找方法 |
| fnr-config.beforeFindMethod | ({ isAll, findValue }) => boolean |  |  |  | 自定义单元格查找之前的方法，可以通过返回 false 阻止查找行为 |
| fnr-config.afterFindMethod | ({ isAll, findValue, result }) => void |  |  |  | 自定义单元格查找之后的方法 |
| fnr-config.isReplace | boolean | true |  |  | 是否启用替换功能 |
| fnr-config.replaceMethod | ({ row, column, replaceValue }) => void |  |  |  | 自定义单元格替换方法 |
| fnr-config.beforeReplaceMethod | ({ isAll, findValue, replaceValue }) => boolean |  |  |  | 自定义单元格替换之前的方法，可以通过返回 false 阻止替换行为 |
| fnr-config.afterReplaceMethod | ({ isAll, findValue, replaceValue, result }) => void |  |  |  | 自定义单元格替换之后的方法 |
| fnr-config.matchOptions |  |  |  |  |  |
| fnr-config.matchOptions.isRE | boolean | true |  |  |  |
| fnr-config.matchOptions.isWhole | boolean | true |  |  |  |
| fnr-config.matchOptions.isSensitive | boolean | true |  |  |  |
| fnr-config.listOptions |  |  |  |  |  |
| fnr-config.listOptions.formatCellValue | ({ cellValue, item }) => string | true |  |  |  |
| fnr-config.modalOptions |  |  |  |  |  |
| fnr-config.modalOptions.title | string |  |  |  | 窗口的标题 |
| fnr-config.modalOptions.width | number \| string | 540 |  |  | 窗口的宽度 |
| fnr-config.modalOptions.minWidth | number \| string | 540 |  |  | 窗口的最小宽度 |
| fnr-config.modalOptions.height | number \| string | 400 |  |  | 窗口的高度 |
| fnr-config.modalOptions.minHeight | number \| string | 400 |  |  | 窗口的最小高度 |
| fnr-config.modalOptions.className | string |  |  |  | 设置弹窗的 class |
| fnr-config.modalOptions.showZoom | boolean | true |  |  | 是否显示窗口最大化和最小化按钮 |
| fnr-config.modalOptions.showMaximize | boolean | true |  |  | 是否显示窗口最大化按钮 |
| fnr-config.modalOptions.showMinimize | boolean | true |  |  | 是否显示窗口最小化按钮 |
| fnr-config.modalOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| fnr-config.modalOptions.lockView | boolean | true |  |  | 是否锁定视图 |
| fnr-config.modalOptions.resize | boolean | true |  |  | 是否允许手动调整窗口大小 |
| fnr-config.modalOptions.maskClosable | boolean | false |  |  |  |
| fnr-config.modalOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭窗口 |
| mouse-config | any | 继承 setConfig.table.mouseConfig |  |  |  |
| mouse-config.enabled | boolean | false |  |  |  |
| mouse-config.selected | boolean | false |  |  | 开启单元格选中功能（只对 edit-config.mode=cell 有效） |
| mouse-config.area | boolean | false |  |  | 如果功能被支持，则开启鼠标左键单元格区域选取功能，非连续的区域，同时按住 鼠标左键 + Ctrl 键，用鼠标逐一选取 |
| mouse-config.extension | boolean | true |  |  | 只对 area 启用后有效，是否开启区域扩展选取功能，开启后可以通过鼠标左键按住区域内右下角扩展按钮，将区域横向或纵向扩大（支持扩大区域并复制值） |
| area-config | any | 继承 setConfig.table.areaConfig |  |  |  |
| area-config.enabled | boolean | false |  |  |  |
| area-config.showColumnStatus | boolean | false |  |  | 只对 mouse-config.area 启用后有效，显示选取单元格所对应列的状态 |
| area-config.showRowStatus | boolean | false |  |  | 只对 mouse-config.area 启用后有效，显示选取单元格所对应行的状态 |
| area-config.multiple | boolean | false |  |  | 只对 mouse-config.area 启用后有效，启用多区域选取功能 |
| area-config.overlapMode | string | subtract | subtract,stack |  |  |
| area-config.includeFields | string[] |  |  |  | 用于指定哪些列允许被选取 |
| area-config.excludeFields | string[] |  |  |  | 用于排除指定列允许不允许被选取 |
| area-config.selectedMethod | ({ row, column}) => boolean |  |  |  | 用于自定义指定单元格是否被选取 |
| area-config.selectCellByHeader | boolean | true |  |  | 只对 mouse-config.area 启用后有效，点击列头是否选取当前列的所有单元格 |
| area-config.selectCellToRow | boolean | false |  |  | 选择单元格自动选中行 |
| area-config.isFillByCopy | boolean | false |  |  |  |
| area-config.extendByCopy | boolean | false |  |  |  |
| area-config.extendByCalc | boolean | false |  |  |  |
| area-config.extendByDblclickCopy | boolean | false |  |  |  |
| area-config.extendByDblclickCalc | boolean | false |  |  |  |
| area-config.extendCalcMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => any[][] |  |  |  | 只对 extendByCalc 启用后有效，重写单元格扩展区域计算值的方法 |
| area-config.extendSetMethod | ({ cellValue, row, column, rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => void |  |  |  | 只对 extendByCopy 或 extendByCalc 启用后有效，重写单元格扩展区域赋值的方法 |
| area-config.extendDirection | object |  |  |  |  |
| area-config.extendDirection.top | boolean | true |  |  |  |
| area-config.extendDirection.bottom | boolean | true |  |  |  |
| area-config.extendDirection.left | boolean | true |  |  |  |
| area-config.extendDirection.right | boolean | true |  |  |  |
| area-config.autoClear | boolean | true |  |  | 当点击表格之外，是否自动清除单元格的选取状态 |
| area-config.beforeExtendMethod | ({ rows, cols }) => boolean |  |  |  | 只对 mouse-config.extension 启用后有效，扩展区域之前的方法，可以通过返回 false 阻止扩展行为 |
| area-config.afterExtendMethod | ({ rows, cols, targetRows, targetCols }) => boolean |  |  |  | 只对 mouse-config.extension 启用后有效，扩展区域之后的方法 |
| area-config.beforeExtendSetMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => boolean |  |  |  | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之前的方法，可以通过返回 false 阻止扩展区域赋值行为 |
| area-config.afterExtendSetMethod | (params: { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction }) => void |  |  |  | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之后的方法 |
| area-config.showActionMsg | boolean | true |  |  |  |
| area-config.customModalMsg | (params: { type, message, status }) => void |  |  |  |  |
| keyboard-config | any | 继承 setConfig.table.keyboardConfig |  |  |  |
| keyboard-config.enabled | boolean | false |  |  |  |
| keyboard-config.isAll | boolean | true |  |  | 开启方向键功能 |
| keyboard-config.isArrow | boolean | false |  |  | 开启方向键功能 |
| keyboard-config.isEsc | boolean | true |  |  | 开启Esc键关闭编辑功能 |
| keyboard-config.isDel | boolean | false |  |  | 开启删除键功能，用于 edit-config 编辑模式 |
| keyboard-config.isBack | boolean | false |  |  | 开启回退键功能，用于 edit-config 编辑模式或者树形结构回退到上一级节点 |
| keyboard-config.isEnter | boolean | false |  |  | 开启回车键功能 |
| keyboard-config.isTab | boolean | false |  |  | 开启 Tab 键功能 |
| keyboard-config.isShift | boolean | false |  |  | 如果功能被支持，用于 mouse-config.area，开启同时按住方向键以活动区域为起始，向指定方向扩展单元格区域 |
| keyboard-config.isEdit | boolean | false |  |  | 开启任意键进入编辑（功能键除外），用于 edit-config.mode 和 column.editRender 编辑模式 |
| keyboard-config.isMerge | boolean | false |  |  | 如果功能被支持，用于 mouse-config.area，开启合并和取消合并功能 |
| keyboard-config.isClip | boolean | false |  |  | 如果功能被支持，用于 mouse-config.area，开启复制、剪贴、粘贴功能 |
| keyboard-config.isFNR | boolean | false |  |  | 如果功能被支持，用于 mouse-config.area，开启查找和替换功能 |
| keyboard-config.isChecked | boolean | false |  |  | 如果功能被支持，用于 column.type=checkbox\|radio，开启空格键切换复选框或单选框状态功能 |
| keyboard-config.arrowCursorLock | boolean | false |  |  | 用于 mouse-config.area 与 edit-config.mode=cell，方向键光标锁，开启后处于非聚焦式编辑状态，将支持在编辑状态中通过方向键切换单元格。（切换为聚焦编辑状态，可以按 F2 键或者鼠标左键点击输入框，就可以用方向键左右移动输入框的光标） |
| keyboard-config.enterToTab | boolean | false |  |  | 是否将回车键行为改成 Tab 键行为 |
| keyboard-config.editMode | string | coverage | coverage, insert |  | 只有 isEdit 有效，编辑模式，支持覆盖式和末端插入式编辑 |
| keyboard-config.isLastEnterAppendRow | boolean | false |  |  | 当活动单元格在最后一行时，按回车键自动在尾部追加一行 |
| keyboard-config.beforeEnterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  |  | 只对 isEnter=true 有效，用于回车键执行之前的方法，返回 false 可以阻止默认行为 |
| keyboard-config.enterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  |  | 只对 isEnter=true 有效，用于重写回车键的方法 |
| keyboard-config.isLastTabAppendRow | boolean | false |  |  | 当在最后一行按下Tab键时，自动插入新行 |
| keyboard-config.beforeTabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  |  | 只对 isTab=true 有效，用于Tab键执行之前的方法，返回 false 可以阻止默认行为 |
| keyboard-config.tabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  |  | 只对 isTab=true 有效，用于重写Tab键的方法 |
| keyboard-config.delMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于删除键清空单元格内容方法 |
| keyboard-config.backMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于重写回退键清空单元格内容并激活为编辑状态方法 |
| keyboard-config.editMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isEdit=true 有效，用于重写编辑单元格方法 |
| keyboard-config.isUndoRedo | boolean | false |  |  | 是否开启撤销/重做功能 |
| edit-config | any | 继承 setConfig.table.editConfig |  |  |  |
| edit-config.trigger | string | click | manual（手动触发方式，只能用于 mode=row）,click（点击触发编辑）,dblclick（双击触发编辑） |  | 触发方式 |
| edit-config.enabled | boolean | true |  |  | 是否启用 |
| edit-config.mode | string | cell | cell（单元格编辑模式）,row（行编辑模式） |  | 编辑模式 |
| edit-config.showIcon | boolean | true |  |  | 是否显示列头编辑图标 |
| edit-config.showStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增与修改状态 |
| edit-config.showUpdateStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格修改状态 |
| edit-config.showInsertStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增状态 |
| edit-config.showAsterisk | boolean | true |  |  | 是否显示必填字段的红色星号 |
| edit-config.autoFocus | boolean | true |  |  | 当单元格被激活为编辑状态时，是否自动聚焦，默认 input，可以通过 item-render.autoFocus 指定 |
| edit-config.autoPos | boolean | true |  |  | 当单元格被激活为编辑状态时，是否自动定位 |
| edit-config.autoClear | boolean | true |  |  | 当点击表格之外或者非编辑列之后，是否自动清除单元格的激活状态 |
| edit-config.activeMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 已废弃，请使用 beforeEditMethod |
| edit-config.beforeEditMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,不支持异步，支持按键编辑功能 |
| edit-config.beforeEditAsyncMethod | ({ row, rowIndex, column, columnIndex }) => boolean \| Promise<boolean> |  |  |  | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,支持异步，不支持按键编辑功能 |
| edit-config.afterEditMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 自定义激活编辑之后逻辑（激活编辑是单元格转为编辑状态之后，并不是指编辑完成） |
| edit-config.isReuseKeep | boolean | true |  |  |  |
| edit-config.cache | boolean | true |  |  |  |
| edit-config.icon | string \| (({}) => JSX) |  |  |  | 自定义可编辑列的状态图标 |
| edit-dirty-config | VxeGanttPropTypes.EditDirtyConfig |  |  |  |  |
| edit-dirty-config.extraFields | string[] |  |  |  |  |
| edit-dirty-config.includeFields | string[] |  |  |  |  |
| edit-dirty-config.excludeFields | string[] |  |  |  |  |
| valid-config | any |  |  |  |  |
| valid-config.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的单元格 |
| valid-config.autoClear | boolean | true |  |  | 当点击表格之外或者其他列之后，是否自动清除单元格的校验消息 |
| valid-config.showMessage | bolean | true |  |  | 已废弃，请使用 showErrorMessage |
| valid-config.showErrorMessage | bolean | true |  |  | 是否显示错误提示内容 |
| valid-config.showErrorBackground | bolean | false |  |  | 是否显示错误单元格背景色 |
| valid-config.msgMode | string | single | single（单个提示），full（全量提示） |  | 校验消息提示方式 |
| valid-config.theme | string | bright | simple（简化样式），bright（高亮样式） |  | 提示消息主题样式 |
| valid-config.maxWidth | string \| number | 320 |  |  | 校验提示框的最大宽度 |
| valid-config.className | string \| ((params) => {}) |  |  |  | 给校验提示框附加 calss |
| edit-rules | { [field: string]: VxeTableDefines.ValidatorRule[] } |  |  |  |  |
| edit-rules.field | string |  |  |  |  |
| edit-rules.required | boolean | false |  |  | 是否必填 |
| edit-rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| edit-rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| edit-rules.type | string | string | number, string, array |  | 数据校验的类型 |
| edit-rules.pattern | RegExp \| string |  |  |  | 正则校验 |
| edit-rules.validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| edit-rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |
| edit-rules.trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） |
| edit-rules.maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| empty-text | string |  |  |  |  |
| empty-render | any | 继承 setConfig.table.emptyRender |  |  |  |
| empty-render.name | string |  |  |  | 渲染器名称 |
| undo-redo-history-config | any | 继承 setConfig.table.undoRedoHistoryConfig |  |  | 撤销/恢复历史配置项 |
| undo-redo-history-config.stackSize | number | 50 |  |  | 撤销栈的最大步数，最多保留多少步‌撤销操作 |
| loading-config | any | 继承 setConfig.table.loadingConfig |  |  | 加载中配置项 |
| loading-config.icon | string |  |  |  | 显示图标 |
| loading-config.text | string |  |  |  | 显示文字 |
| custom-config | any | 继承 setConfig.table.customConfig |  |  |  |
| custom-config.enabled | boolean |  |  |  | 是否启用 |
| custom-config.storage | boolean |  |  |  | 是否启用 localStorage 本地保存，会将列操作状态保留在本地（需要有 id） |
| custom-config.storeDriver | string |  | indexedDB,localStorage |  | 本地保存支持 indexedDB 和 localStorage，如果设置为 indexedDB，当运行环境不支持 indexedDB 时会自动降为 localStorage 模式 |
| custom-config.storeOptions | any |  |  |  | 只对 storage 有效，配置缓存项 |
| custom-config.storeOptions.visible | boolean | true |  |  | 启用显示/隐藏列状态缓存 |
| custom-config.storeOptions.resizable | boolean | true |  |  | 启用列宽状态缓存 |
| custom-config.storeOptions.sort | boolean | true |  |  | 启用列顺序缓存 |
| custom-config.storeOptions.fixed | boolean | true |  |  | 启用冻结列状态缓存 |
| custom-config.storeOptions.align | boolean | true |  |  |  |
| custom-config.storeOptions.headerAlign | boolean | 默认继承 align |  |  |  |
| custom-config.storeOptions.footerAlign | boolean | 默认继承 align |  |  |  |
| custom-config.storeOptions.aggGroup | boolean | false |  |  | 启用数据聚合分组 |
| custom-config.storeOptions.aggFunc | boolean | false |  |  | 启用数据聚合函数 |
| custom-config.mode | string | default | default,modal,drawer |  | 操作模式，default默认模式；modal 窗口模式（只对 trigger=click 有效）；drawer 抽屉模式（只对 trigger=click 有效） |
| custom-config.trigger | string | click | manual,click,hover |  | 触发方式 |
| custom-config.immediate | boolean | false |  |  | 列勾选之后是否实时同步 |
| custom-config.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |
| custom-config.icon | string |  |  |  | 自定义图标 |
| custom-config.showSortDragButton | boolean | true |  |  |  |
| custom-config.showSortMoveButton | boolean | false |  |  |  |
| custom-config.showSortPutButton | boolean | false |  |  |  |
| custom-config.allowVisible | boolean | true |  |  | 是否允许个性化列显示与隐藏 |
| custom-config.allowFixed | boolean | true |  |  | 是否允许自定义冻结列 |
| custom-config.allowSort | boolean | true |  |  | 是否允许自定义排序 |
| custom-config.allowResizable | boolean | true |  |  | 是否允许自定义调整列宽 |
| custom-config.allowAlign | boolean | true |  |  |  |
| custom-config.allowHeaderAlign | boolean | false |  |  |  |
| custom-config.allowFooterAlign | boolean | false |  |  |  |
| custom-config.allowGroup | boolean | false |  |  | 是否允许自定义调整聚合数据 |
| custom-config.allowValues | boolean | false |  |  | 是否允许自定义调整聚合函数 |
| custom-config.autoAggGroupValues | boolean | false |  |  | 当拖拽数据分组或聚合列时，自动更新列可视状态 |
| custom-config.restoreStore | (params: {id, type, storeData}) => Promise<storeData> |  |  |  | 只对 storage 有效，用于重写默认的恢复自定义配置逻辑，比如需要将服务器保持的个性化信息恢复到本地时可能会用到 |
| custom-config.updateStore | (params: {id, type, storeData}) => Promise<any> |  |  |  | 只对 storage 有效，重写默认的保存方法，比如需要将个性化列信息保持到服务器时可能会用到 |
| custom-config.placement | string | topRight | left, right, topLeft, topRight, bottomLeft, bottomRight |  | 设置自定义弹窗面板的位置 |
| custom-config.confirmButtonText | string | 确定 |  |  | 确定按钮的文本内容 |
| custom-config.resetButtonText | string | 重置 |  |  | 重置按钮的文本内容 |
| custom-config.checkMethod | ({ column }) => boolean |  |  |  | 个性化列是否允许选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| custom-config.visibleMethod | ({ column }) => boolean |  |  |  | 个性化列是否的方法，该方法的返回值用来决定这一列是否显示 |
| custom-config.popupOptions |  |  |  |  |  |
| custom-config.popupOptions.transfer | boolean | false |  |  |  |
| custom-config.popupOptions.mode | string | auto | auto,inside,outside |  |  |
| custom-config.popupOptions.minWidth | number \| string |  |  |  |  |
| custom-config.popupOptions.maxWidth | number \| string |  |  |  |  |
| custom-config.popupOptions.maxHeight | number \| string |  |  |  |  |
| custom-config.modalOptions | object |  |  |  | 只对 mode=modal 有效，设置弹窗的参数 |
| custom-config.modalOptions.title | string |  |  |  | 窗口的标题 |
| custom-config.modalOptions.width | number \| string | 50% |  |  | 窗口的宽度 |
| custom-config.modalOptions.minWidth | number \| string |  |  |  | 窗口的最小宽度 |
| custom-config.modalOptions.height | number \| string | 50% |  |  | 窗口的高度 |
| custom-config.modalOptions.minHeight | number \| string |  |  |  | 窗口的最小高度 |
| custom-config.modalOptions.className | string |  |  |  | 设置弹窗的 class |
| custom-config.modalOptions.showZoom | boolean | true |  |  | 是否显示窗口最大化和最小化按钮 |
| custom-config.modalOptions.showMaximize | boolean | true |  |  | 是否显示窗口最大化按钮 |
| custom-config.modalOptions.showMinimize | boolean | true |  |  | 是否显示窗口最小化按钮 |
| custom-config.modalOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| custom-config.modalOptions.lockView | boolean | true |  |  | 是否锁定视图 |
| custom-config.modalOptions.resize | boolean | true |  |  | 是否允许手动调整窗口大小 |
| custom-config.modalOptions.maskClosable | boolean | false |  |  |  |
| custom-config.modalOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭窗口 |
| custom-config.modalOptions.transfer | boolean | false |  |  |  |
| custom-config.drawerOptions | object |  |  |  | 只对 mode=drawer 有效，设置抽屉的参数 |
| custom-config.drawerOptions.title | string |  |  |  | 抽屉的标题 |
| custom-config.drawerOptions.width | number \| string | 50% |  |  | 抽屉的宽度 |
| custom-config.drawerOptions.height | number \| string | 50% |  |  | 抽屉的高度 |
| custom-config.drawerOptions.className | string |  |  |  | 设置抽屉的 class |
| custom-config.drawerOptions.mask | boolean | true |  |  | 是否显示遮罩层 |
| custom-config.drawerOptions.lockView | boolean | true |  |  | 是否锁定视图 |
| custom-config.drawerOptions.resize | boolean | true |  |  | 是否允许手动调整抽屉大小 |
| custom-config.drawerOptions.maskClosable | boolean | false |  |  |  |
| custom-config.drawerOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭抽屉 |
| custom-config.drawerOptions.transfer | boolean | false |  |  |  |
| custom-config.slots |  |  |  |  |  |
| custom-config.slots.top |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.bottom |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.header |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.footer |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| custom-config.slots.default |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |
| virtual-x-config | any | 继承 setConfig.table.virtualXConfig |  |  | 横向滚动配置 |
| virtual-x-config.enabled | boolean | false |  |  | 是否启用 |
| virtual-x-config.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| virtual-x-config.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |
| virtual-x-config.immediate | boolean | false |  |  |  |
| virtual-x-config.scrollToLeftOnChange | boolean | false |  |  | 当数据源被更改时，自动将横向滚动条滚动到左侧 |
| virtual-x-config.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| virtual-y-config | any | 继承 setConfig.table.virtualYConfig |  |  | 纵向滚动配置 |
| virtual-y-config.enabled | boolean | false |  |  | 是否启用 |
| virtual-y-config.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| virtual-y-config.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |
| virtual-y-config.immediate | boolean | false |  |  |  |
| virtual-y-config.scrollToTopOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到顶部 |
| virtual-y-config.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |
| virtual-y-config.mode | string | default | default,scroll,wheel |  |  |
| use-scrollbar | boolean | false |  |  |  |
| scrollbar-config | any | 继承 setConfig.table.scrollbarConfig |  |  | 滚动条配置 |
| scrollbar-config.width | number |  |  |  | 滚动条宽度 |
| scrollbar-config.height | number |  |  |  | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  |  |  |
| scrollbar-config.autoHide | boolean | false |  |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  |  |  |
| scrollbar-config.visible | boolean | true |  |  |  |
| scrollbar-config.overscrollBehavior | string |  | contain,none |  |  |
| scrollbar-config.x | number |  |  |  | 横向滚动条 |
| scrollbar-config.x.position | string | bottom | top,bottom |  | 滚动条显示位置 |
| scrollbar-config.x.visible | boolean | true |  |  |  |
| scrollbar-config.x.overscrollBehavior | string |  | contain,none |  |  |
| scrollbar-config.xConfig | number |  |  |  | 横向滚动条 |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.position | string | bottom | top,bottom |  | 滚动条显示位置 |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.y | number | bottom | top,bottom |  | 纵向滚动条 |
| scrollbar-config.y.position | string | right | left,right |  | 滚动条显示位置 |
| scrollbar-config.y.visible | boolean | true |  |  |  |
| scrollbar-config.y.overscrollBehavior | string |  | contain,none |  |  |
| scrollbar-config.yConfig | number | bottom | top,bottom |  | 纵向滚动条 |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.position | string | right | left,right |  | 滚动条显示位置 |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| renderer-config | VxeGanttPropTypes.RendererConfig |  |  |  |  |
| params | any |  |  |  |  |
| form-config | any | 继承 setConfig.grid.formConfig |  |  |  |
| form-config.data | any |  |  |  |  |
| form-config.loading | boolean | false |  |  |  |
| form-config.span | string \| number |  |  |  |  |
| form-config.align | string |  |  |  |  |
| form-config.verticalAlign | string |  | center |  |  |
| form-config.border | boolean | false |  |  |  |
| form-config.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| form-config.titleBackground | boolean | false |  |  |  |
| form-config.titleAlign | string |  |  |  |  |
| form-config.titleWidth | string \| number |  | auto,px,% |  |  |
| form-config.titleColon | boolean | 默认 false，继承 setConfig.form.titleColon |  |  |  |
| form-config.titleAsterisk | boolean | 默认 true，继承 setConfig.form.titleAsterisk |  |  |  |
| form-config.titleOverflow | string \| boolean |  | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| form-config.padding | boolean | 默认 true，继承 setConfig.form.padding |  |  |  |
| form-config.vertical | boolean | false |  |  | 所有项使用垂直布局 |
| form-config.className | string, ({ data }) => string |  |  |  | 给表单附加 className |
| form-config.readonly | boolean | false |  |  | 将表单设置为只读状态，同时校验功能失效，被支持的组件将全部自动继承只读状态 |
| form-config.disabled | boolean | false |  |  | 将表单设置为禁用状态，同时支持校验功能，被支持的组件将全部自动继承禁用状态 |
| form-config.collapseStatus | boolean | true |  |  | v-model 绑定值，折叠状态 |
| form-config.customLayout | boolean | 默认 false，继承 setConfig.form.customLayout |  |  | 是否使用自定义布局 |
| form-config.rules | { [field: string]: VxeFormDefines.FormRule[] } |  |  |  |  |
| form-config.rules.field | string |  |  |  |  |
| form-config.rules.required | boolean | false |  |  | 是否必填 |
| form-config.rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| form-config.rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| form-config.rules.type | string | string | number \| string |  | 数据校验的类型 |
| form-config.rules.pattern | RegExp \| string |  |  |  | 正则校验 |
| form-config.rules.validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| form-config.rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |
| form-config.rules.trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| form-config.rules.maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| form-config.preventSubmit | boolean | false |  |  | 是否禁用默认的回车提交方式，禁用后配合 validate() 方法可以更加自由的控制提交逻辑 |
| form-config.validConfig | any |  |  |  | 检验配置项 |
| form-config.validConfig.autoPos | boolean | true |  |  | 是否自动定位到校验不通过的项 |
| form-config.validConfig.theme | string | bright | simple（简化样式），bright（高亮样式） |  | 提示消息主题样式 |
| form-config.validConfig.showMessage | boolean | true |  |  | 已废弃，请使用 showErrorMessage |
| form-config.validConfig.showErrorMessage | boolean | true |  |  |  |
| form-config.validConfig.showErrorBackground | bolean | false |  |  | 是否显示错误单元格背景色 |
| form-config.validConfig.showErrorIcon | boolean | false |  |  |  |
| form-config.validConfig.errorIcon | string |  |  |  |  |
| form-config.collapseConfig | any |  |  |  |  |
| form-config.collapseConfig.foldIcon | string |  |  |  |  |
| form-config.collapseConfig.unfoldIcon | string |  |  |  |  |
| form-config.collapseConfig.foldButtonText | string |  |  |  |  |
| form-config.collapseConfig.unfoldButtonText | string |  |  |  |  |
| form-config.params | any |  |  |  |  |
| form-config.enabled | boolean | true |  |  | 是否启用 |
| form-config.items | any[] |  |  |  | 项配置 |
| form-config.items[].field | string |  |  |  |  |
| form-config.items[].title | string |  |  |  |  |
| form-config.items[].permissionCode | string |  |  |  |  |
| form-config.items[].span | string \| number |  |  |  |  |
| form-config.items[].align | string |  |  |  |  |
| form-config.items[].verticalAlign | string |  | center |  |  |
| form-config.items[].titleBackground | boolean | false |  |  |  |
| form-config.items[].titleAlign | string |  |  |  |  |
| form-config.items[].titleWidth | string \| number |  | auto,px,% |  |  |
| form-config.items[].titleColon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |
| form-config.items[].titleAsterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |
| form-config.items[].titleOverflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| form-config.items[].showTitle | boolean | true |  |  | 是否显示标题 |
| form-config.items[].padding | boolean | 继承 form.padding |  |  |  |
| form-config.items[].vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |
| form-config.items[].className | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |
| form-config.items[].contentClassName | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |
| form-config.items[].contentStyle | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |
| form-config.items[].visible | boolean | true |  |  |  |
| form-config.items[].visibleMethod | ({ data }) => boolean |  |  |  |  |
| form-config.items[].folding | boolean | false |  |  |  |
| form-config.items[].collapseNode | boolean | false |  |  |  |
| form-config.items[].titlePrefix | any |  |  |  |  |
| form-config.items[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| form-config.items[].titlePrefix.message | string |  |  |  | 请使用 content |
| form-config.items[].titlePrefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| form-config.items[].titlePrefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| form-config.items[].titlePrefix.icon | string |  |  |  | 自定义图标 |
| form-config.items[].titlePrefix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |
| form-config.items[].titleSuffix | any |  |  |  |  |
| form-config.items[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| form-config.items[].titleSuffix.message | string |  |  |  | 请使用 content |
| form-config.items[].titleSuffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| form-config.items[].titleSuffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| form-config.items[].titleSuffix.icon | string |  |  |  | 自定义图标 |
| form-config.items[].titleSuffix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |
| form-config.items[].resetValue | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  |  |  |
| form-config.items[].formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  |  |  |
| form-config.items[].itemRender | any |  |  |  |  |
| form-config.items[].itemRender.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |
| form-config.items[].itemRender.enabled | boolean | true |  |  | 是否启用 |
| form-config.items[].itemRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| form-config.items[].itemRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |
| form-config.items[].itemRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |
| form-config.items[].itemRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |
| form-config.items[].itemRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |
| form-config.items[].itemRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| form-config.items[].itemRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| form-config.items[].itemRender.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值 |
| form-config.items[].itemRender.changeToSubmit | boolean | false |  |  | 是否在 change 时触发提交 |
| form-config.items[].rules | array |  |  |  |  |
| form-config.items[].rules[].field | string |  |  |  |  |
| form-config.items[].rules[].required | boolean | false |  |  | 是否必填 |
| form-config.items[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| form-config.items[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| form-config.items[].rules[].type | string | string | number \| string |  | 数据校验的类型 |
| form-config.items[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| form-config.items[].rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| form-config.items[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| form-config.items[].rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| form-config.items[].rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| form-config.items[].params | any |  |  |  |  |
| form-config.items[].slots |  |  |  |  |  |
| form-config.items[].slots.default | string, ((params) => JSX) | { data, field } |  |  | 自定义表单项 |
| form-config.items[].slots.title | string, ((params) => JSX) | { data, field } |  |  | 自定义标题 |
| form-config.items[].slots.prefix | string, ((params) => JSX) | { data, field } |  |  |  |
| form-config.items[].slots.suffix | string, ((params) => JSX) | { data, field } |  |  |  |
| form-config.items[].slots.extra | string, ((params) => JSX) | { data, field } |  |  | 自定义标题右侧 |
| toolbar-config | any | 继承 setConfig.grid.toolbarConfig |  |  |  |
| toolbar-config.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| toolbar-config.loading | boolean | false |  |  |  |
| toolbar-config.className | string \| (({}) => string) |  |  |  | 给工具栏 className |
| toolbar-config.import | boolean | false |  |  |  |
| toolbar-config.importOptions | object | 默认继承 setConfig.toolbar.importOptions |  |  |  |
| toolbar-config.importOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.export | boolean | false |  |  |  |
| toolbar-config.exportOptions | object | 默认继承 setConfig.toolbar.exportOptions |  |  |  |
| toolbar-config.exportOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.print | boolean | false |  |  |  |
| toolbar-config.printOptions | object | 默认继承 setConfig.toolbar.printOptions |  |  |  |
| toolbar-config.printOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.refresh | boolean | false |  |  |  |
| toolbar-config.refreshOptions | object | 默认继承 setConfig.toolbar.refreshOptions |  |  |  |
| toolbar-config.refreshOptions.queryMethod | () => Promise<any> |  |  |  | 查询的方法 |
| toolbar-config.refreshOptions.query | () => Promise<any> |  |  |  | 查询的方法 |
| toolbar-config.refreshOptions.code | string | reload | query,reload |  | 刷新方式，query仅查询，reload重置并查询 |
| toolbar-config.refreshOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.refreshOptions.iconLoading | string |  |  |  | 自定义加载中图标 |
| toolbar-config.custom | boolean | false |  |  |  |
| toolbar-config.customOptions | object | 默认继承 setConfig.toolbar.customOptions |  |  |  |
| toolbar-config.customOptions.trigger | string | click | manual,click,hover |  | 触发方式 |
| toolbar-config.customOptions.immediate | boolean | false |  |  | 列勾选之后是否实时同步 |
| toolbar-config.customOptions.isFooter | boolean | true |  |  | 已废弃，请使用 showFooter |
| toolbar-config.customOptions.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |
| toolbar-config.customOptions.icon | string |  |  |  | 自定义图标 |
| toolbar-config.customOptions.allowFixed | boolean | true |  |  | 是否允许自定义冻结列 |
| toolbar-config.customOptions.confirmButtonText | string | 确定 |  |  | 确定按钮的文本内容 |
| toolbar-config.customOptions.resetButtonText | string | 重置 |  |  | 重置按钮的文本内容 |
| toolbar-config.buttons | any[] | 默认继承 setConfig.toolbar.buttons |  |  | 左侧按钮列表 |
| toolbar-config.buttons[].content | string |  |  |  |  |
| toolbar-config.buttons[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |
| toolbar-config.buttons[].title | string |  |  |  |  |
| toolbar-config.buttons[].type | string |  | submit,reset |  |  |
| toolbar-config.buttons[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| toolbar-config.buttons[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.buttons[].icon | string |  |  |  |  |
| toolbar-config.buttons[].iconRender |  |  |  |  |  |
| toolbar-config.buttons[].iconRender.name | string |  |  |  |  |
| toolbar-config.buttons[].iconRender.props |  |  |  |  |  |
| toolbar-config.buttons[].iconRender.events |  |  |  |  |  |
| toolbar-config.buttons[].prefixIcon | string |  |  |  |  |
| toolbar-config.buttons[].prefixRender |  |  |  |  |  |
| toolbar-config.buttons[].prefixRender.name | string |  |  |  |  |
| toolbar-config.buttons[].prefixRender.props |  |  |  |  |  |
| toolbar-config.buttons[].prefixRender.events |  |  |  |  |  |
| toolbar-config.buttons[].prefixTooltip |  |  |  |  |  |
| toolbar-config.buttons[].prefixTooltip.icon | string |  |  |  |  |
| toolbar-config.buttons[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.buttons[].prefixTooltip.content | string |  |  |  |  |
| toolbar-config.buttons[].prefixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.buttons[].prefixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.buttons[].prefixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.buttons[].suffixIcon | string |  |  |  |  |
| toolbar-config.buttons[].suffixRender |  |  |  |  |  |
| toolbar-config.buttons[].suffixRender.name | string |  |  |  |  |
| toolbar-config.buttons[].suffixRender.props |  |  |  |  |  |
| toolbar-config.buttons[].suffixRender.events |  |  |  |  |  |
| toolbar-config.buttons[].suffixTooltip |  |  |  |  |  |
| toolbar-config.buttons[].suffixTooltip.icon | string |  |  |  |  |
| toolbar-config.buttons[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.buttons[].suffixTooltip.content | string |  |  |  |  |
| toolbar-config.buttons[].suffixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.buttons[].suffixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.buttons[].suffixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.buttons[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| toolbar-config.buttons[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| toolbar-config.buttons[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |
| toolbar-config.buttons[].disabled | boolean | false |  |  |  |
| toolbar-config.buttons[].permissionCode | string |  |  |  |  |
| toolbar-config.buttons[].routerLink | {name,query,params} |  |  |  |  |
| toolbar-config.buttons[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| toolbar-config.buttons[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className |
| toolbar-config.buttons[].loading | boolean | false |  |  |  |
| toolbar-config.buttons[].placement | string | bottom | top, bottom |  |  |
| toolbar-config.buttons[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |
| toolbar-config.buttons[].trigger | string | hover | manual,hover,click |  | 触发方式 |
| toolbar-config.buttons[].zIndex | number |  |  |  |  |
| toolbar-config.buttons[].popupConfig |  |  |  |  |  |
| toolbar-config.buttons[].popupConfig.placement | string | bottom | top, bottom |  |  |
| toolbar-config.buttons[].popupConfig.zIndex | number, string |  |  |  |  |
| toolbar-config.buttons[].popupConfig.transfer | boolean |  |  |  |  |
| toolbar-config.buttons[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  |  |  |
| toolbar-config.buttons[].popupConfig.className | string \| (({}) => string) |  |  |  |  |
| toolbar-config.buttons[].showDropdownIcon | boolean | true |  |  |  |
| toolbar-config.buttons[].dropdownOpenIcon | string |  |  |  |  |
| toolbar-config.buttons[].dropdownCloseIcon | string |  |  |  |  |
| toolbar-config.buttons[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  |
| toolbar-config.buttons[].code | string |  |  |  | 指令编码 |
| toolbar-config.buttons[].code.reload |  |  |  |  | 刷新数据并清除所有状态；触发 ajax.query 方法 |
| toolbar-config.buttons[].code.query |  |  |  |  | 刷新数据；会自动触发 ajax.query 方法 |
| toolbar-config.buttons[].code.insert |  |  |  |  | 新增数据 |
| toolbar-config.buttons[].code.insert_edit |  |  |  |  | 新增数据并且默认激活第一个可编辑的单元格 |
| toolbar-config.buttons[].code.mark_cancel |  |  |  |  | 将选中的数据标记或取消删除 |
| toolbar-config.buttons[].code.delete |  |  |  |  | 删除选中行；会自动触发 ajax.delete 方法 |
| toolbar-config.buttons[].code.remove |  |  |  |  | 移除选中行 |
| toolbar-config.buttons[].code.save |  |  |  |  | 保存数据；会自动触发 ajax.save 方法，并且在 Promise 完成之后重新触发 ajax.query 方法 |
| toolbar-config.buttons[].code.import |  |  |  |  | 直接导入 |
| toolbar-config.buttons[].code.open_import |  |  |  |  | 高级导入 |
| toolbar-config.buttons[].code.export |  |  |  |  | 直接导出 |
| toolbar-config.buttons[].code.open_export |  |  |  |  | 高级导出 |
| toolbar-config.buttons[].code.reset_custom |  |  |  |  | 重置个性化数据（显示/隐藏列、列宽拖动状态） |
| toolbar-config.buttons[].dropdowns | any[] |  |  |  | 下拉按钮列表 |
| toolbar-config.buttons[].dropdowns[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.buttons[].dropdowns[].code | string |  |  |  | 按钮编码 |
| toolbar-config.tools | any[] | 默认继承 setConfig.toolbar.tools |  |  | 右侧工具列表 |
| toolbar-config.tools[].content | string |  |  |  |  |
| toolbar-config.tools[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |
| toolbar-config.tools[].title | string |  |  |  |  |
| toolbar-config.tools[].type | string |  | submit,reset |  |  |
| toolbar-config.tools[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |
| toolbar-config.tools[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.tools[].icon | string |  |  |  |  |
| toolbar-config.tools[].iconRender |  |  |  |  |  |
| toolbar-config.tools[].iconRender.name | string |  |  |  |  |
| toolbar-config.tools[].iconRender.props |  |  |  |  |  |
| toolbar-config.tools[].iconRender.events |  |  |  |  |  |
| toolbar-config.tools[].prefixIcon | string |  |  |  |  |
| toolbar-config.tools[].prefixRender |  |  |  |  |  |
| toolbar-config.tools[].prefixRender.name | string |  |  |  |  |
| toolbar-config.tools[].prefixRender.props |  |  |  |  |  |
| toolbar-config.tools[].prefixRender.events |  |  |  |  |  |
| toolbar-config.tools[].prefixTooltip |  |  |  |  |  |
| toolbar-config.tools[].prefixTooltip.icon | string |  |  |  |  |
| toolbar-config.tools[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.tools[].prefixTooltip.content | string |  |  |  |  |
| toolbar-config.tools[].prefixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.tools[].prefixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.tools[].prefixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.tools[].suffixIcon | string |  |  |  |  |
| toolbar-config.tools[].suffixRender |  |  |  |  |  |
| toolbar-config.tools[].suffixRender.name | string |  |  |  |  |
| toolbar-config.tools[].suffixRender.props |  |  |  |  |  |
| toolbar-config.tools[].suffixRender.events |  |  |  |  |  |
| toolbar-config.tools[].suffixTooltip |  |  |  |  |  |
| toolbar-config.tools[].suffixTooltip.icon | string |  |  |  |  |
| toolbar-config.tools[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |
| toolbar-config.tools[].suffixTooltip.content | string |  |  |  |  |
| toolbar-config.tools[].suffixTooltip.theme | string | dark | light,dark |  |  |
| toolbar-config.tools[].suffixTooltip.enterable | boolean | false |  |  |  |
| toolbar-config.tools[].suffixTooltip.useHTML | boolean | false |  |  |  |
| toolbar-config.tools[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |
| toolbar-config.tools[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |
| toolbar-config.tools[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |
| toolbar-config.tools[].disabled | boolean | false |  |  |  |
| toolbar-config.tools[].permissionCode | string |  |  |  |  |
| toolbar-config.tools[].routerLink | {name,query,params} |  |  |  |  |
| toolbar-config.tools[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| toolbar-config.tools[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className |
| toolbar-config.tools[].loading | boolean | false |  |  |  |
| toolbar-config.tools[].placement | string | bottom | top, bottom |  |  |
| toolbar-config.tools[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |
| toolbar-config.tools[].trigger | string | hover | manual,hover,click |  | 触发方式 |
| toolbar-config.tools[].zIndex | number |  |  |  |  |
| toolbar-config.tools[].popupConfig |  |  |  |  |  |
| toolbar-config.tools[].popupConfig.placement | string | bottom | top, bottom |  |  |
| toolbar-config.tools[].popupConfig.zIndex | number, string |  |  |  |  |
| toolbar-config.tools[].popupConfig.transfer | boolean |  |  |  |  |
| toolbar-config.tools[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  |  |  |
| toolbar-config.tools[].popupConfig.className | string \| (({}) => string) |  |  |  |  |
| toolbar-config.tools[].showDropdownIcon | boolean | true |  |  |  |
| toolbar-config.tools[].dropdownOpenIcon | string |  |  |  |  |
| toolbar-config.tools[].dropdownCloseIcon | string |  |  |  |  |
| toolbar-config.tools[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  |
| toolbar-config.tools[].code | string |  |  |  | 指令编码 |
| toolbar-config.tools[].code.print | string |  |  |  | 打印 |
| toolbar-config.tools[].code.custom | string |  |  |  | 个性化列 |
| toolbar-config.tools[].code.export | string |  |  |  | 导出 |
| toolbar-config.tools[].code.open_export | string |  |  |  | 高级导出 |
| toolbar-config.tools[].code.import | string |  |  |  | 导入 |
| toolbar-config.tools[].code.open_import | string |  |  |  | 高级导入 |
| toolbar-config.tools[].code.refresh | string |  |  |  | 刷新 |
| toolbar-config.tools[].dropdowns | any[] |  |  |  | 下拉按钮列表 |
| toolbar-config.tools[].dropdowns[].name | string |  |  |  | 按钮名称（支持开启国际化） |
| toolbar-config.tools[].dropdowns[].code | string |  |  |  | 按钮编码 |
| toolbar-config.enabled | boolean | true |  |  | 是否启用 |
| toolbar-config.zoom | boolean | false |  |  | 是否允许最大化显示 |
| toolbar-config.zoomOptions | object |  |  |  |  |
| toolbar-config.zoomOptions.iconIn | string |  |  |  | 自定义最大化图标 |
| toolbar-config.zoomOptions.iconOut | string |  |  |  | 自定义还原图标 |
| toolbar-config.slots |  |  |  |  |  |
| toolbar-config.slots.buttons | string, ((params) => JSX) | {} |  |  | 自定义左侧按钮列表插槽模板 |
| toolbar-config.slots.buttonPrefix | string, ((params) => JSX) | { buttons } |  |  | 自定义左侧按钮列表前缀插槽模板 |
| toolbar-config.slots.buttonSuffix | string, ((params) => JSX) | { buttons } |  |  | 自定义左侧按钮列表后缀插槽模板 |
| toolbar-config.slots.tools | string, ((params) => JSX) | {} |  |  | 自定义右侧工具列表插槽模板 |
| toolbar-config.slots.toolPrefix | string, ((params) => JSX) | { tools } |  |  | 自定义右侧工具列表前缀插槽模板 |
| toolbar-config.slots.toolSuffix | string, ((params) => JSX) | { tools } |  |  | 自定义右侧工具列表后缀插槽模板 |
| pager-config | any | 继承 setConfig.grid.pagerConfig |  |  |  |
| pager-config.layouts | string[] | 默认 [PrevJump, PrevPage, Jump, PageCount, NextPage, NextJump, Sizes, Total]，继承 setConfig.pager.layouts | Home, PrevJump, PrevPage, Number, JumpNumber, NextPage, NextJump, End, Sizes, Jump, FullJump, PageCount, Total |  |  |
| pager-config.currentPage | number | 1 |  |  |  |
| pager-config.pageSize | number | 默认 10，继承 setConfig.pager.pageSize |  |  |  |
| pager-config.total | number | 0 |  |  |  |
| pager-config.pagerCount | number | 默认 7，继承 setConfig.pager.pagerCount |  |  |  |
| pager-config.pageSizes | number[] \| Array<{label: string, value: number}> | 默认 [10,15,20,50,100]，继承 setConfig.pager.pageSizes |  |  |  |
| pager-config.pageSizePlacement | string | 继承 setConfig.pager.pageSizePlacement |  |  | 自定义每页大小下拉框的方向 |
| pager-config.align | string | 默认 right，继承 setConfig.pager.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |
| pager-config.border | boolean | 默认 false，继承 setConfig.pager.border |  |  |  |
| pager-config.background | boolean | 默认 false，继承 setConfig.pager.background |  |  |  |
| pager-config.className | string, ({}) => string |  |  |  | 给分页附加 className |
| pager-config.autoHidden | boolean | 默认 false，继承 setConfig.pager.autoHidden |  |  | 当只有一页时自动隐藏 |
| pager-config.iconPrevPage | string |  |  |  |  |
| pager-config.iconJumpPrev | string |  |  |  |  |
| pager-config.iconJumpNext | string |  |  |  |  |
| pager-config.iconNextPage | string |  |  |  |  |
| pager-config.iconJumpMore | string |  |  |  |  |
| pager-config.enabled | boolean | true |  |  | 是否启用 |
| pager-config.slots |  |  |  |  |  |
| pager-config.slots.left | string, ((params) => JSX) | {} |  |  | 自定义左侧模板 |
| pager-config.slots.right | string, ((params) => JSX) | {} |  |  | 自定义右侧模板 |
| pager-config.slots.home | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.prevPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.prevJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.nextJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.nextPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.end | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.number | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  |  |  |
| pager-config.slots.numberJump | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  |  |  |
| pager-config.slots.sizes | string, ((params) => JSX) | { currentPage, total, pageCount, options } |  |  |  |
| pager-config.slots.fullJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.jump | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.pageCount | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| pager-config.slots.total | string, ((params) => JSX) | { currentPage, total, pageCount } |  |  |  |
| proxy-config | any | 继承 setConfig.grid.proxyConfig |  |  |  |
| proxy-config.enabled | boolean | true |  |  | 是否启用 |
| proxy-config.autoLoad | boolean | true |  |  | 是否自动加载查询数据 |
| proxy-config.message | boolean | true |  |  | 已废弃，请使用 showResponseMsg |
| proxy-config.showResponseMsg | boolean | true |  |  | 是否显示内置的响应提示 |
| proxy-config.showLoading | boolean | true |  |  | 是否显示加载中 |
| proxy-config.showActiveMsg | boolean | true |  |  | 是否显示内置的操作提示 |
| proxy-config.showActionMsg | boolean | true |  |  | 是否显示内置的操作提示） |
| proxy-config.seq | boolean | false |  |  | 存在 type=index 列时有效，是否代理动态序号（根据分页动态变化） |
| proxy-config.sort | boolean | false |  |  | 是否代理排序 |
| proxy-config.filter | boolean | false |  |  | 是否代理筛选 |
| proxy-config.form | boolean | false |  |  | 是否代理表单 |
| proxy-config.formOptions |  |  |  |  |  |
| proxy-config.formOptions.formSubmitMode |  | reload | reload,query |  |  |
| proxy-config.props | any |  |  |  | 获取的属性配置 |
| proxy-config.props.list | string \|\| (({ data }) => {}) |  |  |  | 响应结果中获取数据列表的属性 |
| proxy-config.props.result | string \|\| (({ data }) => {}) | result |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性 |
| proxy-config.props.total | string \|\| (({ data }) => {}) | page.total |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性 |
| proxy-config.props.footerData | string \| (({ data }) => {}) | footerData |  |  |  |
| proxy-config.props.message | string \|\| (({ data }) => {}) | message |  |  | 只对 pager-config 配置了有效，响应结果中获取提示消息的属性 |
| proxy-config.response | any |  |  |  | 获取响应的值配置 |
| proxy-config.response.list | string \| ({ data }) => any[] |  |  |  | 响应结果中获取数据列表的属性（不分页场景） |
| proxy-config.response.result | string | result \| ({ data }) => any[] |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性（分页场景） |
| proxy-config.response.total | string | page.total \| ({ data }) => number |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性（分页场景） |
| proxy-config.response.message | string | message \| ({ data }) => string |  |  | 响应结果中获取提示消息的属性 |
| proxy-config.ajax | any |  |  |  | 代理配置（任何使用 Promise API 的任何库都可以对接数据代理） |
| proxy-config.ajax.beforeQuery | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  |  |  |
| proxy-config.ajax.query | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 查询方法，可以通过 proxy-config.response 配置读取响应结构的字段；如果使用了服务端排序，sort 属性可以获取相关信息；如果使用了服务端过滤，filter 属性可以获取相关信息；如果使用了表单，form 属性可以获取相关信息 |
| proxy-config.ajax.afterQuery | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  |  |
| proxy-config.ajax.querySuccess | ({ page, sort, sorts, filters, form, response }) => void |  |  |  | 自定义查询成功之后的方法 |
| proxy-config.ajax.queryError | ({ page, sort, sorts, filters, form, response }) => void |  |  |  | 自定义查询失败之后的方法 |
| proxy-config.ajax.beforeQueryAll | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  |  |  |
| proxy-config.ajax.queryAll | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 全量查询方法，和 query 同样属于查询方法，区别是 queryAll 只会被特殊行为触发，例如导出模式 export-config.mode=all 时会触发该方法并将返回值进行导出 |
| proxy-config.ajax.afterQueryAll | ({ page, sort, sorts, filters, form, response, status }) => Promise<any> |  |  |  |  |
| proxy-config.ajax.beforeFooterQuery | ({ page, filters, form }) => Promise<boolean> |  |  |  |  |
| proxy-config.ajax.queryFooter | ({ page, filters, form }) => Promise<any> |  |  |  | 查询方法，可以通过 proxy-config.response 配置读取响应结构的字段；如果使用了服务端排序，sort 属性可以获取相关信息；如果使用了服务端过滤，filter 属性可以获取相关信息；如果使用了表单，form 属性可以获取相关信息 |
| proxy-config.ajax.afterFooterQuery | ({ page, filters, form }) => Promise<any> |  |  |  |  |
| proxy-config.ajax.queryFooterSuccess | ({ page, filters, form, response }) => void |  |  |  | 自定义查询成功之后的方法 |
| proxy-config.ajax.queryFooterError | ({ page, filters, form, response }) => void |  |  |  | 自定义查询失败之后的方法 |
| proxy-config.ajax.beforeDelete | ({ body, form }) => Promise<boolean> |  |  |  |  |
| proxy-config.ajax.delete | ({ body={removeRecords}, form }) => Promise<any> |  |  |  | 删除方法，提交的参数 { removeRecords } |
| proxy-config.ajax.afterDelete | ({ body, form, response, status }) => Promise<any> |  |  |  |  |
| proxy-config.ajax.deleteSuccess | ({ body, form, response }) => void |  |  |  | 自定义删除成功之后的方法 |
| proxy-config.ajax.deleteError | ({ body, form, response }) => void |  |  |  | 自定义删除失败之后的方法 |
| proxy-config.ajax.beforeSave | ({ body, form }) => Promise<boolean> |  |  |  |  |
| proxy-config.ajax.save | ({ body={insertRecords,updateRecords,removeRecords,pendingRecord}, form }) => Promise<any> |  |  |  | 保存方法，body 参数 { insertRecords, updateRecords, removeRecords, pendingRecords } |
| proxy-config.ajax.afterSave | ({ body, form, response, status }) => Promise<any> |  |  |  |  |
| proxy-config.ajax.saveSuccess | ({ body, form, response }) => void |  |  |  | 自定义保存成功之后的方法 |
| proxy-config.ajax.saveError | ({ body, form, response }) => void |  |  |  | 自定义保存失败之后的方法 |
| zoom-config | any | 继承 setConfig.grid.zoomConfig |  |  |  |
| zoom-config.escRestore | boolean | true |  |  | 是否允许通过按下 ESC 键还原 |
| layouts | string[][] | 默认 [[Form], [Toolbar, Top, Table, Bottom, Pager]]，继承 setConfig.grid.layouts | Form, Toolbar, Top, Table, Bottom, Pager |  |  |
| links | VxeGanttPropTypes.Links |  |  | ExtendGanttChart@4.0.0 | 依赖线 |
| links.from | string |  |  | ExtendGanttChart@4.0.0 | 从指定行,指定线到哪一个任务开始 |
| links.to | string |  |  | ExtendGanttChart@4.0.0 | 到目标行,指定线到哪一个任务结束 |
| links.type | number | 0 | 0,1,2,3 | ExtendGanttChart@4.0.0 | 线渲染类型 |
| links.lineStatus | string |  | primary, success, info, warning, error | ExtendGanttChart@4.0.0 | 线的状态 |
| links.lineColor | string |  |  | ExtendGanttChart@4.0.0 | 自定义线颜色 |
| links.lineType | string | solid | solid,dashed,flowDashed | ExtendGanttChart@4.0.0 | 线的样式类型 |
| links.showArrow | boolean | true |  | ExtendGanttChart@4.0.0 | 是否显示箭头 |
| task-config | VxeGanttPropTypes.TaskConfig |  |  |  | 任务信息配置项 |
| task-config.titleField |  | title |  |  | 标题的字段名 |
| task-config.startField |  | start |  |  | 开始日期的字段名 |
| task-config.endField |  | end |  |  | 结束日期的字段名 |
| task-config.progressField |  | progress |  |  | 进度的字段名 |
| task-config.dateFormat |  | yyyy-MM-dd HH:mm:ss |  | 4.0.2 | 自定义解析日期的格式 |
| task-link-config | VxeGanttPropTypes.TaskLinkConfig |  |  | ExtendGanttChart@4.0.0 | 依赖线配置项 |
| task-link-config.enabled | boolean | true |  | ExtendGanttChart@4.0.0 | 是否启用 |
| task-link-config.isCurrent | boolean | false |  | ExtendGanttChart@4.0.2 | 当鼠标点击依赖线时，是否要高亮当前依赖线 |
| task-link-config.isHover | boolean | true |  | ExtendGanttChart@4.0.2 | 当鼠标移到依赖线时，是否要高亮当前依赖线 |
| task-link-config.isDblclickToRemove | boolean | false |  | ExtendGanttChart@4.0.2 | 是否允许双击依赖线删除 |
| task-link-config.beforeRemoveMethod | ({ linkItem, fromRow, toRow, $gantt }) => boolean \| Promise<boolean> |  |  | ExtendGanttChart@4.0.2 | 依赖线被删除之前的方法，该方法的返回值用来决定是否允许被删除 |
| task-link-config.afterRemoveMethod | ({ linkItem, fromRow, toRow, $gantt }) => void |  |  | ExtendGanttChart@4.0.2 | 依赖线删除之后的方法 |
| task-link-config.createStartMethod | ({ fromRow, fromPoint, $gantt }) => boolean |  |  | ExtendGanttChart@4.0.2 | 拖拽开始时是否允许依赖线创建的方法，该方法的返回值用来决定是否允许被拖拽 |
| task-link-config.createEndMethod | ({ fromRow, fromPoint, toRow, toPoint, $gantt }) => boolean \| Promise<boolean> |  |  | ExtendGanttChart@4.0.2 | 拖拽依赖线创建结束时的方法，该方法的返回值用来决定是否允依赖线许被创建 |
| task-link-config.createSetMethod | ({ link, fromRow, fromPoint, toRow, toPoint, $gantt }) => void |  |  | ExtendGanttChart@4.0.2 | 自定义拖拽结束时依赖线创建被赋值的方法 |
| task-now-line-config | VxeGanttPropTypes.TaskNowLineConfig |  |  | 4.13.17 | 此刻线配置项 |
| task-now-line-config.mode | string | start | start,progress,end |  | 此刻线的显示方式：start（显示到左侧），progress（显示实际进度）,end（显示到右侧） |
| task-now-line-config.bgColor | string |  |  | 4.5.3 | 线的颜色 |
| task-now-line-config.fontColor | string |  |  | 4.5.3 | 列头字体颜色 |
| task-now-line-config.width | number |  |  | 4.5.3 | 线宽度 |
| task-view-config | VxeGanttPropTypes.TaskViewConfig |  |  |  | 任务视图配置项 |
| task-view-config.showNowLine | boolean | true |  | 4.0.10 | 是否高亮此刻线 |
| task-view-config.gridding |  |  |  | 3.1.9 | 网格样式 |
| task-view-config.gridding.leftSpacing | number | 1 |  |  | 左侧间距多少列 |
| task-view-config.gridding.rightSpacing | number | 1 |  |  | 右侧间距多少列 |
| task-view-config.scales | string[] \| VxeGanttDefines.ColumnScaleConfig[] |  | second,minute,hour,date,day,week,month,quarter,year | 4.0.5 | 日期轴配置项 |
| task-view-config.scales[].type | string |  | second,minute,hour,date,day,week,month,quarter,year |  | 自定义列头单元格标题 |
| task-view-config.scales[].step | number | 1 |  | 4.6.0 | 日期跨度间隔，默认是连续的，可以指定跨度大小 |
| task-view-config.scales[].titleMethod | ({ column, dateObj, startDateObj, endDateObj, scaleObj, $rowIndex }) => string |  |  | 4.0.8 | 类型 |
| task-view-config.scales[].headerCellStyle | CSSStyleDeclaration \| ({ column, dateObj, startDateObj, endDateObj, scaleObj, $rowIndex }) => CSSStyleDeclaratio |  |  | 4.0.9 | 自定义列头单元格样式 |
| task-view-config.scales[].startDay | numbero |  | 0,1,2,3,4,5,6 | 4.0.6 | 只对 type=week 有效，设置每周的起始日期是星期几 |
| task-view-config.tableStyle |  |  |  |  | 表格样式 |
| task-view-config.tableStyle.border | boolean \| string | 默认 false，继承 border | default（默认）, full（完整边框）, outer（外边框）, inner（内边框）, none（无边框） | 4.0.2 | 边框 |
| task-view-config.tableStyle.width | number \| string | 30% |  |  | 宽度 |
| task-view-config.viewStyle |  |  |  |  | 任务视图样式 |
| task-view-config.viewStyle.border | boolean \| string | 默认 false，继承 border | default（默认）, full（完整边框）, outer（外边框）, inner（内边框）, none（无边框） | 4.0.2 | 边框 |
| task-view-config.viewStyle.cellWidth | number\| string |  |  | 4.3.10 | 单元格宽度 |
| task-view-config.viewStyle.rowClassName | string \| (({ row, rowIndex, $rowIndex, _rowIndex }) => string) |  |  | 4.0.24 | 给行附加 className |
| task-view-config.viewStyle.rowStyle | object \| (({ row, rowIndex, $rowIndex, _rowIndex }) => object) |  |  | 4.0.24 | 行样式 |
| task-view-config.viewStyle.cellClassName | string \| (({ dateObj, startDateObj, endDateObj, column, row, rowIndex, $rowIndex, _rowIndex }) => string) |  |  | 4.0.24 | 给单元格附加 className |
| task-view-config.viewStyle.cellStyle | object \| (({ dateObj, startDateObj, endDateObj, column, row, rowIndex, $rowIndex, _rowIndex }) => object) |  |  | 4.0.24 | 单元格样式 |
| task-view-scale-config | VxeGanttPropTypes.TaskViewScaleConfig |  |  | 4.0.27 | 日期轴参数配置项 |
| task-view-scale-config.week | object |  |  |  | 周的配置项 |
| task-view-scale-config.week.startDay | numbero |  | 0,1,2,3,4,5,6 |  | 只对 type=week 有效，设置每周的起始日期是星期几 |
| task-bar-config | VxeGanttPropTypes.TaskBarConfig | 继承 setConfig.gantt.taskBarConfig |  |  | 任务条配置项 |
| task-bar-config.showTooltip | boolean | false |  | 4.1.1 | 是否在任务条显示提示信息 |
| task-bar-config.showProgress | boolean | false |  |  | 是否显示进度条 |
| task-bar-config.showContent | boolean | false |  |  | 是否在任务条显示内容 |
| task-bar-config.contentMethod | ({ row }) => string \| number |  |  |  | 自定义任务条内容方法，该方法的返回值用于自定义内容 |
| task-bar-config.showCriticalPath | boolean | false |  | ExtendGanttChart@4.6.0 | 是否显示关键路径 |
| task-bar-config.barStyle | object \| ((params: { row: D }) => object) |  |  |  | 任务条样式 |
| task-bar-config.barStyle.round | boolean | false |  |  | 圆角 |
| task-bar-config.barStyle.bgColor | string |  |  |  | 任务条的背景颜色 |
| task-bar-config.barStyle.fontColor | string |  |  |  | 任务条的字体颜色 |
| task-bar-config.barStyle.completedBgColor | string |  |  |  | 已完成部分任务条的背景颜色 |
| task-bar-config.barStyle.overviewBgColor | string |  |  | 4.2.6 |  |
| task-bar-config.barStyle.style | object |  |  | 4.7.1 | 给任务条附加 style |
| task-bar-config.moveable | boolean | false |  | ExtendGanttChart@4.0.0 | 是否启用拖拽任务条移动日期 |
| task-bar-config.resizable | boolean | false |  | ExtendGanttChart@4.0.0 | 是否启用拖拽任务条调整日期 |
| task-bar-move-config | VxeGanttPropTypes.TaskBarMoveConfig | 继承 setConfig.gantt.taskBarMoveConfig |  | ExtendGanttChart@4.1.0 | 任务拖拽配置项 |
| task-bar-move-config.mode | string | scale | scale,progress | ExtendGanttChart@4.4.3 | 拖拽模式，支持按最小刻度和按实际进度来显示 |
| task-bar-move-config.isSyncLinkTask | boolean | false |  | ExtendGanttChart@4.2.0 | 拖拽移动任务后自动更新依赖线关联任务的日期 |
| task-bar-move-config.isLimitByLink | boolean | true |  | ExtendGanttChart@4.6.0 | 拖拽移动任务自动根据依赖线的紧前紧后关系来限制可拖拽日期范围 |
| task-bar-move-config.showTooltip | boolean | false |  | ExtendGanttChart@4.5.1 | 是否在拖拽移动任务条时显示工具提示 |
| task-bar-move-config.moveStartMethod | ({ row, startDate, endDate, linkInfo, $gantt }) => boolean |  |  | ExtendGanttChart@4.1.0 | 拖拽开始时是否允许行拖拽移动任务条日期的方法，该方法的返回值用来决定是否允许被拖拽 |
| task-bar-move-config.moveEndMethod | ({ row, startDate, endDate, targetStartDate, targetEndDate, offsetSize, linkInfo, $gantt }) => Promise<boolean> \| boolean |  |  | ExtendGanttChart@4.1.0 | 拖拽结束时是否允许行拖拽移动任务条日期的方法，该方法的返回值用来决定是否允许被拖拽移动到指定日期 |
| task-bar-move-config.moveSetMethod | ({ row, startDate, endDate, targetStartDate, targetEndDate, startValue, endValue, offsetSize, linkInfo, $gantt }) => void |  |  | ExtendGanttChart@4.1.0 | 自定义拖拽结束时赋值的方法 |
| task-bar-move-tooltip-config | VxeGanttPropTypes.TaskBarMoveTooltipConfig |  |  | ExtendGanttChart@4.5.1 | tooltip 配置项 |
| task-bar-move-tooltip-config.theme | string | dark | dark, light | ExtendGanttChart@4.5.1 |  |
| task-bar-move-tooltip-config.contentMethod | (params: { row, startDate, endDate, targetStartDate, targetEndDate, offsetSize }) => string |  |  | ExtendGanttChart@4.5.1 | 该方法可以通过返回值来重写默认的提示内容 |
| task-bar-move-tooltip-config.enterable | boolean | true |  | ExtendGanttChart@4.5.1 |  |
| task-bar-move-tooltip-config.isArrow | boolean | true |  | ExtendGanttChart@4.5.1 |  |
| task-bar-move-tooltip-config.useHtml | boolean | false |  | ExtendGanttChart@4.5.1 |  |
| task-bar-move-tooltip-config.enterDelay | number | 0 |  | ExtendGanttChart@4.5.1 |  |
| task-bar-move-tooltip-config.leaveDelay | number | 300 |  | ExtendGanttChart@4.5.1 |  |
| task-bar-resize-config | VxeGanttPropTypes.TaskBarResizeConfig | 继承 setConfig.gantt.taskBarResizeConfig |  | ExtendGanttChart@4.1.0 | 任务拖拽调整日期配置项 |
| task-bar-resize-config.mode | string | scale | scale,progress | ExtendGanttChart@4.4.3 | 拖拽模式，支持按最小刻度和按实际进度来显示 |
| task-bar-resize-config.allowStart | boolean | true |  | ExtendGanttChart@4.1.0 | 是否允许拖拽调整任务起始日期 |
| task-bar-resize-config.allowEnd | boolean | true |  | ExtendGanttChart@4.1.0 | 是否允许拖拽调整任务条结束日期 |
| task-bar-resize-config.isSyncLinkTask | boolean | false |  | ExtendGanttChart@4.6.0 | 拖拽调整任务后自动更新依赖线关联任务的日期 |
| task-bar-resize-config.isLimitByLink | boolean | true |  | ExtendGanttChart@4.6.0 | 拖拽调整任务自动根据依赖线的紧前紧后关系来限制可拖拽日期范围 |
| task-bar-resize-config.showTooltip | boolean | false |  | ExtendGanttChart@4.5.1 | 是否在拖拽调整任务条时显示工具提示 |
| task-bar-resize-config.resizeStartMethod | ({ resizeType, row, startDate, endDate, linkInfo, $gantt }) => boolean |  |  | ExtendGanttChart@4.1.0 | 拖拽开始时是否允许行拖拽调整任务日期的方法，该方法的返回值用来决定是否允许被拖拽 |
| task-bar-resize-config.resizeEndMethod | ({ resizeType, row, startDate, endDate, targetStartDate, targetEndDate, offsetSize, linkInfo, $gantt }) => Promise<boolean> \| boolean |  |  | ExtendGanttChart@4.1.0 | 拖拽结束时是否允许行拖拽调整任务日期的方法，该方法的返回值用来决定是否允许被拖拽调整日期范围 |
| task-bar-resize-config.resizeSetMethod | ({ resizeType, row, startDate, endDate, targetStartDate, targetEndDate, startValue, endValue, offsetSize, linkInfo, $gantt }) => void |  |  | ExtendGanttChart@4.1.0 | 自定义拖拽结束时赋值的方法 |
| task-critical-path-config | VxeGanttPropTypes.TaskCriticalPathConfig |  |  | ExtendGanttChart@4.6.0 | 关键路径配置项 |
| task-critical-path-config.lineColor | string |  |  | ExtendGanttChart@4.6.0 | 自定义线颜色 |
| task-critical-path-config.lineType | string | solid | solid,dashed,flowDashed | ExtendGanttChart@4.6.0 | 自定义线类型 |
| task-bar-resize-tooltip-config | VxeGanttPropTypes.TaskBarResizeTooltipConfig |  |  | ExtendGanttChart@4.5.1 | tooltip 配置项 |
| task-bar-resize-tooltip-config.theme | string | dark | dark, light | ExtendGanttChart@4.5.1 |  |
| task-bar-resize-tooltip-config.contentMethod | (params: { row, resizeType, startDate, endDate, targetStartDate, targetEndDate, offsetSize }) => string |  |  | ExtendGanttChart@4.5.1 | 该方法可以通过返回值来重写默认的提示内容 |
| task-bar-resize-tooltip-config.enterable | boolean | true |  | ExtendGanttChart@4.5.1 |  |
| task-bar-resize-tooltip-config.isArrow | boolean | true |  | ExtendGanttChart@4.5.1 |  |
| task-bar-resize-tooltip-config.useHtml | boolean | false |  | ExtendGanttChart@4.5.1 |  |
| task-bar-resize-tooltip-config.enterDelay | number | 0 |  | ExtendGanttChart@4.5.1 |  |
| task-bar-resize-tooltip-config.leaveDelay | number | 300 |  | ExtendGanttChart@4.5.1 |  |
| task-bar-milestone-config | VxeGanttPropTypes.TaskBarMilestoneConfig | 继承 setConfig.gantt.taskBarMilestoneConfig |  | 4.2.0 | 里程碑配置项 |
| task-bar-milestone-config.icon | string |  |  |  | 自定义图标 |
| task-bar-milestone-config.iconStatus | string \| (({ row }) => string) |  | primary, success, info, warning, error |  | 图标状态颜色 |
| task-bar-milestone-config.iconStyle | CSSStyleDeclaration \| (({ row }) => CSSStyleDeclaration) |  |  |  | 自定义图标样式 |
| task-bar-milestone-config.showIcon |  |  |  |  | 是否显示图标 |
| task-bar-milestone-config.barStyle | object \| ((params: { row: D }) => object) |  |  |  | 给任务条附加 style |
| task-bar-milestone-config.barStyle.style | object |  |  | 4.7.1 | 给任务条附加 style |
| task-bar-subview-config | VxeGanttPropTypes.TaskBarSubviewConfig | 继承 setConfig.gantt.taskBarSubviewConfig |  | 4.2.6 | 子视图类型配置项 |
| task-bar-subview-config.enabled | boolean | false |  |  | 是否启用 |
| task-bar-subview-config.showOverview | boolean | false |  |  | 是否显示任务总览 |
| task-bar-subview-config.barStyle | object \| ((params: { row: D }) => object) |  |  |  | 给任务条附加 style |
| task-bar-subview-config.barStyle.style | object |  |  | 4.7.1 | 给任务条附加 style |
| task-bar-tooltip-config | VxeGanttPropTypes.TaskBarTooltipConfig | 继承 setConfig.gantt.taskBarTooltipConfig |  | 4.1.1 | 任务条提示配置项 |
| task-bar-tooltip-config.theme | string | dark | dark,light |  | 主题颜色 |
| task-bar-tooltip-config.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |
| task-bar-tooltip-config.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |
| task-bar-tooltip-config.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |
| task-bar-tooltip-config.width | number |  |  |  | 宽度 |
| task-bar-tooltip-config.height | number |  |  |  | 高度 |
| task-bar-tooltip-config.minWidth | number |  |  |  | 最小宽度 |
| task-bar-tooltip-config.minHeight | number |  |  |  | 最小高度 |
| task-bar-tooltip-config.maxWidth | number | 600 |  |  | 最大宽度 |
| task-bar-tooltip-config.maxHeight | number | 800 |  |  | 最大高度 |
| task-bar-tooltip-config.contentMethod | ({ row, rowIndex, $rowIndex, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容 |
| task-split-config | VxeGanttPropTypes.TaskSplitConfig |  |  | 4.0.4 | 视图分割条配置项 |
| task-split-config.enabled | boolean | true |  |  | 是否启用 |
| task-split-config.resize | boolean | true |  |  | 是否允许拖拽调整视图宽度 |
| task-split-config.autoHideCollapseButton | boolean | true |  | 4.6.2 | 是否自动隐藏折叠按钮 |
| task-split-config.showCollapseTableButton | boolean | true |  |  | 是否显示左侧表格的折叠按钮 |
| task-split-config.showCollapseTaskButton | boolean | true |  |  | 是否显示右侧任务的折叠按钮 |
| task-split-config.animation | boolean | false |  | 4.14.37 | 是否显示折叠动画 |

### vxe-gantt Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| empty |  | {} |  |  |  |
| loading |  | {} |  |  | 自定义加载中模板 |
| row-drag-icon |  | { row } |  |  |  |
| row-drag-tip |  | { row } |  |  |  |
| column-drag-icon |  | { column } |  |  |  |
| column-drag-tip |  | { column } |  |  |  |
| header-tooltip |  | { column, tooltipContent } |  |  |  |
| tooltip |  | { row, column, tooltipContent } |  |  |  |
| footer-tooltip |  | { row, column, tooltipContent } |  |  |  |
| form |  | {} |  |  | 表单模板 |
| toolbar |  | {} |  |  | 工具栏模板 |
| top |  | {} |  |  | 表格顶部模板 |
| bottom |  | {} |  |  | 表格底部模板 |
| left |  | {} |  |  | 表格左边模板 |
| right |  | {} |  |  | 表格右边模板 |
| asideLeft |  | {} |  |  | 左侧模板 |
| asideRight |  | {} |  |  | 右侧模板 |
| pager |  | {} |  |  | 分页模板 |
| task-bar |  | { row } |  | 4.2.0 | 自定义任务条插槽模板 |
| task-bar-overview |  | { row } |  | 4.3.1 | 自定义任务条总览插槽模板 |
| task-bar-tooltip |  | { row, rowIndex, $rowIndex, _rowIndex } |  | 4.1.1 | 自定义任务提示插槽模板 |

### vxe-gantt Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| ready |  | { $event } |  |  |  |
| init-rendered |  | { visibleColumn, visibleData, $event } |  |  |  |
| data-rendered |  | { isReload, visibleColumn, visibleData, $event } |  |  |  |
| columns-change |  | { visibleColumn, visibleColgroups, $event } |  |  |  |
| data-change |  | { visibleData, visibleColumn, $event } |  |  |  |
| footer-data-change |  | { footerData, visibleColumn, $event } |  |  |  |
| context-menu |  | { $event } |  |  |  |
| keydown-start |  | { $event } |  |  | 当表格被激活且键盘被按下开始时会触发的事件 |
| keydown |  | { $event } |  |  | 当表格被激活且键盘被按下时会触发的事件 |
| keydown-end |  | { $event } |  |  | 当表格被激活且键盘被按下结束时会触发的事件 |
| current-row-change |  | { newValue, oldValue, row, $event } |  |  |  |
| current-row-disabled |  | { row, $event } |  |  |  |
| current-column-change |  | { newValue, oldValue, column, $event } |  |  |  |
| current-column-disabled |  | { column, $event } |  |  |  |
| radio-change |  | { newValue, oldValue, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| checkbox-change |  | { checked, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| checkbox-all |  | { checked, $event } |  |  |  |
| checkbox-range-select |  | { rangeRecords, $event } |  |  | 当按住 Shift 键同时勾选复选框转为范围选择时会触发的事件 |
| checkbox-range-start |  | { $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择开始时会触发的事件 |
| checkbox-range-change |  | { records, reserves, $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择内的行数发生变化时会触发的事件 |
| checkbox-range-end |  | { records, reserves, $event } |  |  | 只对 checkbox-config.range 有效，当鼠标范围选择结束时会触发的事件 |
| cell-click |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, triggerRadio, triggerCheckbox, triggerTreeNode, triggerExpandNode, $event } |  |  |  |
| cell-dblclick |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-menu |  | { type, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-mouseenter |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-mouseleave |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| cell-delete-value |  | { row, rowIndex, column, columnIndex, activeArea, cellAreas, $event } |  |  | 只对 keyboard-config.isDel 有效，当按下删除键指定清空单元格值时会触发该事件 |
| header-cell-click |  | { $rowIndex, column, columnIndex, $columnIndex, triggerResizable, triggerSort, triggerFilter, $event } |  |  |  |
| header-cell-dblclick |  | { $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| header-cell-menu |  | { type, column, columnIndex, $event } |  |  |  |
| footer-cell-click |  | { items, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| footer-cell-dblclick |  | { items, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| footer-cell-menu |  | { type, column, columnIndex, $event } |  |  |  |
| clear-merge |  | { mergeCells, mergeFooterItems, $event } |  |  | 当用户点击取消所有临时合并时会触发该事件 |
| sort-change |  | { column, field, order, sortBy, sortList, $event } |  |  |  |
| clear-sort |  | { sortList, $event } |  |  | 当用户点击清除所有排序时会触发该事件 |
| clear-all-sort |  | { cols, sortList, $event } |  |  |  |
| filter-change |  | { column, field, values, datas, filterList, $event } |  |  |  |
| filter-visible |  | { column, field, visible, filterList, $event } |  |  | 当筛选面板被触发时会触发该事件 |
| clear-filter |  | { filterList, $event } |  |  | 当用户点击清除所有筛选条件时会触发该事件 |
| clear-all-filter |  | { cols, filterList, $event } |  |  |  |
| column-resizable-change |  | { resizeColumn, resizeWidth, $rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| row-resizable-change |  | { row, $rowIndex, rowIndex, column, columnIndex, $columnIndex, $event } |  |  |  |
| toggle-row-expand |  | { expanded, column, columnIndex, $columnIndex, $event } |  |  |  |
| toggle-tree-expand |  | { expanded, row, column, columnIndex, $columnIndex, $event } |  |  |  |
| menu-click |  | { menu, type, row, rowIndex, column, columnIndex, $event } |  |  |  |
| cell-selected |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| edit-closed |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| edit-activated |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| edit-disabled |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| valid-error |  | { rule, row, rowIndex, $rowIndex, column, columnIndex, $columnIndex } |  |  |  |
| scroll |  | { type, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, scrollHeight, scrollWidth, bodyWidth, bodyHeight, isX, isY, $event } |  |  |  |
| scroll-boundary |  | { type, direction, isTop, isBottom, isLeft, isRight, scrollTop, scrollLeft, scrollHeight, scrollWidth, bodyWidth, bodyHeight, isX, isY, $event } |  |  |  |
| custom |  | { type, $event } |  |  | 如果与工具栏关联，在个性化列按钮被手动点击后会触发该事件 |
| custom-open |  | { $event } |  |  |  |
| custom-close |  | { $event } |  |  |  |
| custom-cancel |  | { $event } |  |  |  |
| custom-reset |  | { $event } |  |  |  |
| custom-confirm |  | { $event } |  |  |  |
| custom-sort-change |  | { newColumn, oldColumn, dragColumn, dragPos, dragToChild, offsetIndex, $event } |  |  |  |
| custom-fixed-change |  | { column, fixed, $event } |  |  |  |
| custom-visible-change |  | { column, checked, $event } |  |  |  |
| custom-visible-all |  | { checked, $event } |  |  |  |
| custom-align-change |  | { align, $event } |  |  |  |
| custom-header-align-change |  | { headerAlign, $event } |  |  |  |
| custom-footer-align-change |  | { footerAlign, $event } |  |  |  |
| open-fnr |  | { tab, $event } |  |  | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框被打开时会触发该事件 |
| hide-fnr |  | { tab } |  |  | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框被隐藏时会触发该事件 |
| show-fnr |  | { tab } |  |  | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框被打显示时会触发该事件 |
| fnr-change |  | { tab, $event } |  |  | 只对 keyboard-config.isFNR 配置时有效，在查找与替换弹框的 Tab 页被切换时会触发该事件 |
| fnr-find |  | { findValue, row, column, $event } |  |  | 只对 keyboard-config.isFNR 配置时有效，在点击查找时会触发该事件 |
| fnr-find-all |  | { findValue, result, $event } |  |  | 只对 keyboard-config.isFNR 配置时有效，在点击查找所有时会触发该事件 |
| fnr-replace |  | { findValue, replaceValue, row, column, $event } |  |  | 只对 keyboard-config.isFNR 配置时有效，在点击替换时会触发该事件 |
| fnr-replace-all |  | { findValue, replaceValue, result, $event } |  |  | 只对 keyboard-config.isFNR 配置时有效，在点击替换所有时会触发该事件 |
| cell-area-copy |  | { status, invalid, targetAreas, cellValues, $event } |  |  | 只对 keyboard-config.isClip 配置时有效，在单元格被复制时会触发该事件 |
| cell-area-cut |  | { status, invalid, targetAreas, cellValues, $event } |  |  | 只对 keyboard-config.isClip 配置时有效，在单元格被剪贴时会触发该事件 |
| cell-area-paste |  | { status, invalid, targetAreas, $event } |  |  | 只对 keyboard-config.isClip 配置时有效，在单元格被粘贴时会触发该事件 |
| cell-area-merge |  | { status, targetAreas, $event } |  |  | 只对 keyboard-config.isMerge 配置时有效，在单元格临时合并、取消时会触发该事件 |
| clear-cell-area-merge |  | { mergeCells, $event } |  |  | 只对 keyboard-config.isMerge 配置时有效，用户点击单元格取消时会触发该事件 |
| clear-cell-area-selection |  | { cellAreas, $event } |  |  | 只对 mouse-config.area 配置时有效，用户点击表格之外选取区域被清除时会触发该事件 |
| header-cell-area-selection |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, targetRows, targetCols, $event } |  |  | 只对 area-config.selectCellByHeader 配置时有效，点击列头选取当前列的所有单元格时会触发该事件 |
| cell-area-selection-start |  | { row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event } |  |  | 只对 mouse-config.area 配置时有效，在单元格区域选取开始时会触发该事件 |
| cell-area-selection-drag |  | { rows, cols, $event } |  |  | 只对 mouse-config.area 配置时有效，在单元格区域选取过程中持续触发该事件 |
| cell-area-selection-end |  | { rows, cols, $event } |  |  | 只对 mouse-config.area 配置时有效，在单元格区域选取结束时会触发该事件 |
| cell-area-selection-invalid |  | { row, column, $event } |  |  | 用于 area-config.excludeFields,area-config.includeFields 配置是否禁用，鼠标在单元格区域选取被禁用时会触发该事件 |
| cell-area-extension-start |  | { targetRows, targetCols, fixed, $event } |  |  | 只对 mouse-config.extension 配置时有效，在单元格区域扩展开始时会触发该事件 |
| cell-area-extension-drag |  | { targetRows, targetCols, rows, cols, fixed, $event } |  |  | 只对 mouse-config.extension 配置时有效，在单元格区域扩展过程中持续触发该事件 |
| cell-area-extension-end |  | { targetRows, targetCols, rows, cols, fixed, $event } |  |  | 只对 mouse-config.extension 配置时有效，在单元格区域扩展结束时会触发该事件 |
| cell-area-extension-fill |  | { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction, $event } |  |  | 只对 mouse-config.extension 配置时有效，在单元格区域扩展并填充值时会触发该事件 |
| cell-area-fill-copy |  | { cellAreas, $event } |  |  |  |
| cell-area-selection-all-start |  | { $event } |  |  | 只对 mouse-config.area 配置时有效，按快捷键全选所有单元格开始时会触发该事件 |
| cell-area-selection-all-end |  | { rows, cols, $event } |  |  | 只对 mouse-config.area 配置时有效，按快捷键全选所有单元格结束时会触发该事件 |
| cell-area-selection-fill |  | { rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction, $event } |  |  | 只对 area-config.extendByCopy 或 area-config.extendByCalc 配置时有效，当对扩展区域进行数据填充时会触发该事件 |
| cell-area-arrows-start |  | { rows, cols, targetRows, targetCols, isLeft, isUp, isRight, isDown, $event } |  |  | 只对 mouse-config.area 配置时有效，通过 Shift 键向指定方向移动选取区域开始时会触发该事件 |
| cell-area-arrows-end |  | { rows, cols, targetRows, targetCols, isLeft, isUp, isRight, isDown, $event } |  |  | 只对 mouse-config.area 配置时有效，通过 Shift 键向指定方向移动选取区域结束时会触发该事件 |
| active-cell-change-start |  | { row, column, activeArea, isTab, isEnter, isLeft, isUp, isRight, isDown, $event } |  |  | 只对 mouse-config.area 与 keyboard-config.isArrow\|isEnter\|isTab 配置时有效，通过按键或鼠标切换活动单元格开始时会触发该事件 |
| active-cell-change-end |  | { row, column, activeArea, beforeActiveArea, isTab, isEnter, isLeft, isUp, isRight, isDown, $event } |  |  | 只对 mouse-config.area 与 keyboard-config.isArrow\|isEnter\|isTab 配置时有效，通过按键或鼠标切换活动单元格结束时会触发该事件 |
| row-dragstart |  | { row, column, $event } |  |  |  |
| row-dragover |  | { oldRow, targetRow, dragRow, dragPos, $event } |  |  |  |
| row-dragend |  | { newRow, oldRow, dragRow, dragPos, dragToChild, offsetIndex, $event } |  |  |  |
| row-remove-dragend |  | { row, $event } |  |  |  |
| row-insert-dragend |  | { newRow, oldRow, dragRow, dragPos, dragToChild, offsetIndex, $event } |  |  |  |
| column-dragstart |  | { column, $event } |  |  |  |
| column-dragover |  | { oldColumn, targetColumn, dragColumn, dragPos, dragToChild, $event } |  |  |  |
| column-dragend |  | { newColumn, oldColumn, dragColumn, dragPos, offsetIndex, $event } |  |  |  |
| enter-append-row |  | { row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex } |  |  | 只对 isEnter=true 有效，当通过回车键自动新增行之后触会发该事件 |
| tab-append-row |  | { row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex } |  |  | 只对 isTab=true 有效，当通过Tab键自动新增行之后触会发该事件 |
| undo |  | {} |  |  |  |
| redo |  | {} |  |  |  |
| page-change |  | { type, currentPage, pageSize, $event } |  |  | 只对 pager-config 配置时有效，分页发生改变时会触发该事件 |
| form-submit |  | { data, $event } |  |  | 只对 form-config 配置时有效，表单提交时会触发该事件 |
| form-submit-invalid |  | { data, errMap, $event } |  |  | 只对 form-config 配置时有效，表单提交时如果校验不通过会触发该事件 |
| form-reset |  | { data, $event } |  |  | 只对 form-config 配置时有效，表单重置时会触发该事件 |
| form-collapse |  | { status, data, $event } |  |  | 只对 form-config 配置时有效，当折叠按钮被手动点击时会触发该事件 |
| proxy-query |  | { status, isReload, isInited } |  |  | 只对 proxy-config.ajax.query 配置时有效，当手动点击查询时会触发该事件 |
| proxy-delete |  | { status } |  |  | 只对 proxy-config.ajax.delete 配置时有效，当手动点击删除时会触发该事件 |
| proxy-save |  | { status } |  |  | 只对 proxy-config.ajax.save 配置时有效，当手动点击保存时会触发该事件 |
| toolbar-button-click |  | { code, button, $event } |  |  | 只对 toolbar.buttons 配置时有效，当左侧按钮被点击时会后触发该事件 |
| toolbar-tool-click |  | { code, tool, $event } |  |  | 只对 toolbar.tools 配置时有效，当右侧工具被点击时会后触发该事件 |
| zoom |  | { type, $event } |  |  | 当最大化或还原操作被手动点击时会后触发该事件 |
| task-cell-click |  | { row, column, $event } |  |  | 当手动点击表格单元格时会后触发该事件 |
| task-cell-dblclick |  | { row, column, $event } |  |  | 当手动双击表格单元格时会后触发该事件 |
| task-bar-click |  | { row, $event } |  |  | 当手动点击任务条时会后触发该事件 |
| task-bar-dblclick |  | { row, $event } |  |  | 当手动双击任务条时会后触发该事件 |
| task-view-cell-click |  | { row, column, $event } |  | 4.0.6 | 当手动点击任务视图单元格时会后触发该事件 |
| task-view-cell-dblclick |  | { row, column, $event } |  | 4.0.6 | 当手动双击任务视图单元格时会后触发该事件 |
| task-move-start |  | { row, startDate, endDate, $event } |  | ExtendGanttChart@4.0.0 | 拖拽任务条开始移动时会触发该事件 |
| task-move-drag |  | { row, startDate, endDate, targetStartDate, targetEndDate, offsetSize, $event } |  | ExtendGanttChart@4.0.0 | 拖拽任务条移动过程中时会触发该事件 |
| task-move-end |  | { row, startDate, endDate, targetStartDate, targetEndDate, $event } |  | ExtendGanttChart@4.0.0 | 拖拽任务条结束移动时会触发该事件 |
| task-resize-start |  | { row, startDate, endDate, resizeType, $event } |  | ExtendGanttChart@4.0.0 | 拖拽任务条开始调整时会触发该事件 |
| task-resize-drag |  | { row, startDate, endDate, targetStartDate, targetEndDate, offsetSize, resizeType, $event } |  | ExtendGanttChart@4.0.0 | 拖拽任务条调整过程中时会触发该事件 |
| task-resize-end |  | { row, startDate, endDate, targetStartDate, targetEndDate, resizeType, $event } |  | ExtendGanttChart@4.0.0 | 拖拽任务条结束调整时会触发该事件 |
| task-link-click |  | { linkItem, fromRow, toRow, gantt, $event } |  | ExtendGanttChart@4.0.2 | 依赖线被点击时会触发该事件 |
| task-link-dblclick |  | { linkItem, fromRow, toRow, gantt, $event } |  | ExtendGanttChart@4.0.2 | 依赖线被双击时会触发该事件 |
| task-link-remove |  | { linkItem, fromRow, toRow, $gantt, $event } |  | ExtendGanttChart@4.0.2 | 依赖线被双击删除时会触发该事件 |

### vxe-gantt Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| getEl() | HTMLDivElement |  |  |  | 获取容器元素 |
| loadData(data) | Promise<any> | data: array |  |  | 加载数据（对于表格数据需要重载、局部递增场景下可能会用到） |
| reloadData(data) | Promise<any> | data: array |  |  | 加载数据并清除所有状态（对于表格数据需要重载、局部更新被修改的数据） |
| updateData() | Promise<any> |  |  |  | 手动处理数据，用于手动排序与筛选（对于手动更改了排序、筛选...等条件后需要重新处理数据时可能会用到） |
| setRow(rows, record) | Promise<any> | rows: Row \| Row[], record: object |  |  | 修改行数据 |
| reloadRow(rows, record, field) | Promise<any> | rows: Row \| Row[], record: object, field?: string |  |  | 修改行数据并恢复到初始状态，比如编辑之后需要修改成未编辑状态。仅用于修改的数据，对新增的临时数据无效（对于行数据需要局部更改的场景中可能会用到） |
| reloadRowExpand(row) | Promise<any> | rows: Row |  |  | 重新懒加载展开行，并展开内容 |
| reloadTreeExpand(row, autoExpand) | Promise<any> | rows: Row, autoExpand?: boolean |  |  | 重新懒加载树节点，并展开该节点 |
| loadColumn(columns) | Promise<any> | columns: array |  |  | 加载列配置（对于表格列需要重载、局部递增场景下可能会用到） |
| reloadColumn(columns) | Promise<any> | columns: array |  |  | 加载列配置并恢复到初始状态（对于表格列需要重载、局部递增场景下可能会用到） |
| refreshColumn() | Promise<any> |  |  |  | 刷新列配置（对于动态修改属性、显示/隐藏列等场景下可能会用到） |
| createRow(records) | Promise<row\|rows> | records: object \| array |  |  | 创建 Row\|Rows 对象（对于某些特殊场景需要对数据进行手动插入时可能会用到） |
| createData(records) | Promise<Array> | records: array |  |  | 创建 data 对象（对于某些特殊场景可能会用到，会自动对数据的字段名进行检测，如果不存在就自动定义） |
| insert(records) | Promise<{row, rows}> | records?: object \| Array<object> |  |  | 往表格插入临时数据，从第一行插入一行或多行新数据 |
| insertAt(records, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, targetRowOrRowid?: string \| Row \| -1 \| 0 |  |  | 往表格插入临时数据，从指定位置插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| insertNextAt(records, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, targetRowOrRowid?: string \| Row \| -1 \| 0 |  |  | 往表格插入临时数据，从指定位置的下一行插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| insertChild(records, parentRowOrParentId) | Promise<{row, rows}> | records: object \| Array<object>, parentRowOrParentId: string \| Row |  |  | 用于树结构，往指定节点插入子级临时数据，从子级的第一行新增一行或多行新数据 |
| insertChildAt(records, parentRowOrParentId, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, parentRowOrParentId: string \| Row, targetRowOrRowid: string \| Row |  |  | 用于树结构，往指定节点插入子级临时数据 |
| insertChildNextAt(records, parentRowOrParentId, targetRowOrRowid) | Promise<{row, rows}> | records: object \| Array<object>, parentRowOrParentId: string \| Row, targetRowOrRowid: string \| Row |  |  | 与 insertChildAt 行为一致，区别就是会插入指定目标子级的到下一行 |
| revertData(rows, field) | Promise<any> | rows: Row \| Array<Row>, field?: string |  |  | 只对 keep-source 开启有效，还原指定行 row 或者整个表格的数据 |
| remove(rows) | Promise<{row, rows}> | rows: Row \| Array<Row> |  |  | 删除指定行数据，指定 row 或 [row, ...] 删除多条数据，如果为空则删除所有数据 |
| removeCheckboxRow() | Promise<{row, rows}> |  |  |  | 删除复选框选中的行数据 |
| removeRadioRow() | Promise<{row, rows}> |  |  |  | 删除单选框选中的行数据 |
| removeCurrentRow() | Promise<{row, rows}> |  |  |  | 删除当前行选中的行数据 |
| removeInsertRow() | Promise<{row, rows}> |  |  |  | 删除新增的临时数据 |
| removeMergeCells(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  |  | 取消单元格的临时合并状态，如果为数组，则取消多个合并 |
| removeMergeHeaderCells(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  |  |  |
| removeMergeFooterCells(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  |  |  |
| removeMergeFooterItems(merges) | Promise<merges> | merges: {row: Row, col: ColumnInfo} \| {row: Row, col: ColumnInfo}[] |  |  | 取消表尾的临时合并状态，如果为数组，则取消多个合并 |
| getParams() | any |  |  |  | 获取自定义的 params 属性 |
| getRowSeq(row) | string \| number | row: Row |  |  | 根据 row 获取行的序号 |
| getRowIndex(row) | number | row: Row |  |  | 根据 row 获取相对于 data 中的索引 |
| getVTRowIndex(row) | number | row: Row |  |  | 根据 row 获取相对于当前数据中的索引 |
| getVMRowIndex(row) | number | row: Row |  |  | 根据 row 获取渲染中的虚拟索引 |
| getTreeRowChildren(rowOrRowid) | any[] | rowOrRowid: string \| Row |  |  | 只对 tree-config 有效，用于树形结构，获取指定行的子级 |
| getTreeRowLevel(rowOrRowid) | any | rowOrRowid: string \| Row |  |  |  |
| getTreeParentRow(rowOrRowid) | number | rowOrRowid: string \| Row |  |  | 只对 tree-config 有效，用于树形结构，获取指定行的层级 |
| getRowNode(tr) | {item, items, index, parent} | tr: Element |  |  | 根据 tr 元素获取对应的 row 信息 |
| getColumns() | Array |  |  |  | 获取表格的可视的列 |
| getColid(column) | String | column: ColumnConfig |  |  | 根据列获取列的唯一主键 |
| getColumnById(colid) | Column | colid: string |  |  | 根据列的唯一主键获取列 |
| getColumnByField(field) | Column | field: string |  |  | 根据列的字段名获取列 |
| getParentColumn(field) | Column | field: string |  |  | 如果存在，获取父级列 |
| getTableColumn() | {collectColumn, fullColumn, visibleColumn, tableColumn} |  |  |  | 获取当前表格的列（收集到的全量列、全量表头列、处理条件之后的全量表头列、当前渲染中的表头列） |
| getFullColumns() | Column[] |  |  |  | 获取表格的全量列 |
| getColumnIndex(column) | number | column: ColumnConfig |  |  | 根据 column 获取相对于 columns 中的索引 |
| getVMColumnIndex(column) | number | column |  |  | 根据 column 获取渲染中的虚拟索引 |
| getVTColumnIndex(column) | number | column |  |  | 根据 column 获取相对于当前表格列中的索引（分组表头可能会用到） |
| getColumnNode(cell) | {item, items, index, parent} | cell: HTMLTableDataCellElement \| HTMLTableHeaderCellElement |  |  | 根据 th/td 元素获取对应的 column 信息 |
| getSortColumns() | any[] |  |  |  | 获取当前排序的所有列信息 |
| getCheckedFilters() | any[] |  |  |  | 获取当前筛选的所有列信息 |
| getCellElement(row, fieldOrColumn) | HTMLTableDataCellElement \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  |  | 获取单元格对应的 TD 元素，如果是非可视区，则需要先滚动到可视区后再进行获取 |
| getCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  |  | 获取单元格的显示值，支持 formatter（除了插槽之外） |
| updateCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  |  |  |
| clearFormatterCache() | Promiae<void> |  |  |  |  |
| getHeaderCellLabel(fieldOrColumn) | string | fieldOrColumn?: string \| ColumnInfo |  |  |  |
| updateHeaderCellLabel(fieldOrColumn) | string | fieldOrColumn?: string \| ColumnInfo |  |  |  |
| clearHeaderFormatterCache() | Promiae<void> |  |  |  |  |
| getFooterCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  |  | 获取表尾单元格的显示值，支持 footer-formatter（除了插槽之外） |
| updateFooterCellLabel(row, fieldOrColumn) | string \| number \| null | row: any, fieldOrColumn?: string \| ColumnInfo |  |  |  |
| clearFooterFormatterCache() | Promiae<void> |  |  |  |  |
| effectCellData(row, column, options) | VxeTableDefines.CellCacheResultObj | row: any, column: VxeTableDefines.ColumnInfo, options: VxeTableDefines.CellCacheHandleOptions |  |  |  |
| getTableData() | {fullData, visibleData, tableData, footerData} |  |  |  | 获取当前表格的数据（完整的全量表体数据、处理条件之后的全量表体数据、当前渲染中的表体数据、当前渲染中的表尾数据） |
| getFullData() | any[] |  |  |  | 获取完整的全量表体数据，如果是 tree-config 则返回带层级的树结构 |
| getRowById(rowid) | String | rowid: string |  |  | 根据行的唯一主键获取行（需要 row-config.keyField） |
| getRowid(row) | Row | row: Row |  |  | 根据行获取行的唯一主键（需要 row-config.keyField） |
| getData(rowIndex) | Array | rowIndex?: number |  |  | 获取数据，和 data 的行为一致，也可以指定索引获取数据 |
| getRecordset() | {insertRecords, removeRecords, updateRecords} |  |  |  | 获取表格数据集（获取插入、删除、更改的数据，对于增删改查表格非常方便） |
| getInsertRecords() | Array |  |  |  | 用于 edit-config，获取插入的临时数据 |
| getRemoveRecords() | Array |  |  |  | 获取已删除的数据 |
| getUpdateRecords() | Array |  |  |  | 只对 keep-source 开启有效，获取已修改的数据 |
| getUpdateCells() | Array<{row,field,newValue,oldValue}> |  |  |  | 只对 keep-source 开启有效，获取已修改的单元格 |
| getMergeCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  |  | 获取临时合并的单元格 |
| getMergeHeaderCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  |  |  |
| getMergeFooterCells() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  |  |  |
| getMergeFooterItems() | Array<{row: any, col: ColumnInfo, rowspan: number, colspan: number}> |  |  |  | 获取临时合并的表尾 |
| getCurrentColumn() | ColumnConfig |  |  |  | 用于 column-config.isCurrent，获取当前列 |
| getCurrentRecord(isFull) | Row | isFull?: boolean |  |  | 用于 row-config.isCurrent，获取高亮的当前行数据 |
| getRadioRecord(isFull) | Row | isFull?: boolean |  |  | 用于 type=radio，获取当前已选中的行数据，包含当前列表（如果 isFull=true 包含完整列表） |
| getRadioReserveRecord(isFull) | Row | isFull?: boolean |  |  | 用于 radio-config.reserve，获取已保留选中的行数据，不包含当前列表（如果 isFull=true 不包含完整列表） |
| getCheckboxRecords(isFull) | Array<Row> | isFull?: boolean |  |  | 用于 type=checkbox，获取当前已选中的行数据，包含当前列表（如果 isFull=true 包含完整列表） |
| getCheckboxReserveRecords(isFull) | Array<Row> | isFull?: boolean |  |  | 用于 checkbox-config.reserve，获取已保留选中的行数据，不包含当前列表（如果 isFull=true 不包含完整列表） |
| getCheckboxIndeterminateRecords(isFull) | Array<Row> | isFull?: boolean |  |  | 用于 tree-config 和 type=checkbox，获取半选状态的行数据，包含当前列表（如果 isFull=true 包含完整列表） |
| getPendingRecords() | Array<Row> |  |  |  | 获取被标记为删除状态的数据 |
| getRowExpandRecords() | Array<Row> |  |  |  | 用于 expand-config，用于展开行，获取已展开的行数据 |
| getTreeExpandRecords() | Array<Row> |  |  |  | 用于 tree-config，用于树表格，获取已展开的节点（注意，即使父节点被收起，只要该节点还处于展开状态都能获取到） |
| getEditCell() | { row, column } |  |  |  | 用于 edit-config，获取已激活编辑的单元格信息 |
| getSelectedCell() | { row, column } |  |  |  | 用于 mouse-config.selected，获取选中的单元格信息 |
| getCellAreas() | Array<{cols: ColumnConfig[], rows: any[]}> |  |  |  | 如果功能被支持，用于 mouse-config.area，用于获取鼠标选择的所有区域 |
| getActiveCellArea() | {column: ColumnConfig, row: any} |  |  |  | 如果功能被支持，用于 mouse-config.area，用于获取区域中的活动单元格 |
| getRowGroups() | { field }[] |  |  |  |  |
| getRowGroupFields() | string[] |  |  |  |  |
| getAggregateContentByRow(row) | any[] | row: any |  |  |  |
| getAggregateRowChildren(row) | any[] | row: any |  |  |  |
| refreshAggregateCalcValues() | Promise<any> |  |  |  |  |
| updateCellAreas() |  |  |  |  | 如果功能被支持，用于 mouse-config.area，更新已选区域的单元格样式 |
| getCopyCellArea() | VxeTableExtendCellAreaDefines.MouseCellArea[] |  |  |  | 如果功能被支持，用于 mouse-config.area，用于获取被标记为复制状态的所有区域 |
| getScroll() | { virtualX, virtualY, scrollTop, scrollLeft } |  |  |  | 获取表格的滚动状态 |
| getScrollData() | { virtualX, virtualY, scrollTop, scrollLeft, scrollbarHeight, scrollbarWidth, scrollHeight, scrollWidth, clientHeight, clientWidth } |  |  |  | 获取表格的滚动数据 |
| isEditByRow(row) | boolean | row |  |  | 用于 edit-config，判断行是否为激活编辑状态 |
| isInsertByRow(row) | boolean | row: Row |  |  | 用于 edit-config，判断行是否为插入的临时数据 |
| isUpdateByRow(row, field) | boolean | row: Row, field?: string |  |  | 只对 keep-source 开启有效，判断行数据是否发生改变 |
| isAllCheckboxChecked() | boolean |  |  |  | 用于 type=checkbox，判断列头复选框是否被选中 |
| isAllCheckboxIndeterminate() | boolean |  |  |  | 用于 type=checkbox，判断列头复选框是否被半选 |
| isCheckedByCheckboxRow(row) | boolean | row: Row |  |  | 用于 type=checkbox，判断复选行数据是否勾选 |
| isCheckedByCheckboxRowKey(key) | boolean | key: string |  |  | 用于 type=checkbox，判断复选行数据是否勾选 |
| isIndeterminateByCheckboxRow(row) | boolean | row: Row |  |  | 用于 type=checkbox，判断复选行数据是否半选 |
| isIndeterminateByCheckboxRowKey(key) | boolean | key: string |  |  | 用于 type=checkbox，判断复选行数据是否半选 |
| isCheckedByRadioRow(row) | boolean | row: Row |  |  | 用于 type=radio，判断单选行数据是否勾选 |
| isCheckedByRadioRowKey(key) | boolean | key: string |  |  | 用于 type=radio，判断单选行数据是否勾选 |
| isPendingByRow(row) | boolean | row: Row |  |  | 判断指定行是否被标记为删除状态 |
| isAggregateExpandByRow(row) | boolean | row |  |  |  |
| isAggregateRecord(row) | boolean | row |  |  |  |
| isRowExpandByRow(row) | boolean | row |  |  | 用于 expand-config，判断行是否为展开状态 |
| isRowExpandLoaded(row) | boolean | row |  |  | 用于 expand-config.lazy，用于懒加载展开行，判断展开行是否懒加载完成 |
| isTreeExpandByRow(row) | boolean | row: Row |  |  | 用于 tree-config，判断行是否为树形节点展开状态 |
| isTreeExpandLoaded(row) | boolean | row: Row |  |  | 用于 tree-config.lazy，用于懒加载树表格，判断树节点是否懒加载完成 |
| isFilter(fieldOrColumn) | boolean | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo |  |  | 判断指定列是否为筛选状态，如果为空则判断所有列 |
| isActiveFilterByColumn(fieldOrColumn) | boolean | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo |  |  | 判断指定列是否为筛选状态，如果为空则判断所有列 |
| updateFilterOptionStatus(option, checked) | Promise<void> | option: any, checked: boolean |  |  | 将筛选指定的选项设置为选中状态，配合 updateData 可以自定义筛选逻辑 |
| setFilter(fieldOrColumn, options, update) | Promise<void> | fieldOrColumn: string \| VxeTableDefines.ColumnInfo, options: VxeColumnPropTypes.Filters, update?: boolean |  |  | 用于 filters，修改筛选列的选项（在筛选条件更新之后可以调用 updateData 函数处理表格数据） |
| setFilterByEvent(event, fieldOrColumn, options) | Promise<void> | event: Event, fieldOrColumn: string \| VxeTableDefines.ColumnInfo, options: VxeColumnPropTypes.Filters |  |  |  |
| openFilter(fieldOrColumn) | Promise<void> | fieldOrColumn: string \| ColumnInfo |  |  | 用于 column.filters，手动弹出筛选面板 |
| getCustomStoreData() | VxeTableDefines.CustomStoreData |  |  |  | 用于 custom-config，用于获取个性化列设置信息，用于服务端保持 |
| setCustomStoreData(storeData) | Promise<void> | storeData: VxeTableDefines.CustomStoreData |  |  |  |
| getCustomVisible() | boolean |  |  |  |  |
| toggleCustom() | Promise<void> |  |  |  | 用于 custom-config，手动切换个性化列面板打开与关闭 |
| openCustom() | Promise<any> |  |  |  | 用于 custom-config，手动打开个性化列面板 |
| closeCustom() | Promise<any> |  |  |  | 用于 custom-config，手动关闭个性化列面板 |
| cancelCustom() | Promise<any> |  |  |  | 用于 custom-config，手动取消个性化列操作 |
| saveCustom() | Promise<any> |  |  |  | 用于 custom-config，手动保存个性化列操作 |
| resetCustom(options) | Promise<any> | options: boolean \| object |  |  | 用于 custom-config，重置个性化列操作 支持只重置指定的操作（列可视、列宽、冻结列、列顺序） |
| resetCustom(options).visible | boolean | true |  |  | 是否重置可视列状态 |
| resetCustom(options).resizable | boolean | false |  |  | 是否重置列宽拖动状态 |
| resetCustom(options).fixed | boolean | false |  |  | 是否重置冻结列状态 |
| resetCustom(options).order | boolean | false |  |  | 是否重置排序状态 |
| toggleCustomAllCheckbox() | Promise<any> |  |  |  | 用于 custom-config，手动切换个性化列全选状态 |
| setCustomAllCheckbox(checked) | Promise<any> | checked: boolean |  |  | 用于 custom-config，手动设置个性化列全选状态 |
| setEditRow(row, fieldOrColumn) | Promise<any> | row: Row, fieldOrColumn?: string \| VxeTableDefines.ColumnInfo |  |  | 用于 edit-config，激活行编辑并激活第一个单元格；默认激活第一列，可以指定列 fieldOrColumn |
| setEditCell(row, fieldOrColumn) | Promise<any> | row: Row, fieldOrColumn: string \| VxeTableDefines.ColumnInfo |  |  | 用于 edit-config，激活单元格编辑 |
| setSelectCell(row, fieldOrColumn) | Promise<any> | row: Row, fieldOrColumn: string \| VxeTableDefines.ColumnInfo |  |  | 用于 mouse-config.selected，选中指定的单元格 |
| setCellAreas(areaConfigs, activeArea) | Promise<any> | areaConfigs: CellAreaConfig[], activeArea?: { area?: CellAreaConfig, row: Row, column: ColumnInfo } |  |  | 如果功能被支持，用于 mouse-config.area，选择指定区域的单元格（示例：setCellAreas([{ startRow, endRow, startColumn, endColumn }])） |
| setMergeCells(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  |  | 临时合并单元格，如果为数组则合并多个 |
| setMergeHeaderCells(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  |  |  |
| setMergeFooterCells(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  |  |  |
| setMergeFooterItems(merges) | Promise<any> | merges: VxeTableDefines.MergeOptions \| VxeTableDefines.MergeOptions[] |  |  | 临时合并表尾，如果为数组则合并多个 |
| setRowGroupExpand(rows, expanded) | Promise<any> | rows: Row \| Array<Row>, expanded: boolean |  |  |  |
| setRowGroupExpandByField(groupFields, expanded) | Promise<any> | groupFields: string \| string[], expanded: boolean |  |  |  |
| setAllRowGroupExpand(expanded) | Promise<any> | expanded: boolean |  |  |  |
| setRowGroups(fieldOrColumns) | Promise<any> | fieldOrColumns: string \| string[] \| VxeTableDefines.ColumnInfo \| VxeTableDefines.ColumnInfo[] |  |  |  |
| setRowExpand(rows, expanded) | Promise<any> | rows: Row \| Array<Row>, expanded: boolean |  |  | 用于 expand-config，设置展开行，二个参数设置这一行展开与否 |
| setAllRowExpand(expanded) | Promise<any> | expanded: boolean |  |  | 用于 expand-config，设置所有行的展开与否（如果是关闭所有行，可以使用 clearRowExpand 快速清除） |
| setTreeExpand(rows, expanded) | Promise<any> | rows: Row \| Array<Row>, expanded: boolean |  |  | 用于 tree-config，设置展开树形节点，二个参数设置这一行展开与否 |
| setAllTreeExpand(expanded) | Promise<any> | expanded: boolean |  |  | 用于 tree-config，设置所有树节点的展开与否（如果是关闭所有树节点，可以使用 clearTreeExpand 快速清除） |
| setCurrentRow(row) | Promise<any> | row: Row |  |  | 用于 row-config.isCurrent，设置指定行为高亮状态 |
| setCurrentColumn(fieldOrColumn) | Promise<any> | fieldOrColumn: string \| VxeTableDefines.ColumnInfo |  |  | 用于 column-config.isCurrent，设置某列行为高亮状态 |
| setRadioRow(row) | Promise<any> | row: any |  |  | 用于 type=radio 单选框，设置指定行为选中状态 |
| setRadioRowKey(key) | Promise<any> | key: string |  |  | 用于 type=radio 单选框，设置指定行为选中状态 |
| setPendingRow(row) | Promise<any> | row: Row |  |  | 设置指定行为删除状态 |
| setCheckboxRow(rows, checked) | Promise<any> | rows: Row \| Array<Row>, checked: boolean \| { checked: boolean, force: boolean } |  |  | 用于 type=checkbox 复选框，设置行为选中状态，第二个参数为选中与否 |
| setCheckboxRowKey(keys, checked) | Promise<any> | keys: string \| string[], checked: boolean |  |  | 用于 type=checkbox 复选框，设置行为选中状态，第二个参数为选中与否 |
| setCheckboxRowByKey(keys, checked) | Promise<any> | keys: string \| string[], checked: boolean \| { checked: boolean, force: boolean } |  |  | 用于 type=checkbox 复选框，设置行为选中状态，第二个参数为选中与否 |
| setAllCheckboxRow(checked) | Promise<any> | checked: boolean \| { checked: boolean, force: boolean } |  |  | 用于 type=checkbox，设置所有行的选中状态 |
| toggleCheckboxRow(row, options) | Promise<any> | row: Row, options?: { force: boolean } |  |  | 用于 type=checkbox，切换某一行的选中状态 |
| toggleAllCheckboxRow(options) | Promise<any> | options?: { force: boolean } |  |  | 用于 type=checkbox，切换所有行的选中状态 |
| togglePendingRow() | Promise<any> |  |  |  | 切换与取消标记为删除状态 |
| toggleRowExpand(row) | Promise<any> | row: Row |  |  | 用于 type=expand，切换展开行的状态 |
| toggleTreeExpand(row) | Promise<any> | row: Row |  |  | 用于 tree-config，切换展开树形节点的状态 |
| clearMergeCells() | Promise<any> |  |  |  | 手动清除临时合并的单元格 |
| clearMergeHeaderCells() | Promise<any> |  |  |  |  |
| clearMergeFooterCells() | Promise<any> |  |  |  |  |
| clearMergeFooterItems() | Promise<any> |  |  |  | 手动清除临时合并的表尾 |
| clearCurrentRow() | Promise<any> |  |  |  | 用于 row-config.isCurrent，手动清空当前高亮的状态 |
| clearCurrentColumn() | Promise<any> |  |  |  | 用于 column-config.isCurrent，手动清空当前高亮的状态 |
| clearRadioRow() | Promise<any> |  |  |  | 用于 type=radio，手动清空用户的选择 |
| clearRadioReserve() | Promise<any> |  |  |  | 用于 radio-config.reserve，手动清空用户保留选中的行数据 |
| clearCheckboxRow() | Promise<any> |  |  |  | 用于 type=checkbox，手动清空用户的选择 |
| clearCheckboxReserve() | Promise<any> |  |  |  | 用于 checkbox-config.reserve，手动清空用户保留选中的行数据 |
| clearPendingRow() | Promise<any> |  |  |  | 手动清空被标记为删除状态数据，还原成正常状态 |
| clearRowGroupExpand() | Promise<any> |  |  |  |  |
| clearRowGroups() | Promise<any> |  |  |  |  |
| clearRowExpand() | Promise<any> |  |  |  | 用于 type=expand，手动清空展开行状态，数据会恢复成未展开的状态 |
| clearRowExpandLoaded(row) | Promise<any> | row: any |  |  | 用于 expand-config.lazy，手动清空懒加载展开行的状态，数据会恢复成未展开的状态，当再次展开时会重新加载 |
| clearTreeExpand() | Promise<any> |  |  |  | 用于 tree-config，手动清空树形节点的展开状态，数据会恢复成未展开的状态 |
| clearTreeExpandLoaded(rows) | Promise<any> | rows: any \| any[] |  |  | 用于 tree-config.lazy，手动清空懒加载树节点的状态，数据会恢复成未展开的状态，当再次展开时会重新加载 |
| clearSort(fieldOrColumn) | Promise<any> | fieldOrColumn?: string \| ColumnConfig |  |  | 手动清空排序条件，数据会恢复成未排序的状态 |
| clearSortByEvent(event, fieldOrColumn) | Promise<any> | event: Event, fieldOrColumn?: string \| ColumnConfig |  |  |  |
| clearFilter(fieldOrColumn) | Promise<any> | fieldOrColumn?: string \| ColumnConfig |  |  | 手动清空筛选条件（如果不传 column 则清空所有筛选条件），数据会恢复成未筛选的状态 |
| clearFilterByEvent(event, fieldOrColumn) | Promise<any> | event: Event, fieldOrColumn?: string \| ColumnConfig |  |  |  |
| clearSelected() | Promise<any> |  |  |  | 手动清除单元格选中状态 |
| clearEdit() | Promise<any> |  |  |  | 手动清除单元格激活状态 |
| clearCellAreas(area) | Promise<any> | area?: any |  |  | 如果功能被支持，用于 mouse-config.area，用于清除鼠标选择的区域，可以指定清除的区域 |
| clearCopyCellArea() | Promise<any> |  |  |  | 如果功能被支持，用于 mouse-config.area，手动清除标记为复制粘贴的区域 |
| clearData(rows, field) | Promise<any> | rows?: Row \| Array<Row>, field?: string |  |  | 手动清空单元格内容，如果不创参数，则清空整个表格内容，如果传了行则清空指定行内容，如果传了指定字段，则清空该字段内容 |
| clearScroll() | Promise<any> |  |  |  | 手动清除滚动相关信息，还原到初始状态 |
| clearValidate() | Promise<any> |  |  |  | 手动清除校验 |
| clearAll() | Promise<any> |  |  |  | 手动清除表格所有选项，还原到初始状态（对于增删改查的场景中可能会用到，比如在数据保存之后清除表格缓存） |
| resetFilter() | Promise<any> | fieldOrColumn: string \| ColumnConfig |  |  | 手动重置指定列的筛选面板选项 |
| resetFilterByEvent(event) | Promise<any> | event: Event, fieldOrColumn: string \| ColumnConfig |  |  | 区别就是会触发 filter-change 事件 |
| resetFilterPanel() | Promise<any> |  |  |  | 只能在筛选面板中使用，手动重置筛选面板选项 |
| resetFilterPanelByEvent(event) | Promise<any> | event: Event |  |  | 区别就是会触发 filter-change 事件 |
| saveFilter(fieldOrColumn) | Promise<any> | fieldOrColumn: string \| ColumnConfig |  |  | 手动保存指定列的筛选面板选项 |
| saveFilterByEvent(event, fieldOrColumn) | Promise<any> | event: Event, fieldOrColumn: string \| ColumnConfig |  |  | 区别就是会触发 filter-change 事件 |
| saveFilterPanel() | Promise<any> |  |  |  | 只能在筛选面板中使用，手动保存筛选面板选项 |
| saveFilterPanelByEvent(event) | Promise<any> | event: Event |  |  | 区别就是会触发 filter-change 事件 |
| closeFilter() | Promise<any> |  |  |  | 手动关闭筛选面板 |
| closeTooltip() | Promise<any> |  |  |  | 手动关闭 tooltip 提示 |
| closeMenu() | Promise<any> |  |  |  | 手动关闭右键菜单 |
| closeFNR() | Promise<any> |  |  |  | 手动关闭查找与替换窗口 |
| updateFooter() | Promise<any> |  |  |  | 手动更新表尾（对于某些需要频繁更新的场景下可能会用到） |
| updateStatus(slotParams) | Promise<any> | slotParams: { row, column } |  |  | 更新单元格状态（当使用自定义渲染时可能会用到） |
| setColumnFixed(fieldOrColumns, fixed) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[], fixed: string |  |  | 设置指定列为冻结列 |
| clearColumnFixed(fieldOrColumns) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[] |  |  | 取消指定的冻结列 |
| hideColumn(fieldOrColumns) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[] |  |  | 隐藏指定列 |
| showColumn(fieldOrColumns) | Promise<any> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[] |  |  | 显示指定列 |
| setColumnWidth(fieldOrColumns, width) | Promise<{ status }> | fieldOrColumn: string \| ColumnConfig \| string[] \| ColumnConfig[], width: number \| string | px, % |  | 设置列宽 |
| getColumnWidth(fieldOrColumns) | number | fieldOrColumn:  string \| ColumnConfig |  |  | 获取列宽 |
| setRowHeight(rowOrId, height) | Promise<{ status }> | rowOrId: string \| any \| string[] \| any[], height: number \| string | px, % |  | 设置行高 |
| getRowHeight(rowOrId) | number | rowOrId: string \| any |  |  | 获取行高 |
| setRowHeightConf(heightConf) | Promise<{ status }> | heightConf: Record<string, number> |  |  | 批量设置行高 |
| getRowHeightConf(isFull) | Record<string, number> | isFull?: boolean |  |  | 批量获取行高 |
| recalcRowHeight() | Promise<void> |  |  |  |  |
| moveColumnTo(fieldOrColumn, targetFieldOrColumn, options) | Promise<{ status }> | fieldOrColumn: string \| ColumnConfig, targetFieldOrColumn: string \| ColumnConfig, options?: { isCrossDrag?: boolean, dragToChild?: boolean, dragPos?: "left" } |  |  | 移动列到指定列的位置 |
| moveRowTo(rowidOrRow, targetRowidOrRow, options) | Promise<{ status }> | rowidOrRow: Row, targetRowidOrRow: Row, options?: { isCrossDrag?: boolean, dragToChild?: boolean, dragPos?: "top" } |  |  | 移动行到指定行的位置 |
| scrollTo(x, y) | Promise<any> | x: { top, left } \| number \| null, y?: number |  |  | 如果有滚动条，则滚动到对应的位置 |
| scrollToRow(rowOrRowid, fieldOrColumn, options) | Promise<any> | rowOrRowid: Row \| string \| number, fieldOrColumn?: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToRowConfig |  |  | 如果有滚动条，则滚动到对应的行（对于某些特定的场景可能会用到，比如定位到某一行） |
| scrollToStartRow(fieldOrColumn, options) | Promise<any> | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToRowConfig |  |  | 如果有滚动条，则滚动到第一行 |
| scrollToEndRow(fieldOrColumn, options) | Promise<any> | fieldOrColumn?: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToRowConfig |  |  | 如果有滚动条，则滚动到最后一行 |
| scrollToColumn(fieldOrColumn, options) | Promise<any> | fieldOrColumn: string \| VxeTableDefines.ColumnInfo, options?: VxeTableDefines.ScrollToColumnConfig |  |  | 如果有滚动条，则滚动到对应的列（对于某些特定的场景可能会用到，比如定位到某一列） |
| scrollToStartColumn(options) | Promise<any> | options?: VxeTableDefines.ScrollToColumnConfig |  |  | 如果有滚动条，则滚动到第一列 |
| scrollToEndColumn(options) | Promise<any> | options?: VxeTableDefines.ScrollToColumnConfig |  |  | 如果有滚动条，则滚动到最后一列 |
| sort(sortConfs, order) | Promise<any> | sortConfs: string \| { field: string \| ColumnInfo, order: 'desc' \| 'asc' \| null } \| { field: string \| ColumnInfo, order?: 'desc' \| 'asc' \| null }[], order?: 'desc' \| 'asc' \| null |  |  | 手动对表格进行排序（如果 order 为空则自动切换排序） |
| setSort(sortConfs, update) | Promise<any> | sortConfs: { field: string \| ColumnInfo, order: 'desc' \| 'asc' \| null } \| { field: string \| ColumnInfo, order?: 'desc' \| 'asc' \| null }[], update?: boolean |  |  | 手动对表格进行排序，如果 update=true 则同时更新数据，否则只改变排序状态 |
| setSortByEvent(event, sortConfs) | Promise<any> | event: Event, sortConfs: { field: string \| ColumnInfo, order: 'desc' \| 'asc' \| null } \| { field: string \| ColumnInfo, order?: 'desc' \| 'asc' \| null }[] |  |  |  |
| isSort(fieldOrColumn) | boolean | fieldOrColumn?: string \| ColumnInfo |  |  | 判断指定列是否为排序状态，如果为空则判断所有列 |
| recalculate(refull) | Promise<any> | refull?: boolean |  |  | 重新计算表格，如果传 true 则进行完整计算（对于某些特殊场景可能会用到，比如隐藏的表格、重新计算列宽...等） |
| refreshScroll() | Promise<any> |  |  |  | 刷新滚动操作，手动同步滚动相关位置（对于某些特殊的操作，比如滚动条错位、固定列不同步） |
| validate(rows) | Promise<ErrMap> | rows?: boolean \| Row \| Row[] |  |  | 快速校验，如果存在记录不通过的记录，则返回不再继续校验（异步校验除外）；如果第一个参数为 true 则校验当前表格数据，如果指定 row 或 rows 则校验指定行或多行，如果不指定数据，则默认只校验临时变动的数据，例如新增或修改 |
| fullValidate(rows) | Promise<ErrMap> | rows?: boolean \| Row \| Row[] \| |  |  | 完整校验，和 validate 的区别就是默认校验当前表格数据并且给有效数据中的每一行进行校验 |
| validateField(rows, fieldOrColumns) | Promise<ErrMap> | rows?: boolean \| Row \| Row[], fieldOrColumns: string \| ColumnInfo \| string[] \| ColumnInfo[] |  |  |  |
| fullValidateField(rows, fieldOrColumns) | Promise<ErrMap> | rows?: boolean \| Row \| Row[] \|, fieldOrColumns: string \| ColumnInfo \| string[] \| ColumnInfo[] |  |  |  |
| exportData(options) | Promise<any> | options: object |  |  | 将表格数据导出（树结构和虚拟滚动只允许导出数据源） |
| exportData(options).filename | string \| (({ options, $table }) => string) |  |  |  | 文件名 |
| exportData(options).sheetName | string \| (({ options, $table }) => string) |  |  |  | 表名（只对支持的文档类型有效） |
| exportData(options).type | string | csv | csv, html, xml, txt |  | 文件类型 |
| exportData(options).types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |
| exportData(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| exportData(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| exportData(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| exportData(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| exportData(options).isHeader | boolean | true |  |  | 是否需要表头 |
| exportData(options).isTitle | boolean | true |  |  | 是否显示列标题 |
| exportData(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| exportData(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| exportData(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| exportData(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| exportData(options).isTreeAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有树层级 |
| exportData(options).isRowGroupAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有分组层级 |
| exportData(options).download | boolean | true |  |  | 是否马上下载，如果设置为 false 则通过返回结果为内容的 Promise |
| exportData(options).data | any[] |  |  |  | 指定数据 |
| exportData(options).columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| exportData(options).extraFields | string[] |  |  |  |  |
| exportData(options).includeFields | string[] |  |  |  | 用于指定哪些列 |
| exportData(options).excludeFields | string[] |  |  |  | 用于排除指定列 |
| exportData(options).checkMethod | ({ column }) => boolean |  |  |  | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| exportData(options).columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| exportData(options).dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| exportData(options).footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| exportData(options).remote | boolean | false |  |  | 是否服务端导出 |
| exportData(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| exportData(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| exportData(options).sheetMethod | ({ options, workbook, worksheet }) => void |  |  |  | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |
| exportData(options).exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |
| exportData(options).beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |
| exportData(options).afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |
| exportData(options).params | any |  |  |  |  |
| exportData(options).slots |  |  |  |  |  |
| exportData(options).slots.top |  | { options, params } |  |  |  |
| exportData(options).slots.bottom |  | { options, params } |  |  |  |
| exportData(options).slots.footer |  | { options, params } |  |  |  |
| exportData(options).slots.parameter |  | { options, params } |  |  |  |
| exportData(options).slots.default |  | { options, params } |  |  |  |
| openExport(options) | Promise<any> | options: object |  |  | 打开高级导出（只对 export-config 启用后有效） |
| openExport(options).filename | string \| (({ options, $table }) => string) |  |  |  | 文件名 |
| openExport(options).sheetName | string \| (({ options, $table }) => string) |  |  |  | 表名（只对支持的文档类型有效） |
| openExport(options).type | string | csv | csv, html, xml, txt |  | 文件类型 |
| openExport(options).types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |
| openExport(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| openExport(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| openExport(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| openExport(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| openExport(options).isHeader | boolean | true |  |  | 是否需要表头 |
| openExport(options).isTitle | boolean | true |  |  | 是否显示列标题 |
| openExport(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| openExport(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| openExport(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| openExport(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| openExport(options).isTreeAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有树层级 |
| openExport(options).isRowGroupAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有分组层级 |
| openExport(options).extraFields | string[] |  |  |  |  |
| openExport(options).includeFields | string[] |  |  |  | 用于指定哪些列 |
| openExport(options).excludeFields | string[] |  |  |  | 用于排除指定列 |
| openExport(options).checkMethod | ({ column }) => boolean |  |  |  | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| openExport(options).remote | boolean | false |  |  | 是否服务端导出 |
| openExport(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| openExport(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| openExport(options).sheetMethod | ({ options, workbook, worksheet }) => void |  |  |  | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |
| openExport(options).exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |
| openExport(options).beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |
| openExport(options).afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |
| openExport(options).params | any |  |  |  |  |
| openExport(options).slots |  |  |  |  |  |
| openExport(options).slots.top |  | { options, params } |  |  |  |
| openExport(options).slots.bottom |  | { options, params } |  |  |  |
| openExport(options).slots.footer |  | { options, params } |  |  |  |
| openExport(options).slots.parameter |  | { options, params } |  |  |  |
| openExport(options).slots.default |  | { options, params } |  |  |  |
| closeExport() | Promise<any> |  |  |  |  |
| importData(options) | Promise<any> | options: object |  |  | 将数据导入表格（只支持基本数据结构） |
| importData(options).mode | string | insertTop | covering, insertBottom, insertTop |  | 导入数据的方式 |
| importData(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| importData(options).types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |
| importData(options).encoding | string | utf-8 |  |  | 导入的文件的编码类型 |
| importData(options).remote | boolean | false |  |  | 是否服务端导入 |
| importData(options).importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |
| importData(options).beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |
| importData(options).afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |
| importData(options).params | any |  |  |  |  |
| importData(options).slots |  |  |  |  |  |
| importData(options).slots.top |  | { options, params } |  |  |  |
| importData(options).slots.bottom |  | { options, params } |  |  |  |
| importData(options).slots.footer |  | { options, params } |  |  |  |
| importData(options).slots.default |  | { options, params } |  |  |  |
| openImport(options) | Promise<any> | options: object |  |  | 打开高级导入（只对 import-config 启用后有效） |
| openImport(options).mode | string | insertTop | covering, insertBottom, insertTop |  | 导入数据的方式 |
| openImport(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| openImport(options).types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |
| openImport(options).encoding | string | utf-8 |  |  | 导入的文件的编码类型 |
| openImport(options).remote | boolean | false |  |  | 是否服务端导入 |
| openImport(options).importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |
| openImport(options).beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |
| openImport(options).afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |
| openImport(options).params | any |  |  |  |  |
| openImport(options).slots |  |  |  |  |  |
| openImport(options).slots.top |  | { options, params } |  |  |  |
| openImport(options).slots.bottom |  | { options, params } |  |  |  |
| openImport(options).slots.footer |  | { options, params } |  |  |  |
| openImport(options).slots.default |  | { options, params } |  |  |  |
| closeImport() | Promise<any> |  |  |  |  |
| print(options) | Promise<any> | options: object |  |  | 打印 |
| print(options).sheetName | string \| (({ options, $table }) => string) |  |  |  | 表名（只对支持的文档类型有效） |
| print(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| print(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| print(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| print(options).isHeader | boolean | true |  |  | 是否需要表头 |
| print(options).isTitle | boolean | true |  |  | 是否显示列标题 |
| print(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| print(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| print(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| print(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| print(options).isTreeAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有树层级 |
| print(options).isRowGroupAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有分组层级 |
| print(options).data | any[] |  |  |  | 指定数据 |
| print(options).columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |
| print(options).extraFields | string[] |  |  |  |  |
| print(options).includeFields | string[] |  |  |  | 用于指定哪些列 |
| print(options).excludeFields | string[] |  |  |  | 用于排除指定列 |
| print(options).checkMethod | ({ column }) => boolean |  |  |  | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| print(options).columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |
| print(options).dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |
| print(options).footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |
| print(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| print(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| print(options).params | any |  |  |  |  |
| print(options).widthMode | string | default | default,auto,scale |  |  |
| print(options).content | string |  |  |  | 自定义打印的内容 |
| print(options).beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| print(options).printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| print(options).afterPrintMethod | ({ content, options }) => string |  |  |  | 该函数会在打印之后触发 |
| openPrint(options) | Promise<any> | options: object |  |  | 打开高级打印（只对 print-config 启用后有效） |
| openPrint(options).sheetName | string \| (({ options, $table }) => string) |  |  |  | 表名（只对支持的文档类型有效） |
| openPrint(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| openPrint(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| openPrint(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| openPrint(options).isHeader | boolean | true |  |  | 是否需要表头 |
| openPrint(options).isTitle | boolean | true |  |  | 是否显示列标题 |
| openPrint(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| openPrint(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| openPrint(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| openPrint(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| openPrint(options).isTreeAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有树层级 |
| openPrint(options).isRowGroupAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有分组层级 |
| openPrint(options).extraFields | string[] |  |  |  |  |
| openPrint(options).includeFields | string[] |  |  |  | 用于指定哪些列 |
| openPrint(options).excludeFields | string[] |  |  |  | 用于排除指定列 |
| openPrint(options).checkMethod | ({ column }) => boolean |  |  |  | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| openPrint(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| openPrint(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| openPrint(options).params | any |  |  |  |  |
| openPrint(options).widthMode | string | default | default,auto,scale |  |  |
| openPrint(options).content | string |  |  |  | 自定义打印的内容 |
| openPrint(options).beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| openPrint(options).printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| openPrint(options).afterPrintMethod | ({ content, options }) => string |  |  |  | 该函数会在打印之后触发 |
| closePrint() | Promise<any> |  |  |  |  |
| getPrintHtml(options) | Promise<{html}> | options: object |  |  | 获取打印的 HTML 标签 |
| getPrintHtml(options).sheetName | string \| (({ options, $table }) => string) |  |  |  | 表名（只对支持的文档类型有效） |
| getPrintHtml(options).mode | string | current | current, selected, all, empty |  | 输出数据的方式 |
| getPrintHtml(options).modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表 |
| getPrintHtml(options).original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |
| getPrintHtml(options).isHeader | boolean | true |  |  | 是否需要表头 |
| getPrintHtml(options).isTitle | boolean | true |  |  | 是否显示列标题 |
| getPrintHtml(options).isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |
| getPrintHtml(options).isFooter | boolean | true |  |  | 是否需要表尾 |
| getPrintHtml(options).isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |
| getPrintHtml(options).isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 |
| getPrintHtml(options).isTreeAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有树层级 |
| getPrintHtml(options).isRowGroupAllExpanded | boolean | false |  |  | 如果存在，则自动展开所有分组层级 |
| getPrintHtml(options).extraFields | string[] |  |  |  |  |
| getPrintHtml(options).includeFields | string[] |  |  |  | 用于指定哪些列 |
| getPrintHtml(options).excludeFields | string[] |  |  |  | 用于排除指定列 |
| getPrintHtml(options).checkMethod | ({ column }) => boolean |  |  |  | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |
| getPrintHtml(options).style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |
| getPrintHtml(options).useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |
| getPrintHtml(options).params | any |  |  |  |  |
| getPrintHtml(options).widthMode | string | default | default,auto,scale |  |  |
| getPrintHtml(options).content | string |  |  |  | 自定义打印的内容 |
| getPrintHtml(options).beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |
| getPrintHtml(options).printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |
| getPrintHtml(options).afterPrintMethod | ({ content, options }) => string |  |  |  | 该函数会在打印之后触发 |
| saveFile(options) | Promise<any> | options: object |  |  | 保存文件到本地 |
| saveFile(options).filename | string \| (({ options, $table }) => string) |  |  |  | 文件名 |
| saveFile(options).type | string |  |  |  | 文件类型 |
| saveFile(options).content | string \| Blob |  |  |  | 内容 |
| readFile(options) | Promise<{ file, files }> | options: object |  |  | 读取本地文件 |
| readFile(options).multiple | boolean | false |  |  | 是否允许多选 |
| readFile(options).types | Array | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 支持选取的文件类型 |
| readFile(options).message | boolean | true |  |  | 是否显示内置的消息提示 |
| openTooltip(target, content) | Promise<any> | target: HTMLElement, content: string \| number |  |  | 打开 tooltip 提示 |
| openFind() | Promise<any> |  |  |  | 如果功能被支持，用于 mouse-config.area，打开单元格查找功能 |
| openReplace() | Promise<any> |  |  |  | 如果功能被支持，用于 mouse-config.area，打开单元格替换功能 |
| openFNR(options) | Promise<any> | {type: 'find' \| 'replace'} |  |  | 如果功能被支持，用于 mouse-config.area，打开单元格查找与替换功能，type 可以指定默认页签 |
| clearHistory() | Promise<void> |  |  |  |  |
| undo() | Promise<{status: boolean}> |  |  |  |  |
| redo() | Promise<{status: boolean}> |  |  |  |  |
| connectToolbar($toolbar) | Promise<void> | $toolbar: VxeToolbarConstructor \| VxeToolbarInstance |  |  |  |
| focus() | Promise<any> |  |  |  | 使表格获取焦点 |
| blur() | Promise<any> |  |  |  | 使表格失去焦点 |
| commitProxy(code, ...arguments) |  | code: string |  |  | 给数据代理提交指令（支持额外的参数，例如：手动调用触发查询、保存等方法） |
| commitProxy(code, ...arguments).initial |  |  |  |  |  |
| commitProxy(code, ...arguments).reload |  |  |  |  |  |
| commitProxy(code, ...arguments).query |  |  |  |  |  |
| commitProxy(code, ...arguments).delete |  |  |  |  |  |
| commitProxy(code, ...arguments).save |  |  |  |  |  |
| commitProxy(code, ...arguments).insert |  |  |  |  |  |
| commitProxy(code, ...arguments).insert_edit |  |  |  |  |  |
| commitProxy(code, ...arguments).mark_cancel |  |  |  |  |  |
| commitProxy(code, ...arguments).remove |  |  |  |  |  |
| commitProxy(code, ...arguments).import |  |  |  |  |  |
| commitProxy(code, ...arguments).open_import |  |  |  |  |  |
| commitProxy(code, ...arguments).export |  |  |  |  |  |
| commitProxy(code, ...arguments).open_export |  |  |  |  |  |
| commitProxy(code, ...arguments).reset_custom |  |  |  |  |  |
| resetForm() | Promise<any> |  |  |  |  |
| validateForm() | Promise<VxeFormDefines.ValidateErrorMapParams> |  |  |  |  |
| validateFormField(field) | Promise<VxeFormDefines.ValidateErrorMapParams> | field: VxeFormItemPropTypes.Field \| VxeFormItemPropTypes.Field[] |  |  |  |
| clearFormValidate(field) | Promise<VxeFormDefines.ValidateErrorMapParams> | field?: VxeFormItemPropTypes.Field \| VxeFormItemPropTypes.Field[] |  |  |  |
| homePage() | Promise<any> |  |  |  |  |
| homePageByEvent(evnt) | Promise<any> | evnt: Event |  |  |  |
| endPage() | Promise<any> |  |  |  |  |
| endPageByEvent(evnt) | Promise<any> | evnt: Event |  |  |  |
| getCurrentPage() | number |  |  |  |  |
| setCurrentPage(currentPage) | Promise<any> | currentPage: number |  |  |  |
| setCurrentPageByEvent(evnt, currentPage) | Promise<any> | evnt: Event, currentPage: number |  |  |  |
| getPageSize() | number |  |  |  |  |
| setPageSize(pageSize) | Promise<any> | pageSize: number |  |  |  |
| setPageSizeByEvent(evnt, pageSize) | Promise<any> | evnt: Event, pageSize: number |  |  |  |
| zoom() | Promise<status> |  |  |  | 切换表格最大化/还原 |
| isMaximized() | Boolean |  |  |  | 判断是否最大化显示 |
| maximize() |  |  |  |  | 如果表格处于常规状态，则最大化表格 |
| revert() |  |  |  |  | 如果表格处于最大化状态，则还原表格 |
| getFormData() | any |  |  |  | 只对 form-config 有效，获取表单数据 |
| getFormItems(index) | Array | index? number |  |  | 只对 form-config 有效，获取表单项列表 |
| getFormFlatItems() | Array |  |  |  |  |
| getFormNestedItems() | Array |  |  |  |  |
| getFormItemByField(field) | any | field: string |  |  |  |
| getProxyInfo() | {data, filter, form, sort, pager, pendingRecords} |  |  |  | 获取数据代理信息 |
| refreshTaskView() |  |  |  |  | 手动刷新任务视图 |
| hasTableViewVisible() |  |  |  | 3.0.2 | 判断表格视图是否显示 |
| showTableView() |  |  |  | 3.0.2 | 手动设置显示表格视图 |
| hideTableView() |  |  |  | 3.0.2 | 手动设置隐藏表格视图 |
| hasTaskViewVisible() |  |  |  | 3.0.2 | 判断任务视图是否显示 |
| showTaskView() |  |  |  | 3.0.2 | 手动设置显示任务视图 |
| hideTaskView() |  |  |  | 3.0.2 | 手动设置隐藏任务视图 |
| setTaskLinks(links) |  | links: VxeGanttPropTypes.Link[] |  | ExtendGanttChart@4.0.0 |  |
| getTaskLinks() |  |  |  | ExtendGanttChart@4.0.0 | 获取任务依赖线 |
| clearTaskLinks() |  |  |  | ExtendGanttChart@4.0.0 | 清除所有任务依赖线 |
| addTaskLink(link) |  | link: VxeGanttPropTypes.Link \| VxeGanttPropTypes.Link[] |  | ExtendGanttChart@4.0.0 |  |
| removeTaskLink(fromOrLink) |  | fromOrLink: string \| number \| VxeGanttPropTypes.Link \| VxeGanttPropTypes.Link[] |  | ExtendGanttChart@4.0.0 |  |
| scrollToDateView(colDate) | Promise | colDate: string \| Date \| number |  | 4.4.6 |  |
| scrollToTaskView(rowOrRowid) | Promise | rowOrRowid: Row \| string \| number |  | 4.3.11 |  |
| getTaskLinkInfo(rowOrRowid) | {row,rowLinks,allLinks,allRows} | rowOrRowid: Row \| string \| number |  | ExtendGanttChart@4.2.0 |  |
| getCriticalPath() | {rowIds,rows,links} |  |  | ExtendGanttChart@4.6.0 | 获取关键路径 |
