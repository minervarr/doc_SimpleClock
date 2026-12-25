# UI

Portrait only. Dark. 24-hour clock. Nothing animates while the user waits; screens switch
instantly. All sizes come from `computeUiMetrics(shortSidePx, kMinReadableTextSizePx)`
(`m` below). Rows are at least `max(48dp, 2.6 × m.text.body)` tall, so they are
thumb-sized.

- Respect `host->safeInsets()` (the cutout) at the top.
- The system bars are hidden (immersive mode) by AndroidHost.

## Colours

| Role | RGBA |
|---|---|
| background | `#0A0A0A` (or `#000000`, see FRAMEWORK.md §Fonts note) |
| panel / row | `#161616` |
| text | `#EDEDED` |
| dim text | `#8A8A8A` |
| accent (enabled toggle, primary button) | `#4FC3F7` |
| danger (Delete) | `#EF5350` |
| ring background | `#101820` |

## Input model (AndroidHost)

- **Tap:** `onLButtonDown(x, y)` arrives at contact. Resolve it with the rule below.
- **Drag:** after a 24 px slop, `onMouseWheel(dx, dy, 0)` delivers 1:1 pixel deltas. It scrolls lists and spins the time wheels. `onDragEnd` arrives on release, and is where a wheel snaps to the nearest value.
- **Back:** `onNavBack()`. Edit → Cancel, Browser → Up, then Cancel at the root. On the Ring screen it is ignored. On Main, let the OS default happen; do not quit.

### Tap and drag rule (implemented once in `gui/src/widgets.{hh,cc}`)

AndroidHost sends `onLButtonDown` at **contact**, before it knows whether the gesture is a
tap or a drag, so a press cannot be acted on immediately when its target sits inside a
scrollable area.

1. Every frame, the screen rebuilds `std::vector<Hit> hits_`, where `struct Hit { int id; Rect r; bool inScroll; }`.
2. `onLButtonDown(x, y)`: `h = hitTest(x, y)`.
   - If `h` is not `inScroll` (top-bar buttons, `+`, chips, steppers, Delete, Ring buttons), fire it **now**.
   - Anything inside the alarm list or the browser list, list-row toggles included, is `inScroll`.
   - Otherwise store it as `pending_ = {h.id, nowMs}`.
3. `onMouseWheel`: set `pending_.id = -1`. It is a drag, so scroll instead.
4. `resolvePending()` is called at the top of every `pump` loop iteration and from `onTimer`. If `pending_.id >= 0` and `nowMs - pending_.t >= 150`, fire it and set `pending_.id = -1`.
   - The loop must not block while a press is pending: call `pump(haveWork = true)` while `pending_.id >= 0`.
   - This costs at most 150 ms of latency on list rows and nothing elsewhere.

## Screen: Main

```
┌──────────────────────────────┐
│                              │
│          07:42  :15          │  ← HH:MM in mono, header×3; :ss in mono, title size, dim
│     Friday, 5 December       │  ← dim, body
│   Next alarm in 9 h 18 min   │  ← accent, secondary (hidden if none)
│ ───────────────────────────  │
│  07:00   Mon–Fri      [ ● ]  │  ← row: time (title, mono) · days summary · toggle
│  09:30   Once  ♪      [ ○ ]  │  ← ♪ / "file" marker when sound set (M2)
│  …  (list scrolls by drag)   │
│                              │
│  ! Exact alarms are off —    │  ← banner only if !canScheduleExact(); tap → settings
│    tap to allow              │
│  Open Clock once after a     │  ← tiny dim footer (ADR-005)
│  reboot to re-arm alarms     │
│                       ( + )  │  ← round accent button, bottom-right
└──────────────────────────────┘
```

- Tap a row → Edit(existing). Tap a toggle → flip `enabled`, then save and reschedule.
- `+` → Edit(new), defaulting to the next whole hour, Once, enabled.
- The days summary reads: `Once`, `Every day`, `Mon–Fri`, `Weekends`, or a list such as `Mon Wed Fri`.

## Screen: Edit

```
┌──────────────────────────────┐
│  Cancel                Save  │  ← top bar buttons
│                              │
│        ▲         ▲           │
│       07   :    00           │  ← two wheels (drag vertical) + ▲▼ steppers (tap)
│        ▼         ▼           │     hour 00–23 wraps, minute 00–59 wraps
│                              │
│  M  T  W  T  F  S  S         │  ← 7 day chips, filled = selected; none = Once
│                              │
│  Label  [ Work           ]   │  ← optional; tap → host->showKeyboard(label) (IME via app_shell)
│  Sound  Built-in tone   ›    │  ← M2 only; tap → Browser
│                              │
│  Rings in 23 h 18 min        │  ← live preview of nextFireMs
│                              │
│         [ Delete ]           │  ← existing alarms only, danger colour
└──────────────────────────────┘
```

- Label editing uses `Host::showKeyboard` and `onTextEditPortable`. If that gets in the way, labels may be dropped from M1 and recorded as an ADR, because labels are optional.
- Save validates nothing beyond the ranges, then stores, saves, reschedules and returns to Main.

## Screen: Ring

```
┌──────────────────────────────┐
│                              │
│           07:00              │  ← header×4, mono
│            Work              │  ← label (or "Alarm"), title
│                              │
│  ┌────────────────────────┐  │
│  │        Snooze          │  │  ← ~22% of height, panel colour
│  │        5 min           │  │
│  └────────────────────────┘  │
│  ┌────────────────────────┐  │
│  │        Dismiss         │  │  ← ~22% of height, accent colour
│  └────────────────────────┘  │
└──────────────────────────────┘
```

- Both buttons act on press (no drag ambiguity).
- The screen is on (`setKeepAwake(true)`) and the clock ticks every second.
- M2: if the file fell back to the tone, show a dim line saying "Couldn't play song.flac — using tone".

## Screen: Browser (M2)

```
┌──────────────────────────────┐
│  ‹ Up     /Music/Morning     │  ← path relative to storage root, truncated left
│ ───────────────────────────  │
│  ♫ Built-in tone             │  ← always first
│  ▸ Albums                    │  ← directories first
│  ▸ Podcasts                  │
│  ♪ birds.flac                │  ← files (.flac/.mp3 only)
│  ♪ sunrise.mp3               │
│  … (drag to scroll)          │
│ ───────────────────────────  │
│  ▶ sunrise.mp3 (preview)     │  ← after tapping a file: preview plays (10 s)
│   [ Cancel ]   [ Select ]    │
└──────────────────────────────┘
```

Without all-files access, the list area shows instead:

```
  Clock needs "All files access" to play your music.
            [ Grant access ]
  (Built-in tone works without it.)
```

`Grant access` calls `request_all_files_access(app)`. `onAppForegrounded` re-checks
`has_all_files_access` and reloads the list.

An empty directory shows "No music here", dim.
