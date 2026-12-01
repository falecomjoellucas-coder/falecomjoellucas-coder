<div align="center">

# Joel Lucas Moura
### Multimídia Pleno · Front-end & Adobe UXP Plugin Developer
*Do Conceito à Sintaxe — Building offline-first creative tools and commercial UXP Plugins for Adobe Premiere*

[![LinkedIn](https://img.shields.io/badge/LinkedIn-joellucasmoura-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/joellucasmoura/)
[![Email](https://img.shields.io/badge/Support_%26_Contact-falecomjoellucas%40gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:falecomjoellucas@gmail.com)
[![Marketplace](https://img.shields.io/badge/Adobe_Creative_Cloud_Marketplace-Commercial_Plugins-FF0000?style=for-the-badge&logo=adobe&logoColor=white)](#commercial-products--uxp-plugins-for-adobe-premiere)

</div>

---

## About Me / Sobre Mim

I bridge **audiovisual production & motion design** with **front-end software engineering**, building high-performance, 100% offline desktop tools and commercial **UXP Plugins for Adobe Premiere** focused on real post-production bottlenecks (scriptwriting, footage cataloging, selects reels, and timecode-driven assembly).

> **Why are my product repositories private?**  
> My Adobe Creative Cloud Marketplace plugins are **proprietary commercial software** (`🔒 Closed Source`). This profile showcases their visual UI, architecture, and official documentation/support portals without exposing proprietary source code.

---

## Commercial Products — UXP Plugins for Adobe Premiere

### 1. Word Note Pro `🔒 Proprietary · Commercial`
**Script & Subtitle Editor — UXP Plugin for Adobe Premiere (v26.0+, Windows & macOS)**

<p align="center">
  <img src="./assets/word-note-pro/01_word_note_pro_a4_screenplay_1360x800.png" alt="Word Note Pro — Responsive A4 Sheet & Screenplay Formatting" width="100%" />
</p>

- Full **CodeMirror 6** editor running inside Adobe Premiere via local **UXP WebView** (`localOnly`, 100% offline, zero telemetry).
- Responsive **A4 Paper** and Dark Plain modes (scales cleanly down to 320px docked panels), automatic & manual **Screenplay Formatting** (Scene Headings, Characters, Dialogue, Parentheticals, Transitions), live page counter & estimated screen time.
- Byte-exact `.srt` / `.vtt` round-trip parsing, on-demand editable `.docx` import, file Drag & Drop, Regex Find & Replace, and native timeline marker creation (`lockedAccess` + `executeTransaction` + `TickTime` with full Undo support).
- **Docs & Support:** [Portal](https://falecomjoellucas-coder.github.io/word-note-pro-legal/) · [Help & Quick Start](https://falecomjoellucas-coder.github.io/word-note-pro-legal/help.html) · [Privacy Policy](https://falecomjoellucas-coder.github.io/word-note-pro-legal/privacy.html) · [Terms (EULA)](https://falecomjoellucas-coder.github.io/word-note-pro-legal/terms.html)

<details>
<summary><strong>📸 View more Word Note Pro screenshots (3 more)</strong></summary>
<br />
<p align="center">
  <img src="./assets/word-note-pro/02_word_note_pro_find_replace_regex_1360x800.png" alt="Word Note Pro — Regex Find & Replace" width="100%" />
</p>
<p align="center">
  <img src="./assets/word-note-pro/03_word_note_pro_subtitles_plain_mode_1360x800.png" alt="Word Note Pro — Subtitles & Dark Plain Mode" width="100%" />
</p>
<p align="center">
  <img src="./assets/word-note-pro/04_word_note_pro_docx_drag_drop_1360x800.png" alt="Word Note Pro — Drag & Drop Multi-Format & Editable DOCX" width="100%" />
</p>
</details>

---

### 2. SELETA `🔒 Proprietary · Commercial`
**Media Cataloging & Selects Workflow — UXP Plugin for Adobe Premiere (Premiere Pro 25.6+, Windows & macOS)**

<p align="center">
  <img src="./assets/seleta/01_SELETA_Global_MAM_Catalog_1360x800.png" alt="SELETA — Global Offline Media Catalog" width="100%" />
</p>

- Offline-first footage cataloging (`catalog.sel`) with sparse clip fingerprinting, rolling auto-backups, and Source Monitor integration.
- Smart fuzzy search and drill-sideways technical/editorial facets (Shot Size, Movement, Lighting, Bitrate Intent, Editorial Rank, Audio Channels/LTC, Extension).
- Timecode-based subclip ranges grouped into curated **Seletas (Selects Reels)** with direct insertion into the active Adobe Premiere timeline, plus printable A4 HTML Governance & Executive reports (EN / PT-BR).
- **Docs & Support:** [Help & Quick Start](https://falecomjoellucas-coder.github.io/seleta-legal/help.html) · [Privacy Policy](https://falecomjoellucas-coder.github.io/seleta-legal/privacy.html) · [Terms (EULA)](https://falecomjoellucas-coder.github.io/seleta-legal/terms.html)

<details>
<summary><strong>📸 View more SELETA screenshots (4 more)</strong></summary>
<br />
<p align="center">
  <img src="./assets/seleta/02_SELETA_Clip_Inspect_Editorial_Intelligence_1360x800.png" alt="SELETA — Clip Inspect & Editorial Intelligence" width="100%" />
</p>
<p align="center">
  <img src="./assets/seleta/03_SELETA_Selects_Reels_Engine_1360x800.png" alt="SELETA — Selects Reels Engine" width="100%" />
</p>
<p align="center">
  <img src="./assets/seleta/04_SELETA_Taxonomy_Profiles_Lexicon_1360x800.png" alt="SELETA — Taxonomy Profiles & Lexicon" width="100%" />
</p>
<p align="center">
  <img src="./assets/seleta/05_SELETA_Executive_Presentation_Report_1360x800.png" alt="SELETA — Executive Presentation Report" width="100%" />
</p>
</details>

---

### 3. Autocut Time Logger `🔒 Proprietary · Commercial`
**Batch Timecode Decupage & Automated Assembly — UXP Plugin for Adobe Premiere (Premiere Pro 25.6+, Windows & macOS)**

<p align="center">
  <img src="./assets/autocut-time-logger/01_main_workflow_1360x800.png" alt="Autocut Time Logger — Main Workflow & Segmented Timecode Visors" width="100%" />
</p>

- Direct Source Monitor targeting with automatic clip FPS, zero-drift NTSC/PAL integer tick math, and `REL` / `ABS` timecode modes.
- Fast range logging (`HH:MM:SS:FF` scroll visors), Bulk Paste drawer, and multi-format transcript import (`.json`, `.srt`, `.vtt`, `.csv`, `.docx`, `.pdf`, `.rtf`, `.txt`).
- One-click **Insert All Cuts to Timeline** executed as a single compound Undo transaction (`Ctrl+Z` / `Cmd+Z`).
- **Docs & Support:** [Portal](https://falecomjoellucas-coder.github.io/autocut-time-logger-legal/) · [Help & Quick Start](https://falecomjoellucas-coder.github.io/autocut-time-logger-legal/help.html) · [Privacy Policy](https://falecomjoellucas-coder.github.io/autocut-time-logger-legal/privacy.html) · [Terms (EULA)](https://falecomjoellucas-coder.github.io/autocut-time-logger-legal/terms.html)

<details>
<summary><strong>📸 View more Autocut Time Logger screenshots (4 more)</strong></summary>
<br />
<p align="center">
  <img src="./assets/autocut-time-logger/02_transcript_import_1360x800.png" alt="Autocut Time Logger — Multi-Format Transcript Import" width="100%" />
</p>
<p align="center">
  <img src="./assets/autocut-time-logger/03_bulk_paste_drawer_1360x800.png" alt="Autocut Time Logger — Bulk Paste Drawer" width="100%" />
</p>
<p align="center">
  <img src="./assets/autocut-time-logger/04_abs_vs_rel_timecode_1360x800.png" alt="Autocut Time Logger — ABS vs REL Timecode Modes" width="100%" />
</p>
<p align="center">
  <img src="./assets/autocut-time-logger/05_target_lock_safety_1360x800.png" alt="Autocut Time Logger — Target Lock Safety" width="100%" />
</p>
</details>

---

## Core Tech Stack & Architecture

| Area | Technologies |
| --- | --- |
| **Languages** | TypeScript, JavaScript (ESNext), HTML5, CSS3 / SCSS |
| **Frameworks & UI** | Svelte 5, Vue.js, CodeMirror 6, Adobe Spectrum / UXP WebView |
| **Adobe Ecosystem** | Adobe UXP (Manifest V5), `@adobe/premierepro` Transaction API (`lockedAccess` / `executeTransaction` / `TickTime`), Bolt UXP |
| **Build & Quality** | Vite, Vitest (unit & bridge testing), ESLint (`@adobe/eslint-plugin-premierepro`), Comlink IPC |
| **Creative & Media** | Adobe Premiere, After Effects, Motion Design, Audiovisual Post-Production Workflows |

---

## Contact / Contato

- **LinkedIn:** [linkedin.com/in/joellucasmoura](https://www.linkedin.com/in/joellucasmoura/)
- **Email / Plugin Support:** [falecomjoellucas@gmail.com](mailto:falecomjoellucas@gmail.com)
