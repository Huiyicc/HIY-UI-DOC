---
title: Shape
---

# Shape

把组件裁剪成圆形、星形等形状。形状之外的区域不显示，也不响应点击。

```cpp
Shape::Circle().attach(avatar.raw());
```

## 内置形状

| 形状 | 说明 |
| --- | --- |
| `Circle()` | 圆形，内切于组件 |
| `Ellipse()` | 椭圆，内切于组件 |
| `Rect()` | 矩形，与组件等大 |
| `RoundRect(radius)` | 圆角矩形，半径单位为像素 |
| `Triangle()` | 三角形，顶点朝上 |
| `Diamond()` | 菱形 |
| `RegularPolygon(sides)` | 正多边形 |
| `Star(points, innerRatio = 0.38f)` | 星形；`innerRatio` 为内外半径之比 |
| `Polygon(vertices)` | 自定义多边形，顶点坐标 `0`–`1`，按顺序连接 |

## 组合

| 方法 | 结果 |
| --- | --- |
| `Union(a, b)` | 并集 |
| `Intersect(a, b)` | 交集 |
| `Subtract(a, b)` | 从 `a` 中去掉 `b` |

```cpp
Shape cutout = Shape::Subtract(Shape::RoundRect(16), Shape::Circle());
```

## 方法

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `attach(obj)` | `void` | 应用到组件；组件尺寸变化时自动更新 |
| `Shape::detach(obj)` | `void` | 移除 |
| `Shape::isAttached(obj)` | `bool` | 是否已应用 |
| `contains(nx, ny)` | `bool` | 点是否在形状内，坐标 `0`–`1` |
| `rasterize(mask, w, h)` | `void` | 输出 `w × h` 字节的遮罩，每字节 `0`–`255` |
| `Shape::rasterizeMask(obj, mask, w, h)` | `void` | 输出组件上已应用形状的遮罩 |
| `valid()` | `bool` | 形状是否有效 |

`Shape` 可以复制。

## 相关页面

- [Style](/styling/style)
- [自绘组件](/widgets/custom-drawing)
