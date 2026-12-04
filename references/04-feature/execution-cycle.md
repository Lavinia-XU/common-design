# 执行周期配置

## 场景说明

执行周期配置用于在创建任务、策略配置、定时任务配置等表单中设置任务触发频率。组件通过周期类型选择框联动展示补充配置，使用户可以在每天、每周、每月三种粒度中快速完成周期规则和执行时间设置。

## 使用位置

- 常见页面：新建任务、编辑任务、策略创建、定时任务配置。
- 常见字段组：执行方式为“周期执行”时展示在执行方式下方。
- 默认 Label：执行周期。
- 默认周期类型：每天。
- 默认执行时间：00:00:00。

## 功能契约

本契约为机器可读的结构断言，供 AI 在生成或校验设计稿时逐条对照执行周期配置项的结构。

- 执行周期是**1 个表单配置项**：仅 1 个 Label、1 个横向控件容器，容器内 2-3 个控件共享该 Label。字段定义表中的「周期类型」「周期补充配置」「执行时间」是同一配置项内的逻辑数据字段，**不是 3 个独立表单配置项**。
- 除 `tunable` 列出的项外，其余结构（字段数、容器数、布局方向、字段级组件、必含组件、变体联动）均不可调整。
- 组件约束按字段绑定，不仅按功能汇总。文档中“多选选择框”专指 `IxSelect` 的多选下拉形态，不得理解为复选框组或平铺复选框。

```json
{
  "feature": "execution-cycle",
  "formField": {
    "count": 1,
    "label": "执行周期"
  },
  "container": {
    "type": "flexRow",
    "count": 1,
    "gap": 8,
    "nowrap": true,
    "controlHeight": 32
  },
  "requiredComponents": ["IxSelect", "IxTimePicker"],
  "controlComponents": {
    "cycleType": {
      "label": "周期类型",
      "component": "IxSelect",
      "selection": "single",
      "required": true,
      "forbiddenComponents": ["IxCheckbox", "IxRadio", "IxRadioGroup"]
    },
    "weeklyDays": {
      "label": "周几",
      "component": "IxSelect",
      "selection": "multiple",
      "display": "dropdown",
      "requiredWhen": "cycleType=每周",
      "forbiddenComponents": ["IxCheckbox", "IxRadio", "IxRadioGroup"]
    },
    "monthlyDates": {
      "label": "日期",
      "component": "IxSelect",
      "selection": "multiple",
      "display": "dropdown",
      "requiredWhen": "cycleType=每月",
      "forbiddenComponents": ["IxCheckbox", "IxRadio", "IxRadioGroup"]
    },
    "executionTime": {
      "label": "执行时间",
      "component": "IxTimePicker",
      "required": true,
      "forbiddenComponents": ["IxInput", "IxSelect"]
    }
  },
  "variants": [
    {
      "id": "daily",
      "trigger": "cycleType=每天",
      "controls": 2,
      "requiredControlComponents": {
        "cycleType": "IxSelect(single)",
        "executionTime": "IxTimePicker"
      },
      "requiredAsciiTokens": ["周期类型选择框", "时间选择器"],
      "layout": "两个选择框平分容器宽度",
      "wireframeRef": "references/04-feature/execution-cycle.md#ec-daily-wireframe"
    },
    {
      "id": "weekly",
      "trigger": "cycleType=每周",
      "controls": 3,
      "requiredControlComponents": {
        "cycleType": "IxSelect(single)",
        "weeklyDays": "IxSelect(multiple dropdown)",
        "executionTime": "IxTimePicker"
      },
      "requiredAsciiTokens": ["周期类型选择框", "周几多选选择框", "时间选择器"],
      "layout": "选择框1和选择框3固定最小宽度，中间多选选择框占据剩余空间",
      "wireframeRef": "references/04-feature/execution-cycle.md#ec-weekly-wireframe"
    },
    {
      "id": "monthly",
      "trigger": "cycleType=每月",
      "controls": 3,
      "requiredControlComponents": {
        "cycleType": "IxSelect(single)",
        "monthlyDates": "IxSelect(multiple dropdown)",
        "executionTime": "IxTimePicker"
      },
      "requiredAsciiTokens": ["周期类型选择框", "日期多选选择框", "时间选择器", "1-28", "最后一天", "每行展示7个数字"],
        "lastDayOption": { "enabled": true, "adaptation": "自动适配各月实际天数，与数字日期可同时选中" },
      "layout": "选择框1和选择框3固定最小宽度，中间多选选择框占据剩余空间",
      "wireframeRef": "references/04-feature/execution-cycle.md#ec-monthly-wireframe"
    }
  ],
  "variantSwitch": {
    "drivenBy": "周期类型选择框的值",
    "note": "控件数量由周期类型联动决定，不由业务增减"
  },
  "constraints": {
    "oneLine": true,
    "nowrap": true,
    "singleLabel": true,
    "horizontalLayout": true,
    "dayRange": { "min": 1, "max": 28, "reason": "数字仅提供1-28，29/30/31因各月天数不同不提供；月末执行使用最后一天选项自动适配" },
    "panelGridPerRow": 7
  },
  "tunable": [
    "label.text（业务可改文案，改后回显文案同步）",
    "defaults.cycleType（默认周期类型可改）",
    "defaults.time（默认执行时间可改）"
  ],
  "forbiddenStructures": [
    { "type": "threeFields", "desc": "把执行周期拆成3个带独立Label的表单配置项" },
    { "type": "splitLabels", "desc": "给容器内每个控件单独配Label或单独成行" },
    { "type": "stackedLayout", "desc": "选择框纵向堆叠或换行展示" },
    { "type": "dropDayRangeLimit", "desc": "日期面板超出1-28（如提供1-31）" },
    { "type": "replaceSelectWithCheckbox", "desc": "用IxCheckbox或平铺复选框替代每周周几/每月日期的IxSelect多选下拉" },
    { "type": "replaceSelectWithRadio", "desc": "用IxRadio或IxRadioGroup替代周期类型的IxSelect单选下拉" },
    { "type": "replaceTimePicker", "desc": "用IxInput或IxSelect替代执行时间的IxTimePicker" }
  ]
}
```

## 控件结构

执行周期配置由 2-3 个选择框横向排列组成。周期类型为“每天”时展示 2 个选择框；周期类型为“每周”或“每月”时展示 3 个选择框。字段组件固定为：周期类型使用 `IxSelect` 单选下拉；周几和日期使用 `IxSelect` 多选下拉；执行时间使用 `IxTimePicker`。不得将这些选择框替换为 `IxCheckbox`、`IxRadio`、`IxRadioGroup` 或普通输入框。

### 每天 {#ec-daily-wireframe}

```text
┌─────────────────┐  8px  ┌─────────────────┐
│ 选择框1：每天     │       │ 选择框3：时间     │
│ 平分容器宽度      │       │ 平分容器宽度      │
└─────────────────┘       └─────────────────┘
```

- 展示项：周期类型 `IxSelect` 单选下拉 + 时间 `IxTimePicker`。
- 宽度规则：两个选择框平分容器宽度。
- 适用表达：每天固定时间执行。

### 每周 {#ec-weekly-wireframe}

```text
┌──────────┐  8px  ┌───────────────────┐  8px  ┌─────────────────┐
│ 选择框1   │       │ 选择框2：周几多选   │       │ 选择框3：时间     │
│ 固定宽度  │       │ 自适应剩余空间      │       │ 固定最小宽度      │
└──────────┘       └───────────────────┘       └─────────────────┘
```

- 展示项：周期类型 `IxSelect` 单选下拉 + 周几 `IxSelect` 多选下拉 + 时间 `IxTimePicker`。
- 宽度规则：选择框1和选择框3固定最小宽度，选择框2占据剩余空间。
- 适用表达：每周指定星期几固定时间执行。

### 每月 {#ec-monthly-wireframe}

```text
┌──────────┐  8px  ┌───────────────────┐  8px  ┌─────────────────┐
│ 选择框1   │       │ 选择框2：日期多选   │       │ 选择框3：时间     │
│ 固定宽度  │       │ 自适应剩余空间      │       │ 固定最小宽度      │
└──────────┘       └───────────────────┘       └─────────────────┘
```

- 展示项：周期类型 `IxSelect` 单选下拉 + 日期 `IxSelect` 多选下拉 + 时间 `IxTimePicker`。
- 宽度规则：选择框1和选择框3固定最小宽度，选择框2占据剩余空间。
- 适用表达：每月指定日期固定时间执行。

## 字段定义

| 字段 | 控件 | 显示条件 | 默认值 | 关键规则 |
|---|---|---|---|---|
| 周期类型 | `IxSelect` 单选下拉 | 始终显示 | 每天 | 选项为每天、每周、每月；切换后联动补充配置；不得使用 `IxRadio` / `IxRadioGroup`。 |
| 周期补充配置 | `IxSelect` 多选下拉 | 每周或每月时显示 | 无 | 每周展示周几多选；每月展示1-28日期多选与最后一天选项；不得使用 `IxCheckbox` 或平铺复选框。 |
| 执行时间 | `IxTimePicker` | 始终显示 | 00:00:00 | 必须完整显示时、分、秒，不得使用 `IxInput` 或 `IxSelect` 替代。 |

### 周期类型选择框

- 用途：选择执行周期粒度。
- 类型：单选。
- 组件：`IxSelect` 单选下拉。
- 高度：32px。
- 选项：每天、每周、每月。
- 默认值：每天。
- 切换规则：
  - 选择每天：隐藏周期补充配置，仅保留周期类型和执行时间。
  - 选择每周：展示周几多选。
  - 选择每月：展示日期多选。

### 周期补充配置选择框

- 显示条件：仅当周期类型为每周或每月时显示。
- 组件：`IxSelect` 多选下拉；“多选选择框”在本功能中固定指此形态，不使用 `IxCheckbox` 或平铺复选框替代。
- 高度：32px。
- 与前后选择框间距：8px。
- 宽度：自适应，占据剩余空间。
- 默认值：无；是否默认选中由业务规则决定。

#### 每周模式

- 类型：多选。
- 组件：`IxSelect` 多选下拉。
- 选项：周一、周二、周三、周四、周五、周六、周日。
- 交互：支持选择一个或多个星期；已选项以多选 Tag 或选择框内摘要展示。
- 校验：如果业务要求周期执行必须可触发，则至少选择一个星期。

#### 每月模式

- 类型：多选，带数字面板。
- 组件：`IxSelect` 多选下拉，展开后承载数字面板。
- 选项：1-28 与最后一天。
- 交互：支持选择一个或多个日期；已选项以多选 Tag 或选择框内摘要展示。
- 最后一天：自动适配各月实际天数（含闰年2月），与数字日期可同时选中。
- 校验：如果业务要求周期执行必须可触发，则至少选择一个日期。
- 日期范围限制：数字仅提供1-28，避免不同月份天数差异导致29/30/31不可执行；需要月末执行时选择最后一天选项。

### 每月数字面板

点击每月日期选择框后弹出数字选择面板：

```text
┌──────────────────────────────────────┐
│  1   2   3   4   5   6   7          │
│  8   9  10  11  12  13  14          │
│ 15  16  17  18  19  20  21          │
│ 22  23  24  25  26  27  28          │
│ ──────────────────────────────────  │
│              [ 最后一天 ]            │
└──────────────────────────────────────┘
```

- 每行展示7个数字，共4行。
- 面板底部提供最后一天选项，与数字日期并列可选。
- 数字范围为1-28。
- 每个数字可点击选中，再次点击取消选中。
- 选中态样式与多选选择框的选中 Tag 风格保持一致。
- 面板关闭后，选择框中展示已选日期摘要；已选项较多时使用省略、折叠或“已选N项”。

### 执行时间选择框

- 用途：设置任务执行时间。
- 类型：时间选择器。
- 组件：`IxTimePicker`。
- 高度：32px。
- 默认值：00:00:00。
- 展示格式：时:分:秒。
- 宽度要求：必须保证时、分、秒完整显示，不得截断。

## 宽度分配规则

| 周期类型 | 选择框数量 | 选择框1 | 选择框2 | 选择框3 |
|---|---:|---|---|---|
| 每天 | 2 | flex: 1，平分容器 | 不展示 | flex: 1，平分容器 |
| 每周 | 3 | 固定最小宽度，确保每天/每周/每月完整可读 | flex: 1，自适应剩余空间 | 固定最小宽度，确保时分秒完整可读 |
| 每月 | 3 | 固定最小宽度，确保每天/每周/每月完整可读 | flex: 1，自适应剩余空间 | 固定最小宽度，确保时分秒完整可读 |

核心原则：

- 只有2个选择框时，周期类型选择框和时间选择框平分容器宽度。
- 有3个选择框时，周期类型选择框和时间选择框只占必要宽度，中间补充配置选择框占据剩余空间。
- 多选内容通常比单选和时间更长，应优先把弹性空间分配给补充配置选择框。

## 布局与交互约束

- 所有选择框必须在一行内展示，禁止换行。
- 选择框之间的间距统一为8px。
- 所有选择框高度统一为32px。
- 周期类型切换时，周期补充配置的显示和隐藏应平滑，不得造成明显布局跳动。
- 时间选择框在任何周期类型下都必须完整显示时、分、秒。
- 容器宽度不足时，优先压缩中间补充配置选择框，并通过已选摘要、省略或气泡展示完整内容；不要截断周期类型和时间。

## 实现建议

```css
.ExecuteCycleControl {
  display: flex;
  align-items: center;
  width: 100%;
  gap: 8px;
  flex-wrap: nowrap;
}

/* 每天：2 个选择框平分 */
.ExecuteCycleControl--daily .周期选择框,
.ExecuteCycleControl--daily .时间选择框 {
  flex: 1 1 0;
  min-width: 0;
}

/* 每周/每月：3 个选择框，中间自适应 */
.ExecuteCycleControl--weekly .周期选择框,
.ExecuteCycleControl--weekly .时间选择框,
.ExecuteCycleControl--monthly .周期选择框,
.ExecuteCycleControl--monthly .时间选择框 {
  flex: 0 0 auto;
}

.ExecuteCycleControl--weekly .补充选择框,
.ExecuteCycleControl--monthly .补充选择框 {
  flex: 1 1 0;
  min-width: 0;
}
```

## 文案与数据回显

- Label 使用“执行周期”。
- 周期类型回显：每天、每周、每月。
- 每周结果可回显为“每周一、周三 00:00:00”或“每周 周一/周三 00:00:00”，按产品文案风格统一。
- 每月结果可回显为“每月1日、15日 00:00:00”或“每月 1/15 00:00:00”，按产品文案风格统一；选中最后一天时回显“每月最后一天 00:00:00”。
- 未配置完整时，在表单内给出字段级提示，避免保存后才提示泛化错误。

## 检查清单

- [ ] Label默认为“执行周期”。
- [ ] 控件高度均为32px。
- [ ] 选择框间距为8px。
- [ ] 所有选择框一行展示，不允许换行。
- [ ] 周期类型选项为每天、每周、每月，默认每天。
- [ ] 选择每天时，仅显示周期类型选择框和时间选择框，二者平分宽度。
- [ ] 选择每周时，中间显示周几多选选择框。
- [ ] 周期类型使用 `IxSelect` 单选下拉，不得使用 `IxRadio` / `IxRadioGroup`。
- [ ] 周几使用 `IxSelect` 多选下拉，不得使用 `IxCheckbox` 或平铺复选框。
- [ ] 周几多选选项覆盖周一到周日。
- [ ] 选择每月时，中间显示日期多选选择框。
- [ ] 日期使用 `IxSelect` 多选下拉，不得使用 `IxCheckbox` 或平铺复选框。
- [ ] 日期多选弹出数字面板，范围为1-28，每行7个。
- [ ] 数字面板中每个数字可点击选中和取消选中。
- [ ] 数字面板包含最后一天选项，可自动适配各月实际天数。
- [ ] 时间选择器默认值为00:00:00。
- [ ] 执行时间使用 `IxTimePicker`，不得使用 `IxInput` 或 `IxSelect` 替代。
- [ ] 时间选择框宽度确保时分秒完整显示。
- [ ] 3个选择框时，选择框1和选择框3固定最小宽度，选择框2自适应占剩余空间。
- [ ] 周期类型切换时布局过渡平滑，无明显跳动。
