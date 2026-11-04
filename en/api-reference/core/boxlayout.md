---
title: "BoxLayout"
---

# BoxLayout <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/core/box_layout.h>`

**Namespace:** `hiyui`

组件盒模型及 Flex 配置，尺寸与边距使用逻辑像素。 Auto 宽度占满块布局可用空间，高度随内容；Image 按固有尺寸与比例测量。百分比高度需要已确定的父级高度。 padding 的 Auto 保留组件内边距；borderBox 为 false 时尺寸不含边框和内边距。 尺寸和内边距的基础值须非负，外边距和偏移可为负；有限数值的绝对值不超过 1000000。 grow/shrink 须非负；配置控制尺寸、外边距与子项布局，不与 layoutRules 同时控制这些字段。

## Public Members

### order

```cpp
int order
```

Flex 内按升序排列，相同值保留进入该父级时的顺序。

### rowGap

```cpp
float rowGap
```

Flex 行间距，非负逻辑像素；Column 中为相邻子项间距。

### columnGap

```cpp
float columnGap
```

Flex 列间距，非负逻辑像素；Row 中为相邻子项间距。

### marginCollapse

```cpp
BoxMarginCollapse marginCollapse
```

仅作用于 Block；布局根、Flex 子项及非 Visible 溢出容器不与子项折叠，文字与内容测量组件不穿透折叠。

### overflowX

```cpp
BoxOverflow overflowX
```

一轴为 Visible、另一轴为非 Visible 时，Visible 计算为 Auto。

### inset

```cpp
BoxEdges inset
```

相对定位移动流中位置；绝对定位相对直接父级内边框，不占流空间。百分比按对应轴计算；left/top 决定双侧指定时的起点。
