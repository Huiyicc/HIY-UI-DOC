---
title: "Workflow"
---

# Workflow <Badge type="info" text="类" />

**头文件：** `#include <hiyui/widget/workflow/workflow.h>`

**命名空间：** `hiyui`

工作流模型与执行器，持有容器表、连线表与起始顺序

由 `WorkflowCanvas` 独占持有，也可独立构造用于无视图执行。 所有方法须在 UI 线程调用。run 分步推进，每个容器一步， 步间回到事件循环；起始容器按 addStart 顺序各触发一次 start 事件， 随后按连线拓扑逐个触发 execute 事件，入线值全部到齐才排队。 每个容器每次运行至多执行一次，连线存在环时 run 拒绝启动。

## 公开方法

### connect

```cpp
bool connect(FlowEndpoint from, FlowEndpoint to)
```

建立一条输出端口到输入端口的连线

类型相同、输入端口空闲且两端属于不同容器时成功； from 须为输出端点，to 须为输入端点。

### disconnect

```cpp
bool disconnect(FlowEndpoint from, FlowEndpoint to)
```

移除一条连线，端点须与 connect 时一致。

### connected

```cpp
bool connected(FlowEndpoint from, FlowEndpoint to) const
```

查询两个端点之间是否已连线。

### addStart

```cpp
Workflow & addStart(FlowContainer &container)
```

追加起始容器，重复追加无效

容器须已挂载到对应画布。

### run

```cpp
bool run()
```

启动一次分步运行

**返回值：** true 表示已启动；无起始容器或连线含环时返回 false 且状态不变。

### cancel

```cpp
void cancel()
```

取消运行，排队容器回到 Idle。

### failureReason

```cpp
const char * failureReason() const
```

最近一次失败的原因，无失败返回 nullptr。

### onRunEvent

```cpp
Workflow & onRunEvent(F &&handler) &
```

绑定运行事件回调，重复绑定追加

| 名称 | 说明 |
|---|---|
| `F` | 可调用对象，签名为 void(const FlowRunEvent&amp;) |
