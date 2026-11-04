---
title: 动画
---

# 动画

| 需求 | 使用 |
| --- | --- |
| 样式变化时平滑过渡 | 属性过渡 `transitionBg()`、`transitionAll()` |
| 让某个数值随时间变化 | `Anim` |
| 自绘画面逐帧刷新 | `CustomDraw` 的 `fps` |
| 定时执行回调 | `Timer` |

## 属性过渡

背景色在 180 毫秒内过渡到新颜色：

```cpp
button.transitionBg(180);
button.bg(0x3367D6);
```

`transitionAll(ms)` 为所有支持过渡的样式属性设置同一时长。

## Anim

在一段时间内把整数从起始值变到结束值，每帧调用一次 `exec`。头文件 `<hiyui/anim/anim.h>`。

```cpp
const auto apply = +[](void *target, int32_t v) {
  *static_cast<int32_t *>(target) = v;
};
Anim(&value, apply).values(0, 100).duration(200).start();
```

`value` 是应用持有的 `int32_t`，须在动画期间保持有效。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `Anim(target, exec)` | — | `exec` 签名为 `void(void *target, int32_t value)` |
| `values(from, to)` | `Anim &` | 起止值 |
| `duration(ms)` | `Anim &` | 时长，毫秒 |
| `delay(ms)` | `Anim &` | 开始前等待，毫秒 |
| `ease(Ease)` | `Anim &` | 缓动曲线，默认 `Ease::InOut` |
| `playback(ms)` | `Anim &` | 结束后反向播放的时长；`0` 不反向 |
| `repeat(count)` | `Anim &` | 播放次数；`1` 为一次，`LV_ANIM_REPEAT_INFINITE` 为无限 |
| `onFinished(cb)` | `Anim &` | 正常播放完毕时调用一次；被停止或替换时不调用 |
| `onRemoved(cb)` | `Anim &` | 动画结束时调用一次，无论正常结束、被停止还是被替换 |
| `start()` | `lv_anim_t *` | 开始播放；不需要保存返回值 |
| `Anim::running(target, exec = nullptr)` | `bool` | 是否正在播放，等待阶段也算 |
| `Anim::retarget(target, exec, to)` | `bool` | 改变终点，从当前进度继续；没有匹配的动画时返回 `false` |
| `Anim::stop(target, exec)` | `void` | 停止动画 |

`exec` 传 `nullptr` 时，`running()` 和 `stop()` 匹配该目标上的所有动画。

`cb` 签名为 `void(void *target)`。正常结束时先调用 `onFinished`，再调用 `onRemoved`。

:::warning
- 释放 `target` 前调用 `Anim::stop()`，或在 `onRemoved` 中释放。
- `Anim` 不读取主题的动画开关。动画关闭时，由调用方直接设置最终值。
:::

### 缓动

`Ease` 提供线性、多项式、正弦、指数、圆弧、反弹、回弹和弹性曲线。`AngleLerp` 和 `Impact` 只能通过 `Easing::at()` 计算；传给 `Anim` 时按线性处理。

## 逐帧绘制

`CustomDraw` 设置 `fps` 大于 `0` 后按帧率刷新：

```cpp
CustomDraw canvas({.fps = 60});
```

| 方法 | 说明 |
| --- | --- |
| `fps(int)` | 修改帧率；`0` 为静态绘制 |
| `start()`、`stop()` | 开始、停止逐帧刷新 |
| `Painter::tick(float dt)` | 每帧调用一次，`dt` 为距上一帧的秒数 |

画面仍在 `paint()` 中绘制。详见 [自绘组件](/widgets/custom-drawing)。

## Timer

在 UI 线程周期执行回调。头文件 `<hiyui/misc/timer.h>`。

```cpp
Timer timer;
timer.start(1000, [] { refreshClock(); });
```

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `start(periodMs, callback)` | `void` | 开始或替换回调；`0` 等同 `stop()` |
| `stop()` | `void` | 停止；重复调用无效果 |
| `active()` | `bool` | 是否在运行 |

`Timer` 析构时自动停止，可移动，不可复制。回调里可以停止或销毁这个 `Timer`。

## 相关页面

- [过渡](/styling/transition)
- [自绘组件](/widgets/custom-drawing)
