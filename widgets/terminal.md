---
title: Terminal 终端
---

## Terminal

显示终端输出，支持颜色、宽字符、历史滚动、选择和复制。组件只负责显示和输入，不启动 shell，也不管理进程或网络连接。

### 头文件

```cpp
#include <hiyui/widget/terminal.h>        // 组件
#include <hiyui/misc/terminal_model.h>    // 无界面的终端模型
```

### 最小示例

```cpp
Terminal terminal({.height = 320});
terminal.init(parent);
terminal.write("\x1b[32mReady\x1b[0m\r\n");
terminal.onData([](std::string_view bytes) { sendToShell(bytes); });
```

`sendToShell()` 由应用提供。输出可以分多次写入。

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `width` | `int` | `HIYUI_AUTO` | 逻辑像素；`HIYUI_AUTO` 填满父容器 |
| `height` | `int` | `300` | 逻辑像素 |
| `fontSize` | `int` | `14` | 逻辑字号，正整数 |
| `scrollbackLines` | `int` | `2000` | 历史行数上限；`0` 不保存历史 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色，默认跟随主题 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 文字色，默认跟随主题 |
| `animated` | `bool` | `true` | 光标闪烁；主题关闭动画时不闪烁 |
| `readOnly` | `bool` | `false` | 禁止输入，仍可选择、复制和滚动 |

哨兵值见 [常量与哨兵值](/core/constants)。

### 运行时方法表

| 方法 | 返回 | 说明 |
|---|---|---|
| `write(bytes)` | `Terminal &` | 写入输出，可含 UTF-8、控制序列和零字节；清除选区 |
| `paste(text)` | `Terminal &` | 以粘贴方式发送输入；只读时无效 |
| `clearScrollback()` | `Terminal &` | 清除历史，保留当前屏幕 |
| `scrollLines(lines)` | `Terminal &` | 正数向上滚动；清除选区 |
| `fontSize(size)` | `Terminal &` | 修改字号；`HIYUI_DEFAULT_INT` 恢复 `14` |
| `terminalSize()` | `TerminalSize` | 当前行列数；未挂载时为 `0` |
| `terminalSize(size)` | `Terminal &` | 固定行列数；任一项不大于 `0` 时按可用空间自动计算 |
| `readOnly(value)` | `Terminal &` | 切换只读 |
| `readOnly()` | `bool` | 是否只读；未挂载时为 `false` |
| `text()` | `std::string` | 当前屏幕文字，不含历史和行尾空白 |
| `title()` | `std::string` | 程序通过控制序列设置的标题 |
| `selectionText()` | `std::string` | 选中的文字；未选中时为空 |
| `copySelection()` | `Terminal &` | 复制选中内容到剪贴板 |
| `onData(callback, handle)` | `Terminal &` | 需要发给 shell 的字节，回调参数 `std::string_view` |
| `onInput(callback, handle)` | `Terminal &` | 用户原始输入，回调参数 `const TerminalInput &` |
| `onResize(callback, handle)` | `Terminal &` | 行列数变化，回调参数 `TerminalSize` |
| `onTitleChange(callback, handle)` | `Terminal &` | 标题变化，回调参数 `std::string_view` |

挂载前调用的设置、写入和事件绑定在挂载时生效。组件销毁后，写入和设置无效，查询返回空值。

回调中的 `std::string_view` 只在回调期间有效。传入 `EventHandle *` 可以在之后调用 `off()` 解绑。

`onData` 和 `onInput` 同时触发。`onData` 中已包含终端自动回复的协议数据；使用 `TerminalModel` 时只接 `onInput`，避免重复发送。

### TerminalModel

不带界面的终端模型，用于在后台处理输出，再把画面交给 `Terminal` 显示。同一实例不能被多个线程同时调用。

| 方法 | 返回 | 说明 |
|---|---|---|
| `TerminalModel(size = {80, 24}, scrollbackLines = 2000)` | — | 不大于 `0` 的尺寸按 `1` 处理，负历史行数按 `0` 处理 |
| `write(bytes)` | `void` | 写入 shell 输出 |
| `input(input)` | `void` | 把用户输入按当前终端模式编码 |
| `resize(size)` | `void` | 修改行列数；不大于 `0` 时无效 |
| `size()` | `TerminalSize` | 当前行列数 |
| `takeOutput()` | `std::string` | 取出需要发给 shell 的数据；没有时为空 |
| `text()` | `std::string` | 当前屏幕文字 |
| `screen()` | `std::string` | 当前屏幕的绘制数据，写入 `Terminal` 即可显示 |

连接模型和组件：

```cpp
TerminalModel model({80, 24});
Terminal view;
view.terminalSize(model.size()).init(parent);
view.onInput([&model](const TerminalInput &input) { model.input(input); });

model.write("\x1b[31mremote output\x1b[0m");
view.write(model.screen());
std::string outgoing = model.takeOutput();   // 发给 shell
```

`model` 的生命周期须长于 `view` 的回调。在后台线程更新画面时，通过应用的 UI 线程调度更新 `view`。`screen()` 不包含历史。

固定行列数而空间不足时，字号自动缩小。

### TerminalInput

| 字段 | 说明 |
|---|---|
| `type` | 输入类型，见下表 |
| `key` | `Key` 类型时的按键 |
| `character` | `Character` 类型时的 Unicode 码点 |
| `modifiers` | 修饰键位掩码：Shift `1`、Alt `2`、Ctrl `4` |
| `text` | `Text`、`Paste` 类型的文字，只在回调期间有效 |
| `row`、`column` | 鼠标所在行列，从 `0` 开始 |
| `button` | `0` 移动，`1`–`3` 按键，`4`/`5` 滚轮上/下 |
| `pressed` | 鼠标按下，或获得焦点 |

| `TerminalInputType` 值 | 说明 |
|---|---|
| `Text` | 文字输入 |
| `Key` | 方向、编辑或 F1–F12 功能键 |
| `Character` | 单个字符 |
| `Paste` | 粘贴 |
| `Focus` | 焦点变化 |
| `Mouse` | 鼠标操作 |

## 相关页面

- [事件](/core/event-system)
- [主题](/styling/theme)
