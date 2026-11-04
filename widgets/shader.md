---
title: 着色器
---

# 着色器

## ShaderSurface

用片段着色器逐帧生成画面。有 GPU 时在 GPU 运行 GLSL，没有时运行 C++ 实现。

### 最小示例

```cpp
ShaderSurface surface({.width = 240, .height = 240, .fps = 60});
surface.init(parent).source(kFrag);
```

`kFrag` 是 GLSL 源码字符串，须在组件使用期间保持有效。

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | 宽度；`HIYUI_AUTO` 由布局决定 |
| `height` | `int` | `HIYUI_AUTO` | 高度；`HIYUI_AUTO` 由布局决定 |
| `scale` | `float` | `1.0` | 渲染分辨率比例；小于 `1` 时降低分辨率再放大 |
| `fps` | `int` | `60` | 帧率 |
| `running` | `bool` | `true` | 创建后是否立即播放 |

哨兵值见 [常量与哨兵值](/core/constants)。

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `source(const char *glsl)` | `ShaderSurface &` | 设置 GLSL 源码，替换原着色器；`nullptr` 清除 |
| `shader(std::unique_ptr<FragmentShader>)` | `ShaderSurface &` | 设置 C++ 着色器，组件接管所有权 |
| `start()`、`stop()` | `ShaderSurface &` | 开始、停止播放 |
| `running(bool on)` | `ShaderSurface &` | `true` 开始，`false` 停止 |

没有设置着色器时不绘制。

## GLSL 写法

不写 `#version`，库按平台自动补上。写了 `#version` 时原样使用。

| 名称 | 类型 | 说明 |
| --- | --- | --- |
| `uResolution` | `vec2` | 画面尺寸，像素 |
| `uTime` | `float` | 累计时间，秒 |
| `uMouse` | `vec2` | 鼠标位置，像素；未交互时为 `0` |
| `fragColor` | `out vec4` | 输出颜色 |

```glsl
uniform vec2 uResolution;
uniform float uTime;
out vec4 fragColor;

void main() {
  vec2 uv = gl_FragCoord.xy / uResolution;
  fragColor = vec4(uv, 0.5 + 0.5 * sin(uTime), 1.0);
}
```

## FragmentShader

用 C++ 实现着色器，没有 GPU 时也能显示。

```cpp
class MyShader : public FragmentShader {
  void render(uint8_t *pixels, int w, int h, const ShaderUniforms &u) override;
  std::unique_ptr<FragmentShader> clone() const override;
  const char *fragmentSource() const override { return kFrag; }   // 可选
};
```

| 方法 | 说明 |
| --- | --- |
| `render(pixels, w, h, u)` | 必须实现。逐像素写入缓冲，每像素 4 字节，顺序为 B、G、R、A |
| `clone()` | 必须实现。返回一份副本 |
| `fragmentSource()` | 可选。返回 GLSL 源码后，有 GPU 时运行 GLSL，否则调用 `render()` |

| `ShaderUniforms` 字段 | 说明 |
| --- | --- |
| `resolutionW`、`resolutionH` | 缓冲尺寸，像素 |
| `time` | 累计时间，秒 |
| `mouseX`、`mouseY` | 鼠标位置，像素；未交互时为 `0` |

`source(glsl)` 内部使用 `GlslShader`，它只有 GLSL，没有 C++ 实现。

## 什么时候用 GPU

| 设置方式 | 有 GPU | 没有 GPU |
| --- | --- | --- |
| `source(glsl)` | 运行 GLSL | 不显示内容 |
| `shader(...)`，实现了 `fragmentSource()` | 运行 GLSL | 调用 `render()` |
| `shader(...)`，没有 `fragmentSource()` | 调用 `render()` | 调用 `render()` |

| 平台 | GPU 可用条件 |
| --- | --- |
| 桌面 SDL | 默认可用 |
| Android | 渲染后端为 `OPENGLES` |
| 浏览器 | 渲染后端为 `WEBGL` |
| 其他 | 不可用 |

:::warning
`source(glsl)` 在没有 GPU 的环境中不显示内容。需要所有平台都能显示时，继承 `FragmentShader` 并实现 `render()`。
:::

完整签名见 [ShaderSurface](/api-reference/shader/shadersurface) 与 [FragmentShader](/api-reference/shader/fragmentshader)。

## 相关页面

- [自绘组件](/widgets/custom-drawing)
- [编译参数 · 渲染后端](/build/options#渲染后端)
