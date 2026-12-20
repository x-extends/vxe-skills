---
name: vxe-pager
description: 基于 vxe-pc-ui 的 Vue 3 分页组件代码。当用户要求使用 vxe-pager 实现表格或列表分页时使用，支持当前页与每页条数双向绑定（v-model:current-page、v-model:page-size）、总条数（total）、自定义布局（layouts）、每页大小选项（page-sizes、page-size-placement）、对齐（align）、尺寸（size）、page-change 事件及 left、right、home、prev-page 等功能区插槽。不适用于普通按钮组场景。
---

# vxe-pager 分页

分页组件用于数据列表的翻页展示，通过 `v-model:current-page`、`v-model:page-size` 双向绑定当前页与每页条数，配合 `total` 总条数使用。

命名约定与易混点：

- 用 `v-model:current-page` 绑定当前页、`v-model:page-size` 绑定每页条数，二者都是 `pageVO` 对象上的属性，通常与表格数据一起放在 `reactive` 对象中。
- `layouts` 自定义布局项，可选 `Home`（首页）、`PrevJump`（前几页）、`PrevPage`（上一页）、`Number`（页码）、`JumpNumber`、`NextPage`（下一页）、`NextJump`（后几页）、`End`（末页）、`Sizes`（每页条数下拉）、`Jump`（跳页）、`FullJump`（完整跳页）、`PageCount`（总页数）、`Total`（总条数），可自由组合搭配。
- `page-sizes` 自定义每页大小下拉选项，支持数字或 `{ label, value }` 对象；`page-size-placement` 设置每页大小下拉框的方向（`top`/`bottom`）。
- `align` 对齐方式 `left`（居左）/`center`（居中）/`right`（默认）；`size` 值域 `xlarge/large/default/medium/small/mini`。
- `page-change` 事件在分页改变时触发，回调参数含 `type`、`currentPage`、`pageSize`、`$event`，可用 `VxePagerEvents.PageChange` 类型标注。
- 功能区插槽为 `#left`、`#right` 及 `#home`、`#prev-page`、`#prev-jump`、`#number`、`#next-page`、`#next-jump`、`#end`、`#sizes`、`#full-jump`、`#jump`、`#page-count`、`#total`（官方示例模板中使用 camelCase 写法，与 kebab-case 等价），插槽参数如 `numList`、`pageCount`、`total`、`options`。
- 键盘操作：在当前页输入框内 Arrow Up ↑ 向上翻页、Arrow Down ↓ 向下翻页；Tab 切换到上一个、Shift + Tab 切换到下一个；Spacebar 按下点击、Enter 点击。

## 最小示例

```vue
<template>
  <div>
    <vxe-pager v-model:current-page="pageVO.currentPage" v-model:page-size="pageVO.pageSize" :total="pageVO.total" />
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 8
})
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸**：通过 `size` 设置尺寸

            | Arrow Up ↑ | 如果在当前页输入框内则向上翻页 |
            | Arrow Down ↓ | 如果在当前页输入框内则向下翻页 |
            | Tab | 切换到上一个 |
            | Shift + Tab | 切换到下一个 |
            | Spacebar | 按下点击 |
            | Enter | 点击 |
          

```vue
<template>
  <div>
    <vxe-pager v-model:current-page="pageVO1.currentPage" v-model:page-size="pageVO1.pageSize" :total="pageVO1.total" size="xlarge" />
    <vxe-pager v-model:current-page="pageVO2.currentPage" v-model:page-size="pageVO2.pageSize" :total="pageVO2.total" size="large" />
    <vxe-pager v-model:current-page="pageVO3.currentPage" v-model:page-size="pageVO3.pageSize" :total="pageVO3.total" />
    <vxe-pager v-model:current-page="pageVO4.currentPage" v-model:page-size="pageVO4.pageSize" :total="pageVO4.total" size="medium" />
    <vxe-pager v-model:current-page="pageVO5.currentPage" v-model:page-size="pageVO5.pageSize" :total="pageVO5.total" size="small" />
    <vxe-pager v-model:current-page="pageVO6.currentPage" v-model:page-size="pageVO6.pageSize" :total="pageVO6.total" size="mini" />
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO1 = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 88
})

const pageVO2 = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 88
})

const pageVO3 = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 88
})

const pageVO4 = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 88
})

const pageVO5 = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 88
})

const pageVO6 = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 88
})
</script>
```

### 2. 对齐方式

**对齐方式**：通过 `align` 设置对齐方式

            | Arrow Up ↑ | 如果在当前页输入框内则向上翻页 |
            | Arrow Down ↓ | 如果在当前页输入框内则向下翻页 |
            | Tab | 切换到上一个 |
            | Shift + Tab | 切换到下一个 |
            | Spacebar | 按下点击 |
            | Enter | 点击 |
          

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      align="left"
      :total="pageVO.total"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 8
})
</script>
```

**居左对齐**：通过 `align` 设置对齐方式

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      align="center"
      :total="pageVO.total"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 8
})
</script>
```

**右对齐**：通过 `align` 设置对齐方式

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      align="right"
      :total="pageVO.total"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 8
})
</script>
```

### 3. 自定义页大小列表

**自定义每页大小**：通过参数 `page-sizes` 自定义下拉列表选项

            | Arrow Up ↑ | 如果在当前页输入框内则向上翻页 |
            | Arrow Down ↓ | 如果在当前页输入框内则向下翻页 |
            | Tab | 切换到上一个 |
            | Shift + Tab | 切换到下一个 |
            | Spacebar | 按下点击 |
            | Enter | 点击 |
          

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :page-sizes="[10, 20, 100, {label: '大量数据', value: 1000}, {label: '全量数据', value: -1}]"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 8
})

const pageChangeEvent = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**下拉方向**：自定义每页大小下拉框的方向，通过参数 `page-size-placement` 设置

```vue
<template>
  <div>
    <p>
      <vxe-pager
        v-model:current-page="pageVO.currentPage"
        v-model:page-size="pageVO.pageSize"
        :total="pageVO.total"
        page-size-placement="top"
        @page-change="pageChangeEvent"
      >
      </vxe-pager>
    </p>
    <p>
      <vxe-pager
        v-model:current-page="pageVO.currentPage"
        v-model:page-size="pageVO.pageSize"
        :total="pageVO.total"
        page-size-placement="bottom"
        @page-change="pageChangeEvent"
      >
      </vxe-pager>
    </p>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 20,
  total: 8
})

const pageChangeEvent = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

### 4. 自定义布局

**可以随意的自由组合搭配自定义布局**：PrevPage 一页、NextPage 下一页

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :layouts="['PrevPage', 'NextPage']"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**跳页与总数**：Jump 跳页、FullJump 完整跳页、PageCount 总页数、Total 总条数

```vue
<template>
  <div>
    <p>
      <vxe-pager
        v-model:current-page="pageVO.currentPage"
        v-model:page-size="pageVO.pageSize"
        :total="pageVO.total"
        :layouts="['Jump', 'PageCount']"
        @page-change="pageChangeEvent"
      >
      </vxe-pager>
    </p>
    <p>
      <vxe-pager
        v-model:current-page="pageVO.currentPage"
        v-model:page-size="pageVO.pageSize"
        :total="pageVO.total"
        :layouts="['FullJump']"
        @page-change="pageChangeEvent"
      >
      </vxe-pager>
    </p>
    <p>
      <vxe-pager
        v-model:current-page="pageVO.currentPage"
        v-model:page-size="pageVO.pageSize"
        :total="pageVO.total"
        :layouts="['Total']"
        @page-change="pageChangeEvent"
      >
      </vxe-pager>
    </p>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**前几页与后几页**：PrevJump 前几页、NextJump 后几页

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :layouts="['PrevJump', 'NextJump']"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**首页与末页**：Home 首页、End 末页

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :layouts="['Home', 'End']"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**Sizes 每页条数下拉**：演示 `pager` 的Sizes 每页条数下拉

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :layouts="['Sizes']"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**简版组合**：演示 `pager` 的简版组合

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :layouts="['PrevPage', 'Jump', 'PageCount', 'NextPage']"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**标准版组合**：演示 `pager` 的标准版组合

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :layouts="['PrevJump', 'PrevPage', 'Jump', 'PageCount', 'NextPage', 'NextJump', 'Sizes', 'Total']"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

**详细版组合**：演示 `pager` 的详细版组合

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO.currentPage"
      v-model:page-size="pageVO.pageSize"
      :total="pageVO.total"
      :layouts="['Home', 'PrevJump', 'PrevPage', 'Number', 'NextPage', 'NextJump', 'End', 'Sizes', 'FullJump', 'Total']"
      @page-change="pageChangeEvent"
    >
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'
import { VxePagerEvents } from 'vxe-pc-ui'

const pageVO = reactive({
  currentPage: 1,
  pageSize: 10,
  total: 150
})

const pageChangeEvent: VxePagerEvents.PageChange = () => {
  console.log(`分页事件：第 ${pageVO.currentPage} 页，每页  ${pageVO.pageSize} 条`)
}
</script>
```

### 5. 自定义模板

#### 左侧区域

**自定义左侧插槽**：通过自定义插槽实现左侧插槽，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO1.currentPage"
      v-model:page-size="pageVO1.pageSize"
      :total="pageVO1.total"
    >
      <template #left>
        <vxe-image src="https://vxeui.com/resource/img/546.gif" height="24"></vxe-image>
        <vxe-button content="下拉按钮">
          <template #dropdowns>
            <vxe-button content="批量修改" mode="text"></vxe-button>
            <vxe-button content="批量管理" mode="text"></vxe-button>
            <vxe-button content="批量删除" mode="text"></vxe-button>
          </template>
        </vxe-button>
        <vxe-image src="https://vxeui.com/resource/img/546.gif" height="24"></vxe-image>
      </template>
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO1 = reactive({
  currentPage: 1,
  pageSize: 15,
  total: 100
})
</script>
```

#### 右侧区域

**自定义右侧插槽**：通过自定义插槽实现右侧插槽，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO1.currentPage"
      v-model:page-size="pageVO1.pageSize"
      :total="pageVO1.total"
    >
      <template #right>
        <vxe-image src="https://vxeui.com/resource/img/546.gif" height="24"></vxe-image>
        <vxe-button content="下拉按钮">
          <template #dropdowns>
            <vxe-button content="批量修改" mode="text"></vxe-button>
            <vxe-button content="批量管理" mode="text"></vxe-button>
            <vxe-button content="批量删除" mode="text"></vxe-button>
          </template>
        </vxe-button>
        <vxe-image src="https://vxeui.com/resource/img/546.gif" height="24"></vxe-image>
      </template>
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO1 = reactive({
  currentPage: 1,
  pageSize: 15,
  total: 100
})
</script>
```

#### 功能区

**自定义功能区插槽**：通过自定义插槽实现功能区插槽，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-pager
      v-model:current-page="pageVO1.currentPage"
      v-model:page-size="pageVO1.pageSize"
      :layouts="['Home', 'PrevJump', 'PrevPage', 'Number', 'NextPage', 'NextJump', 'End', 'Sizes', 'FullJump', 'PageCount', 'Total']"
      :total="pageVO1.total"
    >
    </vxe-pager>

    <vxe-pager
      v-model:current-page="pageVO2.currentPage"
      v-model:page-size="pageVO2.pageSize"
      :layouts="['Home', 'PrevJump', 'PrevPage', 'Number', 'NextPage', 'NextJump', 'End', 'Sizes', 'FullJump', 'PageCount', 'Total']"
      :total="pageVO2.total"
    >
      <template #home>
        <span style="background: #f7b6b6;" @click="pageVO2.currentPage = 1">首页</span>
      </template>
      <template #prevJump>
        <span style="background: #8989d7;" @click="pageVO2.currentPage -= 3">向上跳页</span>
      </template>
      <template #prevPage>
        <span style="background: #f785ef;" @click="pageVO2.currentPage--">上一页</span>
      </template>
      <template #number="{ numList }">
        <span>
          <span v-for="(num, i) in numList" :key="i" @click="pageVO2.currentPage = num">{{ num }}，</span>
        </span>
      </template>
      <template #nextPage>
        <span style="background: #c0f9dc;" @click="pageVO2.currentPage++">下一页</span>
      </template>
      <template #nextJump>
        <span style="background: #48f146;" @click="pageVO2.currentPage += 3">向下跳页</span>
      </template>
      <template #end="{ pageCount }">
        <span style="background: #f9f192;" @click="pageVO2.currentPage = pageCount">末页</span>
      </template>
      <template #sizes="{ options }">
        <span style="background: #cff395;">选择页大小 <vxe-select v-model="pageVO2.pageSize" :options="options" transfer></vxe-select></span>
      </template>
      <template #fullJump>
        <span style="background: #dbd7d7;">跳页<vxe-number-input v-model="pageVO2.currentPage" type="integer"></vxe-number-input></span>
      </template>
      <template #pageCount="{ pageCount }">
        <span style="background: #f3b27a;">总页数 {{ pageCount }}</span>
      </template>
      <template #total="{ total }">
        <span style="background: #f95e5e;">总条数 {{ total }}</span>
      </template>
    </vxe-pager>
  </div>
</template>

<script lang="ts" setup>
import { reactive } from 'vue'

const pageVO1 = reactive({
  currentPage: 1,
  pageSize: 15,
  total: 200
})

const pageVO2 = reactive({
  currentPage: 1,
  pageSize: 15,
  total: 200
})
</script>
```

## API

### vxe-pager Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸 |  |
| loading | boolean | false |  |  | 是否加载中 |  |
| layouts | string[] | 默认 [PrevJump, PrevPage, Jump, PageCount, NextPage, NextJump, Sizes, Total]，继承 setConfig.pager.layouts | Home, PrevJump, PrevPage, Number, JumpNumber, NextPage, NextJump, End, Sizes, Jump, FullJump, PageCount, Total |  | 自定义布局 |  |
| current-page | number | 1 |  |  | 当前页 |  |
| page-size | number | 默认 10，继承 setConfig.pager.pageSize |  |  | 每页大小 |  |
| total | number | 0 |  |  | 总条数 |  |
| pager-count | number | 默认 7，继承 setConfig.pager.pagerCount |  |  | 显示页码按钮的数量 |  |
| page-sizes | number[] \| Array<{label: string, value: number}> | 默认 [10,15,20,50,100]，继承 setConfig.pager.pageSizes |  |  | 每页大小选项列表 |  |
| page-size-placement | string | 继承 setConfig.pager.pageSizePlacement |  |  | 自定义每页大小下拉框的方向 |  |
| align | string | 默认 right，继承 setConfig.pager.align | left（左对齐）, center（居中对齐）, right（右对齐） |  | 对齐方式 |  |
| border | boolean | 默认 false，继承 setConfig.pager.border |  |  | 带边框 |  |
| background | boolean | 默认 false，继承 setConfig.pager.background |  |  | 带背景颜色 |  |
| class-name | string, ({}) => string |  |  |  | 给分页附加 className |  |
| auto-hidden | boolean | 默认 false，继承 setConfig.pager.autoHidden |  |  | 当只有一页时自动隐藏 |  |
| icon-prev-page | string |  |  |  | 自定义上一页图标 |  |
| icon-jump-prev | string |  |  |  | 自定义向上跳页图标 |  |
| icon-jump-next | string |  |  |  | 自定义向下跳页图标 |  |
| icon-next-page | string |  |  |  | 自定义下一页图标 |  |
| icon-jump-more | string |  |  |  | 自定义跳页显示图标 |  |

### vxe-pager Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| left |  | {} |  |  | 自定义左侧模板 |
| right |  | {} |  |  | 自定义右侧模板 |
| home |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义首页按钮模板 |
| prev-page |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义上一页按钮模板 |
| prev-jump |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义向上跳页按钮模板 |
| next-jump |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义向下跳页按钮模板 |
| next-page |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义下一页按钮模板 |
| end |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义末页按钮模板 |
| number |  | { currentPage, total, pageCount, numList } |  | 4.3.96 | 自定义页数按钮模板 |
| number-jump |  | { currentPage, total, pageCount, numList } |  | 4.3.96 | 自定义页数带跳页按钮模板 |
| sizes |  | { currentPage, total, pageCount, options } |  | 4.3.96 | 自定义页大小切换按钮模板 |
| full-jump |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义完整跳页按钮模板 |
| jump |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义跳页按钮模板 |
| page-count |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义总页数按钮模板 |
| total |  | { currentPage, total, pageCount } |  | 4.3.96 | 自定义总条数按钮模板 |

### vxe-pager Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| page-change |  | { type, currentPage, pageSize, $event } |  |  | 分页发生改变时会触发该事件 |

### vxe-pager Methods

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| homePage() |  |  |  |  | 手动跳转到首页页 |
| homePageByEvent(evnt) |  | evnt: Event |  | 4.7.30 | 首页，区别是会触发对应的事件 |
| endPage() |  |  |  |  | 手动跳转到末页 |
| endPageByEvent(evnt) |  | evnt: Event |  | 4.7.30 | 末页，区别是会触发对应的事件 |
| prevPage() |  |  |  |  | 手动跳转到上一页 |
| prevPageByEvent(evnt) |  | evnt: Event |  | 4.7.30 | 上一页，区别是会触发对应的事件 |
| nextPage() |  |  |  |  | 手动跳转到下一页 |
| nextPageByEvent(evnt) |  | evnt: Event |  | 4.7.29 | 下一页，区别是会触发对应的事件 |
| prevJump() |  |  |  |  | 跨页跳转到上一页 |
| prevJumpByEvent(evnt) |  | evnt: Event |  | 4.7.30 | 向上翻页，区别是会触发对应的事件 |
| nextJump() |  |  |  |  | 跨页跳转到下一页 |
| nextJumpByEvent(evnt) |  | evnt: Event |  | 4.7.30 | 向下翻页，区别是会触发对应的事件 |
| setCurrentPage(currentPage) |  | currentPage: number |  |  | 修改每当前页数 |
| setCurrentPageByEvent(evnt, currentPage) |  | evnt: Event, currentPage: number |  | 4.7.30 | 修改每当前页数，区别是会触发对应的事件 |
| setPageSize(pageSize) |  | pageSize: number |  | 4.7.30 | 修改每页大小 |
| setPageSizeByEvent(evnt, pageSize) |  | evnt: Event, pageSize: number |  | 4.7.30 | 修改每页大小，区别是会触发对应的事件 |
