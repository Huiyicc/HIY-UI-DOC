---
title: SDK Packaging and Integration
---

# SDK Packaging and Integration

Use precompiled SDKs instead of building from source.

## Choosing a Package

| Package | Contents | For |
| --- | --- | --- |
| `cpp-sdk` | C++ static library, headers, CMake package | C++ applications |
| `c-sdk` | C dynamic library, C headers, CMake package | C applications, other language bindings |
| `runtime` | C dynamic library only | Shipping with applications |

Desktop SDKs support Windows (MSVC-compatible toolchains), Linux, macOS. Android, FBDEV, and browsers must be built from source.

C headers and runtime libraries must come from the same build. Two runtime libraries with identical version numbers are not necessarily interchangeable.

## Integrating C++ SDK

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

`main.cpp` can use code from [Quick Start](/en/guide/quick-start#your-first-window). During configuration, point `CMAKE_PREFIX_PATH` to the extracted SDK directory (the layer containing `manifest.json`), using an absolute path.

`hiyui_setup_application()` links libraries, verifies compiler and CRT match the SDK, and handles icons. Configuration fails if there is a mismatch.

### Using the Project Template

```bash
python <cpp-sdk>/tools/create_application.py my_app --sdk <cpp-sdk> --config Release
cd my_app
cmake --preset hiyui
cmake --build --preset hiyui
cmake --install build --config Release --component desktop_app --prefix dist
```

| Platform | Installation Location |
| --- | --- |
| Windows, Linux | Executable in `dist/bin`, licenses in `dist/share/desktop_app/hiyui` |
| macOS | `dist/desktop_app.app`, licenses in `Contents/Resources/hiyui` |

## Integrating C SDK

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

`test/package_consumer_c` is a complete integration example that verifies runtime library version and interface compatibility with the SDK.

## Distributing Runtime Libraries

Extract the `runtime` package into your application directory, preserving `manifest.json` and files under `share/hiyui`.

| Platform | Runtime Location | Requirement |
| --- | --- | --- |
| Windows | `bin` | `hiyui-c.dll` in the same directory as the executable |
| Linux | `lib` | When executable is in `bin`, set `INSTALL_RPATH` to `$ORIGIN/../lib` |
| macOS | `lib` | When executable is in `bin`, set `INSTALL_RPATH` to `@loader_path/../lib` |

The actual library filename is listed in `manifest.json` under `runtime_library`. When enabling FFmpeg or similar features, also distribute the corresponding dynamic libraries and licenses.

## Packaging SDKs Yourself

Run from the repository root. Requires Python 3.9 or later and the [build environment](/en/build/#environment).

C SDK and Runtime:

```bash
cmake -S . -B build/sdk-c -C cmake-local/profiles/desktop-c-sdk.cmake
cmake --build build/sdk-c --config Release --target hiyui-c
cmake --install build/sdk-c --config Release --component hiyui-c-runtime --prefix build/stage-c
cmake --install build/sdk-c --config Release --component hiyui-c-development --prefix build/stage-c
python scripts/package_sdk.py --prefix build/stage-c --out build/packages --kind c-sdk
python scripts/package_sdk.py --prefix build/stage-c --out build/packages --kind runtime
```

C++ SDK:

```bash
cmake -S . -B build/sdk-cpp -C cmake-local/profiles/desktop-cpp-sdk.cmake
cmake --build build/sdk-cpp --config Release
cmake --install build/sdk-cpp --config Release --prefix build/stage-cpp
python scripts/package_sdk.py --prefix build/stage-cpp --out build/packages --kind cpp-sdk
```

Each package outputs a ZIP and corresponding `.sha256` file. `--out` must be outside the installation directory.

### Preset Configuration

| Option | C SDK | C++ SDK |
| --- | --- | --- |
| `HIYUI_BACKEND` | `SDL` | `SDL` |
| `HIYUI_RENDER_BACKEND` | `SW` | `SW` |
| `HIYUI_ENABLE_XML_LAYOUT` | `ON` | `ON` |
| `HIYUI_USE_HARFBUZZ` | `OFF` | `OFF` |
| `HIYUI_ENABLE_FFMPEG` | `OFF` | `OFF` |
| `HIYUI_ICON_FULL_FONT` | `ON` | `OFF` |

Override with `-D` on first configuration. Existing build directories reuse previous values. For different feature combinations, use separate installation directories.

Debug packages: add `-DCMAKE_BUILD_TYPE=Debug` during configuration (multi-config generators use `-DCMAKE_CONFIGURATION_TYPES=Debug`), and change `--config` to `Debug` for build, install, and package steps.

### manifest.json

| Field | Content |
| --- | --- |
| `version`, `configuration`, `platform` | Version, build type, system, and architecture |
| `features` | Enabled features |
| `interface` | Interface status and header fingerprints; C packages also include ABI version and exported functions |
| `family_id` | Whether runtime and development files come from the same build |
| `build_id` | Distinguishes different artifacts |
| `files` | Paths, sizes, and SHA-256 hashes of package files |
| `validation` | `unverified` for standard packaging |

## Official Release

Official releases use the acceptance script, which requires clean source and submodules, and an available desktop session.

```bash
python scripts/release_sdk.py --work ../hiyui-cpp-release-validation
```

After automated validation passes, output shows `Automated validation passed` and generates `results/manual-acceptance.json`. Follow its steps to manually verify the template application and QR example, then fill in the results.

After tagging with `v<version>`, generate the release directory:

```bash
python scripts/package_release.py --out ../hiyui-cpp-release \
  --validation ../hiyui-cpp-release-validation/results/validation.json
```

Both `--work` and `--out` must be directories outside the repository that do not yet exist.

The C++ SDK consumer test is in `test/package_consumer`, which includes four programs: built-in icons, custom icons, full icon font, and direct linking.

## Related Pages

- [Build Overview](/en/build/)
- [Build Options](/en/build/options)
- [Native LVGL Interop](/en/languages/native-lvgl)
