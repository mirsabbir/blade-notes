---
type: work-log
date: 2026-12-21
status: "Fixed and released as v0.1.7; owner's app on 0.1.7. Updates from 0.1.7 on quit by themselves."
title: "macOS app: in-app updates hang until Force Quit"
tags: [desktop, macos, updater, appkit]
source: docs/work-logs/2026-12-21-macos-update-hang.md
---

# macOS app: in-app updates hang until Force Quit

**Asked.** Why does the update get stuck?

## Found

- The owner's 0.1.5 app, 13 minutes after Install: the update was downloaded and staged, and the swap helper was waiting for the app to exit. The app's main thread (`sample`) sat in `-[NSApplication terminate:]` → `_shouldTerminate`, called from a `DispatchQueue.main` block, with no dialog on screen.
- `installUpdate` quits with `DispatchQueue.main.async { NSApp.terminate(nil) }` (the v0.1.2 change, `bc97ebb`). `applicationShouldTerminate` answers `.terminateLater` and sends its reply (after 0.4 s, or after 3 s if the page doesn't answer) with `DispatchQueue.main.asyncAfter`. AppKit waits for the reply in a nested run loop, but that loop runs *inside* a main-queue block, and the main queue runs one block at a time, so the reply never runs. ⌘Q doesn't come from a main-queue block, so it was never affected.
- So the v0.1.2 fix never worked: every in-app update from 0.1.2 to 0.1.6 hangs until Force Quit (then the helper installs and reopens). No update after 0.1.2 was tested end to end.
- Reproduced in a 20-line AppKit app:

| Quit called from | Reply sent with | Result |
|---|---|---|
| `DispatchQueue.main` block (update) | `DispatchQueue.main.asyncAfter` | hangs |
| run loop (like ⌘Q) | `DispatchQueue.main.asyncAfter` | quits in < 1 s |
| `DispatchQueue.main` block | run-loop `Timer` | quits in < 1 s |
| run loop | run-loop `Timer` | quits in < 1 s |

## Done

`main.swift`: both replies to Quit (0.4 s after the page answers, 3 s if it doesn't) go through a run-loop `Timer` in the common and modal-panel modes (`after(_:_:)`) instead of `DispatchQueue.main.asyncAfter`. Released as `v0.1.7`.

## Checked

Test copies of the 0.1.6 app and the fixed app (own bundle id, updates off), each with a test-only bridge call that quits exactly like the end of `installUpdate` (`DispatchQueue.main.async { NSApp.terminate(nil) }`), on a local page; driven through accessibility:

| Case | 0.1.6 | Fixed |
|---|---|---|
| Update quit, nothing running | hangs | quits in 0.5 s |
| Update quit, page never answers | – | quits in 3.1 s |
| Update quit, upload running → dialog → Keep Open | stays open | stays open |
| … then update quit → Quit Anyway | hangs | quits in 0.5 s |
| Menu Quit, nothing running | – | quits in 0.5 s |
| Menu Quit, upload running → Keep Open, then Quit Anyway | – | stays open, then quits in 0.5 s |

Test copies' data deleted afterwards.

## Owner's app

Stuck mid-update on 0.1.5 (0.1.6 staged). At the owner's request: stopped the waiting helper, quit the app (SIGTERM was enough), installed 0.1.7 from the verified release DMG, opened it. It came back signed in with the library; **Attach files** opened the picker (cancelled, nothing attached). The abandoned 0.1.6 staging folder was deleted.

## Open

- An update runs the installed version's code, so anyone on 0.1.2–0.1.6 still hangs once on the way to 0.1.7: Force Quit (⌥⌘⎋) and the helper installs and reopens, or install from the DMG.
- First real proof of the fix: the next update from 0.1.7.
