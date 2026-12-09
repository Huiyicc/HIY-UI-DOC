---
title: Go 绑定
---

# Go 绑定

用 Go 调用 `hiyui-c.dll`，不需要 cgo。源码在 `binding/go`，模块名 `hiyui-go`。

## 最小示例

```go
package main

import "hiyui-go/ui"

func main() {
  ui.Run(func(app *ui.App) {
    window := app.OpenWindow(ui.WindowProps{Title: "Hiy-UI Go", Width: 420, Height: 260})

    content := ui.NewVBox(window.Screen(), ui.VBoxProps{Padding: 24, Gap: 12})
    status := ui.NewLabel(content, ui.LabelProps{Text: "点击次数: 0"})
    ui.NewButton(content, ui.ButtonProps{Text: "点击我"}).
      OnClick(func() { status.SetText("已点击") })

    window.SetRoot(content)
  })
}
```

```bash
cd binding/go
go build -o out/hello.exe ./demo/hello
```

## 准备

| 需要 | 说明 |
| --- | --- |
| Go 1.26 或更高 | |
| `hiyui-c.dll` | 用 `HIYUI_BUILD_C_BINDING=ON` 构建；HTML 功能另需 `HIYUI_ENABLE_HTML_LAYOUT=ON` |
| Python 3.10 或更高 | 仅重新生成绑定时需要，`gofmt` 须在 `PATH` 中 |

目前只支持 Windows amd64。

## 构建画廊

```bash
# 同步 DLL、语言包和资源
py scripts/sync_go_assets.py --build-dir <构建目录>

cd binding/go
# DLL 与 exe 放在同一目录
go build -o out/gallery.exe ./demo/gallery
# DLL 打包进 exe
go build -tags embeddll -o out/gallery-single.exe ./demo/gallery
```

`sync_go_assets.py` 的默认构建目录为 `test/cmake-build-debug`，输出目录为 `binding/go/out`。语言包来自 `demo_c_gallery` 的构建结果，重新构建 DLL 后也要重新构建 `demo_c_gallery`。

运行画廊时，把工作目录设为 exe 所在目录。

## 加载运行库

`hiyui.Load()` 按以下顺序查找 `hiyui-c.dll`：

1. 环境变量 `HIYUI_DLL` 指定的路径
2. 可执行文件所在目录
3. `embeddll` 构建标签打包的 DLL，释放到 `%TEMP%/hiyui-c-<哈希>.dll`
4. 系统搜索路径

DLL 版本过旧时 `Load()` 返回错误并提示重新构建。

## 两层包

| 包 | 内容 |
| --- | --- |
| `hiyui-go/ui` | 推荐使用，组件以 Go 类型表示 |
| `hiyui-go/hiyui` | 由脚本生成，与 C 函数一一对应 |
| `hiyui-go/hiyui/lv` | 原生 LVGL 函数，见 [原生 LVGL 互操作](/languages/native-lvgl) |

`ui` 包未覆盖的功能，用 `Widget.Handle()` 取底层句柄调用 `hiyui` 包；`ui.Wrap(handle)` 把底层句柄包装成通用容器。

## ui 包约定

| 项目 | 规则 |
| --- | --- |
| 创建组件 | `ui.New<组件>(parent, <组件>Props{...})` |
| Props 零值 | 需要初始化的配置除外，其余等于默认值 |
| 默认为 `true` 的布尔字段 | 使用 `*bool`，`nil` 表示默认 |
| 需要初始化的 Props | `RichTextProps`、`ListBlockProps`、`ListBlockItemProps` 用对应的 `Default*Props()`，布尔字段用 `BoolTrue`、`BoolFalse` |
| 组合图配置 | `DefaultComboChartProps()`、`DefaultComboSeries()`、`DefaultComboAxis()`；布尔字段用 `bool` |
| setter | 链式返回组件 |
| getter | 不加 `Get` 前缀 |
| 时长 | `time.Duration` |
| 事件 | `OnClick` 等随组件释放；`Subscribe(code, fn)` 返回 `*Subscription`，`Cancel()` 解绑 |
| 拥有资源的对象 | 不要按值复制；`Destroy()` 对 `nil` 和重复调用无操作 |

## 状态绑定

```go
volume := ui.NewBoundedIntState(70, 0, 100)

ui.NewSlider(row, ui.SliderProps{}).SetFlex(1).BindModel(volume)
ui.NewLabel(row, ui.LabelProps{}).
  BindStateTextConvert(volume, func(v int32) string { return fmt.Sprintf("%d%%", v) })

sub := volume.Watch(func(current, previous int32) { fmt.Println(current) })
defer sub.Off()
```

| 函数 | 说明 |
| --- | --- |
| `NewIntState`、`NewBoundedIntState`、`NewBoolState`、`NewStringState`、`NewTextState` | 创建状态 |
| `Get`、`Set`、`Watch`、`Release` | 读取、写入（返回 `StateResult`）、订阅、释放 |
| `Slider.BindModel` | 需要 `NewBoundedIntState` 创建的状态 |
| `Input.BindModel` | 需要 `NewTextState` 创建的状态 |

状态类型不符时 `BindModel` 会 panic。重复绑定替换旧的绑定。

## HTML 布局

```go
page := ui.NewHtmlLayoutFromString(host, `<button id="open">打开</button>`, nil)
if button := page.ById("open"); button != nil {
  button.OnClick(openProject)
}

// 移除页面
if root := page.Root(); root != nil {
  root.Destroy()
}
page.Destroy()
```

| 函数 | 说明 |
| --- | --- |
| `NewHtmlLayoutFromString`、`NewHtmlLayoutFromMemory` | 加载；`options` 传 `nil` 使用默认值 |
| `DefaultHtmlLoadOptions()` | 加载选项默认值；`Policy` 为 `HtmlLoadStrict` 或 `HtmlLoadWebImport` |
| `NewHtmlResources(baseURL, image, stylesheet)` | 图片和样式表来源，读取函数可为 `nil` |
| `NewHtmlLayoutFromStringWithResources` 等 | 使用资源加载 |
| `NewHtmlProfile(defaultCSS, tags)` | 自定义标签，`HtmlTagMapping.Factory` 返回 `HtmlComponentResult` |
| `NewHtmlLayoutFromStringWithProfile` 等 | 使用 profile 和资源加载 |
| `Valid`、`HasErrors`、`Diagnostics` | 查询结果和诊断，诊断字符串为副本 |
| `Root`、`ById`、`Fragment` | 查询组件和正文片段 |
| `Destroy` | 释放查询句柄，不删除页面 |

功能未编译或无法创建时返回 `nil`。资源和 profile 在加载返回后即可 `Destroy()`。

```go
options := ui.DefaultHtmlLoadOptions()
options.Policy = ui.HtmlLoadWebImport
resources := ui.NewHtmlResources(assetDirectory, nil, nil)
page := ui.NewHtmlLayoutFromStringWithResources(host, html, &options, resources)
resources.Destroy()
```

HTML 和 CSS 支持范围与 C++ 相同，见 [HTML 布局](/core/html-layout)。

## 其他原生功能

| 功能 | Go |
| --- | --- |
| 盒布局 | `DefaultBoxLayout()`、`ApplyBoxLayout()`、`ClearBoxLayout()`；不能用全零结构代替默认值 |
| 样式 | `StyleSpecDefault()` 初始化后设置 `FontStyle`、`LineHeightPx`、`Backdrop.SampleBehind` |
| 样式覆盖 | `NewStyleOverride()`，`Set`、`Reset`、`Destroy` |
| 图片 | `DecodeImageBuffer()`、`NewSvgImageBuffer()` 返回缓冲，用后 `Destroy()`；`Image.SetBuffer()` 复制像素 |
| 富文本 | `RichText.SetContent()`；`Fragment()` 返回的片段需 `Destroy()`；`OnFragmentClick` 中的片段只在回调内有效，保存需 `Clone()` |
| 文档列表 | `ListBlock.SetOptions()`、`ListBlockItem.Ordinal()`、`Marker()` |
| 按钮文字溢出 | `TextOverflow` 属性或 `SetTextOverflow()` |
| 功能查询 | `ui.Capabilities() & ui.CapHtmlLayout` |

## hiyui 包命名

| C | Go |
| --- | --- |
| `hiyui_wdg_fill_width` | `WdgFillWidth` |
| `hiyui_widget_t*` | `Widget` |
| `hiyui_button_props_t` | `ButtonProps` |
| `HIYUI_ALIGN_START` | `AlignStart` |
| `HIYUI_ICON_SEARCH` | `IconSearch` |
| `HIYUI_AUTO` | `Auto` |

名称冲突时加后缀：枚举成员 `Kind`、宏 `Value`、图标码点 `Codepoint`；与函数同名的类型加 `Kind`。

| 项目 | 规则 |
| --- | --- |
| 字符串 | 经 `CStr` 驻留，返回的指针长期有效；空串转为 `NULL` |
| 带 `user_data` 的回调 | 使用 `XxxCB` 包装，如 `WdgOnClickCB(w, func(){})`；带 `destroy` 的订阅在解绑时清理 |
| 无 `user_data` 的回调 | 每次调用 `purego.NewCallback` 创建，单进程约 1024 个上限，频繁调用时缓存复用 |

### 未生成 CB 包装的函数

`hiyui_anim_start_to`、`hiyui_confirm_dialog_show`、`hiyui_property_grid_register_editor`、`hiyui_xml_context_register_command` 有多个回调参数，直接调用原始函数变量。

带 float 参数的回调（如 `hiyui_tick_fn`）和返回 16 字节结构体的回调（如 `hiyui_xml_factory_fn`）使用 `TickCallback`、`XmlWidgetFactoryCallback` 生成的回调值。

## 重新生成绑定

`hiyui` 包由 `scripts/export.py` 从 C 头文件生成，不要手动修改。

```bash
py scripts/export.py go                                     # 生成
py scripts/export.py go --check                             # 只检查，不写文件
py scripts/export.py go --icon-header path/to/icon_codepoints.h
py scripts/export.py ast --output tmp/hiyui-c-api.json      # 只导出 C 接口描述
```

默认图标头文件为 `test/cmake-build-debug/hiyui/binding/c/icon_gen/hiyui-c/public/icon_codepoints.h`。

`ui` 包是手写的，C 接口变化后需要同步更新。

## 组合图

组合图配置使用 `ui.DefaultComboChartProps()`、`ui.DefaultComboSeries()` 和 `ui.DefaultComboAxis()`，再修改字段；布尔字段为普通 `bool`，`false` 明确关闭对应功能。

创建曲线系列并写入三个分类值：

```go
props := ui.DefaultComboChartProps()
props.PointCount = 3
chart := ui.NewComboChart(parent, props)
series := ui.DefaultComboSeries()
series.Type = ui.ComboSeriesCurve
index := chart.AddSeries(series)
chart.SetData(index, []int32{10, ui.ChartPointNone, 30})
```

`SetData(index, nil)` 清空数据；`SetXLabels(nil)` 恢复序号标签。`SetYAxis`、`SetY2Axis` 可切换自动或手动范围；`SetViewport` 与 `ViewAll` 控制共享视口。`BindSeriesName`、`BindAxisLabel`、`BindAxisUnit` 与已有标题、分类标签绑定一起随语言更新。

`OnSelect(func(ui.ComboChartSelection))` 返回 `*ui.Subscription`，失败返回 `nil`；`DataIndex` 为零起始分类索引或 `ui.ChartCategoryNone`，`Locked` 为锁定状态。调用 `Cancel()` 解绑并释放订阅，之后不再使用该句柄。完整行为见 [组合图](/widgets/advanced#combochart-组合图)。

## 相关页面

- [C 绑定](/languages/c)
- [原生 LVGL 互操作](/languages/native-lvgl)
- [HTML 布局](/core/html-layout)
