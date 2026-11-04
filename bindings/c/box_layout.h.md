---
title: "box_layout.h"
---

# box_layout.h <Badge type="info" text="头文件" />

**头文件：** `#include <hiyui/c/box_layout.h>`

## 枚举

### hiyui_box_unit_t

PIXEL 为逻辑像素，PERCENT 的 100 表示完整参考长度。

| 值 | 说明 |
|---|---|
| `HIYUI_BOX_UNIT_AUTO` = 0 |  |
| `HIYUI_BOX_UNIT_PIXEL` |  |
| `HIYUI_BOX_UNIT_PERCENT` |  |

### hiyui_box_flow_t

BLOCK 纵向排列，ROW/COLUMN 使用 Flex。

| 值 | 说明 |
|---|---|
| `HIYUI_BOX_FLOW_BLOCK` = 0 |  |
| `HIYUI_BOX_FLOW_ROW` |  |
| `HIYUI_BOX_FLOW_COLUMN` |  |

### hiyui_box_position_t

| 值 | 说明 |
|---|---|
| `HIYUI_BOX_POSITION_FLOW` = 0 |  |
| `HIYUI_BOX_POSITION_RELATIVE` |  |
| `HIYUI_BOX_POSITION_ABSOLUTE` |  |

### hiyui_box_margin_collapse_t

| 值 | 说明 |
|---|---|
| `HIYUI_BOX_MARGIN_SEPARATE` = 0 |  |
| `HIYUI_BOX_MARGIN_SIBLINGS` |  |
| `HIYUI_BOX_MARGIN_BLOCK` |  |

### hiyui_box_align_t

START/END 跟随排列方向，PHYSICAL_START/END 固定为轴的左上/右下端。

| 值 | 说明 |
|---|---|
| `HIYUI_BOX_ALIGN_AUTO` = 0 |  |
| `HIYUI_BOX_ALIGN_START` |  |
| `HIYUI_BOX_ALIGN_CENTER` |  |
| `HIYUI_BOX_ALIGN_END` |  |
| `HIYUI_BOX_ALIGN_STRETCH` |  |
| `HIYUI_BOX_ALIGN_SPACE_BETWEEN` |  |
| `HIYUI_BOX_ALIGN_SPACE_AROUND` |  |
| `HIYUI_BOX_ALIGN_SPACE_EVENLY` |  |
| `HIYUI_BOX_ALIGN_PHYSICAL_START` |  |
| `HIYUI_BOX_ALIGN_PHYSICAL_END` |  |

### hiyui_box_overflow_t

AUTO 使用按需滚动条，SCROLL 使用常显滚动条，均采用库滚动交互。

| 值 | 说明 |
|---|---|
| `HIYUI_BOX_OVERFLOW_VISIBLE` = 0 |  |
| `HIYUI_BOX_OVERFLOW_HIDDEN` |  |
| `HIYUI_BOX_OVERFLOW_AUTO` |  |
| `HIYUI_BOX_OVERFLOW_SCROLL` |  |
| `HIYUI_BOX_OVERFLOW_DEFAULT` |  |

## 函数

### hiyui_box_layout_init

```c
HIYUI_API void HIYUI_CALL hiyui_box_layout_init(hiyui_box_layout_t *out)
```

初始化自动尺寸、保留内边距、零外边距、shrink=1、BLOCK、START/STRETCH 对齐和 border_box=TRUE；NULL 无操作。

### hiyui_wdg_box_layout

```c
HIYUI_API void HIYUI_CALL hiyui_wdg_box_layout(hiyui_widget_t *widget, const hiyui_box_layout_t *layout)
```

在 UI 线程复制并应用配置，重复调用替换配置；NULL、失效对象或无效配置无操作。 父级内容区应由应用确定，不与 flow/layout_rules 同时控制相同字段。

### hiyui_wdg_clear_box_layout

```c
HIYUI_API void HIYUI_CALL hiyui_wdg_clear_box_layout(hiyui_widget_t *widget)
```

移除盒布局，恢复安装时的布局和溢出设置，尺寸恢复原组件属性；重复调用、NULL 或失效对象无操作。
