<p align="center">
  <img src="assets/icon.png" width="112" height="112" alt="Vessia app icon" />
</p>

<h1 align="center">Vessia</h1>

<p align="center">
  <strong>Private, local voice workspace for macOS.</strong><br />
  Dictate anywhere, record &amp; summarize meetings, capture voice notes, rewrite or read text aloud, control your Mac by voice, and work with a floating drop shelf — all on-device.
</p>

<p align="center">
  <a href="https://iathelit.com"><img alt="Website: iathelit.com" src="https://img.shields.io/badge/iathelit.com-1f1f1f?style=flat-square&logo=safari&logoColor=white" /></a>
  <img alt="macOS 10.15+" src="https://img.shields.io/badge/macOS-10.15%2B-8b5cf6?style=flat-square&logo=apple&logoColor=white" />
  <img alt="Tauri 2" src="https://img.shields.io/badge/Tauri-2-24C8D8?style=flat-square&logo=tauri&logoColor=white" />
  <img alt="Rust" src="https://img.shields.io/badge/Rust-stable-DEA584?style=flat-square&logo=rust&logoColor=black" />
  <img alt="React 18" src="https://img.shields.io/badge/React-18-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img alt="29 languages" src="https://img.shields.io/badge/languages-29-8b5cf6?style=flat-square" />
  <img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-8b5cf6?style=flat-square" />
</p>

<p align="center">
  <img src="assets/screenshots/vessia-general.jpg" alt="Vessia General settings showing the full workspace sidebar, keyboard shortcuts, and recording overlay styles" width="100%" />
</p>

<table align="center">
  <tr>
    <td align="center">
      <a href="https://github.com/mpgitdevops/vessia-releases/releases/latest/download/Vessia-aarch64.dmg">
        <img alt="Download Vessia for Mac - Apple Silicon" src="https://img.shields.io/badge/Download_for_Mac-Apple_Silicon-8b5cf6?style=for-the-badge&logo=apple&logoColor=white" height="36" />
      </a>
      <br />
      <a href="https://github.com/mpgitdevops/vessia-releases/releases/latest/download/Vessia-x64.dmg">
        <img alt="Download Vessia for Mac - Intel" src="https://img.shields.io/badge/Download_for_Mac-Intel-6d28d9?style=for-the-badge&logo=apple&logoColor=white" height="36" />
      </a>
    </td>
    <td align="center">
      <a href="https://buycoffee.to/iathelit">
        <img src="https://buycoffee.to/static/img/share/share-button-primary--en.png" alt="Buy me a coffee for iathelit on buycoffee.to" height="42" />
      </a>
    </td>
    <td align="center">
      <a href="https://buycoffee.to/iathelit">
        <img src="assets/buycoffee-qr.png" alt="QR code for buycoffee.to/iathelit" width="84" height="84" />
      </a>
    </td>
  </tr>
</table>

<p align="center">
  <sub>Free · macOS 10.15+ · Apple Silicon / Intel · Local-first &amp; Private</sub>
</p>

---

Vessia is a native macOS dictation and voice-productivity app built with Tauri 2, Rust, Swift, and React. It lives quietly in your menu bar, transcribes speech locally with Metal GPU acceleration on Apple Silicon, and brings together **instant dictation**, **Meeting Mode**, **Notepad**, **a floating Shelf with on-device OCR**, **AI Selection**, **Voice Commands**, **App & Website Profiles**, **local Kokoro TTS**, and **private Statistics** — without requiring a cloud account or background server.

Audio, transcripts, meetings, notes, and statistics stay on your Mac. Nothing leaves your computer unless you explicitly configure a cloud AI endpoint or invoke a web search voice command.

## Contents

- [Highlights](#highlights)
- [Features](#features)
  - [Dictation and Recording Overlay](#dictation-and-recording-overlay)
  - [Models, Local AI, and Translation](#models-local-ai-and-translation)
  - [Meeting Mode](#meeting-mode)
  - [Notepad](#notepad)
  - [The Shelf](#the-shelf)
  - [Voice Commands and Mac Ecosystem](#voice-commands-and-mac-ecosystem)
  - [AI Selection](#ai-selection)
  - [App and Website Profiles](#app-and-website-profiles)
  - [Word Replacements and Custom Words](#word-replacements-and-custom-words)
  - [Voice Generator (Local TTS)](#voice-generator-local-tts)
  - [History, Statistics, and Private Mode](#history-statistics-and-private-mode)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [How it works](#how-it-works)
- [Automation](#automation)
  - [`vessia://` URL scheme](#vessia-url-scheme)
  - [Command-line usage](#command-line-usage)
  - [Transcription hook](#transcription-hook)
- [Requirements](#requirements)
- [Debug mode](#debug-mode)
- [Notes and limitations](#notes-and-limitations)
- [Support Vessia](#support-vessia)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## Highlights

|                                                                                                                                                                                                                                                                                                                                                                        |                                                                                                                                                                                                                                                                                   |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🔒 **Private & local by default**<br />Speech-to-text (`transcribe.cpp`), text AI (**Gemma 4 E2B** / **Apple Intelligence**), translation (**Hy-MT3 1.8B**), text-to-speech (**Kokoro 82M**), speaker diarization, and OCR (**Apple Vision**) all run on-device. **Private Mode** automatically hides dictated words, AI answers, and the Shelf during screen sharing. | 🎙️ **Effortless dictation anywhere**<br />Hold or tap one shortcut to dictate in any app with three smoked-glass overlay shapes (**Capsule**, **Orb**, **Ticker**), streaming **Live Output**, **Reliable Paste** with full clipboard restoration, and automatic media pausing.   |
| 🎧 **Resilient Meeting Mode**<br />Dual-track capture of your mic and system audio (Core Audio process tap on macOS 14.2+), acoustic echo filtering, local **Recognize Speakers** diarization, crash/sleep recovery, automatic call detection, AI summaries, follow-up drafts, Q&A, and Markdown / SRT / PDF export.                                                   | 📝 **Voice-first Notepad & The Shelf**<br />Capture voice notes with clean source context, run Vision OCR on images & PDFs, sync two-way with a Markdown folder (Obsidian), or shake any dragged file to open **The Shelf** for instant OCR, transcription, translation, and TTS. |
| ⚡ **Voice Commands & AI Selection**<br />Launch/control apps, search 190 built-in websites, tile or split windows, launch **Workspace Scenes**, trigger `vessia://` links, expand **Voice Snippets**, or hold one shortcut over selected text to **Rewrite**, **Translate**, **Ask**, or **Read Aloud**.                                                              | 🍎 **Crafted for macOS**<br />Custom glass menu bar panel, Finder Quick Action, AirPods & clamshell mic handling, Secure Input fallback, guided macOS 27.3+ System & App Protection Override onboarding, 29 interface languages, and a full CLI + hook system.                    |

## Features

### Dictation and Recording Overlay

- **Global shortcuts** with three activation modes — **Auto** (hold to push-to-talk or tap to toggle), **Hold**, and **Toggle** — with a customizable hold threshold.
- **Three overlay shapes** — **Capsule**, **Orb**, and single-line **Ticker** — each in **Live** (shows words as you speak and AI edits as they land), **Minimal** (compact indicator), or **None**, plus configurable top/bottom position and contextual hints. Every take finishes with the count of words pasted.
- **Live Output** streams committed words directly into the focused app while you speak with streaming-capable models.
- **Reliable Paste** restores your previous clipboard — across every format the copying app placed on it — only after the receiving app actually reads the transcript, with a bounded wait so a busy clipboard never stalls dictation. If no app accepts the paste, Vessia notifies you and keeps a clickable **Paste Card** on the overlay.
- **Flexible delivery**: clipboard paste (`⌘V`), direct typing simulation, custom shortcut paste (`⌘⇧V` / `Shift+Insert`), an external script (`external_script_path` in the settings file), or no paste; optional **Auto-Submit** (`Enter`, `⌘Enter`, or `⌃Enter`) and trailing space.
- **Sound feedback** with four curated themes (**Dusk**, **Pop**, **Hearth**, **Dawn**) or your own custom audio files, distinct cues for cancel, empty take, and errors, independent feedback volume, system volume ducking while recording, and optional **Pause Media While Recording** (automatically resumes music/video afterward without touching calls or active meetings).

<table>
  <tr>
    <td align="center" width="46%">
      <img src="assets/screenshots/vessia-tray-panel.jpg" alt="Vessia custom smoked-glass menu bar panel with Paste Last Transcript and quick links to Notepad, Meetings, Voice Generator, Statistics, and Shelf" width="100%" />
      <br />
      <sub><strong>Menu Bar Panel</strong> — Paste last transcript, control live meetings, toggle Private Mode, and jump straight to Notepad, Meetings, Voice Generator, Statistics, or the Shelf.</sub>
    </td>
    <td align="center" width="54%">
      <img src="assets/screenshots/vessia-shelf-window.jpg" alt="Vessia floating Shelf glass window holding an image, PDF, audio clip, and OCR text with one-click action pills" width="100%" />
      <br />
      <sub><strong>Floating Shelf Window</strong> — Park files, images, audio, text, and links across any macOS Space, with one-click OCR, translation, transcription, Quick Look, and Undo.</sub>
    </td>
  </tr>
</table>

---

### Models, Local AI, and Translation

**Models & API** unifies speech recognition, voices, text AI, and translation behind three top-level cards showing what is active at a glance.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-models.jpg" alt="Models and API Speech to Text catalog with accuracy grades, speed bars, and recommended picks" width="100%" />
      <br />
      <sub><strong>Speech to Text</strong> — Hardware-graded accuracy &amp; speed scores tailored to your spoken languages.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-api.jpg" alt="Models and API panel showing local Apple Intelligence, built-in Gemma 4 E2B, Ollama, and Try It tester" width="100%" />
      <br />
      <sub><strong>Local &amp; Cloud AI</strong> — Zero-server on-device models, auto-detected local servers, or cloud APIs.</sub>
    </td>
  </tr>
</table>

- **Curated local speech models**: **Cohere Transcribe 2** & **Cohere Transcribe 2 Nano**, **Parakeet Ultra**, **Nemotron Streaming 3.5**, **Whisper Large v3** & **Whisper Large v3 Turbo**, **Trelis Streaming Transcription 1** (20-language streaming with auto language detection), and **Apple SpeechAnalyzer** (native system model on macOS 26+).
- **Pinned & verified downloads**: every model downloaded from Hugging Face is pinned by commit revision and verified with **SHA-256** before moving into Vessia's models folder. Custom local `.gguf` and `.bin` models placed in the models folder or existing in `~/.cache/huggingface/hub` are discovered automatically.
- **Audio intelligence**: **Silero VAD** or **Earshot** silence trimming, long-audio chunking at pauses, **Clean Transcript** (removes fillers, repeats, and false starts on supported models), preferred spoken languages with optional **VoxLingua107** automatic language detector, **Chinese script conversion** (Simplified, Traditional Taiwan, Traditional Hong Kong), and **Translate to English** with any speech model.
- **Built-in on-device Text AI (Gemma 4 E2B)**: runs inside Vessia via bundled `llama.cpp` on Apple Silicon (3.1 GB download, pinned & SHA-256 verified) with zero external server. Preloads as you begin speaking and releases its ~2 GB of memory right after answering.
- **Built-in on-device Translator (Hy-MT3 1.8B)**: a dedicated translation model covering 100+ languages inside the app on Apple Silicon (~1.3 GB download), also unloading memory between translations. You can instead route translations to any provider or reuse your Text AI.
- **Apple Intelligence, local servers & cloud APIs**: native **Apple Intelligence** on Apple Silicon, auto-detected **Ollama** and **LM Studio** (with live running status and model discovery), plus built-in presets for **OpenAI**, **Anthropic**, **OpenRouter**, **Groq**, **Cerebras**, **DeepSeek**, **Z.AI**, **ASI1 (Fetch.ai)**, **AWS Bedrock (Mantle)**, **OpenCode Go**, and **Custom** OpenAI- or Anthropic-format endpoints — with an inline **Try It** tester.

---

### Meeting Mode

Record, transcribe, search, and work with entire calls and in-person meetings completely on your Mac.

<p align="center">
  <img src="assets/screenshots/vessia-meetings.jpg" alt="Vessia Meeting Mode detail view showing You vs Others speaker balance, audio player, important moments, AI summary with clickable timestamps, follow-up draft, tasks export, and export menu" width="100%" />
</p>

- **Dual-track capture on one clock**: records your microphone (**You**) and system audio (**Others**) simultaneously via a native **Core Audio process tap** on macOS 14.2+ (using the lightweight _System Audio Recording Only_ permission) or **ScreenCaptureKit** on macOS 13+.
- **Built to outlive interruptions**: audio tracks are checkpointed every few seconds; dropped microphones or audio taps restart mid-meeting; quitting or closing the Mac lid saves cleanly; and the next launch automatically recovers and transcribes unfinished recordings.
- **Call awareness & Calendar titles**: automatically detects active conferencing calls (macOS 14.2+), offers to start recording via the meeting overlay, ends automatically with a cancellable countdown when the call finishes, notifies you when the transcript/summary is ready (deferring while your screen is shared), and optionally titles recordings from your **macOS Calendar**.
- **Echo filter & local speaker diarization**: removes remote voices bleeding into your microphone (**Echo Filter**) and tells remote speakers apart locally with **Recognize Speakers** (~26 MB pinned speaker model), letting you assign real names to each voice.
- **Marked moments & full-text search**: mark key moments live during a recording, attach short labels afterward, click any moment or timestamp to seek the audio player, and search across all meeting transcripts and summaries.
- **AI Summary, Follow-up, Tasks & Q&A**:
  - Generate structured summaries with clickable `[MM:SS]` timestamps, edit transcripts or summaries by hand, and re-transcribe anytime while preserving speaker names.
  - Draft a **1-click Follow-Up message** (email or Slack recap) ready to copy, save to Notepad, or send to the Shelf.
  - **Send Tasks to Notepad** in one click to extract action items as interactive checklists.
  - **Ask** free-form questions about any meeting with timestamped answers.
- **Export anywhere**: save meetings as **Markdown (`.md`)**, **Subtitles (`.srt`)**, or **PDF (`.pdf`)**, or copy formatted notes with one click; deleted meetings have a 2-minute Undo window.

---

### Notepad

A fast, voice-first notebook built right into Vessia so spoken ideas, copied snippets, meeting tasks, and OCR scans live in one searchable place.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-notes.jpg" alt="Vessia Notepad showing pinned notes, All/Pinned/Tasks filters, tag chips, search, Dictate and Import OCR buttons, and AI/translation badges" width="100%" />
      <br />
      <sub><strong>Notepad</strong> — Pinned notes, tags, tasks, in-app dictation, Vision OCR import, AI actions, and two-way Markdown sync.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-shelf.jpg" alt="Vessia Shelf settings page with interactive showcase and drag-to-summon gesture controls" width="100%" />
      <br />
      <sub><strong>The Shelf</strong> — Summon while dragging with a shake, edge bump, modifier, or shortcut; zero permissions required.</sub>
    </td>
  </tr>
</table>

- **Capture from anywhere**: dictate a note via the Voice Commands shortcut (`note ...`), save highlighted text with a spoken title, set an optional dedicated **Quick Note** shortcut (no trigger word needed), or dictate directly inside Notepad (new note or append to an open note).
- **Privacy-respecting context capture**: optionally records the source app and active browser page URL on voice notes — automatically skipping Private/Incognito windows (including Tor & Mullvad Browser) and stripping tracking parameters (`utm_*`, `gclid`, `fbclid`).
- **Import images, PDFs & text**: pull in screenshots, multi-page PDFs (using embedded text first, then on-device Apple Vision OCR), `.md`, and `.txt` files as new notes or appended to an existing note.
- **Organize & combine**: pin important notes, filter by **All**, **Pinned**, or **Tasks** (with interactive Markdown checkboxes), organize with `#tag` chips, search instantly (`⌘F`), navigate with keyboard shortcuts, merge multiple notes (with optional AI cleanup), and restore deleted notes within 2 minutes.
- **Built-in AI, Translation & Voice**: run 1-click AI quick actions (**Tasks**, **Bullets**, **Email**, **Cleanup**) or any custom prompt without overwriting your original note, **Ask AI** questions about a note, translate with one click, and listen to raw, AI, or translated versions via **Kokoro TTS**.
- **Native Apple & Markdown ecosystem**: export tasks to **Apple Reminders**, send notes to **Apple Notes**, export `.md` files, send content to **The Shelf**, or enable **two-way Markdown folder sync** so edits in tools like **Obsidian** stay synchronized automatically.

---

### The Shelf

A floating, non-activating smoked-glass drop shelf that follows you across every macOS Space without stealing focus or requiring Accessibility permissions.

- **Summon effortlessly while dragging**:
  - **Shake while dragging** (configurable _Gentle_, _Normal_, or _Firm_ sensitivity)
  - **Double bump** against the screen edge
  - **Drag modifier** (_Double-tap Shift_, _Double-tap Option_, or _Hold Control_)
  - **Keyboard shortcut** (`⌥⇧D` by default), **Menu Bar Panel**, or **Capture Screen to Shelf** region-capture shortcut (with optional automatic OCR)
- **Holds anything cleanly**: files, folders, browser images, promised files, text snippets, and links. Your own files stay where they are and are tracked by macOS security bookmarks (surviving renames and moves); temporary items like floating screenshots are safely copied into the Shelf's folder.
- **Built-in one-drop & one-click actions** (drop straight onto an action pill or run from the selection drawer):
  - **Read Text (OCR)** — on-device **Apple Vision** text recognition on images (including large & transparent PNGs) and multi-page PDFs
  - **Transcribe** — queue audio & video files directly into local transcription
  - **Translate** — translate text, OCR output, or transcripts into your chosen target language (or smart automatic target)
  - **Read Aloud** — synthesize speech locally with Kokoro 82M
  - **Save to Notepad** — archive any text or result straight into Notepad
- **Full desktop workflow**: group items into named **stacks**, **pin** items, inline **Peek** preview, native **Quick Look** (`Space`), drag out into any app, Copy, Share, Open, Reveal in Finder, optional auto-remove on drag-out, light/dark **Follow Theme**, full keyboard-only operation, and 2-minute **Undo** (`⌘Z`).

---

### Voice Commands and Mac Ecosystem

Hold a single **Command Shortcut** (`⌃⌥⌘`) and speak — the first phrase decides what happens.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-commands.jpg" alt="Vessia Voice Commands settings showing App Control and Voice Snippets cards, trigger words, and interactive App Control showcase" width="100%" />
      <br />
      <sub><strong>Voice Commands</strong> — App Control, 190 websites, Workspace Scenes, Window Tiling, Snippets, and <code>vessia://</code> links.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-ai-selection.jpg" alt="Vessia AI Selection settings showing Rewrite, Ask, and Read Aloud modes with an interactive preview" width="100%" />
      <br />
      <sub><strong>AI Selection</strong> — Highlight text in any app and Rewrite, Translate, Ask a question, or Read Aloud.</sub>
    </td>
  </tr>
</table>

- **App Control**: say _"open Safari"_, _"close Mail"_, _"hide Slack"_, _"show Notes"_, _"restart Finder"_, or _"kill ..."_ (with a safety countdown before force-quitting). Ambiguous matches open a fast fuzzy picker overlay.
- **Websites & Web Search**: recognizes **190 built-in websites** by name plus any full domain (e.g. `amazon.de`). Say _"open Safari and go to YouTube"_, _"find headphones on Amazon"_, _"search Google for ..."_, or search directly inside the active website (Polish and English commands).
- **Workspace Scenes**: create voice- or URL-triggered bundles of apps, URLs, and per-app window layouts with optional **Hide Others** focus mode (e.g. say _"Deep Work"_ to snap Cursor left, Notes right, and hide distractions).
- **Voice Window Tiling**: snap and arrange windows with zero extra permissions — _"window left half"_, _"window right"_, _"center window"_, _"maximize window"_, _"full screen"_, or two-app splits like _"Safari on the left and Notes on the right"_ (Polish and English).
- **Voice Snippets**: expand reusable blocks of text (email signatures, booking links, addresses, templates — line breaks included) by saying a trigger prefix + short phrase, complete with an interactive snippet picker.
- **No-space script support**: smart command-word separation for Chinese, Japanese, and Thai (e.g. `打开Safari`, `笔记买牛奶`).

---

### AI Selection

Select text in any macOS app, hold **AI Selection** (`⌥⌘`), and speak:

- **Rewrite**: speak any transformation (_"Shorten this"_, _"Fix spelling and punctuation"_, _"Turn into a bullet list"_, _"Make it formal"_) and Vessia replaces the selection in place via the Accessibility API (with clipboard fallback).
- **Direct Translation**: if your instruction only asks to translate (_"Translate to Spanish"_), Vessia automatically routes it to your dedicated translator (such as local **Hy-MT3 1.8B**) instead of your general text LLM.
- **Ask**: ask a question about highlighted text (or select read-only text) without overwriting it — Vessia answers in a floating card with one-click **Copy**, **Save to Notepad**, and **Send to Shelf**, plus customizable trigger words.
- **Read Aloud**: say _"read"_ (or your own custom trigger word) and Vessia reads the selected text aloud locally using **Voice Generator**; press `Escape` or start a new recording to stop.

---

### App and Website Profiles

Automatically adapt dictation style, language, paste method, and auto-submit to wherever your cursor is.

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-profiles.jpg" alt="Vessia App Profiles and Website Profiles settings showing per-app and per-domain dictation styles" width="100%" />
      <br />
      <sub><strong>App &amp; Website Profiles</strong> — Match desktop apps or specific browser domains &amp; URL paths.</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/vessia-speech.jpg" alt="Vessia Voice Generator powered by Kokoro 82M showing text editor, voice selector, speed, MP3/WAV export, and recent recordings" width="100%" />
      <br />
      <sub><strong>Voice Generator</strong> — Local Kokoro 82M neural TTS with 27 voices, live samples, and MP3/WAV export.</sub>
    </td>
  </tr>
</table>

- **App Profiles**: assign any AI writing style (or **Raw text** to bypass AI) plus per-app language, paste method, and auto-submit overrides (for example: _Professional Email_ in Mail, _Casual & Friendly_ in Slack, _Coding Task_ in Cursor, _Shell Command_ in Terminal).
- **Website Profiles**: apply styles and dictation rules by browser domain or URL path (such as `mail.google.com`, `github.com`, `notion.so`, `app.slack.com`), including a **Follow page language** option for multi-language `.com` websites.
- **35 built-in AI styles** across 8 categories — **General**, **Business**, **Marketing**, **Sales**, **Developers**, **DevOps**, **AI**, and **Specialist** (Clinical Note, Lesson Plan) — plus unlimited custom prompts with live previews.

---

### Word Replacements and Custom Words

- **Word Replacements**: exact, partial, case-insensitive, language-specific, or **regular-expression** (`$1` capture group) rules applied after every dictation. Leave the replacement blank to strip a spoken word completely.
- **Custom Words**: teach Vessia your names, products, and jargon — passed directly to speech models that accept vocabularies, applied with fuzzy phonetic matching for the rest, and included as context when AI summarizes or answers questions about meetings.
- **Import & Export**: back up or share your Word Replacements, Voice Snippets, Custom Words, and custom AI prompts via **JSON or CSV** (merge or replace) under **Advanced**.

---

### Voice Generator (Local TTS)

- **100% local neural speech** powered by **Kokoro 82M** (pure-Rust `rten` inference + Phonemis on CPU) inside an isolated child process — nothing stays in RAM when idle, and cancelling kills the worker instantly.
- **27 voices across 7 languages** (English, Polish, Spanish, French, Italian, Portuguese, Hindi) in SHA-256 verified voice packs, with automatic language detection and instant voice sampling.
- **Production controls**: adjust playback speed (`0.5×` to `2×`), export as **MP3** or **WAV**, automatically clean Markdown/list markers and turn URLs into readable site names, and revisit your last **20 recordings** with inline audio players (also callable from History, Notepad, AI Selection, and the Shelf).

---

### History, Statistics, and Private Mode

<p align="center">
  <img src="assets/screenshots/vessia-statistics.jpg" alt="Vessia Statistics dashboard with monthly words, time, dictations, daily bar chart, weekday average, and time-of-day distribution" width="100%" />
</p>

- **Statistics (counts only, never text)**: track monthly words, dictations, recording time, speaking pace (WPM), longest dictation, active days, best day, current & longest streaks, estimated pages, **Time Saved** vs. your typing speed (including an interactive **Typing Speed Test**), charts by **day**, **weekday**, **hour of day**, and **app**, plus all-time totals and a **1-year daily activity heat map**.
- **History**: stored locally in SQLite and grouped by day, with full search, filters (by app, model, language), copy, audio playback, re-transcription, read aloud, drag-and-drop file transcription, **Finder Quick Action** (_Right-click → Quick Actions → Transcribe with Vessia_, with optional `.txt` sidecar), configurable retention & entry limits, and 2-minute undo delete.
- **Private Mode** (on by default): detects screen sharing, screen recording, and display mirroring on macOS and removes dictated words, AI answers, the Shelf, and last transcript from the DOM altogether until sharing ends (with a one-click temporary **Show** override in the menu bar panel or Shelf).
- **Native macOS polish**: menu bar mode or Dock-only mode, Launch at login, Start Hidden, System / Light / Dark themes, **AirPods mode** (switches AirPods to your Mac when an iPhone is playing audio), **Clamshell microphone** selector, **Secure Input** awareness with Carbon shortcut fallback, guided macOS 27.3+ **System & App Protection Override** onboarding, automatic update checks, **Portable Mode**, and **29 interface languages** with a bundled CJK subset font.

## Keyboard shortcuts

All shortcuts are customizable in Settings (defaults shown below):

| Shortcut                     | Default      | Purpose                                                                           |
| :--------------------------- | :----------- | :-------------------------------------------------------------------------------- |
| **Transcribe**               | `⌃⌥`         | Dictate text into the focused app (Auto, Hold, or Toggle)                         |
| **Cancel**                   | `Esc`        | Cancel an active recording or stop Read Aloud playback                            |
| **AI Selection**             | `⌥⌘`         | Rewrite, Translate, Ask about, or Read Aloud highlighted text                     |
| **Voice Commands**           | `⌃⌥⌘`        | App Control, websites, Workspace Scenes, window tiling, Snippets, and voice notes |
| **Paste Last Transcript**    | `⌥⌘⇧`        | Re-paste your latest dictation into the current app                               |
| **Toggle Meeting Recording** | `⌃⌘⇧`        | Start or stop a dual-track meeting recording                                      |
| **Toggle Shelf**             | `⌥⇧D`        | Show or hide the floating Shelf window                                            |
| **Capture Screen to Shelf**  | _(optional)_ | Capture any screen region straight onto the Shelf (with optional auto-OCR)        |
| **Quick Note**               | _(optional)_ | Dictate a note or save selected text without saying a trigger word                |
| **Debug Mode**               | `⌘⇧D`        | Toggle the Debug settings tab (inside the Vessia window)                          |

## How it works

**Capture → Transcribe → Enhance → Deliver**

1. **Capture** — the audio manager records from your selected (or clamshell) microphone, resamples to 16 kHz, tracks levels, optionally pauses media, and trims silence with Silero VAD or Earshot.
2. **Transcribe** — audio is processed by an isolated worker process (`--transcribe-worker`) running `transcribe.cpp` with Metal GPU acceleration (or CPU fallback) or Apple's SpeechAnalyzer. If a native engine ever crashes or hangs, only the worker restarts.
3. **Enhance** — optional clean transcript, custom words, word/regex replacements, filler removal, Chinese script conversion, dedicated translation (**Hy-MT3 1.8B** or provider), and App/Website Profile AI post-processing (**Gemma 4 E2B**, **Apple Intelligence**, Ollama/LM Studio, or cloud API) run on the text. Built-in language models (`--text-worker`) and Kokoro TTS (`--speech-worker`) likewise run in isolated child processes so memory is freed immediately after each job.
4. **Deliver** — text lands in the active app via **Reliable Paste** (restoring your full clipboard once read) or streaming **Live Output**, passes through your optional transcription hook, and logs to SQLite History and count-only Statistics.

## Automation

### `vessia://` URL scheme

Trigger Vessia from **Apple Shortcuts**, **Raycast**, **Alfred**, **BetterTouchTool**, or a **Stream Deck**. Because any app or web page can open custom URLs, links are **disabled by default** and must be enabled explicitly under **Voice Commands → App Control**.

| Link                               | Action                                                                                                                                                   |
| :--------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `vessia://dictate`                 | Toggle dictation (`?ai=1` triggers AI Selection instead)                                                                                                 |
| `vessia://cancel`                  | Cancel the current recording or operation                                                                                                                |
| `vessia://shelf`                   | Toggle the Shelf (`show`, `hide`, `capture`, or `?text=...` to drop text onto it)                                                                        |
| `vessia://capture-shelf`           | Capture a screen region directly onto the Shelf                                                                                                          |
| `vessia://note?title=...&text=...` | Create a note in Notepad (or open Notepad when `text` is omitted)                                                                                        |
| `vessia://meeting?action=toggle`   | Control Meeting Mode (`start`, `stop`, `pause`, `resume`, `moment`, `toggle`; optional `&title=...`)                                                     |
| `vessia://scene/<name-or-id>`      | Run an enabled Workspace Scene                                                                                                                           |
| `vessia://tile/<layout>`           | Tile the frontmost window (`left`, `right`, `top`, `bottom`, `top-left`, `top-right`, `bottom-left`, `bottom-right`, `center`, `maximize`, `fullscreen`) |

### Command-line usage

Vessia accepts runtime-only flags that never alter saved settings. The executable lives at `/Applications/Vessia.app/Contents/MacOS/scribe`.

| Flag                          | Description                                                                               |
| :---------------------------- | :---------------------------------------------------------------------------------------- |
| `--transcribe <PATH>...`      | Transcribe audio or video files into History (starts Vessia if not running)               |
| `--txt`                       | With `--transcribe`, also write a `.txt` transcript next to each file (never overwrites)  |
| `--toggle-transcription`      | Toggle dictation on/off (starts Vessia if not running)                                    |
| `--cancel`                    | Cancel the active operation on a running instance                                         |
| `--start-hidden`              | Launch without showing the main window                                                    |
| `--no-tray`                   | Launch without the menu bar icon (stays in the Dock)                                      |
| `--debug`                     | Enable debug mode with verbose (Trace) logging for this run only                          |
| `-f, --transcribe-file <WAV>` | Transcribe a 16 kHz mono 16-bit PCM WAV headlessly and exit (no mic, no VAD, no download) |
| `--model <ID>`                | Model ID to use with `--transcribe-file` (default: selected model)                        |
| `--device-index <N>`          | Force a compute device by its `--list-devices` index (Whisper-family models only)         |
| `--list-devices`              | List `transcribe.cpp` compute devices with indices and exit                               |
| `--list-models`               | List available models with IDs and exit (honors `--json`)                                 |
| `--repeat <N>`                | Repeat `--transcribe-file` N times (`best_ms` reports the fastest run)                    |
| `--json`                      | Emit `--transcribe-file` or `--list-models` output as JSON                                |

Headless flags run as a standalone one-shot process and skip the microphone, menu bar icon, overlay, and autostart. The exit code reflects success or failure.

### Transcription hook

Run your own script on dictated or pasted text right before Vessia inserts it. Place an executable at:

```text
~/Library/Application Support/com.pais.scribe/hooks/transcription
```

Vessia writes the final text (after any AI post-processing) to stdin and pastes stdout. One trailing newline is stripped; empty output pastes nothing. If the hook fails or runs longer than 30 seconds, the original text is pasted. The hook also runs on **Paste Last Transcript** and overlay Paste Card clicks so it adapts to whichever app is frontmost then.

The hook does not inherit your shell `PATH` when launched from the Dock or Finder (`/usr/bin:/bin:/usr/sbin:/sbin` only); use absolute paths for Homebrew binaries such as `/opt/homebrew/bin/opencc`.

Example that prefixes `# ` when Terminal is the frontmost app:

```bash
mkdir -p ~/Library/Application\ Support/com.pais.scribe/hooks
cd ~/Library/Application\ Support/com.pais.scribe/hooks
cat > transcription << 'EOF'
#!/bin/bash
app=$(osascript -e 'tell application "System Events" to get name of first application process whose frontmost is true')
if [ "$app" = "Terminal" ]; then echo "# $(cat)"; else cat; fi
EOF
chmod +x transcription
```

## Requirements

- **macOS 10.15 (Catalina) or later** (Apple Silicon or Intel)
  - Built-in **Gemma 4 E2B**, **Hy-MT3 1.8B**, and **Apple Intelligence** require Apple Silicon
  - System Audio Recording Only & automatic call detection require **macOS 14.2+** (ScreenCaptureKit fallback on **macOS 13+**)
  - **Apple SpeechAnalyzer** requires **macOS 26+**
- **Microphone** and **Accessibility** permissions, guided during onboarding
  - On **macOS 27.3+**, Accessibility is granted under **System Settings → Privacy & Security → System & App Protection Override**: add **Vessia** with `+` and choose **Override System Protections**.

## Debug mode

Press `Cmd+Shift+D` inside the main window — or launch with `--debug` for verbose (Trace) logging for one session. The **Debug** section has four tabs:

- **Overview** — warnings and errors since launch, **Feature Check** (verifying permissions, models, APIs, and macOS frameworks), step-by-step timings of recent dictations and commands, **Phrase Test** (shows how Vessia routes any phrase without executing it), and a keyboard diagnostic.
- **Logs** — log level selector, log directory shortcut, and live log viewer (starting with the tail of the previous run).
- **Tuning** — hold thresholds, recording buffer, language detection window, paste delays, Reliable Paste toggle, microphones, and update-check toggle.
- **Previews** — open What's New release notes, the onboarding flow, and model migration previews.

**Copy Report** copies a diagnostic bundle to the clipboard for bug reports without ever including your dictated words.

## Notes and limitations

### Bluetooth headset microphones

Using a Bluetooth headset microphone temporarily lowers audio playback quality while recording because Bluetooth switches to bidirectional (HFP/SCO) audio. Keep your headphones as the output device and select your Mac's built-in or an external microphone in Vessia to avoid this.

### `fn` and Globe key shortcuts

Shortcuts including the `fn` (Globe) key work only on Apple keyboards (built-in MacBook or Apple external keyboards). Third-party keyboards handle `Fn` internally in firmware and do not emit Apple's vendor-specific HID usage. If you switch keyboards often, use standard modifiers (`⌃`, `⌥`, `⇧`, `⌘`) or regular keys.

### Previous clipboard content is pasted instead of the transcription

**Reliable Paste** (on by default) waits for the target app to read the transcript before restoring your previous clipboard. Because macOS only reports the first read without naming the reader, third-party clipboard managers or utilities that copy every change (such as Xcode's Device Hub) can trigger an early read; Vessia falls back to a 2-second wait in that case. If the transcript appears in **History** but an older clipboard item was pasted:

1. Press `Cmd+Shift+D` in Vessia to reveal **Debug → Tuning**.
2. Confirm **Reliable Paste** is enabled.
3. Increase **Paste Delay (After)** (with Reliable Paste on, this sets the minimum time the transcript stays on the clipboard) and re-test.

### Things stay hidden although nobody sees the screen

Private Mode relies on macOS reporting that a process is capturing the screen or that a display is mirrored — which can also be true when using a DisplayLink dock or a persistent screen-recording utility. Click **Show** in the menu bar panel or on the Shelf to reveal content temporarily, or disable **Private Mode** in **General**. On macOS 14.2+, switching Meetings from Screen Recording to _System Audio Recording Only_ lets macOS accurately distinguish meeting capture from screen sharing.

### Models and custom models

Downloaded models are managed in **Settings → Models & API**. You can drop custom GGML `.bin` or `.gguf` files directly into `~/Library/Application Support/com.pais.scribe/models/` (or keep compatible GGUFs in `~/.cache/huggingface/hub`); Vessia discovers them on next launch or via the Rescan button. Keep original filenames for downloaded models.

## Support Vessia

Vessia is free and built independently — with no ads, no subscriptions, and no tracking. If it saves you time every day, you can buy me a coffee to support ongoing features and fixes.

<p align="center">
  <a href="https://buycoffee.to/iathelit">
    <img src="https://buycoffee.to/static/img/share/share-button-primary--en.png" alt="Buy me a coffee for iathelit on buycoffee.to" width="406" height="92" />
  </a>
</p>

<p align="center">
  <a href="https://buycoffee.to/iathelit?coffeeSize=small">☕ 7 zł</a> ·
  <a href="https://buycoffee.to/iathelit?coffeeSize=medium">☕ 17 zł</a> ·
  <a href="https://buycoffee.to/iathelit?coffeeSize=large">☕ 27 zł</a>
  · or scan the QR code below with your phone
</p>

<p align="center">
  <img src="assets/buycoffee-qr.png" width="140" height="140" alt="QR code for buycoffee.to/iathelit" />
</p>

<p align="center">
  <img src="assets/screenshots/vessia-support.jpg" alt="Support Vessia and Acknowledgments section in About settings" width="760" />
</p>

Vessia is part of the iAthelit family — iAthelit, Envoy, EquiLens, and ARIA. Learn more at [iathelit.com](https://iathelit.com).

## License

MIT License.

## Acknowledgments

- **transcribe.cpp**, **llama.cpp**, and **ggml** for local GPU/CPU inference
- **Whisper** (OpenAI), **Cohere Transcribe**, **Parakeet & Canary & Nemotron** (NVIDIA), and **Trelis** for open speech recognition models
- **Gemma** by Google for the built-in on-device text model
- **Hy-MT3** by Tencent for the built-in on-device translation model
- **Kokoro 82M** (hexgrad), **rten**, and **Phonemis** (Software Mansion) for local neural text-to-speech
- **Silero** and **Earshot** for lightweight voice activity detection
- **Tauri**, **React**, and **Tailwind CSS** for the application framework and interface
- **Hugging Face** for model hosting
