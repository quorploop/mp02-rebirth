**Title:** Settings: regrouped pages, ten steps, set times for day and night

---

> Builds on the UI PR. Its commit is listed here too until that one is merged; the change itself is the last commit. Independent of the home screen PR.

![Before and after](https://raw.githubusercontent.com/quorploop/mp02-rebirth/pr-screenshots/settings-before-after.png)

**New**
- **Pages:** Display, Sounds (with quiet mode and alarms), Applications, Language and input (with calls, key help and SMS backup).
- **Lists:** values stand in the row, choice lists have a title and mark the current value.
- **Brightness and warmth:** ten steps on a dot scale instead of five levels and three strengths. Saved values are converted once.
- **Day and night:** by the sun as before, or by set times.
- **Colours:** previewed while choosing, Back discards. Signal colours show their colour.
- **Applications:** list of all apps, each opening its Android page.
- **SMS backup:** asks first. It also gets `READ_EXTERNAL_STORAGE`, without which writing to Download fails on Android 8.

![New screens](https://raw.githubusercontent.com/quorploop/mp02-rebirth/pr-screenshots/settings-new.png)

**Please note**
- "Key help" is back as a row under Language and input, but the switch **has no effect at the moment**: `Punkt.hinweiseAn()` has always returned `false` since 15 December. Either the method reads the setting again or the row goes; your call.
- The key shortcut guide (`Kuerzel`) can't be reached from any menu on `main` either. I left it alone.
- The package name, key service and first-time setup are unchanged. The website text and its settings screenshots are updated.

**Tested in the emulator** (Android 8.1, 320 × 240): update over the current version with saved brightness and warmth, brightness scale, set times, colour preview with Back, signal colours, app list, and an SMS backup written to Download. Home screen and settings PRs also merge and build together.

**Not tested:** the Calls page (it builds, but I haven't looked at it), real calls, and the ear sensor.

**Suggested changelog line:** Changed: Settings regrouped; brightness and warmth in ten steps; day and night also by set times.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
