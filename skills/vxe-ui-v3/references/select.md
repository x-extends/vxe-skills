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

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null
    }
  }
})
</script>
```

## 关键用法模式

### 1. 单选与多选

`clearable` 有值时显示清除按钮；`multiple` 多选（绑定数组）；`max` 限制可选数量；`multi-char-overflow` 超出字符数显示省略号（`-1` 关闭）；`empty-value` 自定义清空时的值（默认 `null`）：

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可清除" clearable>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="多选" clearable multiple>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val3" placeholder="限制数量" max="3" clearable multiple>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val4" placeholder="多选" multi-char-overflow="2" clearable multiple>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: [],
      val3: [],
      val4: []
    }
  }
})
</script>
```

### 2. 选项内显示单选框/复选框

`show-radio`、`show-checkbox` 在选项前显示单选框/复选框（配合 `multiple`）；`radio-config`、`checkbox-config` 的 `trigger` 取值 `option`（点击选项）/`icon`（点击图标），`showIcon` 控制是否显示图标：

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="可清除" clearable show-radio>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="可清除" clearable multiple show-checkbox>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: []
    }
  }
})
</script>
```

### 3. 分组与数据式选项

`vxe-optgroup` 按 `label` 分组；数据式用 `options` 数组（`option-props` 默认 `{ value, label }`），分组用 `option-groups`（`option-group-props` 默认 `{ options, label }`）；`lazy-options` 用于远程数据回显：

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
    <vxe-select v-model="val2" placeholder="数据式" :options="opts1" clearable></vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeSelectPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const opts1: VxeSelectPropTypes.Options = [
      { value: 1001, label: 'table' },
      { value: 1002, label: 'grid' },
      { value: 1003, label: 'button' }
    ]
    return {
      val1: null,
      val2: null,
      opts1
    }
  }
})
</script>
```

### 4. 自定义选项模板

`vxe-option` 的 `#default` 插槽自定义单行内容（参数 `{ option }`）；`vxe-select` 的 `#header`、`#footer` 插槽自定义面板头/尾，`#option` 插槽统一自定义所有选项行；`prefix-icon` 设置前缀图标（或 `#prefix` 插槽）：

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="自定义某一行模板" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="3" label="选项3">
        <template #default="{ option }">
          <span style="color: red">
            <i class="vxe-icon-question-circle-fill"></i>
            <span>{{ option.label }}</span>
          </span>
        </template>
      </vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="自定义头部和底部" multiple clearable>
      <template #default>
        <vxe-option value="1" label="选项1"></vxe-option>
        <vxe-option value="2" label="选项2"></vxe-option>
      </template>
      <template #header>
        <vxe-button mode="text" status="primary">按钮1</vxe-button>
      </template>
      <template #footer>
        <span>已选 {{ val2.length }} 条</span>
      </template>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: []
    }
  }
})
</script>
```

### 5. 本地搜索与远程搜索

`filterable` 启用本地过滤；`filter-config.filterMethod` 自定义查找方法（参数 `{ searchValue, option, group, value }`）；远程搜索设置 `remote` + `remote-config.queryMethod`（异步方法内更新选项列表，`autoLoad` 控制列表为空时是否自动调用）；`allow-create` 允许手动新增选项：

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="本地搜索" clearable filterable>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="可搜索" :remote-config="remoteConfig" clearable filterable remote>
      <vxe-option v-for="item in opts1" :key="item.value" :value="item.value" :label="item.label"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val3" placeholder="可新增" clearable filterable allow-create>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeSelectPropTypes } from 'vxe-pc-ui'

// 模拟后端接口
const getApiList = (quert: any) => {
  const allList = [
    { value: 1001, label: 'table' },
    { value: 1002, label: 'grid' },
    { value: 1003, label: 'button' }
  ]
  return new Promise<{
    value: number
    label: string
  }[]>(resolve => {
    setTimeout(() => {
      const list = allList.filter(item => item.label.toLowerCase().indexOf(`${quert.searchValue}`.toLowerCase()) > -1)
      resolve(list)
    }, 200)
  })
}

export default Vue.extend({
  data () {
    const opts1: VxeSelectPropTypes.Options = []
    const remoteConfig: VxeSelectPropTypes.RemoteConfig = {}
    return {
      val1: null,
      val2: null,
      val3: null,
      opts1,
      remoteConfig
    }
  },
  created () {
    this.remoteConfig = {
      queryMethod: async ({ searchValue }) => {
        const list = await getApiList({ searchValue })
        this.opts1 = list
      }
    }
  }
})
</script>
```

### 6. 默认选中与空值

`default-config.selectMode` 取值 `all`（默认全选）/`first`（默认第一条）/`last`（默认最后一条），只在值为 null/undefined 且首次初始化时触发一次，触发时派发 `default-change` 事件；`empty-value` 自定义清空时的值：

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="默认第一条" :default-config="{selectMode: 'first'}">
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="默认 null" clearable>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val3" placeholder="自定义 ''" empty-value="" clearable>
      <vxe-option v-for="num in 15" :key="num" :value="num" :label="`选项${num}`"></vxe-option>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null,
      val3: ''
    }
  }
})
</script>
```

### 7. 下拉面板配置 popup-config

`popup-config.trigger` 取值 `default`/`icon`/`manual`（manual 时用实例方法 `togglePanel()/showPanel()/hidePanel()` 控制面板）；`width`、`height` 自定义面板尺寸；`placement`/`defaultPlacement` 控制方向；`transfer` 挂载到 body（嵌入表格/弹窗防遮挡）：

```vue
<template>
  <div>
    <vxe-select ref="selectRef" v-model="val1" :popup-config="popupConfig" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
    </vxe-select>

    <vxe-button @click="toggleEvent">切换</vxe-button>
    <vxe-button @click="showEvent">打开</vxe-button>
    <vxe-button @click="hideEvent">关闭</vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeSelectInstance, VxeSelectPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const popupConfig: VxeSelectPropTypes.PopupConfig = {
      trigger: 'manual'
    }
    return {
      val1: null,
      popupConfig
    }
  },
  methods: {
    toggleEvent () {
      const $select = this.$refs.selectRef as VxeSelectInstance
      if ($select) {
        $select.togglePanel()
      }
    },
    showEvent () {
      const $select = this.$refs.selectRef as VxeSelectInstance
      if ($select) {
        $select.showPanel()
      }
    },
    hideEvent () {
      const $select = this.$refs.selectRef as VxeSelectInstance
      if ($select) {
        $select.hidePanel()
      }
    }
  }
})
</script>
```

### 8. 操作按钮

多选场景可显示操作按钮：`show-total-button`（已选数量）、`show-checked-button`（全选）、`show-clear-button`（清除）、`show-close-button`（关闭）；`checked-closable`、`clear-closable` 控制点击后是否自动关闭面板：

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="显示操作按钮" multiple clearable show-total-button show-checked-button show-clear-button show-close-button>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="显示操作按钮" multiple clearable show-total-button show-checked-button show-clear-button checked-closable clear-closable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
      <vxe-option value="3" label="选项3"></vxe-option>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: [],
      val2: []
    }
  }
})
</script>
```

### 9. 尺寸、图标、加载与禁用

`size` 值域 `xlarge/large/default/medium/small/mini`；`prefix-icon` 前缀图标；`loading` 加载状态；`disabled` 禁用整个选择器，`vxe-option` 的 `disabled` 禁用单个选项：

```vue
<template>
  <div>
    <vxe-select v-model="val1" placeholder="小型尺寸" size="small">
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val2" placeholder="前缀图标" prefix-icon="vxe-icon-user-fill" clearable>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
    </vxe-select>
    <vxe-select v-model="val3" placeholder="禁用状态" disabled>
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2" disabled></vxe-option>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      val1: null,
      val2: null,
      val3: null
    }
  }
})
</script>
```

### 10. 事件与实例方法

事件：`@change`（值改变，参数 `{ value, option, $event }`）、`@clear`（点击清除按钮）、`@focus`/`@blur`、`@visible-change`（面板显示/隐藏）、`@default-change`（默认值触发）、`@all-change`（点击全选）。实例方法：`togglePanel()/showPanel()/hidePanel()`、`isPanelVisible()`、`focus()/blur()`、`refreshOption()`、`loadData(data)/reloadData(data)`：

```vue
<template>
  <div>
    <vxe-select v-model="val1" @change="changeEvent" @clear="clearEvent" @visible-change="visibleChangeEvent">
      <vxe-option value="1" label="选项1"></vxe-option>
      <vxe-option value="2" label="选项2"></vxe-option>
    </vxe-select>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    return {
      val1: null
    }
  },
  methods: {
    changeEvent ({ value }) {
      VxeUI.modal.message({ content: `值变为 ${value}` })
    },
    clearEvent () {
      VxeUI.modal.message({ content: '清除值' })
    },
    visibleChangeEvent ({ visible }) {
      console.log('面板可见:', visible)
    }
  }
})
</script>
```

## API

### vxe-select Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| value | string \| number \| string[] \| number[] |  |  |  | v-model 绑定值 |
| width | string \| number |  |  | 3.18.4 | 宽度 |
| empty-value | VxeSelectPropTypes.EmptyValue | 默认 null，继承 setConfig.emptyValue | ""\|null\|undefined | 3.16.24 | 当清空时的值，默认为 null，可以自定义设置 |
| max | string \| number |  |  |  | 限制最大可选数量，默认无限制 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| multiple | boolean |  | false |  | 是否多选 |
| multi-char-overflow | number, string | 默认 8，继承 setConfig.select.multiCharOverflow |  |  | 只对 multiple 有效，设置多选中每个选项显示值的最大字符数，如果超出显示省略号；如果为 -1 则关闭 |
| clearable | boolean |  | false |  | 当有值时，是否在右侧显示清除按钮 |
| placeholder | string | 请选择 |  |  | 空值显示的占位符 |
| show-radio | boolean | false |  | 3.14.18 | 是否显示单选框 |
| radio-config | VxeSelectPropTypes.RadioConfig |  |  | 3.14.18 | 单选框配置项 |
| radio-config.showIcon |  | true |  |  | 显示图标 |
| radio-config.trigger | string | option | icon,option |  | 触发方式 |
| show-checkbox | boolean | false |  | 3.14.18 | 是否显示复选框 |
| checkbox-config | VxeSelectPropTypes.CheckboxConfig |  |  | 3.14.18 | 复选框配置项 |
| checkbox-config.showIcon |  | true |  |  | 显示图标 |
| checkbox-config.trigger | string | option | icon,option |  | 触发方式 |
| class-name | string \| (({}) => string) |  |  |  | 给选择器附加 className |
| popup-class-name | string \| (({}) => string) |  |  |  | 请使用 popup-config.className |
| disabled | boolean | false |  |  | 是否禁用 |
| prefix-icon | string |  |  |  | 头部图标 |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |
| default-config | VxeSelectPropTypes.DefaultConfig |  |  | 3.10.0 | 默认值配置项（当值为 null 或 undefined 时且首次初始化时自动触发默认值行为） |
| default-config.selectMode | string |  | all,first,last |  | 默认选择模式，默认选中行为只会在初始化时触发一次 |
| lazy-options | any[] |  |  | 3.9.32 | 当使用远程加载或其他方式渲染绑定的值为不存在的数据，无法正确回显时可以使用该参数，允许使用额外的选项列表用来回显数据 |
| options | any[] |  |  |  | 下拉选项列表 |
| option-props | any | { value, label } |  |  | 下拉选项属性参数配置 |
| option-groups | any[] |  |  |  | 下拉分组选项列表 |
| option-group-props | any | { options, label } |  |  | 下拉分组选项属性参数配置 |
| option-config | any | 继承 setConfig.select.optionConfig |  |  | 选项配置信息 |
| option-config.useKey | boolean | false |  |  | 是否需要为每一选项的 VNode 设置 key 属性 |
| option-config.keyField | string | _X_OPTION_KEY |  |  | 自定义选项数据唯一主键的字段名（默认自动生成） |
| option-config.height | number |  |  | 3.10.0 | 自定义选项高度 |
| option-id | string | 默认 _X_OPTION_KEY，继承 setConfig.select.optionId |  |  | 已废弃，被 option-config.keyField 替换 |
| option-key | boolean | false |  |  | 已废弃，被 option-config.useKey 替换 |
| filterable | boolean | false |  |  | 是否启用下拉过滤功能 |
| filter-method | ({ searchValue, option, group, value }) => boolean |  |  |  | 已废弃，被 filter-config.filterMethod 替换 |
| filter-config | any |  |  | 3.12.0 | 筛选配置项 |
| filter-config.clearOnClose | boolean | false |  |  | 是否在关闭下拉面板时自动清空筛选条件 |
| filter-config.filterMethod | ({ searchValue, option, group, value }) => boolean |  |  |  | 自定义查找方法 |
| remote | boolean | false |  | 3.2.0 | 是否启用远程搜索 |
| remote-method | ({ searchValue }) => Promise<void> |  |  | 3.2.0 | 已废弃，被 remote-config.queryMethod 替换 |
| remote-config | any |  |  | 3.4.12 | 远程配置项 |
| remote-config.enabled | boolean | true |  |  | 是否启用 |
| remote-config.autoLoad | boolean | true |  |  | 当列表为空时，是否默认自动调用远程方法 |
| remote-config.clearOnClose | boolean | false |  | 3.12.0 | 是否在关闭下拉面板时自动清空筛选条件 |
| remote-config.queryMethod | ({ searchValue, value }) => Promise<void> |  |  |  | 远程方法 |
| allow-create | boolean | false |  | 3.4.2 | 是否允许手动新增选项 |
| show-total-button | boolean | false |  | 3.7.6 | 是否显示已选数量按钮 |
| show-checked-button | boolean | false |  | 3.7.6 | 是否显示全选按钮 |
| show-clear-button | boolean | false |  | 3.7.6 | 是否显示清除按钮 |
| show-close-button | boolean | false |  | 3.14.18 | 是否显示关闭按钮 |
| checked-closable | boolean | false |  | 3.14.18 | 点击全选按钮是否自动关闭下拉面板 |
| clear-closable | boolean | false |  | 3.14.18 | 点击清除按钮是否自动关闭下拉面板 |
| transfer | boolean | 默认 false，继承 setConfig.select.transfer |  |  | 请使用 popup-config.transfer |
| z-index | number |  |  | 3.9.21 | 请使用 popup-config.placement |
| popup-config | any |  |  | 3.11.0 | 下拉面板配置项 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom | 3.13.18 | 默认显示下拉面板的方向 |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |
| popup-config.width | number, string |  |  |  | 宽度 |
| popup-config.height | number, string |  |  |  | 高度 |
| popup-config.zIndex | number, string |  |  | 3.11.45 | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  | 3.12.0 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.appendTo | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 | 挂载到指定元素下，默认 body |
| popup-config.className | string \| (({}) => string) |  |  |  | 附加 className |
| scroll-y | any |  |  | 3.1.26 | 已废弃，请使用 virtual-y-config |
| scroll-y.enabled | boolean | true |  |  | 已废弃，被 virtual-y-config 替换 |
| scroll-y.gt | number | 50 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false（注：启用纵向虚拟滚动之后将不能支持动态行高） |
| scroll-y.oSize | number | 2 |  |  | 指定每次渲染的数据额外数据，额外数据越大渲染次数就越少，但每次渲染耗时就越久（对于低性能浏览器可以设置大一点，减低渲染次数） |
| virtual-y-config | any |  |  | 3.4.12 | 纵向滚动配置 |
| virtual-y-config.enabled | boolean | true |  |  | 纵向滚动配置 |
| virtual-y-config.gt | number | 50 |  |  | 指定大于指定行时自动启动纵向虚拟滚动，如果为 0 则总是启用；如果需要关闭，可以设置 enabled 为 false（注：启用纵向虚拟滚动之后将不能支持动态行高） |
| virtual-y-config.oSize | number | 2 |  |  | 指定每次渲染的数据额外数据，额外数据越大渲染次数就越少，但每次渲染耗时就越久 |
| show-badge | boolean | false |  | 3.20.16 | 显示徽标 |
| badge-config | VxeSelectPropTypes.BadgeConfig |  |  | 3.20.16 | 徽标配置项 |
| badge-config.content | string \| number |  |  |  |  |
| badge-config.count | number |  |  |  |  |
| badge-config.dot | boolean | false |  |  |  |
| badge-config.max | number | 99 |  |  |  |
| scrollbar-config | VxeSelectPropTypes.ScrollbarConfig |  |  | 3.20.11 | 滚动条配置项 |
| scrollbar-config.width | number \| string |  |  |  | 滚动条宽度 |
| scrollbar-config.height | number \| string |  |  |  | 滚动条高度 |
| scrollbar-config.padding | boolean | false |  | 3.19.5 |  |
| scrollbar-config.autoHide | boolean | false |  | 3.20.1 |  |
| scrollbar-config.fluentOverlay | boolean | false |  | 3.20.12 |  |
| scrollbar-config.xConfig |  |  |  |  |  |
| scrollbar-config.xConfig.height | number |  |  |  |  |
| scrollbar-config.xConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.xConfig.visible | boolean | true |  |  |  |
| scrollbar-config.xConfig.position | top,bottom | bottom |  | 3.19.5 |  |
| scrollbar-config.xConfig.threshold | number | 1 |  |  |  |
| scrollbar-config.yConfig |  |  |  |  |  |
| scrollbar-config.yConfig.width | number |  |  |  |  |
| scrollbar-config.yConfig.visible | boolean | true |  |  |  |
| scrollbar-config.yConfig.position | left,right | right |  | 4.19.5 |  |
| scrollbar-config.yConfig.autoHide | boolean | false |  |  |  |
| scrollbar-config.className | string |  |  |  |  |
| scrollbar-config.viewAttrs | string |  |  | 3.19.0 |  |
| scrollbar-config.viewClassName | string |  |  |  |  |
| scrollbar-config.viewInnerClassName | string |  |  |  |  |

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
| visible-change |  | { visible } |  | 4.4.3 | 下拉面板显示或隐藏时会触发该事件 |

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

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| value | string \| number |  |  |  | v-model 绑定值 |
| label | string \| number \| boolean |  |  |  | 显示内容 |
| visible | boolean | true |  |  | 是否显示 |
| class-name | string \| ((params: { option }) => string) |  |  |  | 附加 className |
| disabled | boolean |  |  |  | 是否禁用 |

### vxe-option Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {option} |  |  | 自定义选项显示内容模板 |

### vxe-optgroup Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| label | string \| number |  |  |  | 显示内容 |
| visible | boolean | true |  |  | 是否显示 |
| class-name | string \| ((params: { option }) => string) |  |  |  | 附加 className |
| disabled | boolean |  |  |  | 是否禁用 |

### vxe-optgroup Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | {option} |  |  | 自定义选项显示内容模板 |

## 已知差异

- v3 的 API 表中 v-model 绑定值属性名为 `value`（v4 为 `model-value`），模板中 `v-model` 用法不变。
- 其余属性、事件、方法与 v4 一致，仅版本号为 3.x 系列（如 `show-radio` 为 3.14.18、`popup-config` 为 3.11.0）。
- 已废弃属性同 v4：`filter-method`、`remote-method`、`scroll-y`、`option-id`、`option-key`、`placement`、`transfer`、`z-index`，新代码不要使用。
