---
name: vxe-color-picker
description: 基于 vxe-pc-ui 3.x（Vue 2）的颜色选择器代码。当用户要求选择颜色值时使用，支持颜色类型（type：hex、rgb）、默认色值（default-color）、颜色列表（colors）、透明度（show-alpha）、取色器（show-eye-dropper）、清除（clearable）、只读（readonly）及 change、clear 事件。不适用于图标选择（使用 vxe-icon-picker）。
---

# vxe-color-picker 颜色选择器

用于选择颜色值。

命名约定与易混点：

- `type` 值域 `hex`、`rgb`，默认 `rgb`，决定色值格式。
- `show-alpha` 默认 `true`，显示透明度设置面板；关闭后色值不含透明度。
- `default-color`（3.17.7）设置默认色值，绑定值为空时展示的面板显示该颜色。
- `colors` 自定义颜色列表，可使用 hex 或 rgb 类型色值。
- `show-eye-dropper`（3.4.0）显示取色器，依赖浏览器 EyeDropper API，仅支持部分浏览器，不支持的浏览器自动关闭；`show-color-extractor`、`show-quick` 默认 `true`，分别控制取色器面板与快捷选择面板。
- `clearable` 有值时显示清除按钮，`readonly` 只读，`disabled` 禁用，`click-to-copy` 默认 `true` 点击色值自动复制到剪贴板。
- 顶层 `placement`、`z-index`、`transfer`、`popup-class-name` 已废弃，请使用 `popup-config` 对应字段（`popup-config.placement`、`popup-config.defaultPlacement` 值域 `top`、`bottom`）。
- `size` 值域 `xlarge/large/default/medium/small/mini`。
- 事件 `change`（`{ value, $event }`）、`clear`（`{ $event }`）。
- 全局 `VxeUI.color` 方法：`lighten`/`darken` 效果处理（高亮/加深），`parseColor`/`toHex`/`toRgb`/`toHsl`/`toHsv` 解析格式，`toHexString`/`toRgbString` 类型转换。
- 易混：选择图标使用 `vxe-icon-picker`。

## 最小示例

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" clearable></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data () {
    return {
      val1: ''
    }
  }
}
</script>
```

## 关键用法模式

### 1. 全局调用

#### 类型转换

**类型转换**：调用 VxeUI.color.toHexString(color) 方法将颜色值转为 HEX 字符串

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" type="rgb" show-alpha clearable></vxe-color-picker>
    <div>
      <span>{{ val1 }}</span>
      <vxe-icon name="arrow-double-right"></vxe-icon>
      <span>{{ txt1 }}</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    txt1() {
      return VxeUI.color.toHexString(this.val1)
    }
  }
}
</script>
```

**RGB 字符串**：调用 VxeUI.color.toRgbString(color) 方法将颜色值转为 RGB 字符串

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" type="hex" show-alpha clearable></vxe-color-picker>
    <div>
      <span>{{ val1 }}</span>
      <vxe-icon name="arrow-double-right"></vxe-icon>
      <span>{{ txt1 }}</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    txt1() {
      return VxeUI.color.toRgbString(this.val1)
    }
  }
}
</script>
```

#### 解析格式

**解析格式**：调用 VxeUI.color.parseColor(color) 方法解析当前颜色格式

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" show-alpha clearable></vxe-color-picker>
    <div v-if="colorObj">
      <span>类型：{{ colorObj.type }}</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    colorObj() {
      return VxeUI.color.parseColor(this.val1)
    }
  }
}
</script>
```

**HEX 格式**：调用 VxeUI.color.toHex(color) 方法将值解析为 HEX 格式

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" show-alpha clearable></vxe-color-picker>
    <div v-if="hexObj">
      <span>Hex：{{ hexObj.hex }}，</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    hexObj() {
      return VxeUI.color.toHex(this.val1)
    }
  }
}
</script>
```

**RGB 格式**：调用 VxeUI.color.toRgb(color) 方法将值解析为 RGB 格式

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" show-alpha clearable></vxe-color-picker>
    <div v-if="rgbObj">
      <span>R：{{ rgbObj.r }}，</span>
      <span>G：{{ rgbObj.g }}，</span>
      <span>B：{{ rgbObj.b }}，</span>
      <span>A：{{ rgbObj.a }}</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    rgbObj() {
      return VxeUI.color.toRgb(this.val1)
    }
  }
}
</script>
```

**HSL 格式**：调用 VxeUI.color.toHsl(color) 方法将值解析为 HSL 格式

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" show-alpha clearable></vxe-color-picker>
    <div v-if="hslObj">
      <span>H：{{ hslObj.h }}，</span>
      <span>S：{{ hslObj.s }}，</span>
      <span>L：{{ hslObj.l }}，</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    hslObj() {
      return VxeUI.color.toHsl(this.val1)
    }
  }
}
</script>
```

**HSV 格式**：调用 VxeUI.color.toHsv(color) 方法将值解析为 HSV 格式

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" show-alpha clearable></vxe-color-picker>
    <div v-if="hsvObj">
      <span>H：{{ hsvObj.h }}，</span>
      <span>S：{{ hsvObj.s }}，</span>
      <span>V：{{ hsvObj.v }}，</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    hsvObj() {
      return VxeUI.color.toHsv(this.val1)
    }
  }
}
</script>
```

#### 效果处理

**效果处理**：调用 VxeUI.color.lighten(color, ratio) 方法给颜色高亮

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" clearable></vxe-color-picker>
    <div>
      <span :style="{ background: val1 }">{{ val1 }}</span>
      <vxe-icon name="arrow-double-right"></vxe-icon>
      <span :style="{ background: txt1 }">{{ txt1 }}</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    txt1() {
      return VxeUI.color.lighten(this.val1, 10)
    }
  }
}
</script>
```

**颜色加深**：调用 VxeUI.color.darken(color, ratio) 方法给颜色加深

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" clearable></vxe-color-picker>
    <div>
      <span :style="{ background: val1 }">{{ val1 }}</span>
      <vxe-icon name="arrow-double-right"></vxe-icon>
      <span :style="{ background: txt1 }">{{ txt1 }}</span>
    </div>
  </div>
</template>

<script>
import { VxeUI } from 'vxe-pc-ui'
export default {
  data() {
    return {
      val1: '#5467D6'
    }
  },
  computed: {
    txt1() {
      return VxeUI.color.darken(this.val1, 10)
    }
  }
}
</script>
```

### 2. 尺寸大小

**尺寸大小**：通过 `size` 设置尺寸

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" size="xlarge"></vxe-color-picker>
    <vxe-color-picker v-model="val2" size="large"></vxe-color-picker>
    <vxe-color-picker v-model="val3"></vxe-color-picker>
    <vxe-color-picker v-model="val4" size="medium"></vxe-color-picker>
    <vxe-color-picker v-model="val5" size="small"></vxe-color-picker>
    <vxe-color-picker v-model="val6" size="mini"></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: 'rgb(255,0,0)',
      val2: 'rgba(255,0,0,1)',
      val3: 'rgb(255,0,0)',
      val4: 'rgba(255,0,0,1)',
      val5: '#ff0000',
      val6: '#ff0000'
    }
  }
}
</script>
```

### 3. 可清除

**可清除**：通过 `clearable` 开启可清除状态

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" clearable></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: ''
    }
  }
}
</script>
```

### 4. 默认面板颜色

**默认面板颜色**：当绑定值为空时，可以通过 `default-color` 设置面板的颜色

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" default-color="#e8f3ff" clearable></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: ''
    }
  }
}
</script>
```

### 5. 自定义快捷颜色

**自定义快捷颜色**：通过 `colors` 设置自定义快捷颜色

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" :colors="colorList" type="hex" clearable></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '',
      colorList: [
        '#DC143C',
        '#FF1493',
        '#FF00FF',
        '#9932CC',
        '#6A5ACD',
        '#0000FF',
        '#00008B',
        '#778899',
        '#1E90FF',
        '#00BFFF',
        '#5F9EA0',
        '#00FFFF',
        '#008080',
        '#7FFFAA',
        '#3CB371',
        '#8FBC8F',
        '#008000',
        '#7CFC00',
        '#556B2F',
        '#FFFFE0',
        '#FFFF00',
        '#808000',
        '#EEE8AA',
        '#FFD700',
        '#FFA500',
        '#FF4500',
        '#FA8072',
        '#FF0000',
        '#800000',
        '#C0C0C0'
      ]
    }
  }
}
</script>
```

**颜色列表**：也可以使用 rgb 类型颜色列表

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" :colors="colorList" type="rgb" clearable></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '',
      colorList: ['rgb(60,179,113)', 'rgb(255,20,147)', 'rgb(255,0,25)', 'rgba(153,50,204,1)', 'rgba(106,90,205,1)']
    }
  }
}
</script>
```

### 6. RGB 类型

**RGB 类型**：默认是 RGB 格式

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" type="rgb" :show-alpha="false" clearable></vxe-color-picker>
    <div>{{ val1 }}</div>
    <vxe-color-picker v-model="val2" type="rgb" :show-alpha="false" clearable></vxe-color-picker>
    <div>{{ val2 }}</div>
    <vxe-color-picker v-model="val3" type="rgb" show-alpha clearable></vxe-color-picker>
    <div>{{ val3 }}</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '',
      val2: 'rgb(220, 20, 60)',
      val3: 'rgb(0, 0, 139, 0.8)'
    }
  }
}
</script>
```

### 7. HEX 类型

**HEX 类型**：通过 `type` 设置为 HEX 类型

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" type="hex" :show-alpha="false" clearable></vxe-color-picker>
    <div>{{ val1 }}</div>
    <vxe-color-picker v-model="val2" type="hex" :show-alpha="false" clearable></vxe-color-picker>
    <div>{{ val2 }}</div>
    <vxe-color-picker v-model="val3" type="hex" show-alpha clearable></vxe-color-picker>
    <div>{{ val3 }}</div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '',
      val2: '#00FFFF',
      val3: '#00ffffcc'
    }
  }
}
</script>
```

### 8. 显示取色器

**显示取色器**：通过 `show-eye-dropper` 启用取色器功能

**注意事项**：需要注意取色器功能仅支持部分浏览器，对于不支持的浏览器该功能将自动关闭

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" type="rgb" show-eye-dropper clearable></vxe-color-picker>
    <vxe-color-picker v-model="val2" :colors="colorList" type="hex" show-eye-dropper clearable></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '',
      val2: '#FF00FF',
      colorList: [
        '#DC143C',
        '#FF1493',
        '#FF00FF',
        '#9932CC',
        '#6A5ACD',
        '#0000FF',
        '#00008B',
        '#778899',
        '#1E90FF',
        '#00BFFF',
        '#5F9EA0',
        '#00FFFF',
        '#008080',
        '#7FFFAA',
        '#3CB371',
        '#8FBC8F',
        '#008000',
        '#7CFC00',
        '#556B2F',
        '#FFFFE0',
        '#FFFF00',
        '#808000',
        '#EEE8AA',
        '#FFD700',
        '#FFA500',
        '#FF4500',
        '#FA8072',
        '#FF0000',
        '#800000',
        '#C0C0C0'
      ]
    }
  }
}
</script>
```

### 9. 权限码
**权限控制**：查看全局权限控制
**权限码**：会根据权限自动隐藏

```vue
<template>
  <div>
    <vxe-color-picker v-model="val1" permission-code="HomePage" title="有权限"></vxe-color-picker>
    <vxe-color-picker v-model="val2" permission-code="AddUserBtn1" title="权限被禁用"></vxe-color-picker>
    <vxe-color-picker v-model="val3" permission-code="UserDownloadPage" title="无权限显示"></vxe-color-picker>
  </div>
</template>

<script>
export default {
  data() {
    return {
      val1: '#5467D6',
      val2: '#5467D6',
      val3: '#5467D6'
    }
  }
}
</script>
```

## API

### vxe-color-picker Props

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 | 弃用标识 |
| --- | --- | --- | --- | --- | --- | --- |
| value | string |  |  |  | v-model 绑定值 |  |
| default-color | string |  |  | 3.17.7 | 默认值 |  |
| clearable | boolean | false |  |  | 当有值时，是否在右侧显示清除按钮 |  |
| type | string | rgb | hex,rgb |  | 颜色类型，支持 hex 和 rgb |  |
| size | string | 继承上下文 | xlarge,large,default,medium,small,mini |  | 尺寸大小 |  |
| class-name | string |  |  |  | 给展示选择器附加 className |  |
| popup-class-name | string |  |  |  | 请使用 popup-config.className |  |
| colors | any[] |  |  |  | 颜色列表 |  |
| show-alpha | boolean | true |  |  | 是否显示透明度设置面板 |  |
| show-eye-dropper | boolean | false |  | 3.4.0 | 显示取色器 |  |
| show-color-extractor | boolean | true |  |  | 是否显示取色器面板 |  |
| show-quick | boolean | true |  |  | 是否显示快捷选择颜色面板 |  |
| readonly | boolean | false |  |  | 是否只读 |  |
| disabled | boolean | false |  |  | 是否禁用 |  |
| click-to-copy | boolean | true |  |  | 是否允许点击当前颜色按钮，自动将色值复制到剪贴板 |  |
| placement | string | bottom | top, bottom |  | 请使用 popup-config.placement |  |
| z-index | number |  |  | 3.9.21 | 请使用 popup-config.placement |  |
| transfer | boolean | false |  |  | 请使用 popup-config.transfer |  |
| append-to | string \| HTMLElement \| (() => string \| HTMLElement) | body |  | 3.16.18 |  |  |
| popup-config | VxeColorPickerPropTypes.PopupConfig |  |  | 3.12.0 | 下拉面板配置项 |  |
| popup-config.placement | string |  | top, bottom |  | 固定显示下拉面板的方向 |  |
| popup-config.defaultPlacement | string | bottom | top, bottom | 3.13.18 | 默认显示下拉面板的方向 |  |
| permission-code | string |  |  | 3.22.1 | 权限码 |  |
| permission-method | ({ code }) => boolean \| { visible, disabled } |  |  | 3.22.1 | 自定义权限判断方法 |  |

### vxe-color-picker Events

| 名称 | 类型 | 默认值 | 可选值 | 版本 | 说明 |
| --- | --- | --- | --- | --- | --- |
| change |  | { value, $event } |  |  | 在值发生改变时触发该事件 |
| clear |  | { $event } |  |  | 在点击右侧清除按钮时触发该事件 |
