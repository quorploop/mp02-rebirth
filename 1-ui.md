**Title:** UI: selection circle, dot scale and full screens as shared classes

---

Extends the shared UI code in `common/`. The home screen and settings PRs build on it.

![Recipient picker before and after](https://raw.githubusercontent.com/quorploop/mp02-rebirth/pr-screenshots/ui.png)

**What changes on screen:** selectable rows end in a circle (ring or filled) instead of a tick box. Today that is the recipient picker in Messages.

**New for apps to use**
- `Zeichen`: all drawn signs in one place (arrows, circles, bell, battery, network, Wi-Fi, pulse). `Punkt` uses it now.
- `Punkt.Liste`: dot scale, colour dot after the text, non-selectable rows, text for an empty list, yes/no question in one call.
- `Schirm` as the base for full screens, with `Ruhe` (idle screen), `GrosseZahl` (big number) and `Fortschritt` (dot scale).
- `Eingabe`: large input on the selected row, input mode at the right end.

Existing methods of `Punkt` and `Eingabe` keep their signatures, so no app had to be changed. `DESIGN.md` describes the circle and the dot scale.

**Tested:** all 20 apps build; recipient picker checked in the emulator (Android 8.1, 320 × 240). `tools/check_strings.py` reports the same 12 entries as on `main`.

**Suggested changelog line:** Changed: selected entries are marked with a filled circle instead of a tick.

🤖 Generated with [Claude Code](https://claude.com/claude-code)
