---
title: Animation
---

# Animation

| Need | Use |
| --- | --- |
| Smooth transition when style changes | Property transition `transitionBg()`、`transitionAll()` |
| Change a value over time | `Anim` |
| Redraw frame by frame | `CustomDraw` with `fps` |
| Execute callback periodically | `Timer` |

## Property Transition

Background color transitions to new color over 180 milliseconds:

```cpp
button.transitionBg(180);
button.bg(0x3367D6);
```

`transitionAll(ms)` sets the same duration for all style properties that support transitions.

## Anim

Change an integer from start to end value over a time period, calling `exec` each frame. Header file `<hiyui/anim/anim.h>`.

```cpp
const auto apply = +[](void *target, int32_t v) {
  *static_cast<int32_t *>(target) = v;
};
Anim(&value, apply).values(0, 100).duration(200).start();
```

`value` is an `int32_t` held by the application and must remain valid during animation.

| Method | Returns | Description |
| --- | --- | --- |
| `Anim(target, exec)` | — | `exec` signature is `void(void *target, int32_t value)` |
| `values(from, to)` | `Anim &` | Start and end values |
| `duration(ms)` | `Anim &` | Duration in milliseconds |
| `delay(ms)` | `Anim &` | Wait before starting in milliseconds |
| `ease(Ease)` | `Anim &` | Easing curve, default `Ease::InOut` |
| `playback(ms)` | `Anim &` | Duration to play backward after finish; `0` does not reverse |
| `repeat(count)` | `Anim &` | Play count; `1` for once, `LV_ANIM_REPEAT_INFINITE` for infinite |
| `onFinished(cb)` | `Anim &` | Called once when normal playback completes; not called if stopped or replaced |
| `onRemoved(cb)` | `Anim &` | Called once when animation ends, whether normal, stopped, or replaced |
| `start()` | `lv_anim_t *` | Start playback; no need to save return value |
| `Anim::running(target, exec = nullptr)` | `bool` | Is playing, including delay phase |
| `Anim::retarget(target, exec, to)` | `bool` | Change end point, continue from current progress; returns `false` if no matching animation |
| `Anim::stop(target, exec)` | `void` | Stop animation |

When `exec` is `nullptr`, `running()` and `stop()` match all animations on that target.

`cb` signature is `void(void *target)`. When normal completion occurs, `onFinished` is called first, then `onRemoved`.

:::warning
- Call `Anim::stop()` before freeing `target`, or free in `onRemoved`.
- `Anim` does not read the animation switch from theme. When animations are disabled, the caller directly sets the final value.
:::

### Easing

`Ease` provides linear, polynomial, sine, exponential, circular, bounce, back, and elastic curves. `AngleLerp` and `Impact` are only available via `Easing::at()`; when passed to `Anim` they are treated as linear.

## Frame-by-Frame Drawing

`CustomDraw` refreshes at the specified frame rate when `fps` is greater than `0`:

```cpp
CustomDraw canvas({.fps = 60});
```

| Method | Description |
| --- | --- |
| `fps(int)` | Change frame rate; `0` for static drawing |
| `start()`、`stop()` | Start, stop frame-by-frame refresh |
| `Painter::tick(float dt)` | Called each frame; `dt` is seconds since last frame |

Drawing still occurs in `paint()`. See [Custom Drawing](/en/widgets/custom-drawing).

## Timer

Execute callback periodically on the UI thread. Header file `<hiyui/misc/timer.h>`.

```cpp
Timer timer;
timer.start(1000, [] { refreshClock(); });
```

| Method | Returns | Description |
| --- | --- | --- |
| `start(periodMs, callback)` | `void` | Start or replace callback; `0` is equivalent to `stop()` |
| `stop()` | `void` | Stop; repeated calls have no effect |
| `active()` | `bool` | Is running |

`Timer` automatically stops when destroyed, is movable, not copyable. Callback can stop or destroy the `Timer`.

## Related Pages

- [Transition](/en/styling/transition)
- [Custom Drawing](/en/widgets/custom-drawing)
