---
title: State and Data Binding
---

# State and Data Binding

`State<T>` is subscribable data. Bind widgets to state; business code only changes state, UI updates automatically. All reads, writes, and subscriptions happen on the UI thread.

`State` supports `int32_t`, `bool`, and `std::string`; other types don't compile.

```cpp
struct SettingsModel {
  State<int32_t> volume = State<int32_t>::bounded(70, 0, 100);
  State<bool> wifi{false};
  State<std::string> name = State<std::string>::text(
      "Device", {.multiline = false, .maxLength = 32});
};

void buildSettings(Widget &parent) {
  SettingsModel vm;

  VBox({.padding = 16, .gap = 12}).init(parent)(
      Slider{}.model(vm.volume),
      Label{}.bindText(vm.volume, [](int32_t value) {
        return std::to_string(value) + "%";
      }),
      Switch{}.model(vm.wifi),
      Button({.text = "50%"}).onClick([volume = vm.volume]() mutable {
        volume.trySet(50);
      })
  );
}
```

`State` handles are shared. Bindings and events capture them by value; they stay valid after the build function returns.

## Creation

| Way | Description |
| --- | --- |
| `State<T>{}` | Initial value `T{}`, no constraints |
| `State<T> s(initial)` | Set initial value; throws `StateError` if string is invalid UTF-8 |
| `State<int32_t>::bounded(initial, min, max)` | Integer confined to closed range; throws `StateError` if `min` > `max` |
| `State<std::string>::text(initial, rules)` | String state with rules; throws `StateError` if initial value is invalid |

| `TextRules` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `multiline` | `bool` | `false` | `false` replaces newlines with space; `true` normalizes to LF, CRLF counts as one newline |
| `maxLength` | `uint32_t` | `0` | Maximum Unicode code points, `0` means unlimited; excess is truncated |

Constraints are immutable after creation; bindings don't change them. Text state rejects invalid UTF-8 and content with NUL bytes, returning `InvalidValue`. Business validation is app code's responsibility.

## Reading and Writing

| Method | Returns | Description |
| --- | --- | --- |
| `get()` | `T` | Copy of current value; throws `StateError` if handle is invalid |
| `set(value)`, `operator=(value)` | `State &` | Write value; throws `StateError` on failure |
| `trySet(value)` | `StateWriteResult` | Like `set`, returns result, doesn't throw |
| `valid()` | `bool` | Whether handle is still valid |
| `watch(callback)` | `StateSubscription<T>` | Subscribe to subsequent changes; callback not called at registration |

`volume = 50` is equivalent to `volume.set(50)`. Use `trySet` and handle the result in event callbacks and LVGL callbacks; use `set` only in deliberate business writes.

| `StateWriteResult` Field | Type | Description |
| --- | --- | --- |
| `status` | `StateStatus` | `Changed`, `Unchanged`, `InvalidState`, `InvalidValue`, `InvalidOperation`, `Cycle`, `OutOfMemory`, `CallbackFailed` |
| `normalized` | `bool` | Value was modified by constraints (e.g., truncated) |
| `committed` | `bool` | New value written; may be true even on failure |

Write processing order: normalize by constraints → compare with old value → check for cycles → commit → update bound widgets → call `watch` callbacks.

- Same-value write returns `Unchanged`, notifies no one.
- Writing a different value to a state currently notifying returns `Cycle`; writing the same value returns `Unchanged`.
- No batching or queueing. Consecutive writes notify separately.

## Copy and Move

| Operation | Result |
| --- | --- |
| Copy | Shares the same state node, no second copy |
| Move | Transfers handle; source `valid()` becomes `false` |
| `a = b` (two `State` objects) | Won't compile |
| `a = b.get()` | Writes `b`'s current value to `a`; `a`'s subscriptions unchanged |

Structs with `State` fields can be copy-constructed but not assigned as a whole. Restore defaults by writing individual fields.

## Subscriptions

```cpp
auto sub = volume.watch([](const int32_t &current, const int32_t &previous) {
  log(previous, current);
});
```

Callback parameters are valid only within the callback. Callbacks can write other states; writing the state currently notifying follows the cycle rules above.

`StateSubscription` is move-only. Destruction, assignment from another value, or calling `off()` cancels the subscription; `off()` can be called repeatedly. Save it as a member of a page or business object.

| Method | Returns | Description |
| --- | --- | --- |
| `off()` | `void` | Cancel subscription |
| `connected()` | `bool` | Whether subscription is valid |
| `error()` | `std::optional<StateStatus>` | `InvalidState` (invalid handle) or `CallbackFailed` (callback threw, subscription deactivated) |

- Subscriptions created inside a callback don't participate in the current notification; subscriptions cancelled inside a callback are skipped.
- If callback throws, that subscription deactivates, other subscriptions continue, write result reports `CallbackFailed`.

## Widget Bindings

- `bind*` is one-way: state changes update widget, user actions don't write back to state.
- `model*` is two-way: user actions write to state after passing through state constraints, syncing all bound widgets.

| Widget | Method | Direction | State Requirement |
| --- | --- | --- | --- |
| Label | `bindText(State<std::string>)` | State → text | none |
| Label | `bindText(State<T>, converter)` | State → text or translation | none |
| Slider | `bindValue(State<int32_t>)` | State → value | none |
| Slider | `model(State<int32_t>)` | Two-way | created with `bounded` |
| Switch | `bindChecked(State<bool>)` | State → checked | none |
| Switch | `model(State<bool>)` | Two-way | none |
| Input | `model(State<std::string>)` | Two-way, binds committed text | created with `text` |

Each method accepts an optional `BindingHandle *` to receive an unbind handle. `clearValueBinding()`, `clearCheckedBinding()`, `clearTextBinding()` unbind while preserving the displayed value; repeated calls are no-op.

Converters return `std::string` or `LocalizedText`. Returning `LocalizedText` retranslates automatically on language change. Converters must not write any state; doing so returns `InvalidOperation`.

### Rules

- Can be called before mounting: connection established and current value displayed at mount; calls after mount take effect immediately.
- Each property has one source. Rebinding replaces the old; static text, translations, and state bindings replace each other.
- Two-way: `value()`, `checked()`, `text()`, `clear()` and other setters are equivalent to writing the state. `Notify` only controls whether to emit the widget's change event.
- One-way: calling a setter unbinds first, then sets the value.
- `Slider::range()` change unbinds `model`, doesn't affect `bindValue`. `Input::multiline()` change unbinds `model`.
- `Input` binds committed text; IME pre-edit content is not written to state. When content equals state value, rewrite is skipped (keeping cursor, selection, undo history). When edit operations (input, paste, undo) are rejected by state, the input widget reverts to the state value and binding enters `Failed`.
- `Slider::model` applies the state's range and current value without events; dragging and keyboard adjustments write to state in real-time.
- Writes triggered by program during state notification don't emit widget events. Rejected writes are discarded; binding remains unchanged.

One-way binding can diverge from state until the next state change overwrites it; writing a value the state already holds returns `Unchanged`, doesn't refresh the widget. Use `model` when the widget must always equal state.

## BindingHandle

Move-only. Destruction doesn't unbind; call `off()` to unbind.

| Method | Returns | Description |
| --- | --- | --- |
| `off()` | `void` | Unbind; repeated and post-deletion calls are no-op |
| `connected()` | `bool` | Binding is active and widget still exists |
| `phase()` | `BindingPhase` | `Pending`, `Connected`, `Disconnected`, `TargetGone`, `Failed` |
| `error()` | `BindingFailReason` | `None`, `InvalidState`, `ConstraintMismatch`, `ConvertFailed`, `ApplyFailed` |

After rebinding the same property, the old handle refers only to the old connection. After widget destruction, enters `TargetGone`; after converter or apply failure, enters `Failed` and deactivates.

## Notes

:::warning
- `set` and assignment throw `StateError` on failure; use `trySet` in LVGL callbacks.
- Binding methods throw `BindingError` when required constraints are missing (`Slider::model` without range, `Input::model` without text rules).
- Exceptions from converter or widget at binding establishment propagate; the handle records `ConvertFailed` or `ApplyFailed` and deactivates.
:::

:::info
`State` doesn't hold theme colors, coordinates, fonts, or animation intermediate values; theme and DPI changes don't rebuild it. Writing to state updates widget properties synchronously; layout and drawing are handled by the main loop.
:::

## Related Pages

- [Events](/en/core/event-system)
- [Widget Syntax](/en/core/syntax-design)
- [Internationalization](/en/core/i18n)
