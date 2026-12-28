---
name: vxe-checkbox
description: 基于 vxe-pc-ui 3.x（Vue 2）编写复选框代码。当用户要求使用 vxe-checkbox / vxe-checkbox-group / vxe-checkbox-button 创建复选框、复选组、复选按钮，或调整 checked-value、indeterminate、max、options、default-config 等属性时使用。单选场景使用 vxe-radio。
---

# vxe-checkbox 复选框（含 vxe-checkbox-group、vxe-checkbox-button）

命名约定与易混点：

- 单个 `vxe-checkbox` 的 `v-model` 绑定选中状态（默认 `checked-value=true`、`unchecked-value=false`，可自定义值）；放在 `vxe-checkbox-group` 中时 `v-model` 绑定选中值数组，子项通过 `checked-value` 标识。
- `label` 属性只对 `checkbox-group` 有效（作为选项值），单个复选框用 `checked-value`/`unchecked-value`。
- `vxe-checkbox-group` 上设置的 `size`、`status`、`disabled`、`readonly`、`vertical` 被子项继承。
- 图标用 `vxe-icon-*` 前缀；`status` 值域 `primary/success/info/warning/error`。

## 最小示例

```vue
<template>
  <div>
    <vxe-checkbox v-model="val" content="同意协议"></vxe-checkbox>
  </div>
</template>

<script>
export default {
  data () {
    return {
      val: false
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
            | Spacebar | 按下勾选 |
          

```vue
<template>
  <div>
    <vxe-checkbox v-model="val1" size="xlarge">特大尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val2" size="large">大型尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val3">默认尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val4" size="medium">中等尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val5" size="small">小型尺寸</vxe-checkbox>
    <vxe-checkbox v-model="val6" size="mini">超小尺寸</vxe-checkbox>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: false,
      val2: false,
      val3: false,
      val4: false,
      val5: false,
      val6: false
    }
  }
}
</script>
```

### 2. 半选状态

**半选状态**：通过 `indeterminate` 设置半选状态

```vue
<template>
  <div>
    <vxe-checkbox v-model="val1" content="已选中" indeterminate></vxe-checkbox>
    <vxe-checkbox v-model="val2" content="未选中" indeterminate></vxe-checkbox>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: true,
      val2: false
    }
  }
}
</script>
```

### 3. 自定义值

**自定义值**：通过 `checked-value` 自定义选中值和 `unchecked-value` 未选择的值

```vue
<template>
  <div>
    <vxe-checkbox v-model="val1" content="复选框1" unchecked-value="0"></vxe-checkbox>
    <vxe-checkbox v-model="val2" size="medium" content="复选框2" checked-value="1"></vxe-checkbox>
    <vxe-checkbox v-model="val3" size="small" content="复选框3" :checked-value="1" :unchecked-value="0"></vxe-checkbox>
    <vxe-checkbox v-model="val4" size="mini" content="复选框4" checked-value="Y" unchecked-value="N"></vxe-checkbox>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 0,
      val2: '1',
      val3: 1,
      val4: 'N'
    }
  }
}
</script>
```

### 4. 禁用状态

**禁用状态**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-checkbox v-model="val1" content="禁用" disabled></vxe-checkbox>
    <vxe-checkbox v-model="val2" content="选中禁用" disabled></vxe-checkbox>
    <vxe-checkbox v-model="val3" content="半选禁用" indeterminate disabled></vxe-checkbox>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: false,
      val2: true,
      val3: false
    }
  }
}
</script>
```

### 5. 复选组

**复选组**：演示 `checkbox-group` 的复选组

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup1">
      <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
      <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
      <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
      <vxe-checkbox checked-value="4" content="SASS"></vxe-checkbox>
      <vxe-checkbox checked-value="5" content="LESS"></vxe-checkbox>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    const valGroup1 = []
    return {
      valGroup1
    }
  }
}
</script>
```

**只读状态**：通过 `readonly` 开启只读状态

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup1" readonly>
      <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
      <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
      <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
      <vxe-checkbox checked-value="4" content="SASS"></vxe-checkbox>
      <vxe-checkbox checked-value="5" content="LESS"></vxe-checkbox>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      valGroup1: ['1', '3']
    }
  }
}
</script>
```

**禁用状态**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup1" disabled>
      <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
      <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
      <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
      <vxe-checkbox checked-value="4" content="SASS"></vxe-checkbox>
      <vxe-checkbox checked-value="5" content="LESS"></vxe-checkbox>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      valGroup1: ['1', '3']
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
    <vxe-checkbox-group v-model="valGroup1" vertical>
      <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
      <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
      <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
      <vxe-checkbox checked-value="4" content="SASS"></vxe-checkbox>
      <vxe-checkbox checked-value="5" content="LESS"></vxe-checkbox>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    const valGroup1 = []
    return {
      valGroup1
    }
  }
}
</script>
```

### 7. 复选按钮

**复选按钮**：演示 `checkbox-button` 的复选按钮

            | Tab | 切换到上一个 |
            | Shift + Tab | 切换到下一个 |
            | Spacebar | 按下勾选 |
          

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val1">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <vxe-checkbox-group v-model="val2" size="medium">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <vxe-checkbox-group v-model="val3" size="small">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <vxe-checkbox-group v-model="val4" size="mini">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: [],
      val2: ['2'],
      val3: [],
      val4: ['1']
    }
  }
}
</script>
```

**使用垂直布局**：通过 `vertical` 开启垂直布局

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val1" vertical>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: []
    }
  }
}
</script>
```

### 8. 按钮状态颜色

**按钮状态颜色**：通过 `status` 设置按钮状态颜色

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val1">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val2" status="primary">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val3" status="success">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val4" status="info">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val5" status="warning">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val6" status="error">
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: ['1'],
      val2: ['2'],
      val3: ['3'],
      val4: ['1'],
      val5: ['2'],
      val6: ['3']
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
    <vxe-checkbox-group v-model="val1" disabled>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val2" status="primary" disabled>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val3" status="success" disabled>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val4" status="info" disabled>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val5" status="warning" disabled>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
    <br />
    <vxe-checkbox-group v-model="val6" status="error" disabled>
      <vxe-checkbox-button checked-value="1" content="按钮1"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" content="按钮2"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" content="按钮3"></vxe-checkbox-button>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: ['1'],
      val2: ['2'],
      val3: ['3'],
      val4: ['1'],
      val5: ['2'],
      val6: ['3']
    }
  }
}
</script>
```

### 10. 按钮图标

**按钮图标**：通过 `icon` 设置按钮图标

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val1">
      <vxe-checkbox-button checked-value="1" icon="vxe-icon-file-ppt"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" icon="vxe-icon-file-word"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" icon="vxe-icon-file-markdown"></vxe-checkbox-button>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: ['2']
    }
  }
}
</script>
```

**图标和文字**：演示 `checkbox-button` 的图标和文字

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val1">
      <vxe-checkbox-button checked-value="1" icon="vxe-icon-file-ppt" content="PPT"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="2" icon="vxe-icon-file-word" content="Word"></vxe-checkbox-button>
      <vxe-checkbox-button checked-value="3" icon="vxe-icon-file-markdown" content="Markdown"></vxe-checkbox-button>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: ['2']
    }
  }
}
</script>
```

### 11. 限制最大数量

**限制最大数量**：通过 `max` 限制最大选择数量

```vue
<template>
  <div>
    <p>
      <vxe-checkbox-group v-model="valGroup1" :max="2">
        <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
        <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
        <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
        <vxe-checkbox checked-value="4" content="SASS"></vxe-checkbox>
        <vxe-checkbox checked-value="5" content="LESS"></vxe-checkbox>
      </vxe-checkbox-group>
    </p>
    <p>
      <vxe-checkbox-group v-model="valGroup2" :max="2" disabled>
        <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
        <vxe-checkbox checked-value="2" content="CSS"></vxe-checkbox>
        <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
        <vxe-checkbox checked-value="4" content="SASS"></vxe-checkbox>
        <vxe-checkbox checked-value="5" content="LESS"></vxe-checkbox>
      </vxe-checkbox-group>
    </p>
    <p>
      <vxe-checkbox-group v-model="valGroup3" :max="2">
        <vxe-checkbox checked-value="1" content="HTML"></vxe-checkbox>
        <vxe-checkbox checked-value="2" content="CSS" disabled></vxe-checkbox>
        <vxe-checkbox checked-value="3" content="Javascript"></vxe-checkbox>
        <vxe-checkbox checked-value="4" content="SASS" disabled></vxe-checkbox>
        <vxe-checkbox checked-value="5" content="LESS"></vxe-checkbox>
      </vxe-checkbox-group>
    </p>
  </div>
</template>

<script>
export default {
  data() {
    const valGroup1 = []
    const valGroup2 = ['2', '4']
    const valGroup3 = ['2']
    return {
      valGroup1,
      valGroup2,
      valGroup3
    }
  }
}
</script>
```

### 12. 配置式选项

**配置式选项**：通过 `options` 配置选项列表

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup1" :options="btnOptions"></vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    const valGroup1 = []
    const btnOptions = [
      { value: '1', label: '按钮1' },
      { value: '2', label: '按钮2' },
      { value: '3', label: '按钮3' },
      { value: '4', label: '按钮4' }
    ]
    return {
      valGroup1,
      btnOptions
    }
  }
}
</script>
```

### 13. 默认值

**默认值**：通过 `default-config`.`selectMode` 可以提前设置默认值，会在初始化的时候触发一次默认值行为

**注意事项**：仅对 `options` 有效，当绑定值为 null 或 undefined 且首次初始化时自动触发默认值行为

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="val1" :options="btnOptions" :default-config="defaultConfig"></vxe-checkbox-group>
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

### 14. 自定义插槽模板

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-checkbox-group v-model="valGroup1" :options="btnOptions">
      <template #option="{ option }">
        <span style="color: red">🔥{{ option.label }}</span>
      </template>
    </vxe-checkbox-group>
  </div>
</template>

<script>
export default {
  data() {
    const valGroup1 = []
    const btnOptions = [
      { value: '1', label: '按钮1' },
      { value: '2', label: '按钮2' },
      { value: '3', label: '按钮3' },
      { value: '4', label: '按钮4' }
    ]
    return {
      valGroup1,
      btnOptions
    }
  }
}
</script>
```

### 15. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-checkbox v-model="val1" permission-code="HomePage">选项1（有权限）</vxe-checkbox>
    <vxe-checkbox v-model="val2" permission-code="AddUserBtn1">选项2（权限被禁用）</vxe-checkbox>
    <vxe-checkbox v-model="val3" permission-code="UserDownloadPage">选项3（无权限显示）</vxe-checkbox>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: true,
      val2: false,
      val3: false
    }
  }
}
</script>
```

## API

### vxe-checkbox Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | string \| number \| boolean |  |  |  | v-model 绑定值 |  |
| label | string |  |  |  | 已废弃，请使用 checked-value | ❌ 已废弃 |
| content | string |  |  |  | 内容（支持开启国际化） |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| title | string |  |  |  | 标题 |  |
| indeterminate | boolean | false |  |  | 是否不确定状态 |  |
| checked-value | string \| number \| boolean | true |  |  | 选中时的值 |  |
| unchecked-value | string \| number \| boolean | false |  |  | 未选中时的值 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-checkbox Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {} |  |  | 自定义内容模板 |

### vxe-checkbox Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { checked, value, $event } |  |  | 在值发生改变时触发该事件 |

### vxe-checkbox-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any[] |  |  |  | v-model 绑定值 |  |
| type | string |  | default,button | 3.16.9 | 渲染类型 |  |
| max | string, number |  |  |  | 限制最大可选数量，默认无限制 |  |
| vertical | boolean | false |  | 3.21.12 | 使用垂直布局 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| status | string | 继承 checkbox-group.status | primary, success, info, warning, error | 3.15.13 | 状态颜色 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| readonly | boolean | false |  |  | 是否只读 |  |
| options | { value, label, disabled }[] |  |  |  | 选项列表 |  |
| option-props | any | { value, label, disabled } |  |  | 选项属性参数配置 |  |
| default-config | VxeCheckboxGroupPropTypes.DefaultConfig |  |  | 3.10.41 | 默认值配置项（当值为 null 或 undefined 时且首次初始化时自动触发默认值行为） |  |
| default-config.selectMode | string |  | all,first,last |  | 默认选择模式，默认选中行为只会在初始化时触发一次 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-checkbox-group Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option |  | { option, options } |  | 3.21.13 | 自定义每一项的内容模板 |

### vxe-checkbox-group Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { checked, value, $event } |  |  | 在值发生改变时触发该事件 |
| default-change |  | { value, $event } |  | 3.10.41 | 用于 default-config，当触发默认值改变时会触发该事件 |

### vxe-checkbox-button Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | any |  |  |  | v-model 绑定值 |  |
| label | string \| number |  |  |  | 已废弃，请使用 checked-value | ❌ 已废弃 |
| checked-value | string \| number |  |  | 3.15.0 | 选中时的值 |  |
| unchecked-value | string \| number |  |  | 3.15.0 | 未选中时的值 |  |
| content | string \| number |  |  |  | 显示内容 |  |
| disabled | boolean |  |  |  | 是否禁用 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-checkbox-button Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
