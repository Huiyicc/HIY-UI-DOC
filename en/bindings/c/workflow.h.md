---
title: "workflow.h"
---

# workflow.h <Badge type="info" text="Header" />

**Header:** `#include <hiyui/c/workflow.h>`

Workflow: canvas / containers / wires / stepping execution

Corresponds to the C++ WorkflowCanvas, FlowContainer, and Workflow.

## Enums

### hiyui_flow_value_type_t

| Value | Description |
|---|---|
| `HIYUI_FLOW_VALUE_NONE` = 0 |  |
| `HIYUI_FLOW_VALUE_INT32` |  |
| `HIYUI_FLOW_VALUE_DOUBLE` |  |
| `HIYUI_FLOW_VALUE_BOOL` |  |
| `HIYUI_FLOW_VALUE_STRING` |  |

Value kinds

### hiyui_flow_status_t

| Value | Description |
|---|---|
| `HIYUI_FLOW_STATUS_IDLE` = 0 |  |
| `HIYUI_FLOW_STATUS_QUEUED` |  |
| `HIYUI_FLOW_STATUS_RUNNING` |  |
| `HIYUI_FLOW_STATUS_DONE` |  |
| `HIYUI_FLOW_STATUS_ERROR` |  |

### hiyui_flow_run_state_t

| Value | Description |
|---|---|
| `HIYUI_FLOW_RUN_IDLE` = 0 |  |
| `HIYUI_FLOW_RUN_RUNNING` |  |
| `HIYUI_FLOW_RUN_FINISHED` |  |
| `HIYUI_FLOW_RUN_FAILED` |  |
| `HIYUI_FLOW_RUN_CANCELLED` |  |

### hiyui_flow_run_event_kind_t

| Value | Description |
|---|---|
| `HIYUI_FLOW_RUN_EVENT_STARTED` = 0 |  |
| `HIYUI_FLOW_RUN_EVENT_CONTAINER_DONE` |  |
| `HIYUI_FLOW_RUN_EVENT_CONTAINER_FAILED` |  |
| `HIYUI_FLOW_RUN_EVENT_FINISHED` |  |
| `HIYUI_FLOW_RUN_EVENT_CANCELLED` |  |
| `HIYUI_FLOW_RUN_EVENT_FAILED` |  |

## Type Aliases

### hiyui_workflow_t

```c
typedef struct hiyui_workflow_s hiyui_workflow_t
```

Workflow handle owned by the canvas; no release needed

### hiyui_flow_ctx_t

```c
typedef struct hiyui_flow_ctx_s hiyui_flow_ctx_t
```

Container event context, valid only while the callback dispatches synchronously

### hiyui_flow_container_t

```c
typedef struct hiyui_flow_container_s hiyui_flow_container_t
```

Unmounted container handle, used only for pre-mount port and event registration

### hiyui_flow_event_fn

```c
typedef void(HIYUI_CALL * hiyui_flow_event_fn) (hiyui_flow_ctx_t *ctx, void *user_data)
```

### hiyui_workflow_run_event_fn

```c
typedef void(HIYUI_CALL * hiyui_workflow_run_event_fn) (const hiyui_flow_run_event_t *event, void *user_data)
```

## Functions

### hiyui_register_node_type

```c
HIYUI_API hiyui_node_type_t HIYUI_CALL hiyui_register_node_type(const char *name, uint32_t color)
```

Registers or looks up a port type; registering an existing name returns the existing type

### hiyui_find_node_type

```c
HIYUI_API hiyui_node_type_t HIYUI_CALL hiyui_find_node_type(const char *name)
```

Finds a port type by name; id is 0 when not found

### hiyui_node_type_valid

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_node_type_valid(hiyui_node_type_t type)
```

Non-zero while the handle is valid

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

The string pointer is not copied; the caller keeps it alive

### hiyui_flow_value_to_int32

```c
HIYUI_API int32_t HIYUI_CALL hiyui_flow_value_to_int32(hiyui_flow_value_t value)
```

0 on type mismatch; Int32 and Double are interchangeable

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

NULL unless type is STRING

### hiyui_workflow_canvas_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_workflow_canvas_create(hiyui_widget_t *parent, const hiyui_workflow_canvas_props_t *props)
```

### hiyui_workflow_canvas_workflow

```c
HIYUI_API hiyui_workflow_t *HIYUI_CALL hiyui_workflow_canvas_workflow(hiyui_widget_t *canvas)
```

Workflow handle owned by the canvas; lives with the canvas

### hiyui_workflow_canvas_zoom

```c
HIYUI_API float HIYUI_CALL hiyui_workflow_canvas_zoom(hiyui_widget_t *canvas)
```

### hiyui_workflow_canvas_zoom_to

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_canvas_zoom_to(hiyui_widget_t *canvas, float factor, hiyui_point_t center)
```

Zooms keeping center fixed, in canvas-local physical pixels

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

Appends an input port; must be called before hiyui_flow_container_init

### hiyui_flow_container_output

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_output(hiyui_flow_container_t *container, const char *name, hiyui_node_type_t type)
```

Appends an output port; must be called before hiyui_flow_container_init

### hiyui_flow_container_on_start

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_on_start(hiyui_flow_container_t *container, hiyui_flow_event_fn handler, void *user_data)
```

Binds the start event, fired at most once per run for start containers; must be called before init

### hiyui_flow_container_on_execute

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_on_execute(hiyui_flow_container_t *container, hiyui_flow_event_fn handler, void *user_data)
```

Binds the execute event fired after all wired inputs arrive; must be called before init

### hiyui_flow_container_init

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_flow_container_init(hiyui_flow_container_t *container, hiyui_widget_t *canvas)
```

Mounts onto the canvas; the handle is consumed either way and the container widget is returned on success

### hiyui_flow_container_mount

```c
HIYUI_API void HIYUI_CALL hiyui_flow_container_mount(hiyui_widget_t *container, hiyui_widget_t *child)
```

Moves a mounted child widget into the container content area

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

Moves to a canvas world coordinate

### hiyui_workflow_connect

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_connect(hiyui_workflow_t *workflow, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

Creates a wire from an output port to an input port; succeeds when the types match, the input port is free and the ends belong to different containers

### hiyui_workflow_disconnect

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_disconnect(hiyui_workflow_t *workflow, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

Removes a wire; the endpoints must match the connect call

### hiyui_workflow_connected

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_connected(hiyui_workflow_t *workflow, const hiyui_flow_endpoint_t *from, const hiyui_flow_endpoint_t *to)
```

Whether the two endpoints are already wired

### hiyui_workflow_add_start

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_add_start(hiyui_workflow_t *workflow, hiyui_widget_t *container)
```

Appends a start container; duplicates are ignored

### hiyui_workflow_run

```c
HIYUI_API hiyui_bool_t HIYUI_CALL hiyui_workflow_run(hiyui_workflow_t *workflow)
```

Starts a stepping run; 0 when there is no start container or the wires contain a cycle

### hiyui_workflow_cancel

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_cancel(hiyui_workflow_t *workflow)
```

Cancels the run; queued containers return to idle

### hiyui_workflow_state

```c
HIYUI_API hiyui_flow_run_state_t HIYUI_CALL hiyui_workflow_state(hiyui_workflow_t *workflow)
```

### hiyui_workflow_failure_reason

```c
HIYUI_API const char *HIYUI_CALL hiyui_workflow_failure_reason(hiyui_workflow_t *workflow)
```

Reason of the latest failure, or NULL when none

### hiyui_workflow_on_run_event

```c
HIYUI_API void HIYUI_CALL hiyui_workflow_on_run_event(hiyui_workflow_t *workflow, hiyui_workflow_run_event_fn handler, void *user_data)
```

Binds a run event callback; repeated binds are appended

### hiyui_flow_ctx_input_type

```c
HIYUI_API hiyui_flow_value_type_t HIYUI_CALL hiyui_flow_ctx_input_type(hiyui_flow_ctx_t *ctx, int index)
```

Reads the kind of the input arrived in this run; NONE when not yet arrived

### hiyui_flow_ctx_input_int32

```c
HIYUI_API int32_t HIYUI_CALL hiyui_flow_ctx_input_int32(hiyui_flow_ctx_t *ctx, int index)
```

Reads an integer input; 0 when not arrived or on type mismatch, Int32 and Double interchangeable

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

Two-call string read: returns the required byte count including NUL, 0 when not arrived or not a string; buffer may be NULL, and an insufficient capacity greater than 0 writes an empty string

### hiyui_flow_ctx_input_type_by_name

```c
HIYUI_API hiyui_flow_value_type_t HIYUI_CALL hiyui_flow_ctx_input_type_by_name(hiyui_flow_ctx_t *ctx, const char *name)
```

Reads an input kind by port name; duplicates resolve to the first, NONE when not found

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

Writes an output value propagated along wires after the event returns; strings are copied immediately

### hiyui_flow_ctx_fail

```c
HIYUI_API void HIYUI_CALL hiyui_flow_ctx_fail(hiyui_flow_ctx_t *ctx, const char *reason)
```

Marks a failure and aborts the run
