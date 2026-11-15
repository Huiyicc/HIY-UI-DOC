---
title: "FlowContainerProps"
---

# FlowContainerProps <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/widget/workflow/flow_container.h>`

**命名空间：** `hiyui`

工作流容器的静态配置

尺寸与坐标为主题逻辑像素。

## 公开成员

### title

```cpp
const char * title
```

标题文本，构造时复制，空指针显示空标题

### header

```cpp
uint32_t header
```

标题栏颜色，HIYUI_DEFAULT 跟随主题主色

### bg

```cpp
uint32_t bg
```

盒体背景色，HIYUI_DEFAULT 跟随主题

### width

```cpp
int width
```

盒体宽度

### x

```cpp
int x
```

画布世界坐标 X

### y

```cpp
int y
```

画布世界坐标 Y
