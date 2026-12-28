# Edit Notes — `draft-v1.mp4`

**Source:** [test_1.mp4](file:///d:/AI%20Editor/raw/test_1.mp4) (`1080×1920`, `25 fps`, H.264/AAC, `238.54 s` / `3:58.5`)  
**Style Guide:** [style.md](file:///d:/AI%20Editor/style.md) (*Warm Editorial Tech*)  
**Output:** [draft-v1.mp4](file:///d:/AI%20Editor/done/draft-v1.mp4) (`1080×1920`, `25 fps`, H.264 High@L4.2 `yuv420p` `bt709`, CRF `18`, AAC-LC `48 kHz` stereo `192 kbps`, `68.08 s`, `36.09 MB`)

---

## 1. Export & Audio Verification

| Check | Measured Value | Target (`style.md`) |
| --- | --- | --- |
| **Duration** | `68.08 s` (`1702` frames @ `25 fps`, down from `238.54 s` — **71.5%** cut) | `45–90 s` reel |
| **Effective Speech Pace** | `174.5 WPM` (`198` words, **zero voice speedup**) | Natural `1.00×` speed |
| **Integrated Loudness** | **`-13.9 LUFS`** | `-14.0 LUFS` (`±0.4`) |
| **True Peak** | **`-1.0 dBFS`** | `≤ -1.0 dBTP` |
| **Loudness Range (LRA)** | `1.6 LU` | Tight mobile clarity |
| **Background Music** | **None** (`references/music.mp3` was not found) | Drop in when ready |

- **Voice chain applied:** `80 Hz` HPF → `-2 dB @ 280 Hz` → `+2 dB @ 3.2 kHz` → `+1.5 dB` high shelf `@ 10 kHz` → `3:1` comp (`8 ms` atk / `90 ms` rel) → `loudnorm` + `-1.0 dB` true-peak limiter (`level=false`).
- **Cut-point safety:** All 36 segment boundaries verified against a `10 ms` RMS dB envelope — every single cut lands inside a quiet valley between **`-40.3 dB` and `-56.6 dB`**, sliced sample-accurately (`48 kHz` PCM) with `18 ms` cosine fade-in / `22 ms` fade-out.
- **Note on SFX:** Subtle procedural SFX (`pop`, `tick`, `whoosh`, `thud`, `-17` to `-21 dBFS`) were synthesized cleanly to cue graphic reveals. Replace with your own SFX pack in v2 if preferred.
- **Bug caught & fixed during QA:** Initial FFmpeg `-ss` + `afade=t=out` clipped audio tails after seek timestamps, and default `alimiter` makeup pushed loudness to `-13.0 LUFS / 0.0 dBFS`. Both were fixed (`numpy` sample slicing + `alimiter=level=false`) and re-verified by ear and `ebur128`.

---

## 2. Kept Segments (Exact Timeline & EDL)

| Seg | Out Time | Raw In → Out | Dur | Mode / Scale | Spoken Line (Verified by Ear) |
| --- | --- | --- | --- | --- | --- |
| `s01` | `0.00–3.96` | `1.44–5.42` | `3.98s` | A-roll (`1.00× → 1.12×` @ `1.38s`) | *"This is what it looks like to edit a ₹21,000 real estate video."* |
| `s02` | `3.96–7.36` | `28.31–31.68` | `3.37s` | A-roll (`1.00×`) | *"Client wanted a clean 30 to 45 seconds edit."* |
| `s03` | `7.36–10.24` | `32.09–34.98` | `2.89s` | **Dark Cutaway 01** | *"What I got? 160 GB of footage."* |
| `s04` | `10.24–12.52` | `36.18–38.45` | `2.27s` | A-roll (`1.00×`) | *"Downloads failed, files got corrupt."* |
| `s05` | `12.52–16.24` | `61.74–65.45` | `3.71s` | A-roll (`1.14×`) | *"I hadn't even opened Premiere Pro yet and I already needed therapy."* *(Take 3)* |
| `s06` | `16.24–21.36` | `78.23–83.36` | `5.13s` | A-roll (`1.00×`) | *"I started assembly and then realized that half of the files got corrupt during download."* |
| `s07` | `21.36–26.72` | `90.55–95.90` | `5.35s` | A-roll (`1.08×`) | *"Spent around 45 minutes finding the perfect music track, sent it to client for approval immediately"* |
| `s08` | `26.72–28.96` | `96.56–98.80` | `2.24s` | A-roll (`1.16×`) | *"because I refused to change it later."* |
| `s09` | `28.96–31.60` | `109.72–112.38` | `2.66s` | A-roll (`1.00×`) | *"All the clips were handheld and very shaky."* |
| `s10` | `31.60–35.60` | `116.95–120.96` | `4.01s` | A-roll (`1.08×`) | *"Once all the chaos was under control, I quickly completed the rough edit,"* |
| `s11` | `35.60–38.00` | `122.38–124.76` | `2.38s` | **Dark Cutaway 02** | *"added speed ramps, smooth transitions"* |
| `s12` | `38.00–39.36` | `126.74–128.08` | `1.34s` | **Dark Cutaway 02** | *"and a few SFX."* *(Slip removed)* |
| `s13` | `39.36–47.88` | `137.88–146.40` | `8.52s` | A-roll (`1.00× → 1.10×` @ `4.14s`) | *"Then came color correction and grading to give the footage a premium cinematic look. I even added a 3D tracked title as a bonus just to leave a good impression."* *(Take 2; kept `0.31 s` breath between sentences)* |
| `s14` | `47.88–50.72` | `164.98–167.82` | `2.84s` | A-roll (`1.00×`) | *"But in the end, I started doubting the entire edit."* *(Take 2)* |
| `s15` | `50.72–53.52` | `171.08–173.88` | `2.80s` | A-roll (`1.12×`) | *"I was genuinely unsure if the client would like it."* |
| `s16` | `53.52–57.60` | `184.67–188.76` | `4.09s` | A-roll (`1.00×`) | *"Still, without overthinking more, I sent the final version to client for approval."* |
| `s17` | `57.60–62.80` | `191.79–197.00` | `5.21s` | A-roll (`1.10×`) | *"And to my surprise, the client left a 5-star review and also came back for more future projects."* |
| `s18` | `62.80–68.08` | `216.82–222.10` | `5.28s` | A-roll (`1.00× → 1.08×` @ `2.95s`) | *"If you want to see the full step-by-step breakdown, comment the word 'video' and I'll send it to you."* *(Take 2 IG CTA)* |

---

## 3. Cut Material (Retakes, Slips, Director Notes & Dead Air)

| Raw Timestamp | Reason | What Was Cut |
| --- | --- | --- |
| `0.00–1.44` | Pre-speech dead air | Removed so hook starts on frame `0.00 s`. |
| `13.99–21.73` | Director note | *"Most of it will be voiceover because we will create it like the other YouTube video summary..."* |
| `54.28–60.93` | Bad takes 1 & 2 | Stumble (`"and I still... already needed therapy"`) + false start (`"I hadn't even open-"`). |
| `89.71–90.10` | False start (by ear) | `"Spent..."` restart right before clean Take 2. |
| `124.76–126.74` | Slip + pause | `"and a few FX"` slip + `1.0 s` pause — spliced cleanly in the `-42.9 dB` valley after `"transitions"` into `"and a few SFX"`. |
| `133.76–137.16` | Incomplete take 1 | `"to give the footage a premium-"` (kept Take 2 `"premium cinematic look"`). |
| `159.13–162.55` | Superseded take 1 | `"doubting the entire process"` (kept Take 2 `"entire edit"`). |
| `169.74–170.90` | False start (by ear) | `"I was genuinely-"` restart before clean line. |
| `181.34–184.27` | False start (by ear) | `"Still, without overthinking more, I sent the final version-"` restart. |
| `203.10–210.05` | Director note | *"I'll do two different lines, one for Instagram here and one for YouTube."* |
| `213.79–216.21` | Restart take 1 | First attempt at Instagram CTA. |
| `227.93–236.45` | Alt platform CTA | YouTube Shorts CTA (*"You can check out the complete video below."*) — kept out of the Reels master; **ready to swap in** for a YouTube Shorts export. |

---

## 4. Word-by-Word Subtitles & Transcript Fixes

- Rendered via FFmpeg `libass` with **static bold `Plus Jakarta Sans`** (`Fontsize: 54`, `Spacing: -1.0`, Off-White `#FAFAF7`, **active spoken word in Amber-Gold `#E8A838`**, outline `2.0`, soft drop shadow `2.8`, no pill box, `2–4` words per cue).
- **Whisper transcription corrections made after listening by ear:**
  - `"error 21,000 rupees"` → **`"edit a ₹21,000"`**
  - `"handled"` → **`"handheld"`**
  - `"3D track title"` → **`"3D tracked title"`**
  - `"come in the word video"` → **`"comment the word 'video'"`**
  - `"sfx"` → **`"SFX"`**
- **Framing adjustment from `style.md` default:** Because your head reaches `y ≈ 200 px` and the dark desk occupies the clean lower third (`y ≈ 1380–1920 px`), A-roll subtitles sit at **`MarginV: 440`** (baseline `y ≈ 1480 px`) — ultra-high contrast on the dark table, zero collision with hands/mic, and safely above Reels bottom UI (`1540 px`). Hook subtitles are suppressed during `s01` (`0.00–3.96 s`) so the hook typography is the single clean focal point.

---

## 5. Targeted Graphics (6 Total — Only Where They Help)

All rendered at `1080×1920` via headless Chrome using exact `style.md` fonts (`Plus Jakarta Sans`, `Instrument Serif` Italic, `JetBrains Mono`) and palette (`#F4EFE6`, `#DFD7C8`, `#0E1116`, `#1C2129`, `#E8A838`, `#2F6F6D`, `#D65A4F`):

1. **`0.00–3.96 s` (`s01`):** Lower-desk hook typography — `what it looks like to edit a` **`₹21,000`** *`real estate video`*.
2. **`7.36–10.24 s` (`s03`):** **Full-screen Dark Slate Cutaway 01** (`01 · Brief vs Reality`) — `30–45 sec edit` vs **`160 GB`** Warm Ivory dot-grid comparison card.
3. **`21.71–24.81 s` (`s07`):** Top-left safe-zone Warm Ivory pill — `♪ TRACK HUNT · 45 min`.
4. **`35.60–39.36 s` (`s11–s12`):** **Full-screen Dark Slate Cutaway 02** (`02 · The Polish`) — progressive 3-item checklist checking off **live on exact spoken words**: `Speed ramps` → `Smooth transitions` → `Sound design (SFX)`.
5. **`59.46–62.72 s` (`s17`):** Compact Warm Ivory dot-grid outcome badge — `03 · OUTCOME · ★★★★★ · 5-star review + repeat client projects`.
6. **`66.38–68.03 s` (`s18`):** Sleek Amber-Gold bordered pill — `COMMENT "video"`.

*(Graphics avoided covering your face/eyes; tall upper cards from `style.md` were replaced with full-screen dark cutaways and compact desk/corner badges tailored to your tight studio framing.)*

---

## 6. Ideas for `draft-v2` (If You Want to Push Further)

1. **Add music:** Drop a track into `references/music.mp3` and I'll duck it `-22 to -25 dB` under voice with a `-2.5 dB` EQ carve at `1–3.5 kHz`.
2. **Real B-roll / screen-rec inserts:** Drop short clips (e.g., Premiere timeline, corrupt-file dialog, 3D tracked title clip) over `s05`, `s06`, and `s13` to break up the talking-head stretches even more.
3. **Minor visual polish:** Slightly tighten letter-spacing/gap between `sec` and `edit` on the `30–45 sec edit` card in Cutaway 01, and swap `s18` to the YouTube Shorts CTA (`227.9–236.5 s` in raw) if you want a matching Shorts export.
