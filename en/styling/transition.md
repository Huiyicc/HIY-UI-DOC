---
title: Style Transitions
---

# Style Transitions

State transitions like hover and press animate color and opacity changes instead of applying instantly.

```cpp
button.style({.transition = 180});   // milliseconds
```

`transition` applies to background, border, text color, and overall opacity. `0` disables transition.

## Custom transitions

Specify property scope, delay, or easing with `acquireTransition()`:

```cpp
auto *transition = acquireTransition({
    .props = TransitionProps::All,
    .duration = 180,
    .ease = Ease::InOut,
});
```

| `TransitionCfg` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `props` | `TransitionProps` | `All` | Which properties participate in transition |
| `duration` | `uint32_t` | `0` | Duration in milliseconds; `0` uses theme `AnimDuration` |
| `delay` | `uint32_t` | `0` | Delay in milliseconds |
| `ease` | `Ease` | `InOut` | Easing curve |

| `TransitionProps` Value | Participating properties |
| --- | --- |
| `BgColor` | Background color and opacity |
| `All` | Background, border, text color, and overall opacity |
| `Indicator` | Indicator background and border |
| `Scrollbar` | Scrollbar opacity, size, and position |
| `Knob` | Knob padding and shadow |

- Same configuration returns same pointer, valid until process exit, no need to release.
- Returns `nullptr` when global animation is off.
- `clearTransitionPool()` empties all created transitions, useful for testing and hot reload.

## Related Pages

- [Style](/en/styling/style)
- [Animation](/en/widgets/animation)
