# Hi, I'm Yaroslav Kharchenko (`@Zerouone01`)

**AI VibeCoder for Business · AI Systems & Automation Builder · Warsaw, Poland**

I design and ship **production AI operating systems** — combining LLMs, multi-agent orchestration, MCP, APIs, and rapid vibecoding to turn business bottlenecks into working products in days instead of months.

> **Builder mindset:** working prototypes over 10 slides · KPI & operational impact over lines of code · stack-agnostic delivery.

---

### Shipped Production Systems & Open-Source Showcase

| Project | What It Does | Stack & Scale |
|---|---|---|
| **[vinted-pl-market-radar](https://github.com/Zerouone01/vinted-pl-market-radar)** | Near real-time e-commerce KPI dashboard, background collector & Telegram sniper across **13 EU markets** | Python · SQLite (**344,983+ listings / 53,653 brands**) · REST API · Telegram triggers · `launchd` |
| **[telegram-mini-crm](https://github.com/Zerouone01/telegram-mini-crm)** | 24/7 lightweight CRM daemon & lead-handling bot with inline UI, voice-note intake, deadlines & daily digests | Python · Telegram Bot API · Markdown DB · `launchd` (~72 hrs/yr saved) |
| **[mixandmaster-guru](https://github.com/Zerouone01/mixandmaster-guru)** | Bilingual RU/EN commercial storefront + custom **Typeform-style conditional lead brief** (`mixandmaster.guru/brief`) | HTML/CSS/JS · GitHub Pages HTTPS · **Lighthouse SEO 100/100** · `llms.txt` |
| **[zerouone-brain-hud](https://github.com/Zerouone01/zerouone-brain-hud)** | Real-time **60 fps** telemetry HUD streaming live multi-agent transcripts (`transcript.jsonl`) & background daemons | Python SSE (Server-Sent Events) · Web UI · Native macOS Swift wrapper |
| **[zerouone-dj-copilot](https://github.com/Zerouone01/zerouone-dj-copilot)** | 100% local AI copilot (reverse-engineered alternative to commercial SaaS) with **12D audio embeddings** & transition graph | SwiftUI · Python REST API · SQLite read-only · 12D Vector Similarity |
| **[serato-neural-prep](https://github.com/Zerouone01/serato-neural-prep)** | PyTorch Apple Silicon GPU neural downbeat/stem pipeline (`beat_this` + `Demucs`) & native binary Serato protocol codec | PyTorch MPS · SciPy · Binary ID3/GEOB/Crate I/O (**5.8 ms median precision**) |

---

### Personal AI Operating System Architecture (`EasyLife OS`)

Built and operated daily to run my 7-year service business and engineering workflows (**~330+ hrs/year saved**):

```mermaid
flowchart LR
  subgraph OS["EasyLife AI OS · Orchestration Layer"]
    CORE["Context & Persistent Session Memory"]
    AGENTS["11 Specialized AI Agents
(Ops · Sales · Marketing · Research · Dev · Automation)"]
    VOICE["Voice-to-Action Pipeline
(Swift PTT + Groq Whisper STT + LLM)"]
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

### Core Stack (Stack-Agnostic · Whatever Ships Value Fastest)

- **AI Vibecoding & LLMs:** Claude Code, Antigravity IDE, Cursor, OpenAI / Gemini / Claude / Groq APIs, Replit / v0 / Lovable workflows
- **Agents & Retrieval:** Multi-agent orchestration, Model Context Protocol (MCP), embeddings & vector similarity search, structured RAG-style knowledge retrieval, Voice-to-Task (Whisper STT)
- **Business Automation:** CRM & lead qualification funnels, marketing automation & triggers, real-time KPI dashboards, Telegram Bot API, REST APIs / webhooks, 24/7 daemon ops
- **Engineering & Modeling:** Python (SQLite, PyTorch/MPS, HTTP/SSE, NumPy/SciPy, asyncio), Swift / SwiftUI, HTML/CSS/JS, reverse engineering, Value Stream Mapping (VSM), Monte Carlo & KPI process modeling

---

### Contact & Live Demo
- **Web & Interactive Funnel:** [mixandmaster.guru](https://mixandmaster.guru) · [mixandmaster.guru/brief](https://mixandmaster.guru/brief/)
- **Email:** `zerouone@mixandmaster.guru`
- **Telegram:** [@zerouone01](https://t.me/zerouone01)
- **Location:** Warsaw, Poland · Open to AI Builder / VibeCoder roles (on-site / B2B)
