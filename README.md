# Mundomi Home Ai Studio — Official Releases

**AI for every home — Local AI. Your PC. Your control.**  
*Your 9-in-1 Home AI Workshop & offline Live Audio Copilot — right on your Windows PC, with zero monthly cloud bills and one calm visual AI Home Hub.*

- **Official Websites:** [mundomi.ru](https://mundomi.ru/) (RU) · [mundomi.app](https://mundomi.app/) (Global)
- **Official Releases Channel:** [github.com/Mundomi/releases](https://github.com/Mundomi/releases) *(distribution channel only — no source code; contains the sealed portable archive, `SHA256SUMS.txt`, and release notes)*
- **Support:** `support@mundomi.ru`

Stop paying $20–150/month for scattered cloud subscriptions — and skip complex setup, terminals, and juggling a dozen separate apps. Unpack one portable folder and work right on your Windows PC: a private offline assistant and live note-taker for work calls, lectures, and tech reviews (**Live Audio Copilot**, only with participant consent) alongside **Images, Composition, Video, Director, Music, Voiceover, Local Chat, and Autonomous Agents** (43 local models in **Settings → Components**). Network is **OFF** by default — you turn it **ON** yourself only to download models or run web search; no cloud account and no hidden telemetry.

> **7 interface languages built in:** English · Русский · Deutsch · Español · Português (Brasil) · 日本語 · Türkçe  
> Auto-detects from Windows, selectable on the very first screen, and switchable anytime in Settings (offline bundled fonts, zero CDN calls).

---

## Nine workspaces on the AI Home Hub

Every workspace shares one smart local GPU queue (`GpuCoordinator`) so heavy tasks never crash your video memory, and comes with a plain-language **"How it works"** guide, native Windows 10/11 completion notifications, and built-in local prompt polish:

1. **Live Audio Copilot (`Copilot · Live Call Helper`):** Private offline assistant and live note-taker for work calls, lectures, technical reviews, and meeting preparation *(use only with participant consent and in compliance with local recording laws)*. Captures PC audio in 1 click (native Windows WASAPI, or browser tab/window fallback) + optional microphone speaker separation, transcribes locally with Whisper, offers fast Local Assistant hints, supports reusable presets, stays Always-on-Top, and saves clean local Markdown notes.
2. **Images:** Create visuals from text, edit with reference photos, paint masks, replace backgrounds, and upscale 2×/4×.
3. **Composition:** Step-by-step multi-subject scene assembly combining characters, props, and sets.
4. **Video:** Turn ideas or photos into short videos, animate characters, and build audio-synced clips.
5. **Director:** Multi-scene video autopilot — plans the script, generates scenes, and assembles clips together with your Local Assistant.
6. **Music:** Compose complete songs with lyrics and vocals, background instrumentals, and sound effects — complete with a built-in library and waveform player.
7. **Voiceover & Audiobooks:** Clone a voice for narration and turn TXT, EPUB, FB2, or DOCX books into chaptered M4B audiobooks, MP3, or WAV with automatic Whisper quality checks.
8. **Local Chat & Assistant:** Fast built-in local text model for everyday writing, translation, study, coding, dropped file/audio analysis, and offline voice dictation.
9. **Autonomous Agents:** Coding and folder-task agents (OpenCode, Aider, DSH) sharing the same local GPU queue — with built-in self-protection so agents never modify the studio folder.

---

## Four fresh upgrades built into the studio

- **3-Round Deep Web Research (Chat & Agents, when you switch Network ON):** Runs 3 focused search rounds with fresh context per round and compiles a clean cited dossier — automatically gated with a clear tooltip on low-spec PCs so nothing freezes.
- **4-Layer Smart Context Compaction:** Long conversations and multi-step agent sessions gently fold older turns across 4 layers — keeping key decisions intact without restarting or reloading the model.
- **Drag & Drop PDF, Word, Excel, Code, or Audio straight into Chat:** Drop up to **3 files** at once — TXT/code (`<= 5 MB`), DOCX/XLSX (`<= 15 MB`), PDF (`<= 25 MB`), or Audio (`<= 50 MB`, transcribed locally by Whisper when your GPU is free).
- **Studio Disk Map + Safe Cache Cleaner + Pre-Download Traffic Light:** See at a glance where every gigabyte goes under **Settings → Files**, clear temporary caches safely without touching chats, models, or work, and check the **VRAM + Free Disk (`+8%` buffer) traffic light** *before* downloading any model.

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

The portable release archive contains the studio shell and setup wizard only — **zero third-party model weights are bundled**. Inside the studio you choose one of four presets (and can inspect disk usage or add/remove any model anytime):

| Preset | What it installs | Target GPU | Approx. disk space |
| --- | --- | --- | --- |
| **Minimal** | Studio runtimes + built-in local text model (+ ~1 GB Whisper for Copilot) | NVIDIA CUDA ≥ 6 GB VRAM (GTX/RTX) | ~20–26 GB |
| **Light** | Live Audio Copilot, Chat + one compact model per section (Image, Video, Music, Voiceover) | NVIDIA CUDA ≥ 6 GB VRAM (GTX/RTX) | ~32 GB compact preset *(exact live total + 8% margin shown before download)* |
| **Full** | Every standard supported model across all sections | NVIDIA CUDA 12–16+ GB VRAM (RTX) | ~580+ GB *(exact live total shown in setup)* |
| **Custom** | Pick or remove individual models manually | Your choice (NVIDIA CUDA ≥ 6 GB) | Depends on selection |

All downloads use adaptive fastest-mirror routing, resume cleanly after network drops, and verify SHA-256 checksums.

---

## Honest two-tier system requirements

- **OS:** Windows 10 / 11 (64-bit)
- **Entry tier — NVIDIA CUDA GPU (`>= 6 GB` VRAM — GTX/RTX, 6–8 GB class, `MIN_VRAM_GB = 6`):** Runs the **Light** preset — **Live Audio Copilot** (Whisper automatically runs on CPU so the local text model stays in VRAM; `2026-12-03` Light / Whisper-CPU software profile on Ryzen 7 9800X3D + RTX 5070 Ti with **`Gemma 4 A4B`**: warm CPU Whisper `6.43 s` for `9.76 s` speech at `1,124 MiB` VRAM + hint `2.03 s` at `125.6 tok/s`; physical 6–8 GB GPU timings are being measured in Wave 0 beta), **Local Chat & Assistant** (including file/audio drop & 4-layer compaction), and compact Image, Video, Music, and Voiceover models.
- **Flagship tier — NVIDIA CUDA GPU (`12–16+ GB` VRAM — RTX):** Unlocks heavy flagship image/video models, **Composition**, multi-scene **Director**, 3-round **Deep Web Research**, and GPU-accelerated Whisper. **Measured live (`2026-12-03`, Ryzen 7 9800X3D + 64 GB RAM + RTX 5070 Ti 16 GB + SATA HDD, default text model `Gemma 4 A4B`, Network OFF except Deep Research):** UI boot **`0.51 s`**, **`Gemma 4 A4B`** in-VRAM **`125 tok/s`** (`0.49 s` TTFT), Live Copilot (`9.76 s` speech): warm CUDA Whisper **`1.21 s`** (or co-resident CPU **`5.64 s`** alongside 15.6 GB `Gemma 4 A4B`, zero OOM) + hint **`0.34 s` TTFT / `2.12 s`** full, 3-round Deep Web Research **`37.87 s`** (`0.0 s` reloads, `3,277 -> 106` tok R1 fold), `FLUX.2 Klein 4B FP8` **`1.64 s`** warm VRAM (`19.62 s` OS-cache load+gen), `Wan 2.2 TI2V-5B` `3.38 s` clip `6m 02s` HDD (`8.6 GB` VRAM), `ACE-Step 1.5 Turbo` `30 s` WAV `2m 43s` HDD (`7.3 GB` VRAM).
- **RAM:** **16 GB minimum** (32–64 GB recommended for heavy models)
- **Storage:** **SSD strongly recommended** (HDD noticeably slows model loading)
- **Network:** Network is **OFF** by default — you turn it **ON** yourself only to download models or run optional manual Web Research; generation and Live Audio Copilot run locally offline.

---

## Quick overview in 7 languages

- **Русский:** **ИИ в каждый дом** — домашняя мастерская ИИ 9-в-1 прямо на вашем компьютере с Windows (`mundomi.ru` / `github.com/Mundomi/releases`): без сложной настройки, терминалов и десятка разрозненных программ — распаковали папку и работаете. **AI Home Hub**, 43 локальные модели, **Live Audio Copilot** (для созвонов, лекций и техразборов — только с согласия участников), **глубокий поиск в сети за 3 раунда**, **4-слойное автосжатие чата**, **перетаскивание PDF/Word/Excel/кода/аудио в Чат** (до 3 файлов + Whisper), **Карта диска со светофором VRAM/места до загрузки**, системные уведомления Windows 10/11 и самозащита папки студии в агентах. По умолчанию Сеть выключена — вы сами включаете её только для загрузки моделей или веб-поиска. Требования: **NVIDIA CUDA GPU от 6 ГБ VRAM (GTX/RTX)** для пресета Light (~32 ГБ) и **12–16+ ГБ VRAM (RTX)** для флагманов. Портативный архив + `SHA256SUMS.txt`; бесплатно до **2028-04-12** (далее базовый слой останется бесплатным, а Копайлот, Режиссёр, Композиция, часть агентов и часть флагманов перейдут на коммерческую лицензию).
- **Deutsch:** **KI für jedes Zuhause** — 9-in-1 lokale KI-Werkstatt direkt auf Ihrem Windows-PC (`mundomi.app` / `github.com/Mundomi/releases`): ohne komplizierte Einrichtung, Terminal-Befehle oder ein Dutzend einzelne Programme — Ordner entpacken und loslegen. **AI Home Hub**, 43 lokale Modelle, **Live Audio Copilot** (nur mit Einwilligung der Teilnehmenden), **3-Runden Deep Web Research**, **4-Stufen-Kontextkompression**, **Drag-&-Drop für PDF/Word/Excel/Code/Audio im Chat** (bis 3 Dateien + Whisper) sowie **Speicherkarte & VRAM-/Disk-Ampel**. Standardmäßig ist das Netzwerk AUS — Sie schalten es nur selbst ein, um Modelle zu laden oder im Web zu suchen. Hardware: **NVIDIA CUDA GPU ≥ 6 GB VRAM (GTX/RTX)** (Leicht ~32 GB) bis **12–16+ GB VRAM (RTX)**. Portables Archiv + `SHA256SUMS.txt`; kostenlos bis **2028-04-12** (danach bleibt die Basis kostenlos; Copilot, Regisseur, Komposition, erweiterte Agenten und ausgewählte Flaggschiff-Modelle wechseln zu einer kommerziellen Lizenz).
- **Español:** **IA en cada hogar** — taller doméstico de IA 9-en-1 directamente en tu PC con Windows (`mundomi.app` / `github.com/Mundomi/releases`): sin configuraciones complicadas, terminales ni una docena de programas sueltos — descomprimes una carpeta y trabajas. **AI Home Hub**, 43 modelos locales, **Live Audio Copilot** (solo con el consentimiento de los participantes), **Búsqueda Web Profunda en 3 rondas**, **autocompresión en 4 capas**, **arrastrar PDF/Word/Excel/código/audio al Chat** (hasta 3 archivos + Whisper) y **Mapa de disco + semáforo VRAM/espacio**. La Red está apagada por defecto — tú mismo la activas solo para descargar modelos o buscar en la web. Requisitos: **GPU NVIDIA CUDA ≥ 6 GB VRAM (GTX/RTX)** (Ligera ~32 GB) hasta **12–16+ GB VRAM (RTX)**. Archivo portátil + `SHA256SUMS.txt`; gratis hasta **2028-04-12** (después la base sigue gratis; Copilot, Director, Composición, agentes avanzados y modelos insignia seleccionados pasarán a una licencia comercial).
- **Português (Brasil):** **IA em cada casa** — oficina doméstica de IA 9-em-1 direto no seu PC com Windows (`mundomi.app` / `github.com/Mundomi/releases`): sem configuração complicada, terminais nem uma dúzia de programas espalhados — basta extrair uma pasta e trabalhar. **AI Home Hub**, 43 modelos locais, **Live Audio Copilot** (somente com o consentimento dos participantes), **Pesquisa Web Profunda em 3 rodadas**, **compactação em 4 camadas**, **arrastar PDF/Word/Excel/código/áudio no Chat** (até 3 arquivos + Whisper) e **Mapa de disco + semáforo de VRAM/espaço**. A Rede fica desligada por padrão — você mesmo a liga apenas para baixar modelos ou pesquisar na web. Requisitos: **GPU NVIDIA CUDA ≥ 6 GB VRAM (GTX/RTX)** (Leve ~32 GB) até **12–16+ GB VRAM (RTX)**. Arquivo portátil + `SHA256SUMS.txt`; grátis até **2028-04-12** (depois a base continua grátis; Copilot, Diretor, Composição, agentes avançados e modelos topo selecionados passam a uma licença comercial).
- **日本語:** **すべての家庭に、手元のAIを** — 複雑な初期設定やコマンド操作なしで、フォルダを展開すればすぐお使いの Windows PC で使い始められる 9-in-1 ローカル AI 工房（`mundomi.app` / `github.com/Mundomi/releases`）。**AI Home Hub**・43 種のローカルモデル・**通話コパイロット**（参加者の同意がある場合のみ使用）・**3 ラウンド深掘り Web 検索**・**4 層スマート圧縮**・**PDF/Word/Excel/コード/音声のチャットドロップ**（最大 3 件 + Whisper）・**ディスクマップ＆導入前 VRAM/空き容量信号**を搭載。初期状態でネットワークは OFF — モデルのダウンロードや Web 検索を行うときだけご自身で ON にできます。対応 GPU：**NVIDIA CUDA GPU（VRAM 6 GB 以上・GTX/RTX）**（軽量約 32 GB）から **12–16 GB 以上（RTX）**まで。ポータブルアーカイブ＋`SHA256SUMS.txt`、**2028-04-12** まで無料（以降は基本層無料、上位機能は商用ライセンスへ移行）。
- **Türkçe:** **Her eve yerel yapay zeka** — karmaşık kurulum, terminal komutları ve dağınık programlar olmadan tek klasörü çıkarıp doğrudan Windows bilgisayarınızda çalışabileceğiniz 9'u 1 arada yerel YZ atölyesi (`mundomi.app` / `github.com/Mundomi/releases`). **AI Home Hub**, 43 yerel model, **Live Audio Copilot** (yalnızca katılımcı rızasıyla), **3 Turlu Derin Web Araştırması**, **4 katmanlı bağlam sıkıştırma**, **Sohbete PDF/Word/Excel/kod/ses sürükleme** (3 dosyaya kadar + Whisper) ve **Disk Haritası + VRAM/alan trafik ışığı** içerir. Ağ varsayılan olarak KAPALIDIR — yalnızca model indirmek veya web araması için kendiniz AÇARSINIZ. Donanım: **NVIDIA CUDA GPU ≥ 6 GB VRAM (GTX/RTX)** (Hafif ~32 GB) ve **12–16+ GB VRAM (RTX)**. Taşınabilir arşiv + `SHA256SUMS.txt`; **2028-04-12** tarihine kadar ücretsiz (sonrasında temel katman ücretsiz kalır; Copilot, Yönetmen, Kompozisyon, gelişmiş ajanlar ve seçili amiral gemisi modeller ticari lisansa geçer).

---

## Free period (`2028-04-12`) & licences

- **Free evaluation period through `2028-04-12`:** The entire studio is completely free to use worldwide (for both personal and commercial/work use, subject to upstream model licences) through **`2028-04-12`** (signed into the build; paid checkout is not open yet).
- **After `2028-04-12`:** The base layer (**Local Text Chat**, compact models per section, **LTX 2.5**, and **Aider**) and non-commercial models remain free. **Live Audio Copilot, Director, Composition, advanced Agents, and remaining flagship models** will transition to a commercial licence under the published Stage 1 offer.
- **Licences, `BYO-Weights`, `Notice-and-Takedown` & privacy note:** Mundomi Home Ai Studio is **proprietary software (not open source)** distributed under its EULA (`LICENSE`, including the free evaluation period through `2028-04-12` and free base layer afterward). **Zero third-party model weights are bundled in the release archive (`BYO-Weights`)** — users download weights directly from upstream sources under their respective upstream licences archived in `Support/Licenses/`, listed in `THIRD-PARTY-NOTICES.md`, and viewable in the in-app **About** dialog (bundled fonts `Golos Text` and `Inter` are SIL OFL 1.1). Good-faith **`Notice-and-Takedown`** requests from upstream rights holders regarding catalog links or notices are handled promptly via `support@mundomi.ru`. First-run disclaimer consent is stored locally in encrypted `welcome-consent.dat`; licensing performs a read-only `HKLM MachineGuid`/SMBIOS read to derive a local device hash and stores a small per-user record under `HKEY_CURRENT_USER` (no drivers or services). With the **Network** switch **OFF**, the studio sends zero outbound traffic; with **Network** **ON**, it may fetch a static signed `studio-config.json` (no cookies or personal IDs) and, after `2028-04-12`, perform licence activation/trial checks. Mundomi runs locally without hidden telemetry while Network stays OFF, but is **not** an anonymizer (downloads and optional manual Web Research expose IP to upstream hosts; OS/drivers have their own behavior).
