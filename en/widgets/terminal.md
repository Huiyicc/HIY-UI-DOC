---
title: Terminal
---

## Terminal

Display terminal output with color, wide character, history scrolling, selection, and copy support. The component handles display and input only; it does not start shells, manage processes, or handle network connections.

### Header Files

```cpp
#include <hiyui/widget/terminal.h>        // Component
#include <hiyui/misc/terminal_model.h>    // Terminal model without UI
```

### Minimal Example

```cpp
Terminal terminal({.height = 320});
terminal.init(parent);
terminal.write("\x1b[32mReady\x1b[0m\r\n");
terminal.onData([](std::string_view bytes) { sendToShell(bytes); });
```

`sendToShell()` is provided by the application. Output can be written multiple times.

### Props

| Field | Type | Default | Description |
|---|---|---|---|
| `width` | `int` | `HIYUI_AUTO` | Logical pixels; `HIYUI_AUTO` fills parent container |
| `height` | `int` | `300` | Logical pixels |
| `fontSize` | `int` | `14` | Logical font size, positive integer |
| `scrollbackLines` | `int` | `2000` | Max history lines; `0` does not save history |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color, default follows theme |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Text color, default follows theme |
| `animated` | `bool` | `true` | Cursor blinks; does not blink when theme disables animation |
| `readOnly` | `bool` | `false` | Prevent input; selection, copy, and scroll still work |

See [Constants and Sentinel Values](/en/core/constants) for sentinel values.

### Methods

| Method | Returns | Description |
|---|---|---|
| `write(bytes)` | `Terminal &` | Write output; can contain UTF-8, control sequences, and null bytes; clears selection |
| `paste(text)` | `Terminal &` | Send input as paste; invalid in read-only mode |
| `clearScrollback()` | `Terminal &` | Clear history, retain current screen |
| `scrollLines(lines)` | `Terminal &` | Positive number scrolls up; clears selection |
| `fontSize(size)` | `Terminal &` | Change font size; `HIYUI_DEFAULT_INT` restores `14` |
| `terminalSize()` | `TerminalSize` | Current columns and rows; `0` when not mounted |
| `terminalSize(size)` | `Terminal &` | Fix columns and rows; if either not greater than `0`, auto-calculated from available space |
| `readOnly(value)` | `Terminal &` | Toggle read-only |
| `readOnly()` | `bool` | Is read-only; `false` when not mounted |
| `text()` | `std::string` | Current screen text, excluding history and trailing whitespace |
| `title()` | `std::string` | Title set by program via control sequence |
| `selectionText()` | `std::string` | Selected text; empty when not selected |
| `copySelection()` | `Terminal &` | Copy selected content to clipboard |
| `onData(callback, handle)` | `Terminal &` | Bytes to send to shell; callback parameter `std::string_view` |
| `onInput(callback, handle)` | `Terminal &` | Raw user input; callback parameter `const TerminalInput &` |
| `onResize(callback, handle)` | `Terminal &` | Column and row change; callback parameter `TerminalSize` |
| `onTitleChange(callback, handle)` | `Terminal &` | Title change; callback parameter `std::string_view` |

Settings, writes, and event bindings called before mounting take effect when mounted. After component deletion, writes and settings are invalid, queries return empty values.

`std::string_view` in callbacks is valid only during callback execution. Pass `EventHandle *` to call `off()` later to unbind.

`onData` and `onInput` trigger simultaneously. `onData` includes protocol data auto-replied by terminal; when using `TerminalModel`, accept only `onInput` to avoid duplicate sends.

### TerminalModel

Terminal model without UI, used to process output in background and then display in `Terminal`. The same instance cannot be called simultaneously by multiple threads.

| Method | Returns | Description |
|---|---|---|
| `TerminalModel(size = {80, 24}, scrollbackLines = 2000)` | — | Size not greater than `0` treated as `1`; negative history lines treated as `0` |
| `write(bytes)` | `void` | Write shell output |
| `input(input)` | `void` | Encode user input per current terminal mode |
| `resize(size)` | `void` | Change columns and rows; invalid if not greater than `0` |
| `size()` | `TerminalSize` | Current columns and rows |
| `takeOutput()` | `std::string` | Take data to send to shell; empty when none |
| `text()` | `std::string` | Current screen text |
| `screen()` | `std::string` | Current screen draw data, write to `Terminal` to display |

Connect model and component:

```cpp
TerminalModel model({80, 24});
Terminal view;
view.terminalSize(model.size()).init(parent);
view.onInput([&model](const TerminalInput &input) { model.input(input); });

model.write("\x1b[31mremote output\x1b[0m");
view.write(model.screen());
std::string outgoing = model.takeOutput();   // Send to shell
```

Model lifetime must exceed view callback lifetime. When updating on background thread, schedule view updates via application UI thread. `screen()` excludes history.

Font size auto-shrinks when fixed rows/columns exceed available space.

### TerminalInput

| Field | Description |
|---|---|
| `type` | Input type, see table below |
| `key` | Key for `Key` type |
| `character` | Unicode codepoint for `Character` type |
| `modifiers` | Modifier key mask: Shift `1`, Alt `2`, Ctrl `4` |
| `text` | Text for `Text`, `Paste` type, valid only in callback |
| `row`、`column` | Mouse row and column, starting from `0` |
| `button` | `0` move, `1`–`3` button, `4`/`5` wheel up/down |
| `pressed` | Mouse button pressed, or focus gained |

| `TerminalInputType` Value | Description |
|---|---|
| `Text` | Text input |
| `Key` | Direction, editing, or F1–F12 function key |
| `Character` | Single character |
| `Paste` | Paste |
| `Focus` | Focus change |
| `Mouse` | Mouse operation |

## Related Pages

- [Events](/en/core/event-system)
- [Theme](/en/styling/theme)
