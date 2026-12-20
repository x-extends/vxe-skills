---
name: guide-config
description: vxe-pc-ui 3.x 全局参数与样式设置。覆盖 VxeUI.setConfig 全局默认参数（含各组件默认值）、全局公共参数（size/zIndex/version/useScrollbar）、主题切换（setTheme 与三种 CSS 变量修改方式）、虚拟滚动条（全局与局部）、z-index 层级设置（dom-zindex）。当用户要求调整全局参数、切换主题、配置滚动条或处理 z-index 遮挡时使用。
---

# vxe 全局参数与样式设置（setConfig / 主题 / 滚动条 / z-index）

命名约定与易混点：

- `VxeUI.setConfig({...})` 给组件设置全局默认参数，组件自身属性优先于全局默认；setConfig 的键一律 camelCase（如组件名 `datePicker`、嵌套配置 `shortcutConfig`），与模板属性的 kebab-case 不同。
- 全局公共参数：`size`（全局尺寸）、`zIndex`（全局 z-index 起始值）、`version`（全局版本号，用于重置数据缓存类功能）、`useScrollbar`（全局启用虚拟滚动条）。
- z-index 有两套机制：`setConfig({ zIndex })` 设起始值；更推荐用第三方 `dom-zindex` 库共享 z-index，多个组件库的弹窗/表格混用时用 `domZIndex.setCurrent(xxx)` 即可互相兼容。
- `VxeUI.setTheme('light'|'dark')` 只切换两种内置主题；改颜色需修改 CSS 变量（见下文三种方式）。

## 最小示例

```javascript
import { VxeUI } from 'vxe-pc-ui'
// VxeUI 是 Vxe 库通用全局实例

// 给组件设置全局默认参数
VxeUI.setConfig({
  // size: null, // 全局尺寸
  // zIndex: 999, // 全局 z-index 起始值
  // version: 1, // 全局版本号
  // useScrollbar: false // 全局启用虚拟滚动条
})
```

## 关键用法模式

### 1. 全局公共参数

`size`、`zIndex`、`version`、`useScrollbar` 为全局级参数，直接放在 setConfig 顶层（官方示例注释原文）：

```javascript
VxeUI.setConfig({
  // size: null, // 全局尺寸
  // zIndex: 999, // 全局 zIndex 起始值，如果项目的的 z-index 样式值过大时就需要跟随设置更大，避免被遮挡；新版本可以使用 dom-zindex 共享配置
  // version: 1, // 全局版本号，对于某些带数据缓存的功能有用到，上升版本号可以用于重置数据
  // useScrollbar: false,  // 全局启用虚拟滚动条
})
```

### 2. 各组件默认参数

官方示例为单个 setConfig 块按组件列出全部配置键（多数为空对象，带值的是官方默认配置），键为 camelCase，按需取用改写：

```javascript
import { VxeUI } from 'vxe-pc-ui'
// VxeUI 是 Vxe 库通用全局实例

VxeUI.setConfig({
  // size: null, // 全局尺寸
  // zIndex: 999, // 全局 zIndex 起始值，如果项目的的 z-index 样式值过大时就需要跟随设置更大，避免被遮挡；新版本可以使用 dom-zindex 共享配置
  // version: 1, // 全局版本号，对于某些带数据缓存的功能有用到，上升版本号可以用于重置数据
  // useScrollbar: false,  // 全局启用虚拟滚动条

  alert: {},
  anchor: {},
  anchorLink: {},
  avatar: {},
  backtop: {
    showIcon: true,
    showContent: true,
    showTop: true,
    showBottom: true,
    shadow: true,
    threshold: 20
  },
  badge: {},
  breadcrumb: {
    separator: '/'
  },
  breadcrumbItem: {},
  button: {
    trigger: 'hover',
    // destroyOnClose: false,
    prefixTooltip: {
      enterable: true
    },
    suffixTooltip: {
      enterable: true
    },
    showDropdownIcon: true
  },
  buttonGroup: {},
  calendar: {
    minDate: new Date(1900, 0, 1),
    maxDate: new Date(2100, 0, 1),
    startDay: 1,
    selectDay: 1
  },
  card: {
    border: true,
    padding: true
  },
  carousel: {
    height: 200,
    loop: true,
    interval: 5000
  },
  carouselItem: {},
  cascader: {
    showFullLabel: true,
    treeConfig: {
      showIcon: true
    },
    filterConfig: {
      autoExpandMode: 'first'
    }
  },
  checkbox: {},
  checkboxButton: {},
  checkboxGroup: {},
  col: {},
  collapse: {
    padding: true,
    expandConfig: {
      showIcon: true
    }
  },
  collapsePane: {},
  contextMenu: {
    autoLocate: true
  },
  countdown: {},
  colorPicker: {
    type: 'rgb',
    clearable: true,
    showAlpha: true,
    clickToCopy: true,
    showColorExtractor: true,
    showQuick: true
  },
  datePanel: {
    // parseFormat: 'yyyy-MM-dd HH:mm:ss.SSS',
    // labelFormat: '',
    // valueFormat: '',
    startDate: new Date(1900, 0, 1),
    endDate: new Date(2100, 0, 1),
    startDay: 1,
    selectDay: 1
  },
  datePicker: {
    // size: null,
    // transfer: false,
    startDate: new Date(1900, 0, 1),
    endDate: new Date(2100, 0, 1),
    shortcutConfig: {
      // position: 'left',
      align: 'left',
      mode: 'text',
      autoClose: true
    },
    startDay: 1,
    selectDay: 1,
    autoClose: true,
    showClearButton: null,
    showConfirmButton: null
  },
  dateRangePicker: {
    // size: null,
    // transfer: false,
    shortcutConfig: {
      // position: 'left',
      align: 'left',
      mode: 'text',
      autoClose: true
    },
    startDay: 1,
    selectDay: 1,
    separator: ' ~ ',
    autoClose: true,
    showClearButton: null,
    showConfirmButton: null
  },
  divider: {},
  drawer: {
    // size: null,
    // useHtml: false,
    minWidth: 40,
    minHeight: 40,
    position: 'right',
    showHeader: true,
    // showTitleBackground: false,
    border: true,
    lockView: true,
    mask: true,
    showTitleOverflow: true,
    showClose: true,
    padding: true,
    // destroyOnClose: false,
    cancelClosable: true,
    confirmClosable: true
  },
  empty: {},
  form: {
    // preventSubmit: false,
    // size: null,
    // colon: false,
    validConfig: {
      showErrorMessage: true,
      autoPos: true,
      theme: 'beautify'
    },
    tooltipConfig: {
      enterable: true
    },
    titleAsterisk: true,
    titleOverflow: false,
    padding: true
  },
  formDesign: {
    height: 400,
    showHeader: true,
    showPc: true
  },
  formGather: {},
  formGroup: {},
  formItem: {},
  formView: {},
  icon: {},
  iconPicker: {
    popupConfig: {
      // chunkSize: 4
    }
  },
  image: {
    draggable: null,
    showPreview: true,
    showPrintButton: true
  },
  imageGroup: {
    showPreview: true,
    showPrintButton: true
  },
  imagePreview: {
    showPrintButton: true,
    maskClosable: true
  },
  input: {
    // size: null,
    // transfer: false
    // parseFormat: 'yyyy-MM-dd HH:mm:ss.SSS',
    // labelFormat: '',
    // valueFormat: '',
    startDate: new Date(1900, 0, 1),
    endDate: new Date(2100, 0, 1),
    startDay: 1,
    selectDay: 1,
    digits: 2,
    controls: true
  },
  layoutAside: {
    scrollbarConfig: {
      yConfig: {
        autoHide: true
      }
    }
  },
  layoutBody: {
    backtopConfig: {}
  },
  layoutContainer: {},
  layoutFooter: {},
  layoutHeader: {},
  link: {
    underline: true
  },
  listDesign: {
    height: 400,
    showPc: true
  },
  listView: {},
  list: {
    // size: null,
    rowConfig: {
      contentField: 'label'
    },
    dragConfig: {
      showIcon: true,
      animation: true,
      showGuidesStatus: true,
      showDragTip: true
    },
    virtualYConfig: {
      enabled: true,
      gt: 100
      // oSize: 0
    }
  },
  loading: {
    showIcon: true,
    showText: true
  },
  menu: {},
  modal: {
    // size: null,
    top: 16,
    showHeader: true,
    // showTitleBackground: false,
    border: true,
    // useHtml: false,
    // width: null,
    // height: null,
    minWidth: 340,
    minHeight: 140,
    lockView: true,
    mask: true,
    duration: 3000,
    marginSize: 0,
    dblclickZoom: true,
    showTitleOverflow: true,
    animat: true,
    showClose: true,
    padding: true,
    draggable: true,
    showConfirmButton: null,
    cancelClosable: true,
    confirmClosable: true,
    zoomConfig: {
      minimizeMaxSize: 10,
      minimizeVerticalOffset: {
        top: -24,
        left: 0
      },
      minimizeHorizontalOffset: {
        top: 0,
        left: 32
      }
    },
    // destroyOnClose: false,
    // remember: false,
    // storage: false,
    storageKey: 'VXE_MODAL_POSITION'
  },
  noticeBar: {},
  numberInput: {
    // size: null,
    // transfer: false
    digits: 2,
    autoFill: true,
    negative: true,
    controlConfig: {
      enabled: true,
      layout: 'right',
      showButton: true,
      isWheel: true,
      isArrow: true
    },
    tooltipConfig: {
      minWidth: 60,
      enterable: true,
      enterDelay: 0
    }
  },
  optgroup: {},
  option: {},
  pager: {
    pageSizePlacement: 'top'
    // size: null,
    // autoHidden: false,
    // perfect: true,
    // pageSize: 10,
    // pagerCount: 7,
    // pageSizes: [10, 15, 20, 50, 100],
    // layouts: ['PrevJump', 'PrevPage', 'Jump', 'PageCount', 'NextPage', 'NextJump', 'Sizes', 'Total']
  },
  print: {
    pageStyle: {}
  },
  passwordInput: {
    controls: true
  },
  printPageBreak: {},
  pulldown: {
    // destroyOnClose: false
  },
  radio: {
    strict: true
  },
  radioButton: {
    strict: true
  },
  radioGroup: {
    strict: true
  },
  rate: {},
  result: {},
  row: {},
  scrollbar: {
    autoResize: true,
    xConfig: {
      // visible: 'visible'
    },
    yConfig: {
      // visible: 'visible'
    }
  },
  segmented: {},
  select: {
    emptyValue: null,
    multiCharOverflow: 8,
    radioConfig: {
      showIcon: true,
      trigger: 'option'
    },
    checkboxConfig: {
      showIcon: true,
      trigger: 'option'
    },
    remoteConfig: {
      enabled: true,
      autoLoad: true
    },
    virtualYConfig: {
      enabled: true,
      gt: 50,
      oSize: 2
    }
  },
  splitter: {
    resize: true,
    itemConfig: {
      minWidth: 40,
      minHeight: 40
    },
    resizeConfig: {
      // immediate: false,
      showTip: true
    },
    actionConfig: {
      autoHideButton: true
    }
  },
  splitterPanel: {},
  slider: {
    max: 100,
    min: 0,
    tooltipConfig: {
      enterDelay: 0
    }
  },
  space: {},
  steps: {},
  switch: {},
  tabPane: {},
  tableSelect: {
    remoteConfig: {
      enabled: true,
      autoLoad: true
    },
    gridConfig: {
      showOverflow: true,
      showHeaderOverflow: true,
      showFooterOverflow: true,
      rowConfig: {
        isHover: true
      },
      virtualXConfig: {
        enabled: true,
        gt: 0
      },
      virtualYConfig: {
        enabled: true,
        gt: 0
      }
    }
  },
  tableTransfer: {},
  tabs: {
    // destroyOnClose: false
  },
  tag: {},
  textEllipsis: {
    underline: true
  },
  text: {
    copyConfig: {
      showMessage: true
    }
  },
  textarea: {
    resize: 'none'
  },
  timeline: {},
  timelineItem: {},
  tip: {},
  tooltip: {
    // size: null,
    // enterable: false,
    trigger: 'hover',
    theme: 'dark',
    enterDelay: 500,
    leaveDelay: 300,
    isArrow: true,
    defaultPlacement: 'top'
  },
  transfer: {},
  tree: {
    // autoResize: false,
    // indent: 20,
    minHeight: 60,
    showOverflow: true,
    lineConfig: {
      showRootLine: true
    },
    radioConfig: {
      strict: true
    },
    tooltipConfig: {
      mode: 'tooltip',
      enterable: true,
      leaveDelay: 300
    },
    dragConfig: {
      showIcon: true,
      animation: true,
      showGuidesStatus: true,
      showDragTip: true
    },
    virtualYConfig: {
      enabled: true,
      gt: 50,
      oSize: 2
    }
  },
  treeSelect: {
    // separator: '/',
    virtualYConfig: {
      enabled: true,
      gt: 0,
      oSize: 2
    },
    remoteConfig: {
      enabled: true,
      autoLoad: true
    },
    treeConfig: {
      maxHeight: 300,
      radioConfig: {},
      checkboxConfig: {},
      filterConfig: {
        autoExpandAll: true
      }
    }
  },
  upload: {
    mode: 'all',
    imageTypes: ['jpg', 'jpeg', 'png', 'gif'],
    showList: true,
    showUploadButton: true,
    showButtonText: true,
    showRemoveButton: true,
    showButtonIcon: true,
    showPreview: true,
    dragToUpload: true,
    // imageConfig: {},
    showLimitSize: true,
    showLimitCount: true,
    autoSubmit: true,
    // urlArgs: false,
    maxSimultaneousUploads: 5,
    previewImageConfig: {}
  },
  watermark: {
    rotate: -30,
    gap: [100, 100]
  },

  table: {
    fit: true,
    showHeader: true,
    animat: true,
    delayHover: 250,
    autoResize: true,
    // minHeight: null,
    // keepSource: false,
    // showOverflow: null,
    // showHeaderOverflow: null,
    // showFooterOverflow: null,
    // resizeInterval: 500,
    // size: null,
    // zIndex: null,
    // stripe: false,
    // border: false,
    // round: false,
    // emptyText: '暂无数据',
    // emptyRender: {
    //   name: ''
    // },
    // rowConfig: {
    //   keyField: '_X_ROW_KEY' // 行数据的唯一主键字段名
    // },
    resizeConfig: {
      // refreshDelay: 20
    },
    resizableConfig: {
      dragMode: 'auto',
      showDragTip: true,
      isSyncAutoHeight: true,
      isSyncAutoWidth: true,
      minHeight: 18
    },
    currentRowConfig: {
      strict: true
    },
    currentColumnConfig: {
      strict: true
    },
    radioConfig: {
      // trigger: 'default'
      strict: true
    },
    rowDragConfig: {
      showIcon: true,
      animation: true,
      showGuidesStatus: true,
      showDragTip: true
    },
    columnDragConfig: {
      showIcon: true,
      animation: true,
      showGuidesStatus: true,
      showDragTip: true
    },
    checkboxConfig: {
      // trigger: 'default',
      strict: true
    },
    tooltipConfig: {
      mode: 'tooltip',
      enterable: true,
      defaultPlacement: 'top'
    },
    headerTooltipConfig: {
      mode: 'tooltip',
      enterable: true
    },
    footerTooltipConfig: {
      mode: 'tooltip',
      enterable: true
    },
    validConfig: {
      showErrorMessage: true,
      autoClear: true,
      autoPos: true,
      message: 'inline',
      msgMode: 'single',
      theme: 'beautify'
    },
    columnConfig: {
      autoOptions: {
        isCalcHeader: true,
        isCalcBody: true,
        isCalcFooter: true
      },
      maxFixedSize: 4
    },
    cellConfig: {
      padding: true
    },
    headerCellConfig: {
      height: 'unset'
    },
    footerCellConfig: {
      height: 'unset'
    },
    menuConfig: {
      // visibleMethod () {},
      // transfer: false,
      destroyOnClose: true
    },
    customConfig: {
      // enabled: false,
      storeDriver: 'localStorage',
      allowVisible: true,
      allowResizable: true,
      allowFixed: true,
      allowSort: true,
      allowAlign: true,
      showSortDragButton: true,
      showFooter: true,
      placement: 'top-right',
      //  storage: false,
      storeOptions: {
        visible: true,
        resizable: true,
        sort: true,
        fixed: true,
        align: true,
        headerAlign: true,
        footerAlign: true,
        aggFunc: true
      },
      // autoAggGroupValues: false,
      //  checkMethod () {},
      modalOptions: {
        showMaximize: true,
        mask: true,
        lockView: true,
        resize: true,
        escClosable: true
      },
      drawerOptions: {
        mask: true,
        lockView: true,
        escClosable: true,
        resize: true
      }
    },
    sortConfig: {
      // remote: false,
      // trigger: 'default',
      // orders: ['asc', 'desc', null],
      // sortMethod: null,
      showIcon: true,
      allowClear: true,
      allowBtn: true,
      iconLayout: 'vertical'
    },
    filterConfig: {
      // remote: false,
      // filterMethod: null,
      // isEvery: false,
      // transfer: false,
      destroyOnClose: true,
      multiple: true,
      showIcon: true,
      maxHeight: 320
    },
    floatingFilterConfig: {
      // enabled: false
    },
    aggregateConfig: {
      padding: true,
      placement: 'left',
      rowField: 'id',
      parentField: '_X_ROW_PARENT_KEY',
      childrenField: '_X_ROW_CHILDREN',
      mapChildrenField: '_X_ROW_CHILD_LIST',
      showIcon: true,
      maxGroupSize: 4,
      showAggFuncTitle: true
    },
    treeConfig: {
      padding: true,
      rowField: 'id',
      parentField: 'parentId',
      childrenField: 'children',
      hasChildField: 'hasChild',
      mapChildrenField: '_X_ROW_CHILD',
      // indent: 20,
      showIcon: true,
      // lineType: 'dashed',
      showRootLine: true
    },
    expandConfig: {
      // trigger: 'default',
      showIcon: true,
      mode: 'fixed'
    },
    editConfig: {
      // mode: 'cell',
      // cache: true,
      showIcon: true,
      showAsterisk: true,
      autoFocus: true,
      isReuseKeep: true
    },
    importConfig: {
      _typeMaps: {
        csv: 1,
        html: 1,
        xml: 1,
        txt: 1
      }
    },
    exportConfig: {
      _typeMaps: {
        csv: 1,
        html: 1,
        xml: 1,
        txt: 1
      }
    },
    printConfig: {},
    mouseConfig: {
      extension: true
    },
    keyboardConfig: {
      isAll: true,
      isEsc: true
    },
    areaConfig: {
      autoClear: true,
      overlapMode: 'stack',
      selectCellByHeader: true,
      selectCellByBody: true,
      extendDirection: {
        top: true,
        left: true,
        bottom: true,
        right: true
      }
    },
    clipConfig: {
      isCopy: true,
      isCut: true,
      isPaste: true
    },
    fnrConfig: {
      isFind: true,
      isReplace: true
    },
    virtualXConfig: {
      // enabled: false,
      gt: 24,
      preSize: 1,
      oSize: 0
    },
    virtualYConfig: {
      // enabled: false,
      // mode: 'wheel',
      gt: 100,
      preSize: 1,
      oSize: 0
    },
    scrollbarConfig: {
      // xConfig: {
      //   // position: 'bottom',
      //   // visible: true
      // },
      // yConfig: {
      //   // position: 'right',
      //   // visible: true
      // }
    },
    undoRedoHistoryConfig: {
      stackSize: 50
    }
  },
  grid: {
    // size: null,
    // zoomConfig: {
    //   escRestore: true
    // },
    formConfig: {
      enabled: true
    },
    pagerConfig: {
      enabled: true
      // perfect: false
    },
    toolbarConfig: {
      enabled: true
      // perfect: false
    },
    proxyConfig: {
      enabled: true,
      autoLoad: true,
      showLoading: true,
      showResponseMsg: true,
      showActionMsg: true,
      response: {
        list: 'list',
        result: 'result',
        total: 'page.total',
        footerData: 'footerData',
        message: 'message'
      }
      // beforeItem: null,
      // beforeColumn: null,
      // beforeQuery: null,
      // afterQuery: null,
      // beforeDelete: null,
      // afterDelete: null,
      // beforeSave: null,
      // afterSave: null
    }
  },
  toolbar: {
    // size: null,
    // import: {
    //   mode: 'covering'
    // },
    // export: {
    //   types: ['csv', 'html', 'xml', 'txt']
    // },
    // buttons: []
  },

  gantt: {
    // size: null,
    // zoomConfig: {
    //   escRestore: true
    // },
    formConfig: {
      enabled: true
    },
    pagerConfig: {
      enabled: true
      // perfect: false
    },
    toolbarConfig: {
      enabled: true
      // perfect: false
    },
    proxyConfig: {
      enabled: true,
      autoLoad: true,
      showLoading: true,
      showResponseMsg: true,
      showActionMsg: true,
      response: {
        list: null,
        result: 'result',
        total: 'page.total',
        message: 'message'
      }
      // beforeItem: null,
      // beforeColumn: null,
      // beforeQuery: null,
      // afterQuery: null,
      // beforeDelete: null,
      // afterDelete: null,
      // beforeSave: null,
      // afterSave: null
    },
    taskBarTooltipConfig: {
      enterable: true
    },
    taskLinkConfig: {
      enabled: true,
      isHover: true,
      showArrow: true
    },
    taskViewScaleConfig: {
      year: {
        valueFormat: ymdFormat
      },
      quarter: {
        valueFormat: ymdFormat
      },
      month: {
        valueFormat: ymdFormat
      },
      week: {
        startDay: 1,
        valueFormat: ymdFormat
      },
      day: {
        valueFormat: ymdFormat
      },
      date: {
        valueFormat: ymdFormat
      },
      hour: {
        valueFormat: ymdhmsFormat
      },
      minute: {
        valueFormat: ymdhmsFormat
      },
      second: {
        valueFormat: ymdhmsFormat
      }
    },
    taskViewConfig: {
      showNowLine: true,
      gridding: {
        leftSpacing: 1,
        rightSpacing: 1
      }
    },
    taskSplitConfig: {
      enabled: true,
      resize: true,
      autoHideCollapseButton: true,
      showCollapseTableButton: true,
      showCollapseTaskButton: true
    },
    taskBarSubviewConfig: {
      // showOverview: false
    },
    taskBarMoveConfig: {
      isLimitByLink: true
    },
    taskBarResizeConfig: {
      minWidthSize: 0.5,
      isLimitByLink: true
    },
    taskBarMoveTooltipConfig: {
      enterable: true,
      enterDelay: 0
    },
    taskBarResizeTooltipConfig: {
      enterable: true,
      enterDelay: 0
    }
  }
})
```

### 3. 主题切换

默认支持 light 和 dark 两种主题，调用 `VxeUI.setTheme` 切换：

```javascript
import { VxeUI } from 'vxe-pc-ui'
// VxeUI 是 Vxe 库通用全局实例

// 切换为默认主题
// VxeUI.setTheme('light')

// 切换为暗黑主题
VxeUI.setTheme('dark')
```

修改内置主题颜色（推荐），改内置主题 CSS 变量：

```scss
// 默认主题
html[data-vxe-ui-theme="light"] {
  // 字体颜色
  --vxe-ui-font-color: #606266;
  // 主题颜色
  --vxe-ui-font-primary-color: #409eff;

  // 活动颜色
  --vxe-ui-font-primary-tinge-color: #d4d5d7;
  // 松开颜色
  --vxe-ui-font-primary-lighten-color: #797b80;
  // 按下颜色
  --vxe-ui-font-primary-darken-color: #47494c;
  // 禁用颜色
  --vxe-ui-font-primary-disabled-color: #BFBFBF;
}
// 暗黑主题
html[data-vxe-ui-theme="dark"] {
  --vxe-ui-font-color: #a0a3a7;
  --vxe-ui-font-primary-color: #409eff;

  --vxe-ui-font-primary-tinge-color: #33353b;
  --vxe-ui-font-primary-lighten-color: #797b80;
  --vxe-ui-font-primary-darken-color: #47494c;
  --vxe-ui-font-primary-disabled-color: #464646;
}
```

自定义主题：给 html 加 class（如 `my-theme`），修改 CSS 变量：

```scss
// 给 html 加对应的 class 就可以生效，例如 my-theme，然后修改css变量
html.my-theme {
  --vxe-ui-font-color: #999999,
  --vxe-ui-font-primary-color: #ff0000;
}
```

自定义全局 scss 变量（通过 `@use ... with` 覆盖变量后引入）：

```scss
@use 'vxe-pc-ui/styles/variable.scss' as vxe_ui_variable with (
  $vxe-ui-font-color: #999999,
  $vxe-ui-font-primary-color: #ff0000
);
@use 'vxe-pc-ui/styles/all.scss' as vxe_ui_all;
```

### 4. 虚拟滚动条

默认使用原生滚动条，可全局设置为虚拟滚动条：

```javascript
import { VxeUI } from 'vxe-pc-ui'
// VxeUI 是 Vxe 库通用全局实例

VxeUI.setConfig({
  useScrollbar: true  // 全局启用虚拟滚动条
})
```

局部切换：虚拟滚动条默认继承上下文，给父组件加 `use-scrollbar` 即可作用于所有子孙组件：

```html
<vxe-layout-container use-scrollbar>
  <vxe-layout-container vertical>
    <vxe-layout-header fixed>
      <div>头部</div>
    </vxe-layout-header>
    <vxe-layout-body show-backtop>
      <div>内容</div>
    </vxe-layout-body>
  </vxe-layout-container>
</vxe-layout-container>
```

### 5. z-index

全局 z-index 默认起始是 999，项目 z-index 样式值过大时需设置更大避免被遮挡。使用 `dom-zindex` 设置，更加方便快捷；Vxe 组件使用 dom-zindex 规范共享 z-index，多个组件库共用场景（如第三方组件弹窗与表格）动态 `domZIndex.setCurrent(xxx)` 即可互相兼容：

```javascript
import domZIndex from 'dom-zindex'

// 获取页面中最大的 z-index
// domZIndex.getMax()

// 设置当前 z-index 起始值
domZIndex.setCurrent(1000)

// 获取当前 z-index 值
// domZIndex.getCurrent() // 1000

// 计算下一个并返回计算后的 z-index 值
// domZIndex.getNext() // 1001
```

## API

| 方法 | 说明 |
| --- | --- |
| VxeUI.setConfig(config) | 设置全局默认参数；键为 camelCase，公共参数 size/zIndex/version/useScrollbar 与各组件配置（如 datePicker、button） |
| VxeUI.setTheme(theme) | 切换内置主题，取值 `light`、`dark` |

dom-zindex 为第三方库（npm 包 `dom-zindex`，非 vxe 内置），API：`setCurrent(value)` 设置当前 z-index 起始值、`getCurrent()` 获取当前值、`getNext()` 计算并返回下一个值、`getMax()` 获取页面中最大的 z-index。
