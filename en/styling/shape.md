---
title: Shape
---

# Shape

Clip widget to circular, star-shaped, or other shapes. Area outside shape does not display and does not respond to clicks.

```cpp
Shape::Circle().attach(avatar.raw());
```

## Built-in shapes

| Shape | Description |
| --- | --- |
| `Circle()` | Circle, inscribed in widget |
| `Ellipse()` | Ellipse, inscribed in widget |
| `Rect()` | Rectangle, same size as widget |
| `RoundRect(radius)` | Rounded rectangle, radius in pixels |
| `Triangle()` | Triangle, apex pointing up |
| `Diamond()` | Diamond |
| `RegularPolygon(sides)` | Regular polygon |
| `Star(points, innerRatio = 0.38f)` | Star; `innerRatio` is inner/outer radius ratio |
| `Polygon(vertices)` | Custom polygon, vertices in `0`–`1` normalized coordinates, connected in order |

## Combine

| Method | Result |
| --- | --- |
| `Union(a, b)` | Union |
| `Intersect(a, b)` | Intersection |
| `Subtract(a, b)` | `a` minus `b` |

```cpp
Shape cutout = Shape::Subtract(Shape::RoundRect(16), Shape::Circle());
```

## Methods

| Method | Return | Description |
| --- | --- | --- |
| `attach(obj)` | `void` | Apply to widget; auto-updates when widget size changes |
| `Shape::detach(obj)` | `void` | Remove |
| `Shape::isAttached(obj)` | `bool` | Whether applied |
| `contains(nx, ny)` | `bool` | Whether point is inside shape, coordinates `0`–`1` |
| `rasterize(mask, w, h)` | `void` | Output `w × h` byte mask, each byte `0`–`255` |
| `Shape::rasterizeMask(obj, mask, w, h)` | `void` | Output mask of shape applied to widget |
| `valid()` | `bool` | Whether shape is valid |

`Shape` is copyable.

## Related Pages

- [Style](/en/styling/style)
- [Custom Drawing](/en/widgets/custom-drawing)
