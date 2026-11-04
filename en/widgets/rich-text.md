---
title: Rich Text Display
---

## RichText

`RichText` displays segmented text and inline components with shared line breaking, text decoration, and fragment click support. All operations run on the UI thread; no HTML or XML build option needed.

### Header

Component declared in `<hiyui/widget/rich_text.h>`, also in total header.

```cpp
#include <hiyui/hiyui.h>
using namespace hiyui;
```

### Minimal Example

`parent` is an already-mounted parent component. Both runs layout in the same paragraph; `word` identifies the second text segment.

```cpp
RichText text;
text.init(parent).fillWidth().content({
    .runs = {{.text = "Hello "}, {.text = "world", .style = {.format = {.bold = true}}}},
    .spans = {{.id = "word", .firstRun = 1, .runCount = 1}}
});
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | Logical pixels; auto width sizes to content |
| `fontSize` | `int` | `0` | Logical pixels; 0 uses theme font size |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Default uses theme text color |
| `align` | `RichTextAlign` | `Left` | Horizontal alignment of each line |

Sentinel value definitions see [Constants and Sentinel Values](/en/core/constants).

`RichTextAlign` values:

| Value | Description |
| --- | --- |
| `Left` | Left align |
| `Center` | Center |
| `Right` | Right align |

### Methods

Chained methods return `RichText &` for lvalue, `RichText &&` for rvalue.

| Method | Returns | Description |
| --- | --- | --- |
| `init(parent)` | self reference | Mount to parent component |
| `content(value)` | self reference | Copy and replace content; callable before mount; old fragments become invalid |
| `formats(styles)` | `bool` | Replace all styles by run order, preserving fragment identity; returns false if not mounted, invalid, or count mismatch |
| `text()` | `std::string` | Current plain text; empty if not mounted or invalid |
| `fragment(id)` | `RichTextFragment` | Query by non-empty ID; empty if not found or component invalid |
| `fragmentAt(point)` | `RichTextFragment` | Hit relative to component top-left in physical pixels; empty if no hit |
| `onFragmentClick(handler, handle = nullptr)` | self reference | Append click callback accepting `const RichTextFragment &`; can unbind with event handle |

`content()` rejects duplicate non-empty IDs, duplicate widgets, out-of-bounds ranges, invalid styles, NUL in text, conflicting content, and non-direct children, throwing `std::invalid_argument`. Text and inline object total bytes exceeding `int` range throws `std::length_error`. `formats()` invalid styles throw `std::invalid_argument`.

### Content and Style

`RichTextContent` holds ordered content and queryable ranges.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `runs` | `std::vector<RichTextRun>` | empty | Ordered text, widgets, or breaks |
| `spans` | `std::vector<RichTextSpan>` | empty | Named or link ranges covering runs |

Each `RichTextRun` has mutually exclusive `text`, `widget`, `lineBreak`.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `std::string` | empty | UTF-8 text; empty string allowed |
| `style` | `RichTextStyle` | default style | This run's text and whitespace rules |
| `widget` | `Ref<Widget>` | empty | Inline widget wrapping whole line; must be direct child of this RichText; invalid reference treated as empty content |
| `lineBreak` | `bool` | `false` | Force break, unaffected by whitespace rules |

`RichTextStyle` character format fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `format.foreground` | `uint32_t` | `HIYUI_DEFAULT` | Foreground color; default uses component text color |
| `format.background` | `uint32_t` | `HIYUI_DEFAULT` | Highlight color; default is no highlight |
| `format.fontSize` | `int` | `0` | Logical pixels; 0 uses component font size |
| `format.bold` | `bool` | `false` | Bold |
| `format.italic` | `bool` | `false` | Italic |
| `format.underline` | `bool` | `false` | Underline |
| `format.strikethrough` | `bool` | `false` | Strikethrough |
| `whiteSpace` | `RichWhiteSpace` | `Normal` | Whitespace handling and auto-wrap |
| `lineHeight` | `float` | `0` | Minimum line height, 0–1000000 logical pixels; 0 uses font height |
| `foregroundOpacity` | `uint8_t` | `255` | Text opacity |
| `backgroundOpacity` | `uint8_t` | `255` | Highlight opacity |
| `hidden` | `bool` | `false` | Hide this run and update visibility of corresponding inline widget |
| `margin` | `BoxEdges` | zero pixels all sides | Inline widget outer margin; percentage relative to available line width |
| `baselineOffset` | `float` | `0` | Inline widget baseline offset in logical pixels; positive moves up |

`RichWhiteSpace` handles whitespace across consecutive runs; NBSP not collapsed as normal space.

| Value | Description |
| --- | --- |
| `Normal` | Collapse consecutive whitespace and auto-wrap |
| `NoWrap` | Collapse consecutive whitespace, no auto-wrap |
| `Pre` | Preserve whitespace and breaks, no auto-wrap |
| `PreWrap` | Preserve whitespace and breaks, allow auto-wrap |
| `PreLine` | Collapse spaces and preserve breaks, allow auto-wrap |

Preserved whitespace mode tab stop interval is eight spaces. Different formatted text can share one word without adding break point at run boundary.

`RichTextSpan` defines ranges by run index; nesting and empty ranges allowed.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `id` | `std::string` | empty | Non-empty queryable via `fragment()` |
| `href` | `std::string` | empty | Link target interpreted by application; no auto-navigation |
| `firstRun` | `size_t` | `0` | Start run index |
| `runCount` | `size_t` | `0` | Consecutive runs covered |

### Fragment Reference

`RichTextFragment` does not own component or content. Content replacement and component destruction invalidate it; `formats()`, width, theme, and DPI updates preserve identity and recompute visible range.

| Method | Returns | Description |
| --- | --- | --- |
| `operator bool()` | `bool` | Fragment and owner component still valid |
| `id()` | `std::string` | Fragment ID; empty if invalid |
| `href()` | `std::string` | Link target of this fragment or smallest enclosing range; equal-size ranges use later-declared; empty if invalid |
| `text()` | `std::string` | Fragment plain text, excluding inline widget text; empty if invalid |
| `owner()` | `Ref<RichText>` | Owner component; empty if invalid |
| `bounds()` | `std::vector<Rect>` | Physical pixel rectangles relative to component top-left; multiple if spanning lines; empty if no visible range or invalid |

`fragmentAt()` and fragment click return the hit range covering fewest runs; equal-size ranges use later-declared. `href()` can obtain target from enclosing link range.

### Advanced Usage

Inline button uses Button's click, focus, and style, with box bottom aligned to text baseline.

```cpp
RichText line;
line.init(parent).fillWidth();
Button action({.text = "Open"});
action.init(line);
line.content({.runs = {{.text = "Click "}, {.widget = Ref<Widget>(action)}, {.text = " to see details."}}});
```

Content replacement destroys old inline widgets no longer used and still owned by component. After moving a widget out of RichText, that widget stops participating in layout; content replacement does not destroy it. Scaling and theme changes update text measurement and inline widget layout.

Click named fragment and display its text in another Label.

```cpp
Label status;
status.init(parent);
text.onFragmentClick([target = status.ref()](const RichTextFragment &fragment) {
    target.with([&](Label &label) { label.text(fragment.text()); });
});
```

## Related Pages

- [HTML Layout](/en/core/html-layout)
- [Events](/en/core/event-system)
- [Container and Ref](/en/core/container-ref)
