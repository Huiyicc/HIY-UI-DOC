---
title: "ComboChart"
---

# ComboChart <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/chart/combo_chart.h>`

**Namespace:** `hiyui`

多折线、曲线与分组柱形共享分类视口。 包装器析构不销毁已挂载组件；系列与视口操作要求已挂载，无效索引或失效对象不修改状态。

**Inherits:** `hiyui::Chainable< ComboChart >`

## Public Methods

### addSeries

```cpp
int addSeries(ComboSeriesConfig config={})
```

添加系列并复制名称；未挂载、对象失效或配置非法时返回 HIYUI_CHART_SERIES_NONE。

### data

```cpp
ComboChart & data(int seriesIdx, const int32_t *values, int count) &
```

替换整段数据并复制输入；零长度清空，负长度、超容量或空指针加正长度不应用。

### pushValue

```cpp
ComboChart & pushValue(int seriesIdx, int32_t value) &
```

追加至末尾；满容量时丢弃最旧值，不移动其他系列、标签或视口。

### clearSeries

```cpp
ComboChart & clearSeries(int seriesIdx) &
```

清空数据并重置写入位置，保留系列身份和样式。

### seriesVisible

```cpp
ComboChart & seriesVisible(int seriesIdx, bool visible) &
```

改变绘制、范围统计、图例和提示中的可见性。

### seriesName

```cpp
ComboChart & seriesName(int seriesIdx, const char *text) &
```

复制名称并解除对应翻译绑定；空指针清空名称。

### seriesName

```cpp
ComboChart & seriesName(int seriesIdx, const LocalizedText &text) &
```

复制翻译描述并随语言切换更新名称。

### title

```cpp
ComboChart & title(const char *text) &
```

复制标题，支持挂载前调用；空文本收回标题空间。

### xLabels

```cpp
ComboChart & xLabels(const std::vector< std::string > &labels) &
```

复制分类标签，支持挂载前调用；不足部分使用 1 起始序号，超容量不应用。

### yAxis

```cpp
ComboChart & yAxis(ComboAxisConfig config) &
```

替换左轴完整配置和文字绑定，支持挂载前调用；非法范围不应用。

### y2Axis

```cpp
ComboChart & y2Axis(ComboAxisConfig config) &
```

替换右轴完整配置，要求 dualYAxis；非法范围不应用。

### axisLabel

```cpp
ComboChart & axisLabel(ComboYAxis axis, const char *text) &
```

复制轴标题并解除对应翻译绑定；支持挂载前调用。

### axisUnit

```cpp
ComboChart & axisUnit(ComboYAxis axis, const char *text) &
```

复制轴单位并解除对应翻译绑定；支持挂载前调用。

### yRange

```cpp
ComboChart & yRange(int32_t min, int32_t max) &
```

设置左轴手动范围，要求 min &lt; max，保留文字绑定。

### viewport

```cpp
ComboChart & viewport(int first, int count) &
```

设置共享视口，count 必须为正；范围限制在容量内。

### viewAll

```cpp
ComboChart & viewAll() &
```

恢复完整分类视口，不改变数据。

### onSelect

```cpp
ComboChart & onSelect(F &&handler, EventHandle *handle=nullptr) &
```

追加用户选择或锁定变化回调；支持挂载前绑定，EventHandle::off 解除该次绑定。
