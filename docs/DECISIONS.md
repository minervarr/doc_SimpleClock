# Decisions (ADRs)

These are decided. Do not ask the user to reconsider them. To change one, add a new ADR that
supersedes it and give the reason. New decisions taken during implementation go at the
bottom, numbered from 015 upward.

Format: **Decision**, then *Why*, then *Consequences*.

---

### ADR-001: Identity
- **Decision:**
  - Package and applicationId `io.nava.simpleclock`; launcher label "Clock".
  - Native library and CMake target `simple_clock`. This is also the `android.app.lib_name` and the `System.loadLibrary` argument.
  - app_shell log tag `simple_clock`; `android_main` log tag `ClockMain`.
- *Why:* follows the sibling projects (`io.nava.videoplayer`, `io.nava.matrixplayer`). The repo name is simpleClock.
- *Consequences:* the three library names must match. A mismatch shows up as a black screen or an `UnsatisfiedLinkError`.

### ADR-002: One activity, MainActivity, with Java only through JNI
*(Amended by ADR-021: still one ACTIVITY; a receiver and a service were added.)*
- **Decision:**
  - The app has exactly one Android component: `io.nava.simpleclock.MainActivity extends io.nava.appshell.AppShellActivity` (which is a NativeActivity).
  - Its whole body is `static { System.loadLibrary("simple_clock"); }` plus an `onNewIntent` override that calls `setIntent(intent)`.
  - There are no services, BroadcastReceivers, ContentProviders or other activities.
  - Every other Android API is called from C++ through JNI in `platform/android/`.
- *Why:* the user's requirement. `onNewIntent` is needed because `AppShellActivity` does not override it, so with `singleTask` a second alarm intent would never become visible to `getIntent()`.
- *Consequences:*
  - Background work is impossible except through AlarmManager launching the activity itself.
  - See ADR-003 and ADR-005.

### ADR-003: Scheduling with AlarmManager.setAlarmClock and an activity PendingIntent
- **Decision:**
  - Use `AlarmManager.setAlarmClock(new AlarmClockInfo(triggerMs, showIntent), operation)`.
    - `operation = PendingIntent.getActivity(ctx, 0, intent(MainActivity) + string extra "clock_fire" = trigger epoch ms, FLAG_UPDATE_CURRENT | FLAG_IMMUTABLE)`
    - `showIntent` is the same intent without the extra (requestCode 1).
  - Exactly **one** OS alarm exists at a time: the earliest next fire across all enabled alarms and the pending snooze, as computed in core.
  - Every change reschedules (same requestCode = replace). With nothing enabled, the alarm is cancelled.
- *Why:*
  - `setAlarmClock` is exempt from Doze and is the API intended for alarm clocks.
  - The system shows the alarm icon and next alarm in the status bar and lock screen.
  - An activity PendingIntent needs no receiver (ADR-002).
  - One OS alarm keeps the OS state trivially consistent with ours.
- *Consequences:*
  - On fire, the app must work out *which* alarms are due from its own list (`dueAlarms`).
  - The extra only says "it is time T".

### ADR-004: Permissions
- **Decision:**
  - M1: `USE_EXACT_ALARM`, plus `SCHEDULE_EXACT_ALARM` with `android:maxSdkVersion="32"`.
  - M2 adds `MANAGE_EXTERNAL_STORAGE`.
  - Nothing else: no notifications, no foreground service, no wake lock, no vibrate.
- *Why:*
  - `USE_EXACT_ALARM` (API 33+) is granted at install for alarm-clock apps.
  - On API 31–32, `SCHEDULE_EXACT_ALARM` is granted by default but can be revoked, which is why `canScheduleExactAlarms()` is checked and the settings screen offered.
  - Below 31 no permission is needed.
  - Sideload-only, so Play policy does not apply.
- *Consequences:* the exact-alarm banner on the main screen (UI.md).

### ADR-005: Reboot loses alarms; launching from the alarm is a must-verify risk
- **Decision:**
  - No BOOT_COMPLETED receiver, because ADR-002 forbids it.
  - Alarms are rescheduled on every app start and foreground, and the main screen states "Open Clock once after a reboot to re-arm alarms".
  - Force-stop also clears alarms (an OS rule).
- *Why:* this is the only way to honour "MainActivity and nothing more".
- **Risk:**
  - Android 10+ restricts background activity starts.
  - Alarm-clock PendingIntents delivered by AlarmManager are expected to be allowed (the alarm-clock exemption), but this must be **proven on a device** in M1.7.
  - If the activity does not appear when the alarm fires (screen off, app killed, Android 14+), that is a **hard stop**:
    1. Record the device and Android version and the logcat lines here as ADR-015.
    2. Report to the user.
    3. Do not add a receiver, a full-screen-intent notification or a service without them.
- *Consequences:* the TESTING.md device checklist has explicit lines for this.

### ADR-006: SDK levels, ABIs and build type
- **Decision:**
  - minSdk **28**, compileSdk 36, targetSdk 36.
  - NDK `29.0.14206865`, CMake 3.22.1, AGP 9.2.0, Gradle 9.5.0, Groovy DSL.
  - ABIs `arm64-v8a` and `armeabi-v7a` as split APKs, with no universal APK.
  - Native code is always built `-DCMAKE_BUILD_TYPE=Release`.
- *Why:*
  - `AAUDIO_USAGE_ALARM` and `setContentType` need API 28.
  - The other versions match the sibling projects and the toolchain installed on this machine.
  - Release native code avoids the Debug-only desktop test blocks inside the framework.
- *Consequences:* to test x86_64 on an emulator, add the ABI locally. Do not commit it unless needed.

### ADR-007: Audio through an app-owned AlarmSink
- **Decision:**
  - `platform/android/alarm_sink.cc` implements `ae::AudioSink` (`framework/audio_engine/core/include/core/audio_sink.h`) over AAudio.
    - Its shape comes from `backends/aaudio/aaudio_sink.cpp`.
    - It adds `AAUDIO_USAGE_ALARM` and `AAUDIO_CONTENT_TYPE_SONIFICATION`.
  - A `Ringer` thread feeds it.
  - M1's sound is a tone synthesized in core (`renderTone`); no audio asset ships.
  - `ae::Engine` is not used.
- *Why:*
  - `ae::AAudioSink` never sets a usage, so it would play on the media stream, which users often keep muted at night.
  - `ae::Engine` and its C ABI are not exported as CMake targets.
  - Generating the tone in core is testable and avoids an asset pipeline.
- *Consequences:*
  - Moving usage into audio_engine is a Backlog item.
  - M1 links only `ae_core` (headers) plus the NDK `aaudio` library, with `AUDIO_ENGINE_BUILD_DECODERS OFF`.
  - `ae_usb`/`usb1` still build, because audio_engine's root CMakeLists always defines them. That is harmless; they are simply not linked.

### ADR-008: The UI is plain Canvas with its own small widgets
- **Decision:**
  - Draw with `vk_canvas`'s `Canvas` (rects, rounded rects, MSDF text).
  - Hit-testing lives in `gui/src/widgets.*`, not in the `vk_canvas_ui` toolkit.
  - Portrait, dark (`#0A0A0A` background), 24-hour clock, no waiting animations.
  - Fonts come from the `assets/fonts` submodule through an allowlist copy of `newcomputermodern/NewCM10-Regular.otf` (text) and `newcomputermodern/NewCMMono10-Regular.otf` (digits) into `assets/fonts/` in the APK.
  - `android/generated/ui_min_text_size.gen.h` is a stand-in that sets 18.0f.
- *Why:*
  - Four screens with a few buttons do not justify an immediate-mode toolkit and its state store.
  - Monospaced digits stop the clock from jittering.
  - The allowlist copy keeps the APK small (the fonts submodule is about 123 MiB).
- *Consequences:* if a face is added, add it to the copy list in the same change, or text renders blank.

### ADR-009: Persistence in plain text files in private storage
- **Decision:**
  - `alarms.txt` and `snooze.txt` live in `app_paths::stateDir()` (= `internalDataPath/`).
  - The format is versioned (`simpleclock-alarms v1`, see ARCHITECTURE.md).
  - Writes go to a `.tmp` file, then `rename`.
  - A parse failure loads an empty list, logs it, and keeps the bad file as `alarms.txt.bad`.
- *Why:* there are only a handful of records, so no database is needed; the files are human-readable in `adb shell run-as`; and the rename is atomic on ext4.
- *Consequences:* the `sound` field exists from v1, so M2 needs no format bump.

### ADR-010: Local time is injected into core
- **Decision:** core computes with epoch milliseconds and a `TimeConv { toEpochMs(LocalTime), toLocal(ms) }`. The production implementation uses `mktime` with `tm_isdst=-1` and `localtime_r`.
- *Why:*
  - Tests can switch `TZ` to exercise DST.
  - bionic's `localtime_r` follows the system time zone.
- *Consequences:*
  - DST rule: a wall time that does not exist fires at the first valid minute after it.
  - A wall time that occurs twice fires once, at its first occurrence.
  - A time-zone change while an alarm is scheduled is handled by rescheduling on every foreground. This is a known gap if the app is never opened; record it in TESTING.md as a limitation.

### ADR-011: M2 file access with All-files access and an in-app browser
- **Decision:**
  - `MANAGE_EXTERNAL_STORAGE` is requested only when the user opens "Choose sound", through `request_all_files_access(app)`.
  - `AndroidHost` is always created with `requestAllFilesAccess=false`.
  - The in-app browser uses `arc::fs::listDir`. It is rooted at the external storage root and starts in `Music/`.
  - It shows directories plus `.flac`/`.mp3` files.
  - Decoders are `ae::FlacDecoder` and `ae::Mp3Decoder`, chosen by magic bytes.
  - A linear resampler in core is inserted if AAudio grants a different rate.
  - The file loops until Dismiss or the timeout.
- *Why:*
  - There is no SAF anywhere in the framework (`Host::pickDirectory` is a stub), and a SAF picker would need `onActivityResult` Java plumbing.
  - All-files access is what the sibling apps use (sideload-only).
  - The archive_engine fs module is exactly what a browser needs.
- *Consequences:*
  - Permission is checked again at ring time, and the app falls back to the tone if it is missing (ADR-007, rule 4 in CLAUDE.md).
  - `ARC_BUILD_ARCHIVE` must be OFF, otherwise it downloads libarchive.

### ADR-012: Behaviour constants
- **Decision:**
  - Snooze 5 min; ring auto-stop after 10 min (counts as Dismiss).
  - Tick timer 1000 ms, only while foregrounded (app_shell has a single timerfd, so the ring timeout is checked inside the same tick).
  - Keep the screen on while ringing through `Host::setKeepAwake(true)`.
  - After Dismiss or Snooze of a ring that launched the activity, call `moveTaskToBack(true)` so the user returns to the lock or home screen.
- *Why:* these are common alarm-clock defaults; there is no settings screen in scope.
- *Consequences:* they are defined as constants in core (`kSnoozeMs`, `kRingTimeoutMs`), and are trivially changeable later.

### ADR-013: Git through git_wrapper
- **Decision:**
  - Commits and pushes use `git_wrapper commit|push|save`.
  - Plain git is allowed only for read-only inspection (`status`, `diff`, `log`) and for `submodule add/update/init`, because the wrapper has no verbs for these.
  - Commit after every roadmap step.
  - Push only when the user asks.
- *Why:* the user's global rule. The wrapper forces the nava identity and strips trailers.
- *Consequences:* commit messages carry no `Co-Authored-By` lines (the wrapper strips them anyway).

### ADR-014: Tests are plain assert executables, and desktop-only
- **Decision:**
  - Each core module gets `tests/<module>_test.cc`, with `#undef NDEBUG` and `assert`.
  - They are built only when `CMAKE_BUILD_TYPE=Debug` by the root `CMakeLists.txt`, and registered with `add_test`.
  - No gtest, no ctest fixtures, nothing from the NDK or Vulkan.
  - Android behaviour is verified by the device checklists in TESTING.md.
- *Why:* this is the sibling-project convention; the tests run in about a second with no dependencies.
- *Consequences:* logic that needs testing must live in core (rule 1 in CLAUDE.md).

---

## Decisions taken during implementation

(Agent: add ADR-015 and later here, in the same format.)

### ADR-015: ADR-005 device result: the activity is NOT launched when the alarm fires (hard stop)
- **Result (2026-12-04): FAIL.**
  - **Device:** Android emulator (AVD `simpleclock_test`, Pixel 6 profile, x86_64, image `android-37.2 google_apis_ps16k`), Android 17, API 37. The physical phone was unreachable.
  - **Steps:**
    1. Install the debug APK.
    2. Add a one-time alarm 2 min ahead through the UI. `dumpsys alarm` then showed it armed: `RTC_WAKEUP … tag=*walarm*:io.nava.simpleclock.FIRE … exactAllowReason=policy_permission`, with an `Alarm clock:` entry and `operation=…startActivity`.
    3. Press Home, then `am kill io.nava.simpleclock` (the process was confirmed gone).
    4. Press Power (the screen was `Asleep`).
  - **At 13:14:00.002, system_server logged:**
    ```
    E ActivityTaskManager: Background activity launch blocked! goo.gle/android-bal [callingPackage: io.nava.simpleclock; callingPackageTargetSdk: 36; … callingUidProcState: NONEXISTENT; … intent: Intent { act=io.nava.simpleclock.FIRE flg=0x30000000 xflg=0x4 cmp=io.nava.simpleclock/.MainActivity (has extras) }; … balAllowedByPiCreator: BSP.NONE; resultIfPiCreatorAllowsBal: BAL_BLOCK; … realCallingPackage: android.uid.system:1000; … realCallingUidProcState: PERSISTENT; … balAllowedByPiSender: BSP.NONE; resultIfPiSenderAllowsBal: BAL_BLOCK; realCallerStartMode: MODE_BACKGROUND_ACTIVITY_START_DENIED]
    I ActivityTaskManager: } of invisible launch ActivityRecord{… io.nava.simpleclock/.MainActivity t-1}
    I ActivityTaskManager: START u0 {act=io.nava.simpleclock.FIRE …} with LAUNCH_SINGLE_TASK from uid 10230 (io.nava.simpleclock) (realCallingUid=1000) (BAL_BLOCK) result code=3
    ```
  - **After the fire:** no `io.nava.simpleclock` process, the screen still `Asleep`, no `ClockMain` line, and no sound.
- **Meaning:** the alarm-clock exemption assumed in ADR-005 does not apply on API 37. AlarmManager sends the PendingIntent with background starts denied (`realCallerStartMode: …DENIED`), and the app has no privilege that would allow the start (`resultIfPiCreatorAllowsBal: BAL_BLOCK`).
  - *Inferred, not tested:* `ActivityOptions` opt-ins on the PendingIntent would therefore not help.
  - *Inferred, not tested:* the supported routes are a full-screen-intent notification (a notification permission, and in practice a receiver) or SYSTEM_ALERT_WINDOW. Both are outside ADR-002 and ADR-004.
- **Not yet tested:** a physical phone; the app in the background but not killed; the screen on and unlocked. The killed + locked case alone is the ADR-005 failure condition.
- **Addendum (2026-12-04, same emulator), the "not yet tested" cases:**
  - **App in the foreground, screen on:** PASS. A one-time alarm fired at 13:31:00.005: `RING ids=[2] launchedByAlarm=0`, the Ring screen showed, and `dumpsys audio` listed an AAudio player `usage=USAGE_ALARM … state:started sampleRate=48000`. (The tone itself was not heard: an emulator, so the audibility and the alarm-volume check are still open.)
  - **Snooze:** PASS. Tapping Snooze logged `next fire 13:41 (snooze)`, wrote `snooze.txt`, and `dumpsys alarm` showed the 13:41 entry.
  - **App backgrounded (Home), process still alive (pid 15588):** FAIL. The snooze fire at 13:41:00.518 was refused with `Background activity launch blocked`, so there was no ring. This means the failure is **not limited to a killed app**: on API 37 the PendingIntent activity launch works only while the app is visible.
- **Physical device (2026-12-04): CONFIRMED, both flavors.**
  - **Device:** Samsung SM-S918B (Galaxy S23 Ultra), Android 16, API 36, One UI, wireless adb. Samsung Clock was not installed on it.
  - **generic** (`io.nava.simpleclock`): one-time alarm armed for 16:16 (`dumpsys alarm` showed the `FIRE` entry), app sent Home, screen off. At 16:16:00.022: `Background activity launch blocked! … callingPackage: io.nava.simpleclock … callingUidProcState: CACHED_ACTIVITY … (BAL_BLOCK) result code=3`. No ring.
  - **samsung** (`com.sec.android.app.clockpackage`, debug-signed): same procedure, armed for 16:19. At 16:19:00.016: the same `Background activity launch blocked!` for `callingPackage: com.sec.android.app.clockpackage`, `BAL_BLOCK`. No ring. The package name alone gives no exemption.
  - `dumpsys alarm` for the samsung build listed an `Alarm clock:` entry. The status-bar icon was not checked visually this run.
- **Status:** RESOLVED by ADR-021 (the user chose the receiver + foreground service route on 2026-12-04). Originally: hard stop, waiting for the user's decision, per ADR-005 step 3. The `go` the user typed after the hook-driven continuation is not a choice among the options, so none was implemented.

### ADR-016: Schedule details (namespace, DST, due-alarm matching)
- **Decision:**
  - Core lives in `namespace sc`, not `clock`: `namespace clock` would collide with the C library function `::clock()` as soon as `<ctime>` is included.
  - DST spring-forward: a nonexistent wall time fires at local midnight + the elapsed wall minutes, i.e. shifted forward by the gap (02:30 → 03:30, as TESTING.md states). Computed explicitly rather than trusting `mktime(tm_isdst=-1)`, whose answer for a nonexistent time differs between libcs (glibc vs bionic).
  - DST fall-back: the earlier of the two instants (probing 1 h and 30 min back).
  - `dueAlarms(fireMs)`: of the enabled alarms whose fire time is within ±60 s of `fireMs`, only those at the instant **closest** to `fireMs` are due.
  - A snooze wins a tie with an alarm at the same instant; a snooze at or before now is ignored.
- *Why:* a plain ±60 s window would sweep a 07:01 alarm into a 07:00 ring (and mark it handled). The OS delivers the fire at the exact trigger time, so "closest" always picks the intended minute.
- *Consequences:* covered by `tests/schedule_test.cc` under UTC and America/New_York.


### ADR-017: Snoozing a grouped ring finishes the other alarms of the group
- **Decision:** when a ring with several alarms (same minute) is snoozed, `Snooze` records `ids[0]` as specified, and `afterRing` is applied **now** to the other ids.
- *Why:* the snooze records a single id. When it fires, `dueAlarms` at the snooze time finds nothing else, so the other one-shot alarms would never be disabled and would ring again the next day.
- *Consequences:* repeating alarms are unaffected (afterRing leaves them alone); a dismissed snooze disables `ids[0]` if it is one-shot, as before.

### ADR-018: Back key routed through an app-side input hook
- **Decision:**
  - `platform/android/back_key.cc` wraps `android_app::onInputEvent` (installed by AndroidHost's constructor) and claims `AKEYCODE_BACK` when the screen is not Main, calling `ClockView::onNavBack` on key-up. Every other event goes to AndroidHost's handler unchanged.
  - The manifest sets `android:enableOnBackInvokedCallback="false"` on the application.
- *Why:*
  - At the pinned commit, `AndroidHost` handles only motion events and never calls `AppView::onNavBack` on Android, so Back on the Ring screen would background or finish the activity mid-ring, and Back on Edit would not mean Cancel (UI.md).
  - With targetSdk 36, predictive back is the default and `KEYCODE_BACK` is not dispatched to the window at all; opting out restores the key event so the hook can see it. (Inferred from the Android 16 behaviour-change notes, not yet verified on a device.)
  - Framework submodules may not be edited (CLAUDE.md rule 5).
- *Consequences:* Backlog: forward Back to `onNavBack` in app_shell's AndroidHost, then delete `back_key.*` and the manifest attribute. On Main, Back keeps the OS default.

### ADR-019: Browser "Select" writes the Edit draft; Save persists it
- **Decision:**
  - Select in the browser stores the absolute path in the Edit screen's draft alarm and returns to Edit. The alarm (and `alarms.txt`) is written when the user taps Save, like every other field.
  - "Built-in tone" (the first row) clears the draft's sound the same way.
  - The browser is a sub-screen of Edit: Back walks Up and, at the storage root, returns to Edit (UI.md).
  - The external storage root comes from app_shell's `activity::external_storage_root()`, through `platform/android/storage.*` so gui never sees `android_app*`.
- *Why:* ROADMAP M2.4 says Select "stores the absolute path in `Alarm::sound` and saves". Writing the stored alarm immediately would make Edit's Cancel only half cancel (the sound would stick, the time would not), and a new alarm has nothing stored to write yet. One rule, Save persists, covers both.
- *Consequences:* a sound picked and then cancelled out of Edit is discarded, like any other unsaved edit.

### ADR-020: Two product flavors: `generic` and `samsung` (Samsung Clock package takeover)
- **Decision:**
  - Gradle flavor dimension `distro`: `generic` has applicationId `io.nava.simpleclock`; `samsung` has `com.sec.android.app.clockpackage`.
  - Only the applicationId differs. Namespace, `MainActivity` class, manifest, native code and the `io.nava.simpleclock.FIRE` action string are shared; the package name is read from the Context at run time.
  - Build with `assembleGenericDebug` / `assembleSamsungDebug`. Outputs: `app/build/outputs/apk/<flavor>/debug/app-<flavor>-<abi>-debug.apk`.
- *Why:*
  - Source: `clockSamsungReversed/analysis/DEVICE_HANDOFF.md` (static analysis plus a test on an SM-S918B, as that document reports it, not re-verified here). One UI's SystemUI shows the status-bar alarm icon only when the `AlarmClockInfo.showIntent` creator package is `com.sec.android.app.clockpackage` or `com.google.android.deskclock`. Under any other package the alarm works but the icon is hidden.
  - The same document reports the live launcher icon cannot work: One UI also requires a platform signature. So the samsung flavor adds no `LiveIconSupport` meta-data or `LiveIconLoader`.
- *Consequences:*
  - The samsung flavor cannot coexist with Samsung Clock, and Android refuses to install it over one signed differently. Use it only on a device where Samsung Clock was uninstalled (`adb uninstall com.sec.android.app.clockpackage`, which restores nothing).
  - Samsung Clock also answers system intents (`SET_ALARM`, `SHOW_ALARMS`, Bixby). The samsung flavor does not: see the Backlog line.
  - Not yet verified on a device: the build only. ADR-015 (background launch blocked) is independent of the flavor and still stands.

### ADR-021: Ring from a receiver + foreground service (supersedes ADR-002/004/005 on components)
- **Decision (the user approved it on 2026-12-04, after ADR-015 was confirmed on the S23 Ultra, API 36, and on the API 37 emulator):**
  - `setAlarmClock` now fires a **broadcast** to `AlarmReceiver` (not an activity `PendingIntent`). The `showIntent` (status-bar icon) stays an activity intent.
  - `AlarmReceiver` calls `startForegroundService(AlarmService)`. `AlarmService` (foreground type `mediaPlayback`) posts an ongoing `CATEGORY_ALARM` notification with a **full-screen intent** to `MainActivity` (extra `clock_fire`), takes a partial wake lock, and calls C++.
  - **The service starts the sound** (`Ringer::shared()`, alarm stream), so a ring is never silent even when the full-screen intent only shows as a heads-up (phone unlocked). The activity, when it gets on screen, **adopts** the ring (`ring_service::adopt()`), shows the Ring screen and does the dismiss/snooze bookkeeping, then stops the service through `IntentBridge::stopAlarmService()`.
  - If nobody opens the app, the service's own 10-minute timeout dismisses the ring (`afterRing`, clear snooze, save, re-arm) so repeating alarms keep working.
  - All logic stays in C++: `platform/android/ring_service.cc` (JNI `nativeFire`/`nativeTimeout`/`nativeStop`), `core/state_io` (shared alarms.txt/snooze.txt I/O), `sc::dueForFire` (shared "which alarms ring" rule). The Java classes only own Android lifecycle.
  - New permissions: `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK`, `USE_FULL_SCREEN_INTENT`, `POST_NOTIFICATIONS` (requested once at startup on API 33+; without it the full-screen intent is dropped but the sound still plays), `WAKE_LOCK`.
- *Why:* ADR-015. Android refuses to start an activity from the background, even for an alarm clock, on API 36 and 37. A broadcast to a manifest receiver, then a foreground service, is the documented route and what Samsung Clock does (`clockSamsungReversed/analysis/REPORT.md` TL;DR 3).
- *Consequences:*
  - Still ONE activity. `CLAUDE.md` rule 3 and the hard-stop list are updated: a receiver and one service are now allowed; a second activity, or any other service/receiver, is still a hard stop.
  - `MainActivity.java` is unchanged.
  - Verified on the API 37 emulator (app backgrounded + screen off, and `am kill` + screen off): rings, notification and service gone after Dismiss/Snooze. The physical phone was offline for this run: see TESTING.md.
  - Not done: Dismiss/Snooze buttons on the notification itself; a reboot receiver (still Backlog).

### ADR-022: Speak the time (details in docs/SPEAK_TIME.tex)
- **Decision:**
  - Every quarter hour, inside a user window (default 07:00-22:00, may wrap midnight), say the time (24 h, local zone) with the user's recorded clips `h00..h23` + `m00/m15/m30/m45`, only while the screen is off, no alarm rings and no call is active.
  - Plays on the alarm stream through `AlarmSink` (media volume irrelevant; shares the alarm slider); the app never changes system volume.
  - A second OS alarm (`setExactAndAllowWhileIdle`) sends action `SPEAK` to the existing `AlarmReceiver`; C++ (`nativeSpeakSlot`, core `shouldSpeak`) decides; `AlarmService` stays up as a foreground service with a low-importance notification while the mode is on.
  - A missing clip means silence (never half a sentence); the main screen shows the count.
- *Why:* the user wants to hear the time without looking at the phone; the window avoids night announcements; the notification is the supported way to survive background limits.
- *Consequences:* no new component (ADR-021 pair only). New permission `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` (sideload only). No reboot receiver. Rule 4 (never ring silently) covers alarms only, not announcements. Device behaviour of the long-lived service is unverified (TESTING.md).

### ADR-023: Spanish template with bundled clips (supersedes the clip set of ADR-022)
- **Decision:**
  - The announcement is one fixed Spanish template with no special cases: "Son las" + hour + "horas" + "y" + minute phrase + "minutos". 01:xx is therefore "son las una horas ...", on purpose.
  - Minute phrases: :00 `h00`, :15 `h15`, :30 `treinta`, :45 `cuarenta y h05` (the hour clips double as cero, quince, cinco).
  - 30 clips: `son_las`, `h00..h23`, `horas`, `y`, `minutos`, `treinta`, `cuarenta` (`sc::allClipNames()`). The `mMM` clips of ADR-022 are no longer used.
  - The clips ship inside the APK (`assets/voice/*.flac`). The activity unpacks them to `<stateDir>/voice_bundled/` (`prepareBundledClips`), because the receiver/service have no AssetManager and `FileSource` opens paths only. A clip in the user's voice folder overrides the bundled one, so the user-clip capability stays.
  - The gap between clips drops from 120 ms to 60 ms (inferred: number phrases sound choppy with a long gap; to be checked by ear).
  - A clip with no file plays 400 ms of silence instead of aborting the announcement (the artist's recording is incomplete for now). This replaces the "missing clip means silence, never half a sentence" rule of ADR-022. If no clip exists at all, nothing plays.
  - Bundled so far (from `assets/audioRecordings/ninoska`, not tracked): `h00 h02 h04..h23 treinta cuarenta`. Not recorded yet: `h01 h03 son_las horas y minutos`.
- *Why:* the user supplies the recordings and a non-technical end user must not copy files by hand.
- *Consequences:* a build without `assets/voice/` reports 30 clips missing and stays silent. Unpacking happens when the app opens the Speak screen or applies the settings, so a fresh install needs the app opened once (same limit as the missing boot receiver).
