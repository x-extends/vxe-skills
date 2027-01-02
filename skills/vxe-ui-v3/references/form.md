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

<script>
import { VxeUI } from 'vxe-pc-ui'

export default {
  data () {
    const formData = {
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
}
</script>
```

## 关键用法模式

### 1. 基础表单

#### 基础功能

**基础功能**：启用 `item-render` 之后，才能启用自动重置功能，否则可以在 `reset` 事件中自行去重置数据，同时还需要调用 `updateStatus` 方法更新表单状态

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
        <template #default="params">
          <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      address: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 尺寸大小

**尺寸大小**：尺寸设置

```vue
<template>
  <div>
    <vxe-form :data="formData1" size="xlarge">
      <vxe-form-item title="名称" field="name" :item-render="{}">
        <template #default="{ data }">
          <vxe-input v-model="data.name" placeholder="请输入名称" clearable></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" :item-render="{}">
        <template #default="{ data }">
          <vxe-select v-model="data.sex" placeholder="请选择性别" clearable>
            <vxe-option value="0" label="女"></vxe-option>
            <vxe-option value="1" label="男"></vxe-option>
          </vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item>
        <template #default>
          <vxe-button type="submit" status="primary" content="特大尺寸"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>

    <vxe-form :data="formData2" size="large">
      <vxe-form-item title="名称" field="name" :item-render="{}">
        <template #default="{ data }">
          <vxe-input v-model="data.name" placeholder="请输入名称" clearable></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" :item-render="{}">
        <template #default="{ data }">
          <vxe-select v-model="data.sex" placeholder="请选择性别" clearable>
            <vxe-option value="0" label="女"></vxe-option>
            <vxe-option value="1" label="男"></vxe-option>
          </vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item>
        <template #default>
          <vxe-button type="submit" status="primary" content="大型尺寸"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>

    <vxe-form :data="formData3">
      <vxe-form-item title="名称" field="name" :item-render="{}">
        <template #default="{ data }">
          <vxe-input v-model="data.name" placeholder="请输入名称" clearable></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" :item-render="{}">
        <template #default="{ data }">
          <vxe-select v-model="data.sex" placeholder="请选择性别" clearable>
            <vxe-option value="0" label="女"></vxe-option>
            <vxe-option value="1" label="男"></vxe-option>
          </vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item>
        <template #default>
          <vxe-button type="submit" status="primary" content="默认尺寸"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>

    <vxe-form :data="formData4" size="medium">
      <vxe-form-item title="名称" field="name" :item-render="{}">
        <template #default="{ data }">
          <vxe-input v-model="data.name" placeholder="请输入名称" clearable></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" :item-render="{}">
        <template #default="{ data }">
          <vxe-select v-model="data.sex" placeholder="请选择性别" clearable>
            <vxe-option value="0" label="女"></vxe-option>
            <vxe-option value="1" label="男"></vxe-option>
          </vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item>
        <template #default>
          <vxe-button type="submit" status="primary" content="中等尺寸"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>

    <vxe-form :data="formData5" size="small">
      <vxe-form-item title="名称" field="name" :item-render="{}">
        <template #default="{ data }">
          <vxe-input v-model="data.name" placeholder="请输入名称" clearable></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" :item-render="{}">
        <template #default="{ data }">
          <vxe-select v-model="data.sex" placeholder="请选择性别" clearable>
            <vxe-option value="0" label="女"></vxe-option>
            <vxe-option value="1" label="男"></vxe-option>
          </vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item>
        <template #default>
          <vxe-button type="submit" status="primary" content="小型尺寸"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>

    <vxe-form :data="formData6" size="mini">
      <vxe-form-item title="名称" field="name" :item-render="{}">
        <template #default="{ data }">
          <vxe-input v-model="data.name" placeholder="请输入名称" clearable></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" :item-render="{}">
        <template #default="{ data }">
          <vxe-select v-model="data.sex" placeholder="请选择性别" clearable>
            <vxe-option value="0" label="女"></vxe-option>
            <vxe-option value="1" label="男"></vxe-option>
          </vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item>
        <template #default>
          <vxe-button type="submit" status="primary" content="超小尺寸"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData1 = {
      name: '',
      sex: '0'
    }
    const formData2 = {
      name: '',
      sex: '0'
    }
    const formData3 = {
      name: '',
      sex: '1'
    }
    const formData4 = {
      name: '',
      sex: '1'
    }
    const formData5 = {
      name: '',
      sex: '1'
    }
    const formData6 = {
      name: '',
      sex: '1'
    }
    return {
      formData1,
      formData2,
      formData3,
      formData4,
      formData5,
      formData6
    }
  }
}
</script>
```

#### 数据类型

**数据类型**：使用对象形式

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**深层结构**：可用于带有复杂层级的场景

**数据类型注意事项**：需要注意字段名的 "." 关键字，该关键字用于层深层结构的数据，层级越深越影响性能，具体取决于数据量大小

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="info.sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.info.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="info.age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.info.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      info: {
        sex: '',
        age: ''
      }
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 横向排列

**横向排列**：演示 `form` 的横向排列

```vue
<template>
  <div>
    <vxe-form :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.age"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 上下布局

**上下布局**：通过 `vertical` 开启纵向排列

```vue
<template>
  <div>
    <vxe-radio-group v-model="vertical">
      <vxe-radio-button :checked-value="false" content="上下布局"></vxe-radio-button>
      <vxe-radio-button :checked-value="true" content="左右布局"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-form ref="formRef" :vertical="vertical" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
        <template #default="params">
          <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const vertical = true
    const formData = {
      name: 'test1',
      nickname: '',
      sex: '',
      age: '',
      address: ''
    }
    return {
      formData,
      vertical
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 边距

**边距**：去掉边距

```vue
<template>
  <div>
    <vxe-form ref="formRef" :padding="false" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**上下布局**：通过 `padding` 设置内边距

```vue
<template>
  <div>
    <vxe-form ref="formRef" vertical :padding="false" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题冒号

**标题冒号**：演示 `form` 的标题冒号

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-colon :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-colon vertical :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题加粗

**标题加粗**：通过 `title-bold` 设置标题加粗

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-bold :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-bold vertical :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题宽度

**标题宽度**：默认自适应内容宽度

**注意事项**：需要注意的是标题宽度设置仅对左右布局时有效

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别性别" field="sex" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**固定宽度**：固定宽度，通过 `title-width` 设置

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-width="120" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别性别" field="sex" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**自适应宽度**：标题宽度支持自适应 `title-width`='auto'，会自适应调整为最大的宽度

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-width="auto" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别性别" field="sex" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题对齐方式

**标题对齐方式**：通过 `title-align` 设置标题对齐方式，标题对齐方式需要设置标题宽度后生效

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-align="left" title-width="120" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      border: true,
      titleBackground: false,
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**标题居中对齐**：通过 `title-align` 设置标题对齐方式

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-align="center" title-width="120" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      border: true,
      titleBackground: false,
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**标题右对齐**：通过 `title-align` 设置标题对齐方式

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-align="right" title-width="120" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      border: true,
      titleBackground: false,
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 内容对齐方式

**内容对齐方式**：通过 `align` 设置内容对齐方式

```vue
<template>
  <div>
    <vxe-form :data="formData">
      <vxe-form-item title="名称" field="name" span="24">
        <template #default>
          <span>{{ formData.name }}</span>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  }
}
</script>
```

**内容居中对齐**：通过 `align` 设置对齐方式

```vue
<template>
  <div>
    <vxe-form align="center" :data="formData">
      <vxe-form-item title="名称" field="name" span="24">
        <template #default>
          <span>{{ formData.name }}</span>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  }
}
</script>
```

**内容右对齐**：通过 `align` 设置对齐方式

```vue
<template>
  <div>
    <vxe-form align="right" :data="formData">
      <vxe-form-item title="名称" field="name" span="24">
        <template #default>
          <span>{{ formData.name }}</span>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  }
}
</script>
```

#### 溢出隐藏

**溢出隐藏**：默认是自动换行

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-colon title-width="120" title-align="right" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="太长，超出自动换行太长，超出自动换行" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**超出隐藏**：启用 `title-overflow` 之后，标题会自动显示超出隐藏

```vue
<template>
  <div>
    <vxe-form title-overflow title-colon title-width="120" title-align="right" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="超出隐藏，超出隐藏，超出隐藏，超出隐藏" field="name" span="24" :item-render="{}">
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
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题前缀图标

**标题前缀图标**：通过 `title-prefix` 设置标题后缀提示

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}" :title-prefix="{ content: '左边图标', icon: 'vxe-icon-user-fill' }">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}" :title-prefix="{ content: '右边图标', icon: 'vxe-icon-warning-triangle', iconStatus: 'error' }">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题后缀图标

**标题后缀图标**：通过 `title-suffix` 设置标题后缀提示

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}" :title-suffix="{ content: '右边图标', icon: 'vxe-icon-user-fill' }">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}" :title-suffix="{ content: '右边图标', icon: 'vxe-icon-warning-triangle', iconStatus: 'error' }">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 边框

**边框**：通过 `border` 实现带边框的表格样式

```vue
<template>
  <div>
    <vxe-form border vertical-align="center" title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12"></vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12"></vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '女',
      age: '22'
    }
    return {
      formData
    }
  }
}
</script>
```

**带边框样式**：通过 `border` 开启边框显示

```vue
<template>
  <div>
    <vxe-form border vertical vertical-align="center" title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12"></vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12"></vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '女',
      age: '22'
    }
    return {
      formData
    }
  }
}
</script>
```

#### 标题背景

**标题背景**：通过 `border` 和 `title-background` 实现带背景的表格样式

**注意事项**：标题背景只对 `border` 开启后有效

```vue
<template>
  <div>
    <vxe-form border title-background vertical-align="center" title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12"></vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12"></vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '女',
      age: '22'
    }
    return {
      border: true,
      titleBackground: false,
      formData
    }
  }
}
</script>
```

**垂直布局**：通过 `title-background` 设置标题背景色

```vue
<template>
  <div>
    <vxe-form border vertical title-background vertical-align="center" title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12"></vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12"></vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '女',
      age: '22'
    }
    return {
      border: true,
      titleBackground: false,
      formData
    }
  }
}
</script>
```

#### 格式化内容

**格式化内容**：局部自定义 `formatter` 格式化内容

**注意事项**：`formatter` 只会在指定的 `field` 值发生改变时触发格式化，如果想要多字段关联变化请使用 自定义模板

```vue
<template>
  <div>
    <vxe-form border title-background :title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :formatter="formatSex"></vxe-form-item>
      <vxe-form-item title="银行卡" field="bankCard" span="12" :formatter="formatBankCard"></vxe-form-item>
      <vxe-form-item title="日期" field="date" span="12" :formatter="formatDate"></vxe-form-item>
      <vxe-form-item title="金额" field="amount" span="12" :formatter="formatAmount"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      bankCard: '6222525675674564',
      sex: '1',
      date: '2022-10-24T08:14:18.000Z',
      amount: 10000000,
      age: '54'
    }
    const sexList = [
      { label: '女', value: '0' },
      { label: '男', value: '1' }
    ]
    return {
      formData,
      sexList
    }
  },
  methods: {
    formatSex({ itemValue }) {
      const item = this.sexList.find((item) => item.value === itemValue)
      return item ? item.label : itemValue
    },
    formatBankCard({ itemValue }) {
      return XEUtils.commafy(XEUtils.toValueString(itemValue), { spaceNumber: 4, separator: ' ' })
    },
    formatDate({ itemValue }) {
      return XEUtils.toDateString(itemValue, 'yyyy-MM-dd')
    },
    formatAmount({ itemValue }) {
      return XEUtils.commafy(XEUtils.toNumber(itemValue), { digits: 2 })
    }
  }
}
</script>
```

**全局格式化**：全局格式化内容，使用 `formatter` 添加格式函数，会在渲染的时候自动调用

**统一格式化处理**：用于实现业务中统一的格式化处理，这对于很多场景非常有用，减少很多不必要的重复代码

```vue
<template>
  <div>
    <vxe-form border title-background :title-width="100" :data="formData">
      <vxe-form-item title="名称" field="name" span="12"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" formatter="formatSex"></vxe-form-item>
      <vxe-form-item title="银行卡" field="bankCard" span="12" formatter="formatBankcard"></vxe-form-item>
      <vxe-form-item title="日期" field="date" span="12" formatter="formatDate"></vxe-form-item>
      <vxe-form-item title="金额" field="amount" span="12" formatter="formatAmount"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      bankCard: '6222525675674564',
      sex: '1',
      date: '2022-10-24T08:14:18.000Z',
      amount: 10000000,
      age: '54'
    }
    return {
      formData
    }
  }
}
</script>
```

#### 分行/分列

**分行/分列**：分行/分列

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-group span="12">
        <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
          <template #default="params">
            <vxe-number-input v-model="formData.age" @change="changeEvent(params)"></vxe-number-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="生日" field="birthday" span="24" :item-render="{}">
          <template #default="params">
            <vxe-date-picker v-model="formData.birthday" @change="changeEvent(params)"></vxe-date-picker>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="12">
        <vxe-form-item title="昵称" field="nickname" span="24" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="24">
        <vxe-form-item title="描述" field="describe" span="24" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.describe" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      sex: '0',
      age: 22,
      birthday: '',
      describe: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**带边框背景**：通过 `border` 开启边框显示

```vue
<template>
  <div>
    <vxe-form border title-background ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-group span="12">
        <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
          <template #default="params">
            <vxe-number-input v-model="formData.age" @change="changeEvent(params)"></vxe-number-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="生日" field="birthday" span="24" :item-render="{}">
          <template #default="params">
            <vxe-date-picker v-model="formData.birthday" @change="changeEvent(params)"></vxe-date-picker>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="12">
        <vxe-form-item title="昵称" field="nickname" span="24" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="24">
        <vxe-form-item title="描述" field="describe" span="24" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.describe" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      sex: '0',
      age: 22,
      birthday: '',
      describe: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 分组

**分组**：实现分组

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-group span="24" title="基础信息" :title-prefix="{ icon: 'vxe-icon-user', iconStatus: 'primary' }" title-bold vertical>
        <vxe-form-item title="名称" field="name" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="昵称" field="nickname" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="性别" field="sex" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="年龄" field="age" span="8" :item-render="{}">
          <template #default="params">
            <vxe-number-input v-model="formData.age" @change="changeEvent(params)"></vxe-number-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="24" title="隐私信息" :title-prefix="{ icon: 'vxe-icon-lock', iconStatus: 'primary' }" title-bold vertical>
        <vxe-form-item title="生日" field="birthday" span="8" :item-render="{}">
          <template #default="params">
            <vxe-date-picker v-model="formData.birthday" @change="changeEvent(params)"></vxe-date-picker>
          </template>
        </vxe-form-item>
        <vxe-form-item title="身份证" field="identityCard" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.identityCard" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="健康状态" field="health" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.health" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="24" title="其他信息" :title-prefix="{ icon: 'vxe-icon-edit', iconStatus: 'primary' }" title-bold vertical>
        <vxe-form-item title="描述" field="describe" span="24" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.describe" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
        <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      sex: '0',
      age: 22,
      birthday: '',
      identityCard: '',
      health: '',
      describe: '',
      address: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**实现分行/分列**：演示 `form` 的实现分行/分列

```vue
<template>
  <div>
    <vxe-form border title-background title-width="auto" title-align="right" ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-group span="24" title="基础信息" :title-prefix="{ icon: 'vxe-icon-user', iconStatus: 'primary' }" title-bold vertical>
        <vxe-form-item title="名称" field="name" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="昵称" field="nickname" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="性别" field="sex" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="年龄" field="age" span="8" :item-render="{}">
          <template #default="params">
            <vxe-number-input v-model="formData.age" @change="changeEvent(params)"></vxe-number-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="24" title="隐私信息" :title-prefix="{ icon: 'vxe-icon-lock', iconStatus: 'primary' }" title-bold vertical>
        <vxe-form-item title="生日" field="birthday" span="8" :item-render="{}">
          <template #default="params">
            <vxe-date-picker v-model="formData.birthday" @change="changeEvent(params)"></vxe-date-picker>
          </template>
        </vxe-form-item>
        <vxe-form-item title="身份证" field="identityCard" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.identityCard" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="健康状态" field="health" span="8" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.health" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-group span="24" title="其他信息" :title-prefix="{ icon: 'vxe-icon-edit', iconStatus: 'primary' }" title-bold vertical>
        <vxe-form-item title="描述" field="describe" span="24" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.describe" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
        <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      sex: '0',
      age: 22,
      birthday: '',
      identityCard: '',
      health: '',
      describe: '',
      address: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 显示与隐藏项

**显示与隐藏项**：通过修改 `visible` 属性来设置是否显示，更新后会自动响应变化

```vue
<template>
  <div>
    <vxe-button status="success" @click="sexVisible = true">显示sex</vxe-button>
    <vxe-button status="info" @click="sexVisible = false">隐藏sex</vxe-button>
    <vxe-button status="success" @click="ageVisible = true">显示sex</vxe-button>
    <vxe-button status="info" @click="ageVisible = false">隐藏sex</vxe-button>

    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :visible="sexVisible" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :visible="ageVisible" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
        <template #default="params">
          <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexVisible = true
    const ageVisible = true
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      address: ''
    }
    return {
      formData,
      sexVisible,
      ageVisible
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**显示与隐藏项**：通过调用 `showItem`, `hideItem` 方法来设置是否显示

```vue
<template>
  <div>
    <vxe-button status="success" @click="showItemEvent('sex')">显示sex</vxe-button>
    <vxe-button status="info" @click="hideItemEvent('sex')">隐藏sex</vxe-button>
    <vxe-button status="success" @click="showItemEvent('age')">显示age</vxe-button>
    <vxe-button status="info" @click="hideItemEvent('age')">隐藏age</vxe-button>

    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
        <template #default="params">
          <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      address: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    showItemEvent(field) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.showItem(field)
      }
    },
    hideItemEvent(field) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.hideItem(field)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**自定义显示与隐藏**：通过 `visibleMethod` 自定义表单项是否显示，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :visible-method="visibleMethod" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
        <template #default="params">
          <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      sex: '',
      age: '',
      address: ''
    }
    return {
      formData
    }
  },
  methods: {
    visibleMethod(params) {
      return !!params.data.name
    },
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 权限码

**权限码**：通过给右键菜单选项配置 `permissionCode` 权限码后，会根据权限来自动隐藏

**权限控制**：查看全局权限控制

```vue
<template>
  <div>
    <vxe-form :data="formData" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" permission-code="UserManagePage" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="昵称（无权限显示）" field="nickname" span="24" permission-code="UserDownloadPage" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="地址" field="address" span="24" :item-render="{ name: 'VxeTextarea' }"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      address: ''
    }
    return {
      formData
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 自定义布局

**自定义布局**：默认是配置式布局，当需要试用灵活的自定义布局时，可以通过设置 `custom-layout` 启用，启用后可以使用任意元素组合布局

```vue
<template>
  <div>
    <vxe-form ref="formRef" custom-layout :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
      <div style="width: 100%">
        <div style="color: red">自定义内容</div>
        <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" width="60"></vxe-image>
      </div>
      <div style="width: 100%; height: 180px; padding-left: 30px">
        <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <div style="color: red">自定义内容</div>
        <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" width="60"></vxe-image>
        <vxe-form-item title="角色" field="role" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-image src="https://vxeui.com/resource/avatarImg/avatar1.jpeg" width="60"></vxe-image>
        <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
          <template #default="params">
            <vxe-number-input v-model="formData.age" @change="changeEvent(params)"></vxe-number-input>
          </template>
        </vxe-form-item>
      </div>
      <div style="width: 100%">
        <vxe-button type="submit" status="primary" content="提交"></vxe-button>
        <vxe-button type="reset" content="重置"></vxe-button>
      </div>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      role: '',
      sex: '',
      age: 18
    }
    const formRules = {
      name: [
        { required: true, message: '请输入名称' },
        { min: 3, max: 5, message: '长度在 3 到 5 个字符' }
      ],
      role: [{ required: true, message: '请输入' }],
      sex: [{ required: true, message: '请选择性别' }],
      age: [
        { required: true, message: '请输入年龄' },
        {
          validator({ itemValue }) {
            // 自定义校验
            if (Number(itemValue) > 35 || Number(itemValue) < 18) {
              return new Error('年龄在 18 ~ 35 之间')
            }
          }
        }
      ]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 折叠表单

##### 展开与收起

**展开与收起**：当表单很多的时候，不希望默认显示全部，这个时候就可以开启表单折叠功能。通过设置 `folding` 为可折叠表单项与 `collapse-node` 设置折叠表单项，就可以自动启用表单项的折叠功能

```vue
<template>
  <div>
    <vxe-form title-colon ref="formRef" title-width="100" title-align="right" :data="formData" @submit="submitEvent">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="大小" field="num" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.num" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="创建时间" field="createDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.createDate" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="更新时间" field="updateDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.updateDate" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      role: '',
      nickname: 'Testing',
      sex: '',
      age: '',
      num: '',
      createDate: '',
      updateDate: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

**手动展开与收起**：通过设置 `collapseStatus` 为 false，调用 `toggleCollapse` 方法手动控制展开与收起

```vue
<template>
  <div>
    <vxe-form ref="formRef" title-colon title-width="100" title-align="right" :data="formData" :collapse-status="false">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="大小" field="num" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.num" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="创建时间" field="createDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.createDate" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="更新时间" field="updateDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.updateDate" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button status="primary" content="展开与收起" @click="toggleCollapseEvent"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      role: '',
      nickname: 'Testing',
      sex: '',
      age: '',
      num: '',
      createDate: '',
      updateDate: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    toggleCollapseEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.toggleCollapse()
      }
    }
  }
}
</script>
```

##### 自定义按钮文字

**自定义按钮文字**：通过 `collapse-config`.`foldButtonText` 和 `collapse-config`.`unfoldButtonText` 可以自定义图标

```vue
<template>
  <div>
    <vxe-form title-colon ref="formRef" title-width="100" title-align="right" :collapse-config="{ foldButtonText: '收起条件区', unfoldButtonText: '展开条件区' }" :data="formData" @submit="submitEvent">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="大小" field="num" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.num" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="创建时间" field="createDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.createDate" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="更新时间" field="updateDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.updateDate" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      role: '',
      nickname: 'Testing',
      sex: '',
      age: '',
      num: '',
      createDate: '',
      updateDate: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

##### 自定义按钮图标

**自定义按钮图标**：通过 `collapse-config`.`foldIcon` 和 `collapse-config`.`unfoldIcon` 可以自定义图标

```vue
<template>
  <div>
    <vxe-form title-colon ref="formRef" title-width="100" title-align="right" :collapse-config="{ foldButtonText: '关闭', unfoldButtonText: '更多', foldIcon: 'vxe-icon-funnel', unfoldIcon: 'vxe-icon-error-circle' }" :data="formData" @submit="submitEvent">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="昵称" field="nickname" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.nickname" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.sex" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="大小" field="num" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.num" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="创建时间" field="createDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.createDate" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="更新时间" field="updateDate" span="12" folding :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.updateDate" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      role: '',
      nickname: 'Testing',
      sex: '',
      age: '',
      num: '',
      createDate: '',
      updateDate: ''
    }
    return {
      formData
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

#### 数据校验

##### 校验规则配置

**校验规则配置**：通过 `rules` 设置校验规则

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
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
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      role: ''
    }
    const formRules = {
      name: [{ required: true, message: '必须填写' }],
      role: [{ required: true, message: '必须填写' }]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**局部规则**：也可以单独给表单项加 `rules` 局部规则，覆盖全局会覆盖全局规则

```vue
<template>
  <div>
    <vxe-switch v-model="vertical"></vxe-switch>

    <vxe-form border title-background ref="formRef" :vertical="vertical" :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="12" :rules="nameRules" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" :rules="roleRules" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const vertical = true
    const formData = {
      name: '',
      nickname: '',
      role: ''
    }
    const formRules = {}
    const nameRules = [{ required: true, message: '必须填写' }]
    const roleRules = [{ required: true, message: '必须填写' }]
    return {
      vertical,
      formData,
      formRules,
      nameRules,
      roleRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 字符串校验规则

**字符串校验规则**：支持字符串类型的校验，可用于校验字符串的长度

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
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
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      role: ''
    }
    const formRules = {
      role: [{ required: true, message: '必须填写' }]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 数值校验规则

**数值校验规则**：支持数值类型的校验，可用于校验数值的最小值与最大值

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-number-input v-model="formData.age" @change="changeEvent(params)"></vxe-number-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      age: 16
    }
    const formRules = {
      age: [{ required: true, type: 'number', min: 18, max: 28, message: '数值范围18~28' }]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 正则校验规则

**正则校验规则**：支持配置正则表达式进行校验

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui';
export default {
    data() {
        const formData = {
            name: '',
            nickname: '',
            age: ''
        };
        const formRules = {
            name: [
                { required: true, pattern: '^[a-zA-Z]\\w{5,7}
, message: '字母开头5~10位数' }
            ]
        };
        return {
            formData,
            formRules
        };
    },
    methods: {
        changeEvent(params) {
            const $form = this.$refs.formRef;
            if ($form) {
                $form.updateStatus(params);
            }
        },
        submitEvent() {
            VxeUI.modal.message({ content: '保存成功', status: 'success' });
        },
        resetEvent() {
            VxeUI.modal.message({ content: '重置事件', status: 'info' });
        }
    }
}
</script>
```

##### 数组校验规则

**数组校验规则**：支持同步/支持数组类型的校验，可以用于校验数组的长度

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="roleList" span="12" :item-render="{}">
        <template #default="params">
          <vxe-select v-model="formData.roleList" :options="roleOptions" multiple @change="changeEvent(params)"></vxe-select>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      roleList: []
    }
    const formRules = {
      roleList: [{ required: true, type: 'array', message: '至少选一个' }]
    }
    const roleOptions = [
      { label: 'Develop', value: 'develop' },
      { label: 'Test', value: 'test' },
      { label: 'PM', value: 'pm' }
    ]
    return {
      formData,
      formRules,
      roleOptions
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 多关联字段校验规则

**多关联字段校验规则**：当一个控件有多个绑定值或者一个控件与多个控件值存在关联时，可以通过 `rules`.`field` 给每个规则指定对应的字段来校验复杂多字段场景

```vue
<template>
  <div>
    <vxe-form :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="2个字段格式" field="_startAndEnd" span="24" :item-render="{ name: 'VxeDateRangePicker', startField: 'startDate', endField: 'endDate' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      startDate: '',
      endDate: ''
    }
    const formRules = {
      _startAndEnd: [
        { field: 'startDate', required: true, message: '请选择开始时间' },
        { field: 'endDate', required: true, message: '请选择结束时间' }
      ]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 自定义校验规则

**自定义校验规则**：支持同步/异步自定义方法校验，自定义校验比较灵活，适合用于多字段组合校验。如果是异步时，并发校验的先后顺序是不确定的

```vue
<template>
  <div>
    <vxe-form ref="formRef" :data="formData" :rules="formRules" @submit="submitEvent" @reset="resetEvent">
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
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      role: ''
    }
    const formRules = {
      name: [
        { required: true, content: '必须填写' },
        {
          validator({ itemValue }) {
            if (itemValue && (itemValue.length < 3 || itemValue.length > 50)) {
              return new Error('名称长度在 3 到 50 个字符之间')
            }
          }
        }
      ],
      role: [
        {
          validator({ itemValue }) {
            // 模拟服务端校验
            return new Promise((resolve, reject) => {
              setTimeout(() => {
                if (itemValue && !['Develop', 'Test', 'PM'].includes(itemValue)) {
                  reject(new Error('角色不正确'))
                } else {
                  resolve()
                }
              }, 100)
            })
          }
        }
      ]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 显示提示消息

**显示提示消息**：通过设置 `valid-config`.`showErrorMessage` 是否显示校验提示

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="vertical"></vxe-switch> 显示提示：<vxe-switch v-model="validConfig.showErrorMessage"></vxe-switch>

    <vxe-form title-colon ref="formRef" :vertical="vertical" :data="formData" :rules="formRules" :valid-config="validConfig" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-select v-model="formData.sex" :options="sexOptions" @change="changeEvent(params)"></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="备注" field="remark" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.remark" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const vertical = false
    const formData = {
      name: '',
      nickname: '',
      role: '',
      sex: '',
      age: '',
      remark: ''
    }
    const formRules = {
      name: [{ required: true, message: '请输入名称' }],
      sex: [{ required: true, message: '请选择性别' }],
      role: [{ required: true, message: '请选择性别' }],
      age: [{ required: true, message: '请输入年龄' }],
      remark: [{ required: true, message: '请输入年龄' }]
    }
    const validConfig = {
      showErrorMessage: false
    }
    const sexOptions = [
      { label: '女', value: 'Women' },
      { label: '男', value: 'Man' }
    ]
    return {
      vertical,
      formData,
      formRules,
      validConfig,
      sexOptions
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 显示提示图标

**显示提示图标**：通过设置 `valid-config`.`showErrorIcon` 是否显示错误提示图标

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="vertical"></vxe-switch> 显示图标：<vxe-switch v-model="validConfig.showErrorIcon"></vxe-switch>

    <vxe-form title-colon ref="formRef" :vertical="vertical" :data="formData" :rules="formRules" :valid-config="validConfig" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-select v-model="formData.sex" :options="sexOptions" @change="changeEvent(params)"></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="角色" field="role" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.role" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="备注" field="remark" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.remark" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const vertical = false
    const formData = {
      name: '',
      nickname: '',
      role: '',
      sex: '',
      age: '',
      remark: ''
    }
    const formRules = {
      name: [{ required: true, message: '请输入名称' }],
      sex: [{ required: true, message: '请选择性别' }],
      role: [{ required: true, message: '请选择性别' }],
      age: [{ required: true, message: '请输入年龄' }],
      remark: [{ required: true, message: '请输入年龄' }]
    }
    const validConfig = {
      showErrorIcon: true,
      showErrorMessage: false
    }
    const sexOptions = [
      { label: '女', value: 'Women' },
      { label: '男', value: 'Man' }
    ]
    return {
      vertical,
      formData,
      formRules,
      validConfig,
      sexOptions
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 错误提示样式

**错误提示样式**：通过设置 `valid-config`.`theme`='beautify' 设置为高亮样式

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="vertical"></vxe-switch> 显示提示：<vxe-switch v-model="validConfig.showErrorMessage"></vxe-switch> 样式：<vxe-radio-group v-model="validConfig.theme">
      <vxe-radio-button checked-value="normal" content="简化"></vxe-radio-button>
      <vxe-radio-button checked-value="beautify" content="高亮"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-form ref="formRef" :vertical="vertical" :data="formData" :rules="formRules" :valid-config="validConfig" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-select v-model="formData.sex" :options="sexOptions" @change="changeEvent(params)"></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const vertical = false
    const formData = {
      name: '',
      nickname: '',
      sex: '',
      age: ''
    }
    const formRules = {
      name: [{ required: true, message: '请输入名称' }],
      sex: [{ required: true, message: '请选择性别' }],
      age: [{ required: true, message: '请输入年龄' }]
    }
    const validConfig = {
      theme: 'beautify',
      showErrorMessage: true
    }
    const sexOptions = [
      { label: '女', value: 'Women' },
      { label: '男', value: 'Man' }
    ]
    return {
      vertical,
      formData,
      formRules,
      validConfig,
      sexOptions
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**带边框样式**：通过 `border` 开启边框显示

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="vertical"></vxe-switch> 显示提示：<vxe-switch v-model="validConfig.showErrorMessage"></vxe-switch> 样式：<vxe-radio-group v-model="validConfig.theme">
      <vxe-radio-button checked-value="normal" content="简化"></vxe-radio-button>
      <vxe-radio-button checked-value="beautify" content="高亮"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-form border title-background ref="formRef" :vertical="vertical" :data="formData" :rules="formRules" :valid-config="validConfig" @submit="submitEvent" @reset="resetEvent">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.name" @change="changeEvent(params)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{}">
        <template #default="params">
          <vxe-select v-model="formData.sex" :options="sexOptions" @change="changeEvent(params)"></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{}">
        <template #default="params">
          <vxe-input v-model="formData.age" @change="changeEvent(params)"></vxe-input>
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

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const vertical = true
    const formData = {
      name: '',
      nickname: '',
      sex: '',
      age: ''
    }
    const formRules = {
      name: [{ required: true, message: '请输入名称' }],
      sex: [{ required: true, message: '请选择性别' }],
      age: [{ required: true, message: '请输入年龄' }]
    }
    const validConfig = {
      theme: 'beautify',
      showErrorMessage: true
    }
    const sexOptions = [
      { label: '女', value: 'Women' },
      { label: '男', value: 'Man' }
    ]
    return {
      vertical,
      formData,
      formRules,
      validConfig,
      sexOptions
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 手动调用

**手动调用**：通过调用 `validate` 方法手动校验，校验失败会返回错误字段信息，校验成功则不返回值

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">校验</vxe-button>
    <vxe-button @click="resetEvent">重置</vxe-button>
    <vxe-form ref="formRef" :data="formData" :rules="formRules">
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
      <vxe-form-group title="分组" span="24" vertical>
        <vxe-form-item title="备注" field="remark" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.remark" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="地址" field="address" span="12" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
      </vxe-form-group>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      nickname: '',
      role: '',
      remark: '',
      address: ''
    }
    const formRules = {
      name: [{ required: true, message: '必须填写' }],
      role: [{ required: true, message: '必须填写' }],
      remark: [{ required: true, message: '必须填写' }],
      address: [{ required: true, message: '必须填写' }]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    async submitEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        const errMaps = await $form.validate()
        if (!errMaps) {
          VxeUI.modal.message({ content: '验证成功', status: 'success' })
        }
      }
    },
    resetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
        VxeUI.modal.message({ content: '重置事件', status: 'info' })
      }
    }
  }
}
</script>
```

**带边框样式**：通过 `border` 开启边框显示

```vue
<template>
  <div>
    <vxe-switch v-model="vertical"></vxe-switch>
    <vxe-button status="primary" @click="submitEvent">校验</vxe-button>
    <vxe-button @click="resetEvent">重置</vxe-button>

    <vxe-form border title-background ref="formRef" :vertical="vertical" :data="formData" :rules="formRules">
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
      <vxe-form-group title="分组" span="24" vertical>
        <vxe-form-item title="备注" field="remark" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.remark" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="地址" field="address" span="12" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
      </vxe-form-group>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const vertical = true
    const formData = {
      name: '',
      nickname: '',
      role: '',
      remark: '',
      address: ''
    }
    const formRules = {
      name: [{ required: true, message: '必须填写' }],
      role: [{ required: true, message: '必须填写' }],
      remark: [{ required: true, message: '必须填写' }],
      address: [{ required: true, message: '必须填写' }]
    }
    return {
      vertical,
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    async submitEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        const errMaps = await $form.validate()
        if (!errMaps) {
          VxeUI.modal.message({ content: '验证成功', status: 'success' })
        }
      }
    },
    resetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
        VxeUI.modal.message({ content: '重置事件', status: 'info' })
      }
    }
  }
}
</script>
```

**清除校验结果**：通过调用 `clearValidate` 方法清除校验结果

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">校验</vxe-button>
    <vxe-button @click="resetEvent">重置</vxe-button>
    <vxe-button @click="clearValidateEvent">清除校验</vxe-button>

    <vxe-form ref="formRef" :data="formData" :rules="formRules">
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
      <vxe-form-group title="分组" span="24" vertical>
        <vxe-form-item title="备注" field="remark" span="12" :item-render="{}">
          <template #default="params">
            <vxe-input v-model="formData.remark" @change="changeEvent(params)"></vxe-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="地址" field="address" span="12" :item-render="{}">
          <template #default="params">
            <vxe-textarea v-model="formData.address" @change="changeEvent(params)"></vxe-textarea>
          </template>
        </vxe-form-item>
      </vxe-form-group>
    </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: '',
      role: '',
      remark: '',
      address: ''
    }
    const formRules = {
      name: [{ required: true, content: '必须填写' }],
      role: [{ required: true, content: '必须填写' }],
      remark: [{ required: true, content: '必须填写' }],
      address: [{ required: true, content: '必须填写' }]
    }
    return {
      formData,
      formRules
    }
  },
  methods: {
    changeEvent(params) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.updateStatus(params)
      }
    },
    async submitEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        const errMaps = await $form.validate()
        if (!errMaps) {
          VxeUI.modal.message({ content: '验证成功', status: 'success' })
        }
      }
    },
    resetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
        VxeUI.modal.message({ content: '重置事件', status: 'info' })
      }
    },
    clearValidateEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.clearValidate()
      }
    }
  }
}
</script>
```

#### 渲染 - 配置式

##### input 原生-输入框

**input 原生-输入框**：原生输入框

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'input' }"></vxe-form-item>
      <vxe-form-item title="文本框" field="nickname" span="24" :item-render="{ name: 'input' }"></vxe-form-item>
      <vxe-form-item title="数字" field="age" span="24" :item-render="{ name: 'input', attrs: { type: 'number' } }"></vxe-form-item>
      <vxe-form-item title="日期" field="date" span="24" :item-render="{ name: 'input', attrs: { type: 'date' } }"></vxe-form-item>
      <vxe-form-item title="月份" field="month" span="24" :item-render="{ name: 'input', attrs: { type: 'month' } }"></vxe-form-item>
      <vxe-form-item title="周" field="week" span="24" :item-render="{ name: 'input', attrs: { type: 'week' } }"></vxe-form-item>
      <vxe-form-item title="时间" field="time" span="24" :item-render="{ name: 'input', attrs: { type: 'time' } }"></vxe-form-item>
      <vxe-form-item title="颜色" field="color" span="24" :item-render="{ name: 'input', attrs: { type: 'color' } }"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      role: '',
      sex: '',
      age: '',
      date: '',
      time: '',
      month: '',
      week: '',
      color: '',
      address: ''
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    return {
      formData,
      actionItemRender
    }
  }
}
</script>
```

##### textarea 原生-文本域

**textarea 原生-文本域**：原生文本域

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'input' }"></vxe-form-item>
      <vxe-form-item title="文本域" field="address" span="24" :item-render="{ name: 'textarea' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### select 原生-下拉框

**select 原生-下拉框**：原生下拉框

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'input' }"></vxe-form-item>
      <vxe-form-item title="下拉框" field="sex" span="24" :item-render="sexItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框分组" field="type" span="24" :item-render="typeItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'select',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const typeItemRender = {
      name: 'select',
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      sexList: [],
      type: '',
      typeList: []
    }
    return {
      sexItemRender,
      typeItemRender,
      formData
    }
  }
}
</script>
```

##### VxeButtonGroup 按钮组

**VxeButtonGroup 按钮组**：按钮组

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing'
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { name: 'back', content: '返回' },
        { name: 'cancel', content: '取消' },
        { name: 'reset', content: '重置', type: 'reset' },
        { name: 'save', content: '保存', type: 'submit', status: 'primary', icon: 'vxe-icon-save' }
      ],
      events: {
        click(slotParams, { name }) {
          console.log(name)
        }
      }
    }
    return {
      formData,
      actionItemRender
    }
  }
}
</script>
```

##### VxeInput 单行输入框

**VxeInput 单行输入框**：输入框

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="nameItemRender"></vxe-form-item>
      <vxe-form-item title="输入框" field="role" span="24" :item-render="roleItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      role: '',
      sex: '',
      address: ''
    }
    const nameItemRender = {
      name: 'VxeInput'
    }
    const roleItemRender = {
      name: 'VxeInput',
      props: {
        clearable: true,
        placeholder: '输入内容'
      },
      events: {
        input(itemParams, eventParams) {
          const { item } = itemParams
          console.log('input', item.field, eventParams.value)
        }
      }
    }
    return {
      formData,
      nameItemRender,
      roleItemRender
    }
  }
}
</script>
```

##### VxeNumberInput 数值输入框

**VxeNumberInput 数值输入框**：数值输入

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="数值" field="num" span="24" :item-render="{ name: 'VxeNumberInput' }"></vxe-form-item>
      <vxe-form-item title="整数" field="integer" span="24" :item-render="{ name: 'VxeNumberInput', props: { type: 'integer' } }"></vxe-form-item>
      <vxe-form-item title="小数" field="float" span="24" :item-render="{ name: 'VxeNumberInput', props: { type: 'float' } }"></vxe-form-item>
      <vxe-form-item title="金额" field="money" span="24" :item-render="{ name: 'VxeNumberInput', props: { type: 'amount' } }"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      num: null,
      integer: null,
      float: null,
      money: null
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    return {
      formData,
      actionItemRender
    }
  }
}
</script>
```

##### VxeTextarea 文本域

**VxeTextarea 文本域**：文本域

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="文本域" field="address" span="24" :item-render="{ name: 'VxeTextarea' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeSelect 下拉框

**VxeSelect 下拉框**：下拉框

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="下拉框" field="sex" span="24" :item-render="sexItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框多选" field="sexList" span="24" :item-render="sexListItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框分组" field="type" span="24" :item-render="typeItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框分组多选" field="typeList" span="24" :item-render="typeListItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const typeItemRender = {
      name: 'VxeSelect',
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      sexList: [],
      type: '',
      typeList: []
    }
    return {
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender,
      formData
    }
  }
}
</script>
```

##### VxeDatePicker 日期选择

**VxeDatePicker 日期选择**：日期输入

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="日期" field="date" span="24" :item-render="{ name: 'VxeDatePicker' }"></vxe-form-item>
      <vxe-form-item title="年份" field="year" span="24" :item-render="{ name: 'VxeDatePicker', props: { type: 'year' } }"></vxe-form-item>
      <vxe-form-item title="季度" field="quarter" span="24" :item-render="{ name: 'VxeDatePicker', props: { type: 'quarter' } }"></vxe-form-item>
      <vxe-form-item title="月份" field="month" span="24" :item-render="{ name: 'VxeDatePicker', props: { type: 'month' } }"></vxe-form-item>
      <vxe-form-item title="周" field="week" span="24" :item-render="{ name: 'VxeDatePicker', props: { type: 'week' } }"></vxe-form-item>
      <vxe-form-item title="时间" field="time" span="24" :item-render="{ name: 'VxeDatePicker', props: { type: 'time' } }"></vxe-form-item>
      <vxe-form-item title="日期带时间" field="datetime" span="24" :item-render="{ name: 'VxeDatePicker', props: { type: 'datetime' } }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      date: '',
      time: '',
      year: '',
      quarter: '',
      month: '',
      week: '',
      datetime: '',
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeDateRangePicker 日期范围选择

**VxeDateRangePicker 日期范围选择**：日期范围输入

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="字符串格式" field="selectDate" span="24" :item-render="{ name: 'VxeDateRangePicker' }"></vxe-form-item>
      <vxe-form-item title="数组格式" field="dates" span="24" :item-render="{ name: 'VxeDateRangePicker' }"></vxe-form-item>
      <vxe-form-item title="2个字段格式" field="_startAndEnd" span="24" :item-render="{ name: 'VxeDateRangePicker', startField: 'startDate', endField: 'endDate' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      selectDate: '2025-05-10,2025-05-15',
      dates: ['2025-05-02', '2025-05-08'],
      startDate: '2025-05-01',
      endDate: '2025-06-20',
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeCascader 级联选择

**VxeCascader 级联选择**：查看 `cascader` 文档 API

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="级联选择单选" field="region" span="24" :item-render="regionItemRender"></vxe-form-item>
      <vxe-form-item title="级联选择多选" field="regionList" span="24" :item-render="regionListItemRender"></vxe-form-item>
      <vxe-form-item default="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionItemRender = {
      name: 'VxeCascader',
      props: {
        showRadio: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const regionListItemRender = {
      name: 'VxeCascader',
      props: {
        multiple: true,
        showCheckbox: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      region: '',
      regionList: []
    }
    return {
      regionItemRender,
      regionListItemRender,
      actionItemRender,
      formData
    }
  }
}
</script>
```

##### VxeTreeSelect 下拉树选择

**VxeTreeSelect 下拉树选择**：通过 `item-render` 设置自定义渲染

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="下拉框" field="region" span="24" :item-render="regionItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框多选" field="regionList" span="24" :item-render="regionListItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionItemRender = {
      name: 'VxeTreeSelect',
      props: {
        showRadio: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const regionListItemRender = {
      name: 'VxeTreeSelect',
      props: {
        multiple: true,
        showCheckbox: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      region: '',
      regionList: []
    }
    return {
      regionItemRender,
      regionListItemRender,
      actionItemRender,
      formData
    }
  }
}
</script>
```

##### VxeTableSelect 下拉表格选择

**VxeTableSelect 下拉表格选择**：通过 `item-render` 设置自定义渲染

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="下拉表格单选" field="currUser" span="24" :item-render="currUserItemRender"></vxe-form-item>
      <vxe-form-item title="下拉表格多选" field="currUserList" span="24" :item-render="currUserListItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      currUser: '',
      currUserList: []
    }
    const currUserItemRender = {
      name: 'VxeTableSelect',
      props: {
        columns: [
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
        { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
      ]
    }
    const currUserListItemRender = {
      name: 'VxeTableSelect',
      props: {
        multiple: true,
        columns: [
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
        { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    return {
      formData,
      currUserItemRender,
      currUserListItemRender,
      actionItemRender
    }
  }
}
</script>
```

##### VxeSwitch 开关

**VxeSwitch 开关**：开关

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="开关" field="flag1" span="24" :item-render="{ name: 'VxeSwitch' }"></vxe-form-item>
      <vxe-form-item title="开关默认值" field="flag2" span="24" :item-render="{ name: 'VxeSwitch' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      flag1: false,
      flag2: true,
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeRadioGroup 单选组

**VxeRadioGroup 单选组**：单选组

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="单选框" field="hobbies1" span="24" :item-render="hobbies1ItemRender"></vxe-form-item>
      <vxe-form-item title="单选按钮" field="hobbies2" span="24" :item-render="hobbies2ItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbies1ItemRender = {
      name: 'VxeRadioGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbies2ItemRender = {
      name: 'VxeRadioGroup',
      props: {
        type: 'button'
      },
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      hobbies1: '5',
      hobbies2: '3',
      address: ''
    }
    return {
      hobbies1ItemRender,
      hobbies2ItemRender,
      formData
    }
  }
}
</script>
```

##### VxeCheckboxGroup 复选组

**VxeCheckboxGroup 复选组**：复选组

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="复选框" field="hobbiesList" span="24" :item-render="hobbiesItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbiesItemRender = {
      name: 'VxeCheckboxGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      hobbiesList: ['3'],
      address: ''
    }
    return {
      hobbiesItemRender,
      formData
    }
  }
}
</script>
```

##### VxeRate 评分

**VxeRate 评分**：通过 `item-render` 设置自定义渲染

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="评分" field="marks" span="24" :item-render="{ name: 'VxeRate' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      marks: 3
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeSlider 滑块

**VxeSlider 滑块**：通过 `item-render` 设置自定义渲染

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="值" field="num" span="24" :item-render="{ name: 'VxeSlider' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      num: 10
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeUpload 上传

**VxeUpload 上传**：上传文件

**注意事项**：建议将上传方法配置成全局的，这样就可以实现全配置化

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="上传附件" field="fileList1" span="24" :item-render="fileList1Render"></vxe-form-item>
      <vxe-form-item title="上传附件多选" field="fileList2" span="24" :item-render="fileList2ItemRender"></vxe-form-item>
      <vxe-form-item title="上传图片" field="imgList1" span="24" :item-render="imgList1Render"></vxe-form-item>
      <vxe-form-item title="上传图片多选" field="imgList2" span="24" :item-render="imgList2ItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      fileList1: [],
      fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
      imgList1: [],
      imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }]
    }
    const fileList1Render = {
      name: 'VxeUpload',
      props: {
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            return {
              ...res.data
            }
          })
        }
      }
    }
    const fileList2ItemRender = {
      name: 'VxeUpload',
      props: {
        multiple: true,
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            return {
              ...res.data
            }
          })
        }
      }
    }
    const imgList1Render = {
      name: 'VxeUpload',
      props: {
        mode: 'image',
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            return {
              ...res.data
            }
          })
        }
      }
    }
    const imgList2ItemRender = {
      name: 'VxeUpload',
      props: {
        mode: 'image',
        multiple: true,
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            // return { url: ''}
            return {
              ...res.data
            }
          })
        }
      }
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    return {
      formData,
      fileList1Render,
      fileList2ItemRender,
      imgList1Render,
      imgList2ItemRender,
      actionItemRender
    }
  }
}
</script>
```

##### 只读模式

**只读模式**：通过 `readonly` 参数设置表单只读，所有被支持的控件会默认继承该属性

**注意事项**：在只读模式中，校验功能是无效的

```vue
<template>
  <div>
    <vxe-button status="primary" @click="toggleReadonly">切换只读</vxe-button>

    <vxe-form titleColon title-width="120" title-align="right" :readonly="isReadonly" :data="formData" :rules="formRules">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="输入框" field="nickname" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-gather span="24">
        <vxe-form-item title="数字" field="num" span="8" :item-render="{ name: 'VxeInput', props: { type: 'number' } }"></vxe-form-item>
        <vxe-form-item title="整数" field="integer" span="8" :item-render="{ name: 'VxeInput', props: { type: 'integer' } }"></vxe-form-item>
        <vxe-form-item title="小数" field="float" span="8" :item-render="{ name: 'VxeInput', props: { type: 'float' } }"></vxe-form-item>
      </vxe-form-gather>
      <vxe-form-gather span="24">
        <vxe-form-item title="日期" field="date" span="8" :item-render="{ name: 'VxeInput', props: { type: 'date' } }"></vxe-form-item>
        <vxe-form-item title="年份" field="year" span="8" :item-render="{ name: 'VxeInput', props: { type: 'year' } }"></vxe-form-item>
        <vxe-form-item title="季度" field="quarter" span="8" :item-render="{ name: 'VxeInput', props: { type: 'quarter' } }"></vxe-form-item>
        <vxe-form-item title="月份" field="month" span="8" :item-render="{ name: 'VxeInput', props: { type: 'month' } }"></vxe-form-item>
        <vxe-form-item title="周" field="week" span="8" :item-render="{ name: 'VxeInput', props: { type: 'week' } }"></vxe-form-item>
        <vxe-form-item title="时间" field="time" span="8" :item-render="{ name: 'VxeInput', props: { type: 'time' } }"></vxe-form-item>
        <vxe-form-item title="日期带时间" field="datetime" span="8" :item-render="{ name: 'VxeInput', props: { type: 'datetime' } }"></vxe-form-item>
      </vxe-form-gather>
      <vxe-form-item title="下拉框" field="sex" span="12" :item-render="sexItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框多选" field="sexList" span="12" :item-render="sexListItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框分组" field="type" span="12" :item-render="typeItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框分组多选" field="typeList" span="12" :item-render="typeListItemRender"></vxe-form-item>
      <vxe-form-item title="开关" field="flag1" span="24" :item-render="{ name: 'VxeSwitch' }"></vxe-form-item>
      <vxe-form-item title="单选框" field="hobbies1" span="24" :item-render="hobbies1ItemRender"></vxe-form-item>
      <vxe-form-item title="单选按钮" field="hobbies2" span="24" :item-render="hobbies2ItemRender"></vxe-form-item>
      <vxe-form-item title="复选框" field="hobbiesList" span="24" :item-render="hobbiesItemRender"></vxe-form-item>
      <vxe-form-item title="上传附件" field="fileList1" span="24" :item-render="{ name: 'VxeUpload' }"></vxe-form-item>
      <vxe-form-item title="上传附件多选" field="fileList2" span="24" :item-render="{ name: 'VxeUpload', props: { multiple: true } }"></vxe-form-item>
      <vxe-form-item title="上传图片" field="imgList1" span="24" :item-render="{ name: 'VxeUpload', props: { mode: 'image' } }"></vxe-form-item>
      <vxe-form-item title="上传图片多选" field="imgList2" span="24" :item-render="{ name: 'VxeUpload', props: { mode: 'image', multiple: true } }"></vxe-form-item>
      <vxe-form-item title="文本域" field="address" span="24" :item-render="{ name: 'VxeTextarea' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button v-if="!isReadonly" type="reset">重置</vxe-button>
          <vxe-button v-if="!isReadonly" type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const typeItemRender = {
      name: 'VxeSelect',
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const hobbies1ItemRender = {
      name: 'VxeRadioGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbies2ItemRender = {
      name: 'VxeRadioGroup',
      props: {
        type: 'button'
      },
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbiesItemRender = {
      name: 'VxeCheckboxGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      num: '',
      integer: '',
      float: '',
      date: '',
      time: '',
      year: '',
      quarter: '',
      month: '',
      week: '',
      datetime: '',
      sex: 'Man',
      sexList: ['Man', 'Women'],
      type: '1-1',
      typeList: ['1-2', '2-2'],
      flag1: true,
      hobbies1: '5',
      hobbies2: '3',
      hobbiesList: ['3'],
      fileList1: [],
      fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
      imgList1: [],
      imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
      address: '广东省深圳市'
    }
    const formRules = {
      num: [{ required: true, message: '必填' }],
      date: [{ required: true, message: '必填' }],
      type: [{ required: true, message: '必填' }],
      fileList2: [{ required: true, message: '必填' }],
      imgList1: [{ required: true, message: '必填' }]
    }
    return {
      isReadonly: false,
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender,
      hobbies1ItemRender,
      hobbies2ItemRender,
      hobbiesItemRender,
      formData,
      formRules
    }
  },
  methods: {
    toggleReadonly() {
      this.isReadonly = !this.isReadonly
    }
  }
}
</script>
```

##### 禁用模式

**禁用模式**：通过 `disabled` 参数设置表单只读，所有被支持的控件会默认继承该属性

**禁用模式**：在禁用模式中，校验功能是有效的

```vue
<template>
  <div>
    <vxe-button status="primary" @click="toggleDisabled">切换禁用</vxe-button>

    <vxe-form titleColon title-width="120" title-align="right" :disabled="isDisabled" :data="formData" :rules="formRules">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="输入框" field="nickname" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-gather span="24">
        <vxe-form-item title="数字" field="num" span="8" :item-render="{ name: 'VxeInput', props: { type: 'number' } }"></vxe-form-item>
        <vxe-form-item title="整数" field="integer" span="8" :item-render="{ name: 'VxeInput', props: { type: 'integer' } }"></vxe-form-item>
        <vxe-form-item title="小数" field="float" span="8" :item-render="{ name: 'VxeInput', props: { type: 'float' } }"></vxe-form-item>
      </vxe-form-gather>
      <vxe-form-gather span="24">
        <vxe-form-item title="日期" field="date" span="8" :item-render="{ name: 'VxeInput', props: { type: 'date' } }"></vxe-form-item>
        <vxe-form-item title="年份" field="year" span="8" :item-render="{ name: 'VxeInput', props: { type: 'year' } }"></vxe-form-item>
        <vxe-form-item title="季度" field="quarter" span="8" :item-render="{ name: 'VxeInput', props: { type: 'quarter' } }"></vxe-form-item>
        <vxe-form-item title="月份" field="month" span="8" :item-render="{ name: 'VxeInput', props: { type: 'month' } }"></vxe-form-item>
        <vxe-form-item title="周" field="week" span="8" :item-render="{ name: 'VxeInput', props: { type: 'week' } }"></vxe-form-item>
        <vxe-form-item title="时间" field="time" span="8" :item-render="{ name: 'VxeInput', props: { type: 'time' } }"></vxe-form-item>
        <vxe-form-item title="日期带时间" field="datetime" span="8" :item-render="{ name: 'VxeInput', props: { type: 'datetime' } }"></vxe-form-item>
      </vxe-form-gather>
      <vxe-form-item title="下拉框" field="sex" span="12" :item-render="sexItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框多选" field="sexList" span="12" :item-render="sexListItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框分组" field="type" span="12" :item-render="typeItemRender"></vxe-form-item>
      <vxe-form-item title="下拉框分组多选" field="typeList" span="12" :item-render="typeListItemRender"></vxe-form-item>
      <vxe-form-item title="开关" field="flag1" span="24" :item-render="{ name: 'VxeSwitch' }"></vxe-form-item>
      <vxe-form-item title="单选框" field="hobbies1" span="24" :item-render="hobbies1ItemRender"></vxe-form-item>
      <vxe-form-item title="单选按钮" field="hobbies2" span="24" :item-render="hobbies2ItemRender"></vxe-form-item>
      <vxe-form-item title="复选框" field="hobbiesList" span="24" :item-render="hobbiesItemRender"></vxe-form-item>
      <vxe-form-item title="上传附件" field="fileList1" span="24" :item-render="{ name: 'VxeUpload' }"></vxe-form-item>
      <vxe-form-item title="上传附件多选" field="fileList2" span="24" :item-render="{ name: 'VxeUpload', props: { multiple: true } }"></vxe-form-item>
      <vxe-form-item title="上传图片" field="imgList1" span="24" :item-render="{ name: 'VxeUpload', props: { mode: 'image' } }"></vxe-form-item>
      <vxe-form-item title="上传图片多选" field="imgList2" span="24" :item-render="{ name: 'VxeUpload', props: { mode: 'image', multiple: true } }"></vxe-form-item>
      <vxe-form-item title="文本域" field="address" span="24" :item-render="{ name: 'VxeTextarea' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const typeItemRender = {
      name: 'VxeSelect',
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const hobbies1ItemRender = {
      name: 'VxeRadioGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbies2ItemRender = {
      name: 'VxeRadioGroup',
      props: {
        type: 'button'
      },
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbiesItemRender = {
      name: 'VxeCheckboxGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      num: '',
      integer: '',
      float: '',
      date: '',
      time: '',
      year: '',
      quarter: '',
      month: '',
      week: '',
      datetime: '',
      sex: 'Man',
      sexList: ['Man', 'Women'],
      type: '1-1',
      typeList: ['1-2', '2-2'],
      flag1: true,
      hobbies1: '5',
      hobbies2: '3',
      hobbiesList: ['3'],
      fileList1: [],
      fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
      imgList1: [],
      imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
      address: '广东省深圳市'
    }
    const formRules = {
      num: [{ required: true, message: '必填' }],
      date: [{ required: true, message: '必填' }],
      type: [{ required: true, message: '必填' }],
      fileList2: [{ required: true, message: '必填' }],
      imgList1: [{ required: true, message: '必填' }]
    }
    return {
      isDisabled: false,
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender,
      hobbies1ItemRender,
      hobbies2ItemRender,
      hobbiesItemRender,
      formData,
      formRules
    }
  },
  methods: {
    toggleDisabled() {
      this.isDisabled = !this.isDisabled
    }
  }
}
</script>
```

##### 实现联动禁用

**实现联动禁用**：对于很多场景，比如需要控制表单某一项更另外一项联动禁用

```vue
<template>
  <div>
    <vxe-form title-width="120" title-align="right" :data="formData">
      <vxe-form-item title="Name" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="Sex" field="sex" span="12" :item-render="sexItemRender"></vxe-form-item>
      <vxe-form-item title="Role" field="role" span="12" :item-render="roleItemRender"></vxe-form-item>
      <vxe-form-item title="Start time" field="startTime" span="12" :item-render="startTimeItemRender"></vxe-form-item>
      <vxe-form-item title="End time" field="endTime" span="12" :item-render="endTimeItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="actionItemRender"></vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ],
      events: {
        change({ data }) {
          const isDisabled = data.sex !== 'Women'
          roleItemRender.props.disabled = isDisabled
        }
      }
    }
    const roleItemRender = {
      name: 'VxeSelect',
      props: {
        disabled: true
      },
      options: [
        { label: 'Develop', value: '1' },
        { label: 'PM', value: '2' },
        { label: 'Testing', value: '3' },
        { label: 'Designer', value: '4' }
      ]
    }
    const startTimeItemRender = {
      name: 'VxeDatePicker',
      props: {
        disabledMethod({ date }) {
          const endTime = formData.endTime
          if (endTime) {
            const eDate = XEUtils.toStringDate(endTime)
            return date >= eDate
          }
          return false
        }
      }
    }
    const endTimeItemRender = {
      name: 'VxeDatePicker',
      props: {
        disabledMethod({ date }) {
          const startTime = formData.startTime
          if (startTime) {
            const sDate = XEUtils.toStringDate(startTime)
            return date <= sDate
          }
          return false
        }
      }
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formData = {
      name: 'test1',
      nickname: '',
      sex: '',
      role: '',
      startTime: '',
      endTime: ''
    }
    return {
      sexItemRender,
      roleItemRender,
      startTimeItemRender,
      endTimeItemRender,
      actionItemRender,
      formData
    }
  }
}
</script>
```

#### 渲染 - 插槽式

##### VxeButton 按钮

**VxeButton 按钮**：按钮

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button>返回</vxe-button>
          <vxe-button>取消</vxe-button>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      flag1: false,
      flag2: true,
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeInput 单行输入框

**VxeInput 单行输入框**：输入框

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="输入框" field="role" span="24" :item-render="{}">
        <template #default="{ item }">
          <vxe-input v-model="formData.role" placeholder="输入内容" clearable @input="roleInput($event, item)"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      role: '',
      sex: '',
      address: ''
    }
    return {
      formData
    }
  },
  methods: {
    roleInput(eventParams, item) {
      console.log('input', item.field, eventParams.value)
    }
  }
}
</script>
```

##### VxeNumberInput 数值输入框

**VxeNumberInput 数值输入框**：数值输入

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="数值" field="num" span="24" :item-render="{}">
        <template #default>
          <vxe-number-input v-model="formData.num" type="number"></vxe-number-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="整数" field="integer" span="24" :item-render="{}">
        <template #default>
          <vxe-number-input v-model="formData.integer" type="integer"></vxe-number-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="小数" field="float" span="24" :item-render="{}">
        <template #default>
          <vxe-number-input v-model="formData.float" type="float"></vxe-number-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="金额" field="money" span="24" :item-render="{}">
        <template #default>
          <vxe-number-input v-model="formData.money" type="amount"></vxe-number-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      num: null,
      integer: null,
      float: null,
      money: null
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeTextarea 文本域

**VxeTextarea 文本域**：文本域

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="文本域" field="address" span="24" :item-render="{}">
        <template #default>
          <vxe-textarea v-model="formData.address"></vxe-textarea>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeSelect 下拉框

**VxeSelect 下拉框**：下拉框

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="下拉框" field="sex" span="24" :item-render="{}">
        <template #default>
          <vxe-select v-model="formData.sex" :options="sexOptions"></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="下拉框多选" field="sexList" span="24" :item-render="{}">
        <template #default>
          <vxe-select v-model="formData.sexList" :options="sexOptions" multiple></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="下拉框分组" field="type" span="24" :item-render="{}">
        <template #default>
          <vxe-select v-model="formData.type" :optionGroups="typeOptions"></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="下拉框分组多选" field="typeList" span="24" :item-render="{}">
        <template #default>
          <vxe-select v-model="formData.typeList" :optionGroups="typeOptions" multiple></vxe-select>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexOptions = [
      { label: '女', value: 'Women' },
      { label: '男', value: 'Man' }
    ]
    const typeOptions = [
      {
        label: '分类1',
        value: '1',
        options: [
          { label: '跑步', value: '1-1' },
          { label: '游泳', value: '1-2' }
        ]
      },
      {
        label: '分类2',
        value: '2',
        options: [
          { label: '爬山', value: '2-1' },
          { label: '徒步', value: '2-2' }
        ]
      }
    ]
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      sexList: [],
      type: '',
      typeList: []
    }
    return {
      sexOptions,
      typeOptions,
      formData
    }
  }
}
</script>
```

##### VxeDatePicker 日期选择

**VxeDatePicker 日期选择**：日期选择

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="日期" field="date" span="24" :item-render="{}">
        <template #default>
          <vxe-date-picker v-model="formData.date" type="date"></vxe-date-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年份" field="year" span="24" :item-render="{}">
        <template #default>
          <vxe-date-picker v-model="formData.year" type="year"></vxe-date-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="季度" field="quarter" span="24" :item-render="{}">
        <template #default>
          <vxe-date-picker v-model="formData.quarter" type="quarter"></vxe-date-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="月份" field="month" span="24" :item-render="{}">
        <template #default>
          <vxe-date-picker v-model="formData.month" type="month"></vxe-date-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="周" field="week" span="24" :item-render="{}">
        <template #default>
          <vxe-date-picker v-model="formData.week" type="week"></vxe-date-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="时间" field="time" span="24" :item-render="{}">
        <template #default>
          <vxe-date-picker v-model="formData.time" type="time"></vxe-date-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="日期带时间" field="datetime" span="24" :item-render="{}">
        <template #default>
          <vxe-date-picker v-model="formData.date" type="datetime"></vxe-date-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      num: '',
      integer: '',
      float: '',
      date: '',
      time: '',
      year: '',
      quarter: '',
      month: '',
      week: '',
      datetime: '',
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeDateRangePicker 日期范围选择

**VxeDateRangePicker 日期范围选择**：日期范围选择

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="字符串格式" field="selectDate" span="24" :item-render="{}">
        <template #default>
          <vxe-date-range-picker v-model="formData.selectDate" type="date"></vxe-date-range-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="数组格式" field="dates" span="24" :item-render="{}">
        <template #default>
          <vxe-date-range-picker v-model="formData.dates" type="date"></vxe-date-range-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item title="2个字段格式" field="startAndEnd" span="24" :item-render="{}">
        <template #default>
          <vxe-date-range-picker :start-value.sync="formData.startDate" :end-value.sync="formData.endDate" type="date"></vxe-date-range-picker>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      selectDate: '2025-05-10,2025-05-15',
      dates: ['2025-05-02', '2025-05-08'],
      startDate: '2025-05-01',
      endDate: '2025-06-20',
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeCascader 级联选择

**VxeCascader 级联选择**：查看 `cascader` 文档 API

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="级联选择单选" field="region" span="24" :item-render="{}">
        <template #default>
          <vxe-cascader v-model="formData.region" :options="regionOptions" show-radio></vxe-cascader>
        </template>
      </vxe-form-item>
      <vxe-form-item title="级联选择多选" field="regionList" span="24" :item-render="{}">
        <template #default>
          <vxe-cascader v-model="formData.regionList" :options="regionOptions" multiple show-checkbox></vxe-cascader>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionOptions = [
      {
        label: '广东省',
        value: '1',
        children: [
          { label: '深圳市', value: '1-1' },
          { label: '广州市', value: '1-2' }
        ]
      },
      {
        label: '北京',
        value: '2',
        children: [
          { label: '东城区', value: '2-1' },
          { label: '西城区', value: '2-2' }
        ]
      }
    ]
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      region: '',
      regionList: []
    }
    return {
      regionOptions,
      formData
    }
  }
}
</script>
```

##### VxeTreeSelect 下拉树选择

**VxeTreeSelect 下拉树选择**：查看 `tree-select` 文档 API

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="下拉树选择单选" field="region" span="24" :item-render="{}">
        <template #default>
          <vxe-tree-select v-model="formData.region" :options="regionOptions" show-radio></vxe-tree-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="下拉树选择多选" field="regionList" span="24" :item-render="{}">
        <template #default>
          <vxe-tree-select v-model="formData.regionList" :options="regionOptions" multiple show-checkbox></vxe-tree-select>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionOptions = [
      {
        label: '广东省',
        value: '1',
        children: [
          { label: '深圳市', value: '1-1' },
          { label: '广州市', value: '1-2' }
        ]
      },
      {
        label: '北京',
        value: '2',
        children: [
          { label: '东城区', value: '2-1' },
          { label: '西城区', value: '2-2' }
        ]
      }
    ]
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      region: '',
      regionList: []
    }
    return {
      regionOptions,
      formData
    }
  }
}
</script>
```

##### VxeSwitch 开关

**VxeSwitch 开关**：开关

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="开关" field="flag1" span="24" :item-render="{}">
        <template #default>
          <vxe-switch v-model="formData.flag1"></vxe-switch>
        </template>
      </vxe-form-item>
      <vxe-form-item title="开关默认值" field="flag2" span="24" :item-render="{}">
        <template #default>
          <vxe-switch v-model="formData.flag2"></vxe-switch>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      flag1: false,
      flag2: true,
      address: ''
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeRadioGroup 单选组

**VxeRadioGroup 单选组**：单选组

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="单选框" field="hobbies1" span="24" :item-render="{}">
        <template #default>
          <vxe-radio-group v-model="formData.hobbies1" :options="hobbies1Options"></vxe-radio-group>
        </template>
      </vxe-form-item>
      <vxe-form-item title="单选按钮" field="hobbies2" span="24" :item-render="{}">
        <template #default>
          <vxe-radio-group v-model="formData.hobbies2" :options="hobbies2Options" type="button"></vxe-radio-group>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbies1Options = [
      { label: '爬山', value: '1' },
      { label: '干架', value: '2' },
      { label: '干饭', value: '3' },
      { label: '游泳', value: '4' },
      { label: '跑步', value: '5' }
    ]
    const hobbies2Options = [
      { label: '爬山', value: '1' },
      { label: '干架', value: '2' },
      { label: '干饭', value: '3' },
      { label: '游泳', value: '4' },
      { label: '跑步', value: '5' }
    ]
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      hobbies1: '5',
      hobbies2: '3',
      address: ''
    }
    return {
      hobbies1Options,
      hobbies2Options,
      formData
    }
  }
}
</script>
```

##### VxeCheckboxGroup 复选组

**VxeCheckboxGroup 复选组**：复选组

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="复选框" field="hobbiesList" span="24" :item-render="{}">
        <template #default>
          <vxe-checkbox-group v-model="formData.hobbiesList" :options="hobbiesListOptions"></vxe-checkbox-group>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbiesListOptions = [
      { label: '爬山', value: '1' },
      { label: '干架', value: '2' },
      { label: '干饭', value: '3' },
      { label: '游泳', value: '4' },
      { label: '跑步', value: '5' }
    ]
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      hobbiesList: ['3'],
      address: ''
    }
    return {
      hobbiesListOptions,
      formData
    }
  }
}
</script>
```

##### VxeRate 评分

**VxeRate 评分**：演示 `form` 的评分

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="评分" field="marks" span="24" :item-render="{}">
        <template #default>
          <vxe-rate v-model="formData.marks"></vxe-rate>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      marks: 3
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeSlider 滑块

**VxeSlider 滑块**：演示 `form` 的滑动输入

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="值" field="num" span="24">
        <template #default>
          <vxe-slider v-model="formData.num"></vxe-slider>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      num: 10
    }
    return {
      formData
    }
  }
}
</script>
```

##### VxeUpload 上传

**VxeUpload 上传**：上传文件

**注意事项**：建议将上传方法配置成全局的，这样就可以实现全配置化

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="上传附件" field="fileList1" span="24" :item-render="{}">
        <template #default>
          <vxe-upload v-model="formData.fileList1" :upload-method="uploadMethod"></vxe-upload>
        </template>
      </vxe-form-item>
      <vxe-form-item title="上传附件多选" field="fileList2" span="24" :item-render="{}">
        <template #default>
          <vxe-upload v-model="formData.fileList2" :upload-method="uploadMethod" multiple></vxe-upload>
        </template>
      </vxe-form-item>
      <vxe-form-item title="上传图片" field="imgList1" span="24" :item-render="{}">
        <template #default>
          <vxe-upload v-model="formData.imgList1" mode="image" :upload-method="uploadMethod"></vxe-upload>
        </template>
      </vxe-form-item>
      <vxe-form-item title="上传图片多选" field="imgList2" span="24" :item-render="{}">
        <template #default>
          <vxe-upload v-model="formData.imgList2" mode="image" :upload-method="uploadMethod" multiple></vxe-upload>
        </template>
      </vxe-form-item>
      <vxe-form-item default="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      fileList1: [],
      fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
      imgList1: [],
      imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }]
    }
    const uploadMethod = ({ file }) => {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // return { url: ''}
        return {
          ...res.data
        }
      })
    }
    return {
      formData,
      uploadMethod
    }
  }
}
</script>
```

##### 只读模式

**只读模式**：通过 `readonly` 参数设置表单只读，所有被支持的控件会默认继承该属性，如果是自定义的组件，通过插槽接收参数来设置

**注意事项**：在只读模式中，校验功能是无效的

```vue
<template>
  <div>
    <vxe-button status="primary" @click="toggleReadonly">切换只读</vxe-button>

    <vxe-form title-colon title-width="120" title-align="right" :readonly="isReadonly" :data="formData" :rules="formRules">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default="{ readonly }">
          <span v-if="readonly">查看模式：{{ formData.name }}</span>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-group span="24">
        <vxe-form-item title="数字" field="num" span="8" :item-render="{}">
          <template #default="{ readonly }">
            <vxe-number-input v-model="formData.num" :readonly="readonly"></vxe-number-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="金额" field="amount" span="8" :item-render="{}">
          <template #default="{ readonly }">
            <vxe-number-input v-model="formData.amount" type="amount" :readonly="readonly"></vxe-number-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-item title="文本域" field="address" span="24" :item-render="{}">
        <template #default="{ readonly }">
          <vxe-textarea v-model="formData.address" :readonly="readonly"></vxe-textarea>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button v-if="!isReadonly" type="reset">重置</vxe-button>
          <vxe-button v-if="!isReadonly" type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      num: 4236985.3,
      integer: 100000,
      float: 31200.33,
      amount: 100000,
      address: '广东省深圳市'
    }
    const formRules = {
      num: [{ required: true, message: '必填' }]
    }
    const isReadonly = false
    return {
      formData,
      formRules,
      isReadonly
    }
  },
  methods: {
    toggleReadonly() {
      this.isReadonly = !this.isReadonly
    }
  }
}
</script>
```

#### 自定义插槽模板

##### 自定义标题模板

**自定义标题模板**：通过插槽 `title` 来自定义标题模板

```vue
<template>
  <div>
    <vxe-form title-bold :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #title>
          <span style="color: red">名称</span>
        </template>
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
        <template #title>
          <span style="color: blue">性别</span>
        </template>
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.age"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      isEnableName: false,
      isEnableSex: false
    }
    return {
      formData
    }
  }
}
</script>
```

##### 自定义标题前缀模板

**自定义标题前缀模板**：通过插槽 `prefix` 来自定义标题前缀模板

```vue
<template>
  <div>
    <vxe-form :data="formData" title-width="80">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #prefix>
          <vxe-checkbox v-model="formData.isEnableName"></vxe-checkbox>
        </template>
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
        <template #prefix>
          <vxe-checkbox v-model="formData.isEnableSex"></vxe-checkbox>
        </template>
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.age"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      isEnableName: false,
      isEnableSex: false
    }
    return {
      formData
    }
  }
}
</script>
```

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-form vertical :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #prefix>
          <vxe-checkbox v-model="formData.isEnableName"></vxe-checkbox>
        </template>
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
        <template #prefix>
          <vxe-checkbox v-model="formData.isEnableSex"></vxe-checkbox>
        </template>
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.age"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      isEnableName: false,
      isEnableSex: false
    }
    return {
      formData
    }
  }
}
</script>
```

##### 自定义标题后缀模板

**自定义标题后缀模板**：通过插槽 `suffix` 来自定义标题后缀模板

```vue
<template>
  <div>
    <vxe-form :data="formData" title-width="80">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #suffix>
          <vxe-button mode="text" status="primary" icon="vxe-icon-add-user"></vxe-button>
        </template>
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
        <template #suffix>
          <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill"></vxe-button>
        </template>
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.age"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      isEnableName: false,
      isEnableSex: false
    }
    return {
      formData
    }
  }
}
</script>
```

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-form vertical :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #suffix>
          <vxe-button mode="text" status="primary" icon="vxe-icon-add-user"></vxe-button>
        </template>
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
        <template #suffix>
          <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill"></vxe-button>
        </template>
        <template #default>
          <vxe-input v-model="formData.sex"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.age"></vxe-input>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      isEnableName: false,
      isEnableSex: false
    }
    return {
      formData
    }
  }
}
</script>
```

##### 自定义内容模板

**自定义内容模板**：通过插槽 `default` 自定义内容模板

```vue
<template>
  <div>
    <vxe-form :data="formData">
      <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.sex" style="width: 40%"></vxe-input>
          <vxe-checkbox v-model="formData.isEnable"></vxe-checkbox>
          <vxe-input v-model="formData.age" style="width: 40%"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="图片" field="age" span="24" :item-render="{}">
        <template #default>
          <vxe-image :src="formData.imgUrl" :height="200"></vxe-image>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '',
      age: '',
      isEnable: true,
      imgUrl: 'https://vxeui.com/resource/img/fj577.jpg'
    }
    return {
      formData
    }
  }
}
</script>
```

#### 在页签中使用

**在页签中使用**：当表单项非常多时，可以将表单拆分到多个页签中

```vue
<template>
  <div>
    <vxe-tabs v-model="activeTab" height="200">
      <vxe-tab-pane title="页签1" name="1">
        <vxe-form ref="formRef1" :data="formData" :rules="formRules1">
          <vxe-form-item title="名称" field="name" span="24" :item-render="{}">
            <template #default="params">
              <vxe-input v-model="formData.name" @change="changeEvent1(params)"></vxe-input>
            </template>
          </vxe-form-item>
          <vxe-form-item title="昵称" field="nickname" span="24" :item-render="{}">
            <template #default="params">
              <vxe-input v-model="formData.nickname" @change="changeEvent1(params)"></vxe-input>
            </template>
          </vxe-form-item>
        </vxe-form>
      </vxe-tab-pane>

      <vxe-tab-pane title="页签2" name="2">
        <vxe-form ref="formRef2" :data="formData" :rules="formRules2">
          <vxe-form-item title="性别" field="sex" span="24" :item-render="{}">
            <template #default="params">
              <vxe-select v-model="formData.sex" :options="sexOptions" @change="changeEvent2(params)"></vxe-select>
            </template>
          </vxe-form-item>
          <vxe-form-item title="年龄" field="age" span="24" :item-render="{}">
            <template #default="params">
              <vxe-input v-model="formData.age" @change="changeEvent2(params)"></vxe-input>
            </template>
          </vxe-form-item>
        </vxe-form>
      </vxe-tab-pane>

      <vxe-tab-pane title="页签3" name="3">
        <vxe-form ref="formRef3" :data="formData" :rules="formRules3">
          <vxe-form-item title="地址" field="address" span="24" :item-render="{}">
            <template #default="params">
              <vxe-textarea v-model="formData.age" @change="changeEvent3(params)"></vxe-textarea>
            </template>
          </vxe-form-item>
        </vxe-form>
      </vxe-tab-pane>
    </vxe-tabs>

    <div style="text-align: center">
      <vxe-button>取消</vxe-button>
      <vxe-button status="primary" @click="submitEvent">提交</vxe-button>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: '',
      sex: '',
      age: '',
      address: ''
    }
    const sexOptions = [
      { label: '女', value: 'Women' },
      { label: '男', value: 'Man' }
    ]
    const formRules1 = {
      name: [{ required: true, content: '必须填写' }],
      nickname: [{ required: true, content: '必须填写' }]
    }
    const formRules2 = {
      sex: [{ required: true, content: '必须填写' }],
      age: [{ required: true, content: '必须填写' }]
    }
    const formRules3 = {
      address: [{ required: true, content: '必须填写' }]
    }
    return {
      activeTab: '1',
      formData,
      sexOptions,
      formRules1,
      formRules2,
      formRules3
    }
  },
  methods: {
    changeEvent1(params) {
      const $form1 = this.$refs.formRef1
      if ($form1) {
        $form1.updateStatus(params)
      }
    },
    changeEvent2(params) {
      const $form2 = this.$refs.formRef2
      if ($form2) {
        $form2.updateStatus(params)
      }
    },
    changeEvent3(params) {
      const $form3 = this.$refs.formRef3
      if ($form3) {
        $form3.updateStatus(params)
      }
    },
    async submitEvent() {
      this.activeTab = '1'
      await this.$nextTick()
      const $form1 = this.$refs.formRef1
      if ($form1) {
        const errMap = await $form1.validate()
        if (errMap) {
          return
        }
      }
      this.activeTab = '2'
      await this.$nextTick()
      const $form2 = this.$refs.formRef2
      if ($form2) {
        const errMap = await $form2.validate()
        if (errMap) {
          return
        }
      }
      this.activeTab = '3'
      await this.$nextTick()
      const $form3 = this.$refs.formRef3
      if ($form3) {
        const errMap = await $form3.validate()
        if (errMap) {
          return
        }
      }
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

#### 实现简历模板

**实现简历模板**：通过设置 `border` 和分组布局来实现简历模板

```vue
<template>
  <div>
    <p>边框：<vxe-switch v-model="border"></vxe-switch> 标题背景：<vxe-switch v-model="titleBackground"></vxe-switch></p>

    <vxe-form :border="border" :title-background="titleBackground" vertical-align="center" title-width="100" :data="formData">
      <vxe-form-item title="个人简历" field="name" span="24" title-align="center" :show-content="false" title-bold></vxe-form-item>
      <vxe-form-item title="名称" field="name" span="12" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="性别" field="sex" span="12" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="年龄" field="age" span="12" :item-render="{ name: 'VxeNumberInput', props: { type: 'integer' } }"></vxe-form-item>
      <vxe-form-item title="联系电话" field="mobile" span="12" :item-render="{ name: 'VxeNumberInput', props: { type: 'integer' } }"></vxe-form-item>
      <vxe-form-item title="教育经历" field="educationExperience" span="24" vertical :item-render="{ name: 'VxeTextarea', props: { autoSize: { minRows: 2, maxRows: 8 } } }"></vxe-form-item>
      <vxe-form-item title="专业技能" field="professionalSkill" span="24" vertical :item-render="{ name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } }"></vxe-form-item>
      <vxe-form-item title="工作经历" field="workExperience" span="24" vertical :item-render="{ name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } }"></vxe-form-item>
      <vxe-form-item title="项目经验" field="projectExperience" span="24" vertical :item-render="{ name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } }"></vxe-form-item>
      <vxe-form-item title="自我评价" field="selfEvaluation" span="24" vertical :item-render="{ name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } }"></vxe-form-item>
      <vxe-form-item align="center" span="24" :item-render="{}">
        <template #default>
          <vxe-button type="submit" status="primary" content="提交"></vxe-button>
          <vxe-button type="reset" content="重置"></vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: 'Testing',
      sex: '女',
      age: '22',
      mobile: '',
      professionalSkill: '',
      educationExperience: '',
      workExperience: '',
      projectExperience: '',
      selfEvaluation: ''
    }
    return {
      border: true,
      titleBackground: false,
      formData
    }
  }
}
</script>
```

### 2. 配置式表单

#### 基础功能

**基础功能**：适合用于低代码平台，纯 JSON 生成表单

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: 'test1',
        nickname: '',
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 数据类型

**数据类型**：使用对象形式

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**深层结构**：可用于带有复杂层级的场景

**数据类型注意事项**：需要注意字段名的 "." 关键字，该关键字用于层深层结构的数据，层级越深越影响性能，具体取决于数据量大小

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        info: {
          sex: '',
          age: ''
        }
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'info.sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'info.age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 横向排列

**横向排列**：演示 `form` 的横向排列

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', itemRender: { name: 'VxeInput' } },
        {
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 上下布局

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-radio-group v-model="formOptions.vertical">
      <vxe-radio-button :checked-value="false" content="上下布局"></vxe-radio-button>
      <vxe-radio-button :checked-value="true" content="左右布局"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      vertical: true,
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 24, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 边距

**边距**：去掉边距

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      padding: false,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      padding: false,
      vertical: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题冒号

**标题冒号**：演示 `form` 的标题冒号

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleColon: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleColon: true,
      vertical: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题加粗

**标题加粗**：演示 `form` 的标题加粗

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleBold: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**上下布局**：演示 `form` 的上下布局

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleBold: true,
      vertical: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题宽度

**标题宽度**：默认自适应内容宽度

**注意事项**：需要注意的是标题宽度设置仅对左右布局时有效

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别性别', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 24, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**固定宽度**：固定宽度，通过 `title-width` 设置

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别性别', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 24, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**自适应宽度**：标题宽度支持自适应 `title-width`='auto'，会自适应调整为最大的宽度

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 'auto',
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别性别', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 24, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题对齐方式

**标题对齐方式**：通过 `title-align` 设置标题对齐方式，标题对齐方式需要设置标题宽度后生效

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleAlign: 'left',
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**标题居中对齐**：演示 `form` 的标题居中对齐

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleAlign: 'center',
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**标题右对齐**：演示 `form` 的标题右对齐

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleAlign: 'right',
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 内容对齐方式

**内容对齐方式**：通过 `align` 设置内容对齐方式

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      align: 'left',
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: 'Women',
        age: '20'
      },
      items: [
        { field: 'name', title: '名称', span: 24 },
        { field: 'sex', title: '性别', span: 12 },
        { field: 'age', title: '年龄', span: 12 }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**内容居中对齐**：演示 `form` 的内容居中对齐

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      align: 'center',
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: 'Women',
        age: '20'
      },
      items: [
        { field: 'name', title: '名称', span: 24 },
        { field: 'sex', title: '性别', span: 12 },
        { field: 'age', title: '年龄', span: 12 }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**内容右对齐**：演示 `form` 的内容右对齐

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      align: 'right',
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: 'Women',
        age: '20'
      },
      items: [
        { field: 'name', title: '名称', span: 24 },
        { field: 'sex', title: '性别', span: 12 },
        { field: 'age', title: '年龄', span: 12 }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

#### 溢出隐藏

**溢出隐藏**：默认是自动换行

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '太长，超出自动换行太长，超出自动换行', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**超出隐藏**：启用 `title-overflow` 之后，标题会自动显示超出隐藏

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      titleOverflow: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '超出隐藏，超出隐藏，超出隐藏，超出隐藏', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题前缀图标

**标题前缀图标**：通过 `title-prefix` 设置标题后缀提示

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      padding: false,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' }, titlePrefix: { content: '左边图标', icon: 'vxe-icon-user-fill' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' }, titlePrefix: { content: '右边图标', icon: 'vxe-icon-warning-triangle', iconStatus: 'error' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 标题后缀图标

**标题后缀图标**：通过 `title-suffix` 设置标题后缀提示

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      padding: false,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' }, titleSuffix: { content: '右边图标', icon: 'vxe-icon-user-fill' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' }, titleSuffix: { content: '右边图标', icon: 'vxe-icon-warning-triangle', iconStatus: 'error' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 边框

**边框**：通过 `border` 实现带边框的表格样式

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions = {
      border: true,
      verticalAlign: 'center',
      titleWidth: 100,
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**带边框样式**：演示 `form` 的带边框样式

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions = {
      border: true,
      vertical: true,
      verticalAlign: 'center',
      titleWidth: 100,
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

#### 标题背景

**标题背景**：通过 `border` 和 `title-background` 实现带背景的表格样式

**注意事项**：标题背景只对 `border` 开启后有效

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions = {
      border: true,
      titleBackground: true,
      verticalAlign: 'center',
      titleWidth: 100,
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**垂直布局**：演示 `form` 的垂直布局

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions = {
      border: true,
      vertical: true,
      titleBackground: true,
      verticalAlign: 'center',
      titleWidth: 100,
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

#### 格式化内容

**格式化内容**：局部自定义 `formatter` 格式化内容

**注意事项**：`formatter` 只会在指定的 `field` 值发生改变时触发格式化，如果想要多字段关联变化请使用 自定义模板

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const sexList = [
      { label: '女', value: '0' },
      { label: '男', value: '1' }
    ]
    const formOptions = {
      border: true,
      titleWidth: 100,
      titleBackground: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        bankCard: '6222525675674564',
        sex: '1',
        date: '2022-10-24T08:14:18.000Z',
        amount: 10000000,
        age: '54'
      },
      items: [
        { field: 'name', title: '名称', span: 12 },
        {
          field: 'sex',
          title: '性别',
          span: 12,
          formatter({ itemValue }) {
            const item = sexList.find((item) => item.value === itemValue)
            return item ? item.label : itemValue
          }
        },
        {
          field: 'bankCard',
          title: '银行卡',
          span: 12,
          formatter({ itemValue }) {
            return XEUtils.commafy(XEUtils.toValueString(itemValue), { spaceNumber: 4, separator: ' ' })
          }
        },
        {
          field: 'date',
          title: '日期',
          span: 12,
          formatter({ itemValue }) {
            return XEUtils.toDateString(itemValue, 'yyyy-MM-dd')
          }
        },
        {
          field: 'amount',
          title: '金额',
          span: 12,
          formatter({ itemValue }) {
            return XEUtils.commafy(XEUtils.toNumber(itemValue), { digits: 2 })
          }
        }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**全局格式化**：全局格式化内容，使用 `formatter` 添加格式函数，会在渲染的时候自动调用

**统一格式化处理**：用于实现业务中统一的格式化处理，这对于很多场景非常有用，减少很多不必要的重复代码

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      titleWidth: 100,
      titleBackground: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        bankCard: '6222525675674564',
        sex: '1',
        date: '2022-10-24T08:14:18.000Z',
        amount: 10000000,
        age: '54'
      },
      items: [
        { field: 'name', title: '名称', span: 12 },
        { field: 'sex', title: '性别', span: 12, formatter: 'formatSex' },
        { field: 'bankCard', title: '银行卡', span: 12, formatter: 'formatBankcard' },
        { field: 'date', title: '日期', span: 12, formatter: 'formatDate' },
        { field: 'amount', title: '金额', span: 12, formatter: 'formatAmount' }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

#### 分行/分列

**分行/分列**：分行/分列

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        nickname: '',
        sex: '0',
        age: 22,
        birthday: '',
        describe: ''
      },
      items: [
        {
          span: 12,
          children: [
            { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
            { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
            { field: 'age', title: '年龄', span: 24, itemRender: { name: 'VxeNumberInput' } },
            { field: 'birthday', title: '生日', span: 24, itemRender: { name: 'VxeDatePicker' } }
          ]
        },
        {
          span: 12,
          children: [{ field: 'nickname', title: '昵称', span: 24, itemRender: { name: 'VxeInput' } }]
        },
        {
          span: 24,
          children: [{ field: 'describe', title: '描述', span: 24, itemRender: { name: 'VxeTextarea' } }]
        },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**带边框背景**：演示 `form` 的带边框背景

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      data: {
        name: '',
        nickname: '',
        sex: '0',
        age: 22,
        birthday: '',
        describe: ''
      },
      items: [
        {
          span: 12,
          children: [
            { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
            { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
            { field: 'age', title: '年龄', span: 24, itemRender: { name: 'VxeNumberInput' } },
            { field: 'birthday', title: '生日', span: 24, itemRender: { name: 'VxeDatePicker' } }
          ]
        },
        {
          span: 12,
          children: [{ field: 'nickname', title: '昵称', span: 24, itemRender: { name: 'VxeInput' } }]
        },
        {
          span: 24,
          children: [{ field: 'describe', title: '描述', span: 24, itemRender: { name: 'VxeTextarea' } }]
        },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 分组

**分组**：实现分组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        nickname: '',
        sex: '0',
        age: 22,
        birthday: '',
        identityCard: '',
        health: '',
        describe: '',
        address: ''
      },
      items: [
        {
          span: 24,
          vertical: true,
          titleBold: true,
          title: '基础信息',
          titlePrefix: {
            icon: 'vxe-icon-user',
            iconStatus: 'primary'
          },
          children: [
            { field: 'name', title: '名称', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'nickname', title: '昵称', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'sex', title: '性别', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'age', title: '年龄', span: 8, itemRender: { name: 'VxeNumberInput' } }
          ]
        },
        {
          span: 24,
          vertical: true,
          titleBold: true,
          title: '隐私信息',
          titlePrefix: {
            icon: 'vxe-icon-lock',
            iconStatus: 'primary'
          },
          children: [
            { field: 'birthday', title: '生日', span: 8, itemRender: { name: 'VxeDatePicker' } },
            { field: 'identityCard', title: '身份证', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'health', title: '健康状态', span: 8, itemRender: { name: 'VxeInput' } }
          ]
        },
        {
          span: 24,
          vertical: true,
          titleBold: true,
          title: '其他信息',
          titlePrefix: {
            icon: 'vxe-icon-edit',
            iconStatus: 'primary'
          },
          children: [
            { field: 'describe', title: '备注', span: 24, itemRender: { name: 'VxeTextarea' } },
            { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } }
          ]
        },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**实现分行/分列**：演示 `form` 的分行/分列

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      titleWidth: 'auto',
      titleAlign: 'right',
      data: {
        name: '',
        nickname: '',
        sex: '0',
        age: 22,
        birthday: '',
        identityCard: '',
        health: '',
        describe: '',
        address: ''
      },
      items: [
        {
          span: 24,
          vertical: true,
          titleBold: true,
          title: '基础信息',
          titlePrefix: {
            icon: 'vxe-icon-user',
            iconStatus: 'primary'
          },
          children: [
            { field: 'name', title: '名称', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'nickname', title: '昵称', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'sex', title: '性别', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'age', title: '年龄', span: 8, itemRender: { name: 'VxeNumberInput' } }
          ]
        },
        {
          span: 24,
          vertical: true,
          titleBold: true,
          title: '隐私信息',
          titlePrefix: {
            icon: 'vxe-icon-lock',
            iconStatus: 'primary'
          },
          children: [
            { field: 'birthday', title: '生日', span: 8, itemRender: { name: 'VxeDatePicker' } },
            { field: 'identityCard', title: '身份证', span: 8, itemRender: { name: 'VxeInput' } },
            { field: 'health', title: '健康状态', span: 8, itemRender: { name: 'VxeInput' } }
          ]
        },
        {
          span: 24,
          vertical: true,
          titleBold: true,
          title: '其他信息',
          titlePrefix: {
            icon: 'vxe-icon-edit',
            iconStatus: 'primary'
          },
          children: [
            { field: 'describe', title: '备注', span: 24, itemRender: { name: 'VxeTextarea' } },
            { field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } }
          ]
        },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 显示与隐藏项

**显示与隐藏项**：通过调用 `showItem`, `hideItem` 方法来设置是否显示

```vue
<template>
  <div>
    <vxe-button status="success" @click="showItemEvent('sex')">显示sex</vxe-button>
    <vxe-button status="info" @click="hideItemEvent('sex')">隐藏sex</vxe-button>
    <vxe-button status="success" @click="showItemEvent('age')">显示age</vxe-button>
    <vxe-button status="info" @click="hideItemEvent('age')">隐藏age</vxe-button>

    <vxe-form ref="formRef" v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, visible: true, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, visible: true, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, visible: true, itemRender: { name: 'VxeInput' } },
        { field: 'address', title: '地址', span: 24, visible: true, itemRender: { name: 'VxeTextarea' } },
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
    showItemEvent(field) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.showItem(field)
      }
    },
    hideItemEvent(field) {
      const $form = this.$refs.formRef
      if ($form) {
        $form.hideItem(field)
      }
    },
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**自定义显示与隐藏**：通过 `visibleMethod` 自定义表单项是否显示，当需要进行判断逻辑时就非常有用了

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"></vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        {
          field: 'age',
          title: '年龄',
          span: 12,
          visibleMethod({ data }) {
            return !!data.name
          },
          itemRender: { name: 'VxeInput' }
        },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 权限码

**权限码**：通过给右键菜单选项配置 `permissionCode` 权限码后，会根据权限来自动隐藏

**权限控制**：查看全局权限控制

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"></vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, permissionCode: 'UserManagePage', itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称（无权限显示）', span: 24, permissionCode: 'UserDownloadPage', itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

#### 重置表单值

**重置表单值**：默认情况下，表单项的值会被重置为空。在表单中只要存在 `button` 且 `type`=reset，点击该按钮就可以字段触发重置，也可以手动调用 `reset`() 方法重置

```vue
<template>
  <div>
    <vxe-button status="primary" @click="handleResetEvent">手动重置</vxe-button>
    <vxe-form ref="formRef" v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: '',
        startDate: '',
        endDate: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexListItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: '_startAndEnd', title: '日期范围', span: 24, itemRender: { name: 'VxeDateRangePicker', startField: 'startDate', endField: 'endDate' } },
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
      formOptions,
      sexListItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    },
    handleResetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
      }
    }
  }
}
</script>
```

**自定义重置值**：可以通过 `reset-value` 来自定义字段重置值

```vue
<template>
  <div>
    <vxe-button status="primary" @click="handleResetEvent">手动重置</vxe-button>
    <vxe-form ref="formRef" v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        age: '',
        startDate: '',
        endDate: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' }, resetValue: 'test1' },
        { field: 'sex', title: '性别', span: 12, itemRender: sexListItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        {
          field: '_startAndEnd',
          title: '日期范围',
          span: 24,
          resetValue({ currentField }) {
            if (currentField === 'startDate') {
              return '2026-08-20'
            }
            if (currentField === 'endDate') {
              return '2026-08-20'
            }
            return ''
          },
          itemRender: {
            name: 'VxeDateRangePicker',
            startField: 'startDate',
            endField: 'endDate'
          }
        },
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
      formOptions,
      sexListItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    },
    handleResetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
      }
    }
  }
}
</script>
```

#### 折叠表单

##### 展开与收起

**展开与收起**：当表单很多的时候，不希望默认显示全部，这个时候就可以开启表单折叠功能。通过设置 `folding` 为可折叠表单项与 `collapse-node` 设置折叠表单项，就可以自动启用表单项的折叠功能

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 100,
      titleColon: true,
      titleAlign: 'right',
      data: {
        name: 'test1',
        role: '',
        nickname: 'Testing',
        sex: '',
        age: '',
        num: '',
        createDate: '',
        updateDate: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'num', title: '大小', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'createDate', title: '创建时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'updateDate', title: '更新时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        {
          align: 'center',
          span: 24,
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
    return {
      formOptions
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

**手动展开与收起**：通过设置 `collapseStatus` 为 false，调用 `toggleCollapse` 方法手动控制展开与收起

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 100,
      titleColon: true,
      titleAlign: 'right',
      collapseStatus: false,
      data: {
        name: 'test1',
        role: '',
        nickname: 'Testing',
        sex: '',
        age: '',
        num: '',
        createDate: '',
        updateDate: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'num', title: '大小', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'createDate', title: '创建时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'updateDate', title: '更新时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        {
          align: 'center',
          span: 24,
          itemRender: {
            name: 'VxeButton',
            props: { content: '展开与收起', status: 'primary' },
            events: {
              click(params) {
                params.$form.toggleCollapse()
              }
            }
          }
        }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### 自定义按钮文字

**自定义按钮文字**：通过 `collapse-config`.`foldButtonText` 和 `collapse-config`.`unfoldButtonText` 可以自定义图标

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 100,
      titleColon: true,
      titleAlign: 'right',
      collapseConfig: {
        foldButtonText: '收起条件区',
        unfoldButtonText: '展开条件区'
      },
      data: {
        name: 'test1',
        role: '',
        nickname: 'Testing',
        sex: '',
        age: '',
        num: '',
        createDate: '',
        updateDate: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'num', title: '大小', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'createDate', title: '创建时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'updateDate', title: '更新时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        {
          align: 'center',
          span: 24,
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
    return {
      formOptions
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

##### 自定义按钮图标

**自定义按钮图标**：通过 `collapse-config`.`foldIcon` 和 `collapse-config`.`unfoldIcon` 可以自定义图标

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 100,
      titleColon: true,
      titleAlign: 'right',
      collapseConfig: {
        foldButtonText: '关闭',
        unfoldButtonText: '更多',
        foldIcon: 'vxe-icon-funnel',
        unfoldIcon: 'vxe-icon-error-circle'
      },
      data: {
        name: 'test1',
        role: '',
        nickname: 'Testing',
        sex: '',
        age: '',
        num: '',
        createDate: '',
        updateDate: ''
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'num', title: '大小', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'createDate', title: '创建时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        { field: 'updateDate', title: '更新时间', span: 12, folding: true, itemRender: { name: 'VxeInput' } },
        {
          align: 'center',
          span: 24,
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
    return {
      formOptions
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

#### 数据校验

##### 校验规则配置

**校验规则配置**：通过给表单加 `rules` 配置全局规则

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        nickname: '',
        role: ''
      },
      rules: {
        name: [{ required: true, message: '必须填写' }],
        role: [{ required: true, message: '必须填写' }]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**局部规则**：也可以单独给表单项加 `rules` 局部规则，覆盖全局会覆盖全局规则

```vue
<template>
  <div>
    <vxe-switch v-model="formOptions.vertical"></vxe-switch>

    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      border: true,
      vertical: true,
      titleBackground: true,
      data: {
        name: '',
        nickname: '',
        role: ''
      },
      rules: {},
      items: [
        {
          field: 'name',
          title: '名称',
          span: 12,
          rules: [{ required: true, message: '必须填写' }],
          itemRender: { name: 'VxeInput' }
        },
        {
          field: 'role',
          title: '角色',
          span: 12,
          rules: [{ required: true, message: '必须填写' }],
          itemRender: { name: 'VxeInput' }
        },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 字符串校验规则

**字符串校验规则**：支持字符串类型的校验，可用于校验字符串的长度

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        nickname: '',
        role: ''
      },
      rules: {
        role: [{ required: true, message: '必须填写' }]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 数值校验规则

**数值校验规则**：支持数值类型的校验，可用于校验数值的最小值与最大值

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        nickname: '',
        age: 16
      },
      rules: {
        age: [{ required: true, type: 'number', min: 18, max: 28, message: '数值范围18~28' }]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeNumberInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 正则校验规则

**正则校验规则**：支持配置正则表达式进行校验

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui';
export default {
    data() {
        const formOptions = {
            data: {
                name: '',
                nickname: '',
                age: ''
            },
            rules: {
                name: [
                    { required: true, pattern: '^[a-zA-Z]\\w{5,7}
, message: '字母开头5~10位数' }
                ]
            },
            items: [
                { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
                { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
        };
        return {
            formOptions
        };
    },
    methods: {
        submitEvent() {
            VxeUI.modal.message({ content: '保存成功', status: 'success' });
        },
        resetEvent() {
            VxeUI.modal.message({ content: '重置事件', status: 'info' });
        }
    }
}
</script>
```

##### 数组校验规则

**数组校验规则**：支持同步/支持数组类型的校验，可以用于校验数组的长度

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const roleListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: 'Develop', value: 'develop' },
        { label: 'Test', value: 'test' },
        { label: 'PM', value: 'pm' }
      ]
    }
    const formOptions = {
      data: {
        name: 'test1',
        nickname: 'Testing',
        roleList: []
      },
      rules: {
        roleList: [{ required: true, type: 'array', message: '至少选一个' }]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'roleList', title: '角色', span: 12, itemRender: roleListItemRender },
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
      formOptions,
      roleListItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 多关联字段校验规则

**多关联字段校验规则**：当一个控件有多个绑定值或者一个控件与多个控件值存在关联时，可以通过 `rules`.`field` 给每个规则指定对应的字段来校验复杂多字段场景

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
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
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: '_startAndEnd', title: '2个字段格式', span: 24, itemRender: { name: 'VxeDateRangePicker', startField: 'startDate', endField: 'endDate' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 自定义校验规则

**自定义校验规则**：支持同步/异步自定义方法校验，自定义校验比较灵活，适合用于多字段组合校验。如果是异步时，并发校验的先后顺序是不确定的

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        nickname: '',
        role: ''
      },
      rules: {
        name: [
          { required: true, content: '必须填写' },
          {
            validator({ itemValue }) {
              if (itemValue && (itemValue.length < 3 || itemValue.length > 50)) {
                return new Error('名称长度在 3 到 50 个字符之间')
              }
            }
          }
        ],
        role: [
          {
            validator({ itemValue }) {
              // 模拟服务端校验
              return new Promise((resolve, reject) => {
                setTimeout(() => {
                  if (itemValue && !['Develop', 'Test', 'PM'].includes(itemValue)) {
                    reject(new Error('角色不正确'))
                  } else {
                    resolve()
                  }
                }, 100)
              })
            }
          }
        ]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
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
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 显示提示消息

**显示提示消息**：通过设置 `valid-config`.`showErrorMessage` 是否显示校验提示

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="formOptions.vertical"></vxe-switch> 显示提示：<vxe-switch v-model="validConfig.showErrorMessage"></vxe-switch>

    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const validConfig = {
      showErrorMessage: false
    }
    const formOptions = {
      vertical: false,
      titleColon: true,
      validConfig,
      data: {
        name: '',
        nickname: '',
        role: '',
        sex: '',
        age: '',
        remark: ''
      },
      rules: {
        name: [{ required: true, message: '请输入名称' }],
        sex: [{ required: true, message: '请选择性别' }],
        role: [{ required: true, message: '请选择性别' }],
        age: [{ required: true, message: '请输入年龄' }],
        remark: [{ required: true, message: '请输入年龄' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'remark', title: '备注', span: 12, itemRender: { name: 'VxeInput' } },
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
      formOptions,
      validConfig,
      sexItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 显示提示图标

**显示提示图标**：通过设置 `valid-config`.`showErrorIcon` 是否显示错误提示图标

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="formOptions.vertical"></vxe-switch> 显示图标：<vxe-switch v-model="validConfig.showErrorIcon"></vxe-switch>

    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const validConfig = {
      showErrorIcon: true,
      showErrorMessage: false
    }
    const formOptions = {
      vertical: false,
      titleColon: true,
      validConfig,
      data: {
        name: '',
        nickname: '',
        role: '',
        sex: '',
        age: '',
        remark: ''
      },
      rules: {
        name: [{ required: true, message: '请输入名称' }],
        sex: [{ required: true, message: '请选择性别' }],
        role: [{ required: true, message: '请选择性别' }],
        age: [{ required: true, message: '请输入年龄' }],
        remark: [{ required: true, message: '请输入年龄' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'remark', title: '备注', span: 12, itemRender: { name: 'VxeInput' } },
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
      formOptions,
      validConfig,
      sexItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 错误提示样式

**错误提示样式**：通过设置 `valid-config`.`theme`='beautify' 设置为高亮样式

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="formOptions.vertical"></vxe-switch> 校验提示信息：<vxe-switch v-model="validConfig.showErrorMessage"></vxe-switch> 校验主题色：<vxe-radio-group v-model="validConfig.theme">
      <vxe-radio-button checked-value="normal" content="简化"></vxe-radio-button>
      <vxe-radio-button checked-value="beautify" content="高亮"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const validConfig = {
      theme: 'normal',
      showErrorMessage: true
    }
    const formOptions = {
      vertical: false,
      validConfig,
      data: {
        name: '',
        nickname: '',
        sex: '',
        age: ''
      },
      rules: {
        name: [{ required: true, message: '请输入名称' }],
        sex: [{ required: true, message: '请选择性别' }],
        age: [{ required: true, message: '请输入年龄' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
      formOptions,
      validConfig,
      sexItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**带边框样式**：演示 `form` 的带边框样式

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="formOptions.vertical"></vxe-switch> 校验提示信息：<vxe-switch v-model="validConfig.showErrorMessage"></vxe-switch> 校验主题色：<vxe-radio-group v-model="validConfig.theme">
      <vxe-radio-button checked-value="normal" content="简化"></vxe-radio-button>
      <vxe-radio-button checked-value="beautify" content="高亮"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const validConfig = {
      theme: 'beautify',
      showErrorMessage: true
    }
    const formOptions = {
      border: true,
      vertical: true,
      titleBackground: true,
      validConfig,
      data: {
        name: '',
        nickname: '',
        sex: '',
        age: ''
      },
      rules: {
        name: [{ required: true, message: '请输入名称' }],
        sex: [{ required: true, message: '请选择性别' }],
        age: [{ required: true, message: '请输入年龄' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
      formOptions,
      validConfig,
      sexItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

**错误单元格背景色**：通过设置 `valid-config`.`showErrorBackground` 显示校验错误单元格背景色

```vue
<template>
  <div>
    垂直布局：<vxe-switch v-model="formOptions.vertical"></vxe-switch> 校验提示信息：<vxe-switch v-model="validConfig.showErrorMessage"></vxe-switch> 校验背景色：<vxe-switch v-model="validConfig.showErrorBackground"></vxe-switch> 校验主题色：<vxe-radio-group v-model="validConfig.theme">
      <vxe-radio-button checked-value="normal" content="简化"></vxe-radio-button>
      <vxe-radio-button checked-value="beautify" content="高亮"></vxe-radio-button>
    </vxe-radio-group>

    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const validConfig = {
      theme: 'beautify',
      showErrorMessage: true,
      showErrorBackground: true
    }
    const formOptions = {
      border: true,
      vertical: true,
      titleBackground: true,
      validConfig,
      data: {
        name: '',
        nickname: '',
        sex: '',
        age: ''
      },
      rules: {
        name: [{ required: true, message: '请输入名称' }],
        sex: [{ required: true, message: '请选择性别' }],
        age: [{ required: true, message: '请输入年龄' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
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
      formOptions,
      validConfig,
      sexItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 值改变时自动提交

**值改变时自动提交**：通过设置 `itemRender`.`changeToSubmit` 是否在 change 时自动提交,该参数对于下拉选项类型的控件就非常有用了

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions" @submit="submitEvent" @reset="resetEvent"> </vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ],
      changeToSubmit: true
    }
    const formOptions = {
      vertical: false,
      titleColon: true,
      data: {
        name: '',
        nickname: '',
        role: '',
        sex: '',
        age: '',
        date: ''
      },
      rules: {
        name: [{ required: true, message: '请输入名称' }],
        sex: [{ required: true, message: '请选择性别' }],
        role: [{ required: true, message: '请选择性别' }],
        age: [{ required: true, message: '请输入年龄' }],
        remark: [{ required: true, message: '请输入年龄' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: sexItemRender },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'date', title: '日期', span: 12, itemRender: { name: 'VxeDatePicker', changeToSubmit: true } },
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
      formOptions,
      sexItemRender
    }
  },
  methods: {
    submitEvent() {
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    },
    resetEvent() {
      VxeUI.modal.message({ content: '重置事件', status: 'info' })
    }
  }
}
</script>
```

##### 手动调用

**手动调用**：通过调用 `validate` 方法手动校验，校验失败会返回错误字段信息，校验成功则不返回值

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">校验</vxe-button>
    <vxe-button @click="resetEvent">重置</vxe-button>
    <vxe-form ref="formRef" v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        nickname: '',
        role: '',
        remark: '',
        address: ''
      },
      rules: {
        name: [{ required: true, message: '必须填写' }],
        role: [{ required: true, message: '必须填写' }],
        remark: [{ required: true, message: '必须填写' }],
        address: [{ required: true, message: '必须填写' }]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
        {
          title: '分组',
          span: 24,
          vertical: true,
          children: [
            { field: 'remark', title: '备注', span: 12, itemRender: { name: 'VxeInput' } },
            { field: 'address', title: '地址', span: 12, itemRender: { name: 'VxeTextarea' } }
          ]
        }
      ]
    }
    return {
      formOptions
    }
  },
  methods: {
    async submitEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        const errMaps = await $form.validate()
        if (!errMaps) {
          VxeUI.modal.message({ content: '验证成功', status: 'success' })
        }
      }
    },
    resetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
        VxeUI.modal.message({ content: '重置事件', status: 'info' })
      }
    }
  }
}
</script>
```

**带边框样式**：演示 `form` 的带边框样式

```vue
<template>
  <div>
    <vxe-switch v-model="formOptions.vertical"></vxe-switch>
    <vxe-button status="primary" @click="submitEvent">校验</vxe-button>
    <vxe-button @click="resetEvent">重置</vxe-button>

    <vxe-form ref="formRef" v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      border: true,
      vertical: true,
      titleBackground: true,
      data: {
        name: '',
        nickname: '',
        role: '',
        remark: '',
        address: ''
      },
      rules: {
        name: [{ required: true, message: '必须填写' }],
        role: [{ required: true, message: '必须填写' }],
        remark: [{ required: true, message: '必须填写' }],
        address: [{ required: true, message: '必须填写' }]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
        {
          title: '分组',
          span: 24,
          vertical: true,
          children: [
            { field: 'remark', title: '备注', span: 12, itemRender: { name: 'VxeInput' } },
            { field: 'address', title: '地址', span: 12, itemRender: { name: 'VxeTextarea' } }
          ]
        }
      ]
    }
    return {
      formOptions
    }
  },
  methods: {
    async submitEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        const errMaps = await $form.validate()
        if (!errMaps) {
          VxeUI.modal.message({ content: '验证成功', status: 'success' })
        }
      }
    },
    resetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
        VxeUI.modal.message({ content: '重置事件', status: 'info' })
      }
    }
  }
}
</script>
```

**校验指定字段**：通过调用 `validateField` 校验指定的字段，通过调用 `clearValidate` 清除校验结果

```vue
<template>
  <div>
    <vxe-button status="primary" @click="submitEvent">校验</vxe-button>
    <vxe-button @click="resetEvent">重置</vxe-button>
    <vxe-button @click="validateFieldEvent">校验名称</vxe-button>
    <vxe-button @click="clearValidateEvent">清除校验</vxe-button>

    <vxe-form ref="formRef" v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formOptions = {
      data: {
        name: '',
        role: '',
        remark: '',
        address: ''
      },
      rules: {
        name: [{ required: true, content: '必须填写' }],
        role: [{ required: true, content: '必须填写' }],
        remark: [{ required: true, content: '必须填写' }],
        address: [{ required: true, content: '必须填写' }]
      },
      items: [
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'role', title: '角色', span: 12, itemRender: { name: 'VxeInput' } },
        {
          title: '分组',
          span: 24,
          vertical: true,
          children: [
            { field: 'remark', title: '备注', span: 12, itemRender: { name: 'VxeInput' } },
            { field: 'address', title: '地址', span: 12, itemRender: { name: 'VxeTextarea' } }
          ]
        }
      ]
    }
    return {
      formOptions
    }
  },
  methods: {
    async submitEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        const errMaps = await $form.validate()
        if (!errMaps) {
          VxeUI.modal.message({ content: '验证成功', status: 'success' })
        }
      }
    },
    resetEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.reset()
        VxeUI.modal.message({ content: '重置事件', status: 'info' })
      }
    },
    async validateFieldEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        const errMap = await $form.validateField('name')
        if (errMap) {
          VxeUI.modal.message({ content: '校验不通过！', status: 'error' })
        } else {
          VxeUI.modal.message({ content: '校验成功！', status: 'success' })
        }
      }
    },
    clearValidateEvent() {
      const $form = this.$refs.formRef
      if ($form) {
        $form.clearValidate()
      }
    }
  }
}
</script>
```

#### 渲染 - 配置式

##### input 原生-输入框

**input 原生-输入框**：原生输入框

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        role: '',
        sex: '',
        age: '',
        date: '',
        time: '',
        month: '',
        week: '',
        color: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'input' } },
        { field: 'nickname', title: '文本框', span: 24, itemRender: { name: 'input' } },
        { field: 'age', title: '数字', span: 24, itemRender: { name: 'input', attrs: { type: 'number' } } },
        { field: 'date', title: '日期', span: 24, itemRender: { name: 'input', attrs: { type: 'date' } } },
        { field: 'month', title: '月份', span: 24, itemRender: { name: 'input', attrs: { type: 'month' } } },
        { field: 'week', title: '周', span: 24, itemRender: { name: 'input', attrs: { type: 'week' } } },
        { field: 'time', title: '时间', span: 24, itemRender: { name: 'input', attrs: { type: 'time' } } },
        { field: 'color', title: '颜色', span: 24, itemRender: { name: 'input', attrs: { type: 'color' } } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### textarea 原生-文本域

**textarea 原生-文本域**：原生文本域

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'input' } },
        { field: 'address', title: '文本域', span: 24, itemRender: { name: 'textarea' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### select 原生-下拉框

**select 原生-下拉框**：原生下拉框

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'select',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const typeItemRender = {
      name: 'select',
      optionGroups: [
        {
          label: '分类1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        sexList: [],
        type: '',
        typeList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'input' } },
        { field: 'sex', title: '下拉框', span: 24, itemRender: sexItemRender },
        { field: 'type', title: '下拉框分组', span: 24, itemRender: typeItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      sexItemRender,
      typeItemRender,
      formOptions
    }
  }
}
</script>
```

##### VxeInput 单行输入框

**VxeInput 单行输入框**：输入框

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const nameItemRender = {
      name: 'VxeInput'
    }
    const roleItemRender = {
      name: 'VxeInput',
      props: {
        clearable: true,
        placeholder: '输入内容'
      },
      events: {
        input(itemParams, eventParams) {
          const { item } = itemParams
          console.log('input', item.field, eventParams.value)
        }
      }
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        role: '',
        sex: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: nameItemRender },
        { field: 'role', title: '输入框', span: 24, itemRender: roleItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeButtonGroup 按钮组

**VxeButtonGroup 按钮组**：按钮组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { name: 'back', content: '返回' },
        { name: 'cancel', content: '取消' },
        { name: 'reset', content: '重置', type: 'reset' },
        { name: 'save', content: '保存', type: 'submit', status: 'primary', icon: 'vxe-icon-save' }
      ],
      events: {
        click(slotParams, { name }) {
          console.log(name)
        }
      }
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        hobbies1: '5',
        hobbies2: '3',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeTextarea 文本域

**VxeTextarea 文本域**：查看 `textarea` 文档 API

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'address', title: '文本域', span: 24, itemRender: { name: 'VxeTextarea' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeNumberInput 数值输入

**VxeNumberInput 数值输入**：数值输入

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        num: null,
        integer: null,
        float: null,
        money: null
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'num', title: '数字', span: 24, itemRender: { name: 'VxeNumberInput' } },
        { field: 'integer', title: '整数', span: 24, itemRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
        { field: 'float', title: '小数', span: 24, itemRender: { name: 'VxeNumberInput', props: { type: 'float' } } },
        { field: 'amount', title: '金额', span: 24, itemRender: { name: 'VxeNumberInput', props: { type: 'money' } } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeSelect 下拉框

**VxeSelect 下拉框**：查看 `select` 文档 API

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: []
    }
    const typeItemRender = {
      name: 'VxeSelect',
      optionGroups: [
        {
          label: '分类1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      optionGroups: []
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        sexList: [],
        type: '',
        typeList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '下拉框', span: 24, itemRender: sexItemRender },
        { field: 'sexList', title: '下拉框多选', span: 24, itemRender: sexListItemRender },
        { field: 'type', title: '下拉框分组', span: 24, itemRender: typeItemRender },
        { field: 'typeList', title: '下拉框分组多选', span: 24, itemRender: typeListItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender,
      formOptions
    }
  },
  created() {
    // 模拟后台接口
    setTimeout(() => {
      this.sexListItemRender.options = [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
      this.typeListItemRender.optionGroups = [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }, 200)
  }
}
</script>
```

##### VxeDatePicker 日期选择

**VxeDatePicker 日期选择**：日期选择

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        date: '',
        time: '',
        year: '',
        quarter: '',
        month: '',
        week: '',
        datetime: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'date', title: '日期', span: 24, itemRender: { name: 'VxeDatePicker' } },
        { field: 'year', title: '年份', span: 24, itemRender: { name: 'VxeDatePicker', props: { type: 'year' } } },
        { field: 'quarter', title: '季度', span: 24, itemRender: { name: 'VxeDatePicker', props: { type: 'quarter' } } },
        { field: 'month', title: '月份', span: 24, itemRender: { name: 'VxeDatePicker', props: { type: 'month' } } },
        { field: 'week', title: '周', span: 24, itemRender: { name: 'VxeDatePicker', props: { type: 'week' } } },
        { field: 'time', title: '时间', span: 24, itemRender: { name: 'VxeDatePicker', props: { type: 'time' } } },
        { field: 'datetime', title: '日期带时间', span: 24, itemRender: { name: 'VxeDatePicker', props: { type: 'datetime' } } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeDateRangePicker 日期范围选择

**VxeDateRangePicker 日期范围选择**：日期范围选择

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        selectDate: '2025-05-10,2025-05-15',
        dates: ['2025-05-02', '2025-05-08'],
        startDate: '2025-05-01',
        endDate: '2025-06-20',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'selectDate', title: '字符串格式', span: 24, itemRender: { name: 'VxeDateRangePicker' } },
        { field: 'dates', title: '数组格式', span: 24, itemRender: { name: 'VxeDateRangePicker' } },
        { field: '_startAndEnd', title: '2个字段格式', span: 24, itemRender: { name: 'VxeDateRangePicker', startField: 'startDate', endField: 'endDate' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeCascader 级联选择

**VxeCascader 级联选择**：查看 `cascader` 文档 API

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionItemRender = {
      name: 'VxeCascader',
      props: {
        showRadio: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const regionListItemRender = {
      name: 'VxeCascader',
      props: {
        multiple: true,
        showCheckbox: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '保存', type: 'submit', status: 'primary', icon: 'vxe-icon-save' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        region: '',
        regionList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'region', title: '级联单选', span: 24, itemRender: regionItemRender },
        { field: 'regionList', title: '级联多选', span: 24, itemRender: regionListItemRender },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      regionItemRender,
      regionListItemRender,
      actionItemRender,
      formOptions
    }
  }
}
</script>
```

##### VxeTreeSelect 下拉树选择

**VxeTreeSelect 下拉树选择**：查看 `tree-select` 文档 API

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionItemRender = {
      name: 'VxeTreeSelect',
      props: {
        showRadio: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const regionListItemRender = {
      name: 'VxeTreeSelect',
      props: {
        multiple: true,
        showCheckbox: true
      },
      options: [
        {
          label: '广东省',
          value: '1',
          children: [
            { label: '深圳市', value: '1-1' },
            { label: '广州市', value: '1-2' }
          ]
        },
        {
          label: '北京',
          value: '2',
          children: [
            { label: '东城区', value: '2-1' },
            { label: '西城区', value: '2-2' }
          ]
        }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '保存', type: 'submit', status: 'primary', icon: 'vxe-icon-save' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        region: '',
        regionList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'region', title: '下拉树单选', span: 24, itemRender: regionItemRender },
        { field: 'regionList', title: '下拉树多选', span: 24, itemRender: regionListItemRender },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      regionItemRender,
      regionListItemRender,
      actionItemRender,
      formOptions
    }
  }
}
</script>
```

##### VxeTableSelect 下拉表格选择

**VxeTableSelect 下拉表格选择**：演示 `form` 的下拉树选择

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const currUserItemRender = {
      name: 'VxeTableSelect',
      props: {
        columns: [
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
        { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
      ]
    }
    const currUserListItemRender = {
      name: 'VxeTableSelect',
      props: {
        multiple: true,
        columns: [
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
        { value: 10004, label: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '保存', type: 'submit', status: 'primary', icon: 'vxe-icon-save' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        currUser: '',
        currUserList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'currUser', title: '下拉表格单选', span: 24, itemRender: currUserItemRender },
        { field: 'currUserList', title: '下拉表格多选', span: 24, itemRender: currUserListItemRender },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      currUserItemRender,
      currUserListItemRender,
      actionItemRender,
      formOptions
    }
  }
}
</script>
```

##### VxeSwitch 开关

**VxeSwitch 开关**：开关

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        flag1: false,
        flag2: true,
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'flag1', title: '开关', span: 24, itemRender: { name: 'VxeSwitch' } },
        { field: 'flag2', title: '开关默认值', span: 24, itemRender: { name: 'VxeSwitch' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      actionItemRender
    }
  }
}
</script>
```

##### VxeRadioGroup 单选组件

**VxeRadioGroup 单选组件**：单选组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbies1ItemRender = {
      name: 'VxeRadioGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbies2ItemRender = {
      name: 'VxeRadioGroup',
      props: {
        type: 'button'
      },
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        hobbies1: '5',
        hobbies2: '3',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'hobbies1', title: '单选框', span: 24, itemRender: hobbies1ItemRender },
        { field: 'hobbies2', title: '单选按钮', span: 24, itemRender: hobbies2ItemRender },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      hobbies1ItemRender,
      hobbies2ItemRender,
      actionItemRender,
      formOptions
    }
  }
}
</script>
```

##### VxeCheckboxGroup 复选组

**VxeCheckboxGroup 复选组**：复选组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbiesItemRender = {
      name: 'VxeCheckboxGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        hobbiesList: ['3'],
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'hobbiesList', title: '复选框', span: 24, itemRender: hobbiesItemRender },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      actionItemRender
    }
  }
}
</script>
```

##### VxeRate 评分

**VxeRate 评分**：演示 `form` 的评分

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        marks: 3
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'flag1', title: '评分', span: 24, itemRender: { name: 'VxeRate' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      actionItemRender
    }
  }
}
</script>
```

##### VxeSlider 滑块

**VxeSlider 滑块**：演示 `form` 的滑动输入

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        num: 10
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'num', title: '值', span: 24, itemRender: { name: 'VxeSlider' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      actionItemRender
    }
  }
}
</script>
```

##### VxeImage 图片

**VxeImage 图片**：查看图片

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        imgUrl: 'https://vxeui.com/resource/img/fj562.png'
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'imgUrl', title: '查看图片', span: 24, itemRender: { name: 'VxeImage', props: { width: 100, height: 100 } } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      actionItemRender
    }
  }
}
</script>
```

##### VxeImageGroup 图片组

**VxeImageGroup 图片组**：查看图片组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        imgList: ['https://vxeui.com/resource/img/fj577.jpg', 'https://vxeui.com/resource/img/fj581.jpeg', 'https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png']
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'imgList', title: '查看图片组', span: 24, itemRender: { name: 'VxeImageGroup', props: { imageStyle: { width: 100, height: 100 } } } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      actionItemRender
    }
  }
}
</script>
```

##### VxeUpload 上传

**VxeUpload 上传**：上传文件

**注意事项**：建议将上传方法配置成全局的，这样就可以实现全配置化

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const fileList1ItemRender = {
      name: 'VxeUpload',
      props: {
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            // return { url: ''}
            return {
              ...res.data
            }
          })
        }
      }
    }
    const fileList2ItemRender = {
      name: 'VxeUpload',
      props: {
        multiple: true,
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            // return { url: ''}
            return {
              ...res.data
            }
          })
        }
      }
    }
    const imgList1ItemRender = {
      name: 'VxeUpload',
      props: {
        mode: 'image',
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            // return { url: ''}
            return {
              ...res.data
            }
          })
        }
      }
    }
    const imgList2ItemRender = {
      name: 'VxeUpload',
      props: {
        mode: 'image',
        multiple: true,
        uploadMethod({ file }) {
          const formData = new FormData()
          formData.append('file', file)
          return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
            // return { url: ''}
            return {
              ...res.data
            }
          })
        }
      }
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        fileList1: [],
        fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
        imgList1: [],
        imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'fileList1', title: '上传附件', span: 24, itemRender: fileList1ItemRender },
        { field: 'fileList2', title: '上传附件多选', span: 24, itemRender: fileList2ItemRender },
        { field: 'imgList1', title: '上传图片', span: 24, itemRender: imgList1ItemRender },
        { field: 'imgList2', title: '上传图片多选', span: 24, itemRender: imgList2ItemRender },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      fileList1ItemRender,
      fileList2ItemRender,
      imgList1ItemRender,
      imgList2ItemRender
    }
  }
}
</script>
```

##### 只读模式

**只读模式**：通过 `readonly` 参数设置表单只读，所有被支持的控件会默认继承该属性

**注意事项**：在只读模式中，校验功能是无效的

```vue
<template>
  <div>
    <vxe-button status="primary" @click="toggleReadonly">切换只读</vxe-button>
    <vxe-button status="success" @click="toggleBorder">显示边框</vxe-button>
    <vxe-button status="success" @click="toggleBackground">显示背景</vxe-button>

    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const typeItemRender = {
      name: 'VxeSelect',
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '3',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '3',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const hobbies1ItemRender = {
      name: 'VxeRadioGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbies2ItemRender = {
      name: 'VxeRadioGroup',
      props: {
        type: 'button'
      },
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbiesItemRender = {
      name: 'VxeCheckboxGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      border: false,
      readonly: false,
      titleWidth: 140,
      titleColon: true,
      titleBackground: false,
      titleAlign: 'right',
      data: {
        name: 'test1',
        nickname: 'Testing',
        num: 4236985.3,
        integer: 100000,
        float: 31200.33,
        amount: 100000,
        date: '2025-02-02',
        time: '02:01:02',
        year: '2025-01-01',
        quarter: '2025-04-01',
        month: '2025-10-01',
        week: '2025-03-17',
        datetime: '2025-02-02 10:30:45',
        sex: 'Man',
        sexList: ['Man', 'Women'],
        type: '1-1',
        typeList: ['1-2', '2-2'],
        flag1: true,
        hobbies1: '5',
        hobbies2: '3',
        hobbiesList: ['3'],
        fileList1: [],
        fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
        imgList1: [],
        imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
        address: '广东省深圳市'
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '输入框', span: 24, itemRender: { name: 'VxeInput' } },
        {
          span: 24,
          children: [
            { field: 'num', title: '数字', span: 12, itemRender: { name: 'VxeNumberInput' } },
            { field: 'integer', title: '整数', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
            { field: 'float', title: '小数', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'float' } } },
            { field: 'amount', title: '金额', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'amount' } } }
          ]
        },
        {
          span: 24,
          children: [
            { field: 'date', title: '日期', span: 12, itemRender: { name: 'VxeDatePicker' } },
            { field: 'year', title: '年份', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'year' } } },
            { field: 'quarter', title: '季度', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'quarter' } } },
            { field: 'month', title: '月份', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'month' } } },
            { field: 'week', title: '周', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'week' } } },
            { field: 'time', title: '时间', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'time' } } },
            { field: 'datetime', title: '日期带时间', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'datetime' } } }
          ]
        },
        { field: 'sex', title: '下拉框', span: 12, itemRender: sexItemRender },
        { field: 'sexList', title: '下拉框多选', span: 12, itemRender: sexListItemRender },
        { field: 'type', title: '下拉框分组', span: 12, itemRender: typeItemRender },
        { field: 'typeList', title: '下拉框分组多选', span: 12, itemRender: typeListItemRender },
        { field: 'flag1', title: '开关', span: 24, itemRender: { name: 'VxeSwitch' } },
        { field: 'hobbies1', title: '单选框', span: 24, itemRender: hobbies1ItemRender },
        { field: 'hobbies2', title: '单选按钮', span: 24, itemRender: hobbies2ItemRender },
        { field: 'hobbiesList', title: '复选框', span: 24, itemRender: hobbiesItemRender },
        { field: 'fileList1', title: '上传附件', span: 24, itemRender: { name: 'VxeUpload' } },
        { field: 'fileList2', title: '上传附件多选', span: 24, itemRender: { name: 'VxeUpload', props: { multiple: true } } },
        { field: 'imgList1', title: '上传图片', span: 24, itemRender: { name: 'VxeUpload', props: { mode: 'image' } } },
        { field: 'imgList2', title: '上传图片多选', span: 24, itemRender: { name: 'VxeUpload', props: { mode: 'image', multiple: true } } },
        { field: 'address', title: '文本域', span: 24, itemRender: { name: 'VxeTextarea' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ],
      rules: {
        num: [{ required: true, message: '必填' }],
        date: [{ required: true, message: '必填' }],
        type: [{ required: true, message: '必填' }],
        fileList2: [{ required: true, message: '必填' }],
        imgList1: [{ required: true, message: '必填' }]
      }
    }
    return {
      formOptions,
      actionItemRender
    }
  },
  methods: {
    toggleReadonly() {
      this.formOptions.readonly = !this.formOptions.readonly
    },
    toggleBorder() {
      this.formOptions.border = !this.formOptions.border
    },
    toggleBackground() {
      this.formOptions.titleBackground = !this.formOptions.titleBackground
    }
  }
}
</script>
```

##### 禁用模式

**禁用模式**：通过 `disabled` 参数设置表单只读，所有被支持的控件会默认继承该属性

**禁用模式**：在禁用模式中，校验功能是有效的

```vue
<template>
  <div>
    <vxe-button status="primary" @click="toggleDisabled">切换禁用</vxe-button>
    <vxe-button status="success" @click="toggleBorder">显示边框</vxe-button>
    <vxe-button status="success" @click="toggleBackground">显示背景</vxe-button>

    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const sexListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const typeItemRender = {
      name: 'VxeSelect',
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'VxeSelect',
      props: {
        multiple: true
      },
      optionGroups: [
        {
          label: '分类1',
          value: '1',
          options: [
            { label: '跑步', value: '1-1' },
            { label: '游泳', value: '1-2' }
          ]
        },
        {
          label: '分类2',
          value: '2',
          options: [
            { label: '爬山', value: '2-1' },
            { label: '徒步', value: '2-2' }
          ]
        }
      ]
    }
    const hobbies1ItemRender = {
      name: 'VxeRadioGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbies2ItemRender = {
      name: 'VxeRadioGroup',
      props: {
        type: 'button'
      },
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const hobbiesItemRender = {
      name: 'VxeCheckboxGroup',
      options: [
        { label: '爬山', value: '1' },
        { label: '干架', value: '2' },
        { label: '干饭', value: '3' },
        { label: '游泳', value: '4' },
        { label: '跑步', value: '5' }
      ]
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      border: false,
      disabled: false,
      titleWidth: 140,
      titleColon: true,
      titleBackground: false,
      titleAlign: 'right',
      data: {
        name: 'test1',
        nickname: 'Testing',
        num: '',
        integer: '',
        float: '',
        date: '',
        time: '',
        year: '',
        quarter: '',
        month: '',
        week: '',
        datetime: '',
        sex: 'Man',
        sexList: ['Man', 'Women'],
        type: '1-1',
        typeList: ['1-2', '2-2'],
        flag1: true,
        hobbies1: '5',
        hobbies2: '3',
        hobbiesList: ['3'],
        fileList1: [],
        fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
        imgList1: [],
        imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
        address: '广东省深圳市'
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '输入框', span: 24, itemRender: { name: 'VxeInput' } },
        {
          span: 24,
          children: [
            { field: 'num', title: '数字', span: 12, itemRender: { name: 'VxeNumberInput' } },
            { field: 'integer', title: '整数', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
            { field: 'float', title: '小数', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'float' } } },
            { field: 'amount', title: '金额', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'amount' } } }
          ]
        },
        {
          span: 24,
          children: [
            { field: 'date', title: '日期', span: 12, itemRender: { name: 'VxeDatePicker' } },
            { field: 'year', title: '年份', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'year' } } },
            { field: 'quarter', title: '季度', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'quarter' } } },
            { field: 'month', title: '月份', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'month' } } },
            { field: 'week', title: '周', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'week' } } },
            { field: 'time', title: '时间', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'time' } } },
            { field: 'datetime', title: '日期带时间', span: 12, itemRender: { name: 'VxeDatePicker', props: { type: 'datetime' } } }
          ]
        },
        { field: 'sex', title: '下拉框', span: 12, itemRender: sexItemRender },
        { field: 'sexList', title: '下拉框多选', span: 12, itemRender: sexListItemRender },
        { field: 'type', title: '下拉框分组', span: 12, itemRender: typeItemRender },
        { field: 'typeList', title: '下拉框分组多选', span: 12, itemRender: typeListItemRender },
        { field: 'flag1', title: '开关', span: 24, itemRender: { name: 'VxeSwitch' } },
        { field: 'hobbies1', title: '单选框', span: 24, itemRender: hobbies1ItemRender },
        { field: 'hobbies2', title: '单选按钮', span: 24, itemRender: hobbies2ItemRender },
        { field: 'hobbiesList', title: '复选框', span: 24, itemRender: hobbiesItemRender },
        { field: 'fileList1', title: '上传附件', span: 24, itemRender: { name: 'VxeUpload' } },
        { field: 'fileList2', title: '上传附件多选', span: 24, itemRender: { name: 'VxeUpload', props: { multiple: true } } },
        { field: 'imgList1', title: '上传图片', span: 24, itemRender: { name: 'VxeUpload', props: { mode: 'image' } } },
        { field: 'imgList2', title: '上传图片多选', span: 24, itemRender: { name: 'VxeUpload', props: { mode: 'image', multiple: true } } },
        { field: 'address', title: '文本域', span: 24, itemRender: { name: 'VxeTextarea' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ],
      rules: {
        num: [{ required: true, message: '必填' }],
        date: [{ required: true, message: '必填' }],
        type: [{ required: true, message: '必填' }],
        fileList2: [{ required: true, message: '必填' }],
        imgList1: [{ required: true, message: '必填' }]
      }
    }
    return {
      formOptions,
      actionItemRender
    }
  },
  methods: {
    toggleDisabled() {
      this.formOptions.disabled = !this.formOptions.disabled
    },
    toggleBorder() {
      this.formOptions.border = !this.formOptions.border
    },
    toggleBackground() {
      this.formOptions.titleBackground = !this.formOptions.titleBackground
    }
  }
}
</script>
```

##### 实现联动禁用

**实现联动禁用**：对于很多场景，比如需要控制表单某一项更另外一项联动禁用

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
import XEUtils from 'xe-utils'
export default {
  data() {
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ],
      events: {
        change({ data }) {
          const isDisabled = data.sex !== 'Women'
          roleItemRender.props.disabled = isDisabled
        }
      }
    }
    const roleItemRender = {
      name: 'VxeSelect',
      props: {
        disabled: true
      },
      options: [
        { label: 'Develop', value: '1' },
        { label: 'PM', value: '2' },
        { label: 'Testing', value: '3' },
        { label: 'Designer', value: '4' }
      ]
    }
    const startTimeItemRender = {
      name: 'VxeDatePicker',
      props: {
        disabledMethod({ date }) {
          const endTime = formOptions.data.endTime
          if (endTime) {
            const eDate = XEUtils.toStringDate(endTime)
            return date >= eDate
          }
          return false
        }
      }
    }
    const endTimeItemRender = {
      name: 'VxeDatePicker',
      props: {
        disabledMethod({ date }) {
          const startTime = formOptions.data.startTime
          if (startTime) {
            const sDate = XEUtils.toStringDate(startTime)
            return date <= sDate
          }
          return false
        }
      }
    }
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '提交', type: 'submit', status: 'primary' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      titleAlign: 'right',
      data: {
        name: 'test1',
        nickname: '',
        sex: '',
        role: '',
        startTime: '',
        endTime: ''
      },
      items: [
        { field: 'name', title: 'Name', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: 'Sex', span: 12, itemRender: sexItemRender },
        { field: 'role', title: 'Role', span: 12, itemRender: roleItemRender },
        { field: 'startTime', title: 'Start time', span: 12, itemRender: startTimeItemRender },
        { field: 'endTime', title: 'End time', span: 12, itemRender: endTimeItemRender },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      sexItemRender,
      roleItemRender,
      startTimeItemRender,
      endTimeItemRender,
      formOptions
    }
  }
}
</script>
```

#### 渲染 - 插槽式

##### VxeButton 按钮

**VxeButton 按钮**：按钮

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #action>
        <vxe-button>返回</vxe-button>
        <vxe-button>取消</vxe-button>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing'
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeInput 单行输入框

**VxeInput 单行输入框**：输入框

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #role="{ data, item }">
        <vxe-input v-model="data.role" placeholder="输入内容" clearable @input="roleInput($event, item)"></vxe-input>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        role: '',
        sex: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'nickname', title: '输入框', span: 24, itemRender: {}, slots: { default: 'role' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  },
  methods: {
    roleInput(eventParams, item) {
      console.log('input', item.field, eventParams.value)
    }
  }
}
</script>
```

##### VxeTextarea 文本域

**VxeTextarea 文本域**：文本域

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #address="{ data }">
        <vxe-textarea v-model="data.address"></vxe-textarea>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'address', title: '文本域', span: 24, itemRender: {}, slots: { default: 'address' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeNumberInput 数值输入

**VxeNumberInput 数值输入**：数值输入

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-number-input v-model="data.name"></vxe-number-input>
      </template>

      <template #num="{ data }">
        <vxe-number-input v-model="data.num" type="number"></vxe-number-input>
      </template>

      <template #integer="{ data }">
        <vxe-number-input v-model="data.integer" type="integer"></vxe-number-input>
      </template>

      <template #float="{ data }">
        <vxe-number-input v-model="data.float" type="float"></vxe-number-input>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        num: null,
        integer: null,
        float: null,
        money: null
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'num', title: '数字', span: 24, itemRender: {}, slots: { default: 'num' } },
        { field: 'integer', title: '整数', span: 24, itemRender: {}, slots: { default: 'integer' } },
        { field: 'float', title: '小数', span: 24, itemRender: {}, slots: { default: 'float' } },
        { field: 'money', title: '金额', span: 24, itemRender: {}, slots: { default: 'amount' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeSelect 下拉框

**VxeSelect 下拉框**：下拉框

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #sex="{ data }">
        <vxe-select v-model="data.sex" :options="sexOptions"></vxe-select>
      </template>

      <template #sexList="{ data }">
        <vxe-select v-model="data.sexList" :options="sexOptions" multiple></vxe-select>
      </template>

      <template #type="{ data }">
        <vxe-select v-model="data.type" :optionGroups="typeOptions"></vxe-select>
      </template>

      <template #typeList="{ data }">
        <vxe-select v-model="data.typeList" :optionGroups="typeOptions" multiple></vxe-select>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexOptions = [
      { label: '女', value: 'Women' },
      { label: '男', value: 'Man' }
    ]
    const typeOptions = [
      {
        label: '分类1',
        value: '1',
        options: [
          { label: '跑步', value: '1-1' },
          { label: '游泳', value: '1-2' }
        ]
      },
      {
        label: '分类2',
        value: '2',
        options: [
          { label: '爬山', value: '2-1' },
          { label: '徒步', value: '2-2' }
        ]
      }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        sex: '',
        sexList: [],
        type: '',
        typeList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'sex', title: '下拉框', span: 24, itemRender: {}, slots: { default: 'sex' } },
        { field: 'sexList', title: '下拉框多选', span: 24, itemRender: {}, slots: { default: 'sexList' } },
        { field: 'type', title: '下拉框分组', span: 24, itemRender: {}, slots: { default: 'type' } },
        { field: 'typeList', title: '下拉框分组多选', span: 24, itemRender: {}, slots: { default: 'typeList' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      sexOptions,
      typeOptions,
      formOptions
    }
  }
}
</script>
```

##### VxeDatePicker 日期选择

**VxeDatePicker 日期选择**：日期选择

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #date="{ data }">
        <vxe-date-picker v-model="data.date" type="date"></vxe-date-picker>
      </template>

      <template #year="{ data }">
        <vxe-date-picker v-model="data.year" type="year"></vxe-date-picker>
      </template>

      <template #quarter="{ data }">
        <vxe-date-picker v-model="data.quarter" type="quarter"></vxe-date-picker>
      </template>

      <template #month="{ data }">
        <vxe-date-picker v-model="data.month" type="month"></vxe-date-picker>
      </template>

      <template #week="{ data }">
        <vxe-date-picker v-model="data.week" type="week"></vxe-date-picker>
      </template>

      <template #time="{ data }">
        <vxe-date-picker v-model="data.time" type="time"></vxe-date-picker>
      </template>

      <template #datetime="{ data }">
        <vxe-date-picker v-model="data.date" type="datetime"></vxe-date-picker>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        date: '',
        time: '',
        year: '',
        quarter: '',
        month: '',
        week: '',
        datetime: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'date', title: '日期', span: 24, itemRender: {}, slots: { default: 'date' } },
        { field: 'year', title: '年份', span: 24, itemRender: {}, slots: { default: 'year' } },
        { field: 'quarter', title: '季度', span: 24, itemRender: {}, slots: { default: 'quarter' } },
        { field: 'month', title: '月份', span: 24, itemRender: {}, slots: { default: 'month' } },
        { field: 'week', title: '周', span: 24, itemRender: {}, slots: { default: 'week' } },
        { field: 'time', title: '时间', span: 24, itemRender: {}, slots: { default: 'time' } },
        { field: 'datetime', title: '日期带时间', span: 24, itemRender: {}, slots: { default: 'datetime' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeDateRangePicker 日期范围选择

**VxeDateRangePicker 日期范围选择**：日期范围选择

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #selectDate="{ data }">
        <vxe-date-range-picker v-model="data.selectDate" type="date"></vxe-date-range-picker>
      </template>

      <template #dates="{ data }">
        <vxe-date-range-picker v-model="data.selectDate" type="date"></vxe-date-range-picker>
      </template>

      <template #startAndEnd="{ data }">
        <vxe-date-range-picker :start-value.sync="data.startDate" :end-value.sync="data.endDate" type="date"></vxe-date-range-picker>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        selectDate: '2025-05-10,2025-05-15',
        dates: ['2025-05-02', '2025-05-08'],
        startDate: '2025-05-01',
        endDate: '2025-06-20',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'selectDate', title: '字符串格式', span: 24, itemRender: {}, slots: { default: 'selectDate' } },
        { field: 'dates', title: '数组格式', span: 24, itemRender: {}, slots: { default: 'dates' } },
        { field: 'startAndEnd', title: '2个字段格式', span: 24, itemRender: {}, slots: { default: 'startAndEnd' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeCascader 级联选择

**VxeCascader 级联选择**：查看 `cascader` 文档 API

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #region="{ data }">
        <vxe-cascader v-model="data.type" :options="regionOptions" show-radio></vxe-cascader>
      </template>

      <template #regionList="{ data }">
        <vxe-cascader v-model="data.regionList" :options="regionOptions" multiple show-checkbox></vxe-cascader>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionOptions = [
      {
        label: '广东省',
        value: '1',
        children: [
          { label: '深圳市', value: '1-1' },
          { label: '广州市', value: '1-2' }
        ]
      },
      {
        label: '北京',
        value: '2',
        children: [
          { label: '东城区', value: '2-1' },
          { label: '西城区', value: '2-2' }
        ]
      }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        region: '',
        regionList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'region', title: '下拉树单选', span: 24, itemRender: {}, slots: { default: 'region' } },
        { field: 'regionList', title: '下拉树多选', span: 24, itemRender: {}, slots: { default: 'regionList' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      regionOptions,
      formOptions
    }
  }
}
</script>
```

##### VxeTreeSelect 下拉树选择

**VxeTreeSelect 下拉树选择**：下拉树

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #region="{ data }">
        <vxe-tree-select v-model="data.type" :options="regionOptions" show-radio></vxe-tree-select>
      </template>

      <template #region_list="{ data }">
        <vxe-tree-select v-model="data.regionList" :options="regionOptions" multiple show-checkbox></vxe-tree-select>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionOptions = [
      {
        label: '广东省',
        value: '1',
        children: [
          { label: '深圳市', value: '1-1' },
          { label: '广州市', value: '1-2' }
        ]
      },
      {
        label: '北京',
        value: '2',
        children: [
          { label: '东城区', value: '2-1' },
          { label: '西城区', value: '2-2' }
        ]
      }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        region: '',
        regionList: []
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'region', title: '下拉树单选', span: 24, itemRender: {}, slots: { default: 'region' } },
        { field: 'regionList', title: '下拉树多选', span: 24, itemRender: {}, slots: { default: 'region_list' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      regionOptions,
      formOptions
    }
  }
}
</script>
```

##### VxeSwitch 开关

**VxeSwitch 开关**：开关

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #flag1="{ data }">
        <vxe-switch v-model="data.flag1"></vxe-switch>
      </template>

      <template #flag2="{ data }">
        <vxe-switch v-model="data.flag2"></vxe-switch>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        flag1: false,
        flag2: true,
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'flag1', title: '开关', span: 24, itemRender: {}, slots: { default: 'flag1' } },
        { field: 'flag2', title: '开关默认值', span: 24, itemRender: {}, slots: { default: 'flag2' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeRadioGroup 单选组

**VxeRadioGroup 单选组**：单选组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #hobbies1="{ data }">
        <vxe-radio-group v-model="data.hobbies1" :options="hobbies1Options"></vxe-radio-group>
      </template>

      <template #hobbies2="{ data }">
        <vxe-radio-group v-model="data.hobbies2" :options="hobbies2Options" type="button"></vxe-radio-group>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbies1Options = [
      { label: '爬山', value: '1' },
      { label: '干架', value: '2' },
      { label: '干饭', value: '3' },
      { label: '游泳', value: '4' },
      { label: '跑步', value: '5' }
    ]
    const hobbies2Options = [
      { label: '爬山', value: '1' },
      { label: '干架', value: '2' },
      { label: '干饭', value: '3' },
      { label: '游泳', value: '4' },
      { label: '跑步', value: '5' }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        hobbies1: '5',
        hobbies2: '3',
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'hobbies1', title: '单选框', span: 24, itemRender: {}, slots: { default: 'hobbies1' } },
        { field: 'hobbies2', title: '单选按钮', span: 24, itemRender: {}, slots: { default: 'hobbies2' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      hobbies1Options,
      hobbies2Options,
      formOptions
    }
  }
}
</script>
```

##### VxeCheckboxGroup 复选组

**VxeCheckboxGroup 复选组**：复选组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #hobbiesList="{ data }">
        <vxe-checkbox-group v-model="data.hobbiesList" :options="hobbiesListOptions"></vxe-checkbox-group>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbiesListOptions = [
      { label: '爬山', value: '1' },
      { label: '干架', value: '2' },
      { label: '干饭', value: '3' },
      { label: '游泳', value: '4' },
      { label: '跑步', value: '5' }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        hobbiesList: ['3'],
        address: ''
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'hobbiesList', title: '复选框', span: 24, itemRender: {}, slots: { default: 'hobbiesList' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      hobbiesListOptions,
      formOptions
    }
  }
}
</script>
```

##### VxeRate 评分

**VxeRate 评分**：演示 `form` 的评分

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #marks="{ data }">
        <vxe-rate v-model="data.marks"></vxe-rate>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        marks: 3
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'marks', title: '评分', span: 24, itemRender: {}, slots: { default: 'marks' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeSlider 滑块

**VxeSlider 滑块**：演示 `form` 的滑动输入

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #num="{ data }">
        <vxe-slider v-model="data.num"></vxe-slider>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        num: 10
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'num', title: '值', span: 24, itemRender: {}, slots: { default: 'num' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### VxeImage 图片

**VxeImage 图片**：查看图片

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #imgUrl="{ data }">
        <vxe-image :src="data.imgUrl" width="100" height="100"></vxe-image>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '保存', type: 'submit', status: 'primary', icon: 'vxe-icon-save' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        imgUrl: 'https://vxeui.com/resource/img/fj562.png'
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'imgUrl', title: '查看图片', span: 24, itemRender: {}, slots: { default: 'imgUrl' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      actionItemRender,
      formOptions
    }
  }
}
</script>
```

##### VxeImageGroup 图片组

**VxeImageGroup 图片组**：查看图片组

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #imgList="{ data }">
        <vxe-image-group :url-list="data.imgList" :image-style="{ width: 100, height: 100 }"></vxe-image-group>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const actionItemRender = {
      name: 'VxeButtonGroup',
      options: [
        { content: '重置', type: 'reset' },
        { content: '保存', type: 'submit', status: 'primary', icon: 'vxe-icon-save' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        imgList: ['https://vxeui.com/resource/img/fj577.jpg', 'https://vxeui.com/resource/img/fj581.jpeg', 'https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png']
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'imgList', title: '查看图片组', span: 24, itemRender: {}, slots: { default: 'imgList' } },
        { align: 'center', span: 24, itemRender: actionItemRender }
      ]
    }
    return {
      formOptions,
      actionItemRender
    }
  }
}
</script>
```

##### VxeUpload 上传

**VxeUpload 上传**：上传文件

**注意事项**：建议将上传方法配置成全局的，这样就可以实现全配置化

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #fileList1="{ data }">
        <vxe-upload v-model="data.fileList1" :upload-method="uploadMethod"></vxe-upload>
      </template>

      <template #fileList2="{ data }">
        <vxe-upload v-model="data.fileList2" :upload-method="uploadMethod" multiple></vxe-upload>
      </template>

      <template #imgList1="{ data }">
        <vxe-upload v-model="data.imgList1" mode="image" :upload-method="uploadMethod"></vxe-upload>
      </template>

      <template #imgList2="{ data }">
        <vxe-upload v-model="data.imgList2" mode="image" :upload-method="uploadMethod" multiple></vxe-upload>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
import axios from 'axios'
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '',
        fileList1: [],
        fileList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }],
        imgList1: [],
        imgList2: [{ name: 'fj562.png', url: 'https://vxeui.com/resource/img/fj562.png' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'fileList1', title: '上传附件', span: 24, itemRender: {}, slots: { default: 'fileList1' } },
        { field: 'fileList2', title: '上传附件多选', span: 24, itemRender: {}, slots: { default: 'fileList2' } },
        { field: 'imgList1', title: '上传图片', span: 24, itemRender: {}, slots: { default: 'imgList1' } },
        { field: 'imgList2', title: '上传图片多选', span: 24, itemRender: {}, slots: { default: 'imgList2' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  },
  methods: {
    uploadMethod({ file }) {
      const formData = new FormData()
      formData.append('file', file)
      return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
        // return { url: ''}
        return {
          ...res.data
        }
      })
    }
  }
}
</script>
```

##### 只读模式

**只读模式**：通过 `readonly` 参数设置表单只读，所有被支持的控件会默认继承该属性，如果是自定义的组件，通过插槽接收参数来设置

**注意事项**：在只读模式中，校验功能是无效的

```vue
<template>
  <div>
    <vxe-button status="primary" @click="toggleReadonly">切换只读</vxe-button>
    <vxe-button status="success" @click="toggleBorder">显示边框</vxe-button>
    <vxe-button status="success" @click="toggleBackground">显示背景</vxe-button>

    <vxe-form ref="formRef" v-bind="formOptions">
      <template #name_default="{ data, item, readonly }">
        <span v-if="readonly">查看模式：{{ data[item.field] }}</span>
        <vxe-input v-else v-model="data[item.field]"></vxe-input>
      </template>

      <template #num_default="{ data, item, readonly }">
        <vxe-number-input v-model="data[item.field]" :readonly="readonly"></vxe-number-input>
      </template>

      <template #amount_default="{ data, item, readonly }">
        <vxe-number-input v-model="data[item.field]" type="amount" :readonly="readonly"></vxe-number-input>
      </template>

      <template #address_default="{ data, item, readonly }">
        <vxe-textarea v-model="data[item.field]" :readonly="readonly"></vxe-textarea>
      </template>

      <template #action="{ readonly }">
        <vxe-button v-if="!readonly" type="reset">重置</vxe-button>
        <vxe-button v-if="!readonly" type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: false,
      readonly: false,
      titleWidth: 140,
      titleColon: true,
      titleBackground: false,
      titleAlign: 'right',
      data: {
        name: 'test1',
        nickname: 'Testing',
        num: 4236985.3,
        integer: 100000,
        float: 31200.33,
        amount: 100000,
        address: '广东省深圳市'
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: {}, slots: { default: 'name_default' } },
        {
          span: 24,
          children: [
            { field: 'num', title: '数字', span: 12, itemRender: {}, slots: { default: 'num_default' } },
            { field: 'amount', title: '金额', span: 12, itemRender: {}, slots: { default: 'amount_default' } }
          ]
        },
        { field: 'address', title: '文本域', span: 24, itemRender: {}, slots: { default: 'address_default' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ],
      rules: {
        num: [{ required: true, message: '必填' }]
      }
    }
    return {
      formOptions
    }
  },
  methods: {
    toggleReadonly() {
      this.formOptions.readonly = !this.formOptions.readonly
    },
    toggleBorder() {
      this.formOptions.border = !this.formOptions.border
    },
    toggleBackground() {
      this.formOptions.titleBackground = !this.formOptions.titleBackground
    }
  }
}
</script>
```

#### 自定义插槽模板

##### 自定义标题模板

**自定义标题模板**：通过自定义插槽实现标题模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #sexTitle>
        <span style="color: red">性别</span>
      </template>

      <template #ageTitle>
        <span style="color: blue">年龄</span>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      titleWidth: 80,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '女',
        age: '18',
        isEnableName: false,
        isEnableSex: false
      },
      items: [
        { field: 'name', title: '名称', span: 24 },
        { field: 'sex', title: '性别', span: 12, slots: { title: 'sexTitle' } },
        { field: 'age', title: '年龄', span: 12, slots: { title: 'ageTitle' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script lang="jsx">
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      vertical: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '女',
        age: '18',
        isEnableName: false,
        isEnableSex: false
      },
      items: [
        { field: 'name', title: '名称', span: 24 },
        {
          field: 'sex',
          title: '性别',
          span: 12,
          slots: {
            title() {
              return <span style="color: red;">性别</span>
            }
          }
        },
        {
          field: 'age',
          title: '年龄',
          span: 12,
          slots: {
            title() {
              return <span style="color: blue;">年龄</span>
            }
          }
        }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### 自定义标题前缀模板

**自定义标题前缀模板**：通过插槽 `prefix` 来自定义标题前缀模板

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #namePrefix>
        <vxe-checkbox v-model="formOptions.data.isEnableName"></vxe-checkbox>
      </template>

      <template #sexPrefix>
        <vxe-checkbox v-model="formOptions.data.isEnableSex"></vxe-checkbox>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      titleWidth: 80,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '女',
        age: '18',
        isEnableName: false,
        isEnableSex: false
      },
      items: [
        { field: 'name', title: '名称', span: 24, slots: { prefix: 'namePrefix' } },
        { field: 'sex', title: '性别', span: 24, slots: { prefix: 'sexPrefix' } },
        { field: 'age', title: '年龄', span: 24 }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script lang="jsx">
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      vertical: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '女',
        age: '18',
        isEnableName: false,
        isEnableSex: false
      },
      items: [
        {
          field: 'name',
          title: '名称',
          span: 24,
          slots: {
            prefix: () => {
              return <vxe-checkbox v-model={formOptions.data.isEnableName}></vxe-checkbox>
            }
          }
        },
        {
          field: 'sex',
          title: '性别',
          span: 24,
          slots: {
            prefix: () => {
              return <vxe-checkbox v-model={formOptions.data.isEnableSex}></vxe-checkbox>
            }
          }
        },
        { field: 'age', title: '年龄', span: 24 }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### 自定义标题后缀模板

**自定义标题后缀模板**：通过插槽 `suffix` 来自定义标题后缀模板

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #nameSuffix>
        <vxe-button mode="text" status="primary" icon="vxe-icon-add-user"></vxe-button>
      </template>

      <template #sexSuffix>
        <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill"></vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      titleWidth: 80,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '女',
        age: '18',
        isEnableName: false,
        isEnableSex: false
      },
      items: [
        { field: 'name', title: '名称', span: 24, slots: { extra: 'nameSuffix' } },
        { field: 'sex', title: '性别', span: 12, slots: { suffix: 'sexSuffix' } },
        { field: 'age', title: '年龄', span: 12 }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script lang="jsx">
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: true,
      vertical: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '女',
        age: '18',
        isEnableName: false,
        isEnableSex: false
      },
      items: [
        {
          field: 'name',
          title: '名称',
          span: 24,
          slots: {
            extra: () => {
              return <vxe-button mode="text" status="primary" icon="vxe-icon-add-user"></vxe-button>
            }
          }
        },
        {
          field: 'sex',
          title: '性别',
          span: 12,
          slots: {
            suffix: () => {
              return <vxe-button mode="text" status="error" icon="vxe-icon-delete-fill"></vxe-button>
            }
          }
        },
        { field: 'age', title: '年龄', span: 12 }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

##### 自定义内容模板

**自定义内容模板**：通过自定义插槽实现模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #sexDefault="{ data }">
        <span style="color: red">{{ data.sex }}</span>
      </template>

      <template #ageDefault="{ data }">
        <span style="color: blue">{{ data.age }}岁</span>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '男',
        age: '46',
        address: 'shanghai'
      },
      items: [
        { field: 'name', title: '名称', span: 24 },
        { field: 'sex', title: '性别', span: 12, slots: { default: 'sexDefault' } },
        { field: 'age', title: '年龄', span: 12, slots: { default: 'ageDefault' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**自定义 JSX 模板**：通过自定义插槽实现JSX 模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script lang="jsx">
export default {
  data() {
    const formOptions = {
      border: true,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '男',
        age: '46',
        address: 'shanghai'
      },
      items: [
        { field: 'name', title: '名称', span: 24 },
        {
          field: 'sex',
          title: '性别',
          span: 12,
          slots: {
            default({ data }) {
              return <span style="color: red;">{data.sex}</span>
            }
          }
        },
        {
          field: 'age',
          title: '年龄',
          span: 12,
          slots: {
            default({ data }) {
              return <span style="color: blue;">{data.age}岁</span>
            }
          }
        }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

#### 在页签中使用

**在页签中使用**：当表单项非常多时，可以将表单拆分到多个页签中

```vue
<template>
  <div>
    <vxe-tabs v-model="activeTab" height="200">
      <vxe-tab-pane title="页签1" name="1">
        <vxe-form ref="formRef1" :data="formData" v-bind="formOptions1"></vxe-form>
      </vxe-tab-pane>
      <vxe-tab-pane title="页签2" name="2">
        <vxe-form ref="formRef2" :data="formData" v-bind="formOptions2"></vxe-form>
      </vxe-tab-pane>
      <vxe-tab-pane title="页签3" name="3">
        <vxe-form ref="formRef3" :data="formData" v-bind="formOptions3"></vxe-form>
      </vxe-tab-pane>
    </vxe-tabs>

    <div style="text-align: center">
      <vxe-button>取消</vxe-button>
      <vxe-button status="primary" @click="submitEvent">提交</vxe-button>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const formData = {
      name: 'test1',
      nickname: '',
      sex: '',
      age: '',
      address: ''
    }
    const sexItemRender = {
      name: 'VxeSelect',
      options: [
        { label: '女', value: 'Women' },
        { label: '男', value: 'Man' }
      ]
    }
    const formOptions1 = {
      rules: {
        name: [{ required: true, content: '必须填写' }],
        nickname: [{ required: true, content: '必须填写' }]
      },
      items: [
        { field: 'name', title: '名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'nickname', title: '昵称', span: 24, itemRender: { name: 'VxeInput' } }
      ]
    }
    const formOptions2 = {
      rules: {
        sex: [{ required: true, content: '必须填写' }],
        age: [{ required: true, content: '必须填写' }]
      },
      items: [
        { field: 'sex', title: '性别', span: 24, itemRender: sexItemRender },
        { field: 'age', title: '年龄', span: 24, itemRender: { name: 'VxeInput' } }
      ]
    }
    const formOptions3 = {
      rules: {
        address: [{ required: true, content: '必须填写' }]
      },
      items: [{ field: 'address', title: '地址', span: 24, itemRender: { name: 'VxeTextarea' } }]
    }
    return {
      activeTab: '1',
      formData,
      formOptions1,
      formOptions2,
      formOptions3,
      sexItemRender
    }
  },
  methods: {
    async submitEvent() {
      this.activeTab = '1'
      await this.$nextTick()
      const $form1 = this.$refs.formRef1
      if ($form1) {
        const errMap = await $form1.validate()
        if (errMap) {
          return
        }
      }
      this.activeTab = '2'
      await this.$nextTick()
      const $form2 = this.$refs.formRef2
      if ($form2) {
        const errMap = await $form2.validate()
        if (errMap) {
          return
        }
      }
      this.activeTab = '3'
      await this.$nextTick()
      const $form3 = this.$refs.formRef3
      if ($form3) {
        const errMap = await $form3.validate()
        if (errMap) {
          return
        }
      }
      VxeUI.modal.message({ content: '保存成功', status: 'success' })
    }
  }
}
</script>
```

#### 实现简历模板

**实现简历模板**：通过设置 `border` 和分组布局来实现简历模板

```vue
<template>
  <div>
    <p>边框：<vxe-switch v-model="formOptions.border"></vxe-switch> 标题背景：<vxe-switch v-model="formOptions.titleBackground"></vxe-switch></p>

    <vxe-form v-bind="formOptions"></vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: true,
      titleBackground: false,
      verticalAlign: 'center',
      titleWidth: 100,
      data: {
        name: 'test1',
        nickname: 'Testing',
        sex: '女',
        age: '22',
        mobile: '',
        professionalSkill: '',
        educationExperience: '',
        workExperience: '',
        projectExperience: '',
        selfEvaluation: ''
      },
      items: [
        { title: '个人简历', field: 'name', span: 24, titleAlign: 'center', showContent: false, titleBold: true },
        { field: 'name', title: '名称', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'sex', title: '性别', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'age', title: '年龄', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
        { field: 'mobile', title: '联系电话', span: 12, itemRender: { name: 'VxeNumberInput', props: { type: 'integer' } } },
        { field: 'educationExperience', title: '教育经历', span: 24, vertical: true, itemRender: { name: 'VxeTextarea', props: { autoSize: { minRows: 2, maxRows: 8 } } } },
        { field: 'professionalSkill', title: '专业技能', span: 24, vertical: true, itemRender: { name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } } },
        { field: 'workExperience', title: '工作经历', span: 24, vertical: true, itemRender: { name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } } },
        { field: 'projectExperience', title: '项目经验', span: 24, vertical: true, itemRender: { name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } } },
        { field: 'selfEvaluation', title: '自我评价', span: 24, vertical: true, itemRender: { name: 'VxeTextarea', props: { autoSize: { minRows: 4, maxRows: 8 } } } },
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
  }
}
</script>
```

## 扩展插件（官方）

官方扩展插件示例取自官方文档仓库 `other3`，按目标组件归集；每个插件先给出安装要点，再按官方导航分组给出场景示例。示例一律照抄官方编译产物（纯 JS 版），不重写语法。

### 渲染 ant-design-vue 组件（plugin-render-antd）

**插件说明**：该插件提供了在表格中渲染第三方组件，用于兼容 ant-design-vue 组件库

**安装（NPM）**

```shell
npm install vxe-pc-ui vxe-table @vxe-ui/plugin-render-antd
# 或者
yarn add vxe-pc-ui vxe-table @vxe-ui/plugin-render-antd
# 或者
pnpm add vxe-pc-ui vxe-table @vxe-ui/plugin-render-antd
```

**使用（方式一）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderAntd from '@vxe-ui/plugin-render-antd'
import '@vxe-ui/plugin-render-antd/dist/style.css'
// ...

VxeUI.use(VxeUIPluginRenderAntd, {
  // prefixCls: 'ant'
})

Vue.use(VxeUIBase)
Vue.use(VxeUITable)
//...
```

**CDN 安装**：官方示例页 `https://vxeui.com/resource/useCdn/plugin-render-antd-v3.html`；生产环境建议自托管并锁定版本号。

**注意事项**
- 兼容性提示：适配插件用于解决使用第三方组件时无法选中的问题，比如下拉框等无法选中被自动关闭的问题
- 对应的第三方组件库 ant-design-vue 需自行去安装，安装完成对应的组件库后就可以在表格中使用了
- 使用 NPM 安装
- 自行去安装对应的第三方组件；如果需要使用配置式，则需要全局安装
- 不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号，锁定版本的方法请查看第三方的说明。

#### Form 表单

##### 基础表单

**AInput**

在模板表单中通过 item-render 配置 AInput 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'AInput' }"></vxe-form-item>
      <vxe-form-item title="商品编码" field="nickname" span="24" :item-render="{ name: 'AInput' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <a-button html-type="reset">重置</a-button>
          <a-button html-type="submit" type="primary">提交</a-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: ''
    }
    return {
      formData
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <a-input v-model="formData.name"></a-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="商品编码" field="nickname" span="24" :item-render="{}">
        <template #default>
          <a-input v-model="formData.nickname"></a-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <a-button html-type="reset">重置</a-button>
          <a-button html-type="submit" type="primary">提交</a-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: ''
    }
    return {
      formData
    }
  }
}
</script>
```

**ASelect**

在模板表单中通过 item-render 配置 ASelect 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'AInput' }"></vxe-form-item>
      <vxe-form-item title="销售渠道" field="sex" span="24" :item-render="sexItemRender"></vxe-form-item>
      <vxe-form-item title="销售渠道（多选）" field="sexList" span="24" :item-render="sexListItemRender"></vxe-form-item>
      <vxe-form-item title="商品品类" field="type" span="24" :item-render="typeItemRender"></vxe-form-item>
      <vxe-form-item title="商品品类（多选）" field="typeList" span="24" :item-render="typeListItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <a-button html-type="reset">重置</a-button>
          <a-button html-type="submit" type="primary">提交</a-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: 'SKU-10001',
      sex: '',
      sexList: [],
      type: '',
      typeList: []
    }
    const sexItemRender = {
      name: 'ASelect',
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const sexListItemRender = {
      name: 'ASelect',
      props: {
        mode: 'multiple'
      },
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const typeItemRender = {
      name: 'ASelect',
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'ASelect',
      props: {
        mode: 'multiple'
      },
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    return {
      formData,
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <a-input v-model="formData.name"></a-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="销售渠道" field="sex" span="24" :item-render="{}">
        <template #default>
          <a-select v-model="formData.sex">
            <a-select-option v-for="item in sexOptions" :key="item.value" :label="item.label" :value="item.value">
              <span>{{ item.label }}</span>
            </a-select-option>
          </a-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="销售渠道（多选）" field="sexList" span="24" :item-render="{}">
        <template #default>
          <a-select v-model="formData.sexList" mode="multiple">
            <a-select-option v-for="(item, index) in sexOptions" :key="index" :label="item.label" :value="item.value">
              <span>{{ item.label }}</span>
            </a-select-option>
          </a-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="商品品类" field="type" span="24" :item-render="{}">
        <template #default>
          <a-select v-model="formData.type">
            <a-select-opt-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
              <a-select-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value">
                <span>{{ child.label }}</span>
              </a-select-option>
            </a-select-opt-group>
          </a-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="商品品类（多选）" field="typeList" span="24" :item-render="{}">
        <template #default>
          <a-select v-model="formData.typeList" mode="multiple">
            <a-select-opt-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
              <a-select-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value">
                <span>{{ child.label }}</span>
              </a-select-option>
            </a-select-opt-group>
          </a-select>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <a-button html-type="reset">重置</a-button>
          <a-button html-type="submit" type="primary">提交</a-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: 'SKU-10001',
      sex: '',
      sexList: [],
      type: '',
      typeList: []
    }
    const sexOptions = [
      { label: '线下', value: '线下' },
      { label: '线上', value: '线上' }
    ]
    const typeOptions = [
      {
        label: '数码产品',
        value: '1',
        options: [
          { label: '手机', value: '1-1' },
          { label: '笔记本', value: '1-2' }
        ]
      },
      {
        label: '家用电器',
        value: '2',
        options: [
          { label: '空调', value: '2-1' },
          { label: '冰箱', value: '2-2' }
        ]
      }
    ]
    return {
      formData,
      sexOptions,
      typeOptions
    }
  }
}
</script>
```

**ASwitch**

在模板表单中通过 item-render 配置 ASwitch 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'AInput' }"></vxe-form-item>
      <vxe-form-item title="上架状态" field="flag" span="24" :item-render="{ name: 'ASwitch' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <a-button html-type="reset">重置</a-button>
          <a-button html-type="submit" type="primary">提交</a-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      flag: false
    }
    return {
      formData
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <a-input v-model="formData.name"></a-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="上架状态" field="flag" span="24" :item-render="{}">
        <template #default="{ data }">
          <a-switch v-model="data.remark"></a-switch>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <a-button html-type="reset">重置</a-button>
          <a-button html-type="submit" type="primary">提交</a-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      flag: false
    }
    return {
      formData
    }
  }
}
</script>
```

##### 配置式表单

**AInput**

在配置式表单中通过 itemRender 配置 AInput 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <a-button html-type="reset">重置</a-button>
        <a-button html-type="submit" type="primary">提交</a-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        nickname: ''
      },
      rules: {
        nickname: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'AInput' } },
        { field: 'nickname', title: '商品编码', span: 24, itemRender: { name: 'AInput' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <a-input v-model="data.name"></a-input>
      </template>

      <template #nickname="{ data }">
        <a-input v-model="data.nickname"></a-input>
      </template>

      <template #action>
        <a-button html-type="reset">重置</a-button>
        <a-button html-type="submit" type="primary">提交</a-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        nickname: ''
      },
      rules: {
        nickname: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'nickname', title: '商品编码', span: 24, itemRender: {}, slots: { default: 'nickname' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**ASelect**

在配置式表单中通过 itemRender 配置 ASelect 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <a-button html-type="reset">重置</a-button>
        <a-button html-type="submit" type="primary">提交</a-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'ASelect',
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const sexListItemRender = {
      name: 'ASelect',
      props: {
        mode: 'multiple'
      },
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const typeItemRender = {
      name: 'ASelect',
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'ASelect',
      props: {
        mode: 'multiple'
      },
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    const formOptions = {
      titleWidth: 130,
      data: {
        name: '无线蓝牙耳机',
        nickname: 'SKU-10001',
        sex: '',
        sexList: [],
        type: '',
        typeList: []
      },
      rules: {
        sex: [{ required: true, content: '请输入' }],
        sexList: [{ required: true, type: 'array', content: '请输入' }],
        type: [{ required: true, content: '请输入' }],
        typeList: [{ required: true, type: 'array', content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'AInput' } },
        { field: 'sex', title: '销售渠道', span: 24, itemRender: sexItemRender },
        { field: 'sexList', title: '销售渠道（多选）', span: 24, itemRender: sexListItemRender },
        { field: 'type', title: '商品品类', span: 24, itemRender: typeItemRender },
        { field: 'typeList', title: '商品品类（多选）', span: 24, itemRender: typeListItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <a-input v-model="data.name"></a-input>
      </template>

      <template #sex="{ data }">
        <a-select v-model="data.sex">
          <a-select-option v-for="(item, index) in sexOptions" :key="index" :label="item.label" :value="item.value">
            <span>{{ item.label }}</span>
          </a-select-option>
        </a-select>
      </template>

      <template #sexList="{ data }">
        <a-select v-model="data.sexList" mode="multiple">
          <a-select-option v-for="(item, index) in sexOptions" :key="index" :label="item.label" :value="item.value">
            <span>{{ item.label }}</span>
          </a-select-option>
        </a-select>
      </template>

      <template #type="{ data }">
        <a-select v-model="data.type">
          <a-select-opt-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
            <a-select-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value">
              <span>{{ child.label }}</span>
            </a-select-option>
          </a-select-opt-group>
        </a-select>
      </template>

      <template #typeList="{ data }">
        <a-select v-model="data.typeList" mode="multiple">
          <a-select-opt-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
            <a-select-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value">
              <span>{{ child.label }}</span>
            </a-select-option>
          </a-select-opt-group>
        </a-select>
      </template>

      <template #action>
        <a-button html-type="reset">重置</a-button>
        <a-button html-type="submit" type="primary">提交</a-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexOptions = [
      { label: '线下', value: '线下' },
      { label: '线上', value: '线上' }
    ]
    const typeOptions = [
      {
        label: '数码产品',
        value: '1',
        options: [
          { label: '手机', value: '1-1' },
          { label: '笔记本', value: '1-2' }
        ]
      },
      {
        label: '家用电器',
        value: '2',
        options: [
          { label: '空调', value: '2-1' },
          { label: '冰箱', value: '2-2' }
        ]
      }
    ]
    const formOptions = {
      titleWidth: 130,
      data: {
        name: '无线蓝牙耳机',
        sex: '',
        sexList: [],
        type: '',
        typeList: []
      },
      rules: {
        sex: [{ required: true, content: '请输入' }],
        sexList: [{ required: true, type: 'array', content: '请输入' }],
        type: [{ required: true, content: '请输入' }],
        typeList: [{ required: true, type: 'array', content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'sex', title: '销售渠道', span: 24, itemRender: {}, slots: { default: 'sex' } },
        { field: 'sexList', title: '销售渠道（多选）', span: 24, itemRender: {}, slots: { default: 'sexList' } },
        { field: 'type', title: '商品品类', span: 24, itemRender: {}, slots: { default: 'type' } },
        { field: 'typeList', title: '商品品类（多选）', span: 24, itemRender: {}, slots: { default: 'typeList' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      sexOptions,
      typeOptions
    }
  }
}
</script>
```

**ASwitch**

在配置式表单中通过 itemRender 配置 ASwitch 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <a-button html-type="reset">重置</a-button>
        <a-button html-type="submit" type="primary">提交</a-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        flag: false
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'AInput' } },
        { field: 'flag', title: '上架状态', span: 24, itemRender: { name: 'ASwitch' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <a-input v-model="data.name"></a-input>
      </template>

      <template #flag="{ data }">
        <a-switch v-model="data.remark"></a-switch>
      </template>

      <template #action>
        <a-button html-type="reset">重置</a-button>
        <a-button html-type="submit" type="primary">提交</a-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        flag: false
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'flag', title: '上架状态', span: 24, itemRender: {}, slots: { default: 'flag' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

### 渲染 element 组件（plugin-render-element）

**插件说明**：该插件提供了在表格中渲染第三方组件，用于兼容 element-ui 组件库

**安装（NPM）**

```shell
npm install vxe-pc-ui vxe-table @vxe-ui/plugin-render-element
# 或者
yarn add vxe-pc-ui vxe-table @vxe-ui/plugin-render-element
# 或者
pnpm add vxe-pc-ui vxe-table @vxe-ui/plugin-render-element
```

**使用（方式一）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderElement from '@vxe-ui/plugin-render-element'
import '@vxe-ui/plugin-render-element/dist/style.css'
// ...

VxeUI.use(VxeUIPluginRenderElement)

Vue.use(VxeUIBase)
Vue.use(VxeUITable)
Vue.use(VxeUIDesign)
//...
```

**CDN 安装**：官方示例页 `https://vxeui.com/resource/useCdn/plugin-render-element-v3.html`；生产环境建议自托管并锁定版本号。

**注意事项**
- 兼容性提示：适配插件用于解决使用第三方组件时无法选中的问题，比如下拉框等无法选中被自动关闭的问题
- 对应的第三方组件库 element-ui 需自行去安装，安装完成对应的组件库后就可以在表格中使用了
- 使用 NPM 安装
- 自行去安装对应的第三方组件；如果需要使用配置式，则需要全局安装
- 不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号，锁定版本的方法请查看第三方的说明。

#### Form 表单

##### 基础表单

**ElInput**

在模板表单中通过 item-render 配置 ElInput 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'ElInput' }"></vxe-form-item>
      <vxe-form-item title="商品编码" field="nickname" span="24" :item-render="{ name: 'ElInput' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: ''
    }
    return {
      formData
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <el-input v-model="formData.name"></el-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="商品编码" field="nickname" span="24" :item-render="{}">
        <template #default>
          <el-input v-model="formData.nickname"></el-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: ''
    }
    return {
      formData
    }
  }
}
</script>
```

**ElSelect**

在模板表单中通过 item-render 配置 ElSelect 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'ElInput' }"></vxe-form-item>
      <vxe-form-item title="销售渠道" field="sex" span="24" :item-render="sexItemRender"></vxe-form-item>
      <vxe-form-item title="销售渠道（多选）" field="sexList" span="24" :item-render="sexListItemRender"></vxe-form-item>
      <vxe-form-item title="商品品类" field="type" span="24" :item-render="typeItemRender"></vxe-form-item>
      <vxe-form-item title="商品品类（多选）" field="typeList" span="24" :item-render="typeListItemRender"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: 'SKU-10001',
      sex: '',
      sexList: [],
      type: '',
      typeList: []
    }
    const sexItemRender = {
      name: 'ElSelect',
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const sexListItemRender = {
      name: 'ElSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const typeItemRender = {
      name: 'ElSelect',
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'ElSelect',
      props: {
        multiple: true
      },
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    return {
      formData,
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <el-input v-model="formData.name"></el-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="销售渠道" field="sex" span="24" :item-render="{}">
        <template #default>
          <el-select v-model="formData.sex">
            <el-option v-for="(item, index) in sexOptions" :key="index" :label="item.label" :value="item.value"></el-option>
          </el-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="销售渠道（多选）" field="sexList" span="24" :item-render="{}">
        <template #default>
          <el-select v-model="formData.sexList" multiple>
            <el-option v-for="(item, index) in sexOptions" :key="index" :label="item.label" :value="item.value"></el-option>
          </el-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="商品品类" field="type" span="24" :item-render="{}">
        <template #default>
          <el-select v-model="formData.type">
            <el-option-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
              <el-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value"></el-option>
            </el-option-group>
          </el-select>
        </template>
      </vxe-form-item>
      <vxe-form-item title="商品品类（多选）" field="typeList" span="24" :item-render="{}">
        <template #default>
          <el-select v-model="formData.typeList" multiple>
            <el-option-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
              <el-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value"></el-option>
            </el-option-group>
          </el-select>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: 'SKU-10001',
      sex: '',
      sexList: [],
      type: '',
      typeList: []
    }
    const sexOptions = [
      { label: '线下', value: '线下' },
      { label: '线上', value: '线上' }
    ]
    const typeOptions = [
      {
        label: '数码产品',
        options: [
          { label: '手机', value: '1-1' },
          { label: '笔记本', value: '1-2' }
        ]
      },
      {
        label: '家用电器',
        options: [
          { label: '空调', value: '2-1' },
          { label: '冰箱', value: '2-2' }
        ]
      }
    ]
    return {
      formData,
      sexOptions,
      typeOptions
    }
  }
}
</script>
```

**ElSwitch**

在模板表单中通过 item-render 配置 ElSwitch 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'ElInput' }"></vxe-form-item>
      <vxe-form-item title="上架状态" field="flag" span="24" :item-render="{ name: 'ElSwitch' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      flag: false
    }
    return {
      formData
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <el-input v-model="formData.name"></el-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="上架状态" field="flag" span="24" :item-render="{}">
        <template #default="{ data }">
          <el-switch v-model="data.remark"></el-switch>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      flag: false
    }
    return {
      formData
    }
  }
}
</script>
```

**ElRate**

在模板表单中通过 item-render 配置 ElRate 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'ElInput' }"></vxe-form-item>
      <vxe-form-item title="评分" field="num" span="24" :item-render="{ name: 'ElRate' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      num: 4
    }
    return {
      formData
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <el-input v-model="formData.name"></el-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="评分" field="num" span="24" :item-render="{}">
        <template #default="{ data }">
          <el-rate v-model="data.num"></el-rate>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <el-button native-type="reset">重置</el-button>
          <el-button native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      num: 4
    }
    return {
      formData
    }
  }
}
</script>
```

**只读模式**

通过 参数设置表单只读，所有被支持的控件会默认继承该属性，如果是自定义的组件，通过插槽接收参数来设置 在只读模式中，校验功能是无效的

```vue
<template>
  <div>
    <el-button type="primary" @click="toggleReadonly">切换只读</el-button>

    <vxe-form title-colon title-width="120" title-align="right" :readonly="isReadonly" :data="formData" :rules="formRules">
      <vxe-form-group span="24">
        <vxe-form-item title="商品名称" field="name" span="12" :item-render="{}">
          <template #default="{ readonly }">
            <span v-if="readonly">查看模式：{{ formData.name }}</span>
            <el-input v-else v-model="formData.name"></el-input>
          </template>
        </vxe-form-item>
        <vxe-form-item title="库存数量" field="num" span="8" :item-render="{}">
          <template #default="{ readonly }">
            <span v-if="readonly">查看模式：{{ formData.num }}</span>
            <el-input v-else v-model="formData.num"></el-input>
          </template>
        </vxe-form-item>
      </vxe-form-group>
      <vxe-form-item title="发货地址" field="address" span="24" :item-render="{}">
        <template #default="{ readonly }">
          <span v-if="readonly">查看模式：{{ formData.address }}</span>
          <el-input v-else v-model="formData.address" type="textarea"></el-input>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default="{ readonly }">
          <el-button v-if="!readonly" native-type="reset">重置</el-button>
          <el-button v-if="!readonly" native-type="submit" type="primary">提交</el-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      nickname: 'SKU-10001',
      num: 4236985.3,
      integer: 100000,
      float: 31200.33,
      amount: 100000,
      address: '广东广州深圳市'
    }
    const formRules = {
      num: [{ required: true, message: '必填' }]
    }
    const isReadonly = false
    return {
      formData,
      formRules,
      isReadonly
    }
  },
  methods: {
    toggleReadonly() {
      this.isReadonly = !this.isReadonly
    }
  }
}
</script>
```

##### 配置式表单

**ElAutocomplete**

在配置式表单中通过 itemRender 配置 ElAutocomplete 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const restaurants = [
      { value: '家居', name: '家居' },
      { value: '数码', name: '数码' },
      { value: '服饰', name: '服饰' },
      { value: '食品', name: '食品' }
    ]
    const roleEditRender = {
      name: 'ElAutocomplete',
      props: {
        fetchSuggestions(queryString, cb) {
          const results = queryString ? restaurants.filter((item) => item.name.toLowerCase().indexOf(queryString.toLowerCase()) === 0) : restaurants
          // 模拟后端接口
          setTimeout(() => {
            cb(results)
          }, 500 * Math.random())
        }
      }
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        role: ''
      },
      rules: {
        role: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'role', title: '商品分类', span: 24, itemRender: roleEditRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      restaurants,
      roleEditRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #role="{ data }">
        <el-autocomplete v-model="data.role" :fetch-suggestions="fetchSuggestions"></el-autocomplete>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const restaurants = [
      { value: '家居', name: '家居' },
      { value: '数码', name: '数码' },
      { value: '服饰', name: '服饰' },
      { value: '食品', name: '食品' }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        role: ''
      },
      rules: {
        role: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'role', title: '商品分类', span: 24, itemRender: {}, slots: { default: 'role' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      restaurants
    }
  },
  methods: {
    fetchSuggestions(queryString, cb) {
      const results = queryString ? this.restaurants.filter((item) => item.name.toLowerCase().indexOf(queryString.toLowerCase()) === 0) : this.restaurants
      // 模拟后端接口
      setTimeout(() => {
        cb(results)
      }, 500 * Math.random())
    }
  }
}
</script>
```

**ElInput**

在配置式表单中通过 itemRender 配置 ElInput 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        nickname: ''
      },
      rules: {
        nickname: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'nickname', title: '商品编码', span: 24, itemRender: { name: 'ElInput' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #nickname="{ data }">
        <el-input v-model="data.nickname"></el-input>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        nickname: ''
      },
      rules: {
        nickname: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'nickname', title: '商品编码', span: 24, itemRender: {}, slots: { default: 'nickname' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**ElInputNumber**

在配置式表单中通过 itemRender 配置 ElInputNumber 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        num: null
      },
      rules: {
        num: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'num', title: '库存数量', span: 24, itemRender: { name: 'ElInputNumber' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #num="{ data }">
        <el-input-number v-model="data.num"></el-input-number>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        num: null
      },
      rules: {
        num: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'num', title: '库存数量', span: 24, itemRender: {}, slots: { default: 'num' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**ElSelect**

在配置式表单中通过 itemRender 配置 ElSelect 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexItemRender = {
      name: 'ElSelect',
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const sexListItemRender = {
      name: 'ElSelect',
      props: {
        multiple: true
      },
      options: [
        { label: '线下', value: '线下' },
        { label: '线上', value: '线上' }
      ]
    }
    const typeItemRender = {
      name: 'ElSelect',
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    const typeListItemRender = {
      name: 'ElSelect',
      props: {
        multiple: true
      },
      optionGroups: [
        {
          label: '数码产品',
          value: '1',
          options: [
            { label: '手机', value: '1-1' },
            { label: '笔记本', value: '1-2' }
          ]
        },
        {
          label: '家用电器',
          value: '2',
          options: [
            { label: '空调', value: '2-1' },
            { label: '冰箱', value: '2-2' }
          ]
        }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        nickname: 'SKU-10001',
        sex: '',
        sexList: [],
        type: '',
        typeList: []
      },
      rules: {
        sex: [{ required: true, content: '请输入' }],
        sexList: [{ required: true, type: 'array', content: '请输入' }],
        type: [{ required: true, content: '请输入' }],
        typeList: [{ required: true, type: 'array', content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'sex', title: '销售渠道', span: 24, itemRender: sexItemRender },
        { field: 'sexList', title: '销售渠道（多选）', span: 24, itemRender: sexListItemRender },
        { field: 'type', title: '商品品类', span: 24, itemRender: typeItemRender },
        { field: 'typeList', title: '商品品类（多选）', span: 24, itemRender: typeListItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      sexItemRender,
      sexListItemRender,
      typeItemRender,
      typeListItemRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #sex="{ data }">
        <el-select v-model="data.sex">
          <el-option v-for="(item, index) in sexOptions" :key="index" :label="item.label" :value="item.value"></el-option>
        </el-select>
      </template>

      <template #sexList="{ data }">
        <el-select v-model="data.sexList" multiple>
          <el-option v-for="(item, index) in sexOptions" :key="index" :label="item.label" :value="item.value"></el-option>
        </el-select>
      </template>

      <template #type="{ data }">
        <el-select v-model="data.type">
          <el-option-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
            <el-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value"></el-option>
          </el-option-group>
        </el-select>
      </template>

      <template #typeList="{ data }">
        <el-select v-model="data.typeList" multiple>
          <el-option-group v-for="(item, i) in typeOptions" :key="i" :label="item.label">
            <el-option v-for="(child, j) in item.options" :key="j" :label="child.label" :value="child.value"></el-option>
          </el-option-group>
        </el-select>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const sexOptions = [
      { label: '线下', value: '线下' },
      { label: '线上', value: '线上' }
    ]
    const typeOptions = [
      {
        label: '数码产品',
        value: '1',
        options: [
          { label: '手机', value: '1-1' },
          { label: '笔记本', value: '1-2' }
        ]
      },
      {
        label: '家用电器',
        value: '2',
        options: [
          { label: '空调', value: '2-1' },
          { label: '冰箱', value: '2-2' }
        ]
      }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        sex: '',
        sexList: [],
        type: '',
        typeList: []
      },
      rules: {
        sex: [{ required: true, content: '请输入' }],
        sexList: [{ required: true, type: 'array', content: '请输入' }],
        type: [{ required: true, content: '请输入' }],
        typeList: [{ required: true, type: 'array', content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'sex', title: '销售渠道', span: 24, itemRender: {}, slots: { default: 'sex' } },
        { field: 'sexList', title: '销售渠道（多选）', span: 24, itemRender: {}, slots: { default: 'sexList' } },
        { field: 'type', title: '商品品类', span: 24, itemRender: {}, slots: { default: 'type' } },
        { field: 'typeList', title: '商品品类（多选）', span: 24, itemRender: {}, slots: { default: 'typeList' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      sexOptions,
      typeOptions
    }
  }
}
</script>
```

**ElDatePicker**

在配置式表单中通过 itemRender 配置 ElDatePicker 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        date1: '',
        date2: ''
      },
      rules: {
        date1: [{ required: true, content: '请输入' }],
        date2: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'date1', title: '上架日期', span: 24, itemRender: { name: 'ElDatePicker', props: { type: 'date', valueFormat: 'YYYY-MM-DD' } } },
        { field: 'date2', title: '创建时间', span: 24, itemRender: { name: 'ElDatePicker', props: { type: 'datetime', valueFormat: 'YYYY-MM-DD HH:mm:ss' } } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #date1="{ data }">
        <el-date-picker v-model="data.date1" type="date" value-format="YYYY-MM-DD"></el-date-picker>
      </template>

      <template #date2="{ data }">
        <el-date-picker v-model="data.date2" type="datetime" value-format="YYYY-MM-DD HH:mm:ss"></el-date-picker>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        date1: '',
        date2: ''
      },
      rules: {
        date1: [{ required: true, content: '请输入' }],
        date2: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'date1', title: '上架日期', span: 24, itemRender: {}, slots: { default: 'date1' } },
        { field: 'date2', title: '创建时间', span: 24, itemRender: {}, slots: { default: 'date2' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**ElTimePicker**

在配置式表单中通过 itemRender 配置 ElTimeSelect 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        time: ''
      },
      rules: {
        time: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'time', title: '上架时间', span: 24, itemRender: { name: 'ElTimeSelect' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #time="{ data }">
        <el-time-select v-model="data.time"></el-time-select>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        time: ''
      },
      rules: {
        time: [{ required: true, content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'time', title: '上架时间', span: 24, itemRender: {}, slots: { default: 'time' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**ElCascader**

在配置式表单中通过 itemRender 配置 ElCascader 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionList = [
      {
        label: '北京',
        value: 1,
        children: [
          { value: 3, label: '东城区' },
          { value: 4, label: '西城区' }
        ]
      },
      {
        label: '上海',
        value: 21,
        children: [
          { value: 23, label: '黄浦区' },
          { value: 24, label: '卢湾区' }
        ]
      },
      {
        label: '广东',
        value: 42,
        children: [
          { value: 43, label: '广州市' },
          { value: 67, label: '深圳市' }
        ]
      }
    ]
    const regionItemRender = {
      name: 'ElCascader',
      props: {
        options: regionList
      }
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        region: []
      },
      rules: {
        region: [{ required: true, type: 'array', content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'region', title: '发货地区', span: 24, itemRender: regionItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      regionList,
      regionItemRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #region="{ data }">
        <el-cascader v-model="data.region" :options="regionList"></el-cascader>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const regionList = [
      {
        label: '北京',
        value: 1,
        children: [
          { value: 3, label: '东城区' },
          { value: 4, label: '西城区' }
        ]
      },
      {
        label: '上海',
        value: 21,
        children: [
          { value: 23, label: '黄浦区' },
          { value: 24, label: '卢湾区' }
        ]
      },
      {
        label: '广东',
        value: 42,
        children: [
          { value: 43, label: '广州市' },
          { value: 67, label: '深圳市' }
        ]
      }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        region: []
      },
      rules: {
        region: [{ required: true, type: 'array', content: '请输入' }]
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'region', title: '发货地区', span: 24, itemRender: {}, slots: { default: 'region' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      regionList
    }
  }
}
</script>
```

**ElSwitch**

在配置式表单中通过 itemRender 配置 ElSwitch 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        flag: false
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'flag', title: '上架状态', span: 24, itemRender: { name: 'ElSwitch' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #flag="{ data }">
        <el-switch v-model="data.remark"></el-switch>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        flag: false
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'flag', title: '上架状态', span: 24, itemRender: {}, slots: { default: 'flag' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**ElRadioGroup**

在配置式表单中通过 itemRender 配置 ElRadioGroup 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbies1ItemRender = {
      name: 'ElRadioGroup',
      options: [
        { label: '空调', value: '1' },
        { label: '平板', value: '2' },
        { label: '耳机', value: '3' },
        { label: '笔记本', value: '4' },
        { label: '手机', value: '5' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        hobbies1: ''
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'hobbies1', title: '商品品类', span: 24, itemRender: hobbies1ItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      hobbies1ItemRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #hobbies1="{ data }">
        <el-radio-group v-model="data.hobbies1">
          <el-radio v-for="item in hobbies1Options" :key="item.value" :value="item.value">{{ item.label }}</el-radio>
        </el-radio-group>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
const hobbies1Options = [
  { label: '空调', value: '1' },
  { label: '平板', value: '2' },
  { label: '耳机', value: '3' },
  { label: '笔记本', value: '4' },
  { label: '手机', value: '5' }
]
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        hobbies1: ''
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'hobbies1', title: '商品品类', span: 24, itemRender: {}, slots: { default: 'hobbies1' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      hobbies1Options
    }
  }
}
</script>
```

**ElCheckboxGroup**

在配置式表单中通过 itemRender 配置 ElCheckboxGroup 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbies1ItemRender = {
      name: 'ElCheckboxGroup',
      options: [
        { label: '空调', value: '1' },
        { label: '平板', value: '2' },
        { label: '耳机', value: '3' },
        { label: '笔记本', value: '4' },
        { label: '手机', value: '5' }
      ]
    }
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        hobbiesList: []
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'hobbiesList', title: '商品品类（多选）', span: 24, itemRender: hobbies1ItemRender },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      hobbies1ItemRender
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #hobbiesList="{ data }">
        <el-checkbox-group v-model="data.hobbiesList">
          <el-checkbox v-for="item in hobbies1Options" :key="item.value" :value="item.value" :label="item.label"></el-checkbox>
        </el-checkbox-group>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const hobbies1Options = [
      { label: '空调', value: '1' },
      { label: '平板', value: '2' },
      { label: '耳机', value: '3' },
      { label: '笔记本', value: '4' },
      { label: '手机', value: '5' }
    ]
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        hobbiesList: []
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'hobbiesList', title: '商品品类（多选）', span: 24, itemRender: {}, slots: { default: 'hobbiesList' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions,
      hobbies1Options
    }
  }
}
</script>
```

**ElRate**

在配置式表单中通过 itemRender 配置 ElRate 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        num: 4
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'ElInput' } },
        { field: 'num', title: '评分', span: 24, itemRender: { name: 'ElRate' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <el-input v-model="data.name"></el-input>
      </template>

      <template #num="{ data }">
        <el-rate v-model="data.num"></el-rate>
      </template>

      <template #action>
        <el-button native-type="reset">重置</el-button>
        <el-button native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        num: 4
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'num', title: '评分', span: 24, itemRender: {}, slots: { default: 'num' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

**只读模式**

通过 参数设置表单只读，所有被支持的控件会默认继承该属性，如果是自定义的组件，通过插槽接收参数来设置 在只读模式中，校验功能是无效的

```vue
<template>
  <div>
    <el-button type="primary" @click="toggleReadonly">切换只读</el-button>
    <el-button @click="toggleBorder">显示边框</el-button>
    <el-button @click="toggleBackground">显示背景</el-button>

    <vxe-form ref="formRef" v-bind="formOptions">
      <template #nameDefault="{ data, item, readonly }">
        <span v-if="readonly">查看模式：{{ data[item.field] }}</span>
        <el-input v-else v-model="data[item.field]"></el-input>
      </template>

      <template #numDefault="{ data, item, readonly }">
        <span v-if="readonly">查看模式：{{ data[item.field] }}</span>
        <el-input-number v-else v-model="data[item.field]"></el-input-number>
      </template>

      <template #addressDefault="{ data, item, readonly }">
        <span v-if="readonly">查看模式：{{ data[item.field] }}</span>
        <el-input v-else v-model="data[item.field]" type="textarea"></el-input>
      </template>

      <template #action="{ readonly }">
        <el-button v-if="!readonly" native-type="reset">重置</el-button>
        <el-button v-if="!readonly" native-type="submit" type="primary">提交</el-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      border: false,
      readonly: false,
      titleWidth: 140,
      titleColon: true,
      titleBackground: false,
      titleAlign: 'right',
      data: {
        name: '无线蓝牙耳机',
        nickname: 'SKU-10001',
        num: 4236985.3,
        integer: 100000,
        float: 31200.33,
        amount: 100000,
        address: '广东广州深圳市'
      },
      items: [
        {
          span: 24,
          children: [
            { field: 'name', title: '商品名称', span: 12, itemRender: {}, slots: { default: 'nameDefault' } },
            { field: 'num', title: '库存数量', span: 12, itemRender: {}, slots: { default: 'numDefault' } }
          ]
        },
        { field: 'address', title: '发货地址', span: 24, itemRender: {}, slots: { default: 'addressDefault' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ],
      rules: {
        num: [{ required: true, message: '必填' }]
      }
    }
    return {
      formOptions
    }
  },
  methods: {
    toggleReadonly() {
      this.formOptions.readonly = !this.formOptions.readonly
    },
    toggleBorder() {
      this.formOptions.border = !this.formOptions.border
    },
    toggleBackground() {
      this.formOptions.titleBackground = !this.formOptions.titleBackground
    }
  }
}
</script>
```

### 渲染 wangEditor 富文本（plugin-render-wangeditor）

**插件说明**：该插件提供了在 Vxe 组件中适配渲染第三方组件，用于兼容 wangEditor 富文本编辑器

**安装（NPM）**

```shell
npm install vxe-pc-ui vxe-table @vxe-ui/plugin-render-wangeditor @wangeditor/editor
# 或者
yarn add vxe-pc-ui vxe-table @vxe-ui/plugin-render-wangeditor @wangeditor/editor
# 或者
pnpm add vxe-pc-ui vxe-table @vxe-ui/plugin-render-wangeditor @wangeditor/editor
```

**使用（方式一（推荐））**

文件 `index.html`：

```html
%3Clink%20rel%3D%22stylesheet%22%20href%3D%22https%3A%2F%2Fcdn.jsdelivr.net%2Fnpm%2F%40wangeditor%2Feditor%405.1.23%2Fdist%2Fcss%2Fstyle.css%22%3E
<!--引入 js-->
%3Cscript%20type%3D%22text%2Fjavascript%22%20src%3D%22https%3A%2F%2Fcdn.jsdelivr.net%2Fnpm%2F%40wangeditor%2Feditor%405.1.23%2Fdist%2Findex.js%22%3E%3C%2Fscript%3E
">
```

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderWangEditor, { WangEditor } from '@vxe-ui/plugin-render-wangeditor'
import '@vxe-ui/plugin-render-wangeditor/dist/style.css'
// ...

// 确保 window.wangEditor 变量存在即表示安装完成
VxeUI.use(VxeUIPluginRenderWangEditor, {
  // 自定义上传图片方法
  uploadImageMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  },
  // 自定义上传视频方法
  uploadVideoMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  }
})

// （可选组件）安装后可以独立使用
Vue.use(WangEditor)
// Vue.component('CustomWangEditor', WangEditor)

Vue.use(VxeUIBase)
Vue.use(VxeUITable)
//...
```

**使用（方式二）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginRenderWangEditor, { WangEditor } from '@vxe-ui/plugin-render-wangeditor'
import '@vxe-ui/plugin-render-wangeditor/dist/style.css'
import * as wangEditor from '@wangeditor/editor'
// ...

VxeUI.use(VxeUIPluginRenderWangEditor, {
  wangEditor,
  // 自定义上传图片方法
  uploadImageMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  },
  // 自定义上传视频方法
  uploadVideoMethod ({ file }) {
    const formData = new FormData()
    formData.append('file', file)
    return axios.post('/publicapi/api/pub/upload/single', formData).then((res) => {
      // { url: '' }
      return {
        ...res.data
      }
    })
  }
})

// （可选组件）安装后可以独立使用
Vue.use(WangEditor)
// Vue.component('CustomWangEditor', WangEditor)

Vue.use(VxeUIBase)
Vue.use(VxeUITable)
//...
```

**CDN 安装**：官方示例页 `https://vxeui.com/resource/useCdn/plugin-render-wangeditor-v3.html`；生产环境建议自托管并锁定版本号。

**注意事项**
- 在 html 引入插件库，使用第三方 CDN 方式记得锁定版本号，避免受到非兼容性更新的影响
- 不建议将第三方的 CDN 地址用于正式环境，因为该连接随时都可能会失效，建议将对应的包下载到本地后在引入
- 使用 NPM 安装
- 不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号，锁定版本的方法请查看第三方的说明。

#### Form 表单

**WangEditor 基础表单**

在模板表单中通过 item-render 配置 WangEditor 组件

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{ name: 'VxeInput' }"></vxe-form-item>
      <vxe-form-item title="富文本" field="remark" span="24" :item-render="{ name: 'WangEditor' }"></vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      remark: ''
    }
    return {
      formData
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form title-width="120" :data="formData">
      <vxe-form-item title="商品名称" field="name" span="24" :item-render="{}">
        <template #default>
          <vxe-input v-model="formData.name"></vxe-input>
        </template>
      </vxe-form-item>
      <vxe-form-item title="富文本" field="remark" span="24" :item-render="{}">
        <template #default="{ data }">
          <wang-editor v-model="data.remark"></wang-editor>
        </template>
      </vxe-form-item>
      <vxe-form-item align="center" span="24">
        <template #default>
          <vxe-button type="reset">重置</vxe-button>
          <vxe-button type="submit" status="primary">提交</vxe-button>
        </template>
      </vxe-form-item>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formData = {
      name: '无线蓝牙耳机',
      remark: ''
    }
    return {
      formData
    }
  }
}
</script>
```

**WangEditor 配置式表单**

在配置式表单中通过 itemRender 配置 WangEditor 组件

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        remark: ''
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'remark', title: '富文本', span: 24, itemRender: { name: 'WangEditor' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #name="{ data }">
        <vxe-input v-model="data.name"></vxe-input>
      </template>

      <template #remark="{ data }">
        <wang-editor v-model="data.remark"></wang-editor>
      </template>

      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        name: '无线蓝牙耳机',
        remark: ''
      },
      items: [
        { field: 'name', title: '商品名称', span: 24, itemRender: {}, slots: { default: 'name' } },
        { field: 'remark', title: '富文本', span: 24, itemRender: {}, slots: { default: 'remark' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

### 数据校验（plugin-validator）

**插件说明**：该插件在表格或表单中提供了常用的校验

**安装（NPM）**

```shell
npm install vxe-pc-ui vxe-table @vxe-ui/plugin-validator
# 或者
yarn add vxe-pc-ui vxe-table @vxe-ui/plugin-validator
# 或者
pnpm add vxe-pc-ui vxe-table @vxe-ui/plugin-validator
```

**使用（使用 NPM 安装，方式一）**

文件 `src/main`：

```javascript
// ...
import VxeUIBase, { VxeUI } from 'vxe-pc-ui'
import 'vxe-pc-ui/lib/style.css'
import VxeUITable from 'vxe-table'
// import VxeUITable, { VxeUI } from 'vxe-table'
import 'vxe-table/lib/style.css'
import VxeUIPluginValidator from '@vxe-ui/plugin-validator'
// ...

VxeUI.use(VxeUIPluginValidator)

Vue.use(VxeUIBase)
Vue.use(VxeUITable)
//...
```

**CDN 安装**：官方示例页 `https://vxeui.com/resource/useCdn/plugin-validator-v3.html`；生产环境建议自托管并锁定版本号。

**注意事项**
- 不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号，锁定版本的方法请查看第三方的说明。

#### Form 表单

**常用校验**

在表单中通过 rules 配置常用校验规则

```vue
<template>
  <div>
    <vxe-form v-bind="formOptions">
      <template #action>
        <vxe-button type="reset">重置</vxe-button>
        <vxe-button type="submit" status="primary">提交</vxe-button>
      </template>
    </vxe-form>
  </div>
</template>

<script>
export default {
  data() {
    const formOptions = {
      titleWidth: 120,
      data: {
        mobile: '',
        email: '',
        idCard: '',
        ipAddress: '',
        url: '',
        plateNumber: ''
      },
      rules: {
        mobile: [{ required: true, validator: 'MOBILE_NUMBER' }],
        email: [{ required: true, validator: 'EMAIL_ADDRESS' }],
        idCard: [{ required: true, validator: 'IDENTITY_CARD' }],
        ipAddress: [{ required: true, validator: 'IP_ADDRESS' }],
        url: [{ required: true, validator: 'URL' }],
        plateNumber: [{ required: true, validator: 'PLATE_NUMBER' }]
      },
      items: [
        { field: 'mobile', title: '手机号', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'email', title: '邮箱', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'idCard', title: '身份证号码', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'ipAddress', title: 'IP 地址', span: 12, itemRender: { name: 'VxeInput' } },
        { field: 'url', title: 'URL', span: 24, itemRender: { name: 'VxeInput' } },
        { field: 'plateNumber', title: '车牌号码', span: 12, itemRender: { name: 'VxeInput' } },
        { align: 'center', span: 24, slots: { default: 'action' } }
      ]
    }
    return {
      formOptions
    }
  }
}
</script>
```

## API

### vxe-form Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| data | any |  |  |  | 表单数据 |  |
| loading | boolean | false |  |  | 是否加载中 |  |
| span | string \| number |  |  |  | 所有项的栅格占据的列数（共 24 分栏） |  |
| align | string |  |  |  | 所有项的内容对齐方式 |  |
| vertical-align | string |  | center | 3.1.0 | 所有项垂直的对齐方式 |  |
| border | boolean | false |  | 3.1.0 | 显示边框 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| title-background | boolean | false |  | 3.1.0 | 所有项显示标题背景 |  |
| title-align | string |  |  |  | 所有项的标题对齐方式 |  |
| title-width | string \| number |  | auto,px,% |  | 所有项的标题宽度 |  |
| title-colon | boolean | 默认 false，继承 setConfig.form.titleColon |  |  | 是否显示标题冒号 |  |
| title-asterisk | boolean | 默认 true，继承 setConfig.form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |  |
| title-overflow | string \| boolean |  | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 所有设置标题内容过长时显示为省略号 |  |
| padding | boolean | 默认 true，继承 setConfig.form.padding |  |  | 显示边距 |  |
| vertical | boolean | false |  |  | 所有项使用垂直布局 |  |
| class-name | string, ({ data }) => string |  |  |  | 给表单附加 className |  |
| readonly | boolean | false |  |  | 设置表单为只读状态，所有被支持的控件会默认继承该属性，在只读模式中，校验功能是无效的 |  |
| disabled | boolean | false |  |  | 设置表单为禁用状态，所有被支持的控件会默认继承该属性，在禁用模式中，校验功能是有效的 |  |
| collapse-status | boolean | true |  |  | v-model 绑定值，折叠状态 |  |
| custom-layout | boolean | 默认 false，继承 setConfig.form.customLayout |  |  | 是否使用自定义布局 |  |
| items | any[] |  |  |  | 项列表 |  |
| items[].field | string |  |  |  |  |  |
| items[].title | string |  |  |  |  |  |
| items[].permissionCode | string |  |  | 3.21.20 |  |  |
| items[].span | string \| number |  |  |  |  |  |
| items[].align | string |  |  |  |  |  |
| items[].verticalAlign | string |  | center | 3.1.0 |  |  |
| items[].titleBackground | boolean | false |  | 3.1.0 |  |  |
| items[].titleAlign | string |  |  |  |  |  |
| items[].titleWidth | string \| number |  | auto,px,% |  |  |  |
| items[].titleColon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |  |
| items[].titleAsterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |  |
| items[].titleOverflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  |  |  |
| items[].showTitle | boolean | true |  |  | 是否显示标题 |  |
| items[].padding | boolean | 继承 form.padding |  |  |  |  |
| items[].vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |  |
| items[].className | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |  |
| items[].contentClassName | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |  |
| items[].contentStyle | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |  |
| items[].visible | boolean | true |  |  |  |  |
| items[].visibleMethod | ({ data }) => boolean |  |  |  |  |  |
| items[].folding | boolean | false |  |  |  |  |
| items[].collapseNode | boolean | false |  |  |  |  |
| items[].titlePrefix | any |  |  |  |  |  |
| items[].titlePrefix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| items[].titlePrefix.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| items[].titlePrefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| items[].titlePrefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| items[].titlePrefix.icon | string |  |  |  | 自定义图标 |  |
| items[].titlePrefix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |  |
| items[].titleSuffix | any |  |  |  |  |  |
| items[].titleSuffix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| items[].titleSuffix.message | string |  |  |  | 请使用 content | ❌ 已废弃 |
| items[].titleSuffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| items[].titleSuffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| items[].titleSuffix.icon | string |  |  |  | 自定义图标 |  |
| items[].titleSuffix.iconStatus | string |  | info, success, warning, error |  | 自定义图标状态 |  |
| items[].resetValue | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 |  |  |
| items[].formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 |  |  |
| items[].itemRender | any |  |  |  |  |  |
| items[].itemRender.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |  |
| items[].itemRender.enabled | boolean | true |  |  | 是否启用 |  |
| items[].itemRender.props | any |  |  |  | 渲染的参数（请查看自定义的 Props） |  |
| items[].itemRender.options | any[] |  |  |  | 只对 name=select 有效，下拉选项列表 |  |
| items[].itemRender.optionProps | any | { value, label } |  |  | 只对 name=select 有效，下拉选项属性参数配置 |  |
| items[].itemRender.optionGroups | any[] |  |  |  | 只对 name=select 有效，下拉分组选项列表 |  |
| items[].itemRender.optionGroupProps | any | { options, label } |  |  | 只对 name=select 有效，下拉分组选项属性参数配置 |  |
| items[].itemRender.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看自定义的 Events） |  |
| items[].itemRender.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| items[].itemRender.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值 |  |
| items[].itemRender.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时触发提交 |  |
| items[].rules | array |  |  | 3.14.22 |  |  |
| items[].rules[].field | string |  |  |  |  |  |
| items[].rules[].required | boolean | false |  |  | 是否必填 |  |
| items[].rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| items[].rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| items[].rules[].type | string | string | number \| string |  | 数据校验的类型 |  |
| items[].rules[].pattern | RegExp \| string |  |  |  | 正则校验 |  |
| items[].rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| items[].rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| items[].rules[].trigger | string |  | change |  | 触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| items[].rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| items[].params | any |  |  | 3.6.45 |  |  |
| items[].children | any[] |  |  |  | 项集合 |  |
| items[].slots |  |  |  |  | 插槽 |  |
| items[].slots.default | string, ((params) => JSX) | { data, field } |  |  | 自定义表单项 |  |
| items[].slots.title | string, ((params) => JSX) | { data, field } |  |  | 自定义标题 |  |
| items[].slots.prefix | string, ((params) => JSX) | { data, field } |  | 3.7.19 | 自定义标题前缀模板 |  |
| items[].slots.suffix | string, ((params) => JSX) | { data, field } |  | 3.7.19 | 自定义标题后缀模板 |  |
| items[].slots.extra | string, ((params) => JSX) | { data, field } |  |  | 已废弃，被 suffix 替换 | ❌ 已废弃 |
| rules | { [field: string]: VxeFormDefines.FormRule[] } |  |  |  | 校验规则配置项 |  |
| rules.field | string |  |  | 3.12.15 | 指定字段，但需要进行多字段复杂校验时可能会用到 |  |
| rules.required | boolean | false |  |  | 是否必填 |  |
| rules.min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| rules.max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| rules.type | string | string | number \| string |  | 数据校验的类型 |  |
| rules.pattern | RegExp \| string |  |  |  | 正则校验 |  |
| rules.validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| rules.message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| rules.trigger | string |  | change |  | 不建议使用，触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| rules.maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| prevent-submit | boolean | false |  |  | 是否禁用默认的回车提交方式，禁用后配合 validate() 方法可以更加自由的控制提交逻辑 |  |
| valid-config | any |  |  |  | 检验配置项 |  |
| valid-config.autoPos | bolean | true |  |  | 是否自动定位到校验不通过的项 |  |
| valid-config.theme | string | bright | simple（简化样式），bright（高亮样式） | 3.3.5 | 主题色，支持普通样式和高亮样式 |  |
| valid-config.showMessage | boolean | true |  |  | 已废弃，被 showErrorMessage 替换 | ❌ 已废弃 |
| valid-config.showErrorMessage | boolean | true |  | 3.9.28 | 当校验不通过时在对应项显示错误提示 |  |
| valid-config.showErrorBackground | bolean | false |  | 3.11.28 | 当校验不通过时在对应项显示错误项背景色 |  |
| valid-config.showErrorIcon | boolean | false |  | 3.9.28 | 当校验不通过时在对应项显示错误图标 |  |
| valid-config.errorIcon | string |  |  | 3.9.28 | 自定义错误图标 |  |
| collapse-config | any |  |  | 3.1.33 | 可折叠配置项 |  |
| collapse-config.foldIcon | string |  |  |  | 展开图标 |  |
| collapse-config.unfoldIcon | string |  |  |  | 收起图标 |  |
| collapse-config.foldButtonText | string |  |  |  | 展开文字 |  |
| collapse-config.unfoldButtonText | string |  |  |  | 收起文字 |  |
| params | any |  |  | 3.6.45 | 额外的参数（可以用来存放一些私有参数） |  |

### vxe-form Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| submit |  | { data, $event } |  |  | 只对 prevent-submit=false 有效，表单提交时会触发该事件 |
| submit-invalid |  | { data, errMap, $event } |  |  | 只对 prevent-submit=false 有效，表单提交时如果校验不通过会触发该事件 |
| reset |  | { data, $event } |  |  | 表单重置时会触发该事件 |
| toggle-collapse |  | { status, data, $event } |  |  | 已废弃，请使用 collapse |
| collapse |  | { status, data, $event } |  |  | 当折叠按钮被手动点击时会触发该事件 |

### vxe-form Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| reset() | Promise<any> |  |  |  | 重置表单 |
| loadItems(items) | Promise<any> | items: VxeFormPropTypes.Items |  | 3.14.27 | 加载表单项 |
| showItem(fieldOrItems) | any[] | fieldOrItems?: string \| string[] \| ItemInfo \| ItemInfo[] |  | 3.14.27 | 显示指定项 |
| hideItem(fieldOrItems) | any[] | fieldOrItems?: string \| string[] \| ItemInfo \| ItemInfo[] |  | 3.14.27 | 隐藏指定项 |
| validate() | Promise<ErrMap> |  |  |  | 对表单进行校验 |
| validateField(fieldOrItems) | Promise<ErrMap> | fieldOrItems?: string \| string[] \| ItemInfo \| ItemInfo[] |  |  | 对表单指定项进行校验，支持同时校验多个字段（传字段数组） |
| clearValidate(fieldOrItem) | Promise | fieldOrItem?: string \| ItemInfo |  |  | 手动清除校验状态，如果指定 field 则清除指定的项，否则清除整个表单 |
| updateStatus(slotParams) | Promise | slotParams: { field } |  |  | 更新项状态（当使用自定义渲染时可能会用到） |
| toggleCollapse() | Promise |  |  |  | 只对 collapse-node 有效，手动切换折叠状态 |
| getItems() | any[] |  |  |  | 不建议使用，被 getFlatItems 替换 |
| getFlatItems() | any[] |  |  | 3.18.10 | 获取扁平化的项列表 |
| getNestedItems() | any[] |  |  | 3.18.10 | 获取配置项，与 items 一致 |
| getItemByField() | any[] |  |  | 3.14.0 | 根据列的字段名获取表单项 |
| closeTooltip() | any[] |  |  | 3.14.0 | 手动关闭 tooltip 提示 |

### vxe-form-item Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| field | string |  |  |  | 字段名 |  |
| title | string |  |  |  | 标题（支持开启国际化） |  |
| permission-code | string |  |  | 3.21.20 | 权限码 |  |
| span | string \| number |  |  |  | 栅格占据的列数（共 24 分栏） |  |
| align | string |  |  |  | 内容对齐方式 |  |
| vertical-align | string |  | center | 3.1.0 | 项垂直的对齐方式 |  |
| title-background | boolean | false |  | 3.1.0 | 显示标题背景 |  |
| title-align | string |  |  |  | 标题对齐方式 |  |
| title-width | string \| number |  | auto,px,% |  | 标题宽度 |  |
| title-colon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |  |
| title-asterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |  |
| title-overflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 标题内容过长时显示为省略号 |  |
| show-title | boolean | true |  |  | 是否显示标题 |  |
| padding | boolean | 继承 form.padding |  |  | 显示边距 |  |
| vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |  |
| class-name | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |  |
| content-class-name | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |  |
| content-style | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |  |
| visible | boolean | true |  |  | 默认是否显示 |  |
| visible-method | ({ data }) => boolean |  |  |  | 该方法的返回值用来决定该项是否显示 |  |
| folding | boolean | false |  |  | 默认收起 |  |
| collapse-node | boolean | false |  |  | 折叠节点 |  |
| title-prefix | any |  |  |  | 前缀配置项 |  |
| title-prefix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| title-prefix.message | string |  |  |  | 已废弃，请使用 content | ❌ 已废弃 |
| title-prefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| title-prefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| title-prefix.icon | string |  |  |  | 自定义图标 |  |
| title-prefix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |  |
| title-suffix | any |  |  |  | 后缀配置项 |  |
| title-suffix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| title-suffix.message | string |  |  |  | 已废弃，请使用 content | ❌ 已废弃 |
| title-suffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| title-suffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| title-suffix.icon | string |  |  |  | 自定义图标 |  |
| title-suffix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |  |
| reset-value | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 | 重置时的默认值 |  |
| formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 | 格式化显示内容 |  |
| item-render | any |  |  |  | 项渲染器配置项 |  |
| item-render.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |  |
| item-render.enabled | boolean | true |  |  | 是否启用 |  |
| item-render.props | any |  |  |  | 渲染的参数（请查看对应组件的 Props） |  |
| item-render.options | any[] |  |  |  | 下拉选项列表 |  |
| item-render.optionProps | any | { value, label } |  |  | 下拉选项属性参数配置 |  |
| item-render.optionGroups | any[] |  |  |  | 下拉分组选项列表 |  |
| item-render.optionGroupProps | any | { options, label } |  |  | 下拉分组选项属性参数配置 |  |
| item-render.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看对应组件的 Events） |  |
| item-render.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| item-render.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值（如果是对象类型，一个通过方法来返回值） |  |
| item-render.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时自动触发提交 |  |
| rules | array |  |  | 3.14.22 | 项的校验规则 |  |
| rules[].field | string |  |  |  | 指定字段，但需要进行多字段复杂校验时可能会用到 |  |
| rules[].required | boolean | false |  |  | 是否必填 |  |
| rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| rules[].type | string | string | number \| string |  | 数据校验的类型 |  |
| rules[].pattern | RegExp \| string |  |  |  | 正则校验 |  |
| rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| rules[].trigger | string |  | change |  | 不建议使用，触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| params | any |  |  | 3.6.45 | 额外的参数（可以用来存放一些私有参数） |  |

### vxe-form-item Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  | { data, field } |  |  | 自定义表单项 |
| title |  | { data, field } |  |  | 自定义标题 |
| prefix |  | { data, field } |  | 3.7.19 | 自定义标题前缀模板 |
| suffix |  | { data, field } |  | 3.7.19 | 自定义标题后缀模板 |
| extra |  | { data, field } |  |  | 已废弃，被 suffix 替换 |

### vxe-form-group Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| field | string |  |  |  | 字段名 |  |
| title | string |  |  |  | 标题（支持开启国际化） |  |
| permission-code | string |  |  | 3.21.20 | 权限码 |  |
| span | string \| number |  |  |  | 栅格占据的列数（共 24 分栏） |  |
| align | string |  |  |  | 内容对齐方式 |  |
| vertical-align | string |  | center | 3.1.0 | 项垂直的对齐方式 |  |
| title-background | boolean | false |  | 3.1.0 | 显示标题背景 |  |
| title-align | string |  |  |  | 标题对齐方式 |  |
| title-width | string \| number |  | auto,px,% |  | 标题宽度 |  |
| title-colon | boolean | 继承 form.titleColon |  |  | 是否显示标题冒号 |  |
| title-asterisk | boolean | 继承 form.titleAsterisk |  |  | 是否显示必填字段的红色星号 |  |
| title-overflow | string \| boolean | 继承 form.title-overflow | ellipsis（只显示省略号）, title（并且显示为原生 title）, tooltip（并且显示为 tooltip 提示） |  | 标题内容过长时显示为省略号 |  |
| show-title | boolean | true |  |  | 是否显示标题 |  |
| padding | boolean | 继承 form.padding |  |  | 显示边距 |  |
| vertical | boolean | 继承 form.vertical |  |  | 使用垂直布局 |  |
| class-name | string, ({ field, data }) => string |  |  |  | 给表单项附加 className |  |
| content-class-name | string, ({ field, data }) => string |  |  |  | 给表单项内容附加 className |  |
| content-style | { [name: string]: string }, ({ field, data }) => string |  |  |  | 给表单项内容附加样式 |  |
| visible | boolean | true |  |  | 默认是否显示 |  |
| visible-method | ({ data }) => boolean |  |  |  | 该方法的返回值用来决定该项是否显示 |  |
| folding | boolean | false |  |  | 默认收起 |  |
| collapse-node | boolean | false |  |  | 折叠节点 |  |
| title-prefix | any |  |  |  | 前缀配置项 |  |
| title-prefix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| title-prefix.message | string |  |  |  | 已废弃，请使用 content | ❌ 已废弃 |
| title-prefix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| title-prefix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| title-prefix.icon | string |  |  |  | 自定义图标 |  |
| title-prefix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |  |
| title-suffix | any |  |  |  | 后缀配置项 |  |
| title-suffix.content | string |  |  |  | 提示消息（支持开启国际化） |  |
| title-suffix.message | string |  |  |  | 已废弃，请使用 content | ❌ 已废弃 |
| title-suffix.enterable | boolean | false |  |  | 只对 message 设置后有效，鼠标是否可进入到 tooltip 中 |  |
| title-suffix.theme | string | dark | dark, light |  | 只对 message 设置后有效，设置 tooltip 的主题样式 |  |
| title-suffix.icon | string |  |  |  | 自定义图标 |  |
| title-suffix.iconStatus | string |  | info, success, warning, error |  | 图标状态颜色 |  |
| reset-value | any \| ((params: { item, field, data, currentField, currentValue }) => any) | undefined |  | 3.3.11 | 重置时的默认值 |  |
| formatter | string \| ((params: { itemValue, item, field, data }) => string) |  |  | 3.6.2 | 格式化显示内容 |  |
| item-render | any |  |  |  | 项渲染器配置项 |  |
| item-render.name | string |  | input, textarea, select, VxeInput, VxeTextarea, VxeSelect, VxeButton, VxeButtonGroup, VxeRadio, VxeRadioGroup, VxeCheckbox, VxeCheckboxGroup, VxeSwitch, VxeDatePicker, VxeDateRangePicker |  | 渲染器名称 |  |
| item-render.enabled | boolean | true |  |  | 是否启用 |  |
| item-render.props | any |  |  |  | 渲染的参数（请查看对应组件的 Props） |  |
| item-render.options | any[] |  |  |  | 下拉选项列表 |  |
| item-render.optionProps | any | { value, label } |  |  | 下拉选项属性参数配置 |  |
| item-render.optionGroups | any[] |  |  |  | 下拉分组选项列表 |  |
| item-render.optionGroupProps | any | { options, label } |  |  | 下拉分组选项属性参数配置 |  |
| item-render.events | any | {data, field}, ...[自定义的 arguments] |  |  | 渲染组件的事件（请查看对应组件的 Events） |  |
| item-render.content | string |  |  |  | 渲染组件的内容（仅用于特殊组件） |  |
| item-render.defaultValue | any \| ({ item }) => any | null |  |  | 项默认值（如果是对象类型，一个通过方法来返回值） |  |
| item-render.changeToSubmit | boolean | false |  | 3.11.27 | 是否在 change 时自动触发提交 |  |
| rules | array |  |  | 3.14.22 | 项的校验规则 |  |
| rules[].field | string |  |  |  | 指定字段，但需要进行多字段复杂校验时可能会用到 |  |
| rules[].required | boolean | false |  |  | 是否必填 |  |
| rules[].min | number |  |  |  | 校验值最小长度（如果 type=number 则比较值大小） |  |
| rules[].max | number |  |  |  | 校验值最大长度（如果 type=number 则比较值大小） |  |
| rules[].type | string | string | number \| string |  | 数据校验的类型 |  |
| rules[].pattern | RegExp \| string |  |  |  | 正则校验 |  |
| rules[].validator | ({ itemValue, rule, rules, data, field }) => Error \| Promise<any> |  |  |  | 自定义校验方法，返回一个 Error 或者 Promise<new Error("提示消息")> |  |
| rules[].message | string |  |  |  | 校验提示内容（支持开启国际化） |  |
| rules[].trigger | string |  | change |  | 不建议使用，触发校验方式（如果为空，则为常规校验方式； 如果指定触发方式，则只会在匹配情况下进行校验） | ⚠️不建议使用 |
| rules[].maxWidth | string \| number |  |  |  | 提示框的最大宽度（对于某些特殊场景可能会用到） |  |
| params | any |  |  | 3.6.45 | 额外的参数（可以用来存放一些私有参数） |  |

### vxe-form-group Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| title |  | { data, field } |  |  | 自定义标题 |
| prefix |  | { data, field } |  | 3.7.19 | 自定义标题前缀模板 |
| suffix |  | { data, field } |  | 3.7.19 | 自定义标题后缀模板 |
| extra |  | { data, field } |  |  | 已废弃，被 suffix 替换 |
