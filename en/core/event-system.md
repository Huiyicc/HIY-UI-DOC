---
title: Events
---

# Events

Bind callbacks to widgets. Common events have shortcut methods; other events use `on()`.

```cpp
button.onClick([] { submit(); });
slider.onChange([] { updatePreview(); });

widget.on(EventCode::Key, [](Event &event) {
  handleKey(event.keyCode());
});
```

Callbacks can have no parameters or accept `Event &`. Callbacks auto-release when widget is deleted.

## Binding Methods

| Method | Event |
| --- | --- |
| `onClick()` | Click |
| `onPress()` | Press |
| `onLongPress()` | Long press |
| `onChange()` | Value change (slider, checkbox, etc.) |
| `onThemeChange()`、`onDpiChange()` | After theme or DPI change |
| `on(EventCode, callback)` | Any event |

Repeated bindings append callbacks; they don't replace existing ones.

## Common EventCode

| Category | Value |
| --- | --- |
| Pointer | `Pressed`、`Pressing`、`Released`、`Clicked`、`LongPressed` |
| Focus | `Focused`、`Defocused`、`Leave` |
| Input | `Key`、`ValueChanged` |
| Scrolling | `ScrollBegin`、`Scroll`、`ScrollEnd` |
| Widget | `ChildChanged`、`SizeChanged`、`StyleChanged`、`StateChanged`、`Delete` |
| Layout | `LayoutChanged`、`LayoutCompleted` |

`LayoutCompleted` fires after the widget's screen completes layout.

## Event

| Method | Returns | Description |
| --- | --- | --- |
| `code()` | `EventCode` | Event type |
| `keyCode()` | `KeyCode` | Key; returns `KeyCode::None` for non-key events |
| `data()` | `void *` | Event payload; may be null |
| `targetWidget()` | `Widget` | Widget that actually triggered the event; may be a child |
| `currentTargetWidget()` | `Widget` | Widget this callback is bound to |
| `pointerPositionPx(Point &)` | `bool` | Pointer position relative to current widget in physical pixels; returns `false` if no pointer input |
| `stopBubbling()` | `void` | Stop propagating to parent |
| `stopProcessing()` | `void` | Stop executing later callbacks; no-op during `Delete` event |

`data()`、`targetWidget()`、`currentTargetWidget()` return values are valid only in the current callback; don't save them.

## Unbinding

The last parameter of binding methods is optional `EventHandle *`; pass it to unbind later:

```cpp
EventHandle handle;
widget.onClick([] { save(); }, &handle);
handle.off();
```

| Type | Method | Description |
| --- | --- | --- |
| `EventHandle` | `off()` | Unbind; safe to repeat or call after widget deletion |
| `EventHandle` | `connected()` | Whether still bound |
| `ScopedEventHandle` | `out()` | Parameter to binding method |
| `ScopedEventHandle` | `off()`、`connected()` | Same as above |

`ScopedEventHandle` auto-unbinds on scope exit, rebind, or move assignment.

- Unbinding inside callback takes effect immediately; callback object released after event handling ends.
- Unbinding before mount cancels a binding that hasn't connected yet.

### Binding override modes

| Method | On repeat call | Clear way |
| --- | --- | --- |
| `on()`、`on*()`、`onThemeChange()`、`onDpiChange()` | Append | `EventHandle::off()` or widget destruction |
| `themeStyle(provider)` | Append | Widget destruction |
| `bindText()` | Replace | `clearTextBinding()` |
| `tooltip()` | Replace | `tooltip(nullptr)` |
| `surface()` | Replace | Setting default state background |
| `PopupPanel::onClose()`、`Part::onActivate()` | Replace | Call again; no `EventHandle` |

## Key Events

| Event Code | When |
| --- | --- |
| `EventCode::Key` | Focused widget receives key |
| `inputKeyEventCode()` | Key down, before focus switch |
| `keyPreviewEventCode()` | Before focused widget processes key; call `stopProcessing()` to consume |

Input field cancels edit on Escape and blocks it:

```cpp
input.on(keyPreviewEventCode(), [](Event &event) {
  if (event.keyCode() != KeyCode::Escape) return;
  event.stopProcessing();
  cancelEditing();
});
```

## Back Request

`onBackRequest()` handles back operation (e.g., close overlay or warn unsaved). Callback accepts `BackRequest &`; set `handled` to `true` to consume.

```cpp
page.onBackRequest([confirmRef](BackRequest &request) {
  if (!confirmRef) return;
  request.handled = true;
  confirmRef->hidden(false);
});
```

| `BackRequest` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `handled` | `bool` | `false` | Set to `true` to end this request |

- Back requests come from `Window::requestBack()`; see [Multi-Window · Back Request](/en/window/multi-window#back-request) for handling order.
- User callbacks on same widget run before widget default behavior.
- `BackRequest` valid only in callback.
- Supports pre-mount binding and move-only lambdas. Unbind like other events.

## Custom Events

`registerEventCode()` allocates a new event code; `sendEvent()` sends synchronously.

```cpp
const auto activated = registerEventCode();

widget.on(activated, [](Event &event) {
  if (auto *value = static_cast<const int *>(event.data()))
    handleActivation(*value);
});

int command = 1;
widget.sendEvent(activated, &command);
```

- Call on UI thread.
- `data` valid only during `sendEvent()`.
- Can't send `Delete`. Returns `false` on destroyed widget.

## Related Pages

- [Widget](/en/core/widget)
- [Container and Ref](/en/core/container-ref)
- [State and Data Binding](/en/core/state-binding)
