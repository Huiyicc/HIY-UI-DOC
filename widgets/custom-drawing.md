---
title: 自绘组件
---

# 自绘组件

需要画图表、仪表盘等组件库没有的界面时，继承 `Painter` 实现绘制，交给 `CustomDraw` 显示。

## 最小示例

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

绘制方法见 [DrawCtx](/widgets/draw-ctx)。

## CustomDraw Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | 宽度；`HIYUI_AUTO` 由布局决定 |
| `height` | `int` | `HIYUI_AUTO` | 高度；`HIYUI_AUTO` 由布局决定 |
| `fps` | `int` | `0` | `0` 只在需要时重绘；大于 `0` 时按此帧率逐帧刷新 |
| `transparentBg` | `bool` | `true` | 背景是否透明 |
| `type` | `WidgetType` | `WidgetType::Base` | 不为 `Base` 时使用该类组件的主题样式 |

哨兵值见 [常量与哨兵值](/core/constants)。

## CustomDraw 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `painter(std::unique_ptr<Painter>)` | `CustomDraw &` | 设置绘制对象，组件接管所有权；`nullptr` 清除。旧对象在正在执行的回调结束后释放 |
| `start()`、`stop()` | `CustomDraw &` | 开始、停止逐帧刷新；重复 `start()` 无效果 |
| `running(bool on)` | `CustomDraw &` | `true` 等同 `start()`，`false` 等同 `stop()` |
| `fps(int f)` | `CustomDraw &` | 修改帧率；`0` 停止逐帧刷新 |
| `redraw()` | `CustomDraw &` | 请求重绘 |

## Painter 回调

只有 `paint()` 必须实现，其他按需重写。

| 方法 | 调用时机 |
| --- | --- |
| `paint(DrawCtx &ctx, const PaintCtx &pc)` | 每次绘制 |
| `tick(float dt)` | `fps > 0` 时每帧一次，`dt` 为距上一帧的秒数 |
| `onEvent(Event &, const PaintCtx &)` | 输入和状态变化；返回后自动重绘 |
| `onResize(const PaintCtx &)` | 设置 Painter 时，以及尺寸变化时；尺寸可能为 `0` |
| `onDpi(const PaintCtx &)` | 设置 Painter 时，以及 DPI 变化时 |
| `onTheme(const Theme &)` | 主题切换，在下一次 `paint()` 之前 |

`paint()` 中不要修改组件树、主题或尺寸。`Event` 不能保存到回调之外。

## PaintCtx

| 字段 | 说明 |
| --- | --- |
| `width`、`height` | 组件尺寸，物理像素 |
| `dpiScale` | 当前缩放倍率 |
| `state` | 当前交互状态，如悬停、按下 |
| `content` | 内容区，物理像素 |
| `theme` | 当前主题 |
| `px(logical)` | 逻辑像素换算为物理像素 |

坐标以组件左上角为原点，单位为物理像素。尺寸用 `pc.px()` 换算，DPI 变化后自动跟随。

## 状态与交互

动画进度、选中项等状态直接放在 Painter 的成员里。Painter 与组件同生命周期，回调中可以使用 `this`。

需要接收点击和键盘时：

```cpp
draw.clickable(true).addToGroup();
```

数据变化后调用 `redraw()`。非矩形的裁剪和点击区域见 [Shape](/styling/shape)。

## 相关页面

- [DrawCtx](/widgets/draw-ctx)
- [动画](/widgets/animation)
- [着色器](/widgets/shader)
