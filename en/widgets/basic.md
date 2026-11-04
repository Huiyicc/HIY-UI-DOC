---
title: Basic Widgets
---

# Basic Widgets

In examples, `parent` is an already-mounted parent widget. Size units are logical pixels; constants like `HIYUI_AUTO`, `HIYUI_DEFAULT` see [Constants and Sentinel Values](/en/core/constants).

## Text and Image

| Widget | Purpose | Common Fields |
| --- | --- | --- |
| `Label` | Text | `text`, `fontSize`, `textColor`, `width`, `ellipsis`, `selectable` |
| `Icon` | Material Symbols icon | `codepoint`, `size`, `style`, `animated` |
| `Image` | Picture | `src`, `width`, `height`, `fit`, `opacity` |
| `Avatar` | Avatar; displays picture or text | `src`, `text`, `size`, `circle` |

Arrange icon and text on one line:

```cpp
HBox row({.gap = 8});
row.init(parent);

Icon({.codepoint = HIYUI_ICON_INFO, .size = 20}).init(row);
Label({.text = "Connection restored"}).init(row);
```

### Label

- Without `textColor`, uses theme text color; auto-updates on theme switch. Once set, color is fixed.
- `ellipsis` requires fixed width, percent width, or `flex()`.
- `selectable` works on SDL desktop only.

### Icon

| Method | Returns | Description |
| --- | --- | --- |
| `codepoint(cp)` | `Icon &` | Switch icon |
| `iconSize(size)` | `Icon &` | Icon size; widget is `size × size` square |
| `iconStyle(style)` | `Icon &` | Fill, weight, style |
| `animated(bool)` | `Icon &` | Animate icon transitions |
| `color(0xRRGGBB)`, `color(ThemeRole)` | `Icon &` | Fixed color or theme color |
| `colorFrom(widget)` | `Icon &` | Follow another widget's text color, including hover and pressed states; retains last color after target is destroyed |
| `opacity(opa)` | `Icon &` | Opacity |
| `rendered()` | `bool` | Icon visible; returns `false` when unmounted |

`animated` defaults `true`: calling `codepoint()` or `iconStyle()` smoothly morphs old icon shape to new. Direct switch when: `animated(false)`, theme disables animation, platform lacks FreeType. Size, color, opacity changes do not animate.

Play and pause icon toggle:

```cpp
Icon state({.codepoint = HIYUI_ICON_PLAY_ARROW, .size = 24});
state.init(parent).color(ThemeRole::Primary).clickable();
bool playing = true;
state.onClick([&] {
  playing = !playing;
  state.codepoint(playing ? HIYUI_ICON_PLAY_ARROW : HIYUI_ICON_PAUSE);
});
```

### Image

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `const void *` | `nullptr` | File path or image descriptor |
| `width`, `height` | `int` | `HIYUI_AUTO` | Auto uses original image size |
| `fit` | `ImageFit` | `Default` | Scaling mode |
| `opacity` | `uint8_t` | `255` | Opacity, `0`–`255` |
| `recolor` | `uint32_t` | `HIYUI_NONE` | Tint color; `HIYUI_NONE` disables tinting |
| `recolorOpa` | `uint8_t` | `255` | Tint strength, `0`–`255` |
| `gif` | `bool` | `false` | Play as GIF animation |

| `ImageFit` Value | Description |
| --- | --- |
| `Default` | Original size, top-left aligned |
| `Center` | Original size, centered |
| `Stretch` | Stretch to fill, aspect ratio ignored |
| `Contain` | Preserve aspect, show fully |
| `Cover` | Preserve aspect, fill, crop overflow |
| `Tile` | Repeat |

| Method | Returns | Description |
| --- | --- | --- |
| `src(path)` | `Image &` | Display file; path is copied |
| `src(const void *)` | `Image &` | Display image descriptor; descriptor and pixels must remain valid until replacement or widget destruction |
| `src(ImageBuffer)` | `Image &` | Display image from memory; pixels are copied, `ImageBuffer` can be released after call; invalid in GIF mode |
| `fit(ImageFit)` | `Image &` | Change scaling mode |
| `recolor(color, opa = 255)` | `Image &` | Change tinting |
| `gifPause()`, `gifResume()`, `gifRestart()` | `Image &` | Control GIF playback |

### Display Picture from Memory

`ImageBuffer` decodes image bytes or SVG text to pixels, then passes to `Image::src()`:

```cpp
#include <hiyui/misc/image_buffer.h>

ImageBuffer cover = ImageBuffer::decode(bytes.data(), bytes.size());
ImageBuffer logo = ImageBuffer::svg(svgText, 64, 64);

Image image;
image.init(parent);
if (cover.valid()) image.src(cover);
```

| Method | Returns | Description |
| --- | --- | --- |
| `decode(data, byteCount, maxPixels = 4 * 1024 * 1024)` | `ImageBuffer` | Decode PNG, JPEG, etc.; supported formats depend on decoders enabled at build time |
| `svg(source, width = 0, height = 0, maxPixels = 4 * 1024 * 1024)` | `ImageBuffer` | Convert SVG to pixels; `0` width/height uses SVG's own size |
| `valid()` | `bool` | Has image |
| `width()`, `height()` | `uint32_t` | Pixel width/height; `0` if no image |

- Call from UI thread. Input data can be released after call.
- Decode failure or invalid SVG returns empty `ImageBuffer`; `valid()` is `false`.
- Throws `std::length_error` if width × height exceeds `maxPixels`.

## Button and Selection

| Widget | Common Methods | Event |
| --- | --- | --- |
| `Button` | `text()`, `icon()` | `onClick()` |
| `Checkbox` | `checked()`, `isChecked()` | `onChange()` |
| `Radio` | `checked()`, `isChecked()` | `onChange()` |
| `Switch` | `checked()`, `isChecked()` | `onChange()` |
| `Slider` | `value()`, `range()` | `onChange()` |

Save setting when switch changes:

```cpp
Switch notifications({.checked = true});
notifications.init(parent);
notifications.onChange([&] {
  setNotifications(notifications.isChecked());
});
```

### Button

| `ButtonVariant` Value | Appearance |
| --- | --- |
| `Primary` | Solid primary color (default) |
| `Secondary` | Solid secondary color |
| `Outline` | Transparent background, primary border |
| `Ghost` | Transparent background, light on hover |
| `Link` | Text only, underline by default |

| Method | Returns | Description |
| --- | --- | --- |
| `icon(uint32_t)` | `Button &` | Set icon font; clears image icon; `0` removes icon |
| `icon(const void *)` | `Button &` | Set image icon; clears icon font; `nullptr` removes icon |
| `stateImage(state, src)` | `Button &` | Set background for a state |
| `textOverflow(TextOverflow)` | `Button &` | `Wrap` wraps long text, `Ellipsis` ellipses, `Dots` shows ellipsis, `Clip` clips |

`Radio` groups via `group` field; only one per group can be checked. `Checkbox`, `Switch`, `Slider` can bind state via `model()`; see [State and Data Binding](/en/core/state-binding).

## Input

`Input` edits single or multi-line plain text. Desktop SDL supports multi-cursor and rectangular selection.

```cpp
Input input({.placeholder = "Search", .width = 280});
input.init(parent);
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | Initial text |
| `placeholder` | `const char *` | `nullptr` | Hint text when empty |
| `password` | `bool` | `false` | Password mode; undo unavailable |
| `maxLength` | `int` | `0` | Max chars; `0` unlimited |
| `width` | `int` | `200` | Width |
| `height` | `int` | `HIYUI_AUTO` | Auto calculated from font |
| `multiline` | `bool` | `false` | Multi-line |
| `horizontalScroll` | `bool` | `false` | Horizontal scroll in multi-line; no auto-wrap |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Text color |
| `placeholderColor` | `uint32_t` | `HIYUI_DEFAULT` | Hint text color |
| `fontSize` | `int` | `0` | `0` uses theme font size |
| `radius` | `uint32_t` | `HIYUI_DEFAULT` | Corner radius |
| `borderless` | `bool` | `false` | No border, transparent background |
| `maxUndoSteps` | `int` | `50` | Undo steps; `0` disables |
| `multiCursor` | `bool` | `false` | Multi-cursor; desktop SDL only |
| `readOnly` | `bool` | `false` | Read-only; still selectable and copyable; code can modify |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `text(str)` / `text()` | `Input &` / `std::string` | Set or read content |
| `placeholder(text)` | `Input &` | Set hint text; updates on language change with `LocalizedText` |
| `passwordMode(bool)` | `Input &` | Toggle password mode |
| `multiline(bool)` | `Input &` | Toggle single/multi-line |
| `horizontalScroll(bool)` | `Input &` | Multi-line horizontal scroll |
| `readOnly(bool)` / `isReadOnly()` | `Input &` / `bool` | Set or query read-only |
| `clear()` | `Input &` | Clear content |
| `undo()`, `redo()` | `bool` | Undo, redo; returns `false` when read-only |
| `canUndo()`, `canRedo()` | `bool` | Can undo, redo |
| `selectAll()`, `clearSelection()` | `Input &` | Select all, clear selection |
| `selectedText()` | `std::string` | Selected text |
| `insertText(str)` | `Input &` | Insert at cursor, replace selection |
| `cursorPos()` / `cursorPos(pos)` | `int32_t` / `Input &` | Read or set cursor position |
| `selection()`, `selections()` | `InputSelection`, `std::vector<InputSelection>` | Primary selection, all selections |
| `addSelection(sel)` | `Input &` | Add selection; replaces primary when multi-cursor off |
| `clearAdditionalSelections()` | `Input &` | Keep primary selection only |
| `multiCursor(bool)` | `Input &` | Toggle multi-cursor |
| `multiCursorModifier(mod)` | `Input &` | Key modifier for adding cursors |
| `model(state)`, `clearTextBinding()` | `Input &` | Bind, unbind text state; see [State and Data Binding](/en/core/state-binding) |
| `onChange(f)` | `Input &` | Content changed |

Cursor and selection positions calculated in UTF-8 bytes.

Multi-cursor operations:

| Operation | Default Key | After `multiCursorModifier(InputMultiCursorModifier::Primary)` |
| --- | --- | --- |
| Add cursor | `Alt`/`Option` + click | `Ctrl`/`Cmd` + click |
| Rectangular select | `Shift+Alt`/`Shift+Option` + drag | Unchanged |

Non-desktop platforms ignore multi-cursor; `selections()` returns primary only.

### FloatLabelInput

Input with floating label. Empty and unfocused, label inside; focused or has content, label shrinks and moves to top-left.

```cpp
#include <hiyui/widget/float_label_input.h>

FloatLabelInput account({.label = "Account", .input = {.width = 280}});
account.init(parent);
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `label` | `const char *` | `nullptr` | Label text; empty uses `input.placeholder` |
| `input` | `InputProps` | `{}` | Inner input props; `input.borderless = true` hides border |
| `animated` | `bool` | `true` | Label animation; direct switch when theme disables |

| Method | Returns | Description |
| --- | --- | --- |
| `input()` | `Input &` | Inner input; call for selection, undo, etc. |
| `text(str)` / `text()` | `FloatLabelInput &` / `std::string` | Set or read content |
| `label(text)` | `FloatLabelInput &` | Change label; `nullptr` hides; updates on language change with `LocalizedText` |
| `clear()` | `FloatLabelInput &` | Clear |
| `focus()`, `addToGroup()` | `FloatLabelInput &` | Focus, add to keyboard focus group |
| `enabled(bool)` | `FloatLabelInput &` | Enable or disable |
| `onChange(f)` | `FloatLabelInput &` | Content changed |
| `onClick(f)` | `FloatLabelInput &` | Input clicked |
| `on(EventCode, f)` | `FloatLabelInput &` | Other events; `ValueChanged` targets this component, others target inner input |

## Status Display

`Progress`, `Spin`, `Spectrum`, `Toast` for progress, loading, color range, brief notification; full params see [API Reference](/en/api-reference/).

## Localized Text

Below methods accept `tr()`, `trn()` result; auto-update on language change. Plain string disables binding.

| Method | Returns | Description |
| --- | --- | --- |
| `Label::text(LocalizedText)` | `Label &` | Label text |
| `Button::text(LocalizedText)` | `Button &` | Button text |
| `Checkbox::text(LocalizedText)` | `Checkbox &` | Checkbox text; preserves checked state |
| `Radio::text(LocalizedText)` | `Radio &` | Radio text; preserves checked state |
| `Progress::text(LocalizedText)` | `Progress &` | Progress text; preserves progress value |

```cpp
Button save;
save.init(parent);
save.text(tr("app.save", "Save"));
```

Params, plural, language pack see [Internationalization](/en/core/i18n).
