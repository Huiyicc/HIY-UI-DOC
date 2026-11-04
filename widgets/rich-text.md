---
title: 富文本展示
---

## RichText

`RichText` 展示分段文字和整体换行的行内组件，支持共享断行、文字装饰及片段点击。所有操作在 UI 线程调用；不依赖 HTML 或 XML 构建开关。

### 头文件

组件声明位于 `<hiyui/widget/rich_text.h>`，也可使用总头文件。

```cpp
#include <hiyui/hiyui.h>
using namespace hiyui;
```

### 最小示例

`parent` 为已挂载的父组件。两个 run 在同一段落中排版，`word` 标识第二段文字。

```cpp
RichText text;
text.init(parent).fillWidth().content({
    .runs = {{.text = "Hello "}, {.text = "world", .style = {.format = {.bold = true}}}},
    .spans = {{.id = "word", .firstRun = 1, .runCount = 1}}
});
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | 逻辑像素；自动宽度按内容确定 |
| `fontSize` | `int` | `0` | 逻辑像素；0 使用主题字号 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 默认使用主题文字颜色 |
| `align` | `RichTextAlign` | `Left` | 每行文字的水平对齐 |

哨兵值定义见 [常量与哨兵值](/core/constants)。

`RichTextAlign` 的值如下。

| 值 | 说明 |
| --- | --- |
| `Left` | 左对齐 |
| `Center` | 居中 |
| `Right` | 右对齐 |

### 运行时方法表

链式方法对左值返回 `RichText &`，对临时对象返回 `RichText &&`。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `init(parent)` | 自身引用 | 挂载到父组件 |
| `content(value)` | 自身引用 | 复制并替换内容；可在挂载前调用；旧片段失效 |
| `formats(styles)` | `bool` | 按 run 顺序替换全部样式，保留片段身份；未挂载、失效或数量不匹配时不修改并返回 false |
| `text()` | `std::string` | 返回当前纯文本；未挂载或失效时为空 |
| `fragment(id)` | `RichTextFragment` | 按非空 ID 查询；不存在或组件失效时为空 |
| `fragmentAt(point)` | `RichTextFragment` | 命中相对组件左上角的物理像素点；未命中时为空 |
| `onFragmentClick(handler, handle = nullptr)` | 自身引用 | 追加接受 `const RichTextFragment &` 的点击回调，可使用事件句柄解绑 |

`content()` 拒绝重复的非空 ID、重复组件、越界范围、无效样式、含 NUL 文本、互斥内容冲突及非直接子组件，抛出 `std::invalid_argument`。文本与行内对象总字节数超出 `int` 范围时抛出 `std::length_error`。`formats()` 的无效样式抛出 `std::invalid_argument`。

### 内容与样式

`RichTextContent` 保存有序内容及可查询范围。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `runs` | `std::vector<RichTextRun>` | 空 | 按顺序排列的文字、组件或换行 |
| `spans` | `std::vector<RichTextSpan>` | 空 | 覆盖 run 的命名范围或链接范围 |

每个 `RichTextRun` 的 `text`、`widget`、`lineBreak` 互斥。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `std::string` | 空 | UTF-8 文字，允许空字符串 |
| `style` | `RichTextStyle` | 默认样式 | 本 run 的文字及空白规则 |
| `widget` | `Ref<Widget>` | 空 | 整体换行的行内组件，必须是本 RichText 的直接子组件；无效引用按空内容处理 |
| `lineBreak` | `bool` | `false` | 强制换行，不受空白规则影响 |

`RichTextStyle` 的字段及字符格式如下。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `format.foreground` | `uint32_t` | `HIYUI_DEFAULT` | 前景色；默认使用组件文字颜色 |
| `format.background` | `uint32_t` | `HIYUI_DEFAULT` | 高亮色；默认无高亮 |
| `format.fontSize` | `int` | `0` | 逻辑像素；0 使用组件字号 |
| `format.bold` | `bool` | `false` | 粗体 |
| `format.italic` | `bool` | `false` | 斜体 |
| `format.underline` | `bool` | `false` | 下划线 |
| `format.strikethrough` | `bool` | `false` | 删除线 |
| `whiteSpace` | `RichWhiteSpace` | `Normal` | 空白处理与自动换行 |
| `lineHeight` | `float` | `0` | 最小行高，0–1000000 逻辑像素；0 使用字体高度 |
| `foregroundOpacity` | `uint8_t` | `255` | 文字不透明度 |
| `backgroundOpacity` | `uint8_t` | `255` | 高亮不透明度 |
| `hidden` | `bool` | `false` | 隐藏本 run，并更新对应行内组件的可见性 |
| `margin` | `BoxEdges` | 四边零像素 | 行内组件外边距，百分比相对于可用行宽 |
| `baselineOffset` | `float` | `0` | 行内组件基线偏移，逻辑像素，正值上移 |

`RichWhiteSpace` 跨连续 run 处理空白；NBSP 不作为普通空格折叠。

| 值 | 说明 |
| --- | --- |
| `Normal` | 折叠连续空白并自动换行 |
| `NoWrap` | 折叠连续空白，不自动换行 |
| `Pre` | 保留空白和换行，不自动换行 |
| `PreWrap` | 保留空白和换行，允许自动换行 |
| `PreLine` | 折叠空格并保留换行，允许自动换行 |

保留空白模式的制表位间隔为八个空格。不同格式的文字可以共享一个单词，不因 run 边界增加断词点。

`RichTextSpan` 按 run 索引定义范围，允许嵌套及空范围。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `id` | `std::string` | 空 | 非空时可通过 `fragment()` 查询 |
| `href` | `std::string` | 空 | 由应用解释的链接目标，不自动导航 |
| `firstRun` | `size_t` | `0` | 起始 run 索引 |
| `runCount` | `size_t` | `0` | 连续覆盖的 run 数量 |

### 片段引用

`RichTextFragment` 不拥有组件或内容。内容替换和组件销毁使其失效；`formats()`、宽度、主题和 DPI 更新保留身份，并重新计算可见范围。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `operator bool()` | `bool` | 片段和所属组件仍有效 |
| `id()` | `std::string` | 片段 ID；失效时为空 |
| `href()` | `std::string` | 本片段或包含它的最小范围的链接目标；等大范围使用后声明者；失效时为空 |
| `text()` | `std::string` | 片段纯文本，不含行内组件的文字；失效时为空 |
| `owner()` | `Ref<RichText>` | 所属组件；失效时为空 |
| `bounds()` | `std::vector<Rect>` | 相对组件左上角的物理像素矩形；跨行返回多个矩形，无可见范围或失效时为空 |

`fragmentAt()` 和片段点击返回覆盖 run 最少的命中范围，等大范围使用后声明者。`href()` 可从包含该范围的链接取得目标。

### 进阶用法

行内按钮使用 Button 自身的点击、焦点和样式，盒底对齐文字基线。

```cpp
RichText line;
line.init(parent).fillWidth();
Button action({.text = "打开"});
action.init(line);
line.content({.runs = {{.text = "点击 "}, {.widget = Ref<Widget>(action)}, {.text = " 查看详情。"}}});
```

内容替换会销毁不再使用且仍属于本组件的旧行内组件。将组件移出 RichText 后，该组件停止参与排版，内容替换不会销毁它。缩放和主题变化更新文字测量及行内组件布局。

点击命名片段时，将其文字显示在另一个 Label 中。

```cpp
Label status;
status.init(parent);
text.onFragmentClick([target = status.ref()](const RichTextFragment &fragment) {
    target.with([&](Label &label) { label.text(fragment.text()); });
});
```

## 相关页面

- [HTML 布局](/core/html-layout)
- [事件](/core/event-system)
- [Container 与 Ref](/core/container-ref)
