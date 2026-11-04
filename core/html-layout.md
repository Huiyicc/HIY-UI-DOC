---
title: HTML 布局
---

# HTML 布局

用一段 HTML 和 CSS 生成组件树，再按 `id` 取出组件绑定事件。

构建时打开 `HIYUI_ENABLE_HTML_LAYOUT`（默认 `OFF`），然后包含 `<hiyui/hiyui.h>` 或 `<hiyui/html/html_layout.h>`。

## 最小示例

在已挂载的 `host` 中加载页面，并给按钮绑定点击。

```cpp
auto page = HtmlLayout::fromString(host, R"(
  <main style="display:flex;gap:12px;padding:16px">
    <button id="open">打开项目</button>
  </main>)");

page.get("open").with([](Widget &button) {
  button.onClick([] { openProject(); });
});
```

加载在 UI 线程同步完成。页面尺寸由 `host` 决定，宽高、主题和 DPI 变化时自动重新布局。

## 生成的组件

| HTML | 组件 |
| --- | --- |
| `div`、`section`、`main` 等容器 | `Box` |
| 纯文本 | `Label` |
| 混排文字，如 `<p>a <b>b</b></p>` | `RichText` |
| `button`、单独的 `a` | `Button` |
| 正文中的 `a` | `RichText` 链接片段 |
| `ul`、`ol`、`li` | `ListBlock`、`ListBlockItem` |
| `img`、`svg` | `Image` |

生成的是普通组件，可以使用全部组件接口。链接只触发点击事件，不跳转页面；脚本不执行。

支持的标签和 CSS 属性见 [CSS 支持范围](/core/html-css)。

## 运行时方法

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `fromString(parent, html, options = {})` | `HtmlLayout` | 加载页面；失败时撤销本次创建的组件，保留诊断 |
| `fromString(parent, html, options, profile)` | `HtmlLayout` | 同上，使用自定义标签 |
| `fromString(parent, html, options, profile, resources)` | `HtmlLayout` | 同上，指定图片和样式表来源 |
| `get(id)` | `Ref<Widget>` | 按 `id` 取组件；不存在或已销毁时为空 |
| `fragment(id)` | `RichTextFragment` | 按 `id` 取正文中的文字片段 |
| `root()` | `Ref<Widget>` | 页面根组件；加载失败或已销毁时为空 |
| `diagnostics()` | `const std::vector<HtmlDiagnostic>&` | 错误和警告列表 |
| `hasErrors()` | `bool` | 有错误时为 `true` |
| `operator bool()` | `bool` | 根组件有效且没有错误时为 `true` |

`html` 在调用时复制，调用返回后即可释放。

## 移除与重新加载

`HtmlLayout` 只用来查询，销毁它不会删除页面。需要移除页面时销毁根组件：

```cpp
page.root().destroy();
```

根组件销毁后，`get()`、`fragment()` 返回空值。每次调用 `fromString()` 都创建一个新页面，替换页面前先销毁旧的根组件。

`HtmlLayout` 可以移动，不能复制。

## 加载选项

`HtmlLoadOptions` 限制输入规模，防止异常输入占用过多内存。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `maxBytes` | `size_t` | `1024 * 1024` | HTML 字节上限 |
| `maxNodes` | `size_t` | `4096` | 节点数上限，包含元素、文本和行内片段 |
| `maxDepth` | `size_t` | `64` | 嵌套深度上限 |
| `maxResourceBytes` | `size_t` | `8 * 1024 * 1024` | CSS 和图片合计字节上限 |
| `maxImagePixels` | `size_t` | `4 * 1024 * 1024` | 图片合计像素上限 |
| `policy` | `HtmlLoadPolicy` | `Strict` | 遇到不支持的内容时的处理方式 |

| `HtmlLoadPolicy` 值 | 说明 |
| --- | --- |
| `Strict` | 不支持的标签和样式按错误处理，页面不加载 |
| `WebImport` | 跳过常见的网页装饰样式、脚本和 `on*` 属性，记为警告；未知标签按普通容器处理 |

`WebImport` 适合加载从网页复制来的内容。会被跳过的属性见 [CSS 支持范围 · 网页导入](/core/html-css#网页导入)。

```cpp
auto page = HtmlLayout::fromString(host, html, {.policy = HtmlLoadPolicy::WebImport});
```

## 图片与样式表

`img`、`background-image`、`<link rel="stylesheet">` 和 `@import` 都通过 `HtmlResources` 读取资源。

```cpp
// directory 为绝对路径，以 / 结尾
auto page = HtmlLayout::fromString(host,
    R"(<link rel="stylesheet" href="page.css"><img src="cover.png">)",
    {}, {}, {.baseUrl = directory});
```

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `baseUrl` | `std::string` | 空 | 相对路径的基准目录，以 `/` 结尾；为空时只接受绝对路径 |
| `image` | `HtmlImageProvider` | `nullptr` | 自定义图片读取；为空时读取本地文件 |
| `stylesheet` | `HtmlStylesheetProvider` | `nullptr` | 自定义 CSS 读取；为空时读取本地文件 |
| `context` | `std::shared_ptr<void>` | 空 | 传给两个读取函数的上下文，页面移除后释放 |

库不会联网。读取网络地址、压缩包或内嵌资源时，自己实现读取函数：

| 读取函数 | 可返回 |
| --- | --- |
| `image` | 文件路径 `std::string`、编码后的字节 `std::vector<uint8_t>`、`ImageBuffer`；`std::monostate` 表示读取失败 |
| `stylesheet` | CSS 文本 `std::string`；`std::monostate` 表示读取失败 |

读取函数在 UI 线程调用，同一地址在一个页面内只读取一次，函数内不能修改或销毁 `host`。图片缺失或读取失败时整页加载失败，诊断码为 `ResourceUnavailable`。

## 正文片段

正文中带 `id` 的文字不是独立组件，用 `fragment()` 获取：

```cpp
auto page = HtmlLayout::fromString(host,
    R"(<p>Hello <strong id="word">world</strong></p>)");
std::string word = page.fragment("word").text();   // "world"
```

片段的方法和点击事件见 [RichText](/widgets/rich-text)。

## 自定义标签

`HtmlProfile` 把自定义标签映射到任意组件，并提供默认 CSS。下面把 `<ui-card>` 映射为 `Card`：

```cpp
HtmlProfile profile;
profile.tags = {{
  .tag = "ui-card",
  .factory = [](Widget &parent, const HtmlElementView &, void *) {
    Card card;
    card.init(parent);
    return HtmlComponentResult{Ref<Widget>(card), {}};
  },
}};
profile.defaultCss = "ui-card { display:block; padding:16px; }";

auto page = HtmlLayout::fromString(host,
    R"(<ui-card><p>项目详情</p></ui-card>)", {}, profile);
```

| `HtmlTagMapping` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tag` | `std::string` | 空 | 标签名，不区分大小写；与内置标签同名时替换内置标签 |
| `content` | `HtmlContentMode` | `Children` | 标签内可以写什么 |
| `factory` | `HtmlComponentFactory` | `nullptr` | 在 `parent` 下创建一个组件并返回 |
| `validate` | `HtmlAttributeValidator` | `nullptr` | 创建前检查属性；返回 `false` 时加载失败 |
| `context` | `std::shared_ptr<void>` | 空 | 传给 `factory` 和 `validate`，页面移除后释放 |

| `HtmlContentMode` 值 | 说明 |
| --- | --- |
| `None` | 标签内不能有内容 |
| `Text` | 只能写纯文本，通过 `element.text` 交给 `factory` |
| `Children` | 子元素挂到返回的 `contentHost` 下；`contentHost` 为空时挂到 `root` |

`factory` 只能在 `parent` 下创建一个组件，不能修改已有组件。通过 `element.attribute("name")` 读取属性。

样式优先级从低到高：内置默认 → `defaultCss` → 页面 CSS → `style` 属性，`!important` 规则与浏览器一致。`defaultCss` 中不能使用 `!important`。

## 诊断

加载失败时 `diagnostics()` 说明原因；`WebImport` 跳过的内容也记录在这里。

| 字段 | 说明 |
| --- | --- |
| `severity` | `Warning` 或 `Error`；只有警告时页面正常加载 |
| `code` | 错误类别，如 `UnsupportedSyntax`、`ResourceUnavailable`、`LimitExceeded` |
| `element` | 出问题的元素：`id`、标签名或选择器 |
| `property` | 出问题的 CSS 属性 |
| `message` | 错误描述 |
| `source` | 出问题的 CSS 文件地址；内联样式为空 |
| `value` | 被跳过的声明或属性值 |
| `action` | 跳过方式：`None`、`UseContainer`、`IgnoreDeclaration`、`IgnoreElement`、`IgnoreAttribute` |

## 相关页面

- [CSS 支持范围](/core/html-css)
- [RichText](/widgets/rich-text)
- [文档列表](/widgets/list-block)
- [Container 与 Ref](/core/container-ref)
- [XML 布局](/xml/quick-start)
