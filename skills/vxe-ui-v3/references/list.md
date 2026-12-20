---
name: vxe-list
description: 基于 vxe-pc-ui 的 Vue 3 虚拟列表代码。当用户要求使用 vxe-list 创建轻量虚拟滚动列表时使用，支持数据渲染（data、row-config）、虚拟滚动（virtual-y-config）、复选/单选（show-checkbox、show-radio、check-row-keys、check-row-key）、当前行（isCurrent）、拖拽排序（drag-config）、右键菜单（menu-config）、行增删编辑及自定义插槽（default、content、extra、header、footer）。不适用于多列表格数据（使用 vxe-table 或 vxe-grid）。
---

# vxe-list 列表

用于展示轻量级虚拟列表，适合大数据量的单列内容滚动场景。

命名约定与易混点：

- 配置集中在对象中并通过 `v-bind="listOptions"` 绑定，类型为 `VxeListProps<RowVO>`；事件通过 `v-on="listEvents"` 或模板 `@` 绑定，类型为 `VxeListListeners<RowVO>`。
- `data` 为数据数组；`row-config` 配置行行为：`contentField`（内容字段）、`keyField`（行主键字段）、`height`（行高，虚拟滚动自定义渲染时建议设置）、`isHover`、`isCurrent`、`useKey`、`padding`。
- 大数据量务必开启 `virtual-y-config: { enabled: true }` 虚拟滚动；`height` 或 `max-height` 设置可视高度。
- 复选选择用 `show-checkbox` + `v-model:check-row-keys`（复数，数组）；单选选择用 `show-radio` + `v-model:check-row-key`（单数）。两者都要配 `row-config.keyField`。
- 拖拽排序配置 `drag-config`（需 `row-config.useKey` + `keyField`）；右键菜单配置 `menu-config`（`options` 菜单项）。
- `max-height`、`show-seq` 官方示例使用但 API Props 表未列出，差异见文末说明。
- 列表用 `vxe-list`，多列表格数据用 `vxe-table`/`vxe-grid`，二者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  rowConfig: {
    contentField: 'label'
  },
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})
</script>
```

## 关键用法模式

### 1. 基础用法

通过 `v-bind="listOptions"` 绑定 `VxeListProps` 对象，`row-config.contentField` 指定内容字段，`height` 设置可视高度：

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  rowConfig: {
    contentField: 'label'
  },
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})
</script>
```

### 2. 虚拟滚动与自定义渲染

开启 `virtual-y-config.enabled` 虚拟滚动；用 `#default` 插槽（作用域参数 `{ items }`，为当前渲染的行数组）自定义行结构。自定义渲染时建议通过 `row-config.height` 指定行高；`virtual-y-config` 还支持 `gt`（超出多少条才虚拟）、`sItem`（计算行高的元素选择器）：

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div v-for="(row, i) in items" :key="i" class="my-list-item">
          <div class="my-list-title">{{ row.label }}</div>
          <div class="my-list-desc">{{ row.describe }}</div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: number
  label: string
  describe: string
}

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  rowConfig: {
    height: 60
  },
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: 1, label: '标题 1', describe: '说明 1' },
    { id: 2, label: '标题 2', describe: '说明 2' },
    { id: 3, label: '标题 3', describe: '说明 3' }
  ]
})
</script>

<style lang="scss" scoped>
.my-list-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  height: 60px;
}
.my-list-title {
  font-weight: bold;
}
</style>
```

### 3. 复选框选择

`show-checkbox` 开启复选列，`v-model:check-row-keys` 双向绑定选中行 key 数组（须配 `row-config.keyField`）。`checkbox-config` 可进一步配置（如 `checkMethod` 控制某行是否可选）；`checkbox-change`、`checkbox-all` 事件监听选择变化；方法 `getCheckboxRecords()`、`getCheckboxRowKeys()`、`setCheckboxRow`、`setAllCheckboxRow`、`clearCheckboxRow` 操作选中状态：

```vue
<template>
  <div>
    <vxe-list v-model:check-row-keys="checkRowKeys" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeListPropTypes, VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const checkRowKeys = ref<VxeListPropTypes.CheckRowKeys>(['10002'])

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  showCheckbox: true,
  rowConfig: {
    keyField: 'id',
    contentField: 'label'
  },
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})
</script>
```

### 4. 单选

`show-radio` 开启单选列，`v-model:check-row-key` 双向绑定选中行 key（单数，注意与复选的 `check-row-keys` 区分）；`radio-change` 事件监听变化；方法 `getRadioRow()`、`setRadioRowByKey`、`clearRadioRow`：

```vue
<template>
  <div>
    <vxe-list v-model:check-row-key="checkRowKey" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeListPropTypes, VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const checkRowKey = ref<VxeListPropTypes.CheckRowKey>('10002')

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  showRadio: true,
  rowConfig: {
    keyField: 'id',
    contentField: 'label'
  },
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})
</script>
```

### 5. 当前行与悬浮高亮

`row-config.isCurrent` 开启当前行、`isHover` 开启悬浮高亮；方法 `setCurrentRow(row)`、`setCurrentRowByKey(rowKey)`、`getCurrentRow()`、`getCurrentRowKey()`、`clearCurrentRow()`；`current-change` 事件监听当前行变化：

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCurrentEvent">选中10002</vxe-button>
      <vxe-button status="success" @click="getCurrentEvent">获取当前行</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeUI, VxeListInstance, VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const listRef = ref<VxeListInstance<RowVO>>()

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  rowConfig: {
    keyField: 'id',
    contentField: 'label',
    isHover: true,
    isCurrent: true
  },
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})

const selectCurrentEvent = () => {
  const $list = listRef.value
  if ($list) {
    $list.setCurrentRowByKey('10002')
  }
}

const getCurrentEvent = () => {
  const $list = listRef.value
  if ($list) {
    const record = $list.getCurrentRow()
    VxeUI.modal.message({
      content: record ? `当前行：${record.label}` : '无当前行',
      status: 'success'
    })
  }
}
</script>
```

### 6. 拖拽排序

配置 `drag-config` 开启拖拽（须配 `row-config.useKey` + `keyField`）；`drag-config.disabledMethod` 控制某行是否禁止拖拽；事件 `row-dragstart`、`row-dragover`、`row-dragend` 监听拖拽过程；`#drag-tip` 插槽自定义拖拽提示；拖拽完成后用 `getFullData()` 获取最新数据：

```vue
<template>
  <div>
    <vxe-button status="success" @click="resultEvent">获取数据</vxe-button>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeListInstance, VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const listRef = ref<VxeListInstance<RowVO>>()

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  rowConfig: {
    useKey: true,
    keyField: 'id',
    contentField: 'label'
  },
  dragConfig: {},
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})

const resultEvent = () => {
  const $list = listRef.value
  if ($list) {
    console.log($list.getFullData())
  }
}
</script>
```

### 7. 右键菜单

`menu-config.options` 配置右键菜单（二维数组，每个内层数组为一组菜单项；菜单项支持 `code`、`name`、`children` 子菜单、`visible`、`disabled`、`loading`、`icon`）；点击菜单项触发 `menu-click` 事件（作用域参数含 `row`、`menu`）；`row-menu` 事件在右键菜单显示前触发：

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" v-on="listEvents"></vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeUI, VxeListProps, VxeListListeners } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  rowConfig: {
    keyField: 'id',
    contentField: 'label',
    isHover: true,
    isCurrent: true
  },
  menuConfig: {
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
        }
      ]
    ]
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})

const listEvents: VxeListListeners<RowVO> = {
  menuClick ({ row, menu }) {
    VxeUI.modal.message({
      content: `点击了${row.label} - code=${menu.code}`,
      status: 'success'
    })
  }
}
</script>
```

### 8. 行插入与删除编辑

方法 `insert(records)` 顶部插入、`insertAt(records, targetRowOrRowKey)` 在目标行前插入（`-1` 表示底部）、`insertNextAt(records, targetRowOrRowKey)` 在目标行后插入、`remove(rows)` 标记删除；`getInsertRecords()`、`getRemoveRecords()` 获取新增/删除记录；`#extra` 插槽（作用域参数 `{ row }`）放置行操作按钮：

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="insertEvent">顶部插入</vxe-button>
      <vxe-button status="primary" @click="insertAtEvent">底部插入</vxe-button>
      <vxe-button status="error" @click="getRemoveEvent">获取删除</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions">
      <template #extra="{ row }">
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNextNodeEvent(row)">下一行插入</vxe-button>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill" @click="removeEvent(row)">删除</vxe-button>
      </template>
    </vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { ref, reactive } from 'vue'
import { VxeListInstance, VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const listRef = ref<VxeListInstance<RowVO>>()

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  rowConfig: {
    keyField: 'id',
    contentField: 'label',
    isHover: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})

const insertEvent = () => {
  const $list = listRef.value
  if ($list) {
    $list.insert({ id: String(Date.now()), label: `标题 ${Date.now()}` })
  }
}

const insertAtEvent = () => {
  const $list = listRef.value
  if ($list) {
    $list.insertAt({ id: String(Date.now()), label: `标题 ${Date.now()}` }, -1)
  }
}

const insertNextNodeEvent = (row: RowVO) => {
  const $list = listRef.value
  if ($list) {
    $list.insertNextAt({ id: String(Date.now()), label: `标题 ${Date.now()}` }, row)
  }
}

const removeEvent = (row: RowVO) => {
  const $list = listRef.value
  if ($list) {
    $list.remove(row)
  }
}

const getRemoveEvent = () => {
  const $list = listRef.value
  if ($list) {
    const removeRecords = $list.getRemoveRecords()
    console.log('删除：', removeRecords)
  }
}
</script>
```

### 9. 滚动条与头部/底部插槽

`use-scrollbar` 使用内置滚动条替代原生滚动条，`scrollbar-config` 配置其样式（如 `width`）；`#header`、`#footer` 插槽分别渲染列表头部与底部内容：

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #header>
        <div class="my-list-header">列表头部</div>
      </template>

      <template #footer>
        <div class="my-list-footer">列表底部</div>
      </template>
    </vxe-list>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxeListProps } from 'vxe-pc-ui'

interface RowVO {
  id: string
  label: string
}

const listOptions = reactive<VxeListProps<RowVO>>({
  height: 400,
  useScrollbar: true,
  scrollbarConfig: {
    width: 6
  },
  rowConfig: {
    contentField: 'label'
  },
  virtualYConfig: {
    enabled: true
  },
  data: [
    { id: '10001', label: '数据10001' },
    { id: '10002', label: '数据10002' },
    { id: '10003', label: '数据10003' },
    { id: '10004', label: '数据10004' },
    { id: '10005', label: '数据10005' }
  ]
})
</script>

<style lang="scss" scoped>
.my-list-header,
.my-list-footer {
  padding: 8px;
  font-weight: bold;
}
</style>
```

## API

### vxe-list Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| data | any[] |  |  |  | 列表数据 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |
| loading | boolean |  |  |  | 是否加载中 |
| height | number \| string |  |  |  | 列表高度 |
| class-name | string |  |  |  | 附加 className |
| auto-resize | boolean | false |  |  | 自动监听父元素的变化去重新计算列表（对于父元素可能存在动态变化的场景可能会用到） |
| sync-resize | boolean \| string \| number |  |  |  | 自动跟随某个属性的变化去重新计算列表，和手动调用 recalculate 方法是一样的效果（对于通过某个属性来控制显示/隐藏切换的场景可能会用到） |
| row-config | any |  |  | 4.15.12 | 行配置项 |
| row-config.useKey | boolean | true |  |  | 是否需要为每一行的 VNode 设置 key 属性 |
| row-config.keyField | string |  |  |  | 自定义行数据唯一主键的字段名 |
| row-config.contentField | string | label |  |  | 显示内容字段名 |
| row-config.height | number \| string |  |  |  | 行高 |
| row-config.className | string \| (({ row }) => string) |  |  |  | 给每一行附加 className |
| row-config.isHover | boolean | false |  |  | 当鼠标移到行时，是否要高亮当前行 |
| row-config.padding | boolean | false |  |  | 是否显示内边距 |
| menu-config | VxeListPropTypes.MenuConfig |  |  | 4.15.26 | 右键菜单配置项 |
| menu-config.enabled | boolean | false |  |  | 是否启用 |
| menu-config.options |  |  |  |  |  |
| menu-config.options.code | string |  |  |  |  |
| menu-config.options.name | string |  |  |  |  |
| menu-config.options.permissionCode | string |  |  | 4.21.26 |  |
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
| menu-config.options.children[].permissionCode | string |  |  | 4.21.26 |  |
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
| menu-config.visibleMethod | ({ row, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |
| drag-config | any |  |  | 4.15.12 | 行拖拽配置项 |
| drag-config.showIcon | boolean | true |  |  | 显示触发按钮图标 |
| drag-config.showDragTip | boolean | true |  |  | 显示拖拽提示，拖拽过程中显示信息 |
| drag-config.trigger | string | default | default,row |  | 触发方式，支持默认default、行row |
| drag-config.isCrossListDrag | boolean | false |  |  | 是否允许在不同列表之间进行拖拽 |
| drag-config.showGuidesStatus | boolean | true |  |  | 是否显示拖拽辅助状态显示 |
| drag-config.disabledMethod | ({ row }) => boolean |  |  |  | 是否禁用拖拽按钮，该返回值决定是否为拖拽按钮禁用状态 |
| drag-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否显示拖拽按钮，该返回值决定该行是否显示拖拽按钮 |
| drag-config.animation | boolean | true |  |  | 是否显示拖拽动画 |
| drag-config.dragStartMethod | ({ row }) => boolean |  |  |  | 拖拽开始时，可以通过返回值是否允许拖拽 |
| drag-config.dragEndMethod | ({ newRow, oldRow, dragRow, dragPos }) => Promise<boolean> \| boolean |  |  |  | 拖拽结束时，可以通过返回值是否插入目标位置 |
| drag-config.tooltipMethod | ({ row }) => string |  |  |  |  |
| show-radio | boolean | false |  | 4.15.12 | 是否显示单选框 |
| check-row-key | string |  |  | 4.15.12 | 绑定单选框值，支持双向同步 |
| radio-config | any |  |  | 4.15.12 | 单选框配置项 |
| radio-config.strict | boolean |  |  |  | 严格模式，选中后不能取消 |
| radio-config.highlight | boolean |  |  |  | 高亮选中行 |
| radio-config.showIcon | boolean |  |  |  | 显示图标 |
| radio-config.trigger | string |  | default,row |  | 触发方式 |
| radio-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 radio 是否显示 |
| radio-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许选中的方法，该方法，的返回值用来决定这一行的 radio 是否可以选中 |
| show-checkbox | boolean | false |  | 4.15.12 | 是否显示复选框 |
| check-row-keys | any[] |  |  | 4.15.12 | 绑定复选框值，支持双向同步 |
| checkbox-config | any |  |  | 4.15.12 | 复选框配置项 |
| checkbox-config.strict | boolean |  |  |  | 严格模式，当数据为空或全部禁用时，列头的复选框为禁用状态 |
| checkbox-config.highlight | boolean |  |  |  | 高亮勾选行 |
| checkbox-config.showIcon | boolean |  |  |  | 显示图标 |
| checkbox-config.trigger | string |  | default,row |  | 触发方式 |
| checkbox-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否显示 |
| checkbox-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否可以勾选 |
| virtual-y-config | any |  |  |  | 纵向滚动配置 |
| virtual-y-config.enabled | boolean | true |  |  | 是否启用 |
| virtual-y-config.gt | number | 100 |  |  | 指定大于指定节点时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |
| virtual-y-config.oSize | number | 0 |  |  | 指定每次渲染的数据额外数据，额外数据越大渲染次数就越少，但每次渲染耗时就越久 |
| virtual-y-config.sItem | string |  |  |  | 指定行元素的选择器 |
| use-scrollbar | boolean | false |  | 4.20.0 | 是否使用虚拟滚动条 |
| scrollbar-config | VxeListPropTypes.ScrollbarConfig |  |  | 4.20.0 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  | 4.20.1 | 滚动条宽度 |
| scrollbar-config.height | number \| string |  |  | 4.20.1 | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 4.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 4.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 4.20.12 |  |
| scrollbar-config.visible | boolean | true |  | 4.20.1 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 4.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.threshold | number | 1 |  |  |  |

### vxe-list Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { items } |  |  | 自定义列表内容插槽模板 |
| header |  | { items } |  | 4.15.12 | 自定义顶部插槽模板 |
| footer |  | { items } |  | 4.15.12 | 自定义底部插槽模板 |
| content |  | { row } |  | 4.15.12 | 自定义行内容插槽模板 |
| extra |  | { row } |  | 4.15.26 | 自定义内容右侧模板 |
| drag-tip |  | { row, tipContent } |  | 4.21.31 |  |

### vxe-list Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| row-click |  | { row, triggerCurrent, triggerRadio, triggerCheckbox , $event } |  | 4.15.12 | 当点击行时会触发该事件 |
| row-dblclick |  | { row, $event } |  | 4.15.12 | 当双击行时会触发该事件 |
| scroll |  | { $event } |  |  | 列表滚动时会触发该事件 |
| current-change |  | { row, checked, $event } |  | 4.15.12 | 用于 row-config.isCurrent 行被选中时会触发该事件 |
| radio-change |  | { row, value, checked, $event } |  | 4.15.12 | 用于 show-radio 单选框值被改变时会触发该事件 |
| checkbox-change |  | { row, value, checked, $event } |  | 4.15.12 | 用于 show-checkbox 复选框值被改变时会触发该事件 |
| checkbox-all |  | { checked, $event } |  | 4.15.12 | 只对 show-checkbox 有效，当手动勾选全选时触发的事件 |
| row-dragstart |  | { row, $event } |  | 4.15.12 | 用于 drag-config，当行开始拖拽时会触发改事件 |
| row-dragover |  | { oldRow, targetRow, dragRow, dragPos, $event } |  | 4.15.12 | 用于 drag-config，当行拖拽过程中会触发改事件 |
| row-dragend |  | { oldRow, targetRow, dragRow, dragPos, _index: {newIndex, oldIndex}, $event } |  | 4.15.12 | 用于 drag-config，当行拖拽结束时会触发改事 |
| row-remove-dragend |  | { row, $event } |  | 4.15.24 | 用于 drag-config.isCrossListDrag，当行被跨列表拖拽到新列表被移除时会触发改事 |
| row-insert-dragend |  | { oldRow, targetRow, dragRow, dragPos, _index: {newIndex, oldIndex}, $event } |  | 4.15.24 | 用于 drag-config.isCrossListDrag，当行被跨列表拖拽到新列表插入时会触发改事 |
| row-menu |  | { row, $event } |  | 4.15.26 | 在该行中右键时会触发该事件 |
| menu-click |  | { row, menu, $event } |  | 4.15.26 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

### vxe-list Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadData(data) | Promise | data: array |  |  | 加载数据 |
| reloadData(data) | Promise | data: array |  |  | 加载数据并清除所有状态 |
| getFullData() | any[] |  |  | 4.15.12 | 获取全量数据 |
| recalculate() | Promise |  |  |  | 重新计算样式 |
| scrollTo(x, y) | Promise | x: { top, left } \| number \| null, y?: number |  |  | 如果有滚动条，则滚动到对应的位置 |
| refreshScroll() | Promise |  |  |  | 刷新滚动操作，手动同步滚动相关位置 |
| clearScroll() | Promise |  |  |  | 手动清除滚动相关信息，还原到初始状态 |
| getRowKey(row) | string | row: any |  | 4.15.12 |  |
| eqRowKey(rowKey1, rowKey2) | boolean | rowKey1: string, rowKey2: string |  | 4.15.12 |  |
| eqRow(row1, row2) | boolean | row1: any, row2: any |  | 4.15.12 |  |
| eqRowByKey(row1, rowKey2) | boolean | row1: any, rowKey2: string |  | 4.15.12 |  |
| findRow(list, row) | any | list: any[], row: any |  | 4.15.12 |  |
| findRowByKey(list, rowKey) | any | list: any[], rowKey: string |  | 4.15.12 |  |
| findRowIndexOf(list, row) | number | list: any[], row: any |  | 4.15.12 |  |
| findRowIndexOfByKey(list, rowKey) | number | list: any[], rowKey: string |  | 4.15.12 |  |
| isCheckedByRadioRowKey(rowKey) | boolean | rowKey: string |  | 4.15.12 |  |
| isCheckedByRadioRow(row) | boolean | row: any |  | 4.15.12 |  |
| isCheckedByCheckboxRowKey(rowKey) | boolean | rowKey: string |  | 4.15.12 |  |
| isCheckedByCheckboxRow(row) | boolean | row: any |  | 4.15.12 |  |
| setCurrentRow(row) | Promise | row: any |  | 4.15.12 |  |
| setCurrentRowByKey(rowKey) | Promise | rowKey: string |  | 4.15.12 |  |
| getCurrentRow() | any |  |  | 4.15.12 | 只对 show-radio 有效，获取当前行已选的行 |
| getCurrentRowKey() | string |  |  | 4.15.12 | 对 show-radio 有效，获取当前行已选的主键 |
| clearCurrentRow() | Promise |  |  | 4.15.12 | 用于 row-config.isCurrent，手动清空当前高亮的状态 |
| setRadioRow(row) | Promise | row: any |  | 4.15.12 |  |
| setRadioRowByKey(rowKey) | Promise | rowKey: string |  | 4.15.12 |  |
| getRadioRow() | any |  |  | 4.15.12 | 只对 show-radio 有效，获取单选框已选的行 |
| getRadioRowKey() | string |  |  | 4.15.12 | 只对 show-radio 有效，获取单选框已选的主键 |
| clearRadioRow() | Promise |  |  | 4.15.12 | 用于 show-radio，手动清空用户的选择 |
| setCheckboxRow(row, checked) | Promise | row: any, checked: boolean |  | 4.15.12 |  |
| setCheckboxRowByKey(rowKeys, checked) | Promise | rowKeys: string, checked: boolean |  | 4.15.12 |  |
| getCheckboxRecords() | any[] |  |  | 4.16.6 | 只对 show-checkbox 有效，获取复选框已选的行 |
| getCheckboxRows() | any[] |  |  | 4.15.12 | 只对 show-checkbox 有效，获取复选框已选的行 |
| getCheckboxRowKeys() | string[] |  |  | 4.15.12 | 只对 show-checkbox 有效，获取复选框已选的主键 |
| clearCheckboxRow() | Promise |  |  | 4.15.12 | 用于 show-checkbox，手动清空用户的选择 |
| setAllCheckboxRow(checked) | Promise | checked: boolean |  | 4.15.12 |  |
| insert(records) | {row,rows} | records: any |  | 4.15.26 |  |
| insertAt(records, targetRowOrRowKey) | {row,rows} | records: any, targetRowOrRowKey?: any \| -1 |  | 4.15.26 |  |
| insertNextAt(records, targetRowOrRowKey) | {row,rows} | records: any, targetRowOrRowKey?: any \| -1 |  | 4.15.26 |  |
| isInsertByRow(row) | boolean | row: any |  | 4.15.26 |  |
| getInsertRecords() | any[] |  |  | 4.15.26 | 获取插入的临时数据 |
| remove(rows) | {row,rows} | rows: any \| any[] |  | 4.15.26 |  |
| getRemoveRecords() | any[] |  |  | 4.15.26 | 获取已删除的数据 |
| isRemoveByRow() | any[] |  |  | 4.15.26 | 判断数据是否被删除 |
| getRecordset() | {insertRecords,removeRecords} |  |  | 4.15.26 | 获取列表数据集（获取插入、删除的数据） |

## 已知差异

- `max-height` 与 `show-seq` 在官方示例（列表 base/maxHeight、base/showSeq）中作为顶层属性使用，但 API Props 表未列出二者；组件 TS 类型中存在 `maxHeight?: VxeListPropTypes.MaxHeight`（`number | string`）与 `showSeq?: VxeListPropTypes.ShowSeq`（`boolean`），可正常使用。
