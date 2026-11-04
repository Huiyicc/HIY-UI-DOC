---
title: Theme
---

# Theme

A global set of colors, rounded corners, font sizes, and other settings. After switching theme, all widgets that follow theme automatically update.

```cpp
setTheme(DarkTheme);
```

## Built-in themes

| Theme | Description |
| --- | --- |
| `LightTheme` | Light, default |
| `DarkTheme` | Dark |
| `NeteaseTheme` | Netease Music style |
| `DreamTheme` | Purple-blue cool tone |
| `BlurTheme`, `BlurLiteTheme` | Light frosted glass, dark text |
| `BlurDarkTheme` | Dark frosted glass, light text |

## Generate theme from color

Generate complete color scheme from one color following Material Design 3 rules:

```cpp
setTheme(Theme::fromSeed(0x6750A4));      // Light
setTheme(Theme::fromSeedDark(0x6750A4));  // Dark
```

## Custom theme

```cpp
Theme theme = LightTheme;
theme.set(Token::Primary, 0x3367D6)
     .set(Token::RadiusMD, 8);
setTheme(theme);
```

`Token` includes colors, spacing, rounded corners, font sizes, animation duration, frosted glass parameters, and title bar colors. `theme.get(Token::Primary)` reads value.

Theme object passed to `setTheme()` must stay valid while in use. Built-in themes always valid. `currentTheme()` returns current theme.

## Make widgets follow theme

Use `ThemeRole` for color; it automatically updates after theme switch:

```cpp
title.textColor(ThemeRole::TextPrimary);
panel.bg(ThemeRole::Surface);
```

Fixed color values do not change after theme switch.

## Font size

`FontScale` defines 6 font size steps, set via `theme.setFont()`.

| Preset | `xs` | `sm` | `md` | `lg` | `xl` | `xxl` |
| --- | --- | --- | --- | --- | --- | --- |
| `DesktopFont` (default) | 12 | 14 | 16 | 18 | 24 | 32 |
| `MobileFont` | 14 | 16 | 18 | 20 | 28 | 36 |
| `EmbeddedFont` | 10 | 12 | 14 | 16 | 20 | 24 |

## Widget default styles

Theme provides default `StyleSet` per widget type, e.g. `theme.button()`, `theme.card()`. Styles set directly on widget override theme defaults.

## Theme switch animation

Switch theme with transition animation, see [Visual Effects · Theme Switch Transition](/en/styling/effects#theme-switch-transition).

## Related Pages

- [Styling Overview](/en/styling/overview)
- [StyleSet](/en/styling/style-set)
- [Constants](/en/core/constants)
