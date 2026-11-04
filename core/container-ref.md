---
title: Container 与 Ref
---

# Container 与 Ref

容器用 `()` 放入子组件。`Ref<T>` 指向已挂载的组件，C++ 变量离开作用域后仍可通过它访问组件。

```cpp
Label status({.text = "待机"});
auto statusRef = status.ref();

VBox({.gap = 8})(
  std::move(status),
  Button({.text = "运行"}).onClick([statusRef] {
    statusRef.with([](Label &label) { label.text("运行中"); });
  })
).init(parent);
```

## 挂载

| 写法 | 行为 |
| --- | --- |
| `container(children...)` | 可以先组装再挂载；容器挂载时子组件一起创建，之后由父组件管理 |
| `container(std::move(child))` | 具名变量必须 `std::move`；原变量变空，已建立的 `Ref` 仍指向该组件 |
| 把已挂载的组件放进另一个已挂载容器 | 组件移到新容器；在同一父级下保持原位置 |

先组装整棵树，再一次挂载：

```cpp
auto form = VBox({.padding = 16, .gap = 8})(
  Label({.text = "名称"}),
  Input({.placeholder = "显示名称"}),
  Button({.text = "保存"})
);
form.init(parent);
```

## Ref

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `widget.ref()` | `Ref<T>` | 获取引用，挂载前也可以调用 |
| `widget.ref(out)` | 组件本身 | 写入已有的 `Ref` 变量，用于链式调用 |
| `Ref<T>(widget)` | — | 从组件创建引用 |
| `bind(widget)` | `void` | 改为指向另一个组件，不影响已复制出的引用 |
| `reset()` | `void` | 清空引用，不删除组件 |
| `operator bool()` | `bool` | 组件已挂载且未被销毁时为 `true` |
| `operator->()` | — | 调用组件方法；组件无效时不能使用 |
| `with(callback)` | `bool` | 组件有效时调用 `callback(T &)` 并返回 `true`，否则返回 `false` |
| `destroy()` | `void` | 删除组件及其子组件；空引用或重复调用无效果 |
| `raw()` | `lv_obj_t *` | 底层对象；组件无效时返回 `nullptr` |

## 规则

- **引用不拥有组件**：复制 `Ref` 只是多一个指向，不延长组件寿命。
- **销毁后立即失效**：组件或它的父组件被销毁后，`Ref` 立刻变为空，不会指向之后新建在同一地址的组件。
- **使用前先判断**：组件可能已经销毁，用 `with()` 或先判断 `if (ref)`，再用 `->`。
- **`with()` 的参数只在回调内有效**：不要保存它的指针或引用。
- **先建立引用再捕获**：lambda 捕获的是 `Ref` 的副本。先捕获空 `Ref` 再给原变量赋值，lambda 里的副本不会更新。
- **只在 UI 线程使用**。
- **业务数据不要放在组件里**：`Ref` 只负责访问组件，选中项、草稿等由应用保存。

## 相关页面

- [组件语法](/core/syntax-design)
- [事件](/core/event-system)
- [跨端任务与布局](/guide/cross-platform)
