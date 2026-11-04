---
title: 基础组件
---

# 基础组件

本页示例中 `parent` 是已挂载的父组件。尺寸单位为逻辑像素，`HIYUI_AUTO`、`HIYUI_DEFAULT` 等常量见 [常量与哨兵值](/core/constants)。

## 文本与图像

| 组件 | 用途 | 常用字段 |
| --- | --- | --- |
| `Label` | 文字 | `text`、`fontSize`、`textColor`、`width`、`ellipsis`、`selectable` |
| `Icon` | Material Symbols 图标 | `codepoint`、`size`、`style`、`animated` |
| `Image` | 图片 | `src`、`width`、`height`、`fit`、`opacity` |
| `Avatar` | 头像，可显示图片或文字 | `src`、`text`、`size`、`circle` |

图标和文字排成一行：

```cpp
HBox row({.gap = 8});
row.init(parent);

Icon({.codepoint = HIYUI_ICON_INFO, .size = 20}).init(row);
Label({.text = "连接已恢复"}).init(row);
```

### Label

- 不设置 `textColor` 时使用主题文字色，切换主题时自动更新。设置后颜色固定。
- `ellipsis` 需要配合固定宽度、百分比宽度或 `flex()` 使用。
- `selectable` 只在 SDL 桌面端有效。

### Icon

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `codepoint(cp)` | `Icon &` | 切换图标 |
| `iconSize(size)` | `Icon &` | 图标尺寸，组件为 `size × size` 的正方形 |
| `iconStyle(style)` | `Icon &` | 填充、粗细等样式 |
| `animated(bool)` | `Icon &` | 切换图标时是否播放变形动画 |
| `color(0xRRGGBB)`、`color(ThemeRole)` | `Icon &` | 固定颜色或主题颜色 |
| `colorFrom(widget)` | `Icon &` | 跟随另一个组件的文字色，包括悬停、按下等状态；对方销毁后保持最后的颜色 |
| `opacity(opa)` | `Icon &` | 透明度 |
| `rendered()` | `bool` | 图标能否显示；未挂载时返回 `false` |

`animated` 默认 `true`：调用 `codepoint()` 或 `iconStyle()` 时，旧图标的形状平滑变成新图标。以下情况直接切换：`animated(false)`、主题关闭动画、平台没有 FreeType。尺寸、颜色、透明度的变化不播放变形动画。

播放和暂停图标之间切换：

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

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `src` | `const void *` | `nullptr` | 文件路径或图片描述符 |
| `width`、`height` | `int` | `HIYUI_AUTO` | 自动时使用图片原始尺寸 |
| `fit` | `ImageFit` | `Default` | 缩放方式 |
| `opacity` | `uint8_t` | `255` | 透明度，`0`–`255` |
| `recolor` | `uint32_t` | `HIYUI_NONE` | 着色颜色，`HIYUI_NONE` 不着色 |
| `recolorOpa` | `uint8_t` | `255` | 着色强度，`0`–`255` |
| `gif` | `bool` | `false` | 按 GIF 动画播放 |

| `ImageFit` 值 | 说明 |
| --- | --- |
| `Default` | 原始尺寸，左上对齐 |
| `Center` | 原始尺寸，居中 |
| `Stretch` | 拉伸填满，不保持比例 |
| `Contain` | 保持比例，完整显示 |
| `Cover` | 保持比例，填满，超出部分裁剪 |
| `Tile` | 平铺 |

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `src(path)` | `Image &` | 显示文件，路径会复制 |
| `src(const void *)` | `Image &` | 显示图片描述符；描述符和像素要在替换或组件销毁前保持有效 |
| `src(ImageBuffer)` | `Image &` | 显示内存中的图片，像素会复制，调用后可释放 `ImageBuffer`；GIF 模式下无效 |
| `fit(ImageFit)` | `Image &` | 修改缩放方式 |
| `recolor(color, opa = 255)` | `Image &` | 修改着色 |
| `gifPause()`、`gifResume()`、`gifRestart()` | `Image &` | 控制 GIF 播放 |

### 从内存显示图片

`ImageBuffer` 把编码后的图片字节或 SVG 文本转成像素，再交给 `Image::src()`：

```cpp
#include <hiyui/misc/image_buffer.h>

ImageBuffer cover = ImageBuffer::decode(bytes.data(), bytes.size());
ImageBuffer logo = ImageBuffer::svg(svgText, 64, 64);

Image image;
image.init(parent);
if (cover.valid()) image.src(cover);
```

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `decode(data, byteCount, maxPixels = 4 * 1024 * 1024)` | `ImageBuffer` | 解码 PNG、JPEG 等，支持的格式取决于构建时启用的解码器 |
| `svg(source, width = 0, height = 0, maxPixels = 4 * 1024 * 1024)` | `ImageBuffer` | 把 SVG 转成像素；宽高为 `0` 时使用 SVG 自身尺寸 |
| `valid()` | `bool` | 是否有图片 |
| `width()`、`height()` | `uint32_t` | 像素宽高；无图片时为 `0` |

- 在 UI 线程调用。输入数据在调用后即可释放。
- 解码失败或 SVG 无效时返回空的 `ImageBuffer`，`valid()` 为 `false`。
- 宽 × 高超过 `maxPixels` 时抛出 `std::length_error`。

## 按钮与选择

| 组件 | 常用方法 | 事件 |
| --- | --- | --- |
| `Button` | `text()`、`icon()` | `onClick()` |
| `Checkbox` | `checked()`、`isChecked()` | `onChange()` |
| `Radio` | `checked()`、`isChecked()` | `onChange()` |
| `Switch` | `checked()`、`isChecked()` | `onChange()` |
| `Slider` | `value()`、`range()` | `onChange()` |

开关变化时保存设置：

```cpp
Switch notifications({.checked = true});
notifications.init(parent);
notifications.onChange([&] {
  setNotifications(notifications.isChecked());
});
```

### Button

| `ButtonVariant` 值 | 外观 |
| --- | --- |
| `Primary` | 主色实心（默认） |
| `Secondary` | 辅助色实心 |
| `Outline` | 透明背景，主色边框 |
| `Ghost` | 透明背景，悬停时浅色 |
| `Link` | 纯文字，默认带下划线 |

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `icon(uint32_t)` | `Button &` | 设置字体图标，同时清除图片图标；`0` 移除图标 |
| `icon(const void *)` | `Button &` | 设置图片图标，同时清除字体图标；`nullptr` 移除图标 |
| `stateImage(state, src)` | `Button &` | 设置某个状态的底图 |
| `textOverflow(TextOverflow)` | `Button &` | 文字过长时 `Wrap` 换行、`Ellipsis` 省略、`Dots` 省略号、`Clip` 裁剪 |

`Radio` 通过 `group` 字段分组，同组只能选中一个。`Checkbox`、`Switch`、`Slider` 可以用 `model()` 绑定状态，见 [状态与数据绑定](/core/state-binding)。

## 输入框

`Input` 编辑单行或多行纯文本。桌面 SDL 端支持多光标和矩形选择。

```cpp
Input input({.placeholder = "搜索", .width = 280});
input.init(parent);
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | 初始文字 |
| `placeholder` | `const char *` | `nullptr` | 内容为空时的提示文字 |
| `password` | `bool` | `false` | 密码模式，此时不能撤销 |
| `maxLength` | `int` | `0` | 最大字符数，`0` 不限制 |
| `width` | `int` | `200` | 宽度 |
| `height` | `int` | `HIYUI_AUTO` | 自动时按字体计算 |
| `multiline` | `bool` | `false` | 多行 |
| `horizontalScroll` | `bool` | `false` | 多行时横向滚动，不自动换行 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 文字色 |
| `placeholderColor` | `uint32_t` | `HIYUI_DEFAULT` | 提示文字颜色 |
| `fontSize` | `int` | `0` | `0` 使用主题字号 |
| `radius` | `uint32_t` | `HIYUI_DEFAULT` | 圆角 |
| `borderless` | `bool` | `false` | 无边框、透明背景 |
| `maxUndoSteps` | `int` | `50` | 撤销步数，`0` 关闭撤销 |
| `multiCursor` | `bool` | `false` | 多光标，仅桌面 SDL 端 |
| `readOnly` | `bool` | `false` | 只读，仍可选择和复制；代码仍可修改内容 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `text(str)` / `text()` | `Input &` / `std::string` | 设置或读取内容 |
| `placeholder(text)` | `Input &` | 设置提示文字；传 `LocalizedText` 时随语言切换 |
| `passwordMode(bool)` | `Input &` | 切换密码模式 |
| `multiline(bool)` | `Input &` | 切换单行、多行 |
| `horizontalScroll(bool)` | `Input &` | 多行时是否横向滚动 |
| `readOnly(bool)` / `isReadOnly()` | `Input &` / `bool` | 设置或查询只读 |
| `clear()` | `Input &` | 清空 |
| `undo()`、`redo()` | `bool` | 撤销、重做；只读时返回 `false` |
| `canUndo()`、`canRedo()` | `bool` | 是否可以撤销、重做 |
| `selectAll()`、`clearSelection()` | `Input &` | 全选、取消选择 |
| `selectedText()` | `std::string` | 选中的文字 |
| `insertText(str)` | `Input &` | 在光标处插入，替换选中内容 |
| `cursorPos()` / `cursorPos(pos)` | `int32_t` / `Input &` | 读取或设置光标位置 |
| `selection()`、`selections()` | `InputSelection`、`std::vector<InputSelection>` | 主选区、全部选区 |
| `addSelection(sel)` | `Input &` | 添加选区；未开启多光标时替换主选区 |
| `clearAdditionalSelections()` | `Input &` | 只保留主选区 |
| `multiCursor(bool)` | `Input &` | 开关多光标 |
| `multiCursorModifier(mod)` | `Input &` | 添加光标的按键 |
| `model(state)`、`clearTextBinding()` | `Input &` | 绑定、解除文字状态，见 [状态与数据绑定](/core/state-binding) |
| `onChange(f)` | `Input &` | 内容变化 |

光标和选区位置都按 UTF-8 字节计算。

多光标操作：

| 操作 | 默认按键 | `multiCursorModifier(InputMultiCursorModifier::Primary)` 后 |
| --- | --- | --- |
| 添加光标 | `Alt`/`Option` + 点击 | `Ctrl`/`Cmd` + 点击 |
| 矩形选择 | `Shift+Alt`/`Shift+Option` + 拖动 | 不变 |

非桌面端忽略多光标设置，`selections()` 只返回主选区。

### FloatLabelInput

带浮动标签的输入框。为空且未聚焦时标签在框内，聚焦或有内容时标签缩小并移到左上角。

```cpp
#include <hiyui/widget/float_label_input.h>

FloatLabelInput account({.label = "账号", .input = {.width = 280}});
account.init(parent);
```

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `label` | `const char *` | `nullptr` | 标签文字；为空时使用 `input.placeholder` |
| `input` | `InputProps` | `{}` | 内部输入框的属性；`input.borderless = true` 时无边框 |
| `animated` | `bool` | `true` | 标签移动动画；主题关闭动画时直接切换 |

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `input()` | `Input &` | 内部输入框，用于调用选区、撤销等方法 |
| `text(str)` / `text()` | `FloatLabelInput &` / `std::string` | 设置或读取内容 |
| `label(text)` | `FloatLabelInput &` | 修改标签；`nullptr` 隐藏；传 `LocalizedText` 时随语言切换 |
| `clear()` | `FloatLabelInput &` | 清空 |
| `focus()`、`addToGroup()` | `FloatLabelInput &` | 聚焦、加入键盘焦点组 |
| `enabled(bool)` | `FloatLabelInput &` | 启用或禁用 |
| `onChange(f)` | `FloatLabelInput &` | 内容变化 |
| `onClick(f)` | `FloatLabelInput &` | 点击输入框 |
| `on(EventCode, f)` | `FloatLabelInput &` | 其他事件；`ValueChanged` 的事件目标是本组件，其他事件的目标是内部输入框 |

## 状态显示

`Progress`、`Spin`、`Spectrum`、`Toast` 用于进度、加载中、颜色范围和短时提示，完整参数见 [API 参考](/api-reference/)。

## 多语言文字

以下方法接收 `tr()`、`trn()` 的返回值，切换语言时自动更新。传普通字符串时解除绑定。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `Label::text(LocalizedText)` | `Label &` | 标签文字 |
| `Button::text(LocalizedText)` | `Button &` | 按钮文字 |
| `Checkbox::text(LocalizedText)` | `Checkbox &` | 复选框文字，保留选中状态 |
| `Radio::text(LocalizedText)` | `Radio &` | 单选框文字，保留选中状态 |
| `Progress::text(LocalizedText)` | `Progress &` | 进度文字，保留进度值 |

```cpp
Button save;
save.init(parent);
save.text(tr("app.save", "保存"));
```

参数、复数和语言包见 [国际化](/core/i18n)。
