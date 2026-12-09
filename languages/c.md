---
title: C 绑定
---

# C 绑定

`hiyui-c` 运行库提供 C 接口，也是 Go、易语言等绑定的基础。完整函数列表见 [C API 参考](/bindings/c/)。

## 接入

包含 `<hiyui/c/hiyui.h>`，链接 `hiyui::c`：

```cmake
find_package(hiyui-c CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE hiyui::c)
```

从源码构建时打开 `HIYUI_BUILD_C_BINDING`，`HIYUI_C_STATIC=ON` 生成静态库。SDK 接入见 [SDK 打包与接入](/guide/sdk#接入-c-sdk)，示例程序见 `binding/c/demo/`。

## 最小示例

```c
#include <hiyui/c/hiyui.h>

static void HIYUI_CALL on_click(void *ud) { hiyui_quit(); }

static void HIYUI_CALL setup(hiyui_app_t *app, void *ud) {
  hiyui_win_t *win = hiyui_win_create(app, "Demo", 640, 480);
  hiyui_widget_t *root = hiyui_vbox_create(hiyui_win_screen(win), NULL);
  hiyui_wdg_fill(root);

  hiyui_label_props_t label = {.text = "Hiy-UI"};
  hiyui_label_create(root, &label);

  hiyui_button_props_t button = {.text = "关闭"};
  hiyui_wdg_on_click(hiyui_button_create(root, &button), on_click, NULL);

  hiyui_win_set_root(win, root);
}

int main(void) { return hiyui_run(setup, NULL); }
```

## 通用规则

| 规则 | 说明 |
| --- | --- |
| 线程 | 除 ABI 查询和 `hiyui_post_ui()` 外，只在 UI 线程调用 |
| 回调 | 声明为 `HIYUI_CALL`，Windows 上为 `__stdcall` |
| 字符串 | 输入和返回均为 UTF-8；输入在调用时复制 |
| Props | 传 `NULL` 使用默认值；除下表要求初始化的结构体外，`0` 表示字段默认值 |
| 三态布尔 | `HIYUI_BOOL_DEFAULT` 为 `0`，`HIYUI_BOOL_FALSE` 为 `-1`，`HIYUI_BOOL_TRUE` 为 `1` |
| 组件句柄 | 由父组件管理，父组件销毁时一起销毁；主动删除用 `hiyui_wdg_destroy()` |
| 跨回调保存组件 | 用 `hiyui_ref_create()`，组件销毁后 `hiyui_ref_get()` 返回 `NULL` |
| 回调数据 | 带 `destroy` 参数的接口接管 `user_data`，解绑或注册失败时调用 `destroy` 一次 |
| 其他句柄 | `_create` 得到的句柄用对应的 `_destroy` 释放，`NULL` 安全，只能释放一次 |

### 必须先初始化的结构体

以下结构体的默认值不是全零，使用前调用初始化函数，再修改需要的字段：

| 结构体 | 初始化 |
| --- | --- |
| `hiyui_combo_chart_props_t`、`hiyui_combo_series_t`、`hiyui_combo_axis_t` | `hiyui_combo_chart_props_init()`、`hiyui_combo_series_init()`、`hiyui_combo_axis_init()` |
| `hiyui_box_layout_t` | `hiyui_box_layout_init()` |
| `hiyui_layout_values_t`、`hiyui_layout_rule_t`、`hiyui_layout_rules_t` | `hiyui_layout_values_init()`、`hiyui_layout_rule_init()`、`hiyui_layout_rules_init()` |
| `hiyui_list_detail_props_t` | `hiyui_list_detail_props_init()` |
| `hiyui_style_spec_t` | `hiyui_style_spec_default()` |
| `hiyui_rich_text_props_t`、`hiyui_rich_text_style_t` | `hiyui_rich_text_props_init()`、`hiyui_rich_text_style_init()` |
| `hiyui_list_block_props_t`、`hiyui_list_block_item_props_t` | `hiyui_list_block_props_init()`、`hiyui_list_block_item_props_init()` |
| `hiyui_html_load_options_t`、`hiyui_html_diagnostic_t` | `hiyui_html_load_options_init()`、`hiyui_html_diagnostic_init()` |
| `hiyui_terminal_props_t`、`hiyui_property_grid_props_t` | `hiyui_terminal_props_init()`、`hiyui_property_grid_props_init()` |
| 工具栏、倾斜卡片、诊断配置 | `hiyui_tool_bar_props_init()` 等、`hiyui_tilt_params_init()`、`hiyui_diagnostics_config_init()` |

```c
hiyui_box_layout_t layout;
hiyui_box_layout_init(&layout);
layout.grow = 1;
hiyui_wdg_box_layout(widget, &layout);
```

## 从其他线程投递

`hiyui_post_ui(cb, ud, destroy)` 把回调放到 UI 线程执行，可以在任意线程调用。

| 返回值 | 说明 |
| --- | --- |
| `HIYUI_POST_ACCEPTED` | 已入队，回调最多执行一次；主循环停止时未执行的任务被取消 |
| `HIYUI_POST_QUEUE_FULL` | 队列已满，不执行 |
| `HIYUI_POST_STOPPED` | `cb` 为 `NULL`、主循环未启动或已停止，不执行 |

`destroy` 不为 `NULL` 时，无论结果如何都恰好调用一次，调用方不要再释放 `ud`。投递不等待回调完成。回调和 `destroy` 不能抛出异常。

## 版本与功能查询

以下函数无需初始化，可在任意线程调用：

| 函数 | 返回 |
| --- | --- |
| `hiyui_c_version()` | 产品版本字符串 |
| `hiyui_c_abi_version()` | ABI 版本，当前为 `1`，与 `HIYUI_C_ABI_VERSION` 相同 |
| `hiyui_c_interface_fingerprint()` | 接口指纹，64 位十六进制字符串，与 SDK `manifest.json` 的 `interface.fingerprint` 相同 |
| `hiyui_c_capabilities()` | 已编译功能的位掩码，忽略未知位 |

| 功能位 | 说明 |
| --- | --- |
| `HIYUI_C_CAP_XML_LAYOUT` | XML 布局 |
| `HIYUI_C_CAP_HTML_LAYOUT` | HTML 布局 |
| `HIYUI_C_CAP_FREETYPE` | FreeType 字体 |
| `HIYUI_C_CAP_HARFBUZZ` | HarfBuzz 文本整形 |
| `HIYUI_C_CAP_FFMPEG` | 视频播放 |
| `HIYUI_C_CAP_ACCESSIBILITY` | 系统无障碍 |
| `HIYUI_C_CAP_DIAGNOSTICS` | 诊断功能 |

功能位只表示运行库包含该功能，不代表设备支持，例如有 FFmpeg 不保证能硬件解码。

```c
if (!(hiyui_c_capabilities() & HIYUI_C_CAP_HTML_LAYOUT)) {
  /* 运行库未包含 HTML 布局 */
}
```

## C++ 与 C 对照

以下按主题列出常用接口。C 函数名的规则是 `hiyui_<对象>_<操作>`，通用组件操作前缀为 `hiyui_wdg_`。

### 应用与窗口

| C++ | C |
| --- | --- |
| `Application::run()`、`quit()` | `hiyui_run()`、`hiyui_quit()` |
| `createWindow()` | `hiyui_win_create()`、`hiyui_win_create_ex()` |
| `Window::root()` | `hiyui_win_set_root()` |
| `Window::requestBack()` | `hiyui_win_request_back()` |
| `navigate()`、`goBack()` | `hiyui_app_navigate()`、`hiyui_app_go_back()` |

### Widget

| C++ | C |
| --- | --- |
| `initPrimitive()` | `hiyui_primitive_create()` |
| `textContent()`、`textOverflow()` | `hiyui_wdg_set_text_content()`、`hiyui_wdg_get_text_content()`、`hiyui_wdg_text_overflow()` |
| `parent()`、`childAt()`、`reparent()` | `hiyui_wdg_parent()`、`hiyui_wdg_child_at()`、`hiyui_wdg_reparent()` |
| `fill()`、`fillWidth()`、`flex()` | `hiyui_wdg_fill()`、`hiyui_wdg_fill_width()`、`hiyui_wdg_flex()` |
| `maxWidth()`、`maxHeight()` | `hiyui_wdg_max_width()`、`hiyui_wdg_max_height()` |
| `scrollMode()`、`scrollbars()`、`scrollSnap()` | `hiyui_wdg_scroll_mode()`、`hiyui_wdg_scrollbars()`、`hiyui_wdg_scroll_snap()` |
| `scrollToXPx()`、`scrollByPx()`、`scrollIntoView()` | `hiyui_wdg_scroll_to_x_px()`、`hiyui_wdg_scroll_by_px()`、`hiyui_wdg_scroll_into_view()` |
| `themeStyle(WidgetType)`、`themeStyle(provider)` | `hiyui_wdg_theme_style()`、`hiyui_wdg_bind_theme_style()` |
| `style(Style)`、`style(StyleSet)` | `hiyui_wdg_apply_style_spec()`、`hiyui_wdg_apply_style_spec_set()` |
| `destroy()` | `hiyui_wdg_destroy()` |
| `Widget(lv_obj_t*)`、`raw()` | `hiyui_native_wrap()`、`hiyui_wdg_raw()` |

### Ref

| C++ | C |
| --- | --- |
| `Ref<T>` 绑定 | `hiyui_ref_create()`、`hiyui_ref_bind()` |
| 取组件、`with()` | `hiyui_ref_get()`、`hiyui_ref_with()` |
| `Ref::destroy()` | `hiyui_ref_destroy_target()` |
| 释放引用本身 | `hiyui_ref_destroy()` |

### 事件

| C++ | C |
| --- | --- |
| `onClick()`、`onChange()` 等 | `hiyui_wdg_on_click()`、`hiyui_wdg_on_change()` 等 |
| `on()` | `hiyui_wdg_on()` |
| 解绑 `EventHandle` | `hiyui_event_off()`、`hiyui_event_handle_destroy()` |
| `onBackRequest()` | `hiyui_wdg_on_back_request()`，回调中把 `handled` 设为非零表示已处理 |
| `registerEventCode()`、`sendEvent()` | `hiyui_event_register()`、`hiyui_wdg_send_event()` |
| `Event::data()`、`keyCode()` | `hiyui_event_data()`、`hiyui_event_key()` |
| `stopBubbling()`、`stopProcessing()` | `hiyui_event_stop_bubbling()`、`hiyui_event_stop_processing()` |

`HIYUI_EVENT_KEY_PREVIEW` 只能订阅，不能用 `hiyui_wdg_send_event()` 发送。

### 状态

| C++ | C |
| --- | --- |
| `State<int32_t>`、`State<bool>`、`State<std::string>` | `hiyui_state_create_int()`、`hiyui_state_create_bool()`、`hiyui_state_create_string()` |
| 带范围的整数状态 | `hiyui_state_create_int_bounded()` |
| `get()`、`set()` | `hiyui_state_get_int()`、`hiyui_state_set_int()` 等 |
| `Label::bindText(state)` | `hiyui_label_bind_state_text()`、`hiyui_label_bind_state_text_convert()` |
| `Slider::bindValue()`、`model()` | `hiyui_slider_bind_state_value()`、`hiyui_slider_bind_model()` |
| `Switch::bindChecked()` | `hiyui_switch_bind_state_checked()`、`hiyui_switch_bind_model()` |
| `Input::model()` | `hiyui_input_bind_model()` |
| 解除绑定 | `hiyui_binding_off()` |

### 响应式与布局规则

| C++ | C |
| --- | --- |
| `viewportMetrics()` | `hiyui_wdg_get_viewport_metrics()` |
| `layoutEnvironment()`、`onEnvironmentChange()` | `hiyui_wdg_layout_environment()`、`hiyui_wdg_on_environment_change()` |
| `layoutRules()`、`clearLayoutRules()` | `hiyui_wdg_layout_rules()`、`hiyui_wdg_clear_layout_rules()` |
| `WindowFrame` 及其区域 | `hiyui_window_frame_create()`、`hiyui_frame_header_create()`、`hiyui_frame_navigation_create()`、`hiyui_frame_content_create()` |
| `ListDetail` | `hiyui_list_detail_create()`、`hiyui_list_detail_list_create()`、`hiyui_list_detail_content_create()` |

`hiyui_wdg_layout_rules(w, host, rules)` 中 `host` 为 `NULL` 时以直接父组件为准，`rules` 为 `NULL` 时清除规则。返回 `1` 表示已接受，配置已复制。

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

### 盒布局

| C++ | C |
| --- | --- |
| `BoxLayout` | `hiyui_box_layout_t`，用 `hiyui_box_layout_init()` 初始化 |
| `boxLayout()`、`clearBoxLayout()` | `hiyui_wdg_box_layout()`、`hiyui_wdg_clear_box_layout()` |
| `BoxLength::minimum`、`maximum` | `has_minimum`、`has_maximum` 为真时才生效 |

### 样式

| C++ | C |
| --- | --- |
| `Style` | `hiyui_style_spec_t`，用 `hiyui_style_spec_default()` 初始化 |
| `Style::fontStyle`、行高、`Backdrop::sampleBehind` | `font_style`、`line_height_px`、`backdrop.sample_behind` |
| `StyleOverride` | `hiyui_style_override_create()`、`_set()`、`_reset()`、`_valid()`、`_destroy()` |

`hiyui_style_override_reset()` 移除覆盖并解除绑定，之后不能再用于其他组件；`_destroy()` 移除覆盖并释放句柄，不销毁组件。

`HIYUI_BORDER_SIDE_NONE` 表示关闭所有边，与未设置（零值）不同。

### 图片

| C++ | C |
| --- | --- |
| `ImageBuffer::create()` | `hiyui_image_buffer_create()` |
| `ImageBuffer::decode()`、`svg()` | `hiyui_image_buffer_decode()`、`hiyui_image_buffer_svg()` |
| `Image::src(ImageBuffer)` | `hiyui_image_set_buffer()`，复制像素后可释放缓冲；传 `NULL` 清除 |
| 释放 | `hiyui_image_buffer_destroy()` |

### RichText 与文档列表

| C++ | C |
| --- | --- |
| `RichText` | `hiyui_rich_text_create()` |
| `content()`、`formats()` | `hiyui_rich_text_set_content()`、`hiyui_rich_text_set_formats()` |
| `fragment()`、`fragmentAt()` | `hiyui_rich_text_get_fragment()`、`hiyui_rich_text_fragment_at()` |
| 片段 `id()`、`href()`、`text()`、`bounds()` | `hiyui_rich_text_fragment_id()` 等 |
| `onFragmentClick()` | `hiyui_rich_text_on_fragment_click()`，回调中的片段只在回调期间有效，保存需 `hiyui_rich_text_fragment_clone()` |
| `ListBlock`、`ListBlockItem` | `hiyui_list_block_create()`、`hiyui_list_block_item_create()` |
| 编号与标记 | `hiyui_list_block_item_ordinal()`、`hiyui_list_block_item_marker()` |

片段句柄用 `hiyui_rich_text_fragment_destroy()` 释放。

### HTML 布局

| C++ | C |
| --- | --- |
| `HtmlLayout::fromString()` | `hiyui_html_layout_from_string()`、`hiyui_html_layout_from_memory()` |
| 带 `HtmlResources` | `hiyui_html_layout_from_memory_with_resources()` |
| 带 `HtmlProfile` | `hiyui_html_layout_from_memory_with_profile()` |
| `HtmlLoadOptions` | `hiyui_html_load_options_t`，用 `hiyui_html_load_options_init()` 初始化 |
| `HtmlResources` | `hiyui_html_resources_create()`、`hiyui_html_resources_destroy()` |
| `HtmlProfile` | `hiyui_html_profile_create()`、`hiyui_html_profile_destroy()` |
| `get()`、`root()`、`fragment()` | `hiyui_html_layout_get_by_id()`、`hiyui_html_layout_root()`、`hiyui_html_layout_fragment()` |
| `operator bool()`、`hasErrors()` | `hiyui_html_layout_valid()`、`hiyui_html_layout_has_errors()` |
| `diagnostics()` | `hiyui_html_layout_diagnostic_count()`、`hiyui_html_layout_get_diagnostic()` |
| 释放 | `hiyui_html_layout_destroy()` |

```c
hiyui_html_layout_t *page = hiyui_html_layout_from_string(host,
    "<button id='open'>打开项目</button>", NULL);

/* 移除页面 */
hiyui_wdg_destroy(hiyui_html_layout_root(page));
hiyui_html_layout_destroy(page);
```

- `options` 传 `NULL` 使用默认上限。
- `hiyui_html_layout_t` 只用于查询，释放它不会删除页面。
- 加载失败时仍返回句柄，可以读取诊断。功能未编译、参数无效时返回 `NULL`。
- 读取诊断前用 `hiyui_html_diagnostic_init()` 初始化。诊断中的字符串在下次调用 `hiyui_html_layout_get_diagnostic()` 或释放句柄前有效。
- `hiyui_html_load_options_t` 和 `hiyui_html_diagnostic_t` 的 `struct_size`、`abi_version` 由初始化函数填写，不要手动修改。当前 `HIYUI_HTML_ABI_VERSION` 为 `1`。
- 资源和 profile 句柄在加载返回后即可释放，页面会保留需要的数据，直到根组件销毁后调用 `destroy`。

### 国际化

| C++ | C |
| --- | --- |
| `tr()`、`trn()` | `hiyui_tr()`、`hiyui_trn()` |
| `translate()` | `hiyui_translate()` |
| `setLocale()`、`setSourceLocale()`、`setFallbackLocales()` | `hiyui_set_locale()`、`hiyui_set_source_locale()`、`hiyui_set_fallback_locales()` |
| `currentLocale()`、`sourceLocale()`、`availableLocales()` | `hiyui_current_locale()`、`hiyui_source_locale()`、`hiyui_available_locales()` |
| `registerLanguagePack()`、`removeLanguagePack()` | `hiyui_language_pack_register()`、`hiyui_language_pack_remove()` |
| `loadLanguagePackFile()`、`loadLanguageDirectory()` | `hiyui_language_pack_load_file()`、`hiyui_language_directory_load()` |
| `exportMessages()` | `hiyui_i18n_export_messages()` |
| `Button::text(LocalizedText)` 等 | `hiyui_button_bind_text()`、`hiyui_label_bind_text()` 等 |

返回字符串的函数使用调用方提供的缓冲区。传 `NULL, 0` 查询所需字节数（含结尾 `\0`），返回 `0` 表示失败。缓冲区不够时写入空串，不截断。

```c
hiyui_text_arg_t args[] = {
  {.name = "name", .kind = HIYUI_TEXT_ARG_STRING, .text = "小明"},
};
hiyui_localized_text_t text = hiyui_tr("app.hello", "你好，{name}");
text.arguments = args;
text.argument_count = 1;
hiyui_label_bind_text(label, text);
```

语言包嵌入方式与 C++ 相同，见 [国际化](/core/i18n)。

### 无障碍

| C++ | C |
| --- | --- |
| `accessibility()` | `hiyui_wdg_accessibility()` |
| `accessibilityRole()`、`accessibilityChanged()` | `hiyui_wdg_accessibility_role()`、`hiyui_wdg_accessibility_changed()` |
| `accessibilityName()`、`accessibilityDescription()` | `hiyui_wdg_set_accessibility_name()`、`hiyui_wdg_set_accessibility_description()` |
| 绑定本地化文案 | `hiyui_wdg_bind_accessibility_name()`、`hiyui_wdg_bind_accessibility_description()` |
| `tooltip()` | `hiyui_wdg_tooltip()`、`hiyui_wdg_tooltip_ex()` |

### 桌面鼠标

`hiyui_mouse_move_register()` 追加移动监听，`hiyui_mouse_wheel_register()` 替换滚轮监听，对应的 `_unregister()` 解绑。坐标为物理像素。非桌面平台返回 `0`。

## C 画廊

```bash
cmake -S . -B build -DHIYUI_BUILD_C_BINDING=ON
cmake --build build --target demo_c_gallery
```

源码在 `binding/c/demo/`，每个组件一页，放在 `pages/` 下。

## 组合图

`hiyui_combo_chart_props_t`、`hiyui_combo_series_t` 和 `hiyui_combo_axis_t` 分别使用 `hiyui_combo_chart_props_init()`、`hiyui_combo_series_init()` 和 `hiyui_combo_axis_init()` 初始化。配置中的数值原样应用，颜色 `0` 为黑色，透明度 `0` 为透明。

创建柱形系列：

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

`HIYUI_COMBO_SERIES_LINE`、`HIYUI_COMBO_SERIES_CURVE` 和 `HIYUI_COMBO_SERIES_BAR` 可叠加。右轴系列要求 `dual_y_axis = HIYUI_BOOL_TRUE`。`hiyui_combo_chart_set_data(chart, index, NULL, 0)` 清空数据，缺失值使用 `HIYUI_CHART_POINT_NONE`。

`hiyui_combo_chart_on_select()` 的回调接收零起始分类索引、三态锁定值和用户数据。`locked == HIYUI_BOOL_TRUE` 表示锁定。传入初值为 `NULL` 的事件句柄地址以独立解绑；使用结束后调用 `hiyui_event_handle_destroy()`。重复注册追加订阅。

标题、系列名、分类标签、轴标题和单位均支持对应的 `bind_*` 翻译绑定。完整配置与行为见 [组合图](/widgets/advanced#combochart-组合图)。

## 相关页面

- [C 语言使用 XML](/languages/c-xml)
- [C API 参考](/bindings/c/)
- [原生 LVGL 互操作](/languages/native-lvgl)
- [SDK 打包与接入](/guide/sdk)
