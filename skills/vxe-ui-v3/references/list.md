---
name: vxe-list
description: 基于 vxe-pc-ui 的 Vue 2 虚拟列表代码。当用户要求使用 vxe-list 创建轻量虚拟滚动列表时使用，支持数据渲染（data、row-config）、虚拟滚动（virtual-y-config）、复选/单选（show-checkbox、show-radio、check-row-keys、check-row-key）、当前行（row-config.isCurrent）、拖拽排序（drag-config）、右键菜单（menu-config）、行增删编辑及自定义插槽（default、content、extra、header、footer、drag-tip）。不适用于多列表格数据（使用 vxe-table 或 vxe-grid）。
---

# vxe-list 列表

用于展示轻量级虚拟列表，适合大数据量的单列内容滚动场景。

命名约定与易混点：

- 配置集中在对象中并通过 `v-bind="listOptions"` 绑定；Vue 2 示例在 `data` 中返回配置对象。
- `data` 为数据数组；`row-config` 配置行行为：`contentField`（内容字段）、`keyField`（行主键字段）、`height`（行高，虚拟滚动自定义渲染时建议设置）、`isHover`、`isCurrent`、`padding`、`className`。
- 大数据量务必开启 `virtual-y-config: { enabled: true }` 虚拟滚动（`gt` 为 0 表示总是启用，`sItem` 指定行元素选择器）；`height` 设置可视高度，`max-height` 设置最大高度（API Props 表未列出，差异见文末说明）。
- 复选选择用 `show-checkbox` + `check-row-keys`（复数，数组），Vue 2 中用 `:check-row-keys.sync` 双向绑定；单选选择用 `show-radio` + `check-row-key`（单数），用 `:check-row-key.sync` 绑定。两者都要配 `row-config.keyField`。
- 当前行用 `row-config.isCurrent` 配合 `setCurrentRow`/`setCurrentRowByKey`/`getCurrentRowKey`/`clearCurrentRow` 方法。
- 拖拽排序配置 `drag-config`（须配 `row-config.useKey` + `keyField`）；跨列表拖拽用 `drag-config.isCrossListDrag`；右键菜单配置 `menu-config`（`options` 菜单项）。
- 滚动条：不开启 `use-scrollbar` 时使用原生滚动条，开启后用虚拟滚动条并用 `scrollbar-config` 调整样式。
- `show-seq`（显示行序号，须配 `row-config.keyField`）、`drag-config.icon`（自定义拖拽图标）、`row-config.currentMethod` 在示例中使用但 API Props 表未列出，差异见文末说明。
- 列表用 `vxe-list`，多列表格数据用 `vxe-table`/`vxe-grid`，二者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data () {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }

    return {
      listOptions
    }
  }
}
</script>
```

## 关键用法模式

### 1. 基础

#### 基础

**基础**：通过 `data` 设置列表数据，通过 `row-config`.`contentField` 指定每一行内容需要显示的字段 通过 `height` 设置列表整体高度，通过 `virtual-y-config`.`enabled` 启用纵向虚拟滚动，只渲染可视区域的行，数据量大时也能保持流畅滚动

            | Arrow Up ↑ | 匀速向上滚动数据 |
            | Arrow Down ↓ | 匀速向下滚动数据 |
            | Arrow Left ← | 匀速向左滚动数据 |
            | Arrow Right → | 匀速向右滚动数据 |
            | Page Up | 向上翻页滚动 |
            | Page Down | 向下翻页滚动 |
            | Spacebar | 翻页滚动 |
            | Home | 滚动到顶部 |
            | End | 滚动到底部 |
          

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 尺寸大小

**尺寸大小**：通过 `size` 设置列表尺寸，示例中通过单选按钮动态切换

```vue
<template>
  <div>
    <div style="margin-bottom: 8px">
      <vxe-radio-group v-model="listOptions.size">
        <vxe-radio-button checked-value="large" content="large"></vxe-radio-button>
        <vxe-radio-button checked-value="medium" content="medium"></vxe-radio-button>
        <vxe-radio-button checked-value="small" content="small"></vxe-radio-button>
        <vxe-radio-button checked-value="mini" content="mini"></vxe-radio-button>
      </vxe-radio-group>
    </div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        size: 'medium',
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  }
}
</script>
```

#### 高度

**高度**：通过 `height` 设置列表整体高度，支持数字与字符串格式，示例中通过单选按钮动态切换高度，变化后列表会自动重新计算可视渲染区域来适配新的高度

```vue
<template>
  <div>
    <vxe-radio-group v-model="listOptions.height">
      <vxe-radio-button :checked-value="200" content="200px"></vxe-radio-button>
      <vxe-radio-button :checked-value="400" content="400px"></vxe-radio-button>
      <vxe-radio-button :checked-value="600" content="600px"></vxe-radio-button>
      <vxe-radio-button :checked-value="800" content="800px"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

**自动调整高度**：开启 `auto-resize` 后，列表会跟随父容器尺寸变化重新计算可视区域，示例中通过单选按钮动态切换父容器高度

```vue
<template>
  <div>
    <div style="margin-bottom: 8px">
      <vxe-radio-group v-model="containerHeight">
        <vxe-radio-button :checked-value="200" content="200px"></vxe-radio-button>
        <vxe-radio-button :checked-value="400" content="400px"></vxe-radio-button>
        <vxe-radio-button :checked-value="600" content="600px"></vxe-radio-button>
      </vxe-radio-group>
    </div>
    <div :style="{ height: containerHeight + 'px' }">
      <vxe-list v-bind="listOptions"></vxe-list>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      containerHeight: 400,
      listOptions: {
        height: '100%',
        autoResize: true,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        data: [
          { id: '10000001', label: '100数据1' },
          { id: '10000002', label: '100数据2' },
          { id: '10000003', label: '100数据3' },
          { id: '10000004', label: '100数据4' },
          { id: '10000005', label: '100数据5' },
          { id: '10000006', label: '100数据6' },
          { id: '10000007', label: '100数据7' },
          { id: '10000008', label: '100数据8' },
          { id: '10000009', label: '100数据9' },
          { id: '10000010', label: '100数据10' },
          { id: '10000011', label: '100数据11' },
          { id: '10000012', label: '100数据12' },
          { id: '10000013', label: '100数据13' },
          { id: '10000014', label: '100数据14' },
          { id: '10000015', label: '100数据15' },
          { id: '10000016', label: '100数据16' },
          { id: '10000017', label: '100数据17' },
          { id: '10000018', label: '100数据18' },
          { id: '10000019', label: '100数据19' },
          { id: '10000020', label: '100数据20' }
        ]
      }
    }
  }
}
</script>
```

**属性监听**：通过设置 `sync-resize`，可以在属性值变化时手动触发列表重新计算高度，示例中先切换父容器高度，再点击按钮改变属性值触发重算

```vue
<template>
  <div>
    <div style="margin-bottom: 8px">
      <vxe-radio-group v-model="containerHeight">
        <vxe-radio-button :checked-value="200" content="200px"></vxe-radio-button>
        <vxe-radio-button :checked-value="400" content="400px"></vxe-radio-button>
        <vxe-radio-button :checked-value="600" content="600px"></vxe-radio-button>
      </vxe-radio-group>
      <vxe-button status="primary" @click="resizeEvent">触发重算</vxe-button>
    </div>
    <div :style="{ height: containerHeight + 'px' }">
      <vxe-list v-bind="listOptions" :sync-resize="syncResize"></vxe-list>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: '100%',
      rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
      virtualYConfig: { enabled: true },
      data: [
        { id: '10000001', label: '100数据1' },
        { id: '10000002', label: '100数据2' },
        { id: '10000003', label: '100数据3' },
        { id: '10000004', label: '100数据4' },
        { id: '10000005', label: '100数据5' },
        { id: '10000006', label: '100数据6' },
        { id: '10000007', label: '100数据7' },
        { id: '10000008', label: '100数据8' },
        { id: '10000009', label: '100数据9' },
        { id: '10000010', label: '100数据10' },
        { id: '10000011', label: '100数据11' },
        { id: '10000012', label: '100数据12' },
        { id: '10000013', label: '100数据13' },
        { id: '10000014', label: '100数据14' },
        { id: '10000015', label: '100数据15' },
        { id: '10000016', label: '100数据16' },
        { id: '10000017', label: '100数据17' },
        { id: '10000018', label: '100数据18' },
        { id: '10000019', label: '100数据19' },
        { id: '10000020', label: '100数据20' }
      ]
    }
    return {
      containerHeight: 400,
      syncResize: 1,
      listOptions
    }
  },
  methods: {
    resizeEvent() {
      this.syncResize++
    }
  }
}
</script>
```

#### 行高度

**行高度**：通过 `row-config`.`height` 设置列表每一项的高度，支持数字与字符串格式，示例中通过单选按钮动态切换行高，方便对比不同高度下的显示效果

```vue
<template>
  <div>
    <vxe-radio-group v-model="rowConfig.height">
      <vxe-radio-button :checked-value="20" content="20px"></vxe-radio-button>
      <vxe-radio-button :checked-value="30" content="30px"></vxe-radio-button>
      <vxe-radio-button :checked-value="40" content="40px"></vxe-radio-button>
      <vxe-radio-button :checked-value="60" content="60px"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const rowConfig = {
      contentField: 'label',
      height: 30
    }
    const listOptions = {
      height: 400,
      rowConfig,
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: 10001, label: '数据10001' },
        { id: 10002, label: '数据10002' },
        { id: 10003, label: '数据10003' },
        { id: 10004, label: '数据10004' },
        { id: 10005, label: '数据10005' },
        { id: 10006, label: '数据10006' },
        { id: 10007, label: '数据10007' },
        { id: 10008, label: '数据10008' },
        { id: 10009, label: '数据10009' },
        { id: 10010, label: '数据10010' },
        { id: 10011, label: '数据10011' },
        { id: 10012, label: '数据10012' },
        { id: 10013, label: '数据10013' },
        { id: 10014, label: '数据10014' },
        { id: 10015, label: '数据10015' },
        { id: 10016, label: '数据10016' },
        { id: 10017, label: '数据10017' },
        { id: 10018, label: '数据10018' },
        { id: 10019, label: '数据10019' },
        { id: 10020, label: '数据10020' },
        { id: 10021, label: '数据10021' },
        { id: 10022, label: '数据10022' },
        { id: 10023, label: '数据10023' },
        { id: 10024, label: '数据10024' },
        { id: 10025, label: '数据10025' },
        { id: 10026, label: '数据10026' },
        { id: 10027, label: '数据10027' },
        { id: 10028, label: '数据10028' },
        { id: 10029, label: '数据10029' },
        { id: 10030, label: '数据10030' }
      ]
    }
    return {
      rowConfig,
      listOptions
    }
  }
}
</script>
```

**自定义行样式**：通过 `row-config`.`className` 为每一行设置自定义类名，再结合 CSS 设置每一项的高度或其他样式，示例中通过自定义样式改变了行高与文字颜色 `row-config`.`className` 也支持回调函数形式，可以根据行数据动态计算类名

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        contentField: 'label',
        className: 'mylist-item-custom-height'
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: 10001, label: '数据10001' },
        { id: 10002, label: '数据10002' },
        { id: 10003, label: '数据10003' },
        { id: 10004, label: '数据10004' },
        { id: 10005, label: '数据10005' },
        { id: 10006, label: '数据10006' },
        { id: 10007, label: '数据10007' },
        { id: 10008, label: '数据10008' },
        { id: 10009, label: '数据10009' },
        { id: 10010, label: '数据10010' },
        { id: 10011, label: '数据10011' },
        { id: 10012, label: '数据10012' },
        { id: 10013, label: '数据10013' },
        { id: 10014, label: '数据10014' },
        { id: 10015, label: '数据10015' },
        { id: 10016, label: '数据10016' },
        { id: 10017, label: '数据10017' },
        { id: 10018, label: '数据10018' },
        { id: 10019, label: '数据10019' },
        { id: 10020, label: '数据10020' },
        { id: 10021, label: '数据10021' },
        { id: 10022, label: '数据10022' },
        { id: 10023, label: '数据10023' },
        { id: 10024, label: '数据10024' },
        { id: 10025, label: '数据10025' },
        { id: 10026, label: '数据10026' },
        { id: 10027, label: '数据10027' },
        { id: 10028, label: '数据10028' },
        { id: 10029, label: '数据10029' },
        { id: 10030, label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>

<style lang="scss">
.mylist-item-custom-height {
  height: 40px;
  color: red;
}
</style>
```

#### 最大高度

**最大高度**：通过 `max-height` 设置列表最大高度，内容不足时按内容高度显示，示例中通过单选按钮动态切换

```vue
<template>
  <div>
    <div style="margin-bottom: 8px">
      <vxe-radio-group v-model="listOptions.maxHeight">
        <vxe-radio-button :checked-value="200" content="200px"></vxe-radio-button>
        <vxe-radio-button :checked-value="400" content="400px"></vxe-radio-button>
        <vxe-radio-button :checked-value="600" content="600px"></vxe-radio-button>
      </vxe-radio-group>
    </div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    return {
      listOptions: {
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        maxHeight: 400,
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  }
}
</script>
```

#### 内边距

**内边距**：开启 `row-config`.`padding` 后，列表项会显示内边距，内容不再紧贴边缘，行与行之间的布局更宽松

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        contentField: 'label',
        height: 30,
        padding: true
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: 10001, label: '数据10001' },
        { id: 10002, label: '数据10002' },
        { id: 10003, label: '数据10003' },
        { id: 10004, label: '数据10004' },
        { id: 10005, label: '数据10005' },
        { id: 10006, label: '数据10006' },
        { id: 10007, label: '数据10007' },
        { id: 10008, label: '数据10008' },
        { id: 10009, label: '数据10009' },
        { id: 10010, label: '数据10010' },
        { id: 10011, label: '数据10011' },
        { id: 10012, label: '数据10012' },
        { id: 10013, label: '数据10013' },
        { id: 10014, label: '数据10014' },
        { id: 10015, label: '数据10015' },
        { id: 10016, label: '数据10016' },
        { id: 10017, label: '数据10017' },
        { id: 10018, label: '数据10018' },
        { id: 10019, label: '数据10019' },
        { id: 10020, label: '数据10020' },
        { id: 10021, label: '数据10021' },
        { id: 10022, label: '数据10022' },
        { id: 10023, label: '数据10023' },
        { id: 10024, label: '数据10024' },
        { id: 10025, label: '数据10025' },
        { id: 10026, label: '数据10026' },
        { id: 10027, label: '数据10027' },
        { id: 10028, label: '数据10028' },
        { id: 10029, label: '数据10029' },
        { id: 10030, label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 高亮行

**高亮行**：开启 `row-config`.`isHover` 后，当鼠标移到列表项上时会高亮显示当前行，便于区分正在悬浮查看的行

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        contentField: 'label',
        height: 30,
        padding: true,
        isHover: true
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 显示序号

**显示序号**：通过 `show-seq` 显示行序号，需要配合 `row-config`.`keyField` 设置唯一主键

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        showSeq: true,
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  }
}
</script>
```

#### 加载中

**加载中**：通过 `loading` 显示加载中状态，示例中通过开关动态切换

```vue
<template>
  <div>
    <div style="margin-bottom: 8px">
      <vxe-switch v-model="listOptions.loading"></vxe-switch>
    </div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        loading: false,
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  }
}
</script>
```

#### 加载数据

**加载数据**：数据是双向同步的，修改 `data` 就可以自动刷新

```vue
<template>
  <div>
    <vxe-button status="primary" @click="loadList1Event">修改1</vxe-button>
    <vxe-button status="primary" @click="loadList2Event">修改2</vxe-button>
    <vxe-button status="primary" @click="loadList3Event">修改3</vxe-button>

    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        contentField: 'label'
      },
      virtualYConfig: {
        enabled: true
      },
      data: []
    }
    return {
      listOptions
    }
  },
  methods: {
    loadList1Event() {
      this.listOptions.data = [
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' }
      ]
    },
    loadList2Event() {
      this.listOptions.data = [
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' }
      ]
    },
    loadList3Event() {
      this.listOptions.data = [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' }
      ]
    }
  }
}
</script>
```

**加载数据**：除了修改 `data` 之外，还可以通过调用 `loadData``reloadData` 方法刷新数据

```vue
<template>
  <div>
    <vxe-button status="primary" @click="loadList1Event">修改1</vxe-button>
    <vxe-button status="primary" @click="loadList2Event">修改2</vxe-button>
    <vxe-button status="primary" @click="loadList3Event">修改3</vxe-button>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        contentField: 'label'
      },
      virtualYConfig: {
        enabled: true
      },
      data: []
    }
    return {
      listOptions
    }
  },
  methods: {
    loadList1Event() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.loadData([
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' }
        ])
      }
    },
    loadList2Event() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.loadData([
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' }
        ])
      }
    },
    loadList3Event() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.reloadData([
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ])
      }
    }
  }
}
</script>
```

#### 自定义类名

**自定义类名**：通过 `class-name` 为列表容器设置自定义类名，示例中通过 CSS 为容器添加边框和背景色

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        className: 'my-list',
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  }
}
</script>

<style>
.my-list {
  border: 1px solid #dcdfe6;
  background-color: #f5f7fa;
}
</style>
```

#### 事件监听

**事件监听**：点击行会触发 `row-click` 事件，双击行会触发 `row-dblclick` 事件，示例中点击后弹出提示信息

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @row-click="rowClickEvent" @row-dblclick="rowDblclickEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  },
  methods: {
    rowClickEvent(params) {
      console.log('row-click', params)
      VxeUI.modal.message({ content: `点击了 ${params.row.label}`, status: 'info' })
    },
    rowDblclickEvent(params) {
      console.log('row-dblclick', params)
      VxeUI.modal.message({ content: `双击了 ${params.row.label}`, status: 'info' })
    }
  }
}
</script>
```

### 2. 当前行

#### 高亮当前行

**高亮当前行**：开启 `row-config`.`isCurrent` 后，点击行会将其标记为当前行并高亮显示，示例中通过按钮演示设置当前行、取消当前行与获取当前行主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCurrentEvent">选中10004</vxe-button>
      <vxe-button status="primary" @click="clearCurrentEvent">取消10004</vxe-button>
      <vxe-button status="success" @click="getCurrentEvent">获取已选</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    selectCurrentEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.setCurrentRowByKey('10004')
      }
    },
    clearCurrentEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.clearCurrentRow()
      }
    },
    getCurrentEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const selectId = $list.getCurrentRowKey()
        VxeUI.modal.alert(`${selectId}`)
      }
    }
  }
}
</script>
```

#### 禁用

**禁用**：通过 `row-config`.`currentMethod` 自定义行是否允许成为当前行，示例中只有主键为 10004、10005 的行允许被选中

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        contentField: 'label',
        isHover: true,
        isCurrent: true,
        currentMethod({ row }) {
          return row.id === '10004' || row.id === '10005'
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 事件监听

**事件监听**：切换当前行时会触发 `current-change` 事件，示例中切换后弹出提示信息

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @current-change="currentChangeEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true, isCurrent: true },
        virtualYConfig: { enabled: true },
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  },
  methods: {
    currentChangeEvent(params) {
      console.log('current-change', params)
      VxeUI.modal.message({ content: `当前行 ${params.row.label}`, status: 'info' })
    }
  }
}
</script>
```

### 3. 单选框

#### 单选

**单选**：开启 `show-radio` 显示单选框，通过 `check-row-key` 绑定选中的行主键，示例中初始选中了主键为 10007 的行

```vue
<template>
  <div>
    <vxe-list :check-row-key.sync="checkRowKey" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const checkRowKey = '10007'
    return {
      listOptions,
      checkRowKey
    }
  }
}
</script>
```

#### 手动操作

**手动操作**：直接修改绑定的 `check-row-key` 变量就可以双向同步单选的选中状态，示例中通过按钮演示选中、取消与获取已选主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectRadioEvent">选中节点4</vxe-button>
      <vxe-button status="primary" @click="clearRadioEvent">取消节点4</vxe-button>
      <vxe-button status="success" @click="getRadioEvent">获取已选</vxe-button>
    </div>

    <vxe-list :check-row-key.sync="checkRowKey" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const checkRowKey = null
    return {
      listOptions,
      checkRowKey
    }
  },
  methods: {
    selectRadioEvent() {
      this.checkRowKey = '10011'
    },
    clearRadioEvent() {
      this.checkRowKey = null
    },
    getRadioEvent() {
      VxeUI.modal.alert(`${this.checkRowKey}`)
    }
  }
}
</script>
```

**调用方法**：通过调用列表实例的方法操作单选状态，示例中调用 setRadioRowByKey 选中、clearRadioRow 清空、getRadioRowKey 获取已选主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectRadioEvent">选中节点4</vxe-button>
      <vxe-button status="primary" @click="clearRadioEvent">取消节点4</vxe-button>
      <vxe-button status="success" @click="getRadioEvent">获取已选</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    selectRadioEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.setRadioRowByKey('10003')
      }
    },
    clearRadioEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.clearRadioRow()
      }
    },
    getRadioEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const selectId = $list?.getRadioRowKey()
        VxeUI.modal.alert(`${selectId}`)
      }
    }
  }
}
</script>
```

#### 高亮选择行

**高亮选择行**：开启 `radio-config`.`highlight` 后，当前选中的行会高亮显示，便于识别选中的行

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showRadio: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      radioConfig: {
        highlight: true
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 触发方法

**触发方法**：设置 `radio-config`.`trigger` 为 row 后，点击整行即可选中该行，无需精确点击单选框，示例中同时开启了 `row-config`.`isHover` 便于区分悬浮的行

```vue
<template>
  <div>
    <vxe-list :check-row-key.sync="checkRowKey" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showRadio: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label',
        isHover: true
      },
      radioConfig: {
        trigger: 'row'
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const checkRowKey = '10007'
    return {
      listOptions,
      checkRowKey
    }
  }
}
</script>
```

#### 是否禁用

**是否禁用**：开启 `show-radio`，通过 `radio-config`.`checkMethod` 自定义单选框是否允许被选择，示例中只有主键为 10004、10005 的行允许被选择

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showRadio: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      radioConfig: {
        checkMethod({ row }) {
          return row.id === '10004' || row.id === '10005'
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 是否隐藏

**是否隐藏**：开启 `show-radio`，通过 `radio-config`.`visibleMethod` 自定义单选框是否显示，示例中只有主键为 10004、10005 的行显示单选框

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showRadio: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      radioConfig: {
        visibleMethod({ row }) {
          return row.id === '10004' || row.id === '10005'
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 事件监听

**事件监听**：切换单选框时会触发 `radio-change` 事件，示例中切换后弹出提示信息

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @radio-change="radioChangeEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        showRadio: true,
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  },
  methods: {
    radioChangeEvent(params) {
      console.log('radio-change', params)
      VxeUI.modal.message({ content: `单选 ${params.row.label}`, status: 'info' })
    }
  }
}
</script>
```

### 4. 复选框

#### 多选

**多选**：开启 `show-checkbox` 显示复选框，通过 `check-row-keys` 绑定选中的行主键，示例中初始选中了主键为 10007 的行

```vue
<template>
  <div>
    <vxe-list :check-row-keys.sync="checkRowKeys" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const checkRowKeys = ['10007']
    return {
      listOptions,
      checkRowKeys
    }
  }
}
</script>
```

#### 手动操作

**手动操作**：直接修改绑定的 `check-row-keys` 变量就可以双向同步复选的选中状态，示例中通过按钮演示选中、取消、全选、取消所有与获取已选主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCheckboxEvent">选中节点</vxe-button>
      <vxe-button status="primary" @click="clearCheckboxEvent">取消节点10005</vxe-button>
      <vxe-button status="primary" @click="selectAllEvent">选中所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">取消所有</vxe-button>
      <vxe-button status="success" @click="getCheckboxEvent">获取已选中</vxe-button>
    </div>

    <vxe-list :check-row-keys.sync="checkRowKeys" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const checkRowKeys = []
    return {
      listOptions,
      checkRowKeys
    }
  },
  methods: {
    selectCheckboxEvent() {
      this.checkRowKeys = ['10003', '10005']
    },
    clearCheckboxEvent() {
      this.checkRowKeys = this.checkRowKeys.filter((val) => val !== '10005')
    },
    selectAllEvent() {
      this.checkRowKeys = this.listOptions.data.map((item) => item.id)
    },
    clearAllEvent() {
      this.checkRowKeys = []
    },
    getCheckboxEvent() {
      VxeUI.modal.alert(this.checkRowKeys.length)
    }
  }
}
</script>
```

**调用方法**：通过调用列表实例的方法操作复选状态，示例中调用 setCheckboxRowByKey 按主键选中与取消、setAllCheckboxRow 全选与取消所有、getCheckboxRowKeys 获取已选主键

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="selectCheckboxEvent">选中节点</vxe-button>
      <vxe-button status="primary" @click="clearCheckboxEvent">取消节点10005</vxe-button>
      <vxe-button status="primary" @click="selectAllEvent">选中所有</vxe-button>
      <vxe-button status="primary" @click="clearAllEvent">取消所有</vxe-button>
      <vxe-button status="success" @click="getCheckboxEvent">获取已选中</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    selectCheckboxEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.setCheckboxRowByKey(['10003', '10005'], true)
      }
    },
    clearCheckboxEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.setCheckboxRowByKey('10005', false)
      }
    },
    selectAllEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.setAllCheckboxRow(true)
      }
    },
    clearAllEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        $list.setAllCheckboxRow(false)
      }
    },
    getCheckboxEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const selectIds = $list.getCheckboxRowKeys()
        VxeUI.modal.alert(selectIds.length)
      }
    }
  }
}
</script>
```

#### 高亮选择行

**高亮选择行**：开启 `checkbox-config`.`highlight` 后，选中的行会高亮显示，便于识别选中的行

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showCheckbox: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      checkboxConfig: {
        highlight: true
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 触发方法

**触发方法**：设置 `checkbox-config`.`trigger` 为 row 后，点击整行即可选中该行，无需精确点击复选框，示例中同时开启了 `row-config`.`isHover` 便于区分悬浮的行

```vue
<template>
  <div>
    <vxe-list :check-row-keys.sync="checkRowKeys" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showCheckbox: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label',
        isHover: true
      },
      checkboxConfig: {
        trigger: 'row'
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const checkRowKeys = ['10007']
    return {
      listOptions,
      checkRowKeys
    }
  }
}
</script>
```

#### 是否禁用

**是否禁用**：开启 `show-checkbox`，通过 `checkbox-config`.`checkMethod` 自定义复选框是否允许被选择，示例中只有主键为 10004、10005 的行允许被选择

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showCheckbox: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      checkboxConfig: {
        checkMethod({ row }) {
          return row.id === '10004' || row.id === '10005'
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 是否隐藏

**是否隐藏**：开启 `show-checkbox`，通过 `checkbox-config`.`visibleMethod` 自定义复选框是否显示，示例中只有主键为 10004、10005 的行显示复选框

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      showCheckbox: true,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      checkboxConfig: {
        visibleMethod({ row }) {
          return row.id === '10004' || row.id === '10005'
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 事件监听

**事件监听**：勾选行会触发 `checkbox-change` 事件，全选或取消全选会触发 `checkbox-all` 事件，示例中触发后弹出提示信息

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @checkbox-change="checkboxChangeEvent" @checkbox-all="checkboxAllEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        showCheckbox: true,
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  },
  methods: {
    checkboxChangeEvent(params) {
      console.log('checkbox-change', params)
      VxeUI.modal.message({ content: `勾选 ${params.row.label}`, status: 'info' })
    },
    checkboxAllEvent(params) {
      console.log('checkbox-all', params)
      VxeUI.modal.message({ content: params.checked ? '已全选' : '已取消全选', status: 'info' })
    }
  }
}
</script>
```

### 5. 右键菜单

#### 配置菜单

**配置菜单**：通过 `menu-config`.`options` 配置右键菜单，点击菜单项会触发 `menu-click` 事件，示例中点击菜单项后弹出提示信息

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @menu-click="menuClickEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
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
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    menuClickEvent({ row, menu }) {
      VxeUI.modal.message({
        content: `点击了${row.label} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 前缀与后缀图标

**前缀与后缀图标**：通过菜单项的 `menu-config`.`options` 配置项中的 prefixIcon 设置前缀图标，示例中为各菜单项设置了前缀图标，后缀图标可通过 suffixIcon 设置

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @menu-click="menuClickEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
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
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    menuClickEvent({ row, menu }) {
      VxeUI.modal.message({
        content: `点击了${row.label} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 是否禁用

**是否禁用**：通过菜单项的 `menu-config`.`options` 配置项中的 disabled 设置是否禁用，示例中部分菜单项被禁用，无法点击

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @menu-click="menuClickEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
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
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    menuClickEvent({ row, menu }) {
      VxeUI.modal.message({
        content: `点击了${row.label} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 是否显示

**是否显示**：通过菜单项的 `menu-config`.`options` 配置项中的 visible 设置是否显示，示例中部分菜单项被隐藏

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @menu-click="menuClickEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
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
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    menuClickEvent({ row, menu }) {
      VxeUI.modal.message({
        content: `点击了${row.label} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 加载中

**加载中**：通过菜单项的 `menu-config`.`options` 配置项中的 loading 设置是否加载中，示例中通过 `menu-config`.`visibleMethod` 模拟异步加载，先显示加载状态，300 毫秒后隐藏对应的菜单项

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @menu-click="menuClickEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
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
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    menuClickEvent({ row, menu }) {
      VxeUI.modal.message({
        content: `点击了${row.label} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 权限控制

**权限控制**：通过 `menu-config`.`visibleMethod` 根据当前行动态调整菜单项的 disabled 与 visible，可以精确控制每一行的菜单显示隐藏与禁用，示例中根据行数据判断是否禁用「新增」「审批」以及是否显示「通过」「更多操作」

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @menu-click="menuClickEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true,
        isCurrent: true
      },
      menuConfig: {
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
        visibleMethod({ row, options }) {
          options.forEach((list) => {
            list.forEach((item) => {
              if (item.code === '1' || item.code === '3') {
                item.disabled = row.title === '节点2'
              }
              if (item.code === '4' || item.code === '11') {
                item.visible = row.title === '节点3'
              }
            })
          })
          return true
        }
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    menuClickEvent({ row, menu }) {
      VxeUI.modal.message({
        content: `点击了${row.label} - code=${menu.code}`,
        status: 'success'
      })
    }
  }
}
</script>
```

#### 事件监听

**事件监听**：右键点击行会触发 `row-menu` 事件，示例中弹出提示信息

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @row-menu="rowMenuEvent"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        menuConfig: {
          options: [
            [
              { code: '1', name: '查看' },
              { code: '2', name: '删除' }
            ]
          ]
        },
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  },
  methods: {
    rowMenuEvent(params) {
      console.log('row-menu', params)
      VxeUI.modal.message({ content: `右键 ${params.row.label}`, status: 'info' })
    }
  }
}
</script>
```

### 6. 拖拽

#### 拖拽调整行顺序

**拖拽调整行顺序**：通过设置 `drag-config` 启用行拖拽排序功能，示例中点击顶部的获取数据按钮，拖拽调整顺序后可以在控制台查看排序后的数据

**主键要求**：启用拖拽排序必须通过 `row-config`.`keyField` 设置唯一主键，并开启 `row-config`.`useKey`

            | MouseLeft | 移动到指定行的上面或者下面 |
          

```vue
<template>
  <div>
    <vxe-button status="success" @click="resultEvent">获取数据</vxe-button>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    resultEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const listData = $list.getFullData()
        console.log(listData)
      }
    }
  }
}
</script>
```

#### 自定义图标

**自定义图标**：通过 `drag-config`.`icon` 设置自定义的拖拽按钮图标，示例中使用了 vxe-icon-sort

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        icon: 'vxe-icon-sort'
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 拖拽辅助样式

**拖拽辅助样式**：通过 `drag-config`.`showGuidesStatus` 控制是否显示拖拽辅助状态，通过 `drag-config`.`animation` 控制是否显示拖拽动画，示例中通过开关动态切换

```vue
<template>
  <div>
    样式：<vxe-switch v-model="dragConfig.showGuidesStatus"></vxe-switch> 动画：<vxe-switch v-model="dragConfig.animation"></vxe-switch>

    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const dragConfig = {
      showGuidesStatus: true,
      animation: true
    }
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig,
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      dragConfig,
      listOptions
    }
  }
}
</script>
```

#### 触发方式

**触发方式**：设置 `drag-config`.`trigger` 为 row 后，拖拽整行即可调整顺序，无需按住拖拽按钮，示例中同时开启了 `drag-config`.`showGuidesStatus` 显示拖拽辅助状态

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        trigger: 'row',
        showGuidesStatus: true
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 拖拽事件

**拖拽事件**：通过 `row-dragstart`、`row-dragend` 等事件监听拖拽的开始与结束，示例中在控制台输出了被拖拽行、目标行与目标位置，并通过 `drag-config`.`disabledMethod` 禁用了部分行的拖拽

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @row-dragstart="rowDragstartEvent" @row-dragend="rowDragendEvent"> </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        disabledMethod({ row }) {
          if (row.id === '10004' || row.id === '10005') {
            return true
          }
          return false
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    rowDragstartEvent({ row }) {
      console.log(`拖拽开始 ${row.id}`)
    },
    rowDragendEvent({ newRow, oldRow, dragPos }) {
      console.log(`拖拽完成，被拖拽行：${oldRow.id} 目标行：${newRow.id} 目标位置：${dragPos}`)
    }
  }
}
</script>
```

**跨列表拖拽事件**：跨列表拖拽时会触发 `row-dragover`、`row-remove-dragend` 与 `row-insert-dragend` 事件，示例中从左侧列表拖拽行到右侧列表后弹出提示信息

```vue
<template>
  <div>
    <div style="display: flex; gap: 16px">
      <vxe-list v-bind="list1Options" @row-dragover="rowDragoverEvent" @row-remove-dragend="rowRemoveDragendEvent" @row-insert-dragend="rowInsertDragendEvent"></vxe-list>
      <vxe-list v-bind="list2Options"></vxe-list>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      list1Options: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        dragConfig: { isCrossListDrag: true },
        virtualYConfig: { enabled: true },
        data: [
          { id: '1100001', label: '11数据1' },
          { id: '1100002', label: '11数据2' },
          { id: '1100003', label: '11数据3' },
          { id: '1100004', label: '11数据4' },
          { id: '1100005', label: '11数据5' },
          { id: '1100006', label: '11数据6' },
          { id: '1100007', label: '11数据7' },
          { id: '1100008', label: '11数据8' },
          { id: '1100009', label: '11数据9' },
          { id: '1100010', label: '11数据10' }
        ]
      },
      list2Options: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        dragConfig: { isCrossListDrag: true },
        virtualYConfig: { enabled: true },
        data: [
          { id: '2200001', label: '22数据1' },
          { id: '2200002', label: '22数据2' },
          { id: '2200003', label: '22数据3' },
          { id: '2200004', label: '22数据4' },
          { id: '2200005', label: '22数据5' },
          { id: '2200006', label: '22数据6' },
          { id: '2200007', label: '22数据7' },
          { id: '2200008', label: '22数据8' },
          { id: '2200009', label: '22数据9' },
          { id: '2200010', label: '22数据10' }
        ]
      }
    }
  },
  methods: {
    rowDragoverEvent(params) {
      console.log('row-dragover', params)
      VxeUI.modal.message({ content: `拖拽经过 ${params.targetRow.label}`, status: 'info' })
    },
    rowRemoveDragendEvent(params) {
      console.log('row-remove-dragend', params)
      VxeUI.modal.message({ content: '行已从原列表中移除', status: 'info' })
    },
    rowInsertDragendEvent(params) {
      console.log('row-insert-dragend', params)
      VxeUI.modal.message({ content: '行已插入到目标列表', status: 'info' })
    }
  }
}
</script>
```

#### 自定义提示

**自定义提示**：通过 `drag-config`.`tooltipMethod` 自定义拖拽过程中显示的提示内容，示例中根据行数据返回「正在移动行：主键」

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        tooltipMethod({ row }) {
          return `正在移动行：${row.id}`
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 禁用拖拽按钮

**禁用拖拽按钮**：通过 `drag-config`.`disabledMethod` 控制拖拽按钮是否禁用，示例中主键为 10004、10005 的行的拖拽按钮被禁用

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        disabledMethod({ row }) {
          if (row.id === '10004' || row.id === '10005') {
            return true
          }
          return false
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 拖拽按钮可视

**拖拽按钮可视**：通过 `drag-config`.`visibleMethod` 控制拖拽按钮是否显示，示例中主键为 10004、10005 的行不显示拖拽按钮

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        visibleMethod({ row }) {
          if (row.id === '10004' || row.id === '10005') {
            return false
          }
          return true
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 拖拽拦截

**拖拽拦截**：通过 `drag-config`.`dragStartMethod` 自定义处理拖拽开始时的逻辑，返回 false 时不允许拖拽，示例中主键为 10004、10005 的行拖拽时会弹出提示

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        dragStartMethod({ row }) {
          if (row.id === '10004' || row.id === '10005') {
            VxeUI.modal.message({
              content: '该数据不允许拖拽调整顺序',
              status: 'warning'
            })
            return false
          }
          return true
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

**拖拽拦截**：通过 `drag-config`.`dragEndMethod` 自定义处理拖拽结束时的逻辑，返回 false 时取消调整顺序，示例中拖拽结束时会弹出确认框，确认后才允许调整顺序

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        useKey: true,
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        async dragEndMethod() {
          const type = await VxeUI.modal.confirm({
            content: '请是否确认调整顺序？'
          })
          if (type === 'confirm') {
            return true
          } else {
            VxeUI.modal.message({
              content: '操作已取消',
              status: 'warning'
            })
          }
          return false
        }
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 跨列表拖拽

**跨列表拖拽**：开启 `drag-config`.`isCrossListDrag` 后，多个列表组件之间可以互相拖拽行，示例中三个列表均启用了跨列表拖拽，可以点击获取数据按钮查看各列表的数据

```vue
<template>
  <div>
    <div style="display: flex; flex-direction: row">
      <div style="flex-grow: 1; border: 1px solid red; margin: 0 8px; padding: 8px">
        <vxe-button status="success" @click="resultEvent1">获取数据1</vxe-button>
        <vxe-list ref="listRef1" v-bind="listOptions1"></vxe-list>
      </div>
      <div style="flex-grow: 1; border: 1px solid red; margin: 0 8px; padding: 8px">
        <vxe-button status="success" @click="resultEvent2">获取数据2</vxe-button>
        <vxe-list ref="listRef2" v-bind="listOptions2"></vxe-list>
      </div>
      <div style="flex-grow: 1; border: 1px solid red; margin: 0 8px; padding: 8px">
        <vxe-button status="success" @click="resultEvent3">获取数据3</vxe-button>
        <vxe-list ref="listRef3" v-bind="listOptions3"></vxe-list>
      </div>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions1 = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        isCrossListDrag: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' }
      ]
    }
    const listOptions2 = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        isCrossListDrag: true
      },
      data: [
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' }
      ]
    }
    const listOptions3 = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        contentField: 'label'
      },
      dragConfig: {
        isCrossListDrag: true
      },
      data: [
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions1,
      listOptions2,
      listOptions3
    }
  },
  methods: {
    resultEvent1() {
      const $list = this.$refs.listRef1
      if ($list) {
        const listData = $list.getFullData()
        console.log(listData)
      }
    },
    resultEvent2() {
      const $list = this.$refs.listRef2
      if ($list) {
        const listData = $list.getFullData()
        console.log(listData)
      }
    },
    resultEvent3() {
      const $list = this.$refs.listRef3
      if ($list) {
        const listData = $list.getFullData()
        console.log(listData)
      }
    }
  }
}
</script>
```

### 7. 增删行

#### 新增行

**新增行**：通过调用 `insert`、`insertAt`、`insertNextAt` 方法新增临时行，示例中 insert 在顶部插入，insertAt 在底部或当前行位置插入，insertNextAt 在当前行的下一行插入，点击获取新增按钮查看新增的行数

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="insertEvent">顶部插入</vxe-button>
      <vxe-button status="primary" @click="insertAtEvent">底部插入</vxe-button>
      <vxe-button status="success" @click="getInsertEvent">获取新增</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions">
      <template #extra="{ row }">
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNodeEvent(row)">当前插入</vxe-button>
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNextNodeEvent(row)">下一行插入</vxe-button>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    insertEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insert(record)
      }
    },
    insertAtEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insertAt(record, -1)
      }
    },
    insertNodeEvent(row) {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insertAt(record, row)
      }
    },
    insertNextNodeEvent(row) {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insertNextAt(record, row)
      }
    },
    getInsertEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const insertRecords = $list.getInsertRecords()
        VxeUI.modal.message({
          content: `新增行：${insertRecords.length}个`,
          status: 'success'
        })
        console.log('新增：', insertRecords)
      }
    }
  }
}
</script>
```

#### 删除行

**删除行**：通过调用 `remove` 方法临时删除行，示例中点击行的删除按钮会移除该行，点击获取删除按钮查看已删除的行数

```vue
<template>
  <div>
    <div>
      <vxe-button status="error" @click="getRemoveEvent">获取删除</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions">
      <template #extra="{ row }">
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill" @click="removeEvent(row)">删除</vxe-button>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    removeEvent(row) {
      const $list = this.$refs.listRef
      if ($list) {
        $list.remove(row)
      }
    },
    getRemoveEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const removeRecords = $list.getRemoveRecords()
        VxeUI.modal.message({
          content: `删除行：${removeRecords.length}个`,
          status: 'success'
        })
        console.log('删除：', removeRecords)
      }
    }
  }
}
</script>
```

#### 增删操作

**增删操作**：实现增加、删除行操作，示例中通过 `insert`、`insertAt`、`insertNextAt` 方法新增行，通过 `remove` 方法删除行

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="insertEvent">顶部插入</vxe-button>
      <vxe-button status="primary" @click="insertAtEvent">底部插入</vxe-button>
      <vxe-button status="success" @click="getInsertEvent">获取新增</vxe-button>
      <vxe-button status="error" @click="getRemoveEvent">获取删除</vxe-button>
    </div>

    <vxe-list ref="listRef" v-bind="listOptions">
      <template #extra="{ row }">
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNodeEvent(row)">当前插入</vxe-button>
        <vxe-button mode="text" status="primary" icon="vxe-icon-add" @click="insertNextNodeEvent(row)">下一行插入</vxe-button>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill" @click="removeEvent(row)">删除</vxe-button>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        keyField: 'id',
        isHover: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    insertEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insert(record)
      }
    },
    insertAtEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insertAt(record, -1)
      }
    },
    insertNodeEvent(row) {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insertAt(record, row)
      }
    },
    insertNextNodeEvent(row) {
      const $list = this.$refs.listRef
      if ($list) {
        const record = {
          id: Date.now(),
          label: `标题 ${Date.now()}`
        }
        $list.insertNextAt(record, row)
      }
    },
    getInsertEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const insertRecords = $list.getInsertRecords()
        VxeUI.modal.message({
          content: `新增行：${insertRecords.length}个`,
          status: 'success'
        })
        console.log('新增：', insertRecords)
      }
    },
    removeEvent(row) {
      const $list = this.$refs.listRef
      if ($list) {
        $list.remove(row)
      }
    },
    getRemoveEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const removeRecords = $list.getRemoveRecords()
        VxeUI.modal.message({
          content: `删除行：${removeRecords.length}个`,
          status: 'success'
        })
        console.log('删除：', removeRecords)
      }
    }
  }
}
</script>
```

### 8. 滚动条

#### 原生滚动条

##### 使用滚动条

**使用滚动条**：不开启 `use-scrollbar` 时使用原生滚动条，示例中列表项宽度超出容器宽度，可以体验原生滚动条的横向滚动效果

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      useScrollbar: false,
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

#### 虚拟滚动条

##### 使用滚动条

**使用滚动条**：默认使用原生滚动条，开启 `use-scrollbar` 后会使用虚拟滚动条，滚动条的样式与行为可以通过 scrollbar-config 进一步调整

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      useScrollbar: true,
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

**是否显示滚动条**：通过 `scrollbar-config`.`xConfig`.`visible` 与 `scrollbar-config`.`yConfig`.`visible` 分别控制横向、纵向滚动条是否显示，示例中通过开关动态切换

```vue
<template>
  <div>
    X:<vxe-switch v-model="scrollbarConfig.xConfig.visible"></vxe-switch> Y:<vxe-switch v-model="scrollbarConfig.yConfig.visible"></vxe-switch>

    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const scrollbarConfig = {
      xConfig: {
        visible: false
      },
      yConfig: {
        visible: false
      }
    }
    const listOptions = {
      height: 400,
      useScrollbar: true,
      scrollbarConfig,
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      scrollbarConfig,
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

##### 滚动条宽度

**滚动条宽度**：通过 `scrollbar-config`.`width` 设置纵向滚动条的厚度，通过 height 设置横向滚动条的厚度，示例中通过滑块动态调整滚动条厚度

```vue
<template>
  <div>
    滚动条宽度：<vxe-slider v-model="listOptions.scrollbarConfig.width" immediate show-tooltip></vxe-slider>

    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

##### 滚动条颜色

**滚动条颜色**：可以通过 CSS 变量修改滚动条背景色，示例中在列表容器上设置 --vxe-ui-scrollbar-track-background-color、--vxe-ui-scrollbar-thumb-background-color 等变量，通过取色器动态调整轨道背景色与滑块背景色

```vue
<template>
  <div>
    轨道背景色：<vxe-color-picker v-model="trackBgColor" :colors="colorList" show-eye-dropper clearable></vxe-color-picker> 滑块背景色：<vxe-color-picker v-model="thumbBgColor" :colors="colorList" show-eye-dropper></vxe-color-picker>

    <vxe-list
      v-bind="listOptions"
      :style="{
        '--vxe-ui-scrollbar-track-background-color': trackBgColor,
        '--vxe-ui-scrollbar-thumb-background-color': thumbBgColor,
        '--vxe-ui-scrollbar-thumb-hover-background-color': thumbHoverBgColor,
        '--vxe-ui-scrollbar-thumb-active-background-color': thumbActiveBgColor
      }"
    >
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 400,
      useScrollbar: true,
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const trackBgColor = 'transparent'
    const thumbBgColor = '#00BFFF'
    const colorList = [
      '#DC143C',
      '#FF1493',
      '#FF00FF',
      '#9932CC',
      '#6A5ACD',
      '#0000FF',
      '#00008B',
      '#778899',
      '#1E90FF',
      '#00BFFF',
      '#5F9EA0',
      '#00FFFF',
      '#008080',
      '#7FFFAA',
      '#3CB371',
      '#8FBC8F',
      '#008000',
      '#7CFC00',
      '#556B2F',
      '#FFFFE0',
      '#FFFF00',
      '#808000',
      '#EEE8AA',
      '#FFD700',
      '#FFA500',
      '#FF4500',
      '#FA8072',
      '#FF0000',
      '#800000',
      '#C0C0C0'
    ]
    return {
      listOptions,
      trackBgColor,
      thumbBgColor,
      colorList
    }
  },
  computed: {
    thumbHoverBgColor() {
      return VxeUI.color.darken(this.thumbBgColor, 5)
    },
    thumbActiveBgColor() {
      return VxeUI.color.darken(this.thumbBgColor, 10)
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

##### 显示位置

**显示位置**：通过 `scrollbar-config`.`xConfig`.`position` 设置横向滚动条的显示位置（top/bottom），通过 `scrollbar-config`.`yConfig`.`position` 设置纵向滚动条的显示位置（left/right），示例中通过单选按钮动态切换 开启 `scrollbar-config`.`padding` 后，滚动区域会预留出滚动条的边距，内容不会与滚动条重叠，示例中通过开关动态切换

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
    边距：<vxe-switch v-model="scrollbarConfig.padding"></vxe-switch>

    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const scrollbarConfig = {
      padding: false,
      xConfig: {
        position: 'top'
      },
      yConfig: {
        position: 'left'
      }
    }
    const listOptions = {
      height: 400,
      useScrollbar: true,
      scrollbarConfig,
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      scrollbarConfig,
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

##### 自动隐藏

**自动隐藏**：开启 `scrollbar-config`.`autoHide` 后，滚动条会在不悬浮时自动隐藏，鼠标悬浮到列表上时再显示，示例中通过开关动态切换

```vue
<template>
  <div>
    自动隐藏:<vxe-switch v-model="listOptions.scrollbarConfig.autoHide"></vxe-switch>

    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      useScrollbar: true,
      scrollbarConfig: {
        autoHide: true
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

##### 悬浮滚动条

**悬浮滚动条**：开启 `scrollbar-config`.`fluentOverlay` 后会使用悬浮叠加滚动条，默认显示为细线，鼠标悬浮到滚动条上时滑块变宽，示例中通过开关动态切换自动隐藏

```vue
<template>
  <div>
    自动隐藏:<vxe-switch v-model="listOptions.scrollbarConfig.autoHide"></vxe-switch>

    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      useScrollbar: true,
      scrollbarConfig: {
        fluentOverlay: true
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

**配合自动隐藏**：在悬浮叠加滚动条的基础上开启 `scrollbar-config`.`autoHide` 后，滚动条会在不悬浮时自动隐藏，示例中通过开关动态切换

```vue
<template>
  <div>
    自动隐藏:<vxe-switch v-model="listOptions.scrollbarConfig.autoHide"></vxe-switch>

    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div v-for="(row, i) in items" :key="i" class="my-list-item">
            <div>{{ row.label }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      useScrollbar: true,
      scrollbarConfig: {
        autoHide: true,
        fluentOverlay: true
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  width: 4000px;
}
</style>
```

### 9. 虚拟滚动 - 海量数据

#### 纵向虚拟滚动

**纵向虚拟滚动**：通过 `virtual-y-config`.`enabled` 启用虚拟滚动，`virtual-y-config`.`gt` 指定大于指定行数时自动启用虚拟滚动，设置为 0 表示总是启用，示例中点击顶部按钮加载不同数量的数据对比渲染耗时

**数据上限**：最大可以支持 80w 行，不同浏览器不同版本理论上限行数不一样

**高度固定**：需要固定容器高度和每行的高度，渲染性能达到极致流畅

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadList(10)">加载10条</vxe-button>
      <vxe-button @click="loadList(50)">加载50条</vxe-button>
      <vxe-button @click="loadList(500)">加载500条</vxe-button>
      <vxe-button @click="loadList(10000)">加载1w条</vxe-button>
      <vxe-button @click="loadList(100000)">加载10w条</vxe-button>
      <vxe-button @click="loadList(250000)">加载25w条</vxe-button>
    </p>

    <vxe-list v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
// 模拟后台
const mockList = []
const getList = (size) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      if (size > mockList.length) {
        for (let i = mockList.length; i < size; i++) {
          mockList.push({
            id: i,
            label: `row_${i}`
          })
        }
      }
      resolve(mockList.slice(0, size))
    }, 100)
  })
}
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        contentField: 'label'
      },
      virtualYConfig: {
        enabled: true,
        gt: 0
      },
      data: []
    }
    return {
      listOptions
    }
  },
  created() {
    this.loadList(200)
  },
  methods: {
    async loadList(size) {
      this.listOptions.loading = true
      this.listOptions.data = await getList(size)
      this.listOptions.loading = false
      const startTime = Date.now()
      await this.$nextTick()
      await VxeUI.modal.message({
        content: `渲染 ${size} 行，用时 ${Date.now() - startTime}毫秒`,
        status: 'info'
      })
    }
  }
}
</script>
```

#### 滚动到指定位置

**滚动到指定位置**：可以通过调用 `scrollTo` 方法将滚动条滚动到指定的像素位置，示例中通过按钮滚动到列表的顶部、中间和底部

```vue
<template>
  <div>
    <vxe-button @click="scrollEvent('top')">滚动到顶部</vxe-button>
    <vxe-button @click="scrollEvent('middle')">滚动到中间</vxe-button>
    <vxe-button @click="scrollEvent('bottom')">滚动到底部</vxe-button>

    <vxe-list ref="listRef" v-bind="listOptions"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      rowConfig: {
        contentField: 'name',
        height: 30
      },
      virtualYConfig: {
        enabled: true
      },
      data: []
    }
    return {
      listOptions
    }
  },
  created() {
    this.loadList()
  },
  methods: {
    loadList() {
      fetch('/resource/json/provinces_list.json')
        .then((res) => res.json())
        .then((data) => {
          this.listOptions.data = data
        })
    },
    scrollEvent(position) {
      const $list = this.$refs.listRef
      if ($list) {
        if (position === 'middle') {
          $list.scrollTo(0, Math.floor(this.listOptions.data.length / 2) * 30)
        } else if (position === 'bottom') {
          $list.scrollTo(0, this.listOptions.data.length * 30)
        } else {
          $list.scrollTo(0, 0)
        }
      }
    }
  }
}
</script>
```

#### 事件监听

**事件监听**：滚动列表时会触发 `scroll` 事件，示例中在控制台输出滚动位置

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions" @scroll="scrollEvent"></vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    return {
      listOptions: {
        height: 300,
        rowConfig: { keyField: 'id', contentField: 'label', isHover: true },
        virtualYConfig: { enabled: true },
        data: [
          { id: '10001', label: '数据10001' },
          { id: '10002', label: '数据10002' },
          { id: '10003', label: '数据10003' },
          { id: '10004', label: '数据10004' },
          { id: '10005', label: '数据10005' },
          { id: '10006', label: '数据10006' },
          { id: '10007', label: '数据10007' },
          { id: '10008', label: '数据10008' },
          { id: '10009', label: '数据10009' },
          { id: '10010', label: '数据10010' },
          { id: '10011', label: '数据10011' },
          { id: '10012', label: '数据10012' },
          { id: '10013', label: '数据10013' },
          { id: '10014', label: '数据10014' },
          { id: '10015', label: '数据10015' },
          { id: '10016', label: '数据10016' },
          { id: '10017', label: '数据10017' },
          { id: '10018', label: '数据10018' },
          { id: '10019', label: '数据10019' },
          { id: '10020', label: '数据10020' }
        ]
      }
    }
  },
  methods: {
    scrollEvent(params) {
      console.log('scroll', params.scrollTop, params.scrollLeft)
    }
  }
}
</script>
```

### 10. 自定义插槽模板

#### 自定义顶部插槽模板

**自定义顶部插槽模板**：通过 header 插槽自定义列表顶部内容，示例中在列表顶部放置了一条公告栏

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #header>
        <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        contentField: 'label'
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: 10001, label: '数据10001' },
        { id: 10002, label: '数据10002' },
        { id: 10003, label: '数据10003' },
        { id: 10004, label: '数据10004' },
        { id: 10005, label: '数据10005' },
        { id: 10006, label: '数据10006' },
        { id: 10007, label: '数据10007' },
        { id: 10008, label: '数据10008' },
        { id: 10009, label: '数据10009' },
        { id: 10010, label: '数据10010' },
        { id: 10011, label: '数据10011' },
        { id: 10012, label: '数据10012' },
        { id: 10013, label: '数据10013' },
        { id: 10014, label: '数据10014' },
        { id: 10015, label: '数据10015' },
        { id: 10016, label: '数据10016' },
        { id: 10017, label: '数据10017' },
        { id: 10018, label: '数据10018' },
        { id: 10019, label: '数据10019' },
        { id: 10020, label: '数据10020' },
        { id: 10021, label: '数据10021' },
        { id: 10022, label: '数据10022' },
        { id: 10023, label: '数据10023' },
        { id: 10024, label: '数据10024' },
        { id: 10025, label: '数据10025' },
        { id: 10026, label: '数据10026' },
        { id: 10027, label: '数据10027' },
        { id: 10028, label: '数据10028' },
        { id: 10029, label: '数据10029' },
        { id: 10030, label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 自定义底部插槽模板

**自定义底部插槽模板**：通过 footer 插槽自定义列表底部内容，示例中在列表底部放置了一条公告栏

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #footer>
        <vxe-notice-bar content="vxe-table 企业级表格组件库、专业的表格库、高性能实现表格的复杂功能；vxe-pc-ui 企业级桌面端组件库，高性能的组件库；vxe-gantt 企业级甘特图，支持任务多维度、里程碑、可拖拽、连接线；vxe-design 可视化设计器，功能强大表单、列表设计器；快速搭建低代码平台、后台管理系统等。"></vxe-notice-bar>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        contentField: 'label'
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: 10001, label: '数据10001' },
        { id: 10002, label: '数据10002' },
        { id: 10003, label: '数据10003' },
        { id: 10004, label: '数据10004' },
        { id: 10005, label: '数据10005' },
        { id: 10006, label: '数据10006' },
        { id: 10007, label: '数据10007' },
        { id: 10008, label: '数据10008' },
        { id: 10009, label: '数据10009' },
        { id: 10010, label: '数据10010' },
        { id: 10011, label: '数据10011' },
        { id: 10012, label: '数据10012' },
        { id: 10013, label: '数据10013' },
        { id: 10014, label: '数据10014' },
        { id: 10015, label: '数据10015' },
        { id: 10016, label: '数据10016' },
        { id: 10017, label: '数据10017' },
        { id: 10018, label: '数据10018' },
        { id: 10019, label: '数据10019' },
        { id: 10020, label: '数据10020' },
        { id: 10021, label: '数据10021' },
        { id: 10022, label: '数据10022' },
        { id: 10023, label: '数据10023' },
        { id: 10024, label: '数据10024' },
        { id: 10025, label: '数据10025' },
        { id: 10026, label: '数据10026' },
        { id: 10027, label: '数据10027' },
        { id: 10028, label: '数据10028' },
        { id: 10029, label: '数据10029' },
        { id: 10030, label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 自定义内容插槽模板

**自定义内容插槽模板**：通过 content 插槽自定义每一行的内容，插槽参数为当前行数据，列表会自动处理虚拟滚动，示例中通过 `row-config`.`height` 设置行高为 60 并渲染了头像、标题与描述

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #content="{ row }">
        <div class="my-list-item">
          <div class="my-list-img">
            <vxe-image :src="row.imgUrl" width="50" circle></vxe-image>
          </div>
          <div class="my-list-describe">
            <div class="my-list-title">标题： {{ row.label }}</div>
            <div>描述： {{ row.describe }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
// 模拟后台
const mockList = []
const getList = (size) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      if (size > mockList.length) {
        for (let i = mockList.length; i < size; i++) {
          mockList.push({
            id: i,
            label: `标题：${i}`,
            describe: `说明 ${i}`,
            imgUrl: i % 5 ? 'https://vxeui.com/resource/avatarImg/avatar7.jpeg' : i % 3 ? 'https://vxeui.com/resource/avatarImg/avatar3.jpeg' : 'https://vxeui.com/resource/avatarImg/avatar5.jpeg'
          })
        }
      }
      resolve(mockList.slice(0, size))
    }, 100)
  })
}
export default {
  data() {
    const listOptions = {
      height: 600,
      loading: false,
      rowConfig: {
        height: 60
      },
      virtualYConfig: {
        enabled: true
      },
      data: []
    }
    return {
      listOptions
    }
  },
  mounted() {
    this.loadList(200)
  },
  methods: {
    async loadList(size) {
      this.listOptions.loading = true
      this.listOptions.data = await getList(size)
      this.listOptions.loading = false
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  display: flex;
  flex-direction: row;
  align-items: center;
}
.my-list-describe {
  padding-left: 8px;
}
.my-list-title {
  font-weight: bold;
}
</style>
```

#### 自定义默认插槽模板

**自定义默认插槽模板**：通过 default 插槽自定义列表内容的渲染方式，插槽参数 items 为当前可视区域的行数据，结合虚拟滚动只渲染可视区域的行，示例中自定义了每一行的头像、标题与描述

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #default="{ items }">
        <div class="my-list-wrapper">
          <div class="my-list-item" v-for="(row, i) in items" :key="i">
            <div class="my-list-img">
              <vxe-image :src="row.imgUrl" width="50" circle></vxe-image>
            </div>
            <div class="my-list-describe">
              <div class="my-list-title">标题： {{ row.label }}</div>
              <div>描述： {{ row.describe }}</div>
            </div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
// 模拟后台
const mockList = []
const getList = (size) => {
  return new Promise((resolve) => {
    setTimeout(() => {
      if (size > mockList.length) {
        for (let i = mockList.length; i < size; i++) {
          mockList.push({
            id: i,
            label: `标题：${i}`,
            describe: `说明 ${i}`,
            imgUrl: i % 5 ? 'https://vxeui.com/resource/avatarImg/avatar11.jpeg' : i % 3 ? 'https://vxeui.com/resource/avatarImg/avatar8.jpeg' : 'https://vxeui.com/resource/avatarImg/avatar2.jpeg'
          })
        }
      }
      resolve(mockList.slice(0, size))
    }, 100)
  })
}
export default {
  data() {
    const listOptions = {
      height: 600,
      loading: false,
      virtualYConfig: {
        enabled: true
      },
      data: []
    }
    return {
      listOptions
    }
  },
  mounted() {
    this.loadList(200)
  },
  methods: {
    async loadList(size) {
      this.listOptions.loading = true
      this.listOptions.data = await getList(size)
      this.listOptions.loading = false
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  height: 60px;
}
.my-list-describe {
  padding-left: 8px;
}
.my-list-title {
  font-weight: bold;
}
</style>
```

#### 自定义右侧插槽模板

**自定义右侧插槽模板**：通过 extra 插槽自定义列表行右侧的内容，插槽参数可以获取当前行数据，示例中为每一行添加了查看链接与删除按钮

```vue
<template>
  <div>
    <vxe-list v-bind="listOptions">
      <template #extra="{ row }">
        <vxe-link href="https://vxeui.com/" status="primary">查看（{{ row.label }}）</vxe-link>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill">删除</vxe-button>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
      rowConfig: {
        contentField: 'label'
      },
      virtualYConfig: {
        enabled: true
      },
      data: [
        { id: 10001, label: '数据10001' },
        { id: 10002, label: '数据10002' },
        { id: 10003, label: '数据10003' },
        { id: 10004, label: '数据10004' },
        { id: 10005, label: '数据10005' },
        { id: 10006, label: '数据10006' },
        { id: 10007, label: '数据10007' },
        { id: 10008, label: '数据10008' },
        { id: 10009, label: '数据10009' },
        { id: 10010, label: '数据10010' },
        { id: 10011, label: '数据10011' },
        { id: 10012, label: '数据10012' },
        { id: 10013, label: '数据10013' },
        { id: 10014, label: '数据10014' },
        { id: 10015, label: '数据10015' },
        { id: 10016, label: '数据10016' },
        { id: 10017, label: '数据10017' },
        { id: 10018, label: '数据10018' },
        { id: 10019, label: '数据10019' },
        { id: 10020, label: '数据10020' },
        { id: 10021, label: '数据10021' },
        { id: 10022, label: '数据10022' },
        { id: 10023, label: '数据10023' },
        { id: 10024, label: '数据10024' },
        { id: 10025, label: '数据10025' },
        { id: 10026, label: '数据10026' },
        { id: 10027, label: '数据10027' },
        { id: 10028, label: '数据10028' },
        { id: 10029, label: '数据10029' },
        { id: 10030, label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  }
}
</script>
```

#### 自定义拖拽提示模板

**自定义拖拽提示模板**：通过 drag-tip 插槽自定义拖拽时的提示内容，插槽参数包含当前行数据与默认提示文本，示例中拖拽行时显示「移动行：标签」，需配合 `drag-config` 启用拖拽使用

```vue
<template>
  <div>
    <vxe-button status="success" @click="resultEvent">获取数据</vxe-button>

    <vxe-list ref="listRef" v-bind="listOptions">
      <template #drag-tip="{ row }">
        <div class="my-list-drag-tip">移动行：{{ row.label }}</div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
export default {
  data() {
    const listOptions = {
      height: 400,
      loading: false,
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
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    return {
      listOptions
    }
  },
  methods: {
    resultEvent() {
      const $list = this.$refs.listRef
      if ($list) {
        const listData = $list.getFullData()
        console.log(listData)
      }
    }
  }
}
</script>
```

### 11. 功能示例

#### 纵向虚拟列表

**纵向虚拟列表**：将大数组按需切割成可视区 items 条数进行渲染，拥有最高性能的虚拟列表渲染能力，使渲染性能大幅提升。示例中开启 `virtual-y-config`.`enabled` 并将 `virtual-y-config`.`gt` 设置为 0 表示总是启用虚拟滚动，`virtual-y-config`.`sItem` 指定列表项的选择器，可以点击按钮加载不同数量的数据对比渲染耗时

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadList(10)">加载10条</vxe-button>
      <vxe-button @click="loadList(500)">加载500条</vxe-button>
      <vxe-button @click="loadList(10000)">加载1w条</vxe-button>
      <vxe-button @click="loadList(100000)">加载10w条</vxe-button>
      <vxe-button @click="loadList(250000)">加载25w条</vxe-button>
    </p>

    <vxe-list class="my-vn-list" v-bind="listOptions">
      <template #default="{ items }">
        <div v-for="(row, i) in items" :key="i" class="my-list-item">
          <div class="my-list-img">
            <vxe-image :src="row.imgUrl" width="50" circle></vxe-image>
          </div>
          <div class="my-list-describe">
            <div class="my-list-title">{{ row.label }}</div>
            <div>{{ row.describe }}</div>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 600,
      loading: false,
      virtualYConfig: {
        enabled: true,
        gt: 0,
        sItem: '.my-list-item'
      },
      data: []
    }
    return {
      listOptions
    }
  },
  created() {
    this.loadList(200)
  },
  methods: {
    loadList(size) {
      this.listOptions.loading = true
      setTimeout(() => {
        const mockList = []
        for (let i = 0; i < size; i++) {
          mockList.push({
            id: i,
            label: `标题标题标题：${i}`,
            describe: `描述描述描述描述描述描述描述描述描述 ${i}`,
            imgUrl: i % 5 ? 'https://vxeui.com/resource/avatarImg/avatar7.jpeg' : i % 3 ? 'https://vxeui.com/resource/avatarImg/avatar3.jpeg' : 'https://vxeui.com/resource/avatarImg/avatar5.jpeg'
          })
        }
        this.listOptions.data = mockList
        this.listOptions.loading = false
        const startTime = Date.now()
        this.$nextTick().then(() => {
          VxeUI.modal.message({
            content: `渲染 ${size} 行，用时 ${Date.now() - startTime}毫秒`,
            status: 'info'
          })
        })
      }, 100)
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-item {
  display: flex;
  flex-direction: row;
  align-items: center;
  height: 60px;
}
.my-list-describe {
  padding-left: 8px;
}
.my-list-title {
  font-weight: bold;
}
</style>
```

#### 实现轻量级虚拟表格

**实现轻量级虚拟表格**：将大数组按需切割成可视区 items 条数进行渲染，拥有最高性能的虚拟列表渲染能力，使渲染性能大幅提升。示例中开启 `virtual-y-config`.`enabled` 并通过 `virtual-y-config`.`sItem` 指定行的选择器，用原生 table 渲染表格内容

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadList(10)">加载10条</vxe-button>
      <vxe-button @click="loadList(500)">加载500条</vxe-button>
      <vxe-button @click="loadList(10000)">加载1w条</vxe-button>
      <vxe-button @click="loadList(100000)">加载10w条</vxe-button>
      <vxe-button @click="loadList(250000)">加载25w条</vxe-button>
    </p>

    <vxe-list class="my-table-list" v-bind="listOptions">
      <template #default="{ items }">
        <table>
          <thead>
            <tr>
              <th>列1</th>
              <th>列2</th>
              <th>列3</th>
              <th>列4</th>
              <th>列5</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="row in items" :key="row.id" class="my-tr">
              <td>{{ row.col1 }}</td>
              <td>{{ row.col2 }}</td>
              <td>{{ row.col3 }}</td>
              <td>{{ row.col4 }}</td>
              <td>{{ row.col5 }}</td>
            </tr>
          </tbody>
        </table>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 600,
      loading: false,
      virtualYConfig: {
        enabled: true,
        gt: 0,
        sItem: '.my-tr'
      },
      data: []
    }
    return {
      listOptions
    }
  },
  created() {
    this.loadList(200)
  },
  methods: {
    loadList(size) {
      this.listOptions.loading = true
      setTimeout(() => {
        const mockList = []
        for (let i = 0; i < size; i++) {
          mockList.push({
            id: i,
            col1: `row ${i} col1`,
            col2: `row ${i} col2`,
            col3: `row ${i} col3`,
            col4: `row ${i} col4`,
            col5: `row ${i} col5`
          })
        }
        this.listOptions.data = mockList
        this.listOptions.loading = false
        const startTime = Date.now()
        this.$nextTick().then(() => {
          VxeUI.modal.message({
            content: `渲染 ${size} 行，用时 ${Date.now() - startTime}毫秒`,
            status: 'info'
          })
        })
      }, 100)
    }
  }
}
</script>

<style lang="scss" scoped>
.my-table-list {
  border: 1px solid #e8eaec;
  table {
    width: 100%;
    text-align: center;
    border-spacing: 0;
  }
  tr {
    height: 34px;
    &:hover {
      background-color: #f5f7fa;
    }
  }
  th {
    height: 40px;
    background-color: #f8f8f9;
    position: sticky;
    top: 0;
  }
  th,
  td {
    border-bottom: 1px solid #e8eaec;
    border-right: 1px solid #e8eaec;
  }
}
</style>
```

**冻结列**：实现带冻结列的表格，在虚拟列表的基础上结合 CSS sticky 定位冻结首列与末列，横向滚动时首列固定在左侧、末列固定在右侧

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadList(10)">加载10条</vxe-button>
      <vxe-button @click="loadList(500)">加载500条</vxe-button>
      <vxe-button @click="loadList(10000)">加载1w条</vxe-button>
      <vxe-button @click="loadList(100000)">加载10w条</vxe-button>
      <vxe-button @click="loadList(250000)">加载25w条</vxe-button>
    </p>

    <vxe-list class="my-table-list" v-bind="listOptions">
      <template #default="{ items }">
        <table style="width: 2600px">
          <colgroup>
            <col style="width: 100px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 200px" />
            <col style="width: 100px" />
          </colgroup>
          <thead>
            <tr>
              <th>列1</th>
              <th>列2</th>
              <th>列3</th>
              <th>列4</th>
              <th>列5</th>
              <th>列6</th>
              <th>列7</th>
              <th>列8</th>
              <th>列9</th>
              <th>列10</th>
              <th>列11</th>
              <th>列12</th>
              <th>列13</th>
              <th>列14</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="row in items" :key="row.id" class="my-tr" :class="`row-${row.index}`">
              <td>{{ row.col1 }}</td>
              <td>{{ row.col2 }}</td>
              <td>{{ row.col3 }}</td>
              <td>{{ row.col4 }}</td>
              <td>{{ row.col5 }}</td>
              <td>{{ row.col6 }}</td>
              <td>{{ row.col7 }}</td>
              <td>{{ row.col8 }}</td>
              <td>{{ row.col9 }}</td>
              <td>{{ row.col10 }}</td>
              <td>{{ row.col11 }}</td>
              <td>{{ row.col12 }}</td>
              <td>{{ row.col13 }}</td>
              <td>{{ row.col14 }}</td>
            </tr>
          </tbody>
        </table>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions = {
      height: 600,
      loading: false,
      virtualYConfig: {
        enabled: true,
        gt: 0,
        sItem: '.my-tr'
      },
      data: []
    }
    return {
      listOptions
    }
  },
  created() {
    this.loadList(200)
  },
  methods: {
    loadList(size) {
      this.listOptions.loading = true
      setTimeout(() => {
        const mockList = []
        for (let i = 0; i < size; i++) {
          mockList.push({
            id: i,
            index: i,
            col1: `row ${i} col1`,
            col2: `row ${i} col2`,
            col3: `row ${i} col3`,
            col4: `row ${i} col4`,
            col5: `row ${i} col5`,
            col12: `row ${i} col12`,
            col13: `row ${i} col13`,
            col14: `row ${i} col14`
          })
        }
        this.listOptions.data = mockList
        this.listOptions.loading = false
        const startTime = Date.now()
        this.$nextTick().then(() => {
          VxeUI.modal.message({
            content: `渲染 ${size} 行，用时 ${Date.now() - startTime}毫秒`,
            status: 'info'
          })
        })
      }, 100)
    }
  }
}
</script>

<style lang="scss" scoped>
.my-table-list {
  border: 1px solid #e8eaec;
  table {
    width: 100%;
    text-align: center;
    border-spacing: 0;
  }
  tr {
    height: 34px;
    &:hover {
      background-color: #f5f7fa;
    }
  }
  th {
    height: 40px;
    background-color: #f8f8f9;
    position: sticky;
    top: 0;
    z-index: 5;
    &:first-child {
      top: 0;
      left: 0;
      z-index: 7;
    }
    &:last-child {
      right: 0;
      border-left: 1px solid #e8eaec;
      z-index: 7;
    }
  }
  td {
    &:first-child {
      position: sticky;
      left: 0;
      z-index: 3;
    }
    &:last-child {
      position: sticky;
      right: 0;
      border-left: 1px solid #e8eaec;
      z-index: 3;
    }
  }
  th,
  td {
    border-bottom: 1px solid #e8eaec;
    border-right: 1px solid #e8eaec;
    background-color: #fff;
  }
}
</style>
```

#### 实现列表穿梭框选择

**实现列表穿梭框选择**：实现列表穿梭框选择，支持点击选择或者跨列表直接拖拽，示例中两个列表均开启了 `show-checkbox`，通过中间的按钮将勾选的数据在两个列表之间移动

**主键要求**：跨列表拖拽需要确保数据主键不重复，通过 `row-config`.`keyField` 指定主键字段名

```vue
<template>
  <div>
    <vxe-button status="success" @click="resultEvent1">获取数据1</vxe-button>
    <vxe-button status="success" @click="resultEvent2">获取数据2</vxe-button>
    <div class="my-list-transfer">
      <div class="my-list-transfer-left">
        <vxe-list ref="listRef1" v-bind="listOptions1"></vxe-list>
      </div>
      <div class="my-list-transfer-handle">
        <vxe-button-group vertical>
          <vxe-button status="primary" icon="vxe-icon-arrow-double-right" style="width: 100%" @click="addEvent"></vxe-button>
          <vxe-button status="error" icon="vxe-icon-arrow-double-left" style="width: 100%" @click="delEvent"></vxe-button>
        </vxe-button-group>
      </div>
      <div class="my-list-transfer-right">
        <vxe-list ref="listRef2" v-bind="listOptions2"></vxe-list>
      </div>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const listOptions1 = {
      height: '100%',
      showCheckbox: true,
      rowConfig: {
        keyField: 'id'
      },
      dragConfig: {
        isCrossListDrag: true
      },
      data: [
        { id: '10001', label: '数据10001' },
        { id: '10002', label: '数据10002' },
        { id: '10003', label: '数据10003' },
        { id: '10004', label: '数据10004' },
        { id: '10005', label: '数据10005' },
        { id: '10006', label: '数据10006' },
        { id: '10007', label: '数据10007' },
        { id: '10008', label: '数据10008' },
        { id: '10009', label: '数据10009' },
        { id: '10010', label: '数据10010' },
        { id: '10011', label: '数据10011' },
        { id: '10012', label: '数据10012' },
        { id: '10013', label: '数据10013' },
        { id: '10014', label: '数据10014' },
        { id: '10015', label: '数据10015' },
        { id: '10016', label: '数据10016' },
        { id: '10017', label: '数据10017' },
        { id: '10018', label: '数据10018' },
        { id: '10019', label: '数据10019' },
        { id: '10020', label: '数据10020' },
        { id: '10021', label: '数据10021' },
        { id: '10022', label: '数据10022' },
        { id: '10023', label: '数据10023' },
        { id: '10024', label: '数据10024' },
        { id: '10025', label: '数据10025' },
        { id: '10026', label: '数据10026' },
        { id: '10027', label: '数据10027' },
        { id: '10028', label: '数据10028' },
        { id: '10029', label: '数据10029' },
        { id: '10030', label: '数据10030' }
      ]
    }
    const listOptions2 = {
      height: '100%',
      showCheckbox: true,
      rowConfig: {
        keyField: 'id'
      },
      dragConfig: {
        isCrossListDrag: true
      },
      data: []
    }
    return {
      listOptions1,
      listOptions2
    }
  },
  methods: {
    addEvent() {
      const $list1 = this.$refs.listRef1
      const $list2 = this.$refs.listRef2
      if ($list1 && $list2) {
        const selectRecords = $list1.getCheckboxRecords()
        if (selectRecords.length) {
          $list1.clearCheckboxRow()
          $list1.remove(selectRecords)
          $list2.insertAt(selectRecords, -1)
        } else {
          VxeUI.modal.message({
            content: '请勾选左侧数据',
            status: 'warning'
          })
        }
      }
    },
    delEvent() {
      const $list1 = this.$refs.listRef1
      const $list2 = this.$refs.listRef2
      if ($list1 && $list2) {
        const selectRecords = $list2.getCheckboxRecords()
        if (selectRecords.length) {
          $list2.clearCheckboxRow()
          $list2.remove(selectRecords)
          $list1.insertAt(selectRecords, -1)
        } else {
          VxeUI.modal.message({
            content: '请勾选右侧数据',
            status: 'warning'
          })
        }
      }
    },
    resultEvent1() {
      const $list1 = this.$refs.listRef1
      if ($list1) {
        const { insertRecords, removeRecords } = $list1.getRecordset()
        const listData = $list1.getFullData()
        VxeUI.modal.message({
          content: `新增：${insertRecords.length} 删除：${removeRecords.length} 现有：${listData.length}`,
          status: 'success'
        })
      }
    },
    resultEvent2() {
      const $list2 = this.$refs.listRef2
      if ($list2) {
        const { insertRecords, removeRecords } = $list2.getRecordset()
        const listData = $list2.getFullData()
        VxeUI.modal.message({
          content: `新增：${insertRecords.length} 删除：${removeRecords.length} 现有：${listData.length}`,
          status: 'success'
        })
      }
    }
  }
}
</script>

<style lang="scss" scoped>
.my-list-transfer {
  display: flex;
  height: 400px;
  overflow: hidden;
}
.my-list-transfer-handle {
  display: flex;
  flex-direction: column;
  justify-content: center;
  flex-shrink: 0;
  padding: 0 5px;
  width: 50px;
}
.my-list-transfer-left,
.my-list-transfer-right {
  width: 50%;
  padding: 8px;
  border-radius: 4px;
  border: 1px solid #999999;
  overflow: hidden;
}
</style>
```

#### 实现栅格化列表

**实现栅格化列表**：将一个列表的每一行按指定元素数量来显示，示例中先将数据按指定数量分组，再通过 CSS 设置每行显示 2～5 格，可以点击按钮切换格数

```vue
<template>
  <div>
    <div>
      <vxe-button @click="loadList(200, 2)">2格</vxe-button>
      <vxe-button @click="loadList(200, 3)">3格</vxe-button>
      <vxe-button @click="loadList(200, 4)">4格</vxe-button>
      <vxe-button @click="loadList(200, 5)">5格</vxe-button>
    </div>

    <vxe-list class="my-multicol-list" :class="`col-${chunkSize}`" v-bind="listOptions">
      <template #default="{ items }">
        <div v-for="(row, i) in items" :key="i" class="my-list-item">
          <div v-for="(item, j) in row.colList" :key="j" class="my-list-img">
            <vxe-image :src="item.imgUrl" height="100%" width="100%"></vxe-image>
          </div>
        </div>
      </template>
    </vxe-list>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const listOptions = {
      height: 600,
      loading: false,
      virtualYConfig: {
        enabled: true,
        gt: 0,
        sItem: '.my-list-item'
      },
      data: []
    }
    return {
      listOptions,
      chunkSize: 3
    }
  },
  created() {
    this.loadList(200)
  },
  methods: {
    loadList(nSize = 3, cSize = 3) {
      this.chunkSize = cSize
      this.listOptions.loading = true
      setTimeout(() => {
        const mockList = []
        for (let i = 0; i < nSize; i++) {
          mockList.push({
            id: i,
            imgUrl: i % 5 ? 'https://vxeui.com/resource/avatarImg/avatar3.jpeg' : i % 3 ? 'https://vxeui.com/resource/avatarImg/avatar4.jpeg' : 'https://vxeui.com/resource/avatarImg/avatar13.jpeg'
          })
        }
        this.listOptions.data = XEUtils.chunk(mockList, this.chunkSize).map((list) => {
          return {
            colList: list
          }
        })
        this.listOptions.loading = false
      }, 200)
    }
  }
}
</script>

<style lang="scss" scoped>
.my-multicol-list {
  &.col-2 {
    .my-list-img {
      width: 50%;
    }
  }
  &.col-3 {
    .my-list-img {
      width: 33.33%;
    }
  }
  &.col-4 {
    .my-list-img {
      width: 25%;
    }
  }
  &.col-5 {
    .my-list-img {
      width: 20%;
    }
  }
}
.my-list-item {
  display: flex;
  flex-direction: row;
  align-items: center;
}
.my-list-img {
  padding: 10px;
}
</style>
```

## API

### vxe-list Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| data | any[] |  |  |  | 列表数据 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| loading | boolean |  |  |  | 是否加载中 |  |
| height | number \| string |  |  |  | 列表高度 |  |
| class-name | string |  |  |  | 附加 className |  |
| auto-resize | boolean | false |  |  | 自动监听父元素的变化去重新计算列表（对于父元素可能存在动态变化的场景可能会用到） |  |
| sync-resize | boolean \| string \| number |  |  |  | 自动跟随某个属性的变化去重新计算列表，和手动调用 recalculate 方法是一样的效果（对于通过某个属性来控制显示/隐藏切换的场景可能会用到） |  |
| row-config | any |  |  | 3.15.12 | 行配置项 |  |
| row-config.useKey | boolean | true |  |  | 是否需要为每一行的 VNode 设置 key 属性 |  |
| row-config.keyField | string |  |  |  | 自定义行数据唯一主键的字段名 |  |
| row-config.contentField | string | label |  |  | 显示内容字段名 |  |
| row-config.height | number \| string |  |  |  | 行高 |  |
| row-config.className | string \| (({ row }) => string) |  |  |  | 给每一行附加 className |  |
| row-config.isHover | boolean | false |  |  | 当鼠标移到行时，是否要高亮当前行 |  |
| row-config.padding | boolean | false |  |  | 是否显示内边距 |  |
| menu-config | VxeListPropTypes.MenuConfig |  |  | 3.15.26 | 右键菜单配置项 |  |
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
| menu-config.visibleMethod | ({ row, options }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |  |
| drag-config | any |  |  | 3.15.12 | 行拖拽配置项 |  |
| drag-config.showIcon | boolean | true |  |  | 显示触发按钮图标 |  |
| drag-config.showDragTip | boolean | true |  |  | 显示拖拽提示，拖拽过程中显示信息 |  |
| drag-config.trigger | string | default | default,row |  | 触发方式，支持默认default、行row |  |
| drag-config.isCrossListDrag | boolean | false |  |  | 是否允许在不同列表之间进行拖拽 |  |
| drag-config.showGuidesStatus | boolean | true |  |  | 是否显示拖拽辅助状态显示 |  |
| drag-config.disabledMethod | ({ row }) => boolean |  |  |  | 是否禁用拖拽按钮，该返回值决定是否为拖拽按钮禁用状态 |  |
| drag-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否显示拖拽按钮，该返回值决定该行是否显示拖拽按钮 |  |
| drag-config.animation | boolean | true |  |  | 是否显示拖拽动画 |  |
| drag-config.dragStartMethod | ({ row }) => boolean |  |  |  | 拖拽开始时，可以通过返回值是否允许拖拽 |  |
| drag-config.dragEndMethod | ({ newRow, oldRow, dragRow, dragPos }) => Promise<boolean> \| boolean |  |  |  | 拖拽结束时，可以通过返回值是否插入目标位置 |  |
| drag-config.tooltipMethod | ({ row }) => string |  |  |  | 自定义提示内容 |  |
| show-radio | boolean | false |  | 3.15.12 | 是否显示单选框 |  |
| check-row-key | string |  |  | 3.15.12 | 绑定单选框值，支持双向同步 |  |
| radio-config | any |  |  | 3.15.12 | 单选框配置项 |  |
| radio-config.strict | boolean |  |  |  | 严格模式，选中后不能取消 |  |
| radio-config.highlight | boolean |  |  |  | 高亮选中行 |  |
| radio-config.showIcon | boolean |  |  |  | 显示图标 |  |
| radio-config.trigger | string |  | default,row |  | 触发方式 |  |
| radio-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 radio 是否显示 |  |
| radio-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许选中的方法，该方法的返回值用来决定这一行的 radio 是否可以选中 |  |
| show-checkbox | boolean | false |  | 3.15.12 | 是否显示复选框 |  |
| check-row-keys | any[] |  |  | 3.15.12 | 绑定复选框值，支持双向同步 |  |
| checkbox-config | any |  |  | 3.15.12 | 复选框配置项 |  |
| checkbox-config.strict | boolean |  |  |  | 严格模式，当数据为空或全部禁用时，列头的复选框为禁用状态 |  |
| checkbox-config.highlight | boolean |  |  |  | 高亮勾选行 |  |
| checkbox-config.showIcon | boolean |  |  |  | 显示图标 |  |
| checkbox-config.trigger | string |  | default,row |  | 触发方式 |  |
| checkbox-config.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 checkbox 是否显示 |  |
| checkbox-config.checkMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法的返回值用来决定这一行的 checkbox 是否可以勾选 |  |
| virtual-y-config | any |  |  |  | 纵向滚动配置 |  |
| virtual-y-config.enabled | boolean | true |  |  | 是否启用 |  |
| virtual-y-config.gt | number | 100 |  |  | 指定大于指定节点时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| virtual-y-config.oSize | number | 0 |  |  | 指定每次渲染的数据额外数据，额外数据越大渲染次数就越少，但每次渲染耗时就越久 |  |
| virtual-y-config.sItem | string |  |  |  | 指定行元素的选择器 |  |
| use-scrollbar | boolean | false |  | 3.20.0 | 是否使用虚拟滚动条 |  |
| scrollbar-config | VxeListPropTypes.ScrollbarConfig |  |  | 3.20.0 | 滚动条配置项 |  |
| scrollbar-config.width | number \| string |  |  | 3.20.1 | 滚动条宽度 |  |
| scrollbar-config.height | number \| string |  |  | 3.20.1 | 滚动条高度 |  |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |  |
| scrollbar-config.visible | boolean | true |  | 3.20.1 |  |  |
| scrollbar-config.xConfig |  |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |  |

### vxe-list Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { items } |  |  | 自定义列表内容插槽模板 |
| header |  | { items } |  | 3.15.12 | 自定义顶部插槽模板 |
| footer |  | { items } |  | 3.15.12 | 自定义底部插槽模板 |
| content |  | { row } |  | 3.15.12 | 自定义行内容插槽模板 |
| extra |  | { row } |  | 3.15.26 | 自定义内容右侧模板 |
| drag-tip |  | { row, tipContent } |  | 3.21.31 | 自定义拖拽提示模板 |

### vxe-list Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| row-click |  | { row, $event } |  | 3.15.12 | 当点击行时会触发该事件 |
| row-dblclick |  | { row, triggerCurrent, triggerRadio, triggerCheckbox , $event } |  | 3.15.12 | 当双击行时会触发该事件 |
| scroll |  | { $event } |  |  | 列表滚动时会触发该事件 |
| current-change |  | { row, checked, $event } |  | 3.15.12 | 用于 row-config.isCurrent 行被选中时会触发该事件 |
| radio-change |  | { row, value, checked, $event } |  | 3.15.12 | 用于 show-radio 单选框值被改变时会触发该事件 |
| checkbox-change |  | { row, value, checked, $event } |  | 3.15.12 | 用于 show-checkbox 复选框值被改变时会触发该事件 |
| checkbox-all |  | { checked, $event } |  | 3.15.12 | 只对 show-checkbox 有效，当手动勾选全选时触发的事件 |
| row-dragstart |  | { row, $event } |  | 3.15.12 | 用于 drag-config，当行开始拖拽时会触发该事件 |
| row-dragover |  | { oldRow, targetRow, dragRow, dragPos, $event } |  | 3.15.12 | 用于 drag-config，当行拖拽过程中会触发该事件 |
| row-dragend |  | { oldRow, targetRow, dragRow, dragPos, _index: {newIndex, oldIndex}, $event } |  | 3.15.12 | 用于 drag-config，当行拖拽结束时会触发该事件 |
| row-remove-dragend |  | { row, $event } |  | 3.15.24 | 用于 drag-config.isCrossListDrag，当行被跨列表拖拽到新列表被移除时会触发该事件 |
| row-insert-dragend |  | { oldRow, targetRow, dragRow, dragPos, _index: {newIndex, oldIndex}, $event } |  | 3.15.24 | 用于 drag-config.isCrossListDrag，当行被跨列表拖拽到新列表插入时会触发该事件 |
| row-menu |  | { row, $event } |  | 3.15.26 | 在该行中右键时会触发该事件 |
| menu-click |  | { row, menu, $event } |  | 3.15.26 | 只对 menu-config 配置时有效，当点击右键菜单时会触发该事件 |

### vxe-list Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| loadData(data) | Promise | data: array |  |  | 加载数据 |
| reloadData(data) | Promise | data: array |  |  | 加载数据并清除所有状态 |
| getFullData() | any[] |  |  | 3.15.12 | 获取全量数据 |
| recalculate() | Promise |  |  |  | 重新计算样式 |
| scrollTo(x, y) | Promise | x: { top, left } \| number \| null, y?: number |  |  | 如果有滚动条，则滚动到对应的位置 |
| refreshScroll() | Promise |  |  |  | 刷新滚动操作，手动同步滚动相关位置 |
| clearScroll() | Promise |  |  |  | 手动清除滚动相关信息，还原到初始状态 |
| getRowKey(row) | string | row: any |  | 3.15.12 | 获取主键 |
| eqRowKey(rowKey1, rowKey2) | boolean | rowKey1: string, rowKey2: string |  | 3.15.12 | 判断主键是否相同 |
| eqRow(row1, row2) | boolean | row1: any, row2: any |  | 3.15.12 | 判断行是否相同 |
| eqRowByKey(row1, rowKey2) | boolean | row1: any, rowKey2: string |  | 3.15.12 | 根据行判断主键是否相同 |
| findRow(list, row) | any | list: any[], row: any |  | 3.15.12 | 根据行查找 |
| findRowByKey(list, rowKey) | any | list: any[], rowKey: string |  | 3.15.12 | 根据主键查找 |
| findRowIndexOf(list, row) | number | list: any[], row: any |  | 3.15.12 | 根据行查找索引 |
| findRowIndexOfByKey(list, rowKey) | number | list: any[], rowKey: string |  | 3.15.12 | 根据主键查找索引 |
| isCheckedByRadioRowKey(rowKey) | boolean | rowKey: string |  | 3.15.12 | 用于 show-radio，判断单选行数据是否勾选 |
| isCheckedByRadioRow(row) | boolean | row: any |  | 3.15.12 | 用于 show-radio，判断单选行数据是否勾选 |
| isCheckedByCheckboxRowKey(rowKey) | boolean | rowKey: string |  | 3.15.12 | 用于 show-checkbox，判断复选行数据是否勾选 |
| isCheckedByCheckboxRow(row) | boolean | row: any |  | 3.15.12 | 用于 show-checkbox，判断复选行数据是否勾选 |
| setCurrentRow(row) | Promise | row: any |  | 3.15.12 | 用于 row-config.isCurrent，设置指定行为高亮状态 |
| setCurrentRowByKey(rowKey) | Promise | rowKey: string |  | 3.15.12 | 只对 show-radio 有效，根据主键设置当前行 |
| getCurrentRow() | any |  |  | 3.15.12 | 只对 show-radio 有效，获取当前行已选的行 |
| getCurrentRowKey() | string |  |  | 3.15.12 | 只对 show-radio 有效，获取当前行已选的主键 |
| clearCurrentRow() | Promise |  |  | 3.15.12 | 用于 row-config.isCurrent，手动清空当前高亮的状态 |
| setRadioRow(row) | Promise | row: any |  | 3.15.12 | 用于 show-radio 单选框，设置指定行为选中状态 |
| setRadioRowByKey(rowKey) | Promise | rowKey: string |  | 3.15.12 | 只对 show-radio 有效，根据主键设置单选 |
| getRadioRow() | any |  |  | 3.15.12 | 只对 show-radio 有效，获取单选框已选的行 |
| getRadioRowKey() | string |  |  | 3.15.12 | 只对 show-radio 有效，获取单选框已选的主键 |
| clearRadioRow() | Promise |  |  | 3.15.12 | 用于 show-radio，手动清空用户的选择 |
| setCheckboxRow(row, checked) | Promise | row: any, checked: boolean |  | 3.15.12 | 用于 show-checkbox 复选框，设置行为选中状态，第二个参数为选中与否 |
| setCheckboxRowByKey(rowKeys, checked) | Promise | rowKeys: string, checked: boolean |  | 3.15.12 | 只对 show-checkbox 有效，根据主键设置复选框 |
| getCheckboxRecords() | any[] |  |  | 3.16.6 | 只对 show-checkbox 有效，获取复选框已选的行 |
| getCheckboxRows() | any[] |  |  | 3.15.12 | 只对 show-checkbox 有效，获取复选框已选的行 |
| getCheckboxRowKeys() | string[] |  |  | 3.15.12 | 只对 show-checkbox 有效，获取复选框已选的主键 |
| clearCheckboxRow() | Promise |  |  | 3.15.12 | 用于 show-checkbox，手动清空用户的选择 |
| setAllCheckboxRow(checked) | Promise | checked: boolean |  | 3.15.12 | 用于 show-checkbox，设置所有行的选中状态 |
| insert(records) | {row,rows} | records: any |  | 3.15.26 | 往列表插入临时数据，从第一行插入一行或多行新数据 |
| insertAt(records, targetRowOrRowKey) | {row,rows} | records: any, targetRowOrRowKey?: any \| -1 |  | 3.15.26 | 往列表插入临时数据，从指定位置插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| insertNextAt(records, targetRowOrRowKey) | {row,rows} | records: any, targetRowOrRowKey?: any \| -1 |  | 3.15.26 | 往列表插入临时数据，从指定位置的下一行插入一行或多行；第二个参数：row 指定位置、null从第一行插入、-1 从最后插入 |
| isInsertByRow(row) | boolean | row: any |  | 3.15.26 | 判断行是否为插入的临时数据 |
| getInsertRecords() | any[] |  |  | 3.15.26 | 获取插入的临时数据 |
| remove(rows) | {row,rows} | rows: any \| any[] |  | 3.15.26 | 删除指定行数据，指定 row 或 [row, ...] 删除多条数据 |
| getRemoveRecords() | any[] |  |  | 3.15.26 | 获取已删除的数据 |
| isRemoveByRow() | any[] |  |  | 3.15.26 | 判断数据是否被删除 |
| getRecordset() | {insertRecords,removeRecords} |  |  | 3.15.26 | 获取列表数据集（获取插入、删除的数据） |

## 已知差异

- `max-height`（列表最大高度，如 list/base/maxHeight/Demo1）、`show-seq`（显示行序号，如 list/base/showSeq/Demo1）、`row-config.isCurrent` 与 `row-config.currentMethod`（当前行，如 list/current/base/Demo1、list/current/currentMethod/Demo1、list/menu/* 多个示例）、`drag-config.icon`（自定义拖拽按钮图标，如 list/drag/icon/Demo1）在官方示例中使用，但 API Props 表未列出；组件 TS 类型中存在对应的 `maxHeight?`、`showSeq?`、`isCurrent?`、`currentMethod?`、`icon?`，以示例为准。
- 官方示例中复选/单选的双向绑定使用 Vue 2 的 `.sync` 写法（`:check-row-keys.sync`、`:check-row-key.sync`），与 API 表「支持双向同步」的说明一致。
