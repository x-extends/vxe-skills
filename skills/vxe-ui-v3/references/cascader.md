---
name: vxe-cascader
description: 基于 vxe-pc-ui 的 Vue 2 级联选择代码。当用户要求从层级选项列表中选择值时使用，支持选项配置（options、option-props）、多选（multiple）、复选框/单选框（show-checkbox、show-radio）、搜索（filterable、filter-config）、完整路径（show-full-label）及操作按钮（show-checked-button、show-clear-button）。不适用于树形结构下拉选择（使用 vxe-tree-select）。
---

# vxe-cascader 级联选择

用于从层级选项列表中选择值。

命名约定与易混点：

- `options` 使用 `label`、`value`、`children` 结构；`option-props` 可自定义字段名（如 `{ label: 'title', value: 'id' }`）。
- `multiple` 多选（绑定值为数组），`clearable` 有值时显示清除按钮，`placeholder` 空值占位符。
- `show-radio`（3.15.1）、`show-checkbox`（3.15.1）显示单选框、复选框；官方示例配合 `tree-config` 的 `transform` 扁平数据使用。
- `show-full-label` 输入框中显示选中值的完整路径（默认 `true`）；`separator` 分隔字符，默认 `/`。
- `filterable` 启用过滤，`filter-config` 配置 `autoExpandMode`（first/last）、`filterMethod` 等；官方提示过滤功能只支持 `tree-config.transform` 模式。
- 操作按钮：`show-total-button`（已选数量）、`show-checked-button`（全选）、`show-clear-button`（清除），配合 `checked-closable`、`clear-closable` 点击后自动关闭面板。
- `tree-config` 树形结构配置：`transform` 扁平结构（`keyField`/`parentField`/`childrenField`）、`trigger` 触发方式、`iconOpen`/`iconClose` 自定义图标；`checkbox-config`/`radio-config` 配置 `checkStrictly`、`visibleMode`/`checkMode`（all/first/last）、`visibleMethod`/`checkMethod`。这些子键 API Props 表未列出，以示例与组件类型为准。
- `size` 值域 `xlarge/large/default/medium/small/mini`（继承上下文）。
- 官方示例监听了 `change` 事件（作用域参数 `{ value, option }`）；API 数据无 Events 章节，差异见文末说明。
- 易混：树形结构下拉选择使用 `vxe-tree-select`；页面内树形结构展示使用 `vxe-tree`。

## 最小示例

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" placeholder="多选" :options="treeList" clearable multiple></vxe-cascader>
  </div>
</template>

<script>
export default {
  data () {
    const val1 = []

    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]

    return {
      val1,
      treeList
    }
  }
}
</script>
```

## 关键用法模式

### 1. 基础

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" :options="treeList" size="xlarge"></vxe-cascader>
    <vxe-cascader v-model="val2" :options="treeList" size="large"></vxe-cascader>
    <vxe-cascader v-model="val3" :options="treeList"></vxe-cascader>
    <vxe-cascader v-model="val4" :options="treeList" size="medium"></vxe-cascader>
    <vxe-cascader v-model="val5" :options="treeList" size="small"></vxe-cascader>
    <vxe-cascader v-model="val6" :options="treeList" size="mini"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const val2 = ''
    const val3 = ''
    const val4 = ''
    const val5 = ''
    const val6 = ''
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      val2,
      val3,
      val4,
      val5,
      val6,
      treeList
    }
  }
}
</script>
```

#### 层级结构

**层级结构**：支持渲染带有树层级结构的数据，例如 `tree-config`.`keyField`、`tree-config`.`childrenField`

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" :tree-config="treeConfig" :options="treeList" :option-props="{ label: 'title', value: 'id' }"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '321'
    const treeConfig = {
      keyField: 'id',
      childrenField: 'children'
    }
    const treeList = [
      { title: '节点2', id: '2' },
      {
        title: '节点3',
        id: '3',
        children: [
          { title: '节点3-1', id: '31' },
          {
            title: '节点3-2',
            id: '32',
            children: [
              { title: '节点3-2-1', id: '321' },
              { title: '节点3-2-2', id: '322' }
            ]
          },
          {
            title: '节点3-3',
            id: '33',
            children: [
              { title: '节点3-3-1', id: '331' },
              { title: '节点3-3-2', id: '332' },
              { title: '节点3-3-3', id: '333' },
              { title: '节点3-3-4', id: '334' },
              { title: '节点3-3-5', id: '335' },
              { title: '节点3-3-6', id: '336' },
              { title: '节点3-3-7', id: '337' },
              { title: '节点3-3-8', id: '338' },
              { title: '节点3-3-9', id: '339' }
            ]
          },
          { title: '节点3-4', id: '34' }
        ]
      },
      {
        title: '节点4',
        id: '4',
        children: [
          {
            title: '节点4-1',
            id: '41',
            children: [
              { title: '节点4-1-1', id: '411' },
              { title: '节点4-1-2', id: '412' }
            ]
          },
          { title: '节点4-2', id: '42' },
          {
            title: '节点4-3',
            id: '43',
            children: [
              { title: '节点4-3-1', id: '431' },
              { title: '节点4-3-2', id: '432' }
            ]
          },
          { title: '节点4-4', id: '44' },
          { title: '节点4-5', id: '45' },
          { title: '节点4-6', id: '46' },
          { title: '节点4-7', id: '47' },
          { title: '节点4-8', id: '48' },
          { title: '节点4-9', id: '49' }
        ]
      },
      { title: '节点5', id: '5' },
      { title: '节点6', id: '6' },
      { title: '节点7', id: '7' },
      { title: '节点8', id: '8' },
      {
        title: '节点9',
        id: '9',
        children: [
          { title: '节点9-1', id: '91' },
          { title: '节点9-2', id: '92' },
          { title: '节点9-3', id: '93' },
          { title: '节点9-4', id: '94' },
          { title: '节点9-5', id: '95' },
          { title: '节点9-6', id: '96' },
          { title: '节点9-7', id: '97' },
          { title: '节点9-8', id: '98' },
          { title: '节点9-9', id: '99' }
        ]
      },
      { title: '节点10', id: '10' }
    ]
    return {
      val1,
      treeList,
      treeConfig
    }
  }
}
</script>
```

#### 平级结构

**平级结构**：支持自动转换带有父子层级字段的平级列表数据，例如 `tree-config`.`keyField`、`tree-config`.`parentField`。只需要设置 `tree-config`.`transform` 就可以开启自动转换

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" :tree-config="treeConfig" :options="treeList" :option-props="{ label: 'title', value: 'id' }"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '321'
    const treeConfig = {
      transform: true,
      keyField: 'id',
      parentField: 'parentId'
    }
    const treeList = [
      { title: '节点2', id: '2', parentId: null },
      { title: '节点3', id: '3', parentId: null },
      { title: '节点3-1', id: '31', parentId: '3' },
      { title: '节点3-2', id: '32', parentId: '3' },
      { title: '节点3-2-1', id: '321', parentId: '32' },
      { title: '节点3-2-2', id: '322', parentId: '32' },
      { title: '节点3-3', id: '33', parentId: '3' },
      { title: '节点3-3-1', id: '331', parentId: '33' },
      { title: '节点3-3-2', id: '332', parentId: '33' },
      { title: '节点3-3-3', id: '333', parentId: '33' },
      { title: '节点3-3-4', id: '334', parentId: '33' },
      { title: '节点3-3-5', id: '335', parentId: '33' },
      { title: '节点3-3-6', id: '336', parentId: '33' },
      { title: '节点3-3-7', id: '337', parentId: '33' },
      { title: '节点3-3-8', id: '338', parentId: '33' },
      { title: '节点3-3-9', id: '339', parentId: '33' },
      { title: '节点3-4', id: '34', parentId: '3' },
      { title: '节点4', id: '4', parentId: null },
      { title: '节点4-1', id: '41', parentId: '4' },
      { title: '节点4-1-1', id: '411', parentId: '42' },
      { title: '节点4-1-2', id: '412', parentId: '42' },
      { title: '节点4-2', id: '42', parentId: '4' },
      { title: '节点4-3', id: '43', parentId: '4' },
      { title: '节点4-3-1', id: '431', parentId: '43' },
      { title: '节点4-3-2', id: '432', parentId: '43' },
      { title: '节点4-4', id: '44', parentId: '4' },
      { title: '节点4-5', id: '45', parentId: '4' },
      { title: '节点4-6', id: '46', parentId: '4' },
      { title: '节点4-7', id: '47', parentId: '4' },
      { title: '节点4-8', id: '48', parentId: '4' },
      { title: '节点4-9', id: '49', parentId: '4' },
      { title: '节点5', id: '5', parentId: null },
      { title: '节点6', id: '6', parentId: null },
      { title: '节点7', id: '7', parentId: null },
      { title: '节点8', id: '8', parentId: null },
      { title: '节点9', id: '9', parentId: null },
      { title: '节点9-1', id: '91', parentId: '9' },
      { title: '节点9-2', id: '92', parentId: '9' },
      { title: '节点9-3', id: '93', parentId: '9' },
      { title: '节点9-4', id: '94', parentId: '9' },
      { title: '节点9-5', id: '95', parentId: '9' },
      { title: '节点9-6', id: '96', parentId: '9' },
      { title: '节点9-7', id: '97', parentId: '9' },
      { title: '节点9-8', id: '98', parentId: '9' },
      { title: '节点9-9', id: '99', parentId: '9' },
      { title: '节点10', id: '10', parentId: null }
    ]
    return {
      val1,
      treeList,
      treeConfig
    }
  }
}
</script>
```

#### 多选

**多选**：通过 `multiple` 启用多选

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" placeholder="多选" :options="treeList" clearable multiple></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = []
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList
    }
  }
}
</script>
```

#### 自定义图标

**自定义图标**：通过 `tree-config`.`iconOpen`、`tree-config`.`iconClose` 自定义展开与收起状态的图标

```vue
<template>
  <div>
    <vxe-cascader clearable v-model="val1" :tree-config="treeConfig" :options="treeList"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const treeConfig = {
      iconOpen: 'vxe-icon-square-minus',
      iconClose: 'vxe-icon-square-plus'
    }
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList,
      treeConfig
    }
  }
}
</script>
```

#### 自定义字段

**自定义字段**：通过指定 `option-props` 自定义字段

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" :tree-config="treeConfig" :options="treeList" :option-props="{ label: 'title', value: 'id' }" @change="changeEvent"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const treeConfig = {
      transform: true,
      keyField: 'id',
      parentField: 'parentId'
    }
    const treeList = [
      { title: '节点2', id: '2', parentId: null },
      { title: '节点3', id: '3', parentId: null },
      { title: '节点3-1', id: '31', parentId: '3' },
      { title: '节点3-2', id: '32', parentId: '3' },
      { title: '节点3-2-1', id: '321', parentId: '32' },
      { title: '节点3-2-2', id: '322', parentId: '32' },
      { title: '节点3-3', id: '33', parentId: '3' },
      { title: '节点3-3-1', id: '331', parentId: '33' },
      { title: '节点3-3-2', id: '332', parentId: '33' },
      { title: '节点3-3-3', id: '333', parentId: '33' },
      { title: '节点3-4', id: '34', parentId: '3' },
      { title: '节点4', id: '4', parentId: null },
      { title: '节点4-1', id: '41', parentId: '4' },
      { title: '节点4-1-1', id: '411', parentId: '42' },
      { title: '节点4-1-2', id: '412', parentId: '42' },
      { title: '节点4-2', id: '42', parentId: '4' },
      { title: '节点4-3', id: '43', parentId: '4' },
      { title: '节点4-3-1', id: '431', parentId: '43' },
      { title: '节点4-3-2', id: '432', parentId: '43' },
      { title: '节点5', id: '5', parentId: null }
    ]
    return {
      val1,
      treeList,
      treeConfig
    }
  },
  methods: {
    changeEvent({ value, option }) {
      console.log('选中节点', value, option)
    }
  }
}
</script>
```

#### 显示完整路径

**显示完整路径**：通过设置 `show-full-label` 显示为完整路径的内容

```vue
<template>
  <div>
    <vxe-switch v-model="showFullLabel"></vxe-switch>

    <vxe-cascader v-model="val1" :options="treeList" :show-full-label="showFullLabel" clearable></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '332'
    const showFullLabel = false
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      showFullLabel,
      treeList
    }
  }
}
</script>
```

### 2. 单选框

#### 显示单选框

**显示单选框**：演示 `cascader` 的显示单选框

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '值321'
    const cascaderOptions = {
      showRadio: true,
      treeConfig: {
        transform: true,
        keyField: 'value',
        parentField: 'parentId'
      },
      options: [
        { label: '节点2', value: '值2', parentId: null },
        { label: '节点3', value: '值3', parentId: null },
        { label: '节点3-1', value: '值31', parentId: '值3' },
        { label: '节点3-2', value: '值32', parentId: '值3' },
        { label: '节点3-2-1', value: '值321', parentId: '值32' },
        { label: '节点3-2-2', value: '值322', parentId: '值32' },
        { label: '节点3-3', value: '值33', parentId: '值3' },
        { label: '节点3-3-1', value: '值331', parentId: '值33' },
        { label: '节点3-3-2', value: '值332', parentId: '值33' },
        { label: '节点3-3-3', value: '值333', parentId: '值33' },
        { label: '节点3-3-4', value: '值334', parentId: '值33' },
        { label: '节点3-3-5', value: '值335', parentId: '值33' },
        { label: '节点3-3-6', value: '值336', parentId: '值33' },
        { label: '节点3-3-7', value: '值337', parentId: '值33' },
        { label: '节点3-3-8', value: '值338', parentId: '值33' },
        { label: '节点3-3-9', value: '值339', parentId: '值33' },
        { label: '节点3-4', value: '值34', parentId: '值3' },
        { label: '节点4', value: '值4', parentId: null },
        { label: '节点4-1', value: '值41', parentId: '值4' },
        { label: '节点4-1-1', value: '值411', parentId: '值42' },
        { label: '节点4-1-2', value: '值412', parentId: '值42' },
        { label: '节点4-2', value: '值42', parentId: '值4' },
        { label: '节点4-3', value: '值43', parentId: '值4' },
        { label: '节点4-3-1', value: '值431', parentId: '值43' },
        { label: '节点4-3-2', value: '值432', parentId: '值43' },
        { label: '节点4-4', value: '值44', parentId: '值4' },
        { label: '节点4-5', value: '值45', parentId: '值4' },
        { label: '节点4-6', value: '值46', parentId: '值4' },
        { label: '节点4-7', value: '值47', parentId: '值4' },
        { label: '节点4-8', value: '值48', parentId: '值4' },
        { label: '节点4-9', value: '值49', parentId: '值4' },
        { label: '节点5', value: '值5', parentId: null },
        { label: '节点6', value: '值6', parentId: null },
        { label: '节点7', value: '值7', parentId: null },
        { label: '节点8', value: '值8', parentId: null },
        { label: '节点9', value: '值9', parentId: null },
        { label: '节点9-1', value: '值91', parentId: '值9' },
        { label: '节点9-2', value: '值92', parentId: '值9' },
        { label: '节点9-3', value: '值93', parentId: '值9' },
        { label: '节点9-4', value: '值94', parentId: '值9' },
        { label: '节点9-5', value: '值95', parentId: '值9' },
        { label: '节点9-6', value: '值96', parentId: '值9' },
        { label: '节点9-7', value: '值97', parentId: '值9' },
        { label: '节点9-8', value: '值98', parentId: '值9' },
        { label: '节点9-9', value: '值99', parentId: '值9' },
        { label: '节点10', value: '值10', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

#### 选中子节点

**选中子节点**：通过 `radio-config`.`visibleMode` 和 `radio-config`.`checkMode` 设置仅最后一级节点显示单选框并可选中

```vue
<template>
  <div>
    <vxe-cascader show-radio v-model="val1" :tree-config="treeConfig" :radio-config="radioConfig" :options="treeList"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const treeConfig = {
      trigger: 'node'
    }
    const radioConfig = {
      visibleMode: 'last',
      checkMode: 'last'
    }
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList,
      treeConfig,
      radioConfig
    }
  }
}
</script>
```

**自定义单选框**：通过 `radio-config`.`visibleMethod` 自定义单选框是否显示，通过 `radio-config`.`checkMethod` 自定义是否可选中，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-cascader show-radio v-model="val1" :tree-config="treeConfig" :radio-config="radioConfig" :options="treeList"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const treeConfig = {
      trigger: 'node'
    }
    const radioConfig = {
      visibleMethod({ node }) {
        return !(node.children && node.children.length)
      },
      checkMethod({ node }) {
        return !(node.children && node.children.length)
      }
    }
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList,
      treeConfig,
      radioConfig
    }
  }
}
</script>
```

### 3. 复选框

#### 显示复选框

**显示复选框**：演示 `cascader` 的显示复选框

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ['值321']
    const cascaderOptions = {
      multiple: true,
      showCheckbox: true,
      treeConfig: {
        transform: true,
        keyField: 'value',
        parentField: 'parentId'
      },
      options: [
        { label: '节点2', value: '值2', parentId: null },
        { label: '节点3', value: '值3', parentId: null },
        { label: '节点3-1', value: '值31', parentId: '值3' },
        { label: '节点3-2', value: '值32', parentId: '值3' },
        { label: '节点3-2-1', value: '值321', parentId: '值32' },
        { label: '节点3-2-2', value: '值322', parentId: '值32' },
        { label: '节点3-3', value: '值33', parentId: '值3' },
        { label: '节点3-3-1', value: '值331', parentId: '值33' },
        { label: '节点3-3-2', value: '值332', parentId: '值33' },
        { label: '节点3-3-3', value: '值333', parentId: '值33' },
        { label: '节点3-3-4', value: '值334', parentId: '值33' },
        { label: '节点3-3-5', value: '值335', parentId: '值33' },
        { label: '节点3-3-6', value: '值336', parentId: '值33' },
        { label: '节点3-3-7', value: '值337', parentId: '值33' },
        { label: '节点3-3-8', value: '值338', parentId: '值33' },
        { label: '节点3-3-9', value: '值339', parentId: '值33' },
        { label: '节点3-4', value: '值34', parentId: '值3' },
        { label: '节点4', value: '值4', parentId: null },
        { label: '节点4-1', value: '值41', parentId: '值4' },
        { label: '节点4-1-1', value: '值411', parentId: '值42' },
        { label: '节点4-1-2', value: '值412', parentId: '值42' },
        { label: '节点4-2', value: '值42', parentId: '值4' },
        { label: '节点4-3', value: '值43', parentId: '值4' },
        { label: '节点4-3-1', value: '值431', parentId: '值43' },
        { label: '节点4-3-2', value: '值432', parentId: '值43' },
        { label: '节点4-4', value: '值44', parentId: '值4' },
        { label: '节点4-5', value: '值45', parentId: '值4' },
        { label: '节点4-6', value: '值46', parentId: '值4' },
        { label: '节点4-7', value: '值47', parentId: '值4' },
        { label: '节点4-8', value: '值48', parentId: '值4' },
        { label: '节点4-9', value: '值49', parentId: '值4' },
        { label: '节点5', value: '值5', parentId: null },
        { label: '节点6', value: '值6', parentId: null },
        { label: '节点7', value: '值7', parentId: null },
        { label: '节点8', value: '值8', parentId: null },
        { label: '节点9', value: '值9', parentId: null },
        { label: '节点9-1', value: '值91', parentId: '值9' },
        { label: '节点9-2', value: '值92', parentId: '值9' },
        { label: '节点9-3', value: '值93', parentId: '值9' },
        { label: '节点9-4', value: '值94', parentId: '值9' },
        { label: '节点9-5', value: '值95', parentId: '值9' },
        { label: '节点9-6', value: '值96', parentId: '值9' },
        { label: '节点9-7', value: '值97', parentId: '值9' },
        { label: '节点9-8', value: '值98', parentId: '值9' },
        { label: '节点9-9', value: '值99', parentId: '值9' },
        { label: '节点10', value: '值10', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

#### 节点不关联

**节点不关联**：演示 `cascader` 的节点不关联

```vue
<template>
  <div>
    <vxe-cascader multiple show-checkbox v-model="val1" :checkbox-config="checkboxConfig" :options="treeList"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = []
    const checkboxConfig = {
      checkStrictly: true
    }
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList,
      checkboxConfig
    }
  }
}
</script>
```

#### 选中子节点

**选中子节点**：通过 `checkbox-config`.`visibleMode` 和 `checkbox-config`.`checkMode` 设置仅最后一级节点显示复选框并可选中

```vue
<template>
  <div>
    <vxe-cascader multiple show-checkbox v-model="val1" :tree-config="treeConfig" :checkbox-config="checkboxConfig" :options="treeList"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = []
    const treeConfig = {
      trigger: 'node'
    }
    const checkboxConfig = {
      checkStrictly: true,
      visibleMode: 'last',
      checkMode: 'last'
    }
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList,
      treeConfig,
      checkboxConfig
    }
  }
}
</script>
```

**自定义复选框**：通过 `checkbox-config`.`visibleMethod` 自定义复选框是否显示，通过 `checkbox-config`.`checkMethod` 自定义是否可选中，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-cascader multiple show-checkbox v-model="val1" :tree-config="treeConfig" :checkbox-config="checkboxConfig" :options="treeList"> </vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = []
    const treeConfig = {
      trigger: 'node'
    }
    const checkboxConfig = {
      checkStrictly: true,
      visibleMethod({ node }) {
        return !(node.children && node.children.length)
      },
      checkMethod({ node }) {
        return !(node.children && node.children.length)
      }
    }
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList,
      treeConfig,
      checkboxConfig
    }
  }
}
</script>
```

### 4. 搜索

#### 过滤节点

**过滤节点**：通过 `filterable` 就可以设置过滤功能

**注意事项**：过滤功能只支持 `tree-config`.`transform` 模式

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = null
    const cascaderOptions = {
      filterable: true,
      showRadio: true,
      optionProps: {
        label: 'title',
        value: 'id'
      },
      treeConfig: {
        transform: true,
        keyField: 'id',
        parentField: 'parentId'
      },
      options: [
        { title: 'Node22', id: '2', parentId: null },
        { title: 'Node23', id: '3', parentId: null },
        { title: 'Node23-1', id: '31', parentId: '3' },
        { title: 'Node23-2', id: '32', parentId: '3' },
        { title: 'Node23-2-1', id: '321', parentId: '32' },
        { title: 'Node23-2-2', id: '322', parentId: '32' },
        { title: 'Node23-3', id: '33', parentId: '3' },
        { title: 'Node23-3-1', id: '331', parentId: '33' },
        { title: 'Node23-3-2', id: '332', parentId: '33' },
        { title: 'Node23-3-3', id: '333', parentId: '33' },
        { title: 'Node23-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

**多选**：演示 `cascader` 的多选

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = []
    const cascaderOptions = {
      multiple: true,
      filterable: true,
      showCheckbox: true,
      optionProps: {
        label: 'title',
        value: 'id'
      },
      treeConfig: {
        transform: true,
        keyField: 'id',
        parentField: 'parentId'
      },
      options: [
        { title: 'Node22', id: '2', parentId: null },
        { title: 'Node23', id: '3', parentId: null },
        { title: 'Node23-1', id: '31', parentId: '3' },
        { title: 'Node23-2', id: '32', parentId: '3' },
        { title: 'Node23-2-1', id: '321', parentId: '32' },
        { title: 'Node23-2-2', id: '322', parentId: '32' },
        { title: 'Node23-3', id: '33', parentId: '3' },
        { title: 'Node23-3-1', id: '331', parentId: '33' },
        { title: 'Node23-3-2', id: '332', parentId: '33' },
        { title: 'Node23-3-3', id: '333', parentId: '33' },
        { title: 'Node23-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

#### 自定义过滤方法

**自定义过滤方法**：通过 `filter-config`.`filterMethod` 自定义过滤方法来重写匹配逻辑

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = []
    const cascaderOptions = {
      multiple: true,
      filterable: true,
      showCheckbox: true,
      filterConfig: {
        filterMethod({ filterValue, node }) {
          // 重写为精确匹配
          return node.title === filterValue
        }
      },
      optionProps: {
        label: 'title',
        value: 'id'
      },
      treeConfig: {
        transform: true,
        keyField: 'id',
        parentField: 'parentId'
      },
      options: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        { title: '节点3-3', id: '33', parentId: '3' },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

### 5. 操作按钮

#### 关闭按钮

**关闭按钮**：通过设置 `show-close-button` 是否显示关闭按钮

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const cascaderOptions = {
      showRadio: true,
      showCloseButton: true,
      optionProps: {
        label: 'title',
        value: 'id'
      },
      treeConfig: {
        transform: true,
        keyField: 'id',
        parentField: 'parentId'
      },
      options: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        { title: '节点3-3', id: '33', parentId: '3' },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

#### 多选按钮

**多选按钮**：通过 `show-checked-button` 启用全选按钮、`show-clear-button` 清除按钮等

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const cascaderOptions = {
      multiple: true,
      clearable: true,
      showCheckbox: true,
      showTotalButton: true,
      showCheckedButton: true,
      showClearButton: true,
      showCloseButton: true,
      optionProps: {
        label: 'title',
        value: 'id'
      },
      treeConfig: {
        transform: true,
        keyField: 'id',
        parentField: 'parentId'
      },
      options: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        { title: '节点3-3', id: '33', parentId: '3' },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

**自动关闭**：通过 `checked-closable` 设置点击操作按钮后自动关闭

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" v-bind="cascaderOptions"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const cascaderOptions = {
      multiple: true,
      clearable: true,
      showCheckbox: true,
      showTotalButton: true,
      showCheckedButton: true,
      showClearButton: true,
      checkedClosable: true,
      showCloseButton: true,
      optionProps: {
        label: 'title',
        value: 'id'
      },
      treeConfig: {
        transform: true,
        keyField: 'id',
        parentField: 'parentId'
      },
      options: [
        { title: '节点2', id: '2', parentId: null },
        { title: '节点3', id: '3', parentId: null },
        { title: '节点3-1', id: '31', parentId: '3' },
        { title: '节点3-2', id: '32', parentId: '3' },
        { title: '节点3-2-1', id: '321', parentId: '32' },
        { title: '节点3-2-2', id: '322', parentId: '32' },
        { title: '节点3-3', id: '33', parentId: '3' },
        { title: '节点3-3-1', id: '331', parentId: '33' },
        { title: '节点3-3-2', id: '332', parentId: '33' },
        { title: '节点3-3-3', id: '333', parentId: '33' },
        { title: '节点3-4', id: '34', parentId: '3' },
        { title: '节点4', id: '4', parentId: null },
        { title: '节点4-1', id: '41', parentId: '4' },
        { title: '节点4-1-1', id: '411', parentId: '42' },
        { title: '节点4-1-2', id: '412', parentId: '42' },
        { title: '节点4-2', id: '42', parentId: '4' },
        { title: '节点4-3', id: '43', parentId: '4' },
        { title: '节点4-3-1', id: '431', parentId: '43' },
        { title: '节点4-3-2', id: '432', parentId: '43' },
        { title: '节点5', id: '5', parentId: null }
      ]
    }
    return {
      val1,
      cascaderOptions
    }
  }
}
</script>
```

### 6. 功能示例

#### 省市区

**省市区**：演示 `cascader` 的省市区

```vue
<template>
  <div>
    <vxe-cascader show-radio filterable clearable show-clear-button show-total-button show-close-button v-model="val1" :options="treeList" :option-props="{ value: 'id', label: 'name' }"> </vxe-cascader>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const val1 = 1202
    const treeList = []
    return {
      val1,
      treeList
    }
  },
  created() {
    this.loadList()
  },
  methods: {
    loadList() {
      fetch('https://vxeui.com/resource/json/provinces_list.json')
        .then((res) => res.json())
        .then((data) => {
          this.treeList = XEUtils.toArrayTree(data, { key: 'id', parentKey: 'parentId' })
        })
    }
  }
}
</script>
```

**多选**：通过 `multiple` 开启多选模式

```vue
<template>
  <div>
    <vxe-cascader multiple show-checkbox filterable clearable show-checked-button show-clear-button show-total-button show-close-button v-model="val1" :options="treeList" :option-props="{ value: 'id', label: 'name' }"> </vxe-cascader>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const val1 = [1202]
    const treeList = []
    return {
      val1,
      treeList
    }
  },
  created() {
    this.loadList()
  },
  methods: {
    loadList() {
      fetch('https://vxeui.com/resource/json/provinces_list.json')
        .then((res) => res.json())
        .then((data) => {
          this.treeList = XEUtils.toArrayTree(data, { key: 'id', parentKey: 'parentId' })
        })
    }
  }
}
</script>
```

### 7. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" :options="treeList" permission-code="HomePage" title="有权限"></vxe-cascader>
    <vxe-cascader v-model="val2" :options="treeList" permission-code="AddUserBtn1" title="权限被禁用"></vxe-cascader>
    <vxe-cascader v-model="val3" :options="treeList" permission-code="UserDownloadPage" title="无权限显示"></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = ''
    const val2 = ''
    const val3 = ''
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          {
            label: '节点3-3',
            value: '33',
            children: [
              { label: '节点3-3-1', value: '331' },
              { label: '节点3-3-2', value: '332' },
              { label: '节点3-3-3', value: '333' }
            ]
          },
          { label: '节点3-4', value: '34' }
        ]
      },
      {
        label: '节点4',
        value: '4',
        children: [
          { label: '节点4-1', value: '41' },
          { label: '节点4-2', value: '42' },
          {
            label: '节点4-3',
            value: '43',
            children: [
              { label: '节点4-3-1', value: '431' },
              { label: '节点4-3-2', value: '432' }
            ]
          }
        ]
      },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      val2,
      val3,
      treeList
    }
  }
}
</script>
```

### 8. 空状态
**空状态**：通过 `empty-text` 设置空数据时显示的文字，或通过 #empty 插槽自定义空数据模板

```vue
<template>
  <div>
    <vxe-cascader placeholder="请选择" :options="[]" empty-text="暂无数据" style="margin-bottom: 8px"></vxe-cascader>
    <vxe-cascader placeholder="请选择" :options="[]">
      <template #empty>
        <div>自定义空数据模板</div>
      </template>
    </vxe-cascader>
  </div>
</template>
```


### 9. 最大可选数量
**最大可选数量**：通过 `max` 限制最大可选数量，超出时提示并保留前 max 项

```vue
<template>
  <div>
    <vxe-cascader v-model="val1" placeholder="最多选择 2 项" :options="treeList" :max="2" multiple show-checkbox clearable></vxe-cascader>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = []
    const treeList = [
      { label: '节点2', value: '2' },
      {
        label: '节点3',
        value: '3',
        children: [
          { label: '节点3-1', value: '31' },
          { label: '节点3-2', value: '32' },
          { label: '节点3-3', value: '33' }
        ]
      },
      { label: '节点4', value: '4' },
      { label: '节点5', value: '5' }
    ]
    return {
      val1,
      treeList
    }
  }
}
</script>
```

## API

### vxe-cascader Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| multiple | boolean |  | false |  | 是否多选 |  |
| clearable | boolean |  | false |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string | 请选择 |  |  | 当值为空时，显示的占位符 |  |
| show-total-button | boolean | false |  |  | 是否显示已选数量按钮 |  |
| show-checked-button | boolean | false |  |  | 是否显示全选按钮 |  |
| show-clear-button | boolean | false |  |  | 是否显示清除按钮 |  |
| class-name | string \| (({}) => string) |  |  |  | 附加 className |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| show-radio | boolean | false |  | 3.15.1 | 是否显示单选框 |  |
| show-checkbox | boolean | false |  | 3.15.1 | 是否显示复选框 |  |
| show-full-label | boolean | true |  |  | 输入框中是否显示选中值的完整路径 |  |
| separator | string | / |  |  | 用于分隔选项的字符 |  |
| options | any[] |  |  |  | 下拉选项列表 |  |
| option-props | any | { value, label, children } |  |  | 选项属性参数配置 |  |
| filterable | boolean | false |  | 3.15.4 | 是否启用过滤功能 |  |
| filter-config | object |  |  | 3.15.4 | 搜索配置项 |  |
| filter-config.autoExpandMode | string | first | first,last |  | 过滤后是否自动展开节点的方式 |  |
| filter-config.filterMethod | (params: { node, filterValue }) => boolean |  |  |  | 自定义查找方法，当触发过滤时会调用该函数，返回是否有效 |  |
| filter-config.beforeFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之前的方法 |  |
| filter-config.afterFilterMethod | (params: { node, filterValue }) => void |  |  |  | 过滤之后的方法 |  |
| popup-config | any |  |  | 3.7.95 | 下拉面板配置项 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom |  | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.nodeWidth | number \| string |  |  |  | 节点宽度 |  |
| popup-config.nodeHeight | number \| string |  |  |  | 节点高度 |  |
| popup-config.zIndex | number \| string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  |  | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 附加 className |  |
| tree-config | any |  |  |  | 树形结构配置项 |  |
| tree-config.slots |  |  |  | 3.11.37 | 自定义树节点插槽模板 |  |
| tree-config.slots.title |  | { node, isExpand } |  |  | 自定义树节点标题的模板 |  |
| tree-config.slots.icon |  | { node, isExpand } |  |  | 自定义树节点图标模板 |  |
| checked-closable | boolean | false |  |  | 点击全选按钮是否自动关闭下拉面板 |  |
| clear-closable | boolean | false |  |  | 点击清除按钮是否自动关闭下拉面板 |  |
| empty-text | string |  |  | 3.22.3 | 当没有选项时，显示的文字 |  |
| max | string \| number |  |  | 3.22.3 | 限制最大可选数量，默认无限制 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-cascader Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| empty |  | {} |  | 3.22.3 | 自定义空数据时显示模板 |

## 已知差异

- `show-close-button` 在官方示例（cascader/operBtn/checked/Demo1、cascader/operBtn/close/Demo1、cascader/other/region/Demo1、Demo2）中作为操作按钮使用，API Props 表未列出；组件 TS 类型中存在 `showCloseButton?: VxeCascaderPropTypes.ShowCloseButton`（`boolean`），以示例为准。
- `checkbox-config`、`radio-config` 在官方示例（cascader/checkbox/checkStrictly、cascader/checkbox/trigger、cascader/radio/trigger）中使用，API Props 表未列出这两个属性；组件 TS 类型中存在 `VxeCascaderPropTypes.CheckboxConfig`（`checkStrictly`、`visibleMode`、`visibleMethod`、`checkMode`、`checkMethod`、`trigger`）、`RadioConfig`（`strict`、`visibleMode`、`visibleMethod`、`checkMode`、`checkMethod`、`trigger`），以示例为准。
- 官方 checkbox、radio、search、operBtn 系列示例通过 `tree-config` 的 `transform: true` + `keyField`/`parentField` 使用扁平数据结构；API Props 表中 `tree-config` 类型为 `any` 且仅展开 `slots` 子键，组件 TS 类型中存在 `transform`、`keyField`、`parentField`、`childrenField`、`trigger`、`iconOpen`、`iconClose` 等，以示例为准。
- 官方示例 cascader/base/optionProps/Demo1 监听了 `change` 事件（作用域参数 `{ value, option }`）；API 数据无 Events 章节，组件 TS 类型中存在 `change`、`clear`、`focus`、`blur`、`click`、`visibleChange` 事件，以示例为准。
- `filterable` 在 API 表中的版本记为 4.15.4、`popup-config` 记为 4.7.95，与 v3 版本区间不符，正文未引用这两个版本号。
