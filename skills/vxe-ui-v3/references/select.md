---
name: vxe-select
description: 基于 vxe-pc-ui 3.x（Vue 2）编写下拉选择代码。当用户要求使用 vxe-select / vxe-option / vxe-optgroup 创建单选、多选、可搜索、远程搜索下拉框，或调整 multiple、max、filterable、remote-config、default-config、popup-config 等属性时使用。选项数据驱动（options/option-groups）与插槽模板式（vxe-option 子节点）两种写法均支持。
---

# vxe-select 下拉选择（含 vxe-option、vxe-optgroup）

命名约定与易混点：

- 选项两种写法：**模板式**（`vxe-select` 内写 `vxe-option`/`vxe-optgroup` 子节点）与**数据式**（`options`/`option-groups` 数组 + `option-props` 指定 value/label 字段）。
- `multiple` 开启多选，绑定值为数组；`max` 限制最大可选数量；`multi-char-overflow` 控制多选中每个选项显示的最大字符数。
- 搜索用 `filterable`（本地）；远程搜索需同时设置 `remote` 与 `remote-config.queryMethod`（异步返回并更新选项列表）；`allow-create` 允许手动新增选项。
- `default-config.selectMode`（`all/first/last`）在值为 null/undefined 且首次初始化时自动触发默认选中，仅触发一次。
- `popup-config.trigger` 取值 `default`（默认）/`icon`（点击图标）/`manual`（手动控制）；嵌入表格/弹窗被遮挡时设 `popup-config.transfer`。
- 图标统一 `vxe-icon-*` 前缀；`size` 值域 `xlarge/large/default/medium/small/mini`。

## 最小示例

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="请选择" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data () {
    return {
      val1: null
    }
  }
}
</script>
```

## 关键用法模式

### 1. 基础

#### 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

**注意事项**：需要注意，value 值不能包含逗号，逗号属于分割值

            | Tab | 切换到上一个 |
            | Shift Tab | 切换到下一个 |
            | Arrow Up ↑ | 展开下拉面板、如果已展开则移动到上一个选项 |
            | Arrow Down ↓ | 展开下拉面板、如果已展开则移动到下一个选项 |
            | Enter | 如果未选择值，则展开下拉面板；如果已展开下拉面板，则选中选项 |
            | Esc | 关闭下拉面板 |
          

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="特大尺寸" size="xlarge">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="大型尺寸" size="large">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val3" placeholder="默认尺寸">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val4" placeholder="中等尺寸" size="medium">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val5" placeholder="小型尺寸" size="small">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val6" placeholder="超小尺寸" size="mini">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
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

#### 可清除

**可清除**：通过 `clearable` 开启可清除状态，鼠标悬停在输入框上时才会显示清除按钮

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可清除" clearable>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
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

#### 禁用

**禁用下拉框**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="禁用状态" disabled>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
    </vxe-select>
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

**禁用指定选项**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="禁用状态">
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2" disabled></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
    </vxe-select>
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

#### 自定义图标

**自定义前缀图标**：通过自定义插槽实现前缀图标，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="前缀图标" prefix-icon="vxe-icon-user-fill" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
    </vxe-select>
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

#### 单选框

**单选框**：通过 `show-checkbox`显示单选框

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可清除" clearable show-radio>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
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

#### 加载中

**加载中**：当下拉框数据异步获取时，可以设置为加载中状态

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="加载中" :loading="loading">
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null,
      loading: false
    }
  },
  created() {
    this.loading = true
    setTimeout(() => {
      this.loading = false
    }, 1000)
  }
}
</script>
```

#### 本地搜索

**本地搜索**：通过 `filterable` 开启本地搜索功能

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="本地搜索" clearable filterable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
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

**自定义搜索**：通过 `filter-config`.`filterMethod` 自定义搜索方法的处理逻辑

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="本地搜索" :filter-config="filterConfig" clearable filterable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const filterConfig = {
      filterMethod({ searchValue, option }) {
        return option.label && option.label.indexOf(searchValue) > -1
      }
    }
    return {
      val1: null,
      filterConfig
    }
  }
}
</script>
```

#### 远程搜索

**远程搜索**：启用 `remote` 和 `filterable` 配合 `remote-config`.`queryMethod` 自定义调用后端接口处理方法

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可搜索" :remote-config="remoteConfig" clearable filterable remote>
      <vxe-option v-for="item in opts1" :key="item.value" :value="item.value" :label="item.label"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
// 模拟后端接口
const getApiList = (quert) => {
  const allList = [
    { value: 1001, label: 'table' },
    { value: 1002, label: 'grid' },
    { value: 1003, label: 'button' },
    { value: 1004, label: 'toolbar' },
    { value: 1005, label: 'tooltip' },
    { value: 1006, label: 'pager' },
    { value: 1007, label: 'print' },
    { value: 1008, label: 'export' },
    { value: 1009, label: 'import' },
    { value: 1010, label: 'select' },
    { value: 1012, label: 'checkbox' },
    { value: 1013, label: 'group' }
  ]
  return new Promise((resolve) => {
    setTimeout(() => {
      const list = allList.filter((item) => item.label.toLowerCase().indexOf(`${quert.searchValue}`.toLowerCase()) > -1)
      resolve(list)
    }, 200)
  })
}
export default {
  data() {
    const opts1 = []
    const remoteConfig = {}
    return {
      val1: null,
      opts1,
      remoteConfig
    }
  },
  created() {
    this.remoteConfig = {
      queryMethod: async ({ searchValue }) => {
        const list = await getApiList({ searchValue })
        this.opts1 = list
      }
    }
  }
}
</script>
```

#### 分组

**分组**：演示 `select` 的分组

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="分组" clearable transfer>
      <vxe-optgroup label="选项2">
        <vxe-option value="2-1" label="选项2-1"></vxe-option>
        <vxe-option value="2-2" label="选项2-2"></vxe-option>
        <vxe-option value="2-3" label="选项2-3"></vxe-option>
      </vxe-optgroup>
      <vxe-optgroup label="选项3">
        <vxe-option value="3-1" label="选项3-1"></vxe-option>
        <vxe-option value="3-2" label="选项3-2"></vxe-option>
      </vxe-optgroup>
    </vxe-select>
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

#### 空值

**空值**：默认是 null，当需要特定值时，可以通过 `empty-value` 来设置空值

```vue
<template>
  <div>
    <div>
      <vxe-select v-model="val1" placeholder="默认 null" clearable>
        <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
      </vxe-select>
      <span>{{ '' + val1 }}</span>
    </div>
    <div>
      <vxe-select v-model="val2" placeholder="自定义 ''" empty-value="" clearable>
        <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
      </vxe-select>
      <span>{{ '' + val2 }}</span>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null,
      val2: ''
    }
  }
}
</script>
```

#### 默认值

**默认值**：通过 `default-config`.`selectMode` 可以提前设置默认值，会在初始化的时候触发一次默认值行为

**注意事项**：当绑定值为 null 或 undefined 且首次初始化时自动触发默认值行为

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="默认第一条" :default-config="{ selectMode: 'first' }">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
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

**默认行为**：异步加载，会在首次加载完成后触发默认行为

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="默认最后一条" :loading="loading" :default-config="{ selectMode: 'last' }">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const opts1 = []
    return {
      val1: null,
      loading: false,
      opts1
    }
  },
  created() {
    this.loading = true
    setTimeout(() => {
      this.loading = false
      this.opts1 = [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }, 500)
  }
}
</script>
```

#### 多选

**多选**：演示 `select` 的多选

**注意事项**：需要注意，value 值不能包含逗号，逗号属于分割值

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="多选" clearable multiple>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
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

**最大显示数量**：当已选很多时，可以设置最多显示多少个已选

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="多选" multi-char-overflow="2" clearable multiple>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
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

#### 复选框

**复选框**：通过 `show-checkbox`显示复选框

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可清除" clearable multiple show-checkbox>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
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

#### 限制最大数量

**限制多选的最大选择数量**：通过 `max` 设置最大值

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="限制数量" max="3" clearable multiple>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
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

#### 自定义宽高

**设置容器宽高**：通过指定 `popup-config` 自定义容器宽高

```vue
<template>
  <div>
    <vxe-select v-model="val1" :popup-config="popupConfig" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
      <vxe-option value="10" label="选项10"></vxe-option>
      <vxe-option value="11" label="选项11"></vxe-option>
      <vxe-option value="12" label="选项12"></vxe-option>
      <vxe-option value="13" label="选项13"></vxe-option>
      <vxe-option value="14" label="选项14"></vxe-option>
      <vxe-option value="15" label="选项15"></vxe-option>
      <vxe-option value="16" label="选项16"></vxe-option>
      <vxe-option value="17" label="选项17"></vxe-option>
      <vxe-option value="18" label="选项18"></vxe-option>
      <vxe-option value="19" label="选项19"></vxe-option>
      <vxe-option value="20" label="选项20"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const popupConfig = {
      width: 400,
      height: 500
    }
    return {
      val1: [],
      popupConfig
    }
  }
}
</script>
```

#### 可新增

**可新增**：通过 `allow-create` 启用可新增功能，当搜索后选项不存在时，可以手动新增选项；当输入的值不在 `options` 选项中时，可以通过 `lazy-options` 来自定义。

**注意事项**：由于新增的数据是以输入值作为 value 的，应该避免输入值与选项列表中的值冲突，否则将会影响部分功能出问题

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可新增" clearable filterable allow-create>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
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

#### 操作按钮

**操作按钮**：通过 `show-checked-button` 启用全选按钮、`show-clear-button` 清除按钮、`show-close-button` 关闭按钮等

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="显示操作按钮" multiple clearable show-total-button show-checked-button show-clear-button show-close-button>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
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

**自动关闭**：通过 `checked-closable`, `clear-closable` 设置点击操作按钮后自动关闭

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="显示操作按钮" multiple clearable show-total-button show-checked-button show-clear-button checked-closable clear-closable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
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

#### 触发方式

**触发方式**：通过 `popup-config`.`trigger` 来设置下拉面板的触发方式

```vue
<template>
  <div>
    <vxe-select v-model="val1" :popup-config="popupConfig" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const popupConfig = {
      trigger: 'default'
    }
    return {
      val1: [],
      popupConfig
    }
  }
}
</script>
```

**设置为点击图标触发**：演示 `select` 的设置为点击图标触发

```vue
<template>
  <div>
    <vxe-select v-model="val1" :popup-config="popupConfig" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const popupConfig = {
      trigger: 'icon'
    }
    return {
      val1: [],
      popupConfig
    }
  }
}
</script>
```

**设置为手动触发**：演示 `select` 的设置为手动触发

```vue
<template>
  <div>
    <vxe-select ref="selectRef" v-model="val1" :popup-config="popupConfig" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
      <vxe-option value="4" label="选项4"></vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
      <vxe-option value="6" label="选项6"></vxe-option>
      <vxe-option value="7" label="选项7"></vxe-option>
      <vxe-option value="8" label="选项8"></vxe-option>
    </vxe-select>

    <vxe-button @click="toggleEvent">切换</vxe-button>
    <vxe-button @click="showEvent">打开</vxe-button>
    <vxe-button @click="hideEvent">关闭</vxe-button>
  </div>
</template>

<script>
export default {
  data() {
    const popupConfig = {
      trigger: 'manual'
    }
    return {
      val1: [],
      popupConfig
    }
  },
  methods: {
    toggleEvent() {
      const $select = this.$refs.selectRef
      if ($select) {
        $select.togglePanel()
      }
    },
    showEvent() {
      const $select = this.$refs.selectRef
      if ($select) {
        $select.showPanel()
      }
    },
    hideEvent() {
      const $select = this.$refs.selectRef
      if ($select) {
        $select.hidePanel()
      }
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义选项模板**：自定义选项样式/自定义模板

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="自定义某一行模板" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3">
        <template #default="{ option }">
          <span style="color: red">
            <i class="vxe-icon-question-circle-fill"></i>
            <span>{{ option.label }}</span>
          </span>
        </template>
      </vxe-option>
      <vxe-option value="4" label="选项4">
        <template #default>
          <span style="color: green">
            <i class="vxe-icon-question-circle-fill"></i>
            <span>选项4</span>
          </span>
        </template>
      </vxe-option>
      <vxe-option value="5" label="选项5"></vxe-option>
    </vxe-select>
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

**自定义顶部和底部**：通过自定义插槽实现顶部和底部，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="自定义头部和底部" multiple clearable>
      <template #default>
        <vxe-option value="1" label="选项1"></vxe-option>
        <vxe-option value="2" label="选项2"></vxe-option>
        <vxe-option value="3" label="选项3"></vxe-option>
        <vxe-option value="4" label="选项4"></vxe-option>
        <vxe-option value="5" label="选项5"></vxe-option>
        <vxe-option value="6" label="选项6"></vxe-option>
        <vxe-option value="7" label="选项7"></vxe-option>
        <vxe-option value="8" label="选项8"></vxe-option>
      </template>

      <template #header>
        <vxe-button mode="text" status="primary">按钮1</vxe-button>
        <vxe-button mode="text" status="error">按钮2</vxe-button>
      </template>

      <template #option="{ option }">
        <div>-- {{ option.label }} --</div>
      </template>

      <template #footer>
        <vxe-button mode="text" status="primary">新增</vxe-button>
        <vxe-button mode="text" status="error">更多</vxe-button>
        <span>已选 {{ val1.length }} 条</span>
      </template>
    </vxe-select>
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

#### 虚拟滚动（大量数据选项）

**虚拟滚动**：默认情况下，当数据量过大时会自动启用，启用规则由 `virtual-y-config` 决定

**注意事项**：注：大数据量需请使用 `options` 配置数据源

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadList(100)">加载100条</vxe-button>
      <vxe-button @click="loadList(500)">加载500条</vxe-button>
      <vxe-button @click="loadList(1000)">加载1k条</vxe-button>
    </p>
    <vxe-select v-model="val1" :options="opts1" :loading="loading" clearable filterable>
      <vxe-option v-for="item in opts1" :key="item.value" :value="item.value" :label="item.label"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null,
      loading: false,
      opts1: []
    }
  },
  methods: {
    loadList(size) {
      const list = []
      this.loading = true
      for (let i = 0; i < size; i++) {
        list.push({
          value: `${i}`,
          label: `选项 ${i}`
        })
      }
      setTimeout(() => {
        this.opts1 = list
        this.loading = false
      }, 300)
    }
  },
  created() {
    this.loadList(50)
  }
}
</script>
```

### 2. 配置式

#### 可清除

**可清除**：演示 `select` 的可清除，通过 `clearable` 开启后，鼠标悬停在输入框上时才会显示清除按钮

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      filterable: true,
      placeholder: '可搜索',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

#### 禁用

**禁用下拉框**：通过 `disabled` 开启禁用状态

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="禁用选项" :options="opts1" disabled></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const opts1 = [
      { label: '1111', value: '1' },
      { label: '2222', value: '2' },
      { label: '3333', value: '3' },
      { label: '4444', value: '4' },
      { label: '5555', value: '5' },
      { label: '6666', value: '6' },
      { label: '7777', value: '7' },
      { label: '8888', value: '8' },
      { label: '9999', value: '9' },
      { label: '1010', value: '10' },
      { label: '1111', value: '11' }
    ]
    return {
      val1: null,
      opts1
    }
  }
}
</script>
```

**禁用指定选项**：演示 `select` 的禁用指定选项

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="禁用选项" :options="opts1"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const opts1 = [
      { label: '1111', value: '1', disabled: true },
      { label: '2222', value: '2', disabled: false },
      { label: '3333', value: '3', disabled: false },
      { label: '4444', value: '4', disabled: false },
      { label: '5555', value: '5', disabled: true },
      { label: '6666', value: '6', disabled: true },
      { label: '7777', value: '7', disabled: false },
      { label: '8888', value: '8', disabled: false },
      { label: '9999', value: '9', disabled: false },
      { label: '1010', value: '10', disabled: false },
      { label: '1111', value: '11', disabled: false }
    ]
    return {
      val1: null,
      opts1
    }
  }
}
</script>
```

#### 宽度

**宽度**：通过 `width` 设置宽度

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions1"></vxe-select>
    <vxe-select v-model="val2" v-bind="selectOptions2"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions1 = {
      width: 300,
      placeholder: '固定宽度 300px',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    const selectOptions2 = {
      width: '80%',
      placeholder: '百分比宽度 80%',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions1,
      val2: null,
      selectOptions2
    }
  }
}
</script>
```

#### 单选框

**单选框**：通过 `show-checkbox`显示单选框

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      showRadio: true,
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

#### 加载中

**加载中**：当下拉框数据异步获取时，可以设置为加载中状态

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      loading: true,
      options: []
    }
    return {
      val1: [],
      selectOptions
    }
  },
  created() {
    this.selectOptions.loading = true
    setTimeout(() => {
      this.selectOptions.options = [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
      this.selectOptions.loading = false
    }, 1000)
  }
}
</script>
```

#### 显示徽标

**显示徽标**：通过 `show-badge` 和 `badge-config`.`count` 显示徽标数值

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      showBadge: true,
      badgeConfig: {
        count: 36
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

**显示文本**：通过 `badge-config`.`text` 显示文本

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      showBadge: true,
      badgeConfig: {
        text: 'New'
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

**显示小圆点**：通过 `badge-config`.`dot` 显示小圆点

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      showBadge: true,
      badgeConfig: {
        dot: true
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

#### 本地搜索

**本地搜索**：通过 `filterable` 开启本地搜索功能

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      filterable: true,
      clearable: true,
      placeholder: '本地搜索',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

**自定义搜索**：通过 `filter-config`.`filterMethod` 自定义搜索方法的处理逻辑

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      filterable: true,
      clearable: true,
      placeholder: '本地搜索',
      filterConfig: {
        filterMethod({ searchValue, option }) {
          return option.label && option.label.indexOf(searchValue) > -1
        }
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

#### 远程搜索

**远程搜索**：启用 `remote` 和 `filterable` 配合 `remote-config`.`queryMethod` 自定义调用后端接口处理方法

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
// 模拟后端接口
const getApiList = (quert) => {
  const allList = [
    { value: 1001, label: 'table' },
    { value: 1002, label: 'grid' },
    { value: 1003, label: 'button' },
    { value: 1004, label: 'toolbar' },
    { value: 1005, label: 'tooltip' },
    { value: 1006, label: 'pager' },
    { value: 1007, label: 'print' },
    { value: 1008, label: 'export' },
    { value: 1009, label: 'import' },
    { value: 1010, label: 'select' },
    { value: 1012, label: 'checkbox' },
    { value: 1013, label: 'group' }
  ]
  return new Promise((resolve) => {
    setTimeout(() => {
      const list = allList.filter((item) => item.label.toLowerCase().indexOf(`${quert.searchValue}`.toLowerCase()) > -1)
      resolve(list)
    }, 200)
  })
}
export default {
  data() {
    const selectOptions = {
      clearable: true,
      filterable: true,
      remote: true,
      placeholder: '远程搜索',
      options: [],
      remoteConfig: {
        async queryMethod({ searchValue }) {
          const list = await getApiList({ searchValue })
          selectOptions.options = list
        }
      }
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

#### 分组

**分组**：演示 `select` 的分组

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="分组配置式" :option-groups="opts1"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const opts1 = [
      {
        label: '组1',
        options: [
          { label: '1-1', value: '11' },
          { label: '1-2', value: '10' }
        ]
      },
      {
        label: '组2',
        options: [
          { label: '2-1', value: '21' },
          { label: '2-2', value: '22' }
        ]
      }
    ]
    return {
      val1: null,
      opts1
    }
  }
}
</script>
```

#### 空值

**空值**：默认是 null，当需要特定值时，可以通过 `empty-value` 来设置空值

```vue
<template>
  <div>
    <div>
      <vxe-select v-model="val1" v-bind="selectOptions1"></vxe-select>
      <span>{{ '' + val1 }}</span>
    </div>
    <div>
      <vxe-select v-model="val2" v-bind="selectOptions2"></vxe-select>
      <span>{{ '' + val2 }}</span>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions1 = {
      clearable: true,
      filterable: true,
      placeholder: '默认 null',
      options: [
        { value: '1001', label: 'table' },
        { value: '1002', label: 'grid' },
        { value: '1003', label: 'button' },
        { value: '1004', label: 'toolbar' },
        { value: '1005', label: 'tooltip' },
        { value: '1006', label: 'pager' },
        { value: '1007', label: 'print' },
        { value: '1008', label: 'export' },
        { value: '1009', label: 'import' },
        { value: '1010', label: 'select' },
        { value: '1012', label: 'checkbox' },
        { value: '1013', label: 'group' }
      ]
    }
    const selectOptions2 = {
      clearable: true,
      filterable: true,
      placeholder: "自定义 ''",
      emptyValue: '',
      options: [
        { value: '1001', label: 'table' },
        { value: '1002', label: 'grid' },
        { value: '1003', label: 'button' },
        { value: '1004', label: 'toolbar' },
        { value: '1005', label: 'tooltip' },
        { value: '1006', label: 'pager' },
        { value: '1007', label: 'print' },
        { value: '1008', label: 'export' },
        { value: '1009', label: 'import' },
        { value: '1010', label: 'select' },
        { value: '1012', label: 'checkbox' },
        { value: '1013', label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions1,
      val2: '',
      selectOptions2
    }
  }
}
</script>
```

#### 默认值

**默认值**：通过 `default-config`.`selectMode` 可以提前设置默认值，会在初始化的时候触发一次默认值行为

**注意事项**：当绑定值为 null 或 undefined 且首次初始化时自动触发默认值行为

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      placeholder: '默认第一条',
      defaultConfig: {
        selectMode: 'first'
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

**默认行为**：异步加载，会在首次加载完成后触发默认行为

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      loading: false,
      placeholder: '默认最后一条',
      defaultConfig: {
        selectMode: 'last'
      },
      options: []
    }
    return {
      val1: null,
      selectOptions
    }
  },
  created() {
    this.selectOptions.loading = true
    setTimeout(() => {
      this.selectOptions.loading = false
      this.selectOptions.options = [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }, 500)
  }
}
</script>
```

#### 多选

**多选**：演示 `select` 的多选

**注意事项**：需要注意，value 值不能包含逗号，逗号属于分割值

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      multiple: true,
      clearable: true,
      placeholder: '多选',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

**最大显示数量**：当已选很多时，可以设置最多显示多少个已选

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      multiple: true,
      clearable: true,
      placeholder: '多选',
      multiCharOverflow: 2,
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

#### 复选框

**复选框**：通过 `show-checkbox`显示复选框

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      multiple: true,
      showCheckbox: true,
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

#### 限制最大数量

**限制多选的最大选择数量**：演示 `select` 的限制多选的最大选择数量

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      multiple: true,
      clearable: true,
      max: 3,
      placeholder: '限制数量',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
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
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      popupConfig: {
        width: 400,
        height: 500
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' },
        { value: 1014, label: 'switch' },
        { value: 1015, label: 'tag' },
        { value: 1016, label: 'slider' },
        { value: 1017, label: 'tabs' },
        { value: 1018, label: 'text-ellipsis' },
        { value: 1019, label: 'input' },
        { value: 10120, label: 'menu' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

#### 可新增

**可新增**：通过 `allow-create` 启用可新增功能，当搜索后选项不存在时，可以手动新增选项；当输入的值不在 `options` 选项中时，可以通过 `lazy-options` 来自定义。

**注意事项**：由于新增的数据是以输入值作为 value 的，应该避免输入值与选项列表中的值冲突，否则将会影响部分功能出问题

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可新增" :options="opts1" clearable filterable allow-create></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const opts1 = [
      { value: 1001, label: 'table' },
      { value: 1002, label: 'grid' },
      { value: 1003, label: 'button' },
      { value: 1004, label: 'toolbar' },
      { value: 1005, label: 'tooltip' },
      { value: 1006, label: 'pager' },
      { value: 1007, label: 'print' },
      { value: 1008, label: 'export' },
      { value: 1009, label: 'import' },
      { value: 1010, label: 'select' },
      { value: 1012, label: 'checkbox' },
      { value: 1013, label: 'group' }
    ]
    return {
      val1: null,
      opts1
    }
  }
}
</script>
```

#### 操作按钮

**操作按钮**：通过 `show-checked-button` 启用全选按钮、`show-clear-button` 清除按钮、`show-close-button` 关闭按钮等

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      multiple: true,
      clearable: true,
      showTotalButton: true,
      showCheckedButton: true,
      showClearButton: true,
      showCloseButton: true,
      placeholder: '显示操作按钮',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

**自动关闭**：通过 `checked-closable`, `clear-closable` 设置点击操作按钮后自动关闭

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      multiple: true,
      clearable: true,
      showTotalButton: true,
      showCheckedButton: true,
      showClearButton: true,
      checkedClosable: true,
      clearClosable: true,
      placeholder: '显示操作按钮',
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

#### 触发方式

**触发方式**：通过 `popup-config`.`trigger` 来设置下拉面板的触发方式

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      popupConfig: {
        trigger: 'default'
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

**设置为点击图标触发**：演示 `select` 的设置为点击图标触发

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      popupConfig: {
        trigger: 'icon'
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  }
}
</script>
```

**设置为手动触发**：演示 `select` 的设置为手动触发

```vue
<template>
  <div>
    <vxe-select ref="selectRef" v-model="val1" v-bind="selectOptions"></vxe-select>

    <vxe-button @click="toggleEvent">切换</vxe-button>
    <vxe-button @click="showEvent">打开</vxe-button>
    <vxe-button @click="hideEvent">关闭</vxe-button>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      popupConfig: {
        trigger: 'manual'
      },
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  },
  methods: {
    toggleEvent() {
      const $select = this.$refs.selectRef
      if ($select) {
        $select.togglePanel()
      }
    },
    showEvent() {
      const $select = this.$refs.selectRef
      if ($select) {
        $select.showPanel()
      }
    },
    hideEvent() {
      const $select = this.$refs.selectRef
      if ($select) {
        $select.hidePanel()
      }
    }
  }
}
</script>
```

#### 自定义插槽模板

**自定义插槽模板**：通过自定义插槽实现内容，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="自定义某一行模板" :options="opts1" clearable>
      <template #opt3="{ option }">
        <span style="color: red">
          <i class="vxe-icon-question-circle-fill"></i>
          <span>{{ option.label }}</span>
        </span>
      </template>

      <template #opt4="{ option }">
        <span style="color: green">
          <i class="vxe-icon-question-circle-fill"></i>
          <span>{{ option.label }}</span>
        </span>
      </template>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const opts1 = [
      { label: '1111', value: '1' },
      { label: '2222', value: '2' },
      { label: '3333', value: '3', slots: { default: 'opt3' } },
      { label: '4444', value: '4', slots: { default: 'opt4' } },
      { label: '5555', value: '5' },
      { label: '6666', value: '6' }
    ]
    return {
      val1: [],
      opts1
    }
  }
}
</script>
```

**自定义顶部和底部**：通过自定义插槽实现顶部和底部，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="自定义插槽模板" :options="opts1" multiple clearable>
      <template #header>
        <vxe-button mode="text" status="primary">按钮1</vxe-button>
        <vxe-button mode="text" status="error">按钮2</vxe-button>
      </template>

      <template #option="{ option }">
        <div>-- {{ option.label }} --</div>
      </template>

      <template #footer>
        <vxe-button mode="text" status="primary">新增</vxe-button>
        <vxe-button mode="text" status="error">更多</vxe-button>
        <span>已选 {{ val1.length }} 条</span>
      </template>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const opts1 = [
      { label: '1111', value: '1' },
      { label: '2222', value: '2' },
      { label: '3333', value: '3' },
      { label: '4444', value: '4' },
      { label: '5555', value: '5' },
      { label: '6666', value: '6' },
      { label: '7777', value: '7' },
      { label: '8888', value: '8' }
    ]
    return {
      val1: [],
      opts1
    }
  }
}
</script>
```

#### 虚拟滚动（大量数据选项）

**虚拟滚动**：默认情况下，当数据量过大时会自动启用，启用规则由 `virtual-y-config` 决定

**理论上限**：理论上限：最大可以支持 80w 行。

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadList(1000)">加载1k条</vxe-button>
      <vxe-button @click="loadList(10000)">加载1w条</vxe-button>
      <vxe-button @click="loadList(100000)">加载10w条</vxe-button>
      <vxe-button @click="loadList(300000)">加载30w条</vxe-button>
    </p>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const selectOptions = {
      loading: false,
      clearable: true,
      filterable: true,
      options: []
    }
    return {
      val1: null,
      selectOptions
    }
  },
  methods: {
    loadList(size) {
      const list = []
      this.selectOptions.loading = true
      for (let i = 0; i < size; i++) {
        list.push({
          value: `${i}`,
          label: `选项 ${i}`
        })
      }
      setTimeout(() => {
        const startTime = Date.now()
        this.selectOptions.options = list
        this.selectOptions.loading = false
        this.$nextTick(() => {
          VxeUI.modal.message({
            content: `加载时间 ${Date.now() - startTime} 毫秒`,
            status: 'success'
          })
        })
      }, 300)
    }
  },
  created() {
    this.loadList(50)
  }
}
</script>
```

**性能优化**：也可以通过方法 `loadData` 或 `reloadData` 来加载数据，阻断数据双向绑定，渲染性能可再提升 5 ~ 20 倍。

```vue
<template>
  <div>
    <p>
      <vxe-button @click="loadList(1000)">加载1k条</vxe-button>
      <vxe-button @click="loadList(10000)">加载1w条</vxe-button>
      <vxe-button @click="loadList(100000)">加载10w条</vxe-button>
      <vxe-button @click="loadList(300000)">加载30w条</vxe-button>
      <vxe-button @click="loadList(500000)">加载50w条</vxe-button>
    </p>
    <vxe-select ref="selectRef" v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const selectOptions = {
      loading: false,
      clearable: true,
      filterable: true
    }
    return {
      val1: null,
      selectOptions
    }
  },
  methods: {
    loadList(size) {
      const list = []
      this.selectOptions.loading = true
      for (let i = 0; i < size; i++) {
        list.push({
          value: `${i}`,
          label: `选项 ${i}`
        })
      }
      setTimeout(() => {
        const $select = this.$refs.selectRef
        if ($select) {
          const startTime = Date.now()
          $select.reloadData(list).then(() => {
            VxeUI.modal.message({
              content: `加载时间 ${Date.now() - startTime} 毫秒`,
              status: 'success'
            })
          })
        }
        this.selectOptions.loading = false
      }, 300)
    }
  },
  created() {
    this.loadList(50)
  }
}
</script>
```

#### 实现人员选择

**实现人员选择**：演示 `select` 的实现人员选择

**注意事项**：每一行都必须存在高度，当内容超出默认高度时，可以通过 `option-config`.`height` 来自定义选项高度

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions">
      <template #option="{ option }">
        <div class="user-select-item">
          <img :src="option.url" class="user-select-img" />
          <span class="user-select-name">
            <span>{{ option.label }}</span>
            <span v-if="option.status" :class="['user-select-status', option.status]">{{ getUserStatus(option.status) }}</span>
          </span>
        </div>
      </template>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      multiple: true,
      filterable: true,
      clearable: true,
      showCheckbox: true,
      showCloseButton: true,
      placeholder: '人员选择',
      optionConfig: {
        height: 40
      },
      popupConfig: {
        width: 300,
        height: 420
      },
      options: [
        { label: '张三', value: '1', status: 'dimission', url: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' },
        { label: '小明', value: '2', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar2.jpeg' },
        { label: '老刘', value: '3', status: 'trial', url: 'https://vxeui.com/resource/avatarImg/avatar3.jpeg' },
        { label: '李四', value: '4', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar4.jpeg' },
        { label: '老六', value: '5', status: 'trial', url: 'https://vxeui.com/resource/avatarImg/avatar5.jpeg' },
        { label: '王五', value: '6', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar6.jpeg' },
        { label: '小陈', value: '7', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar7.jpeg' },
        { label: '老徐', value: '8', status: 'dimission', url: 'https://vxeui.com/resource/avatarImg/avatar8.jpeg' },
        { label: '小瑞', value: '9', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar9.jpeg' },
        { label: '小马', value: '10', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar10.jpeg' },
        { label: '小徐', value: '11', status: 'trial', url: 'https://vxeui.com/resource/avatarImg/avatar11.jpeg' },
        { label: '小三', value: '12', status: 'dimission', url: 'https://vxeui.com/resource/avatarImg/avatar12.jpeg' },
        { label: '老李', value: '13', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar13.jpeg' },
        { label: '小四', value: '14', status: '', url: 'https://vxeui.com/resource/avatarImg/avatar14.jpeg' },
        { label: '小李', value: '15', status: 'trial', url: 'https://vxeui.com/resource/avatarImg/avatar15.jpeg' }
      ]
    }
    return {
      val1: [],
      selectOptions
    }
  },
  methods: {
    getUserStatus(status) {
      switch (status) {
        case 'dimission':
          return '离职'
        case 'trial':
          return '试用期'
      }
      return ''
    }
  }
}
</script>

<style lang="scss" scoped>
.user-select-item {
  position: relative;
  height: 40px;
  display: flex;
  flex-direction: row;
  align-items: center;
}
.user-select-img {
  width: 30px;
  height: 30px;
  border-radius: 50%;
}
.user-select-name {
  padding-left: 5px;
}
.user-select-status {
  font-size: 12px;
  position: absolute;
  top: 0;
  padding-left: 5px;
  &.dimission {
    color: red;
  }
  &.trial {
    color: orange;
  }
}
</style>
```

### 3. 滚动条

#### 原生滚动条

##### 使用滚动条

**原生滚动条**：演示 `select` 的原生滚动条

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      useScrollbar: false,
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

#### 虚拟滚动条

##### 使用滚动条

**虚拟滚动条**：默认是使用原生滚动条，可以通过 `use-scrollbar` 使用虚拟滚动条

```vue
<template>
  <div>
    <vxe-select v-model="val1" v-bind="selectOptions"></vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    const selectOptions = {
      clearable: true,
      useScrollbar: true,
      options: [
        { value: 1001, label: 'table' },
        { value: 1002, label: 'grid' },
        { value: 1003, label: 'button' },
        { value: 1004, label: 'toolbar' },
        { value: 1005, label: 'tooltip' },
        { value: 1006, label: 'pager' },
        { value: 1007, label: 'print' },
        { value: 1008, label: 'export' },
        { value: 1009, label: 'import' },
        { value: 1010, label: 'select' },
        { value: 1012, label: 'checkbox' },
        { value: 1013, label: 'group' }
      ]
    }
    return {
      val1: null,
      selectOptions
    }
  }
}
</script>
```

### 4. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="请选择" permission-code="HomePage" title="有权限">
      <vxe-option v-for="num in 3" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="请选择" permission-code="AddUserBtn1" title="权限被禁用">
      <vxe-option v-for="num in 3" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val3" placeholder="请选择" permission-code="UserDownloadPage" title="无权限显示">
      <vxe-option v-for="num in 3" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: null,
      val2: null,
      val3: null
    }
  }
}
</script>
```

## API

### vxe-select Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | string \| number \| string[] \| number[] |  |  |  | v-model 绑定值 |  |
| width | string \| number |  |  | 3.18.4 | 宽度 |  |
| empty-value | VxeSelectPropTypes.EmptyValue | 默认 null，继承 setConfig.emptyValue | ""\|null\|undefined | 3.16.24 | 当清空时的值，默认为 null，可以自定义设置 |  |
| max | string \| number |  |  |  | 限制最大可选数量，默认无限制 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| multiple | boolean |  | false |  | 是否多选 |  |
| multi-char-overflow | number, string | 默认 8，继承 setConfig.select.multiCharOverflow |  |  | 只对 multiple 有效，设置多选中每个选项显示值的最大个数，如果超出显示省略号；如果为 -1 则关闭 |  |
| clearable | boolean |  | false |  | 当有值时，是否在右侧显示清除按钮 |  |
| placeholder | string | 请选择 |  |  | 空值显示的占位符 |  |
| show-radio | boolean | false |  | 3.14.18 | 是否显示单选框 |  |
| radio-config | VxeSelectPropTypes.RadioConfig |  |  | 3.14.18 | 单选框配置项 |  |
| radio-config.showIcon |  | true |  |  | 显示图标 |  |
| radio-config.trigger | string | option | icon,option |  | 触发方式 |  |
| show-checkbox | boolean | false |  | 3.14.18 | 是否显示复选框 |  |
| checkbox-config | VxeSelectPropTypes.CheckboxConfig |  |  | 3.14.18 | 复选框配置项 |  |
| checkbox-config.showIcon |  | true |  |  | 显示图标 |  |
| checkbox-config.trigger | string | option | icon,option |  | 触发方式 |  |
| class-name | string \| (({}) => string) |  |  |  | 给选择器附加 className |  |
| popup-class-name | string \| (({}) => string) |  |  |  | 不建议使用，请使用 popup-config.className | ⚠️不建议使用 |
| disabled | boolean | false |  |  | 是否禁用 |  |
| prefix-icon | string |  |  |  | 头部图标 |  |
| placement | string | bottom | top, bottom |  | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| default-config | VxeSelectPropTypes.DefaultConfig |  |  | 3.10.0 | 默认值配置项（当值为 null 或 undefined 时且首次初始化时自动触发默认值行为） |  |
| default-config.selectMode | string |  | all,first,last |  | 默认选择模式，默认选中行为只会在初始化时触发一次 |  |
| lazy-options | any[] |  |  | 3.9.32 | 当使用远程加载或其他方式渲染绑定的值为不存在的数据，无法正确回显时可以使用该参数，允许使用额外的选项列表用来回显数据 |  |
| options | any[] |  |  |  | 下拉选项列表 |  |
| option-props | any | { value, label } |  |  | 下拉选项属性参数配置 |  |
| option-groups | any[] |  |  |  | 下拉分组选项列表 |  |
| option-group-props | any | { options, label } |  |  | 下拉分组选项属性参数配置 |  |
| option-config | any | 继承 setConfig.select.optionConfig |  |  | 选项配置信息 |  |
| option-config.useKey | boolean | false |  |  | 是否需要为每一选项的 VNode 设置 key 属性 |  |
| option-config.keyField | string | _X_OPTION_KEY |  |  | 自定义选项数据唯一主键的字段名（默认自动生成） |  |
| option-config.height | number |  |  | 3.10.0 | 自定义选项高度 |  |
| option-id | string | 默认 _X_OPTION_KEY，继承 setConfig.select.optionId |  |  | 已废弃，被 option-config.keyField 替换 | ❌ 已废弃 |
| option-key | boolean | false |  |  | 已废弃，被 option-config.useKey 替换 | ❌ 已废弃 |
| filterable | boolean | false |  |  | 是否启用下拉过滤功能 |  |
| filter-method | ({ searchValue, option, group, value }) => boolean |  |  |  | 已废弃，被 filter-config.filterMethod 替换 | ❌ 已废弃 |
| filter-config | any |  |  | 3.12.0 | 筛选配置项 |  |
| filter-config.clearOnClose | boolean | false |  |  | 是否在关闭下拉面板时自动清空筛选条件 |  |
| filter-config.filterMethod | ({ searchValue, option, group, value }) => boolean |  |  |  | 自定义查找方法 |  |
| remote | boolean | false |  | 3.2.0 | 是否启用远程搜索 |  |
| remote-method | ({ searchValue }) => Promise<void> |  |  | 3.2.0 | 已废弃，被 remote-config.queryMethod 替换 | ❌ 已废弃 |
| remote-config | any |  |  | 3.4.12 | 远程配置项 |  |
| remote-config.enabled | boolean | true |  |  | 是否启用 |  |
| remote-config.autoLoad | boolean | true |  |  | 当列表为空时，是否默认自动调用远程方法 |  |
| remote-config.clearOnClose | boolean | false |  | 3.12.0 | 是否在关闭下拉面板时自动清空筛选条件 |  |
| remote-config.queryMethod | ({ searchValue, value }) => Promise<void> |  |  |  | 远程方法 |  |
| allow-create | boolean | false |  | 3.4.2 | 是否允许手动新增选项 |  |
| show-total-button | boolean | false |  | 3.7.6 | 是否显示已选数量按钮 |  |
| show-checked-button | boolean | false |  | 3.7.6 | 是否显示全选按钮 |  |
| show-clear-button | boolean | false |  | 3.7.6 | 是否显示清除按钮 |  |
| show-close-button | boolean | false |  | 3.14.18 | 是否显示关闭按钮 |  |
| checked-closable | boolean | false |  | 3.14.18 | 点击全选按钮是否自动关闭下拉面板 |  |
| clear-closable | boolean | false |  | 3.14.18 | 点击清除按钮是否自动关闭下拉面板 |  |
| transfer | boolean | 默认 false，继承 setConfig.select.transfer |  |  | 不建议使用，请使用 popup-config.transfer | ⚠️不建议使用 |
| z-index | number |  |  | 3.9.21 | 不建议使用，请使用 popup-config.placement | ⚠️不建议使用 |
| popup-config | any |  |  | 3.11.0 | 下拉面板配置项 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 3.13.18 | 默认显示下拉面板的方向 |  |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |  |
| popup-config.width | number, string |  |  |  | 宽度 |  |
| popup-config.height | number, string |  |  |  | 高度 |  |
| popup-config.zIndex | number, string |  |  | 3.11.45 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |  |
| popup-config.transfer | boolean |  |  | 3.12.0 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |  |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |  |
| popup-config.className | string \| (({}) => string) |  |  |  | 附加 className |  |
| scroll-y | any |  |  | 3.1.26 | 已废弃，请使用 virtual-y-config | ❌ 已废弃 |
| scroll-y.enabled | boolean | true |  |  | 已废弃，被 virtual-y-config 替换 | ❌ 已废弃 |
| scroll-y.gt | number | 50 |  |  | 已废弃，请使用 virtual-y-config.gt | ❌ 已废弃 |
| scroll-y.oSize | number | 2 |  |  | 已废弃，请使用 virtual-y-config.oSize | ❌ 已废弃 |
| virtual-y-config | any |  |  | 3.4.12 | 纵向滚动配置 |  |
| virtual-y-config.enabled | boolean | true |  |  | 纵向滚动配置 |  |
| virtual-y-config.gt | number | 50 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false（注：启用纵向虚拟滚动之后将不能支持动态行高） |  |
| virtual-y-config.oSize | number | 2 |  |  | 指定每次渲染的数据额外数据，额外数据越大渲染次数就越少，但每次渲染耗时就越久 |  |
| show-badge | boolean | false |  | 3.20.16 | 显示徽标 |  |
| badge-config | VxeSelectPropTypes.BadgeConfig |  |  | 3.20.16 | 徽标配置项 |  |
| badge-config.content | string \| number |  |  |  |  |  |
| badge-config.count | number |  |  |  |  |  |
| badge-config.dot | boolean | false |  |  |  |  |
| badge-config.max | number | 99 |  |  |  |  |
| scrollbar-config | VxeSelectPropTypes.ScrollbarConfig |  |  | 3.20.11 | 滚动条配置项 |  |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |  |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |  |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |  |
| scrollbar-config.xConfig |  |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 3.19.5 |  |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |  |
| scrollbar-config.className | string |  |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |  |
| scrollbar-config.viewClassName | string |  |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-select Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| prefix |  | {} |  |  | 自定义前缀图标模板 |
| header |  | {} |  |  | 自定义弹窗容器头部模板 |
| option |  | { option } |  |  | 自定义弹窗容器选项模板 |
| footer |  | {} |  |  | 自定义弹窗容器底部模板 |

### vxe-select Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| click |  | { visible, triggerButton, $event } |  |  | 在点击时触发该事件 |
| change |  | { value, option, $event } |  |  | 在值发生改变时触发该事件 |
| default-change |  | { value, $event } |  | 3.10.41 | 用于 default-config，当触发默认值改变时会触发该事件 |
| all-change |  | { value, $event } |  | 3.8.0 | 用于 show-checked-button 在点击全选时会触发该事件 |
| clear |  | { $event } |  |  | 在点击右侧清除按钮时触发该事件 |
| focus |  | { $event } |  |  | 在输入框聚焦时触发该事件 |
| blur |  | { $event } |  |  | 在输入框失焦时触发该事件 |
| visible-change |  | { visible } |  | 3.4.3 | 下拉面板显示或隐藏时会触发该事件 |

### vxe-select Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| isPanelVisible() | Promise |  |  |  | 判断下拉面板是否可视 |
| togglePanel() | Promise |  |  |  | 切换下拉面板 |
| showPanel() | Promise |  |  |  | 显示下拉面板 |
| hidePanel() | Promise |  |  |  | 隐藏下拉面板 |
| refreshOption() | Promise |  |  |  | 刷新选项（对于动态修改显示/隐藏选项等场景下可能会用到） |
| focus() | Promise |  |  |  | 使选择器获取焦点 |
| blur() | Promise |  |  |  | 使选择器失去焦点 |
| loadData(data) | Promise | data: array |  | 3.1.26 | 加载数据 |
| reloadData(data) | Promise | data: array |  | 3.1.26 | 加载数据并清除所有状态 |

### vxe-option Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | string \| number |  |  |  | v-model 绑定值 |  |
| label | string \| number \| boolean |  |  |  | 显示内容 |  |
| visible | boolean | true |  |  | 是否显示 |  |
| class-name | string \| ((params: { option }) => string) |  |  |  | 附加 className |  |
| disabled | boolean |  |  |  | 是否禁用 |  |

### vxe-option Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {option} |  |  | 自定义选项显示内容模板 |

### vxe-optgroup Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| label | string \| number |  |  |  | 显示内容 |  |
| visible | boolean | true |  |  | 是否显示 |  |
| class-name | string \| ((params: { option }) => string) |  |  |  | 附加 className |  |
| disabled | boolean |  |  |  | 是否禁用 |  |

### vxe-optgroup Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {option} |  |  | 自定义选项显示内容模板 |

## 已知差异

- v3 的 API 表中 v-model 绑定值属性名为 `value`（v4 为 `model-value`），模板中 `v-model` 用法不变。
- 其余属性、事件、方法与 v4 一致，仅版本号为 3.x 系列（如 `show-radio` 为 3.14.18、`popup-config` 为 3.11.0）。
- 已废弃属性同 v4：`filter-method`、`remote-method`、`scroll-y`、`option-id`、`option-key`、`placement`、`transfer`、`z-index`，新代码不要使用。
