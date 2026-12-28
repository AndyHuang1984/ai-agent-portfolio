[🇺🇸 English](README.md)

# AI Agent 作品集｜黃詣超 Andy Huang

**AI Agent 工程師 · AI 導入工程師（FDE）· 資深軟體工程師**

[履歷](https://andyhuang1984.github.io/ai-agent-portfolio/resume.html) · [作品選輯](https://andyhuang1984.github.io/ai-agent-portfolio/showcase.html)

十幾年 App 開發背景。2025 年起把 AI 寫程式用進工作與個人專案，2026 年專注 AI Agent 與 MCP。擅長把模糊的需求拆成 AI 做得完、驗得了的工作，並定義哪些事 AI 可以自己做、哪些一定要人點頭。目前帶著三個不同公司的 AI Agent，持續做影片、遊戲和手機 App。

## 技術亮點

- 規劃 Claude、Codex、Gemini 三種 Agent 的分工：依各自強項分配工作，寫的人和審的人分開，最後由人驗收。
- 把「哪些事要人決定」做成系統裡的關卡，不只寫在提示詞裡：花錢、對外公開、刪除資料都要人同意。
- 規劃本機 GPU 影音產線：生圖、生片、配音、後製都在單張 RTX 5090 上排隊執行，失敗會停下並通知。
- 主導 SketchUp MCP Server 從 0 到 1（Python FastMCP＋Ruby Extension），讓 Claude Code 直接操作設計軟體。
- 主導 AI 語音助理 Android App：用說的就能問進度、交辦工作，三個 3D 角色會對嘴回答。
- 多人遊戲採伺服器權威架構（Cloudflare Workers＋Durable Objects），位置與傷害都由伺服器計算。

---

## 代表作（個人工作室 Andi Studio）

本人負責方向、規格、架構決策、分工與驗收；程式與素材主要由 AI Agent 產出。

### ① 多 Agent 協作系統

`Claude Code` · `Codex` · `Gemini` · `開源工單系統`

三個不同公司的 AI Agent 像一個小團隊一起工作：人說出目標，Agent 拆成小工作、分頭執行、互相審查，完成後交給人驗收。每件工作都有負責人、完成標準和紀錄，中斷後也接得回來。目前每天用它推進影片、遊戲、App 與研究。

```mermaid
flowchart LR
    A["人<br>說目標、做決定"]
    B["規劃<br>拆工作、定標準"]
    C["執行<br>依強項分工、平行處理"]
    D["自動檢查<br>不合格就退回"]
    E["交叉審查<br>換另一種模型審"]
    F["人驗收<br>公開、花錢由人決定"]
    A --> B --> C --> D --> E --> F
```

| AI 自己做 | 一定要人同意 | 帶來的好處 |
|---|---|---|
| 拆工作、寫程式、研究、互相審查、本機部署 | 花錢、簽約、刪除重要資料、第一次對外公開、法規判斷 | 人只處理需要判斷的事；不同模型互審，減少同一種模型看不到自己錯誤的情況 |

### ② AI 影音產線與兩個 YouTube 頻道

`ComfyUI` · `VoxCPM2` · `Remotion` · `ffmpeg` · `RTX 5090`

中文頻道介紹台灣與大陸的美食和生活，由 AI 主持人對嘴講解；英文頻道讓三個 AI 玩遊戲、邊玩邊鬥嘴。兩個頻道都已公開並持續更新，長片與短影音並行。上片前要查證事實與素材授權，並把整支片看過、聽過；影片依平台規定標示 AI 內容。AI 短劇仍在試做。

```mermaid
flowchart LR
    A["選題查證<br>來源、授權"]
    B["腳本分鏡<br>長片＋短影音"]
    C["生圖／生片<br>角色一致、對嘴"]
    D["配音<br>本機 TTS"]
    E["後製<br>字幕、封面"]
    F["驗片<br>程式掃描＋整支看聽"]
    G["公開<br>成效回頭改下一支"]
    A --> B --> C --> D --> E --> F --> G
```

<p align="center">
  <img src="assets/products2026/real_news_anchor.jpg" width="46%" alt="AI 主持人的參考圖" />
  <img src="assets/products2026/real_news_pose.jpg" width="46%" alt="同一位 AI 主持人的姿勢圖" />
</p>
<p align="center">
  <sub>AI 主持人的參考圖與姿勢圖，用來維持跨鏡頭一致。</sub>
</p>

<p align="center">
  <img src="assets/2026/media_travel.jpg" width="80%" alt="中文頻道畫面：夜市段落" />
</p>
<p align="center">
  <sub>中文頻道：素材標註來源，加上地點標籤與 Q 版主持人。</sub>
</p>

<p align="center">
  <img src="assets/2026/loot_drift.jpg" width="80%" alt="Loot Drift 搶寶車遊戲畫面" />
</p>
<p align="center">
  <sub>英文頻道：三個 AI 比賽的遊戲「Loot Drift 搶寶車」。</sub>
</p>

<p align="center">
  <img src="assets/2026/media_chibi.png" width="80%" alt="四位 Q 版角色" />
</p>
<p align="center">
  <sub>Q 版角色在本機產生，跨集維持一致。</sub>
</p>

### ③ 網頁遊戲

`Three.js` · `Phaser` · `Cloudflare`

- **Loot Drift 搶寶車（已公開，免費）**：3D 街機賽車，打開瀏覽器就能玩，一局約兩分鐘。另外讓三個 AI 各寫一份開車策略比賽五局，過程做成實況影片。
- **四人合作動作遊戲（開發中，未公開）**：先寫遊戲企劃、里程碑和驗收項目，再拆給 Agent；伺服器權威架構防作弊，美術在本機批次產出。

<p align="center">
  <img src="assets/2026/game_combo.gif" width="80%" alt="四人合作動作遊戲的實機畫面" />
</p>
<p align="center">
  <sub>四人合作動作遊戲：內部試玩版畫面（未公開）。</sub>
</p>

### ④ AI 語音助理 Android App（自用測試中）

`Kotlin` · `Three.js` · `Whisper`

在外面用手機就能和 AI 團隊說話：問進度、看額度、打字交辦。三個 3D 角色會對嘴回答，語音辨識在自己的主機上執行。敏感操作採用手機指紋保護的金鑰簽章，讓主機確認是本人；這部分還在測試，尚未正式啟用。

```mermaid
flowchart LR
    A["說話／打字<br>Android App"]
    B["語音辨識<br>本機 Whisper"]
    C["Agent 回答<br>查進度、接交辦"]
    D["3D 角色<br>對嘴、語音"]
    E["本人確認<br>指紋簽章（測試中）"]
    A --> B --> C --> D --> E
```

---

## 其他作品

**SketchUp MCP Server（真建築科技）**

- 主導從 0 到 1：Python FastMCP＋SketchUp Ruby Extension 雙端架構，以 JSON-RPC 串接。
- 讓 Claude Code 直接做模型檢查、資產整理、批次匯出與報告；已進團隊試用。
- 與 PM、建模師界定自動化範圍與人工驗收節點。

**AI 小說／漫畫內容平台（已結束營運）**

- 每天自動續寫，評分與內容過濾通過才上架；營運期間累積 278 本書、7,713 章。
- 長篇不跑掉：每本維護角色設定、伏筆清單與前情摘要。
- Next.js＋Cloudflare 網站，由 Firebase 完整搬遷；Flutter 閱讀 App（登入、訂閱、廣告解鎖）。

---

## 工作經歷

| 期間 | 職稱 | 公司 | 重點 |
|---|---|---|---|
| 2026/07–至今 | AI Agent 工程師 | Andi Studio（個人工作室） | 帶 Claude、Codex、Gemini 三種 AI Agent 分工做產品：自己定方向、規格、架構與驗收標準，寫的和審的用不同模型。<br>建立本機影音產線並經營兩個 YouTube 頻道：從查證、生圖生片、配音、後製到上片前驗片。<br>推出免費網頁 3D 賽車遊戲 Loot Drift 搶寶車；四人合作動作遊戲開發中（伺服器權威架構）。<br>開發 AI 語音助理 Android App：語音問進度、交辦工作，3D 角色對嘴回答（自用測試中）。 |
| 2025/12–2026/06 | 資深軟體工程師 | 真建築科技 | SketchUp MCP Server 從 0 到 1；家具資產批次匯出、Room Layout Checker（尺寸與擺放檢查，產報告給人驗收）。<br>整合 SketchUp、Blender 3D 資產流程；開發 360 拍攝 App（室內照片拼接全景）；規劃 Claude Code／Codex 的開發、測試與審查分工。 |
| 2025/10 以前 | App 開發工程師 | 十幾年 Android／Unity 產品開發 | 原生 App 從 0 到 1、直播推流與特效 SDK 整合、Clean Architecture 重構、Jetpack Compose 與 Flow 遷移（Kotlin／Java／C#）。 |

## 技能

| 類別 | 技術 |
|---|---|
| AI／Agent | Claude Code、Codex CLI、Gemini（Antigravity）、MCP／FastMCP、Function Calling、多 Agent 分工與審查流程、RAG、Prompt Engineering |
| 生成式影音 | ComfyUI、本機 LLM（Ollama）、VoxCPM2 TTS、Whisper STT、Remotion、ffmpeg |
| 語言／框架 | Python、TypeScript、Kotlin、Java、C#、Dart；Android、Jetpack Compose、Flutter、Unity、Phaser、Three.js、Next.js |
| 系統／基礎設施 | Linux、Docker、Git、Cloudflare Workers／Durable Objects、Tailscale、RESTful API、WebSocket、JSON-RPC、systemd |
| 3D／設計 | SketchUp Ruby Extension、Blender、Figma |

## 學歷與證照

- 大仁科技大學 資訊工程系（四技），2006–2010
- 勞動部 丙級電腦硬體裝修技術士

**語言**：中文、台語：精通｜英文：略懂，搭配工具閱讀技術文件

---

*更新於 2026-12-29*
