# 基础视觉规范

本文提供基于 SeerDesign 的基础视觉规范，作为页面、组件和 Demo 实现阶段的统一视觉依据。涉及颜色、字体、字号、行高、字重、圆角、边框、阴影、交互手势、输入控件间距和页面间距时，应优先读取本文；Product Design 明确覆盖时按 Product Design 执行。

## 目录

- [1. SeerDesign 色彩体系](#1-seerdesign-色彩体系)
  - [1.1 品牌色与应用规则](#11-品牌色与应用规则)
  - [1.2 功能色规范](#12-功能色规范)
  - [1.3 纯白色](#13-纯白色)
  - [1.4 灰阶色板规范](#14-灰阶色板规范)
  - [1.5 基础色板](#15-基础色板)
  - [1.6 阴影规范](#16-阴影规范)
  - [1.7 金属色板规范](#17-金属色板规范)
  - [附录：色彩相关 CSS 变量定义](#附录色彩相关-css-变量定义)
- [2. SeerDesign 字体与排版](#2-seerdesign-字体与排版)
  - [2.1 字体调用顺序](#21-字体调用顺序)
  - [2.2 字重规范](#22-字重规范)
  - [2.3 字号与行高映射表](#23-字号与行高映射表)
  - [2.4 排版一致性审计要求](#24-排版一致性审计要求)
- [3. 全局原子规范](#3-全局原子规范)
  - [3.1 圆角](#31-圆角-border-radius)
  - [3.2 边框色](#32-边框色-border-color)
  - [3.3 投影规范](#33-投影规范-shadows)
  - [3.4 交互手势](#34-交互手势)
  - [3.5 输入控件 Placeholder 规范](#35-输入控件-placeholder-规范)
  - [3.6 输入类控件内容内边距规范](#36-输入类控件内容内边距规范)
- [4. 间距规范](#4-间距规范)
  - [4.1 基础间距系统](#41-基础间距系统)
  - [4.2 组件内部间距](#42-组件内部间距)
  - [4.3 页面级间距](#43-页面级间距)

---

## 1. SeerDesign 色彩体系

### 1.1 品牌色与应用规则

品牌色决定了界面的核心色调，所有交互元素必须遵循以下规则：

| Token 名称 | 交互状态/用途 | 具体色号 (Hex) | 备注 |
|-----------|-------------|---------------|------|
| blue-l50 | 选中背景 (Selected background) | #E8F4FF | 用于列表、菜单的选中态底色 |
| blue-l10 | 悬浮态 (Hover) | #4FA1FF | 用于按钮或交互元素的悬浮状态 |
| blue | 常态 (Normal / Primary) | #1C6EFF | 平台主色调，用于核心操作 |
| blue-d10 | 点击态 (Click) | #1458CC | 用于按钮或交互元素的点击状态 |
| turquoise | 点缀色 (Turquoise) | #6DD405 | 用于点缀和积极状态提示 |

### 1.2 功能色规范

用于传达状态、紧急程度等信息。

#### 1.2.1 状态颜色 (Status)

| 状态含义 | Token 名称 | 具体色号 (Hex) | 适用场景 |
|---------|-----------|---------------|---------|
| 故障 | red-d10 | #CF171D | 错误、拦截、严重警告 |
| 正常/良好 | blue | #1C6EFF | 默认正常运行状态 |
| 在线/健康 | turquoise-d10 | #12A679 | 设备连接成功、运行平稳 |
| 离线 | graphite-d10 | #6F7785 | 未连接、不可用状态 |
| 未接入 | brown | #FDAA1D | 待初始化、未知状态 |

#### 1.2.2 安全等级颜色 (Security Levels)

| 等级名称 | Token 名称 | 具体色号 (Hex) | 视觉反馈 |
|---------|-----------|---------------|---------|
| 失陷 | red-d30 | #82010E | 最高优先级告警 |
| 高危 | red-d10 | #CF171D | 严重安全隐患 |
| 中危 | orange | #FA721B | 需要关注的安全风险 |
| 中低危 | brown | #FDAA1D | 潜在的微小风险 |
| 低危 | graphite-d10 | #6F7785 | 一般性安全信息 |
| 信息 | cyan-d10 | #0BA7B5 | 纯信息同步，无威胁 |
| 安全 | turquoise-d10 | #12A679 | 安全检查通过 |

### 1.3 纯白色

| Token 名称 | 具体色号 (Hex) | 适用场景 |
|-----------|---------------|---------|
| --color-white | #FFFFFF | 组件背景、标签背景、按钮背景、边框内侧 |

### 1.4 灰阶色板规范

灰阶基于主色调调整的冷调灰色，用于组件背景、分割线及文字层级。

| 等级名称 | Token 名称 | 具体色号 (Hex) | 适用场景说明 |
|---------|-----------|---------------|-------------|
| 一级背景颜色 | graphite-l50 | #F7F9FC | 页面整体主背景色 |
| 二级背景颜色 | graphite-l40 | #EDF1F7 | 容器、卡片或内层区域背景 |
| 一级分割线 | graphite-l30 | #E1E5EB | 主要边框、组件外框线 |
| 二级分割线 | graphite-l20 | #D3D7DE | 列表项、内部分隔线 |
| 不可用文字 | graphite-l10 | #BEC3CC | 禁用状态 (Disabled) 的文本 |
| 提示文字 | graphite | #A1A7B3 | Placeholder 或极弱的提示语 |
| 辅助文字 | graphite-d10 | #6F7785 | 次要说明、备注文本 |
| 表头文字 | graphite-d20 | #5E6573 | 表格 Header、属性标签文本 |
| banner 大标题 | graphite-d30 | #454C59 | 顶部 Banner 或显眼的模块标题 |
| 正文 & 标题 | graphite-d40 | #2F3540 | 页面核心正文内容、主要标题 |
| 深色底色 | graphite-d50 | #1E232B | 极深背景或强调色块 |

### 1.5 基础色板

完整的 10 色系列，每色 10 个层级（从 l50 最浅到 d50 最深）。

#### 1.5.1 色板矩阵

| 色系 | l50 | l40 | l30 | l20 | l10 | 主色 | d10 | d20 | d30 | d40 |
|-----|-----|-----|-----|-----|-----|------|-----|-----|-----|-----|
| **Red/枫红** | #FFF7F5 | #FFD3CC | #FFACA3 | #FF837A | #FF5752 | #F52727 | #CF171D | #A80A15 | #82010E | #5C000C |
| **Orange/破晓** | #FFF5E8 | #FFE0BF | #FFC996 | #FFAF6E | #FF9245 | #FA721B | #D4520D | #AD3802 | #872600 | #611800 |
| **Brown/大地** | #FFFAE8 | #FFF0BF | #FFE396 | #FFD36E | #FFC145 | #FDAA1D | #D6860D | #B06402 | #8A4900 | #633200 |
| **Yellow/丰收** | #FFFFE6 | #FFFEBD | #FFFA94 | #FFF36B | #FFE942 | #F8D81A | #D1AD0A | #AB8600 | #856300 | #5E4400 |
| **Bud/萌芽** | #FAFFE8 | #F0FFBF | #DCF792 | #C2EB65 | #A8DE3C | #8DD118 | #6BAB0A | #4C8501 | #325E00 | #1C3800 |
| **Green/极光** | #F2FFEB | #CEF5BA | #A7E88B | #81DB60 | #5DCF3A | #39C317 | #239C0B | #127502 | #084F00 | #032900 |
| **Turquoise/若竹** | #F5FFFA | #CCFFE7 | #9BF2CC | #6EE6B6 | #45D9A3 | #20CC94 | #12A679 | #088060 | #015945 | #003329 |
| **Cyan/湖蓝** | #E8FFFC | #BFFFFA | #96FFFA | #69F5F2 | #3FE5E8 | #19D2DB | #0BA7B5 | #017E8F | #005969 | #003642 |
| **Glacier/冰川** | #E8FAFF | #BFEFFF | #96E1FF | #6EADFF | #45BEFF | #1BA0F2 | #0C7CCC | #025CA6 | #004280 | #002B59 |
| **Blue/苍穹** | #E8F4FF | #BFDFFF | #96C7FF | #6EADFF | #458FFF | #1C6EFF | #0D51D9 | #0237B3 | #00258C | #001866 |
| **Indigo/深海** | #F0F3FF | #C7D0FF | #9EABFF | #7583FF | #4D58FF | #2229F6 | #1313CF | #0C07A8 | #090082 | #09005C |
| **Purple/星空** | #F8F0FF | #E4C7FF | #CD9EFF | #B375FF | #974DFF | #7824FF | #5914D9 | #3D07B3 | #28008C | #1A0066 |
| **Magenta/牡丹** | #FFEBF9 | #FFC2EF | #FC97E5 | #F069D5 | #E340C8 | #D619BE | #B00CA0 | #8A0381 | #630060 | #3D003D |

#### 1.5.2 常用色值快速索引

**品牌蓝色系**：

- 主色：#1C6EFF
- 选中背景：#E8F4FF
- 悬浮态：#4FA1FF
- 点击态：#1458CC

**状态色系**：

- 成功/安全：#12A679 (turquoise-d10)
- 警告/中危：#FA721B (orange)
- 错误/高危：#CF171D (red-d10)
- 信息：#0BA7B5 (cyan-d10)

**金属色系**：

- 金色：#E7AA40 (gold)
- 银色：#A9B4C8 (silver)
- 铜色：#C97F58 (bronze)

### 1.6 阴影规范

阴影用于层级区分和交互反馈。

| 阴影 Token | 参数值 | 使用场景 |
|-----------|---------|---------|
| dropshadow-s1 | 0 1px 4px rgba(31, 35, 43, 0.16) | 卡片悬浮态、浮层基准层级 |
| dropshadow-s2 | 0 2px 8px rgba(31, 35, 43, 0.14) | 下拉面板、工具提示 |
| dropshadow-s3 | 0 4px 16px rgba(31, 35, 43, 0.12) | 弹窗、模态框 |

### 1.7 金属色板规范

金属色用于特定业务场景（如等级标识、资产分类等），不属于基础交互色系，不在 10 级色阶体系内。

| 色系 | Token 名称 | 具体色号 (Hex) | 说明 |
|------|-----------|---------------|------|
| **Gold/金** | gold-l10 | #F5C76C | 金色浅色 |
| | gold | #E7AA40 | 金色主色 |
| | gold-d10 | #C2862D | 金色深色 |
| **Silver/银** | silver-l10 | #CBDED4 | 银色浅色 |
| | silver | #A9B4C8 | 银色主色 |
| | silver-d10 | #7F8AA1 | 银色深色 |
| **Bronze/铜** | bronze-l10 | #D6A181 | 铜色浅色 |
| | bronze | #C97F58 | 铜色主色 |
| | bronze-d10 | #A35F40 | 铜色深色 |

### 附录：色彩相关 CSS 变量定义

```css
:root {
  /* White */
  --color-white: #FFFFFF;

  /* Brand Colors */
  --color-blue-l50: #E8F4FF;
  --color-blue-l10: #4FA1FF;
  --color-blue: #1C6EFF;
  --color-blue-d10: #1458CC;
  --color-turquoise: #6DD405;

  /* Status Colors */
  --color-red-d10: #CF171D;
  --color-turquoise-d10: #12A679;
  --color-brown: #FDAA1D;
  --color-cyan-d10: #0BA7B5;

  /* Security Level Colors */
  --color-red-d30: #82010E;
  --color-orange: #FA721B;

  /* Metal Colors */
  --color-gold-l10: #F5C76C;
  --color-gold: #E7AA40;
  --color-gold-d10: #C2862D;
  --color-silver-l10: #CBDED4;
  --color-silver: #A9B4C8;
  --color-silver-d10: #7F8AA1;
  --color-bronze-l10: #D6A181;
  --color-bronze: #C97F58;
  --color-bronze-d10: #A35F40;

  /* Graphite / Grayscale */
  --color-graphite-l50: #F7F9FC;
  --color-graphite-l40: #EDF1F7;
  --color-graphite-l30: #E1E5EB;
  --color-graphite-l20: #D3D7DE;
  --color-graphite-l10: #BEC3CC;
  --color-graphite: #A1A7B3;
  --color-graphite-d10: #6F7785;
  --color-graphite-d20: #5E6573;
  --color-graphite-d30: #454C59;
  --color-graphite-d40: #2F3540;
  --color-graphite-d50: #1E232B;
}
```

## 2. SeerDesign 字体与排版

### 2.1 字体调用顺序

必须严格执行以下系统调用顺序，确保在不同操作系统下视觉体验的一致性：

```css
font-family: pingfang SC, helvetica neue, arial, hiragino sans gb, microsoft yahei ui, microsoft yahei, simsun, sans-serif;
```

字体选择优先级：

1. **pingfang SC**：苹方，macOS/iOS 首选。
2. **helvetica neue**：Helvetica Neue，macOS 备选。
3. **arial**：Arial，Windows 通用字体。
4. **hiragino sans gb**：冬青黑体，macOS 中文字体。
5. **microsoft yahei ui / microsoft yahei**：微软雅黑，Windows 中文字体。
6. **simsun**：宋体，Windows 最终备选。
7. **sans-serif**：系统默认无衬线字体。

### 2.2 字重规范

严禁随意设置字重数值，仅允许使用以下两种状态：

| 名称 | 字重值 | 适用场景 |
|-----|-------|---------|
| **Regular（正文）** | 400 | 普通正文、说明文字、次要信息 |
| **Bold（标题）** | 600 | 各级标题、加重强调、重要信息 |

禁止使用的字重值：100、200、300、500、700、800、900。700 的视觉场景使用 600 替代。

```css
/* 正确 */
.body-text {
  font-weight: 400;
}

.heading {
  font-weight: 600;
}

/* 错误：禁止使用 500 */
.title {
  font-weight: 500;
}
```

### 2.3 字号与行高映射表

行高必须遵循公式：**行高 = 字号 + 8px**。

| Token 名称 | 字号 (px) | 行高 (px) | 适用场景说明 |
|-----------|----------|----------|-------------|
| xs | 12 | 20 | 正文 / 解释文字 |
| md | 14 | 22 | 二级标题 / 正文 |
| lg | 16 | 24 | 一级标题 |
| xl | 20 | 28 | 文章副标题 |
| 2xl | 24 | 32 | 文章标题 / 数据看板 |
| 3xl | 30 | 38 | 大标题 / 数据看板 |
| 4xl | 36 | 44 | 特大标题 |
| 5xl | 48 | 56 | 超大标题 / 数据看板 |
| 6xl | 56 | 64 | 巨型标题 |
| 7xl | 64 | 72 | 特大标题 / 数据看板 |

```css
/* 12px 字号 → 20px 行高 */
.text-xs {
  font-size: 12px;
  line-height: 20px;
}

/* 14px 字号 → 22px 行高 */
.text-md {
  font-size: 14px;
  line-height: 22px;
}

/* 16px 字号 → 24px 行高 */
.text-lg {
  font-size: 16px;
  line-height: 24px;
}
```

### 2.4 排版一致性审计要求

#### 2.4.1 禁止硬编码

```css
/* 错误：硬编码非规范数值 */
.element {
  font-size: 13px;
  font-weight: 500;
  line-height: 18px;
}

/* 正确：使用变量或规范数值 */
.element {
  font-size: var(--font-size-md);
  font-weight: var(--font-weight-regular);
  line-height: var(--line-height-md);
}
```

#### 2.4.2 强制行高

- 所有文字必须显式声明 `line-height`。
- 行高必须严格执行字号加 8px 的逻辑。
- 不允许使用 `line-height: normal` 或 `line-height: 1.5`。

#### 2.4.3 字重自检

| 场景 | 正确字重 |
|-----|---------|
| 普通正文 | 400 |
| 说明文字 | 400 |
| 次要信息 | 400 |
| 各级标题 | 600 |
| 加重强调 | 600 |
| 重要信息 | 600 |

#### 2.4.4 sm 尺寸对齐

当使用 `size="sm"` 的组件时，其内部文字默认对齐 xs（12px/20px）规范：

```jsx
<Button size="small">按钮</Button>
```

```css
.ant-btn-sm {
  font-size: 12px;
  line-height: 20px;
}
```

### 附录：字体相关 CSS 变量定义

```css
:root {
  /* Font Family Stack */
  --font-family: pingfang SC, helvetica neue, arial, hiragino sans gb, microsoft yahei ui, microsoft yahei, simsun, sans-serif;

  /* Font Weights */
  --font-weight-regular: 400;
  --font-weight-bold: 600;

  /* Font Sizes & Line Heights */
  --font-size-xs: 12px;
  --line-height-xs: 20px;
  --font-size-md: 14px;
  --line-height-md: 22px;
  --font-size-lg: 16px;
  --line-height-lg: 24px;
  --font-size-xl: 20px;
  --line-height-xl: 28px;
  --font-size-2xl: 24px;
  --line-height-2xl: 32px;
  --font-size-3xl: 30px;
  --line-height-3xl: 38px;
  --font-size-4xl: 36px;
  --line-height-4xl: 44px;
  --font-size-5xl: 48px;
  --line-height-5xl: 56px;
  --font-size-6xl: 56px;
  --line-height-6xl: 64px;
  --font-size-7xl: 64px;
  --line-height-7xl: 72px;
}
```

使用示例：

```css
body {
  font-family: var(--font-family);
  font-weight: var(--font-weight-regular);
}

h1, h2, h3 {
  font-weight: var(--font-weight-bold);
}

.text-body {
  font-size: var(--font-size-md);
  line-height: var(--line-height-md);
}

.text-heading {
  font-size: var(--font-size-lg);
  line-height: var(--line-height-lg);
}
```

## 3. 全局原子规范

### 3.1 圆角（Border Radius）

- 全局锁定为 2px。
- 弹窗（Modal/Dialog）为 4px，是唯一例外。
- 表格组件无圆角，使用 `border-radius: 0`。
- 其他组件统一使用 2px 圆角。

### 3.2 边框色（Border Color）

- 常规状态：`#D3D7DE`。
- 激活/选中状态：`var(--color-blue)`，即 `#1C6EFF`。

### 3.3 投影规范（Shadows）

#### 禁止蓝色发光

- Focus 状态严禁使用 AntD 默认的蓝色外发光阴影。
- 必须使用 `box-shadow: none !important;` 清除默认阴影。

#### 下拉/浮层投影

统一使用：`dropshadow-s2: 0 4px 16px rgba(30, 35, 43, 0.14)`。

适用场景：下拉菜单、弹出层、工具提示等。

### 3.4 交互手势

- 适用元素：所有可点击元素，包括按钮、导航、下拉框和图标。
- 强制要求：悬浮时鼠标必须切换为 Pointer 手势。
- 实现方式：`cursor: pointer !important;`。

按钮组件使用 idux Button 组件。

### 3.5 输入控件 Placeholder 规范

- 适用控件：输入框（Input）、选择框（Select）、搜索框（Input.Search）。
- 字号：12px，与默认字体一致。
- 颜色：辅助色 graphite（`#A1A7B3`）。

```css
.ant-input::placeholder,
.ant-select-selection-placeholder,
.ant-input-search::placeholder {
  font-size: 12px !important;
  color: #A1A7B3 !important;
}
```

### 3.6 输入类控件内容内边距规范

1. 普通输入框、选择器、搜索框、数字输入框的输入内容左内边距统一为 12px。
2. Placeholder 的左起点必须与输入内容左起点一致。
3. 不允许出现普通输入框 12px、选择器 16px、搜索框 20px 这类不一致情况。
4. 带 prefix 图标的搜索框：图标左边缘距离输入框左边缘 12px，图标尺寸 16px，图标与 placeholder/输入文字之间间距 8px。
5. 带 suffix、showCount、allowClear 的输入框由外层 wrapper 负责 12px 内边距，内部 input 不再重复设置 padding。
6. Select 的 placeholder 和已选文本也必须从 12px 起始。
7. Select 的下拉箭头区域单独预留，不影响左侧 placeholder 起点。

## 4. 间距规范

### 4.1 基础间距系统

#### 4.1.1 间距层级

| 层级 | 值 | 用途场景 |
|-----|---|---------|
| XS | 4px | 图标与文字、小组件内部 |
| S | 8px | 默认间距、组件间、表单项 |
| M | 12px | 单元格文字左右间距、按钮组内部 |
| L | 16px | 表单 Label 间距、区块间 |
| XL | 24px | 模块间、大区块间距 |
| XXL | 32px | 页面级大间距 |

#### 4.1.2 默认间距原则

- 组件间默认间距：8px。
- 表单行间距：8px。
- 表单 Label 间距：16px。

### 4.2 组件内部间距

#### 4.2.1 图标与文字间距

- 默认间距：4px。
- 适用场景：按钮、菜单、列表项等包含图标的元素。

#### 4.2.2 单元格文字间距

- 左右间距：12px。
- 上下间距：8px（行高）。

#### 4.2.3 按钮组内部间距

- 按钮之间：8px。
- 按钮组与相邻元素：16px。

### 4.3 页面级间距

#### 4.3.1 模块间距

- 模块之间：24px。
- 大区块之间：32px。

#### 4.3.2 标题与内容间距

- 标题与下方内容：16px。
- 标题与上方内容：8px。

## 基础视觉审计清单

- [ ] 颜色使用 SeerDesign Token，未随意新增同义色值。
- [ ] 字体调用顺序符合字体栈规范。
- [ ] 字重仅使用 400 或 600。
- [ ] 所有文字显式声明行高，且行高等于字号加 8px。
- [ ] 组件圆角符合 2px 全局规则、4px 弹窗例外和表格无圆角规则。
- [ ] Focus 状态没有蓝色外发光阴影。
- [ ] 下拉、浮层和工具提示使用规定投影。
- [ ] 可点击元素使用 Pointer 手势。
- [ ] 输入控件 Placeholder 使用 12px 和 graphite 色。
- [ ] 输入类控件内容左内边距统一为 12px。
- [ ] 组件间、表单行、区块和页面级间距符合对应层级。
