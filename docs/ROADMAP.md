# Roadmap

Work top-down. Tick a box (`- [x]`) in the same commit that completes it, and commit at the
end of every numbered step with `git_wrapper commit "M<n>.<step>: <what>"`.

- Every decision referred to as ADR-NNN is in [DECISIONS.md](DECISIONS.md).
- Every API named here is in [FRAMEWORK.md](FRAMEWORK.md).
- Every JNI recipe is in [ANDROID_ALARMS.md](ANDROID_ALARMS.md).
- Every screen is in [UI.md](UI.md).
- A step marked **(device)** needs a phone on `adb`. If none is attached:
  1. Do everything else.
  2. Leave the device boxes unticked.
  3. List them under "Blocked on device" at the bottom of this file.

---

## M0: Scaffold (vk_canvas + app_shell)

Goal: the APK builds, installs, opens full-screen and dark, and shows the current time
ticking once a second.

### M0.1 Submodules and repo skeleton
- [x] `git submodule add https://github.com/minervarr/Vk_Canvas_Lb_LAW.git framework/vk_canvas`, then check out `0e2f09d`
- [x] `git submodule add https://github.com/minervarr/audio_engine.git framework/audio_engine`, then check out `9bf388d`. It is added now, so M1 needs no repo surgery.
- [x] `git submodule add https://github.com/minervarr/assets-fonts assets/fonts`, then check out `0bb1f80` (the commit Matrix_Player uses)
- [x] `git submodule update --init --recursive`. This pulls `vulkan_font_engine` (FreeType), `libusb` and `flac`.
- [x] Check that `framework/vk_canvas/app_shell/host.hh` exists. app_shell lives **inside** vk_canvas.
- [x] Create empty directories with a `.gitkeep` where a directory would otherwise be empty: `core/include/clock`, `core/src`, `tests`, `gui/src/screens`, `platform/android`
- [x] Commit (`.gitmodules` included)

### M0.2 Desktop CMake (core + tests)
- [x] Root `CMakeLists.txt`:
  - `cmake_minimum_required(3.22)`, C++17
  - `add_subdirectory(core)`
  - `if(CMAKE_BUILD_TYPE STREQUAL Debug) enable_testing(); add_subdirectory(tests) endif()`
  - It must **not** reference `framework/`. Desktop builds only core.
- [x] `core/CMakeLists.txt`: STATIC `clock_core`, PUBLIC include `core/include`. No OS libs.
- [x] `tests/CMakeLists.txt`: a helper `clock_test(name)`, which does `add_executable` + `target_link_libraries(clock_core)` + `add_test`.
- [x] Placeholder `core/src/version.cc` and `tests/smoke_test.cc` (`#undef NDEBUG`, `assert(true)`). `ctest` passes.

### M0.3 Gradle project (copy the VideoPlayer shape, see BUILD.md §Templates)
- [x] `android/settings.gradle` (`rootProject.name = 'simple_clock_android'`, `include('app')`)
- [x] `android/build.gradle` (AGP `9.2.0`)
- [x] `android/gradle/wrapper/*` + `gradlew` + `gradlew.bat`, copied from `/home/nerio/code/minervarr/VideoPlayer/android/`. Gradle `9.5.0`.
- [x] `android/app/build.gradle`:
  - namespace/applicationId `io.nava.simpleclock`
  - compileSdk 36, minSdk 28, targetSdk 36, ndkVersion `29.0.14206865`
  - cmake args `-DCMAKE_BUILD_TYPE=Release`
  - `sourceSets.main.java.srcDirs += '../../framework/vk_canvas/app_shell/platform/android/java'`
  - ABI splits `arm64-v8a`, `armeabi-v7a`, with `universalApk false`
  - the `afterEvaluate` merge-assets hook
  - `externalNativeBuild.cmake.path "../CMakeLists.txt"`
  - no signingConfig with passwords
- [x] `android/app/src/main/AndroidManifest.xml`, exactly as in ANDROID_ALARMS.md §Manifest. The M0 version leaves out the alarm permissions; they are added in M1.4.
- [x] `android/app/src/main/res/values/styles.xml`: `ClockTheme`, parent `@android:style/Theme.Material.NoActionBar.Fullscreen`, with windowBackground/statusBar/navigationBar set to `@color/clock_bg`. `res/values/colors.xml` sets `clock_bg` to `#FF0A0A0A`.
- [x] `android/app/src/main/java/io/nava/simpleclock/MainActivity.java`, exactly as in ANDROID_ALARMS.md §MainActivity

### M0.4 Native entry and CMake
- [x] `android/CMakeLists.txt` (see BUILD.md §android/CMakeLists.txt):
  - `REPO_ROOT`, `NATIVE_APP_GLUE`
  - `set(AUDIO_ENGINE_BUILD_DECODERS OFF CACHE BOOL "" FORCE)` before `add_subdirectory(framework/audio_engine)`. M2 turns it on.
  - `add_subdirectory(framework/vk_canvas/core)`
  - app_shell with `APP_SHELL_APP_NAME simple_clock` and `APP_SHELL_NATIVE_APP_GLUE_DIR`, then `target_include_directories(app_shell PUBLIC ${CMAKE_CURRENT_SOURCE_DIR}/generated)` right after its `add_subdirectory` (app_shell's `ui_metrics.cc` includes `ui_min_text_size.gen.h`)
  - `add_subdirectory(../core)`
  - `find_program(SLANGC slangc REQUIRED)`, then `set(VCE_SLANGC ${SLANGC} CACHE FILEPATH "" FORCE)` before `include(VceShaders.cmake)` (otherwise it defaults to a Windows SDK path)
  - the three `vce_compile_slang*` calls
  - the `simple_clock` SHARED library:
    - sources: `src/main.cc`, `gui/src/*.cc`, `platform/android/*.cc`, `android_platform.cc`, `android_native_app_glue.c`
    - links: `app_shell app_shell_android clock_core vk_canvas_engine vk_canvas_text ae_core android log aaudio`
    - `add_dependencies` on the shader targets
    - `-u ANativeActivity_onCreate`
  - POST_BUILD copy of the 2 font faces into `app/src/main/assets/fonts/`
- [x] `android/generated/ui_min_text_size.gen.h` with `constexpr float kMinReadableTextSizePx = 18.0f;` and a comment explaining it is a stand-in. Copy the shape from `VideoPlayer/android/generated/`.
- [x] `android/src/main.cc`: `android_main`, the 5-phase logging, `ClockView win; win.create(std::make_unique<AndroidHost>(state, "clock_fire", "", false)); win.run(); win.shutdown();`, try/catch. Log tag `ClockMain`.

### M0.5 ClockView skeleton
- [x] `gui/src/clock_view.{hh,cc}`: `class ClockView : public AppView`
  - `create(std::unique_ptr<Host>)`, `run()`, `shutdown()`
  - The frame loop is the app_shell pattern (`host_->pump(dirty_)` → draw when dirty).
  - Renderer creation, font load, `initMsdf` and the surface lost/recreated handling follow `Matrix_Player/gui/src/player_view.cc` (≈L282, ≈L920, ≈L11865–11970). The pattern is summarised in FRAMEWORK.md §Renderer lifecycle.
  - `startTimer(kTickTimer, 1000)` in `onHostReady` and `onAppForegrounded`; `stopTimer` in `onAppBackgrounded`. `onTimer` sets `dirty_`.
  - Draw: `clear(bg)`, then `HH:MM` large and centred, with `:ss` smaller, and the date under it (`localtime_r`).
- [x] `sh gradlew assembleDebug --no-daemon` succeeds. Run the APK sanity checks in BUILD.md §Sanity checks.
- [x] **(device)** Install it, open it: a dark full-screen clock ticks. Rotate, lock and unlock: no crash, no black screen (check logcat). *(verified 2026-12-04 on the API 37 emulator only, not a physical phone)*

**M0 Definition of Done:** the desktop `ctest` passes, the APK builds and passes its sanity
checks, and the device shows a ticking clock and survives a background/foreground cycle.

---

## M1: Basic (vk_canvas + app_shell + audio_engine)

Goal: create, edit, delete and toggle alarms (time plus repeat weekdays). They ring at the
right time through the **alarm** audio stream with a generated tone, even when the app has
been killed or the screen is locked. The ring screen offers Snooze (5 min) and Dismiss, and
ringing stops by itself after 10 min.

### M1.1 Core model + schedule (desktop TDD)
- [x] `core/include/clock/alarm.hh`:
  - `struct Alarm { int id; int hour; int minute; uint8_t days; bool enabled; std::string sound; std::string label; }`
    - `days` bit 0 = Monday … bit 6 = Sunday. `0` means "once".
    - `sound` is empty for the built-in tone (M2 fills it).
  - `struct AlarmList { std::vector<Alarm> items; int nextId; }` with `add`, `update`, `remove(id)` and `find(id)`.
- [x] `core/include/clock/schedule.hh`:
  - `struct LocalTime { int year, month, day, hour, minute, second, weekday /*0=Mon*/; }`
  - `struct TimeConv { std::function<int64_t(const LocalTime&)> toEpochMs; std::function<LocalTime(int64_t)> toLocal; }`, injected, see ADR-010
  - `int64_t nextFireMs(const Alarm&, int64_t nowMs, const TimeConv&)`. It returns -1 if the alarm is disabled. It is strictly after `now`. A one-shot alarm whose time has passed today fires tomorrow.
  - `struct NextFire { int64_t atMs; std::vector<int> alarmIds; bool isSnooze; }` and `NextFire nextFire(const AlarmList&, const Snooze&, int64_t nowMs, const TimeConv&)`. The earliest fire wins, and alarms with the same minute are grouped.
  - `struct Snooze { int alarmId = -1; int64_t untilMs = -1; }`
  - `std::vector<int> dueAlarms(const AlarmList&, int64_t fireMs, const TimeConv&)`: the alarms whose fire time for that minute equals `fireMs` (±60 s tolerance).
  - `void afterRing(AlarmList&, const std::vector<int>& ids)`: one-shot alarms become `enabled = false`; repeating alarms are untouched.
  - constants `kSnoozeMs = 5*60*1000` and `kRingTimeoutMs = 10*60*1000`
- [x] `core/src/time_conv_posix.cc`: the `TimeConv` built from `mktime` (`tm_isdst=-1`) and `localtime_r`. It works on bionic and on desktop.
- [x] `tests/schedule_test.cc`: run under `TZ=UTC` and `TZ=America/New_York`. `setenv` + `tzset` happen inside the test. It covers:
  - today-later, today-passed → tomorrow
  - weekday mask skipping to the next selected day, and the wrap over Sunday→Monday
  - disabled → -1
  - snooze earlier than any alarm wins
  - two alarms at the same minute are grouped
  - DST spring-forward 02:30 (it must fire at 03:30 or the next valid minute, never be skipped)
  - DST fall-back 01:30 (it fires once)
  - `afterRing` disables one-shot alarms only

### M1.2 Core persistence + tone
- [x] `core/include/clock/alarm_store.hh`: `std::string serialize(const AlarmList&)` and `bool parse(std::string_view, AlarmList& out)`
  - The format is in ARCHITECTURE.md §alarms.txt.
  - Unknown version or a malformed line → return false and leave `out` empty.
  - Labels are percent-escaped (space, `%`, newline), and so is `sound`.
- [x] `core/include/clock/tone.hh`: `void renderTone(int16_t* out, int frames, int channels, int sampleRate, int64_t& phaseFrames)`.
  - The pattern: 880 Hz, 4 × 100 ms beeps with 100 ms gaps, then 600 ms of silence, repeated.
  - Amplitude 0.5 FS, with a 5 ms raised-cosine edge per beep (no clicks).
  - Stateless apart from `phaseFrames`, so the ring thread can call it in any chunk size.
- [x] `tests/alarm_store_test.cc`:
  - round trip with labels containing spaces, `%` and UTF-8
  - empty list
  - corrupt header → false
  - truncated line → false
  - `nextId` preserved
- [x] `tests/tone_test.cc`:
  - chunked rendering (`1 + 7 + 4096 + …` frames) is identical to a single render
  - peak ≤ 0.5 FS + ε
  - the gaps are exactly zero
  - pattern length = 1.4 s

### M1.3 Android platform layer (JNI + audio)
- [x] `platform/android/alarm_sink.{hh,cc}`: `class AlarmSink : public ae::AudioSink`.
  - Copy the shape of `framework/audio_engine/backends/aaudio/aaudio_sink.cpp`, and add `AAudioStreamBuilder_setUsage(b, AAUDIO_USAGE_ALARM)` and `AAudioStreamBuilder_setContentType(b, AAUDIO_CONTENT_TYPE_SONIFICATION)`.
  - PCM_I16, shared mode, blocking write with a 100 ms timeout.
  - Report the **granted** sample rate through `activeFormat()`.
  - On disconnect (`AAUDIO_ERROR_DISCONNECTED`), reopen once.
- [x] `platform/android/ringer.{hh,cc}`: `class Ringer { start(const std::string& sound); stop(); bool ringing() const; }`.
  - It owns a `std::thread` that loops `renderTone` → `AlarmSink::write` until `stop()` (an atomic flag + join).
  - M1 ignores `sound`.
- [x] `platform/android/alarm_scheduler.{hh,cc}` (JNI, see ANDROID_ALARMS.md §Schedule):
  - `bool canScheduleExact()`
  - `void openExactAlarmSettings()`
  - `void schedule(int64_t atMs)`
  - `void cancel()`
  - Its header has no JNI types. It is constructed from `void* nativeApp` (`Host::nativeApp()`, which is the `android_app*`), and uses `vce::platform::jni::env_for` / `check_exc`.
- [x] `platform/android/intent_bridge.{hh,cc}` (JNI, see ANDROID_ALARMS.md §Intent):
  - `std::optional<int64_t> takeFireExtra()`: reads the `"clock_fire"` string extra from `getIntent()`, then removes it so a rotation or resume cannot fire it twice.
  - `void moveTaskToBack()`

### M1.4 Manifest for alarms
- [x] Add `USE_EXACT_ALARM` and `SCHEDULE_EXACT_ALARM android:maxSdkVersion="32"`
- [x] Activity attributes: `showWhenLocked="true"`, `turnScreenOn="true"`, `launchMode="singleTask"`, full `configChanges` (ANDROID_ALARMS.md §Manifest)

### M1.5 App logic in ClockView
- [x] Load `alarms.txt` from `internalDataPath` at create.
  - The path is `app_paths::stateDir()`, which is `internalDataPath` plus `/` on Android.
  - Save on every change: write `alarms.txt.tmp`, then `rename`.
  - The pending snooze is persisted to `snooze.txt` in the same way (one line, `alarmId untilMs`).
- [x] `reschedule()`, called after load, after every edit, after a ring ends, and on `onAppForegrounded`:
  - compute `nextFire`, then `scheduler.schedule(atMs)`, or `cancel()` when there is none
  - log `next fire <local time> ids=[...]`
- [x] Fire handling: one idempotent `checkFire()` called from `onHostReady` (cold start), `onAppForegrounded` and `onHostFocusGained` (warm, which goes through `onNewIntent` → `setIntent`; see ARCHITECTURE.md §Fire, warm):
  - `takeFireExtra()` → `dueAlarms` (or the snooze) → enter the Ring screen, `ringer.start(...)`, `host->setKeepAwake(true)`
  - Ignore a fire extra older than `kRingTimeoutMs`. That is a stale intent, so only reschedule.
- [x] Ring screen actions:
  - **Dismiss**: `ringer.stop()`, `afterRing`, clear the snooze, save, reschedule, `setKeepAwake(false)`, and `moveTaskToBack()` if this ring launched the activity.
  - **Snooze**: like Dismiss, but set `Snooze{id, now + kSnoozeMs}` and do not call `afterRing` yet.
  - **Timeout**: when `onTimer` sees `now - ringStart ≥ kRingTimeoutMs`, act as Dismiss.
- [x] Exact-alarm permission: if `!canScheduleExact()` (API 31/32 edge case), show the banner from UI.md. Tapping it calls `openExactAlarmSettings()`.
- [x] A one-line notice on the main screen: "Open Clock once after a reboot to re-arm alarms" (ADR-005).

### M1.6 Screens (UI.md)
- [x] `gui/src/widgets.{hh,cc}`: `Button`, `Toggle`, `DayChip`, `Stepper`/drag wheel, each a `Rect` plus a hit test with sizes from `computeUiMetrics`.
- [x] Main screen: the clock, the alarm list (scrolls by drag through `onMouseWheel`), a row toggle, tap a row → Edit, `+` → Edit(new), the next-alarm line ("in 7 h 12 min").
- [x] Edit screen: hour and minute wheels, 7 day chips, Save, Cancel, Delete (existing alarms only). The back gesture (`onNavBack`) acts as Cancel.
- [x] Ring screen: big time, label, two huge buttons. Back is ignored while ringing.

### M1.7 Verify
- [x] Desktop: `ctest` is all green.
- [x] APK builds, and the sanity checks pass.
- [ ] **(device)** The M1 device checklist in TESTING.md passes. Record the device model and Android version in TESTING.md §Results.
- [x] Update the M1 status in README.md and set `"milestone": "M1"` in manifest.json.

**M1 Definition of Done:** all M1 boxes ticked, the unit tests pass, and the device
checklist passes: the alarm fires while the app is foreground, backgrounded, swiped away
or killed (`am kill`), and with the screen locked; snooze, repeat days and timeout work;
the alarm stream volume controls loudness. If the launch-from-alarm check fails on a modern
Android, that is the ADR-005 hard stop: record it and report.

---

## M2: Complete (+ archive_engine)

Goal: each alarm can use a local music file (FLAC or MP3), chosen with an in-app file
browser, instead of the built-in tone. The tone stays the default and the fallback.

### M2.1 Libraries
- [x] `git submodule add https://github.com/minervarr/archive_engine framework/archive_engine`, then check out `c2c9fcd`, then `git submodule update --init --recursive`
- [x] `cd framework/audio_engine && python3 initialize_files.py`. This downloads mpg123. If it touches tracked files inside the submodule, do not commit them there; the step is a build prerequisite, documented in BUILD.md.
- [x] `android/CMakeLists.txt`:
  - `AUDIO_ENGINE_BUILD_DECODERS ON`
  - `ARC_BUILD_ARCHIVE OFF`, `ARC_BUILD_NET OFF`, `ARC_BUILD_TAG OFF`, `ARC_BUILD_FS ON` (cache FORCE) before `add_subdirectory(framework/archive_engine/core)`
  - link `ae_flac ae_mp3 arc_fs`
  - Check: `ae_mp3` really exists; fail the configure with `if(NOT TARGET ae_mp3) message(FATAL_ERROR ...)`.
- [x] Manifest: add `MANAGE_EXTERNAL_STORAGE` (`tools:ignore="ScopedStorage"`)

### M2.2 Core additions (desktop TDD)
- [x] `core/include/clock/file_filter.hh`:
  - `bool isAudioFile(std::string_view name)` (`.flac`/`.mp3`, case-insensitive)
  - `struct DirItem { std::string name; bool isDir; }`
  - `std::vector<DirItem> filterAndSort(std::vector<DirItem>)`: directories first, then files, each sorted case-insensitively; hidden entries (leading `.`) removed; non-audio files removed
  - `std::string parentWithin(std::string path, std::string root)`: never goes above `root`
- [x] `core/include/clock/resample.hh`: a linear interpolating resampler for interleaved int16 audio, with state carried across chunks, `LinearResampler(int inRate, int outRate, int channels)` and `process(...)`.
- [x] `tests/file_filter_test.cc` and `tests/resample_test.cc`:
  - equal rates pass through unchanged
  - 44100→48000 frame count within ±1 per chunk boundary
  - chunked output equals single-shot output
  - no overflow at full scale

### M2.3 File playback
- [x] `platform/android/file_source.{hh,cc}`:
  - `open(path)` → `::open(O_RDONLY)` → sniff the magic bytes (`fLaC` → `ae::FlacDecoder`; `ID3` or an MPEG frame sync `0xFFE` → `ae::Mp3Decoder`)
  - `decoder->open(fd, 0, -1)`
  - `read()` converts to int16 interleaved at the decoder's format; at EOS it calls `seekMs(0)` to loop
- [x] `Ringer::start(sound)`:
  - When `sound` is non-empty: try `FileSource`. Configure `AlarmSink` at the file's rate and channels, and if the granted rate differs, insert `LinearResampler`.
  - **On any failure** (missing file, no permission, decode error, or 3 consecutive read errors mid-ring), log it and switch to the tone **without stopping the sink**.
- [x] Preview: `Ringer` is also used by the browser for a 10-second preview at the same alarm stream.

### M2.4 Storage permission + browser
- [x] In `onHostReady`: `arc::fs::setPlatformDirs({internalDataPath, ""})` and `arc::fs::setAllFilesAccess(has_all_files_access(app))` (`app` = `android_app*` from `Host::nativeApp()`). The host stays created with `requestAllFilesAccess=false`.
- [x] Edit screen "Sound" row: shows "Built-in tone" or the file name; tap → Browser.
- [x] Opening the Browser without all-files access shows the explanation from UI.md, with a "Grant access" button that calls `request_all_files_access(app)`. Re-check on `onAppForegrounded`.
- [x] Browser screen (UI.md):
  - starts at `activity::external_storage_root() + "/Music"`, or the root if that is missing
  - `arc::fs::listDir` → `filterAndSort`
  - Up stops at the root (`parentWithin`)
  - the first row is "Built-in tone"
  - tap a file → preview + Select / Cancel bar
  - Select stores the absolute path in `Alarm::sound` and saves
- [x] Main screen alarm rows show a small note icon or text when a file is set.

### M2.5 Verify
- [x] Desktop: `ctest` is all green.
- [x] The APK builds; `nm -D` shows `FLAC__stream_decoder_new` and `mpg123_` symbols linked into `libsimple_clock.so` (BUILD.md).
- [ ] **(device)** The M2 device checklist in TESTING.md passes.
- [x] Update the M2 status in README.md and set `"milestone": "M2"`, `"version": "1.0.0"` in manifest.json.

**M2 Definition of Done:** all M2 boxes ticked, the tests pass, and on a device a FLAC and
an MP3 alarm ring through the alarm stream and loop. A deleted file, a revoked permission or
a corrupt file each fall back to the tone, and the device checklist passes.

---

## M3: Ring from the background (ADR-021)

Goal: the alarm rings with the app backgrounded, killed, or the screen off, on API 36/37.

- [x] `core`: `sc::dueForFire`, `core/state_io` (+ tests, ctest 7/7)
- [x] `Ringer::shared()` (thread-safe, fallback callback looked up at use)
- [x] `AlarmScheduler`: the OS alarm is a broadcast to `AlarmReceiver`; service-context mode
- [x] `AlarmReceiver`, `AlarmService`, manifest + permissions; `platform/android/ring_service.{hh,cc}`
- [x] `ClockView`: adopts a service ring, stops the service on Dismiss/Snooze, requests POST_NOTIFICATIONS
- [x] Emulator (API 37): backgrounded + screen off rings; `am kill` + screen off rings; Dismiss and Snooze clean up
- [x] **(device)** killed + screen off rings on the SM-S918B (API 36), generic and samsung (2026-12-04)
- [ ] **(device)** SM-S918B: Snooze, unlocked in another app, 10-min timeout, audibility by ear, a day left unused (Samsung deep sleep)
- [x] Phone unlocked and in another app: heads-up + sound, tap opens the Ring screen; and the 10-min service timeout re-arms a repeating alarm (emulator, API 37)

---

## M4: Speak the time (ADR-022, docs/SPEAK_TIME.tex)

Goal: every quarter hour, inside a user window, the phone says the time with the user's
recorded clips, only while the screen is off.

- [x] M4.1 core: `clock/speak.hh` (window, next slot, clips, shouldSpeak, speak.txt) + `tests/speak_test.cc`
- [x] M4.2 platform: `Speaker`, speak alarm in `AlarmScheduler`, SPEAK branch in receiver/service, `shouldSpeak()` via JNI
- [x] M4.3 GUI: main-screen row, Speak settings screen, battery-optimization button
- [x] M4.4 docs (SPEAK_TIME.tex, ADR-022, TESTING) and verify
- [x] M4.5 Spanish template (ADR-023): `clipsFor` rewrite, 30 clips, bundled in the APK and unpacked, tests
- [ ] M4.5 audio: the 30 `.flac` files in `android/app/src/main/assets/voice/` (24 of 30 bundled; missing `h01 h03 son_las horas y minutos`)
- [ ] **(device)** screen-off speech, window edges, 1 h locked on the SM-S918B, media volume 0

---

## Backlog (out of scope: do not start without the user asking)

- A BOOT_COMPLETED receiver so alarms survive a reboot without opening the app (a second receiver: needs the user's decision)
- Dismiss/Snooze buttons on the ring notification
- Vibration while ringing (`VIBRATE` + Vibrator via JNI)
- Gradual volume ramp
- 12-hour format and locale-aware dates
- Upstream to audio_engine: let `ae::AAudioSink` accept a usage/content type, then delete `AlarmSink`
- Upstream to app_shell: `AppShellActivity.onNewIntent` → `setIntent`, then drop the override from MainActivity
- Samsung flavor: handle `android.intent.action.SET_ALARM` / `SHOW_ALARMS` on MainActivity (intent filters in a `src/samsung` manifest overlay) so assistants and other apps use it in place of Samsung Clock (ADR-020)
- Landscape layout
- Home-screen widget, timer, stopwatch, world clock
- Release signing (keystore outside the repo, passwords from `~/.gradle/gradle.properties`)
- Upstream to app_shell: AndroidHost forwards `AKEYCODE_BACK` to `AppView::onNavBack`, then delete `platform/android/back_key.*` and `enableOnBackInvokedCallback="false"` (ADR-018)

## Blocked on device

- 2026-12-09 - M4 device checklist in TESTING.md (no phone on adb): nothing of M4 has run on a device or emulator yet, only unit tests and a build.

(Agent: list unticked **(device)** items here, each with the date, if no phone was available.)

The phone (`192.168.18.59:43001`, wireless adb) was listed at the start of the run on
2026-12-04 but became unreachable ("No route to host") before the first install, and
stayed unreachable at every retry.

- ~~2026-12-04 — M0.5 **(device)**~~ done on the emulator (see TESTING.md Results)
- 2026-12-04 — **HARD STOP (ADR-015):** on an API 37 emulator the alarm fired but Android blocked the activity launch. Waiting for the user's decision.
- 2026-12-04 — M1.7 **(device)**: the M1 device checklist in TESTING.md, including the ADR-005 launch-from-alarm check
- 2026-12-04 — M2.5 **(device)**: the M2 device checklist in TESTING.md

Also unverified until a device run, because they depend on device behaviour:
the Back-key route (ADR-018), the warm-fire foreground heuristic in `checkFire`,
and the on-screen layout of all four screens (nothing has been seen on a screen yet).
