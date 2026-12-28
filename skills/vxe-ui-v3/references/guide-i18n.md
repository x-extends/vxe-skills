---
name: guide-i18n
description: vxe-pc-ui 3.x 国际化与翻译。覆盖内置语言包注册与切换（setI18n/setLanguage/getLanguage）、vue-i18n 集成（setConfig i18n 回调）、字段级翻译（setConfig translate）与 CDN 语言包引入方式。当用户要求实现组件多语言、切换语言、翻译列标题等字段时使用。
---

# vxe 国际化与翻译（i18n / translate）

命名约定与易混点：

- 内置国际化：`VxeUI.setI18n(locale, lang)` 注册语言包，`VxeUI.setLanguage(locale)` 切换语言，翻译组件内置文案（确认框、日期面板等）。
- 自定义国际化：项目使用 vue-i18n 等插件时，用 `VxeUI.setConfig({ i18n: (key, args) => ... })` 回调翻译内置提示语。
- `i18n` 与 `translate` 的分工：`i18n` 翻译组件内置提示语；`translate` 翻译组件中特定字段（如列标题 `title: 'app.body.name'`，会对所有支持的内容进行翻译，可判断 key 含 `.` 再翻译）。
- v3 官方 vue-i18n 示例为 Vue 2 写法：`Vue.use(VueI18n)`、`i18n.t(key, args)`、`i18n.locale`（不是 v4 的 `i18n.global.t`）。
- CDN 场景：可通过 unpkg 或 cdn.jsdelivr.net 引用语言包资源并在页面上引入；不建议将不受信任的第三方 CDN 用于正式环境，务必锁定版本号（官方文档「国际化 CDN 引入」页）。

## 最小示例

如果是完整引入本身已经包含中文，无需重复引入

```javascript
import { VxeUI } from 'vxe-pc-ui'

import zhCN from 'vxe-pc-ui/lib/language/zh-CN' // 简体中文

// 注册语言
VxeUI.setI18n('zh-CN', zhCN)
// 切换语言
VxeUI.setLanguage('zh-CN')
```

## 关键用法模式

### 1. 内置语言包（注册与切换）

语言包按需注册，切换用 `setLanguage`，获取当前语言用 `getLanguage`（官方示例原文）：

```javascript
import { VxeUI } from 'vxe-pc-ui'
// VxeUI 是 Vxe 库通用全局实例

// import zhCN from 'vxe-pc-ui/lib/language/zh-CN' // 简体中文
import zhCHT from 'vxe-pc-ui/lib/language/zh-CHT' // 繁体中文
// import zhHK from 'vxe-pc-ui/lib/language/zh-HK' // 中文(香港)
// import zhTW from 'vxe-pc-ui/lib/language/zh-TW' // 中文(台湾)
// import zhMO from 'vxe-pc-ui/lib/language/zh-MO' // 中文(澳门)
// import arEG from 'vxe-pc-ui/lib/language/ar-EG' // 阿拉伯语(埃及)
// import deDE from 'vxe-pc-ui/lib/language/de-DE' // 德语(德国)
import enUS from 'vxe-pc-ui/lib/language/en-US' // 英语(美国)
// import esES from 'vxe-pc-ui/lib/language/es-ES' // 西班牙语(国际)
// import frFR from 'vxe-pc-ui/lib/language/fr-FR' // 法语(法国)
// import huHU from 'vxe-pc-ui/lib/language/hu-HU' // 匈牙利语
// import hyAM from 'vxe-pc-ui/lib/language/hy-AM' // 亚美尼亚语
// import jaJP from 'vxe-pc-ui/lib/language/ja-JP' // 日语
// import koKR from 'vxe-pc-ui/lib/language/ko-KR' // 朝鲜语
// import nbNO from 'vxe-pc-ui/lib/language/nb-NO' // 挪威语(伯克梅尔)(挪威)
// import ptBR from 'vxe-pc-ui/lib/language/pt-BR' // 葡萄牙语
// import ruRU from 'vxe-pc-ui/lib/language/ru-RU' // 俄语
// import ugCN from 'vxe-pc-ui/lib/language/ug-CN' // 维吾尔语
// import ukUA from 'vxe-pc-ui/lib/language/uk-UA' // 乌克兰语
// import viVN from 'vxe-pc-ui/lib/language/vi-VN' // 越南语
// import thTH from 'vxe-pc-ui/lib/language/th-TH' // 泰语
// import itIT from 'vxe-pc-ui/lib/language/it-IT' // 意大利语(意大利)
// import idID from 'vxe-pc-ui/lib/language/id-ID' // 印度尼西亚语
// import msMY from 'vxe-pc-ui/lib/language/ms-MY' // 马来语(马来西亚)

// 注册语言
VxeUI.setI18n('zh-CN', zhCN)
// VxeUI.setI18n('zh-CHT', zhCHT)
// VxeUI.setI18n('zh-HK', zhHK)
// VxeUI.setI18n('zh-TW', zhTW)
// VxeUI.setI18n('zh-MO', zhMO)
// VxeUI.setI18n('ar-EG', arEG)
// VxeUI.setI18n('de-DE', deDE)
VxeUI.setI18n('en-US', enUS)
// VxeUI.setI18n('es-ES', esES)
// VxeUI.setI18n('fr-FR', frFR)
// VxeUI.setI18n('hu-HU', huHU)
// VxeUI.setI18n('ja-JP', jaJP)
// VxeUI.setI18n('ko-KR', koKR)
// VxeUI.setI18n('nb-NO', nbNO)
// VxeUI.setI18n('pt-BR', ptBR)
// VxeUI.setI18n('ru-RU', ruRU)
// VxeUI.setI18n('ug-CN', ugCN)
// VxeUI.setI18n('uk-UA', ukUA)
// VxeUI.setI18n('vi-VN', viVN)
// VxeUI.setI18n('th-TH', thTH)
// VxeUI.setI18n('it-IT', itIT)
// VxeUI.setI18n('id-ID', idID)
// VxeUI.setI18n('ms-MY', msMY)

// 切换语言
VxeUI.setLanguage('zh-CN')

// 获取当前使用的语言
VxeUI.getLanguage()
```

### 2. vue-i18n 集成（自定义国际化）

将语言包内容挂到 vue-i18n 的 messages，再通过 `setConfig({ i18n })` 回调翻译（官方示例原文，Vue 2 写法）：

```javascript
import VueI18n from 'vue-i18n'
import zhCN from 'vxe-pc-ui/lib/language/zh-CN'
import enUS from 'vxe-pc-ui/lib/language/en-US'

Vue.use(VueI18n)

const i18n = createI18n({
  locale: 'zh_CN',
  messages: {
    zh_CN: {
      ...zhCN
    },
    en_US: {
      ...enUS
    }
  }
})

export default i18n
```

```javascript
// ...
import i18n from './i18n'
import { VxeUI } from 'vxe-pc-ui'

VxeUI.setConfig({
  // 对组件内置的提示语进行国际化翻译
  i18n: (key, args) => i18n.t(key, args)
})

// 切换指定语言
i18n.locale = 'en_US'
```

### 3. 字段级翻译（translate）

对组件中特定的字段进行翻译（列标题等），在 `setConfig({ translate })` 中自定义翻译逻辑：

```javascript
import VueI18n from 'vue-i18n'

Vue.use(VueI18n)

const i18n = createI18n({
  locale: 'zh_CN',
  messages: {
    zh_CN: {
      // ...
    },
    en_US: {
      // ...
    }
  }
})

export default i18n
```

```javascript
// ...
import i18n from './i18n'
import { VxeUI } from 'vxe-pc-ui'

VxeUI.setConfig({
  // 对组件内置的提示语进行国际化翻译
  translate (key, args) {
    // 此处会对所有支持的内容进行翻译，可以判断一下再翻译
    if (key && key.indexOf('.') > -1) {
      return i18n.t(key, args)
    }
    return key
  }
})

// 切换指定语言
i18n.locale = 'en_US'
```

组件中使用（列标题等字段传翻译 key）：

```vue
<template>
  <div>
    <vxe-grid v-bind="gridOptions"></vxe-grid>
  </div>
</template>

<script>
export default {
    data() {
        const gridOptions = {
            columns: [
                { type: 'seq', width: 70 },
                { field: 'name', title: 'app.body.name' },
                { field: 'sex', title: 'app.body.sex' },
                { field: 'age', title: 'app.body.age' }
            ],
            data: [
                { id: 10001, name: 'Test1', role: 'Develop', sex: 'Man', age: 28, address: 'test abc' },
                { id: 10002, name: 'Test2', role: 'Test', sex: 'Women', age: 22, address: 'Guangzhou' },
                { id: 10003, name: 'Test3', role: 'PM', sex: 'Man', age: 32, address: 'Shanghai' },
                { id: 10004, name: 'Test4', role: 'Designer', sex: 'Women', age: 24, address: 'Shanghai' }
            ]
        };
        return {
            gridOptions
        };
    }
};
</script>
```

### 4. CDN 场景

通过第三方开放的 CDN（unpkg 或 cdn.jsdelivr.net）获取语言包资源并在页面上引入即可；不建议将不受信任的第三方 CDN 用于正式环境，如确实需要使用第三方 CDN 链接记得锁定版本号。ESM 工程内引用语言包的路径为 `vxe-pc-ui/lib/language/<locale>`。

## API

| 方法 | 说明 |
| --- | --- |
| VxeUI.setI18n(locale, lang) | 注册语言包，locale 如 `zh-CN`、`en-US` |
| VxeUI.setLanguage(locale) | 切换指定语言 |
| VxeUI.getLanguage() | 获取当前使用的语言 |
| VxeUI.setConfig({ i18n }) | 自定义国际化回调 `(key, args) => string`，翻译组件内置提示语 |
| VxeUI.setConfig({ translate }) | 自定义字段翻译 `(key, args) => string`，翻译组件中特定字段（列标题等） |
