---
title: 状态与数据绑定
---

# 状态与数据绑定

`State<T>` 是可以订阅的数据。把组件绑定到状态上，业务代码只改状态，界面自动更新。所有读写、订阅都在 UI 线程进行。

`State` 支持 `int32_t`、`bool` 和 `std::string`，其他类型无法编译。

```cpp
struct SettingsModel {
  State<int32_t> volume = State<int32_t>::bounded(70, 0, 100);
  State<bool> wifi{false};
  State<std::string> name = State<std::string>::text(
      "设备", {.multiline = false, .maxLength = 32});
};

void buildSettings(Widget &parent) {
  SettingsModel vm;

  VBox({.padding = 16, .gap = 12}).init(parent)(
      Slider{}.model(vm.volume),
      Label{}.bindText(vm.volume, [](int32_t value) {
        return std::to_string(value) + "%";
      }),
      Switch{}.model(vm.wifi),
      Button({.text = "50%"}).onClick([volume = vm.volume]() mutable {
        volume.trySet(50);
      })
  );
}
```

`State` 句柄是共享的，绑定和事件按值捕获它，构建函数返回后绑定仍然有效。

## 创建

| 方式 | 说明 |
| --- | --- |
| `State<T>{}` | 初始值为 `T{}`，没有限制 |
| `State<T> s(初始值)` | 指定初始值；字符串不是合法 UTF-8 时抛出 `StateError` |
| `State<int32_t>::bounded(初始值, min, max)` | 整数限定在闭区间内；`min` 大于 `max` 时抛出 `StateError` |
| `State<std::string>::text(初始值, 规则)` | 文本状态；初始值不合法时抛出 `StateError` |

| `TextRules` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `multiline` | `bool` | `false` | `false` 时换行替换为空格；`true` 时统一为 LF，CRLF 算一个换行 |
| `maxLength` | `uint32_t` | `0` | 最多多少个字符（Unicode 码点），`0` 不限制；超出部分被截断 |

限制创建后不能修改，绑定组件也不会改动它们。文本状态拒绝非法 UTF-8 和含 NUL 的内容，返回 `InvalidValue`。业务校验由业务代码完成。

## 读写

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `get()` | `T` | 当前值的副本；句柄失效时抛出 `StateError` |
| `set(值)`、`operator=(值)` | `State &` | 写入；失败抛出 `StateError` |
| `trySet(值)` | `StateWriteResult` | 同 `set`，返回结果，不抛出异常 |
| `valid()` | `bool` | 句柄是否仍然有效 |
| `watch(回调)` | `StateSubscription<T>` | 订阅之后的变化，订阅时不会调用回调 |

`volume = 50` 等同于 `volume.set(50)`。事件回调和 LVGL 回调内用 `trySet` 并处理结果，`set` 只用在业务代码主动写入的位置。

| `StateWriteResult` 字段 | 类型 | 说明 |
| --- | --- | --- |
| `status` | `StateStatus` | `Changed`、`Unchanged`、`InvalidState`、`InvalidValue`、`InvalidOperation`、`Cycle`、`OutOfMemory`、`CallbackFailed` |
| `normalized` | `bool` | 值被限制规则修改过（如被截断） |
| `committed` | `bool` | 新值已经写入；失败时也可能为 `true` |

写入的处理顺序：按限制修正值 → 与旧值比较 → 检查循环 → 写入 → 更新绑定的组件 → 调用 `watch` 回调。

- 值没有变化时返回 `Unchanged`，不通知任何人。
- 正在通知的状态再被写入不同的值时返回 `Cycle`；写入相同的值返回 `Unchanged`。
- 没有合并或延迟。连续写入会逐次通知。

## 复制与移动

| 操作 | 结果 |
| --- | --- |
| 拷贝 | 共享同一个状态，不会产生第二份数据 |
| 移动 | 转移句柄，原句柄 `valid()` 为 `false` |
| `a = b`（两个 `State`） | 不能编译 |
| `a = b.get()` | 把 `b` 的当前值写入 `a`，`a` 的订阅和绑定不变 |

包含 `State` 的结构体可以拷贝构造，但不能整体赋值。恢复默认值时逐个字段写入。

## 订阅

```cpp
auto sub = volume.watch([](const int32_t &current, const int32_t &previous) {
  log(previous, current);
});
```

回调的参数只在回调内有效。回调里可以写其他状态，写正在通知的状态遵循上面的循环规则。

`StateSubscription` 只能移动。析构、被新值覆盖或调用 `off()` 都会取消订阅，`off()` 可重复调用。把它保存为页面或业务对象的成员。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `off()` | `void` | 取消订阅 |
| `connected()` | `bool` | 订阅是否有效 |
| `error()` | `std::optional<StateStatus>` | `InvalidState`（句柄无效）或 `CallbackFailed`（回调抛出异常，订阅已停用） |

- 回调中新增的订阅不参与本次通知，回调中取消的订阅会被跳过。
- 回调抛出异常时，该订阅停用，本次写入的其他订阅继续执行，结果报告 `CallbackFailed`。

## 绑定组件

- `bind*` 是单向的：状态变化更新组件，用户操作不会写回状态。
- `model*` 是双向的：用户操作经过状态的限制后写入状态，并同步所有绑定它的组件。

| 组件 | 方法 | 方向 | 对状态的要求 |
| --- | --- | --- | --- |
| Label | `bindText(State<std::string>)` | 状态 → 文字 | 无 |
| Label | `bindText(State<T>, 转换函数)` | 状态 → 文字或翻译文案 | 无 |
| Slider | `bindValue(State<int32_t>)` | 状态 → 数值 | 无 |
| Slider | `model(State<int32_t>)` | 双向 | `bounded` 创建 |
| Switch | `bindChecked(State<bool>)` | 状态 → 开关 | 无 |
| Switch | `model(State<bool>)` | 双向 | 无 |
| Input | `model(State<std::string>)` | 双向，绑定已提交的文字 | `text` 创建 |

每个方法都可以传入 `BindingHandle *` 来取得解绑句柄。`clearValueBinding()`、`clearCheckedBinding()`、`clearTextBinding()` 解除绑定并保留当前显示的值，重复调用无效果。

转换函数返回 `std::string` 或 `LocalizedText`。返回 `LocalizedText` 时，切换语言会自动重新翻译。转换函数里不能写入任何状态，否则返回 `InvalidOperation`。

### 规则

- 可以在挂载前调用：挂载时才建立连接并显示当前值；挂载后调用立即生效。
- 同一个属性只有一个来源。重新绑定会替换旧的；固定文字、国际化文案和状态绑定互相替换。
- 双向绑定下，`value()`、`checked()`、`text()`、`clear()` 等 setter 等同于写入状态。`Notify` 只决定是否同时触发组件的变化事件。
- 单向绑定下，调用 setter 会先解除绑定，再设置该值。
- `Slider::range()` 改变范围会解除 `model`，不影响 `bindValue`。`Input::multiline()` 改变换行方式会解除 `model`。
- `Input` 绑定的是已提交的文字，输入法的预编辑内容不写入状态。内容与状态相同时不重写，光标、选区、撤销记录保持不变。输入、粘贴、撤销等操作被状态拒绝时，输入框恢复为状态的值，绑定进入 `Failed`。
- `Slider::model` 会应用状态的范围和当前值，不触发中间事件；拖动和键盘调整实时写入状态。
- 状态通知期间由程序触发的写入不会发出组件事件。被拒绝的写入被丢弃，绑定保持不变。

单向绑定的组件被用户改动后会与状态不一致，下一次状态变化才会覆盖它；写入与当前相同的值返回 `Unchanged`，不会刷新组件。需要组件始终等于状态时用 `model`。

## BindingHandle

只能移动。析构时不会取消绑定，需要解绑时调用 `off()`。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `off()` | `void` | 解除绑定；重复调用、组件销毁后调用无效果 |
| `connected()` | `bool` | 绑定有效且组件仍存在 |
| `phase()` | `BindingPhase` | `Pending`、`Connected`、`Disconnected`、`TargetGone`、`Failed` |
| `error()` | `BindingFailReason` | `None`、`InvalidState`、`ConstraintMismatch`、`ConvertFailed`、`ApplyFailed` |

重新绑定同一属性后，旧句柄只对应旧的连接。组件销毁后句柄变为 `TargetGone`；转换或应用失败时变为 `Failed` 并停用。

## 注意事项

:::warning
- `set` 和赋值失败时抛出 `StateError`，LVGL 事件回调内使用 `trySet`。
- 状态缺少所需的限制时（`Slider::model` 用了没有范围的状态，`Input::model` 用了没有文本规则的状态），绑定方法抛出 `BindingError`。
- 建立绑定时转换函数或组件抛出的异常会原样传出，传入的句柄记录 `ConvertFailed` 或 `ApplyFailed` 并停用。
:::

:::info
`State` 不保存主题色、坐标、字体和动画的中间值，切换主题或 DPI 不会重建它。写入状态时组件属性同步更新，布局和绘制由主循环完成。
:::

## 相关页面

- [事件](/core/event-system)
- [组件语法](/core/syntax-design)
- [国际化](/core/i18n)
