---
title: 事件
---

# 事件

给组件绑定回调。常用事件有快捷方法，其他事件用 `on()` 绑定。

```cpp
button.onClick([] { submit(); });
slider.onChange([] { updatePreview(); });

widget.on(EventCode::Key, [](Event &event) {
  handleKey(event.keyCode());
});
```

回调可以不带参数，也可以接收 `Event &`。组件删除时回调自动释放。

## 绑定方法

| 方法 | 事件 |
| --- | --- |
| `onClick()` | 点击 |
| `onPress()` | 按下 |
| `onLongPress()` | 长按 |
| `onChange()` | 值变化（滑块、复选框等） |
| `onThemeChange()`、`onDpiChange()` | 主题或 DPI 变化之后 |
| `on(EventCode, callback)` | 任意事件 |

重复绑定会追加回调，不会替换已有回调。

## 常用 EventCode

| 类别 | 值 |
| --- | --- |
| 指针 | `Pressed`、`Pressing`、`Released`、`Clicked`、`LongPressed` |
| 焦点 | `Focused`、`Defocused`、`Leave` |
| 输入 | `Key`、`ValueChanged` |
| 滚动 | `ScrollBegin`、`Scroll`、`ScrollEnd` |
| 组件 | `ChildChanged`、`SizeChanged`、`StyleChanged`、`StateChanged`、`Delete` |
| 布局 | `LayoutChanged`、`LayoutCompleted` |

`LayoutCompleted` 在组件所在屏幕完成布局后触发。

## Event

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `code()` | `EventCode` | 事件类型 |
| `keyCode()` | `KeyCode` | 按键；非按键事件返回 `KeyCode::None` |
| `data()` | `void *` | 事件附带的数据，可能为空 |
| `targetWidget()` | `Widget` | 实际触发事件的组件，可能是子组件 |
| `currentTargetWidget()` | `Widget` | 绑定回调的组件 |
| `pointerPositionPx(Point &)` | `bool` | 指针相对当前组件的位置，物理像素；没有指针输入时返回 `false` |
| `stopBubbling()` | `void` | 不再传给父组件 |
| `stopProcessing()` | `void` | 不再执行后续回调；`Delete` 事件中无效果 |

`data()`、`targetWidget()`、`currentTargetWidget()` 的返回值只在当前回调内有效，不要保存。

## 解绑

绑定方法的最后一个参数是可选的 `EventHandle *`，传入后可以单独解绑：

```cpp
EventHandle handle;
widget.onClick([] { save(); }, &handle);
handle.off();
```

| 类型 | 方法 | 说明 |
| --- | --- | --- |
| `EventHandle` | `off()` | 解绑；重复调用或组件销毁后调用都安全 |
| `EventHandle` | `connected()` | 是否仍然绑定 |
| `ScopedEventHandle` | `out()` | 传给绑定方法的参数 |
| `ScopedEventHandle` | `off()`、`connected()` | 同上 |

`ScopedEventHandle` 在离开作用域、重新绑定或被移动赋值时自动解绑。

- 在回调内解绑会立即生效，回调对象在本次事件处理完后释放。
- 挂载前解绑会取消尚未生效的绑定。

### 各类绑定的覆盖方式

| 方法 | 再次调用时 | 清除方式 |
| --- | --- | --- |
| `on()`、`on*()`、`onThemeChange()`、`onDpiChange()` | 追加 | `EventHandle::off()` 或组件销毁 |
| `themeStyle(provider)` | 追加 | 组件销毁 |
| `bindText()` | 替换 | `clearTextBinding()` |
| `tooltip()` | 替换 | `tooltip(nullptr)` |
| `surface()` | 替换 | 设置默认状态背景 |
| `PopupPanel::onClose()`、`Part::onActivate()` | 替换 | 再次调用；不提供 `EventHandle` |

## 按键

| 事件码 | 触发时机 |
| --- | --- |
| `EventCode::Key` | 焦点组件收到按键 |
| `inputKeyEventCode()` | 键盘按下，在焦点切换之前 |
| `keyPreviewEventCode()` | 焦点组件处理按键之前；调用 `stopProcessing()` 可拦截该按键 |

输入框收到 Escape 时取消编辑，并阻止输入框处理这个按键：

```cpp
input.on(keyPreviewEventCode(), [](Event &event) {
  if (event.keyCode() != KeyCode::Escape) return;
  event.stopProcessing();
  cancelEditing();
});
```

## 返回请求

`onBackRequest()` 处理返回操作，例如关闭弹层或提示未保存内容。回调接收 `BackRequest &`，把 `handled` 设为 `true` 表示已处理，后续回调、组件默认行为和窗口返回都不再执行。

```cpp
page.onBackRequest([confirmRef](BackRequest &request) {
  if (!confirmRef) return;
  request.handled = true;
  confirmRef->hidden(false);
});
```

| `BackRequest` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `handled` | `bool` | `false` | 设为 `true` 后结束本次返回 |

- 返回请求由 `Window::requestBack()` 发起，处理顺序见 [多窗口 · 返回请求](/window/multi-window#返回请求)。
- 同一组件上，自己绑定的回调先于组件的默认行为执行。
- `BackRequest` 只在回调内有效。
- 支持挂载前绑定，也支持只能移动的 lambda。解绑方式同上。

## 自定义事件

`registerEventCode()` 分配一个新的事件码，`sendEvent()` 同步发送。

```cpp
const auto activated = registerEventCode();

widget.on(activated, [](Event &event) {
  if (auto *value = static_cast<const int *>(event.data()))
    handleActivation(*value);
});

int command = 1;
widget.sendEvent(activated, &command);
```

- 在 UI 线程调用。
- `data` 只在 `sendEvent()` 执行期间有效。
- 不能发送 `Delete`。组件已销毁时 `sendEvent()` 返回 `false`。

## 相关页面

- [Widget](/core/widget)
- [Container 与 Ref](/core/container-ref)
- [状态与数据绑定](/core/state-binding)
