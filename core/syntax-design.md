---
title: 组件语法
---

# 组件语法

Hiy-UI 用三种写法搭建界面：`{}` 设置初始属性，`()` 放入子组件，`.method()` 绑定事件和运行时修改。

```cpp
VBox({.padding = 12, .gap = 8})(
  Label({.text = "账户"}),
  Button({.text = "保存"}).onClick(save)
);
```

| 写法 | 用途 | 例子 |
| --- | --- | --- |
| `{}` | 初始属性 | `Button({.text = "保存"})` |
| `()` | 子组件 | `VBox({})(title, content)` |
| `.method()` | 事件、样式、运行时状态 | `.onClick(save)`、`.bg(0xB3261E)` |

## Props

每个组件有一个 Props 结构体，所有字段都有默认值，只写需要改的字段。字段必须按声明顺序书写。

```cpp
Button button({
  .text = "保存",
  .width = 120,
});
```

| 默认值 | 含义 |
| --- | --- |
| `HIYUI_DEFAULT` | 颜色跟随当前主题 |
| `HIYUI_AUTO` | 尺寸按内容计算 |

完整定义见 [常量与哨兵值](/core/constants)。

## 子组件

容器类组件（`VBox`、`HBox`、`Card` 等）可以用 `()` 放入子组件，子组件随容器一起挂载。

```cpp
Card({.title = "网络"})(
  Label({.text = "已连接"}),
  Switch({.checked = true})
);
```

具名变量需要用 `std::move` 传入。挂载、移动和引用规则见 [Container 与 Ref](/core/container-ref)。

## 链式方法

链式方法返回组件本身，可以连续调用。

```cpp
Button({.text = "删除"})
  .bg(0xB3261E)
  .enabled(canDelete)
  .onClick(removeItem);
```

样式、尺寸、事件、引用等方法可以在挂载前调用，挂载时按调用顺序生效。

## 覆盖顺序

同一属性设置多次时，后设置的生效。从低到高：

1. `themeStyle(WidgetType)`：组件主题
2. `themeStyle(provider)`：默认样式函数
3. Props 字段
4. 链式方法和 `style()`

另外两条规则：

- 设置默认状态背景（`bg()` 或 `style()` 的背景）后，`surface()` 材质不再生效。
- 手动设置尺寸或内边距后，`layoutRules()` 不再控制该属性，其他属性照常响应。`clearLayoutRules()` 不会恢复这些属性。

## 恢复默认值

| 方法 | 传入 | 效果 |
| --- | --- | --- |
| `bg()`、`textColor()`、`borderColor()` 等颜色方法 | `HIYUI_DEFAULT` | 恢复主题颜色 |
| `fontSize()`、`radius()`、`padding()`、`margin()`、`opacity()`、`borderWidth()`、单边内外边距 | `HIYUI_DEFAULT_INT` | 恢复组件默认值 |

## 相关页面

- [Widget](/core/widget)
- [Container 与 Ref](/core/container-ref)
- [事件](/core/event-system)
