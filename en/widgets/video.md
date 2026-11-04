---
title: Video Playback
---

## Video

Play local or network video with sound, pause, stop, and seek support.

Requires `HIYUI_ENABLE_FFMPEG=ON`, desktop SDL backend, and FFmpeg 6 or newer LGPL dynamic library. Supported formats and protocols depend on the FFmpeg version used. For FFmpeg setup, see [C++ Gallery · Video Playback](/en/build/cpp-gallery#video-playback).

### Header File

```cpp
#include <hiyui/widget/video.h>
```

### Minimal Example

```cpp
Video video({.src = "example.mp4", .height = 320});
video.init(parent);
video.play();
```

Paths use UTF-8. The component has no built-in controls; combine with `Button` and `Slider`.

### Props

| Field | Type | Default | Description |
|---|---|---|---|
| `src` | `const char *` | `nullptr` | File path or network address, copied at construction; empty means no video |
| `width` | `int` | `HIYUI_AUTO` | Logical pixels; `HIYUI_AUTO` fills parent width |
| `height` | `int` | `HIYUI_AUTO` | Logical pixels; `HIYUI_AUTO` fills parent height |
| `fit` | `ImageFit` | `ImageFit::Contain` | Frame scaling mode |
| `autoplay` | `bool` | `false` | Play automatically after loading; `false` shows first frame and pauses |
| `loop` | `bool` | `false` | Loop from start after finish; invalid for streams |
| `muted` | `bool` | `false` | Mute; does not change volume value |
| `volume` | `int` | `100` | Volume `0`–`100` |
| `ioTimeoutMs` | `int` | `10000` | Timeout in milliseconds for opening, seeking, or waiting for data; if not greater than `0`, defaults to `10000` |
| `reconnectAttempts` | `int` | `0` | Max reconnect attempts after network interruption; `0` does not reconnect |
| `reconnectDelayMs` | `int` | `1000` | Wait milliseconds before each reconnect; if not greater than `0`, defaults to `1000` |

See [Constants and Sentinel Values](/en/core/constants) for sentinel values.

### Methods

| Method | Returns | Description |
|---|---|---|
| `src(source)` | `Video &` | Switch video; decides whether to play per `autoplay`; empty clears |
| `play()` | `Video &` | Play or resume; restarts from beginning after stop, end, or error |
| `pause()` | `Video &` | Pause, retain frame |
| `stop()` | `Video &` | Stop and clear frame; retains source, next play starts from beginning |
| `seek(positionMs)` | `Video &` | Seek to millisecond position, maintaining play or pause state; invalid if unseekable |
| `fit(value)` | `Video &` | Change scaling mode |
| `loop(value)` | `Video &` | Toggle loop |
| `muted(value)` | `Video &` | Toggle mute |
| `volume(value)` | `Video &` | Set volume `0`–`100` |
| `playbackState()` | `VideoPlaybackState` | Playback state |
| `positionMs()` | `int64_t` | Current position in milliseconds; `0` when not loaded |
| `durationMs()` | `int64_t` | Total duration in milliseconds; `HIYUI_VIDEO_TIME_UNKNOWN` when unknown |
| `seekable()` | `bool` | Can seek |
| `errorMessage()` | `std::string` | Error message; empty when no error |
| `statistics()` | `VideoStatistics` | Decode statistics |
| `onStateChanged(callback, handle)` | `Video &` | State change; callback parameter `VideoPlaybackState`, or no parameter |
| `onPositionChanged(callback, handle)` | `Video &` | Playback progress, approximately every 100 ms; callback parameter milliseconds `int64_t` |
| `onError(callback, handle)` | `Video &` | Error; callback parameter `const std::string &` |

Loading, playback, and seeking are asynchronous. All methods and callbacks run on the UI thread.

Source and properties can be set before mounting, and `play()`、`pause()`、`stop()` can be called; `seek()` is valid after video loads.

Pass `EventHandle *` to call `off()` to unbind later. Automatically unbound when component is deleted.

### Playback State

| `VideoPlaybackState` Value | Description |
|---|---|
| `Empty` | No video |
| `Loading` | Opening |
| `Paused` | Paused |
| `Playing` | Playing |
| `Stopped` | Stopped |
| `Ended` | Finished |
| `Error` | Error; see `errorMessage()` for reason |
| `Reconnecting` | Network interrupted, reconnecting |

Hiding or disabling the component does not pause playback. Call `pause()` or `stop()` to stop sound.

### Frame Scaling

| `ImageFit` Value | Description |
|---|---|
| `Default` | Original size, top-left aligned |
| `Center` | Original size, centered |
| `Stretch` | Stretch to fill |
| `Contain` | Maintain ratio, fully displayed, centered |
| `Cover` | Maintain ratio, fill and crop excess |
| `Tile` | Tile |

Blank areas show component background, default black.

### Advanced Usage

Play button. Use `Ref` to save video; button becomes inactive after video is deleted:

```cpp
Ref<Video> player(video);
Button({.text = "Play"}).init(parent).onClick([player] {
  if (player) player->play();
});
```

Display error message:

```cpp
Ref<Label> errorText;
Label().init(parent).ref(errorText).textColor(ThemeRole::Danger);
video.onError([errorText](const std::string &message) {
  if (errorText) errorText->text(message);
});
```

Progress bar: proportional dragging works only when `seekable()` is `true` and `durationMs()` is greater than `0`. Streams and videos with unknown duration cannot calculate percentage. Multiple consecutive `seek()` calls execute only the last one.

### Network Reconnection

After setting `reconnectAttempts`, reconnect automatically on network interruption:

```cpp
Video stream({.src = "https://example.com/live.ts",
              .autoplay = true,
              .reconnectAttempts = 3,
              .reconnectDelayMs = 1000});
stream.init(parent);
```

| Rule | Description |
|---|---|
| Supported protocols | HTTP(S), RTSP(S), RTMP(S), TCP, UDP, RTP, SRT, RIST |
| Attempt counting | Each interruption counts separately; initial connection does not count; resets after resuming playback |
| During reconnect | State is `Reconnecting`, last frame retained; can call `pause()`, resuming maintains pause |
| Resume position | Seekable video returns to interruption position; streams rejoin |
| Give up | When attempts exhausted or unrecoverable error occurs, state changes to `Error` and triggers `onError` |
| Cancel reconnect | Call `stop()`, change or clear video, delete component |

With reconnection enabled, streams with unknown duration ending are treated as disconnection and reconnection is attempted.

### Hardware Decoding

Satisfies all conditions to use D3D11VA hardware decoding, otherwise uses software decoding:

- Windows, desktop SDL backend
- `HIYUI_VIDEO_HARDWARE=ON` (default)
- `HIYUI_RENDER_BACKEND=SW`
- GPU and FFmpeg support current video codec

Check `statistics().decoder` to see actual decoding method used.

### Playback Statistics

`statistics()` counts in one playback. Seeking and reconnection do not reset; stopping or reopening video resets.

| Field | Type | Default | Description |
|---|---|---|---|
| `decoder` | `VideoDecoder` | `VideoDecoder::None` | Decoding method |
| `width`、`height` | `int` | `0` | Physical pixel size of last frame |
| `decodedFrames` | `uint64_t` | `0` | Decoded frame count |
| `droppedFrames` | `uint64_t` | `0` | Frames skipped due to slow decoding |
| `gpuFrames` | `uint64_t` | `0` | Frames delivered directly to GPU |
| `readbackCount` | `uint64_t` | `0` | Times data copied from VRAM to RAM |
| `decodeTimeUs` | `uint64_t` | `0` | Decode cumulative time in microseconds |
| `conversionTimeUs` | `uint64_t` | `0` | Pixel conversion cumulative time in microseconds |

| `VideoDecoder` Value | Description |
|---|---|
| `None` | Not yet decoded |
| `Software` | Software decoding |
| `D3D11` | D3D11VA hardware decoding |

`gpuFrames` is not actual display frame rate; time fields do not include GPU execution time.

### Notes

:::warning
- Playback stops when parent component is deleted. `clean()` also stops playback; calling `play()` afterward reloads.
- Camera, specific decoders, and player plugins are not supported.
:::

Video auto-testing is covered in [C++ Gallery · Video Auto-Testing](/en/build/cpp-gallery#video-auto-testing).


## Related Pages

- [Build Options](/en/build/options)
- [Container and Ref](/en/core/container-ref)
- [Events](/en/core/event-system)
