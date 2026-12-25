# Build

> **Framework migration 2026-12-19 (supersedes the older text below where they differ).**
> `vulkan_font_engine` is its own submodule `framework/vulkan_font_engine`, passed to CMake as
> `FONT_ENGINE_DIR` (android/CMakeLists.txt). Link `vk_canvas_engine` + `vk_canvas_text`
> (`vk_canvas_core` is a deprecated alias). Text is `textOf(canvas)` (`text_compat.hh`); there is no
> `uiFont_`/`Font` and the `Canvas` constructor has no font argument. `uploadTextAtlas` is
> `vce::uploadTextAtlas(renderer, font)` and `draw()` bakes missing sizes itself; the host only
> re-arms one frame when `renderer_->takeTextAtlasBaked()`. The canvas shaders all come from
> `vk_canvas/shaders_src`; the font engine supplies only `text_*` and `glyph_*`. The full manual is
> `docs/manual/main.tex`.


## Toolchain (already installed on this machine)

| Tool | Version / path |
|---|---|
| Android SDK | `~/Android/Sdk` (platforms android-36, 37; build-tools 36.0.0, 37.0.0) |
| NDK | `29.0.14206865` (`~/Android/Sdk/ndk/29.0.14206865`) |
| CMake (Gradle's) | `3.22.1` (`~/Android/Sdk/cmake/3.22.1`) |
| AGP / Gradle | `9.2.0` / `9.5.0` wrapper, Groovy DSL |
| slangc | `/usr/bin/slangc` (found by `find_program`) |
| adb, java | `/usr/bin/adb`, `/usr/bin/java` |
| desktop | cmake + ninja + a C++17 compiler for `core/` tests |

`android/local.properties` (gitignored) contains `sdk.dir=/home/nerio/Android/Sdk`. Create it
if Gradle cannot find the SDK.

## One-time setup

```bash
git submodule update --init --recursive          # vk_canvas (+vulkan_font_engine, freetype), audio_engine (+libusb, flac), fonts
# M2 only:
(cd framework/audio_engine && python3 initialize_files.py)   # fetches mpg123; without it ae_mp3 silently doesn't exist
```

## Desktop tests (core only)

```bash
cmake -S . -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build/debug
ctest --test-dir build/debug --output-on-failure
```

## APK

```bash
cd android
sh gradlew assembleGenericDebug assembleSamsungDebug --no-daemon   # gradlew has no exec bit in sibling repos: use `sh`
ls app/build/outputs/apk/generic/debug/ app/build/outputs/apk/samsung/debug/   # app-<flavor>-arm64-v8a-debug.apk, ...-armeabi-v7a-...
adb install -r app/build/outputs/apk/generic/debug/app-generic-arm64-v8a-debug.apk
adb shell am start -n io.nava.simpleclock/io.nava.simpleclock.MainActivity
# samsung flavor: package com.sec.android.app.clockpackage, same activity class
adb shell am start -n com.sec.android.app.clockpackage/io.nava.simpleclock.MainActivity
adb logcat -s ClockMain:V AndroidHost:V simple_clock:V DEBUG:V libc:E
```

To pick the right split APK, check the phone's ABI with `adb shell getprop ro.product.cpu.abi`.

### Sanity checks

A SUCCESSFUL build is not enough. Run these after every build that changes CMake or assets:

```bash
APK=app/build/outputs/apk/generic/debug/app-generic-arm64-v8a-debug.apk   # repeat with samsung
unzip -l $APK | grep -c 'assets/shaders/.*\.spv'      # 14 (6 font + 2 compute + 6 vk_canvas; "compute" is the stage argument, not a shader)
unzip -l $APK | grep -c 'assets/fonts/'               # 2
unzip -l $APK | grep 'lib/arm64-v8a/libsimple_clock.so'
SO=$(find app/build/intermediates -path '*arm64-v8a*' -name libsimple_clock.so | head -1)
nm -D $SO | grep -c ANativeActivity_onCreate          # 1 — otherwise black screen
nm -DC $SO | grep -c 'ClockView::'                    # > 0
# M2:
nm -D $SO | grep -c 'FLAC__stream_decoder_new\|mpg123_'   # > 0 (may be 0 if statically linked w/o export — then check `nm -C` on the unstripped .so in .cxx)
```

## Templates to copy from (read them; do not reference them from the build)

| What | From |
|---|---|
| gradle wrapper, settings.gradle, build.gradle | `/home/nerio/code/minervarr/VideoPlayer/android/` |
| app/build.gradle shape (srcDirs, afterEvaluate, splits) | `/home/nerio/code/minervarr/VideoPlayer/android/app/build.gradle` |
| android/CMakeLists.txt shape | `/home/nerio/code/minervarr/VideoPlayer/android/CMakeLists.txt` |
| main.cc (phase logging) | `/home/nerio/code/minervarr/VideoPlayer/android/src/main.cc` |
| ui_min_text_size.gen.h stand-in | `/home/nerio/code/minervarr/VideoPlayer/android/generated/ui_min_text_size.gen.h` |
| theme/styles, configChanges | `/home/nerio/code/minervarr/Matrix_Player/android/app/src/main/res/values/styles.xml`, its manifest |
| font allowlist copy | `/home/nerio/code/minervarr/Matrix_Player/cmake/MatrixFonts.cmake` |
| AAudio sink | `framework/audio_engine/backends/aaudio/aaudio_sink.cpp` |

**Never copy** Matrix_Player's `signingConfigs` block, which has passwords in plain text.

## android/CMakeLists.txt (target shape)

```cmake
cmake_minimum_required(VERSION 3.22.1)
project(simple_clock_android)
set(REPO_ROOT ${CMAKE_CURRENT_SOURCE_DIR}/..)                 # NOT CMAKE_SOURCE_DIR (that is android/)
set(NATIVE_APP_GLUE ${ANDROID_NDK}/sources/android/native_app_glue)
set(VKC ${REPO_ROOT}/framework/vk_canvas)

set(AUDIO_ENGINE_BUILD_DECODERS OFF CACHE BOOL "" FORCE)      # M2: ON
add_subdirectory(${REPO_ROOT}/framework/audio_engine ${CMAKE_BINARY_DIR}/audio_engine)
add_subdirectory(${VKC}/core ${CMAKE_BINARY_DIR}/vk_canvas_core)

set(APP_SHELL_APP_NAME "simple_clock" CACHE STRING "" FORCE)
set(APP_SHELL_NATIVE_APP_GLUE_DIR ${NATIVE_APP_GLUE} CACHE PATH "" FORCE)
add_subdirectory(${VKC}/app_shell ${CMAKE_BINARY_DIR}/app_shell)
target_include_directories(app_shell PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/generated)

add_subdirectory(${REPO_ROOT}/core ${CMAKE_BINARY_DIR}/clock_core)
# M2: ARC_BUILD_ARCHIVE/NET/TAG OFF, FS ON (CACHE FORCE) + add_subdirectory(${REPO_ROOT}/framework/archive_engine/core ...)

find_program(SLANGC slangc REQUIRED)
set(VCE_SLANGC ${SLANGC} CACHE FILEPATH "" FORCE)
set(SHADER_DIR ${CMAKE_CURRENT_SOURCE_DIR}/app/src/main/assets/shaders)
include(${VKC}/cmake/VceShaders.cmake)
# three vce_compile_slang* calls — see FRAMEWORK.md §vk_canvas

file(GLOB GUI_SRC ${REPO_ROOT}/gui/src/*.cc ${REPO_ROOT}/gui/src/screens/*.cc)
file(GLOB PLAT_SRC ${REPO_ROOT}/platform/android/*.cc)
add_library(simple_clock SHARED
    src/main.cc ${GUI_SRC} ${PLAT_SRC}
    ${VKC}/platform/android/android_platform.cc
    ${NATIVE_APP_GLUE}/android_native_app_glue.c)
target_include_directories(simple_clock PRIVATE
    ${NATIVE_APP_GLUE} ${VKC}/platform/android ${REPO_ROOT}/gui/src ${REPO_ROOT}/platform/android
    ${REPO_ROOT}/framework/audio_engine ${CMAKE_CURRENT_SOURCE_DIR}/generated)
target_link_libraries(simple_clock
    app_shell app_shell_android clock_core vk_canvas_engine vk_canvas_text ae_core   # M2: ae_flac ae_mp3 arc_fs
    aaudio android log)
add_dependencies(simple_clock clock_font_shaders clock_font_compute_shaders clock_vk_canvas_shaders)
target_link_options(simple_clock PRIVATE -u ANativeActivity_onCreate)

# fonts: allowlist copy (ADR-008)
set(FONT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/app/src/main/assets/fonts)
foreach(f newcomputermodern/NewCM10-Regular.otf newcomputermodern/NewCMMono10-Regular.otf)
    get_filename_component(n ${f} NAME)
    add_custom_command(TARGET simple_clock POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory ${FONT_DIR}
        COMMAND ${CMAKE_COMMAND} -E copy_if_different ${REPO_ROOT}/assets/fonts/${f} ${FONT_DIR}/${n})
endforeach()
```

`file(GLOB)` is acceptable here because the directories are small and owned by this repo.
Re-run Gradle after adding a file (CMake reconfigures on a Gradle sync or clean build).
From the command line `assembleDebug` does **not** re-glob: after adding or removing a
`.cc`, run `rm -rf app/.cxx` first, or the new file is silently left out of the link.

## Known pitfalls (all hit by sibling projects)

1. **Missing shaders or fonts in the APK.** CMake writes them as a side effect, and AGP may merge assets first. The fix is the `afterEvaluate { merge*Assets dependsOn buildCMake* }` hook in `app/build.gradle`. The symptom is a black screen with a shader-load error in logcat.
2. **`CMAKE_SOURCE_DIR` is `android/`.** Always anchor paths on `${CMAKE_CURRENT_SOURCE_DIR}/..`.
3. **`-u ANativeActivity_onCreate`.** Without it the linker drops the glue entry point. The symptom is a black screen and an immediate exit.
4. **`System.loadLibrary` missing or misnamed.** The symptom is `UnsatisfiedLinkError: nativeOnImeInset` on the first frame.
5. **slangc.** `VceShaders.cmake` defaults to a Windows SDK path. Set `VCE_SLANGC` before including it.
6. **libc++ strictness.** `optional::value_or({})` and `decltype(x)::value_type` without `typename` fail under the NDK even though they compile on the desktop.
7. **An `LLVMgold.so` LTO warning** in red under the NDK is harmless; LTO switches itself off.
8. **`ae_mp3` silently missing** if `initialize_files.py` was not run (M2). Guard it with `if(NOT TARGET ae_mp3) message(FATAL_ERROR ...)`.
9. **`ARC_BUILD_ARCHIVE` defaults to ON** and downloads libarchive per ABI at configure time. Force it OFF.
10. **Activity recreated** (missing a `configChanges` entry): `android_main` returns and the app closes. Keep the full list.
11. **Startup diagnosis:** read the `ClockMain phase N/5` lines. A missing `phase 3/5` means `create()` failed, and the line before it says why.
