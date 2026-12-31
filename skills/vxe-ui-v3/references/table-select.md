---
name: vxe-table-select
description: 基于 vxe-pc-ui 的 Vue 2 表格选择器代码。当用户要求在下拉面板中用表格形式选择数据时使用，支持单选/多选（radio/checkbox 选择列 + multiple）、字段映射（option-props）、搜索（filterable）、清空（clearable）、表单搜索（grid-config.form-config）、分页（grid-config.pager-config）、数据代理（proxy-config）及弹层尺寸（popup-config）。不适用于简单下拉选项选择（使用 vxe-select）。
---

# vxe-table-select 表格选择器

用于在下拉面板中以表格形式展示数据并进行选择，适合列较多、信息较复杂的场景。

命名约定与易混点：

- 通过 `v-model` 绑定选中值；`options` 为数据源，顶层 `columns`（或 `grid-config.columns`）定义表格列。
- 选择列在列配置中用 `{ type: 'radio' }`（单选）或 `{ type: 'checkbox' }`（多选）定义；多选需配合 `multiple` 属性。
- `option-props` 映射取值/标签/子级字段，默认 `{ value, label, children }`。
- `filterable` 开启搜索过滤，`clearable` 开启清空按钮，`size` 设置尺寸（xlarge/large/default/medium/small/mini）。
- `popup-config` 设置弹层宽高；`grid-config.pager-config` 配合 `page-change` 事件实现分页；`grid-config.proxy-config.ajax.query` 代理查询接口。
- 表格选择器用 `vxe-table-select`，简单下拉选项选择用 `vxe-select`，二者不要混淆。

## 最小示例

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data () {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]

    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]

    return {
      val1: null,
      columnList,
      tableData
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
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" size="xlarge"></vxe-table-select>
    <vxe-table-select v-model="val2" :columns="columnList" :options="tableData" size="large"></vxe-table-select>
    <vxe-table-select v-model="val3" :columns="columnList" :options="tableData"></vxe-table-select>
    <vxe-table-select v-model="val4" :columns="columnList" :options="tableData" size="medium"></vxe-table-select>
    <vxe-table-select v-model="val5" :columns="columnList" :options="tableData" size="small"></vxe-table-select>
    <vxe-table-select v-model="val6" :columns="columnList" :options="tableData" size="mini"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      val1: null,
      val2: null,
      val3: null,
      val4: 10002,
      val5: null,
      val6: 10004,
      columnList,
      tableData
    }
  }
}
</script>
```

#### 列配置

**列配置**：列配置有两种方式：可以通过 `columns` 来定义列

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      val1: null,
      columnList,
      tableData
    }
  }
}
</script>
```

**定义列**：还可以通过 `grid-config`.`columns` 来定义列

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :grid-config="gridConfig"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      gridConfig
    }
  }
}
</script>
```

#### 加载中

**加载中**：按钮加载中

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="loading = !loading">切换</vxe-button>
    </div>
    <vxe-table-select v-model="val1" :loading="loading" :columns="columnList" :options="tableData"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      val1: null,
      loading: true,
      columnList,
      tableData
    }
  }
}
</script>
```

**表格加载中**：演示 `table-select` 的表格加载中

```vue
<template>
  <div>
    <div>
      <vxe-button status="primary" @click="gridConfig.loading = !gridConfig.loading">切换</vxe-button>
    </div>
    <vxe-table-select v-model="val1" :options="tableData" :gridConfig="gridConfig"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      border: true,
      loading: true,
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      gridConfig
    }
  }
}
</script>
```

#### 边框

**表格边框**：通过表格配置项 `grid-config`.border 设置。

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :grid-config="gridConfig"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      border: true,
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      gridConfig
    }
  }
}
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :grid-config="gridConfig" clearable></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      border: true,
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      gridConfig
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
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :option-props="{ value: 'id', label: 'name' }" @change="changeEvent"> </vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'name', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' }
    ]
    return {
      val1: null,
      columnList,
      tableData
    }
  },
  methods: {
    changeEvent({ value, row }) {
      console.log('选中行', value, row)
    }
  }
}
</script>
```

#### 点击行自动选中

**点击行自动选中**：演示 `table-select` 的点击行自动选中

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :grid-config="gridConfig" clearable></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      border: true,
      radioConfig: {
        trigger: 'row'
      }
    }
    return {
      val1: null,
      columnList,
      tableData,
      gridConfig
    }
  }
}
</script>
```

#### 自定义宽高

**设置容器宽高**：通过指定 `popup-config` 自定义容器宽高

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :popup-config="popupConfig" :option-props="{ value: 'id', label: 'name' }"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'name', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
      { id: 10005, name: 'Test5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
      { id: 10006, name: 'Test6', role: 'Designer', sex: 'Women', age: 21, address: 'test abc' },
      { id: 10007, name: 'Test7', role: 'Test', sex: 'Man', age: 29, address: 'test abc' },
      { id: 10008, name: 'Test8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
      { id: 10009, name: 'Test9', role: 'Test', sex: 'Man', age: 26, address: 'test abc' },
      { id: 10010, name: 'Test10', role: 'Develop', sex: 'Man', age: 38, address: 'test abc' },
      { id: 10011, name: 'Test11', role: 'Test', sex: 'Women', age: 29, address: 'test abc' },
      { id: 10012, name: 'Test12', role: 'Develop', sex: 'Man', age: 27, address: 'test abc' },
      { id: 10013, name: 'Test13', role: 'Test', sex: 'Women', age: 24, address: 'test abc' },
      { id: 10014, name: 'Test14', role: 'Develop', sex: 'Man', age: 34, address: 'test abc' },
      { id: 10015, name: 'Test15', role: 'Test', sex: 'Man', age: 21, address: 'test abc' },
      { id: 10016, name: 'Test16', role: 'Develop', sex: 'Women', age: 20, address: 'test abc' },
      { id: 10017, name: 'Test17', role: 'Test', sex: 'Man', age: 31, address: 'test abc' },
      { id: 10018, name: 'Test18', role: 'Develop', sex: 'Women', age: 32, address: 'test abc' },
      { id: 10019, name: 'Test19', role: 'Test', sex: 'Man', age: 37, address: 'test abc' },
      { id: 10020, name: 'Test20', role: 'Develop', sex: 'Man', age: 41, address: 'test abc' }
    ]
    const popupConfig = {
      width: 1000,
      height: 600
    }
    return {
      val1: null,
      columnList,
      tableData,
      popupConfig
    }
  }
}
</script>
```

#### 表尾数据

**表尾数据**：通过设置 `grid-config`.showFooter 和 `grid-config`.footerData 加载表尾数据

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :option-props="{ value: 'id', label: 'name' }" :grid-config="gridConfig"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
      { id: 10005, name: 'Test5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
      { id: 10006, name: 'Test6', role: 'Designer', sex: 'Women', age: 21, address: 'test abc' },
      { id: 10007, name: 'Test7', role: 'Test', sex: 'Man', age: 29, address: 'test abc' },
      { id: 10008, name: 'Test8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
      { id: 10009, name: 'Test9', role: 'Test', sex: 'Man', age: 26, address: 'test abc' }
    ]
    const gridConfig = {
      border: true,
      showFooter: true,
      footerData: [{ radio: '合计', name: '567', role: '789', sex: '666' }],
      columns: [
        { field: 'radio', type: 'radio', width: 70 },
        { field: 'name', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      gridConfig
    }
  }
}
</script>
```

### 2. 单选框

#### 显示复选框

**单选框**：演示 `table-select` 的单选框

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :option-props="{ value: 'value', label: 'label' }"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      val1: null,
      columnList,
      tableData
    }
  }
}
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :grid-config="gridConfig" clearable></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      border: true
    }
    return {
      val1: null,
      columnList,
      tableData,
      gridConfig
    }
  }
}
</script>
```

#### 点击行自动选中

**触发方式**：演示 `table-select` 的触发方式

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :grid-config="gridConfig" clearable></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      radioConfig: {
        trigger: 'row'
      },
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      gridConfig
    }
  }
}
</script>
```

### 3. 复选框

#### 显示复选框

**复选框**：演示 `table-select` 的复选框

**注意事项**：需要注意，value 值不能包含逗号，逗号属于分割值

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :option-props="{ value: 'value', label: 'label' }" multiple></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'checkbox', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      val1: null,
      columnList,
      tableData
    }
  }
}
</script>
```

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :grid-config="gridConfig" clearable multiple></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'checkbox', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      border: true
    }
    return {
      val1: null,
      columnList,
      tableData,
      gridConfig
    }
  }
}
</script>
```

#### 点击行自动选中

**点击行自动选中**：演示 `table-select` 的点击行自动选中

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :grid-config="gridConfig" clearable multiple></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const gridConfig = {
      checkboxConfig: {
        trigger: 'row'
      },
      columns: [
        { type: 'checkbox', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      gridConfig
    }
  }
}
</script>
```

### 4. 本地搜索

#### 过滤数据

**过滤数据**：通过设置 `filterable` 就可以设置过滤功能，自动对配置 `options` 的数据源进行过滤

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" v-bind="tableSelectOptions"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableSelectOptions = {
      filterable: true,
      gridConfig: {
        border: true,
        columns: [
          { type: 'radio', width: 70 },
          { field: 'label', title: 'Name' },
          { field: 'role', title: 'Role' },
          { field: 'sex', title: 'Sex' },
          { field: 'address', title: 'Address' }
        ]
      },
      options: [
        { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
        { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
        { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
        { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' },
        { value: 10005, label: 'Test5', role: 'PM', sex: 'Man', age: 32, address: 'Guangzhou' },
        { value: 10006, label: 'Test6', role: 'Develop', sex: 'Man', age: 24, address: 'test abc' },
        { value: 10007, label: 'Test7', role: 'Develop', sex: 'Man', age: 26, address: 'Shanghai' },
        { value: 10008, label: 'Test8', role: 'Test', sex: 'Women', age: 25, address: 'test abc' },
        { value: 10009, label: 'Test9', role: 'PM', sex: 'Women', age: 32, address: 'Guangzhou' },
        { value: 100010, label: 'Test10', role: 'Develop', sex: 'Women', age: 24, address: 'Guangzhou' }
      ]
    }
    return {
      tableSelectOptions,
      val1: null
    }
  }
}
</script>
```

#### 自定义过滤方法

**自定义过滤方法**：通过设置 `filter-config`.`filterMethod` 自定义过滤方法来重写匹配逻辑

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" v-bind="tableSelectOptions"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableSelectOptions = {
      filterable: true,
      filterConfig: {
        filterMethod({ filterValue, row }) {
          // 重写为精确匹配
          return row.label === filterValue
        }
      },
      gridConfig: {
        border: true,
        columns: [
          { type: 'radio', width: 70 },
          { field: 'label', title: 'Name' },
          { field: 'role', title: 'Role' },
          { field: 'sex', title: 'Sex' },
          { field: 'address', title: 'Address' }
        ]
      },
      options: [
        { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
        { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
        { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
        { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' },
        { value: 10005, label: 'Test5', role: 'PM', sex: 'Man', age: 32, address: 'Guangzhou' },
        { value: 10006, label: 'Test6', role: 'Develop', sex: 'Man', age: 24, address: 'test abc' },
        { value: 10007, label: 'Test7', role: 'Develop', sex: 'Man', age: 26, address: 'Shanghai' },
        { value: 10008, label: 'Test8', role: 'Test', sex: 'Women', age: 25, address: 'test abc' },
        { value: 10009, label: 'Test9', role: 'PM', sex: 'Women', age: 32, address: 'Guangzhou' },
        { value: 100010, label: 'Test10', role: 'Develop', sex: 'Women', age: 24, address: 'Guangzhou' }
      ]
    }
    return {
      tableSelectOptions,
      val1: null
    }
  }
}
</script>
```

#### 显示结果统计

**显示结果统计**：通过设置 `filter-config`.`showResultCount` 显示过滤结果的数量

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" v-bind="tableSelectOptions"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const tableSelectOptions = {
      filterable: true,
      filterConfig: {
        showResultCount: true
      },
      gridConfig: {
        border: true,
        columns: [
          { type: 'radio', width: 70 },
          { field: 'label', title: 'Name' },
          { field: 'role', title: 'Role' },
          { field: 'sex', title: 'Sex' },
          { field: 'address', title: 'Address' }
        ]
      },
      options: [
        { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
        { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
        { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
        { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' },
        { value: 10005, label: 'Test5', role: 'PM', sex: 'Man', age: 32, address: 'Guangzhou' },
        { value: 10006, label: 'Test6', role: 'Develop', sex: 'Man', age: 24, address: 'test abc' },
        { value: 10007, label: 'Test7', role: 'Develop', sex: 'Man', age: 26, address: 'Shanghai' },
        { value: 10008, label: 'Test8', role: 'Test', sex: 'Women', age: 25, address: 'test abc' },
        { value: 10009, label: 'Test9', role: 'PM', sex: 'Women', age: 32, address: 'Guangzhou' },
        { value: 100010, label: 'Test10', role: 'Develop', sex: 'Women', age: 24, address: 'Guangzhou' }
      ]
    }
    return {
      tableSelectOptions,
      val1: null
    }
  }
}
</script>
```

### 5. 远程搜索

#### 自动加载

**远程搜索**：通过设置 `filterable` 和 `remote` 和 `remote-config`.`queryMethod` 配置从服务端自动加载数据源

**注意事项**：需要注意远程搜索是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" v-bind="tableSelectOptions"></vxe-table-select>
  </div>
</template>

<script>
// 模拟后端接口
function loadList(searchValue) {
  const list = [
    { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
    { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
    { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
    { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' },
    { value: 10005, label: 'Test5', role: 'PM', sex: 'Man', age: 32, address: 'Guangzhou' },
    { value: 10006, label: 'Test6', role: 'Develop', sex: 'Man', age: 24, address: 'test abc' },
    { value: 10007, label: 'Test7', role: 'Develop', sex: 'Man', age: 26, address: 'Shanghai' },
    { value: 10008, label: 'Test8', role: 'Test', sex: 'Women', age: 25, address: 'test abc' },
    { value: 10009, label: 'Test9', role: 'PM', sex: 'Women', age: 32, address: 'Guangzhou' },
    { value: 100010, label: 'Test10', role: 'Develop', sex: 'Women', age: 24, address: 'Guangzhou' }
  ]
  return new Promise((resolve) => {
    setTimeout(() => {
      const rest = searchValue ? list.filter((item) => `${item.label}`.indexOf(searchValue) > -1) : list
      resolve(rest)
    }, 200)
  })
}
export default {
  data() {
    const tableSelectOptions = {
      filterable: true,
      remote: true,
      remoteConfig: {
        async queryMethod({ searchValue }) {
          tableSelectOptions.options = await loadList(searchValue)
        }
      },
      gridConfig: {
        border: true,
        columns: [
          { type: 'radio', width: 70 },
          { field: 'label', title: 'Name' },
          { field: 'role', title: 'Role' },
          { field: 'sex', title: 'Sex' },
          { field: 'address', title: 'Address' }
        ]
      },
      options: []
    }
    return {
      tableSelectOptions,
      val1: null
    }
  }
}
</script>
```

### 6. 查询表单

#### 查询表单

**表单搜索**：通过表格配置项 `grid-config`.`form-config` 设置。

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :grid-config="gridConfig" :popup-config="popupConfig" @form-submit="formSubmitEvent" @form-reset="formResetEvent"> </vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const allList = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' },
      { value: 10005, label: 'Test5', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10006, label: 'Test6', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' },
      { value: 10007, label: 'Test7', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10008, label: 'Test8', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    const tableData = []
    const formData = {
      name: '',
      role: '',
      sex: '',
      num: '',
      address: ''
    }
    const popupConfig = {
      width: 600,
      height: 400
    }
    const gridConfig = {
      border: true,
      formConfig: {
        data: formData,
        items: [
          { field: 'name', title: 'Name', itemRender: { name: 'VxeInput' } },
          {
            itemRender: {
              name: 'VxeButtonGroup',
              options: [
                { type: 'submit', content: '搜索', status: 'primary' },
                { type: 'reset', content: '重置' }
              ]
            }
          }
        ]
      },
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      formData,
      tableData,
      gridConfig,
      popupConfig,
      allList
    }
  },
  created() {
    this.searchData()
  },
  methods: {
    formSubmitEvent() {
      this.searchData()
    },
    formResetEvent() {
      this.searchData()
    },
    searchData() {
      if (this.formData.name) {
        const searchVal = `${this.formData.name}`.toLowerCase()
        this.tableData = this.allList.filter((row) => {
          if (`${row.label}`.toLowerCase().indexOf(searchVal) > -1) {
            return true
          }
          if (`${row.role}`.toLowerCase().indexOf(searchVal) > -1) {
            return true
          }
          return false
        })
      } else {
        this.tableData = this.allList
      }
    }
  }
}
</script>
```

#### 折叠表单

**折叠表单**：通过给表单项设置 `folding` 属性默认是不显示的，设置 `collapse-node` 为折叠按钮的操作项

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :option-props="{ value: 'id', label: 'name' }" :popup-config="popupConfig" :grid-config="gridConfig" @form-submit="formSubmitEvent" @form-reset="formResetEvent"> </vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { field: 'name', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
      { id: 10005, name: 'Test5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
      { id: 10006, name: 'Test6', role: 'Designer', sex: 'Women', age: 21, address: 'test abc' },
      { id: 10007, name: 'Test7', role: 'Test', sex: 'Man', age: 29, address: 'test abc' },
      { id: 10008, name: 'Test8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
      { id: 10009, name: 'Test9', role: 'Test', sex: 'Man', age: 26, address: 'test abc' }
    ]
    const popupConfig = {
      width: 800,
      height: 500
    }
    const gridConfig = {
      border: true,
      formConfig: {
        data: {
          name: '',
          role: '',
          sex: '',
          num: '',
          address: ''
        },
        items: [
          { field: 'name', title: '名称', span: 8, itemRender: { name: 'VxeInput' } },
          { field: 'email', title: '邮件', span: 8, itemRender: { name: 'VxeInput' } },
          { field: 'nickname', title: '昵称', span: 8, folding: true, itemRender: { name: 'VxeInput' } },
          { field: 'role', title: '角色', span: 8, folding: true, itemRender: { name: 'VxeInput' } },
          { field: 'age', title: '年龄', span: 8, folding: true, itemRender: { name: 'VxeInput' } },
          {
            span: 8,
            collapseNode: true,
            itemRender: {
              name: 'VxeButtonGroup',
              options: [
                { type: 'submit', content: '搜索', status: 'primary' },
                { type: 'reset', content: '重置' }
              ]
            }
          }
        ]
      }
    }
    return {
      val1: null,
      columnList,
      tableData,
      popupConfig,
      gridConfig
    }
  },
  methods: {
    formSubmitEvent() {
      console.log('form submit')
    },
    formResetEvent() {
      console.log('form reset')
    }
  }
}
</script>
```

### 7. 分页

#### 分页单选

**分页**：通过表格配置项 `grid-config`.`pager-config` 设置。

**注意事项**：需要注意分页是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :options="tableData" :popup-config="popupConfig" :grid-config="gridConfig" @page-change="pageChangeEvent"> </vxe-table-select>
  </div>
</template>

<script>
const allList = [
  { value: 'Test1', label: 'Test1', nickname: 'T1', role: 'Develop', sex: 'Man', age: 28, address: 'Shenzhen' },
  { value: 'Test2', label: 'Test2', nickname: 'T2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
  { value: 'Test3', label: 'Test3', nickname: 'T3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
  { value: 'Test4', label: 'Test4', nickname: 'T4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
  { value: 'Test5', label: 'Test5', nickname: 'T5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
  { value: 'Test6', label: 'Test6', nickname: 'T6', role: 'Designer', sex: 'Women', age: 21, address: 'Shenzhen' },
  { value: 'Test7', label: 'Test7', nickname: 'T7', role: 'Test', sex: 'Man', age: 29, address: 'Shenzhen' },
  { value: 'Test8', label: 'Test8', nickname: 'T8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
  { value: 'Test9', label: 'Test9', nickname: 'T9', role: 'Develop', sex: 'Man', age: 35, address: 'Shenzhen' },
  { value: 'Test10', label: 'Test10', nickname: 'T10', role: 'Develop', sex: 'Man', age: 35, address: 'Guangzhou' },
  { value: 'Test11', label: 'Test11', nickname: 'T11', role: 'Develop', sex: 'Man', age: 49, address: 'Guangzhou' },
  { value: 'Test12', label: 'Test12', nickname: 'T12', role: 'Develop', sex: 'Women', age: 45, address: 'Shanghai' },
  { value: 'Test13', label: 'Test13', nickname: 'T13', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test14', label: 'Test14', nickname: 'T14', role: 'Test', sex: 'Man', age: 29, address: 'Shanghai' },
  { value: 'Test15', label: 'Test15', nickname: 'T15', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test16', label: 'Test16', nickname: 'T16', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test17', label: 'Test17', nickname: 'T17', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test18', label: 'Test18', nickname: 'T18', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' },
  { value: 'Test19', label: 'Test19', nickname: 'T19', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test20', label: 'Test20', nickname: 'T20', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test21', label: 'Test21', nickname: 'T21', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test22', label: 'Test22', nickname: 'T22', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' }
]
export default {
  data() {
    const tableData = []
    const popupConfig = {
      width: 600,
      height: 400
    }
    const pagerConfig = {
      total: 0,
      currentPage: 1,
      pageSize: 10
    }
    const gridConfig = {
      border: true,
      loading: false,
      pagerConfig,
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      popupConfig,
      pagerConfig,
      gridConfig
    }
  },
  methods: {
    pageChangeEvent({ pageSize, currentPage }) {
      this.pagerConfig.currentPage = currentPage
      this.pagerConfig.pageSize = pageSize
      this.handlePageData()
    },
    // 模拟前端分页
    handlePageData() {
      this.gridConfig.loading = true
      setTimeout(() => {
        const { pageSize, currentPage } = this.pagerConfig
        this.pagerConfig.total = allList.length
        this.tableData = allList.slice((currentPage - 1) * pageSize, currentPage * pageSize)
        this.gridConfig.loading = false
      }, 100)
    }
  },
  created() {
    this.handlePageData()
  }
}
</script>
```

#### 分页多选

**多选**：多选的使用用

**注意事项**：需要注意分页是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" multiple :options="tableData" :popup-config="popupConfig" :grid-config="gridConfig" @page-change="pageChangeEvent"> </vxe-table-select>
  </div>
</template>

<script>
const allList = [
  { value: 'Test1', label: 'Test1', nickname: 'T1', role: 'Develop', sex: 'Man', age: 28, address: 'Shenzhen' },
  { value: 'Test2', label: 'Test2', nickname: 'T2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
  { value: 'Test3', label: 'Test3', nickname: 'T3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
  { value: 'Test4', label: 'Test4', nickname: 'T4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
  { value: 'Test5', label: 'Test5', nickname: 'T5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
  { value: 'Test6', label: 'Test6', nickname: 'T6', role: 'Designer', sex: 'Women', age: 21, address: 'Shenzhen' },
  { value: 'Test7', label: 'Test7', nickname: 'T7', role: 'Test', sex: 'Man', age: 29, address: 'Shenzhen' },
  { value: 'Test8', label: 'Test8', nickname: 'T8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
  { value: 'Test9', label: 'Test9', nickname: 'T9', role: 'Develop', sex: 'Man', age: 35, address: 'Shenzhen' },
  { value: 'Test10', label: 'Test10', nickname: 'T10', role: 'Develop', sex: 'Man', age: 35, address: 'Guangzhou' },
  { value: 'Test11', label: 'Test11', nickname: 'T11', role: 'Develop', sex: 'Man', age: 49, address: 'Guangzhou' },
  { value: 'Test12', label: 'Test12', nickname: 'T12', role: 'Develop', sex: 'Women', age: 45, address: 'Shanghai' },
  { value: 'Test13', label: 'Test13', nickname: 'T13', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test14', label: 'Test14', nickname: 'T14', role: 'Test', sex: 'Man', age: 29, address: 'Shanghai' },
  { value: 'Test15', label: 'Test15', nickname: 'T15', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test16', label: 'Test16', nickname: 'T16', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test17', label: 'Test17', nickname: 'T17', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test18', label: 'Test18', nickname: 'T18', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' },
  { value: 'Test19', label: 'Test19', nickname: 'T19', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test20', label: 'Test20', nickname: 'T20', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test21', label: 'Test21', nickname: 'T21', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test22', label: 'Test22', nickname: 'T22', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' }
]
export default {
  data() {
    const tableData = []
    const popupConfig = {
      width: 600,
      height: 400
    }
    const pagerConfig = {
      total: 0,
      currentPage: 1,
      pageSize: 10
    }
    const gridConfig = {
      border: true,
      loading: false,
      pagerConfig,
      columns: [
        { type: 'checkbox', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    return {
      val1: null,
      tableData,
      popupConfig,
      pagerConfig,
      gridConfig
    }
  },
  methods: {
    pageChangeEvent({ pageSize, currentPage }) {
      this.pagerConfig.currentPage = currentPage
      this.pagerConfig.pageSize = pageSize
      this.handlePageData()
    },
    // 模拟前端分页
    handlePageData() {
      this.gridConfig.loading = true
      setTimeout(() => {
        const { pageSize, currentPage } = this.pagerConfig
        this.pagerConfig.total = allList.length
        this.tableData = allList.slice((currentPage - 1) * pageSize, currentPage * pageSize)
        this.gridConfig.loading = false
      }, 100)
    }
  },
  created() {
    this.handlePageData()
  }
}
</script>
```

### 8. 数据代理

#### 查询接口

**配置查询接口**：只需要配置好数据源即可；非常简单就可以渲染一个下拉表格。 通过 `grid-config`.`proxy-config`.`ajax`.query 配置查询接口

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :grid-config="gridConfig"></vxe-table-select>
  </div>
</template>

<script>
// 模拟接口
const findList = () => {
  console.log('调用查询接口')
  return new Promise((resolve) => {
    setTimeout(() => {
      const list = [
        { value: 10001, label: 'Test1', nickname: 'T1', role: 'Develop', sex: 'Man', age: 28, address: 'Shenzhen' },
        { value: 10002, label: 'Test2', nickname: 'T2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
        { value: 10003, label: 'Test3', nickname: 'T3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
        { value: 10004, label: 'Test4', nickname: 'T4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
        { value: 10005, label: 'Test5', nickname: 'T5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
        { value: 10006, label: 'Test6', nickname: 'T6', role: 'Designer', sex: 'Women', age: 21, address: 'Shenzhen' },
        { value: 10007, label: 'Test7', nickname: 'T7', role: 'Test', sex: 'Man', age: 29, address: 'Shenzhen' },
        { value: 10008, label: 'Test8', nickname: 'T8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
        { value: 10009, label: 'Test9', nickname: 'T9', role: 'Develop', sex: 'Man', age: 35, address: 'Shenzhen' },
        { value: 100010, label: 'Test10', nickname: 'T10', role: 'Develop', sex: 'Man', age: 35, address: 'Guangzhou' }
      ]
      resolve(list)
    }, 300)
  })
}
export default {
  data() {
    const gridConfig = {
      border: true,
      proxyConfig: {
        ajax: {
          query: () => {
            // 默认接收 Promise<any[]>
            return findList()
          }
        }
      },
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    const val1 = null
    return {
      gridConfig,
      val1
    }
  }
}
</script>
```

#### 分页查询接口

**配置分页查询接口**：分页查询跟列表查询的配置是一模一样的，区别就是多加一个分页配置项 `page-config`，以及接口响应结果带分页信息

**注意事项**：需要注意分页是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :grid-config="gridConfig" :popup-config="popupConfig"></vxe-table-select>
  </div>
</template>

<script>
const list = [
  { value: 'Test1', label: 'Test1', nickname: 'T1', role: 'Develop', sex: 'Man', age: 28, address: 'Shenzhen' },
  { value: 'Test2', label: 'Test2', nickname: 'T2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
  { value: 'Test3', label: 'Test3', nickname: 'T3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
  { value: 'Test4', label: 'Test4', nickname: 'T4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
  { value: 'Test5', label: 'Test5', nickname: 'T5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
  { value: 'Test6', label: 'Test6', nickname: 'T6', role: 'Designer', sex: 'Women', age: 21, address: 'Shenzhen' },
  { value: 'Test7', label: 'Test7', nickname: 'T7', role: 'Test', sex: 'Man', age: 29, address: 'Shenzhen' },
  { value: 'Test8', label: 'Test8', nickname: 'T8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
  { value: 'Test9', label: 'Test9', nickname: 'T9', role: 'Develop', sex: 'Man', age: 35, address: 'Shenzhen' },
  { value: 'Test10', label: 'Test10', nickname: 'T10', role: 'Develop', sex: 'Man', age: 35, address: 'Guangzhou' },
  { value: 'Test11', label: 'Test11', nickname: 'T11', role: 'Develop', sex: 'Man', age: 49, address: 'Guangzhou' },
  { value: 'Test12', label: 'Test12', nickname: 'T12', role: 'Develop', sex: 'Women', age: 45, address: 'Shanghai' },
  { value: 'Test13', label: 'Test13', nickname: 'T13', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test14', label: 'Test14', nickname: 'T14', role: 'Test', sex: 'Man', age: 29, address: 'Shanghai' },
  { value: 'Test15', label: 'Test15', nickname: 'T15', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test16', label: 'Test16', nickname: 'T16', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test17', label: 'Test17', nickname: 'T17', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test18', label: 'Test18', nickname: 'T18', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' },
  { value: 'Test19', label: 'Test19', nickname: 'T19', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test20', label: 'Test20', nickname: 'T20', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test21', label: 'Test21', nickname: 'T21', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test22', label: 'Test22', nickname: 'T22', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' }
]
// 模拟接口
const findPageList = (pageSize, currentPage) => {
  console.log(`调用查询接口 pageSize=${pageSize} currentPage=${currentPage}`)
  return new Promise((resolve) => {
    setTimeout(() => {
      resolve({
        result: list.slice((currentPage - 1) * pageSize, currentPage * pageSize),
        page: {
          total: list.length
        }
      })
    }, 100)
  })
}
export default {
  data() {
    const gridConfig = {
      border: true,
      pagerConfig: {},
      proxyConfig: {
        ajax: {
          query: ({ page }) => {
            // 默认接收 Promise<{ result: [], page: { total: 100 } }>
            return findPageList(page.pageSize, page.currentPage)
          }
        }
      },
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    const popupConfig = {
      width: 600,
      height: 400
    }
    const val1 = null
    return {
      gridConfig,
      popupConfig,
      val1
    }
  }
}
</script>
```

#### 集成表单查询

**配置表单查询**：只需要通过 `form-config`.items 配置表单项并通过 `proxy-config`.form 启用表单数据代理，就可以非常简单的渲染一个查询表单。 如果需要默认值，还可以通过 `itemRender`.`defaultValue` 设置

**注意事项**：需要注意分页是无法回显的，当选择的数据未被加载时将无法显示，仅支持 `option-props`.value 和 `option-props`.label 相同时可以使用

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :grid-config="gridConfig" :popup-config="popupConfig"></vxe-table-select>
  </div>
</template>

<script>
const list = [
  { value: 'Test1', label: 'Test1', nickname: 'T1', role: 'Develop', sex: 'Man', age: 28, address: 'Shenzhen' },
  { value: 'Test2', label: 'Test2', nickname: 'T2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
  { value: 'Test3', label: 'Test3', nickname: 'T3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
  { value: 'Test4', label: 'Test4', nickname: 'T4', role: 'Designer', sex: 'Women', age: 23, address: 'test abc' },
  { value: 'Test5', label: 'Test5', nickname: 'T5', role: 'Develop', sex: 'Women', age: 30, address: 'Shanghai' },
  { value: 'Test6', label: 'Test6', nickname: 'T6', role: 'Designer', sex: 'Women', age: 21, address: 'Shenzhen' },
  { value: 'Test7', label: 'Test7', nickname: 'T7', role: 'Test', sex: 'Man', age: 29, address: 'Shenzhen' },
  { value: 'Test8', label: 'Test8', nickname: 'T8', role: 'Develop', sex: 'Man', age: 35, address: 'test abc' },
  { value: 'Test9', label: 'Test9', nickname: 'T9', role: 'Develop', sex: 'Man', age: 35, address: 'Shenzhen' },
  { value: 'Test10', label: 'Test10', nickname: 'T10', role: 'Develop', sex: 'Man', age: 35, address: 'Guangzhou' },
  { value: 'Test11', label: 'Test11', nickname: 'T11', role: 'Develop', sex: 'Man', age: 49, address: 'Guangzhou' },
  { value: 'Test12', label: 'Test12', nickname: 'T12', role: 'Develop', sex: 'Women', age: 45, address: 'Shanghai' },
  { value: 'Test13', label: 'Test13', nickname: 'T13', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test14', label: 'Test14', nickname: 'T14', role: 'Test', sex: 'Man', age: 29, address: 'Shanghai' },
  { value: 'Test15', label: 'Test15', nickname: 'T15', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test16', label: 'Test16', nickname: 'T16', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test17', label: 'Test17', nickname: 'T17', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test18', label: 'Test18', nickname: 'T18', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' },
  { value: 'Test19', label: 'Test19', nickname: 'T19', role: 'Develop', sex: 'Man', age: 39, address: 'Guangzhou' },
  { value: 'Test20', label: 'Test20', nickname: 'T20', role: 'Test', sex: 'Women', age: 35, address: 'Guangzhou' },
  { value: 'Test21', label: 'Test21', nickname: 'T21', role: 'Test', sex: 'Man', age: 39, address: 'Shanghai' },
  { value: 'Test22', label: 'Test22', nickname: 'T22', role: 'Develop', sex: 'Man', age: 44, address: 'Guangzhou' }
]
// 模拟接口
const findPageList = (pageSize, currentPage, formData) => {
  console.log(`调用查询接口 pageSize=${pageSize} currentPage=${currentPage} formData=`, formData)
  return new Promise((resolve) => {
    setTimeout(() => {
      const searchVal = `${formData.name || ''}`.toLowerCase()
      const rest = searchVal
        ? list.filter((item) => {
            if (`${item.label}`.toLowerCase().indexOf(searchVal) > -1) {
              return true
            }
            if (`${item.role}`.toLowerCase().indexOf(searchVal) > -1) {
              return true
            }
            if (`${item.address}`.toLowerCase().indexOf(searchVal) > -1) {
              return true
            }
            return false
          })
        : list
      resolve({
        result: rest.slice((currentPage - 1) * pageSize, currentPage * pageSize),
        page: {
          total: rest.length
        }
      })
    }, 100)
  })
}
export default {
  data() {
    const gridConfig = {
      border: true,
      pagerConfig: {},
      formConfig: {
        items: [
          { field: 'name', title: 'Name', itemRender: { name: 'VxeInput' } },
          {
            itemRender: {
              name: 'VxeButtonGroup',
              options: [
                { type: 'submit', content: '搜索', status: 'primary' },
                { type: 'reset', content: '重置' }
              ]
            }
          }
        ]
      },
      proxyConfig: {
        form: true,
        ajax: {
          query: ({ form, page }) => {
            // 默认接收 Promise<{ result: [], page: { total: 100 } }>
            return findPageList(page.pageSize, page.currentPage, form)
          }
        }
      },
      columns: [
        { type: 'radio', width: 70 },
        { field: 'label', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' },
        { field: 'address', title: 'Address' }
      ]
    }
    const popupConfig = {
      width: 600,
      height: 400
    }
    const val1 = null
    return {
      gridConfig,
      popupConfig,
      val1
    }
  }
}
</script>
```

### 9. 虚拟滚动（大量数据选项）

#### 纵向虚拟滚动

**纵向虚拟滚动**：通过 `grid-config`.virtual-y-config.enabled 与 `grid-config`.virtual-y-config.gt 组合开启，其中 enabled 为总开关，gt 是指当总行数大于指定行数时自动开启。

**注意事项**：虚拟滚动必须设置容器宽高 `popup-config`.width 和 `popup-config`.height

**虚拟滚动默认是开启的**：演示 `table-select` 的虚拟滚动默认是开启的

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :popup-config="popupConfig" :option-props="{ value: 'id', label: 'name' }"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { type: 'seq', width: 70 },
      { field: 'name', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' }
    ]
    const tableData = []
    const popupConfig = {
      width: 500,
      height: 400
    }
    return {
      val1: null,
      columnList,
      tableData,
      popupConfig
    }
  },
  methods: {
    // 模拟行数据
    loadList(size = 200) {
      const dataList = []
      for (let i = 0; i < size; i++) {
        dataList.push({
          id: 10000 + i,
          name: 'Test' + i,
          role: 'Developer',
          sex: '男'
        })
      }
      this.tableData = dataList
    }
  },
  created() {
    this.loadList(500)
  }
}
</script>
```

#### 横向虚拟滚动

**横向虚拟滚动**：通过 `grid-config`.virtual-x-config.enabled 与 `grid-config`.virtual-x-config.gt 组合开启，其中 enabled 为总开关，gt 是指当总列数大于指定列数时自动开启。

**注意事项**：虚拟滚动必须设置容器宽高 `popup-config`.width 和 `popup-config`.height

**虚拟滚动默认是开启的**：演示 `table-select` 的虚拟滚动默认是开启的

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :popup-config="popupConfig" :option-props="{ value: 'id', label: 'name' }"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { title: '列0', field: 'col0', width: 160 },
      { title: '列1', field: 'col1', width: 100 },
      { title: '列2', field: 'col2', width: 160 },
      { title: '列3', field: 'col3', width: 200 },
      { title: '列4', field: 'col4', width: 140 },
      { title: '列5', field: 'col5', width: 300 },
      { title: '列6', field: 'col6', width: 160 },
      { title: '列7', field: 'col7', width: 120 },
      { title: '列8', field: 'col8', width: 400 },
      { title: '列9', field: 'col9', width: 160 },
      { title: '列10', field: 'col10', width: 160 },
      { title: '列11', field: 'col11', width: 180 },
      { title: '列12', field: 'col12', width: 160 },
      { title: '列13', field: 'col13', width: 80 },
      { title: '列14', field: 'col14', width: 120 },
      { title: '列15', field: 'col15', width: 360 },
      { title: '列16', field: 'col16', width: 150 },
      { title: '列17', field: 'col17', width: 380 },
      { title: '列18', field: 'col18', width: 100 },
      { title: '列19', field: 'col19', width: 290 },
      { title: '列20', field: 'col20', width: 80 },
      { title: '列21', field: 'col21', width: 100 },
      { title: '列22', field: 'col22', width: 120 },
      { title: '列23', field: 'col23', width: 270 },
      { title: '列24', field: 'col24', width: 330 },
      { title: '列25', field: 'col25', width: 460 },
      { title: '列26', field: 'col26', width: 280 },
      { title: '列27', field: 'col27', width: 220 },
      { title: '列28', field: 'col28', width: 120 },
      { title: '列29', field: 'col29', width: 180 },
      { title: '列30', field: 'col30', width: 500 },
      { title: '列31', field: 'col31', width: 600 },
      { title: '列32', field: 'col32', width: 100 },
      { title: '列33', field: 'col33', width: 490 },
      { title: '列34', field: 'col34', width: 100 },
      { title: '列35', field: 'col35', width: 150 },
      { title: '列36', field: 'col36', width: 800 },
      { title: '列37', field: 'col37', width: 400 },
      { title: '列38', field: 'col38', width: 800 },
      { title: '列39', field: 'col39', width: 360 },
      { title: '列40', field: 'col40', width: 420 },
      { title: '列41', field: 'col41', width: 100 },
      { title: '列42', field: 'col42', width: 120 },
      { title: '列43', field: 'col43', width: 280 },
      { title: '列44', field: 'col44', width: 170 },
      { title: '列45', field: 'col45', width: 370 },
      { title: '列46', field: 'col46', width: 420 },
      { title: '列47', field: 'col47', width: 170 },
      { title: '列48', field: 'col48', width: 400 },
      { title: '列49', field: 'col49', width: 220 },
      { title: '列50', field: 'col50', width: 170 },
      { title: '列51', field: 'col51', width: 160 },
      { title: '列52', field: 'col52', width: 500 },
      { title: '列53', field: 'col53', width: 280 },
      { title: '列54', field: 'col54', width: 170 },
      { title: '列55', field: 'col55', width: 370 },
      { title: '列56', field: 'col56', width: 120 },
      { title: '列57', field: 'col57', width: 170 },
      { title: '列58', field: 'col58', width: 400 },
      { title: '列59', field: 'col59', width: 220 },
      { title: '列60', field: 'col60', width: 650 },
      { title: '列61', field: 'col61', width: 600 },
      { title: '列62', field: 'col62', width: 100 },
      { title: '列63', field: 'col63', width: 490 },
      { title: '列64', field: 'col64', width: 100 },
      { title: '列65', field: 'col65', width: 150 },
      { title: '列66', field: 'col66', width: 800 },
      { title: '列67', field: 'col67', width: 400 },
      { title: '列68', field: 'col68', width: 800 },
      { title: '列69', field: 'col69', width: 360 },
      { title: '列70', field: 'col70', width: 650 },
      { title: '列71', field: 'col71', width: 600 },
      { title: '列72', field: 'col72', width: 100 },
      { title: '列73', field: 'col73', width: 490 },
      { title: '列74', field: 'col74', width: 100 },
      { title: '列75', field: 'col75', width: 150 },
      { title: '列76', field: 'col76', width: 800 },
      { title: '列77', field: 'col77', width: 400 },
      { title: '列78', field: 'col78', width: 800 },
      { title: '列79', field: 'col79', width: 360 },
      { title: '列80', field: 'col80', width: 650 },
      { title: '列81', field: 'col81', width: 600 },
      { title: '列82', field: 'col82', width: 100 },
      { title: '列83', field: 'col83', width: 490 },
      { title: '列84', field: 'col84', width: 100 },
      { title: '列85', field: 'col85', width: 150 },
      { title: '列86', field: 'col86', width: 800 },
      { title: '列87', field: 'col87', width: 400 },
      { title: '列88', field: 'col88', width: 800 },
      { title: '列89', field: 'col89', width: 360 },
      { title: '列90', field: 'col90', width: 650 },
      { title: '列91', field: 'col91', width: 600 },
      { title: '列92', field: 'col92', width: 100 },
      { title: '列93', field: 'col93', width: 490 },
      { title: '列94', field: 'col94', width: 100 },
      { title: '列95', field: 'col95', width: 150 },
      { title: '列96', field: 'col96', width: 800 },
      { title: '列97', field: 'col97', width: 400 },
      { title: '列98', field: 'col98', width: 800 },
      { title: '列99', field: 'col99', width: 360 },
      { title: '列100', field: 'col100', width: 360 }
    ]
    const tableData = []
    const popupConfig = {
      width: 500,
      height: 400
    }
    return {
      val1: null,
      columnList,
      tableData,
      popupConfig
    }
  },
  methods: {
    // 模拟行与列数据
    loadDataAndColumns(rowSize) {
      const colList = []
      for (let i = 0; i < 120; i++) {
        colList.push({
          field: `col${i}`,
          title: `标题${i}`,
          width: 160
        })
      }
      const dataList = []
      for (let i = 0; i < rowSize; i++) {
        const item = {
          id: 10000 + i
        }
        for (let j = 0; j < colList.length; j++) {
          item[`col${j}`] = `值_${i}_${j}`
        }
        dataList.push(item)
      }
      this.tableData = dataList
    }
  },
  created() {
    this.loadDataAndColumns(20)
  }
}
</script>
```

#### 纵向和横向虚拟滚动

**同时纵向与横向虚拟滚动**：演示 `table-select` 的同时纵向与横向虚拟滚动

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadDataAndColumns(100, 50)">100行50列</vxe-button>
      <vxe-button @click="loadDataAndColumns(1000, 80)">1k行80列</vxe-button>
      <vxe-button @click="loadDataAndColumns(5000, 100)">5k行100列</vxe-button>
      <vxe-button @click="loadDataAndColumns(10000, 150)">1w行150列</vxe-button>
      <vxe-button @click="loadDataAndColumns(30000, 200)">3w行200列</vxe-button>
    </p>
    <p>
      <vxe-button @click="loadDataAndColumns(50, 50)">50行100列</vxe-button>
      <vxe-button @click="loadDataAndColumns(80, 1000)">80行1k列</vxe-button>
      <vxe-button @click="loadDataAndColumns(100, 5000)">100行5k列</vxe-button>
      <vxe-button @click="loadDataAndColumns(150, 10000)">200行1w列</vxe-button>
      <vxe-button @click="loadDataAndColumns(200, 30000)">200行3w列</vxe-button>
    </p>
    <vxe-table-select v-model="val1" :loading="loading" :columns="columnList" :options="tableData" :popup-config="popupConfig" :option-props="{ value: 'id', label: 'name' }" multiple></vxe-table-select>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const columnList = []
    const tableData = []
    const popupConfig = {
      width: 500,
      height: 400
    }
    return {
      val1: null,
      loading: false,
      columnList,
      tableData,
      popupConfig
    }
  },
  methods: {
    // 模拟行与列数据
    loadDataAndColumns(rowSize, colSize) {
      this.loading = true
      setTimeout(() => {
        const colList = [
          { type: 'checkbox', width: 70 },
          { field: 'name', title: 'Name', width: 100 }
        ]
        for (let i = 0; i < colSize; i++) {
          colList.push({
            field: `col${i}`,
            title: `标题${i}`,
            width: 160
          })
        }
        const dataList = []
        for (let i = 0; i < rowSize; i++) {
          const item = {
            id: 10000 + i,
            name: `Name ${i}`
          }
          for (let j = 0; j < colList.length; j++) {
            item[`col${j}`] = `值_${i}_${j}`
          }
          dataList.push(item)
        }
        const startTime = Date.now()
        this.columnList = colList
        this.tableData = dataList
        this.$nextTick(() => {
          VxeUI.modal.message({
            content: `加载时间 ${Date.now() - startTime} 毫秒`,
            status: 'success'
          })
          this.loading = false
        })
      }, 350)
    }
  },
  mounted() {
    this.loadDataAndColumns(50, 50)
  }
}
</script>
```

#### 使用分组表头

**分组表头**：纵向虚拟滚动

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :popup-config="popupConfig" :option-props="{ value: 'id', label: 'name' }"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { type: 'seq', width: 70 },
      {
        title: '分组1',
        children: [
          { field: 'name', title: 'Name' },
          { field: 'role', title: 'Role' }
        ]
      },
      {
        title: '分组1',
        children: [{ field: 'sex', title: 'Sex' }]
      },
      { field: 'age', title: 'age' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = []
    const popupConfig = {
      width: 500,
      height: 400
    }
    return {
      val1: null,
      columnList,
      tableData,
      popupConfig
    }
  },
  methods: {
    // 模拟行数据
    loadList(size = 200) {
      const dataList = []
      for (let i = 0; i < size; i++) {
        dataList.push({
          id: 10000 + i,
          name: 'Test' + i,
          role: 'Developer',
          sex: '男',
          age: 40,
          address: 'Address'
        })
      }
      this.tableData = dataList
    }
  },
  created() {
    this.loadList(500)
  }
}
</script>
```

**横向虚拟滚动**：演示 `table-select` 的横向虚拟滚动

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :popup-config="popupConfig" :option-props="{ value: 'id', label: 'name' }"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'radio', width: 70 },
      { type: 'seq', width: 70 },
      {
        title: '分组1',
        children: [
          { title: '列0', field: 'col0', width: 160 },
          { title: '列1', field: 'col1', width: 100 },
          { title: '列2', field: 'col2', width: 160 },
          { title: '列3', field: 'col3', width: 200 },
          { title: '列4', field: 'col4', width: 140 },
          { title: '列5', field: 'col5', width: 300 },
          { title: '列6', field: 'col6', width: 160 },
          { title: '列7', field: 'col7', width: 120 },
          { title: '列8', field: 'col8', width: 400 },
          { title: '列9', field: 'col9', width: 160 },
          { title: '列10', field: 'col10', width: 160 },
          { title: '列11', field: 'col11', width: 180 },
          { title: '列12', field: 'col12', width: 160 }
        ]
      },
      {
        title: '分组1',
        children: [
          { title: '列13', field: 'col13', width: 80 },
          { title: '列14', field: 'col14', width: 120 },
          { title: '列15', field: 'col15', width: 360 },
          { title: '列16', field: 'col16', width: 150 },
          { title: '列17', field: 'col17', width: 380 },
          { title: '列18', field: 'col18', width: 100 },
          { title: '列19', field: 'col19', width: 290 },
          { title: '列20', field: 'col20', width: 80 },
          { title: '列21', field: 'col21', width: 100 },
          { title: '列22', field: 'col22', width: 120 },
          { title: '列23', field: 'col23', width: 270 },
          { title: '列24', field: 'col24', width: 330 },
          { title: '列25', field: 'col25', width: 460 },
          { title: '列26', field: 'col26', width: 280 },
          { title: '列27', field: 'col27', width: 220 }
        ]
      },
      {
        title: '分组3',
        children: [
          { title: '列28', field: 'col28', width: 120 },
          { title: '列29', field: 'col29', width: 180 },
          { title: '列30', field: 'col30', width: 500 },
          { title: '列31', field: 'col31', width: 600 },
          { title: '列32', field: 'col32', width: 100 },
          { title: '列33', field: 'col33', width: 490 },
          { title: '列34', field: 'col34', width: 100 },
          { title: '列35', field: 'col35', width: 150 },
          { title: '列36', field: 'col36', width: 800 },
          { title: '列37', field: 'col37', width: 400 },
          { title: '列38', field: 'col38', width: 800 },
          { title: '列39', field: 'col39', width: 360 },
          { title: '列40', field: 'col40', width: 420 },
          { title: '列41', field: 'col41', width: 100 },
          { title: '列42', field: 'col42', width: 120 },
          { title: '列43', field: 'col43', width: 280 },
          { title: '列44', field: 'col44', width: 170 },
          { title: '列45', field: 'col45', width: 370 },
          { title: '列46', field: 'col46', width: 120 },
          { title: '列47', field: 'col47', width: 170 },
          { title: '列48', field: 'col48', width: 400 },
          { title: '列49', field: 'col49', width: 220 },
          { title: '列50', field: 'col50', width: 170 },
          { title: '列51', field: 'col51', width: 160 },
          { title: '列52', field: 'col52', width: 100 }
        ]
      },
      {
        title: '分组4',
        children: [
          { title: '列53', field: 'col53', width: 280 },
          { title: '列54', field: 'col54', width: 170 },
          { title: '列55', field: 'col55', width: 370 },
          { title: '列56', field: 'col56', width: 120 },
          { title: '列57', field: 'col57', width: 170 },
          { title: '列58', field: 'col58', width: 400 },
          { title: '列59', field: 'col59', width: 220 },
          { title: '列61', field: 'col61', width: 600 },
          { title: '列62', field: 'col62', width: 100 },
          { title: '列63', field: 'col63', width: 490 },
          { title: '列64', field: 'col64', width: 100 },
          { title: '列65', field: 'col65', width: 150 },
          { title: '列66', field: 'col66', width: 800 },
          { title: '列67', field: 'col67', width: 400 },
          { title: '列68', field: 'col68', width: 800 },
          { title: '列69', field: 'col69', width: 360 },
          { title: '列71', field: 'col71', width: 600 },
          { title: '列72', field: 'col72', width: 100 },
          { title: '列73', field: 'col73', width: 490 },
          { title: '列74', field: 'col74', width: 100 },
          { title: '列75', field: 'col75', width: 150 },
          { title: '列76', field: 'col76', width: 800 },
          { title: '列77', field: 'col77', width: 400 },
          { title: '列78', field: 'col78', width: 800 },
          { title: '列79', field: 'col79', width: 360 },
          { title: '列81', field: 'col81', width: 600 },
          { title: '列82', field: 'col82', width: 100 },
          { title: '列83', field: 'col83', width: 490 },
          { title: '列84', field: 'col84', width: 100 },
          { title: '列85', field: 'col85', width: 150 },
          { title: '列86', field: 'col86', width: 800 },
          { title: '列87', field: 'col87', width: 400 },
          { title: '列88', field: 'col88', width: 800 },
          { title: '列89', field: 'col89', width: 360 }
        ]
      }
    ]
    const tableData = []
    const popupConfig = {
      width: 500,
      height: 400
    }
    return {
      val1: null,
      columnList,
      tableData,
      popupConfig
    }
  },
  methods: {
    // 模拟行与列数据
    loadDataAndColumns(rowSize) {
      const colList = []
      for (let i = 0; i < 90; i++) {
        colList.push({
          field: `col${i}`,
          title: `标题${i}`,
          width: 160
        })
      }
      const dataList = []
      for (let i = 0; i < rowSize; i++) {
        const item = {
          id: 10000 + i
        }
        for (let j = 0; j < colList.length; j++) {
          item[`col${j}`] = `值_${i}_${j}`
        }
        dataList.push(item)
      }
      this.tableData = dataList
    }
  },
  created() {
    this.loadDataAndColumns(20)
  }
}
</script>
```

### 10. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" permission-code="HomePage" title="有权限"></vxe-table-select>
    <vxe-table-select v-model="val2" :columns="columnList" :options="tableData" permission-code="AddUserBtn1" title="权限被禁用"></vxe-table-select>
    <vxe-table-select v-model="val3" :columns="columnList" :options="tableData" permission-code="UserDownloadPage" title="无权限显示"></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      val1: null,
      val2: 10002,
      val3: null,
      columnList,
      tableData
    }
  }
}
</script>
```

### 11. 空状态
**空状态**：通过 `empty-text` 设置空数据时显示的文字，或通过 #empty 插槽自定义空数据模板

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" placeholder="请选择" :columns="columnList" :options="[]" empty-text="暂无数据" style="margin-bottom: 8px"></vxe-table-select>
    <vxe-table-select v-model="val2" placeholder="请选择" :columns="columnList" :options="[]">
      <template #empty>
        <div>自定义空数据模板</div>
      </template>
    </vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' }
    ]
    return {
      val1: null,
      val2: null,
      columnList
    }
  }
}
</script>
```


### 12. 最大可选数量
**最大可选数量**：通过 `max` 限制最大可选数量，支持逐项勾选及全选，超出时提示并保留前 max 项

```vue
<template>
  <div>
    <vxe-table-select v-model="val1" :columns="columnList" :options="tableData" :option-props="{ value: 'value', label: 'label' }" :max="2" multiple></vxe-table-select>
  </div>
</template>

<script>
export default {
  data() {
    const columnList = [
      { type: 'checkbox', width: 70 },
      { field: 'label', title: 'Name' },
      { field: 'role', title: 'Role' },
      { field: 'sex', title: 'Sex' },
      { field: 'address', title: 'Address' }
    ]
    const tableData = [
      { value: 10001, label: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
      { value: 10002, label: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
      { value: 10003, label: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
      { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
    ]
    return {
      val1: [],
      columnList,
      tableData
    }
  }
}
</script>
```

## API

### vxe-table-select Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| multiple | boolean |  | false |  | 是否多选 |  |
| clearable | boolean |  | false |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string | 请选择 |  |  | 当值为空时，显示的占位符 |  |
| class-name | string \| (({}) => string) |  |  |  | 附加 className |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| prefix-icon | string |  |  |  | 前缀图标 |  |
| placement | string | bottom | top, bottom |  | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| filterable | boolean | false |  | 3.20.17 | 是否启用过滤功能 |  |
| filter-config | object |  |  | 3.20.17 | 搜索配置项 |  |
| filter-config.clearOnClose | boolean | false |  |  | 是否在关闭下拉面板时自动清空筛选条件 |  |
| filter-config.filterMethod | (params: { row, filterValue }) => boolean |  |  |  | 自定义查找方法，当触发过滤时会调用该函数，返回是否有效 |  |
| lazy-options | any[] |  |  | 3.9.32 | 当使用懒加载或其他方式渲染绑定的值为不存在的数据，无法正确回显时可以使用该参数，允许使用额外的选项列表用来回显数据 |  |
| options | any[] |  |  |  | 下拉选项列表 |  |
| option-props | any | { value, label, children } |  |  | 下拉选项属性参数配置 |  |
| columns | VxeTableSelectPropTypes.Columns |  |  |  | 列配置 |  |
| columns.type | string |  |  |  |  |  |
| columns.type.seq |  |  |  |  |  |  |
| columns.type.checkbox |  |  |  |  |  |  |
| columns.type.radio |  |  |  |  |  |  |
| columns.type.expand |  |  |  |  |  |  |
| columns.type.html |  |  |  |  |  |  |
| columns.field | string |  |  |  |  |  |
| columns.title | string |  |  |  |  |  |
| columns.permissionCode | string |  |  | 3.26.11 |  |  |
| columns.width | number \| string | 继承 table.column-config.width | auto, px, % |  |  |  |
| columns.minWidth | number \| string | 继承 table.column-config.minWidth | auto, px, % |  |  |  |
| columns.maxWidth | number \| string | 继承 table.column-config.maxWidth | px, % | 3.21.6 |  |  |
| columns.resizable | boolean | 继承 table.resizable |  |  |  |  |
| columns.visible | boolean | true |  |  |  |  |
| columns.fixed | string |  | left（冻结左侧）, right（冻结右侧） |  |  |  |
| columns.align | string | 继承 table.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| columns.headerAlign | string | 继承 align > 继承 table.header-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| columns.footerAlign | string | 继承 align > 继承 table.footer-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| columns.showOverflow | string \| boolean | 继承 table.show-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| columns.showHeaderOverflow | string \| boolean | 继承 table.show-header-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| columns.showFooterOverflow | boolean \| string | 继承 table.show-footer-overflow | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| columns.className | string \| (({row, rowIndex, $rowIndex, column, columnIndex, $columnIndex}) => any) |  |  |  |  |  |
| columns.headerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| columns.footerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| columns.padding | boolean | 继承 cell-config.padding |  | 3.12.10 |  |  |
| columns.padding.top | boolean |  |  | 3.23.2 |  |  |
| columns.padding.bottom | boolean |  |  | 3.23.2 |  |  |
| columns.padding.left | boolean |  |  | 3.23.2 |  |  |
| columns.padding.right | boolean |  |  | 3.23.2 |  |  |
| columns.dragSort | boolean | false |  | 3.12.0 |  |  |
| columns.verticalAlign | string | 继承 cell-config.verticalAlign | top, center | 3.12.10 |  |  |
| columns.formatter | (({ cellValue, row, column }) => string) \| any[] \| string |  |  |  |  |  |
| columns.headerFormatter | (({ cellValue, column, cellTitle }) => string) \| any[] \| string |  |  | 3.21.5 |  |  |
| columns.footerFormatter | (({ cellValue, row, column, itemValue, items }) => string) \| any[] \| string |  |  | 3.19.0 |  |  |
| columns.sortable | boolean | false |  |  |  |  |
| columns.sortBy | string \| (({ row, column }) => string \| number) |  |  |  |  |  |
| columns.sortType | string | auto | auto, number, string |  |  |  |
| columns.filters | any[] |  |  |  |  |  |
| columns.filters[].label | string |  |  |  | 显示的值 |  |
| columns.filters[].value | any |  |  |  | 实际的值 |  |
| columns.filters[].checked | boolean | false |  |  | 默认是否选中 |  |
| columns.filters[].resetValue | any |  |  |  | 重置时的默认值 |  |
| columns.filters[].data | any |  |  |  | 自定义渲染的数据值（当使用自定义模板时可能会用到） |  |
| columns.floatingFilters | boolean | false |  | 3.19.0 |  |  |
| columns.filterMultiple | boolean | true |  |  |  |  |
| columns.filterMethod | ({ value, option, cellValue, row, column }) => boolean |  |  |  |  |  |
| columns.filterResetMethod | ({ options, column }) => void |  |  |  |  |  |
| columns.filterRecoverMethod | ({ option, column }) => void |  |  |  |  |  |
| columns.filterRender | any |  |  |  |  |  |
| columns.filterRender.name | String |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect |  | 渲染器名称 |  |
| columns.filterRender.props | Object |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| columns.filterRender.events | Object | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| columns.filterRender.content | String |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| columns.headerExportMethod | ({ column, options }) => string |  |  |  | 自定义表头单元格数据导出方法，返回自定义的标题 |  |
| columns.exportMethod | ({ row, column, options }) => string |  |  |  | 自定义单元格数据导出方法，返回自定义的值 |  |
| columns.footerExportMethod | ({ items, _columnIndex, options }) => string |  |  |  | 自定义表尾单元格数据导出方法，返回自定义的值 |  |
| columns.titleHelp | any |  |  |  | 即将废弃，请使用 title.prefix | ❌ 已废弃 |
| columns.titleHelp.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| columns.titleHelp.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| columns.titleHelp.icon | string |  |  |  | 自定义图标 |  |
| columns.titlePrefix | any |  |  |  | 标题前缀图标配置项 |  |
| columns.titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| columns.titlePrefix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |  |
| columns.titlePrefix.icon | string |  |  |  | 自定义图标 |  |
| columns.titleSuffix | any |  |  |  | 标题后缀图标配置项 |  |
| columns.titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| columns.titleSuffix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |  |
| columns.titleSuffix.icon | string |  |  |  | 自定义图标 |  |
| columns.aggFunc | boolean \| string |  | sum,max,count,avg,min,max,first,last |  |  |  |
| columns.copyMethod | (params: { isCut, row, column, cellValue }) => string |  |  | ExtendCellArea@3.9.2 |  |  |
| columns.cutMethod | (params: { row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.9.2 |  |  |
| columns.pasteMethod | (params: { isCut, row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.9.2 |  |  |
| columns.cellType | string | auto | auto（默认自动转换），number（数值）, string（字符串） |  |  |  |
| columns.cellRender | any |  |  |  |  |  |
| columns.cellRender.name | string |  | VxeText, VxeLink, VxeButton, VxeButtonGroup, VxeSwitch, VxeTextEllipsis, VxeImage, VxeImageGroup, VxeRate, VxeUpload, FormatSelect, FormatTreeSelect, FormatNumberInput |  | 渲染器名称 |  |
| columns.cellRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| columns.cellRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |  |
| columns.cellRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |  |
| columns.cellRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |  |
| columns.cellRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |  |
| columns.cellRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| columns.cellRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| columns.cellRender.showNegativeStatus | boolean | false |  | 3.13.4 | 当值为负数时，自动显示为红色（仅用于特殊组件） |  |
| columns.rules | array |  |  | 3.19.2 |  |  |
| columns.rules[].field | string |  |  |  |  |  |
| columns.rules[].required | boolean | false |  |  | 是否必填 |  |
| columns.rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| columns.rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| columns.rules[].type | string | string | number, string, array |  | 数据校验的类型 |  |
| columns.rules[].pattern | RegExp \| string |  |  |  | 正则校验 |  |
| columns.rules[].validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| columns.rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| columns.rules[].trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） | ⚠️不建议使用 |
| columns.rules[].maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） | ⚠️不建议使用 |
| columns.editRender | any |  |  |  |  |  |
| columns.editRender.name | string |  | input, textarea, select, VxeInput, VxeSelect, VxeSwitch, VxeDatePicker, VxeDateRangePicker, VxeNumberInput, VxeTreeSelect, VxeTableSelect, VxeIconPicker, VxeColorPicker |  | 渲染器名称 |  |
| columns.editRender.enabled | boolean | true |  |  | 是否启用 |  |
| columns.editRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| columns.editRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |  |
| columns.editRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |  |
| columns.editRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |  |
| columns.editRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |  |
| columns.editRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| columns.editRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| columns.editRender.autofocus | String |  |  |  | 请使用 autoFocus | ⚠️不建议使用 |
| columns.editRender.autoFocus | boolean \| string |  |  | 3.10.12 | 如果是自定义渲染可以指定聚焦的选择器，例如 .my-input |  |
| columns.editRender.autoselect | boolean | false |  |  | 请使用 autoSelect | ⚠️不建议使用 |
| columns.editRender.autoSelect | boolean | false |  |  | 是否在激活编辑之后自动选中输入框内容 |  |
| columns.editRender.defaultValue | any \| ({ column }) => any | null |  |  | 默认值（插入数据时列的默认值） |  |
| columns.editRender.immediate | boolean | false |  |  | 输入值实时同步更新（默认情况下单元格编辑的值只会在被触发时同步，如果需要实时同步可以设置为 true） |  |
| columns.editRender.placeholder | string |  |  |  | 单元格占位符，但单元格为空值时显示的占位符 |  |
| columns.editRender.showNegativeStatus | boolean | false |  | 3.13.4 | 当值为负数时，自动显示为红色（仅用于特殊组件） |  |
| columns.contentRender | any |  |  |  |  |  |
| columns.contentRender.name | string |  |  |  | 渲染器名称 |  |
| columns.contentRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| columns.contentRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| columns.treeNode | boolean | false |  |  |  |  |
| columns.params | any |  |  |  |  |  |
| columns.colId | string \| number |  |  |  | 自定义列的唯一主键（注：列主键必须确保唯一，操作不正确将导致出现问题） |  |
| columns.children | Array<ColumnConfig> |  |  |  | 表头分组 |  |
| columns.slots |  |  |  |  | 插槽 |  |
| columns.slots.default | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 自定义显示内容模板 |  |
| columns.slots.header | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, firstFilterOption, fixed} |  | *,3.12.1 | 自定义表头内容的模板 |  |
| columns.slots.footer | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, items, fixed} |  |  | 自定义表尾内容的模板（只有传 footerData 才有对应参数 row, rowIndex, $rowIndex） |  |
| columns.slots.title | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, fixed} |  |  | 只对 type=checkbox,radio 有效，自定义标题模板 |  |
| columns.slots.checkbox | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, indeterminate, fixed} |  |  | 只对 type=checkbox 有效，自定义复选框模板 |  |
| columns.slots.radio | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, fixed} |  |  | 只对 type=radio 有效，自定义单选框模板 |  |
| columns.slots.content | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, fixed} |  |  | 只对 type=expand 有效，自定义展开后的内容模板 |  |
| columns.slots.groupContent | string \| ((params) => JSX) | { groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 3.17.12 |  |  |
| columns.slots.groupValues | string \| ((params) => JSX) | { aggValue, groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 3.19.33 |  |  |
| columns.slots.filter | string \| ((params) => JSX) | {option, column, columnIndex, $columnIndex, fixed} |  |  | 只对 filter-render 启用时有效，自定义筛选模板 |  |
| columns.slots.edit | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 只对 edit-render 启用时有效，自定义可编辑组件模板 |  |
| columns.slots.valid | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, rule, content} |  |  | 只对 edit-rules 与 edit-render 启用时有效，自定义校验提示模板 |  |
| z-index | number |  |  | 3.11.0 | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| popup-config | any |  |  |  | 下拉面板配置项 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 3.13.18 | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.width | number, string |  |  |  | 宽度 |  |
| popup-config.height | number, string |  |  |  | 高度 |  |
| popup-config.zIndex | number, string |  |  | 3.11.45 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  | 3.12.0 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 附加 className |  |
| grid-config | any |  |  |  | 表格配置项 |  |
| grid-config.id | string |  |  |  |  |  |
| grid-config.columns | array |  |  |  |  |  |
| grid-config.columns[].type | string |  |  |  |  |  |
| grid-config.columns[].type.seq |  |  |  |  |  |  |
| grid-config.columns[].type.checkbox |  |  |  |  |  |  |
| grid-config.columns[].type.radio |  |  |  |  |  |  |
| grid-config.columns[].type.expand |  |  |  |  |  |  |
| grid-config.columns[].type.html |  |  |  |  |  |  |
| grid-config.columns[].field | string |  |  |  |  |  |
| grid-config.columns[].title | string |  |  |  |  |  |
| grid-config.columns[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-config.columns[].width | number \| string | 继承 table.column-config.width | auto, px, % |  |  |  |
| grid-config.columns[].minWidth | number \| string | 继承 table.column-config.minWidth | auto, px, % |  |  |  |
| grid-config.columns[].maxWidth | number \| string | 继承 table.column-config.maxWidth | px, % | 3.21.6 |  |  |
| grid-config.columns[].resizable | boolean | 继承 table.resizable |  |  |  |  |
| grid-config.columns[].visible | boolean | true |  |  |  |  |
| grid-config.columns[].fixed | string |  | left（冻结左侧）, right（冻结右侧） |  |  |  |
| grid-config.columns[].align | string | 继承 table.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-config.columns[].headerAlign | string | 继承 align > 继承 table.header-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-config.columns[].footerAlign | string | 继承 align > 继承 table.footer-align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-config.columns[].showOverflow | string \| boolean | 继承 table.show-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.columns[].showHeaderOverflow | string \| boolean | 继承 table.show-header-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.columns[].showFooterOverflow | boolean \| string | 继承 table.show-footer-overflow | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.columns[].className | string \| (({row, rowIndex, $rowIndex, column, columnIndex, $columnIndex}) => any) |  |  |  |  |  |
| grid-config.columns[].headerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-config.columns[].footerClassName | string \| (({ $rowIndex, column, columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-config.columns[].padding | boolean | 继承 cell-config.padding |  | 3.12.10 |  |  |
| grid-config.columns[].padding.top | boolean |  |  | 3.23.2 |  |  |
| grid-config.columns[].padding.bottom | boolean |  |  | 3.23.2 |  |  |
| grid-config.columns[].padding.left | boolean |  |  | 3.23.2 |  |  |
| grid-config.columns[].padding.right | boolean |  |  | 3.23.2 |  |  |
| grid-config.columns[].dragSort | boolean | false |  | 3.12.0 |  |  |
| grid-config.columns[].verticalAlign | string | 继承 cell-config.verticalAlign | top, center | 3.12.10 |  |  |
| grid-config.columns[].formatter | (({ cellValue, row, column }) => string) \| any[] \| string |  |  |  |  |  |
| grid-config.columns[].headerFormatter | (({ cellValue, column, cellTitle }) => string) \| any[] \| string |  |  | 3.21.5 |  |  |
| grid-config.columns[].footerFormatter | (({ cellValue, row, column, itemValue, items }) => string) \| any[] \| string |  |  | 3.19.0 |  |  |
| grid-config.columns[].sortable | boolean | false |  |  |  |  |
| grid-config.columns[].sortBy | string \| (({ row, column }) => string \| number) |  |  |  |  |  |
| grid-config.columns[].sortType | string | auto | auto, number, string |  |  |  |
| grid-config.columns[].filters | any[] |  |  |  |  |  |
| grid-config.columns[].filters[].label | string |  |  |  | 显示的值 |  |
| grid-config.columns[].filters[].value | any |  |  |  | 实际的值 |  |
| grid-config.columns[].filters[].checked | boolean | false |  |  | 默认是否选中 |  |
| grid-config.columns[].filters[].resetValue | any |  |  |  | 重置时的默认值 |  |
| grid-config.columns[].filters[].data | any |  |  |  | 自定义渲染的数据值（当使用自定义模板时可能会用到） |  |
| grid-config.columns[].floatingFilters | boolean | false |  | 3.19.0 |  |  |
| grid-config.columns[].filterMultiple | boolean | true |  |  |  |  |
| grid-config.columns[].filterMethod | ({ value, option, cellValue, row, column }) => boolean |  |  |  |  |  |
| grid-config.columns[].filterResetMethod | ({ options, column }) => void |  |  |  |  |  |
| grid-config.columns[].filterRecoverMethod | ({ option, column }) => void |  |  |  |  |  |
| grid-config.columns[].filterRender | any |  |  |  |  |  |
| grid-config.columns[].filterRender.name | String |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect |  | 渲染器名称 |  |
| grid-config.columns[].filterRender.props | Object |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| grid-config.columns[].filterRender.events | Object | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| grid-config.columns[].filterRender.content | String |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| grid-config.columns[].headerExportMethod | ({ column, options }) => string |  |  |  | 自定义表头单元格数据导出方法，返回自定义的标题 |  |
| grid-config.columns[].exportMethod | ({ row, column, options }) => string |  |  |  | 自定义单元格数据导出方法，返回自定义的值 |  |
| grid-config.columns[].footerExportMethod | ({ items, _columnIndex, options }) => string |  |  |  | 自定义表尾单元格数据导出方法，返回自定义的值 |  |
| grid-config.columns[].titleHelp | any |  |  |  | 即将废弃，请使用 title.prefix | ❌ 已废弃 |
| grid-config.columns[].titleHelp.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| grid-config.columns[].titleHelp.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| grid-config.columns[].titleHelp.icon | string |  |  |  | 自定义图标 |  |
| grid-config.columns[].titlePrefix | any |  |  |  | 标题前缀图标配置项 |  |
| grid-config.columns[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| grid-config.columns[].titlePrefix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |  |
| grid-config.columns[].titlePrefix.icon | string |  |  |  | 自定义图标 |  |
| grid-config.columns[].titleSuffix | any |  |  |  | 标题后缀图标配置项 |  |
| grid-config.columns[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| grid-config.columns[].titleSuffix.useHTML | string |  |  |  | 是否显示为HTML标签（动态渲染任意 HTML 是非常危险的，很容易导致 XSS 攻击，请确保内容是可信的） |  |
| grid-config.columns[].titleSuffix.icon | string |  |  |  | 自定义图标 |  |
| grid-config.columns[].aggFunc | boolean \| string |  | sum,max,count,avg,min,max,first,last |  |  |  |
| grid-config.columns[].copyMethod | (params: { isCut, row, column, cellValue }) => string |  |  | ExtendCellArea@3.9.2 |  |  |
| grid-config.columns[].cutMethod | (params: { row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.9.2 |  |  |
| grid-config.columns[].pasteMethod | (params: { isCut, row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.9.2 |  |  |
| grid-config.columns[].cellType | string | auto | auto（默认自动转换），number（数值）, string（字符串） |  |  |  |
| grid-config.columns[].cellRender | any |  |  |  |  |  |
| grid-config.columns[].cellRender.name | string |  | VxeText, VxeLink, VxeButton, VxeButtonGroup, VxeSwitch, VxeTextEllipsis, VxeImage, VxeImageGroup, VxeRate, VxeUpload, FormatSelect, FormatTreeSelect, FormatNumberInput |  | 渲染器名称 |  |
| grid-config.columns[].cellRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| grid-config.columns[].cellRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |  |
| grid-config.columns[].cellRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |  |
| grid-config.columns[].cellRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |  |
| grid-config.columns[].cellRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |  |
| grid-config.columns[].cellRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| grid-config.columns[].cellRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| grid-config.columns[].cellRender.showNegativeStatus | boolean | false |  | 3.13.4 | 当值为负数时，自动显示为红色（仅用于特殊组件） |  |
| grid-config.columns[].rules | array |  |  | 3.19.2 |  |  |
| grid-config.columns[].rules[].field | string |  |  |  |  |  |
| grid-config.columns[].rules[].required | boolean | false |  |  | 是否必填 |  |
| grid-config.columns[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| grid-config.columns[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| grid-config.columns[].rules[].type | string | string | number, string, array |  | 数据校验的类型 |  |
| grid-config.columns[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |  |
| grid-config.columns[].rules[].validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| grid-config.columns[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| grid-config.columns[].rules[].trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） | ⚠️不建议使用 |
| grid-config.columns[].rules[].maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） | ⚠️不建议使用 |
| grid-config.columns[].editRender | any |  |  |  |  |  |
| grid-config.columns[].editRender.name | string |  | input, textarea, select, VxeInput, VxeSelect, VxeSwitch, VxeDatePicker, VxeDateRangePicker, VxeNumberInput, VxeTreeSelect, VxeTableSelect, VxeIconPicker, VxeColorPicker |  | 渲染器名称 |  |
| grid-config.columns[].editRender.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.columns[].editRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| grid-config.columns[].editRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |  |
| grid-config.columns[].editRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |  |
| grid-config.columns[].editRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |  |
| grid-config.columns[].editRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |  |
| grid-config.columns[].editRender.events | any | {row,rowIndex,$rowIndex,column,columnIndex,$columnIndex}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| grid-config.columns[].editRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| grid-config.columns[].editRender.autofocus | String |  |  |  | 请使用 autoFocus | ⚠️不建议使用 |
| grid-config.columns[].editRender.autoFocus | boolean \| string |  |  | 3.10.12 | 如果是自定义渲染可以指定聚焦的选择器，例如 .my-input |  |
| grid-config.columns[].editRender.autoselect | boolean | false |  |  | 请使用 autoSelect | ⚠️不建议使用 |
| grid-config.columns[].editRender.autoSelect | boolean | false |  |  | 是否在激活编辑之后自动选中输入框内容 |  |
| grid-config.columns[].editRender.defaultValue | any \| ({ column }) => any | null |  |  | 默认值（插入数据时列的默认值） |  |
| grid-config.columns[].editRender.immediate | boolean | false |  |  | 输入值实时同步更新（默认情况下单元格编辑的值只会在被触发时同步，如果需要实时同步可以设置为 true） |  |
| grid-config.columns[].editRender.placeholder | string |  |  |  | 单元格占位符，但单元格为空值时显示的占位符 |  |
| grid-config.columns[].editRender.showNegativeStatus | boolean | false |  | 3.13.4 | 当值为负数时，自动显示为红色（仅用于特殊组件） |  |
| grid-config.columns[].contentRender | any |  |  |  |  |  |
| grid-config.columns[].contentRender.name | string |  |  |  | 渲染器名称 |  |
| grid-config.columns[].contentRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| grid-config.columns[].contentRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| grid-config.columns[].treeNode | boolean | false |  |  |  |  |
| grid-config.columns[].params | any |  |  |  |  |  |
| grid-config.columns[].colId | string \| number |  |  |  | 自定义列的唯一主键（注：列主键必须确保唯一，操作不正确将导致出现问题） |  |
| grid-config.columns[].children | Array<ColumnConfig> |  |  |  | 表头分组 |  |
| grid-config.columns[].slots |  |  |  |  |  |  |
| grid-config.columns[].slots.default | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 自定义显示内容模板 |  |
| grid-config.columns[].slots.header | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, firstFilterOption, fixed} |  | *,3.12.1 | 自定义表头内容的模板 |  |
| grid-config.columns[].slots.footer | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, items, fixed} |  |  | 自定义表尾内容的模板（只有传 footerData 才有对应参数 row, rowIndex, $rowIndex） |  |
| grid-config.columns[].slots.title | string \| ((params) => JSX) | {column, columnIndex, $columnIndex, _columnIndex, $rowIndex, fixed} |  |  | 只对 type=checkbox,radio 有效，自定义标题模板 |  |
| grid-config.columns[].slots.checkbox | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, indeterminate, fixed} |  |  | 只对 type=checkbox 有效，自定义复选框模板 |  |
| grid-config.columns[].slots.radio | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, checked, disabled, fixed} |  |  | 只对 type=radio 有效，自定义单选框模板 |  |
| grid-config.columns[].slots.content | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, fixed} |  |  | 只对 type=expand 有效，自定义展开后的内容模板 |  |
| grid-config.columns[].slots.groupContent | string \| ((params) => JSX) | { groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 3.17.12 |  |  |
| grid-config.columns[].slots.groupValues | string \| ((params) => JSX) | { aggValue, groupField, groupContent, childList, childCount, row, rowIndex, $rowIndex, column, fixed } |  | 3.19.33 |  |  |
| grid-config.columns[].slots.filter | string \| ((params) => JSX) | {option, column, columnIndex, $columnIndex, fixed} |  |  | 只对 filter-render 启用时有效，自定义筛选模板 |  |
| grid-config.columns[].slots.edit | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, fixed} |  |  | 只对 edit-render 启用时有效，自定义可编辑组件模板 |  |
| grid-config.columns[].slots.valid | string \| ((params) => JSX) | {row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, _columnIndex, rule, content} |  |  | 只对 edit-rules 与 edit-render 启用时有效，自定义校验提示模板 |  |
| grid-config.minHeight | number \| string | 默认 144，继承 setConfig.table.minHeight | %, px |  | 表格最小高度 |  |
| grid-config.maxHeight | number \| string |  | %, px |  |  |  |
| grid-config.autoResize | boolean | 默认 true，继承 setConfig.table.autoResize |  |  |  |  |
| grid-config.syncResize | boolean \| string \| number |  |  |  |  |  |
| grid-config.resizable | boolean | 默认 false，继承 setConfig.table.resizable |  |  | 已废弃，被 column-config.resizable 替换 | ❌ 已废弃 |
| grid-config.stripe | boolean | 默认 false，继承 setConfig.table.stripe |  |  |  |  |
| grid-config.border | boolean \| string | 默认 false，继承 setConfig.table.border | default（默认）, full（完整边框）, outer（外边框）, inner（内边框）, none（无边框） |  |  |  |
| grid-config.padding | boolean | 默认 true，继承 setConfig.table.padding |  | 3.9.0 |  | ❌ 已废弃 |
| grid-config.round | boolean | 默认 false，继承 setConfig.table.round |  |  |  |  |
| grid-config.loading | boolean | true |  |  |  |  |
| grid-config.align | string | left | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-config.headerAlign | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-config.footerAlign | string | 继承 align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-config.showHeader | boolean | false |  |  |  |  |
| grid-config.highlightCurrentRow | boolean | false |  |  | 已废弃，被 row-config.isCurrent 替换 | ❌ 已废弃 |
| grid-config.highlightHoverRow | boolean | false |  |  | 已废弃，被 row-config.isHover 替换 | ❌ 已废弃 |
| grid-config.highlightCurrentColumn | boolean | false |  |  | 已废弃，被 column-config.isCurrent 替换 | ❌ 已废弃 |
| grid-config.highlightHoverColumn | boolean | false |  |  | 已废弃，被 column-config.isHover 替换 | ❌ 已废弃 |
| grid-config.rowClassName | string \| (({ row, rowIndex, $rowIndex }) => any) |  |  |  |  |  |
| grid-config.cellClassName | string \| (({ row, rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-config.headerRowClassName | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |  |
| grid-config.headerCellClassName | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-config.footerRowClassName | string \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  |  |
| grid-config.footerCellClassName | string \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  |  |
| grid-config.cellStyle | any \| (({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-config.headerCellStyle | any \| (({ $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-config.footerCellStyle | any \| (({ $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-config.rowStyle | any \| (({ row, rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-config.headerRowStyle | any \| (({ rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-config.footerRowStyle | any \| (({ rowIndex, _rowIndex, $rowIndex }) => any) |  |  |  |  | ⚠️不建议使用 |
| grid-config.showFooter | boolean | false |  |  |  |  |
| grid-config.footerData | any[] |  |  |  |  |  |
| grid-config.footerMethod | ({ columns, data }) => any[][] |  |  |  |  | ⚠️不建议使用 |
| grid-config.showCustomHeader | boolean | false |  | 3.18.2 |  |  |
| grid-config.mergeCells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |  |
| grid-config.mergeHeaderCells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 3.18.2 |  |  |
| grid-config.mergeFooterCells | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  | 3.18.2 |  |  |
| grid-config.mergeFooterItems | Array<{ row: number, col: number, rowspan: number, colspan: number }> |  |  |  |  |  |
| grid-config.spanMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  | ⚠️不建议使用 |
| grid-config.footerSpanMethod | ({ $rowIndex, column, columnIndex, $columnIndex, _columnIndex, data }) => { rowspan: number, colspan: number} | { rowspan: 1, colspan: 1} |  |  |  | ⚠️不建议使用 |
| grid-config.showOverflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.showHeaderOverflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.showFooterOverflow | boolean \| string |  | ellipsis（只显示省略号）,title（并且显示为原生 title）,tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.columnKey | boolean | false |  |  | 已废弃，被 column-config.useKey 替换 | ❌ 已废弃 |
| grid-config.rowKey | boolean | false |  |  | 已废弃，被 row-config.useKey 替换 | ❌ 已废弃 |
| grid-config.rowId | string | 默认 _X_ROW_KEY，继承 setConfig.table.rowId |  |  | 已废弃，被 row-config.keyField 替换 | ❌ 已废弃 |
| grid-config.keepSource | boolean | 默认 false，继承 setConfig.table.keepSource |  |  |  |  |
| grid-config.columnConfig | any | 继承 setConfig.table.columnConfig |  |  | 列配置信息 |  |
| grid-config.columnConfig.useKey | boolean | false |  |  | 是否需要为每一列的虚拟节点设置 key 属性 |  |
| grid-config.columnConfig.isCurrent | boolean | false |  |  | 当鼠标点击列头时，是否要高亮当前列 |  |
| grid-config.columnConfig.currentMethod | ({ column }) => boolean |  |  |  | 已废弃，请使用 current-column-config.beforeSelectMethod | ❌ 已废弃 |
| grid-config.columnConfig.isHover | boolean | false |  |  | 当鼠标移到列头时，是否要高亮当前头 |  |
| grid-config.columnConfig.resizable | boolean |  | false |  | 每一列是否启用列宽调整 |  |
| grid-config.columnConfig.width | number, string |  | auto, px, % |  | 每一列的宽度 |  |
| grid-config.columnConfig.minWidth | number, string |  | auto, px, % |  | 每一列的最小宽度 |  |
| grid-config.columnConfig.autoOptions | object |  |  | 3.16.0 | 用于 column.width=auto \| column.min-width=auto 自适应单元格宽度参数 |  |
| grid-config.columnConfig.autoOptions.isCalcHeader | boolean | true |  |  |  |  |
| grid-config.columnConfig.autoOptions.isCalcBody | boolean | true |  |  |  |  |
| grid-config.columnConfig.autoOptions.isCalcFooter | boolean | true |  |  |  |  |
| grid-config.columnConfig.maxFixedSize | number | 4 |  |  | 冻结列允许设置的最大数量（如果是分组，则一个分组算一个） |  |
| grid-config.columnConfig.maxWidth | number, string |  | px, % | 3.21.6 | 每一列的最大宽度 |  |
| grid-config.columnConfig.drag | boolean | false |  | 3.11.0 |  |  |
| grid-config.columnConfig.headerExportMethod | ({ column, options }) => string |  |  |  | 每一列的自定义表头单元格数据导出方法，返回自定义的标题 |  |
| grid-config.columnConfig.exportMethod | ({ row, column }) => string |  |  |  | 每一列的自定义单元格数据导出方法，返回自定义的值 |  |
| grid-config.columnConfig.footerExportMethod | ({ items, _columnIndex }) => string |  |  |  | 每一列的自定义表尾单元格数据导出方法，返回自定义的值 |  |
| grid-config.currentColumnConfig | any | 继承 setConfig.table.currentColumnConfig |  | 3.14.0 | 当前列配置信息 |  |
| grid-config.currentColumnConfig.trigger | string | default | default,header,cell,manual |  | 触发方式 |  |
| grid-config.currentColumnConfig.strict | boolean | true |  | 3.20.0 |  |  |
| grid-config.currentColumnConfig.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮列 |  |
| grid-config.currentColumnConfig.beforeSelectMethod | ({ selected, column }) => boolean |  |  | 3.15.0 |  |  |
| grid-config.cellConfig | any | 继承 setConfig.table.cellConfig |  | 3.10.0 |  |  |
| grid-config.cellConfig.padding | boolean | true |  | 3.12.10 |  |  |
| grid-config.cellConfig.padding.top | boolean |  |  | 3.23.2 |  |  |
| grid-config.cellConfig.padding.bottom | boolean |  |  | 3.23.2 |  |  |
| grid-config.cellConfig.padding.left | boolean |  |  | 3.23.2 |  |  |
| grid-config.cellConfig.padding.right | boolean |  |  | 3.23.2 |  |  |
| grid-config.cellConfig.height | number |  |  | 3.12.10 |  |  |
| grid-config.cellConfig.minHeight | number |  |  | 3.23.0 |  |  |
| grid-config.cellConfig.maxHeight | number |  |  | 3.23.0 |  |  |
| grid-config.cellConfig.verticalAlign | string | center | top, center |  |  |  |
| grid-config.headerCellConfig | any | 继承 setConfig.table.headerCellConfig |  | 3.12.10 |  |  |
| grid-config.headerCellConfig.padding | boolean | true |  |  |  |  |
| grid-config.headerCellConfig.padding.top | boolean |  |  | 3.23.2 |  |  |
| grid-config.headerCellConfig.padding.bottom | boolean |  |  | 3.23.2 |  |  |
| grid-config.headerCellConfig.padding.left | boolean |  |  | 3.23.2 |  |  |
| grid-config.headerCellConfig.padding.right | boolean |  |  | 3.23.2 |  |  |
| grid-config.headerCellConfig.height | number |  |  |  |  |  |
| grid-config.footerCellConfig | any | 继承 setConfig.table.footerCellConfig |  | 3.12.10 |  |  |
| grid-config.footerCellConfig.padding | boolean | true |  |  |  |  |
| grid-config.footerCellConfig.padding.top | boolean |  |  | 3.23.2 |  |  |
| grid-config.footerCellConfig.padding.bottom | boolean |  |  | 3.23.2 |  |  |
| grid-config.footerCellConfig.padding.left | boolean |  |  | 3.23.2 |  |  |
| grid-config.footerCellConfig.padding.right | boolean |  |  | 3.23.2 |  |  |
| grid-config.footerCellConfig.height | number |  |  |  |  |  |
| grid-config.rowConfig | any | 继承 setConfig.table.rowConfig |  |  | 行配置信息 |  |
| grid-config.rowConfig.useKey | boolean | false |  |  | 是否需要为每一行的虚拟节点设置 key 属性 |  |
| grid-config.rowConfig.keyField | string | _X_ROW_KEY |  |  | 自定义行数据唯一主键的字段名（默认自动生成） |  |
| grid-config.rowConfig.createKeyMethod | ({ row, keyField }) => string |  |  | 3.20.0 |  |  |
| grid-config.rowConfig.isCurrent | boolean | false |  |  | 当鼠标点击行时，是否要高亮当前行 |  |
| grid-config.rowConfig.currentMethod | ({ row }) => boolean |  |  |  | 已废弃，请使用 current-row-config.beforeSelectMethod | ❌ 已废弃 |
| grid-config.rowConfig.isHover | boolean | false |  |  | 当鼠标移到行时，是否要高亮当前行 |  |
| grid-config.rowConfig.height | number |  |  |  | 只对 show-overflow 有效，每一行的高度 | ❌ 已废弃 |
| grid-config.rowConfig.drag | boolean | false |  | 3.10.2 |  |  |
| grid-config.rowConfig.resizable | boolean | false |  | 3.12.10 |  |  |
| grid-config.currentRowConfig | any | 继承 setConfig.table.currentRowConfig |  | 3.15.0 | 当前行配置信息 |  |
| grid-config.currentRowConfig.trigger | string | default | default,row,manual |  | 触发方式 |  |
| grid-config.currentRowConfig.strict | boolean | true |  | 3.20.0 |  |  |
| grid-config.currentRowConfig.isFollowSelected | boolean | false |  |  | 只对 mouse-config.selected 启用有效，是否跟随单元格选中而移动高亮行 |  |
| grid-config.currentRowConfig.beforeSelectMethod | ({ selected, row }) => boolean |  |  | 3.15.0 |  |  |
| grid-config.aggregateConfig | any | 继承 setConfig.table.aggregateConfig |  | 3.15.35 | 数据聚合配置项 |  |
| grid-config.aggregateConfig.groupFields | string[] |  |  |  |  |  |
| grid-config.aggregateConfig.placement | string | left | left,right,top,bottom | 3.21.1 |  |  |
| grid-config.aggregateConfig.padding | boolean | true |  |  |  |  |
| grid-config.aggregateConfig.accordion | boolean | false |  |  |  |  |
| grid-config.aggregateConfig.rowField | string | id |  |  |  |  |
| grid-config.aggregateConfig.mode | string | default | default,column,combined | 3.15.33 |  |  |
| grid-config.aggregateConfig.trigger | string | default | default,cell,row,manual |  |  |  |
| grid-config.aggregateConfig.indent | number |  |  |  |  |  |
| grid-config.aggregateConfig.expandAll | boolean | false |  | 3.17.0 |  |  |
| grid-config.aggregateConfig.expandGroupFields | string[] |  |  | 3.17.0 |  |  |
| grid-config.aggregateConfig.showIcon | boolean | true |  |  |  |  |
| grid-config.aggregateConfig.showAggFuncTitle | boolean | true |  | 3.15.48 |  |  |
| grid-config.aggregateConfig.initialAggFuncMethod | ({ column }) => string |  |  | 3.15.48 |  |  |
| grid-config.aggregateConfig.maxGroupSize | number | 4 |  | 3.15.48 |  |  |
| grid-config.aggregateConfig.includeGroupFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-config.aggregateConfig.excludeGroupFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-config.aggregateConfig.includeValuesFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-config.aggregateConfig.excludeValuesFields | string[] |  |  | ExtendPivotTable@3.0.0 |  |  |
| grid-config.aggregateConfig.showTotal | boolean | false |  |  |  |  |
| grid-config.aggregateConfig.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => number |  |  |  |  |  |
| grid-config.aggregateConfig.calcValuesMethod | ({ groupField, groupColumn, groupValue, aggValue, childCount, children }) => number |  |  | 3.15.35 |  |  |
| grid-config.aggregateConfig.formatValuesMethod | ({ aggValue, groupField, groupColumn, groupValue, aggValue, childCount, children }) => number \| string |  |  | 3.19.22 |  |  |
| grid-config.aggregateConfig.contentMethod | ({ groupField, groupColumn, groupValue, children }) => number \| string |  |  |  |  |  |
| grid-config.rowGroupConfig | any | 继承 setConfig.table.rowGroupConfig |  | 3.15.6 |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.groupFields | string[] |  |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.padding | boolean | true |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.accordion | boolean | false |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.rowField | string | id |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.mode | string | default | default,column | 3.15.33 |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.trigger | string | default | default,cell,row,manual |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.indent | number |  |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.showIcon | boolean | true |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.showTotal | boolean | false |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.totalMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  |  |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.countFields | string[] |  |  | 3.15.33 |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.countMethod | ({ groupField, groupColumn, groupValue, childCount, children }) => string |  |  | 3.15.33 |  | ❌ 已废弃 |
| grid-config.rowGroupConfig.contentMethod | ({ groupField, groupColumn, groupValue, children }) => string |  |  |  |  | ❌ 已废弃 |
| grid-config.resizeConfig | Object | 继承 setConfig.table.resizeConfig |  |  | 响应式布局配置项 | ⚠️不建议使用 |
| grid-config.resizeConfig.refreshDelay | number | 250 |  |  | 只对 auto-resize 有效，刷新延时，当父容器发生变化时，至少多少毫秒刷新布局 | ⚠️不建议使用 |
| grid-config.resizableConfig | Object | 继承 setConfig.table.resizableConfig |  |  |  |  |
| grid-config.resizableConfig.dragMode | string | auto | auto,fixed | 3.11.16 | 拖拽模式，如果是列宽拖拽，则支持自适应和固定模式 |  |
| grid-config.resizableConfig.isAllRowDrag | boolean | false |  | 3.12.10 | 所有单元格默认允许拖拽调整行高 |  |
| grid-config.resizableConfig.isAllColumnDrag | boolean | false |  | 3.12.10 | 所有单元格默认允许拖拽调整列宽 |  |
| grid-config.resizableConfig.showDragTip | boolean | false |  | 3.11.16 | 显示列宽拖拽提示，拖拽过程中实时显示列宽 |  |
| grid-config.resizableConfig.isDblclickAutoWidth | boolean | false |  | 3.12.1 | 双击自适应列宽，启用后双向拖拽线，自动根据整列的内容自适应调整列宽 |  |
| grid-config.resizableConfig.isDblclickAutoHeight | boolean | false |  | 3.12.10 | 双击自适应行高，启用后双击拖拽线，自动根据整列的内容自适应调整行高 |  |
| grid-config.resizableConfig.isSyncAutoWidth | boolean | true |  | ExtendCellArea@3.2.3 | 当拖拽调整列宽时，是否自动同步更新所选区域的所有列宽 |  |
| grid-config.resizableConfig.isSyncAutoHeight | boolean | true |  | ExtendCellArea@3.2.3 | 当拖拽调整行高时，是否自动同步更新所选区域的所有行高 |  |
| grid-config.resizableConfig.minWidth | number \| string \| (({ $table, column, columnIndex, columnIndex, $columnIndex, cell }) => number \| string) | auto，继承 column.min-width |  |  | 列宽拖动的最小宽度 |  |
| grid-config.resizableConfig.maxWidth | number \| string \| (({ $table, column, columnIndex, columnIndex, $columnIndex, cell }) => number \| string) | auto |  | 3.21.6 | 列宽拖动的最大宽度 |  |
| grid-config.resizableConfig.minHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 3.19.0 |  |  |
| grid-config.resizableConfig.maxHeight | number \| string \| (({ $table, row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, _columnIndex, $columnIndex, cell }) => number \| string) |  |  | 3.19.0 |  |  |
| grid-config.seqConfig | any | 继承 setConfig.table.seqConfig |  |  |  |  |
| grid-config.seqConfig.startIndex | number | 0 |  |  | 已废弃，请使用 seqMethod | ❌ 已废弃 |
| grid-config.seqConfig.seqMethod | ({ row, rowIndex, _rowIndex, $rowIndex, column, columnIndex, columnIndex, $columnIndex, $table }) => string\| number |  |  |  | 自定义序号的方法，返回处理后的值 |  |
| grid-config.sortConfig | any | 继承 setConfig.table.sortConfig |  |  |  |  |
| grid-config.sortConfig.ascTitle | string |  |  | 3.13.25 | 个性化列头升级按钮的 title 提示语 |  |
| grid-config.sortConfig.descTitle | string |  |  | 3.13.25 | 个性化列头倒序按钮的 title 提示语 |  |
| grid-config.sortConfig.defaultSort | any \| any[] |  |  |  | 默认排序（只会在初始化时被触发一次） |  |
| grid-config.sortConfig.defaultSort.field | string |  |  |  | 列字段名 |  |
| grid-config.sortConfig.defaultSort.order | string |  | asc（升序）,desc（降序）, null |  | 排序方式 |  |
| grid-config.sortConfig.orders | string[] | ['asc', 'desc', 'null'] | asc, desc, null |  | 自定义轮转顺序 |  |
| grid-config.sortConfig.sortMethod | ({ data, sortList, $table }) => any[] |  |  |  | 全局排序方法，当触发排序时会调用该函数，返回排序后的列表 |  |
| grid-config.sortConfig.multiple | boolean | false |  |  | 是否启用多列组合筛选 |  |
| grid-config.sortConfig.chronological | boolean | false |  |  | 只对 multiple 有效，是否按照先后触发顺序进行排序 |  |
| grid-config.sortConfig.remote | boolean | false |  |  | 所有列是否使用服务端排序，如果设置为 true 则不会对数据进行处理 |  |
| grid-config.sortConfig.trigger | string | default | default（点击按钮触发）, cell（点击表头触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-config.sortConfig.isDeep | boolean | true |  | 3.20.9 |  |  |
| grid-config.sortConfig.showIcon | boolean | true |  |  | 是否显示列头排序图标 |  |
| grid-config.sortConfig.iconVisibleMethod | ({ column }) => boolean |  |  | 3.12.1 | 排序按钮图标的显示方法，该方法的返回值用于决定该列是否显示排序按钮图标 |  |
| grid-config.sortConfig.iconLayout | string | vertical | vertical,horizontal |  | 图标布局方式，支持纵向和横向 |  |
| grid-config.sortConfig.iconAsc | string |  |  |  | 自定义升序的图标 |  |
| grid-config.sortConfig.iconDesc | string |  |  |  | 自定义降序的图标 |  |
| grid-config.dragConfig | any | 继承 setConfig.table.dragConfig |  | 3.10.2 | 拖拽配置信息 | ❌ 已废弃 |
| grid-config.dragConfig.showRowIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 | ❌ 已废弃 |
| grid-config.dragConfig.rowDisabledMethod | ({ row }) => boolean |  |  | 3.10.3 | 是否禁用拖拽按钮 | ❌ 已废弃 |
| grid-config.dragConfig.rowVisibleMethod | ({ row }) => boolean |  |  | 3.10.3 | 是否显示拖拽按钮 | ❌ 已废弃 |
| grid-config.dragConfig.dragStartMethod | ({ row, column }) => boolean |  |  | 3.10.3 |  | ❌ 已废弃 |
| grid-config.dragConfig.dragEndMethod | ({ newRow, oldRow }) => boolean |  |  | 3.10.3 |  | ❌ 已废弃 |
| grid-config.rowDragConfig | any | 继承 setConfig.table.rowDragConfig |  | 3.11.0 | 行拖拽配置信息 |  |
| grid-config.rowDragConfig.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |  |
| grid-config.rowDragConfig.showDragTip | boolean | true |  | 3.12.13 | 显示拖拽提示，拖拽过程中显示信息 |  |
| grid-config.rowDragConfig.trigger | string | default | default,cell | 3.11.32 | 触发拖拽方式 |  |
| grid-config.rowDragConfig.isPeerDrag | boolean | false |  | 3.12.0 | 只对 tree-config 启用有效，是否允许同级行拖拽，用于树结构，启用后允许同层级之间进行拖拽 |  |
| grid-config.rowDragConfig.isCrossDrag | boolean | false |  | 3.11.22 | 只对 tree-config 启用有效，是否允许同级/跨层行拖拽，用于树结构，启用后允许跨层级拖拽（除了上级拖到子级） |  |
| grid-config.rowDragConfig.isToChildDrag | boolean | false |  | 3.11.25 | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许拖拽成目标行的子级 |  |
| grid-config.rowDragConfig.isSelfToChildDrag | boolean | false |  | 3.11.22 | 需要 isCrossDrag，只对 tree-config 启用有效，是否允许将自己拖拽到子级行中 |  |
| grid-config.rowDragConfig.isAutoLazyLoadToChild | boolean | false |  | 3.25.5 | 只对 tree-config 和 tree-config.lazy 启用有效，是否在拖拽到未展开的懒加载树节点时，自动触发加载子级并将当前数据插入子级 |  |
| grid-config.rowDragConfig.isAutoExpandToChild | boolean | false |  | 3.25.5 | 需要 isToChildDrag 启用有效，是否在拖拽成子级时自动展开目标节点 |  |
| grid-config.rowDragConfig.isCrossTableDrag | boolean | false |  | 3.18.0 | 是否允许在不同表格之间进行拖拽 |  |
| grid-config.rowDragConfig.showGuidesStatus | boolean | true |  | 3.11.22 | 是否显示拖拽辅助状态显示 |  |
| grid-config.rowDragConfig.disabledMethod | ({ row }) => boolean |  |  |  | 是否禁用拖拽按钮 |  |
| grid-config.rowDragConfig.visibleMethod | ({ row }) => boolean |  |  |  | 是否显示拖拽按钮 |  |
| grid-config.rowDragConfig.animation | boolean | true |  | 3.11.33 | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |  |
| grid-config.rowDragConfig.dragStartMethod | ({ row, column }) => boolean |  |  |  |  |  |
| grid-config.rowDragConfig.dragEndMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  |  |  |  |
| grid-config.rowDragConfig.dragToChildMethod | ({ newRow, oldRow, dragRow, dragPos, dragToChild }) => boolean |  |  | 3.12.10 |  |  |
| grid-config.columnDragConfig | any | 继承 setConfig.table.columnDragConfig |  | 3.11.0 | 拖拽配置信息 |  |
| grid-config.columnDragConfig.showIcon | boolean | true |  |  | 是否显示行拖拽按钮图标 |  |
| grid-config.columnDragConfig.showDragTip | boolean | true |  | 3.12.13 | 显示拖拽提示，拖拽过程中显示信息 |  |
| grid-config.columnDragConfig.trigger | string | default | default,cell | 3.11.32 | 触发拖拽方式 |  |
| grid-config.columnDragConfig.isPeerDrag | boolean | false |  | 3.12.0 | 用于分组表头，是否允许同级列拖拽，启用后允许同层级列之间进行拖拽 |  |
| grid-config.columnDragConfig.isCrossDrag | boolean | false |  | 3.11.27 | 需要 isCrossDrag，用于分组表头，是否同级/跨层列拖拽，启用后允许跨拖拽列拖拽（除了上级拖到子级） |  |
| grid-config.columnDragConfig.isToChildDrag | boolean | false |  | 3.11.27 | 需要 isCrossDrag，是否允许拖拽成目标列的子级 |  |
| grid-config.columnDragConfig.isSelfToChildDrag | boolean | false |  | 3.11.27 | 用于分组表头，是否允许将自己拖拽到子孙列中 |  |
| grid-config.columnDragConfig.showGuidesStatus | boolean | true |  | 3.11.22 | 是否显示拖拽辅助状态显示 |  |
| grid-config.columnDragConfig.disabledMethod | ({ column }) => boolean |  |  |  | 是否禁用拖拽按钮 |  |
| grid-config.columnDragConfig.visibleMethod | ({ column }) => boolean |  |  | 3.11.22 | 是否显示拖拽按钮 |  |
| grid-config.columnDragConfig.animation | boolean | true |  | 3.11.33 | 是否显示拖拽动画，启用后由数据量的大小来影响渲染性能 |  |
| grid-config.columnDragConfig.dragStartMethod | ({ column }) => boolean |  |  | 3.11.22 |  |  |
| grid-config.columnDragConfig.dragEndMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => Promise<boolean> \| boolean |  |  | 3.11.22 |  |  |
| grid-config.columnDragConfig.dragToChildMethod | ({ newColumn, oldColumn, dragColumn, dragPos, dragToChild }) => boolean |  |  | 3.12.10 |  |  |
| grid-config.filterConfig | any | 继承 setConfig.table.filterConfig |  |  |  |  |
| grid-config.filterConfig.isEvery | boolean | true |  | 3.14.0 | 是否精确筛选到每一行，默认情况下是父级被匹配到则所有子级也被匹配；如果传 true 则会对每一行进行筛选 |  |
| grid-config.filterConfig.remote | boolean |  |  |  | 所有列是否使用服务端筛选，如果设置为 true 则不会对数据进行处理 |  |
| grid-config.filterConfig.filterMethod | ({ options, values, cellValue, row, column }) => boolean |  |  |  | 全局筛选方法，当触发筛选时会调用该函数，返回是否有效 |  |
| grid-config.filterConfig.showIcon | boolean | true |  |  | 是否显示列头筛选图标 |  |
| grid-config.filterConfig.isDeep | boolean | true |  | 3.20.9 |  |  |
| grid-config.filterConfig.iconVisibleMethod | ({ column }) => boolean |  |  | 3.12.1 | 筛选按钮图标的显示方法，该方法的返回值用于决定该列是否显示筛选按钮图标 |  |
| grid-config.filterConfig.iconNone | string |  |  |  | 自定义无条件时显示的图标 |  |
| grid-config.filterConfig.iconMatch | string |  |  |  | 自定义带条件时显示的图标 |  |
| grid-config.filterConfig.confirmButtonText | string |  |  |  | 自定义确认按钮文本 |  |
| grid-config.filterConfig.resetButtonText | string |  |  |  | 自定义重置按钮文本 |  |
| grid-config.filterConfig.className | string |  |  | 3.18.16 |  |  |
| grid-config.filterConfig.destroyOnClose | boolean | true |  | 3.11.35 | 在筛选面板被关闭时是否销毁内容 |  |
| grid-config.filterConfig.maxHeight | number | 320 |  | 3.20.3 |  |  |
| grid-config.filterConfig.zIndex | number |  |  | 3.20.3 |  |  |
| grid-config.filterConfig.transfer | boolean | false |  | 3.13.2 |  |  |
| grid-config.floatingFilterConfig | any | 继承 setConfig.table.floatingFilterConfig |  | 3.21.0 |  |  |
| grid-config.floatingFilterConfig.enabled | boolean | false |  |  |  |  |
| grid-config.floatingFilterConfig.floatingFilters | boolean | false |  |  |  |  |
| grid-config.floatingFilterConfig.position | string | bottom | top,bottom | 3.25.15 |  |  |
| grid-config.floatingFilterConfig.rowClassName | string |  |  | 3.21.16 |  |  |
| grid-config.floatingFilterConfig.cellClassName | string |  |  | 3.21.16 |  |  |
| grid-config.exportConfig | any | 继承 setConfig.table.exportConfig |  |  |  |  |
| grid-config.exportConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-config.exportConfig.filename | string \| (({ options, $table }) => string) |  |  | 3.12.0 | 文件名 |  |
| grid-config.exportConfig.sheetName | string \| (({ options, $table }) => string) |  |  | 3.12.0 | 表名（只对支持的文档类型有效） |  |
| grid-config.exportConfig.type | string | csv | csv, html, xml, txt |  | 文件类型 |  |
| grid-config.exportConfig.types | string[] | csv, html, xml, txt | csv, html, xml, txt |  | 可选文件类型列表 |  |
| grid-config.exportConfig.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |  |
| grid-config.exportConfig.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |  |
| grid-config.exportConfig.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |  |
| grid-config.exportConfig.message | boolean | true |  |  | 是否显示内置的消息提示 |  |
| grid-config.exportConfig.isHeader | boolean | true |  | 3.14.5 | 是否需要表头 |  |
| grid-config.exportConfig.isTitle | boolean | true |  |  | 是否显示列标题 |  |
| grid-config.exportConfig.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |  |
| grid-config.exportConfig.isFooter | boolean | true |  |  | 是否需要表尾 |  |
| grid-config.exportConfig.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |  |
| grid-config.exportConfig.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 | ❌ 已废弃 |
| grid-config.exportConfig.isTreeAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有树层级 |  |
| grid-config.exportConfig.isRowGroupAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有分组层级 |  |
| grid-config.exportConfig.download | boolean | true |  |  | 是否马上下载，如果设置为 false 则通过返回结果为内容的 Promise |  |
| grid-config.exportConfig.data | any[] |  |  |  | 指定数据 |  |
| grid-config.exportConfig.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |  |
| grid-config.exportConfig.extraFields | string[] |  |  | 3.22.6 |  |  |
| grid-config.exportConfig.includeFields | string[] |  |  | 3.11.34 | 用于指定哪些列 |  |
| grid-config.exportConfig.excludeFields | string[] |  |  | 3.11.34 | 用于排除指定列 |  |
| grid-config.exportConfig.checkMethod | ({ column }) => boolean |  |  | 3.23.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |  |
| grid-config.exportConfig.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |  |
| grid-config.exportConfig.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |  |
| grid-config.exportConfig.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |  |
| grid-config.exportConfig.remote | boolean | false |  |  | 是否服务端导出 |  |
| grid-config.exportConfig.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |  |
| grid-config.exportConfig.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |  |
| grid-config.exportConfig.sheetMethod | ({ options, workbook, worksheet }) => void |  |  | 2.10.9 | 只对 type=xlsx 有效，该函数用于自定义工作簿的单元格 |  |
| grid-config.exportConfig.exportMethod | ({ options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导出或服务端导出，返回 Promise |  |
| grid-config.exportConfig.beforeExportMethod | ({ options }) => boolean |  |  |  | 该方法会在导出之前触发 |  |
| grid-config.exportConfig.afterExportMethod | ({ options }) => viod |  |  |  | 该方法会在导出之后触发 |  |
| grid-config.exportConfig.modelOptions |  |  |  | 3.23.0 |  |  |
| grid-config.exportConfig.modelOptions.title | string | 消息提示 |  |  |  |  |
| grid-config.exportConfig.modelOptions.className | string |  |  |  | 给窗口附加 className |  |
| grid-config.exportConfig.modelOptions.showFooter | boolean | false |  |  |  |  |
| grid-config.exportConfig.modelOptions.mask | boolean | true |  |  |  |  |
| grid-config.exportConfig.modelOptions.resize | boolean | false |  |  |  |  |
| grid-config.exportConfig.modelOptions.width | number \| string |  |  |  |  |  |
| grid-config.exportConfig.modelOptions.height | number \| string |  |  |  |  |  |
| grid-config.exportConfig.modelOptions.position | any |  | center,top-left,top-right |  |  |  |
| grid-config.exportConfig.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |  |
| grid-config.exportConfig.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |  |
| grid-config.exportConfig.modelOptions.fullscreen | boolean | false |  |  |  |  |
| grid-config.exportConfig.modelOptions.remember | boolean | false |  |  |  |  |
| grid-config.exportConfig.settingOptions |  |  |  | 3.23.0 |  |  |
| grid-config.exportConfig.settingOptions.showFileName | boolean |  |  |  |  |  |
| grid-config.exportConfig.settingOptions.showSheet | boolean |  |  |  |  |  |
| grid-config.exportConfig.settingOptions.showType | boolean |  |  |  |  |  |
| grid-config.exportConfig.settingOptions.showMode | boolean |  |  |  |  |  |
| grid-config.exportConfig.settingOptions.showColumn | boolean |  |  |  |  |  |
| grid-config.exportConfig.settingOptions.showWidthMode | boolean |  |  |  |  |  |
| grid-config.exportConfig.settingOptions.showParameter | boolean |  |  |  |  |  |
| grid-config.exportConfig.params | any |  |  | 3.10.0 |  |  |
| grid-config.exportConfig.slots |  |  |  | 3.10.0 |  |  |
| grid-config.exportConfig.slots.top |  | { options, params } |  |  |  |  |
| grid-config.exportConfig.slots.bottom |  | { options, params } |  |  |  |  |
| grid-config.exportConfig.slots.footer |  | { options, params } |  |  |  |  |
| grid-config.exportConfig.slots.parameter |  | { options, params } |  |  |  |  |
| grid-config.exportConfig.slots.default |  | { options, params } |  |  |  |  |
| grid-config.importConfig | any | 继承 setConfig.table.importConfig |  |  |  |  |
| grid-config.importConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-config.importConfig.mode | string | insertTop | covering, insertBottom, insertTop |  | 导入数据的方式 |  |
| grid-config.importConfig.message | boolean | true |  |  | 是否显示内置的消息提示 |  |
| grid-config.importConfig.types | string[] | ['csv', 'html', 'xml', 'txt'] | csv, html, xml, txt |  | 导入的文件类型列表 |  |
| grid-config.importConfig.encoding | string | utf-8 |  |  | 导入的文件的编码类型 |  |
| grid-config.importConfig.remote | boolean | false |  |  | 是否服务端导入 |  |
| grid-config.importConfig.importMethod | ({ file, options }) => Promise<any> |  |  |  | 只对 remote=true 有效，该函数用于自定义导入或服务端导入，返回 Promise |  |
| grid-config.importConfig.beforeImportMethod | ({ options }) => boolean |  |  |  | 该方法会在导入之前触发 |  |
| grid-config.importConfig.afterImportMethod | ({ options }) => viod |  |  |  | 该方法会在导入之后触发 |  |
| grid-config.importConfig.modelOptions |  |  |  | 3.23.0 |  |  |
| grid-config.importConfig.modelOptions.title | string | 消息提示 |  |  |  |  |
| grid-config.importConfig.modelOptions.className | string |  |  |  | 给窗口附加 className |  |
| grid-config.importConfig.modelOptions.showFooter | boolean | false |  |  |  |  |
| grid-config.importConfig.modelOptions.mask | boolean | true |  |  |  |  |
| grid-config.importConfig.modelOptions.resize | boolean | false |  |  |  |  |
| grid-config.importConfig.modelOptions.width | number \| string |  |  |  |  |  |
| grid-config.importConfig.modelOptions.height | number \| string |  |  |  |  |  |
| grid-config.importConfig.modelOptions.position | any |  | center,top-left,top-right |  |  |  |
| grid-config.importConfig.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |  |
| grid-config.importConfig.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |  |
| grid-config.importConfig.modelOptions.fullscreen | boolean | false |  |  |  |  |
| grid-config.importConfig.modelOptions.remember | boolean | false |  |  |  |  |
| grid-config.importConfig.settingOptions |  |  |  | 3.23.0 |  |  |
| grid-config.importConfig.settingOptions.showMode | boolean |  |  |  |  |  |
| grid-config.importConfig.params | any |  |  | 3.10.0 |  |  |
| grid-config.importConfig.slots |  |  |  | 3.10.0 |  |  |
| grid-config.importConfig.slots.top |  | { options, params } |  |  |  |  |
| grid-config.importConfig.slots.bottom |  | { options, params } |  |  |  |  |
| grid-config.importConfig.slots.footer |  | { options, params } |  |  |  |  |
| grid-config.importConfig.slots.default |  | { options, params } |  |  |  |  |
| grid-config.printConfig | any | 继承 setConfig.table.printConfig |  |  |  |  |
| grid-config.printConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-config.printConfig.sheetName | string \| (({ options, $table }) => string) |  |  | 3.12.0 | 表名（只对支持的文档类型有效） |  |
| grid-config.printConfig.mode | string | current | current, selected, all, empty |  | 输出数据的方式 |  |
| grid-config.printConfig.modes | string[] | current, selected | current, selected, all, empty |  | 输出数据的方式列表，如果为 all，则会通过 proxy-config.ajax.queryAll 获取数据之后进行导出 |  |
| grid-config.printConfig.original | boolean | false |  |  | 是否为源数据（某些场景下支持 true， 比如虚拟滚动、优化的固定列..，如果需要支持导入，则必须设置为 true） |  |
| grid-config.printConfig.isHeader | boolean | true |  | 3.14.5 | 是否需要表头 |  |
| grid-config.printConfig.isTitle | boolean | true |  |  | 是否显示列标题 |  |
| grid-config.printConfig.isColgroup | boolean | true |  |  | 如果存在，则支持带有分组结构的表头 |  |
| grid-config.printConfig.isFooter | boolean | true |  |  | 是否需要表尾 |  |
| grid-config.printConfig.isMerge | boolean | false |  |  | 如果存在，则支持临时合并的单元格 |  |
| grid-config.printConfig.isAllExpand | boolean | false |  |  | 如果存在，则强制展开所有树层级 | ❌ 已废弃 |
| grid-config.printConfig.isTreeAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有树层级 |  |
| grid-config.printConfig.isRowGroupAllExpanded | boolean | false |  | 3.21.3 | 如果存在，则自动展开所有分组层级 |  |
| grid-config.printConfig.data | any[] |  |  |  | 指定数据 |  |
| grid-config.printConfig.columns | Array<{ colId?: number; field:? string; type?: string, width?: number \| string, children?: [] }> |  |  |  | 指定列 |  |
| grid-config.printConfig.extraFields | string[] |  |  | 3.22.6 |  |  |
| grid-config.printConfig.includeFields | string[] |  |  | 3.11.34 | 用于指定哪些列 |  |
| grid-config.printConfig.excludeFields | string[] |  |  | 3.11.34 | 用于排除指定列 |  |
| grid-config.printConfig.checkMethod | ({ column }) => boolean |  |  | 3.23.3 | 是否允许列选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |  |
| grid-config.printConfig.columnFilterMethod | ({ column, $columnIndex }) => boolean | 默认过滤掉 type=seq,checkbox,radio 和 field 为空的列 |  |  | 列过滤方法，该函数的返回值用来决定是否过滤掉列 |  |
| grid-config.printConfig.dataFilterMethod | ({ row, $rowIndex }) => boolean |  |  |  | 数据过滤方法，该函数的返回值用来决定是否过滤掉数据行 |  |
| grid-config.printConfig.footerFilterMethod | ({ items, $rowIndex }) => boolean |  |  |  | 表尾过滤方法，该函数的返回值用来决定是否过滤掉表尾行 |  |
| grid-config.printConfig.style | string |  |  |  | 只对 type=html 有效，自定义文档的 css 样式信息 |  |
| grid-config.printConfig.useStyle | boolean | false |  |  | 只对 type=html,xlsx 有效，支持带样式 |  |
| grid-config.printConfig.modelOptions |  |  |  | 3.23.0 |  |  |
| grid-config.printConfig.modelOptions.title | string | 消息提示 |  |  |  |  |
| grid-config.printConfig.modelOptions.className | string |  |  |  | 给窗口附加 className |  |
| grid-config.printConfig.modelOptions.showFooter | boolean | false |  |  |  |  |
| grid-config.printConfig.modelOptions.mask | boolean | true |  |  |  |  |
| grid-config.printConfig.modelOptions.resize | boolean | false |  |  |  |  |
| grid-config.printConfig.modelOptions.width | number \| string |  |  |  |  |  |
| grid-config.printConfig.modelOptions.height | number \| string |  |  |  |  |  |
| grid-config.printConfig.modelOptions.position | any |  | center,top-left,top-right |  |  |  |
| grid-config.printConfig.modelOptions.position.top | number \| string |  |  |  | 距离顶部的偏移 |  |
| grid-config.printConfig.modelOptions.position.left | number \| string |  |  |  | 距离左侧的偏移 |  |
| grid-config.printConfig.modelOptions.fullscreen | boolean | false |  |  |  |  |
| grid-config.printConfig.modelOptions.remember | boolean | false |  |  |  |  |
| grid-config.printConfig.settingOptions |  |  |  | 3.23.0 |  |  |
| grid-config.printConfig.settingOptions.showFileName | boolean |  |  |  |  |  |
| grid-config.printConfig.settingOptions.showSheet | boolean |  |  |  |  |  |
| grid-config.printConfig.settingOptions.showType | boolean |  |  |  |  |  |
| grid-config.printConfig.settingOptions.showMode | boolean |  |  |  |  |  |
| grid-config.printConfig.settingOptions.showColumn | boolean |  |  |  |  |  |
| grid-config.printConfig.settingOptions.showWidthMode | boolean |  |  |  |  |  |
| grid-config.printConfig.settingOptions.showParameter | boolean |  |  |  |  |  |
| grid-config.printConfig.params | any |  |  | 3.10.0 |  |  |
| grid-config.printConfig.slots |  |  |  | 3.10.0 |  |  |
| grid-config.printConfig.slots.top |  | { options, params } |  |  |  |  |
| grid-config.printConfig.slots.bottom |  | { options, params } |  |  |  |  |
| grid-config.printConfig.slots.footer |  | { options, params } |  |  |  |  |
| grid-config.printConfig.slots.parameter |  | { options, params } |  |  |  |  |
| grid-config.printConfig.slots.default |  | { options, params } |  |  |  |  |
| grid-config.printConfig.widthMode | string | default | default,auto,scale | 3.21.3 |  |  |
| grid-config.printConfig.content | string |  |  |  | 自定义打印的内容 |  |
| grid-config.printConfig.beforePrintMethod | ({ content, options }) => boolean |  |  |  | 该函数会在打印之前触发，可以返回 false 阻止打印 |  |
| grid-config.printConfig.printMethod | ({ content, options }) => string |  |  |  | 自定义打印，可以通过返回自定义打印的内容 |  |
| grid-config.printConfig.afterPrintMethod | ({ content, options }) => string |  |  | v3.23.0 | 该函数会在打印之后触发 |  |
| grid-config.radioConfig | any | 继承 setConfig.table.radioConfig |  |  |  |  |
| grid-config.radioConfig.strict | boolean | true |  |  | 严格模式，选中后不能取消 |  |
| grid-config.radioConfig.reserve | boolean | false |  |  | 是否保留勾选状态，例如：数据被刷新或者分页之后还保留之前选中的状态（需要有 row-config.keyField） |  |
| grid-config.radioConfig.labelField | string |  |  |  | 单选框显示的字段名，可以直接显示在单选框中 |  |
| grid-config.radioConfig.checkRowKey | string |  |  |  | 默认选中指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-config.radioConfig.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 radio 是否显示 |  |
| grid-config.radioConfig.checkMethod | ({ row }) => boolean |  |  |  | 是否允许选中的方法，该方法，的返回值用来决定这一行的 radio 是否可以选中 |  |
| grid-config.radioConfig.allowClear | boolean | true |  | 3.12.10 | 只对 allowBtn 有效，是否启用当点击排序图标时，如果与当前一致，则取消排序 |  |
| grid-config.radioConfig.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-config.radioConfig.allowBtn | boolean | true |  | 3.12.10 | 是否允许点击排序图标进行操作 |  |
| grid-config.radioConfig.highlight | boolean | false |  |  | 高亮选中行 |  |
| grid-config.checkboxConfig | any | 继承 setConfig.table.checkboxConfig |  |  |  |  |
| grid-config.checkboxConfig.headerTitle | string |  |  | 3.13.25 | 个性化列头复选框的 title 提示语 |  |
| grid-config.checkboxConfig.labelField | string |  |  |  | 复选框显示的字段名，可以直接显示在复选框中 |  |
| grid-config.checkboxConfig.checkField | string |  |  |  | 绑定选中属性（行数据中必须存在该字段，否则无效） |  |
| grid-config.checkboxConfig.indeterminateField | string |  |  |  | 绑定半选属性（行数据中必须存在该字段，否则无效） |  |
| grid-config.checkboxConfig.showHeader | boolean | true |  |  | 是否显示全选按钮（如果 checkStrictly=true 则默认为 false） |  |
| grid-config.checkboxConfig.checkAll | boolean | false |  |  | 默认勾选所有（只会在初始化时被触发一次） |  |
| grid-config.checkboxConfig.checkRowKeys | string[] |  |  |  | 默认勾选指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-config.checkboxConfig.checkStrictly | boolean | false |  |  | 是否严格的遵循父子不互相关联的做法 |  |
| grid-config.checkboxConfig.cascadeChild | boolean | false |  | 3.27.0 |  |  |
| grid-config.checkboxConfig.strict | boolean | true |  |  | 严格模式，当数据为空或全部禁用时，列头的复选框为禁用状态 |  |
| grid-config.checkboxConfig.visibleMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否显示 |  |
| grid-config.checkboxConfig.checkMethod | ({ row }) => boolean |  |  |  | 是否允许勾选的方法，该方法，的返回值用来决定这一行的 checkbox 是否可以勾选 |  |
| grid-config.checkboxConfig.trigger | string | default | default（默认）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-config.checkboxConfig.highlight | boolean | false |  |  | 高亮勾选行 |  |
| grid-config.checkboxConfig.reserve | boolean | false |  |  | 是否保留勾选状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前选中的状态（需要有 row-config.keyField） |  |
| grid-config.checkboxConfig.range | boolean | false |  |  | 开启复选框范围选择功能（启用后通过鼠标在复选框的列内滑动选中或取消指定行） |  |
| grid-config.checkboxConfig.isShiftKey | boolean | false |  |  | 开启复选框指定行选择功能（启用后通过鼠标点击和 shift 键选取指定范围的行） |  |
| grid-config.tooltipConfig | any | 继承 setConfig.table.tooltipConfig |  |  |  |  |
| grid-config.tooltipConfig.mode | string | tooltip | ellipsis,title,tooltip | 3.22.3 |  |  |
| grid-config.tooltipConfig.showAll | boolean | false |  |  | 所有单元格开启工具提示 |  |
| grid-config.tooltipConfig.theme | string | dark | dark,light |  | 主题颜色 |  |
| grid-config.tooltipConfig.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |  |
| grid-config.tooltipConfig.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |  |
| grid-config.tooltipConfig.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |  |
| grid-config.tooltipConfig.width | number |  |  | 3.18.8 |  |  |
| grid-config.tooltipConfig.height | number |  |  | 3.18.8 |  |  |
| grid-config.tooltipConfig.minWidth | number |  |  | 3.18.8 |  |  |
| grid-config.tooltipConfig.minHeight | number |  |  | 3.18.8 |  |  |
| grid-config.tooltipConfig.maxWidth | number | 600 |  | 3.18.8 |  |  |
| grid-config.tooltipConfig.maxHeight | number | 800 |  | 3.18.8 |  |  |
| grid-config.tooltipConfig.placement | number |  |  | 3.20.10 |  |  |
| grid-config.tooltipConfig.defaultPlacement | number |  |  | 3.20.10 |  |  |
| grid-config.tooltipConfig.popupClassName | number |  |  | 3.20.10 |  |  |
| grid-config.tooltipConfig.contentMethod | ({ row, rowIndex, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |  |
| grid-config.headerTooltipConfig | any | 继承 setConfig.table.headerTooltipConfig |  | 3.16.11 |  |  |
| grid-config.headerTooltipConfig.mode | string | tooltip | ellipsis,title,tooltip | 3.22.3 |  |  |
| grid-config.headerTooltipConfig.showAll | boolean | false |  |  | 所有单元格开启工具提示 |  |
| grid-config.headerTooltipConfig.theme | string | dark | dark,light |  | 主题颜色 |  |
| grid-config.headerTooltipConfig.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |  |
| grid-config.headerTooltipConfig.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |  |
| grid-config.headerTooltipConfig.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |  |
| grid-config.headerTooltipConfig.width | number |  |  |  |  |  |
| grid-config.headerTooltipConfig.height | number |  |  |  |  |  |
| grid-config.headerTooltipConfig.minWidth | number |  |  |  |  |  |
| grid-config.headerTooltipConfig.minHeight | number |  |  |  |  |  |
| grid-config.headerTooltipConfig.maxWidth | number | 600 |  |  |  |  |
| grid-config.headerTooltipConfig.maxHeight | number | 800 |  |  |  |  |
| grid-config.headerTooltipConfig.contentMethod | ({ $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |  |
| grid-config.footerTooltipConfig | any | 继承 setConfig.table.footerTooltipConfig |  | 3.16.11 |  |  |
| grid-config.footerTooltipConfig.mode | string | tooltip | ellipsis,title,tooltip | 3.22.3 |  |  |
| grid-config.footerTooltipConfig.showAll | boolean | false |  |  | 所有单元格开启工具提示 |  |
| grid-config.footerTooltipConfig.theme | string | dark | dark,light |  | 主题颜色 |  |
| grid-config.footerTooltipConfig.enterable | boolean | true |  |  | 鼠标是否可进入到工具提示中 |  |
| grid-config.footerTooltipConfig.enterDelay | number | 500 |  |  | 鼠标移入后延时多少才显示工具提示 |  |
| grid-config.footerTooltipConfig.leaveDelay | number | 300 |  |  | 鼠标移出后延时多少才隐藏工具提示 |  |
| grid-config.footerTooltipConfig.width | number |  |  |  |  |  |
| grid-config.footerTooltipConfig.height | number |  |  |  |  |  |
| grid-config.footerTooltipConfig.minWidth | number |  |  |  |  |  |
| grid-config.footerTooltipConfig.minHeight | number |  |  |  |  |  |
| grid-config.footerTooltipConfig.maxWidth | number | 600 |  |  |  |  |
| grid-config.footerTooltipConfig.maxHeight | number | 800 |  |  |  |  |
| grid-config.footerTooltipConfig.contentMethod | ({ items, row, $rowIndex, column, columnIndex, $columnIndex, cell, $event }) => string |  |  |  | 该方法可以通过返回值来重写默认的提示内容，可以返回 null 使用默认的提示内容，可以返回空内容去掉指定单元格的提示内容 |  |
| grid-config.expandConfig | any | 继承 setConfig.table.expandConfig |  |  |  |  |
| grid-config.expandConfig.labelField | string |  |  |  | 展开列显示的字段名，可以直接显示在单元格中 |  |
| grid-config.expandConfig.expandAll | boolean | false |  |  | 默认展开所有行（只会在初始化时被触发一次） |  |
| grid-config.expandConfig.expandRowKeys | string[] |  |  |  | 默认展开指定行（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-config.expandConfig.accordion | boolean | false |  |  | 每次只能展开一行 |  |
| grid-config.expandConfig.height | number |  |  |  | 展开内容的高度，默认自适应高度 |  |
| grid-config.expandConfig.padding | boolean | false |  |  | 展开内容的内间距 |  |
| grid-config.expandConfig.indent | number |  |  | 3.15.6 |  |  |
| grid-config.expandConfig.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-config.expandConfig.lazy | boolean | false |  |  | 是否使用懒加载 |  |
| grid-config.expandConfig.loadMethod | ({ row, rowIndex?, $rowIndex? }) => Promise<any[]> |  |  |  | 该方法用于异步加载展开后的内容 |  |
| grid-config.expandConfig.toggleMethod | ({ expanded, column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |  |
| grid-config.expandConfig.visibleMethod | ({ column, columnIndex, row, rowIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示展开按钮 |  |
| grid-config.expandConfig.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |  |
| grid-config.expandConfig.showIcon | boolean | true |  |  | 是否显示图标按钮 |  |
| grid-config.expandConfig.iconOpen | string |  |  |  | 自定义展开后显示的图标 |  |
| grid-config.expandConfig.iconClose | string |  |  |  | 自定义收起后显示的图标 |  |
| grid-config.expandConfig.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |  |
| grid-config.treeConfig | any | 继承 setConfig.table.treeConfig |  |  |  |  |
| grid-config.treeConfig.transform | string | false |  |  | 自动将列表转为树结构（支持虚拟滚动） |  |
| grid-config.treeConfig.rowField | string | id |  |  | 用于 tree-config.transform，树节点的字段名 |  |
| grid-config.treeConfig.parentField | string | parentId |  |  | 用于 tree-config.transform，树父节点的字段名 |  |
| grid-config.treeConfig.childrenField | string | children |  | 3.7.0 | 树子节点的字段名 |  |
| grid-config.treeConfig.children | string | children |  |  | 已废弃，请使用 childrenField | ❌ 已废弃 |
| grid-config.treeConfig.padding | boolean | true |  | 3.15.6 |  |  |
| grid-config.treeConfig.seqMode | string | default | default,increasing,fixed | 3.15.0 |  |  |
| grid-config.treeConfig.indent | number |  |  |  | 树节点的缩进 |  |
| grid-config.treeConfig.showLine | boolean | false |  |  | 树节点的连接线 |  |
| grid-config.treeConfig.line | boolean | false |  |  | 已废弃，请使用 showLine | ❌ 已废弃 |
| grid-config.treeConfig.showRootLine | boolean | true |  | 3.19.4 | 只对 showLine 有效，显示树的根节点连接线 |  |
| grid-config.treeConfig.lineType | string | solid | solid,dashed,dotted | 3.26.0 |  |  |
| grid-config.treeConfig.lineColor | string |  |  | 3.26.0 |  |  |
| grid-config.treeConfig.lineWidth | number | 1 |  | 3.26.0 |  |  |
| grid-config.treeConfig.expandAll | boolean | false |  |  | 默认展开所有子孙树节点（只会在初始化时被触发一次） |  |
| grid-config.treeConfig.expandRowKeys | string[] |  |  |  | 默认展开指定树节点（只会在初始化时被触发一次，需要有 row-config.keyField） |  |
| grid-config.treeConfig.accordion | boolean | false |  |  | 对于同一级的节点，每次只能展开一个 |  |
| grid-config.treeConfig.trigger | string | default | default（点击按钮触发）, cell（点击单元格触发）, row（点击行触发），manual（手动方式） |  | 触发方式（注：当多种功能重叠时，会同时触发） |  |
| grid-config.treeConfig.lazy | boolean | false |  |  | 是否使用懒加载（启用后只有指定 hasChild 字段的节点才允许被点击） |  |
| grid-config.treeConfig.hasChildField | string | hasChild |  |  | 只对 lazy 启用后有效，标识是否存在子节点，从而控制是否允许被点击 |  |
| grid-config.treeConfig.hasChild | string | hasChild |  |  | 已废弃，请使用 hasChildField | ❌ 已废弃 |
| grid-config.treeConfig.visibleMethod | ({ row }) => boolean |  |  | 3.19.24 | 该方法的返回值用来决定当前行是否显示树展开按钮 |  |
| grid-config.treeConfig.loadMethod | ({ row }) => Promise<any[]> |  |  |  | 该方法用于异步加载子节点 |  |
| grid-config.treeConfig.toggleMethod | ({ expanded, row, column, columnIndex }) => boolean |  |  |  | 该方法在展开或关闭触发之前调用，可以通过返回值来决定是否允许继续执行 |  |
| grid-config.treeConfig.reserve | boolean | false |  |  | 是否保留展开状态，对于某些场景可能会用到，比如数据被刷新之后还保留之前展开的状态（需要有 row-config.keyField） |  |
| grid-config.treeConfig.showIcon | boolean | true |  |  | 是否显示图标按钮 |  |
| grid-config.treeConfig.iconOpen | string |  |  |  | 自定义展开后显示的图标 |  |
| grid-config.treeConfig.iconClose | string |  |  |  | 自定义收起后显示的图标 |  |
| grid-config.treeConfig.iconLoaded | string |  |  |  | 自定义懒加载中显示的图标 |  |
| grid-config.menuConfig | any | 继承 setConfig.table.menuConfig |  |  |  |  |
| grid-config.menuConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.menuConfig.header | any |  |  |  | 表头的右键菜单 |  |
| grid-config.menuConfig.header.disabled | boolean | false |  |  | 是否禁用右键 |  |
| grid-config.menuConfig.header.options | any[][] |  |  |  | 菜单配置 |  |
| grid-config.menuConfig.header.options[].code | string |  |  |  | 菜单键值 |  |
| grid-config.menuConfig.header.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |  |
| grid-config.menuConfig.header.options[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-config.menuConfig.header.options[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-config.menuConfig.header.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].prefixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].prefixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-config.menuConfig.header.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].suffixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].suffixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].className | string |  |  |  | 菜单项的 className |  |
| grid-config.menuConfig.header.options[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-config.menuConfig.header.options[].visible | boolean | true |  |  | 是否可视 |  |
| grid-config.menuConfig.header.options[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-config.menuConfig.header.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |  |
| grid-config.menuConfig.header.options[].children[].code | string |  |  |  | 菜单键值 |  |
| grid-config.menuConfig.header.options[].children[].name | string |  |  |  | 菜单名称 |  |
| grid-config.menuConfig.header.options[].children[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-config.menuConfig.header.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-config.menuConfig.header.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].prefixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].prefixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-config.menuConfig.header.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].suffixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].suffixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.header.options[].children[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-config.menuConfig.header.options[].children[].visible | boolean | true |  |  | 是否可视 |  |
| grid-config.menuConfig.header.options[].children[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-config.menuConfig.body | any |  |  |  | 内容的右键菜单 |  |
| grid-config.menuConfig.body.disabled | boolean | false |  |  | 是否禁用右键 |  |
| grid-config.menuConfig.body.options | any[][] |  |  |  | 菜单配置 |  |
| grid-config.menuConfig.body.options[].code | string |  |  |  | 菜单键值 |  |
| grid-config.menuConfig.body.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |  |
| grid-config.menuConfig.body.options[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-config.menuConfig.body.options[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-config.menuConfig.body.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].prefixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].prefixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-config.menuConfig.body.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].suffixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].suffixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].className | string |  |  |  | 菜单项的 className |  |
| grid-config.menuConfig.body.options[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-config.menuConfig.body.options[].visible | boolean | true |  |  | 是否可视 |  |
| grid-config.menuConfig.body.options[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-config.menuConfig.body.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |  |
| grid-config.menuConfig.body.options[].children[].code | string |  |  |  | 菜单键值 |  |
| grid-config.menuConfig.body.options[].children[].name | string |  |  |  | 菜单名称 |  |
| grid-config.menuConfig.body.options[].children[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-config.menuConfig.body.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-config.menuConfig.body.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].prefixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].prefixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-config.menuConfig.body.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].suffixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].suffixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.body.options[].children[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-config.menuConfig.body.options[].children[].visible | boolean | true |  |  | 是否可视 |  |
| grid-config.menuConfig.body.options[].children[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-config.menuConfig.footer | any |  |  |  | 表尾的右键菜单 |  |
| grid-config.menuConfig.footer.disabled | boolean | false |  |  | 是否禁用右键 |  |
| grid-config.menuConfig.footer.options | any[][] |  |  |  | 菜单配置 |  |
| grid-config.menuConfig.footer.options[].code | string |  |  |  | 菜单键值 |  |
| grid-config.menuConfig.footer.options[].name | string |  |  |  | 菜单名称（支持开启国际化） |  |
| grid-config.menuConfig.footer.options[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-config.menuConfig.footer.options[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-config.menuConfig.footer.options[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].prefixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].prefixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-config.menuConfig.footer.options[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].suffixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].suffixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].className | string |  |  |  | 菜单项的 className |  |
| grid-config.menuConfig.footer.options[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-config.menuConfig.footer.options[].visible | boolean | true |  |  | 是否可视 |  |
| grid-config.menuConfig.footer.options[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-config.menuConfig.footer.options[].children | any[] |  |  |  | 二级菜单（最多只允许有二级） |  |
| grid-config.menuConfig.footer.options[].children[].code | string |  |  |  | 菜单键值 |  |
| grid-config.menuConfig.footer.options[].children[].name | string |  |  |  | 菜单名称 |  |
| grid-config.menuConfig.footer.options[].children[].permissionCode | string |  |  | 3.26.11 |  |  |
| grid-config.menuConfig.footer.options[].children[].prefixConfig | string |  |  |  | 前缀配置项 |  |
| grid-config.menuConfig.footer.options[].children[].prefixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].prefixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].prefixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].prefixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].suffixConfig | string |  |  |  | 后缀配置项 |  |
| grid-config.menuConfig.footer.options[].children[].suffixConfig.icon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].suffixConfig.content | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].suffixConfig.className | string |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].suffixIcon | string \| (({}) => JSX) |  |  |  |  |  |
| grid-config.menuConfig.footer.options[].children[].loading | boolean | false |  | 3.19.13 | 加载中 |  |
| grid-config.menuConfig.footer.options[].children[].visible | boolean | true |  |  | 是否可视 |  |
| grid-config.menuConfig.footer.options[].children[].disabled | boolean | false |  |  | 是否禁用 |  |
| grid-config.menuConfig.trigger | string | default | default（默认右键表格触发）, cell（右键单元格触发） |  | 触发方式 |  |
| grid-config.menuConfig.visibleMethod | ({ type, options, columns, row?, rowIndex?, column?, columnIndex? }) => boolean |  |  |  | 该函数的返回值用来决定是否允许显示右键菜单（对于需要对菜单进行权限控制时可能会用到） |  |
| grid-config.menuConfig.className | string |  |  |  | 菜单面板的 className |  |
| grid-config.menuConfig.zIndex | number |  |  | 3.20.3 |  |  |
| grid-config.menuConfig.transfer | boolean | false |  | 3.18.16 |  |  |
| grid-config.menuConfig.destroyOnClose | boolean | true |  | 3.18.16 |  |  |
| grid-config.clipConfig | any | 继承 setConfig.table.clipConfig |  | ExtendCellArea@3.0.0 |  |  |
| grid-config.clipConfig.isCopy | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用复制功能 |  |
| grid-config.clipConfig.isCut | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用剪贴功能 |  |
| grid-config.clipConfig.isPaste | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用粘贴功能 |  |
| grid-config.clipConfig.isCopyHeader | boolean | false |  | ExtendCellArea@3.5.6 |  |  |
| grid-config.clipConfig.isColgroup | boolean | false |  | ExtendCellArea@3.5.6 |  |  |
| grid-config.clipConfig.isDeepPaste | boolean | false |  | ExtendCellArea@3.0.0 | 只对 tree-config 启用有效，是否深层粘贴，用于树结构，启用后粘贴时会覆盖到子级数据进行粘贴 |  |
| grid-config.clipConfig.isAcrossRow | boolean | false |  | ExtendCellArea@3.7.0 | 只对 area-config.multiple 有效，对相同列数的跨行选取多区域进行复制 |  |
| grid-config.clipConfig.isAcrossColumn | boolean | false |  | ExtendCellArea@3.7.0 | 只对 area-config.multiple 有效，对相同行数的跨列选取多区域进行复制 |  |
| grid-config.clipConfig.isFillPaste | boolean | false |  | ExtendCellArea@3.0.0 | 是否填充粘贴，如果启用了，当被选取的粘贴单元格与粘贴单元格的行与列数量不匹配时，会将内容强制粘贴所选的单元格 |  |
| grid-config.clipConfig.isRowIncrement | boolean | false |  | ExtendCellArea@3.0.0 | 是否启用行自增，当粘贴的行数超出表格时自动插入新行 |  |
| grid-config.clipConfig.isColumnIncrement | boolean | false |  | ExtendCellArea@3.0.0 | 是否启用列自增，当粘贴的列数超出表格时自动插入新列（需要注意自增的列自字段是否定义，否则将无法响应） |  |
| grid-config.clipConfig.includeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于指定哪些列允许被复制粘贴 |  |
| grid-config.clipConfig.excludeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于排除指定列允许不允许被复制粘贴 |  |
| grid-config.clipConfig.copyToLabel | boolean | false |  | ExtendCellArea@3.8.3 |  | ❌ 已废弃 |
| grid-config.clipConfig.isCopyToContent | boolean | false |  | ExtendCellArea@3.10.0 |  |  |
| grid-config.clipConfig.isTrimCopyContent | boolean | false |  | ExtendCellArea@3.10.0 |  |  |
| grid-config.clipConfig.trailingNewline | boolean | true |  | ExtendCellArea@3.13.2 |  |  |
| grid-config.clipConfig.copyHeaderMethod | ({ isCut, column, cellTitle }) => string |  |  | ExtendCellArea@3.5.9 | 重写表头单元格复制取值的方法，将表头单元格复制到剪贴板 |  |
| grid-config.clipConfig.copyMethod | ({ isCut, row, column, cellValue }) => string |  |  | ExtendCellArea@3.0.0 | 重写单元格复制取值的方法，将单元格复制到剪贴板 |  |
| grid-config.clipConfig.beforeCopyMethod | ({ isCut, activeArea, targetAreas }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格复制取值之前的方法，可以通过返回 false 阻止复制行为 |  |
| grid-config.clipConfig.afterCopyMethod | ({ isCut, targetAreas }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格复制到剪贴板之后的方法 |  |
| grid-config.clipConfig.cutMethod | ({ row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.0.0 | 重写单元格剪贴值清除的方法，将剪贴单元格的值清除 |  |
| grid-config.clipConfig.beforeCutMethod | ({ cutAreas, activeArea, currentAreas, clipData }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格剪贴值清除之前的方法，可以通过返回 false 阻止清除行为 |  |
| grid-config.clipConfig.afterCutMethod | ({ cutAreas, currentAreas }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格剪贴值清除之后的方法 |  |
| grid-config.clipConfig.pasteMethod | ({ isCut, row, column, cellValue, clipData }) => void |  |  | ExtendCellArea@3.0.0 | 重写单元格粘贴赋值的方法，从剪贴板赋值到单元格 |  |
| grid-config.clipConfig.beforePasteMethod | ({ isCut, activeArea, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, clipData }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格粘贴赋值之前的方法，可以通过返回 false 阻止复制行为 |  |
| grid-config.clipConfig.afterPasteMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows, insertColumns }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格粘贴赋值之后的方法 |  |
| grid-config.clipConfig.createRowsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertRows }) => any[] |  |  | ExtendCellArea@3.0.0 | 只对 isRowIncrement 有效，自定义创建自增行数据的方法 |  |
| grid-config.clipConfig.createColumnsMethod | ({ isCut, cutAreas, currentAreas, targetAreas, cellValues, pasteCells, insertColumns }) => any[] |  |  | ExtendCellArea@3.0.0 | 只对 isColumnIncrement 有效，自定义创建自增列配置的方法 |  |
| grid-config.fnrConfig | any | 继承 setConfig.table.fnrConfig |  | ExtendCellArea@3.0.0 |  |  |
| grid-config.fnrConfig.isFind | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用查找功能 |  |
| grid-config.fnrConfig.findMethod | ({ cellValue, row, column, isWhole, isRE, isSensitive, findValue, findRE }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格查找方法 |  |
| grid-config.fnrConfig.beforeFindMethod | ({ isAll, findValue }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格查找之前的方法，可以通过返回 false 阻止查找行为 |  |
| grid-config.fnrConfig.afterFindMethod | ({ isAll, findValue, result }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格查找之后的方法 |  |
| grid-config.fnrConfig.isReplace | boolean | true |  | ExtendCellArea@3.0.0 | 是否启用替换功能 |  |
| grid-config.fnrConfig.replaceMethod | ({ row, column, replaceValue }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格替换方法 |  |
| grid-config.fnrConfig.beforeReplaceMethod | ({ isAll, findValue, replaceValue }) => boolean |  |  | ExtendCellArea@3.0.0 | 自定义单元格替换之前的方法，可以通过返回 false 阻止替换行为 |  |
| grid-config.fnrConfig.afterReplaceMethod | ({ isAll, findValue, replaceValue, result }) => void |  |  | ExtendCellArea@3.0.0 | 自定义单元格替换之后的方法 |  |
| grid-config.fnrConfig.matchOptions |  |  |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.matchOptions.isRE | boolean | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.matchOptions.isWhole | boolean | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.matchOptions.isSensitive | boolean | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.listOptions |  |  |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.listOptions.formatCellValue | ({ cellValue, item }) => string | true |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.modalOptions |  |  |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.modalOptions.title | string |  |  | ExtendCellArea@3.5.5 | 窗口的标题 |  |
| grid-config.fnrConfig.modalOptions.width | number \| string | 540 |  | ExtendCellArea@3.5.5 | 窗口的宽度 |  |
| grid-config.fnrConfig.modalOptions.minWidth | number \| string | 540 |  | ExtendCellArea@3.5.5 | 窗口的最小宽度 |  |
| grid-config.fnrConfig.modalOptions.height | number \| string | 400 |  | ExtendCellArea@3.5.5 | 窗口的高度 |  |
| grid-config.fnrConfig.modalOptions.minHeight | number \| string | 400 |  | ExtendCellArea@3.5.5 | 窗口的最小高度 |  |
| grid-config.fnrConfig.modalOptions.className | string |  |  | ExtendCellArea@3.5.5 | 设置弹窗的 class |  |
| grid-config.fnrConfig.modalOptions.showZoom | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示窗口最大化和最小化按钮 | ⚠️不建议使用 |
| grid-config.fnrConfig.modalOptions.showMaximize | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示窗口最大化按钮 |  |
| grid-config.fnrConfig.modalOptions.showMinimize | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示窗口最小化按钮 |  |
| grid-config.fnrConfig.modalOptions.mask | boolean | true |  | ExtendCellArea@3.5.5 | 是否显示遮罩层 |  |
| grid-config.fnrConfig.modalOptions.lockView | boolean | true |  | ExtendCellArea@3.5.5 | 是否锁定视图 |  |
| grid-config.fnrConfig.modalOptions.resize | boolean | true |  | ExtendCellArea@3.5.5 | 是否允许手动调整窗口大小 |  |
| grid-config.fnrConfig.modalOptions.maskClosable | boolean | false |  | ExtendCellArea@3.5.5 |  |  |
| grid-config.fnrConfig.modalOptions.escClosable | boolean | true |  | ExtendCellArea@3.5.5 | 是否允许通过 Esc 按键关闭窗口 |  |
| grid-config.mouseConfig | any | 继承 setConfig.table.mouseConfig |  |  |  |  |
| grid-config.mouseConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-config.mouseConfig.selected | boolean | false |  |  | 开启单元格选中功能（只对 edit-config.mode=cell 有效） |  |
| grid-config.mouseConfig.area | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，则开启鼠标左键单元格区域选取功能，非连续的区域，同时按住 鼠标左键 + Ctrl 键，用鼠标逐一选取 |  |
| grid-config.mouseConfig.extension | boolean | true |  | ExtendCellArea@3.0.0 | 只对 area 启用后有效，是否开启区域扩展选取功能，开启后可以通过鼠标左键按住区域内右下角扩展按钮，将区域横向或纵向扩大（支持扩大区域并复制值） |  |
| grid-config.areaConfig | any | 继承 setConfig.table.areaConfig |  | ExtendCellArea@3.0.0 |  |  |
| grid-config.areaConfig.enabled | boolean | false |  | ExtendCellArea@3.14.0 |  |  |
| grid-config.areaConfig.showColumnStatus | boolean | false |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，显示选取单元格所对应列的状态 |  |
| grid-config.areaConfig.showRowStatus | boolean | false |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，显示选取单元格所对应行的状态 |  |
| grid-config.areaConfig.multiple | boolean | false |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，启用多区域选取功能 |  |
| grid-config.areaConfig.overlapMode | string | subtract | subtract,stack | ExtendCellArea@3.15.1 |  |  |
| grid-config.areaConfig.includeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于指定哪些列允许被选取 |  |
| grid-config.areaConfig.excludeFields | string[] |  |  | ExtendCellArea@3.0.0 | 用于排除指定列允许不允许被选取 |  |
| grid-config.areaConfig.selectedMethod | ({ row, column}) => boolean |  |  | ExtendCellArea@3.0.0 | 用于自定义指定单元格是否被选取 |  |
| grid-config.areaConfig.selectCellByHeader | boolean | true |  | ExtendCellArea@3.0.0 | 只对 mouse-config.area 启用后有效，点击列头是否选取当前列的所有单元格 |  |
| grid-config.areaConfig.selectCellToRow | boolean | false |  | ExtendCellArea@3.0.0 | 选择单元格自动选中行 |  |
| grid-config.areaConfig.isFillByCopy | boolean | false |  | ExtendCellArea@3.11.1 |  |  |
| grid-config.areaConfig.extendByCopy | boolean | false |  | ExtendCellArea@3.0.0 |  |  |
| grid-config.areaConfig.extendByCalc | boolean | false |  | ExtendCellArea@3.0.0 |  |  |
| grid-config.areaConfig.extendByDblclickCopy | boolean | false |  | ExtendCellArea@3.15.1 |  |  |
| grid-config.areaConfig.extendByDblclickCalc | boolean | false |  | ExtendCellArea@3.15.1 |  |  |
| grid-config.areaConfig.extendCalcMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => any[][] |  |  | ExtendCellArea@3.0.0 | 只对 extendByCalc 启用后有效，重写单元格扩展区域计算值的方法 |  |
| grid-config.areaConfig.extendSetMethod | ({ cellValue, row, column, rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@3.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，重写单元格扩展区域赋值的方法 |  |
| grid-config.areaConfig.extendDirection | object |  |  | ExtendCellArea@3.2.2 |  |  |
| grid-config.areaConfig.extendDirection.top | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-config.areaConfig.extendDirection.bottom | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-config.areaConfig.extendDirection.left | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-config.areaConfig.extendDirection.right | boolean | true |  | ExtendCellArea@3.2.2 |  |  |
| grid-config.areaConfig.autoClear | boolean | true |  |  | 当点击表格之外，是否自动清除单元格的选取状态 |  |
| grid-config.areaConfig.beforeExtendMethod | ({ rows, cols }) => boolean |  |  | ExtendCellArea@3.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之前的方法，可以通过返回 false 阻止扩展行为 |  |
| grid-config.areaConfig.afterExtendMethod | ({ rows, cols, targetRows, targetCols }) => boolean |  |  | ExtendCellArea@3.0.0 | 只对 mouse-config.extension 启用后有效，扩展区域之后的方法 |  |
| grid-config.areaConfig.beforeExtendSetMethod | ({ rows, cols, targetValues, targetRows, targetCols, extendRows, extendCols, direction }) => boolean |  |  | ExtendCellArea@3.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之前的方法，可以通过返回 false 阻止扩展区域赋值行为 |  |
| grid-config.areaConfig.afterExtendSetMethod | (params: { rows, cols, targetValues, targetRows, targetCols, extendValues, extendRows, extendCols, direction }) => void |  |  | ExtendCellArea@3.0.0 | 只对 extendByCopy 或 extendByCalc 启用后有效，自定义单元格扩展区域赋值之后的方法 |  |
| grid-config.areaConfig.showActionMsg | boolean | true |  | ExtendCellArea@3.8.0 |  |  |
| grid-config.areaConfig.customModalMsg | (params: { type, message, status }) => void |  |  | ExtendCellArea@3.8.0 |  |  |
| grid-config.keyboardConfig | any | 继承 setConfig.table.keyboardConfig |  |  |  |  |
| grid-config.keyboardConfig.enabled | boolean | false |  | 3.25.0 |  |  |
| grid-config.keyboardConfig.isAll | boolean | true |  | ExtendCellArea@3.5.8 | 开启方向键功能 |  |
| grid-config.keyboardConfig.isArrow | boolean | false |  |  | 开启方向键功能 |  |
| grid-config.keyboardConfig.isEsc | boolean | true |  |  | 开启Esc键关闭编辑功能 |  |
| grid-config.keyboardConfig.isDel | boolean | false |  |  | 开启删除键功能，用于 edit-config 编辑模式 |  |
| grid-config.keyboardConfig.isBack | boolean | false |  |  | 开启回退键功能，用于 edit-config 编辑模式或者树形结构回退到上一级节点 |  |
| grid-config.keyboardConfig.isEnter | boolean | false |  |  | 开启回车键功能 |  |
| grid-config.keyboardConfig.isTab | boolean | false |  |  | 开启 Tab 键功能 |  |
| grid-config.keyboardConfig.isShift | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启同时按住方向键以活动区域为起始，向指定方向扩展单元格区域 |  |
| grid-config.keyboardConfig.isEdit | boolean | false |  |  | 开启任意键进入编辑（功能键除外），用于 edit-config.mode 和 column.editRender 编辑模式 |  |
| grid-config.keyboardConfig.isMerge | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启合并和取消合并功能 |  |
| grid-config.keyboardConfig.isClip | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启复制、剪贴、粘贴功能 |  |
| grid-config.keyboardConfig.isFNR | boolean | false |  | ExtendCellArea@3.0.0 | 如果功能被支持，用于 mouse-config.area，开启查找和替换功能 |  |
| grid-config.keyboardConfig.isChecked | boolean | false |  |  | 如果功能被支持，用于 column.type=checkbox\|radio，开启空格键切换复选框或单选框状态功能 |  |
| grid-config.keyboardConfig.arrowCursorLock | boolean | false |  | ExtendCellArea@3.0.0 | 用于 mouse-config.area 与 edit-config.mode=cell，方向键光标锁，开启后处于非聚焦式编辑状态，将支持在编辑状态中通过方向键切换单元格。（切换为聚焦编辑状态，可以按 F2 键或者鼠标左键点击输入框，就可以用方向键左右移动输入框的光标） |  |
| grid-config.keyboardConfig.enterToTab | boolean | false |  |  | 是否将回车键行为改成 Tab 键行为 |  |
| grid-config.keyboardConfig.editMode | string | coverage | coverage, insert | 3.11.18 | 只有 isEdit 有效，编辑模式，支持覆盖式和末端插入式编辑 |  |
| grid-config.keyboardConfig.isLastEnterAppendRow | boolean | false |  | 3.11.18 | 当活动单元格在最后一行时，按回车键自动在尾部追加一行 |  |
| grid-config.keyboardConfig.beforeEnterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 3.11.18 | 只对 isEnter=true 有效，用于回车键执行之前的方法，返回 false 可以阻止默认行为 |  |
| grid-config.keyboardConfig.enterMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 3.11.18 | 只对 isEnter=true 有效，用于重写回车键的方法 |  |
| grid-config.keyboardConfig.isLastTabAppendRow | boolean | false |  | 3.20.0 | 当在最后一行按下Tab键时，自动插入新行 |  |
| grid-config.keyboardConfig.beforeTabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => boolean |  |  | 3.20.0 | 只对 isTab=true 有效，用于Tab键执行之前的方法，返回 false 可以阻止默认行为 |  |
| grid-config.keyboardConfig.tabMethod | ({ row, rowIndex, $rowIndex, _rowIndex, column, columnIndex, $columnIndex, _columnIndex }) => void |  |  | 3.20.0 | 只对 isTab=true 有效，用于重写Tab键的方法 |  |
| grid-config.keyboardConfig.delMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于删除键清空单元格内容方法 |  |
| grid-config.keyboardConfig.backMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isDel=true 有效，用于重写回退键清空单元格内容并激活为编辑状态方法 |  |
| grid-config.keyboardConfig.editMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 只对 isEdit=true 有效，用于重写编辑单元格方法 |  |
| grid-config.keyboardConfig.isUndoRedo | boolean | false |  | 3.21.1 | 是否开启撤销/重做功能 |  |
| grid-config.editConfig | any | 继承 setConfig.table.editConfig |  |  |  |  |
| grid-config.editConfig.trigger | string | click | manual（手动触发方式，只能用于 mode=row）,click（点击触发编辑）,dblclick（双击触发编辑） |  | 触发方式 |  |
| grid-config.editConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.editConfig.mode | string | cell | cell（单元格编辑模式）,row（行编辑模式） |  | 编辑模式 |  |
| grid-config.editConfig.showIcon | boolean | true |  |  | 是否显示列头编辑图标 |  |
| grid-config.editConfig.showStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增与修改状态 |  |
| grid-config.editConfig.showUpdateStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格修改状态 |  |
| grid-config.editConfig.showInsertStatus | boolean | false |  |  | 只对 keep-source 开启有效，是否显示单元格新增状态 |  |
| grid-config.editConfig.showAsterisk | boolean | true |  |  | 是否显示必填字段的红色星号 |  |
| grid-config.editConfig.autoFocus | boolean | true |  | 3.9.0 | 当单元格被激活为编辑状态时，是否自动聚焦，默认 input，可以通过 item-render.autoFocus 指定 |  |
| grid-config.editConfig.autoPos | boolean | true |  | 3.9.0 | 当单元格被激活为编辑状态时，是否自动定位 |  |
| grid-config.editConfig.autoClear | boolean | true |  |  | 当点击表格之外或者非编辑列之后，是否自动清除单元格的激活状态 |  |
| grid-config.editConfig.activeMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 已废弃，请使用 beforeEditMethod | ❌ 已废弃 |
| grid-config.editConfig.beforeEditMethod | ({ row, rowIndex, column, columnIndex }) => boolean |  |  |  | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,不支持异步，支持按键编辑功能 |  |
| grid-config.editConfig.beforeEditAsyncMethod | ({ row, rowIndex, column, columnIndex }) => boolean \| Promise<boolean> |  |  | 3.25.18 | 自定义编辑之前逻辑，该方法的返回值用来决定该单元格是否允许编辑,支持异步，不支持按键编辑功能 |  |
| grid-config.editConfig.afterEditMethod | ({ row, rowIndex, column, columnIndex }) => void |  |  |  | 自定义激活编辑之后逻辑（激活编辑是单元格转为编辑状态之后，并不是指编辑完成） |  |
| grid-config.editConfig.isReuseKeep | boolean | true |  | 3.23.0 |  |  |
| grid-config.editConfig.cache | boolean | true |  | 3.23.0 |  |  |
| grid-config.editConfig.icon | string \| (({}) => JSX) |  |  |  | 自定义可编辑列的状态图标 |  |
| grid-config.editDirtyConfig |  |  |  | 3.20.0 |  |  |
| grid-config.editDirtyConfig.extraFields | string[] |  |  | 3.21.14 |  |  |
| grid-config.editDirtyConfig.includeFields | string[] |  |  |  |  |  |
| grid-config.editDirtyConfig.excludeFields | string[] |  |  |  |  |  |
| grid-config.validConfig | any |  |  |  |  |  |
| grid-config.validConfig.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的单元格 |  |
| grid-config.validConfig.autoClear | boolean | true |  |  | 当点击表格之外或者其他列之后，是否自动清除单元格的校验消息 |  |
| grid-config.validConfig.showMessage | bolean | true |  |  | 已废弃，请使用 showErrorMessage | ❌ 已废弃 |
| grid-config.validConfig.showErrorMessage | bolean | true |  | 3.20.0 | 是否显示错误提示内容 |  |
| grid-config.validConfig.showErrorBackground | bolean | false |  | 3.20.0 | 是否显示错误单元格背景色 |  |
| grid-config.validConfig.msgMode | string | single | single（单个提示），full（全量提示） |  | 校验消息提示方式 |  |
| grid-config.validConfig.theme | string | bright | simple（简化样式），bright（高亮样式） | 3.10.7 | 提示消息主题样式 |  |
| grid-config.validConfig.maxWidth | string \| number | 320 |  |  | 校验提示框的最大宽度 | ⚠️不建议使用 |
| grid-config.validConfig.className | string \| ((params) => {}) |  |  |  | 给校验提示框附加 calss |  |
| grid-config.editRules | { [field: string]: VxeTableDefines.ValidatorRule[] } |  |  |  |  |  |
| grid-config.editRules.field | string |  |  | 3.20.0 |  |  |
| grid-config.editRules.required | boolean | false |  |  | 是否必填 |  |
| grid-config.editRules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| grid-config.editRules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| grid-config.editRules.type | string | string | number, string, array |  | 数据校验的类型 |  |
| grid-config.editRules.pattern | RegExp \| string |  |  |  | 正则校验 |  |
| grid-config.editRules.validator | ({ cellValue, rule, rules, row, rowIndex，column, columnIndex }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| grid-config.editRules.message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| grid-config.editRules.trigger | string |  | blur,change,manual |  | 触发校验方式（如果为空，则正常校验；如果为manual，则永远不会被自动触发；除非明确知道自定义目标的触发方式，否则设置后将导致不会被触发） | ⚠️不建议使用 |
| grid-config.editRules.maxWidth | number | 320 |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） | ⚠️不建议使用 |
| grid-config.emptyText | string |  |  |  |  |  |
| grid-config.emptyRender | any | 继承 setConfig.table.emptyRender |  |  |  |  |
| grid-config.emptyRender.name | string |  |  |  | 渲染器名称 |  |
| grid-config.undoRedoHistoryConfig | any | 继承 setConfig.table.undoRedoHistoryConfig |  | 3.21.1 | 撤销/恢复历史配置项 |  |
| grid-config.undoRedoHistoryConfig.stackSize | number | 50 |  |  | 撤销栈的最大步数，最多保留多少步‌撤销操作 |  |
| grid-config.loadingConfig | any | 继承 setConfig.table.loadingConfig |  |  | 加载中配置项 |  |
| grid-config.loadingConfig.icon | string |  |  |  | 显示图标 |  |
| grid-config.loadingConfig.text | string |  |  |  | 显示文字 |  |
| grid-config.customConfig | any | 继承 setConfig.table.customConfig |  |  |  |  |
| grid-config.customConfig.enabled | boolean |  |  | 3.11.19 | 是否启用 |  |
| grid-config.customConfig.storage | boolean |  |  |  | 是否启用 localStorage 本地保存，会将列操作状态保留在本地（需要有 id） |  |
| grid-config.customConfig.storeDriver | string |  | indexedDB,localStorage | 3.25.12 | 本地保存支持 indexedDB 和 localStorage，如果设置为 indexedDB，当运行环境不支持 indexedDB 时会自动降为 localStorage 模式 |  |
| grid-config.customConfig.storeOptions | any |  |  | 3.15.40 | 只对 storage 有效，配置缓存项 |  |
| grid-config.customConfig.storeOptions.visible | boolean | true |  |  | 启用显示/隐藏列状态缓存 |  |
| grid-config.customConfig.storeOptions.resizable | boolean | true |  |  | 启用列宽状态缓存 |  |
| grid-config.customConfig.storeOptions.sort | boolean | true |  |  | 启用列顺序缓存 |  |
| grid-config.customConfig.storeOptions.fixed | boolean | true |  |  | 启用冻结列状态缓存 |  |
| grid-config.customConfig.storeOptions.align | boolean | true |  | 3.21.23 |  |  |
| grid-config.customConfig.storeOptions.headerAlign | boolean | 默认继承 align |  | 3.21.23 |  |  |
| grid-config.customConfig.storeOptions.footerAlign | boolean | 默认继承 align |  | 3.21.23 |  |  |
| grid-config.customConfig.storeOptions.aggGroup | boolean | false |  | ExtendPivotTable@3.0.0 | 启用数据聚合分组 |  |
| grid-config.customConfig.storeOptions.aggFunc | boolean | false |  | ExtendPivotTable@3.0.0 | 启用数据聚合函数 |  |
| grid-config.customConfig.mode | string | default | default,modal,drawer |  | 操作模式，default默认模式；modal 窗口模式（只对 trigger=click 有效）；drawer 抽屉模式（只对 trigger=click 有效） |  |
| grid-config.customConfig.trigger | string | click | manual,click,hover |  | 触发方式 | ⚠️不建议使用 |
| grid-config.customConfig.immediate | boolean | false |  |  | 列勾选之后是否实时同步 |  |
| grid-config.customConfig.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |  |
| grid-config.customConfig.icon | string |  |  |  | 自定义图标 |  |
| grid-config.customConfig.showSortDragButton | boolean | true |  | 3.21.1 |  |  |
| grid-config.customConfig.showSortMoveButton | boolean | false |  | 3.21.1 |  |  |
| grid-config.customConfig.showSortPutButton | boolean | false |  | 3.21.1 |  |  |
| grid-config.customConfig.allowVisible | boolean | true |  |  | 是否允许个性化列显示与隐藏 |  |
| grid-config.customConfig.allowFixed | boolean | true |  |  | 是否允许自定义冻结列 |  |
| grid-config.customConfig.allowSort | boolean | true |  |  | 是否允许自定义排序 |  |
| grid-config.customConfig.allowResizable | boolean | true |  |  | 是否允许自定义调整列宽 |  |
| grid-config.customConfig.allowAlign | boolean | true |  | 3.21.23 |  |  |
| grid-config.customConfig.allowHeaderAlign | boolean | false |  | 3.21.23 |  |  |
| grid-config.customConfig.allowFooterAlign | boolean | false |  | 3.21.23 |  |  |
| grid-config.customConfig.allowGroup | boolean | false |  | ExtendPivotTable@3.0.0 | 是否允许自定义调整聚合数据 |  |
| grid-config.customConfig.allowValues | boolean | false |  | ExtendPivotTable@3.0.0 | 是否允许自定义调整聚合函数 |  |
| grid-config.customConfig.autoAggGroupValues | boolean | false |  | ExtendPivotTable@3.0.0 | 当拖拽数据分组或聚合列时，自动更新列可视状态 |  |
| grid-config.customConfig.restoreStore | (params: {id, type, storeData}) => Promise<storeData> |  |  |  | 只对 storage 有效，用于重写默认的恢复自定义配置逻辑，比如需要将服务器保持的个性化信息恢复到本地时可能会用到 |  |
| grid-config.customConfig.updateStore | (params: {id, type, storeData}) => Promise<any> |  |  |  | 只对 storage 有效，重写默认的保存方法，比如需要将个性化列信息保持到服务器时可能会用到 |  |
| grid-config.customConfig.placement | string | topRight | left, right, topLeft, topRight, bottomLeft, bottomRight |  | 设置自定义弹窗面板的位置 |  |
| grid-config.customConfig.confirmButtonText | string | 确定 |  |  | 确定按钮的文本内容 |  |
| grid-config.customConfig.resetButtonText | string | 重置 |  |  | 重置按钮的文本内容 |  |
| grid-config.customConfig.checkMethod | ({ column }) => boolean |  |  |  | 个性化列是否允许选中的方法，该方法的返回值用来决定这一列的 checkbox 是否可以选中 |  |
| grid-config.customConfig.visibleMethod | ({ column }) => boolean |  |  |  | 个性化列是否的方法，该方法的返回值用来决定这一列是否显示 |  |
| grid-config.customConfig.popupOptions |  |  |  | 3.20.0 |  |  |
| grid-config.customConfig.popupOptions.transfer | boolean | false |  | 3.20.11 |  |  |
| grid-config.customConfig.popupOptions.mode | string | auto | auto,inside,outside |  |  |  |
| grid-config.customConfig.popupOptions.minWidth | number \| string |  |  | 3.21.23 |  |  |
| grid-config.customConfig.popupOptions.maxWidth | number \| string |  |  | 3.21.23 |  |  |
| grid-config.customConfig.popupOptions.maxHeight | number \| string |  |  |  |  |  |
| grid-config.customConfig.modalOptions | object |  |  |  | 只对 mode=modal 有效，设置弹窗的参数 |  |
| grid-config.customConfig.modalOptions.title | string |  |  |  | 窗口的标题 |  |
| grid-config.customConfig.modalOptions.width | number \| string | 50% |  |  | 窗口的宽度 |  |
| grid-config.customConfig.modalOptions.minWidth | number \| string |  |  |  | 窗口的最小宽度 |  |
| grid-config.customConfig.modalOptions.height | number \| string | 50% |  |  | 窗口的高度 |  |
| grid-config.customConfig.modalOptions.minHeight | number \| string |  |  |  | 窗口的最小高度 |  |
| grid-config.customConfig.modalOptions.className | string |  |  |  | 设置弹窗的 class |  |
| grid-config.customConfig.modalOptions.showZoom | boolean | true |  |  | 是否显示窗口最大化和最小化按钮 | ⚠️不建议使用 |
| grid-config.customConfig.modalOptions.showMaximize | boolean | true |  |  | 是否显示窗口最大化按钮 |  |
| grid-config.customConfig.modalOptions.showMinimize | boolean | true |  |  | 是否显示窗口最小化按钮 |  |
| grid-config.customConfig.modalOptions.mask | boolean | true |  |  | 是否显示遮罩层 |  |
| grid-config.customConfig.modalOptions.lockView | boolean | true |  |  | 是否锁定视图 |  |
| grid-config.customConfig.modalOptions.resize | boolean | true |  |  | 是否允许手动调整窗口大小 |  |
| grid-config.customConfig.modalOptions.maskClosable | boolean | false |  |  |  |  |
| grid-config.customConfig.modalOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭窗口 |  |
| grid-config.customConfig.modalOptions.transfer | boolean | false |  | 3.21.23 |  |  |
| grid-config.customConfig.drawerOptions | object |  |  |  | 只对 mode=drawer 有效，设置抽屉的参数 |  |
| grid-config.customConfig.drawerOptions.title | string |  |  |  | 抽屉的标题 |  |
| grid-config.customConfig.drawerOptions.width | number \| string | 50% |  |  | 抽屉的宽度 |  |
| grid-config.customConfig.drawerOptions.height | number \| string | 50% |  |  | 抽屉的高度 |  |
| grid-config.customConfig.drawerOptions.className | string |  |  |  | 设置抽屉的 class |  |
| grid-config.customConfig.drawerOptions.mask | boolean | true |  | 3.11.21 | 是否显示遮罩层 |  |
| grid-config.customConfig.drawerOptions.lockView | boolean | true |  | 3.11.21 | 是否锁定视图 |  |
| grid-config.customConfig.drawerOptions.resize | boolean | true |  | 3.11.21 | 是否允许手动调整抽屉大小 |  |
| grid-config.customConfig.drawerOptions.maskClosable | boolean | false |  | 3.11.21 |  |  |
| grid-config.customConfig.drawerOptions.escClosable | boolean | true |  |  | 是否允许通过 Esc 按键关闭抽屉 |  |
| grid-config.customConfig.drawerOptions.transfer | boolean | false |  | 3.21.23 |  |  |
| grid-config.customConfig.slots |  |  |  | 3.10.4 |  |  |
| grid-config.customConfig.slots.top |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-config.customConfig.slots.bottom |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-config.customConfig.slots.header |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-config.customConfig.slots.footer |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-config.customConfig.slots.default |  | { columns, isCustomStatus, isAllChecked, isAllIndeterminate } |  |  |  |  |
| grid-config.scrollX | any | 继承 setConfig.table.scrollX |  |  | 横向滚动配置 | ❌ 已废弃 |
| grid-config.scrollX.enabled | boolean | false |  |  | 是否启用 |  |
| grid-config.scrollX.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| grid-config.scrollX.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |  |
| grid-config.scrollX.immediate | boolean | false |  | 3.11.6 |  |  |
| grid-config.scrollX.scrollToLeftOnChange | boolean | false |  |  | 当数据源被更改时，自动将横向滚动条滚动到左侧 |  |
| grid-config.scrollX.threshold | number | 1 |  | 3.10.10 | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |  |
| grid-config.scrollY | any | 继承 setConfig.table.scrollY |  |  | 纵向滚动配置 | ❌ 已废弃 |
| grid-config.scrollY.enabled | boolean | false |  |  | 是否启用 | ❌ 已废弃 |
| grid-config.scrollY.mode | string | default | default,scroll,wheel |  | 滚动模式 | ❌ 已废弃 |
| grid-config.scrollY.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false | ❌ 已废弃 |
| grid-config.scrollY.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） | ❌ 已废弃 |
| grid-config.scrollY.immediate | boolean | false |  | 3.11.6 |  | ❌ 已废弃 |
| grid-config.scrollY.scrollToTopOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到顶部 | ❌ 已废弃 |
| grid-config.scrollY.threshold | number | 1 |  | 3.10.10 | 滚动到边界触发的阈值会触发 scroll-boundary 事件 | ❌ 已废弃 |
| grid-config.virtualXConfig | any | 继承 setConfig.table.virtualXConfig |  | 3.12.10 | 横向滚动配置 |  |
| grid-config.virtualXConfig.enabled | boolean | false |  |  | 是否启用 |  |
| grid-config.virtualXConfig.gt | number | 24 |  |  | 指定大于指定列时自动启动横向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| grid-config.virtualXConfig.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |  |
| grid-config.virtualXConfig.immediate | boolean | false |  |  |  |  |
| grid-config.virtualXConfig.scrollToLeftOnChange | boolean | false |  |  | 当数据源被更改时，自动将横向滚动条滚动到左侧 |  |
| grid-config.virtualXConfig.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |  |
| grid-config.virtualYConfig | any | 继承 setConfig.table.virtualYConfig |  | 3.12.10 | 纵向滚动配置 |  |
| grid-config.virtualYConfig.enabled | boolean | false |  |  | 是否启用 |  |
| grid-config.virtualYConfig.gt | number | 100 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false |  |
| grid-config.virtualYConfig.oSize | number | 0 |  |  | 指定每次渲染的数据偏移量，偏移量越大渲染次数就越少，但每次渲染耗时就越久（对于古老IE浏览器可以稍微设置大一点，减低渲染次数） |  |
| grid-config.virtualYConfig.immediate | boolean | false |  |  |  |  |
| grid-config.virtualYConfig.scrollToTopOnChange | boolean | false |  |  | 当数据源被更改时，自动将纵向滚动条滚动到顶部 |  |
| grid-config.virtualYConfig.threshold | number | 1 |  |  | 滚动到边界触发的阈值会触发 scroll-boundary 事件 |  |
| grid-config.virtualYConfig.mode | string | default | default,scroll,wheel | 3.6.6 |  |  |
| grid-config.useScrollbar | boolean | false |  | 3.25.0 |  |  |
| grid-config.scrollbarConfig | any | 继承 setConfig.table.scrollbarConfig |  | 3.12.10 | 滚动条配置 |  |
| grid-config.scrollbarConfig.width | number |  |  |  | 滚动条宽度 |  |
| grid-config.scrollbarConfig.height | number |  |  |  | 滚动条高度 |  |
| grid-config.scrollbarConfig.padding | boolean | false |  | 3.25.0 |  |  |
| grid-config.scrollbarConfig.autoHide | boolean | false |  | 3.25.0 |  |  |
| grid-config.scrollbarConfig.fluentOverlay | boolean | false |  | 3.25.1 |  |  |
| grid-config.scrollbarConfig.visible | boolean | true |  | 3.25.0 |  |  |
| grid-config.scrollbarConfig.overscrollBehavior | string |  | contain,none | 3.19.0 |  |  |
| grid-config.scrollbarConfig.x | number |  |  |  | 横向滚动条 | ❌ 已废弃 |
| grid-config.scrollbarConfig.x.position | string | bottom | top,bottom |  | 滚动条显示位置 | ❌ 已废弃 |
| grid-config.scrollbarConfig.x.visible | boolean | true |  | 3.18.1 |  | ❌ 已废弃 |
| grid-config.scrollbarConfig.x.overscrollBehavior | string |  | contain,none | 3.19.0 |  | ❌ 已废弃 |
| grid-config.scrollbarConfig.xConfig | number |  |  |  | 横向滚动条 |  |
| grid-config.scrollbarConfig.xConfig.height | number |  |  |  |  |  |
| grid-config.scrollbarConfig.xConfig.position | string | bottom | top,bottom |  | 滚动条显示位置 |  |
| grid-config.scrollbarConfig.xConfig.visible | boolean | true |  | 3.18.1 |  |  |
| grid-config.scrollbarConfig.xConfig.autoHide | boolean | false |  | 3.25.0 |  |  |
| grid-config.scrollbarConfig.y | number | bottom | top,bottom |  | 纵向滚动条 | ❌ 已废弃 |
| grid-config.scrollbarConfig.y.position | string | right | left,right |  | 滚动条显示位置 | ❌ 已废弃 |
| grid-config.scrollbarConfig.y.visible | boolean | true |  | 3.18.1 |  | ❌ 已废弃 |
| grid-config.scrollbarConfig.y.overscrollBehavior | string |  | contain,none | 3.19.0 |  | ❌ 已废弃 |
| grid-config.scrollbarConfig.yConfig | number | bottom | top,bottom |  | 纵向滚动条 |  |
| grid-config.scrollbarConfig.yConfig.position | string | right | left,right |  | 滚动条显示位置 |  |
| grid-config.scrollbarConfig.yConfig.visible | boolean | true |  | 3.18.1 |  |  |
| grid-config.scrollbarConfig.yConfig.autoHide | boolean | false |  | 3.25.0 |  |  |
| grid-config.rendererConfig |  |  |  | 3.24.0 |  |  |
| grid-config.params | any |  |  |  |  |  |
| grid-config.formConfig | any | 继承 setConfig.grid.formConfig |  |  |  |  |
| grid-config.formConfig.data | any |  |  |  |  |  |
| grid-config.formConfig.loading | boolean | false |  |  |  |  |
| grid-config.formConfig.span | string \| number |  |  |  |  |  |
| grid-config.formConfig.align | string |  |  |  |  |  |
| grid-config.formConfig.verticalAlign | string |  | center | 3.1.0 |  |  |
| grid-config.formConfig.border | boolean | false |  | 3.1.0 |  |  |
| grid-config.formConfig.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-config.formConfig.titleBackground | boolean | false |  | 3.1.0 |  |  |
| grid-config.formConfig.titleAlign | string |  |  |  |  |  |
| grid-config.formConfig.titleWidth | string \| number |  | auto,px,% |  |  |  |
| grid-config.formConfig.titleColon | boolean | 默认 false，继承 setConfig.form.titleColon |  |  |  |  |
| grid-config.formConfig.titleAsterisk | boolean | 默认 true，继承 setConfig.form.titleAsterisk |  |  |  |  |
| grid-config.formConfig.titleOverflow | string \| boolean |  | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.formConfig.padding | boolean | 默认 true，继承 setConfig.form.padding |  |  |  |  |
| grid-config.formConfig.vertical | boolean | false |  |  | 所有项使用垂直布局 |  |
| grid-config.formConfig.className | string, ({ data }) => string |  |  |  | 给表单附加 className |  |
| grid-config.formConfig.readonly | boolean | false |  |  | 将表单设置为只读状态，同时校验功能失效，被支持的组件将全部自动继承只读状态 |  |
| grid-config.formConfig.disabled | boolean | false |  |  | 将表单设置为禁用状态，同时支持校验功能，被支持的组件将全部自动继承禁用状态 |  |
| grid-config.formConfig.collapseStatus | boolean | true |  |  | v-model 绑定值，折叠状态 |  |
| grid-config.formConfig.customLayout | boolean | 默认 false，继承 setConfig.form.customLayout |  |  | 是否使用自定义布局 |  |
| grid-config.formConfig.rules | { [field: string]: VxeFormDefines.FormRule[] } |  |  |  |  |  |
| grid-config.formConfig.rules.field | string |  |  | 3.12.15 |  |  |
| grid-config.formConfig.rules.required | boolean | false |  |  | 是否必填 |  |
| grid-config.formConfig.rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| grid-config.formConfig.rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| grid-config.formConfig.rules.type | string | string | number \| string |  | 数据校验的类型 |  |
| grid-config.formConfig.rules.pattern | RegExp \| string |  |  |  | 正则校验 |  |
| grid-config.formConfig.rules.validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| grid-config.formConfig.rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| grid-config.formConfig.rules.trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| grid-config.formConfig.rules.maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| grid-config.formConfig.preventSubmit | boolean | false |  |  | 是否禁用默认的回车提交方式，禁用后配合 validate() 方法可以更加自由的控制提交逻辑 |  |
| grid-config.formConfig.validConfig | any |  |  |  | 检验配置项 |  |
| grid-config.formConfig.validConfig.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的项 |  |
| grid-config.formConfig.validConfig.theme | string | bright | simple（简化样式），bright（高亮样式） | 3.3.5 | 提示消息主题样式 |  |
| grid-config.formConfig.validConfig.showMessage | boolean | true |  |  | 已废弃，请使用 showErrorMessage | ❌ 已废弃 |
| grid-config.formConfig.validConfig.showErrorMessage | boolean | true |  | 3.9.28 |  |  |
| grid-config.formConfig.validConfig.showErrorBackground | bolean | false |  | 3.11.28 | 是否显示错误单元格背景色 |  |
| grid-config.formConfig.validConfig.showErrorIcon | boolean | false |  | 3.9.28 |  |  |
| grid-config.formConfig.validConfig.errorIcon | string |  |  | 3.9.28 |  |  |
| grid-config.formConfig.collapseConfig | any |  |  | 3.1.33 |  |  |
| grid-config.formConfig.collapseConfig.foldIcon | string |  |  |  |  |  |
| grid-config.formConfig.collapseConfig.unfoldIcon | string |  |  |  |  |  |
| grid-config.formConfig.collapseConfig.foldButtonText | string |  |  |  |  |  |
| grid-config.formConfig.collapseConfig.unfoldButtonText | string |  |  |  |  |  |
| grid-config.formConfig.params | any |  |  | 3.6.45 |  |  |
| grid-config.formConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.formConfig.items | any[] |  |  |  | 项配置 |  |
| grid-config.formConfig.items[].field | string |  |  |  |  |  |
| grid-config.formConfig.items[].title | string |  |  |  |  |  |
| grid-config.formConfig.items[].permissionCode | string |  |  | 3.21.20 |  |  |
| grid-config.formConfig.items[].span | string \| number |  |  |  |  |  |
| grid-config.formConfig.items[].align | string |  |  |  |  |  |
| grid-config.formConfig.items[].verticalAlign | string |  | center | 3.1.0 |  |  |
| grid-config.formConfig.items[].titleBackground | boolean | false |  | 3.1.0 |  |  |
| grid-config.formConfig.items[].titleAlign | string |  |  |  |  |  |
| grid-config.formConfig.items[].titleWidth | string \| number |  | auto,px,% |  |  |  |
| grid-config.formConfig.items[].titleColon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |  |
| grid-config.formConfig.items[].titleAsterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |  |
| grid-config.formConfig.items[].titleOverflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| grid-config.formConfig.items[].showTitle | boolean | true |  |  | 是否显示标题 |  |
| grid-config.formConfig.items[].padding | boolean | 继承 form.padding |  |  |  |  |
| grid-config.formConfig.items[].vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |  |
| grid-config.formConfig.items[].className | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |  |
| grid-config.formConfig.items[].contentClassName | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |  |
| grid-config.formConfig.items[].contentStyle | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |  |
| grid-config.formConfig.items[].visible | boolean | true |  |  |  |  |
| grid-config.formConfig.items[].visibleMethod | ({ data }) => boolean |  |  |  |  |  |
| grid-config.formConfig.items[].folding | boolean | false |  |  |  |  |
| grid-config.formConfig.items[].collapseNode | boolean | false |  |  |  |  |
| grid-config.formConfig.items[].titlePrefix | any |  |  |  |  |  |
| grid-config.formConfig.items[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| grid-config.formConfig.items[].titlePrefix.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| grid-config.formConfig.items[].titlePrefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| grid-config.formConfig.items[].titlePrefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| grid-config.formConfig.items[].titlePrefix.icon | string |  |  |  | 自定义图标 |  |
| grid-config.formConfig.items[].titlePrefix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |  |
| grid-config.formConfig.items[].titleSuffix | any |  |  |  |  |  |
| grid-config.formConfig.items[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| grid-config.formConfig.items[].titleSuffix.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| grid-config.formConfig.items[].titleSuffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| grid-config.formConfig.items[].titleSuffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| grid-config.formConfig.items[].titleSuffix.icon | string |  |  |  | 自定义图标 |  |
| grid-config.formConfig.items[].titleSuffix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |  |
| grid-config.formConfig.items[].resetValue | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 |  |  |
| grid-config.formConfig.items[].formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 |  |  |
| grid-config.formConfig.items[].itemRender | any |  |  |  |  |  |
| grid-config.formConfig.items[].itemRender.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |  |
| grid-config.formConfig.items[].itemRender.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.formConfig.items[].itemRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| grid-config.formConfig.items[].itemRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |  |
| grid-config.formConfig.items[].itemRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |  |
| grid-config.formConfig.items[].itemRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |  |
| grid-config.formConfig.items[].itemRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |  |
| grid-config.formConfig.items[].itemRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| grid-config.formConfig.items[].itemRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| grid-config.formConfig.items[].itemRender.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值 |  |
| grid-config.formConfig.items[].itemRender.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时触发提交 |  |
| grid-config.formConfig.items[].rules | array |  |  | 3.14.22 |  |  |
| grid-config.formConfig.items[].rules[].field | string |  |  |  |  |  |
| grid-config.formConfig.items[].rules[].required | boolean | false |  |  | 是否必填 |  |
| grid-config.formConfig.items[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| grid-config.formConfig.items[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| grid-config.formConfig.items[].rules[].type | string | string | number \| string |  | 数据校验的类型 |  |
| grid-config.formConfig.items[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |  |
| grid-config.formConfig.items[].rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| grid-config.formConfig.items[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| grid-config.formConfig.items[].rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| grid-config.formConfig.items[].rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| grid-config.formConfig.items[].params | any |  |  | 3.6.45 |  |  |
| grid-config.formConfig.items[].slots |  |  |  |  |  |  |
| grid-config.formConfig.items[].slots.default | string, ((params) => JSX) | { data, field } |  |  | 自定义表单项 |  |
| grid-config.formConfig.items[].slots.title | string, ((params) => JSX) | { data, field } |  |  | 自定义标题 |  |
| grid-config.formConfig.items[].slots.prefix | string, ((params) => JSX) | { data, field } |  | 3.7.19 |  |  |
| grid-config.formConfig.items[].slots.suffix | string, ((params) => JSX) | { data, field } |  | 3.7.19 |  |  |
| grid-config.formConfig.items[].slots.extra | string, ((params) => JSX) | { data, field } |  |  | 自定义标题右侧 | ❌ 已废弃 |
| grid-config.toolbarConfig | any | 继承 setConfig.grid.toolbarConfig |  |  |  |  |
| grid-config.toolbarConfig.size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-config.toolbarConfig.loading | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.className | string \| (({}) => string) |  |  |  | 给工具栏 className |  |
| grid-config.toolbarConfig.import | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.importOptions | object | 默认继承 setConfig.toolbar.importOptions |  | 3.15.41 |  |  |
| grid-config.toolbarConfig.importOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-config.toolbarConfig.export | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.exportOptions | object | 默认继承 setConfig.toolbar.exportOptions |  | 3.15.41 |  |  |
| grid-config.toolbarConfig.exportOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-config.toolbarConfig.print | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.printOptions | boolean \| object | 默认继承 setConfig.toolbar.printOptions |  |  |  |  |
| grid-config.toolbarConfig.printOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-config.toolbarConfig.refresh | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.refreshOptions | object | 默认继承 setConfig.toolbar.refreshOptions |  |  |  |  |
| grid-config.toolbarConfig.refreshOptions.queryMethod | () => Promise<any> |  |  |  | 查询的方法 |  |
| grid-config.toolbarConfig.refreshOptions.query | () => Promise<any> |  |  |  | 查询的方法 | ❌ 已废弃 |
| grid-config.toolbarConfig.refreshOptions.code | string | reload | query,reload |  | 刷新方式，query仅查询，reload重置并查询 |  |
| grid-config.toolbarConfig.refreshOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-config.toolbarConfig.refreshOptions.iconLoading | string |  |  |  | 自定义加载中图标 |  |
| grid-config.toolbarConfig.custom | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.customOptions | object | 默认继承 setConfig.toolbar.customOptions |  |  |  |  |
| grid-config.toolbarConfig.customOptions.trigger | string | click | manual,click,hover |  | 触发方式 |  |
| grid-config.toolbarConfig.customOptions.immediate | boolean | false |  |  | 列勾选之后是否实时同步 |  |
| grid-config.toolbarConfig.customOptions.isFooter | boolean | true |  |  | 已废弃，请使用 showFooter | ❌ 已废弃 |
| grid-config.toolbarConfig.customOptions.showFooter | boolean | true |  |  | 是否显示底部操作按钮 |  |
| grid-config.toolbarConfig.customOptions.icon | string |  |  |  | 自定义图标 |  |
| grid-config.toolbarConfig.customOptions.allowFixed | boolean | true |  |  | 是否允许自定义冻结列 |  |
| grid-config.toolbarConfig.customOptions.confirmButtonText | string | 确定 |  |  | 确定按钮的文本内容 |  |
| grid-config.toolbarConfig.customOptions.resetButtonText | string | 重置 |  |  | 重置按钮的文本内容 |  |
| grid-config.toolbarConfig.buttons | any[] | 默认继承 setConfig.toolbar.buttons |  |  | 左侧按钮列表 |  |
| grid-config.toolbarConfig.buttons[].content | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-config.toolbarConfig.buttons[].title | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].type | string |  | submit,reset |  |  |  |
| grid-config.toolbarConfig.buttons[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-config.toolbarConfig.buttons[].name | string \| number |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.buttons[].iconRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].iconRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].iconRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.buttons[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.buttons[].prefixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.buttons[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.buttons[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.buttons[].suffixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.buttons[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-config.toolbarConfig.buttons[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-config.toolbarConfig.buttons[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.buttons[].disabled | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].permissionCode | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-config.toolbarConfig.buttons[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-config.toolbarConfig.buttons[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].loading | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-config.toolbarConfig.buttons[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-config.toolbarConfig.buttons[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-config.toolbarConfig.buttons[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-config.toolbarConfig.buttons[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-config.toolbarConfig.buttons[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-config.toolbarConfig.buttons[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.buttons[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.buttons[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].code | string |  |  |  | 指令编码 |  |
| grid-config.toolbarConfig.buttons[].code.reload |  |  |  |  | 刷新数据并清除所有状态；触发 ajax.query 方法 |  |
| grid-config.toolbarConfig.buttons[].code.query |  |  |  |  | 刷新数据；会自动触发 ajax.query 方法 |  |
| grid-config.toolbarConfig.buttons[].code.insert |  |  |  |  | 新增数据 |  |
| grid-config.toolbarConfig.buttons[].code.insert_edit |  |  |  |  | 新增数据并且默认激活第一个可编辑的单元格 |  |
| grid-config.toolbarConfig.buttons[].code.mark_cancel |  |  |  |  | 将选中的数据标记或取消删除 |  |
| grid-config.toolbarConfig.buttons[].code.delete |  |  |  |  | 删除选中行；会自动触发 ajax.delete 方法 |  |
| grid-config.toolbarConfig.buttons[].code.remove |  |  |  |  | 移除选中行 |  |
| grid-config.toolbarConfig.buttons[].code.save |  |  |  |  | 保存数据；会自动触发 ajax.save 方法，并且在 Promise 完成之后重新触发 ajax.query 方法 |  |
| grid-config.toolbarConfig.buttons[].code.import |  |  |  |  | 直接导入 |  |
| grid-config.toolbarConfig.buttons[].code.open_import |  |  |  |  | 高级导入 |  |
| grid-config.toolbarConfig.buttons[].code.export |  |  |  |  | 直接导出 |  |
| grid-config.toolbarConfig.buttons[].code.open_export |  |  |  |  | 高级导出 |  |
| grid-config.toolbarConfig.buttons[].code.reset_custom |  |  |  |  | 重置个性化数据（显示/隐藏列、列宽拖动状态） |  |
| grid-config.toolbarConfig.buttons[].dropdowns | any[] |  |  |  | 下拉按钮列表 |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].content | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].title | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].type | string |  | submit,reset |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].name | string \| number |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].iconRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].iconRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].iconRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].disabled | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].permissionCode | string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].dropdowns[].loading | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].dropdowns[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].dropdowns[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.buttons[].dropdowns[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.buttons[].dropdowns[].code | string |  |  |  | 按钮编码 |  |
| grid-config.toolbarConfig.tools | any[] | 默认继承 setConfig.toolbar.tools |  |  | 右侧工具列表 |  |
| grid-config.toolbarConfig.tools[].content | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-config.toolbarConfig.tools[].title | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].type | string |  | submit,reset |  |  |  |
| grid-config.toolbarConfig.tools[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-config.toolbarConfig.tools[].name | string \| number |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.tools[].iconRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].iconRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].iconRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.tools[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.tools[].prefixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].prefixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].prefixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.tools[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.tools[].prefixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.tools[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.tools[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.tools[].suffixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].suffixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].suffixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.tools[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.tools[].suffixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.tools[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-config.toolbarConfig.tools[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-config.toolbarConfig.tools[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.tools[].disabled | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].permissionCode | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-config.toolbarConfig.tools[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-config.toolbarConfig.tools[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].loading | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-config.toolbarConfig.tools[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-config.toolbarConfig.tools[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-config.toolbarConfig.tools[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-config.toolbarConfig.tools[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-config.toolbarConfig.tools[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-config.toolbarConfig.tools[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.tools[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.tools[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].code | string |  |  |  | 指令编码 |  |
| grid-config.toolbarConfig.tools[].code.print | string |  |  | 3.15.41 | 打印 |  |
| grid-config.toolbarConfig.tools[].code.custom | string |  |  | 3.15.41 | 个性化列 |  |
| grid-config.toolbarConfig.tools[].code.export | string |  |  | 3.15.41 | 导出 |  |
| grid-config.toolbarConfig.tools[].code.open_export | string |  |  | 3.15.41 | 高级导出 |  |
| grid-config.toolbarConfig.tools[].code.import | string |  |  | 3.15.41 | 导入 |  |
| grid-config.toolbarConfig.tools[].code.open_import | string |  |  | 3.15.41 | 高级导入 |  |
| grid-config.toolbarConfig.tools[].code.refresh | string |  |  | 3.15.41 | 刷新 |  |
| grid-config.toolbarConfig.tools[].dropdowns | any[] |  |  |  | 下拉按钮列表 |  |
| grid-config.toolbarConfig.tools[].dropdowns[].content | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].mode | string | 默认 button，继承 button-group.mode | text,button |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].title | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].type | string |  | submit,reset |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].name | string \| number |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].iconRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].iconRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].iconRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].iconRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].prefixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixIcon | string |  |  | 3.6.42 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixRender |  |  |  | 3.7.4 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixRender.name | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixRender.props |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixRender.events |  |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixTooltip |  |  |  | 3.9.16 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixTooltip.icon | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixTooltip.iconStatus | string |  | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixTooltip.content | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixTooltip.theme | string | dark | light,dark |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixTooltip.enterable | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].suffixTooltip.useHTML | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].round | boolean | 默认 false，继承 button-group.round |  |  | 圆角边框 |  |
| grid-config.toolbarConfig.tools[].dropdowns[].circle | boolean | 默认 false，继承 button-group.circle |  |  | 圆角按钮 |  |
| grid-config.toolbarConfig.tools[].dropdowns[].status | string | 继承 button-group.status | primary, success, info, warning, error |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].disabled | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].permissionCode | string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].permissionMethod | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].routerLink | {name,query,params} |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].className | string \| (({}) => string) |  |  |  | 给展示容器附加 className |  |
| grid-config.toolbarConfig.tools[].dropdowns[].popupClassName | string \| (({}) => string) |  |  |  | 给下拉容器附加 className | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].dropdowns[].loading | boolean | false |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].placement | string | bottom | top, bottom |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].dropdowns[].destroyOnClose | boolean | false |  |  | 在下拉容器关闭时销毁内容 |  |
| grid-config.toolbarConfig.tools[].dropdowns[].trigger | string | hover | manual,hover,click |  | 触发方式 |  |
| grid-config.toolbarConfig.tools[].dropdowns[].zIndex | number |  |  | 3.9.21 |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].dropdowns[].popupConfig |  |  |  | 3.12.0 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].popupConfig.placement | string | bottom | top, bottom |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].popupConfig.zIndex | number, string |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].popupConfig.transfer | boolean |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].popupConfig.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].popupConfig.className | string \| (({}) => string) |  |  |  |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].showDropdownIcon | boolean | true |  | 3.11.31 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].dropdownOpenIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].dropdownCloseIcon | string |  |  | 3.18.3 |  |  |
| grid-config.toolbarConfig.tools[].dropdowns[].transfer | boolean | 默认 false，继承 setConfig.button.transfer |  |  |  | ⚠️不建议使用 |
| grid-config.toolbarConfig.tools[].dropdowns[].code | string |  |  |  | 按钮编码 |  |
| grid-config.toolbarConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.toolbarConfig.zoom | boolean | false |  |  | 是否允许最大化显示 |  |
| grid-config.toolbarConfig.zoomOptions | object |  |  | 3.15.41 |  |  |
| grid-config.toolbarConfig.zoomOptions.iconIn | string |  |  |  | 自定义最大化图标 |  |
| grid-config.toolbarConfig.zoomOptions.iconOut | string |  |  |  | 自定义还原图标 |  |
| grid-config.toolbarConfig.slots |  |  |  |  |  |  |
| grid-config.toolbarConfig.slots.buttons | string, ((params) => JSX) | {} |  |  | 自定义左侧按钮列表插槽模板 |  |
| grid-config.toolbarConfig.slots.buttonPrefix | string, ((params) => JSX) | { buttons } |  | 3.12.0 | 自定义左侧按钮列表前缀插槽模板 |  |
| grid-config.toolbarConfig.slots.buttonSuffix | string, ((params) => JSX) | { buttons } |  | 3.12.0 | 自定义左侧按钮列表后缀插槽模板 |  |
| grid-config.toolbarConfig.slots.tools | string, ((params) => JSX) | {} |  |  | 自定义右侧工具列表插槽模板 |  |
| grid-config.toolbarConfig.slots.toolPrefix | string, ((params) => JSX) | { tools } |  | 3.12.0 | 自定义右侧工具列表前缀插槽模板 |  |
| grid-config.toolbarConfig.slots.toolSuffix | string, ((params) => JSX) | { tools } |  | 3.12.0 | 自定义右侧工具列表后缀插槽模板 |  |
| grid-config.pagerConfig | any | 继承 setConfig.grid.pagerConfig |  |  |  |  |
| grid-config.pagerConfig.layouts | string[] | 默认 [PrevJump, PrevPage, Jump, PageCount, NextPage, NextJump, Sizes, Total]，继承 setConfig.pager.layouts | Home, PrevJump, PrevPage, Number, JumpNumber, NextPage, NextJump, End, Sizes, Jump, FullJump, PageCount, Total |  |  |  |
| grid-config.pagerConfig.currentPage | number | 1 |  |  |  |  |
| grid-config.pagerConfig.pageSize | number | 默认 10，继承 setConfig.pager.pageSize |  |  |  |  |
| grid-config.pagerConfig.total | number | 0 |  |  |  |  |
| grid-config.pagerConfig.pagerCount | number | 默认 7，继承 setConfig.pager.pagerCount |  |  |  |  |
| grid-config.pagerConfig.pageSizes | number[] \| Array<{label: string, value: number}> | 默认 [10,15,20,50,100]，继承 setConfig.pager.pageSizes |  |  |  |  |
| grid-config.pagerConfig.pageSizePlacement | string | 继承 setConfig.pager.pageSizePlacement |  |  | 自定义每页大小下拉框的方向 |  |
| grid-config.pagerConfig.align | string | 默认 right，继承 setConfig.pager.align | left（左对齐）, center（居中对齐）, right（右对齐） |  |  |  |
| grid-config.pagerConfig.border | boolean | 默认 false，继承 setConfig.pager.border |  |  |  |  |
| grid-config.pagerConfig.background | boolean | 默认 false，继承 setConfig.pager.background |  |  |  |  |
| grid-config.pagerConfig.className | string, ({}) => string |  |  |  | 给分页附加 className |  |
| grid-config.pagerConfig.autoHidden | boolean | 默认 false，继承 setConfig.pager.autoHidden |  |  | 当只有一页时自动隐藏 |  |
| grid-config.pagerConfig.iconPrevPage | string |  |  |  |  |  |
| grid-config.pagerConfig.iconJumpPrev | string |  |  |  |  |  |
| grid-config.pagerConfig.iconJumpNext | string |  |  |  |  |  |
| grid-config.pagerConfig.iconNextPage | string |  |  |  |  |  |
| grid-config.pagerConfig.iconJumpMore | string |  |  |  |  |  |
| grid-config.pagerConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.pagerConfig.slots |  |  |  |  |  |  |
| grid-config.pagerConfig.slots.left | string, ((params) => JSX) | {} |  |  | 自定义左侧模板 |  |
| grid-config.pagerConfig.slots.right | string, ((params) => JSX) | {} |  |  | 自定义右侧模板 |  |
| grid-config.pagerConfig.slots.home | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.prevPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.prevJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.nextJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.nextPage | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.end | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.number | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.numberJump | string, ((params) => JSX) | { currentPage, total, pageCount, numList } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.sizes | string, ((params) => JSX) | { currentPage, total, pageSize, options } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.fullJump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.jump | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.pageCount | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.pagerConfig.slots.total | string, ((params) => JSX) | { currentPage, total, pageCount } |  | 3.13.100 |  |  |
| grid-config.proxyConfig | any | 继承 setConfig.grid.proxyConfig |  |  |  |  |
| grid-config.proxyConfig.enabled | boolean | true |  |  | 是否启用 |  |
| grid-config.proxyConfig.autoLoad | boolean | true |  |  | 是否自动加载查询数据 |  |
| grid-config.proxyConfig.message | boolean | true |  |  | 请使用 showResponseMsg | ❌ 已废弃 |
| grid-config.proxyConfig.showResponseMsg | boolean | true |  |  | 是否显示内置的响应提示 |  |
| grid-config.proxyConfig.showLoading | boolean | true |  | 3.16.0 | 是否显示加载中 |  |
| grid-config.proxyConfig.showActiveMsg | boolean | true |  |  | 是否显示内置的操作提示） | ❌ 已废弃 |
| grid-config.proxyConfig.showActionMsg | boolean | true |  | 3.16.3 | 是否显示内置的操作提示） |  |
| grid-config.proxyConfig.seq | boolean | false |  |  | 存在 type=index 列时有效，是否代理动态序号（根据分页动态变化） |  |
| grid-config.proxyConfig.sort | boolean | false |  |  | 是否代理排序 |  |
| grid-config.proxyConfig.filter | boolean | false |  |  | 是否代理筛选 |  |
| grid-config.proxyConfig.form | boolean | false |  |  | 是否代理表单 |  |
| grid-config.proxyConfig.formOptions |  |  |  | 3.24.1 |  |  |
| grid-config.proxyConfig.formOptions.formSubmitMode |  | reload | reload,query |  |  |  |
| grid-config.proxyConfig.props | any |  |  |  | 获取的属性配置 | ❌ 已废弃 |
| grid-config.proxyConfig.props.list | string \|\| (({ data }) => {}) |  |  |  | 响应结果中获取数据列表的属性 | ❌ 已废弃 |
| grid-config.proxyConfig.props.result | string | result \|\| (({ data }) => {}) |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性 | ❌ 已废弃 |
| grid-config.proxyConfig.props.total | string \|\| (({ data }) => {}) | page.total |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性 | ❌ 已废弃 |
| grid-config.proxyConfig.props.footerData | string \| (({ data }) => {}) | footerData |  | 3.19.21 |  | ❌ 已废弃 |
| grid-config.proxyConfig.props.message | string | message |  |  | 只对 pager-config 配置了有效，响应结果中获取提示消息的属性 | ❌ 已废弃 |
| grid-config.proxyConfig.response | any |  |  |  | 获取响应的值配置 |  |
| grid-config.proxyConfig.response.list | string \| ({ data }) => any[] |  |  |  | 响应结果中获取数据列表的属性（不分页场景） |  |
| grid-config.proxyConfig.response.result | string | result \| ({ data }) => any[] |  |  | 只对 pager-config 配置了有效，响应结果中获取数据列表的属性（分页场景） |  |
| grid-config.proxyConfig.response.total | string | page.total \| ({ data }) => number |  |  | 只对 pager-config 配置了有效，响应结果中获取分页的属性（分页场景） |  |
| grid-config.proxyConfig.response.footerData | string \| (({ data }) => {}) | footerData |  | 3.19.21 |  |  |
| grid-config.proxyConfig.response.message | string | message \| ({ data }) => string |  |  | 响应结果中获取提示消息的属性 |  |
| grid-config.proxyConfig.ajax | any |  |  |  | 代理配置（任何使用 Promise API 的任何库都可以对接数据代理） |  |
| grid-config.proxyConfig.ajax.beforeQuery | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.query | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 查询方法，可以通过 proxy-config.response 配置读取响应结构的字段；如果使用了服务端排序，sort 属性可以获取相关信息；如果使用了服务端过滤，filter 属性可以获取相关信息；如果使用了表单，form 属性可以获取相关信息 |  |
| grid-config.proxyConfig.ajax.afterQuery | ({ page, sort, sorts, filters, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.querySuccess | ({ page, sort, sorts, filters, form, response }) => void |  |  |  | 自定义查询成功之后的方法 |  |
| grid-config.proxyConfig.ajax.queryError | ({ page, sort, sorts, filters, form, response }) => void |  |  |  | 自定义查询失败之后的方法 |  |
| grid-config.proxyConfig.ajax.beforeQueryAll | ({ page, sort, sorts, filters, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.queryAll | ({ page, sort, sorts, filters, form }) => Promise<any> |  |  |  | 全量查询方法，和 query 同样属于查询方法，区别是 queryAll 只会被特殊行为触发，例如导出模式 export-config.mode=all 时会触发该方法并将返回值进行导出 |  |
| grid-config.proxyConfig.ajax.afterQueryAll | ({ page, sort, sorts, filters, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.beforeFooterQuery | ({ page, filters, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.queryFooter | ({ page, filters, form }) => Promise<any> |  |  | 3.22.10 | 查询方法，可以通过 proxy-config.response 配置读取响应结构的字段；如果使用了服务端排序，sort 属性可以获取相关信息；如果使用了服务端过滤，filter 属性可以获取相关信息；如果使用了表单，form 属性可以获取相关信息 |  |
| grid-config.proxyConfig.ajax.afterFooterQuery | ({ page, filters, form }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.queryFooterSuccess | ({ page, filters, form, response }) => void |  |  | 3.22.10 | 自定义查询成功之后的方法 |  |
| grid-config.proxyConfig.ajax.queryFooterError | ({ page, filters, form, response }) => void |  |  | 3.22.10 | 自定义查询失败之后的方法 |  |
| grid-config.proxyConfig.ajax.beforeDelete | ({ body, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.delete | ({ body={removeRecords}, form }) => Promise<any> |  |  |  | 删除方法，提交的参数 { removeRecords } |  |
| grid-config.proxyConfig.ajax.afterDelete | ({ body, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.deleteSuccess | ({ body, form, response }) => void |  |  |  | 自定义删除成功之后的方法 |  |
| grid-config.proxyConfig.ajax.deleteError | ({ body, form, response }) => void |  |  |  | 自定义删除失败之后的方法 |  |
| grid-config.proxyConfig.ajax.beforeSave | ({ body, form }) => Promise<boolean> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.save | ({ body={insertRecords,updateRecords,removeRecords,pendingRecord}, form }) => Promise<any> |  |  |  | 保存方法，body 参数 { insertRecords, updateRecords, removeRecords, pendingRecords } |  |
| grid-config.proxyConfig.ajax.afterSave | ({ body, form, response, status }) => Promise<any> |  |  | 3.22.10 |  |  |
| grid-config.proxyConfig.ajax.saveSuccess | ({ body, form, response }) => void |  |  |  | 自定义保存成功之后的方法 |  |
| grid-config.proxyConfig.ajax.saveError | ({ body, form, response }) => void |  |  |  | 自定义保存失败之后的方法 |  |
| grid-config.zoomConfig | any | 继承 setConfig.grid.zoomConfig |  |  |  |  |
| grid-config.zoomConfig.escRestore | boolean | true |  |  | 是否允许通过按下 ESC 键还原 |  |
| grid-config.layouts | string[][] | 默认 [[Form], [Toolbar, Top, Table, Bottom, Pager]]，继承 setConfig.grid.layouts | Form, Toolbar, Top, Table, Bottom, Pager | 3.12.1 |  |  |
| transfer | boolean | 默认 false，继承 setConfig.tableSelect.transfer |  |  | 不建议使用，请使用 popup-config.transfer |  |
| empty-text | string |  |  | 3.22.3 | 当没有选项时，显示的文字 |  |
| max | string \| number |  |  | 3.22.3 | 限制最大可选数量，默认无限制 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-table-select Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| empty |  | {} |  | 3.22.3 | 自定义空数据时显示模板 |

### vxe-table-select Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, row, $event } |  |  | 值改变时触发该事件 |
| clear |  | { value, $event } |  |  | 在点击右侧清除按钮时触发该事件 |
| blur |  | { $event } |  |  | 在失焦时触发该事件 |
| focus |  | { $event } |  |  | 在聚焦时触发该事件 |
| visible-change |  | { visible } |  | 3.21.27 | 下拉面板显示或隐藏时会触发该事件 |
| page-change |  | { type, currentPage, pageSize, $event } |  | 3.4.26 | 只对 grid-config.pager-config 配置时有效，分页发生改变时会触发该事件 |
| form-submit |  | { data, $event } |  | 3.4.26 | 只对 grid-config.form-config 配置时有效，表单提交时会触发该事件 |
| form-reset |  | { data, $event } |  | 3.4.26 | 只对 grid-config.form-config 配置时有效，表单重置时会触发该事件 |
| form-collapse |  | { status, data, $event } |  | 3.4.26 | 只对 grid-config.form-config 配置时有效，当折叠按钮被手动点击时会触发该事件 |

## 已知差异

- 顶层 `loading`（按钮加载中）、`remote`、`remote-config` 在官方示例（table-select/base/loading/Demo1、table-select/remote/autoLoad/Demo1）中使用，API Props 表未列出这三个属性；组件 TS 类型中存在 `loading?: VxeTableSelectPropTypes.Loading`、`remote?: VxeTableSelectPropTypes.Remote`、`remoteConfig?: VxeTableSelectPropTypes.RemoteConfig`（含 `queryMethod`），以示例为准。
- 官方 proxy/pager 的 tip 文案写「多加一个分页配置项 page-config」，但示例与 API 表实际均为 `grid-config.pager-config`，正文以示例为准写作 pager-config。
- API 数据无 Slots/Methods 章节；Events 为 `change`、`clear`、`blur`、`focus`、`visible-change`（3.21.27）、`page-change`（3.4.26）、`form-submit`（3.4.26）、`form-reset`（3.4.26）。
- `grid-config` 的组件 TS 类型定义为 `Omit<VxeGridProps, 'data' | 'height' | 'maxHeight' | 'minHeight' | 'size'>`，即继承 vxe-grid 的全部配置（API 表已展开 grid-config 子键）；`filterable`、`filter-config` 自 3.20.17 起提供。
