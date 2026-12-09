---
title: C Binding
---

# C Binding

The `hiyui-c` runtime library provides a C interface and is the foundation for Go, Easy Language, and other bindings. Complete function list in [C API Reference](/en/bindings/c/).

## Integration

Include `<hiyui/c/hiyui.h>` and link `hiyui::c`:

```cmake
find_package(hiyui-c CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE hiyui::c)
```

Enable `HIYUI_BUILD_C_BINDING` when building from source; use `HIYUI_C_STATIC=ON` for static library. SDK integration in [SDK Packaging and Integration](/en/guide/sdk#integrating-c-sdk); examples in `binding/c/demo/`.

## Minimal Example

```c
#include <hiyui/c/hiyui.h>

static void HIYUI_CALL on_click(void *ud) { hiyui_quit(); }

static void HIYUI_CALL setup(hiyui_app_t *app, void *ud) {
  hiyui_win_t *win = hiyui_win_create(app, "Demo", 640, 480);
  hiyui_widget_t *root = hiyui_vbox_create(hiyui_win_screen(win), NULL);
  hiyui_wdg_fill(root);

  hiyui_label_props_t label = {.text = "Hiy-UI"};
  hiyui_label_create(root, &label);

  hiyui_button_props_t button = {.text = "Close"};
  hiyui_wdg_on_click(hiyui_button_create(root, &button), on_click, NULL);

  hiyui_win_set_root(win, root);
}

int main(void) { return hiyui_run(setup, NULL); }
```

## Common Rules

| Rule | Description |
| --- | --- |
| Threading | Call only on UI thread, except ABI query and `hiyui_post_ui()` |
| Callbacks | Declared as `HIYUI_CALL`; `__stdcall` on Windows |
| Strings | Input and return as UTF-8; input is copied at call time |
| Props | Pass `NULL` for defaults; except for structs requiring initialization below, `0` represents the field default |
| Tri-state bool | `HIYUI_BOOL_DEFAULT` is `0`, `HIYUI_BOOL_FALSE` is `-1`, `HIYUI_BOOL_TRUE` is `1` |
| Widget handles | Managed by parent; destroyed with parent; use `hiyui_wdg_destroy()` for explicit deletion |
| Save widget across callbacks | Use `hiyui_ref_create()`; `hiyui_ref_get()` returns `NULL` after destruction |
| Callback data | Interfaces with `destroy` parameter take ownership of `user_data`; `destroy` called once on unbind or registration failure |
| Other handles | `_destroy` counterpart releases handles obtained from `_create`; `NULL`-safe; only released once |

### Structs Requiring Initialization

These structs have non-zero defaults. Call their init function before use, then modify needed fields:

| Struct | Init |
| --- | --- |
| `hiyui_combo_chart_props_t`、`hiyui_combo_series_t`、`hiyui_combo_axis_t` | `hiyui_combo_chart_props_init()`、`hiyui_combo_series_init()`、`hiyui_combo_axis_init()` |
| `hiyui_box_layout_t` | `hiyui_box_layout_init()` |
| `hiyui_layout_values_t`, `hiyui_layout_rule_t`, `hiyui_layout_rules_t` | `hiyui_layout_values_init()`, `hiyui_layout_rule_init()`, `hiyui_layout_rules_init()` |
| `hiyui_list_detail_props_t` | `hiyui_list_detail_props_init()` |
| `hiyui_style_spec_t` | `hiyui_style_spec_default()` |
| `hiyui_rich_text_props_t`, `hiyui_rich_text_style_t` | `hiyui_rich_text_props_init()`, `hiyui_rich_text_style_init()` |
| `hiyui_list_block_props_t`, `hiyui_list_block_item_props_t` | `hiyui_list_block_props_init()`, `hiyui_list_block_item_props_init()` |
| `hiyui_html_load_options_t`, `hiyui_html_diagnostic_t` | `hiyui_html_load_options_init()`, `hiyui_html_diagnostic_init()` |
| `hiyui_terminal_props_t`, `hiyui_property_grid_props_t` | `hiyui_terminal_props_init()`, `hiyui_property_grid_props_init()` |
| Toolbar, Tilt Card, Diagnostics Config | `hiyui_tool_bar_props_init()` etc., `hiyui_tilt_params_init()`, `hiyui_diagnostics_config_init()` |

```c
hiyui_box_layout_t layout;
hiyui_box_layout_init(&layout);
layout.grow = 1;
hiyui_wdg_box_layout(widget, &layout);
```

## Post from Other Threads

`hiyui_post_ui(cb, ud, destroy)` queues a callback for UI thread execution; callable from any thread.

| Return | Description |
| --- | --- |
| `HIYUI_POST_ACCEPTED` | Queued; callback runs at most once; unexecuted tasks cancelled when main loop stops |
| `HIYUI_POST_QUEUE_FULL` | Queue full; not executed |
| `HIYUI_POST_STOPPED` | `cb` is `NULL`, main loop not started or stopped; not executed |

When `destroy` is non-`NULL`, it is called exactly once regardless of result; do not release `ud` yourself. Posting does not wait for callback completion. Callbacks and `destroy` must not throw.

## Version and Capabilities Query

These functions require no initialization and callable from any thread:

| Function | Returns |
| --- | --- |
| `hiyui_c_version()` | Product version string |
| `hiyui_c_abi_version()` | ABI version, currently `1`, matches `HIYUI_C_ABI_VERSION` |
| `hiyui_c_interface_fingerprint()` | Interface fingerprint, 64-bit hex string, matches SDK `manifest.json` `interface.fingerprint` |
| `hiyui_c_capabilities()` | Compiled features bitmask; ignore unknown bits |

| Capability Bit | Description |
| --- | --- |
| `HIYUI_C_CAP_XML_LAYOUT` | XML layout |
| `HIYUI_C_CAP_HTML_LAYOUT` | HTML layout |
| `HIYUI_C_CAP_FREETYPE` | FreeType fonts |
| `HIYUI_C_CAP_HARFBUZZ` | HarfBuzz text shaping |
| `HIYUI_C_CAP_FFMPEG` | Video playback |
| `HIYUI_C_CAP_ACCESSIBILITY` | System accessibility |
| `HIYUI_C_CAP_DIAGNOSTICS` | Diagnostics |

Capability bits indicate the runtime includes the feature, not device support. For example, having FFmpeg does not guarantee hardware decoding.

```c
if (!(hiyui_c_capabilities() & HIYUI_C_CAP_HTML_LAYOUT)) {
  /* Runtime does not include HTML layout */
}
```

## C++ to C Mapping

Common interfaces listed by topic. C function naming convention: `hiyui_<object>_<operation>`; generic widget operations prefix with `hiyui_wdg_`.

### Application and Window

| C++ | C |
| --- | --- |
| `Application::run()`, `quit()` | `hiyui_run()`, `hiyui_quit()` |
| `createWindow()` | `hiyui_win_create()`, `hiyui_win_create_ex()` |
| `Window::root()` | `hiyui_win_set_root()` |
| `Window::requestBack()` | `hiyui_win_request_back()` |
| `navigate()`, `goBack()` | `hiyui_app_navigate()`, `hiyui_app_go_back()` |

### Widget

| C++ | C |
| --- | --- |
| `initPrimitive()` | `hiyui_primitive_create()` |
| `textContent()`, `textOverflow()` | `hiyui_wdg_set_text_content()`, `hiyui_wdg_get_text_content()`, `hiyui_wdg_text_overflow()` |
| `parent()`, `childAt()`, `reparent()` | `hiyui_wdg_parent()`, `hiyui_wdg_child_at()`, `hiyui_wdg_reparent()` |
| `fill()`, `fillWidth()`, `flex()` | `hiyui_wdg_fill()`, `hiyui_wdg_fill_width()`, `hiyui_wdg_flex()` |
| `maxWidth()`, `maxHeight()` | `hiyui_wdg_max_width()`, `hiyui_wdg_max_height()` |
| `scrollMode()`, `scrollbars()`, `scrollSnap()` | `hiyui_wdg_scroll_mode()`, `hiyui_wdg_scrollbars()`, `hiyui_wdg_scroll_snap()` |
| `scrollToXPx()`, `scrollByPx()`, `scrollIntoView()` | `hiyui_wdg_scroll_to_x_px()`, `hiyui_wdg_scroll_by_px()`, `hiyui_wdg_scroll_into_view()` |
| `themeStyle(WidgetType)`, `themeStyle(provider)` | `hiyui_wdg_theme_style()`, `hiyui_wdg_bind_theme_style()` |
| `style(Style)`, `style(StyleSet)` | `hiyui_wdg_apply_style_spec()`, `hiyui_wdg_apply_style_spec_set()` |
| `destroy()` | `hiyui_wdg_destroy()` |
| `Widget(lv_obj_t*)`, `raw()` | `hiyui_native_wrap()`, `hiyui_wdg_raw()` |

### Ref

| C++ | C |
| --- | --- |
| `Ref<T>` binding | `hiyui_ref_create()`, `hiyui_ref_bind()` |
| Get widget, `with()` | `hiyui_ref_get()`, `hiyui_ref_with()` |
| `Ref::destroy()` | `hiyui_ref_destroy_target()` |
| Release ref itself | `hiyui_ref_destroy()` |

### Events

| C++ | C |
| --- | --- |
| `onClick()`, `onChange()` etc. | `hiyui_wdg_on_click()`, `hiyui_wdg_on_change()` etc. |
| `on()` | `hiyui_wdg_on()` |
| Unbind `EventHandle` | `hiyui_event_off()`, `hiyui_event_handle_destroy()` |
| `onBackRequest()` | `hiyui_wdg_on_back_request()`; set `handled` non-zero in callback to mark handled |
| `registerEventCode()`, `sendEvent()` | `hiyui_event_register()`, `hiyui_wdg_send_event()` |
| `Event::data()`, `keyCode()` | `hiyui_event_data()`, `hiyui_event_key()` |
| `stopBubbling()`, `stopProcessing()` | `hiyui_event_stop_bubbling()`, `hiyui_event_stop_processing()` |

`HIYUI_EVENT_KEY_PREVIEW` can only be subscribed to, not sent via `hiyui_wdg_send_event()`.

### State

| C++ | C |
| --- | --- |
| `State<int32_t>`, `State<bool>`, `State<std::string>` | `hiyui_state_create_int()`, `hiyui_state_create_bool()`, `hiyui_state_create_string()` |
| Ranged integer state | `hiyui_state_create_int_bounded()` |
| `get()`, `set()` | `hiyui_state_get_int()`, `hiyui_state_set_int()` etc. |
| `Label::bindText(state)` | `hiyui_label_bind_state_text()`, `hiyui_label_bind_state_text_convert()` |
| `Slider::bindValue()`, `model()` | `hiyui_slider_bind_state_value()`, `hiyui_slider_bind_model()` |
| `Switch::bindChecked()` | `hiyui_switch_bind_state_checked()`, `hiyui_switch_bind_model()` |
| `Input::model()` | `hiyui_input_bind_model()` |
| Unbind | `hiyui_binding_off()` |

### Responsive and Layout Rules

| C++ | C |
| --- | --- |
| `viewportMetrics()` | `hiyui_wdg_get_viewport_metrics()` |
| `layoutEnvironment()`, `onEnvironmentChange()` | `hiyui_wdg_layout_environment()`, `hiyui_wdg_on_environment_change()` |
| `layoutRules()`, `clearLayoutRules()` | `hiyui_wdg_layout_rules()`, `hiyui_wdg_clear_layout_rules()` |
| `WindowFrame` and its areas | `hiyui_window_frame_create()`, `hiyui_frame_header_create()`, `hiyui_frame_navigation_create()`, `hiyui_frame_content_create()` |
| `ListDetail` | `hiyui_list_detail_create()`, `hiyui_list_detail_list_create()`, `hiyui_list_detail_content_create()` |

In `hiyui_wdg_layout_rules(w, host, rules)`, `host` `NULL` uses direct parent; `rules` `NULL` clears rules. Returns `1` when accepted and config copied.

```c
hiyui_layout_rule_t rule;
hiyui_layout_rule_init(&rule);
rule.min_width = 320;
rule.values.fields = HIYUI_LAYOUT_FIELD_FLOW;
rule.values.flow = HIYUI_FLEX_ROW;

hiyui_layout_rules_t rules;
hiyui_layout_rules_init(&rules);
rules.base.fields = HIYUI_LAYOUT_FIELD_FLOW;
rules.base.flow = HIYUI_FLEX_COLUMN;
rules.rules = &rule;
rules.count = 1;

hiyui_wdg_layout_rules(actions, NULL, &rules);
```

### Box Layout

| C++ | C |
| --- | --- |
| `BoxLayout` | `hiyui_box_layout_t`; initialize with `hiyui_box_layout_init()` |
| `boxLayout()`, `clearBoxLayout()` | `hiyui_wdg_box_layout()`, `hiyui_wdg_clear_box_layout()` |
| `BoxLength::minimum`, `maximum` | Effective only when `has_minimum`, `has_maximum` true |

### Styling

| C++ | C |
| --- | --- |
| `Style` | `hiyui_style_spec_t`; initialize with `hiyui_style_spec_default()` |
| `Style::fontStyle`, line height, `Backdrop::sampleBehind` | `font_style`, `line_height_px`, `backdrop.sample_behind` |
| `StyleOverride` | `hiyui_style_override_create()`, `_set()`, `_reset()`, `_valid()`, `_destroy()` |

`hiyui_style_override_reset()` removes override and unbinds; cannot be used for other widgets after. `_destroy()` removes override and releases handle; does not destroy widget.

`HIYUI_BORDER_SIDE_NONE` disables all borders, different from unset (zero value).

### Images

| C++ | C |
| --- | --- |
| `ImageBuffer::create()` | `hiyui_image_buffer_create()` |
| `ImageBuffer::decode()`, `svg()` | `hiyui_image_buffer_decode()`, `hiyui_image_buffer_svg()` |
| `Image::src(ImageBuffer)` | `hiyui_image_set_buffer()`; buffer releasable after pixel copy; pass `NULL` to clear |
| Release | `hiyui_image_buffer_destroy()` |

### RichText and Document List

| C++ | C |
| --- | --- |
| `RichText` | `hiyui_rich_text_create()` |
| `content()`, `formats()` | `hiyui_rich_text_set_content()`, `hiyui_rich_text_set_formats()` |
| `fragment()`, `fragmentAt()` | `hiyui_rich_text_get_fragment()`, `hiyui_rich_text_fragment_at()` |
| Fragment `id()`, `href()`, `text()`, `bounds()` | `hiyui_rich_text_fragment_id()` etc. |
| `onFragmentClick()` | `hiyui_rich_text_on_fragment_click()`; fragments valid only during callback; save with `hiyui_rich_text_fragment_clone()` |
| `ListBlock`, `ListBlockItem` | `hiyui_list_block_create()`, `hiyui_list_block_item_create()` |
| Numbering and markers | `hiyui_list_block_item_ordinal()`, `hiyui_list_block_item_marker()` |

Release fragment handles with `hiyui_rich_text_fragment_destroy()`.

### HTML Layout

| C++ | C |
| --- | --- |
| `HtmlLayout::fromString()` | `hiyui_html_layout_from_string()`, `hiyui_html_layout_from_memory()` |
| With `HtmlResources` | `hiyui_html_layout_from_memory_with_resources()` |
| With `HtmlProfile` | `hiyui_html_layout_from_memory_with_profile()` |
| `HtmlLoadOptions` | `hiyui_html_load_options_t`; initialize with `hiyui_html_load_options_init()` |
| `HtmlResources` | `hiyui_html_resources_create()`, `hiyui_html_resources_destroy()` |
| `HtmlProfile` | `hiyui_html_profile_create()`, `hiyui_html_profile_destroy()` |
| `get()`, `root()`, `fragment()` | `hiyui_html_layout_get_by_id()`, `hiyui_html_layout_root()`, `hiyui_html_layout_fragment()` |
| `operator bool()`, `hasErrors()` | `hiyui_html_layout_valid()`, `hiyui_html_layout_has_errors()` |
| `diagnostics()` | `hiyui_html_layout_diagnostic_count()`, `hiyui_html_layout_get_diagnostic()` |
| Release | `hiyui_html_layout_destroy()` |

```c
hiyui_html_layout_t *page = hiyui_html_layout_from_string(host,
    "<button id='open'>Open Project</button>", NULL);

/* Remove page */
hiyui_wdg_destroy(hiyui_html_layout_root(page));
hiyui_html_layout_destroy(page);
```

- Pass `options` `NULL` to use default limits.
- `hiyui_html_layout_t` is for query only; releasing it does not delete the page.
- Load failure still returns handle; read diagnostics. Returns `NULL` on feature not compiled or invalid parameters.
- Initialize with `hiyui_html_diagnostic_init()` before reading diagnostics. Strings in diagnostics valid until next `hiyui_html_layout_get_diagnostic()` call or handle release.
- `struct_size` and `abi_version` in `hiyui_html_load_options_t` and `hiyui_html_diagnostic_t` filled by init function; do not modify manually. Current `HIYUI_HTML_ABI_VERSION` is `1`.
- Resources and profile handles releasable immediately after load return; page retains needed data until root widget destroyed, then call `destroy`.

### Internationalization

| C++ | C |
| --- | --- |
| `tr()`, `trn()` | `hiyui_tr()`, `hiyui_trn()` |
| `translate()` | `hiyui_translate()` |
| `setLocale()`, `setSourceLocale()`, `setFallbackLocales()` | `hiyui_set_locale()`, `hiyui_set_source_locale()`, `hiyui_set_fallback_locales()` |
| `currentLocale()`, `sourceLocale()`, `availableLocales()` | `hiyui_current_locale()`, `hiyui_source_locale()`, `hiyui_available_locales()` |
| `registerLanguagePack()`, `removeLanguagePack()` | `hiyui_language_pack_register()`, `hiyui_language_pack_remove()` |
| `loadLanguagePackFile()`, `loadLanguageDirectory()` | `hiyui_language_pack_load_file()`, `hiyui_language_directory_load()` |
| `exportMessages()` | `hiyui_i18n_export_messages()` |
| `Button::text(LocalizedText)` etc. | `hiyui_button_bind_text()`, `hiyui_label_bind_text()` etc. |

String-returning functions use caller-provided buffer. Pass `NULL, 0` to query needed bytes (including `\0`); returns `0` on failure. Insufficient buffer writes empty string, no truncation.

```c
hiyui_text_arg_t args[] = {
  {.name = "name", .kind = HIYUI_TEXT_ARG_STRING, .text = "Alice"},
};
hiyui_localized_text_t text = hiyui_tr("app.hello", "Hello, {name}");
text.arguments = args;
text.argument_count = 1;
hiyui_label_bind_text(label, text);
```

Language pack embedding same as C++; see [Internationalization](/en/core/i18n).

### Accessibility

| C++ | C |
| --- | --- |
| `accessibility()` | `hiyui_wdg_accessibility()` |
| `accessibilityRole()`, `accessibilityChanged()` | `hiyui_wdg_accessibility_role()`, `hiyui_wdg_accessibility_changed()` |
| `accessibilityName()`, `accessibilityDescription()` | `hiyui_wdg_set_accessibility_name()`, `hiyui_wdg_set_accessibility_description()` |
| Bind localized text | `hiyui_wdg_bind_accessibility_name()`, `hiyui_wdg_bind_accessibility_description()` |
| `tooltip()` | `hiyui_wdg_tooltip()`, `hiyui_wdg_tooltip_ex()` |

### Desktop Mouse

`hiyui_mouse_move_register()` adds move listener; `hiyui_mouse_wheel_register()` replaces wheel listener; corresponding `_unregister()` unbinds. Coordinates in physical pixels. Non-desktop platforms return `0`.

## C Gallery

```bash
cmake -S . -B build -DHIYUI_BUILD_C_BINDING=ON
cmake --build build --target demo_c_gallery
```

Source in `binding/c/demo/`; one component per page in `pages/`.

## ComboChart

Initialize `hiyui_combo_chart_props_t`, `hiyui_combo_series_t` and `hiyui_combo_axis_t` with `hiyui_combo_chart_props_init()`, `hiyui_combo_series_init()` and `hiyui_combo_axis_init()`. Numeric fields are used as supplied: color `0` is black and opacity `0` is transparent.

Create a bar series:

```c
hiyui_combo_chart_props_t props;
hiyui_combo_chart_props_init(&props);
props.point_count = 3;
hiyui_widget_t *chart = hiyui_combo_chart_create(parent, &props);
hiyui_combo_series_t series;
hiyui_combo_series_init(&series);
series.type = HIYUI_COMBO_SERIES_BAR;
int index = hiyui_combo_chart_add_series(chart, &series);
```

Overlay `HIYUI_COMBO_SERIES_LINE`, `HIYUI_COMBO_SERIES_CURVE` and `HIYUI_COMBO_SERIES_BAR`. Secondary-axis series require `dual_y_axis = HIYUI_BOOL_TRUE`. `hiyui_combo_chart_set_data(chart, index, NULL, 0)` clears data; `HIYUI_CHART_POINT_NONE` denotes a missing value.

`hiyui_combo_chart_on_select()` passes a zero-based category index, tri-state lock value and user data. Compare `locked` to `HIYUI_BOOL_TRUE`. Pass the address of a `NULL` event handle for independent detachment, then release it with `hiyui_event_handle_destroy()`. Repeated registrations add subscriptions.

Title, series names, category labels, axis titles and units support `bind_*` translation bindings. See [ComboChart](/en/widgets/advanced#combochart) for configuration and behavior.

## Related Pages

- [C Language with XML](/en/languages/c-xml)
- [C API Reference](/en/bindings/c/)
- [Native LVGL Interop](/en/languages/native-lvgl)
- [SDK Packaging and Integration](/en/guide/sdk)
