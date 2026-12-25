# Testing

There are two layers:
- **Desktop unit tests** for everything in `core/` (fast, deterministic).
- **Device checklists** for everything that involves Android.

A milestone is done only when both pass, or when the device items are listed as blocked in
ROADMAP.md.

## Unit tests (`tests/`, ADR-014)

Each file starts with `#undef NDEBUG` and `#include <cassert>`, then has a `main()` that
runs every case and prints `OK <name>`. The tests are registered with `add_test`. Tests
that need a time zone call `setenv("TZ", "...", 1); tzset();` themselves.

| Test | Covers | Milestone |
|---|---|---|
| `smoke_test` | build plumbing | M0 |
| `schedule_test` | nextFireMs (later today / passed → tomorrow / weekday mask / Sun→Mon wrap / disabled), nextFire grouping + snooze precedence, dueAlarms ±60 s, afterRing one-shot disable, DST spring-forward (America/New_York 2026-03-08 02:30 → fires 03:30), DST fall-back (2026-11-01 01:30 fires once), UTC baseline | M1 |
| `alarm_store_test` | round-trip (labels with space/`%`/UTF-8/empty), nextId kept, bad header/truncated line/garbage → false + empty | M1 |
| `tone_test` | chunked == one-shot, peak ≤ 0.5 FS, silent gaps exactly 0, pattern period 1.4 s at 44100 and 48000 | M1 |
| `file_filter_test` | isAudioFile case-insensitivity, hidden entries removed, dirs-first, case-insensitive sort, parentWithin never escapes root | M2 |
| `resample_test` | equal rates pass through, 44100→48000 frame counts, chunked == one-shot, no overflow at ±32767 | M2 |

Run them:

```bash
cmake -S . -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug && cmake --build build/debug && ctest --test-dir build/debug --output-on-failure
```

## Device checklists

Use one phone. Record the model and Android version in §Results. Keep `adb logcat -s ClockMain:V AndroidHost:V simple_clock:V` open while testing.

Set alarms 2 minutes ahead unless stated otherwise. `adb shell dumpsys alarm | grep -A3 io.nava.simpleclock` must show our alarm with the expected time after every change.

### M0
- [x] The app opens full-screen and dark; the time ticks every second; the date is correct.
- [x] Home → reopen: there is no black frame and the clock is current.
- [x] Lock → unlock while open: no crash, and the clock resumes.
- [x] Rotate the device: it stays portrait, with no restart (no repeated `phase 1/5` in logcat).

### M1
- [ ] Create an alarm; it shows in the list; `dumpsys alarm` lists it; the status-bar alarm icon appears.
- [ ] **Foreground:** it fires while the app is open → Ring screen, and the tone plays.
- [ ] **Backgrounded** (Home): it fires → the activity comes to the front and rings.
- [ ] **Swiped from recents:** it fires and rings (cold path, `phase 1/5` in logcat).
- [ ] **Killed** (`adb shell am kill io.nava.simpleclock` after Home): it fires and rings.
- [ ] **Screen off + locked:** it fires → the screen turns on, the Ring screen shows over the keyguard, and Dismiss works without unlocking.
- [ ] **Doze** (`adb shell dumpsys deviceidle force-idle`, screen off): it fires on time (±1 min).
- [ ] **Alarm volume:** media volume 0 and alarm volume max → audible. Alarm volume low → quieter.
- [ ] **Snooze:** rings again 5 min later; `dumpsys` showed the snooze time in between.
- [ ] **Dismiss** of a one-shot alarm → its toggle is off afterwards. A repeating alarm stays on, and the next fire is on the next selected day.
- [ ] **Timeout:** left ringing, it stops after 10 min and the next fire is scheduled.
- [ ] **Two alarms at the same minute:** one ring, and both are handled on Dismiss.
- [ ] **Edit while scheduled:** change the time → `dumpsys` shows the new time and only one entry.
- [ ] **Disable all** → `dumpsys` shows no alarm for the package.
- [ ] **Persistence:** add 3 alarms, force-stop, reopen → all 3 are present and rescheduled.
- [ ] **Stale intent:** rotate or resume after a dismissed ring → it does not ring again.
- [ ] **ADR-005 check:** the cold, killed and locked cases above all launched the activity. If any did not, this is a **hard stop**: record ADR-015 and report.

### M2
- [ ] Open the Browser without access → the explanation shows; Grant → system settings → back → the list loads.
- [ ] Navigate into folders, Up stops at the root, and only `.flac`/`.mp3` files and directories are listed.
- [ ] A preview plays on the alarm stream and stops on Cancel, Select, or after 10 s.
- [ ] A **FLAC** alarm rings with the song, loops, and Dismiss stops it.
- [ ] An **MP3** alarm rings with the song.
- [ ] A song whose rate is neither 48000 nor 44100 (e.g. 96000 FLAC) plays at the correct pitch.
- [ ] **File deleted** after selection → it rings with the tone, and the Ring screen shows the fallback note.
- [ ] **Access revoked** in settings → it rings with the tone.
- [ ] **Corrupt file** (rename a .txt to .mp3) → it rings with the tone.
- [ ] Switching back to "Built-in tone" works and persists.
- [ ] All M1 fire-path checks still pass with a file sound (spot-check: killed + locked).

## Results

| Date | Milestone | Device | Android | Result / notes |
|---|---|---|---|---|
| 2026-12-04 | M0–M2 | — | — | Not run: the wireless-adb phone (192.168.18.59) dropped off the network before the first install and never came back. Desktop `ctest` 6/6 green; APK built and passed the BUILD.md sanity checks. See ROADMAP §Blocked on device. |
| 2026-12-04 | M1 (ADR-005) | Emulator, Pixel 6 profile, x86_64 | 17 (API 37) | **FAIL, hard stop.** The UI works (Main, Edit, stepper, Save) and the alarm is armed. With the app killed and the screen off, the fire was refused: `Background activity launch blocked … BAL_BLOCK`. No launch, no sound. Details in DECISIONS ADR-015. |

## Known limitations (by design)

- Alarms are lost after a reboot or force-stop until the app is opened (ADR-005).
- A time-zone change takes effect at the next app foreground (ADR-010).
| 2026-12-04 | M0 | Emulator, Pixel 6 profile, x86_64 | 17 (API 37) | **PASS.** Opens dark full-screen, clock ticks (13:26:58 → 13:27:16 across screenshots), Home → reopen current, lock/unlock and forced landscape → portrait without restart (one `phase 1/5` in logcat). Emulator only, not a physical phone. |
| 2026-12-04 | M1 (partial) | Emulator, x86_64 | 17 (API 37) | Foreground fire PASS (Ring screen, AAudio `USAGE_ALARM` started at 48 kHz); Snooze PASS (re-armed +5 min, `snooze.txt`). **Backgrounded-but-alive fire FAIL** (`Background activity launch blocked`), which widens ADR-015. Not run: audibility, volume, Doze, dismiss, timeout, repeat days, persistence, all of M2. |
| 2026-12-04 | M2 (partial) | Emulator, x86_64 | 17 (API 37) | App in foreground, alarms written to `alarms.txt` directly, all-files access via `appops`. **PASS:** 96 kHz FLAC rings (AAudio `USAGE_ALARM`, started, 96000 Hz granted); 44.1 kHz MP3 rings (44100 Hz); corrupt `.mp3` → tone; missing file → tone; access revoked → tone (`Ringer: file failed: falling back to the tone`). **Not run:** audible pitch, loop at EOS by ear, browser UI, preview, Ring-screen fallback note, any fire with the app not visible (ADR-015). Emulator log noise: the UWB HAL crash-loops; unrelated to the app. |
| 2026-12-04 | M1 (ADR-005) | Samsung SM-S918B | 16 (API 36) | **FAIL on both flavors.** Alarm armed, app backgrounded, screen off: `Background activity launch blocked … BAL_BLOCK` at the fire time, no ring. generic at 16:16, samsung at 16:19. Details in DECISIONS ADR-015 addendum. |
| 2026-12-04 | M3 (ADR-021) | Emulator, x86_64 | 17 (API 37) | **PASS.** One-time alarm, generic build. (a) App sent Home, screen off: service rang at the fire second (`RING (service)`), AAudio `USAGE_ALARM` started, full-screen intent woke the screen and showed the Ring screen. (b) Dismiss: audio stopped, service and notification gone, one-shot disabled, OS alarm cancelled. (c) `am kill` after Home + screen off: cold start rang (tone 70 ms after the fire, then the activity). (d) Snooze: stopped, `snooze.txt` + alarm at +5 min. Not run: timeout with nobody answering, phone unlocked in another app, the samsung flavor, the S23 Ultra (offline). |
| 2026-12-04 | M3 (ADR-021) more | Emulator, x86_64 | 17 (API 37) | **PASS.** Phone unlocked in another app: heads-up "Alarm · Tap to dismiss or snooze" + sound at the fire second; tapping it opened the Ring screen (`launchedByAlarm=1`); Dismiss cleaned up (audio, service, notification gone). **10-min timeout, nobody answers:** service stopped the sound at exactly 10:00, `ring timed out in the service -- dismissed`, daily alarm stayed enabled and re-armed for the next day. Still not run: the S23 Ultra (offline) and the samsung flavor. |
| 2026-12-04 | M3 samsung flavor | Emulator, x86_64 | 17 (API 37) | **PASS.** `com.sec.android.app.clockpackage` build, `am kill` + screen off: rang at the fire second (`RING (service)`), activity cold-launched over the sleeping screen, Dismiss stopped audio and the service. Same code path as generic. The S23 Ultra is still offline, so the physical-device run is open. |
| 2026-12-04 | M3 (ADR-021) on the phone | Samsung SM-S918B, USB | 16 (API 36), One UI | **Rings, both flavors.** One-time alarm 110 s ahead, app opened then `am kill`ed after Home, screen off (`pidof` empty): generic fired at 17:37:00 (`RING (service)` at +0.25 s, tone thread at +0.34 s, activity cold-launched at +0.9 s, screen awake) and samsung at 17:42:00 (service +0.02 s, tone +0.09 s, activity +2 s). **No `Background activity launch blocked` line**, which ADR-015 had at the same step. Both rings were dismissed 3-5 s after starting (`ring dismissed`); I sent no taps, so presumably the user tapped Dismiss. Audibility not measured by me (an `AAudio USAGE_ALARM` stream was present). **Finding:** the first samsung install on this phone was `suspended=true` by `com.samsung.android.lool` (One UI's deep-sleep feature): Android refused to launch it and no alarm was armed. A fresh install cleared it; it can come back for an app left unused. Add the app to Settings > Battery > Background usage limits > Never sleeping apps. Not run on the phone: unlocked-in-another-app, 10-min timeout, Snooze. |

## M4: Speak the time (device checklist, ADR-022)
The 30 clips of ADR-023 ship in the APK (`assets/voice/`); a file of the same name in `/storage/emulated/0/simpleClock/voice/` overrides it. Enable "Speak the time".
- [ ] 14:45 says "son las catorce horas y cuarenta y cinco minutos"; 01:15 says "son las una horas y quince minutos"
- [ ] A fresh install with the app opened once: the Speak screen shows "All 30 clips found"
- [ ] A clip in the user folder replaces the bundled one
- [ ] The 60 ms gap sounds natural (by ear)
- [ ] Screen off at a quarter: it says the whole sentence; screen on: silent
- [ ] Media volume 0, alarm volume up: still audible
- [ ] Window 10:00-10:30: silent at 09:45 and 10:45, speaks at 10:15; a wrapping window works
- [ ] An alarm ringing at the same minute: no speech
- [ ] A clip removed: silent and the main row shows "N voice clips missing"
- [ ] App swiped away: still speaks; the notification stays
- [ ] SM-S918B, default battery settings, locked for 1 h: every quarter in the window speaks
- [ ] Changing the time zone: next quarters use the new local time
- [ ] An alarm rings inside the running service: ring works, speak resumes at the next quarter
