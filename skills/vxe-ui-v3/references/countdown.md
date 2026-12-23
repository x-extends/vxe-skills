---
name: vxe-countdown
description: 基于 vxe-pc-ui 3.x（Vue 2）倒计时代码。当用户要求使用 vxe-countdown 展示倒计时时使用，支持指定毫秒数启动倒计时（v-model）、格式化显示（format）、尺寸（size）、开始/结束事件（@start、@end）、前缀后缀配置（prefix-config、suffix-config）及 default、prefix、suffix 插槽自定义模板。不适用于普通时间显示场景。
---

# vxe-countdown 倒计时

倒计时组件用于展示剩余时间，典型场景如限时活动、任务截止时间。

命名约定与易混点：

- `model-value`（即 `v-model`）指定毫秒数来启动倒计时，官方示例直接绑定数字毫秒值（如 `40000`）。
- 剩余时间会根据数值自动显示为合适粒度：不足 1 分钟只显示分秒，不足 1 小时只显示时分秒，不足 1 天只显示天时分秒，不足 1 月只显示月天时分秒，超过 1 月显示年月天时分秒。
- `format` 自定义显示格式，格式中的时间字段会被替换为剩余时间，时间字段以外的文字原样保留（如 `HH:mm:ss`、`倒计时：HH:mm:ss 秒后结束`）。
- `@start`、`@end` 事件分别在倒计时开始、结束时触发，API 表未列出，以示例为准。
- `prefix-config`、`suffix-config` 分别设置前缀、后缀配置（如 `content` 文字、`icon` 图标，图标类名用 `vxe-icon-*` 前缀），API 表未列出，以示例为准。
- `size` 值域 `xlarge/large/default/medium/small/mini`，未设置时使用默认尺寸。
- `#default` 插槽自定义内容模板，插槽参数 `diffConf` 提供剩余时间的各字段（`HH`、`mm`、`ss`）与完成状态 `done`；`#prefix`、`#suffix` 插槽自定义前缀、后缀内容，API 表未列出，以示例为准。

## 最小示例

```vue
<template>
  <div>
    <vxe-countdown v-model="val1"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data () {
    return {
      val1: 40000
    }
  }
}
</script>
```

## 关键用法模式

### 1. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸大小，支持 xlarge、large、medium、small、mini，未设置时使用默认尺寸

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" size="xlarge"></vxe-countdown>
    <vxe-countdown v-model="val2" size="large"></vxe-countdown>
    <vxe-countdown v-model="val3"></vxe-countdown>
    <vxe-countdown v-model="val4" size="medium"></vxe-countdown>
    <vxe-countdown v-model="val5" size="small"></vxe-countdown>
    <vxe-countdown v-model="val6" size="mini"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 20000,
      val2: 30000,
      val3: 40000,
      val4: 50000,
      val5: 60000,
      val6: 70000
    }
  }
}
</script>
```

### 2. 基础

**基础**：通过 v-model 指定毫秒数来启动倒计时

```vue
<template>
  <div>
    <vxe-countdown v-model="val1"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 40000
    }
  }
}
</script>
```

**分秒**：设置的毫秒数大于等于 1 分钟且小于 1 小时时，显示分秒

```vue
<template>
  <div>
    <vxe-countdown v-model="val1"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 1500000
    }
  }
}
</script>
```

**时分秒**：设置的毫秒数大于等于 1 小时且小于 1 天时，显示时分秒

```vue
<template>
  <div>
    <vxe-countdown v-model="val1"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 45000000
    }
  }
}
</script>
```

**天时分秒**：设置的毫秒数大于等于 1 天且小于 31 天时，显示天时分秒

```vue
<template>
  <div>
    <vxe-countdown v-model="val1"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 600000000
    }
  }
}
</script>
```

**月天时分秒**：设置的毫秒数大于等于 31 天且小于 366 天时，显示月天时分秒

```vue
<template>
  <div>
    <vxe-countdown v-model="val1"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 6000000000
    }
  }
}
</script>
```

**年月天时分秒**：设置的毫秒数大于等于 366 天时，显示年月天时分秒

```vue
<template>
  <div>
    <vxe-countdown v-model="val1"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 80000000000
    }
  }
}
</script>
```

### 3. 格式化

**格式化**：通过 `format` 自定义倒计时格式，格式中的时间字段会被替换为剩余时间，示例中格式为 HH:mm:ss，即显示为 时:分:秒

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" format="HH:mm:ss"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 400000
    }
  }
}
</script>
```

**格式化内容**：通过 `format` 设置格式，时间字段以外的文字原样保留，示例中显示为 倒计时：HH:mm:ss 秒后结束

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" format="倒计时：HH:mm:ss 秒后结束"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 400000
    }
  }
}
</script>
```

### 4. 前缀后缀配置

**前缀后缀配置**：通过 `prefix-config`.`content` 设置前缀文字内容，示例中显示为 距离结束：X

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" :prefix-config="{ content: '距离结束：' }"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 40000
    }
  }
}
</script>
```

**后缀配置**：通过 `suffix-config`.`content` 设置后缀文字内容，示例中显示为 X 秒后结束

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" :suffix-config="{ content: ' 秒后结束' }"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 40000
    }
  }
}
</script>
```

**前缀后缀图标**：通过 `prefix-config`.`icon` 与 `suffix-config`.`icon` 设置前缀与后缀图标，示例中前缀为时间图标、后缀为闪电图标

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" :prefix-config="{ icon: 'vxe-icon-time' }" :suffix-config="{ icon: 'vxe-icon-lightning' }"></vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 40000
    }
  }
}
</script>
```

### 5. 事件监听

**事件监听**：倒计时开始会触发 `start` 事件，倒计时结束会触发 `end` 事件，示例中触发后弹出提示信息

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" @start="startEvent" @end="endEvent"></vxe-countdown>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: 10000
    }
  },
  methods: {
    startEvent() {
      VxeUI.modal.message({ content: '倒计时开始', status: 'info' })
    },
    endEvent() {
      VxeUI.modal.message({ content: '倒计时结束', status: 'success' })
    }
  }
}
</script>
```

**事件监听**：监听 `start` 与 `end` 事件，点击重置按钮后倒计时重新开始，再次触发开始与结束事件

```vue
<template>
  <div>
    <vxe-countdown v-model="val1" @start="startEvent" @end="endEvent"></vxe-countdown>
    <div style="margin-top: 16px">
      <vxe-button @click="resetCountdown">重置倒计时</vxe-button>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: 5000
    }
  },
  methods: {
    startEvent() {
      VxeUI.modal.message({ content: '倒计时开始', status: 'info' })
    },
    endEvent() {
      VxeUI.modal.message({ content: '倒计时结束', status: 'success' })
    },
    resetCountdown() {
      this.val1 = 5000
    }
  }
}
</script>
```

### 6. 自定义插槽模板

**自定义插槽模板**：通过 default 插槽自定义倒计时的内容模板，插槽参数 diffConf 提供剩余时间的各字段与完成状态，示例中显示为 还剩余 X 时 X 分 X 秒，完成状态：done

```vue
<template>
  <div>
    <vxe-countdown v-model="val1">
      <template #default="{ diffConf }">
        <span class="my-countdown">
          <span>还剩余：</span>
          <span class="my-countdown-num">{{ diffConf.HH }}</span>
          <span>时</span>
          <span class="my-countdown-num">{{ diffConf.mm }}</span>
          <span>分</span>
          <span class="my-countdown-num">{{ diffConf.ss }}</span>
          <span>秒</span>
          <span>，完成状态：{{ diffConf.done }}</span>
        </span>
      </template>
    </vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 30000
    }
  }
}
</script>

<style lang="scss" scoped>
.my-countdown-num {
  padding: 0 6px;
  margin: 0 2px;
  font-size: 20px;
  line-height: 30px;
  background-color: #f4f4f4;
}
</style>
```

**自定义前缀和后缀**：通过 prefix 插槽自定义前缀内容，通过 suffix 插槽自定义后缀内容，示例中显示为 倒计时：X，即将开始

```vue
<template>
  <div>
    <vxe-countdown v-model="val1">
      <template #prefix>
        <span>倒计时：</span>
      </template>

      <template #suffix>
        <span>，即将开始</span>
      </template>
    </vxe-countdown>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 50000
    }
  }
}
</script>
```

## API

### vxe-countdown Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| model-value | string |  |  |  | v-model 绑定值 |  |
| format | string |  |  |  | 显示格式 |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |

### vxe-countdown Slots

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| default |  |  |  |  | 自定义内容插槽 |

## 已知差异

- 官方示例使用 `@start`、`@end` 事件监听倒计时开始与结束，API 表无 Events 章节，以示例为准。
- 官方示例使用 `prefix-config`、`suffix-config` 属性设置前缀、后缀配置（`content` 文字、`icon` 图标），API Props 表未列出这两个属性，以示例为准。
- 官方示例使用 `#prefix`、`#suffix` 插槽自定义前缀与后缀内容，API Slots 表只列出 `default` 插槽，以示例为准。
- 官方示例 `v-model` 绑定数字毫秒值（如 `40000`），API 表将 `model-value` 类型列为 `string`，以示例为准。
