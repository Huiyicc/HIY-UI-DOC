---
title: Document List
---

## ListBlock

`ListBlock` organizes regular flow lists; direct `ListBlockItem` children share numbering rules. All operations on UI thread; usable when HTML and XML disabled.

### Header File

Component and item declarations in same header file.

```cpp
#include <hiyui/widget/list_block.h>
#include <hiyui/widget/label.h>
using namespace hiyui;
```

### Minimal Example

`parent` is already-mounted parent widget. List starts numbering from 12.

```cpp
ListBlock list({.marker = ListMarker::Decimal, .start = 12});
list.init(parent);
list(ListBlockItem{}(Label({.text = "Track light"})),
     ListBlockItem{}(Label({.text = "Organize notes"})));
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| marker | ListMarker | Disc | Default marker; Inherit uses Disc |
| start | int | 1 | Starting number |
| reversed | bool | false | Subsequent items decrement |
| startFromCount | bool | false | Use visible direct item count as start |
| indent | int | 40 | Initial left padding, 0–1000000 logical pixels |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| options(const ListBlockProps&) | ListBlock& / ListBlock&& | Replace numbering and marker |

### Markers

| Value | Description |
| --- | --- |
| Inherit | List uses Disc; items use parent marker or Disc |
| Disc | Solid circle |
| Circle | Hollow circle |
| Square | Solid square |
| Decimal | Decimal numbering |
| None | Hide marker; items still number |

### Advanced Usage

Items number in parent entry order; Flex order does not change. Hidden or `listed=false` do not count; nested lists number independently. Other direct children layout but not number.

Lists and items default block margin collapse. Marker outside box; list left padding reserves space. Theme and DPI refresh font, marker position, size.

## ListBlockItem

`ListBlockItem` accepts child widgets as content; marker aligns with first visible text line. Combine with `Label`, `RichText`, containers, nested lists.

### Header File

Use list component header file.

```cpp
#include <hiyui/widget/list_block.h>
```

### Minimal Example

`list` is already-mounted `ListBlock`. This and subsequent items renumber from 20.

```cpp
ListBlockItem item({.value = 20, .hasValue = true});
item.init(list);
item(Label({.text = "Continue here"}));
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| marker | ListMarker | Inherit | Use parent list marker or Disc |
| value | int | 0 | Number when hasValue true |
| hasValue | bool | false | Renumber from value |
| listed | bool | true | When false, hide marker and not number |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| options(const ListBlockItemProps&) | ListBlockItem& / ListBlockItem&& | Replace item settings |
| ordinal() const | int64_t | Current number; 0 if unmounted/hidden/destroyed |
| marker() const | ListMarker | Current marker; None if unmounted/hidden/destroyed |

### Advanced Usage

Marker uses item font and text color; gap is half font line height. No text: position by item font. No visible children: reserve line height, nothing for None or `listed=false`.

No selection state, fixed item height, or virtual scrolling.

## Related Pages

- [HTML Layout](/en/core/html-layout)
- [RichText](/en/widgets/rich-text)
- [Container and Ref](/en/core/container-ref)
