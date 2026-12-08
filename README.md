# Mundomi Home Ai Studio — Official Releases

**AI for every home — Local AI. Your PC. Your control.**  
*9-in-1 Home AI Workshop & offline Live Audio Copilot for Windows — zero monthly cloud bills, launched from one visual AI Home Hub on your own NVIDIA GPU.*

- **Official Websites:** [mundomi.ru](https://mundomi.ru/) (RU) · [mundomi.app](https://mundomi.app/) (Global)
- **Official Releases Channel:** [github.com/Mundomi/releases](https://github.com/Mundomi/releases) *(distribution channel only — no source code; approved portable archives, `SHA256SUMS.txt`, and release notes will be published here when ready)*
- **Support:** `support@mundomi.ru`

Stop juggling $20–150/month cloud subscriptions or fighting broken Python environments. Mundomi puts a private offline assistant and live note-taker for work calls, lectures, and tech reviews (**Live Audio Copilot**, only with participant consent) alongside **Images, Composition, Video, Director, Music, Voiceover, Local Chat, and Autonomous Agents** into one portable Windows desktop studio. After installing your chosen models, keep the built-in **Network** switch OFF and work locally — no cloud account, no VPN, and no hidden telemetry.

> **7 interface languages built in:** English · Русский · Deutsch · Español · Português (Brasil) · 日本語 · Türkçe  
> Auto-detects from Windows, selectable on the very first screen, and switchable anytime in Settings (offline bundled fonts, zero CDN calls).

---

## Nine workspaces on the AI Home Hub

Every workspace shares a single local GPU coordinator (`GpuCoordinator`) so models never collide on VRAM, and includes a plain-language **"How it works"** guide, native Windows 10/11 completion notifications, and built-in local prompt improvement:

1. **Live Audio Copilot (`Copilot · Live Call Helper`):** Private offline assistant and live note-taker for work calls, lectures, technical reviews, and meeting preparation *(use only with participant consent and in compliance with local recording laws)*. 1-click native Windows WASAPI PC-audio capture (or browser tab/window fallback) + optional microphone speaker separation, local Whisper transcription, fast Local Assistant hints, persona/topic presets, Always-on-Top window, and local Markdown notes.
2. **Images:** Generate, edit with references, paint masks, replace backgrounds, and upscale 2×/4×.
3. **Composition:** Step-by-step multi-subject scene assembly combining characters, props, and sets.
4. **Video:** Text-to-video, photo animation, character motion, and audio-synced clips.
5. **Director:** Multi-scene video autopilot — plans the script, generates scenes, and assembles the film with the built-in Local Assistant.
6. **Music:** Full songs with lyrics and vocals, instrumentals, and sound effects with a built-in library and waveform player.
7. **Voiceover & Audiobooks:** Voice cloning and chaptered M4B, MP3, or WAV narration from TXT, EPUB, FB2, or DOCX with Whisper quality checks.
8. **Local Chat & Assistant:** Fast built-in local text model for writing, translation, coding, dropped files/audio analysis, and offline voice dictation.
9. **Autonomous Agents:** Workspace coding and task agents (OpenCode, Aider, DSH) sharing the same local VRAM queue — with built-in self-protection for the studio folder.

---

## Four fresh upgrades built into the studio

- **3-Round Deep Web Research (Chat & Agents, when you switch Network ON):** Runs 3 focused search rounds with fresh context per round and compiles a clean cited dossier — automatically protected/disabled with a clear tooltip on low-spec PCs so nothing freezes.
- **4-Layer Smart Context Compaction:** Long chats and multi-step agent sessions fold old turns cleanly across 4 layers without losing key decisions or reloading the model from VRAM.
- **Drag & Drop Files & Audio straight into Chat:** Drop up to **3 files** at once — TXT/code (`<= 5 MB`), DOCX/XLSX (`<= 15 MB`), PDF (`<= 25 MB`), or Audio (`<= 50 MB`, transcribed locally by Whisper when the GPU is free).
- **Studio Disk Map + Safe Cache Cleaner + Pre-Download Traffic Light:** Inspect where every gigabyte lives under **Settings → Files**, safely wipe only temporary caches without touching chats/models/art, and see a clear **VRAM + Free Disk (`+8%` safety margin) traffic light** *before* downloading any model.

---

## Download & Verification (Portable Release Archive + `SHA256SUMS.txt`)

**Public application releases are not yet available.** Approved portable archives (`~25 MB`), signed `release-manifest.txt`, `SHA256SUMS.txt`, and release notes will be published exclusively at [https://github.com/Mundomi/releases](https://github.com/Mundomi/releases) once validation is complete.

When an approved Wave 0 release is published:

1. Download the release strictly from **[https://github.com/Mundomi/releases](https://github.com/Mundomi/releases)** — every Wave 0 release ships 3 files together:
   - `mundomi-home-ai-studio-0.1.0-wave0.zip` (sealed portable archive, zero bundled model weights)
   - `release-manifest.txt` (Ed25519-signed release manifest)
   - `SHA256SUMS.txt` (checksums covering both the `.zip` archive and `release-manifest.txt`)
2. Before unpacking or launching, verify the SHA-256 hash against `SHA256SUMS.txt` in PowerShell:
   ```powershell
   Get-FileHash .\mundomi-home-ai-studio-0.1.0-wave0.zip -Algorithm SHA256
   Get-FileHash .\release-manifest.txt -Algorithm SHA256
   ```
   *(Or on Git Bash / WSL: `sha256sum -c SHA256SUMS.txt`.)*
3. Proceed only when the hashes match `SHA256SUMS.txt` exactly. Unpack into a short ASCII folder on an SSD (e.g., `C:\Mundomi`, outside `OneDrive`), launch `START.cmd`, choose your language, review the upfront hardware + VRAM/disk (`+8%`) traffic light, and pick a model preset.

> **Unsigned Portable Archive Verification (Wave 0):**  
> Wave 0 builds use a sealed portable archive and remain **unsigned** (no commercial Authenticode signature) until an approved code-signing process is in place, so Windows SmartScreen may display a warning for an unrecognized app. Download strictly from `https://github.com/Mundomi/releases`, verify the archive SHA-256 against `SHA256SUMS.txt` (for example, via PowerShell `Get-FileHash`) before unpacking or running, and proceed only after an exact match. **Do not disable Windows Defender or your antivirus.**

> **Проверка неподписанного портативного архива (Wave 0):**  
> Сборки Wave 0 распространяются в виде запечатанного портативного архива без коммерческой подписи Authenticode до появления одобренного процесса подписи кода, поэтому Windows SmartScreen может показать предупреждение о неизвестном издателе. Скачивайте релизы строго с `https://github.com/Mundomi/releases`, до распаковки и запуска обязательно сверьте SHA-256 архива с файлом `SHA256SUMS.txt` (например, командой PowerShell `Get-FileHash`) и продолжайте только при точном совпадении хэша. **Не отключайте Windows Defender или антивирус.**

---

## What is inside vs. what downloads later

The planned portable release archive will contain the studio shell and setup wizard only — **zero third-party model weights are bundled**. Inside the studio you choose one of four presets (and can inspect disk usage or add/remove any model anytime):

| Preset | What it installs | Target GPU | Approx. disk space |
| --- | --- | --- | --- |
| **Minimal** | Studio runtimes + built-in local text model (+ ~1 GB Whisper for Copilot) | 6–8 GB+ VRAM | ~20–26 GB |
| **Light** | Live Audio Copilot, Chat + one compact model per section (Image, Video, Music, Voiceover) | 6–8 GB+ VRAM | ~32 GB compact preset *(exact live total + 8% margin shown before download)* |
| **Full** | Every standard supported model across all sections | 12–16+ GB VRAM | ~580+ GB *(exact live total shown in setup)* |
| **Custom** | Pick or remove individual models manually | Your choice | Depends on selection |

All downloads use adaptive fastest-mirror routing, resume cleanly after network drops, and verify SHA-256 checksums.

---

## Honest two-tier system requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Entry tier — NVIDIA 6–8 GB VRAM (`MIN_VRAM_GB = 6`):** Runs the **Light** preset — **Live Audio Copilot** (Whisper automatically runs on CPU so the local text model stays in VRAM; `2026-12-03` Light / Whisper-CPU software profile on Ryzen 7 9800X3D + RTX 5070 Ti with **`Gemma 4 A4B`**: warm CPU Whisper `6.43 s` for `9.76 s` speech at `1,124 MiB` VRAM + hint `2.03 s` at `125.6 tok/s`; physical 6–8 GB GPU timings are being measured in Wave 0 beta), **Local Chat & Assistant** (including file/audio drop & 4-layer compaction), and compact Image, Video, Music, and Voiceover models.
- **Flagship tier — NVIDIA 12–16+ GB VRAM:** Unlocks heavy flagship image/video models, **Composition**, multi-scene **Director**, 3-round **Deep Web Research**, and GPU-accelerated Whisper. **Measured live (`2026-12-03`, Ryzen 7 9800X3D + 64 GB RAM + RTX 5070 Ti 16 GB + SATA HDD, default text model `Gemma 4 A4B`, Network OFF except Deep Research):** UI boot **`0.51 s`**, **`Gemma 4 A4B`** in-VRAM **`125 tok/s`** (`0.49 s` TTFT), Live Copilot (`9.76 s` speech): warm CUDA Whisper **`1.21 s`** (or co-resident CPU **`5.64 s`** alongside 15.6 GB `Gemma 4 A4B`, zero OOM) + hint **`0.34 s` TTFT / `2.12 s`** full, 3-round Deep Web Research **`37.87 s`** (`0.0 s` reloads, `3,277 -> 106` tok R1 fold), `FLUX.2 Klein 4B FP8` **`1.64 s`** warm VRAM (`19.62 s` OS-cache load+gen), `Wan 2.2 TI2V-5B` `3.38 s` clip `6m 02s` HDD (`8.6 GB` VRAM), `ACE-Step 1.5 Turbo` `30 s` WAV `2m 43s` HDD (`7.3 GB` VRAM).
- **RAM:** **16 GB minimum** (32–64 GB recommended for heavy models)
- **Storage:** **SSD strongly recommended** (HDD noticeably slows model loading)
- **Network:** Needed only for component downloads or optional manual Web Research; generation and Live Audio Copilot work locally while the in-app **Network** switch stays **OFF**

---

## Quick overview in 7 languages

- **Русский:** **ИИ в каждый дом** — домашняя мастерская ИИ 9-в-1 для Windows (`mundomi.ru` / `github.com/Mundomi/releases`) с **AI Home Hub**, **Live Audio Copilot** (для созвонов, лекций и техразборов — только с согласия участников), **глубоким поиском в сети за 3 раунда**, **4-слойным автосжатием чата**, **перетаскиванием PDF/DOCX/XLSX/кода/аудио в Чат** (до 3 файлов + Whisper), **Картой диска со светофором VRAM/места до загрузки**, системными уведомлениями Windows 10/11 и самозащитой папки студии в агентах. Вход от **6–8 ГБ VRAM** (пресет Light ~32 ГБ) и **12–16+ ГБ** для флагманов. Портативный архив без обфускации + `SHA256SUMS.txt`; бесплатно до **2028-04-12** (далее базовый слой останется бесплатным, а Копайлот, Режиссёр, Композиция, часть агентов и флагманы перейдут на разовый предоплатный ключ без автосписаний).
- **Deutsch:** **KI für jedes Zuhause** — 9-in-1 lokales KI-Studio für Windows (`mundomi.app` / `github.com/Mundomi/releases`) mit **AI Home Hub**, **Live Audio Copilot** (nur mit Einwilligung der Teilnehmenden), **3-Runden Deep Web Research**, **4-Stufen-Kontextkompression**, **Drag-&-Drop für PDF/DOCX/XLSX/Code/Audio im Chat** (bis 3 Dateien + Whisper) sowie **Speicherkarte & VRAM-/Disk-Ampel**. Ab **6–8 GB VRAM** (Leicht ~32 GB) bis **12–16+ GB VRAM**. Portables Archiv + `SHA256SUMS.txt`; kostenlos bis **2028-04-12** (danach bleibt die Basis kostenlos; Copilot, Regisseur, Komposition, erweiterte Agenten und Flaggschiff-Modelle wechseln zu einer einmaligen Prepaid-Lizenz ohne automatische Verlängerung).
- **Español:** **IA en cada hogar** — taller local de IA 9-en-1 para Windows (`mundomi.app` / `github.com/Mundomi/releases`) con **AI Home Hub**, **Live Audio Copilot** (solo con el consentimiento de los participantes), **Búsqueda Web Profunda en 3 rondas**, **autocompresión en 4 capas**, **arrastrar PDF/DOCX/XLSX/código/audio al Chat** (hasta 3 archivos + Whisper) y **Mapa de disco + semáforo VRAM/espacio**. Desde **6–8 GB VRAM** (Ligera ~32 GB) hasta **12–16+ GB VRAM**. Archivo portátil + `SHA256SUMS.txt`; gratis hasta **2028-04-12** (después la base sigue gratis; Copilot, Director, Composición, agentes avanzados y modelos insignia pasarán a licencia prepago única sin renovación automática).
- **Português (Brasil):** **IA em cada casa** — oficina local de IA 9-em-1 para Windows (`mundomi.app` / `github.com/Mundomi/releases`) com **AI Home Hub**, **Live Audio Copilot** (somente com o consentimento dos participantes), **Pesquisa Web Profunda em 3 rodadas**, **compactação em 4 camadas**, **arrastar PDF/DOCX/XLSX/código/áudio no Chat** (até 3 arquivos + Whisper) e **Mapa de disco + semáforo de VRAM/espaço**. A partir de **6–8 GB VRAM** (Leve ~32 GB) até **12–16+ GB VRAM**. Arquivo portátil + `SHA256SUMS.txt`; grátis até **2028-04-12** (depois a base continua grátis; Copilot, Diretor, Composição, agentes avançados e modelos topo passam a licença pré-paga única sem renovação automática).
- **日本語:** **すべての家庭に、手元のAIを** — **AI Home Hub**・**通話コパイロット**（参加者の同意がある場合のみ使用）・**3 ラウンド深掘り Web 検索**・**4 層スマート圧縮**・**PDF/DOCX/XLSX/コード/音声のチャットドロップ**（最大 3 件 + Whisper）・**ディスクマップ＆導入前 VRAM/空き容量信号**を備えた Windows 向け 9-in-1 ローカル AI 工房（`mundomi.app` / `github.com/Mundomi/releases`）。**VRAM 6–8 GB**（軽量約 32 GB）から **12–16 GB 以上**まで対応。ポータブルアーカイブ＋`SHA256SUMS.txt`、**2028-04-12** まで無料（以降は基本層無料、上位機能は自動更新なしの都度前払いライセンスへ移行）。
- **Türkçe:** **Her eve yerel yapay zeka** — **AI Home Hub**, **Live Audio Copilot** (yalnızca katılımcı rızasıyla), **3 Turlu Derin Web Araştırması**, **4 katmanlı bağlam sıkıştırma**, **Sohbete PDF/DOCX/XLSX/kod/ses sürükleme** (3 dosyaya kadar + Whisper) ve **Disk Haritası + VRAM/alan trafik ışığı** içeren Windows 9'u 1 arada yerel YZ atölyesi (`mundomi.app` / `github.com/Mundomi/releases`). **6–8 GB VRAM** (Hafif ~32 GB) ve **12–16+ GB VRAM** için dürüst kademeler. Taşınabilir arşiv + `SHA256SUMS.txt`; **2028-04-12** tarihine kadar ücretsiz (sonrasında temel katman ücretsiz kalır; Copilot, Yönetmen, Kompozisyon, gelişmiş ajanlar ve amiral gemisi modeller otomatik yenilemesiz tek seferlik ön ödemeli lisansa geçer).

---

## Free period (`2028-04-12`) & licences

- **Free evaluation period through `2028-04-12`:** The entire studio is completely free to use through **`2028-04-12`** (signed into the build; paid checkout is not open yet).
- **After `2028-04-12`:** The base layer (**Local Text Chat**, compact models per section, and **Aider**) remains free. **Live Audio Copilot, Director, Composition, advanced Agents, and flagship models** will transition to a one-off prepaid licence (term or full version, no auto-renewal).
- **Licences, `BYO-Weights`, `Notice-and-Takedown` & privacy note:** Mundomi Home Ai Studio is closed-source proprietary software distributed under its commercial EULA (`LICENSE`, including the free evaluation period through `2028-04-12` and free base layer afterward). **Zero third-party model weights are bundled in the release archive (`BYO-Weights`)** — users download weights directly from upstream sources under their respective upstream licences archived in `Support/Licenses/`, listed in `THIRD-PARTY-NOTICES.md`, and viewable in the in-app **About** dialog (bundled fonts `Golos Text` and `Inter` are SIL OFL 1.1). Good-faith **`Notice-and-Takedown`** requests from upstream rights holders regarding catalog links or notices are handled promptly via `support@mundomi.ru`. First-run disclaimer consent is stored locally in encrypted `welcome-consent.dat`, and after `2028-04-12` licence activation and trial checks transmit device hashes only when the **Network** switch is **ON**. Mundomi runs locally without hidden telemetry while Network stays OFF, but is **not** an anonymizer (downloads and optional manual Web Research expose IP to upstream hosts; OS/drivers have their own behavior).
