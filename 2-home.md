**Title:** Home screen: choose and order the menu, show notifications from apps

---

> Builds on the UI PR. Its commit is listed here too until that one is merged; the change itself is the last commit.

![Before and after](https://raw.githubusercontent.com/quorploop/mp02-rebirth/pr-screenshots/home-before-after.png)

**New** (status menu › Home screen)
- **Menu:** each app can be *On top*, *In Applications* or *Hidden*, and the apps on top can be moved.
- **Notifications:** notifications from other apps appear on the idle screen and in the list. Opening one does what tapping it would. Each app can be switched on or off; apps you installed yourself start on, preinstalled ones off.

![New screens](https://raw.githubusercontent.com/quorploop/mp02-rebirth/pr-screenshots/home-new.png)

**Please note**
- The MP02 menu used to show a fixed list. Now **every installed app** appears, new ones in Applications. The matching check in `tools/check_strings.py` is gone with the list.
- Names now come from the apps themselves, so some entries read differently, for example "Alarms" instead of "Clock" and "Ask Claude" instead of "Claude".
- Apps moved into the menu with # in 2.2 are carried over.
- **Installer:** `rechte_vergeben` now also grants the notification access. The MP02 is a low-RAM Android and ignores `cmd notification allow_listener`, so there the installer adds the app to `enabled_notification_listeners`. It takes effect after the next restart, and the installer says so. Entries of other apps stay, and `deinstallieren.sh` removes only ours.

**Tested in the emulator** (Android 8.1, 320 × 240): update over the current version, choosing, hiding and moving apps, showing and opening a notification, switching an app off and on, carrying over the # choices, first-time setup opening once, and the layout for other phones. The installer's list handling was checked with a stand-in for adb.

**Not tested:** the installer's notification access on a real MP02, and real calls.

**Suggested changelog line:** New: the menu can be arranged freely, and the home screen shows notifications from apps (status menu › Home screen).

🤖 Generated with [Claude Code](https://claude.com/claude-code)
