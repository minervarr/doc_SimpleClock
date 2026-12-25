# Goal prompt (paste this into an autonomous run)

---

**Goal:** implement simpleClock through milestone M2 by working `docs/ROADMAP.md` top-down until every box is ticked or recorded as blocked.

**Before writing any code, read:** `CLAUDE.md`, `docs/ROADMAP.md`, `docs/DECISIONS.md`, `docs/ARCHITECTURE.md`. Read the other `docs/*.md` files when the roadmap step points at them.

**Rules:**
1. Do not ask the user anything. When something is undecided, choose the simplest option consistent with `CLAUDE.md` and `docs/DECISIONS.md`, record it as a new ADR, and continue.
2. Use test-first development for `core/`. Write the test in `tests/`, watch it fail, implement, and watch it pass. `ctest` must be green before every commit.
3. After each numbered roadmap step:
   - tick its boxes in `docs/ROADMAP.md`
   - commit with `git_wrapper commit "M<n>.<step>: <summary>"`
   - Do not push.
4. After any change to CMake, Gradle, the manifest or assets, run `sh gradlew assembleDebug --no-daemon` in `android/` and the sanity checks in `docs/BUILD.md`. Fix a failure before moving on; do not stack work on a broken build.
5. Device steps:
   - If `adb devices` lists a device, install and run the checklist in `docs/TESTING.md`, and record the results there.
   - If not, skip only the **(device)** items, list them under "Blocked on device" in `docs/ROADMAP.md`, and keep going.
6. Never modify anything under `framework/` or `assets/fonts/`. Work around library gaps in app code and add a Backlog line.

**Hard stops (stop and report, do not improvise):**
- Implementing would need a second Android component (service, receiver, activity) or a permission not listed in ADR-004.
- The ADR-005 device check fails: the activity does not launch when the alarm fires.
- The same build or test failure persists after 3 genuinely different fix attempts. Report what was tried and the exact error.

**Done when:**
- every box in M0, M1 and M2 is ticked, or is a (device) item listed under "Blocked on device"
- `ctest` passes
- `assembleDebug` succeeds, with the sanity checks green
- README.md and manifest.json show M2
- the final commit is made with `git_wrapper commit`

The final report states:
- what was built
- the test results
- the device results, or which items are blocked on a device
- any new ADRs

---

## Running a single milestone

Replace the first line with "…through milestone M1…" (or M0). The rest stays the same.
