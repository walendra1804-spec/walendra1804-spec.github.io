---
title: "Terabox Stream: A Native Mac App for Streaming, Saving and Downloading Terabox & UC Drive Share Links"
description: "An open-source SwiftUI app that opens Terabox and UC Drive share links as a file tree or grid, streams video and audio inside the app, saves links as small .tblink files to stream later, and downloads with resume. This is the full logbook: every wall we hit (400141 need verify, expiring links, fake MP3s, 403 hotlinking, videos that stopped at 30 seconds, throttled downloads, fast HLS-to-MP4 downloads without ffmpeg, UC Drive's empty-subfolder sort bug, the 2-minute guest cap, and a macOS NSWindow double-free crash during Google OAuth) and how each one was solved."
date: 2026-11-07 20:00:00 +0700
author: "Panca Walendra Putra, Claude Opus 5.5 (v1.0–1.2) & Antigravity (v1.3)"
tags: [macos, swift, swiftui, avplayer, hls, terabox, uc-drive, streaming, reverse-engineering, open-source, troubleshooting]
---

*Setup: MacBook with Apple Silicon, macOS 26.5, Xcode 26.5, Swift 6 with strict concurrency. The app needs macOS 26. It started as a 1,000-line Python script, grew into a 5,600-line SwiftUI app over about four days, and expanded to ~8,400 lines of Swift (plus ~1,800 lines of Python) with full UC Drive support in version 1.3.*

**[Download Terabox Stream 1.3 for Mac](/downloads/Terabox-Stream-1.3-macOS.zip)**. Read [Download and install](#download-and-install) first, because macOS blocks the first launch. The full source is in [Terabox-Stream-1.3-source.zip](/downloads/Terabox-Stream-1.3-source.zip) under the MIT license.

*Updated 2026-12-31 for version 1.3: added full support for **UC Drive** share links (`uc-share.com`, `drive.ucweb.com`, `drive.uc.cn`) alongside Terabox — nested folders in list and grid views, 360×640 HD video thumbnails, 4-worker parallel Range seeking, `.tblink` library compatibility, and full-duration playback/downloads for videos longer than 2 minutes via a separate UC Drive account (with working Google OAuth sign-in). Logbook entries #17 to #20 document every bug we hit on the way. Version 1.2 (2026-11-28) added fast Terabox video downloads packed from HLS into MP4 (#16). Version 1.1 (2026-11-08) made videos start right away again, added a quality fallback and parallel downloads (#13 to #15).*

![Terabox Stream showing a small test share as a file tree, with folders, an MP3 and a Live Photo](/assets/terabox-stream/tree.png)

*A small test share in list view. The share's ID is hidden in the link field. This screenshot is from the first build: the grid, thumbnails and library checkboxes came later. The interface is in Indonesian, because that is who it was built for, so English names are given in brackets below.*

## What it's for

Terabox — and now **UC Drive**, which follows a very similar share-link model — give away a lot of free storage, so people share big folders of video and images through them. Their share pages are slow to browse, though, and to watch anything you either sit in their web player or download whole files first.

Terabox Stream treats a Terabox or UC Drive share link like a folder on your Mac:

- **Paste a link and see everything.** Supports both Terabox (`1024terabox.com`, `terabox.app`, etc.) and UC Drive (`uc-share.com`, `drive.ucweb.com`, `drive.uc.cn`). Every folder and subfolder appears as one tree, or as a YouTube-style grid with HD thumbnails.
- **Stream in the app.** Double-click a video, song or image and it opens in a native macOS player, with fast seeking. The file itself is never saved to disk.
- **Preview by hovering.** Rest the pointer on a video card and it plays silently: 4 seconds at 1/5 of the video, then 2/5, 3/5, 4/5, then the last 4 seconds, then back to the start.
- **Save the link, not the file.** "Simpan" (Save) writes one tiny `.tblink` file per item into a library folder. It holds the share link, provider and file ID, about 500 bytes. Opening it later fetches a fresh stream. My library of 271 saved items takes almost no disk space.
- **Download when you want a real copy.** Pick files, or tick them in the library, and they download one by one, with resume and the original folder structure.
- **Log in once per service.** Built-in login windows for Terabox and UC Drive pick up your sessions and store them separately in the macOS Keychain. You never have to copy a cookie by hand (though manual cookie import/paste is also there as a fallback).

There is also a command-line version, `terabox.py`, in the source package. It needs only Python 3, supports both Terabox and UC Drive, and shares the same `.tblink` library format with the app.

> This is an unofficial client. It talks to the same web APIs that Terabox's and UC Drive's own sites use, so it can break whenever either service changes those APIs. Use it for files you are allowed to access, and treat your login sessions like passwords.

## How to use it

### Open a share

Paste a Terabox or UC Drive link into the field at the top and press Return. ⇧⌘V opens whatever supported link is on the clipboard. Links with an access code ask for the code. A link that already ends in `?pwd=abcd` is unlocked automatically.

**Daftar** (List) shows a tree with name, size and type columns. **Grid** shows cards grouped by folder. Switch with the toolbar control, ⌘1 or ⌘2. The ⓘ button opens an inspector with the file's details.

### Play

Double-click any audio, video or image. The player opens on top of the page, and the **‹** button or ⌘[ takes you back to exactly where you were, with the same scroll position and the same folders open.

![The player with the test share's song, showing a large title, the line "Diputar lewat HLS MP3 128 kbps" and the playback bar](/assets/terabox-stream/player.png)

- **Terabox video** streams over Terabox's own HLS stream. On automatic quality the app tries 720p, then 480p, then 360p. Change it with the quality menu in the toolbar or **Pemutaran › Kualitas Video** (Playback › Video Quality). If the quality you chose isn't available, the app tries the others before it falls back to the original file, which is slow on a free account.
- **UC Drive video** plays directly without login for clips up to 2 minutes (using 4-worker parallel Range streaming so far seeks finish in half a second). For videos longer than 2 minutes, UC Drive caps guest previews at 2:00 — signing in with a free UC Drive account unlocks full-duration playback (HLS or MP4 via UC's official `file/v2/play` endpoint, with quality selection) and full original downloads.
- Audio plays from the original file, with an automatic switch to Terabox's HLS audio when the file can't be seeked.
- The line under the title says which source is playing: the original file, or HLS and its quality.

### Save to the library

⌘S saves the open share, or just the selected items, to the library. The library mirrors the share's folders and shows up in the sidebar under **Perpustakaan** (Library). Click an item to play it. `.tblink` files also open from Finder with a double-click.

The default library is `~/Terabox Stream/Perpustakaan`. You can move it in Settings (⌘,), for example to the folder `terabox.py` uses.

### Tick and download from the library

- Click a card, or the round check that appears in its corner, to tick it. In list view, every row has a checkbox.
- Ticking a folder means every file inside it.
- **Pilih semua** (Select all) at the bottom ticks everything on the page. The bar also shows how many files and how many megabytes are ticked.
- **Unduh N File** (Download N files), ⌘D, downloads to the default folder. **Unduh ke…** (Download to…), ⌥⌘D, asks for a folder first.
- Double-click still plays. Moving to another folder clears the ticks.

### Downloads

Files download one at a time, each with its own progress bar, and can be stopped and resumed. A file that is already complete is skipped. The default folder is `~/Downloads/Terabox`.

**Videos have two modes.** Pick one with the **Video: Cepat / File Asli** button on the Downloads page, or **File › Unduhan Video** (Video downloads):

| Mode | What you get | Speed on a free account |
|---|---|---|
| **Cepat** (Fast, the default) | The streaming version: Terabox's own 720p, 480p or 360p transcode, the same picture you watch in the app, saved as `<name> (480p).mp4` | An 85 MB video took **12 seconds** and came out as 8.3 MB at 480p |
| **File Asli** (Original file) | The original file, byte for byte, at full quality | About 15–60 KB/s in total, so that same video takes 45–90 minutes |

A video that is already downloading in original mode has a **Versi Cepat** (Fast version) button on its row. It stops the slow download, keeps its `.part` file so you can finish it later, and fetches the fast version instead. If the fast version can't be used for a file (for example, the stream is encrypted or still being prepared), the app says why and downloads the original.

Files that aren't videos, videos in original mode, and UC Drive downloads (which aren't throttled like Terabox's `dlink`) download directly in parallel pieces (4 MB chunks on Terabox, 1 MB chunks on UC Drive) over up to 8 connections at once. Finished pieces are recorded in a small `.part.json` next to the `.part` file, so a stopped download carries on where it left off.

If you only want to watch, saving to the library is still the easiest: it takes no disk space, and the video streams almost as if it were already on your Mac.

### Account

The **Akun** (Account) menu and **Settings (⌘,)** manage **Terabox** and **UC Drive** accounts completely separately, in two distinct Keychain entries. Cookies are never sent across providers.

- **Terabox:** **Akun › Masuk ke Terabox…** opens Terabox's login page inside the app and saves only the `ndus` session cookie. **Akun › Impor cookie.txt…** imports from a text file. Browsing works without logging in, but HLS video and some files require login.
- **UC Drive:** **Akun › Masuk ke UC Drive…** opens `drive.ucweb.com/login` inside the app (supporting Google sign-in popups, email/OTP, or **Tempel / Impor Cookie…**). Browsing folders, images, hover previews, and videos up to 2 minutes work without logging in; videos longer than 2 minutes and full original downloads require a free UC Drive account.

### Keyboard shortcuts

| Keys | Action |
|---|---|
| ⌘L / ⇧⌘V | Focus the link field / open the link on the clipboard |
| ⌘1 / ⌘2 | List / grid |
| ⌘S | Save to the library |
| ⌘D / ⌥⌘D | Download / download to a chosen folder |
| Space | Play or pause |
| ⌘← / ⌘→ | Back or forward 10 seconds |
| ⌘. | Stop playback |
| ⌘[ | Back to the page you came from |
| ⌘, | Settings |

## How it works

```text
 Terabox / UC Drive APIs ──► ShareClient (TeraboxShare / UCShare actors)
                                │   file tree, thumbnails, playback & download links
                                ▼
                   StreamServer on 127.0.0.1  ◄── AVPlayer asks for /p/<token>/stream.mp4
                    ├─ direct: original file, Range passthrough (4-worker parallel on UC)
                    └─ hls: rewritten .m3u8 playlist (#EXT-X-MAP/#EXT-X-KEY + segments)
```

1. **Opening a share** routes through `ShareClient`. On Terabox it loads the share page for session cookies and `jsToken`, calls `shorturlinfo`, then walks `share/list` 20 items per page. On UC Drive it calls `POST /1/clouddrive/share/sharepage/v2/detail` with `X-U-Req-Res-Encoding: no` for the `stoken` and top page, then walks `GET /1/clouddrive/share/sharepage/detail` per folder.
2. **Download links** expire after ~1–3 hours on both services, so the app asks for fresh URLs on demand and never stores them.
3. **Playback** goes through a small HTTP server inside the app, bound to `127.0.0.1`. AVPlayer can't attach cookies and Referer headers to every request, can't renew an expired link halfway through a film, and can't fan out parallel Range requests to beat per-connection OSS caps. The server does all of that and rewrites HLS playlists (including `#EXT-X-MAP` and `#EXT-X-KEY` tags) through itself.
4. **Saving** writes JSON in the exact `.tblink` format the Python script writes (`provider: "uc"`, `fid`, `fid_token`, and `share_id_str` are added for UC Drive while keeping Terabox `.tblink` files unchanged), so both tools share one library.
5. **Downloading** large files uses up to 8 parallel Range requests sharing one download link; Terabox videos default to the fast HLS-to-MP4 path, while UC Drive downloads use parallel original-file transfer directly.
6. **Diagnostics:** which source each video used, and why, is written to the macOS log. Read it with `/usr/bin/log show --last 1h --predicate 'subsystem == "com.walendra.TeraboxStream"'`.

## The logbook

This is the part that matters most for next time. The app was built by Claude Opus 5.5 working on my Mac, and I tested each version and reported what broke. Every problem below is real. Where we never proved the cause, it says so.

### 1. Some files download as a guest, others don't

**Symptom:** the first version of the script downloaded the MP3 from our test share without logging in, but the `.livp` (Live Photo) file in the same share always failed with errno 31045, "user not exists".

**What we found:** this is consistent per file, not random. We tried several times and got the same result each time. A free account's `ndus` cookie fixes it.

**Lesson:** start without an account to see what works, and make "this needs a login" a clear message instead of a crash.

### 2. Download links expire, so save something else

**Problem:** I wanted to "save" a video as a link to stream later, instead of downloading it. The obvious thing to save is the download link, but it stops working after about an hour.

**Solution:** save the permanent address instead: the share link, the access code if there is one, and the file's `fs_id`. Every time the item is opened, the app asks Terabox for a fresh link. This became the `.tblink` format, and the whole library is built on it.

**Lesson:** before you store a URL, check how long it lives.

### 3. errno 400141 "need verify"

This was the hardest one, and it came back in several forms.

**Symptom:** a private share from someone else opened fine in Safari, but the script failed with `share/list errno=400141 need verify`.

**What didn't work:** a web search found nothing that explained 400141. The two fixes we tried first were real bugs, but neither one cured it:
- When a login cookie was present, the script sent only `ndus` and dropped the session cookies from the share page (`csrfToken`, `browserid`, `TSID`). With a login, Terabox also redirects to a different host (`www.1024tera.com` or `dm.terabox.app`), and the script kept talking to the old one. Both were fixed: all cookies are now merged and sent together, and every API call goes to the host the last redirect ended on.
- Our `share/list` parameters were an older set. They now match the official site exactly.

**What worked:** reading Terabox's own web JavaScript and comparing it with what we sent. Their site sends a `devuid` parameter (the `browserid`) with every request, and we didn't. Once we added it, the same `share/list` call that had been refused went through.

**What we also learned:**
- 400141 is a temporary anti-bot check tied to the session. Our test share hit it too after several requests in a row, and passed again a few minutes later. As a guest, the same request often passed.
- Safari never hit it, partly because the share page already contains the top folder's listing, so the site never calls `share/list` for it.

**Final design:** send `devuid` always, retry 400141 with a delay, fall back to the folder list embedded in `shorturlinfo`, then try as a guest. Download files one at a time. Keep test runs small, because every aggressive test loop on a real account makes the problem worse.

**Lesson:** when an error code isn't documented anywhere, the official client is the documentation. Compare what it sends, parameter by parameter.

### 4. Playing video the way Terabox's player does

**Problem:** streaming the original file works for MP4, but not for MKV in a Mac player, and the original files are big.

**What we found:** Terabox's web player uses HLS from `/share/streaming`, with types like `M3U8_AUTO_480`. The request needs a `sign`, and their JavaScript computes it as an HMAC-SHA1 over the client type, channel, `browserid` and a timestamp, using a key that ships inside the script. With that, we get the same playlists as their player. Terabox has already converted these streams to H.264, so even MKV files play.

**Other findings:**
- For our account, `M3U8_AUTO_720` always returned errno 130, so in practice the app falls through to 480p.
- An error of 31304 means the stream type doesn't match the file.

**Lesson:** if the website can play it, the website's code tells you how.

### 5. AVPlayer can't add cookies, so give it a local server

**Problem:** the playlist needs cookies, segments need a Referer header (see #9), links expire, and AVPlayer has no simple way to do any of that per request.

**Solution:** a small HTTP server inside the app, built on `NWListener` and bound to `127.0.0.1`. AVPlayer plays `http://127.0.0.1:<port>/p/<token>/stream.mp4`. The server adds the headers, swaps in a fresh link when one expires, and passes Range requests through for seeking. It also rewrites HLS playlists so every segment goes through the same server. The Python script uses the same idea with a browser as the player, which proved the design before any Swift was written.

**How we tested it:** bytes 3,000,000 to 3,000,099 requested through the server matched the downloaded file exactly.

### 6. The "MP3" that could not be seeked

**Symptom:** the test song played, but after a seek it went silent. AVPlayer reported "paused" with a full buffer and no error.

**What didn't work:** we first looked at our server, and then at who was pausing the player. Neither was the problem.

**What we found:** the file named `….mp3` wasn't an MP3. Its first bytes are `ftypdash`: it's fragmented MP4 audio, probably saved from YouTube under the wrong name. AVPlayer can't seek in that format even when the file is on the local disk.

**Solution:** read the first 16 bytes before playing. If they show a fragmented MP4 brand (`dash`, `iso5`, `iso6`, `msdh`), play Terabox's HLS MP3 version instead, which seeks fine.

**Lesson:** trust the bytes, not the file extension.

### 7. Testing an app without touching the user's mouse

The app was built while I was using my Mac for other things, so Claude couldn't take over my screen.

**Solution:** a self-test mode inside the real app. Launched with `-selftest` and a few environment variables, it opens a test link, saves, downloads, plays, seeks and checks each result. It mutes audio, writes a report, and pauses at named checkpoints so a script can capture that one window. It never quits or captures the copy of the app I was using.

**Problems with the testing itself:**
- Screenshots came out blank because the script picked the wrong window. Filtering windows by the test app's process ID fixed it.
- `screencapture -l` later started failing with "could not create image from window" even though permission was granted. A 15-line ScreenCaptureKit helper replaced it.
- Web pages in a `WKWebView` don't render in a screenshot while the window is in the background. Only the screenshot was affected. The page itself had loaded.

**What the self-test can't do:** real clicks, real hovering and physical key presses. Those I tried myself.

### 8. Small build problems worth remembering

- **Signing:** the first build failed with "No Mac Development certificate" for a guessed team ID. The real team ID is the `OU` field of the certificate. We signed with a fixed development certificate so that the Keychain wouldn't ask for permission again after every rebuild.
- **Swift 6 concurrency:** a `NotificationCenter` observer that logged from its closure failed to compile ("sending 'note' risks data races"). The fix was to read what we needed from the notification first, then log inside `MainActor.assumeIsolated`.
- **Login window:** Terabox's login form was cut off. A larger, resizable sheet with `pageZoom` at 0.8 fixed it.

### 9. Hover preview: three bugs in a row

**Bug 1, stuck at the last part.** The preview played 1/5 to 4/5 and then froze. An exact seek (zero tolerance) to 4 seconds before the end never finished. The fix was a seek with 0.3 seconds of tolerance that isn't awaited, plus a timeout on waiting for the position.

**Bug 2, nothing moves on real videos.** The test share has no video, so the mechanism had been tested with the MP3. On my library, nothing played. The logs showed that every video segment was refused with 403, errno 31426, "hotlinking forbidden". Terabox's video CDN wants a `Referer` header pointing at the Terabox site. After we added it, the first frame appeared after about 3 seconds when logged in and about 5 seconds as a guest. This same bug had been quietly breaking HLS in the main player too, which had been falling back to the original file without anyone noticing.

**Bug 3, a 14-second TikTok.** Five 4-second parts don't fit in 14 seconds, so they overlapped. Videos shorter than 20 seconds now play whole and loop.

**Lesson:** a fallback can hide a broken primary path. Log which path was actually used.

### 10. Back to where you were

**Request:** after playing something, go back to the same scroll position.

**Solution:** don't navigate away at all. The page stays alive underneath the player, hidden and not clickable, and Back just uncovers it. Rebuilding the page and restoring the scroll offset would have been fragile.

**How we tested it:** scroll the grid to 700 points, open a file, press Back. The position was 700 again, and it was the same view, not a rebuilt one.

### 11. The fatal one: videos that stopped after 20 to 35 seconds

**Symptom:** after the update, videos that used to play in full ended after 20 or 35 seconds, even though their size showed they were much longer.

**What didn't work:** we couldn't reproduce it.
- We checked playlists directly for videos of 73 seconds, 6 minutes and 1 hour. All of them were complete and ended with `#EXT-X-ENDLIST`.
- A scan of more videos found every playlist matching the original length within a second.
- Fetching the same playlist six times in a row returned 391 seconds every time.

**What found it:** the macOS system log from my running copy of the app. AVPlayer logs its own decisions, and for the main player it logged `Scheduled endTime at 30`. So at that moment the app really had been given a playlist only about 30 seconds long. Our best guess is a stream that Terabox was still preparing, but we never caught one ourselves, so that part is unconfirmed.

**Solution:** stop trusting the playlist. Before choosing HLS, the app now:
1. adds up the segment lengths and checks for `#EXT-X-ENDLIST`;
2. measures the original file's real duration with `AVURLAsset`, through the local server;
3. uses HLS only if it is complete and no more than max(3 seconds, 3%) shorter. Otherwise it plays the original file.

**How we tested it:** a test switch that cuts the playlist to 3 segments. With it on, the app chose the original file and played 372.7 seconds. With it off, the same video played over HLS at 480p for 373 seconds.

**Lesson:** when you can't reproduce a bug, check the data at the point where it enters your app, and guard against the bad case you can describe.

> **Changed in 1.1:** this check made every video slow to start, so it now runs only when a playlist looks wrong. See [#13](#13-the-fix-for-11-made-every-video-slow).

### 12. Ticking items in a grid

**Request:** checkboxes on every item, in grid view too, with "select all" and a download button, for saved links.

**Problems:**
- In the grid, one click ticks and a double-click plays. A double-click also delivers a single click first, so it ticked and then unticked the card. Since the two toggles cancel out, the double-click handler can simply open the item.
- The check badge has to sit above the card's click handlers. Otherwise clicking the badge also triggers the card.
- Saved links can come from many different shares, so the download groups them by share link, opens each share once, and queues the files one by one to avoid #3.

### 13. The fix for #11 made every video slow

**Symptom:** a day after version 1.0, I reported that videos took ages to load and then lagged, and that downloads crawled. The same video played smoothly on my phone over the same Wi-Fi.

**What found it:** the macOS log of my running copy, again. AVPlayer logs its own bandwidth estimates:
- From 23:01 to 23:04, HLS measured 18 to 41 Mbit/s.
- After that, the app kept requesting the original file (`stream.mp4`) through its local server. The player's estimate dropped to 100 to 300 kbps, with stall warnings.

**Cause:** the fix for #11 measured the original file's duration before every video, and the hover preview did the same on every card. On a free account the original file comes through Terabox's throttled download path. So every check was slow, and all of them competed with streaming and downloads for bandwidth.

**Fix:** start HLS immediately, and touch the original file only when the playlist looks wrong:
- it has no `#EXT-X-ENDLIST`; or
- it is too short for the file's size. "Too short" means the implied bitrate (file size divided by playlist length) is above 40 Mbps. Videos in my library measured 3 to 12 Mbps, while a 30-second playlist for a 500 MB file implies 133 Mbps.

Previews skip the check entirely. The truncated-playlist test from #11 still switches to the original file.

**Lesson:** a safety check has to cost less than the bug it guards against. Check the cheap evidence first, and pay for the expensive check only when the cheap one looks wrong.

### 14. "I opened the new version and nothing changed"

**Symptom:** after the rebuild, it felt exactly the same to me, and I suspected Spotlight had opened an old copy.

**What we checked first:** which app had actually run.
- Both copies on disk had the same new binary, with matching hashes.
- The log showed the session had started after the rebuild.

So it wasn't an old copy. There was an old Debug build from the first day that Spotlight could find, and we deleted it anyway.

**What the log showed:** the hover preview played over HLS at 12.8 Mbit/s, but the main player opened the original file and sat waiting.

**Cause, as best we can tell:** my settings had the quality fixed at 480p, and a fixed quality meant only `M3U8_AUTO_480` was tried. If that request failed for any reason, the app went straight to the slow original file. The preview tries 360, 480 and 720, which is why it worked. We never saw the exact error for that video, because the app didn't log its decisions yet.

**Fix:**
- A chosen quality is tried first, then lower ones, then higher ones (480, 360, 720), and the original file comes last.
- Every source decision is now written to the macOS log with `os.Logger`: which HLS quality was used, or why HLS failed. There are no cookies, links or file names in it.

**How it was verified:** in my use afterwards, the log shows video after video playing over HLS at 360p or 480p, and playback was smooth. In my words: faster than before, for both playing and previews.

**Lesson:** prove which build ran before you debug the code. Then log the decisions your app makes, not only its errors, because they are what you need when a user says "it's slow".

### 15. Downloading a 500 MB file at 30 KB/s

**Symptom:**
- a 15 MB MP4 downloaded at about 110 KB/s;
- a 500 MB one crawled at about 30 KB/s (measured from its `.part` file: 306 KB in 10 seconds);
- the small test files had come down at 1.3 MB/s.

**What we found:** the download code was one plain connection, with nothing wrong in it. The limit comes from Terabox, which throttles free accounts and seems to be harder on big files. That last part is our reading of these numbers, because Terabox doesn't document it.

**Fix:** a parallel range download, the way IDM and aria2 work.
1. The `.part` file is created at full size.
2. The file is split into 4 MB pieces. 8 connections each take a piece, request it with `Range: bytes=a-b`, and write it straight to its position with `pwrite`.
3. Finished pieces are listed in `.part.json`, so the download resumes after a stop. A `.part` file from the old single-connection version is reused.
4. All connections share one download link, and only one refresh can run at a time, to stay clear of 400141.
5. If the server answers a Range request with 200 instead of 206, the app falls back to one connection.

**How it was verified:**
- The test files came out identical, byte for byte, to the single-connection download.
- We killed the app with `kill -9` halfway through and resumed the download. The result was identical again.
- On the real 500 MB file, at most 31 MB was written in about 5 minutes, including what the old version had already written. That is roughly 70 to 100 KB/s: 2 to 3 times faster, not 8 times. So Terabox seems to limit the account or the whole transfer as well, not just each connection.

**Outcome:** downloads are faster, but big files are still slow on a free account. In practice I now save big videos to the library instead. They take no disk space, and they stream over HLS so quickly that they feel already downloaded.

**Lesson:** more connections only help up to the server's next limit. Sometimes the best fix for a slow download is not to download.

> **Changed in 1.2:** videos no longer go through this path by default. See [#16](#16-an-85-mb-video-at-1020-kbs-and-the-path-terabox-doesnt-throttle).

### 16. An 85 MB video at 10–20 KB/s, and the path Terabox doesn't throttle

**Symptom:** an ordinary 85 MB MP4 downloaded at 10–20 KB/s, even with the 8 connections from #15. The log showed the parallel path was in use:

```
unduh paralel: 21 potongan, 21 tersisa, 8 koneksi
```

(parallel download: 21 pieces, 21 left, 8 connections.) After 29 minutes, the `.part.json` file listed 13 of 21 pieces finished: about 31 KB/s on average. Measured with `nettop` over 20 seconds while the app downloaded on its own, it got **15 KB/s**.

**What we measured:** a small Python script, using the same API as the app, fetched the same file two ways at the same moment:

| Path | Server | Speed |
|---|---|---|
| Original file (`dlink`), 1 connection | `kul-ddata.terabox.app` | 31.0 KB/s |
| Streaming segments (HLS 480p), one by one | `kul-vdata.terabox.app` | 2,714–3,433 KB/s per segment |

So the streaming path was about 100 times faster. One thing looked odd: my single script connection got 31 KB/s, while the app's 8 connections together also got about 31 KB/s.

**What didn't work (a wrong guess):** I guessed that Terabox limits each download link, since all 8 of the app's connections share one link. I predicted that 2 connections on one link would total about 31 KB/s, and 2 connections on 2 different links about 62 KB/s. The test said otherwise:

| Test | Each connection | Total |
|---|---|---|
| 2 connections, the same link | 24.7 and 16.6 KB/s | 41.3 KB/s |
| 2 connections, 2 different links | 10.3 and 8.3 KB/s | 18.6 KB/s |

Different links were slower, not faster, so the guess was wrong. My mistake was trusting the first test, which ran while the app was also downloading. I also ruled out HTTP/2 combining the connections into one, because both servers answer over HTTP/1.1. **Our best reading** is a cap of roughly 15–60 KB/s in total per account or per IP, which changes from minute to minute. That is unconfirmed. Either way, no number of connections gets around it.

**What found the fix:** if the original file is capped but the stream isn't, download the stream. Before writing any code, I checked whether the stream could become a normal MP4 without `ffmpeg`, which isn't on a stock Mac.
1. A small parser read the 26 MPEG-TS segments: H.264 video and AAC audio. Their timestamps run on without a break from 1.56 to 242.12 seconds, and every segment has the same video settings. That includes the last 1-second segment, which comes from a different file after an `#EXT-X-DISCONTINUITY` tag.
2. On macOS 26, `AVURLAsset` opens a joined `.ts` file directly and reports it as playable and exportable.
3. A passthrough export to MP4 took 9.9 seconds. Every one of the 5,992 video frames decoded without an error.

**Fix:** a new download mode for videos, used by default:
1. Ask for the HLS playlist (720p, then 480p, then 360p).
2. Download the segments 4 at a time into a `<name>.parts/` folder. Finished segments survive a stop.
3. Join them, and repackage with AVFoundation, without re-encoding:

```swift
let session = AVAssetExportSession(asset: AVURLAsset(url: joinedTS),
                                   presetName: AVAssetExportPresetPassthrough)!
try await session.export(to: out, as: .mp4)
```

4. Check that the MP4's length matches the playlist (within 3 seconds or 2%), then save it as `<name> (480p).mp4`.

If any step can't work (an encrypted stream, segments that aren't MPEG-TS, a failed export), the app falls back to the original file and shows the reason on the row. The quality goes in the file name so the fast version can't be mistaken for the original.

**How it was verified:** a new `fastdl` step in the app's self-test, run on the same file. All 9 checks passed:
- the fast version finished in **12 seconds**: the segments took 1 second over 4 connections, and the packaging took 9;
- the result was 8,276,841 bytes, 240 seconds long, with 1 video and 1 audio track, and all 5,992 frames decoded;
- downloading it again was skipped;
- switching a running original download to the fast version worked, and the original's `.part` file was kept.

A run of the old download test on the test share (an MP3 and a Live Photo) passed too, so the original path still works.

**The trade-off:** the fast version is Terabox's transcode, not the original. For my account that means at most 480p (720p is refused with errno 130), and 8.3 MB instead of 85 MB. For watching, that's what I was already watching in the app anyway. When the full quality matters, File Asli is still there.

**Small things that cost time:**
- In zsh, `log show ...` fails with `too many arguments`, because `log` is a zsh built-in. Use `/usr/bin/log`.
- macOS has no `timeout` command. `perl -e 'alarm 300; exec @ARGV' <command>` does the same job.
- The new self-test step empties its download folder first, so it refuses to run without a separate test folder. Otherwise a mistake could wipe the user's real downloads.

**Lesson:** when one path is throttled, look for a path the service doesn't throttle, and measure each path before guessing why it's slow.

### 17. Adding UC Drive: the sort parameter that silently emptied every subfolder

In late December I wanted the same app to open **UC Drive** (`uc-share.com` / `drive.ucweb.com`) share links, since UC Drive now uses a very similar file-sharing model for videos and images. Adding a `ShareClient` protocol and `UCShare` actor got a single-video link playing right away — and immediately ran into two bugs on a share with nested folders.

**Symptom 1:** on a share with nested folders, grid view didn't show the folders at all, and list view showed the folder name with 0 files inside and wouldn't open it. Yet the folder item's metadata reported `include_items > 0`.

**What we found:** `GET /1/clouddrive/share/sharepage/detail` was answering `code: 0` with `"list": []` — no error, just an empty array. Comparing the query string against UC Drive's own web bundle turned up one difference: we sent `_sort=file_type:asc,file_name:asc`, while UC's web app sends `_sort=file_type:asc,updated_at:desc`. Switching that single parameter made every nested subfolder appear immediately. We also added a fallback that retries with `_sort=""` if a folder with `include_items > 0` ever comes back empty.

**Symptom 2:** thumbnails looked blurry in grid view.

**What we found:** the `thumbnail` URL returned in `sharepage/detail` is only `100×178` pixels. Meanwhile `sharepage/video_preview` returns a `preview_url` in WebP at **`360×640`** (about 13× more pixels). We upgraded UC video thumbnails to fetch `preview_url` and bumped the UC disk cache key prefix to `uc2_<fid>` so previously cached `100×178` thumbnails wouldn't stay stuck on disk.

**Lesson:** an undocumented API can return HTTP 200 and `code: 0` with an empty list just because it dislikes a sort key. Cross-check `include_items` against the returned count, and match the official client's default query parameters.

### 18. Slow far-seeking on UC Drive's direct video stream

**Symptom:** jumping far ahead in a direct UC Drive video took several seconds to resume, even though the file came from Aliyun OSS.

**What we found:**
- A single HTTP connection to UC's OSS endpoint was throttled per connection, so jumping past the current buffer crawled while AVPlayer waited to refill.
- When AVPlayer abandoned an old Range request on a seek and opened a new one, the old upstream download wasn't cancelled immediately, so stale reads competed with the new seek position.
- AVPlayer's large default forward buffer kept pulling megabytes ahead of the playhead on direct streams.

**Fix:**
1. Added a **4-worker parallel Range reader** inside `StreamServer` for direct UC Drive video: a fast solo 256 KB first chunk gets playback started immediately, followed by a 4×512 KB sliding window (~4× throughput compared to one OSS connection).
2. Hooked `NWConnection` EOF/disconnect detection straight into task cancellation so seeking drops the old upstream request immediately.
3. Raised `URLSessionConfiguration.httpMaximumConnectionsPerHost` to `12`, set `item.preferredForwardBufferDuration = 5` on direct UC `AVPlayerItem`s, and tuned `ParallelDownload` to 1 MB chunks on UC Drive.

**How it was verified:** in `-selftest` against a live UC Drive clip, seeking to 13 s finished in **573–583 ms** with zero stalls and immediate playback continuation.

### 19. The 2-minute wall on UC Drive videos (and `X-U-Req-Res-Encoding: no`)

**Symptom:** after uploading a 10-minute test video (54.1 MB, 600 s) to the test share, playback stopped dead at **2:00** with nothing after it.

**What we found:** inspecting the JSON from `GET /1/clouddrive/share/sharepage/video_preview` exposed it immediately:

```text
data.duration           = 600   (10 minutes, full file = 54,118,398 B)
data.play_info.duration = 120   (2 minutes, low-res 270x480 = 6,326,018 B)
```

UC Drive's own web app enforces a 2-minute trial for guests ("The trial is over, save to view the full HD video"). Even worse, calling UC's authenticated endpoints (`/1/clouddrive/share/sharepage/save`, `/1/clouddrive/file/v2/play`, `/1/clouddrive/file/download`) initially returned unreadable binary blobs marked `X-U-Content-Encoding: wg`.

**What worked:** reading UC Drive's web JavaScript bundles (`5243.68b49c.js`, `video_bootstrap.2094f3.js`, `share_bootstrap.35ad5b.js`). Their own web client sends one header — **`X-U-Req-Res-Encoding: no`** — which instructs `m-intldrive.ucweb.com` to return plain JSON on every endpoint.

**Fix:** implemented UC Drive's full official playback flow with a separate free UC Drive account stored in its own Keychain slot (`uc-cookie`, strictly isolated from Terabox's `ndus`):
- **Videos ≤ 2 minutes:** play directly from `video_preview` without requiring login.
- **Videos > 2 minutes (logged in):** save the file once into a `TeraboxStream_Cache` folder in the user's UC Drive via `POST /1/clouddrive/share/sharepage/save` + polling `/1/clouddrive/task` (reusing cached entries by name + size, clearing the cache folder on `41015 SAVE_CAPACITY_LIMIT`, and using the original `fid` directly when `is_owner == 1` or code `41017 SAVE_OWNER_LIMIT` for your own shares). Then stream full duration via `POST /1/clouddrive/file/v2/play` (`supports: "fmp4,m3u8"`, HLS with dynamic segment host allowlisting + `#EXT-X-MAP`/`#EXT-X-KEY` rewriting, or MP4), or download the full original via `POST /1/clouddrive/file/download`.
- **Videos > 2 minutes (guest):** instead of silently cutting off at 2:00, both the player and downloader stop upfront with a clear message and a **Masuk ke UC Drive…** button (and reload automatically once signed in). Hover previews in grid view still work without login using the preview clip.

### 20. Google OAuth succeeded — and immediately crashed the whole app

**Symptom:** I opened **Akun › Masuk ke UC Drive…**, clicked Sign in with Google, completed the Google login inside the popup window, and the exact moment the popup closed, the **entire app vanished**. Twice in a row.

**What found it:** the macOS crash report in `~/Library/Logs/DiagnosticReports/Terabox Stream-*.ips`:

```text
Exception: EXC_BAD_ACCESS (SIGSEGV)
  libobjc.A.dylib: objc_release
  AppKit: -[_NSWindowTransformAnimation dealloc]
```

**Cause:** a classic macOS AppKit + Swift ARC trap. To let Google OAuth's `window.open(...)` popup keep `window.opener` and share `WKHTTPCookieStore`, `LoginSheet` created a child `NSWindow` and held it in a Swift property. In AppKit, **`NSWindow.isReleasedWhenClosed` defaults to `true`**. When Google OAuth finished and called `window.close()`, AppKit released the window inside `close()`, and Swift ARC / `_NSWindowTransformAnimation` released it a second time — instant double-free `SIGSEGV`.

**Fix:**
1. Set `win.isReleasedWhenClosed = false` and `win.animationBehavior = .none` on OAuth popup windows.
2. Detach `WKWebView` delegates cleanly and defer `win.close()` to the next main runloop turn after `webViewDidClose`, so WebKit finishes its callback before the view tears down.
3. Verify the resulting UC Drive cookies directly against `/1/clouddrive/member` and `/1/clouddrive/file/sort` (with a re-check queue so late-arriving cookies during redirect aren't missed) instead of relying on a hardcoded list of cookie names.

**Outcome:** after rebuilding, Google sign-in inside the app completed without crashing, saved the UC Drive session to Keychain automatically, and played the full 10-minute video smoothly.

## Principles we'd reuse

These are the things to start with next time, instead of starting from zero:

1. **Prove the mechanism in the simplest tool first.** A Python script with a browser as the player proved the API, signing and streaming design before the app existed.
2. **The official client is the documentation** for an undocumented API. Read its JavaScript and copy what it sends — that solved `devuid` (#3), HLS signing (#4), UC's `_sort` quirk (#17), and `X-U-Req-Res-Encoding: no` (#19).
3. **Go easy on the real account.** Rate limits get worse with every burst. Download files one at a time and keep test runs small.
4. **Store permanent IDs, not temporary URLs.**
5. **Check the bytes,** whether that's a file's real format or a playlist's real length.
6. **Make every fallback visible.** Show or log which path was used, or a broken path can hide behind a working one for weeks.
7. **Build a self-test into the real app.** It caught most of these bugs, and it let the work go on without taking over my computer.
8. **Be honest about what wasn't tested,** and say it every time.
9. **A safety check must cost less than the bug it prevents.** Use cheap evidence first.
10. **Log decisions in the shipped app,** not just in the test harness. The fixes in #11, #13, #14 and #16 all came from reading the real app's log.
11. **Look for a second path.** The same content often comes from more than one server. One may be throttled and the other not (#16).
12. **Write the guess and the prediction down before the test,** and run speed tests with nothing else downloading. That is how the wrong guess in #16 was caught in minutes, not days.
13. **Never trust AppKit defaults with Swift ARC.** Any `NSWindow` stored in a Swift property needs `isReleasedWhenClosed = false` before you ever call `close()` (#20). And when verifying a web login, validate the cookies against a real authenticated API endpoint instead of guessing cookie names.

## What was and wasn't tested

- **Self-test with a small Terabox test share** (an MP3 and a Live Photo): the file tree, thumbnails, grid, saving (`.tblink` identical to the Python script's output), downloading with skip, a Range request through the local server, playing and seeking at 60 and 120 seconds, the preview cycle, Back, and ticking and downloading from the library.
- **On real videos in my library, through logs only:** the hover preview, HLS durations, and the duration check described in #11.
- **By hand:** I use the app day to day, for browsing shares, video playback, the grid and the library. The self-test can't move the mouse or press keys, so real clicks and hovering were only tried this way.
- **Version 1.1:** the parallel download was checked byte for byte against a single-connection download and after a forced kill and resume, using the test share. HLS-first playback and the quality fallback were checked in my own use, through the new log. The speed numbers in #13 to #15 come from the macOS log and from the partial download file on my Mac.
- **Version 1.2:** the fast download, skipping, and switching from an original download were checked by the self-test on a real 85 MB video from my library, with only the stream's structure inspected, never its picture. The old download test passed on the test share. The speed numbers in #16 come from the macOS log, `nettop`, and small Python measurements. Videos whose stream is encrypted or not MPEG-TS weren't available to test, so that fallback has only been checked in code.
- **Version 1.3 (UC Drive):** checked by `-selftest` (`gagal=0`) against a live multi-folder UC Drive test share (containing two short `.mov` clips and one 10-minute 54 MB `.mp4`): recursive nested subfolders in list and grid views, `360×640` WebP thumbnail upgrade, `.tblink` saving and library thumbnails, direct playback and 573 ms far-seek, byte-exact downloads and Range verification, guest >2-minute detection + hover preview, and `terabox.py` CLI parity. Google OAuth login inside the app, Keychain session capture, and full >2-minute playback on the 10-minute video were verified live by hand after fixing the `NSWindow` crash (#20).
- **Not tested:** a share with an access code on Terabox or UC Drive (we didn't have one), Chinese `drive.uc.cn` shares (the host routing is wired in code only), and Google OAuth on Terabox's own login page (email login or `cookie.txt` import remain available if Google blocks it).

## Download and install

| | |
|---|---|
| **App** | [Terabox-Stream-1.3-macOS.zip](/downloads/Terabox-Stream-1.3-macOS.zip) (2.6 MB) |
| **Requires** | macOS 26 or later, on Apple Silicon or Intel |
| **SHA-256** | `117fd9e4eff6fc5423bbd7d8a69484fc49a7530c8b3baacdbc41f69297a7bb49` |
| **Source** | [Terabox-Stream-1.3-source.zip](/downloads/Terabox-Stream-1.3-source.zip) (0.8 MB), includes `terabox.py` |

1. Unzip the file and drag **Terabox Stream.app** to Applications.
2. Open it. macOS will refuse, because the app is ad-hoc signed and not notarized by Apple.
3. Go to **System Settings › Privacy & Security**, scroll down, and click **Open Anyway** next to Terabox Stream.
4. Sign in through **Akun › Masuk ke Terabox…** (for Terabox) and/or **Akun › Masuk ke UC Drive…** (for UC Drive videos longer than 2 minutes).

To build it yourself, you need Xcode 26:

```bash
cd TeraboxStream
xcodebuild -project TeraboxStream.xcodeproj -scheme TeraboxStream \
  -configuration Release -derivedDataPath build/DerivedData build
open "build/DerivedData/Build/Products/Release/Terabox Stream.app"
```

The README in the source package covers the command-line script, the self-test and the `.tblink` format.

### License

MIT. Terabox Stream isn't affiliated with Terabox or UC Drive. The app uses their web APIs as they were on 2026-12-31, and will need updating if either service changes them.

---

*Written by Panca Walendra Putra with Claude Opus 5.5 (v1.0–1.2) and Antigravity (v1.3 UC Drive update), from real build sessions.*
