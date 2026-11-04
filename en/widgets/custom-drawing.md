---
title: Custom Drawing
---

# Custom Drawing

Custom drawing combines two types: `CustomDraw` is the widget that carries the drawing, and `Painter` is the drawing strategy implemented by the user. Drawing primitives are provided by [DrawCtx](/en/widgets/draw-ctx).

## Minimal Example

```cpp
struct GradientPainter : Painter {
  void paint(DrawCtx &ctx, const PaintCtx &pc) override {
    Rect area{0, 0, pc.width, pc.height};
    ctx.fillGradientRoundRect(area, Color(pc.theme.primary()),
                              Color(pc.theme.secondary()), pc.px(12), true);
    ctx.drawText("CustomDraw", area, Color(0xFFFFFF), pc.px(20), true, true);
  }
};

CustomDraw draw({.width = 220, .height = 64});
draw.init(parent).painter(std::make_unique<GradientPainter>());
```

## CustomDraw Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | Width; `HIYUI_AUTO` determined by layout |
| `height` | `int` | `HIYUI_AUTO` | Height; `HIYUI_AUTO` determined by layout |
| `fps` | `int` | `0` | `0` only redraws when needed; greater than `0` redraws at this frame rate |
| `transparentBg` | `bool` | `true` | Whether background is transparent |
| `type` | `WidgetType` | `WidgetType::Base` | When not `Base`, uses that widget type's theme styles |

See [Constants and Sentinel Values](/en/core/constants) for sentinel values.

## CustomDraw Methods

| Method | Returns | Description |
| --- | --- | --- |
| `painter(std::unique_ptr<Painter>)` | `CustomDraw &` | Set painter; component takes ownership; `nullptr` clears. Old painter released after callback returns |
| `start()`、`stop()` | `CustomDraw &` | Start, stop frame-by-frame refresh |
| `running(bool on)` | `CustomDraw &` | `true` starts, `false` stops |
| `fps(int f)` | `CustomDraw &` | Change frame rate; `0` stops |
| `redraw()` | `CustomDraw &` | Request redraw |

## Painter Callbacks

Override as needed; only `paint()` is required.

| Method | When Called |
| --- | --- |
| `paint(DrawCtx &ctx, const PaintCtx &pc)` | Each redraw |
| `tick(float dt)` | Each frame when `fps > 0`; `dt` is seconds since last frame |
| `onEvent(Event &, const PaintCtx &)` | Input and state changes; auto-redraws after return |
| `onResize(const PaintCtx &)` | When painter is set and when size changes |
| `onDpi(const PaintCtx &)` | When painter is set and after DPI changes |
| `onTheme(const Theme &)` | Theme switch; called before next `paint()` |

Do not modify component tree, theme, or size inside `paint()`. `Event` is invalid outside the callback.

## PaintCtx

| Field | Description |
| --- | --- |
| `width`、`height` | Component size in physical pixels |
| `dpiScale` | Current DPI scale factor |
| `state` | Current interaction state (hover, pressed, etc.) |
| `content` | Content area in physical pixels |
| `theme` | Current theme |
| `px(logical)` | Convert logical pixels to physical pixels |

Coordinates use component top-left as origin, in physical pixels. Sizes are converted with `pc.px()` and auto-update on DPI changes.

## State and Interaction

Store state directly in Painter members. Painter lifetime matches component lifetime; `this` is safe in callbacks.

For interactive drawing that needs input:

```cpp
draw.clickable(true).addToGroup();
```

Call `redraw()` after data changes. Non-rectangular clipping and hit testing use [Shape](/en/styling/shape).

## Related Pages

- [DrawCtx](/en/widgets/draw-ctx)
- [Animation](/en/widgets/animation)
- [Shader](/en/widgets/shader)
