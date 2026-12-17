# Hi, I'm Yaroslav Kharchenko (`@Zerouone01`)

**AI VibeCoder for Business · AI Systems & Automation Builder · Warsaw, Poland**

I design and ship **production AI operating systems, audio DSP tools, and lightweight macOS utilities** — combining LLMs, multi-agent orchestration, MCP, reverse engineering, and rapid vibecoding to turn real bottlenecks into working products in days instead of months.

> **Builder mindset:** working prototypes over 10 slides · KPI & operational impact over lines of code · stack-agnostic delivery.

---

### AI, Automation & Business Systems

| Project | What It Does | Stack & Scale |
|---|---|---|
| **[vinted-pl-market-radar](https://github.com/Zerouone01/vinted-pl-market-radar)** | Near real-time e-commerce KPI dashboard, background collector & Telegram sniper across **13 EU markets** | Python · SQLite (**344,983+ listings / 53,653 brands**) · REST API · Telegram triggers · `launchd` |
| **[telegram-mini-crm](https://github.com/Zerouone01/telegram-mini-crm)** | 24/7 lightweight CRM daemon & lead-handling bot with inline UI, voice-note intake, deadlines & daily digests | Python · Telegram Bot API · Markdown DB · `launchd` (~72 hrs/yr saved) |
| **[zerouone-brain-hud](https://github.com/Zerouone01/zerouone-brain-hud)** | Real-time **60 fps** telemetry HUD streaming live multi-agent transcripts (`transcript.jsonl`) & background daemons | Python SSE (Server-Sent Events) · Web UI · Native macOS Swift wrapper |
| **[mixandmaster-guru](https://github.com/Zerouone01/mixandmaster-guru)** | Bilingual RU/EN commercial storefront + custom **Typeform-style conditional lead brief** (`mixandmaster.guru/brief`) | HTML/CSS/JS · GitHub Pages HTTPS · **Lighthouse SEO 100/100** · `llms.txt` |

### Audio Engineering, DSP & DJ Tooling

| Project | What It Does | Stack & Highlights |
|---|---|---|
| **[serato-neural-prep](https://github.com/Zerouone01/serato-neural-prep)** | PyTorch GPU BeatGrid engine, **1 ms STFT calibrator (`0.00 ms` drift, `+47.02 ms` MP3 offset fix)**, `MP3 → 44.1 kHz AIFF` migrator (with Hot Cues & `.crate`) & binary codec | PyTorch MPS · SciPy · `soxr` · Binary ID3/GEOB/AIFF/Crate I/O |
| **[zerouone-dj-copilot](https://github.com/Zerouone01/zerouone-dj-copilot)** | 100% local AI copilot for Serato DJ Pro 4 with **12D audio embeddings** & transition graph | SwiftUI · Python REST API · SQLite read-only · Vector Similarity |
| **[logic-mix-dna](https://github.com/Zerouone01/logic-mix-dna)** | Parses Apple Logic Pro `.logicx` bundles for plugin-chain analytics, before/after mix diffs & raw stem acoustic diagnostics (`LUFS`, `SNR`, tonal ratios, `<120 Hz` mono corr) | Python · NumPy/SciPy · Binary `ProjectData` parser |
| **[vocal-rider-lufs](https://github.com/Zerouone01/vocal-rider-lufs)** | Offline **ITU-R BS.1770-4 / EBU R128** long-term LUFS vocal stem leveler with idle gate (zero breath pumping) | Python · `pyloudnorm` · SciPy · 24-bit WAV · `LUFS_REPORT.txt` |
| **[audio-before-after](https://github.com/Zerouone01/audio-before-after)** | Loudness-matched (`ebur128`) Before/After audio demo generator with auto chorus/drop detection & crossfade | Python stdlib · `ffmpeg` · Zero pip deps · Optional Telegram delivery |

### Creative VFX & Native macOS Utilities

| Project | What It Does | Stack & Highlights |
|---|---|---|
| **[vanish-cam](https://github.com/Zerouone01/vanish-cam)** | Real-time **3D VFX virtual camera** for Discord / OBS / Zoom (crow swarm vanish, Thanos ash snap, portal, lightning, spatial slashes) | Python · MediaPipe · OpenCV · ModernGL · Blender · Swift launcher |
| **[mouse-ptt-mac](https://github.com/Zerouone01/mouse-ptt-mac)** | Ultra-lightweight (`<3 MB RAM`, `0% idle CPU`) **Mouse 4 Push-to-Talk** daemon for macOS — no vendor bloatware | Pure Swift · `CGEventTap` · `Cocoa` · Single file (~150 LOC) |
| **[mac-autopilot](https://github.com/Zerouone01/mac-autopilot)** | Transparent open-source macOS maintenance daemon: log rotation, crash-log pruning, Telegram cache & disk watchdog | Python stdlib · `launchd` · Dry-run by default |

---

### Personal AI Operating System Architecture (`EasyLife OS`)

Built and operated daily to run my 7-year audio service business and engineering workflows (**~330+ hrs/year saved**):

```mermaid
flowchart LR
  subgraph OS["EasyLife AI OS · Orchestration Layer"]
    CORE["Context & Persistent Session Memory"]
    AGENTS["11 Specialized AI Agents
(Ops · Sales · Marketing · Research · Dev · Automation)"]
    VOICE["Voice-to-Action Pipeline
(Swift PTT + Whisper STT + LLM)"]
  end

  subgraph INT["Business Integrations (MCP & REST APIs)"]
    MCP["Gmail · Google Drive · Calendar · Sheets · Notion · Linear · Obsidian"]
    TG["Telegram Bot API · Interactive Lead Brief"]
  end

  subgraph OPS["24/7 Production Daemons & Dashboards"]
    CRM["24/7 Telegram Mini-CRM"]
    KPI["Vinted PL KPI Radar
(344k+ items · 13 EU markets)"]
    HUD["Brain HUD Telemetry (60fps SSE)"]
  end

  VOICE --> CORE
  CORE <--> AGENTS
  AGENTS <--> MCP
  AGENTS <--> TG
  TG <--> CRM
  KPI --> TG
  CRM --> HUD
  KPI --> HUD
```

---

### Core Stack

- **AI Vibecoding & LLMs:** Claude Code, Antigravity IDE, Cursor, OpenAI / Gemini / Claude / Groq APIs, Replit / v0 / Lovable workflows
- **Agents & Retrieval:** Multi-agent orchestration, Model Context Protocol (MCP), embeddings & vector similarity search, structured RAG-style knowledge retrieval, Voice-to-Task (Whisper STT)
- **Business Automation:** CRM & lead qualification funnels, marketing automation & triggers, real-time KPI dashboards, Telegram Bot API, REST APIs / webhooks, 24/7 daemon ops
- **Engineering, DSP & Graphics:** Python (SQLite, PyTorch/MPS, HTTP/SSE, NumPy/SciPy, OpenCV, MediaPipe, `ffmpeg`), Swift / SwiftUI (`CGEventTap`, AppKit), Blender Python, HTML/CSS/JS, reverse engineering

---

### Contact
- **Web:** [mixandmaster.guru](https://mixandmaster.guru) · [mixandmaster.guru/brief](https://mixandmaster.guru/brief/)
- **Email:** `zerouone@mixandmaster.guru`
- **Telegram:** [@zerouone01](https://t.me/zerouone01)
- **Location:** Warsaw, Poland · Open to AI Builder / VibeCoder roles (on-site / B2B)
