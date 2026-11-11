# Desktop app launcher

R18 adds desktop-file app results to root search without changing the default launch permission. App names rank ahead of stock menu matches; within apps, available results precede unavailable ones, then exact name, name prefix, word prefix, name substring, and description matches are ordered in that sequence. Ties use case-folded title and desktop filename. Results are deduplicated and app matches are not discarded by a stock-only result cap.

Desktop entries provide `Name`, `Comment` (with `GenericName` fallback), and `Icon`. An installed Firestorm entry is explicitly admitted by `src/safe_apps.rs`: `firestorm-os.desktop` → `/usr/bin/firestorm-os` with no extra arguments. Its standalone `%u` is omitted when no URL was selected. The recorded packaged wrapper changes directory to `/opt/firestorm-os` and runs `./firestorm`; admission validates the desktop file's trusted system path and the canonical `/usr/bin/firestorm-os` executable, not the wrapper's contents or binary hash.

Safe-app permission remains opt-in (`--safe-apps`) and does not broaden `--no-exec`; no-exec continues to refuse starts. Existing admitted argv activation remains direct on Enter, without an added confirmation step. `--live` and `--exec` retain their separate existing behavior. Stock shell actions are not used to launch desktop apps, and query text is never interpolated into argv or a shell.

Desktop field-code parsing remains strict. Standalone `%f`, `%u`, `%F`, and `%U` are omitted for a launch without selected files/URLs; the menu does not expand selected files or URLs. Explicit command-input flows for stock actions are unaffected. Shell metacharacters and unknown Exec field codes remain rejected.

Icons are decoded and cached on first paint, with no repeated filesystem read/decode on repaint. Supported assets are PNGs reachable from bounded absolute paths under system icon/pixmap directories or standard XDG icon/pixmap locations. Straight-alpha PNGs are premultiplied before paint. SVG-only, unsupported/corrupt PNG, oversized, missing, and untrusted-path icons fall back to text. Each icon is fitted to 32 px and drawn beside the title and purpose subtitle; app rows hide the previous verb label to make room. No dependency or network lookup is added.

## Verification and handoff

Unit coverage includes app match precedence, PNG decoding, optional URL/file fields, existing shell-parser refusals, and launch permission tests.

On 2026-11-08 the installed `0.1.0-app-launcher-20261108` binary, started with `--safe-apps`, showed Firestorm first for `fire` and Enter started Firestorm 7.2.5.81788. The viewer was closed after its window appeared. Physical Alt+Space was not pressed. The binding that calls `toggle-demo --safe-apps` was reloaded with no Hyprland config errors.
