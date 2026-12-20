---
name: vxe-form
description: 基于 vxe-pc-ui 3.x（Vue 2）编写表单代码。当用户要求使用 vxe-form / vxe-form-item / vxe-form-group 创建表单布局（模板式或配置式）、表单项分组/分行分列/折叠、校验规则与手动校验，或调整 span、title-width、rules、item-render 等属性时使用。简单单控件布局不需要表单组件时使用对应控件。
---

# vxe-form 表单（含 vxe-form-item、vxe-form-group）

命名约定与易混点：

- 两种组织方式：**模板式**（`vxe-form` 内写 `vxe-form-item`，内容用 `#default` 插槽）与**配置式**（`items` 数组 + `itemRender`，适合低代码/JSON 生成表单）。
- `span` 基于 24 分栏栅格；`vxe-form-group` 用于分组/分行分列，可设 `title`、`title-bold`、`title-prefix`、`vertical` 等。
- 校验配置在 `vxe-form` 的 `rules`（按字段名），`vxe-form-item` 上单独的 `rules` 会覆盖全局规则；校验触发默认常规方式，`rules.trigger='change'` 时只在值改变时校验。
- 模板式表单项需设置 `:item-render="{}"` 才能启用自动重置等内部机制；自定义渲染时 `@change` 里调用 `updateStatus(params)` 同步校验状态。
- `disabled` 禁用模式下校验有效；`readonly` 只读模式渲染成文本且校验无效。

## 最小示例

```vue
<template>
  <div>
    <vxe-form :data="formData" @submit="submitEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

interface FormDataVO {
  name: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: 'test1'
    }
    return {
      formData
    }
  },
  methods: {
    submitEvent () {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
})
</script>
```

## 关键用法模式

### 1. 布局：横向/垂直与分栏

表单默认横向排列（标题在左，`span` 控制每项分栏数）；`vertical` 切换为上下布局；`vxe-form-group` 设置 `span="12"` 可将表单项分成左右两列；`title-width`、`title-align` 控制标题宽度与对齐：

```vue
<template>
  <div>
    <vxe-radio-group v-model="vertical">
      <vxe-radio-button :checked-value="false" content="上下布局"></vxe-radio-button>
      <vxe-radio-button :checked-value="true" content="左右布局"></vxe-radio-button>
    </vxe-radio-group>
    <vxe-form :vertical="vertical" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.age"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface FormDataVO {
  name: string
  sex: string
  age: string
}

export default Vue.extend({
  data () {
    const vertical = true
    const formData: FormDataVO = {
      name: 'test1',
      sex: '',
      age: ''
    }
    return {
      vertical,
      formData
    }
  }
})
</script>
```

### 2. 分组与分行/分列

`vxe-form-group` 把表单项分组，组的 `span` 决定组占的分栏数；组上可设 `title`、`title-bold`、`title-prefix`（图标提示）与 `vertical`；同一行内多个项的 `span` 之和为 24：

```vue
<template>
  <div>
    <vxe-form :data="formData">
      <vxe-form-group span="12">
        <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
          <template #default>
            <vxe-input v-model="formData.name"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
          <template #default>
            <vxe-input v-model="formData.sex"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
          <template #default>
            <vxe-number-input v-model="formData.age"></vxe-number-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="12">
        <vxe-form-item title="昵称" field="nickname" span="24" :item-render="{}">
          <template #default>
            <vxe-input v-model="formData.nickname"></vxe-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface FormDataVO {
  name: string
  nickname: string
  sex: string
  age: number
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: '',
      nickname: '',
      sex: '0',
      age: 22
    }
    return {
      formData
    }
  }
})
</script>
```

### 3. 自定义布局 custom-layout

`custom-layout` 启用后不再使用配置式布局，可以在 `vxe-form` 内用任意元素（`div`、`vxe-image` 等）自由组合表单项：

```vue
<template>
  <div>
    <vxe-form custom-layout :data="formData">
      <div style="width: 100%">
        <div style="color: red;">自定义内容</div>
        <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
          <template #default>
            <vxe-input v-model="formData.name"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" width="60"></vxe-image>
      </div>
      <div style="width: 100%;height: 180px;padding-left: 30px;">
        <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
          <template #default>
            <vxe-input v-model="formData.sex"></vxe-input>
          </template>
        </vxe-form-item>
        <div style="color: red;">自定义内容</div>
        <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" width="60"></vxe-image>
      </div>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface FormDataVO {
  name: string
  sex: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: 'test1',
      sex: ''
    }
    return {
      formData
    }
  }
})
</script>
```

### 4. 校验规则与手动校验

`rules` 配置在 `vxe-form` 上（按字段名分组），规则支持 `required`、`min/max`、`type`、`pattern`、`validator`；`validate()` 手动校验，校验失败返回错误字段信息；`reset()` 重置表单；`vxe-form-item` 上的 `rules` 覆盖全局规则：

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">校验</vxe-button>
    <vxe-button @click="resetEvent">重置</vxe-button>
    <vxe-form
      ref="formRef"
      :data="formData"
      :rules="formRules"
    >
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeFormInstance, VxeFormPropTypes } from 'vxe-pc-ui'

interface FormDataVO {
  name: string
  role: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: '',
      role: ''
    }

    const formRules: VxeFormPropTypes.Rules<FormDataVO> = {
      name: [
        { required: true, message: '必须填写' }
      ],
      role: [
        { required: true, message: '必须填写' }
      ]
    }

    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent (params: any) {
      const $form = this.$refs.formRef as VxeFormInstance
      if ($form) {
        $form.updateStatus(params)
      }
    },
    async submitEvent () {
      const $form = this.$refs.formRef as VxeFormInstance
      if ($form) {
        const errMaps = await $form.validate()
        if (!errMaps) {
          VxeUI.modal.message({ content: '验证成功', status: 'success' })
        }
      }
    },
    resetEvent () {
      const $form = this.$refs.formRef as VxeFormInstance
      if ($form) {
        $form.reset()
        VxeUI.modal.message({ content: '重置事件', status: 'info' })
      }
    }
  }
})
</script>
```

正则校验（`pattern`）：

```vue
<template>
  <div>
    <vxe-form :data="formData" :rules="formRules">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeFormPropTypes } from 'vxe-pc-ui'

interface FormDataVO {
  name: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: ''
    }

    const formRules: VxeFormPropTypes.Rules<FormDataVO> = {
      name: [
        { required: true, pattern: '^[a-zA-Z]\\w{5,7}$', message: '字母开头5~10位数' }
      ]
    }

    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent (params: any) {
      // 调用 updateStatus 同步校验状态
    }
  }
})
</script>
```

自定义校验（`validator`）支持同步/异步，返回 `Error` 或 `Promise<new Error('提示消息')>`；`changeToSubmit` 让下拉类控件在 change 时自动触发提交：

```ts
import { VxeFormPropTypes } from 'vxe-pc-ui'

interface FormDataVO {
  age: number
}

const formRules: VxeFormPropTypes.Rules<FormDataVO> = {
  age: [
    { required: true, message: '请输入年龄' },
    {
      validator ({ itemValue }) {
        // 自定义校验
        if (Number(itemValue) > 35 || Number(itemValue) < 18) {
          return new Error('年龄在 18 ~ 35 之间')
        }
      }
    }
  ]
}
```

校验提示样式由 `valid-config` 控制：`theme='bright'` 高亮样式、`showErrorMessage` 显示提示、`showErrorIcon`/`errorIcon` 显示错误图标、`showErrorBackground` 显示错误项背景色、`autoPos` 自动定位到校验不通过的项。

### 5. 配置式表单（items + itemRender）

适合低代码平台纯 JSON 生成表单：`items` 数组每项配置 `field`、`title`、`span` 与 `itemRender`（`name` 为渲染器名称，如 `VxeInput`、`VxeTextarea`、`VxeSelect`、`VxeDatePicker`、`VxeButtonGroup`）；`itemRender.options` 提供下拉选项，`itemRender.props` 传组件属性，`itemRender.events` 传组件事件；`v-bind` 绑定配置，事件用 `@submit`、`@reset` 绑定：

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"></vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeFormProps } from 'vxe-pc-ui'

interface FormDataVO {
  name: string
  sex: string
  age: string
  address: string
}

export default Vue.extend({
  data () {
    const formOptions: VxeFormProps<FormDataVO> = {
      data: {
        name: 'test1',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } },
        {
          align: 'center',
          span: 24,
          itemRender: {
            name: 'VxeButtonGroup',
            options: [
              { type: 'submit', content: '提交', status: 'primary' },
              { type: 'reset', content: '重置' }
            ]
          }
        }
      ]
    }
    return {
      formOptions
    }
  },
  methods: {
    submitEvent () {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent () {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
})
</script>
```

配置式的多字段校验：给规则指定 `field`，同组规则校验多个字段（如日期范围控件绑定 `startDate`/`endDate` 两个字段）：

```ts
import { VxeFormProps } from 'vxe-pc-ui'

interface FormDataVO {
  startDate: string
  endDate: string
}

const formOptions: VxeFormProps<FormDataVO> = {
  data: {
    startDate: '',
    endDate: ''
  },
  rules: {
    _startAndEnd: [
      { field: 'startDate', required: true, message: '请选择开始时间' },
      { field: 'endDate', required: true, message: '请选择结束时间' }
    ]
  },
  items: [
    { field: '_startAndEnd', title: '2个字段格式', span: 24, itemRender: { name: 'VxeDateRangePicker', startField: 'startDate', endField: 'endDate' } }
  ]
}
```

### 6. 联动禁用

`itemRender.events.change` 中通过 `data` 修改其他项 `itemRender.props` 实现联动；`props.disabledMethod` 按日期值禁用选择（配合 `XEUtils.toStringDate` 比较）：

```ts
import { reactive } from 'vue'
import { VxeFormItemPropTypes, VxeSelectProps, VxeDatePickerProps } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

const sexItemRender = reactive<VxeFormItemPropTypes.ItemRender>({
  name: 'VxeSelect',
  options: [
    { label: '女', value: 'Women' },
    { label: '男', value: 'Man' }
  ],
  events: {
    change ({ data }) {
      const isDisabled = data.sex !== 'Women'
      roleItemRender.props.disabled = isDisabled
    }
  }
})

const roleItemRender = reactive<VxeFormItemPropTypes.ItemRender>({
  name: 'VxeSelect',
  props: {
    disabled: true
  },
  options: [
    { label: 'Develop', value: '1' },
    { label: 'PM', value: '2' }
  ]
})

const startTimeItemRender = reactive<VxeFormItemPropTypes.ItemRender>({
  name: 'VxeDatePicker',
  props: {
    disabledMethod ({ date }) {
      const endTime = formData.endTime
      if (endTime) {
        const eDate = XEUtils.toStringDate(endTime)
        return date >= eDate
      }
      return false
    }
  }
})
```

### 7. 折叠表单

`vxe-form-item` 设置 `folding` 标记为可折叠项，`collapse-node` 设置折叠节点（通常是按钮项），自动启用折叠功能；`collapse-config` 自定义折叠按钮的图标（`foldIcon`/`unfoldIcon`）与文字（`foldButtonText`/`unfoldButtonText`）：

```vue
<template>
  <div>
    <vxe-form title-colon title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" folding :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.role"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" folding :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24" collapse-node :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="搜索"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface FormDataVO {
  name: string
  role: string
  sex: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: 'test1',
      role: '',
      sex: ''
    }
    return {
      formData
    }
  }
})
</script>
```

### 8. 表单项显示/隐藏、格式化与重置值

- 显示/隐藏：`visible` 属性或 `visible-method` 方法控制；配置式可用实例方法 `showItem(fieldOrItems)`、`hideItem(fieldOrItems)`。
- 格式化：`formatter` 支持函数（`({ itemValue }) => string`）或全局注册的格式化名称字符串；全局格式化通过 `VxeUI.formats.add(name, { formItemFormatMethod })` 注册。
- 重置值：`reset-value` 设置重置时的默认值（值或函数）。

局部格式化示例：

```vue
<template>
  <div>
    <vxe-form border title-background :title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :formatter="formatSex"></vxe-form-item>
      <vxe-form-item title="日期" field="date" span="12" :formatter="formatDate"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeFormItemPropTypes } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

interface FormDataVO {
  name: string
  sex: string
  date: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: 'test1',
      sex: '1',
      date: '2022-10-24T08:14:18.000Z'
    }

    const sexList = [
      { label: '女', value: '0' },
      { label: '男', value: '1' }
    ]

    const formatSex: VxeFormItemPropTypes.Formatter<FormDataVO> = ({ itemValue }) => {
      const item = sexList.find(item => item.value === itemValue)
      return item ? item.label : itemValue
    }

    const formatDate: VxeFormItemPropTypes.Formatter<FormDataVO> = ({ itemValue }) => {
      return XEUtils.toDateString(itemValue, 'yyyy-MM-dd')
    }

    return {
      formData,
      sexList,
      formatSex,
      formatDate
    }
  }
})
</script>
```

全局格式化（`demo.format.ts` 中注册，模板中 `formatter="formatSex"` 按名称引用）：

```ts
import { VxeUI } from 'vxe-pc-ui'
import XEUtils from 'xe-utils'

// 格式化日期，默认 yyyy-MM-dd HH:mm:ss
VxeUI.formats.add('formatDate', {
  formItemFormatMethod ({ itemValue }, format?: string) {
    return XEUtils.toDateString(itemValue, format || 'yyyy-MM-dd HH:mm:ss')
  }
})
```

### 9. 标题配置

`title-width`（默认自适应，`auto` 自适应最大宽度，支持 px/%）、`title-align`（标题对齐，需先设置标题宽度）、`title-colon`（标题冒号）、`title-asterisk`（必填红色星号，默认 `true`）、`title-background`（标题背景，仅 `border` 开启后有效）、`title-overflow`（标题过长显示省略号/原生 title/tooltip）、`title-prefix`/`title-suffix`（标题前后缀提示，`{ icon, iconStatus, content }`）；`vxe-form-item` 上同名属性可覆盖表单设置：

```vue
<template>
  <div>
    <vxe-form
      title-width="120"
      title-align="right"
      title-colon
      :data="formData"
    >
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="名称" field="name2" span="12" :title-prefix="{ icon: 'vxe-icon-user', iconStatus: 'primary' }" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name2"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface FormDataVO {
  name: string
  name2: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: 'test1',
      name2: ''
    }
    return {
      formData
    }
  }
})
</script>
```

### 10. 提交/重置事件与表单状态

`submit`、`reset` 事件在 `vxe-form` 上监听；`prevent-submit` 禁用默认回车提交；表单级 `disabled`、`readonly`、`loading` 统一控制；`@submit-invalid` 在校验不通过时触发；`updateStatus(slotParams)` 在自定义渲染中同步项状态；`clearValidate` 手动清除校验状态；`getFlatItems()`/`getItemByField()` 获取表单项：

```vue
<template>
  <div>
    <vxe-form
      ref="formRef"
      :data="formData"
      @submit="submitEvent"
      @reset="resetEvent"
    >
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxeFormInstance } from 'vxe-pc-ui'

interface FormDataVO {
  name: string
}

export default Vue.extend({
  data () {
    const formData: FormDataVO = {
      name: 'test1'
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent (params: any) {
      const $form = this.$refs.formRef as VxeFormInstance
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent () {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent () {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
})
</script>
```

## API

### vxe-form Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| data | any |  |  |  | 表单数据 |
| loading | boolean | false |  |  | 是否加载中 |
| span | string \| number |  |  |  | 所有项的栅格占据的列数（共 24 分栏） |
| align | string |  |  |  | 所有项的内容对齐方式 |
| vertical-align | string |  | center | 3.1.0 | 所有项垂直的对齐方式 |
| border | boolean | false |  | 3.1.0 | 显示边框 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| title-background | boolean | false |  | 3.1.0 | 所有项显示标题背景 |
| title-align | string |  |  |  | 所有项的标题对齐方式 |
| title-width | string \| number |  | auto,px,% |  | 所有项的标题宽度 |
| title-colon | boolean | 默认 false，继承 setConfig.form.titleColon |  |  | 是否显示标题冒号 |
| title-asterisk | boolean | 默认 true，继承 setConfig.form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |
| title-overflow | string \| boolean |  | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 所有设置标题内容过长时显示为省略号 |
| padding | boolean | 默认 true，继承 setConfig.form.padding |  |  | 显示边距 |
| vertical | boolean | false |  |  | 所有项使用垂直布局 |
| class-name | string, ({ data }) => string |  |  |  | 给表单附加 className |
| readonly | boolean | false |  |  | 设置表单为只读状态，所有被支持的控件会默认继承该属性，在只读模式中，校验功能是无效的 |
| disabled | boolean | false |  |  | 设置表单为禁用状态，所有被支持的控件会默认继承该属性，在禁用模式中，校验功能是有效的 |
| collapse-status | boolean | true |  |  | v-model 绑定值，折叠状态 |
| custom-layout | boolean | 默认 false，继承 setConfig.form.customLayout |  |  | 是否使用自定义布局 |
| items | any[] |  |  |  | 项列表 |
| items[].field | string |  |  |  |  |
| items[].title | string |  |  |  |  |
| items[].permissionCode | string |  |  | 3.21.20 |  |
| items[].span | string \| number |  |  |  |  |
| items[].align | string |  |  |  |  |
| items[].verticalAlign | string |  | center | 3.1.0 |  |
| items[].titleBackground | boolean | false |  | 3.1.0 |  |
| items[].titleAlign | string |  |  |  |  |
| items[].titleWidth | string \| number |  | auto,px,% |  |  |
| items[].titleColon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |
| items[].titleAsterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |
| items[].titleOverflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |
| items[].showTitle | boolean | true |  |  | 是否显示标题 |
| items[].padding | boolean | 继承 form.padding |  |  |  |
| items[].vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |
| items[].className | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |
| items[].contentClassName | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |
| items[].contentStyle | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |
| items[].visible | boolean | true |  |  |  |
| items[].visibleMethod | ({ data }) => boolean |  |  |  |  |
| items[].folding | boolean | false |  |  |  |
| items[].collapseNode | boolean | false |  |  |  |
| items[].titlePrefix | any |  |  |  |  |
| items[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| items[].titlePrefix.message | string |  |  |  | 请使用 content |
| items[].titlePrefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| items[].titlePrefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| items[].titlePrefix.icon | string |  |  |  | 自定义图标 |
| items[].titlePrefix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |
| items[].titleSuffix | any |  |  |  |  |
| items[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| items[].titleSuffix.message | string |  |  |  | 请使用 content |
| items[].titleSuffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| items[].titleSuffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| items[].titleSuffix.icon | string |  |  |  | 自定义图标 |
| items[].titleSuffix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |
| items[].resetValue | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 |  |
| items[].formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 |  |
| items[].itemRender | any |  |  |  |  |
| items[].itemRender.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |
| items[].itemRender.enabled | boolean | true |  |  | 是否启用 |
| items[].itemRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |
| items[].itemRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |
| items[].itemRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |
| items[].itemRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |
| items[].itemRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |
| items[].itemRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |
| items[].itemRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| items[].itemRender.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值 |
| items[].itemRender.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时触发提交 |
| items[].rules | array |  |  | 3.14.22 |  |
| items[].rules[].field | string |  |  |  |  |
| items[].rules[].required | boolean | false |  |  | 是否必填 |
| items[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| items[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| items[].rules[].type | string | string | number \| string |  | 数据校验的类型 |
| items[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| items[].rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| items[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| items[].rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| items[].rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| items[].params | any |  |  | 3.6.45 |  |
| items[].children | any[] |  |  |  | 项集合 |
| items[].slots |  |  |  |  | 插槽 |
| items[].slots.default | string, ((params) => JSX) | { data, field } |  |  | 自定义表单项 |
| items[].slots.title | string, ((params) => JSX) | { data, field } |  |  | 自定义标题 |
| items[].slots.prefix | string, ((params) => JSX) | { data, field } |  | 3.7.19 | 自定义标题前缀模板 |
| items[].slots.suffix | string, ((params) => JSX) | { data, field } |  | 3.7.19 | 自定义标题后缀模板 |
| items[].slots.extra | string, ((params) => JSX) | { data, field } |  |  | 已废弃，被 suffix 替换 |
| rules | { [field: string]: VxeFormDefines.FormRule[] } |  |  |  | 校验规则配置项 |
| rules.field | string |  |  | 3.12.15 | 指定字段，但需要进行多字段复杂校验时可能会用到 |
| rules.required | boolean | false |  |  | 是否必填 |
| rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| rules.type | string | string | number \| string |  | 数据校验的类型 |
| rules.pattern | RegExp \| string |  |  |  | 正则校验 |
| rules.validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |
| rules.trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| rules.maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| prevent-submit | boolean | false |  |  | 是否禁用默认的回车提交方式，禁用后配合 validate() 方法可以更加自由的控制提交逻辑 |
| valid-config | any |  |  |  | 检验配置项 |
| valid-config.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的项 |
| valid-config.theme | string | bright | simple（简化样式），bright（高亮样式） | 3.3.5 | 主题色，支持普通样式和高亮样式 |
| valid-config.showMessage | boolean | true |  |  | 已废弃，被 showErrorMessage 替换 |
| valid-config.showErrorMessage | boolean | true |  | 3.9.28 | 当校验不通过时在对应项显示错误提示 |
| valid-config.showErrorBackground | bolean | false |  | 3.11.28 | 当校验不通过时在对应项显示错误项背景色 |
| valid-config.showErrorIcon | boolean | false |  | 3.9.28 | 当校验不通过时在对应项显示错误图标 |
| valid-config.errorIcon | string |  |  | 3.9.28 | 自定义错误图标 |
| collapse-config | any |  |  | 3.1.33 | 可折叠配置项 |
| collapse-config.foldIcon | string |  |  |  | 展开图标 |
| collapse-config.unfoldIcon | string |  |  |  | 收起图标 |
| collapse-config.foldButtonText | string |  |  |  | 展开文字 |
| collapse-config.unfoldButtonText | string |  |  |  | 收起文字 |
| params | any |  |  | 3.6.45 | 额外的参数（可以用来存放一些私有参数） |

### vxe-form Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| submit |  | { data, $event } |  |  | 只对 prevent-submit=false 有效，表单提交时会触发该事件 |
| submit-invalid |  | { data, errMap, $event } |  |  | 只对 prevent-submit=false 有效，表单提交时如果校验不通过会触发该事件 |
| reset |  | { data, $event } |  |  | 表单重置时会触发该事件 |
| toggle-collapse |  | { status, data, $event } |  |  | 即将废弃，请使用 collapse |
| collapse |  | { status, data, $event } |  |  | 当折叠按钮被手动点击时会触发该事件 |

### vxe-form Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| reset() | Promise<any> |  |  |  | 重置表单 |
| loadItems(items) | Promise<any> | items: VxeFormPropTypes.Items |  | 3.14.27 |  |
| showItem(fieldOrItems) | any[] | fieldOrItems?: string \| string[] \| ItemInfo \| ItemInfo[] |  | 3.14.27 |  |
| hideItem(fieldOrItems) | any[] | fieldOrItems?: string \| string[] \| ItemInfo \| ItemInfo[] |  | 3.14.27 |  |
| validate() | Promise<ErrMap> |  |  |  | 对表单进行校验 |
| validateField(fieldOrItems) | Promise<ErrMap> | fieldOrItems?: string \| string[] \| ItemInfo \| ItemInfo[] |  |  | 对表单指定项进行校验，支持同时校验多个字段 |
| clearValidate(fieldOrItem) | Promise | fieldOrItem?: string \| ItemInfo |  |  | 手动清除校验状态，如果指定 field 则清除指定的项，否则清除整个表单 |
| updateStatus(slotParams) | Promise | slotParams: { field } |  |  | 更新项状态（当使用自定义渲染时可能会用到） |
| toggleCollapse() | Promise |  |  |  | 只对 collapse-node 有效，手动切换折叠状态 |
| getItems() | any[] |  |  |  | 已废弃，被 getFlatItems 替换 |
| getFlatItems() | any[] |  |  | 3.18.10 | 获取扁平化的项列表 |
| getNestedItems() | any[] |  |  | 3.18.10 | 获取配置项，与 items 一致 |
| getItemByField() | any[] |  |  | 3.14.0 | 根据列的字段名获取表单项 |
| closeTooltip() | any[] |  |  | 3.14.0 | 手动关闭 tooltip 提示 |

### vxe-form-item Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| field | string |  |  |  | 字段名 |
| title | string |  |  |  | 标题（支持开启国际化） |
| permission-code | string |  |  | 3.21.20 | 权限码 |
| span | string \| number |  |  |  | 栅格占据的列数（共 24 分栏） |
| align | string |  |  |  | 内容对齐方式 |
| vertical-align | string |  | center | 3.1.0 | 项垂直的对齐方式 |
| title-background | boolean | false |  | 3.1.0 | 显示标题背景 |
| title-align | string |  |  |  | 标题对齐方式 |
| title-width | string \| number |  | auto,px,% |  | 标题宽度 |
| title-colon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |
| title-asterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |
| title-overflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 标题内容过长时显示为省略号 |
| show-title | boolean | true |  |  | 是否显示标题 |
| padding | boolean | 继承 form.padding |  |  | 显示边距 |
| vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |
| class-name | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |
| content-class-name | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |
| content-style | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |
| visible | boolean | true |  |  | 默认是否显示 |
| visible-method | ({ data }) => boolean |  |  |  | 该方法的返回值用来决定该项是否显示 |
| folding | boolean | false |  |  | 默认收起 |
| collapse-node | boolean | false |  |  | 折叠节点 |
| title-prefix | any |  |  |  | 前缀配置项 |
| title-prefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| title-prefix.message | string |  |  |  | 请使用 content |
| title-prefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| title-prefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| title-prefix.icon | string |  |  |  | 自定义图标 |
| title-prefix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |
| title-suffix | any |  |  |  | 后缀配置项 |
| title-suffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| title-suffix.message | string |  |  |  | 请使用 content |
| title-suffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| title-suffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| title-suffix.icon | string |  |  |  | 自定义图标 |
| title-suffix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |
| reset-value | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 | 重置时的默认值 |
| formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 | 格式化显示内容 |
| item-render | any |  |  |  | 项渲染器配置项 |
| item-render.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |
| item-render.enabled | boolean | true |  |  | 是否启用 |
| item-render.props | any |  |  |  | 渲染的参数（请查看对应组件的 Props） |
| item-render.options | any[] |  |  |  | 下拉选项列表 |
| item-render.optionProps | any | { value, label } |  |  | 下拉选项属性参数配置 |
| item-render.optionGroups | any[] |  |  |  | 下拉分组选项列表 |
| item-render.optionGroupProps | any | { options, label } |  |  | 下拉分组选项属性参数配置 |
| item-render.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看对应组件的 Events） |
| item-render.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| item-render.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值（如果是对象类型，一个通过方法来返回值） |
| item-render.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时自动触发提交 |
| rules | array |  |  | 3.14.22 | 项的校验规则 |
| rules[].field | string |  |  |  | 指定字段，但需要进行多字段复杂校验时可能会用到 |
| rules[].required | boolean | false |  |  | 是否必填 |
| rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| rules[].type | string | string | number \| string |  | 数据校验的类型 |
| rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| params | any |  |  | 3.6.45 | 额外的参数（可以用来存放一些私有参数） |

### vxe-form-item Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { data, field } |  |  | 自定义表单项 |
| title |  | { data, field } |  |  | 自定义标题 |
| prefix |  | { data, field } |  | 3.7.19 | 自定义标题前缀模板 |
| suffix |  | { data, field } |  | 3.7.19 | 自定义标题后缀模板 |
| extra |  | { data, field } |  |  | 已废弃，被 suffix 替换 |

### vxe-form-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| field | string |  |  |  | 字段名 |
| title | string |  |  |  | 标题（支持开启国际化） |
| permission-code | string |  |  | 3.21.20 | 权限码 |
| span | string \| number |  |  |  | 栅格占据的列数（共 24 分栏） |
| align | string |  |  |  | 内容对齐方式 |
| vertical-align | string |  | center | 3.1.0 | 项垂直的对齐方式 |
| title-background | boolean | false |  | 3.1.0 | 显示标题背景 |
| title-align | string |  |  |  | 标题对齐方式 |
| title-width | string \| number |  | auto,px,% |  | 标题宽度 |
| title-colon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |
| title-asterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |
| title-overflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 标题内容过长时显示为省略号 |
| show-title | boolean | true |  |  | 是否显示标题 |
| padding | boolean | 继承 form.padding |  |  | 显示边距 |
| vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |
| class-name | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |
| content-class-name | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |
| content-style | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |
| visible | boolean | true |  |  | 默认是否显示 |
| visible-method | ({ data }) => boolean |  |  |  | 该方法的返回值用来决定该项是否显示 |
| folding | boolean | false |  |  | 默认收起 |
| collapse-node | boolean | false |  |  | 折叠节点 |
| title-prefix | any |  |  |  | 前缀配置项 |
| title-prefix.content | string |  |  |  | 提示消息（支持开启国际化） |
| title-prefix.message | string |  |  |  | 请使用 content |
| title-prefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| title-prefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| title-prefix.icon | string |  |  |  | 自定义图标 |
| title-prefix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |
| title-suffix | any |  |  |  | 后缀配置项 |
| title-suffix.content | string |  |  |  | 提示消息（支持开启国际化） |
| title-suffix.message | string |  |  |  | 请使用 content |
| title-suffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |
| title-suffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |
| title-suffix.icon | string |  |  |  | 自定义图标 |
| title-suffix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |
| reset-value | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 | 重置时的默认值 |
| formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 | 格式化显示内容 |
| item-render | any |  |  |  | 项渲染器配置项 |
| item-render.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |
| item-render.enabled | boolean | true |  |  | 是否启用 |
| item-render.props | any |  |  |  | 渲染的参数（请查看对应组件的 Props） |
| item-render.options | any[] |  |  |  | 下拉选项列表 |
| item-render.optionProps | any | { value, label } |  |  | 下拉选项属性参数配置 |
| item-render.optionGroups | any[] |  |  |  | 下拉分组选项列表 |
| item-render.optionGroupProps | any | { options, label } |  |  | 下拉分组选项属性参数配置 |
| item-render.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看对应组件的 Events） |
| item-render.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |
| item-render.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值（如果是对象类型，一个通过方法来返回值） |
| item-render.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时自动触发提交 |
| rules | array |  |  | 3.14.22 | 项的校验规则 |
| rules[].field | string |  |  |  | 指定字段，但需要进行多字段复杂校验时可能会用到 |
| rules[].required | boolean | false |  |  | 是否必填 |
| rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |
| rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |
| rules[].type | string | string | number \| string |  | 数据校验的类型 |
| rules[].pattern | RegExp \| string |  |  |  | 正则校验 |
| rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |
| rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |
| rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） |
| rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |
| params | any |  |  | 3.6.45 | 额外的参数（可以用来存放一些私有参数） |

### vxe-form-group Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | { data, field } |  |  | 自定义标题 |
| prefix |  | { data, field } |  | 3.7.19 | 自定义标题前缀模板 |
| suffix |  | { data, field } |  | 3.7.19 | 自定义标题后缀模板 |
| extra |  | { data, field } |  |  | 已废弃，被 suffix 替换 |
