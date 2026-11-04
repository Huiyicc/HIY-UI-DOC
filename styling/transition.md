---
title: 样式过渡
---

# 样式过渡

悬停、按下等状态切换时，颜色和透明度逐渐变化。

```cpp
button.style({.transition = 180});   // 毫秒
```

`transition` 作用于背景、边框、文字颜色和整体透明度。`0` 关闭过渡。

## 自定义过渡

需要指定属性范围、延迟或缓动曲线时，用 `acquireTransition()`：

```cpp
auto *transition = acquireTransition({
    .props = TransitionProps::All,
    .duration = 180,
    .ease = Ease::InOut,
});
```

| `TransitionCfg` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `props` | `TransitionProps` | `All` | 哪些属性参与过渡 |
| `duration` | `uint32_t` | `0` | 时长，毫秒；`0` 使用主题的 `AnimDuration` |
| `delay` | `uint32_t` | `0` | 延迟，毫秒 |
| `ease` | `Ease` | `InOut` | 缓动曲线 |

| `TransitionProps` 值 | 参与过渡的属性 |
| --- | --- |
| `BgColor` | 背景颜色和透明度 |
| `All` | 背景、边框、文字颜色和整体透明度 |
| `Indicator` | 指示器背景和边框 |
| `Scrollbar` | 滚动条透明度、尺寸和位置 |
| `Knob` | 滑块内边距和阴影 |

- 配置相同的调用返回同一个指针，程序退出前一直有效，无需释放。
- 全局动画关闭时返回 `nullptr`。
- `clearTransitionPool()` 清空所有已创建的过渡，用于测试和热重载。

## 相关页面

- [Style](/styling/style)
- [动画](/widgets/animation)
