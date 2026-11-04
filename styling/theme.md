---
title: Theme
---

# Theme

一组全局的颜色、圆角、字号等设置。切换主题后，所有跟随主题的组件一起更新。

```cpp
setTheme(DarkTheme);
```

## 内置主题

| 主题 | 说明 |
| --- | --- |
| `LightTheme` | 亮色，默认 |
| `DarkTheme` | 暗色 |
| `NeteaseTheme` | 网易云音乐风格 |
| `DreamTheme` | 紫偏蓝的冷色调 |
| `BlurTheme`、`BlurLiteTheme` | 浅色毛玻璃，深色文字 |
| `BlurDarkTheme` | 深色毛玻璃，浅色文字 |

## 从一个颜色生成主题

按 Material Design 3 规则，从一个颜色生成整套配色：

```cpp
setTheme(Theme::fromSeed(0x6750A4));      // 亮色
setTheme(Theme::fromSeedDark(0x6750A4));  // 暗色
```

## 自定义主题

```cpp
Theme theme = LightTheme;
theme.set(Token::Primary, 0x3367D6)
     .set(Token::RadiusMD, 8);
setTheme(theme);
```

`Token` 包括颜色、间距、圆角、字号、动画时长、毛玻璃参数和标题栏颜色。`theme.get(Token::Primary)` 读取值。

传给 `setTheme()` 的主题对象在使用期间必须有效。内置主题始终有效。`currentTheme()` 返回当前主题。

## 让组件跟随主题

颜色写 `ThemeRole`，切换主题时自动更新：

```cpp
title.textColor(ThemeRole::TextPrimary);
panel.bg(ThemeRole::Surface);
```

写固定颜色值时，切换主题后不变。

## 字号

`FontScale` 定义 6 档字号，通过 `theme.setFont()` 设置。

| 预设 | `xs` | `sm` | `md` | `lg` | `xl` | `xxl` |
| --- | --- | --- | --- | --- | --- | --- |
| `DesktopFont`（默认） | 12 | 14 | 16 | 18 | 24 | 32 |
| `MobileFont` | 14 | 16 | 18 | 20 | 28 | 36 |
| `EmbeddedFont` | 10 | 12 | 14 | 16 | 20 | 24 |

## 组件默认样式

主题为每类组件提供默认 `StyleSet`，例如 `theme.button()`、`theme.card()`。组件上直接设置的样式覆盖主题默认值。

## 切换动画

带过渡动画地切换主题，见 [视觉效果 · 主题切换过渡](/styling/effects#主题切换过渡)。

## 相关页面

- [样式概览](/styling/overview)
- [StyleSet](/styling/style-set)
- [常量与哨兵值](/core/constants)
