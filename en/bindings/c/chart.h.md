---
title: "chart.h"
---

# chart.h <Badge type="info" text="Header" />

**Header:** `#include <hiyui/c/chart.h>`

Chart widgets: line / bar / pie / gauge / waveform / combo

Corresponds to the C++ LineChart, BarChart, PieChart, GaugeChart, WaveformChart, and ComboChart.

## Enums

### hiyui_chart_legend_t

| Value | Description |
|---|---|
| `HIYUI_CHART_LEGEND_DEFAULT` = 0 |  |
| `HIYUI_CHART_LEGEND_NONE` |  |
| `HIYUI_CHART_LEGEND_TOP` |  |
| `HIYUI_CHART_LEGEND_BOTTOM` |  |
| `HIYUI_CHART_LEGEND_LEFT` |  |
| `HIYUI_CHART_LEGEND_RIGHT` |  |

### hiyui_combo_series_type_t

| Value | Description |
|---|---|
| `HIYUI_COMBO_SERIES_LINE` = 0 |  |
| `HIYUI_COMBO_SERIES_BAR` |  |
| `HIYUI_COMBO_SERIES_CURVE` |  |

### hiyui_combo_y_axis_t

| Value | Description |
|---|---|
| `HIYUI_COMBO_Y_PRIMARY` = 0 |  |
| `HIYUI_COMBO_Y_SECONDARY` |  |

### hiyui_chart_sentinel_t

| Value | Description |
|---|---|
| `HIYUI_CHART_POINT_NONE` = 2147483647 |  |
| `HIYUI_CHART_SERIES_NONE` = -1 |  |
| `HIYUI_CHART_CATEGORY_NONE` = -1 |  |

## Type Aliases

### hiyui_chart_tooltip_fn

```c
typedef void(HIYUI_CALL * hiyui_chart_tooltip_fn) (hiyui_widget_t *content, const hiyui_chart_hit_t *hits, int count, void *user_data)
```

Custom tooltip build callback; creates child widgets on content

### hiyui_combo_chart_select_fn

```c
typedef void(HIYUI_CALL * hiyui_combo_chart_select_fn) (int data_index, hiyui_bool_t locked, void *user_data)
```

用户选择或锁定变化；data_index 为零起始分类索引或 HIYUI_CHART_CATEGORY_NONE。

## Functions

### hiyui_line_chart_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_line_chart_create(hiyui_widget_t *parent, const hiyui_line_chart_props_t *props)
```

### hiyui_line_chart_add_series

```c
HIYUI_API int HIYUI_CALL hiyui_line_chart_add_series(hiyui_widget_t *c, const hiyui_chart_series_t *config)
```

### hiyui_line_chart_set_data

```c
HIYUI_API void HIYUI_CALL hiyui_line_chart_set_data(hiyui_widget_t *c, int series_idx, const int32_t *values, int count)
```

### hiyui_line_chart_push_value

```c
HIYUI_API void HIYUI_CALL hiyui_line_chart_push_value(hiyui_widget_t *c, int series_idx, int32_t value)
```

### hiyui_line_chart_clear_series

```c
HIYUI_API void HIYUI_CALL hiyui_line_chart_clear_series(hiyui_widget_t *c, int series_idx)
```

### hiyui_line_chart_set_x_labels

```c
HIYUI_API void HIYUI_CALL hiyui_line_chart_set_x_labels(hiyui_widget_t *c, const char *const *labels, int count)
```

### hiyui_line_chart_set_y_range

```c
HIYUI_API void HIYUI_CALL hiyui_line_chart_set_y_range(hiyui_widget_t *c, int32_t min, int32_t max)
```

### hiyui_bar_chart_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_bar_chart_create(hiyui_widget_t *parent, const hiyui_bar_chart_props_t *props)
```

### hiyui_bar_chart_add_series

```c
HIYUI_API int HIYUI_CALL hiyui_bar_chart_add_series(hiyui_widget_t *c, const hiyui_chart_series_t *config)
```

### hiyui_bar_chart_set_data

```c
HIYUI_API void HIYUI_CALL hiyui_bar_chart_set_data(hiyui_widget_t *c, int series_idx, const int32_t *values, int count)
```

### hiyui_bar_chart_set_x_labels

```c
HIYUI_API void HIYUI_CALL hiyui_bar_chart_set_x_labels(hiyui_widget_t *c, const char *const *labels, int count)
```

### hiyui_bar_chart_set_y_range

```c
HIYUI_API void HIYUI_CALL hiyui_bar_chart_set_y_range(hiyui_widget_t *c, int32_t min, int32_t max)
```

### hiyui_pie_chart_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_pie_chart_create(hiyui_widget_t *parent, const hiyui_pie_chart_props_t *props)
```

### hiyui_pie_chart_set_slices

```c
HIYUI_API void HIYUI_CALL hiyui_pie_chart_set_slices(hiyui_widget_t *c, const hiyui_chart_slice_t *slices, int count)
```

### hiyui_pie_chart_set_slice_value

```c
HIYUI_API void HIYUI_CALL hiyui_pie_chart_set_slice_value(hiyui_widget_t *c, int idx, float value)
```

### hiyui_gauge_chart_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_gauge_chart_create(hiyui_widget_t *parent, const hiyui_gauge_chart_props_t *props)
```

### hiyui_gauge_chart_set_value

```c
HIYUI_API void HIYUI_CALL hiyui_gauge_chart_set_value(hiyui_widget_t *c, float value, hiyui_notify_t notify)
```

### hiyui_gauge_chart_get_value

```c
HIYUI_API float HIYUI_CALL hiyui_gauge_chart_get_value(hiyui_widget_t *c)
```

### hiyui_gauge_chart_set_range

```c
HIYUI_API void HIYUI_CALL hiyui_gauge_chart_set_range(hiyui_widget_t *c, float min, float max, hiyui_notify_t notify)
```

### hiyui_waveform_chart_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_waveform_chart_create(hiyui_widget_t *parent, const hiyui_waveform_chart_props_t *props)
```

### hiyui_waveform_chart_add_channel

```c
HIYUI_API int HIYUI_CALL hiyui_waveform_chart_add_channel(hiyui_widget_t *c, const hiyui_chart_channel_t *config)
```

### hiyui_waveform_chart_push_value

```c
HIYUI_API void HIYUI_CALL hiyui_waveform_chart_push_value(hiyui_widget_t *c, int channel_idx, float value)
```

### hiyui_waveform_chart_push_values

```c
HIYUI_API void HIYUI_CALL hiyui_waveform_chart_push_values(hiyui_widget_t *c, int channel_idx, const float *values, size_t count)
```

### hiyui_waveform_chart_set_viewport

```c
HIYUI_API void HIYUI_CALL hiyui_waveform_chart_set_viewport(hiyui_widget_t *c, size_t start_idx, size_t end_idx)
```

### hiyui_waveform_chart_view_all

```c
HIYUI_API void HIYUI_CALL hiyui_waveform_chart_view_all(hiyui_widget_t *c)
```

### hiyui_waveform_chart_view_latest

```c
HIYUI_API void HIYUI_CALL hiyui_waveform_chart_view_latest(hiyui_widget_t *c, size_t window_size)
```

### hiyui_waveform_chart_set_y_range

```c
HIYUI_API void HIYUI_CALL hiyui_waveform_chart_set_y_range(hiyui_widget_t *c, float min, float max)
```

### hiyui_waveform_chart_channel_size

```c
HIYUI_API size_t HIYUI_CALL hiyui_waveform_chart_channel_size(hiyui_widget_t *c, int channel_idx)
```

### hiyui_waveform_chart_refresh

```c
HIYUI_API void HIYUI_CALL hiyui_waveform_chart_refresh(hiyui_widget_t *c)
```

### hiyui_combo_axis_init

```c
HIYUI_API void HIYUI_CALL hiyui_combo_axis_init(hiyui_combo_axis_t *config)
```

写入 C++ 默认配置；空指针无操作。

### hiyui_combo_series_init

```c
HIYUI_API void HIYUI_CALL hiyui_combo_series_init(hiyui_combo_series_t *config)
```

写入 C++ 默认配置；空指针无操作。

### hiyui_combo_chart_props_init

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_props_init(hiyui_combo_chart_props_t *props)
```

写入 C++ 默认配置；空指针无操作。

### hiyui_combo_chart_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_combo_chart_create(hiyui_widget_t *parent, const hiyui_combo_chart_props_t *props)
```

props 为空使用默认配置；非法配置返回空句柄。

### hiyui_combo_chart_add_series

```c
HIYUI_API int HIYUI_CALL hiyui_combo_chart_add_series(hiyui_widget_t *c, const hiyui_combo_series_t *config)
```

config 为空使用默认系列；失败返回 HIYUI_CHART_SERIES_NONE。

### hiyui_combo_chart_set_data

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_data(hiyui_widget_t *c, int series_idx, const int32_t *values, int count)
```

复制数据；零长度清空，负长度、超容量或空指针加正长度不应用。

### hiyui_combo_chart_push_value

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_push_value(hiyui_widget_t *c, int series_idx, int32_t value)
```

### hiyui_combo_chart_clear_series

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_clear_series(hiyui_widget_t *c, int series_idx)
```

### hiyui_combo_chart_set_x_labels

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_x_labels(hiyui_widget_t *c, const char *const *labels, int count)
```

零长度恢复序号标签；超容量、负长度或空指针加正长度不应用。

### hiyui_combo_chart_set_y_range

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_y_range(hiyui_widget_t *c, int32_t min, int32_t max)
```

### hiyui_combo_chart_set_y2_range

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_y2_range(hiyui_widget_t *c, int32_t min, int32_t max)
```

### hiyui_combo_chart_set_series_visible

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_series_visible(hiyui_widget_t *c, int series_idx, hiyui_bool_t visible)
```

### hiyui_combo_chart_set_series_name

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_series_name(hiyui_widget_t *c, int series_idx, const char *text)
```

复制名称并解除翻译绑定；空指针清空名称。

### hiyui_combo_chart_bind_series_name

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_bind_series_name(hiyui_widget_t *c, int series_idx, hiyui_localized_text_t text)
```

复制翻译描述；无效索引无操作。

### hiyui_combo_chart_set_y_axis

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_y_axis(hiyui_widget_t *c, const hiyui_combo_axis_t *config)
```

替换完整配置和文字绑定；空指针或非法范围无操作。

### hiyui_combo_chart_set_y2_axis

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_y2_axis(hiyui_widget_t *c, const hiyui_combo_axis_t *config)
```

替换右轴配置，要求 dual_y_axis；空指针或非法范围无操作。

### hiyui_combo_chart_set_axis_label

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_axis_label(hiyui_widget_t *c, hiyui_combo_y_axis_t axis, const char *text)
```

复制轴标题并解除翻译绑定；空指针清空。

### hiyui_combo_chart_bind_axis_label

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_bind_axis_label(hiyui_widget_t *c, hiyui_combo_y_axis_t axis, hiyui_localized_text_t text)
```

### hiyui_combo_chart_set_axis_unit

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_axis_unit(hiyui_widget_t *c, hiyui_combo_y_axis_t axis, const char *text)
```

复制轴单位并解除翻译绑定；空指针清空。

### hiyui_combo_chart_bind_axis_unit

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_bind_axis_unit(hiyui_widget_t *c, hiyui_combo_y_axis_t axis, hiyui_localized_text_t text)
```

### hiyui_combo_chart_set_viewport

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_set_viewport(hiyui_widget_t *c, int first, int count)
```

first 为零起始分类索引，count 必须为正；视口限制在容量内。

### hiyui_combo_chart_view_all

```c
HIYUI_API void HIYUI_CALL hiyui_combo_chart_view_all(hiyui_widget_t *c)
```

### hiyui_combo_chart_on_select

```c
HIYUI_API int HIYUI_CALL hiyui_combo_chart_on_select(hiyui_widget_t *c, hiyui_combo_chart_select_fn callback, void *user_data, hiyui_destroy_fn destroy, hiyui_event_handle_t **out_handle)
```

追加选择订阅；返回 1 成功，0 失败。 destroy 在解绑、组件销毁或注册失败时释放 user_data，回调内解绑延迟至回调返回后释放。 out_handle 可空；非空时 *out_handle 必须为空，调用方用 hiyui_event_handle_destroy 释放句柄。
