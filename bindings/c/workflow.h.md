---
title: "workflow.h"
---

# workflow.h <Badge type="info" text="头文件" />

**头文件：** `#include <hiyui/c/workflow.h>`

工作流组件：画布 / 容器 / 连线 / 分步执行

对应 C++ 的 WorkflowCanvas、FlowContainer、Workflow。

## 枚举

### hiyui_flow_value_type_t

| 值 | 说明 |
|---|---|
| `HIYUI_FLOW_VALUE_NONE` = 0 |  |
| `HIYUI_FLOW_VALUE_INT32` |  |
| `HIYUI_FLOW_VALUE_DOUBLE` |  |
| `HIYUI_FLOW_VALUE_BOOL` |  |
| `HIYUI_FLOW_VALUE_STRING` |  |

值种类

### hiyui_flow_status_t

| 值 | 说明 |
|---|---|
| `HIYUI_FLOW_STATUS_IDLE` = 0 |  |
| `HIYUI_FLOW_STATUS_QUEUED` |  |
| `HIYUI_FLOW_STATUS_RUNNING` |  |
| `HIYUI_FLOW_STATUS_DONE` |  |
| `HIYUI_FLOW_STATUS_ERROR` |  |

### hiyui_flow_run_state_t

| 值 | 说明 |
|---|---|
| `HIYUI_FLOW_RUN_IDLE` = 0 |  |
| `HIYUI_FLOW_RUN_RUNNING` |  |
| `HIYUI_FLOW_RUN_FINISHED` |  |
| `HIYUI_FLOW_RUN_FAILED` |  |
| `HIYUI_FLOW_RUN_CANCELLED` |  |

### hiyui_flow_run_event_kind_t

| 值 | 说明 |
|---|---|
| `HIYUI_FLOW_RUN_EVENT_STARTED` = 0 |  |
| `HIYUI_FLOW_RUN_EVENT_CONTAINER_DONE` |  |
| `HIYUI_FLOW_RUN_EVENT_CONTAINER_FAILED` |  |
| `HIYUI_FLOW_RUN_EVENT_FINISHED` |  |
| `HIYUI_FLOW_RUN_EVENT_CANCELLED` |  |
| `HIYUI_FLOW_RUN_EVENT_FAILED` |  |

## 类型别名

### hiyui_workflow_t

```c
typedef struct hiyui_workflow_s hiyui_workflow_t
```

工作流句柄，由画布独占，无需释放

### hiyui_flow_ctx_t

```c
typedef struct hiyui_flow_ctx_s hiyui_flow_ctx_t
```

容器事件上下文，仅在回调同步派发期间有效

### hiyui_flow_container_t

```c
typedef struct hiyui_flow_container_s hiyui_flow_container_t
```

未挂载的容器句柄，仅用于挂载前的端口与事件登记

### hiyui_flow_event_fn

```c
typedef void(HIYUI_CALL * hiyui_flow_event_fn) (hiyui_flow_ctx_t *ctx, void *user_data)
```

### hiyui_workflow_run_event_fn

```c
typedef void(HIYUI_CALL * hiyui_workflow_run_event_fn) (const hiyui_flow_run_event_t *event, void *user_data)
```

## 函数

### hiyui_register_node_type

```c
HIYUI_API hiyui_node_type_t HIYUI_CALL hiyui_register_node_type(const char *name, uint32_t color)
```

注册或查询端口类型；同名重复注册返回既有类型

### hiyui_find_node_type

```c
HIYUI_API hiyui_node_type_t HIYUI_CALL hiyui_find_node_type(const char *name)
```

按名称查找端口类型，未找到 id 为 0

### hiyui_node_type_valid

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_node_type_valid(hiyui_node_type_t type)
```

类型句柄有效时返回非 0

### hiyui_flow_value_none

```c
HIYUI_API hiyui_flow_value_t HIYUI_CALL hiyui_flow_value_none(void)
```

### hiyui_flow_value_int32

```c
HIYUI_API hiyui_flow_value_t HIYUI_CALL hiyui_flow_value_int32(int32_t value)
```

### hiyui_flow_value_double

```c
HIYUI_API hiyui_flow_value_t HIYUI_CALL hiyui_flow_value_double(double value)
```

### hiyui_flow_value_bool

```c
HIYUI_API hiyui_flow_value_t HIYUI_CALL hiyui_flow_value_bool(hiyui_bool_t value)
```

### hiyui_flow_value_string

```c
HIYUI_API hiyui_flow_value_t HIYUI_CALL hiyui_flow_value_string(const char *value)
```

string 指针不复制，由调用方保证存活期

### hiyui_flow_value_to_int32

```c
HIYUI_API int32_t HIYUI_CALL hiyui_flow_value_to_int32(hiyui_flow_value_t value)
```

类型不符返回 0；Int32 与 Double 互换读取

### hiyui_flow_value_to_double

```c
HIYUI_API double HIYUI_CALL hiyui_flow_value_to_double(hiyui_flow_value_t value)
```

### hiyui_flow_value_to_bool

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_flow_value_to_bool(hiyui_flow_value_t value)
```

### hiyui_flow_value_to_string

```c
HIYUI_API const char *HIYUI_CALL hiyui_flow_value_to_string(hiyui_flow_value_t value)
```

非 STRING 返回 NULL

### hiyui_workflow_canvas_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_workflow_canvas_create(hiyui_widget_t *parent, const hiyui_workflow_canvas_props_t *props)
```

### hiyui_workflow_canvas_workflow

```c
HIYUI_API hiyui_workflow_t *HIYUI_CALL hiyui_workflow_canvas_workflow(hiyui_widget_t *canvas)
```

画布持有的工作流句柄，生命周期与画布一致

### hiyui_workflow_canvas_zoom

```c
HIYUI_API float HIYUI_CALL hiyui_workflow_canvas_zoom(hiyui_widget_t *canvas)
```

### hiyui_workflow_canvas_zoom_to

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_canvas_zoom_to(hiyui_widget_t *canvas, float factor, hiyui_point_t center)
```

以 center 为不动点缩放，坐标为画布局部物理像素

### hiyui_workflow_canvas_fit_view

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_canvas_fit_view(hiyui_widget_t *canvas)
```

### hiyui_workflow_canvas_connect

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_canvas_connect(hiyui_widget_t *canvas, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

### hiyui_workflow_canvas_disconnect

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_canvas_disconnect(hiyui_widget_t *canvas, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

### hiyui_workflow_canvas_delete_selected

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_canvas_delete_selected(hiyui_widget_t *canvas)
```

### hiyui_flow_container_create

```c
HIYUI_API hiyui_flow_container_t *HIYUI_CALL hiyui_flow_container_create(const hiyui_flow_container_props_t *props)
```

### hiyui_flow_container_input

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_input(hiyui_flow_container_t *container, const char *name, hiyui_node_type_t type)
```

追加入口端口，须在 hiyui_flow_container_init 之前调用

### hiyui_flow_container_output

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_output(hiyui_flow_container_t *container, const char *name, hiyui_node_type_t type)
```

追加出口端口，须在 hiyui_flow_container_init 之前调用

### hiyui_flow_container_on_start

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_on_start(hiyui_flow_container_t *container, hiyui_flow_event_fn handler, void *user_data)
```

绑定起始事件，每次运行中起始容器至多触发一次，须在 init 之前调用

### hiyui_flow_container_on_execute

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_on_execute(hiyui_flow_container_t *container, hiyui_flow_event_fn handler, void *user_data)
```

绑定执行事件，入线值到齐后触发，须在 init 之前调用

### hiyui_flow_container_init

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_flow_container_init(hiyui_flow_container_t *container, hiyui_widget_t *canvas)
```

挂载到画布；无论成败句柄均失效，成功返回容器控件

### hiyui_flow_container_mount

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_mount(hiyui_widget_t *container, hiyui_widget_t *child)
```

把已挂载子控件移入容器中部内容区

### hiyui_flow_container_status

```c
HIYUI_API hiyui_flow_status_t HIYUI_CALL hiyui_flow_container_status(hiyui_widget_t *container)
```

### hiyui_flow_container_collapse

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_collapse(hiyui_widget_t *container, hiyui_bool_t collapsed)
```

### hiyui_flow_container_collapsed

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_flow_container_collapsed(hiyui_widget_t *container)
```

### hiyui_flow_container_move

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_move(hiyui_widget_t *container, int x, int y)
```

移动到画布世界坐标

### hiyui_workflow_connect

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_connect(hiyui_workflow_t *workflow, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

建立输出端口到输入端口的连线；类型相同、输入端口空闲且两端属于不同容器时成功

### hiyui_workflow_disconnect

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_disconnect(hiyui_workflow_t *workflow, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

移除连线，端点须与建线时一致

### hiyui_workflow_connected

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_connected(hiyui_workflow_t *workflow, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

查询两端点是否已连线

### hiyui_workflow_add_start

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_add_start(hiyui_workflow_t *workflow, hiyui_widget_t *container)
```

追加起始容器，重复追加无效

### hiyui_workflow_run

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_run(hiyui_workflow_t *workflow)
```

启动分步运行；无起始容器或连线含环返回 0

### hiyui_workflow_cancel

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_cancel(hiyui_workflow_t *workflow)
```

取消运行，排队容器回到空闲

### hiyui_workflow_state

```c
HIYUI_API hiyui_flow_run_state_t HIYUI_CALL hiyui_workflow_state(hiyui_workflow_t *workflow)
```

### hiyui_workflow_failure_reason

```c
HIYUI_API const char *HIYUI_CALL hiyui_workflow_failure_reason(hiyui_workflow_t *workflow)
```

最近一次失败原因，无失败返回 NULL

### hiyui_workflow_on_run_event

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_on_run_event(hiyui_workflow_t *workflow, hiyui_workflow_run_event_fn handler, void *user_data)
```

绑定运行事件回调，重复绑定追加

### hiyui_flow_ctx_input_type

```c
HIYUI_API hiyui_flow_value_type_t HIYUI_CALL hiyui_flow_ctx_input_type(hiyui_flow_ctx_t *ctx, int index)
```

读取本次运行到达的输入种类，未到达返回 NONE

### hiyui_flow_ctx_input_int32

```c
HIYUI_API int32_t HIYUI_CALL hiyui_flow_ctx_input_int32(hiyui_flow_ctx_t *ctx, int index)
```

读取整数输入；未到达或类型不符返回 0，Int32 与 Double 互换

### hiyui_flow_ctx_input_double

```c
HIYUI_API double HIYUI_CALL hiyui_flow_ctx_input_double(hiyui_flow_ctx_t *ctx, int index)
```

### hiyui_flow_ctx_input_bool

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_flow_ctx_input_bool(hiyui_flow_ctx_t *ctx, int index)
```

### hiyui_flow_ctx_input_string

```c
HIYUI_API size_t HIYUI_CALL hiyui_flow_ctx_input_string(hiyui_flow_ctx_t *ctx, int index, char *buffer, size_t capacity)
```

两段式读取字符串输入：返回含 NUL 的所需字节数，未到达或非字符串返回 0；buffer 可空，容量不足且大于 0 时缓冲区置为空串

### hiyui_flow_ctx_input_type_by_name

```c
HIYUI_API hiyui_flow_value_type_t HIYUI_CALL hiyui_flow_ctx_input_type_by_name(hiyui_flow_ctx_t *ctx, const char *name)
```

按端口名读取输入种类，重名取首个，未找到返回 NONE

### hiyui_flow_ctx_input_int32_by_name

```c
HIYUI_API int32_t HIYUI_CALL hiyui_flow_ctx_input_int32_by_name(hiyui_flow_ctx_t *ctx, const char *name)
```

### hiyui_flow_ctx_input_double_by_name

```c
HIYUI_API double HIYUI_CALL hiyui_flow_ctx_input_double_by_name(hiyui_flow_ctx_t *ctx, const char *name)
```

### hiyui_flow_ctx_input_bool_by_name

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_flow_ctx_input_bool_by_name(hiyui_flow_ctx_t *ctx, const char *name)
```

### hiyui_flow_ctx_input_string_by_name

```c
HIYUI_API size_t HIYUI_CALL hiyui_flow_ctx_input_string_by_name(hiyui_flow_ctx_t *ctx, const char *name, char *buffer, size_t capacity)
```

### hiyui_flow_ctx_set_output

```c
HIYUI_API void HIYUI_CALL hiyui_flow_ctx_set_output(hiyui_flow_ctx_t *ctx, int index, hiyui_flow_value_t value)
```

写输出端口值，事件返回后沿连线传播；字符串立即复制

### hiyui_flow_ctx_fail

```c
HIYUI_API void HIYUI_CALL hiyui_flow_ctx_fail(hiyui_flow_ctx_t *ctx, const char *reason)
```

标记失败并中止本次运行
