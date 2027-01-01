<div align="center">

[![Chrome Extension](https://img.shields.io/badge/Chrome-Manifest_V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white)](manifest.json)
[![Version](https://img.shields.io/badge/Version-1.4.0-10B981?style=for-the-badge)](manifest.json)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](content.js)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

# YouTube Dual Subtitles + Flashcards (EN / KR)

**Watch YouTube with simultaneous Korean & English subtitles, click any word to translate & save, learn a Korean mini-lesson on every New Tab, and review with spaced repetition.**

[Features](#-features) · [How It Works](#-how-it-works) · [Review Schedule](#-spaced-repetition-schedule) · [Quick Start](#-quick-start) · [Structure](#-project-structure)

</div>

> Turns passive YouTube watching and browser New Tabs into active Korean immersion — with local-only flashcard storage (`chrome.storage.local`) and zero external accounts required.

---

## How It Works

```text
YouTube Watch Page (youtube.com/watch)
  │
  ├──► bridge.js (MAIN world)   ──► borrows player caption token / fetches tracks
  ├──► content.js + cards.js    ──► dual-subtitle overlay (Korean top · English bottom)
  └──► background.js            ──► translation fallback & messaging

Track preference chain (per language):
  1. Real YouTube caption track
  2. YouTube's own auto-translation
  3. Extension machine translation via Google Translate web endpoint

Click any word ──► auto-pause ──► Hangul / romanization / meaning / context ──► Save to folder
Every New Tab  ──► 20-word Korean mini-lesson (audio keys 1 / 2 · save key 3)
Review Page    ──► spaced-repetition queue (Space to reveal · keys 1–4 to rate)
```

---

## Features

| Feature | Details |
| --- | --- |
| **Dual Subtitle Overlay** | Korean on top, English below directly on the YouTube player (`youtube.com/watch`) |
| **Click-to-Translate Card** | Pauses video and shows the word, Korean romanization, translation, other meanings, the sentence it appeared in (both languages), and extra examples. Save to a folder (or create a new one); close with **X** / **Esc** to resume playback |
| **Smart Language Direction** | Korean words translate to English; other words translate to Korean |
| **New Tab Korean Lesson** | Every new tab shows one word from a 20-word lesson deck: Hangul, romanization, meaning, native pronunciation (**1** word, **2** sentence), example sentence, usage tip, random background photo, and **+ Flashcards** (**3**) |
| **Flashcard Review & Manage** | Dedicated Review page (`review.html`) with folder filter / "All folders", automatic re-queuing when cards are due, plus a **Manage** tab to create, rename, and delete folders (moving cards to Default) and search, move, or delete cards |

---

## Spaced-Repetition Schedule

Open from the extension popup (**Review flashcards**). Press **Space** to show the answer, then rate:

| Key | Button | Next Review |
| :---: | --- | --- |
| `1` | **Repeat** | 45 seconds |
| `2` | **Hard** | 3 minutes |
| `3` | **Normal** | 10 minutes |
| `4` | **Good** | 1 day (1–4× Good) → 1 week (5–10× Good) → 1 month (11+× Good) |

> The **Good** counter is tracked per word and is **not** reset by the other buttons.

---

## Quick Start

1. Open `chrome://extensions` and enable **Developer mode**.
2. Remove any older version of this extension, then click **Load unpacked** and select this repository folder.
3. Open a YouTube video with subtitles, click the extension icon, and tick **Show dual subtitles**.
4. Open a new tab to preview the Korean mini-lesson (`newtab.html`).

Requires Chrome **111+**.

---

## Project Structure

```text
korean.me/
├── manifest.json       # Chrome Extension Manifest V3 (v1.4.0)
├── bridge.js           # MAIN-world YouTube player token & caption bridge
├── content.js          # Dual subtitle overlay & click-a-word logic
├── cards.js            # Flashcard storage & helper utilities
├── background.js       # MV3 service worker
├── popup.html/js/css   # Extension toolbar popup (popup-dual.css included)
├── review.html/js/css  # Spaced-repetition review & folder management page
├── newtab.html/js/css  # New Tab Korean mini-lesson override
├── lesson-words.js     # 20-word New Tab lesson deck
├── LICENSE             # MIT License
└── README.md
```

---

## Privacy & Limits

- Words/sentences you click (and subtitle lines only when a video lacks one of the two languages) are sent to Google Translate's public web endpoint (no API key). It is unofficial and may be rate-limited or change.
- Flashcards are stored locally in `chrome.storage.local` — nothing is synced off your browser.
- Works on `youtube.com/watch` pages (not Shorts or embeds).
- YouTube requires the player's own access token to return subtitle files. `bridge.js` borrows that token (and may briefly toggle captions on/off on first load, then restores your setting). Reload open YouTube tabs after updating the extension.
- If YouTube changes caption internals, `bridge.js` is the file to adjust.
- Auto-translated lines are machine quality; if translation starts mid-video, it fills from the current timestamp outward (so lines may appear a few seconds late at first). If the translation service refuses requests, YouTube's own captions return as fallback.

---

## License

MIT — see [`LICENSE`](LICENSE).
