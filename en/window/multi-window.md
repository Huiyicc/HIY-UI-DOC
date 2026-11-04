---
title: Multi-Window
---

# Multi-Window

An application can create multiple windows and navigate between them.

```cpp
auto &main = createWindow("Main", {960, 640});
auto &details = createWindow("Details", {720, 520});

main.root(MainView{});
details.root(DetailsView{});
```

## Navigation

```cpp
navigate(details, Transition::SlideLeft);
goBack(Transition::SlideRight);
```

| Method | Description |
| --- | --- |
| `navigate(window, transition)` | Show `window`, record in navigation history |
| `goBack(transition)` | Close current page, return to previous page; previous page content preserved |

- Navigating to current page does not add history.
- Navigating to a page already in history deletes entries after it; deleted pages are not destroyed.
- Reentrant calls during animation are ignored.

| Platform | Behavior |
| --- | --- |
| Desktop | Each window is an independent system window |
| Android, FBDEV | All windows share one screen; `navigate()` switches the displayed page; only the current page receives input |

## Back Request

Back button calls the window's `requestBack()`:

```cpp
Button({.text = "Back"})
  .init(parent)
  .onClick([target = &window] { target->requestBack(); });
```

Each request executes the first applicable handling step:

| Order | Handling |
| --- | --- |
| 1 | Close topmost overlay (dialog, menu, etc.); overlays disallowing close block back |
| 2 | End current input: cancel IME precompose, close soft keyboard, exit edit state |
| 3 | From focused widget outward, call `onBackRequest()` and component default back behavior; example: `ListDetail` returns from details to list, `WindowFrame` closes drawer |
| 4 | Return to previous page in navigation history |

Without focus, starts from the most recently interacted area.

| Return | Situation |
| --- | --- |
| `true` | Handled, including canceled close request |
| `false` | Nothing to return, window unavailable, or reentered request |

- On root page with nothing to handle, does not exit the application.
- Back does not save or discard drafts. Use [`onBackRequest()`](/en/core/event-system#back-request) to show confirmation.
- `goBack()` directly returns to previous page, bypassing the above steps.

Auto-triggered by:

| Platform | Key |
| --- | --- |
| SDL desktop | Unhandled Esc |
| Android | System back key |
| FBDEV | Esc, Back |

Key repeat triggers once only; keys handled by input field or shortcuts do not trigger.

## Close

- After window closes, the corresponding `Window&` reference becomes invalid. If a callback captures a window reference, ensure the callback does not run after the window is destroyed.
- Last window closes triggers `Application::run()` to return.
- `Application::quit()` closes entire application; any window canceling close cancels the quit.

## DPI

When a window moves to a display with different DPI, the library recalculates scaling and layout auto-updates by logical size. Override `Application::resolveContentScale()` for custom scaling.

## Related Pages

- [Application](/en/core/application)
- [Window Creation and Configuration](/en/window/window-api)
- [Events · Back Request](/en/core/event-system#back-request)
