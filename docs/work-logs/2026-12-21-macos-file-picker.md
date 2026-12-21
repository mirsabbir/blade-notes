---
type: work-log
date: 2026-12-21
status: "Fixed in the macOS app; released as v0.1.6."
title: "macOS app: Attach files and Image open a file picker"
tags: [desktop, macos, webkit, attachments]
source: docs/work-logs/2026-12-21-macos-file-picker.md
---

# macOS app: Attach files and Image open a file picker

**Asked.** In the macOS app, attachments can't be added.

## Found

- On macOS, WKWebView opens no picker for `<input type="file">` by itself: the app's `WKUIDelegate` must answer `runOpenPanelWith` with an `NSOpenPanel`. `apps/desktop-macos/Sources/main.swift` never had that method, so **Attach files** and the editor's **Image** button did nothing, with no error. Every release up to v0.1.5 has this gap.
- The browser and the Windows app (WebView2 opens its own picker) were never affected. Dropping files onto a note doesn't use the picker.

## Done

`main.swift` answers `runOpenPanelWith` with an `NSOpenPanel` sheet: more than one file when the input has `multiple`, folders when it allows them. The input's `accept` list is only on a private property (`_acceptedMIMETypes`), read when it exists, so **Image** offers only PNG, JPEG, WebP and GIF, like Safari. Released as `v0.1.6`.

## Checked

A test copy of the app (own bundle id, updates off) opened a local page with the same pattern as `Attachments.tsx` and `Editor.tsx`: a button that clicks a hidden file input. Driven through accessibility:

| Case | Result |
|---|---|
| Attach files | picker opens as a sheet |
| Several files | all reach the page with name, size and type |
| Attach files, pick `a.txt` / `b.pdf` | both accepted |
| Image, pick `a.txt` / `b.pdf` | can't be selected; `c.png` accepted |
| Cancel | page gets `cancel`, no files |

A full path typed into Go to Folder skips the `accept` filter, as in any Mac picker; uploads don't check the type either way. The test copy's data was deleted afterwards.

## Open

- None. The owner's app went straight to 0.1.7 (see [macos-update-hang](2026-12-21-macos-update-hang.md)); Attach files opened the picker there.
