# Tact

A clipboard queue for Windows. Copy things in any order, paste them in the order you want.

**v1.7.1 · $3.99 one-time · single 64 KB exe · Windows 10 / 11 · fully offline**

---

## The problem

You copy a link, a code snippet, and an address. By the time you paste, only the last one is left and the first two are gone.

Tact keeps every copy in a queue, in one small panel, and lets you walk through it.

## How it feels

1. Copy anything as usual. No extra step, no "save to Tact".
2. Hit `Ctrl + Alt + V`. A small panel appears at the top-right corner.
3. Press `Enter`. It copies the next item in the queue, gets out of your way, and returns focus to the window you were in — so `Ctrl + V` pastes immediately.

The queue survives restarts. Come back tomorrow, the items are still there.

## Finding one clip

The search box sits right under the title. Type two letters and the list narrows as you type — it matches the text, the tag and the file name, so `link` finds every URL, `1234` finds that order number and `invoice` finds `invoice-final.pdf`. The footer switches to `2 of 6 matches` so you always know what you are looking at, and the blue bar keeps showing which item `Enter` will copy.

`Ctrl + F` jumps into the box from anywhere in the panel. `Esc` clears the search first, closes the panel second — so you never lose your list by accident.

## Clearing the queue

The bin icon in the header clears everything. It asks once, quietly, in the footer — `Click again to clear` — and forgets the request after a couple of seconds. No modal, no dialog to dismiss.

When the queue is empty the panel shows a clipboard drawing, *Nothing here yet*, and a hint; when a search finds nothing it swaps to *No matches*. The buttons fade to grey instead of pretending they still work.

## The ball

When the panel is closed, a small blue ball stays on your desktop — that's the door back in.

- Click it: the queue comes back.
- Drag it anywhere; it remembers the spot next time.
- The badge shows how many items are waiting.
- Right-click it for Open queue / Quit.
- The ball hides the moment the panel opens, so the two never overlap.

Nothing moves under the cursor. Buttons darken only while you press them, rows highlight only when they are the selected row, and the ball looks identical whether or not the pointer is near it. Hovering never triggers a repaint, so the panel has nothing to flicker with.

## Shortcuts

| Key | Action |
| --- | --- |
| `Ctrl + Alt + V` | Open / close the panel (changeable — see below) |
| Click the desktop ball | Open the panel |
| `Ctrl + F` | Jump to the search box |
| `Enter` | Copy the next item, close, restore focus |
| `Esc` | Clear the search, then close |
| `Delete` | Remove the selected item |
| `Ctrl + ↑ / ↓` | Move the selected item |
| Double-click an item | Copy that item |
| Drag the header | Move the panel |

## Getting out of the way (tray settings)

Global shortcuts collide. `Ctrl + Alt + V` is *Paste Special* in Word and Excel, and some launchers own `Ctrl + Shift + V`. So the tray menu has three switches, saved to `%LOCALAPPDATA%\Tact\settings.txt`:

- **Shortcut** — `Ctrl+Alt+V` · `Ctrl+Shift+V` · `Ctrl+Alt+C` · `Ctrl+Shift+C`. Pick another if the hotkey is taken; if registration fails the old one is put back and you get a message instead of a dead shortcut.
- **Desktop ball** — turn the floating ball off if it sits on top of something you click all day. The tray icon still opens the queue.
- **Always on top** — turn it off and the panel behaves like a normal window, so it stops covering other apps.
- **Skip secrets** — on by default. Passwords, card numbers and ID numbers are not written to the queue at all; the footer says `Secret not saved` so you know what happened. Turn it off only if you want those clips kept (they are still stored encrypted).

## What you can queue

Not just text. Tact watches the clipboard for three kinds of content and keeps them in the same list, side by side:

| Kind | What you see | What you get back |
| --- | --- | --- |
| **Text** | The text itself, tagged Link · Email · Number · Code · Text | The text, ready for `Ctrl + V` |
| **Image** | A rounded thumbnail, `Image` tag, `PNG` and the pixel size | The bitmap, pasted into Word, Slack, Figma — anything |
| **Files & folders** | An extension badge (`PDF`, `MP4`, `DOCX`…), `Doc` · `Video` · `Image` · `Audio` · `Files` tag, item count and total size | A real file drop list, pasted into Explorer, Mail, upload dialogs |

Copy a folder, copy five files at once, copy a screenshot from Snipping Tool, copy a paragraph from a PDF — each becomes one row.

Images are stored encrypted next to the queue, scaled to 1600 px on the long edge, and deleted when you remove the row or clear the queue. A 4 px scroll hint on the right tells you when the list runs past the panel; it is drawn, not a system scrollbar, so rows never shift width.

## What's inside

- **Crisp on any display.** The whole panel is laid out in scaled pixels: at 125% the panel is 500 × 675 with a 70 px row height, at 150% it grows again. Text stays native, shapes and spacing scale, so nothing is blurry and nothing is cramped.

- **Tray-first.** Right-click the tray icon: Show queue · Pause capture · Start with Windows · Clear queue · Quit
- **A desktop ball.** Closed panel, visible entry point: click to open, drag to move, badge with the queue count.
- **Search as you type.** Filter by text or by tag; the footer counts what is left and the blue bar follows the cursor.
- **One-click clear.** Bin icon, click twice to confirm, footer says `Queue cleared`.
- **Honest states.** Empty queue and empty search get their own drawing and their own words; disabled buttons actually look disabled.
- **A draggable scroll bar.** Long queues get a 3 px bar on the right: drag it to move the list, or use the wheel. It is drawn, not a system scrollbar, so rows never shift width and no arrow buttons ever appear.
- **Sizes at a glance.** File rows show the total weight (`8 KB`, `2 files · 16 KB`) so you know what you are about to paste.
- **Smooth, not twitchy.** Hover and press states are painted where they are, never by reloading the list — the panel does not flicker when the cursor crosses a row or the search box.
- **De-duplicated.** Copying the same thing twice doesn't create a second row.
- **Local tags.** Link · Email · Number · Code · Long · Short · Text — plain rules, no model, no network.
- **Sensitive content doesn't get stored.** ID numbers, 16–19 digit card numbers and anything containing `password:` are dropped instead of queued — a clipboard manager that keeps everything is a ready-made credential collector for whatever malware is already on the machine. The footer says `Secret not saved`. Turning the tray switch off keeps them (encrypted like everything else) and marks them in amber.
- **Order by number.** If every item starts with a number (`1.` `2、` `第一步：`), the Sort button offers to reorder them. Mix in one unnumbered item and it stays silent — no guessing.
- **Copy and go.** After a copy the panel closes and focus returns to your previous window.
- **One instance, one file.** Launch it twice and it just tells you it's already running.
- **Data at rest is encrypted.** `%LOCALAPPDATA%\Tact\queue.txt` holds `TACT1` + a DPAPI blob bound to your Windows account, and `img\*.dat` are encrypted too. Reading the folder, backing it up, or syncing it to a cloud drive yields bytes that cannot be decoded — not on another PC, not by another user, not from a disk image. Old plaintext queues and PNGs from earlier versions are converted the first time v1.7 starts.

## Offline by design

No network calls, no API keys, no accounts, no telemetry, no auto-update pings. It works on a plane, on a locked-down work laptop, in an air-gapped lab.

That is also why it is $3.99: there is no server bill to cover.

## Security notes

Tact reads a channel every program on the machine can write to — that makes it a target, so it is built to be a boring one.

- **No network code at all.** Nothing to exfiltrate with: no sockets, no HTTP client, no updater. You can verify this with a firewall rule set to "block all" and the app behaves identically.
- **Encrypted at rest.** Both the queue and the image cache are DPAPI-protected (`DataProtectionScope.CurrentUser`). Copying the folder to another machine, another Windows account, or a cloud sync folder produces unreadable data.
- **Secrets are skipped.** Passwords, card numbers and ID numbers never reach the queue by default. This closes the obvious abuse case: malware that copies a password, lets the clipboard manager store it, then reads the store later.
- **No logs about you.** Release builds write nothing to disk outside `%LOCALAPPDATA%\Tact`. Debug logging exists but is off unless you create a `debug.flag` file yourself, and even then it records counts, not content.
- **Crash-safe writes.** The queue is written to a temp file and swapped in, so a power cut leaves the previous queue intact instead of half a file.
- **No elevation, no drivers, no hooks.** It registers one hotkey and subscribes to clipboard notifications — the two documented Win32 APIs. No keyboard hook, so it can never log what you type.

What it does **not** defend against, honestly: a program already running as you can read your clipboard as you copy, and can ask Windows to decrypt files that belong to your account. Tact assumes the machine is not already compromised — no user-mode utility can fix that. Store it somewhere only you can write (e.g. `C:\Program Files\Tact`) so a limited user account cannot swap the exe or drop a rogue DLL beside it.

## Install / uninstall

Double-click `Tact.exe`. No installer, no .NET download — Windows 10/11 ship the framework it needs.

- Start with Windows: toggle it in the tray menu (writes `HKCU\…\CurrentVersion\Run`).
- Uninstall: quit from the tray, delete the exe and `%LOCALAPPDATA%\Tact`. Nothing else is written.

Before running a copy someone sent you, compare its SHA-256 with the hash published on the product page — an unsigned exe can be tampered with in transit:

```
certutil -hashfile Tact.exe SHA256
```

## Pricing: why $3.99

- One job, done well. No subscription, no upsell tier, no "Pro".
- Zero server cost, so the price doesn't have to fund an API bill.
- Under the price of a coffee: an easy yes, while still reading as a real product rather than a toy.

## Where to sell it

**Option A — Microsoft Store (the official channel)**

1. Register a Partner Center individual account ($19 one-time).
2. Create the app, package `Tact.exe` as MSIX with the MSIX Packaging Tool. You'll need PNG assets in 44 / 50 / 150 / 310 px. (The tray icon is drawn in code; store icons are separate files.)
3. Set the price to **$3.99 USD** on the pricing page — the tier exists, other markets convert automatically.
4. Privacy policy: "This app collects no data." Declare no network capability.
5. Submit. Certification is usually 1–3 business days.

Store takes 15% on apps. In return you get signing, updates and no SmartScreen warning.

**Option B — sell it directly (fastest)**

- itch.io, Gumroad or Paddle all support a $3.99 price and a live page the same day.
- Unsigned exes trigger SmartScreen ("More info → Run anyway"). At $3.99 that's an acceptable friction; most indie utilities launch this way.
- An OV code-signing certificate runs ~$200/year — you'd need 50 sales just to break even. Skip it for v1.

Suggested order: list on itch.io first to see if strangers buy it, then move to the Store once there's demand.

## Store listing copy (draft)

> **Tact — the clipboard queue**
> Copy many things — text, links, screenshots, whole files — and paste them in any order you like. `Ctrl+Alt+V` opens a small queue at the corner of your screen; `Enter` copies the next item and gets out of the way. Local tags, search by text or file name, de-duplication, optional number ordering. No account, no cloud, no network — your clipboard never leaves your PC. One-time $3.99.

## Known limits

- One shortcut at a time; four presets, no custom key capture yet.
- Images are stored downscaled to 1600 px on the long edge — fine for screenshots and chat, not for print-resolution art.
- Files are stored as paths, not copies: if you move or delete the file, the row says so instead of pasting nothing.
- Queue is capped at the most recent 200 items.
- Panel is anchored to the top-right of the active screen; the ball remembers where you dragged it.
- Single monitor: the ball lives on the primary screen.
- The encrypted queue is tied to your Windows account. Reinstalling Windows or moving to a new PC starts with an empty queue — that is the point, but it means the queue is not something you can carry across machines.

## Changelog

**1.7.1**

- The queue file is now swapped in a single rename (`MoveFileEx` with `MOVEFILE_REPLACE_EXISTING`). Previously the fallback path briefly deleted the file before moving the new one into place, so a backup tool, sync client or antivirus scanning at that instant could report the queue as missing. Readers now see either the old queue or the new one, never nothing.

**1.7**

- Queue and image cache are now encrypted on disk with DPAPI (current Windows account). Reading, syncing or backing up the folder yields undecodable bytes.
- Existing plaintext `queue.txt` / `img\*.png` from 1.6 and earlier are converted automatically on first launch.
- Tray switch **Skip secrets** (on by default): passwords, card numbers and ID numbers are no longer written to the queue at all. The footer reports `Secret not saved` instead of silently dropping them.
- Writes are now temp-file then swap, so a crash mid-save cannot corrupt the queue.
- Release builds no longer write `debug.log`; logging requires an explicit `debug.flag`, and it no longer records search terms.

**1.6**

- The thin bar on the right of the list is now a real draggable scrollbar. The list is no longer docked, so the system scrollbar and its arrow buttons stay outside the panel instead of peeking back in after a scroll.

**1.5**

- Copy pass for an international audience: short, plain English, no stray punctuation, status line reads `Clip 1 of 9` or `5 of 9 matches` instead of `9 items · #1`.
- Timestamps follow the Windows region setting — `2:35 PM` on an English system, `14:35` on a 24-hour one.
- Titles are cut by real pixel width (GDI ellipsis) instead of a fixed character count, so English, Chinese and mixed lines all fill the row properly instead of stopping early.
- Every shortcut mentioned in the UI (tray tooltip, messages) reflects the shortcut you actually chose.
- The ordering button is now `Sort`.

**1.4**

- No hover effects anywhere. Rows, buttons and the desktop ball look exactly the same whether or not the pointer is over them — only a click changes anything, so the panel and the ball cannot flicker or twitch under the cursor.
- Verified pixel-identical panel captures with the pointer outside the panel and resting on a row.

**1.3**

- Tray settings: change the global shortcut (4 presets), hide the desktop ball, drop always-on-top — so Tact stops fighting Office, launchers and whatever lives in the corner of your screen.
- The ball no longer repaints when the queue count is unchanged, and its hover state is de-bounced, so it stops twitching under the cursor.
- List hover repaints only the two rows involved instead of the whole list.

**1.2**

- Text, images, files and folders now share one queue — with thumbnails, extension badges, item counts and sizes.
- Search matches file names too.
- Layout scales with the display (100 / 125 / 150 / 200%), so the panel is crisp instead of interpolated.
- Hover, press and selection states no longer reload the list: no flicker while the cursor moves.
- The system scrollbar is gone for good, replaced by a 3 px hint — row width no longer jumps.
- The desktop ball grew to fit its badge; the count is never clipped.
- Fixed: duplicated file type in the subtitle, missing file names in search, black corners on the search box, clicks on the bin icon being read as a double-click.

**1.1**

- Search box, one-click clear with confirmation, empty and no-match states, round buttons, hover feedback, 12 px rounded panel.

## Source

Single file, `Tact.cs`, ~2,150 lines of C# 5 — no third-party packages, compiled with the `csc.exe` that ships with Windows:

```
csc.exe /target:winexe /codepage:65001 /optimize+ /out:dist\Tact.exe ^
  /r:System.dll /r:System.Core.dll /r:System.Security.dll ^
  /r:System.Windows.Forms.dll /r:System.Drawing.dll Tact.cs
```


