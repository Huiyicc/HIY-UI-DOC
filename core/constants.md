---
title: 常量
---

# 常量

## 哨兵值

哨兵值是表示"自动"或"未设置"的特殊常量，只能用在文档说明支持它的字段和参数上。

```cpp
Button({.text = "保存", .width = HIYUI_AUTO, .bg = HIYUI_DEFAULT});
```

| 常量 | 值 | 用于 | 含义 |
| --- | --- | --- | --- |
| `HIYUI_AUTO` | `-1` | 尺寸 | 按内容自动计算；用作最大尺寸时表示不限 |
| `HIYUI_DEFAULT` | `0xFFFFFFFE` | 颜色 | 使用主题颜色，随主题切换 |
| `HIYUI_NONE` | `0xFFFFFFFF` | 颜色 | 未设置 |
| `HIYUI_TRANSPARENT` | `0xFFFFFFFD` | 颜色 | 透明，不使用主题颜色 |
| `HIYUI_NONE_INT` | `-2` | 整数 | 未设置 |
| `HIYUI_DEFAULT_INT` | `-3` | 整数 | 恢复组件默认值 |
| `HIYUI_RADIUS_CIRCLE` | `-4` | 圆角 | 圆角半径为短边的一半 |
| `HIYUI_NO_SELECTION` | `-1` | 索引 | 没有选中项 |
| `HIYUI_VIDEO_TIME_UNKNOWN` | `-1` | 视频时间（毫秒） | 时长未知 |
| `HIYUI_CHART_POINT_NONE` | `2147483647` | ComboChart 数据 | 缺失值，保留分类位置 |
| `HIYUI_CHART_SERIES_NONE` | `-1` | ComboChart 系列 | 添加系列失败 |
| `HIYUI_CHART_CATEGORY_NONE` | `-1` | ComboChart 选择 | 没有选中的分类 |

- `HIYUI_DEFAULT_INT` 可用于 `fontSize()`、`radius()`、`padding()`、`margin()`、`opacity()`、`borderWidth()` 和单边内外边距方法。
- `Video::durationMs()` 在视频未加载或时长未知时返回 `HIYUI_VIDEO_TIME_UNKNOWN`，此时不能用它计算播放进度。该常量只在启用 FFmpeg 时提供。

## 布局枚举

| 枚举 | 用途 | 值 |
| --- | --- | --- |
| `Align` | 主轴或交叉轴对齐 | `Start`、`Center`、`End`、`SpaceBetween`、`SpaceAround`、`SpaceEvenly` |
| `Anchor` | 相对父组件的九宫格位置 | `TopLeft`、`TopCenter`、`TopRight`、`LeftCenter`、`Center`、`RightCenter`、`BottomLeft`、`BottomCenter`、`BottomRight` |
| `Direction` | 排列方向 | `Row`、`Column` |
| `FlexFlow` | Flex 方向与换行 | `Row`、`Column`、`RowWrap`、`ColumnWrap`、`RowReverse`、`ColumnReverse` |
| `TextAlign` | Checkbox、Radio、Dropdown 的文字对齐 | `Left`、`Center`、`Right` |
| `IndicatorSide` | Checkbox、Radio 的勾选框位置 | `Left`、`Right` |

## ScrollMode

| 值 | 说明 |
| --- | --- |
| `Off` | 不能滚动 |
| `Auto` | 内容超出时可以滚动，方向随内容 |
| `Horizontal` | 只能横向滚动 |
| `Vertical` | 只能纵向滚动 |
| `Both` | 横向、纵向都可以滚动 |

## Transition

窗口切换页面时的动画：

| 值 | 说明 |
| --- | --- |
| `None` | 无动画 |
| `SlideLeft` | 从右向左滑入 |
| `SlideRight` | 从左向右滑入 |
| `SlideUp` | 从下向上滑入 |
| `SlideDown` | 从上向下滑入 |
| `Fade` | 淡入淡出 |

完整枚举见 [API 参考](/api-reference/)。
