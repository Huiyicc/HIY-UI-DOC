---
title: 跨端任务与布局
---

# 跨端任务与布局

同一个页面在宽屏、窄屏和小屏设备上排列方式不同，业务逻辑保持一份。

## 按场景选工具

| 场景 | 使用 |
| --- | --- |
| 容器变宽或变窄时，改方向、间距、尺寸、显隐 | [`layoutRules()`](/core/responsive#容器布局规则) |
| 宽屏列表和详情并排，窄屏逐页显示 | [`ListDetail`](/widgets/list-detail) |
| 宽屏导航固定在左侧，窄屏改为抽屉 | [`WindowFrame`](/core/responsive#windowframe) |
| 根据输入方式或键盘遮挡调整界面 | [`layoutEnvironment()`、`onEnvironmentChange()`](/core/responsive#环境查询) |
| 手表等小屏只显示部分功能 | 应用自己挂载一套精简组件，复用同一套业务函数 |

## 示例

父容器宽度达到 320 时按钮横排换行，否则纵向排列：

```cpp
const LayoutRule rules[] = {
  {.minWidth = 320, .values = {.fields = LayoutField::Flow, .flow = FlexFlow::RowWrap}},
};

auto actions = VBox{.gap = 8}(
  Button({.text = "保存"}).minimumSize(0, 44),
  Button({.text = "取消"}).minimumSize(0, 44)
);
actions.init(parent).fillWidth().layoutRules({
  .base = {.fields = LayoutField::Flow, .flow = FlexFlow::Column},
  .rules = rules,
  .count = 1,
});
```

`rules` 在调用时复制，调用后可以释放。

## 要点

- **断点按父容器算**：宽度取父组件内容区，单位是逻辑像素。父容器的宽高要由外层布局决定，不能靠受规则控制的子组件撑开。
- **切换时组件保留**：规则切换和 `ListDetail` 宽窄切换不重建组件，输入内容和滚动位置都保留。用 `hidden` 隐藏的组件也保留状态。
- **业务状态放在组件外**：选中项、草稿等放在页面控制器或应用状态中。回调里通过 `Ref<T>` 访问组件。
- **窄屏不自动删功能**：需要精简版界面时，由应用显式挂载精简组件。
- **输入能力可能未知**：`CapabilityState` 有 `Unknown`、`Unavailable`、`Available` 三个值。`Unknown` 表示平台没有报告，不能当作没有该能力处理。主要操作始终放一个可见按钮。
- **可用区域需手动处理**：`WindowArea.availableArea` 是窗口中未被键盘等遮挡的区域，库不会自动应用到普通容器。
- **返回操作**：应用内的返回按钮调用 `Window::requestBack()`，未保存提示由应用处理。

## 画廊中的例子

画廊的“布局 → 本地设备控制”是完整版页面，“布局 → 本地设备开关”是只显示开关的精简版，两页共用同一套业务逻辑。

以 240×240 窗口直接打开精简版：

```powershell
.\demo_component_gallery.exe --compact-device 101
```

源码在 `test/demo/component_gallery/pages/demo_adaptive_layout.cpp`。

## 相关页面

- [响应式布局](/core/responsive)
- [布局](/widgets/layout)
- [列表详情](/widgets/list-detail)
- [多窗口 · 返回请求](/window/multi-window#返回请求)
