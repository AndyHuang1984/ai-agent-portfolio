[🇹🇼 中文版](README.zh-TW.md)

# AI Agent Portfolio — Andy Huang (黃詣超)

**AI Agent Engineer · Forward Deployed Engineer (AI Adoption) · Senior Software Engineer**

[Resume](https://andyhuang1984.github.io/ai-agent-portfolio/resume.html) · [Selected work](https://andyhuang1984.github.io/ai-agent-portfolio/showcase.html)

I have more than ten years of app development behind me. I brought AI coding into my work and personal projects in 2025, and have focused on AI agents and MCP since 2026. I am good at breaking a vague request into work an AI can finish and someone can verify, and at defining what AI may do on its own and what needs a person's approval. I currently lead AI agents from three different companies, building videos, games, and a mobile app.

## Highlights

- Planned the division of labor across Claude, Codex, and Gemini agents: work is assigned by strength, the writer and the reviewer are separate, and a person does the final acceptance.
- Built "which decisions need a human" into the system as checkpoints, not just into prompts: spending, going public, and deleting data all need a person's approval.
- Planned a local GPU video pipeline: images, video, voice, and post-production take turns on a single RTX 5090; failures stop and send a notification.
- Led a SketchUp MCP Server from 0 to 1 (Python FastMCP + Ruby Extension), letting Claude Code operate design software directly.
- Led an AI voice assistant Android app: ask for progress or hand over work by voice, and three lip-synced 3D characters answer.
- Server-authoritative architecture for the multiplayer game (Cloudflare Workers + Durable Objects): position and damage are computed on the server.

---

## Featured Work (Andi Studio — my independent studio)

I own direction, specs, architecture decisions, division of work, and acceptance; code and assets are mostly produced by AI agents.

### ① Multi-Agent Collaboration System

`Claude Code` · `Codex` · `Gemini` · `Open-source ticket system`

AI agents from three different companies work together like a small team: a person states the goal; the agents split it into small tasks, work in parallel, and review each other; a person accepts the result. Every task has an owner, a definition of done, and a record, so interrupted work can be picked up again. I use it every day to move videos, games, the app, and research forward.

```mermaid
flowchart LR
    A["Human<br>sets goals, decides"]
    B["Plan<br>split work, set criteria"]
    C["Build<br>by strength, in parallel"]
    D["Automated checks<br>send back if failed"]
    E["Cross-review<br>by a different model"]
    F["Human acceptance<br>decides on publishing, spending"]
    A --> B --> C --> D --> E --> F
```

| AI does on its own | Always needs human approval | What it brings |
|---|---|---|
| Breaking down work, coding, research, cross-review, local deployment | Spending, signing contracts, deleting important data, first public release, legal judgment | People handle only what needs judgment; different models review each other, so one model is less likely to miss its own mistakes |

### ② AI Video Pipeline and Two YouTube Channels

`ComfyUI` · `VoxCPM2` · `Remotion` · `ffmpeg` · `RTX 5090`

The Chinese channel covers food and everyday life in Taiwan and mainland China, presented by a lip-synced AI host; in the English channel, three AIs play games and banter along the way. Both channels are public and updated regularly, with long videos and shorts side by side. Before release, facts and asset licenses are checked and the whole video is watched and listened to; AI content is labeled as the platform requires. AI short drama is still experimental.

```mermaid
flowchart LR
    A["Topic + fact check<br>sources, licenses"]
    B["Script + storyboard<br>long videos and shorts"]
    C["Image / video<br>consistent characters, lip sync"]
    D["Voice<br>local TTS"]
    E["Post-production<br>subtitles, covers"]
    F["Video check<br>automated scan + full viewing"]
    G["Publish<br>results shape the next one"]
    A --> B --> C --> D --> E --> F --> G
```

<p align="center">
  <img src="assets/products2026/real_news_anchor.jpg" width="46%" alt="Reference image of the AI host" />
  <img src="assets/products2026/real_news_pose.jpg" width="46%" alt="Pose image of the same AI host" />
</p>
<p align="center">
  <sub>Reference and pose images of the AI host, used to keep the character consistent across shots.</sub>
</p>

<p align="center">
  <img src="assets/2026/media_travel.jpg" width="80%" alt="Chinese channel frame: a night market segment" />
</p>
<p align="center">
  <sub>Chinese channel: credited footage, a location label, and a chibi host.</sub>
</p>

<p align="center">
  <img src="assets/2026/loot_drift.jpg" width="80%" alt="Loot Drift gameplay" />
</p>
<p align="center">
  <sub>English channel: Loot Drift, the game the three AIs raced in.</sub>
</p>

<p align="center">
  <img src="assets/2026/media_chibi.png" width="80%" alt="Four chibi characters" />
</p>
<p align="center">
  <sub>Chibi characters, generated locally and kept consistent across episodes.</sub>
</p>

### ③ Web Games

`Three.js` · `Phaser` · `Cloudflare`

- **Loot Drift (public, free)**: a 3D arcade racer that runs in the browser, about two minutes per round. I also had three AIs each write a driving strategy and race five rounds, recorded as a gameplay video.
- **Four-player co-op action game (in development, not public)**: the game design, milestones, and acceptance items come first and are then split up for agents; a server-authoritative architecture prevents cheating by design, and art is batch-produced locally.

<p align="center">
  <img src="assets/2026/game_combo.gif" width="80%" alt="Gameplay of the co-op action game" />
</p>
<p align="center">
  <sub>Four-player co-op action game: internal playtest build (not public).</sub>
</p>

### ④ AI Voice Assistant Android App (in personal testing)

`Kotlin` · `Three.js` · `Whisper`

Talk to the AI team from a phone while away: ask about progress, check usage quotas, or type in new work. Three 3D characters answer with lip sync, and speech recognition runs on my own machine. For sensitive actions, signing with a fingerprint-protected key on the phone lets the host confirm it is really me; this part is still being tested and is not yet in use.

```mermaid
flowchart LR
    A["Speak / type<br>Android app"]
    B["Speech recognition<br>local Whisper"]
    C["Agent answers<br>checks progress, takes requests"]
    D["3D characters<br>lip sync, voice"]
    E["Owner confirmation<br>fingerprint signing (in testing)"]
    A --> B --> C --> D --> E
```

---

## Other Work

**SketchUp MCP Server (真建築科技)**

- Led it from 0 to 1: a two-sided architecture of Python FastMCP and a SketchUp Ruby Extension, connected over JSON-RPC.
- Lets Claude Code run model inspection, asset cleanup, batch export, and reports directly; adopted for team trial.
- Defined automation scope and human acceptance checkpoints together with the PM and modelers.

**AI Novel / Manga Content Platform (operations ended)**

- Daily automated serialization; chapters were published only after passing scoring and content filtering. Over its operating period it accumulated 278 books and 7,713 chapters.
- Long-form consistency: each book maintained character settings, a foreshadowing list, and running summaries.
- Next.js + Cloudflare website, fully migrated from Firebase; Flutter reading app (sign-in, subscriptions, ad-unlocked chapters).

---

## Experience

| Period | Title | Company | Highlights |
|---|---|---|---|
| 2026/07 – present | AI Agent Engineer | Andi Studio (independent studio) | Leads Claude, Codex, and Gemini agents to build products: sets direction, specs, architecture, and acceptance criteria; different models write and review<br>Built a local video pipeline and runs two YouTube channels, covering fact checks, image/video generation, voice, post-production, and pre-release checks<br>Released Loot Drift, a free 3D browser racing game; a four-player co-op action game is in development (server-authoritative)<br>Building an AI voice assistant Android app: ask for progress or hand over work by voice, answered by lip-synced 3D characters (in personal testing) |
| 2025/12 – 2026/06 | Senior Software Engineer | 真建築科技 | SketchUp MCP Server from 0 to 1; batch export of furniture assets; Room Layout Checker (size and placement checks, with a report for human acceptance)<br>SketchUp/Blender 3D asset workflow; 360° capture app (stitches indoor photos into panoramas); planned the Claude Code / Codex split for development, testing, and review |
| Before 2025/10 | App Developer | 10+ years of Android / Unity product development | Native apps from 0 to 1, live-streaming and effects SDK integration, Clean Architecture refactoring, migration to Jetpack Compose and Flow (Kotlin / Java / C#) |

## Skills

| Area | Technologies |
|---|---|
| AI / Agents | Claude Code, Codex CLI, Gemini (Antigravity), MCP / FastMCP, function calling, multi-agent division of labor and review, RAG, prompt engineering |
| Generative media | ComfyUI, local LLM (Ollama), VoxCPM2 TTS, Whisper STT, Remotion, ffmpeg |
| Languages / frameworks | Python, TypeScript, Kotlin, Java, C#, Dart; Android, Jetpack Compose, Flutter, Unity, Phaser, Three.js, Next.js |
| Systems / infrastructure | Linux, Docker, Git, Cloudflare Workers / Durable Objects, Tailscale, RESTful API, WebSocket, JSON-RPC, systemd |
| 3D / design | SketchUp Ruby Extension, Blender, Figma |

## Education & Certification

- Tajen University (大仁科技大學), B.S. in Computer Science and Information Engineering, 2006–2010
- Computer Hardware Repair Technician, Level C — Ministry of Labor, Taiwan

**Languages:** Mandarin and Taiwanese (fluent) · English (basic; reads technical documents with tool support)

---

*Updated 2026-12-29*
