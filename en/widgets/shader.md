---
title: Shader
---

# Shader

## ShaderSurface

Generate frames per frame using fragment shaders. Runs GLSL on the GPU when available, otherwise runs a C++ implementation.

### Minimal Example

```cpp
ShaderSurface surface({.width = 240, .height = 240, .fps = 60});
surface.init(parent).source(kFrag);
```

`kFrag` is a GLSL source string that must remain valid during component use.

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | Width; `HIYUI_AUTO` determined by layout |
| `height` | `int` | `HIYUI_AUTO` | Height; `HIYUI_AUTO` determined by layout |
| `scale` | `float` | `1.0` | Render resolution ratio; less than `1` reduces resolution then upscales |
| `fps` | `int` | `60` | Frame rate |
| `running` | `bool` | `true` | Whether to play immediately after creation |

See [Constants and Sentinel Values](/en/core/constants) for sentinel values.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `source(const char *glsl)` | `ShaderSurface &` | Set GLSL source, replacing the previous shader; `nullptr` clears |
| `shader(std::unique_ptr<FragmentShader>)` | `ShaderSurface &` | Set C++ shader; component takes ownership |
| `start()`、`stop()` | `ShaderSurface &` | Start, stop playback |
| `running(bool on)` | `ShaderSurface &` | `true` starts, `false` stops |

No shader is drawn if not set.

## GLSL Writing

Do not write `#version`; the library adds it automatically per platform. If `#version` is present, it is used as-is.

| Name | Type | Description |
| --- | --- | --- |
| `uResolution` | `vec2` | Frame size in pixels |
| `uTime` | `float` | Cumulative time in seconds |
| `uMouse` | `vec2` | Mouse position in pixels; `0` when no interaction |
| `fragColor` | `out vec4` | Output color |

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

Implement shaders in C++; displays even without GPU.

```cpp
class MyShader : public FragmentShader {
  void render(uint8_t *pixels, int w, int h, const ShaderUniforms &u) override;
  std::unique_ptr<FragmentShader> clone() const override;
  const char *fragmentSource() const override { return kFrag; }   // optional
};
```

| Method | Description |
| --- | --- |
| `render(pixels, w, h, u)` | Must implement. Write pixels to buffer; 4 bytes per pixel in B, G, R, A order |
| `clone()` | Must implement. Return a copy |
| `fragmentSource()` | Optional. Return GLSL source; GPU runs GLSL if available, otherwise calls `render()` |

| `ShaderUniforms` Field | Description |
| --- | --- |
| `resolutionW`、`resolutionH` | Buffer size in pixels |
| `time` | Cumulative time in seconds |
| `mouseX`、`mouseY` | Mouse position in pixels; `0` when no interaction |

`source(glsl)` internally uses `GlslShader`, which has only GLSL without C++ implementation.

## When to Use GPU

| Setup | With GPU | Without GPU |
| --- | --- | --- |
| `source(glsl)` | Run GLSL | No content displayed |
| `shader(...)`，implements `fragmentSource()` | Run GLSL | Call `render()` |
| `shader(...)`，no `fragmentSource()` | Call `render()` | Call `render()` |

| Platform | GPU Available When |
| --- | --- |
| Desktop SDL | Available by default |
| Android | Render backend is `OPENGLES` |
| Browser | Render backend is `WEBGL` |
| Other | Not available |

:::warning
`source(glsl)` displays no content in environments without GPU. For display on all platforms, inherit `FragmentShader` and implement `render()`.
:::

Full signatures at [ShaderSurface](/en/api-reference/shader/shadersurface) and [FragmentShader](/en/api-reference/shader/fragmentshader).

## Related Pages

- [Custom Drawing](/en/widgets/custom-drawing)
- [Build Options · Render Backend](/en/build/options#render-backend)
