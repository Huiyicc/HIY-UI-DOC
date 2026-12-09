---
title: Go Binding
---

# Go Binding

Call `hiyui-c.dll` from Go; no cgo needed. Source in `binding/go`, module name `hiyui-go`.

## Minimal Example

```go
package main

import "hiyui-go/ui"

func main() {
  ui.Run(func(app *ui.App) {
    window := app.OpenWindow(ui.WindowProps{Title: "Hiy-UI Go", Width: 420, Height: 260})

    content := ui.NewVBox(window.Screen(), ui.VBoxProps{Padding: 24, Gap: 12})
    status := ui.NewLabel(content, ui.LabelProps{Text: "Clicks: 0"})
    ui.NewButton(content, ui.ButtonProps{Text: "Click Me"}).
      OnClick(func() { status.SetText("Clicked") })

    window.SetRoot(content)
  })
}
```

```bash
cd binding/go
go build -o out/hello.exe ./demo/hello
```

## Setup

| Requirement | Description |
| --- | --- |
| Go 1.26 or later | |
| `hiyui-c.dll` | Build with `HIYUI_BUILD_C_BINDING=ON`; HTML features need `HIYUI_ENABLE_HTML_LAYOUT=ON` |
| Python 3.10 or later | Binding regeneration only; `gofmt` in `PATH` |

Currently Windows amd64 only.

## Build Gallery

```bash
# Sync DLL, language packs, resources
py scripts/sync_go_assets.py --build-dir <build-dir>

cd binding/go
# DLL and exe same directory
go build -o out/gallery.exe ./demo/gallery
# DLL embedded in exe
go build -tags embeddll -o out/gallery-single.exe ./demo/gallery
```

`sync_go_assets.py` default build dir `test/cmake-build-debug`, output `binding/go/out`. Language packs from `demo_c_gallery` build; rebuild `demo_c_gallery` after DLL rebuild.

Run gallery with working directory as exe location.

## Load Runtime

`hiyui.Load()` searches for `hiyui-c.dll` in order:

1. `HIYUI_DLL` environment variable path
2. Executable directory
3. DLL embedded via `embeddll` build tag, extracted to `%TEMP%/hiyui-c-<hash>.dll`
4. System search path

`Load()` returns error and prompts rebuild when DLL too old.

## Two-Layer Package

| Package | Contents |
| --- | --- |
| `hiyui-go/ui` | Recommended; components as Go types |
| `hiyui-go/hiyui` | Script-generated; direct C function mapping |
| `hiyui-go/hiyui/lv` | Native LVGL functions; see [Native LVGL Interop](/en/languages/native-lvgl) |

For `ui` uncovered features, get underlying handle with `Widget.Handle()` and call `hiyui` package; wrap handle as container with `ui.Wrap(handle)`.

## ui Package Conventions

| Item | Rule |
| --- | --- |
| Create component | `ui.New<Component>(parent, <Component>Props{...})` |
| Props zero value | Equals default except for configurations requiring initialization |
| Bool fields defaulting true | Use `*bool`; `nil` means default |
| Props needing init | `RichTextProps`, `ListBlockProps`, `ListBlockItemProps` use corresponding `Default*Props()`; bool fields use `BoolTrue`, `BoolFalse` |
| ComboChart configuration | `DefaultComboChartProps()`, `DefaultComboSeries()`, `DefaultComboAxis()`; boolean fields use `bool` |
| Setter | Chain returns component |
| Getter | No `Get` prefix |
| Duration | `time.Duration` |
| Event | `OnClick` etc. lifetime with component; `Subscribe(code, fn)` returns `*Subscription`; `Cancel()` unbinds |
| Resource-owning objects | Do not copy by value; `Destroy()` noop on `nil` and repeat calls |

## State Binding

```go
volume := ui.NewBoundedIntState(70, 0, 100)

ui.NewSlider(row, ui.SliderProps{}).SetFlex(1).BindModel(volume)
ui.NewLabel(row, ui.LabelProps{}).
  BindStateTextConvert(volume, func(v int32) string { return fmt.Sprintf("%d%%", v) })

sub := volume.Watch(func(current, previous int32) { fmt.Println(current) })
defer sub.Off()
```

| Function | Description |
| --- | --- |
| `NewIntState`, `NewBoundedIntState`, `NewBoolState`, `NewStringState`, `NewTextState` | Create state |
| `Get`, `Set`, `Watch`, `Release` | Read, write (returns `StateResult`), subscribe, release |
| `Slider.BindModel` | Needs `NewBoundedIntState` state |
| `Input.BindModel` | Needs `NewTextState` state |

Type mismatch on `BindModel` panics. Rebind replaces old.

## HTML Layout

```go
page := ui.NewHtmlLayoutFromString(host, `<button id="open">Open</button>`, nil)
if button := page.ById("open"); button != nil {
  button.OnClick(openProject)
}

// Remove page
if root := page.Root(); root != nil {
  root.Destroy()
}
page.Destroy()
```

| Function | Description |
| --- | --- |
| `NewHtmlLayoutFromString`, `NewHtmlLayoutFromMemory` | Load; `options` `nil` for default |
| `DefaultHtmlLoadOptions()` | Load options default; `Policy` `HtmlLoadStrict` or `HtmlLoadWebImport` |
| `NewHtmlResources(baseURL, image, stylesheet)` | Image and stylesheet sources; read functions optional |
| `NewHtmlLayoutFromStringWithResources` etc. | Load with resources |
| `NewHtmlProfile(defaultCSS, tags)` | Custom tags; `HtmlTagMapping.Factory` returns `HtmlComponentResult` |
| `NewHtmlLayoutFromStringWithProfile` etc. | Load with profile and resources |
| `Valid`, `HasErrors`, `Diagnostics` | Query results and diagnostics; diagnostics strings are copies |
| `Root`, `ById`, `Fragment` | Query components and text fragments |
| `Destroy` | Release query handle; does not delete page |

Returns `nil` on feature not compiled or creation failure. Resources and profile releasable after load returns.

```go
options := ui.DefaultHtmlLoadOptions()
options.Policy = ui.HtmlLoadWebImport
resources := ui.NewHtmlResources(assetDirectory, nil, nil)
page := ui.NewHtmlLayoutFromStringWithResources(host, html, &options, resources)
resources.Destroy()
```

HTML and CSS support range identical to C++; see [HTML Layout](/en/core/html-layout).

## Other Native Features

| Feature | Go |
| --- | --- |
| Box layout | `DefaultBoxLayout()`, `ApplyBoxLayout()`, `ClearBoxLayout()`; cannot use zero struct |
| Styling | `StyleSpecDefault()` then set `FontStyle`, `LineHeightPx`, `Backdrop.SampleBehind` |
| Style override | `NewStyleOverride()`; `Set`, `Reset`, `Destroy` |
| Image | `DecodeImageBuffer()`, `NewSvgImageBuffer()` return buffer; `Destroy()` after; `Image.SetBuffer()` copies pixels |
| RichText | `RichText.SetContent()`; `Fragment()` returns fragment needing `Destroy()`; `OnFragmentClick` fragment valid in callback only; save with `Clone()` |
| Document list | `ListBlock.SetOptions()`, `ListBlockItem.Ordinal()`, `Marker()` |
| Button text overflow | `TextOverflow` property or `SetTextOverflow()` |
| Feature query | `ui.Capabilities() & ui.CapHtmlLayout` |

## hiyui Package Naming

| C | Go |
| --- | --- |
| `hiyui_wdg_fill_width` | `WdgFillWidth` |
| `hiyui_widget_t*` | `Widget` |
| `hiyui_button_props_t` | `ButtonProps` |
| `HIYUI_ALIGN_START` | `AlignStart` |
| `HIYUI_ICON_SEARCH` | `IconSearch` |
| `HIYUI_AUTO` | `Auto` |

Name conflicts add suffix: enum members `Kind`, macros `Value`, icon codepoints `Codepoint`; types same-named as function add `Kind`.

| Item | Rule |
| --- | --- |
| String | Interned via `CStr`; returned pointer long-lived; empty becomes `NULL` |
| Callback with `user_data` | Use `XxxCB` wrapper, e.g., `WdgOnClickCB(w, func(){})`; subscriptions with `destroy` clean on unbind |
| Callback without `user_data` | `purego.NewCallback` per call; ~1024 limit single process; cache reuse on frequent call |

### Functions Without CB Wrapper

`hiyui_anim_start_to`, `hiyui_confirm_dialog_show`, `hiyui_property_grid_register_editor`, `hiyui_xml_context_register_command` have multiple callbacks; call original function variable.

Float param callbacks (e.g., `hiyui_tick_fn`) and 16-byte struct return callbacks (e.g., `hiyui_xml_factory_fn`) use `TickCallback`, `XmlWidgetFactoryCallback` generated callback values.

## Regenerate Binding

`hiyui` package generated from C headers by `scripts/export.py`; do not edit manually.

```bash
py scripts/export.py go                                     # Generate
py scripts/export.py go --check                             # Check only
py scripts/export.py go --icon-header path/to/icon_codepoints.h
py scripts/export.py ast --output tmp/hiyui-c-api.json      # Export C interface only
```

Default icon header `test/cmake-build-debug/hiyui/binding/c/icon_gen/hiyui-c/public/icon_codepoints.h`.

`ui` package hand-written; needs update after C interface changes.

## ComboChart

Start with `ui.DefaultComboChartProps()`, `ui.DefaultComboSeries()` and `ui.DefaultComboAxis()`, then change fields. Boolean fields use plain `bool`; `false` explicitly disables a feature.

Create a curve with three category values:

```go
props := ui.DefaultComboChartProps()
props.PointCount = 3
chart := ui.NewComboChart(parent, props)
series := ui.DefaultComboSeries()
series.Type = ui.ComboSeriesCurve
index := chart.AddSeries(series)
chart.SetData(index, []int32{10, ui.ChartPointNone, 30})
```

`SetData(index, nil)` clears data and `SetXLabels(nil)` restores numeric labels. `SetYAxis` and `SetY2Axis` configure automatic or manual ranges. `SetViewport` and `ViewAll` control the shared viewport. `BindSeriesName`, `BindAxisLabel` and `BindAxisUnit` update on language changes, alongside title and category-label bindings.

`OnSelect(func(ui.ComboChartSelection))` returns `*ui.Subscription`, or `nil` on failure. `DataIndex` is a zero-based category index or `ui.ChartCategoryNone`; `Locked` is the lock state. `Cancel()` detaches and releases the subscription; do not reuse it afterward. See [ComboChart](/en/widgets/advanced#combochart).

## Related Pages

- [C Binding](/en/languages/c)
- [Native LVGL Interop](/en/languages/native-lvgl)
- [HTML Layout](/en/core/html-layout)
