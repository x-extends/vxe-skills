---
name: vxe-radio
description: 基于 vxe-pc-ui 3.x（Vue 2）编写单选框代码。当用户要求使用 vxe-radio / vxe-radio-group / vxe-radio-button 创建单选框、单选组、单选按钮，或调整 checked-value、strict、options、default-config 等属性时使用。多选场景使用 vxe-checkbox。
---

# vxe-radio 单选框（含 vxe-radio-group、vxe-radio-button）

命名约定与易混点：

- `vxe-radio` 的 `v-model` 绑定选中值（单值），子项用 `checked-value` 标识；`label` 已废弃，被 `checked-value` 替换。
- `vxe-radio-group` 的 `v-model` 同样绑定单值；组上可设 `size`、`status`、`disabled`、`readonly`、`vertical`、`strict`，被子项继承。
- `strict` 默认 `true`（严格模式，选中后不能取消）；设 `:strict="false"` 允许再次点击取消选中。
- 图标用 `vxe-icon-*` 前缀；`status` 值域 `primary/success/info/warning/error`。

## 最小示例

```vue
<template>
  <div>
    <vxe-radio v-model="val" checked-value="1">选项一</vxe-radio>
    <vxe-radio v-model="val" checked-value="2">选项二</vxe-radio>
  </div>
</template>

<script>
export default {
  data () {
    return {
      val: '1'
    }
  }
}
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

            | Tab | 切换到上一个 |
            | Shift + Tab | 切换到下一个 |
            | Arrow Up ↑ | 如果在分组内则移动到上一个选项 |
            | Arrow Left ← | 如果在分组内则移动到上一个选项 |
            | Arrow Down ↓ | 如果在分组内则移动到下一个选项 |
            | Arrow Right → | 如果在分组内则移动到下一个选项 |
            | Spacebar | 按下勾选 |
          

```vue
<template>
  <div>
    <vxe-radio v-model="val1" checked-value="2" size="xlarge">特大尺寸</vxe-radio>
    <vxe-radio v-model="val2" checked-value="2" size="large">大型尺寸</vxe-radio>
    <vxe-radio v-model="val3" checked-value="1">默认尺寸</vxe-radio>
    <vxe-radio v-model="val4" checked-value="2" size="medium">中等尺寸</vxe-radio>
    <vxe-radio v-model="val5" checked-value="3" size="small">小型尺寸</vxe-radio>
    <vxe-radio v-model="val6" checked-value="4" size="mini">超小尺寸</vxe-radio>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null,
      val2: null,
      val3: null,
      val4: null,
      val5: null,
      val6: null
    }
  }
}
</script>
```

### 2. 自定义值

**自定义值**：通过 `radio-value` 自定义选中值

**重要提示**：参数 `label` 已不建议使用，最新版本统一 `checked-value`

```vue
<template>
  <div>
    <vxe-radio v-model="val1" checked-value="1">值1</vxe-radio>
    <vxe-radio v-model="val1" checked-value="2">值2</vxe-radio>
    <vxe-radio v-model="val1" checked-value="3">值3</vxe-radio>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '2'
    }
  }
}
</script>
```

### 3. 禁用状态

**禁用状态**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <div>
      <vxe-radio v-model="val1" checked-value="1" content="选项一" disabled></vxe-radio>
      <vxe-radio v-model="val1" checked-value="2" content="选项二" disabled></vxe-radio>
      <vxe-radio v-model="val1" checked-value="3" content="选项三" disabled></vxe-radio>
    </div>
    <div>
      <vxe-radio v-model="val2" checked-value="1" content="选项一" disabled></vxe-radio>
      <vxe-radio v-model="val2" checked-value="2" content="选项二" disabled></vxe-radio>
      <vxe-radio v-model="val2" checked-value="3" content="选项三" disabled></vxe-radio>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null,
      val2: '2'
    }
  }
}
</script>
```

### 4. 允许取消

**取消选中**：支持取消，如果为选择状态，再次点击则取消

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" :strict="false">
      <vxe-radio checked-value="1" content="支持取消1"></vxe-radio>
      <vxe-radio checked-value="2" content="支持取消2"></vxe-radio>
      <vxe-radio checked-value="3" content="支持取消3"></vxe-radio>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null
    }
  }
}
</script>
```

**图标按钮**：通过 `strict` 设置严格匹配

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" :strict="false">
      <vxe-radio-button checked-value="1" icon="vxe-icon-align-left"></vxe-radio-button>
      <vxe-radio-button checked-value="2" icon="vxe-icon-align-center"></vxe-radio-button>
      <vxe-radio-button checked-value="3" icon="vxe-icon-align-right"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null
    }
  }
}
</script>
```

### 5. 单选组

**单选组**：演示 `radio` 的单选组

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1">
      <vxe-radio checked-value="1" content="HTML"></vxe-radio>
      <vxe-radio checked-value="2" content="CSS"></vxe-radio>
      <vxe-radio checked-value="3" content="Javascript"></vxe-radio>
      <vxe-radio checked-value="4" content="SASS"></vxe-radio>
      <vxe-radio checked-value="5" content="LESS"></vxe-radio>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null
    }
  }
}
</script>
```

### 6. 垂直布局

**垂直布局**：通过 `vertical` 开启纵向排列

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" vertical>
      <vxe-radio checked-value="1" content="HTML"></vxe-radio>
      <vxe-radio checked-value="2" content="CSS"></vxe-radio>
      <vxe-radio checked-value="3" content="Javascript"></vxe-radio>
      <vxe-radio checked-value="4" content="SASS"></vxe-radio>
      <vxe-radio checked-value="5" content="LESS"></vxe-radio>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '3'
    }
  }
}
</script>
```

### 7. 单选按钮

**单选按钮**：演示 `radio` 的单选按钮

**重要提示**：参数 `label` 已不建议使用，最新版本统一 `checked-value`

            | Tab | 切换到上一个 |
            | Shift + Tab | 切换到下一个 |
            | Arrow Up ↑ | 如果在分组内则移动到上一个选项 |
            | Arrow Left ← | 如果在分组内则移动到上一个选项 |
            | Arrow Down ↓ | 如果在分组内则移动到下一个选项 |
            | Arrow Right → | 如果在分组内则移动到下一个选项 |
            | Spacebar | 按下勾选 |
          

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <vxe-radio-group v-model="val2" size="medium">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <vxe-radio-group v-model="val3" size="small" :strict="false">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <vxe-radio-group v-model="val4" size="mini" :strict="false">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null,
      val2: '2',
      val3: null,
      val4: '1'
    }
  }
}
</script>
```

**使用垂直布局**：演示 `radio` 的使用垂直布局

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" vertical>
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null
    }
  }
}
</script>
```

### 8. 按钮状态颜色

**按钮状态颜色**：演示 `radio` 的按钮状态颜色

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val2" status="primary">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val3" status="success">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val4" status="info">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val5" status="warning">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val6" status="error">
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '1',
      val2: '2',
      val3: '3',
      val4: '1',
      val5: '2',
      val6: '3'
    }
  }
}
</script>
```

### 9. 按钮禁用

**按钮禁用**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" disabled>
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val2" status="primary" disabled>
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val3" status="success" disabled>
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val4" status="info" disabled>
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val5" status="warning" disabled>
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
    <br />
    <vxe-radio-group v-model="val6" status="error" disabled>
      <vxe-radio-button checked-value="1" content="按钮1"></vxe-radio-button>
      <vxe-radio-button checked-value="2" content="按钮2"></vxe-radio-button>
      <vxe-radio-button checked-value="3" content="按钮3"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '1',
      val2: '2',
      val3: '3',
      val4: '1',
      val5: '2',
      val6: '3'
    }
  }
}
</script>
```

### 10. 按钮图标

**按钮图标**：演示 `radio` 的按钮图标

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1">
      <vxe-radio-button checked-value="1" icon="vxe-icon-align-left"></vxe-radio-button>
      <vxe-radio-button checked-value="2" icon="vxe-icon-align-center"></vxe-radio-button>
      <vxe-radio-button checked-value="3" icon="vxe-icon-align-right"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '2'
    }
  }
}
</script>
```

**图标和文字**：演示 `radio` 的图标和文字

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1">
      <vxe-radio-button checked-value="1" icon="vxe-icon-align-left" content="居左"></vxe-radio-button>
      <vxe-radio-button checked-value="2" icon="vxe-icon-align-center" content="居中"></vxe-radio-button>
      <vxe-radio-button checked-value="3" icon="vxe-icon-align-right" content="居右"></vxe-radio-button>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '2'
    }
  }
}
</script>
```

### 11. 配置式选项

**配置式选项**：通过 `options` 配置选项列表

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" :options="btnOptions"></vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = null
    const btnOptions = [
      { value: '1', label: '按钮1' },
      { value: '2', label: '按钮2' },
      { value: '3', label: '按钮3' },
      { value: '4', label: '按钮4' }
    ]
    return {
      val1,
      btnOptions
    }
  }
}
</script>
```

### 12. 默认值

**默认值**：通过 `default-config`.`selectMode` 可以提前设置默认值，会在初始化的时候触发一次默认值行为

**注意事项**：仅对 `options` 有效，当绑定值为 null 或 undefined 且首次初始化时自动触发默认值行为

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" :options="btnOptions" :default-config="defaultConfig"></vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = null
    const defaultConfig = {
      selectMode: 'first'
    }
    const btnOptions = [
      { value: '1', label: '按钮1' },
      { value: '2', label: '按钮2' },
      { value: '3', label: '按钮3' },
      { value: '4', label: '按钮4' }
    ]
    return {
      val1,
      btnOptions,
      defaultConfig
    }
  }
}
</script>
```

### 13. 自定义插槽模板

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-radio-group v-model="val1" :options="btnOptions">
      <template #option="{ option }">
        <span style="color: red">🔥{{ option.label }}</span>
      </template>
    </vxe-radio-group>
  </div>
</template>

<script>
export default {
  data() {
    const val1 = null
    const btnOptions = [
      { value: '1', label: '按钮1' },
      { value: '2', label: '按钮2' },
      { value: '3', label: '按钮3' },
      { value: '4', label: '按钮4' }
    ]
    return {
      val1,
      btnOptions
    }
  }
}
</script>
```

### 14. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-radio v-model="val1" checked-value="1" permission-code="HomePage">选项1（有权限）</vxe-radio>
    <vxe-radio v-model="val2" checked-value="2" permission-code="AddUserBtn1">选项2（权限被禁用）</vxe-radio>
    <vxe-radio v-model="val3" checked-value="3" permission-code="UserDownloadPage">选项3（无权限显示）</vxe-radio>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '1',
      val2: '2',
      val3: '3'
    }
  }
}
</script>
```

## API

### vxe-radio Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |  |
| checked-value | string \| number |  |  | 3.9.14 | 值 |  |
| label | string |  |  |  | 已废弃，被 checked-value 替换 | ❌ 已废弃 |
| content | string |  |  |  | 内容（支持开启国际化） |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| strict | boolean | true |  |  | 严格模式，选中后不能取消 |  |
| name | string |  |  |  | 原生 name 属性 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-radio Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

### vxe-radio Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, checkedValue, checkedLabel, $event } |  |  | 在值发生改变时触发该事件 |

### vxe-radio-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any[] |  |  |  | v-model 绑定值 |  |
| type | string |  | default,button |  | 按钮类型 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| vertical | boolean | false |  | 3.21.12 | 使用垂直布局 |  |
| status | string | 继承 radio-group.status | primary, success, info, warning, error | 3.15.13 | 状态颜色 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| readonly | boolean | false |  |  | 是否只读 |  |
| strict | boolean | true |  |  | 严格模式，选中后不能取消 |  |
| options | { value, label, disabled }[] |  |  |  | 选项列表 |  |
| option-props | any | { value, label, disabled } |  |  | 选项属性参数配置 |  |
| default-config | VxeRadioGroupPropTypes.DefaultConfig |  |  | 3.10.41 | 默认值配置项（当值为 null 或 undefined 时且首次初始化时自动触发默认值行为） |  |
| default-config.selectMode | string |  | first,last |  | 默认选择模式，默认选中行为只会在初始化时触发一次 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-radio-group Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option |  | { option, options } |  | 3.21.13 | 自定义每一项的内容模板 |

### vxe-radio-group Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, checkedValue, checkedLabel, $event } |  |  | 在值发生改变时触发该事件 |
| default-change |  | { value, $event } |  | 3.10.41 | 用于 default-config，当触发默认值改变时会触发该事件 |

### vxe-radio-button Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |  |
| checked-value | string \| number |  |  | 3.9.14 | 值 |  |
| label | string \| number |  |  |  | 已废弃，被 checked-value 替换 | ❌ 已废弃 |
| content | string \| number |  |  |  | 显示内容 |  |
| disabled | boolean |  |  |  | 是否禁用 |  |
| strict | boolean | true |  |  | 严格模式，选中后不能取消 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-radio-button Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, checkedValue, checkedLabel, $event } |  |  | 在值发生改变时触发该事件 |
