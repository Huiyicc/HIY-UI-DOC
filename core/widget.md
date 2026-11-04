---
title: Widget
---

# Widget

所有组件的基类。下面的方法每个组件都能用。

```cpp
Label label({.text = "状态"});
label.init(parent)
  .fillWidth()
  .textColor(ThemeRole::TextSecondary)
  .tooltip("当前连接状态");
```

## 生命周期

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `init(parent)` | 组件本身 | 在 `parent` 下创建组件 |
| `destroy()` | `void` | 删除组件及其子组件，引用立即失效；可在自身回调中调用，重复调用无效果 |
| `release()` | `lv_obj_t *` | 解除 C++ 变量与组件的关联，组件保留在界面上 |
| `clean()` | 组件本身 | 删除全部子组件，保留自身 |
| `raw()` | `lv_obj_t *` | 底层对象；未挂载或已销毁时返回 `nullptr` |

C++ 变量析构不会删除组件，组件由父组件管理。

### 挂载前能调用哪些方法

| 类别 | 例子 | 未挂载时 |
| --- | --- | --- |
| 配置 | 样式、尺寸、布局、事件、引用、提示 | 先保存，挂载时按调用顺序生效 |
| 动作 | `focus()`、`clean()`、`redraw()`、`moveToIndex()`、`scrollToX()`、`scrollToY()` | Debug 构建触发断言，Release 构建无效果 |
| 动作 | `scrollByPx()`、`scrollToXPx()`、`scrollToYPx()`、`stopScroll()`、`scrollIntoView()`、`sendEvent()` | 无效果 |
| 查询 | `width()`、`textContent()`、`isVisible()` 等 | 返回 `0`、空字符串或 `false` |

同一属性在 Props 和挂载前链式方法中都设置时，链式方法生效。

## 尺寸与位置

非 `Px` 方法使用逻辑像素，随 DPI 缩放；`Px` 方法使用物理像素。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `size(w, h)`、`width(w)`、`height(h)` | 组件本身 | 设置尺寸；`HIYUI_AUTO` 按内容计算 |
| `fill()`、`fillWidth()`、`fillHeight()` | 组件本身 | 填满父组件内容区 |
| `flex(grow)` | 组件本身 | 按比例分配父容器剩余空间；`0` 不参与 |
| `minimumSize(w, h)` | 组件本身 | 最小尺寸；`0` 不限制 |
| `maxWidth(w)`、`maxHeight(h)` | 组件本身 | 最大尺寸；`HIYUI_AUTO` 取消限制，`0` 表示上限为零，其他负值无效果 |
| `pos(x, y)`、`x(x)`、`y(y)` | 组件本身 | 相对父组件的坐标 |
| `align(anchor, x, y)` | 组件本身 | 按锚点对齐父组件，可加偏移 |
| `center()` | 组件本身 | 在父组件中居中 |
| `hidden(bool)` | 组件本身 | 隐藏或显示；隐藏的组件保留状态 |
| `enabled(bool)` | 组件本身 | 启用或禁用交互 |
| `flow(FlexFlow)`、`gap(int)` | 组件本身 | 子组件排列方向和间距 |
| `zoom(factor)` | 组件本身 | 按 `0.1`–`4` 倍缩放显示和点击区域，不改变布局尺寸 |
| `sizePx()`、`widthPx()`、`heightPx()`、`minimumSizePx()`、`maxWidthPx()`、`maxHeightPx()`、`posPx()`、`xPx()`、`yPx()` | 组件本身 | 物理像素版本 |
| `translatePx(x, y)` | 组件本身 | 平移显示位置，不影响布局 |
| `clipCorner(bool)` | 组件本身 | 按圆角裁剪子组件 |
| `overflowVisible(bool)` | 组件本身 | 允许子组件画到边界外 |
| `floating(bool)` | 组件本身 | 脱离父组件布局 |
| `layoutRules(rules)`、`clearLayoutRules()` | 组件本身 | 按父容器尺寸切换布局，见 [响应式布局](/core/responsive#容器布局规则) |
| `boxLayout(layout)`、`clearBoxLayout()` | 组件本身 | CSS 风格的盒模型和 Flex 布局，见 [布局](/widgets/layout) |
| `updateLayout()` | 组件本身 | 立即完成布局；期间触发的事件回调可能删除组件 |
| `invalidateLayout()` | 组件本身 | 请求下一帧重新布局，多次请求只执行一次 |

| `FlexFlow` 值 | 说明 |
| --- | --- |
| `Row`、`Column` | 横排、竖排 |
| `RowWrap`、`ColumnWrap` | 横排、竖排，允许换行 |
| `RowReverse`、`ColumnReverse` | 反向横排、反向竖排 |

- 最小尺寸大于最大尺寸时按最小尺寸布局。
- 最大尺寸不会自动开启滚动。
- 同一轴的逻辑像素和物理像素最大尺寸写入同一个值，后设置的生效。

尺寸组合示例见 [布局](/widgets/layout)。

## 滚动

偏移和距离使用物理像素，`animate` 默认 `false`。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `scrollMode(ScrollMode)` | 组件本身 | 允许滚动的方向；`Off` 禁止滚动 |
| `scrollbars(ScrollbarMode)` | 组件本身 | 滚动条显示方式 |
| `scrollSnap(Direction, ScrollSnap)` | 组件本身 | 滚动停止时子组件对齐的位置 |
| `snapChild(bool)` | 组件本身 | 作为父组件的对齐目标 |
| `scrollOne(bool)` | 组件本身 | 每次拖动最多滚过一个子组件 |
| `scrollOnFocus(bool)` | 组件本身 | 获得焦点时滚动到可见位置 |
| `scrollChain(bool)` | 组件本身 | 滚到边界后继续滚动父组件 |
| `scrollElastic(bool)`、`scrollMomentum(bool)` | 组件本身 | 越界回弹、惯性滚动 |
| `pressLock(bool)` | 组件本身 | 手指移出后仍保持按下状态 |
| `scrollToXPx(x, animate)`、`scrollToYPx(y, animate)` | 组件本身 | 滚动到指定偏移 |
| `scrollByPx(dx, dy, animate)` | 组件本身 | 增加偏移；正值向右下 |
| `scrollToTop(animate)`、`scrollToBottom(animate)` | 组件本身 | 滚到顶部、底部 |
| `stopScroll()` | 组件本身 | 停止滚动动画 |
| `scrollIntoView(animate)` | 组件本身 | 滚动所有父容器，使自身可见 |
| `scrollMetrics()` | `ScrollMetrics` | `x`、`y` 为当前偏移，`left`、`top`、`right`、`bottom` 为各方向剩余距离；回弹时可为负 |

| 值 | 说明 |
| --- | --- |
| `ScrollbarMode::Off` | 不显示 |
| `ScrollbarMode::Auto` | 内容超出时显示 |
| `ScrollbarMode::Active` | 滚动时显示 |
| `ScrollbarMode::Always` | 始终显示 |
| `ScrollSnap::None` | 不对齐 |
| `ScrollSnap::Start`、`Center`、`End` | 对齐到起点、中间、终点 |

横向列表滚动停止时，让子组件对齐到中间：

```cpp
track.scrollMode(ScrollMode::Horizontal).scrollbars(ScrollbarMode::Off);
track.scrollSnap(Direction::Horizontal, ScrollSnap::Center).scrollOne();
item.snapChild();
```

## 样式

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `style(Style)`、`style(StyleSet)` | 组件本身 | 设置样式，未填写的字段不变，见 [Style](/styling/style) |
| `bg()`、`textColor()`、`borderColor()` | 组件本身 | 传 `0xRRGGBB` 为固定颜色，传 `ThemeRole` 时跟随主题 |
| `fontSize()`、`lineHeight()`、`radius()`、`opacity()`、`borderWidth()` | 组件本身 | 单项样式 |
| `padding()`、`padLeft()` 等、`margin()`、`marginLeft()` 等 | 组件本身 | 内外边距 |
| `surface(SurfaceRole)` | 组件本身 | 使用主题材质背景，随主题和 DPI 更新 |
| `themeStyle(WidgetType)` | 组件本身 | 使用某类组件的主题，在其他样式之前调用 |
| `themeStyle(provider)` | 组件本身 | 添加默认样式函数，返回 `StyleSet`，主题或 DPI 变化时重新调用 |
| `state(StyleState, bool)` | 组件本身 | 手动设置交互状态 |
| `textAlign(Align)` | 组件本身 | 文字对齐：`Start`、`Center`、`End` |
| `imageScale(int)` | 组件本身 | 图片缩放，`256` 为原始大小 |

颜色传 `HIYUI_DEFAULT`、数值传 `HIYUI_DEFAULT_INT` 恢复默认值，见 [组件语法](/core/syntax-design#恢复默认值)。

用默认样式函数设置跟随主题的颜色：

```cpp
control.themeStyle([] {
  StyleSet styles;
  styles.normal.bgFill.color = currentTheme().primary();
  styles.normal.color = currentTheme().onPrimary();
  return styles;
});
```

样式函数返回的图片路径需要保持有效，直到图片被替换或组件销毁。

## 事件

| 方法 | 说明 |
| --- | --- |
| `onClick()`、`onPress()`、`onLongPress()`、`onChange()` | 常用事件 |
| `on(EventCode, callback)` | 任意事件 |
| `onThemeChange()`、`onDpiChange()` | 主题或 DPI 变化后调用 |
| `onEnvironmentChange()` | 父容器尺寸、输入方式或窗口区域变化后调用，见 [响应式布局](/core/responsive#环境通知) |
| `onBackRequest()` | 处理返回操作，见 [事件](/core/event-system#返回请求) |
| `sendEvent(code, data)` | 同步发送事件 |

重复绑定会追加回调，不会替换。解绑方式见 [事件](/core/event-system#解绑)。

## 焦点

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `keyFocus()` | 组件本身 | 加入键盘焦点导航 |
| `focus()` | 组件本身 | 获取焦点，需已加入焦点导航 |
| `focusNext(previous)` | 组件本身 | 移到下一个（或上一个）焦点 |
| `focusedWidget()` | `Ref<Widget>` | 当前焦点组件；没有时为空 |
| `hasFocusGroup()` | `bool` | 是否已加入焦点导航 |
| `windowFocused()` | `bool` | 所在窗口是否有键盘焦点；非桌面平台返回 `false` |
| `clickable(bool)` | 组件本身 | 是否接收点击；不改变禁用状态 |
| `eventBubble(bool)` | 组件本身 | 事件是否传给父组件 |

## 查询

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `width()`、`height()` | `int` | 当前尺寸，逻辑像素 |
| `contentWidth()`、`contentHeight()` | `int` | 去掉内边距和边框后的尺寸 |
| `widthPx()`、`contentWidthPx()` 等 | `int` | 物理像素版本 |
| `boundsPx()` | `Rect` | 屏幕坐标中的区域 |
| `toLocalPx()`、`toScreenPx()` | `Point` | 屏幕坐标与组件坐标互转 |
| `positionPx()`、`translationPx()` | `Point` | 布局位置、平移量 |
| `layoutMetrics()` | `LayoutMetrics` | 当前尺寸约束 |
| `state()` | `WidgetState` | 当前交互状态 |
| `isHidden()` | `bool` | 自身是否隐藏 |
| `isVisible()` | `bool` | 自身和所有父组件都未隐藏 |
| `parent()`、`childAt(i)`、`screen()`、`topLayer()` | `Ref<Widget>` | 父组件、子组件、屏幕、顶层；不存在时为空 |
| `index()` | `int` | 在父组件中的序号 |
| `contains(widget)` | `bool` | 是否包含某个组件，包括自身 |
| `reparent(parent)` | 组件本身 | 移到其他父组件下；会形成循环时无效果 |

尺寸依赖布局结果，刚创建的组件需要先调用 `updateLayout()`。组件已销毁时查询返回 `0`、空值或 `false`。

## 基础节点

`initPrimitive(parent, kind)` 创建不带组件主题的空白节点，用来组合自定义组件。同一个变量只能初始化一次。

```cpp
Widget control;
control.initPrimitive(parent, PrimitiveKind::Pressable);
control.themeStyle(WidgetType::Button).keyFocus();

Widget caption;
caption.initPrimitive(control, PrimitiveKind::Text);
caption.textContent("保存").center().clickable(false).eventBubble();
```

| `PrimitiveKind` 值 | 说明 |
| --- | --- |
| `Object` | 普通节点，默认值 |
| `Text` | 文本节点 |
| `Pressable` | 可按下的节点 |

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `textContent(text)` | 组件本身 | 设置文本节点内容；非文本节点无效果 |
| `textContent()` | `std::string` | 读取文本；非文本节点返回空字符串 |
| `textOverflow(TextOverflow)` | 组件本身 | `Wrap` 换行，`Ellipsis` 单行省略，`Dots` 按当前高度省略，`Clip` 不换行并裁剪超出部分 |
| `bindText(LocalizedText, setter)` | 组件本身 | 绑定翻译文本，切换语言时调用 `setter(Widget &, const char *)`；再次绑定替换原绑定 |
| `clearTextBinding()` | 组件本身 | 解除翻译绑定，保留当前文字 |

## 提示与无障碍文案

以下方法同时接受字符串和 `LocalizedText`。传 [`tr()`](/core/i18n) 生成的 `LocalizedText` 时，切换语言自动更新。

```cpp
save.tooltip(tr("app.save.hint", "保存当前文件"))
    .accessibilityName(tr("app.save", "保存"));
```

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `tooltip(text)` | 组件本身 | 悬停提示；传字符串会取消翻译绑定，传 `nullptr` 移除 |
| `accessibilityName(text)` | 组件本身 | 读屏器读出的名称；`nullptr` 清除 |
| `accessibilityDescription(text)` | 组件本身 | 读屏器读出的说明；`nullptr` 清除 |
| `accessibilityRole(role, group)` | 组件本身 | 无障碍角色和选择组 |
| `labelledBy(ref)` | 组件本身 | 用另一个组件的文字作为名称；显式名称优先，引用组件删除后恢复自身名称 |
| `accessibilityChanged()` | 组件本身 | 通知读屏器重新读取 |

组件销毁时绑定自动解除。系统无障碍支持需要在构建时开启，见 [无障碍](/core/accessibility)。

## 相关页面

- [组件语法](/core/syntax-design)
- [Container 与 Ref](/core/container-ref)
- [事件](/core/event-system)
- [Widget API](/api-reference/widget/widget)
