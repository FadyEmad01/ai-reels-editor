# AI Video Editor

An AI-assisted vertical (`9:16`) video editing workspace built around **FFmpeg (`libass`)**, **faster-whisper**, **yt-dlp**, **Remotion**, and **HyperFrames**. Every reel follows an original style guide ([style.md](style.md)) — *Warm Editorial Tech* — with tight audio-verified jump cuts, word-by-word highlighted subtitles, disciplined motion graphics, and broadcast-safe loudness mastering.

---

## Before vs After (`raw/test_1.mp4` → `done/draft-v1.mp4`)

![Before vs After comparison](assets/before-after.jpg)

| Preview (Hook + Cutaway 01) |
| :---: |
| ![Animated preview of draft-v1](assets/preview.gif) |

| Metric | Raw (`raw/test_1.mp4`) | Edited (`done/draft-v1.mp4`) |
| --- | --- | --- |
| **Duration** | `238.54 s` (`3:58.5`) | **`68.08 s`** (`−71.5%` cut) |
| **Resolution / FPS** | `1080 × 1920`, `25 fps` | `1080 × 1920`, `25 fps` (`bt709`, High@L4.2) |
| **File Size** | `42.92 MB` | **`36.09 MB`** |
| **Integrated Loudness** | `-13.6 LUFS` | **`-13.9 LUFS`** (`style.md` target: `-14.0`) |
| **True Peak** | `+0.1 dBFS` *(clipping)* | **`-1.0 dBFS`** *(safe ceiling)* |
| **Loudness Range (LRA)** | `11.1 LU` | **`1.6 LU`** *(phone-speaker clarity)* |
| **Voice Speed** | `1.00×` | **`1.00×`** *(no speedup)* |
| **Edits Applied** | Uncut takes, pauses, slips, director notes | 36 audio-valley cut points (`-40.3` to `-56.6 dB`), kept last clean take, removed `"FX"` slip & meta notes |
| **Subtitles** | None | Word-by-word `Plus Jakarta Sans` Bold, `#FAFAF7` with active word in `#E8A838` |
| **Graphics** | None | 6 targeted *Warm Editorial Tech* overlays incl. 2 full-screen dark slate cutaways |

See [done/edit-notes.md](done/edit-notes.md) for the full EDL, cut timestamps, transcript corrections, and v2 ideas.

> **Want playable MP4 videos inside this README on GitHub?**  
> Raw/reference/rendered videos are excluded via `.gitignore` (total `~160 MB`, and `references/` contains third-party reels). To embed inline `<video>` players for free:
> 1. Open `README.md` on GitHub → click **Edit (pencil icon)**.
> 2. Drag and drop `raw/test_1.mp4` and `done/draft-v1.mp4` into the editor — GitHub uploads them and inserts direct playable links automatically.  
> *(Or, if you prefer storing your own MP4s in the repo, use [Git LFS](https://git-lfs.com/) for `raw/test_1.mp4` and `done/draft-v1.mp4`.)*

---

## Folder Structure

```text
.
├── raw/              # Uncut source footage (gitignored)
├── references/       # Style reference reels & optional music.mp3 (gitignored)
├── done/             # Exported drafts (gitignored) + edit-notes.md (tracked)
├── assets/           # Lightweight README preview image & GIF (tracked)
├── style.md          # Original editing style guide with exact numeric values
├── requirements.txt  # Python dependencies for .venv
├── .gitignore        # Excludes .venv, node_modules, temp files, and large media
└── README.md
```

---

## Prerequisites & Installation

Only official installers are used (`winget`, Homebrew, `npm`, `pip`).

- **Node.js `22+`** (verified on `v26.10.0`)
- **Python `3.14` or older** (verified on `3.14.11`)
- **FFmpeg with `libass`**

### 1. System Tools (FFmpeg, Node.js, Python)

**Windows (PowerShell):**
```powershell
winget install Gyan.FFmpeg
winget install OpenJS.NodeJS.LTS
winget install Python.Python.3.14
```

**macOS (Homebrew):**
```bash
brew install ffmpeg-full node python@3.14
# Add ffmpeg-full to PATH if needed:
export PATH="$(brew --prefix ffmpeg-full)/bin:$PATH"
```

### 2. Python Virtual Environment (`faster-whisper`, `av<19`, `yt-dlp`)

**Windows (PowerShell):**
```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

**macOS / Linux:**
```bash
python3.14 -m venv .venv
./.venv/bin/pip install -r requirements.txt
```

### 3. Node Video Frameworks (`Remotion` & `HyperFrames`)

```bash
npm install -g remotion @remotion/cli hyperframes
```

---

## Verify Your Setup

Run these checks to confirm all 5 tools work end to end:

```powershell
# 1. FFmpeg with libass support
ffmpeg -version
ffmpeg -filters | Select-String "subtitles|ass"

# 2. faster-whisper & av (<19)
.\.venv\Scripts\python.exe -c "import faster_whisper, av; print(faster_whisper.__version__, av.__version__)"

# 3. yt-dlp
.\.venv\Scripts\yt-dlp.exe --version

# 4. Remotion CLI
remotion --version

# 5. HyperFrames CLI + environment diagnostics
hyperframes --version
hyperframes doctor
```

*(On macOS/Linux, replace `.\.venv\Scripts\...` with `./.venv/bin/...` and `Select-String` with `grep -E "subtitles|ass"`.)*

---

## Editing Workflow

1. Drop raw footage into `raw/` (e.g., `raw/test_1.mp4`).
2. Drop reference reels into `references/` — and optionally a background track at `references/music.mp3` (ducked `-21` to `-25 dB` under voice automatically).
3. Define or tweak your visual, subtitle, pacing, and audio specs in [style.md](style.md).
4. Transcribe with `faster-whisper` (word-level timestamps), cut pauses/slips/bad takes verified against a `10 ms` RMS dB envelope (keeping breaths and trailing word endings), add targeted graphics only where they help, and master to **`-14.0 LUFS` / `-1.0 dBTP`**.
5. Export `1080 × 1920` drafts to `done/draft-v1.mp4` alongside `done/edit-notes.md`.

---

## Push This Repo to GitHub

```powershell
git init
git add .
git status   # confirm raw/*.mp4, references/*.mp4, done/*.mp4, and .venv/ are NOT staged
git commit -m "Add AI video editing style guide, README, and draft-v1 notes"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

---

## Tested Tool Versions

| Tool | Version |
| --- | --- |
| Node.js / npm | `v26.10.0` / `11.17.0` |
| Python | `3.14.11` (`.venv`) |
| FFmpeg (`libass`) | `9.0-full_build` (`libass API 0x1705000`) |
| `faster-whisper` | `1.2.1` (`av==18.1.1`) |
| `yt-dlp` | `2026.12.12` |
| Remotion (`@remotion/cli`) | `4.0.552` |
| HyperFrames | `0.10.80` |
