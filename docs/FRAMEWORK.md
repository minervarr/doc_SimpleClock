# Framework cheat-sheet

> **Framework migration 2026-12-19 (supersedes the older text below where they differ).**
> `vulkan_font_engine` is its own submodule `framework/vulkan_font_engine`, passed to CMake as
> `FONT_ENGINE_DIR` (android/CMakeLists.txt). Link `vk_canvas_engine` + `vk_canvas_text`
> (`vk_canvas_core` is a deprecated alias). Text is `textOf(canvas)` (`text_compat.hh`); there is no
> `uiFont_`/`Font` and the `Canvas` constructor has no font argument. `uploadTextAtlas` is
> `vce::uploadTextAtlas(renderer, font)` and `draw()` bakes missing sizes itself; the host only
> re-arms one frame when `renderer_->takeTextAtlasBaked()`. The canvas shaders all come from
> `vk_canvas/shaders_src`; the font engine supplies only `text_*` and `glyph_*`. The full manual is
> `docs/manual/main.tex`.


Everything here was verified against the Matrix_Player checkout of the same pinned commits
(`/home/nerio/code/minervarr/Matrix_Player/framework`). The paths below are relative to this
repo once the submodules are added.

- Licence: the libraries are AGPLv3.
- `framework/xboom` is not used.
- The framework's own `CLAUDE.md` files are authoritative on internals.

---

## app_shell: `framework/vk_canvas/app_shell/`

> It lives **inside** vk_canvas. Matrix_Player's `framework/app_shell` folder is an empty leftover.

### CMake

Set these before `add_subdirectory(framework/vk_canvas/app_shell)`:

| Variable | Value |
|---|---|
| `APP_SHELL_APP_NAME` | `simple_clock` (the logcat tag) |
| `APP_SHELL_NATIVE_APP_GLUE_DIR` | `${ANDROID_NDK}/sources/android/native_app_glue` (**required**, otherwise FATAL_ERROR) |

Then call `target_include_directories(app_shell PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/generated)` right after `add_subdirectory`, so that `ui_metrics.cc` finds `ui_min_text_size.gen.h`. At this pin there is **no** `APP_SHELL_EXTRA_INCLUDE` variable; VideoPlayer sets one, but it is a no-op here.

Targets:
- `app_shell`: portable. `ui_metrics`, `ui_orientation`, `utf16_utf8`.
- `app_shell_android`: `activity_bridge`, `android_host`, `app_paths_android`, `launch_intent`, `safe_area`, `storage_permission`.

The consumer must compile these itself:
- `framework/vk_canvas/platform/android/android_platform.cc`
- `android_native_app_glue.c`

The Java half (`platform/android/java/io/nava/appshell/AppShellActivity.java`) is compiled by
Gradle through `sourceSets.main.java.srcDirs`.

### Host (`host.hh`), called by the app

```cpp
virtual bool init(AppView* owner) = 0;
virtual SurfaceProvider& surfaceProvider() = 0;
virtual AssetReader& assetReader() = 0;        // APK assets: "shaders/x.spv", "fonts/x.otf"
virtual SafeInsets safeInsets() const;         // display cutout only
virtual float displayDpi() const;
virtual void invalidate() = 0;
virtual void setKeepAwake(bool on) = 0;        // FLAG_KEEP_SCREEN_ON
virtual void postAppEvent(int id, intptr_t p1 = 0, intptr_t p2 = 0) = 0;   // ANY thread
virtual void startTimer(int id, int intervalMs) = 0;   // ONE timerfd; id not honoured
virtual void stopTimer(int id) = 0;
virtual bool inputIsTouch() const;
virtual void pump(bool haveWork) = 0;          // ALooper_pollOnce(haveWork ? 0 : -1)
virtual bool quitRequested() const = 0;
virtual void showErrorMessage(const std::string&, const std::string&) = 0;
virtual JavaVM* javaVm() const; virtual void* activityObject() const;
virtual void* nativeApp() const;               // android_app* on Android
std::unique_ptr<Host> make_host();             // nullptr on Android — construct AndroidHost
```

### AppView (`app_view.hh`), implemented by ClockView

- Pure virtual: `onHostResized()` and `shutdown()`.
- Overridden by ClockView:
  - `onHostReady()`: first pump; everything is valid from here.
  - `onAppForegrounded()` / `onAppBackgrounded()`: RESUME / PAUSE.
  - `onHostFocusGained()`
  - `onSurfaceLost()` / `bool onSurfaceRecreated()`
  - `onLButtonDown(x, y)`: a tap, at contact.
  - `onMouseWheel(dx, dy, mods)`: a drag past the 24 px slop, 1:1 pixels.
  - `onDragEnd(x, y)`
  - `onNavBack()`
  - `onTimer(id)`
  - `onAppEvent(id, p1, p2)`

### AndroidHost (`os/android_host.hh`)

```cpp
explicit AndroidHost(android_app* state, const char* launchExtraKey = nullptr,
                     const char* fallback = nullptr, bool requestAllFilesAccess = true);
// simpleClock: AndroidHost(state, "clock_fire", "", /*requestAllFilesAccess=*/false)
```

Behaviour:
- It redirects stdout and stderr to logcat.
- `init()` sets the `app_paths` to `("", internalDataPath)`, so `app_paths::stateDir()` == `internalDataPath + "/"` and `exeDir()` == `""`. An asset path is simply `"fonts/x.otf"`.
- It pumps until the window exists.
- `INIT_WINDOW` → immersive mode + `onSurfaceRecreated`
- `TERM_WINDOW` → `onSurfaceLost`
- `RESUME` → `onHostReady` (the first time), then `onAppForegrounded`
- `PAUSE` → `onAppBackgrounded`
- `WINDOW_RESIZED` / `CONFIG_CHANGED` → `onHostResized`
- All callbacks are gated on `appReady_`.
- Touch: a tap is `onLButtonDown`; past the 24 px slop the movement becomes `onMouseWheel`; release is `onDragEnd`. A double tap is two taps under 400 ms apart. There is no fling.

### Android helpers (`os/`)

- `activity_bridge.hh` (`namespace activity`):
  - `set_keep_screen_on(bool)`
  - `std::string external_storage_root()`
  - `float display_dpi()`
  - `request_orientation(int)`
- `launch_intent.hh`: `std::string read_string_extra(android_app*, const char* key, const std::string& fallback = {})`. It reads only; it does not remove.
- `storage_permission.hh`:
  - `void request_all_files_access(android_app*)`
  - `bool has_all_files_access(android_app*)`
- `app_paths.hh`: `app_paths::stateDir()`, `app_paths::exeDir()`
- `utf16_utf8.hh`: `utf16::to_utf8`, `utf16::to_utf16`. Use these for JNI strings that a user can see.

## vk_canvas: `framework/vk_canvas/`

### CMake

`add_subdirectory(framework/vk_canvas/core)` → `vk_canvas_core` (umbrella).
- It pulls in `first_party/vulkan_font_engine/core` (`vk_font_core`: FreeType, msdfgen) and `img_decode_kit`.
- On Android it links the NDK `vulkan`.

Options: `VCE_BUILD_UI` ON (harmless), `VCE_BUILD_TESTS` OFF, `VCE_SLANGC`.

Shaders: `include(framework/vk_canvas/cmake/VceShaders.cmake)`, then:

```cmake
vce_compile_slang(clock_font_shaders ${SHADER_DIR}
    ${VKC}/first_party/vulkan_font_engine/shaders_src
    composite_vert composite_frag text_vert text_frag glyph_area glyph_resolve)
vce_compile_slang_stage(clock_font_compute_shaders ${SHADER_DIR}
    ${VKC}/first_party/vulkan_font_engine/shaders_src compute tiling coverage)
vce_compile_slang(clock_vk_canvas_shaders ${SHADER_DIR}
    ${VKC}/shaders_src overlay_vert overlay_frag image_vert image_frag shape_vert shape_frag)
```

Here `SHADER_DIR = android/app/src/main/assets/shaders`. The Renderer loads all 12 or more `.spv` files by name from the assets.

### Android platform (`platform/android/`)

- `android_platform.hh`: `AndroidAssetReader(AAssetManager*)`, `AndroidSurfaceProvider(ANativeWindow*)` (with `set_window()`), `AndroidFrameWaker(ALooper*)`. AndroidHost owns these; reach them through `host->surfaceProvider()` and `host->assetReader()`.
- `jni_util.hh`: `vce::platform::jni::env_for(android_app*)`, `check_exc(env, where)`
- `fullscreen.hh`: immersive mode, which AndroidHost already applies.

### Renderer (`core/gpu/renderer.hh`)

```cpp
Renderer(SurfaceProvider&, AssetReader&, uint32_t desiredSwapchainImages = 4,
         OutputTarget = OutputTarget::SdrSrgb, PresentPolicy = PresentPolicy::Latency);
void draw(const std::vector<float>& overlay_curves, int overlay_rotation_deg,
          const std::vector<ImageDraw>& images = {}, const std::vector<ImageDraw>& fg = {},
          const std::vector<float>& msdfQuads = {}, const std::vector<float>& shapeVerts = {},
          const std::vector<float>& frontShapeVerts = {});
void initMsdf(const TextFont& font); bool msdfReady() const;
bool recreate_surface(); bool surfaceLost() const; bool deviceLost() const;
uint32_t width() const; uint32_t height() const; void notifyResized();
```

### Renderer lifecycle

Copy this from `Matrix_Player/gui/src/player_view.cc`: creation ≈L282, `initMsdf` ≈L920 and
≈L976, surface handling ≈L11865–11970.

1. `onHostReady`, or the first `onSurfaceRecreated` after `init`:
   - `renderer_ = std::make_unique<Renderer>(host_->surfaceProvider(), host_->assetReader())`
   - load the fonts
   - `renderer_->initMsdf(font_)`
2. `onSurfaceLost()`: set `haveSurface_ = false`. **Keep** the Renderer, and do not draw.
3. `onSurfaceRecreated()`: if `renderer_->recreate_surface()` fails, reset the Renderer and rebuild it (step 1). Then set `haveSurface_ = true` and `dirty_ = true`.
4. `onHostResized()`: `renderer_->notifyResized()` and `dirty_ = true`.
5. If draw reports `deviceLost()`, rebuild as in step 3.

### Canvas (`core/draw/canvas.hh`)

```cpp
Canvas(std::vector<float>& curvesOut, uint32_t w, uint32_t h, const Font* font,
       float insetTop, float insetBottom, float insetLeft, float insetRight);
void useMsdf(const TextFont* font, std::vector<float>* quadOut);
void useShapes(std::vector<float>* out);
void clear(Color); void rect(float x,float y,float w,float h, Color, float radius = 0);
void rectOutline(..., float radius, float thickness);
void text(std::string_view, float x, float y, float size, Color);
void textRight(...); void textCentered(...); float textWidth(std::string_view, float size);
void segment(x0,y0,x1,y1,thickness,Color); void setClip(...); void clearClip();
```

- `Color{r,g,b,a}` uses floats from 0 to 1.
- `Rect{x,y,w,h}.contains(px,py)`.
- Per frame, following `player_view.cc` ≈L1316–1360:
  1. Clear `frameCurves_`, `frameShapes_` and `msdfQuads_`.
  2. Build `Canvas canvas(frameCurves_, renderer_->width(), renderer_->height(), &uiFont_, 0,0,0,0)`.
  3. Call `canvas.useShapes(&frameShapes_)`, and `canvas.useMsdf(&textFont_, &msdfQuads_)`.
  4. Draw.
  5. Call `renderer_->draw(frameCurves_, 0, {}, {}, msdfQuads_, frameShapes_)`.

### Fonts (`first_party/vulkan_font_engine/core/`)

**Use the path Matrix_Player ships, which is proven on a device.** It needs two font objects.

1. **`Font uiFont_`** (`font.hh`, the curve font): this is the `Canvas` constructor's `font` argument.
   - Load it with `uiFont_.loadFromMemory(bytes.data(), bytes.size())`.
   - Get the bytes with `host_->assetReader().read("fonts/NewCM10-Regular.otf", bytes)`.
   - Reference: `player_view.cc` ≈L438.
2. **`RasterFont textFont_`** (`raster_font.hh`, the `TextFont` used for all text quads).
   - Reference: `player_view.cc` ≈L450–458.
   - Load it with `textFont_.open(reader, "fonts/NewCM10-Regular.otf")`.
   - Then call `textFont_.addStyle(reader, "fonts/NewCMMono10-Regular.otf", FontStyle::Math)`. Matrix_Player reuses the Math slot for monospaced digits, and the clock does the same: digits are drawn with `textStyled(..., FontStyle::Math)`.
   - Then call `renderer_->initMsdf(textFont_)`, and per frame `canvas.useMsdf(&textFont_, &msdfQuads_)`, guarded by `textFont_.valid()`.
3. **Glyph misses.** `RasterFont` bakes glyphs per size on demand, and it is one frame late.
   - At the **top** of `draw()` (before building any quad): if `textFont_.hasMisses() && textFont_.bakeMisses() > 0`, call `renderer_->initMsdf(textFont_)`.
   - After the frame, if `textFont_.hasMisses()`, set `dirty_ = true` so the next frame shows the glyphs.
   - Reference: `bakeGlyphMisses()` ≈L970–1000 and `drawFrame()` ≈L1300.
   - Matrix_Player also runs a GPU `glyphBaker_` (`runGlyphBaker`). Start without it. If text renders blank after `initMsdf`, port `runGlyphBaker` from `player_view.cc` and record the change as an ADR.
4. `msdf.hh` `MsdfFont::generate(...)` is an older alternative. **Do not use it.**

The two faces are fixed by ADR-008: `fonts/NewCM10-Regular.otf` and `fonts/NewCMMono10-Regular.otf`.
Use `host_->assetReader()` for APK assets. Matrix_Player uses `dataReader()` because its fonts
can come from disk.

`Canvas::clear()` draws a vector rect rather than clearing the framebuffer. The render pass
already clears to black. For the `#0A0A0A` background, draw one `rect` over the full screen
as the first shape, or accept black (`#000000`), which matches the theme closely enough. If
you choose black, change `clock_bg` to `#FF000000` in the same change so the start-up flash
matches.

### Sizing

`type_scale.hh` / app_shell's `ui_metrics.hh`:
- `UiMetrics computeUiMetrics(float shortSidePx, float minReadablePx)`, with `kMinReadableTextSizePx` from `ui_min_text_size.gen.h`.
- It gives `metrics.text.{caption,secondary,body,title,header}` and `metrics.space()`.

## audio_engine: `framework/audio_engine/`

> Its `README.md` is stale. `CLAUDE.md` is authoritative.

### CMake

`add_subdirectory(framework/audio_engine)`.

| Target | Notes |
|---|---|
| `ae_core` | INTERFACE, headers in `core/include` → `#include "core/audio_sink.h"` |
| `ae_usb`, `usb1` | always defined (built, not linked by us) |
| `ae_flac` | when `AUDIO_ENGINE_BUILD_DECODERS=ON` and the `third_party/flac` submodule is present |
| `ae_mp3` | needs `python3 initialize_files.py` first, otherwise it is **silently absent** |
| `ae_aaudio` | Android: the upstream sink. **Not used**, because it has no usage setting (ADR-007) |

`ae::Engine` (`core/src/engine.cpp`) and the C ABI are not CMake targets. Do not use them.

### Interfaces

```cpp
// core/include/core/audio_format.h
struct AudioFormat { int sampleRate, channels, bitDepth, subslotBytes; bool isFloat, isDsd;
                     int frameBytes() const; bool valid() const; };
// core/include/core/audio_sink.h   (namespace ae)
class AudioSink { public:
  virtual bool configure(const AudioFormat& fmt) = 0;
  virtual bool start() = 0;
  virtual int  write(const uint8_t* data, int len) = 0;   // bytes; blocking
  virtual void stop() = 0;
  virtual AudioFormat activeFormat() const = 0;
  virtual void pause() {} virtual void resume() {} virtual void flush() {}
  virtual int pendingPlaybackMs() const { return 0; }
  virtual void setVolume(float) {} virtual void setVolumeMode(int) {}
  virtual bool hasHardwareVolume() const { return false; } };
// core/include/core/decoder.hpp   (namespace ae)
class Decoder { bool open(int fd, int64_t offset, int64_t length /* -1 = whole */);
  AudioFormat format(); int read(uint8_t* out, int maxLen); /* >0 bytes, 0 again, -1 EOS, <-1 err */
  int64_t durationMs(); bool seekMs(int64_t); void close(); };
// backends/flac/flac_decoder.h → ae::FlacDecoder ; backends/mp3/mp3_decoder.h → ae::Mp3Decoder
```

- `ae::FlacDecoder` and `ae::Mp3Decoder` can output 24-bit or float, depending on the file. Check `format()` and convert to int16 in `FileSource`.
- Pattern to copy for the sink: `backends/aaudio/aaudio_sink.{h,cpp}`.
- Pattern for picking a decoder by magic bytes: `make_decoder()` in `api/src/audio_engine.cpp`.

## archive_engine (M2): `framework/archive_engine/`

### CMake

These cache variables must be FORCE-set before `add_subdirectory(framework/archive_engine/core)`:
- `ARC_BUILD_ARCHIVE OFF`: otherwise it **downloads libarchive** at configure time.
- `ARC_BUILD_NET OFF`
- `ARC_BUILD_TAG OFF`
- `ARC_BUILD_FS ON`

The result is the target `arc_fs` (plus `arc_util`).

### API

```cpp
#include "arc/fs/paths.hh"   // struct PlatformDirs { std::string privateDir, externalRoot; };
                             // void setPlatformDirs(PlatformDirs); std::string join(...), parent(...), filename(...)
#include "arc/fs/volume.hh"  // void setAllFilesAccess(bool); bool hasAllFilesAccess();
#include "arc/fs/walk.hh"    // struct Entry { std::string path; int64_t size, mtime; bool isDir; };
                             // Result<std::vector<Entry>> listDir(const std::string& path);
#include "arc/result.hh"     // r.ok(), r.value(), r.error().message
```

- Call `setPlatformDirs` first.
- **Do not** call `ensureLayout(..., All)`: it creates folders in shared storage.
- The MediaStore index (`MediaIndex.java`) is not used, so no Java from archive_engine is added to Gradle.
