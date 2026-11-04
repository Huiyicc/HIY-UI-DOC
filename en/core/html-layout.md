---
title: HTML Layout
---

# HTML Layout

Generate component tree from HTML and CSS, then get components by ID to bind events.

Enable `HIYUI_ENABLE_HTML_LAYOUT` at build (default `OFF`), then include `<hiyui/hiyui.h>` or `<hiyui/html/html_layout.h>`.

## Minimal Example

Load page into mounted `host`, bind click to button.

```cpp
auto page = HtmlLayout::fromString(host, R"(
  <main style="display:flex;gap:12px;padding:16px">
    <button id="open">Open Project</button>
  </main>)");

page.get("open").with([](Widget &button) {
  button.onClick([] { openProject(); });
});
```

Loading completes synchronously on UI thread. Page size determined by `host`, width/height/theme/DPI changes auto-relayout.

## Generated Components

| HTML | Component |
| --- | --- |
| `div`、`section`、`main` etc. containers | `Box` |
| Plain text | `Label` |
| Mixed text like `<p>a <b>b</b></p>` | `RichText` |
| `button`、standalone `a` | `Button` |
| `a` in text | `RichText` link fragment |
| `ul`、`ol`、`li` | `ListBlock`、`ListBlockItem` |
| `img`、`svg` | `Image` |

Generated components are ordinary, support full component API. Links trigger click, don't navigate; scripts don't execute.

Supported tags and CSS properties see [CSS Support Range](/en/core/html-css).

## Runtime Methods

| Method | Returns | Description |
| --- | --- | --- |
| `fromString(parent, html, options = {})` | `HtmlLayout` | Load page; failure removes created components, keeps diagnostics |
| `fromString(parent, html, options, profile)` | `HtmlLayout` | Same, use custom tags |
| `fromString(parent, html, options, profile, resources)` | `HtmlLayout` | Same, specify image and stylesheet source |
| `get(id)` | `Ref<Widget>` | Get component by `id`; empty when absent or destroyed |
| `fragment(id)` | `RichTextFragment` | Get text fragment by `id` in mixed text |
| `root()` | `Ref<Widget>` | Get page root component; empty on failure or destroyed |
| `diagnostics()` | `const std::vector<HtmlDiagnostic>&` | Error and warning list |
| `hasErrors()` | `bool` | `true` when has errors |
| `operator bool()` | `bool` | `true` when root valid and no errors |

`html` copied at call, can release after.

## Remove and Reload

`HtmlLayout` only queries, destroying it doesn't delete page. Remove page by destroying root:

```cpp
page.root().destroy();
```

After root destroyed, `get()`、`fragment()` return empty. Each `fromString()` call creates new page, destroy old root before replacing.

`HtmlLayout` can move, not copy.

## Load Options

`HtmlLoadOptions` limits input scale, prevents abnormal input consuming memory.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `maxBytes` | `size_t` | `1024 * 1024` | HTML byte limit |
| `maxNodes` | `size_t` | `4096` | Node count limit, includes elements、text and inline fragments |
| `maxDepth` | `size_t` | `64` | Nesting depth limit |
| `maxResourceBytes` | `size_t` | `8 * 1024 * 1024` | CSS and image byte limit |
| `maxImagePixels` | `size_t` | `4 * 1024 * 1024` | Image pixel limit |
| `policy` | `HtmlLoadPolicy` | `Strict` | How to handle unsupported content |

| `HtmlLoadPolicy` Value | Description |
| --- | --- |
| `Strict` | Unsupported tags and styles are errors, page not loaded |
| `WebImport` | Skip common web decoration styles、scripts and `on*` attributes, record as warning; unknown tags as containers |

`WebImport` suits importing web copy. Skipped content see [CSS Support Range · Web Import](/en/core/html-css#web-import).

```cpp
auto page = HtmlLayout::fromString(host, html, {.policy = HtmlLoadPolicy::WebImport});
```

## Images and Stylesheets

`img`、`background-image`、`<link rel="stylesheet">` and `@import` read through `HtmlResources`.

```cpp
// directory is absolute path, ends with /
auto page = HtmlLayout::fromString(host,
    R"(<link rel="stylesheet" href="page.css"><img src="cover.png">)",
    {}, {}, {.baseUrl = directory});
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `baseUrl` | `std::string` | Empty | Relative path base directory, end with `/`; empty only accepts absolute paths |
| `image` | `HtmlImageProvider` | `nullptr` | Custom image reader; empty reads local file |
| `stylesheet` | `HtmlStylesheetProvider` | `nullptr` | Custom CSS reader; empty reads local file |
| `context` | `std::shared_ptr<void>` | Empty | Context passed to readers, released after page remove |

Library doesn't network. Implement reader for network address、archive or embedded resource:

| Reader Function | Can Return |
| --- | --- |
| `image` | File path `std::string`、encoded bytes `std::vector<uint8_t>`、`ImageBuffer`; `std::monostate` means failure |
| `stylesheet` | CSS text `std::string`; `std::monostate` means failure |

Readers called on UI thread, same address read once per page, cannot modify or destroy `host` in reader. Missing image or read failure causes page load failure, diagnostic code `ResourceUnavailable`.

## Text Fragments

Text with `id` in mixed text not independent component, use `fragment()`:

```cpp
auto page = HtmlLayout::fromString(host,
    R"(<p>Hello <strong id="word">world</strong></p>)");
std::string word = page.fragment("word").text();   // "world"
```

Fragment methods and click events see [RichText](/en/widgets/rich-text).

## Custom Tags

`HtmlProfile` maps custom tags to components, provides default CSS. Map `<ui-card>` to `Card`:

```cpp
HtmlProfile profile;
profile.tags = {{
  .tag = "ui-card",
  .factory = [](Widget &parent, const HtmlElementView &, void *) {
    Card card;
    card.init(parent);
    return HtmlComponentResult{Ref<Widget>(card), {}};
  },
}};
profile.defaultCss = "ui-card { display:block; padding:16px; }";

auto page = HtmlLayout::fromString(host,
    R"(<ui-card><p>Project Details</p></ui-card>)", {}, profile);
```

| `HtmlTagMapping` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tag` | `std::string` | Empty | Tag name, case-insensitive; replace built-in when same name |
| `content` | `HtmlContentMode` | `Children` | What can write in tag |
| `factory` | `HtmlComponentFactory` | `nullptr` | Create one component under `parent` and return |
| `validate` | `HtmlAttributeValidator` | `nullptr` | Check attributes before create; return `false` on failure |
| `context` | `std::shared_ptr<void>` | Empty | Pass to `factory` and `validate`, released after page remove |

| `HtmlContentMode` Value | Description |
| --- | --- |
| `None` | Tag content empty |
| `Text` | Only plain text, through `element.text` to `factory` |
| `Children` | Children under returned `contentHost`; empty `contentHost` uses `root` |

`factory` create only one component under `parent`, cannot modify existing. Read attribute with `element.attribute("name")`.

Style priority low to high: built-in default → `defaultCss` → page CSS → `style` attribute, `!important` rule same as browser. `defaultCss` cannot use `!important`.

## Diagnostics

Load failure, `diagnostics()` explain reason; `WebImport` skipped content also recorded.

| Field | Description |
| --- | --- |
| `severity` | `Warning` or `Error`; only warning means normal load |
| `code` | Error type like `UnsupportedSyntax`、`ResourceUnavailable`、`LimitExceeded` |
| `element` | Problem element: `id`、tag name or selector |
| `property` | Problem CSS property |
| `message` | Error description |
| `source` | Problem CSS file address; empty for inline |
| `value` | Skipped declaration or value |
| `action` | Skip way: `None`、`UseContainer`、`IgnoreDeclaration`、`IgnoreElement`、`IgnoreAttribute` |

## Related Pages

- [CSS Support Range](/en/core/html-css)
- [RichText](/en/widgets/rich-text)
- [Document Lists](/en/widgets/list-block)
- [Container and Ref](/en/core/container-ref)
- [XML Layout](/en/xml/quick-start)
