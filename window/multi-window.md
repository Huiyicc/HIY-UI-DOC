---
title: 多窗口
---

# 多窗口

一个应用可以创建多个窗口，并在窗口之间导航。

```cpp
auto &main = createWindow("Main", {960, 640});
auto &details = createWindow("Details", {720, 520});

main.root(MainView{});
details.root(DetailsView{});
```

## 导航

```cpp
navigate(details, Transition::SlideLeft);
goBack(Transition::SlideRight);
```

| 方法 | 说明 |
| --- | --- |
| `navigate(window, transition)` | 显示 `window`，记入导航历史 |
| `goBack(transition)` | 关闭当前页，回到上一页；上一页的内容保留 |

- 导航到当前页不增加历史。
- 导航到历史中已有的页面时，删去它之后的历史记录，被删去的页面不会销毁。
- 动画进行中再次调用会被忽略。

| 平台 | 表现 |
| --- | --- |
| 桌面 | 每个窗口是一个独立的系统窗口 |
| Android、FBDEV | 所有窗口共用一个屏幕，`navigate()` 切换显示的页面，只有当前页接收输入 |

## 返回请求

返回按钮调用所属窗口的 `requestBack()`：

```cpp
Button({.text = "返回"})
  .init(parent)
  .onClick([target = &window] { target->requestBack(); });
```

每次请求只执行下面第一个能处理的步骤：

| 顺序 | 处理 |
| --- | --- |
| 1 | 关闭最上层的浮层（对话框、菜单等）；不允许关闭的浮层会拦住返回 |
| 2 | 结束当前输入：取消输入法预编辑、收起软键盘或退出编辑状态 |
| 3 | 从焦点所在组件开始逐层向外，调用 `onBackRequest()` 和组件自带的返回行为，例如 `ListDetail` 从详情回到列表、`WindowFrame` 关闭抽屉 |
| 4 | 回到导航历史的上一页 |

没有焦点时，第 3 步从最近操作过的区域开始。

| 返回值 | 情况 |
| --- | --- |
| `true` | 已处理，包括关闭请求被取消 |
| `false` | 没有可返回的内容、窗口不可用，或正在处理同一窗口的返回请求 |

- 在根页面且没有可处理的内容时，不会退出应用。
- 返回不会保存或丢弃草稿。需要确认时用 [`onBackRequest()`](/core/event-system#返回请求) 弹出提示。
- `goBack()` 直接回到上一页，不经过上面的步骤。

以下按键自动触发 `requestBack()`：

| 平台 | 按键 |
| --- | --- |
| SDL 桌面 | 未被处理的 Esc |
| Android | 系统返回键 |
| FBDEV | Esc、Back |

按住不放时只触发一次，已被输入框或快捷键处理的按键不会触发。

## 关闭

- 窗口关闭后，对应的 `Window&` 失效。回调中捕获了窗口引用时，要确保回调不会在窗口关闭后执行。
- 最后一个窗口关闭后，`Application::run()` 返回。
- `Application::quit()` 关闭整个应用；任一窗口取消关闭时，本次退出取消。

## DPI

窗口移到 DPI 不同的显示器时，库会重新计算缩放，布局按逻辑尺寸自动更新。需要自定义缩放比例时，重写 `Application::resolveContentScale()`。

## 相关页面

- [Application](/core/application)
- [创建与配置](/window/window-api)
- [事件 · 返回请求](/core/event-system#返回请求)
