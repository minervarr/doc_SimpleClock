# simpleClock

An Android alarm clock: set an alarm, it rings, and that is all it does. It is native C++
(Vulkan UI through `vk_canvas`, OS access through `app_shell`, sound through
`audio_engine`), it has a single `MainActivity`, and it touches Java only through JNI.

## Milestones

| | Scope | Libraries | Status |
|---|---|---|---|
| M0 | Scaffold: builds, opens, shows a ticking clock | vk_canvas, app_shell | done (device check pending) |
| M1 Basic | Alarms (time, repeat days, on/off), ring screen, snooze/dismiss, built-in tone | + audio_engine | done (device checklist pending) |
| M2 Complete | Choose a local music file (FLAC/MP3) as the alarm sound | + archive_engine | done (device checklist pending) |

## Docs

- [docs/ROADMAP.md](docs/ROADMAP.md): task checklist per milestone
- [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md), [docs/DECISIONS.md](docs/DECISIONS.md)
- [docs/BUILD.md](docs/BUILD.md), [docs/TESTING.md](docs/TESTING.md)
- [docs/FRAMEWORK.md](docs/FRAMEWORK.md), [docs/ANDROID_ALARMS.md](docs/ANDROID_ALARMS.md), [docs/UI.md](docs/UI.md)
- [docs/GOAL.md](docs/GOAL.md): the prompt for an autonomous implementation run
- [CLAUDE.md](CLAUDE.md): agent rules
