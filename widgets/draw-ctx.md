---
title: DrawCtx
---

# DrawCtx

`Painter::paint()` 收到的画笔，用来画矩形、圆、线、弧、文字和图片。只在 `paint()` 中有效，不能保存。

```cpp
void paint(DrawCtx &ctx, const PaintCtx &pc) override {
  ctx.fillRect({0, 0, pc.width, pc.height}, Color(0xFFFFFF));
  ctx.drawLine({8, 80}, {152, 20}, Color(0x3367D6), pc.px(2));
  ctx.drawText("CPU", {8, 8});
}
```

坐标、线宽、半径、字号都是物理像素，从组件左上角算起。逻辑像素用 `pc.px()` 换算。颜色用 `Color(0xRRGGBB)`，透明度范围 `0`–`255`。

## 方法

| 方法 | 说明 |
| --- | --- |
| `fillRect(rect, color)` | 填充矩形 |
| `strokeRect(rect, color, width)` | 矩形边框 |
| `fillRoundRect(rect, color, radius)` | 填充圆角矩形 |
| `strokeRoundRect(rect, color, width, radius)` | 圆角矩形边框 |
| `fillGradient(rect, from, to, vertical = true)` | 渐变矩形 |
| `fillGradientRoundRect(rect, from, to, radius, vertical = true)` | 渐变圆角矩形 |
| `fillCircle(center, radius, color)` | 填充圆 |
| `drawLine(p1, p2, color, width)` | 直线，两端平头 |
| `drawLine(p1, p2, color, width, roundStart, roundEnd)` | 直线，分别设置两端是否圆头 |
| `drawLine(x1, y1, x2, y2, color, width, roundStart, roundEnd)` | 直线，坐标为 `float`，可画在半像素上 |
| `drawArc(center, r, startAngle, endAngle, color, width)` | 圆弧，角度单位为度，`0` 指向右侧，顺时针 |
| `drawArcRounded(center, r, startAngle, endAngle, color, width)` | 圆头圆弧 |
| `fillPath(path, color)` | 填充 `DrawPath` 路径；需要 LVGL 开启 `LV_USE_VECTOR_GRAPHIC` |
| `strokePath(path, color, width)` | 描边 `DrawPath` 路径，圆头端点与圆角连接；需要 LVGL 开启 `LV_USE_VECTOR_GRAPHIC` |
| `drawText(text, pos)` | 在 `pos` 处画文字，使用默认字号和颜色 |
| `drawText(text, area, color, fontSize, centerH = true, centerV = true)` | 在区域内画文字 |
| `measureText(text, fontSize, maxWidth = 0)` | 测量文字尺寸；`maxWidth` 为 `0` 时不换行 |
| `drawImage(src, area, recolor)` | 画 `lv_image_dsc_t` 图片并着色，在区域内居中 |
| `drawImage(buffer, area)` | 画 `ImageBuffer`，原始尺寸，在区域内居中 |
| `drawIcon(codepoint, area, color, size, style = {})` | 画字体图标 |
| `pushClip(rect)`、`popClip()` | 限制后续绘制的区域，须成对调用 |
| `setOpacity(opa)` | 设置后续绘制的透明度 |

## 路径

`DrawPath` 用 `moveTo`、`lineTo`、`cubicTo`、`close` 描述形状，再用 `fillPath` 填充或 `strokePath` 描边：

```cpp
DrawPath path;
path.moveTo(0, 0);
path.lineTo(40, 0);
path.lineTo(20, 30);
path.close();
ctx.fillPath(path, Color(0x3367D6));
```

`DrawPath`、`fillPath` 和 `strokePath` 只在 LVGL 开启 `LV_USE_VECTOR_GRAPHIC` 时可用。

## 裁剪与透明度

```cpp
ctx.pushClip(chartArea);
ctx.setOpacity(160);
drawSeries(ctx);
ctx.setOpacity(255);
ctx.popClip();
```

完整签名见 [DrawCtx API](/api-reference/draw/drawctx)。

## 相关页面

- [自绘组件](/widgets/custom-drawing)
