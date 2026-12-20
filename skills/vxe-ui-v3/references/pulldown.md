---
name: vxe-pulldown
description: 基于 vxe-pc-ui 3.x（Vue 2）下拉菜单代码。当用户要求点击按钮展开下拉面板时使用，支持下拉内容（#dropdown 插槽或 options 配置）、显示状态（v-model）、面板配置（popup-config）、阴影（show-popup-shadow）、禁用（disabled）及 option-click、visible-change 事件。不适用于输入框选择数据（使用 vxe-select）。
---

# vxe-pulldown 下拉菜单

用于点击按钮展开下拉面板。

命名约定与易混点：

- `v-model` 绑定面板显示状态（布尔），配合事件处理函数控制面板开关。
- `#default` 插槽放置触发按钮，`#dropdown` 插槽自定义面板内容，`#header`、`#footer` 插槽自定义头部、底部内容；也可以用 `options`（`label`、`value` 字段）配置选项列表，配合 `option-click` 事件。
- `popup-config.trigger` 设置触发方式，官方示例使用 `'click'` 与 `'manual'`；`popup-config.placement`、`popup-config.defaultPlacement` 值域 `top`、`bottom`；`popup-config.width`、`height`、`className`、`transfer` 配置面板外观与挂载。
- 顶层 `placement`、`z-index`、`transfer`、`popup-class-name` 属性在 API 表中标注「请使用 popup-config.xxx」（官方 placement、transfer 示例仍使用顶层属性）。
- `show-popup-shadow` 显示阴影，`disabled` 禁用，`size` 值域 `xlarge/large/default/medium/small/mini`。
- 事件：`option-click`（`{ option }`）、`show-panel`、`hide-panel`、`visible-change`（`{ visible }`）；官方示例还使用了 `@click` 事件。
- 实例方法：`showPanel()`、`hidePanel()`、`togglePanel()`、`isPanelVisible()`。
- 易混：输入框选择数据使用 `vxe-select`；树形数据下拉选择使用 `vxe-tree-select`。

## 最小示例

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :popup-config="{ trigger: 'click' }">
      <template #default>
        <vxe-button mode="text" icon="vxe-icon-arrow-down">下拉菜单</vxe-button>
      </template>
      <template #dropdown>
        <div>
          <vxe-link>菜单1</vxe-link>
          <vxe-link>菜单2</vxe-link>
          <vxe-link>菜单3</vxe-link>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPull: false
    }
  }
})
</script>
```

## 关键用法模式

### 1. 基础用法（插槽自定义内容）

`#default` 插槽放置触发按钮，`#dropdown` 插槽自定义面板内容，`v-model` 控制显示：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :popup-config="{ trigger: 'click' }" @visible-change="visibleChangeEvent">
      <template #default>
        <vxe-button mode="text" icon="vxe-icon-arrow-down">下拉菜单</vxe-button>
      </template>
      <template #dropdown>
        <div>
          <vxe-link class="my-dropdown-link" @click="clickEvent(1)">菜单1</vxe-link>
          <vxe-link class="my-dropdown-link" @click="clickEvent(2)">菜单2</vxe-link>
          <vxe-link class="my-dropdown-link" @click="clickEvent(3)">菜单3</vxe-link>
          <vxe-link class="my-dropdown-link" @click="clickEvent(4)">菜单4</vxe-link>
          <vxe-link class="my-dropdown-link" @click="clickEvent(5)">菜单5</vxe-link>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

export default Vue.extend({
  data () {
    return {
      showPull: false
    }
  },
  methods: {
    clickEvent (num: number) {
      this.showPull = false
      console.log(num)
    },
    visibleChangeEvent ({ visible }) {
      console.log('展开/隐藏', visible)
    }
  }
})
</script>

<style lang="scss" scoped>
.my-dropdown-link {
  display: block;
  text-align: center;
  line-height: 28px;
}
</style>
```

### 2. options 配置与选项点击

用 `options`（`label`、`value`）配置选项列表，监听 `option-click` 事件：

```vue
<template>
  <div>
    <vxe-pulldown :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow @option-click="optionClickEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' }
    ]

    return {
      pullOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了${option.value}`,
        status: 'success'
      })
    }
  }
})
</script>
```

### 3. 事件监听

监听 `show-panel`、`hide-panel` 事件（官方示例同时使用了 `click` 事件）：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow @click="clickEvent" @show-panel="showPanelEvent" @hide-panel="hidePanelEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]

    return {
      pullOptions,
      showPull: false
    }
  },
  methods: {
    clickEvent () {
      VxeUI.modal.message({
        content: '触发了 click 事件',
        status: 'info'
      })
    },
    showPanelEvent () {
      VxeUI.modal.message({
        content: '触发了 show-panel 事件',
        status: 'success'
      })
    },
    hidePanelEvent () {
      VxeUI.modal.message({
        content: '触发了 hide-panel 事件',
        status: 'warning'
      })
    }
  }
})
</script>
```

监听 `visible-change`、`option-click` 事件：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow @visible-change="visibleChangeEvent" @option-click="optionClickEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]

    return {
      pullOptions,
      showPull: false
    }
  },
  methods: {
    visibleChangeEvent ({ visible }) {
      VxeUI.modal.message({
        content: visible ? '面板已展开' : '面板已隐藏',
        status: 'info'
      })
    },
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `触发了 option-click 事件，点击了${option.value}`,
        status: 'success'
      })
    }
  }
})
</script>
```

### 4. 面板配置 popup-config

通过 `popup-config` 配置触发方式（`click`、`manual`）、方向、附加样式类；`manual` 模式下可用实例方法 `togglePanel()` 切换面板：

```vue
<template>
  <div>
    <vxe-pulldown ref="pulldownRef" v-model="show1" :popup-config="popupConfig" :options="pullOptions">
      <template #default>
        <vxe-button mode="text">点击触发</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show2" :popup-config="manualConfig" :options="pullOptions" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">手动触发</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-button style="margin-left: 16px;" mode="text" @click="toggleEvent">切换面板</vxe-button>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxePulldownPropTypes, VxePulldownInstance } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]

    return {
      pullOptions,
      popupConfig: {
        trigger: 'click',
        placement: 'bottom',
        className: 'demo-pulldown-popup'
      },
      manualConfig: {
        trigger: 'manual',
        placement: 'bottom'
      },
      show1: false,
      show2: false
    }
  },
  methods: {
    toggleEvent () {
      const $pulldown = this.$refs.pulldownRef as VxePulldownInstance
      if ($pulldown) {
        $pulldown.togglePanel()
      }
    }
  }
})
</script>

<style lang="scss">
.demo-pulldown-popup {
  border: 1px solid #409eff;
}
</style>
```

### 5. 面板方向

官方示例通过 `placement` 设置面板展开方向（`bottom` 下方展开、`top` 上方展开；API 表建议改用 `popup-config.placement`）：

```vue
<template>
  <div style="height: 320px;">
    <div style="margin-top: 120px;">
      <vxe-pulldown v-model="show1" placement="bottom" :options="pullOptions" show-popup-shadow>
        <template #default>
          <vxe-button mode="text">下方展开</vxe-button>
          <vxe-icon name="arrow-down"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
    <div style="position: absolute; top: 10px; left: 300px;">
      <vxe-pulldown v-model="show2" placement="top" :options="pullOptions" show-popup-shadow>
        <template #default>
          <vxe-button mode="text">上方展开</vxe-button>
          <vxe-icon name="arrow-up"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]

    return {
      pullOptions,
      show1: false,
      show2: false
    }
  }
})
</script>
```

### 6. 禁用与阴影

`disabled` 禁用下拉，`show-popup-shadow` 显示阴影：

```vue
<template>
  <div>
    <vxe-pulldown v-model="show1" :options="pullOptions" show-popup-shadow @visible-change="visibleChangeEvent">
      <template #default>
        <vxe-button mode="text">未禁用</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show2" disabled :options="pullOptions" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">已禁用</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]

    return {
      pullOptions,
      show1: false,
      show2: false
    }
  },
  methods: {
    visibleChangeEvent ({ visible }) {
      VxeUI.modal.message({
        content: visible ? '面板已展开' : '面板已隐藏',
        status: 'info'
      })
    }
  }
})
</script>
```

### 7. 尺寸大小

通过 `size` 设置尺寸，值域 `xlarge/large/default/medium/small/mini`：

```vue
<template>
  <div>
    <vxe-pulldown v-model="show1" size="xlarge" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">xlarge 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show2" size="large" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">large 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show3" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">默认尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show4" size="medium" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">medium 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show5" size="small" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">small 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
    <vxe-pulldown v-model="show6" size="mini" :options="pullOptions" :popup-config="{ trigger: 'click' }" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">mini 尺寸</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]

    return {
      pullOptions,
      show1: false,
      show2: false,
      show3: false,
      show4: false,
      show5: false,
      show6: false
    }
  }
})
</script>
```

### 8. 元素挂载

面板被容器裁剪时，开启 `transfer` 将面板插入 body 内完整显示（API 表建议改用 `popup-config.transfer`）：

```vue
<template>
  <div>
    <div class="transfer-wrapper">
      <vxe-pulldown v-model="show1" :options="pullOptions" show-popup-shadow>
        <template #default>
          <vxe-button mode="text">未开启元素挂载</vxe-button>
          <vxe-icon name="arrow-down"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
    <div class="transfer-wrapper">
      <vxe-pulldown v-model="show2" :options="pullOptions" transfer show-popup-shadow>
        <template #default>
          <vxe-button mode="text">开启元素挂载</vxe-button>
          <vxe-icon name="arrow-down"></vxe-icon>
        </template>
      </vxe-pulldown>
    </div>
    <p class="transfer-tip">面板被容器裁剪时，开启元素挂载可将面板插入 body 内完整显示</p>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' }
    ]

    return {
      pullOptions,
      show1: false,
      show2: false
    }
  }
})
</script>

<style lang="scss" scoped>
.transfer-wrapper {
  display: inline-block;
  overflow: hidden;
  height: 28px;
  margin-right: 16px;
}
.transfer-tip {
  margin-top: 8px;
  color: #999;
}
</style>
```

### 9. 自定义头部与底部

通过 `#header` 插槽自定义面板头部内容，通过 `#footer` 插槽自定义面板底部内容：

```vue
<template>
  <div>
    <vxe-pulldown :popup-config="{ trigger: 'click' }" :options="pullOptions" show-popup-shadow @option-click="optionClickEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>

      <template #header>
        <vxe-row style="background-color: chartreuse;">
          <vxe-col>
            <vxe-button mode="text">按钮1</vxe-button>
          </vxe-col>
          <vxe-col>
            <vxe-button mode="text">按钮2</vxe-button>
          </vxe-col>
        </vxe-row>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' }
    ]

    return {
      pullOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了${option.value}`,
        status: 'success'
      })
    }
  }
})
</script>
```

```vue
<template>
  <div>
    <vxe-pulldown :popup-config="{ trigger: 'click' }" :options="pullOptions" show-popup-shadow @option-click="optionClickEvent">
      <template #default>
        <vxe-button mode="text">下拉按钮</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>

      <template #footer>
        <vxe-row style="background-color: chartreuse;">
          <vxe-col>
            <vxe-button mode="text">按钮1</vxe-button>
          </vxe-col>
          <vxe-col>
            <vxe-button mode="text">按钮2</vxe-button>
          </vxe-col>
        </vxe-row>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI, VxePulldownPropTypes } from 'vxe-pc-ui'

export default Vue.extend({
  data () {
    const pullOptions: VxePulldownPropTypes.Options = [
      { label: '选项1', value: '1' },
      { label: '选项2', value: '2' },
      { label: '选项3', value: '3' },
      { label: '选项4', value: '4' },
      { label: '选项5', value: '5' },
      { label: '选项6', value: '6' }
    ]

    return {
      pullOptions
    }
  },
  methods: {
    optionClickEvent ({ option }) {
      VxeUI.modal.message({
        content: `点击了${option.value}`,
        status: 'success'
      })
    }
  }
})
</script>
```

### 10. 可搜索的下拉面板

`#dropdown` 插槽配合输入框可实现可搜索的下拉选择（官方示例）：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" show-popup-shadow>
      <template #default>
        <vxe-input v-model="searchName" placeholder="可搜索的下拉框" @focus="focusEvent" @keyup="keyupEvent"></vxe-input>
      </template>
      <template #dropdown>
        <div class="dropdown-select">
          <div class="list-item1" v-for="item in list" :key="item.value" @click="selectEvent(item)">
            <i class="vxe-icon-user-fill"></i>
            <span>{{ item.label }}</span>
            <vxe-tag v-if="item.isOnline" class="is-online" status="success">在线</vxe-tag>
          </div>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'

interface ItemVO {
  label: string
  value: string
  isOnline: boolean
}

export default Vue.extend({
  data () {
    const mockData: ItemVO[] = [
      { label: '选项1', value: '1', isOnline: false },
      { label: '选项2', value: '2', isOnline: true },
      { label: '选项3', value: '3', isOnline: true },
      { label: '选项4', value: '4', isOnline: false },
      { label: '选项5', value: '5', isOnline: true },
      { label: '选项6', value: '6', isOnline: false },
      { label: '选项7', value: '7', isOnline: false },
      { label: '选项8', value: '8', isOnline: true },
      { label: '选项9', value: '9', isOnline: false },
      { label: '选项10', value: '10', isOnline: true },
      { label: '选项11', value: '11', isOnline: false },
      { label: '选项12', value: '12', isOnline: false }
    ]

    return {
      mockData,
      showPull: false,
      searchName: '',
      list: mockData
    }
  },
  methods: {
    focusEvent () {
      this.showPull = true
    },
    keyupEvent () {
      this.list = this.searchName ? this.mockData.filter((item) => item.label.indexOf(this.searchName) > -1) : this.mockData
    },
    selectEvent (item: ItemVO) {
      this.searchName = item.label
      this.showPull = false
      this.list = this.mockData
    }
  }
})
</script>

<style lang="scss" scoped>
.dropdown-select {
  height: 200px;
  overflow: auto;
  border-radius: 4px;
  border: 1px solid #dcdfe6;
}
.list-item1 {
  position: relative;
  padding: 6px 4px;
  cursor: pointer;
  &:hover {
    background-color: rgba(0, 0, 0, 0.1);
  }
  .is-online {
    position: absolute;
    top: 0;
    font-size: 12px;
  }
}
</style>
```

### 11. 自定义下拉面板内容

`#dropdown` 插槽可放置任意自定义内容（官方示例用头像列表实现选择人员面板）：

```vue
<template>
  <div>
    <vxe-pulldown v-model="showPull" :popup-config="{ trigger: 'click' }" :options="pullOptions" show-popup-shadow>
      <template #default>
        <vxe-button mode="text">选择人员</vxe-button>
        <vxe-icon name="arrow-down"></vxe-icon>
      </template>

      <template #dropdown>
        <div class="dropdown-body-wrapper">
          <div v-for="item in pullOptions" :key="item.value" class="dropdown-body-item" @click="selectEvent(item)">
            <div class="dropdown-item-img">
              <vxe-image :src="item.imgUrl" width="40" height="40" :show-preview="false"></vxe-image>
            </div>
            <div class="dropdown-item-wrapper">
              <div class="dropdown-body-label">{{ item.label }}</div>
              <div class="dropdown-body-label">投票：{{ item.count }}</div>
            </div>
          </div>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import { VxeUI } from 'vxe-pc-ui'

interface ItemVO {
  label: string
  value: string
  count: number
  imgUrl: string
}

export default Vue.extend({
  data () {
    const showPull = false
    const pullOptions: ItemVO[] = [
      { label: '小明', value: '1', count: 998, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar3.jpeg' },
      { label: '张三', value: '2', count: 1035, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar6.jpeg' },
      { label: '老徐', value: '3', count: 4856, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar9.jpeg' },
      { label: '李四', value: '4', count: 1025, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar14.jpeg' },
      { label: '老六', value: '5', count: 1436, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar1.jpeg' },
      { label: '小东', value: '6', count: 4756, imgUrl: 'https://vxeui.com/resource/avatarImg/avatar17.jpeg' }
    ]

    return {
      showPull,
      pullOptions
    }
  },
  methods: {
    selectEvent (item: ItemVO) {
      VxeUI.modal.message({
        content: `点击了${item.value}`,
        status: 'success'
      })
      this.showPull = false
    }
  }
})
</script>

<style lang="scss" scoped>
.dropdown-body-wrapper {
  display: flex;
  flex-direction: row;
  flex-wrap: wrap;
  width: 600px;
  padding: 8px;
  overflow: auto;
}
.dropdown-body-item {
  display: flex;
  flex-direction: row;
  width: 25%;
  cursor: pointer;
  &:hover {
    background-color: rgba(0, 0, 0, 0.1);
  }
}
.dropdown-item-img {
  padding: 10px;
}
.dropdown-item-wrapper {
  display: flex;
  flex-direction: column;
  flex-grow: 1;
  overflow: hidden;
  justify-content: center;
}
.dropdown-body-label {
  text-overflow: ellipsis;
  white-space: nowrap;
  overflow: hidden;
}
</style>
```

### 12. 下拉表格

`#dropdown` 插槽内嵌 `vxe-grid` 实现下拉分页表格，配合实例方法 `showPanel()`、`hidePanel()` 控制面板：

```vue
<template>
  <div>
    <vxe-pulldown ref="pulldownRef" :popup-config="{ className: 'dropdown-table' }" show-popup-shadow transfer>
      <template #default>
        <vxe-input v-model="searchName" suffix-icon="vxe-icon-table" placeholder="实现下拉分页表格" @keyup="keyupEvent" @focus="focusEvent"></vxe-input>
      </template>

      <template #dropdown>
        <div class="dropdown-table-body">
          <vxe-grid
            v-bind="gridOptions"
            @cell-click="cellClickEvent"
            @page-change="pageChangeEvent">
          </vxe-grid>
        </div>
      </template>
    </vxe-pulldown>
  </div>
</template>

<script lang="ts">
import Vue from 'vue'
import type { VxeGridProps } from 'vxe-table'
import { VxePulldownInstance, VxeWithRequired } from 'vxe-pc-ui'

interface RowVO {
  name: string
  role: string
  sex: string
}

export default Vue.extend({
  data () {
    const mockList: RowVO[] = [
      { name: 'Test1', role: '前端', sex: '男' },
      { name: 'Test2', role: '后端', sex: '女' },
      { name: 'Test3', role: '测试', sex: '男' },
      { name: 'Test43', role: '设计师', sex: '女' },
      { name: 'Test512', role: '前端', sex: '男' },
      { name: 'Test61', role: '前端', sex: '男' },
      { name: 'Test71', role: '设计师', sex: '女' },
      { name: 'Test58', role: '前端', sex: '男' },
      { name: 'Test77', role: '后端', sex: '女' },
      { name: 'Test916', role: '前端', sex: '男' },
      { name: 'Test28', role: '后端', sex: '女' },
      { name: 'Test121', role: '前端', sex: '男' },
      { name: 'Test834', role: '测试', sex: '女' },
      { name: 'Test316', role: '前端', sex: '女' },
      { name: 'Test97', role: '测试', sex: '男' },
      { name: 'Test41', role: '前端', sex: '女' },
      { name: 'Test27', role: '测试', sex: '男' },
      { name: 'Test3218', role: '测试', sex: '女' }
    ]

    const gridOptions: VxeWithRequired<VxeGridProps<RowVO>, 'pagerConfig'> = {
      border: true,
      autoResize: true,
      loading: false,
      height: '100%',
      rowConfig: {
        isHover: true
      },
      pagerConfig: {
        total: 0,
        currentPage: 1,
        pageSize: 5,
        pageSizes: [5, 10, 20]
      },
      columns: [
        { field: 'name', title: 'Name' },
        { field: 'role', title: 'Role' },
        { field: 'sex', title: 'Sex' }
      ],
      data: []
    }

    return {
      searchName: '',
      mockList,
      gridOptions
    }
  },
  methods: {
    // 模拟后端接口
    findList (currentPage = 1, pageSize = 5) {
      return new Promise<{
        list: RowVO[]
        total: number
      }>(resolve => {
        setTimeout(() => {
          const list = this.mockList.filter((row) => row.name.indexOf(this.searchName) > -1)
          const limit = (currentPage - 1) * pageSize
          const result = list.slice(limit, limit + pageSize)
          resolve({
            list: result,
            total: list.length
          })
        }, 200)
      })
    },
    loadList () {
      this.gridOptions.loading = true
      this.findList(this.gridOptions.pagerConfig.currentPage, this.gridOptions.pagerConfig.pageSize).then(({ list, total }) => {
        this.gridOptions.data = list
        this.gridOptions.loading = false
        this.gridOptions.pagerConfig.total = total
      })
    },
    focusEvent () {
      const $pulldown = this.$refs.pulldownRef as VxePulldownInstance
      if ($pulldown) {
        $pulldown.showPanel()
      }
    },
    keyupEvent () {
      this.loadList()
    },
    cellClickEvent ({ row }) {
      const $pulldown = this.$refs.pulldownRef as VxePulldownInstance
      if ($pulldown) {
        this.searchName = row.name
        $pulldown.hidePanel()
      }
    },
    pageChangeEvent ({ currentPage, pageSize }) {
      this.gridOptions.pagerConfig.currentPage = currentPage
      this.gridOptions.pagerConfig.pageSize = pageSize
      this.loadList()
    }
  },
  created () {
    this.loadList()
  }
})
</script>

<style lang="scss">
.dropdown-table {
  .dropdown-table-body {
    width: 600px;
    height: 300px;
  }
}
</style>
```

## API

### vxe-pulldown Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| model-value | boolean | 4.1.18 |  |  | v-model 绑定值 |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |
| options | any[] |  |  |  | 配置列表 |
| options[].label | string |  |  |  | 显示内容 |
| options[].value | string |  |  |  | 选项值 |
| trigger | string | manual | manual,click |  | 触发方式 |
| class-name | string \| (({}) => string) |  |  |  | 给展示容器附加 className |
| popup-class-name | string \| (({}) => string) |  |  |  | 请使用 popup-config.className |
| show-popup-shadow | boolean | false |  |  | 显示阴影 |
| disabled | boolean | false |  |  | 是否禁用 |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |
| destroy-on-close | boolean | false |  |  | 在下拉容器关闭时销毁内容 |
| z-index | number |  |  | 3.9.21 | 请使用 popup-config.placement |
| popup-config | VxePulldownPropTypes.PopupConfig |  |  | 3.12.0 | 下拉面板配置项 |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |
| popup-config.defaultPlacement | string | bottom | top, bottom | 3.13.18 | 默认显示下拉面板的方向 |
| popup-config.trigger | string | default | default \| icon \| manual |  | 触发方式 |
| popup-config.width | number, string |  |  |  | 宽度 |
| popup-config.height | number, string |  |  |  | 高度 |
| popup-config.zIndex | number, string |  |  |  | 自定义堆叠顺序（对于某些特殊场景，比如被遮挡时可能会用到） |
| popup-config.transfer | boolean |  |  | 3.12.0 | 是否将弹框容器插入于 body 内（对于嵌入到表格或者弹窗中被遮挡时需要设置为 true） |
| popup-config.className | string \| (({}) => string) |  |  |  | 弹框容器附加 className |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |

### vxe-pulldown Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 显示的内容 |
| header |  | {} |  |  | 自定义弹窗容器头部模板 |
| dropdown |  |  |  |  | 下拉面板显示的内容 |
| footer |  | {} |  |  | 自定义弹窗容器底部模板 |

### vxe-pulldown Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| option-click |  | { option, $event } |  |  | 用于 options，在下拉选项被点击时触发该事件 |
| show-panel |  | { $event } |  | 3.11.19 | 在下拉面板被点击显示时触发该事件 |
| hide-panel |  | { $event } |  |  | 在下拉面板被点击隐藏时触发该事件 |
| visible-change |  | { visible } |  | 3.3.37 | 下拉面板显示或隐藏时会触发该事件 |

### vxe-pulldown Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| isPanelVisible() | Promise |  |  |  | 判断下拉面板是否可视 |
| togglePanel() | Promise |  |  |  | 切换下拉面板 |
| showPanel() | Promise |  |  |  | 显示下拉面板 |
| hidePanel() | Promise |  |  |  | 隐藏下拉面板 |

## 已知差异

- 官方示例（pulldown/events/Demo1）监听 `@click` 事件（处理器类型 `VxePulldownEvents.Click`），API Events 章节仅列出 `option-click`、`show-panel`、`hide-panel`、`visible-change`；组件 TS 类型 `VxePulldownEmits` 中包含 `'click'`，以示例为准。
