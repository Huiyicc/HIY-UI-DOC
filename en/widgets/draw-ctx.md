---
title: DrawCtx
---

# DrawCtx

The drawing pen received by `Painter::paint()`, used to draw rectangles, circles, lines, arcs, text, and images. Valid only inside `paint()`, cannot be saved.

```cpp
void paint(DrawCtx &ctx, const PaintCtx &pc) override {
  ctx.fillRect({0, 0, pc.width, pc.height}, Color(0xFFFFFF));
  ctx.drawLine({8, 80}, {152, 20}, Color(0x3367D6), pc.px(2));
  ctx.drawText("CPU", {8, 8});
}
```

Coordinates, line width, radius, and font size are all physical pixels, measured from component top-left. Convert logical pixels with `pc.px()`. Color is `Color(0xRRGGBB)`, opacity range `0`–`255`.

## Methods

| Method | Description |
| --- | --- |
| `fillRect(rect, color)` | Fill rectangle |
| `strokeRect(rect, color, width)` | Rectangle outline |
| `fillRoundRect(rect, color, radius)` | Fill rounded rectangle |
| `strokeRoundRect(rect, color, width, radius)` | Rounded rectangle outline |
| `fillGradient(rect, from, to, vertical = true)` | Gradient rectangle |
| `fillGradientRoundRect(rect, from, to, radius, vertical = true)` | Gradient rounded rectangle |
| `fillCircle(center, radius, color)` | Fill circle |
| `drawLine(p1, p2, color, width)` | Line, flat ends |
| `drawLine(p1, p2, color, width, roundStart, roundEnd)` | Line, separately set rounded ends |
| `drawLine(x1, y1, x2, y2, color, width, roundStart, roundEnd)` | Line, coordinates as `float`, can draw on half-pixels |
| `drawArc(center, r, startAngle, endAngle, color, width)` | Arc, angles in degrees, `0` points right, clockwise |
| `drawArcRounded(center, r, startAngle, endAngle, color, width)` | Rounded arc |
| `fillPath(path, color)` | Fill `DrawPath` path; requires LVGL with `LV_USE_VECTOR_GRAPHIC` enabled |
| `strokePath(path, color, width)` | Stroke `DrawPath` path with round caps and joins; requires LVGL with `LV_USE_VECTOR_GRAPHIC` enabled |
| `drawText(text, pos)` | Draw text at `pos`, using default font size and color |
| `drawText(text, area, color, fontSize, centerH = true, centerV = true)` | Draw text in area |
| `measureText(text, fontSize, maxWidth = 0)` | Measure text size; `maxWidth` of `0` means no wrapping |
| `drawImage(src, area, recolor)` | Draw `lv_image_dsc_t` image and tint, centered in area |
| `drawImage(buffer, area)` | Draw `ImageBuffer`, original size, centered in area |
| `drawIcon(codepoint, area, color, size, style = {})` | Draw font icon |
| `pushClip(rect)`、`popClip()` | Restrict subsequent drawing area, must pair |
| `setOpacity(opa)` | Set opacity for subsequent drawing |

## Paths

`DrawPath` describes shape with `moveTo`、`lineTo`、`cubicTo`、`close`, then fill with `fillPath` or stroke with `strokePath`:

```cpp
DrawPath path;
path.moveTo(0, 0);
path.lineTo(40, 0);
path.lineTo(20, 30);
path.close();
ctx.fillPath(path, Color(0x3367D6));
```

`DrawPath`, `fillPath` and `strokePath` are available only when LVGL has `LV_USE_VECTOR_GRAPHIC` enabled.

## Clipping and Opacity

```cpp
ctx.pushClip(chartArea);
ctx.setOpacity(160);
drawSeries(ctx);
ctx.setOpacity(255);
ctx.popClip();
```

Full signatures at [DrawCtx API](/en/api-reference/draw/drawctx).

## Related Pages

- [Custom Drawing](/en/widgets/custom-drawing)
