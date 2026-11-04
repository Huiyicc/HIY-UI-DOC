---
title: SDK 打包与接入
---

# SDK 打包与接入

不想从源码编译时，使用预编译 SDK。

## 选哪个包

| 包 | 内容 | 用于 |
| --- | --- | --- |
| `cpp-sdk` | C++ 静态库、头文件、CMake 包 | C++ 应用 |
| `c-sdk` | C 动态库、C 头文件、CMake 包 | C 应用、其他语言绑定 |
| `runtime` | 只有 C 动态库 | 随应用发布 |

桌面 SDK 支持 Windows（MSVC 兼容工具链）、Linux、macOS。Android、FBDEV、浏览器从源码构建。

C 头文件和运行库必须来自同一次构建。版本号相同的两份运行库不一定能互换。

## 接入 C++ SDK

```cmake
cmake_minimum_required(VERSION 3.20)
project(my_app LANGUAGES C CXX)

if(NOT MSVC)
  enable_language(ASM)
endif()
find_package(hiyui CONFIG REQUIRED)
add_executable(my_app main.cpp)
hiyui_setup_application(my_app)
hiyui_install_application(my_app)
```

`main.cpp` 可以用 [快速开始](/guide/quick-start#第一个窗口) 的代码。配置时把 `CMAKE_PREFIX_PATH` 指向解压后的 SDK 目录（包含 `manifest.json` 的那一层），使用绝对路径。

`hiyui_setup_application()` 负责链接库、检查编译器和 CRT 是否与 SDK 一致、处理图标。不一致时配置阶段报错。

### 用模板生成工程

```bash
python <cpp-sdk>/tools/create_application.py my_app --sdk <cpp-sdk> --config Release
cd my_app
cmake --preset hiyui
cmake --build --preset hiyui
cmake --install build --config Release --component desktop_app --prefix dist
```

| 平台 | 安装位置 |
| --- | --- |
| Windows、Linux | 程序在 `dist/bin`，许可证在 `dist/share/desktop_app/hiyui` |
| macOS | `dist/desktop_app.app`，许可证在 `Contents/Resources/hiyui` |

## 接入 C SDK

```cmake
cmake_minimum_required(VERSION 3.20)
project(my_c_app LANGUAGES C)

find_package(hiyui-c CONFIG REQUIRED)
add_executable(my_c_app main.c)
target_link_libraries(my_c_app PRIVATE hiyui::c)

if(WIN32)
  add_custom_command(TARGET my_c_app POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E copy_if_different
      "$<TARGET_FILE:hiyui::c>" "$<TARGET_FILE_DIR:my_c_app>"
    VERBATIM)
endif()
```

```bash
cmake -S . -B build -DCMAKE_PREFIX_PATH="/absolute/path/to/c-sdk" -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

`test/package_consumer_c` 是一个完整的接入示例，会检查运行库的版本和接口是否与 SDK 一致。

## 发布运行库

把 `runtime` 包解压到应用目录，保留 `manifest.json` 和 `share/hiyui` 下的文件。

| 平台 | 运行库位置 | 要求 |
| --- | --- | --- |
| Windows | `bin` | `hiyui-c.dll` 与程序放在同一目录 |
| Linux | `lib` | 程序在 `bin` 时设置 `INSTALL_RPATH` 为 `$ORIGIN/../lib` |
| macOS | `lib` | 程序在 `bin` 时设置 `INSTALL_RPATH` 为 `@loader_path/../lib` |

实际库文件名见 `manifest.json` 的 `runtime_library`。启用 FFmpeg 等功能时，还需要另外发布对应的动态库和许可证。

## 自己打包 SDK

在仓库根目录执行，需要 Python 3.9 或更高版本和 [编译环境](/build/#环境)。

C SDK 和 Runtime：

```bash
cmake -S . -B build/sdk-c -C cmake-local/profiles/desktop-c-sdk.cmake
cmake --build build/sdk-c --config Release --target hiyui-c
cmake --install build/sdk-c --config Release --component hiyui-c-runtime --prefix build/stage-c
cmake --install build/sdk-c --config Release --component hiyui-c-development --prefix build/stage-c
python scripts/package_sdk.py --prefix build/stage-c --out build/packages --kind c-sdk
python scripts/package_sdk.py --prefix build/stage-c --out build/packages --kind runtime
```

C++ SDK：

```bash
cmake -S . -B build/sdk-cpp -C cmake-local/profiles/desktop-cpp-sdk.cmake
cmake --build build/sdk-cpp --config Release
cmake --install build/sdk-cpp --config Release --prefix build/stage-cpp
python scripts/package_sdk.py --prefix build/stage-cpp --out build/packages --kind cpp-sdk
```

每个包输出一个 ZIP 和同名 `.sha256` 文件。`--out` 必须在安装目录之外。

### 预设配置

| 选项 | C SDK | C++ SDK |
| --- | --- | --- |
| `HIYUI_BACKEND` | `SDL` | `SDL` |
| `HIYUI_RENDER_BACKEND` | `SW` | `SW` |
| `HIYUI_ENABLE_XML_LAYOUT` | `ON` | `ON` |
| `HIYUI_USE_HARFBUZZ` | `OFF` | `OFF` |
| `HIYUI_ENABLE_FFMPEG` | `OFF` | `OFF` |
| `HIYUI_ICON_FULL_FONT` | `ON` | `OFF` |

首次配置时可用 `-D` 覆盖。已有构建目录会沿用之前的值。不同功能组合请使用不同的安装目录。

Debug 包：配置时加 `-DCMAKE_BUILD_TYPE=Debug`（多配置生成器用 `-DCMAKE_CONFIGURATION_TYPES=Debug`），构建、安装、打包都改为 `--config Debug`。

### manifest.json

| 字段 | 内容 |
| --- | --- |
| `version`、`configuration`、`platform` | 版本、构建类型、系统和架构 |
| `features` | 启用的功能 |
| `interface` | 接口状态和头文件指纹；C 包还有 ABI 版本和导出函数 |
| `family_id` | 运行库与开发文件是否来自同一次构建 |
| `build_id` | 区分不同产物 |
| `files` | 包内文件的路径、大小和 SHA-256 |
| `validation` | 普通打包为 `unverified` |

## 正式发布

正式发布使用验收脚本，要求源码和子模块没有未提交的改动，并有可用的桌面会话。

```bash
python scripts/release_sdk.py --work ../hiyui-cpp-release-validation
```

自动验收通过后输出 `Automated validation passed`，并生成 `results/manual-acceptance.json`。按其中的步骤手动验证模板应用和 QR 示例，填写结果。

打 `v<版本号>` tag 后生成发行目录：

```bash
python scripts/package_release.py --out ../hiyui-cpp-release \
  --validation ../hiyui-cpp-release-validation/results/validation.json
```

`--work` 和 `--out` 都必须是仓库外尚不存在的目录。

C++ SDK 的消费测试在 `test/package_consumer`，包含内置图标、自定义图标、完整图标字体和直接链接四个程序。

## 相关页面

- [编译总览](/build/)
- [编译参数](/build/options)
- [原生 LVGL 互操作](/languages/native-lvgl)
