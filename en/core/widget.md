---
title: Widget
---

# Widget

Base class for all widgets. The following methods are available on every widget.

```cpp
Label label({.text = "Status"});
label.init(parent)
  .fillWidth()
  .textColor(ThemeRole::TextSecondary)
  .tooltip("Current connection status");
```

## Lifecycle

| Method | Returns | Description |
| --- | --- | --- |
| `init(parent)` | widget itself | Create widget under `parent` |
| `destroy()` | `void` | Delete widget and its children; references become invalid immediately. Safe to call from own callback; repeated calls are no-op |
| `release()` | `lv_obj_t *` | Detach C++ variable from widget; widget remains on screen |
| `clean()` | widget itself | Delete all children; keep self |
| `raw()` | `lv_obj_t *` | Underlying object; returns `nullptr` if not mounted or destroyed |

C++ variable destruction does not delete the widget; the parent widget manages it.

### What methods can be called before mount

| Category | Examples | Before Mount |
| --- | --- | --- |
| Configuration | Style, size, layout, events, references, tooltips | Saved first; take effect in call order when mounted |
| Action | `focus()`、`clean()`、`redraw()`、`moveToIndex()`、`scrollToX()`、`scrollToY()` | Debug build asserts; Release build no-op |
| Action | `scrollByPx()`、`scrollToXPx()`、`scrollToYPx()`、`stopScroll()`、`scrollIntoView()`、`sendEvent()` | No-op |
| Query | `width()`、`textContent()`、`isVisible()` etc. | Return `0`, empty string, or `false` |

When the same property is set in both Props and pre-mount chained methods, the chained method wins.

## Size and Position

Non-`Px` methods use logical pixels scaled by DPI; `Px` methods use physical pixels.

| Method | Returns | Description |
| --- | --- | --- |
| `size(w, h)`、`width(w)`、`height(h)` | widget itself | Set size; `HIYUI_AUTO` calculates by content |
| `fill()`、`fillWidth()`、`fillHeight()` | widget itself | Fill parent's content area |
| `flex(grow)` | widget itself | Allocate parent's remaining space by ratio; `0` does not participate |
| `minimumSize(w, h)` | widget itself | Minimum size; `0` unlimited |
| `maxWidth(w)`、`maxHeight(h)` | widget itself | Maximum size; `HIYUI_AUTO` removes limit, `0` means zero cap, other negative values invalid |
| `pos(x, y)`、`x(x)`、`y(y)` | widget itself | Position relative to parent |
| `align(anchor, x, y)` | widget itself | Align to parent by anchor point with optional offset |
| `center()` | widget itself | Center in parent |
| `hidden(bool)` | widget itself | Hide or show; hidden widgets keep state |
| `enabled(bool)` | widget itself | Enable or disable interaction |
| `flow(FlexFlow)`、`gap(int)` | widget itself | Child arrangement direction and spacing |
| `zoom(factor)` | widget itself | Scale display and click area by `0.1`–`4`; does not change layout size |
| `sizePx()`、`widthPx()`、`heightPx()`、`minimumSizePx()`、`maxWidthPx()`、`maxHeightPx()`、`posPx()`、`xPx()`、`yPx()` | widget itself | Physical pixel versions |
| `translatePx(x, y)` | widget itself | Translate display position; does not affect layout |
| `clipCorner(bool)` | widget itself | Clip children by corner radius |
| `overflowVisible(bool)` | widget itself | Allow children to draw outside bounds |
| `floating(bool)` | widget itself | Detach from parent layout |
| `layoutRules(rules)`、`clearLayoutRules()` | widget itself | Switch layout by parent size; see [Responsive Layout](/en/core/responsive#container-layout-rules) |
| `boxLayout(layout)`、`clearBoxLayout()` | widget itself | CSS-style box model and Flex layout; see [Layout](/en/widgets/layout) |
| `updateLayout()` | widget itself | Complete layout immediately; callbacks triggered during may delete widgets |
| `invalidateLayout()` | widget itself | Request layout refresh next frame; multiple requests execute once |

| `FlexFlow` Value | Description |
| --- | --- |
| `Row`、`Column` | Horizontal、vertical |
| `RowWrap`、`ColumnWrap` | Horizontal、vertical with wrapping |
| `RowReverse`、`ColumnReverse` | Reverse horizontal、reverse vertical |

- Minimum size greater than maximum size uses minimum.
- Maximum size does not auto-enable scrolling.
- Logical and physical pixel maximum on the same axis use the same value; the one set last takes effect.

See [Layout](/en/widgets/layout) for size combination examples.

## Scrolling

Offsets and distances use physical pixels; `animate` defaults to `false`.

| Method | Returns | Description |
| --- | --- | --- |
| `scrollMode(ScrollMode)` | widget itself | Allowed scroll directions; `Off` disables |
| `scrollbars(ScrollbarMode)` | widget itself | Scrollbar display mode |
| `scrollSnap(Direction, ScrollSnap)` | widget itself | Alignment position when scroll stops |
| `snapChild(bool)` | widget itself | Align target for parent |
| `scrollOne(bool)` | widget itself | Drag passes at most one child at a time |
| `scrollOnFocus(bool)` | widget itself | Scroll to visible when focused |
| `scrollChain(bool)` | widget itself | Continue scrolling parent at boundary |
| `scrollElastic(bool)`、`scrollMomentum(bool)` | widget itself | Overshoot bounce、momentum scrolling |
| `pressLock(bool)` | widget itself | Keep pressed state after finger leaves |
| `scrollToXPx(x, animate)`、`scrollToYPx(y, animate)` | widget itself | Scroll to offset |
| `scrollByPx(dx, dy, animate)` | widget itself | Add offset; positive right/down |
| `scrollToTop(animate)`、`scrollToBottom(animate)` | widget itself | Scroll to top、bottom |
| `stopScroll()` | widget itself | Stop scroll animation |
| `scrollIntoView(animate)` | widget itself | Scroll all parent containers to make self visible |
| `scrollMetrics()` | `ScrollMetrics` | `x`、`y` current offset, `left`、`top`、`right`、`bottom` remaining distance in each direction; negative during bounce |

| Value | Description |
| --- | --- |
| `ScrollbarMode::Off` | Hide |
| `ScrollbarMode::Auto` | Show when content overflows |
| `ScrollbarMode::Active` | Show while scrolling |
| `ScrollbarMode::Always` | Always show |
| `ScrollSnap::None` | No alignment |
| `ScrollSnap::Start`、`Center`、`End` | Align to start、middle、end |

Horizontal list scrolling aligns children to middle when stopped:

```cpp
track.scrollMode(ScrollMode::Horizontal).scrollbars(ScrollbarMode::Off);
track.scrollSnap(Direction::Horizontal, ScrollSnap::Center).scrollOne();
item.snapChild();
```

## Styling

| Method | Returns | Description |
| --- | --- | --- |
| `style(Style)`、`style(StyleSet)` | widget itself | Set style; unset fields unchanged; see [Style](/en/styling/style) |
| `bg()`、`textColor()`、`borderColor()` | widget itself | Pass `0xRRGGBB` for fixed color, `ThemeRole` to follow theme |
| `fontSize()`、`lineHeight()`、`radius()`、`opacity()`、`borderWidth()` | widget itself | Single property |
| `padding()`、`padLeft()` etc.、`margin()`、`marginLeft()` etc. | widget itself | Padding and margin |
| `surface(SurfaceRole)` | widget itself | Use theme material background; updates with theme and DPI |
| `themeStyle(WidgetType)` | widget itself | Use theme of a widget type; call before other styles |
| `themeStyle(provider)` | widget itself | Add default style function returning `StyleSet`; re-called on theme or DPI change |
| `state(StyleState, bool)` | widget itself | Manually set interaction state |
| `textAlign(Align)` | widget itself | Text alignment: `Start`、`Center`、`End` |
| `imageScale(int)` | widget itself | Image scale; `256` is original size |

Pass `HIYUI_DEFAULT` for colors, `HIYUI_DEFAULT_INT` for values to restore defaults; see [Widget Syntax](/en/core/syntax-design#restore-defaults).

Set theme-following colors with default style function:

```cpp
control.themeStyle([] {
  StyleSet styles;
  styles.normal.bgFill.color = currentTheme().primary();
  styles.normal.color = currentTheme().onPrimary();
  return styles;
});
```

Image paths returned by style functions must remain valid until the image is replaced or widget destroyed.

## Events

| Method | Description |
| --- | --- |
| `onClick()`、`onPress()`、`onLongPress()`、`onChange()` | Common events |
| `on(EventCode, callback)` | Any event |
| `onThemeChange()`、`onDpiChange()` | After theme or DPI change |
| `onEnvironmentChange()` | After parent size, input mode, or window area changes; see [Responsive Layout](/en/core/responsive#environment-notification) |
| `onBackRequest()` | Handle back operation; see [Events](/en/core/event-system#back-request) |
| `sendEvent(code, data)` | Send event synchronously |

Repeated bindings append callbacks; they do not replace. See [Events](/en/core/event-system#unbinding) for unbinding.

## Focus

| Method | Returns | Description |
| --- | --- | --- |
| `keyFocus()` | widget itself | Join keyboard focus navigation |
| `focus()` | widget itself | Take focus; must be in focus navigation |
| `focusNext(previous)` | widget itself | Move to next (or previous) focus |
| `focusedWidget()` | `Ref<Widget>` | Currently focused widget; empty if none |
| `hasFocusGroup()` | `bool` | Whether joined focus navigation |
| `windowFocused()` | `bool` | Whether host window has keyboard focus; returns `false` on non-desktop |
| `clickable(bool)` | widget itself | Whether to receive clicks; does not change disabled state |
| `eventBubble(bool)` | widget itself | Whether events propagate to parent |

## Query

| Method | Returns | Description |
| --- | --- | --- |
| `width()`、`height()` | `int` | Current size in logical pixels |
| `contentWidth()`、`contentHeight()` | `int` | Size excluding padding and border |
| `widthPx()`、`contentWidthPx()` etc. | `int` | Physical pixel versions |
| `boundsPx()` | `Rect` | Area in screen coordinates |
| `toLocalPx()`、`toScreenPx()` | `Point` | Convert between screen and local coordinates |
| `positionPx()`、`translationPx()` | `Point` | Layout position、translation offset |
| `layoutMetrics()` | `LayoutMetrics` | Current size constraints |
| `state()` | `WidgetState` | Current interaction state |
| `isHidden()` | `bool` | Whether self is hidden |
| `isVisible()` | `bool` | Whether self and all parents are visible |
| `parent()`、`childAt(i)`、`screen()`、`topLayer()` | `Ref<Widget>` | Parent、child、screen、top layer; empty if not exist |
| `index()` | `int` | Position in parent |
| `contains(widget)` | `bool` | Whether contains widget, including self |
| `reparent(parent)` | widget itself | Move to another parent; no-op if creates cycle |

Size depends on layout results; newly created widgets need `updateLayout()` first. Queries return `0`, empty, or `false` when widget is destroyed.

## Primitive Nodes

`initPrimitive(parent, kind)` creates a blank node without widget theme for composing custom widgets. Same variable can only initialize once.

```cpp
Widget control;
control.initPrimitive(parent, PrimitiveKind::Pressable);
control.themeStyle(WidgetType::Button).keyFocus();

Widget caption;
caption.initPrimitive(control, PrimitiveKind::Text);
caption.textContent("Save").center().clickable(false).eventBubble();
```

| `PrimitiveKind` Value | Description |
| --- | --- |
| `Object` | Normal node; default |
| `Text` | Text node |
| `Pressable` | Pressable node |

| Method | Returns | Description |
| --- | --- | --- |
| `textContent(text)` | widget itself | Set text node content; no-op on non-text |
| `textContent()` | `std::string` | Read text; empty string on non-text |
| `textOverflow(TextOverflow)` | widget itself | `Wrap` line-wrap、`Ellipsis` single-line ellipsis、`Dots` ellipsis by height、`Clip` no wrap and clip overflow |
| `bindText(LocalizedText, setter)` | widget itself | Bind translated text; call `setter(Widget &, const char *)` on language switch. Rebinding replaces old |
| `clearTextBinding()` | widget itself | Unbind translation; keep current text |

## Tooltips and Accessibility

The following methods accept both string and `LocalizedText`. Pass `LocalizedText` from [`tr()`](/en/core/i18n) to auto-update on language switch.

```cpp
save.tooltip(tr("app.save.hint", "Save current file"))
    .accessibilityName(tr("app.save", "Save"));
```

| Method | Returns | Description |
| --- | --- | --- |
| `tooltip(text)` | widget itself | Hover tooltip; string cancels translation binding; `nullptr` removes |
| `accessibilityName(text)` | widget itself | Name read by screen reader; `nullptr` clears |
| `accessibilityDescription(text)` | widget itself | Description read by screen reader; `nullptr` clears |
| `accessibilityRole(role, group)` | widget itself | Accessibility role and selection group |
| `labelledBy(ref)` | widget itself | Use another widget's text as name; explicit name takes priority; restores own name when referenced widget deleted |
| `accessibilityChanged()` | widget itself | Notify screen reader to re-read |

Bindings auto-clear when widget destroyed. System accessibility requires enabling at build time; see [Accessibility](/en/core/accessibility).

## Related Pages

- [Widget Syntax](/en/core/syntax-design)
- [Container and Ref](/en/core/container-ref)
- [Events](/en/core/event-system)
- [Widget API](/en/api-reference/widget/widget)
