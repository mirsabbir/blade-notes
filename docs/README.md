---
type: reference
date: 2026-11-12
title: "Blade Notes docs"
tags: [docs]
source: docs/README.md
---

# Blade Notes docs

How Blade Notes works, how to run it, why it is built this way, and what was done when. Written for a person reading cold and for an AI agent acting on it: plain answer first, then exact files, commands and links. Nothing here is built or deployed; the site ships only `apps/web`.

| Start here if you are… | Read |
|---|---|
| The owner, after a deploy | [runbooks/owner-setup.md](runbooks/owner-setup.md): what only you can do |
| An agent about to change code | [../AGENTS.md](../AGENTS.md), then the architecture page of the area |
| Writing or updating a doc | [CONTRIBUTING.md](CONTRIBUTING.md) and [templates/](templates/) |
| Unsure what a word means | [glossary.md](glossary.md) |

## Architecture: how it works

| # | Page |
|---|---|
| [01](architecture/01-data-and-sync.md) | Data model, storage and sync |
| [02](architecture/02-security.md) | Security: at rest, in transit, sign-in and Secret blocks |
| [03](architecture/03-dates-and-agenda.md) | Dates typed with @, events and the Agenda |
| [04](architecture/04-calendar-sync.md) | Calendar sync: Google, Outlook, iCloud |
| [05](architecture/05-secret-blocks.md) | Secret blocks and the vault |
| [06](architecture/06-copy-and-paste.md) | Copy and paste: chips, secrets and the Copy button |
| [07](architecture/07-trash.md) | Trash: delete, restore, delete for good |
| [08](architecture/08-agents-mcp.md) | AI agents: the MCP server and how agents sign in |

## Runbooks: how to do it

| Runbook | Covers |
|---|---|
| [calendar-setup](runbooks/calendar-setup.md) | Set up calendar sign-in (Google, Microsoft, iCloud) |
| [connect-an-ai-agent](runbooks/connect-an-ai-agent.md) | Connect an AI agent (Claude, Claude Code, others) |
| [deploy](runbooks/deploy.md) | Deploy and check |
| [owner-setup](runbooks/owner-setup.md) | Owner setup: what only the account owner can do |
| [release](runbooks/release.md) | Release the desktop apps |
| [security-alerts](runbooks/security-alerts.md) | Security alerts, the KMS key, and moving to your own key |

## Decisions: why

| # | Decision | Status |
|---|---|---|
| [0001](decisions/0001-at-sign-for-dates.md) | `@` at the start of a word opens the date picker | accepted |
| [0002](decisions/0002-timed-dates-are-moments.md) | A timed date is a moment; an all-day date is a day | accepted |
| [0003](decisions/0003-kms-key-now-own-key-later.md) | One AWS-made KMS key now; own key material later | accepted |
| [0004](decisions/0004-secret-blocks-in-the-browser.md) | Secret blocks are encrypted in the browser | accepted |
| [0005](decisions/0005-trash-moments-and-no-siblings.md) | One delete is one moment; restore never brings back a sibling | accepted |
| [0006](decisions/0006-agents-sign-in-through-the-app.md) | AI agents sign in through the app, with tokens of their own | accepted |

## Work logs: what was done

| Date | Topic | Status |
|---|---|---|
| [2026-12-21](work-logs/2026-12-21-macos-update-hang.md) | macOS app: in-app updates hang until Force Quit | Fixed and released as v0.1.7; 0.1.6 → 0.1.7 still needs one Force Quit. |
| [2026-12-21](work-logs/2026-12-21-macos-file-picker.md) | macOS app: Attach files and Image open a file picker | Fixed in the macOS app; released as v0.1.6. |
| [2026-11-16](work-logs/2026-11-16-outlook-calendar.md) | Outlook calendar sync: Microsoft app registration | App registered and stored (secret until 2028-11-16); Outlook not connected yet. |
| [2026-11-15](work-logs/2026-11-15-google-calendar.md) | Google Calendar sync: OAuth app, privacy page, first sync | Live 2026-11-15; event written and removed in the owner's calendar. |
| [2026-11-15](work-logs/2026-11-15-mcp-server.md) | MCP server: AI agents read and change the library | Live 2026-11-15; checked end to end on the site. |
| [2026-11-15](work-logs/2026-11-15-trash.md) | Trash: restore, delete for good, 30 days | Live (2698593), released as v0.1.3, tested live; first clean-up run clean. |
| [2026-11-14](work-logs/2026-11-14-checklist-cursor-and-alignment.md) | Checklist: cursor on empty lines, box level with the text, sub-items not crossed out | Live (7af1fab, 1a602f1). Cursor in the macOS app still to be checked by the owner. |
| [2026-11-11](work-logs/2026-11-11-close-warnings.md) | Warn before closing mid-upload; save the last keystrokes on close | Live on the web and in the desktop apps (v0.1.0). |
| [2026-11-11](work-logs/2026-11-11-dates-agenda-calendar-copy.md) | Dates while writing (@), Agenda, calendar sync, time zones, Copy | Live and checked in the app. Google live since 2026-11-15; Outlook ready to connect since 2026-11-16; iCloud can be connected now. |
| [2026-11-11](work-logs/2026-11-11-desktop-release-v0.1.0.md) | First desktop release: v0.1.0 | Released. Installed apps from now on update themselves from GitHub Releases. |
| [2026-11-11](work-logs/2026-11-11-project-start.md) | Blade Notes: first day, from nothing to a live app | Live. Web app, sync API, AWS stack; desktop apps released as v0.1.0 the same evening. |
| [2026-11-11](work-logs/2026-11-11-security-kms-headers-mfa-secrets.md) | Security: KMS key at rest, headers and CSP, signed-in files, two-step sign-in, alerts, Secret blocks | Live and checked; alert email confirmed 2026-11-12. Owner: turn on two-step sign-in, create the vault. |

Design records from the design canvas: [design/](design/README.md) (a moment in time, not kept in step with the code).
