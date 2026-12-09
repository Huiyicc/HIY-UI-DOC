---
title: "ComboChartProps"
---

# ComboChartProps <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/widget/chart/combo_chart.h>`

**Namespace:** `hiyui`

创建配置；非法尺寸、容量、刻度或范围使 init 保持未挂载。

## Public Members

### pointCount

```cpp
int pointCount
```

固定分类容量，必须大于零。

### yTickCount

```cpp
int yTickCount
```

两轴共同的主刻度数量，包含两端，至少为 2。

### barGap

```cpp
int barGap
```

逻辑像素，非负；空间不足时缩小。

### barMaxWidth

```cpp
int barMaxWidth
```

逻辑像素，必须大于零。
