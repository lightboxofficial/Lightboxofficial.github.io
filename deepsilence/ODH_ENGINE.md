# OriginalDeepsilenceHeart (ODH) · 窗口引擎完整技术文档

> 引擎版本：v1.0.0 · 文档修订：2026-11-19
> 适用对象：希望理解、使用、扩展或二次开发 ODH 窗口引擎的开发者。
> 阅读目标：读完本文后，你应当能独立为 ODH 添加指令、事件与窗口，并理解从「双击 index.html」到「窗口渲染完毕」的完整链路。

---

## 目录

1. [概述与设计理念](#1-概述与设计理念)
2. [目录结构](#2-目录结构)
3. [启动流程：从双击到窗口出现](#3-启动流程从双击到窗口出现)
4. [三件套数据格式](#4-三件套数据格式)
   - 4.1 [commands.json — 指令集](#41-commandsjson--指令集)
   - 4.2 [events.json — 事件定义](#42-eventsjson--事件定义)
   - 4.3 [layouts/\*.json — 窗口排版](#43-layoutsjson--窗口排版)
5. [指令系统](#5-指令系统)
   - 5.1 [指令文本语法](#51-指令文本语法)
   - 5.2 [解析与执行全链路](#52-解析与执行全链路)
   - 5.3 [参数解析 parseCallArgs](#53-参数解析-parsecallargs)
   - 5.4 [内置指令 builtins 详解](#54-内置指令-builtins-详解)
   - 5.5 [自定义指令 run 字段](#55-自定义指令-run-字段)
6. [事件系统](#6-事件系统)
7. [窗口系统 LBWindow](#7-窗口系统-lbwindow)
   - 7.1 [窗口对象模型](#71-窗口对象模型)
   - 7.2 [normalizeLayout 规范化](#72-normalizelayout-规范化)
   - 7.3 [窗口状态与持久化](#73-窗口状态与持久化)
   - 7.4 [侧边栏页面 setPage](#74-侧边栏页面-setpage)
   - 7.5 [拖拽 / 缩放 / 最大化 / 最小化](#75-拖拽--缩放--最大化--最小化)
   - 7.6 [属性浮窗](#76-属性浮窗)
   - 7.7 [iframe 内容层](#77-iframe-内容层)
   - 7.8 [全屏图层模式](#78-全屏图层模式)
8. [桌面 UI](#8-桌面-ui)
9. [资源加载：Sources 与 mirror.js](#9-资源加载sources-与-mirrorjs)
10. [对外 API](#10-对外-api)
11. [CSS 变量与主题](#11-css-变量与主题)
12. [开发指南](#12-开发指南)
13. [常见问题与排错](#13-常见问题与排错)

---

## 1. 概述与设计理念

**OriginalDeepsilenceHeart（ODH）** 是一个运行在浏览器里的「窗口引擎」。它把一个网页变成桌面环境：可以打开多个带标题栏的窗口，窗口里渲染 HTML/CSS/JS，窗口之间可以通过**指令**互相驱动。

### 1.1 核心设计：三件套分离

ODH 把所有可配置内容拆成三类 JSON 文件，彻底分离「能力」「流程」「界面」：

| 文件 | 职责 | 谁来读 |
|------|------|--------|
| `events/commands.json` | **指令集**：定义引擎「能做什么」。每条指令声明名称、参数、实现。 | `Kernel.loadCommands()` |
| `events/events.json` | **事件定义**：把若干指令串成一段可复用的流程。`root` 事件是启动入口，其余事件可在 HTML 里用 `parent.ODH.runEvent('事件名')` 触发。 | `Kernel.loadEvents()` + `Kernel.runEvent()` |
| `layouts/*.json` | **窗口排版**：一个窗口长什么样（标题、图标、尺寸、侧边栏页面、内嵌 HTML）。 | `Kernel.loadLayout()` |

这样的好处：
- **能力与内容解耦**：引擎只负责执行指令，业务全写在 JSON 里。
- **事件可复用**：同一段指令序列可以被多个窗口、多个按钮复用。
- **纯数据驱动**：没有任何 DSL 标记语言，窗口内容就是原生 HTML/CSS/JS。

### 1.2 技术栈

- **纯原生 JavaScript**（ES5 兼容，IIFE 封装，不依赖任何框架）
- **原生 CSS**（CSS 变量驱动主题，毛玻璃 `backdrop-filter`）
- **JSON** 作为唯一配置格式
- **iframe + srcdoc** 承载窗口内容（提供样式隔离）
- **localStorage** 持久化窗口位置/尺寸/外观与壁纸

### 1.3 一句话理解运行模型

```
启动 → 读 commands.json（我能做什么，当前 13 条指令）
     → 读 events.json（启动时该做什么，当前 17 个事件）
     → 执行 root 事件（当前为空数组，所以启动后不自动开窗）
     → 桌面就绪，dock 应用图标点击 → runEvent('openDesktop') 等
     → runEvent 内部执行 window(desktop)
     → 读 layouts/desktop.json（窗口长什么样）
     → 渲染全屏桌面图层
用户点击窗口内按钮 → parent.ODH.runEvent('xxx') → 执行对应指令序列
```

> 注意：当前 `root` 是空数组，引擎启动后桌面为空白，需要用户从 dock 的应用图标打开「应用桌面」等窗口。若希望启动即开窗，把 `root` 改成 `["window(desktop)"]` 即可。

---

## 2. 目录结构

```
deepsilence/
├── index.html              # 桌面外壳：启动器、壁纸面板、日志面板、dock、toast / notif / dialog 容器
├── engine.css              # 引擎全部样式（窗口、UI、动画、CSS 变量）
├── engine.js               # 引擎本体（IIFE，暴露 window.ODH）
├── mirror.js               # file:// 离线镜像（三件套的内联副本，自动生成）
├── events/
│   ├── commands.json       # 指令集定义（13 条指令）
│   └── events.json         # 事件定义（17 个事件，含 root）
└── layouts/
    ├── desktop.json        # 应用桌面（fullscreen 全屏图层）
    ├── test.json           # 测试窗口（指令/事件演示）
    └── welcome.json        # 欢迎窗口（多页侧边栏）
```

**关键约束**：
- `index.html` 必须先加载 `mirror.js`，再加载 `engine.js`。
- `mirror.js` 仅在 `file://` 协议下生效；`http(s)` 下引擎直接读真实文件。
- 任何对三件套 JSON 的修改都需要重新生成 `mirror.js`（见 [9.3 节](#93-重新生成-mirrorjs)）。

---

## 3. 启动流程：从双击到窗口出现

以 `file://` 双击 `index.html` 为例，完整时序如下：

```
[浏览器] 加载 index.html
  ↓ 解析 <head>
加载 engine.css
  ↓ 解析 <body>
创建桌面 DOM（启动器 / 壁纸面板 / 日志面板 / dock / toasts / notifs / dialog 容器）
  ↓
加载 mirror.js → window.ODH_MIRROR = { "layouts/*.json": "...", "events/*.json": "..." }
  ↓
加载 engine.js → IIFE 执行
  ├─ 定义工具函数（num / clamp / px / escapeHtml / readStore / writeStore 等）
  ├─ 定义 Sources（资源加载器）
  ├─ 定义 parseCallArgs / parseLiteral / parseCommandText（指令解析）
  ├─ 定义 normalizeLayout（排版规范化）
  ├─ 定义 buildFrameDoc（iframe 文档构造）
  ├─ 定义 LBWindow 类（窗口）
  ├─ 定义 Kernel 对象（内核：指令、事件、窗口注册表）
  ├─ 定义 UI 对象（桌面 UI）
  ├─ 暴露 window.ODH = Kernel
  └─ DOMContentLoaded → Kernel.boot()
       ├─ Sources.registerInline(window.ODH_MIRROR)   // 注册离线镜像
       ├─ UI.bind()                                     // 绑定桌面交互 + 生成 dock 应用图标
       ├─ 读 localStorage 壁纸 / 加载 Bing 每日壁纸
       ├─ loadCommands('events/commands.json')          // 注册 13 条指令
       ├─ loadEvents('events/events.json')              // 注册 17 个事件
       ├─ runEvent('root')                              // 当前 root 为空数组 → 执行 0 条
       └─ UI.status('v1.0.0 · 13 指令 · 执行 0 条')
[用户看到] 空桌面 + 左上角启动器 + 底部 dock 应用图标
[用户点击 dock「应用桌面」] → runEvent('openDesktop') → window(desktop) → 全屏桌面图层
```

**两个关键点**：
1. `boot()` 是严格串行的 Promise 链：指令集 → 事件 → root 事件。任何一步失败都会进入 `.catch`，状态栏显示「启动失败」并弹出错误 toast。
2. `runEvent('root')` 是启动的「主程序」。你想让引擎启动时做什么，就改 `events.json` 里的 `root` 数组。

---

## 4. 三件套数据格式

### 4.1 commands.json — 指令集

```json
{
  "id": "commands.json",
  "name": "ODH 指令集",
  "version": 1,
  "about": "定义有哪些指令可用。",
  "instructions": {
    "指令名": {
      "desc": "一句话说明",
      "args": ["参数1", "参数2"],
      "builtin": "内置实现名",
      "run": "可选的自定义 JS 代码字符串"
    }
  }
}
```

#### 字段说明

| 字段 | 必填 | 说明 |
|------|------|------|
| `id` | 否 | 指令集标识，用于日志显示 |
| `name` / `about` | 否 | 人类可读说明，不参与执行 |
| `instructions` | 是 | 指令字典，key 是指令名 |
| `desc` | 否 | 指令描述，仅文档用途 |
| `args` | 是 | 参数名数组。决定位置参数如何映射到命名参数 |
| `builtin` | 二选一 | 指向 `Kernel.builtins` 里的内置实现名 |
| `run` | 二选一 | 一段 JS 代码字符串，用 `new Function('args','kernel','source', run)` 执行 |

**实现优先级**：`run` 优先于 `builtin`。两者都没填则执行时报错「指令 xxx() 没有可执行的实现」。

#### 指令名规则

- 必须以字母、`_` 或 `$` 开头，后续可含字母、数字、`_`、`$`。
- 调用时形如 `指令名(参数)`，括号可省略（无参数时）。

#### 当前已注册的 13 条指令

`window`、`close`、`minimize`、`maximize`、`focus`、`page`、`set`、`notify`、`log`、`exec`、`setwall`、`dialog`、`notif`。

### 4.2 events.json — 事件定义

```json
{
  "id": "events.json",
  "name": "ODH 事件定义",
  "about": "每个事件是一段指令序列。",
  "events": {
    "root": [],
    "openDesktop": ["window(desktop)"],
    "openTestWindow": ["window(test)"],
    "openWelcome": ["window(welcome)"],
    "openSettings": ["notif('「系统设置」功能开发中，敬请期待', 'info', '系统设置')"],
    "dialogInfo": ["dialog('这是一条普通提示信息。', 'info', '提示')"],
    "notifOk": ["notif('文件保存成功', 'ok', '操作成功')"],
    "notifyDemo": ["notify('来自 events.json 事件的通知')"],
    "resetWallpaper": ["setwall()"]
  }
}
```

#### 字段说明

| 字段 | 说明 |
|------|------|
| `events` | 事件字典，key 是事件名 |
| 事件值 | 必须是**字符串数组**，每个元素是一条指令文本 |

**`root` 事件的特殊性**：引擎启动时自动执行 `runEvent('root')`。当前 `root` 是空数组，所以启动后桌面为空；没有 `root` 事件同样不会自动开窗。

**事件值的两种形态**：
- 数组（推荐）：`["window(welcome)", "notify('hi')"]`
- 字符串（兼容）：`"window(welcome)\nnotify('hi')"`，会被 `parseCommandText` 拆成多条。

#### 当前已注册的 17 个事件

| 分类 | 事件名 |
|------|--------|
| 启动 | `root` |
| 窗口 | `openDesktop`、`openTestWindow`、`openWelcome` |
| 占位提示 | `openSettings`、`openControl`、`openBlog`、`openCustom` |
| 通用 | `notifyDemo`、`resetWallpaper` |
| 对话框演示 | `dialogInfo`、`dialogWarn`、`dialogErr` |
| 顶部通知演示 | `notifInfo`、`notifWarn`、`notifErr`、`notifOk` |

### 4.3 layouts/*.json — 窗口排版

一个排版文件定义一个窗口的全部信息。当前格式使用 `base`（窗口属性）、`sidebar`（侧边栏对象）、`page`（窗口级 HTML）三段：

```json
{
  "id": "welcome",
  "name": "欢迎窗口",
  "base": {
    "title": "OriginalDeepsilenceHeart",
    "icon": "<svg>...</svg>",
    "width": 780,
    "height": 520,
    "x": "center",
    "y": "center",
    "opacity": 0.94,
    "radius": 16,
    "blur": 22,
    "padding": 0,
    "minWidth": 360,
    "minHeight": 300,
    "resizable": true,
    "draggable": true,
    "mode": "window"
  },
  "sidebar": {
    "title": "目录",
    "items": [
      { "id": "overview", "label": "概览", "icon": "<svg>...</svg>", "html": "<style>...</style><div>...</div>" },
      { "id": "anatomy", "label": "结构", "icon": "<svg>...</svg>", "html": "..." },
      { "id": "syntax", "label": "指令与排版", "icon": "<svg>...</svg>", "html": "..." }
    ]
  },
  "page": {
    "html": "<style>...</style><div>窗口级内容（所有页面共享）</div>"
  }
}
```

#### 顶层字段

| 字段 | 说明 |
|------|------|
| `id` | 排版标识，同时用作窗口默认 id（缺省时取文件名去扩展名） |
| `name` | 排版名称，仅日志显示 |
| `base` | 窗口元数据（见下）。兼容别名：`window` |
| `sidebar` | 侧边栏对象：`{ title, items }` |
| `page` | **窗口级** HTML（所有页面共享，如右下角悬浮按钮）。兼容别名：`layout`；也兼容顶层 `html` |

> ⚠️ **格式变更提示**：旧版排版使用顶层 `win` 与顶层 `items`，引擎现已**不再读取**这两个字段。请统一迁移为 `base` + `sidebar.items`。

#### `base` 字段

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `title` | `"窗口"` | 标题栏文字 |
| `icon` | 内置文档图标 SVG | 标题栏 / dock 图标（内联 SVG 或字符） |
| `width` / `height` | 720 / 480 | 初始宽高 |
| `x` / `y` | `"center"` | 初始位置，可写数字或 `"center"` |
| `opacity` | 0.8 | 不透明度，限制在 0.2 ~ 1 |
| `radius` | 16 | 圆角，限制在 0 ~ 40 |
| `blur` | 28 | 毛玻璃模糊半径，限制在 0 ~ 60 |
| `padding` | 0 | 内容区内边距，限制在 0 ~ 80 |
| `minWidth` / `minHeight` | 320 / 220 | 最小尺寸 |
| `resizable` | true | 是否可缩放（false 时移除 8 个缩放手柄） |
| `draggable` | true | 是否可拖拽（false 时标题栏拖拽被禁用） |
| `mode` | `"window"` | `"window"` 普通窗口 / `"fullscreen"` 全屏图层（见 [7.8](#78-全屏图层模式)） |

#### `sidebar` 与 `items[*]` 字段

| 字段 | 说明 |
|------|------|
| `sidebar.title` | 侧边栏浮窗标题，默认 `"目录"` |
| `items[*].id` | 页面 id，缺省 `page-1`、`page-2`… |
| `items[*].label` | 侧边栏标签，缺省回退 `title` → `id` → `"页面 N"` |
| `items[*].icon` | 侧边栏图标，默认空 |
| `items[*].html` | 内联 HTML 字符串（直接塞进 iframe） |
| `items[*].htmlSrc` | 外部 HTML 文件路径（与 `html` 二选一） |
| `items[*].remark` | 备注说明。**引擎不读取**，仅供人工维护 |

`items` 也可以是字符串数组，此时每个字符串既是 label 也是页面内容占位（id 自动生成为 `page-N`，icon 为空）：

```json
"sidebar": { "title": "目录", "items": ["概览", "结构", "交互"] }
```

**启动页规则**：`LBWindow` 构造完成后固定调用 `setPage(pages[0].id)`，即**总是显示第一个页面**；旧版的 `startPage` 字段已不再支持。若 `items` 为空，则只渲染 `page.html`（`desktop.json` 就是这种用法）。

**合并规则**（`setPage` 时）：
- 最终 HTML = `page.html` + `items[当前页].html`（窗口级内容始终保留，页面内容追加其后）。
- 这使得「右下角悬浮按钮」这类窗口级元素在所有页面都可见。
- 如果没有 `html` 但有 `htmlSrc`，则通过 `Sources.tryText()` 加载外部文件。

#### 三种典型排版

| 文件 | 形态 | 用途 |
|------|------|------|
| `desktop.json` | `mode: "fullscreen"`、`sidebar.items: []`、只有 `page.html` | 桌面背景图层，铺满视口、无标题栏 |
| `test.json` | 普通窗口、`sidebar.items: []`、只有 `page.html` | 指令/事件演示 |
| `welcome.json` | 普通窗口、3 个侧边栏页面 | 多页文档式窗口 |

---

## 5. 指令系统

### 5.1 指令文本语法

一条指令的基本形态：

```
指令名(参数1, 参数2, key=value, ...)
```

**语法规则**：

| 规则 | 说明 |
|------|------|
| 指令名 | 字母 / `_` / `$` 开头，后续字母数字 `_$` |
| 参数分隔 | 逗号 `,` |
| 位置参数 | 直接写值：`window(welcome)` |
| 命名参数 | `key=value`：`set(id=welcome, key=opacity, value=0.8)` |
| 字符串 | 单引号或双引号：`notify('你好')`、`notify("你好")` |
| 数字 / 布尔 | 直接写：`123`、`true`、`false`、`null` |
| 嵌套引号 | 字符串内可包含另一类引号，或用 `\` 转义 |
| 注释 | 行内 `#` 或 `//` 之后的内容被忽略 |
| 多条指令 | 换行或分号 `;` 分隔 |

**示例**：

```
# 打开 welcome 窗口
window(welcome)

# 命名参数打开窗口并指定位置
window(layout=welcome, x=100, y=100, w=900, h=600)

# 连续执行（分号分隔）
notify('开始'); window(test); log('done')

// 也支持 // 注释
set(welcome, opacity, 0.8)
```

### 5.2 解析与执行全链路

```
指令文本 "window(welcome, x=100)"
  │
  ├─ parseCommandText(text)        → 拆成单条语句数组
  │    （按换行/分号分割，识别引号与括号深度，stripComment 去掉 # 与 // 注释）
  │
  └─ 对每条语句 runStatement(stmt, source)
       │
       ├─ 正则匹配：/^([A-Za-z_$][\w$]*)\s*(?:\(([\s\S]*)\))?\s*$/
       │    → name="window", argText="welcome, x=100"
       │
       ├─ parseCallArgs(argText)    → [{key:null, value:"welcome"}, {key:"x", value:100}]
       │
       └─ invoke(name, callList, source)
            │
            ├─ 查 instructions.get(name) → spec
            ├─ 组装 args 对象：{ __pos:[...], __source, __name, x:100, ... }
            ├─ 位置参数映射到命名参数（按 spec.args 顺序，已显式命名的优先）
            │
            ├─ spec.run 存在 → new Function('args','kernel','source', run)(args, Kernel, source)
            └─ 否则 spec.builtin → Kernel.builtins[spec.builtin](args)
```

**source 参数**：记录指令来源，用于错误日志。值为 `'event:事件名'`、`'<action>'`（`exec` 调用时）、`'boot'` 等。

### 5.3 参数解析 parseCallArgs

输入参数字符串，输出数组，每个元素是 `{ key, value }`，`key` 为 `null` 表示位置参数。

**解析规则**：

| 输入片段 | 输出 |
|----------|------|
| `welcome` | `{ key: null, value: "welcome" }`（字符串） |
| `100` | `{ key: null, value: 100 }`（数字） |
| `true` / `false` / `null` | `{ key: null, value: true/false/null }` |
| `'hello'` | `{ key: null, value: "hello" }` |
| `x=100` | `{ key: "x", value: 100 }` |
| `text="a,b"` | `{ key: "text", value: "a,b" }`（引号内逗号不分隔） |

**引号处理**：支持单引号 `'` 和双引号 `"`，引号内的逗号、括号不参与分隔。

**转义处理**（`parseLiteral`）：去引号后仅还原四种转义 —— `\\`、`\'`、`\"`、`\n`（`\n` 变成真实换行）。不支持 `\t` 等其它转义序列，需要制表符请直接写空格或在 `run` 代码里自行处理。

**顶层分隔 splitTop**：在引号外、括号（`()`、`[]`、`{}`）深度为 0 时按逗号分割。这意味着 `exec("notify('a,b')")` 不会被错误拆分。

**命名参数识别 findTopEquals**：只在深度 0、引号外找单个 `=`；`==`、`!=`、`<=`、`>=` 以及 `x==y` 这类片段不会被当作命名参数。

### 5.4 内置指令 builtins 详解

以下是 `commands.json` 中 13 条指令对应的内置实现，均位于 `Kernel.builtins`：

| 指令 | builtin | 参数 | 行为 |
|------|---------|------|------|
| `window` | `window` | `layout`, `x`, `y`, `w`, `h`, `opacity` | 打开窗口。若同 id 窗口已存在则还原并聚焦。 |
| `close` | `close` | `id` | 关闭窗口。省略 id 关闭当前聚焦窗口；无聚焦窗口时静默返回。 |
| `minimize` | `minimize` | `id` | 最小化到底部 dock。 |
| `maximize` | `maximize` | `id` | 最大化/还原切换。 |
| `focus` | `focus` | `id` | 召回并聚焦窗口（若最小化则还原）。 |
| `page` | `page` | `id`, `page` | 切换窗口侧边栏页面。窗口不存在时报错。 |
| `set` | `set` | `id`, `key`, `value` | 修改窗口属性（见下表）。窗口不存在或缺少 key 时报错。 |
| `notify` | `notify` | `text` | 顶部轻提示（单行 toast）。 |
| `log` | `log` | `text` | 以 `cmd` 级别写入内核日志面板。 |
| `exec` | `exec` | `text` | 把一段文本当作新指令序列执行。 |
| `setwall` | `setwall` | `url` | 设置桌面壁纸；留空恢复 Bing 每日壁纸。 |
| `dialog` | `dialog` | `message`, `type`, `title` | 弹出 Windows 风格**模态对话框**，`type` 取 `info`/`warn`/`err`。 |
| `notif` | `notif` | `message`, `type`, `title`, `duration` | 弹出 Android 风格**顶部通知**，`type` 取 `info`/`warn`/`err`/`ok`，`duration` 毫秒（默认 3200，`0` 表示不自动消失）。 |

**`notify` 与 `notif` 的区别**：

| 指令 | 样式 | 位置 | 参数 |
|------|------|------|------|
| `notify(text)` | 极简单行 toast | 顶部居中 | 仅文本 |
| `notif(message, type, title, duration)` | Android 卡片式通知（图标 + 标题 + 正文 + 关闭按钮） | 顶部堆叠 | 文本、类型、标题、停留时长 |

**`set` 指令的 `key` 可取值**（`applyField` 只接受已存在于窗口 `state` 的键，其它键会被**静默忽略**，不报错）：

| key | 说明 | 约束 |
|-----|------|------|
| `x` / `y` | 位置 | 直接赋值 |
| `w` / `h` | 尺寸 | 不小于 `minWidth` / `minHeight` |
| `opacity` | 不透明度 | 0.2 ~ 1 |
| `radius` | 圆角 | 0 ~ 40 |
| `blur` | 模糊半径 | 0 ~ 60 |
| `padding` | 内容边距 | 0 ~ 80 |
| `title` | 标题 | 改标题栏文字 + `state.title` |

所有 `set` 修改都会走 `applyState()` 并触发 `save()`（220ms 防抖写入 localStorage）。

### 5.5 自定义指令 run 字段

如果不想写内置实现，可以在 `commands.json` 里用 `run` 字段直接写 JS：

```json
"myCmd": {
  "desc": "我的自定义指令",
  "args": ["name"],
  "run": "kernel.notify('你好，' + args.name); return args.name;"
}
```

`run` 代码在 `new Function('args', 'kernel', 'source', run)` 中执行，可使用三个参数：
- `args`：组装好的参数对象（含 `__pos` 位置参数数组、`__name`、`__source`）
- `kernel`：即 `Kernel` 对象，可调用 `kernel.openWindow()`、`kernel.notify()`、`kernel.dialog()` 等
- `source`：指令来源字符串

`run` 的返回值会被 `Promise.resolve` 包装，可返回 Promise 实现异步。

---

## 6. 事件系统

### 6.1 事件是什么

事件就是一段给指令序列起的名字。它本身不定义新能力，只是把已有的指令组合成可复用的流程。

```json
"openWelcome": [ "window(welcome)" ]
```

定义后，任何地方都能用 `ODH.runEvent('openWelcome')` 触发它。

### 6.2 runEvent() 执行流程

```javascript
runEvent(name):
  ev = events[name]                    // 查事件定义
  if (ev === undefined) reject("未定义的事件")
  list = Array.isArray(ev) ? ev : parseCommandText(String(ev))
  log("▶ 事件 name · N 条指令", 'cmd')
  chain = Promise.resolve()
  for stmt in list:
    chain = chain.then(() => runStatement(stmt, 'event:name').catch(log))
  return chain.then(() => list.length)
```

**要点**：
- 事件内的指令**串行执行**，前一条完成才执行下一条。
- 单条指令失败只记日志，不中断后续指令（`.catch` 吞掉错误）。
- 返回值是 Promise，resolve 为执行的指令条数。
- 事件不存在时，`runEvent` 会先写一条 `err` 日志再 reject（不会静默失败）。

### 6.3 root 启动事件

`root` 事件在 `boot()` 中被自动调用，是整个引擎的「开机程序」。当前为空数组：

```json
"root": []
```

因此启动后桌面为空，用户通过 dock 应用图标打开窗口。若想启动即打开桌面图层，可改为：

```json
"root": [
  "window(desktop)"
]
```

也可以启动时打开多个窗口：

```json
"root": [
  "window(desktop)",
  "window(welcome)",
  "notify('系统就绪')"
]
```

### 6.4 在 HTML 中调用事件

窗口内容运行在 iframe 里，通过 `parent.ODH` 访问父窗口的引擎对象：

```html
<!-- 最简单的调用 -->
<button onclick="parent.ODH.runEvent('openWelcome')">打开欢迎</button>

<!-- 带返回值处理 -->
<button onclick="parent.ODH.runEvent('notifyDemo').then(n => console.log('执行了', n, '条'))">测试</button>

<!-- 调用模态对话框 / 顶部通知 -->
<button onclick="parent.ODH.runEvent('dialogInfo')">模态提示</button>
<button onclick="parent.ODH.runEvent('notifOk')">顶部通知</button>
```

也可以直接调用指令（绕过事件）：

```html
<button onclick="parent.ODH.exec('notif(\"hello\", \"ok\", \"提示\")')">发通知</button>
```

**推荐用事件**：把指令序列收敛到 `events.json`，HTML 只负责「触发」，便于统一管理。

---

## 7. 窗口系统 LBWindow

### 7.1 窗口对象模型

每个窗口是 `LBWindow` 的实例，持有以下核心数据：

```javascript
LBWindow {
  id: "welcome",              // 窗口唯一 id（= layout.win.id）
  layout: {...},              // normalizeLayout 后的排版对象
  pages: [...],               // = layout.sidebar.items
  pageId: "overview",         // 当前页面 id
  state: { x, y, w, h, title, opacity, radius, blur, padding },  // 运行时状态
  maximized: false,
  minimized: false,
  prevState: null,            // 最大化前的 x/y/w/h
  popOpen: null,              // 当前打开的浮窗
  dockChip: null,             // dock 上的按钮元素
  saveTimer: null,            // save 防抖定时器
  el: DOMElement,             // 窗口根 DOM
  bar / frame                 // 标题栏 / iframe 引用
}
```

注意：规范化后的 `layout.win` 保留了 `width` / `height`（排版原始尺寸），而运行时尺寸在 `state.w` / `state.h`。

### 7.2 normalizeLayout 规范化

`loadLayout` 读 JSON 后会调用 `normalizeLayout(raw, path)` 做规范化，确保所有字段有默认值：

| 规范化项 | 规则 |
|----------|------|
| `raw.base` | 取 `raw.base`，兼容回退 `raw.window` |
| `win.id` | `raw.id` → `base.id` → 文件名去扩展名 |
| `win.title` | `base.title` → `raw.title` → `"窗口"` |
| `win.icon` | `base.icon` → 内置 `DEFAULT_ICON` |
| `win.width/height` | `base.width/height` → 720/480 |
| `win.x/y` | 未填 → `"center"` |
| `win.opacity/radius/blur/padding` | 0.8 / 16 / 28 / 0，并各自 clamp |
| `win.minWidth/minHeight` | 320 / 220 |
| `win.resizable/draggable` | `!== false` 即为 true |
| `win.mode` | 只有 `"fullscreen"` 特殊，其余一律 `"window"` |
| `sidebar.title` | 默认 `"目录"` |
| `sidebar.items` | 字符串 → `{id:'page-N', label:字符串, icon:'', html:'', htmlSrc:null}` |
| `page.html/htmlSrc` | 取 `raw.page`（兼容 `raw.layout` / 顶层 `raw.html`），默认 `''` / `null` |

规范化后的 layout 会被缓存到 `Kernel.layouts`（按 `key`、`path`、`win.id` 三个键各存一份），避免重复加载。

### 7.3 窗口状态与持久化

窗口状态保存在 `window.state`，并通过 `save()` 写入 `localStorage`（key 前缀为 `lbx.win.`）：

```javascript
save():                       // 220ms 防抖
  clearTimeout(saveTimer)
  saveTimer = setTimeout(() => {
    localStorage['lbx.win.' + id] = JSON.stringify(state)
  }, 220)
```

下次打开同 id 窗口时，`initialState()` 会读取存档并覆盖初始值：

```javascript
initialState(overrides):
  saved = JSON.parse(localStorage['lbx.win.' + id] || 'null') || {}
  w/h      ← overrides.w/h → saved.w/h → base.width/height（再 clamp 到 minWidth/…）
  x/y      ← overrides.x/y → saved.x/y → resolveAxis(base.x/y, 视口居中)
  title    ← saved.title → base.title
  opacity  ← overrides.opacity → saved.opacity → base.opacity
  radius / blur / padding ← saved 值（若存在）→ base 值
```

**触发保存的时机**：拖拽结束、缩放结束、最大化切换、`set` 指令修改属性、属性浮窗输入、重置/居中。

**`overrides` 只包含 5 个键**：`x`、`y`、`w`、`h`、`opacity`（即 `window()` 指令支持的参数）。

**全屏图层不参与持久化**：`mode: "fullscreen"` 时始终铺满视口，不读取存档的尺寸与位置。

### 7.4 侧边栏页面 setPage

`setPage(itemId)` 切换当前页面：

1. 在 `pages` 数组中找到对应页面（找不到则 `pageId = null`）
2. 调用 `highlightNav()` 高亮侧边栏
3. 合并 HTML：`page.html`（窗口级）+ `item.html`（页面级，用换行拼接）
4. 若无 `html` 但有 `htmlSrc`，用 `Sources.tryText()` 异步取回文本
5. 调用 `renderFrame(html)` 把 HTML 写入 iframe

**窗口级 HTML 始终保留**：这是实现「右下角悬浮按钮在所有页面都可见」的关键。如果某个页面有自己的 `html`，它会被追加到窗口级 HTML 之后。

**侧边栏浮窗**：`pages.length > 0` 时标题栏左侧才出现「侧边栏」按钮；点击展开 `.lb-pop-sidebar` 浮窗列出所有页面。没有页面时浮窗显示「此排版文件未声明侧边栏」。

### 7.5 拖拽 / 缩放 / 最大化 / 最小化

| 操作 | 实现 |
|------|------|
| **拖拽** | 标题栏 `pointerdown` → `startDrag`，记录起始坐标，`pointermove` 更新 `state.x/y`，`clampPos` 限制范围，`pointerup` 时 `save()`。`base.draggable === false` 或已最大化时禁止拖拽。 |
| **缩放** | 8 个 `.lb-rz` 热区（n/s/e/w/ne/nw/se/sw），`startResize` 按 `data-dir` 计算新的 x/y/w/h，`minWidth/minHeight` 约束，结束时 `save()`。`base.resizable === false` 时这些热区在 `bind()` 中被移除。 |
| **最大化** | `toggleMax()`：保存 `prevState`，设 x=8/y=8/w=vw-16/h=vh-98，加 `lb-max` 类（圆角变小）。再次调用恢复。标题栏双击也可切换最大化。 |
| **最小化** | `minimize()`：加 `lb-hidden` 类（`display:none`），dock chip 标记为最小化。`restore()` 还原并聚焦。 |

**clampPos 约束**：
- x 范围：`[-(w-180), vw-180]`（允许部分拖出，但至少留 180px 可见）
- y 范围：`[0, vh-54]`（标题栏始终可见）
- 窗口尺寸变化（浏览器 resize）时，所有窗口都会重新 `clampPos` + `applyState`。

### 7.6 属性浮窗

标题栏左侧的「属性」按钮打开属性浮窗（`.lb-pop-settings`），可实时调整：

| 字段 | 控件 | 范围 |
|------|------|------|
| 标题 | 文本框 | 任意文本 |
| X / Y | number | 无限制 |
| 宽 / 高 | number | ≥ 320 / ≥ 220 |
| 透明度 | number | 0.2 ~ 1（step 0.01） |
| 圆角 | number | 0 ~ 40 |
| 模糊 | number | 0 ~ 60 |
| 内边距 | number | 0 ~ 80 |

浮窗顶部还有两个操作按钮：
- **居中**：`center()`，把窗口移到视口正中
- **重置**：`resetState()`，恢复排版文件里的原始尺寸、位置、外观与标题

修改时通过 `input` 事件实时调用 `applyField`，每次修改都会 `applyState()` + `save()`。

**浮窗定位**：`placePop()` 检测标题栏上方空间，不足则向下弹出（加 `lb-down` 类），并左右夹取保证不超出视口。

**关闭时机**：点击浮窗外区域、按 `Esc`、点击其它浮窗按钮、执行最小化/最大化/关闭。

### 7.7 iframe 内容层

窗口内容通过 `<iframe class="lb-frame">` 承载，用 `srcdoc` 写入 `buildFrameDoc(html)` 生成的完整文档：

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <style>/* FRAME_CSS：透明背景、暗色滚动条、选中色、字体、标题样式 */</style>
</head>
<body>
  <!-- 排版文件中的 html 内容 -->
</body>
</html>
```

**FRAME_CSS 关键点**：
- `html, body` 强制 `background: transparent !important`，保证桌面壁纸 / 毛玻璃能透过窗口显示
- `html { color-scheme: dark; }`，默认暗色
- 6px 半透明滚动条、`::selection` 高亮、`box-sizing: border-box`
- 默认字体栈与 13.5px / 1.68 行高

**iframe 的 sandbox 属性**：`allow-scripts allow-same-origin allow-forms allow-popups`。
- `allow-scripts`：允许窗口内 JS 执行
- `allow-same-origin`：允许 `parent.ODH` 跨 frame 访问（同源策略）
- 不含 `allow-top-navigation`：窗口内脚本不能跳转整个页面

**为什么用 iframe**：样式隔离。窗口内的 CSS 不会污染桌面，桌面的 CSS（毛玻璃等）也不会影响窗口内容。窗口背景透明，桌面壁纸/毛玻璃能透过显示。

### 7.8 全屏图层模式

当 `base.mode === "fullscreen"` 时，窗口变成「桌面图层」：

| 行为 | 说明 |
|------|------|
| 布局 | 始终 `left/top = 0`、`width/height = 100%`，铺满视口 |
| 外观 | 加 `lb-fullscreen` 类：无边框、无圆角、无阴影，半透明深色磨砂玻璃 |
| 控件 | **不生成标题栏**，没有侧边栏/属性/最小化/最大化/关闭按钮 |
| 交互 | 不绑定拖拽、缩放、双击最大化；`bringToFront` 直接 return |
| 层级 | 固定 `z-index: 30`，始终托在其他窗口之后 |
| 持久化 | 不读也不写 localStorage，`radius/padding` 恒为 0 |
| dock | 打开时不加入 dock（`openWindow` 中 `mode !== 'fullscreen'` 才 `dockAdd`） |

`desktop.json` 就是典型用法：一个全屏图层 + 一段 `page.html`（时钟、搜索框、应用磁贴）。

---

## 8. 桌面 UI

桌面 UI 由 `index.html` 提供容器，`UI` 对象负责交互。所有元素在 `UI.bind()` 中绑定。

### 8.1 启动器与状态栏

左上角的圆形 logo 按钮（`#lbLauncherBtn`），点击展开状态条（`#lbLauncherBar`）：
- `ODH OriginalDeepsilenceHeart` 品牌名
- 状态栏（`#lbStatus`）：显示版本、指令数、执行情况
- 「壁纸」按钮：打开壁纸面板（`#lbWallPanel`）
- 「日志」按钮：打开日志面板（`#lbLogPanel`）

点击桌面空白处自动收起启动器；打开壁纸/日志面板时也会收起启动器。

### 8.2 日志面板

点击「日志」按钮切换显示。所有 `Kernel.log()` 输出都追加到这里：

```
[HH:MM:SS] 指令集 commands.json 注册 13 条指令
[HH:MM:SS] 事件定义 events.json 注册 17 个事件
[HH:MM:SS] ▶ 事件 root · 0 条指令
[HH:MM:SS] OriginalDeepsilenceHeart 启动完成，用时 12ms
[HH:MM:SS] 点击应用「应用桌面」→ openDesktop
[HH:MM:SS] 排版文件 layouts/desktop.json 已载入
...
```

**日志级别**（`kind` 参数）：
- `ok`（默认）：正常信息
- `cmd`：指令执行 / 事件标题
- `warn`：警告（如「窗口已存在，聚焦到前台」）
- `err`：错误

最多保留 90 条，超出自动滚删；自动滚动到底部。

### 8.3 Dock

底部居中的圆角条，分为两部分：

1. **应用图标区**（`#lbDockApps`）——固定 5 个按钮，依次是：

| 图标 | 标签 | 触发 |
|------|------|------|
| 网格 | 应用桌面 | `openDesktop`（**切换式**：已打开则关闭） |
| 齿轮 | 系统设置 | `openSettings` |
| 滑杆 | 控制中心 | `openControl` |
| 对话气泡 | 博客社区 | `openBlog` |
| 星星 | 自定义 | `openCustom` |

每个图标带 `lbDockIconIn` 入场动画，延迟按序号递增。

2. **窗口区**（`#lbDockWins`）——每个打开的普通窗口在这里有一个 chip（图标 + tooltip 标题）。点击 chip：最小化的窗口会 `restore()`，其余窗口 `bringToFront()`。窗口关闭时移除 chip。窗口区为空时自动加 `lb-empty` 类隐藏。

### 8.4 Toast 通知

顶部居中的轻提示。`Kernel.notify(text)` → `UI.toast(text, isError)`。

- 普通通知：2.6 秒后淡出
- 错误通知（`isError=true`）：4.2 秒，`lb-err` 样式

多条通知纵向堆叠，带入场/出场动画。

### 8.5 顶部通知（notif）

`notif()` 指令 / `Kernel.notif(opts)` 走 Android 风格卡片（`#lbNotifs`）：

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `message` | `''` | 正文 |
| `type` | `'info'` | `info` / `warn` / `err` / `ok`，决定图标与配色 |
| `title` | `'通知'` | 标题 |
| `duration` | `3200` | 自动消失毫秒数；`<= 0` 表示不自动消失 |

卡片右侧有手动关闭按钮，淡出动画 280ms。

### 8.6 模态对话框（dialog）

`dialog()` 指令 / `Kernel.dialog(opts)` 走 Windows 风格模态框（`#lbDialogWrap`）：

| 字段 | 默认值 | 说明 |
|------|--------|------|
| `message` | `''` | 正文 |
| `type` | `'info'` | `info` / `warn` / `err` |
| `title` | `'提示'` | 标题 |
| `button` | `'确定'` | 按钮文字（仅 API 可用，指令不暴露） |

带遮罩层，点击遮罩、按 `Esc` 或 `Enter` 都会关闭；打开后自动聚焦按钮。

### 8.7 壁纸

`UI.applyWallpaper(url)` 把图片设为 `body.style.backgroundImage`，并加 `lb-wall` 类（加深四周暗角，保证文字可读）。

**壁纸存储**：`localStorage['odh.wallpaper']`（通过 `readWallpaper()` / `writeWallpaper()`）。

**壁纸来源**：
1. `localStorage['odh.wallpaper']` 保存的自定义壁纸
2. 没有则调用 `applyDefaultWallpaper(true)` 加载 Bing 每日壁纸
   - 从 `https://lightboxofficial.github.io/Bing-Wallpaper-Action/data/zh-CN_update.json` 获取 JSON
   - 取 `images[0].url`，相对路径自动补 `https://cn.bing.com` 前缀
   - 先 `new Image()` 预加载，成功才应用
   - 失败则使用内置渐变背景（`applyDefaultWallpaper(false)` 时会记一条 `warn` 日志）

**设置壁纸**：`setwall(url)` 会先预加载图片，加载成功才应用并保存，失败则 reject 并记 `err` 日志。`setwall()`（空参数）会清空自定义壁纸并恢复 Bing 默认。

**壁纸面板**（`#lbWallPanel`）：启动器「壁纸」按钮打开，含 URL 输入框、「应用」、「恢复默认」。回车等同点击「应用」。

---

## 9. 资源加载：Sources 与 mirror.js

### 9.1 Sources 对象

`Sources` 是统一的资源加载器，核心成员：

| 成员 | 说明 |
|------|------|
| `inline` | 内联文件映射表（由 `registerInline` 填充） |
| `cache` | 已加载文本的缓存 |
| `registerInline(map)` | 注册内联文件映射（即 `ODH_MIRROR`），key 会经 `normalizePath` 归一 |
| `text(path)` | 加载文本。命中 cache → 直接返回；`file://` 查 inline；`http(s)` 先 fetch，失败回退 inline |
| `tryText(path)` | `text()` 的容错版，失败返回 `null` 而不是 reject |
| `json(path)` | 基于 `text()` 加载并 `JSON.parse`，解析失败抛出「JSON 解析失败」 |

`normalizePath` 会把反斜杠转成正斜杠、去掉开头的 `./`，因此 `layouts\welcome.json` 与 `./layouts/welcome.json` 都能命中同一镜像。

### 9.2 file:// 与 http(s) 的差异

| 协议 | 行为 |
|------|------|
| `http(s)://` | 直接 `fetch` 真实文件（`cache: 'no-store'`），失败时回退到 inline 镜像 |
| `file://` | 浏览器禁止 fetch 本地文件，**必须**用 `mirror.js` 内联的 `ODH_MIRROR`；找不到时抛「离线模式下找不到镜像源」 |

**判断方式**：模块加载时计算 `IS_FILE = location.protocol === 'file:'`。

### 9.3 重新生成 mirror.js

每次修改 `layouts/` 或 `events/` 下的 JSON 后，都要重新生成 `mirror.js`，否则 `file://` 下看到的还是旧内容。当前需要镜像 **5 个文件**：`layouts/desktop.json`、`layouts/test.json`、`layouts/welcome.json`、`events/commands.json`、`events/events.json`。

PowerShell 生成脚本：

```powershell
$kernel = '...\deepsilence'
$files = @(
  'layouts/desktop.json',
  'layouts/test.json',
  'layouts/welcome.json',
  'events/commands.json',
  'events/events.json'
)
$map = [ordered]@{}
foreach ($f in $files) {
  $full = Join-Path $kernel $f
  $content = [System.IO.File]::ReadAllText($full, [System.Text.Encoding]::UTF8)
  $map[$f] = $content
}
$json = $map | ConvertTo-Json -Depth 4
$out = "/* ODH Kernel · 离线镜像 */`nwindow.ODH_MIRROR = $json;"
[System.IO.File]::WriteAllText((Join-Path $kernel 'mirror.js'), $out, (New-Object System.Text.UTF8Encoding $false))
```

**关键点**：
- 用 `[System.IO.File]::ReadAllText` 而不是 `Get-Content -Raw`，避免 PowerShell 给字符串附加 PSPath 等属性导致 `ConvertTo-Json` 输出膨胀。
- `ConvertTo-Json -Depth 4` 足够（map 的 value 是字符串）。
- 用 `UTF8Encoding $false` 写无 BOM 的 UTF-8。
- map 的 key 必须与引擎请求的路径完全一致（如 `events/commands.json`、`layouts/desktop.json`）。
- 新增排版文件时，记得把新文件加入 `$files` 数组。

---

## 10. 对外 API

引擎通过 IIFE 暴露三个全局对象。

### 10.1 window.ODH（= Kernel）

| 属性/方法 | 说明 |
|-----------|------|
| `ODH.version` | 版本号（当前 `'1.0.0'`） |
| `ODH.instructions` | `Map`，已注册的指令 |
| `ODH.events` | 无原型对象，已注册的事件 |
| `ODH.layouts` | `Map`，已加载的排版（key / path / win.id 三重索引） |
| `ODH.windows` | `Map`，已打开的窗口 |
| `ODH.focused` | 当前聚焦的窗口（全屏图层不会成为 focused） |
| `ODH.boot()` | 启动引擎（自动调用） |
| `ODH.loadLayout(ref)` | 加载排版，返回 `Promise<layout>` |
| `ODH.loadCommands(ref)` | 加载指令集，返回 `Promise<number>` |
| `ODH.loadEvents(ref)` | 加载事件定义，返回 `Promise<number>` |
| `ODH.runEvent(name)` | 执行事件，返回 `Promise<number>` |
| `ODH.runStatement(stmt, source)` | 执行单条指令文本 |
| `ODH.invoke(name, callList, source)` | 按已解析的实参调用指令 |
| `ODH.exec(text)` | 执行指令文本，返回 `Promise` |
| `ODH.openWindow(ref, opts)` | 打开窗口，返回 `Promise<LBWindow>` |
| `ODH.closeWindow(id)` | 关闭窗口 |
| `ODH.pickWindow(id)` | 获取窗口实例（省略 id 返回聚焦窗口） |
| `ODH.setPage(id, page)` | 切换页面 |
| `ODH.setWindowProp(id, key, value)` | 设置窗口属性 |
| `ODH.notify(text)` | 弹 toast |
| `ODH.dialog(opts)` | 弹模态对话框 |
| `ODH.notif(opts)` | 弹顶部通知 |
| `ODH.log(text, kind)` | 写日志 |
| `ODH.setWallpaper(url)` | 设壁纸，返回 `Promise` |
| `ODH.applyDefaultWallpaper(quiet)` | 加载 Bing 默认壁纸 |
| `ODH.dockAdd/dockRemove/dockMark(win)` | 手动操作 dock chip |

### 10.2 window.ODHWindow（= LBWindow）

窗口类，可直接 `new ODHWindow(layout, opts)` 创建。`layout` 必须是 `normalizeLayout` 之后的对象（原始 JSON 请先经 `ODH.loadLayout()` 加载）。

### 10.3 window.ODHPipeline

底层工具，供高级用途：

| 属性 | 说明 |
|------|------|
| `ODHPipeline.Sources` | 资源加载器 |
| `ODHPipeline.parseCommandText(text)` | 指令文本解析 |
| `ODHPipeline.buildFrameDoc(html)` | iframe 文档构造 |

---

## 11. CSS 变量与主题

所有视觉参数由 `:root` CSS 变量驱动，`set` 指令和属性浮窗通过修改变量实时生效：

| 变量 | 默认值 | 控制 |
|------|--------|------|
| `--lb-opacity` | 1 | 窗口不透明度（实际值由窗口 `state.opacity` 覆盖） |
| `--lb-radius` | 14px | 窗口圆角（实际值由 `state.radius` 覆盖） |
| `--lb-blur` | 22px | 毛玻璃模糊半径（实际值由 `state.blur` 覆盖） |
| `--lb-pad` | 0px | 内容区内边距（实际值由 `state.padding` 覆盖） |
| `--lb-line` | rgba(255,255,255,0.06) | 边框色 |
| `--lb-ink` | rgba(255,255,255,0.88) | 主文字色 |
| `--lb-dim` | rgba(255,255,255,0.46) | 次要文字色 |
| `--lb-glass` | rgba(10,10,14,0.9) | 窗口玻璃底色 |
| `--lb-glass-soft` | rgba(10,10,14,0.78) | 浮层玻璃底色 |
| `--lb-noise` | svg data-url | 噪点纹理 |
| `--lb-mono` | JetBrains Mono... | 等宽字体 |

**两级覆盖机制**：
- `:root` 里的值是**全局默认值**。
- `LBWindow.applyState()` 会把 `--lb-opacity / --lb-radius / --lb-blur / --lb-pad` 写在**窗口根 DOM 的 `style`** 上，因此 `set(welcome, opacity, 0.8)` 只影响单个窗口。

**修改全局主题**：直接改 `engine.css` 的 `:root` 变量即可全局生效（但会被窗口级 `applyState` 覆盖的 4 个变量除外，它们由排版文件 `base` 决定）。

---

## 12. 开发指南

### 12.1 添加新指令

**方式一：内置指令（推荐用于核心能力）**

1. 在 `engine.js` 的 `Kernel.builtins` 中添加实现：
```javascript
builtins: {
  // ...
  myCmd: function (a) {
    var target = a.target !== undefined ? a.target : a.__pos[0];
    Kernel.notify('执行 myCmd: ' + target);
  }
}
```

2. 在 `commands.json` 中登记：
```json
"myCmd": {
  "desc": "我的指令",
  "args": ["target"],
  "builtin": "myCmd"
}
```

**方式二：自定义指令（无需改 engine.js）**

直接在 `commands.json` 用 `run` 字段：
```json
"myCmd": {
  "desc": "我的指令",
  "args": ["target"],
  "run": "kernel.notify('执行 myCmd: ' + args.target)"
}
```

3. 重新生成 `mirror.js`，刷新页面。

### 12.2 添加新事件

在 `events.json` 的 `events` 对象中添加：

```json
"openTest": [
  "window(test)",
  "focus(test)"
]
```

然后在 HTML 中调用：
```html
<button onclick="parent.ODH.runEvent('openTest')">测试窗口</button>
```

重新生成 `mirror.js`。

### 12.3 创建新窗口

1. 在 `layouts/` 下创建 `mywindow.json`（注意使用新的 `base` + `sidebar` 格式）：
```json
{
  "id": "mywindow",
  "name": "我的窗口",
  "base": {
    "title": "我的窗口",
    "icon": "◆",
    "width": 600,
    "height": 400,
    "x": "center",
    "y": "center",
    "radius": 16,
    "blur": 22,
    "minWidth": 320,
    "minHeight": 220,
    "resizable": true,
    "draggable": true,
    "mode": "window"
  },
  "sidebar": {
    "title": "目录",
    "items": [
      { "id": "main", "label": "主页", "icon": "◆", "html": "<div style='padding:20px;color:#fff'>Hello ODH</div>" }
    ]
  },
  "page": {
    "html": "<style>.box{padding:20px;color:#fff}</style>"
  }
}
```

2. 在 `events.json` 或指令中引用：`window(mywindow)`
3. 把 `layouts/mywindow.json` 加入 mirror 生成脚本的 `$files`，重新生成 `mirror.js`。

### 12.4 从 HTML 调用引擎

窗口内 HTML 通过 `parent.ODH` 访问引擎：

```javascript
// 执行事件
parent.ODH.runEvent('openWelcome');

// 直接执行指令
parent.ODH.exec('notify("来自窗口的通知")');

// 打开窗口
parent.ODH.openWindow('test').then(win => {
  console.log('窗口已打开', win.id);
});

// 关闭自己
parent.ODH.closeWindow('mywindow');

// 切换自己的页面
parent.ODH.setPage('mywindow', 'page-2');

// 模态对话框 / 顶部通知（对象式调用）
parent.ODH.dialog({ message: '确认删除？', type: 'warn', title: '警告' });
parent.ODH.notif({ message: '保存成功', type: 'ok', title: '完成', duration: 3000 });
```

**注意**：`parent.ODH` 只在 iframe 内有效。如果窗口内容是通过 `htmlSrc` 加载的跨域 HTML，则无法访问 `parent.ODH`。

### 12.5 调试

1. 打开桌面「日志」面板，查看指令执行记录与错误。
2. 浏览器 Console 中直接调用 `ODH.runEvent('xxx')` 或 `ODH.exec('...')` 测试。
3. `file://` 下如果修改了 JSON 但没生效，检查是否重新生成了 `mirror.js`。
4. 窗口内脚本报错不会影响引擎主循环（iframe 隔离），但 `parent.ODH.runEvent` 的错误会在日志面板显示。
5. 想查看规范化后的排版：Console 执行 `ODH.layouts.get('welcome')`。
6. 想查看窗口运行时状态：Console 执行 `ODH.pickWindow('welcome').state`。

---

## 13. 常见问题与排错

**Q：双击 index.html 后桌面空白？**
A：这是**当前默认行为**。`root` 事件是空数组，引擎启动后不会自动开窗。点击底部 dock 的「应用桌面」图标即可打开桌面图层。若希望启动即开窗，把 `root` 改成 `["window(desktop)"]`。
如果是彻底空白（连 dock 图标都没有），检查：
- `mirror.js` 未生成或过期 → 重新生成。
- `commands.json` 语法错误 → JSON.parse 失败，日志会报错。

**Q：窗口内按钮点击没反应？**
A：检查 `onclick` 写法：
- 必须用 `parent.ODH.runEvent('事件名')`，不能直接 `ODH.runEvent`（ODH 在父窗口）。
- 事件名必须在 `events.json` 中定义。
- 打开桌面日志面板看是否有「未定义的事件」错误。

**Q：`set` 指令修改属性不生效？**
A：`applyField` 只接受窗口 `state` 中已存在的键：`x/y/w/h/opacity/radius/blur/padding/title`。其它键会被静默忽略。另外 `w/h` 不会小于 `minWidth/minHeight`，`opacity/radius/blur/padding` 会被 clamp 到各自区间。

**Q：窗口拖不回来？**
A：`clampPos` 允许窗口大部分拖出视口（只留 180px）。如果完全找不到，用 `focus(窗口id)` 指令召回，或在 dock 上点击对应 chip。属性浮窗里的「居中」按钮也可一键拉回。

**Q：壁纸不显示？**
A：Bing 每日壁纸需要网络。离线环境下 `applyDefaultWallpaper` 会失败并回退到内置渐变背景，日志会有「默认壁纸加载失败」警告。用 `setwall(本地图片路径)` 设置本地壁纸。

**Q：添加了新指令但提示「未定义的指令」？**
A：
1. 确认 `commands.json` 已更新且 JSON 语法正确。
2. 重新生成 `mirror.js`。
3. 刷新页面（`loadCommands` 只在 boot 时执行一次）。

**Q：排版文件里写了 `win` 和顶层 `items`，为什么不生效？**
A：旧版格式已被废弃。`normalizeLayout` 只读 `base` 与 `sidebar.items`，`win` / `items` 会被忽略，导致窗口标题、尺寸、侧边栏全部走默认值。请迁移为：

```json
{
  "id": "...",
  "base": { "title": "...", "width": 800, "height": 500 },
  "sidebar": { "title": "目录", "items": [ { "id": "p1", "label": "页面1", "html": "..." } ] },
  "page": { "html": "..." }
}
```

**Q：`startPage` 为什么不起作用？**
A：当前版本不支持 `startPage`，窗口总是显示 `sidebar.items[0]`。若想默认显示其它页面，把目标页面放到 `items` 数组第一位，或在 `root` 事件里追加 `page(窗口id, 目标页面id)`。

**Q：如何让窗口内页面不共享窗口级 HTML？**
A：窗口级 `page.html` 是强制追加的。如果不需要共享，把 `page.html` 留空，内容全放 `items[*].html`。

**Q：`runEvent` 和 `exec` 的区别？**
A：
- `runEvent('name')`：执行 `events.json` 中预定义的事件，参数是事件名；事件不存在会 reject。
- `exec('指令文本')`：直接执行任意指令文本，参数是指令字符串；单条失败只记日志。
- 事件是「已命名的指令序列」，exec 是「即时指令文本」。推荐用事件复用流程，用 exec 做临时调试。

**Q：全屏图层（desktop）为什么没有标题栏、也最小化不了？**
A：`base.mode: "fullscreen"` 的窗口是「桌面图层」，设计上就不生成标题栏与窗口控件，且不进入 dock、不参与拖拽/缩放。它固定 `z-index: 30` 托在所有普通窗口之后。若需要普通窗口行为，把 `mode` 改成 `"window"`（或删掉该字段）。

**Q：`notify` 和 `notif` 该用哪个？**
A：`notify(text)` 是极简单行 toast，适合调试与轻提示；`notif(message, type, title, duration)` 是卡片式通知，带类型图标与标题，适合面向用户的正式提示。需要阻断式确认请用 `dialog`。

---

## 附录：内置指令速查表

```
window(layout, x, y, w, h, opacity)      打开窗口
close(id)                                 关闭窗口
minimize(id)                              最小化
maximize(id)                              最大化/还原
focus(id)                                 聚焦窗口
page(id, page)                            切换页面
set(id, key, value)                       设置属性
                                          key: x/y/w/h/opacity/radius/blur/padding/title
notify(text)                              顶部单行提示（toast）
notif(message, type, title, duration)     Android 风格顶部通知
                                          type: info/warn/err/ok
dialog(message, type, title)              Windows 风格模态对话框
                                          type: info/warn/err
log(text)                                 写日志
exec(text)                                执行指令文本
setwall(url)                              设置壁纸（留空恢复默认）
```

---

*本文档与 `deepsilence/` 下的实现严格对应（engine.js v1.0.0 / 13 指令 / 17 事件 / 3 排版）。如引擎有更新，请同步修订对应章节并更新镜像脚本中的文件清单。*