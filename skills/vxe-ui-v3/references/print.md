---
name: vxe-print
description: 基于 vxe-pc-ui 3.x（Vue 2）的打印代码。当用户要求使用 vxe-print 打印页面内容或表格时使用，支持自定义页眉页脚（header-html/footer-html）、标题（title）、分页（vxe-print-page-break/page-breaks）、自定义样式（custom-style/style-urls）及打印前后钩子（before-method/before-print-method/print-method/after-print-method）。不适用于直接调用浏览器打印（使用 window.print）。
---

# vxe-print 打印

用于打印页面内容或表格，支持自定义页眉、页脚、标题与分页。

命名约定与易混点：

- 组件模式用 `<vxe-print>` 包裹内容，配合 `<vxe-print-page-break>` 标记分页；也可用全局方法 `VxeUI.print(options)` 直接打印。
- 模板属性用 kebab-case（如 `show-page-number`、`custom-layout`、`header-html`、`page-style`），全局方法配置对象用 camelCase（如 `showPageNumber`、`customLayout`、`pageBreaks`、`pageStyle`）。
- `title` 设置标题，`show-page-number` 显示页码，`align` 设置对齐方式，`header-align`/`footer-align` 设置页眉页脚对齐方式，`show-all-page-title` 每一页都显示页面标题。
- `page-style`（3.6.0）设置页面样式（margin 边距、header/footer 高度、pageNumber 页码样式等），`custom-style` 设置自定义样式（字符串 CSS），`style-urls`（3.11.31）引入外部样式地址（`string[]`）。
- `custom-layout` 开启自定义布局模式，配合 `page-breaks` 数组实现任意分页（每项 `bodyHtml` 为该页内容）。
- 打印钩子：`before-method`（打印前处理 HTML）、`before-print-method`（3.17.4，打印前校验，可返回 false 阻止打印）、`print-method`（3.17.4，自定义打印）、`after-print-method`（3.17.4，打印后回调）。
- 表格打印用 `vxe-table` 的 `getPrintHtml()` 获取 HTML，再交给 `VxeUI.print` 打印。

## 最小示例

```vue
<template>
  <div>
    <vxe-print ref="printRef" custom-layout>
      <div>内容1</div>
      <div style="color: red">内容2</div>
      <div style="color: orange;">内容3</div>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'

export default {
  data () {
    return {
    }
  },
  methods: {
    printEvent1 () {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2  () {
      VxeUI.print({
        html: `
        <div>内容1</div>
        <div style="color: red">内容2</div>
        <div style="color: orange;">内容3</div>
        `
      })
    }
  }
}
</script>
```

## 关键用法模式

### 1. 全局调用

#### 打印

**全局调用**：提供全局调用方法，可直接调用 VxeUI.print 打印指定内容

**调用打印**：调用打印：VxeUI.print({})


### 2. 常规打印

#### 打印 HTML

**打印 Html 标签**：演示 `print` 的打印 Html 标签

```vue
<template>
  <div>
    <vxe-print ref="printRef" custom-layout>
      <div>内容1</div>
      <div style="color: red">内容2</div>
      <div style="color: orange">内容3</div>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        html: `
        <div>内容1</div>
        <div style="color: red">内容2</div>
        <div style="color: orange;">内容3</div>
        `
      })
    }
  }
}
</script>
```

#### 打印图片

**打印图片**：演示 `print` 的打印图片

```vue
<template>
  <div>
    <vxe-print ref="printRef" custom-layout>
      <img src="https://vxeui.com/resource/img/invoice345.png" style="width: 100%" />
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        html: `
        <img src="https://vxeui.com/resource/img/invoice345.png" style="width: 100%;">
        `
      })
    }
  }
}
</script>
```

#### 打印表格

**打印表格**：演示 `table` 的打印表格

```vue
<template>
  <div>
    <vxe-button @click="printEvent">自定义打印</vxe-button>

    <vxe-table border height="500" ref="tableRef" :data="tableData">
      <vxe-column type="seq" width="70"></vxe-column>
      <vxe-column field="name" title="Name"></vxe-column>
      <vxe-column field="sex" title="Sex"></vxe-column>
      <vxe-column field="address" title="Address"></vxe-column>
    </vxe-table>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      tableData: []
    }
  },
  methods: {
    printEvent() {
      const $table = this.$refs.tableRef
      if ($table) {
        $table.getPrintHtml().then(({ html }) => {
          VxeUI.print({
            title: '标题1',
            html: html
          })
        })
      }
    }
  },
  created() {
    const list = []
    for (let i = 0; i < 100; i++) {
      list.push({
        id: 10000 + i,
        name: 'Test1',
        role: 'Develop',
        sex: 'Man',
        address: 'test abc'
      })
    }
    this.tableData = list
  }
}
</script>
```

### 3. 分页打印

#### 基础

**分页打印**：支持任意自定义每一页打印的内容

**注意事项**：当使用分页打印时，由于非常灵活，可以自行精确控制到每一页，所以需要自行计算好每一页放的内容，超出将被忽略。

```vue
<template>
  <div>
    <vxe-print ref="printRef">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        // 使用自定义分页模式，放弃内置的自动分页功能，可以灵活自定义实现任意分页
        pageBreaks: [
          // 第一页
          {
            bodyHtml: `
              <div>第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          // 第二页
          {
            bodyHtml: `
              <div>第二页</div>
              <div>内容</div>
              <div>内容</div>
              `
          }
        ]
      })
    }
  }
}
</script>
```

**对齐方式**：通过 `align` 设置对齐方式

```vue
<template>
  <div>
    <vxe-print ref="printRef" align="center">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第三页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        align: 'center',
        // 使用自定义分页模式，放弃内置的自动分页功能，可以灵活自定义实现任意分页
        pageBreaks: [
          // 第一页
          {
            bodyHtml: `
              <div>第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          // 第二页
          {
            bodyHtml: `
              <div>第二页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          // 第三页
          {
            bodyHtml: `
              <div>第三页</div>
              <div>内容</div>
              <div>内容</div>
              `
          }
        ]
      })
    }
  }
}
</script>
```

**打印多张图片**：演示 `print` 的打印多张图片

```vue
<template>
  <div>
    <vxe-print ref="printRef" align="center">
      <vxe-print-page-break>
        <img src="https://vxeui.com/resource/img/fj573.jpeg" style="width: 100%" />
      </vxe-print-page-break>
      <vxe-print-page-break>
        <img src="https://vxeui.com/resource/img/fj562.png" style="width: 100%" />
      </vxe-print-page-break>
      <vxe-print-page-break>
        <img src="https://vxeui.com/resource/img/fj187.jpg" style="width: 100%" />
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        align: 'center',
        // 使用自定义分页模式，放弃内置的自动分页功能，可以灵活自定义实现任意分页
        pageBreaks: [
          // 第一页
          {
            bodyHtml: '<img src="https://vxeui.com/resource/img/fj573.jpeg" style="width: 100%;">'
          },
          // 第二页
          {
            bodyHtml: '<img src="https://vxeui.com/resource/img/fj562.png" style="width: 100%;">'
          },
          // 第三页
          {
            bodyHtml: '<img src="https://vxeui.com/resource/img/fj187.jpg" style="width: 100%;">'
          }
        ]
      })
    }
  }
}
</script>
```

#### 设置样式

**设置样式**：通过 `custom-style` 来设置样式

```vue
<template>
  <div>
    <vxe-print ref="printRef" :custom-style="customStyle">
      <vxe-print-page-break>
        <div class="my-title">第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div class="my-wh">内容</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const customStyle = `
      .my-title {
        font-size: 30px;
      }
      .my-wh {
        height: 200px;
        color: red;
        background-color: blue;
      }
    `
    return {
      customStyle
    }
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        pageBreaks: [
          {
            bodyHtml: `
              <div class="my-title">第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第二页</div>
              <div class="my-wh">内容</div>
              <div>内容</div>
              `
          }
        ],
        customStyle: this.customStyle
      })
    }
  }
}
</script>
```

#### 引入样式文件

**引入样式文件**：通过 `style-urls` 来引入样式文件

```vue
<template>
  <div>
    <vxe-print ref="printRef" :style-urls="styleUrls">
      <vxe-print-page-break>
        <div class="my-title">第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div class="my-wh">内容</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const styleUrls = ['https://vxeui.com/resource/css/print_page_style_urls.css']
    return {
      styleUrls
    }
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        pageBreaks: [
          {
            bodyHtml: `
              <div class="my-title">第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第二页</div>
              <div class="my-wh">内容</div>
              <div>内容</div>
              `
          }
        ],
        styleUrls: this.styleUrls
      })
    }
  }
}
</script>
```

#### 页眉/标题

**页眉、标题**：显示标题

```vue
<template>
  <div>
    <vxe-print ref="printRef" title="标题111">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        title: '标题111',
        pageBreaks: [
          {
            bodyHtml: `
            <div>第一页</div>
            <div>内容</div>
            <div>内容</div>
            `
          },
          {
            bodyHtml: `
              <div>第二页</div>
              <div>内容</div>
              <div>内容</div>
              `
          }
        ]
      })
    }
  }
}
</script>
```

**自定义页眉**：通过自定义插槽实现页眉，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-print ref="printRef">
      <template #header>
        <div style="font-size: 20px; padding-top: 20px; text-align: center">自定义标题222222222</div>
      </template>

      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第三页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        headerHtml: '<div style="font-size: 20px;padding-top: 20px;text-align: center;">自定义标题222222222</div>',
        pageBreaks: [
          {
            bodyHtml: `
              <div>第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第二页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第三页</div>
              <div>内容</div>
              <div>内容</div>
              `
          }
        ]
      })
    }
  }
}
</script>
```

**将页码显示在页眉上方**：演示 `print` 的将页码显示在页眉上方

```vue
<template>
  <div>
    <vxe-print ref="printRef">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第三页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>

      <template #header="{ currentPage, pageCount }">
        <div style="font-size: 20px; padding-top: 20px; text-align: center">
          <span>标题：自定义标题 </span>
          <span>页码：{{ currentPage }}/{{ pageCount }}</span>
        </div>
      </template>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        headerHtml({ currentPage, pageCount }) {
          return `<div style="font-size: 20px;padding-top: 20px;text-align: center;">
              <span>标题：自定义标题 </span>
              <span>页码：${currentPage}/${pageCount}</span>
            </div>`
        },
        pageBreaks: [
          {
            bodyHtml: `
              <div>第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第二页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第三页</div>
              <div>内容</div>
              <div>内容</div>
              `
          }
        ]
      })
    }
  }
}
</script>
```

#### 页尾/页码

**页尾、页码**：显示页码

```vue
<template>
  <div>
    <vxe-print ref="printRef" title="标题33" show-page-number>
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        title: '标题33',
        showPageNumber: true,
        pageBreaks: [
          {
            bodyHtml: `
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
        `
          },
          {
            bodyHtml: `
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
        `
          }
        ]
      })
    }
  }
}
</script>
```

**自定义页尾**：通过自定义插槽实现页尾，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-print ref="printRef" title="标题33">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第三页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>

      <template #footer="{ currentPage, pageCount }">
        <div style="font-size: 20px; padding-top: 20px; text-align: center">
          <span>自定义页尾，当前页码：{{ currentPage }}/{{ pageCount }}</span>
        </div>
      </template>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        title: '标题33',
        footerHtml({ currentPage, pageCount }) {
          return `
            <div style="font-size: 20px;padding-top: 20px;text-align: center;">
              <span>自定义页尾，当前页码：${currentPage}/${pageCount}</span>
            </div>`
        },
        pageBreaks: [
          {
            bodyHtml: `
              <div>第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第二页</div>
              <div>内容</div>
              <div>内容</div>
            `
          },
          {
            bodyHtml: `
              <div>第三页</div>
              <div>内容</div>
              <div>内容</div>
              `
          }
        ]
      })
    }
  }
}
</script>
```

#### 设置边距

**设置边距**：通过设置 `page-style`.`margin` 设置打印的页面边距

```vue
<template>
  <div>
    <vxe-print ref="printRef" :page-style="pageStyle">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>
          内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容
        </div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>
          内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容
        </div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const pageStyle = {
      margin: 0
    }
    return {
      pageStyle
    }
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        pageStyle: {
          margin: 16
        },
        pageBreaks: [
          {
            bodyHtml: `
        <div>第一页</div>
        <div>内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容</div>
        `
          },
          {
            bodyHtml: `
        <div>第二页</div>
        <div>内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容</div>
        `
          }
        ]
      })
    }
  }
}
</script>
```

**设置头部和页尾高度**：通过设置 `page-style`.`header`.`height` 设置打印的页面头部高度、`page-style`.`footer`.`height` 设置打印的页面尾部高度

```vue
<template>
  <div>
    <vxe-print ref="printRef" title="打印标题" :page-style="pageStyle" show-page-number>
      <vxe-print-page-break>
        <div>第一页</div>
        <div>
          内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容
        </div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>
          内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容
        </div>
      </vxe-print-page-break>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    const pageStyle = {
      marginLeft: 16,
      marginRight: 16,
      header: {
        height: 40
      },
      footer: {
        height: 30
      }
    }
    return {
      pageStyle
    }
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        title: '打印标题',
        pageStyle: {
          marginLeft: 16,
          marginRight: 16,
          header: {
            height: 40
          },
          footer: {
            height: 30
          }
        },
        showPageNumber: true,
        pageBreaks: [
          {
            bodyHtml: `
        <div>第一页</div>
        <div>内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容</div>
        `
          },
          {
            bodyHtml: `
        <div>第二页</div>
        <div>内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容内容</div>
        `
          }
        ]
      })
    }
  }
}
</script>
```

#### 批量打印图片

**分页打印多张图片**：演示 `print` 的分页打印多张图片

```vue
<template>
  <div>
    <vxe-button @click="printEvent">批量打印图片</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent() {
      const urlList = ['https://vxeui.com/resource/img/fj573.jpeg', 'https://vxeui.com/resource/img/fj562.png', 'https://vxeui.com/resource/img/fj581.jpeg', 'https://vxeui.com/resource/img/fj187.jpg']
      VxeUI.print({
        title: '分页打印表格',
        showPageNumber: true,
        pageBreaks: urlList.map((url) => {
          return {
            bodyHtml: `<img src="${url}" style="max-width: 100%;max-height: 100%;" >`
          }
        })
      })
    }
  }
}
</script>
```

#### 分页打印表格

**分页打印多张表格**：需要算好每一页的数量，然后按页分割

```vue
<template>
  <div>
    <vxe-button @click="printEvent">分页打印表格</vxe-button>

    <vxe-table border height="500" ref="tableRef" :data="tableData">
      <vxe-column field="id" title="ID" width="60"></vxe-column>
      <vxe-column field="name" title="Name"></vxe-column>
      <vxe-column field="sex" title="Sex"></vxe-column>
      <vxe-column field="address" title="Address"></vxe-column>
    </vxe-table>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-table'
import XEUtils from 'xe-utils'
export default {
  data() {
    return {
      tableData: []
    }
  },
  methods: {
    printEvent() {
      const $table = this.$refs.tableRef
      if ($table) {
        // 分割每页26条
        Promise.all(
          XEUtils.chunk(this.tableData, 26).map((pageData) => {
            return $table
              .getPrintHtml({
                data: pageData
              })
              .then(({ html }) => {
                return {
                  bodyHtml: html
                }
              })
          })
        ).then((pageBreaks) => {
          VxeUI.print({
            title: '分页打印表格',
            showPageNumber: true,
            pageBreaks
          })
        })
      }
    }
  },
  created() {
    const list = []
    for (let i = 0; i < 100; i++) {
      list.push({
        id: 10001 + i,
        name: 'Test1',
        role: 'Develop',
        sex: 'Man',
        address: 'test abc'
      })
    }
    this.tableData = list
  }
}
</script>
```

**只在第一页显示表头**：演示 `table` 的只在第一页显示表头

```vue
<template>
  <div>
    <vxe-button @click="printEvent">分页打印表格</vxe-button>

    <vxe-table border show-footer height="500" ref="tableRef" :data="tableData" :footer-data="footerData">
      <vxe-column field="id" title="ID" width="60"></vxe-column>
      <vxe-column field="name" title="Name"></vxe-column>
      <vxe-column field="num" title="Num"></vxe-column>
      <vxe-column field="address" title="Address"></vxe-column>
    </vxe-table>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-table'
import XEUtils from 'xe-utils'
export default {
  data() {
    return {
      tableData: [],
      footerData: []
    }
  },
  methods: {
    printEvent() {
      const $table = this.$refs.tableRef
      if ($table) {
        // 分割每页26条
        Promise.all(
          XEUtils.chunk(this.tableData, 26).map((pageData, pageIndex, pageList) => {
            return $table
              .getPrintHtml({
                isHeader: !pageIndex,
                isFooter: pageIndex === pageList.length - 1,
                data: pageData
              })
              .then(({ html }) => {
                return {
                  bodyHtml: html
                }
              })
          })
        ).then((pageBreaks) => {
          VxeUI.print({
            title: '分页打印表格',
            showPageNumber: true,
            pageBreaks
          })
        })
      }
    }
  },
  created() {
    const list = []
    let countNum = 0
    for (let i = 0; i < 100; i++) {
      list.push({
        id: 10001 + i,
        name: 'Test1',
        role: 'Develop',
        sex: 'Man',
        num: i,
        address: 'test abc'
      })
      countNum += i
    }
    this.tableData = list
    this.footerData = [{ id: '合计', num: countNum }]
  }
}
</script>
```

#### 自定义模板

**自定义模板**：通过自定义插槽实现模板，可按需替换默认渲染内容

```vue
<template>
  <div>
    <vxe-print ref="printRef" title="标题444">
      <vxe-print-page-break>
        <div>第一页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第二页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>
      <vxe-print-page-break>
        <div>第三页</div>
        <div>内容</div>
        <div>内容</div>
      </vxe-print-page-break>

      <template #header>
        <div>自定义页眉</div>
      </template>
      <template #footer>
        <div>自定义页尾</div>
      </template>
      <template #left>
        <div>自定义左侧</div>
      </template>
      <template #right>
        <div>自定义右侧</div>
      </template>
    </vxe-print>
    <vxe-button @click="printEvent1">直接打印</vxe-button>
    <vxe-button @click="printEvent2">调用方法打印</vxe-button>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {}
  },
  methods: {
    printEvent1() {
      const $print = this.$refs.printRef
      if ($print) {
        $print.print()
      }
    },
    printEvent2() {
      VxeUI.print({
        title: '标题444',
        headerHtml: '自定义页眉',
        footerHtml: '自定义页尾',
        leftHtml: '自定义左侧',
        rightHtml: '自定义右侧',
        pageBreaks: [
          {
            bodyHtml: `
              <div>第一页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第二页</div>
              <div>内容</div>
              <div>内容</div>
              `
          },
          {
            bodyHtml: `
              <div>第三页</div>
              <div>内容</div>
              <div>内容</div>
              `
          }
        ]
      })
    }
  }
}
</script>
```

## API

### vxe-print Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| align | string |  |  |  | 对齐方式 |  |
| title | string |  |  |  | 标题 |  |
| header-align | string |  |  |  | 页眉对齐方式 |  |
| footer-align | string |  |  |  | 页尾对应方式 |  |
| show-page-number | boolean |  |  |  | 显示页码 |  |
| custom-layout | boolean |  |  |  | 是否使用自定义布局 |  |
| page-breaks | any[] |  |  |  | 分页打印配置项 |  |
| html | string |  |  |  | 自定义内容 Html 代码 |  |
| header-html | string |  |  |  | 自定义页眉 Html 代码 |  |
| footer-html | string |  |  |  | 自定义页尾 Html 代码 |  |
| left-html | string |  |  |  | 自定义左侧 Html 代码 |  |
| right-html | string |  |  |  | 自定义右侧 Html 代码 |  |
| show-all-page-title | boolean |  |  |  | 每一页都显示页面标题 |  |
| page-style | VxePrintPropTypes.PageStyle |  |  | 3.6.0 | 页面样式 |  |
| page-style.margin | number \| string |  |  |  | 边距 |  |
| page-style.marginTop | number \| string |  |  |  | 上边距 |  |
| page-style.marginBottom | number \| string |  |  |  | 下边距 |  |
| page-style.marginLeft | number \| string |  |  |  | 左边距 |  |
| page-style.marginRight | number \| string |  |  |  | 右边距 |  |
| page-style.textAlign | string | left | left,center,right | 3.6.4 | 对齐方式 |  |
| page-style.header |  |  |  | 3.6.4 | 页眉样式 |  |
| page-style.header.height | number \| string |  |  |  | 高度 |  |
| page-style.header.textAlign | string | left | left,center,right |  | 对齐方式 |  |
| page-style.title |  |  |  | 3.6.4 | 标题样式 |  |
| page-style.title.fontSize | number \| string |  |  |  | 字体大小 |  |
| page-style.title.color | string |  |  |  | 字体颜色 |  |
| page-style.title.textAlign | string | center | left,center,right |  | 对齐方式 |  |
| page-style.footer |  |  |  | 3.6.4 | 页尾样式 |  |
| page-style.footer.height | number \| string |  |  |  | 高度 |  |
| page-style.footer.textAlign | string | left | left,center,right |  | 对齐方式 |  |
| page-style.pageNumber |  |  |  | 3.6.4 | 分页样式 |  |
| page-style.pageNumber.fontSize | number \| string |  |  |  | 字体大小 |  |
| page-style.pageNumber.color | string |  |  |  | 字体颜色 |  |
| page-style.pageNumber.textAlign | string | center | left,center,right |  | 对齐方式 |  |
| custom-style | string |  |  |  | 自定义样式 |  |
| style-urls | string[] |  |  | 3.11.31 | 引入样式文件 |  |
| before-method | (params: {}) => string |  |  |  | 打印之前方法 |  |
| before-print-method | (params: { html, options }) => boolean |  |  | 3.17.4 | 打印之前的方法，可以返回 false 阻止打印行为 |  |
| print-method | (params: { html, options }) => string |  |  | 3.17.4 | 自定义打印方法，可以通过返回自定义打印的内容 |  |
| after-print-method | (params: { html, options }) => void |  |  | 3.17.4 | 打印之后的方法 |  |
