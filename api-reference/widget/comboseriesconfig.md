---
title: "ComboSeriesConfig"
---

# ComboSeriesConfig <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/widget/chart/combo_chart.h>`

**命名空间：** `hiyui`

系列配置；线、点和面积属性仅适用于 Line/Curve。

## 公开成员

### yAxis

```cpp
ComboYAxis yAxis
```

Secondary 要求图表开启 dualYAxis。

### lineWidth

```cpp
int lineWidth
```

逻辑像素，必须大于零。

### pointRadius

```cpp
int pointRadius
```

逻辑像素，非负。
