---
title: Video 视频播放
---

## Video

播放本地或网络视频，支持声音、暂停、停止和进度跳转。

需要 `HIYUI_ENABLE_FFMPEG=ON`、桌面 SDL 后端和 FFmpeg 6 或更新版本的 LGPL 动态库。能播放哪些格式和网络协议取决于所用的 FFmpeg。FFmpeg 的获取与部署见 [C++ 画廊 · 视频播放](/build/cpp-gallery#视频播放)。

### 头文件

```cpp
#include <hiyui/widget/video.h>
```

### 最小示例

```cpp
Video video({.src = "example.mp4", .height = 320});
video.init(parent);
video.play();
```

路径使用 UTF-8。组件没有自带控制条，可以用 `Button`、`Slider` 组合。

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `src` | `const char *` | `nullptr` | 文件路径或网络地址，构造时复制；空值表示没有视频 |
| `width` | `int` | `HIYUI_AUTO` | 逻辑像素；`HIYUI_AUTO` 填满父容器宽度 |
| `height` | `int` | `HIYUI_AUTO` | 逻辑像素；`HIYUI_AUTO` 填满父容器高度 |
| `fit` | `ImageFit` | `ImageFit::Contain` | 画面缩放方式 |
| `autoplay` | `bool` | `false` | 加载后自动播放；`false` 时显示第一帧并暂停 |
| `loop` | `bool` | `false` | 播完从头开始；直播无效 |
| `muted` | `bool` | `false` | 静音，不改变音量值 |
| `volume` | `int` | `100` | 音量 `0`–`100` |
| `ioTimeoutMs` | `int` | `10000` | 打开、跳转或等待数据的超时毫秒数；不大于 `0` 时为 `10000` |
| `reconnectAttempts` | `int` | `0` | 网络中断后最多重连几次；`0` 不重连 |
| `reconnectDelayMs` | `int` | `1000` | 每次重连前等待的毫秒数；不大于 `0` 时为 `1000` |

哨兵值见 [常量与哨兵值](/core/constants)。

### 运行时方法表

| 方法 | 返回 | 说明 |
|---|---|---|
| `src(source)` | `Video &` | 换一个视频；按 `autoplay` 决定是否播放；空值清空 |
| `play()` | `Video &` | 播放或继续；停止、结束、出错后从头重新打开 |
| `pause()` | `Video &` | 暂停，保留画面 |
| `stop()` | `Video &` | 停止并清空画面；保留视频地址，再次播放从头开始 |
| `seek(positionMs)` | `Video &` | 跳到指定毫秒，保持播放或暂停状态；不能跳转时无效 |
| `fit(value)` | `Video &` | 修改缩放方式 |
| `loop(value)` | `Video &` | 开关循环 |
| `muted(value)` | `Video &` | 开关静音 |
| `volume(value)` | `Video &` | 设置音量 `0`–`100` |
| `playbackState()` | `VideoPlaybackState` | 播放状态 |
| `positionMs()` | `int64_t` | 当前位置，毫秒；未加载时为 `0` |
| `durationMs()` | `int64_t` | 总时长，毫秒；未知时为 `HIYUI_VIDEO_TIME_UNKNOWN` |
| `seekable()` | `bool` | 能否跳转 |
| `errorMessage()` | `std::string` | 错误信息；没有错误时为空 |
| `statistics()` | `VideoStatistics` | 解码统计 |
| `onStateChanged(callback, handle)` | `Video &` | 状态变化，回调参数 `VideoPlaybackState`，也可不带参数 |
| `onPositionChanged(callback, handle)` | `Video &` | 播放进度，约每 100 毫秒一次，回调参数为毫秒 `int64_t` |
| `onError(callback, handle)` | `Video &` | 出错，回调参数 `const std::string &` |

加载、播放和跳转都是异步的。所有方法和回调都在 UI 线程执行。

挂载前可以设置地址、属性，也可以调用 `play()`、`pause()`、`stop()`；`seek()` 要等视频加载后才有效。

传入 `EventHandle *` 后可调用 `off()` 解绑。组件删除时自动解绑。

### 播放状态

| `VideoPlaybackState` 值 | 说明 |
|---|---|
| `Empty` | 没有视频 |
| `Loading` | 正在打开 |
| `Paused` | 已暂停 |
| `Playing` | 正在播放 |
| `Stopped` | 已停止 |
| `Ended` | 已播完 |
| `Error` | 出错，原因见 `errorMessage()` |
| `Reconnecting` | 网络中断，正在重连 |

隐藏或禁用组件不会暂停播放。需要停止声音时调用 `pause()` 或 `stop()`。

### 画面缩放

| `ImageFit` 值 | 说明 |
|---|---|
| `Default` | 原始尺寸，左上角对齐 |
| `Center` | 原始尺寸，居中 |
| `Stretch` | 拉伸填满 |
| `Contain` | 保持比例，完整显示，居中 |
| `Cover` | 保持比例，填满后裁掉多余部分 |
| `Tile` | 平铺 |

空白区域显示组件背景，默认为黑色。

### 进阶用法

播放按钮。用 `Ref` 保存视频，视频被删除后按钮不再生效：

```cpp
Ref<Video> player(video);
Button({.text = "播放"}).init(parent).onClick([player] {
  if (player) player->play();
});
```

显示错误信息：

```cpp
Ref<Label> errorText;
Label().init(parent).ref(errorText).textColor(ThemeRole::Danger);
video.onError([errorText](const std::string &message) {
  if (errorText) errorText->text(message);
});
```

进度条：只有在 `seekable()` 为 `true` 且 `durationMs()` 大于 `0` 时才能按比例拖动。直播和未知时长的视频不能计算百分比。连续多次 `seek()` 时只执行最后一次。

### 网络重连

设置 `reconnectAttempts` 后，网络中断时自动重连：

```cpp
Video stream({.src = "https://example.com/live.ts",
              .autoplay = true,
              .reconnectAttempts = 3,
              .reconnectDelayMs = 1000});
stream.init(parent);
```

| 规则 | 说明 |
|---|---|
| 支持的协议 | HTTP(S)、RTSP(S)、RTMP(S)、TCP、UDP、RTP、SRT、RIST |
| 次数计算 | 每次中断单独计数；首次连接不算；恢复播放后重新计数 |
| 重连期间 | 状态为 `Reconnecting`，保留最后一帧；可以调用 `pause()`，恢复后保持暂停 |
| 恢复位置 | 可跳转的视频回到中断位置；直播重新接入 |
| 放弃重连 | 次数用完或遇到无法恢复的错误时，状态变为 `Error` 并触发 `onError` |
| 取消重连 | 调用 `stop()`、更换或清空视频、删除组件 |

开启重连后，时长未知的直播流结束会按断线处理并尝试重连。

### 硬件解码

满足以下条件时使用 D3D11VA 硬件解码，否则使用软件解码：

- Windows，桌面 SDL 后端
- `HIYUI_VIDEO_HARDWARE=ON`（默认）
- `HIYUI_RENDER_BACKEND=SW`
- 显卡和 FFmpeg 支持当前视频编码

实际使用的解码方式可通过 `statistics().decoder` 查看。

### 播放统计

`statistics()` 的计数在一次播放中累计。跳转和重连不清零；停止或重新打开视频时清零。

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `decoder` | `VideoDecoder` | `VideoDecoder::None` | 解码方式 |
| `width`、`height` | `int` | `0` | 最近一帧的像素尺寸 |
| `decodedFrames` | `uint64_t` | `0` | 已解码帧数 |
| `droppedFrames` | `uint64_t` | `0` | 因解码太慢跳过的帧数 |
| `gpuFrames` | `uint64_t` | `0` | 直接交给 GPU 显示的帧数 |
| `readbackCount` | `uint64_t` | `0` | 从显存复制回内存的次数 |
| `decodeTimeUs` | `uint64_t` | `0` | 解码累计耗时，微秒 |
| `conversionTimeUs` | `uint64_t` | `0` | 像素转换累计耗时，微秒 |

| `VideoDecoder` 值 | 说明 |
|---|---|
| `None` | 还没有解码出画面 |
| `Software` | 软件解码 |
| `D3D11` | D3D11VA 硬件解码 |

`gpuFrames` 不是实际显示帧率；两个耗时字段不包含 GPU 执行时间。

### 注意事项

:::warning
- 父组件删除时停止播放。`clean()` 也会停止播放，之后调用 `play()` 重新加载。
- 不支持摄像头、指定解码器和播放器插件。
:::

视频自动测试见 [C++ 画廊 · 视频自动测试](/build/cpp-gallery#视频自动测试)。

## 相关页面

- [编译参数](/build/options)
- [Container 与 Ref](/core/container-ref)
- [事件](/core/event-system)
