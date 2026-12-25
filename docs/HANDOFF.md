# Handoff (2026-12-04)

Read CLAUDE.md first, then this file. Everything below is recorded elsewhere too; this is the index.

## Done and committed
- M0, M1, M2 per `docs/ROADMAP.md` (device boxes unticked, see "Blocked on device" there).
- ADR-020: product flavors `generic` (`io.nava.simpleclock`) and `samsung` (`com.sec.android.app.clockpackage`).
  - Build: `cd android && sh gradlew assembleGenericDebug assembleSamsungDebug --no-daemon`
  - Verified: both APKs build, correct package, 14 shaders, 2 fonts, `libsimple_clock.so` present.
  - NOT verified: install or run of either flavor on a device.

## Open work, in priority order
1. **ADR-015 hard stop (needs the user's decision first).** On the API 37 emulator the alarm's activity PendingIntent is blocked (background activity launch denied), so a killed app never rings. Options, all outside ADR-002/004:
   - receiver + foreground service (what Samsung Clock does, per `clockSamsungReversed/analysis/REPORT.md` §TL;DR 3 and `reconstruction/` which has a working AlarmReceiver/AlarmService/full-screen-notification build);
   - full-screen-intent notification;
   - SYSTEM_ALERT_WINDOW.
   A narrow option: apply it only to the `samsung` flavor through a `src/samsung` overlay. The user must pick; then supersede ADR-002/005 with a new ADR.
2. **Samsung flavor intents** (ROADMAP Backlog): `SET_ALARM`, `SHOW_ALARMS` filters via a `src/samsung` manifest overlay, so assistants use this app instead of Samsung Clock.
3. **Device checks** (ROADMAP "Blocked on device", TESTING.md checklist): install `samsung` on an SM-S918B-class phone after `adb uninstall com.sec.android.app.clockpackage`; confirm the status-bar alarm icon appears (per `clockSamsungReversed/analysis/DEVICE_HANDOFF.md` §2, which saw it on the earlier reconstruction).
4. Other Backlog lines in ROADMAP.md (reboot re-arm receiver, vibration, etc.).

## Not possible (do not retry)
- Live launcher icon on One UI: needs Samsung's platform signature (`DEVICE_HANDOFF.md` §1).

## Reference material
- `/home/nerio/code/minervarr/clockSamsungReversed/`: `analysis/REPORT.md`, `analysis/DEVICE_HANDOFF.md`, `reconstruction/` (flavor + receiver/service reference), `originalAPK/`.
