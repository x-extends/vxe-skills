---
name: vxe-segmented
description: 基于 vxe-pc-ui 3.x（Vue 2）的分段器代码。当用户要求使用 vxe-segmented 创建分段选择控件时使用，支持 v-model 绑定值、options 选项列表、渲染类型（type）、状态颜色（status）、禁用（disabled）及宽度（width）、自定义内容插槽。不适用于表单多选场景（使用 vxe-checkbox）。
---

# vxe-segmented 分段器

用于在一组互斥选项中做分段选择，类似单选按钮组。

命名约定与易混点：

- 通过 `v-model` 绑定选中值，`options` 配置选项列表，每项含 `value`（选项值）、`label`（显示内容）、`disabled`（是否禁用）、`width`（宽度）、`icon`（图标，类名带 `vxe-icon-*` 前缀）。
- `type` 设置渲染类型，可选 `default`、`round`（圆角）、`inside`（内边距样式）。
- `status` 设置状态颜色，可选 `primary`、`success`、`info`、`warning`、`error`。
- `disabled` 禁用整个分段器；选项单独禁用用 `options[].disabled`。
- `width` 设置整体宽度（如 `100%` 占满一行，各项平均宽度）；`option-config.width` 设置所有选项的默认宽度；`options[].width` 设置单项宽度。
- 事件：`change`（值改变时触发，参数 `value`）；默认插槽可自定义每项内容，作用域含 `option` 对象。
- 官方示例还使用了 `size` 属性（尺寸大小），API 表未列出，差异见文末说明。

## 最小示例

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data () {
    return {
      val1: '1',
      optList: [
        { label: '选项1', value: '1' },
        { label: '选项2', value: '2' },
        { label: '选项3', value: '3' }
      ]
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
    <p>
      <vxe-segmented v-model="val1" :options="optList"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val2" :options="optList" size="medium"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val3" :options="optList" size="small"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val4" :options="optList" size="mini"></vxe-segmented>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const val2 = '2'
    const val3 = '3'
    const val4 = '4'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      val2,
      val3,
      val4,
      optList
    }
  }
}
</script>
```

### 2. 状态颜色

**状态颜色**：演示 `segmented` 的状态颜色

```vue
<template>
  <div>
    <p>
      <vxe-segmented v-model="val1" :options="optList"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val2" :options="optList" status="primary"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val3" :options="optList" status="success"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val4" :options="optList" status="info"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val5" :options="optList" status="warning"></vxe-segmented>
    </p>
    <p>
      <vxe-segmented v-model="val6" :options="optList" status="error"></vxe-segmented>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const val2 = '2'
    const val3 = '3'
    const val4 = '4'
    const val5 = '5'
    const val6 = '6'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      val2,
      val3,
      val4,
      val5,
      val6,
      optList
    }
  }
}
</script>
```

### 3. 图标

**图标**：通过设置 `options`.`icon` 设置每一项的图标

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1', icon: 'vxe-icon-home' },
      { label: '选项2', value: '2', icon: 'vxe-icon-bell-fill' },
      { label: '选项3', value: '3', icon: 'vxe-icon-chat-fill' },
      { label: '选项4', value: '4', icon: 'vxe-icon-cloud-upload' },
      { label: '选项5', value: '5', icon: 'vxe-icon-envelope-fill' },
      { label: '选项6', value: '6', icon: 'vxe-icon-flag-fill' },
      { label: '选项7', value: '7', icon: 'vxe-icon-location-fill' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

### 4. 禁用

**禁用状态**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList" disabled></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

### 5. 类型样式

**类型样式**：演示 `segmented` 的类型样式

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

**圆角样式**：通过 `type` 设置类型

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList" type="round"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

**内边距样式**：通过 `type` 设置类型

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList" type="inside"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

### 6. 宽度

**宽度**：通过设置 `options`.`width` 设置每一项的宽度，也可以通过 `option-config`.`width` 设置默认项宽度

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1', width: 100 },
      { label: '选项2', value: '2', width: '150px' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

**平均宽度**：通过设置 `width`=100% 占满一行，每一项平均宽度

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList" width="100%"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' },
      { label: '选项7', value: '7' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

**自定义宽度**：占满一行，每一项自定义宽度

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList" width="100%"></vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1', width: '30%' },
      { label: '选项2', value: '2', width: '5%' },
      { label: '选项3', value: '3', width: '10%' },
      { label: '选项4', value: '4', width: '15%' },
      { label: '选项5', value: '5', width: '30%' },
      { label: '选项6', value: '6', width: '5%' },
      { label: '选项7', value: '7', width: '5%' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

### 7. 自定义插槽模板

#### 自定义内容模板

**自定义内容模板**：通过自定义插槽实现内容模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-segmented v-model="val1" :options="optList">
      <template #default="{ option }">
        <div style="padding: 8px">
          <div>
            <vxe-icon :name="option.iconName"></vxe-icon>
          </div>
          <div>{{ option.label }}</div>
        </div>
      </template>
    </vxe-segmented>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const optList = [
      { label: '选项1', value: '1', iconName: 'home' },
      { label: '选项2', value: '2', iconName: 'bell-fill' },
      { label: '选项3', value: '3', iconName: 'company' },
      { label: '选项4', value: '4', iconName: 'goods-fill' },
      { label: '选项5', value: '5', iconName: 'location-fill' },
      { label: '选项6', value: '6', iconName: 'platform' },
      { label: '选项7', value: '7', iconName: 'user-fill' }
    ]
    return {
      val1,
      optList
    }
  }
}
</script>
```

### 8. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <p>
      <vxe-segmented v-model="val1" :options="optList" permission-code="HomePage" title="有权限"></vxe-segmented>
    </p>

    <p>
      <vxe-segmented v-model="val2" :options="optList" permission-code="AddUserBtn1" title="权限被禁用"></vxe-segmented>
    </p>

    <p>
      <vxe-segmented v-model="val3" :options="optList" permission-code="UserDownloadPage" title="无权限显示"></vxe-segmented>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = '1'
    const val2 = '2'
    const val3 = '3'
    const optList = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]
    return {
      val1,
      val2,
      val3,
      optList
    }
  }
}
</script>
```

## API

### vxe-segmented Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | string \| number |  |  |  | v-model 绑定值 |  |
| width | string \| number |  |  |  | 宽度 |  |
| height | string \| number |  |  |  | 高度 |  |
| status | string |  | primary, success, info, warning, error |  | 状态颜色 |  |
| name | string |  |  |  | 原生 name 属性 |  |
| type | string | default | default.round,inside |  | 渲染类型 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| options | array |  |  |  | 配置列表 |  |
| options[].value | string \| number |  |  |  | 选项值 |  |
| options[].label | string |  |  |  | 显示内容 |  |
| options[].disabled | boolean | false |  |  | 是否禁用 |  |
| options[].width | string \| number |  |  |  | 宽度 |  |
| options[].icon | string |  |  | 3.11.30 | 图标 |  |
| option-config | object |  |  |  | 选项配置 |  |
| option-config.width | string \| number |  |  |  | 所有选项的默认宽度 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-segmented Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 显示的内容 |

### vxe-segmented Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 值改变时触发该事件 |

## 已知差异

- 官方示例使用 `size` 属性（尺寸大小，如 `medium`、`small`、`mini`），API Props 表未列出该属性，以示例为准。
- 官方示例的默认插槽使用作用域参数 `option`（含 `iconName` 等自定义字段），API 表 Slots 章节未描述插槽作用域内容，以示例为准。
