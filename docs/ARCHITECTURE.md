# Architecture

## Layers

```
┌───────────────────────────── libsimple_clock.so ─────────────────────────────┐
│ android/src/main.cc        android_main → ClockView.create(AndroidHost) → run │
│                                                                              │
│ gui/src/                   ClockView : AppView  (screens, input, drawing)    │
│   no OS headers ─────────► talks to: Host (app_shell), Renderer/Canvas       │
│                            (vk_canvas), platform/android/*.hh (plain C++),   │
│                            core (clock_core)                                 │
│                                                                              │
│ platform/android/          AlarmScheduler, IntentBridge  ── JNI ──► Java/OS  │
│                            AlarmSink (AAudio), Ringer (thread), FileSource   │
│                                                                              │
│ core/  (clock_core)        Alarm model, schedule, store, tone, filter,       │
│                            resampler — pure C++17, desktop-tested            │
├──────────────────────────────────────────────────────────────────────────────┤
│ framework: app_shell + app_shell_android, vk_canvas_engine+text, ae_core           │
│            (M2: ae_flac, ae_mp3, arc_fs)   NDK: android log aaudio vulkan    │
└──────────────────────────────────────────────────────────────────────────────┘
Java: io.nava.appshell.AppShellActivity (framework) ◄─ io.nava.simpleclock.MainActivity
```

Dependency direction:
- `gui` → `core`, `platform/android` (interfaces only), and framework.
- `platform/android` → `core` (tone, resampler) and framework.
- `core` → nothing.

## Threads

| Thread | Owner | Does |
|---|---|---|
| glue / app thread | native_app_glue | `android_main`, `Host::pump`, all UI, all JNI except the ring thread's, Renderer |
| Java UI thread | Android | AppShellActivity callbacks; never calls the app directly |
| ring thread | `Ringer` | the tone or file decode → (resampler) → `AlarmSink::write` (blocking, 100 ms timeout) |
| AAudio internal | NDK | — |

Rules:
- The ring thread touches **no** UI state and makes no JNI calls.
- It reports problems (file failed → fell back to the tone) with `Host::postAppEvent(kEvRingerFallback, …)`. That is the only cross-thread entry into the app.
- `Ringer::stop()` sets an atomic flag and joins the thread. The 100 ms write timeout bounds the join.

## The frame loop

The app_shell pattern:

```cpp
while (running_) {
    host_->pump(dirty_);                 // blocks when idle (ALooper_pollOnce(-1))
    if (host_->quitRequested()) break;
    if (dirty_ && haveSurface_) { draw(); dirty_ = false; }
}
```

- `onTimer(kTickTimer)` fires every 1 s while foregrounded. It sets `dirty_` and checks the ring timeout.
- Input callbacks set `dirty_`.
- Nothing decided before `pump()` may be trusted after it, because the surface can vanish inside `pump()`.

## Alarm lifecycle

### Schedule (any change, start, or foreground)
1. `AlarmList` + `Snooze` → `core::nextFire(now)` → `{atMs, ids, isSnooze}`
2. If `atMs` is valid, call `AlarmScheduler::schedule(atMs)`, which replaces the previous one (same requestCode). Otherwise call `cancel()`.
3. Log `next fire 2026-12-05 07:00 ids=[3]`.

### Fire, cold (process dead or killed)
1. AlarmManager sends the activity PendingIntent. The OS starts the process and `MainActivity`, which `showWhenLocked` and `turnScreenOn` put over the lock screen.
2. `android_main` → `create()` → `onHostReady()`.
3. `IntentBridge::takeFireExtra()` returns T and removes the extra.
4. If `now - T > kRingTimeoutMs`, the fire is stale: only reschedule. Otherwise:
   - `ids = dueAlarms(list, T)`, or the snooze's alarm when T matches `snooze.untilMs`
   - enter Ring(ids), `Ringer::start(sound of first id)`, `setKeepAwake(true)`
   - note `launchedByAlarm_ = true`
5. Reschedule immediately, so a later alarm is not lost if this ring is never answered.

### Fire, warm (activity alive, backgrounded or foreground)
`singleTask` → `onNewIntent` → `setIntent(intent)` (MainActivity) → the activity resumes →
`onAppForegrounded()` → the same steps 3–5. If the app was already in the foreground,
`onAppForegrounded` may not fire. To cover that, `onAppForegrounded` **and**
`onHostFocusGained` both call `checkFire()`. `takeFireExtra` removes the extra, so the
handling is idempotent.

### Dismiss / Snooze / Timeout
- **Dismiss:** `Ringer::stop` → `afterRing(ids)` (one-shot alarms disabled) → clear the snooze → save → reschedule → `setKeepAwake(false)` → back to Main → `moveTaskToBack()` if `launchedByAlarm_`.
- **Snooze:** `Ringer::stop` → `snooze = {ids[0], now + kSnoozeMs}` → save `snooze.txt` → reschedule → the same exit as Dismiss. `afterRing` is deferred until the snoozed ring is dismissed.
- **Timeout:** on a tick, `now - ringStart ≥ kRingTimeoutMs` → Dismiss.

### Reboot / force-stop
The OS drops the alarm, and nothing re-arms it until the app is opened (ADR-005). On open,
the schedule step runs.

## Files on device

`app_paths::stateDir()` = `/data/user/0/io.nava.simpleclock/files/`

### alarms.txt
```
simpleclock-alarms v1
next 4
3 07 00 31 1 - Work%20days
1 09 30 0 0 /storage/emulated/0/Music/song.flac Weekend%20maybe
```

- **Header line:** exactly `simpleclock-alarms v1`.
- **`next N`:** the next id to assign.
- **Alarm lines:** `id HH MM daysMask enabled sound label`.
  - `daysMask` is decimal; bit 0 = Mon … bit 6 = Sun; 0 = once.
  - `enabled` is 0 or 1.
  - `sound` is `-` for the built-in tone, otherwise an absolute path.
  - `label` may be empty.
  - `sound` and `label` are percent-escaped: `%`→`%25`, space→`%20`, newline→`%0A`.
- Any deviation means the parse fails (ADR-009).

### snooze.txt
`alarmId untilEpochMs`, or the file is absent.

## Build targets (android/CMakeLists.txt)

| Target | From | Linked into `simple_clock` |
|---|---|---|
| `clock_core` | `core/` | yes |
| `app_shell`, `app_shell_android` | `framework/vk_canvas/app_shell` | yes |
| `vk_canvas_engine` + `vk_canvas_text` | `framework/vk_canvas/core` | yes |
| `ae_core` | `framework/audio_engine` (header-only) | yes |
| `ae_flac`, `ae_mp3` | audio_engine, M2 (`AUDIO_ENGINE_BUILD_DECODERS ON`) | M2 |
| `arc_fs` | `framework/archive_engine/core`, M2 | M2 |
| shader targets | `vce_compile_slang*` → `app/src/main/assets/shaders/*.spv` | `add_dependencies` |
| NDK | `android log aaudio` (vulkan comes through vk_canvas) | yes |

Compiled straight into the `.so`:
- `framework/vk_canvas/platform/android/android_platform.cc`
- `${ANDROID_NDK}/sources/android/native_app_glue/android_native_app_glue.c`

## JNI surface (all of it)

C++ → Java (from `platform/android/`, on the glue thread):

| Call | Where |
|---|---|
| `Context.getSystemService("alarm")` → `AlarmManager` | `alarm_scheduler.cc` |
| `AlarmManager.setAlarmClock(AlarmClockInfo, PendingIntent)`, `cancel(PendingIntent)`, `canScheduleExactAlarms()` (API 31+) | `alarm_scheduler.cc` |
| `PendingIntent.getActivity(Context, int, Intent, int)` | `alarm_scheduler.cc` |
| `new Intent(Context, Class)`, `putExtra(String,String)`, `addFlags`, `setAction` | `alarm_scheduler.cc` |
| `Activity.startActivity(Intent(Settings.ACTION_REQUEST_SCHEDULE_EXACT_ALARM, package:…))` | `alarm_scheduler.cc` |
| `Activity.getIntent()`, `Intent.getStringExtra`, `Intent.removeExtra` | `intent_bridge.cc` |
| `Activity.moveTaskToBack(true)` | `intent_bridge.cc` |
| (app_shell) `setKeepScreenOn`, `externalStorageRoot`, the storage permission | via `Host` / `activity::` / `storage_permission.hh` |

Java → C++: none of our own. AppShellActivity's own IME callbacks are app_shell's business.
