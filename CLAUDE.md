# SPLIT LAYOUT (read first)

This project was split into three independent repositories, siblings in one folder. The body of this file
below still uses the OLD paths of the monolith `simpleClock`; translate them with this table.

| Old path (monolith)                                   | New location |
|-------------------------------------------------------|--------------|
| `core/include`, `core/src`, `core/CMakeLists.txt`, `gui/`, `.gitignore` | `src_SimpleClock/` (`include/`, `src/`, root `CMakeLists.txt` target `clock_core`, `gui/`); see its `ESSENCE.tex` |
| `android/` (Gradle, Java, manifest, `CMakeLists.txt`, `src/main.cc`), `platform/*.cc` (JNI glue), `manifest.json`, voice clips | root of `src_android_SimpleClock`, which CONTAINS `src_SimpleClock` as a submodule |
| `framework/audio_engine`, `framework/archive_engine` | submodules `src_AudioEngine`, `src_ArchiveEngine` of `src_android_SimpleClock` (current `main`, flattened: `include/`, `src/`) |
| `assets/fonts` (submodule `minervarr/assets-fonts`)          | `src_SimpleClock/assets-fonts` (unchanged data submodule, folder named like its repo) |
| shared libraries `../Vk_Canvas_Lb_LAW`, `../vulkan_font_engine`, `../vk_compute` | siblings `../src_VkCanvasLbLaw`, `../src_VulkanFontEngine`, `../src_VkCompute` (CMake variables `VK_CANVAS_DIR`, `FONT_ENGINE_DIR`, `VKC_DIR`, and Gradle property `VK_CANVAS_DIR`, still override). Pending: VkCanvasLbLaw refactor (its `core/` no longer exists), then bundle as submodules |
| `tests/` (8 desktop unit tests) and the root `CMakeLists.txt` test block (Debug only) | `test_SimpleClock/` (builds `clock_core` from the root of `src_SimpleClock` and registers the same 8 tests) |
| `docs/` (ROADMAP, DECISIONS, ..., `SPEAK_TIME.tex`, `manual/`), `README.md`, `CLAUDE.md`, `AGENTS.md` | `doc_SimpleClock/` (same relative paths: `docs/...`) |
| `tools/aup3flac/` (Audacity .aup3 to FLAC helper that produced the voice clips) | `doc_SimpleClock/tools/aup3flac/` |

Desktop tests: `cmake -S test_SimpleClock -B build -G Ninja && cmake --build build && ctest --test-dir build`.
Android APK: `cd src_android_SimpleClock && git submodule update --init --recursive`, then Gradle (from the repo root; mp3 sources via `test_AudioEngine/scripts/initialize_files.py` with `AE_SRC_DIR=src_AudioEngine`) as described below
(not verified in the split: no SDK/NDK/device run). Signing keys are never in a repo: pass
`SC_STORE_FILE`, `SC_STORE_PASSWORD`, `SC_KEY_ALIAS`, `SC_KEY_PASSWORD` as Gradle properties.

---

# CLAUDE.md

Guidance for Claude Code (and any other AI agent) working in this repository.

## What this project is

**simpleClock**: an Android alarm clock. You set alarms, and they ring. Nothing more.

- Native C++17 throughout. The UI is drawn with the first-party Vulkan engine `vk_canvas`,
  the OS is reached through `app_shell`, and sound goes through `audio_engine`.
  Milestone 2 adds `archive_engine` to browse local files.
- **One activity, always: `io.nava.simpleclock.MainActivity`.** The only other components
  are `AlarmReceiver` and `AlarmService` (ADR-021): they only start the ring and own no logic.
  There are no other activities, services or receivers. Java exists only where the NDK has no API, and
  it is driven **from C++ through JNI**.
- Sideload-only, never the Play Store.

The framework libraries are the same ones Matrix_Player uses
(`/home/nerio/code/minervarr/Matrix_Player/framework`). Here they are added as git
submodules under `framework/`. `xboom` is **not** used.

## How to work in this repo (read first)

1. **The plan is `docs/ROADMAP.md`.** Work its checklist top-down: M0, then M1, then M2.
   Tick each box (`- [x]`) in the same change that completes it.
2. **Read the decisions first** Every product and technical decision already made is
   in `docs/DECISIONS.md`. If you hit something new, pick the simplest option that fits the
   rules below, add an ADR to `docs/DECISIONS.md` with its rationale, and continue.
3. **Hard stops.** In these cases, stop and report instead of improvising:
   - A decision would need a second activity, or any service or receiver beyond the ADR-021 pair.
   - A change would have to go into a framework submodule.
   - A device test shows the alarm activity cannot be launched (DECISIONS ADR-005).
   - A hard stop also covers anything that **removes** a capability the user asked for.
4. Commit at the end of each roadmap step with `git_wrapper commit "<message>"`
   (see the git section below).
5. The goal prompt for autonomous runs is `docs/GOAL.md`.

## The rules

1. **`core/` includes no OS, NDK, JNI, Vulkan or Canvas header.** It holds the alarm model,
   the next-fire computation, persistence (de)serialisation, tone synthesis, the M2 file
   filter and the M2 resampler. It is tested on the desktop in one second.
2. **`platform/android/` is the only place JNI, AAudio or `android/*.h` appear.**
   `gui/src/` reaches the OS only through `app_shell`'s `Host` and through the small
   interfaces in `platform/android/*.hh`, which the gui sees as plain C++ (no JNI types in
   their headers).
3. **Single activity** (plus the ADR-021 receiver and ring service, which are thin: all logic is C++).
   `MainActivity.java` stays minimal: the `loadLibrary` block, plus
   `onNewIntent` → `setIntent`. Everything else (AlarmManager, PendingIntent, intent
   extras, moveTaskToBack, permissions screens) is called from C++ through JNI:
   - Look classes up through the activity's classloader, never through `FindClass` on a
     native thread.
   - Call `check_exc` after every JNI call
     (`framework/vk_canvas/platform/android/jni_util.hh`).
4. **Never ring silently.** If the chosen sound cannot be opened, decoded or played, fall
   back to the built-in tone. A missing alarm sound is the one unacceptable failure.
5. **Do not edit framework submodules.** If a library is missing something (for example
   AAudio usage, or `onNewIntent` in `AppShellActivity`), work around it in app code and add
   a Backlog line to `docs/ROADMAP.md`.
6. **Keep app vocabulary out of app_shell.** Event ids, timer ids and intent-extra keys are
   plain `int`s and strings owned by the app.
7. **No waiting animations.** The UI is dark, minimal and direct. Things appear when they
   are ready.
8. **Loud startup.** `android/src/main.cc` logs `phase 1/5 … 5/5` (the sibling-project
   convention). When `android_main` returns, the activity dies, and these lines are the
   only way to tell why.
9. **Comments explain *why*.** Do not claim anything you have not verified. Label anything
   inferred as inferred.

## Repository layout (target, created in M0)

```
simpleClock/
  CLAUDE.md AGENTS.md README.md manifest.json .gitignore
  CMakeLists.txt              desktop: builds core/ + tests/ only (Debug runs tests)
  core/                       pure C++17, zero OS headers
    include/clock/alarm.hh        Alarm, AlarmList, weekday mask, ids
    include/clock/schedule.hh     nextFire(), dueAlarms(), snooze math
    include/clock/alarm_store.hh  serialize()/parse() of alarms.txt
    include/clock/tone.hh         PCM beep pattern generator
    include/clock/file_filter.hh  (M2) audio-file listing rules
    include/clock/resample.hh     (M2) linear resampler
    src/*.cc
  tests/                      assert()-based executables, one per core module
  gui/src/                    the app view; no OS headers
    clock_view.{hh,cc}            ClockView : AppView — screens, input, frame loop
    widgets.{hh,cc}               tiny hit-test widgets drawn on Canvas
    screens/*.cc                  main, edit, ring, (M2) browser
  platform/android/           the only JNI / AAudio code
    alarm_scheduler.{hh,cc}       AlarmManager via JNI
    intent_bridge.{hh,cc}         read/remove "clock_fire" extra, moveTaskToBack, settings intents
    alarm_sink.{hh,cc}            ae::AudioSink over AAudio with USAGE_ALARM
    ringer.{hh,cc}                ring thread: tone (M1) / file (M2) -> AlarmSink
    file_source.{hh,cc}           (M2) FLAC/MP3 decoder by magic bytes, loops
  android/                    Gradle project; android/CMakeLists.txt is the NDK entry
    src/main.cc                   android_main
    generated/ui_min_text_size.gen.h
    app/src/main/java/io/nava/simpleclock/MainActivity.java
  framework/                  submodules: vk_canvas (contains app_shell), audio_engine, (M2) archive_engine
  assets/fonts/               submodule: minervarr/assets-fonts (only 2 faces are copied into the APK)
  docs/                       ROADMAP, ARCHITECTURE, DECISIONS, FRAMEWORK, BUILD,
                              ANDROID_ALARMS, UI, TESTING, GOAL
```

## Commands

```bash
# desktop unit tests (core only)
cmake -S . -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug && cmake --build build/debug
ctest --test-dir build/debug --output-on-failure   # or run build/debug/tests/* directly

# Android APK
# two flavors (ADR-020): generic = io.nava.simpleclock, samsung = com.sec.android.app.clockpackage
cd android && sh gradlew assembleGenericDebug assembleSamsungDebug --no-daemon
adb install -r app/build/outputs/apk/generic/debug/app-generic-arm64-v8a-debug.apk
adb install -r app/build/outputs/apk/samsung/debug/app-samsung-arm64-v8a-debug.apk   # only where Samsung Clock was removed
adb logcat -s ClockMain:V AndroidHost:V simple_clock:V
```

All the details, the sanity checks and the known pitfalls are in `docs/BUILD.md`.

## Git

- Commits and pushes go through **`git_wrapper commit "<msg>"`**, `git_wrapper push` or
  `git_wrapper save "<msg>"`. Never use plain `git commit` or `git push`.
  - The wrapper forces the identity to nava and strips `Co-Authored-By` trailers.
- The wrapper has no verbs for read-only inspection or for submodules. For those only, plain
  git is the documented exception (DECISIONS ADR-013):
  - read-only: `git status`, `git diff`, `git log`
  - submodules: `git submodule add/update/init`
- Push only when the user asks.

## Docs index

| File | Read it when |
|---|---|
| `docs/ROADMAP.md` | always: what to do next |
| `docs/DECISIONS.md` | before any design choice |
| `docs/ARCHITECTURE.md` | before adding a file or a thread |
| `docs/FRAMEWORK.md` | before calling into vk_canvas / app_shell / audio_engine / archive_engine |
| `docs/ANDROID_ALARMS.md` | before writing any JNI or manifest change |
| `docs/UI.md` | before drawing a screen |
| `docs/BUILD.md` | when a build fails or the APK misbehaves at startup |
| `docs/TESTING.md` | before ticking a milestone's Definition of Done |
| `docs/GOAL.md` | the prompt for an autonomous run |

The framework's own guides are authoritative for their internals:
- `framework/vk_canvas/CLAUDE.md`
- `framework/vk_canvas/app_shell/CLAUDE.md`
- `framework/audio_engine/CLAUDE.md` (its README.md is stale)
- `framework/archive_engine/CLAUDE.md`
