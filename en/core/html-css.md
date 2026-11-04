---
title: CSS Support Range
---

# CSS Support Range

Tags, selectors and CSS properties supported by [HTML Layout](/en/core/html-layout). Unsupported content treated as error in `Strict` mode.

## Tags

| Category | Tags |
| --- | --- |
| Container | `html`、`body`、`div`、`main`、`section`、`article`、`aside`、`header`、`footer`、`nav`、`figure`、`figcaption`、`blockquote` |
| Text | `p`、`h1`–`h6`、`span`、`pre`、`code`、`kbd`、`br` |
| Text Style | `b`、`strong` (bold)、`em`、`i` (italic)、`u` (underline)、`s`、`del` (strikethrough)、`mark` (highlight) |
| Interactive | `button`、`a` |
| List | `ul`、`ol`、`li` |
| Image | `img`、static `svg` |
| Style | `style`、`<link rel="stylesheet">` |

`figure`、`blockquote` default margin `1em 40px`.

## Selectors

| Category | Support |
| --- | --- |
| Basic | Tag、class、ID、combinator |
| Structural | `:root`、`:first-child`、`:last-child`、`:only-child` and corresponding `-of-type` |
| Nth | `:nth-child()`、`:nth-last-child()`、`:nth-of-type()`、`:nth-last-of-type()`, accept `odd`、`even`、`An+B` |
| Negation | `:not()`, can nest, accept selector list |
| Pseudo-element | `::before`、`::after`, `content` support string and `attr(name)` |

Not support: `:empty`、`:is()`、`:where()`、`nth-*(... of S)`、`:hover` etc. interaction pseudo-class.

Hidden elements count in nth calculation, text and comments don't.

## Media Query

`@media`、nested `@media` and `<style media="…">` support:

| Item | Support |
| --- | --- |
| Media type | `screen`、`all` |
| Logic | `not`、`only`、`and`、comma |
| Condition | `width`、`height` and `min-`、`max-` forms |
| Unit | `px` (`0`–`1000000`) or unitless `0` |

Condition calculated from parent component content area width/height, not window or screen. Auto re-match on size change.

```css
.columns { display:flex; gap:22px; }
@media (max-width:720px) {
  .columns { flex-direction:column; }
  .side-image { display:none; }
}
```

Limits:

- Don't support relative units like `em`, range syntax `width < 720px` and other media features.
- Conditional `display` only toggle between hide and restore, cannot change `block` to `flex`. Need responsive Flex, write `display:flex` outside condition.

## Box Model and Size

| Property | Support |
| --- | --- |
| `width`、`height` | Length、percent、`auto` |
| `min-width`、`min-height` | Length、percent、`auto` |
| `max-width`、`max-height` | Length、percent、`none` |
| `padding`、`margin` | Length、percent, `margin` can be `auto` and negative |
| `box-sizing` | `content-box`、`border-box` |

Don't support `min-content`、`max-content`、`fit-content`.

### Length Units

| Format | Support |
| --- | --- |
| Unit | `px`、`%`、`em`、`rem`、`vw`、`vh` and convertible units |
| Expression | `calc()`、`min()`、`max()`、`clamp()`, result must be expressible as "percent + pixel", like `calc(100% - 24px)` |

CSS pixel scales with DPI.

## Block Layout

Block elements stack vertically, `margin: 0 auto` centers horizontally.

Adjacent vertical block margins collapse, rule same as browser: two positive take larger, positive and negative add. `24px` and `18px` collapse to `24px`, `24px` and `-8px` to `16px`.

Don't collapse:

- Horizontal margin
- Between Flex items
- Root element、Flex item、`overflow` not `visible` element and its children

## Flex

| Property | Support |
| --- | --- |
| `display` | `flex`、`inline-flex` |
| `flex-direction` | `row`、`column` and `-reverse` |
| `flex-wrap` | `nowrap`、`wrap`、`wrap-reverse` |
| `flex`、`flex-grow`、`flex-shrink` | Non-negative number |
| `flex-basis` | `auto`、`content`、length |
| `order` | Integer |
| `justify-content` | `flex-start`、`flex-end`、`center`、`space-between`、`space-around`、`space-evenly` |
| `align-items`、`align-self` | `flex-start`、`flex-end`、`center`、`stretch`; `align-self` also support `auto` |
| `align-content` | `flex-start`、`flex-end`、`center`、`space-between`、`space-around`、`stretch` |
| `gap`、`row-gap`、`column-gap` | Non-negative length, one or two values; `normal` is `0` |

Don't support: `baseline` align、`safe`、`unsafe`、percent `gap`.

`order` only change display order, not Tab focus order and list numbering.

## Positioning and Grid

| Property | Support |
| --- | --- |
| `position` | `static`、`relative`、`absolute` |
| `top`、`right`、`bottom`、`left` | Length、percent |
| `display: grid` | Only `place-items: center` center single child |

`absolute` element's direct parent must set `position`, position relative to parent's content box.

Don't support: `fixed`、`sticky`、Grid track、multi-child Grid、`inline-grid`、`float`.

## Overflow and Scroll

| Property | Support |
| --- | --- |
| `overflow` | One value set both directions, two values horizontal and vertical |
| `overflow-x`、`overflow-y` | `visible`、`hidden`、`auto`、`scroll` |

| Value | Behavior |
| --- | --- |
| `visible` | Don't clip |
| `hidden` | Clip, cannot scroll |
| `auto` | Scroll when overflow, scrollbar show on operation |
| `scroll` | Scrollable, scrollbar always show |

When one direction `visible` and other not, `visible` treat as `auto`. Don't support `clip`.

Scrollbar float on content, don't take layout space, color follow theme. Desktop use wheel or drag scrollbar, touch device drag content.

```css
.gallery { display:flex; gap:12px; overflow-x:auto; overflow-y:hidden; }
.notes   { height:112px; overflow:hidden auto; }
```

## Text

| Property | Support |
| --- | --- |
| `font-size` | Greater than `0`, not exceed `1024px` |
| `font-weight`、`font-style` | Bold、italic |
| `line-height` | Not less than font height |
| `color` | Color |
| `text-align` | `left`、`center`、`right` |
| `text-decoration` | `underline`、`line-through` |
| `background-color` (inline text) | Solid highlight |
| `white-space` | See table below |
| `vertical-align` | `baseline` or length, positive move up; only for whole-line wrapping inline elements |

| `white-space` | Collapse Whitespace | Preserve Line Break | Auto Wrap |
| --- | --- | --- | --- |
| `normal` | Yes | No | Yes |
| `nowrap` | Yes | No | No |
| `pre` | No | Yes | No |
| `pre-wrap` | No | Yes | Yes |
| `pre-line` | Yes | Yes | Yes |

Text use application font, don't support `font-family`. Glyph and line break may differ from browser.

Inline element need padding、margin、border、corner radius、shadow or background, set `display:inline-block` or `inline-flex`, wrap as whole.

## List

| Item | Support |
| --- | --- |
| `ul` | Default `disc` |
| `ol` | Default `decimal`, support `start`、`reversed` |
| `li` | `value` restart numbering |
| `list-style-type` | `disc`、`circle`、`square`、`decimal`、`none` |
| `list-style-position` | `outside` |

List default top/bottom margin `1em`, left padding `40px`. Hidden items don't count in numbering, nested list number separately.

Don't support: `inside`、other numbering format、image marker、`type` attribute、`display:inline` list.

## Image

| Item | Support |
| --- | --- |
| Size | Use original size when not set; one side set, other calculated by ratio |
| `width`、`height` attribute | Default size, CSS can override |
| `object-fit` | `fill` (default)、`contain`、`cover`、`none` |
| `alt` | Accessibility name |
| SVG | Static shape and `currentColor` |

Image default wrap with text, `display:block` take full line. Only static frame show; available format depend on build-time enabled decoder. Image load failure no `alt` text, whole page load fail.

## Background

| Property | Support |
| --- | --- |
| `background-color` | Color、`transparent`、color with alpha |
| `background-image` | One `url()` or up to four gradient layers |
| `background-size` | `auto`、`contain`、`cover`、one or two length/percent |
| `background-position` | One or two length、percent or direction keyword |
| `background-repeat` | `repeat`、`no-repeat`、`repeat-x`、`repeat-y` |
| `background-origin` | `border-box`、`padding-box` (default)、`content-box` |
| `background-clip` | `border-box` |
| `background-attachment` | `scroll` |
| `background` | Shorthand of above |

Gradient:

| Item | Support |
| --- | --- |
| Type | `linear-gradient()`、`radial-gradient()` |
| Color stop | Two per layer, position `0%`–`100%` |
| Linear | Support angle |
| Radial | Must write radius |

Don't support: multiple background image、mix image and gradient、`space`、`round`、color hint、interpolation space、gradient layer `size` and `position`.

## Border and Effect

| Property | Support |
| --- | --- |
| `border` | Solid; can set part edge, each edge width and color must same |
| `border-radius` | Four corner same; `50%` is circle |
| `box-shadow` | `none` or one layer; outer shadow support spread, `inset` spread must `0`; offset need blur radius |
| `opacity` | `0`–`1` or percent, affect element and children |
| `backdrop-filter` | `none` or `blur(length)`, `0`–`254px` |

`backdrop-filter` blur content behind, element background、border and text stay sharp, use with transparent background.

Gradient、shadow and blur appearance may differ from browser, shadow depth affected by theme.

## CSS Variables

```css
:root { --space:20px; --surface:rgba(18,27,46,.65); }
.toolbar { gap:var(--space); background:var(--surface); }
@media (max-width:720px) { :root { --space:12px; } }
```

| Item | Support |
| --- | --- |
| Define | `--name: value`, case-sensitive; `--hiyui-` prefix reserved |
| Reference | `var(--name)`、`var(--name, default)`, can nest |
| Keyword | `initial`、`inherit`、`unset` |

Undefined or cyclic variable use default. Variable can be empty, empty don't use default.

Cannot use variable in: `display`、selector、property name、media condition.

## External Stylesheet

| Format | Description |
| --- | --- |
| `<link rel="stylesheet" href="…" media="…">` | Path relative `baseUrl` |
| `@import url(…) media-condition;` | Before other rule, path relative current CSS file |

CSS must UTF-8. Same address read once per page. Cycle import、`alternate`、`disabled` stylesheet and non-`text/css` type cause error.

## Numeric Limit

| Item | Limit |
| --- | --- |
| Absolute length、line height、flex factor | `1000000` |
| `font-size` | `1024px` |
| Single variable expand | `HtmlLoadOptions::maxBytes` |
| Variable and `@import` nesting | `HtmlLoadOptions::maxDepth` |
| Background image scale | Each direction `1/256` to `256` times |

Exceed limit, diagnostic code `LimitExceeded`.

## Web Import

`WebImport` mode skip below content and record warning, other unsupported still error.

| Category | Skipped Content |
| --- | --- |
| Text Effect | `text-shadow`、`font-family`、`letter-spacing`、`text-transform`、`word-break`、`text-decoration-color/style/thickness`、`text-underline-offset/position`、`-webkit-font-smoothing`、`-moz-osx-font-smoothing` |
| Visual Effect | `filter`、`outline` series、`mix-blend-mode`、`background-blend-mode`、`transform` |
| Interactive | `cursor`、`user-select`、`:hover`、`:active`、`:focus`、`:focus-visible` rule |
| Animation | `animation`、`transition` series、`@keyframes` |
| Scrollbar | `scrollbar-width`、browser scrollbar selector |
| Script | `script` content、`on*` attribute |
| Unknown Tag | Treat as container or inline text, keep `id`、selector match and child content |

Some effect degrade with warning: unequal corner radius use top-left; multiple shadow keep first only.

Form、table、video and embed don't auto-convert, use [custom tag](/en/core/html-layout#custom-tags) to component.

## Not Support

Script、page navigation、`@supports`、`float`、full Grid、`fixed`/`sticky` positioning、`overflow: clip`、`revert`、`revert-layer`.

## Related Pages

- [HTML Layout](/en/core/html-layout)
- [RichText](/en/widgets/rich-text)
- [Document Lists](/en/widgets/list-block)
