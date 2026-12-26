# SPLIT LAYOUT (read first)

This project was split into three independent repositories, siblings in one folder. The body of this file
below still uses the OLD paths of the monolith `simpleClock`; translate them with this table.

| Old path (monolith)                                   | New location |
|-------------------------------------------------------|--------------|
| `CMakeLists.txt`, `core/`, `gui/`, `platform/`, `android/`, `packaging/`, `manifest.json`, `.gitignore` | `src_SimpleClock/` (same relative paths) |
| `framework/audio_engine` (submodule `audio_engine`)   | `src_SimpleClock/framework/audio_engine`, now a submodule of `https://github.com/minervarr/src_AudioEngine` |
| `framework/archive_engine` (submodule)                | `src_SimpleClock/framework/archive_engine`, now a submodule of `https://github.com/minervarr/src_ArchiveEngine` |
| `assets/fonts` (submodule `minervarr/assets-fonts`)          | `src_SimpleClock/assets/fonts` (unchanged data submodule) |
| shared libraries `../Vk_Canvas_Lb_LAW`, `../vulkan_font_engine`, `../vk_compute` | siblings `../src_VkCanvasLbLaw`, `../src_VulkanFontEngine`, `../src_VkCompute` (CMake variables `VK_CANVAS_DIR`, `FONT_ENGINE_DIR`, `VKC_DIR`, and Gradle property `VK_CANVAS_DIR`, still override) |
| `tests/` (8 desktop unit tests) and the root `CMakeLists.txt` test block (Debug only) | `test_SimpleClock/` (its root `CMakeLists.txt` builds `core/` and registers the same 8 tests) |
| `docs/` (ROADMAP, DECISIONS, ..., `SPEAK_TIME.tex`, `manual/`), `README.md`, `CLAUDE.md`, `AGENTS.md` | `doc_SimpleClock/` (same relative paths: `docs/...`) |
| `tools/aup3flac/` (Audacity .aup3 to FLAC helper that produced the voice clips) | `doc_SimpleClock/tools/aup3flac/` |

Desktop tests: `cmake -S test_SimpleClock -B build -G Ninja && cmake --build build && ctest --test-dir build`.
Android APK: `cd src_SimpleClock && git submodule update --init --recursive`, then Gradle as described below
(not verified in the split: no SDK/NDK/device run). Signing keys are never in a repo: pass
`SC_STORE_FILE`, `SC_STORE_PASSWORD`, `SC_KEY_ALIAS`, `SC_KEY_PASSWORD` as Gradle properties.

---

# AGENTS.md

Read `CLAUDE.md`, which is the single source of agent guidance for this repo. Then read
`docs/ROADMAP.md` (what to do) and `docs/DECISIONS.md` (what is already decided).

Two rules:

- Always use `git_wrapper` (`commit`, `push`, `save`) instead of plain `git` for commits and
  pushes. The only exceptions are read-only inspection and submodule commands, which the
  wrapper has no verb for.
- Never ask the user a question. Decide, record the decision in `docs/DECISIONS.md`, and
  continue. The hard stops listed in `CLAUDE.md` are the only exceptions.
