---
title: "FlowContainer"
---

# FlowContainer <Badge type="info" text="类" />

**头文件：** `#include <hiyui/widget/workflow/flow_container.h>`

**命名空间：** `hiyui`

数据流阶段容器，挂载在 `WorkflowCanvas` 上

入口和出口绑定 NodeType，相同类型的端口才能连线； 子组件经 operator() 挂载进盒体中部，可用 `State` 绑定数据； onStart 在每次运行中对起始容器触发一次，onExecute 在入线值到齐后触发。 必须在画布初始化之后 init；input 和 output 须在 init 前调用。

**继承自：** `hiyui::Container< FlowContainer >`

## 公开方法

### input

```cpp
FlowContainer & input(const char *name, NodeType type) &
```

追加入口端口并绑定节点类型，须在 init 前调用

init 后调用无操作。名称复制保存。

### output

```cpp
FlowContainer & output(const char *name, NodeType type) &
```

追加出口端口并绑定节点类型，须在 init 前调用。

### onStart

```cpp
FlowContainer & onStart(F &&handler, EventHandle *handle=nullptr) &
```

绑定起始事件，仅 addStart 登记的容器在每次运行中触发一次

| 名称 | 说明 |
|---|---|
| `F` | 可调用对象，签名为 void(FlowCtx&amp;) |

### onExecute

```cpp
FlowContainer & onExecute(F &&handler, EventHandle *handle=nullptr) &
```

绑定执行事件，入线值全部到齐后触发。

### status

```cpp
FlowStatus status() const
```

当前运行状态，未挂载返回 Idle。

### collapse

```cpp
FlowContainer & collapse(bool value) &
```

折叠或展开盒体，折叠后端口端点落在标题栏两缘。

### move

```cpp
FlowContainer & move(int x, int y) &
```

移动到画布世界坐标，单位主题逻辑像素。
