# Editing Style Guide — *Warm Editorial Tech* (Original)

> Distilled from quantitative measurements (`ffprobe`, `ffmpeg`, `faster-whisper`) plus frame-by-frame visual and audio review of the 5 reels in [references/](file:///d:/AI%20Editor/references). Inspired by their rhythm, clarity, and editorial-technical craft — **not** a copy of any creator's shots, text, logos, templates, or brand elements.

---

## 1. Canvas & Export Specs

| Property | Exact Value | Notes |
| --- | --- | --- |
| **Resolution** | `1080 × 1920` px (`9:16`) | All references were `720 × 1280` social downloads; master in full `1080p`. |
| **Frame Rate** | `30 fps` (or `25 fps` to match native raw) | Use `30 fps` for graphics-heavy reels; keep `25 fps` when raw is 25 fps with minimal motion graphics to avoid frame-duplication judder. |
| **Video Codec** | H.264 (`libx264`), `yuv420p`, `High@L4.2` | CRF `18` (master in `done/`), preset `slow` (or `medium` for fast drafts). |
| **Color Space** | `bt709`, TV range | Explicitly tag `-color_primaries bt709 -color_trc bt709 -colorspace bt709`. |
| **Audio Codec** | AAC-LC, `48 kHz`, stereo, `192 kbps` | Normalize to targets in §9. |
| **Platform Safe Zones** | Top: `0–150 px` (`7.8%`) · Bottom: `1540–1920 px` (`80.2–100%`) · Right: `940–1080 px` (`87–100%`) | Keep all captions, chapter headers, and card text strictly inside `x: 72–940 px`, `y: 160–1520 px`. |

---

## 2. Pacing & Shot Length

What worked in the references: **fast visual beats without frantic chaos.** Even when the camera doesn't cut (Ref 5 had `0` hard camera cuts), a graphic/card state updates every `1.5–2.2 s`.

### Standard Reel (`45–90 s`)
| Metric | Target Value | Hard Bounds |
| --- | --- | --- |
| **Visual Beat Interval** (any cut, punch-in, B-roll swap, or card state change) | **`1.4 s`** (`~43 beats/min`) | `0.9 s` min – `2.4 s` max |
| **Hard Camera / Scene Cut** (A-roll ↔ B-roll ↔ dark cutaway) | **`2.2–2.8 s`** median (`~22–26 cuts/min`) | Never sit on an unchanged A-roll frame longer than `3.5 s` without a zoom step or graphic update |
| **Full-Screen Cutaway Hold** (dark canvas / diagram / screen record) | **`2.5–4.5 s`** | Break longer explanations into progressive reveals every `1.2–1.8 s` |
| **A-roll Punch-In Scale Steps** | `1.00×` (wide) → `1.12×` (medium) → `1.22×` (tight) | Re-center vertically so eyes stay at `y ≈ 38%` (`730 px`) on every step |
| **Attention Reset** | Every **`10–14 s`** | Flip between warm A-roll and a contrasting visual mode (dark slate cutaway, full-frame card, or B-roll) |

### Deep-Dive Explainer (`90–180 s`)
| Metric | Target Value | Hard Bounds |
| --- | --- | --- |
| **Visual Beat Interval** | **`2.2–2.8 s`** (`~22–27 beats/min`) | `1.5 s` min – `3.8 s` max |
| **Chapter / Section Length** | **`14–22 s`** per numbered point | Give each point a crisp headline card on entry + 1 concrete visual example |

---

## 3. Pause Cuts & Speech Rhythm

Across all 5 references, dead air is essentially **zero**: 4 of 5 reels had `0` silences below `-32 dB` lasting `≥ 0.20 s`, and speech started at **`0.00 s`**.

| Parameter | Exact Value |
| --- | --- |
| **First-Word Onset** | **`0.00 s`–`0.05 s`** (frame 0–1; cut all pre-speech breath/lead-in) |
| **Silence Detection Threshold** | **`-34 dB`** (relative to mastered voice) or **`-30 dB` RMS** on raw noisy mic |
| **Minimum Silence to Cut** | **`0.18 s`** (cut any gap `≥ 180 ms` inside sentences, `≥ 260 ms` between sentences) |
| **Keep Padding Around Speech** | **`35 ms` pre-roll / `50 ms` post-roll** (prevents clipped plosives & harsh tails) |
| **Audio Crossfade at Cuts** | **`18–25 ms`** equal-power (`afade` / J-cut overlap) so no pops or clicks survive |
| **Intentional Beat Pause** | **`0.22–0.32 s`** allowed **only** right before a reveal or punchline (max 2–3 per reel) |
| **Target Speech Cadence** | **`195–225 WPM`** effective (tight, clear, authoritative — sits right between the calmer `181–188 WPM` explainers and the `254–259 WPM` rapid reels) |
| **Ending Tail** | **`0.15 s`** post-last-word video hold; quick `0.25 s` music swell/cut or `0.6 s` fade |

---

## 4. The First 3 Seconds (Hook Formula)

Every reference launches with spoken tension at `0.00 s`, builds typography progressively, and delivers a visual state shift before `2.6 s`.

| Timestamp | Visual Layer | Audio Layer |
| --- | --- | --- |
| **`0.00 s`** (Frame 0) | Subject framed cleanly at `1.00×` (or `1.05×`), crisp eye contact. **First chunk of hook headline appears immediately** (`1–3` words, zero fade-in delay). | First spoken word hits immediately (`0.00–0.05 s`). Music bed starts **subtle** (`-24 dB` to `-26 dB` under voice) or enters cleanly at `0.4 s`. |
| **`0.00–1.50 s`** | Progressive **2-beat headline build** in upper negative space (`y: 220–420 px`): small tight-tracked sans setup line → **1 hero emphasis word in italic serif, Amber-Gold `#E8A838`**. Optional clean prop/context mini-card enters below chin at `y: 1120–1420 px`. | Crisp micro `pop` / `tick` SFX (`-18 dB` peak) synced to the hero word landing. |
| **`1.60–2.60 s`** | **Mandatory pattern interrupt:** punch-in (`1.00× → 1.15×`), hard cut to contrasting B-roll/screen demo, **or** morph the preview card state (e.g., before → after / problem → result). | Short soft `whoosh` or low `thud` (`-16 dB`, `140–220 ms`) leading into the shift by `2 frames` (`66 ms`). |
| **`2.60–3.00 s`** | Clear hook text exits smoothly (`150 ms` fade + `-12 px` lift), handing off straight to standard subtitles and the first numbered point or premise. | Music groove settles into full pocket (still ducked under voice). |

**Rule:** Never put a channel intro, logo sting, or "hey guys" inside the first 5 seconds.

---

## 5. Subtitles (Word-Level, Restrained Editorial)

Inspired by the clean, legible, non-spammy look shared across Refs 2–5 — **small-to-medium, crisp, minimal words, centered in the lower-mid eye-line**, never giant neon boxes.

### Exact Design Spec (`1080 × 1920`)
| Property | Exact Value |
| --- | --- |
| **Font Family** | `Plus Jakarta Sans` Bold (`700`) or `Inter` SemiBold (`600`) |
| **Font Size** | **`52 px`** (`ASS` equivalent at `PlayResY=1920`: `Fontsize: 56`–`58`, verify visual cap-height `~37 px`) |
| **Letter Spacing** | **`-0.03em`** (`≈ -1.6 px`; in ASS: `Spacing: -1.5`) |
| **Case** | **Sentence / lowercase** (natural reading flow; uppercase only for acronyms or 1-word hook slams) |
| **Words Per Line / Chunk** | **`2–4 words`** max per cue (max **`22 characters`** per line, single line preferred; 2nd line only if phrase integrity requires it) |
| **Vertical Position** | **Talking-head A-roll:** center baseline at **`y = 1152 px` (`60%` down)** (`ASS Alignment: 2`, `MarginV: 740`) — sits over lower chest/desk, clear of face & far above bottom UI. **When a bottom prop/UI card is visible:** shift cleanly to **`y = 1380 px` (`72%`, `MarginV: 515`)** or hide behind/above card with `≥ 24 px` gap. **Full-screen dark cutaway:** **`y = 1420 px` (`74%`, `MarginV: 475`)**. |
| **Horizontal Margins** | `MarginL: 100`, `MarginR: 100` (max text width `880 px`) |
| **Default Text Color** | Off-White **`#FAFAF7`** (`ASS: &H00F7FAFA&`) |
| **Active / Key Word Highlight** | Warm Amber-Gold **`#E8A838`** (`ASS: &H0038A8E8&`) — highlight **only** the current spoken word or **1 emphasized noun/verb per clause** (never every word flashing wildly) |
| **Readability Treatment** | **No background pill box.** Thin crisp dark outline **`1.5 px`** (`#0E1116` at 80% opacity, `ASS: &H3316110E&`) + soft drop shadow **`y: +3 px`, blur `10 px`** (`#000000` at `55%` opacity; ASS: `Outline: 1.8`, `Shadow: 2.5`) |
| **Cue Animation** | **In:** `90 ms` (`3 frames`) ease-out opacity `0→100%` + `y: +8 px → 0` (subtle upward settle). **Active word pop:** optional subtle scale `1.00 → 1.05` (`80 ms`) in Remotion/HyperFrames. **Out:** hard cut cleanly on next phrase (no slow fade overlap). |
| **Lead/Lag Timing** | Cue starts **`20 ms` early** relative to first word onset; ends at last word end (`+60 ms` hold if followed by a gap `< 0.25 s`). |

### Ready-to-Use ASS Style Line (`PlayResX=1080`, `PlayResY=1920`)
```ass
Style: Main,Plus Jakarta Sans,56,&H00F7FAFA,&H0038A8E8,&H3316110E,&H8C000000,-1,0,0,0,100,100,-1.5,0,1,1.8,2.5,2,100,100,740,1
Style: Cutaway,Plus Jakarta Sans,56,&H00F7FAFA,&H0038A8E8,&H3316110E,&H8C000000,-1,0,0,0,100,100,-1.5,0,1,1.8,2.5,2,100,100,475,1
```

---

## 6. Colors & Color Grading

Designed specifically as an **original palette** that harmonizes with warm dark-wood studio lighting (`raw/test_1.mp4`) while delivering crisp editorial contrast.

### Signature Palette
| Role | Hex | RGB | Usage |
| --- | --- | --- | --- |
| **Warm Ivory Paper** | `#F4EFE6` | `244, 239, 230` | Upper floating diagram/note cards, light canvas backgrounds |
| **Paper Grid Line** | `#DFD7C8` | `223, 215, 200` | Subtle `28 px` dot-grid / ruled lines inside light cards (`1 px`, `60%` opacity) |
| **Obsidian Slate** | `#0E1116` | `14, 17, 22` | Full-screen dark motion cutaways, primary ink on ivory cards |
| **Warm Graphite** | `#1C2129` | `28, 33, 41` | Elevated panels/cards on dark cutaways (`1 px` border `#2E3642`) |
| **Crisp Off-White** | `#FAFAF7` | `250, 250, 247` | Subtitles, chapter headers on video/dark canvas |
| **Amber-Gold (Primary Accent)** | `#E8A838` | `232, 168, 56` | Active subtitle word, key metric callout, italic serif hook word, active diagram node |
| **Deep Sage Teal (Secondary Accent)** | `#2F6F6D` | `47, 111, 109` | Step badges, arrows, comparison bars, secondary positive highlight |
| **Muted Coral (Alert / Negative)** | `#D65A4F` | `214, 90, 79` | Rare contrast marker only (e.g., "don't do this", error/bottleneck bar) |
| **Muted Ink / Metadata** | `#7A7368` | `122, 115, 104` | Tiny mono labels (`01 /`), timestamps, subtle captions inside cards |

### Baseline Footage Grade (FFmpeg Starting Point for Warm Dark-Wood A-Roll)
Goal: clean, rich warm-neutral filmic tone — natural skin tones, lifted slightly from crushed blacks, crisp detail without artificial orange/teal extremes.
```text
eq=contrast=1.06:brightness=0.01:saturation=1.05:gamma=1.02,
colorbalance=rs=-0.015:gs=-0.005:bs=0.020:rm=0.015:gm=0.005:bm=-0.010:rh=0.020:gh=0.010:bh=-0.015,
unsharp=5:5:0.35:5:5:0.0
```
- **Target Exposure:** Mean face luma `145–175` (8-bit); overall frame mean luma `85–115` on dark studio A-roll (never crush studio blacks below `12` — keep wood texture visible).
- **Target Saturation:** `0.28–0.42` mean HSV saturation (restrained and natural, matching the editorial look).

---

## 7. Graphics & Motion System (Remotion / HyperFrames)

Four reusable, **original** building blocks so reels feel cohesive without repeating the same template:

### A. Typography Pairing
- **UI / Body / Subtitles:** `Plus Jakarta Sans` (weights `500`, `600`, `700`), tracking `-0.03em`.
- **Editorial Emphasis (1–2 words max per title):** `Instrument Serif` **Italic** (`400`, tracking `0.00em`, scale `+10%` relative to neighboring sans word).
- **Indices / Numbers / Code:** `JetBrains Mono` (`500`, tracking `+0.06em`, uppercase `18–22 px` on ivory cards).

### B. Floating Upper Card (over A-Roll)
- **Bounds:** `x: 72 px` to `1008 px` (`width: 936 px`), `y: 165 px` to `645 px` (max height `480 px`, keeping head/eyes completely clear!).
- **Surface:** `#F4EFE6` Warm Ivory, corner radius **`20 px`**, `1 px` border `#D5CCB9`, soft shadow `0 18px 42px rgba(0,0,0,0.32)`.
- **Texture:** Subtle `28 px` **dot-grid** (`#DFD7C8`, `1.5 px` radius dots — distinct from graph-paper squares).
- **Header Bar:** Left `JetBrains Mono` `01 · TOPIC` in `#7A7368`; right minimal pill or step dots (`● ○ ○`) in `#2F6F6D` / `#DFD7C8` (no fake telemetry/timecodes).
- **Card Content:** Max **1 headline + 1 simple diagram/list (≤ 3 items)** — clean `2 px` stroke lines, rounded badges, generous `40 px` padding.

### C. Full-Screen Dark Cutaway Canvas
- **Background:** Radial gradient `#181D25` (center) → `#0E1116` (edges), subtle `3%` monochrome film grain so it feels organic, not flat digital black.
- **Layout:** Title anchored at `y: 230 px` (`64 px` bold sans + italic serif key word in `#E8A838`). Main animated diagram/comparison centered at `y: 440–1260 px`. Subtitles sit clean at `y: 1420 px`.
- **Use for:** Any conceptual explanation, side-by-side comparison, workflow graph, or number breakdown lasting `2.5–4.5 s`.

### D. Persistent Chapter Marker (Optional for 3+ point reels)
- Anchored top-left safe zone (`x: 72 px`, `y: 195 px`) or upper-center (`y: 260 px`) when no card is open.
- Format: small `JetBrains Mono` pill `02` (`#E8A838` fill, `#0E1116` text, `radius: 6 px`) + crisp `Plus Jakarta Sans` `40 px` title in `#FAFAF7` with soft shadow.

### Motion Easing & Springs
- **Standard Enter (cards, labels):** `cubic-bezier(0.22, 1, 0.36, 1)` over **`280–360 ms`** (`y: +22 px → 0`, `scale: 0.96 → 1.00`, `opacity: 0 → 1`).
- **Diagram Connector Draw:** stroke-dashoffset over **`320–450 ms`**, staggered **`90 ms`** per node.
- **Snappy Exit:** `cubic-bezier(0.4, 0, 1, 1)` over **`180 ms`** (`opacity: 1 → 0`, `y: 0 → -12 px`).
- **Micro Pop (badges, highlights):** spring `{ stiffness: 420, damping: 28, mass: 0.7 }`.

---

## 8. Transitions

Keep transitions **invisible and disciplined** — never cheesy spins, glitches, or 3D page turns.

| Transition Type | Duration | When to Use |
| --- | --- | --- |
| **Hard Cut** | `0 frames` | **~80%** of all cuts (A-roll jump cuts, B-roll swaps, punch-ins). |
| **J-Cut / L-Cut (audio lead)** | **`120–200 ms`** (`4–6 frames`) | Leading into a new section or dark cutaway so audio pulls the eye smoothly. |
| **Smooth Scale Push (A-roll)** | `0 frames` (cut) or `220 ms` ease-out | Punching in on emphasis words (`1.00× → 1.12×`). |
| **Card Slide + Fade** | **`280 ms` in / `180 ms` out** | Floating ivory cards entering/exiting over A-roll. |
| **Quick Cross-Dissolve** | **`120–160 ms`** (`4–5 frames`) | **Only** when bridging two visually similar angles or fading out a full-screen cutaway back to A-roll. |
| **Subtle Directional Wipe / Blur Whip** | **`140–180 ms`** | Max **1–2× per reel** on a major chapter shift or big reveal. |

---

## 9. Music, SFX & Audio Mixing

All 5 references hit an extraordinarily tight master loudness band: **`-14.1` to `-14.5 LUFS`**.

### Master Loudness & Dynamics
| Metric | Exact Target |
| --- | --- |
| **Integrated Loudness** | **`-14.0 LUFS`** (`±0.4 LU`) |
| **True Peak Ceiling** | **`-1.0 dBTP`** (safer than Ref 4's `+2.1 dBFS` clipping!) |
| **Loudness Range (LRA)** | **`2.0–4.5 LU`** (consistent phone-speaker clarity) |

### Voice Chain (Starting Values)
1. **High-Pass Filter:** `80 Hz`, 12 dB/oct (kills desk rumble & mic bumps).
2. **Subtractive Cleanup:** Gentle `-2 dB` cut around `250–320 Hz` (removes boxiness if needed).
3. **Presence Boost:** `+2.0 dB` broad bell at `3.2 kHz` (`Q = 1.2`) + `+1.5 dB` high shelf at `10 kHz` (crisp mobile intelligibility).
4. **Compression:** Ratio `3:1`, attack `8 ms`, release `90 ms`, aiming for `3–5 dB` gain reduction on peaks.
5. **De-Esser:** Light reduction around `6.5–8 kHz` if sibilant.
6. **Voice Target Level:** Peaks `-3 dB` to `-6 dB`; spoken RMS around **`-14 dB`**.

### Music Bed
- **Genre / Feel:** Clean minimal electronic pulse, warm modern lo-fi groove, or understated plucked synth beat — **no distracting vocals**, no dramatic trailer brass.
- **Tempo:** **`96–118 BPM`** (forward momentum without rushing speech).
- **Level Under Voice (Sidechain Ducked):** **`-21 dB` to `-25 dB` relative to voice** (roughly **`-35` to `-39 LUFS`** bed — audible enough to eliminate dead air and give groove, quiet enough that every consonant cuts through effortlessly on phone speakers).
- **Music Swell (no-speech moments / outro):** Raise `+5 dB` during `0.3 s` transitions or end tail; attack `60 ms`, release `280 ms` sidechain ducking keyed by voice.
- **Gentle EQ Carving on Music:** **`-2.5 dB`** wide dip at `1–3.5 kHz` (`Q = 0.8`) so the music wraps *around* the voice instead of fighting it.

### Sound Effects (Tactile & Subtle — Less Is More)
| Cue | Sound Character | Level (Peak) | Timing |
| --- | --- | --- | --- |
| **Hook / Hero Word** | Short clean soft pop / woodblock click (`40–70 ms`) | `-18 dBFS` | Exact frame word lands |
| **Card Enter / Chapter Shift** | Airy soft whoosh (`140–220 ms`, band-passed) | `-16 dBFS` | Starts `2 frames` (`66 ms`) before visual peak |
| **List Item / Node Reveal** | Crisp UI tick / muted marimba blip (`50–90 ms`) | `-20 dBFS` | Exact frame item appears |
| **Dark Cutaway Switch** | Low warm sub-thud + soft click (`180 ms`) | `-15 dBFS` | On hard cut frame |
| **Limit** | Max **`1` SFX every `1.5–2.0 s`** | — | Skip SFX if two cues collide; silence around SFX keeps them premium |

---

## 10. Originality Guardrails & Reference Map

| Inspired By (Abstract Technique Only) | Explicitly Excluded (Never Copy) |
| --- | --- |
| Ref 1: Tight pause cuts, upbeat groove + chapter SFX, screen-record framing on textured background, light/contrast/color discipline | No mint graph paper + hot-pink marker headings, no math-equation head overlay, no yellow italic branding or catchphrases |
| Ref 2: Editorial serif/sans contrast in hook, airy dry voice + minimal lo-fi bed, clean lowercase mid-lower subtitles, A/B-roll ping-pong | No exact kinetic word placement, no lavender UI aesthetic, no site/jar metaphors or layout |
| Ref 3: Persistent numbered chapter marker, fast location/angle pacing, crisp bubble/tick cues, 180–200 WPM calm authority, pastel-free clarity | No pastel 3D cubes/chips, no top-right rainbow checklist card, no smartwatch LCD overlay, no exact white+butter yellow hook layout |
| Ref 4: Warm explanatory depth on longer reels, structured numbered progression (`1..N`), clear spoken transitions between concepts | No collage eye/camera backdrop, no tilted blog screenshots, no condensed yellow chapter typography |
| Ref 5: Single-location viability using upper-frame blueprint cards + alternating dark full-screen diagram cutaways to reset attention | No ransom-note cutout title letters, no `T+06.7S` green corner card, no exact blue torus-knot 3D scene or terminal pop-up style |

---

*Next step: confirm or tweak any exact values above (especially palette accents, subtitle position, WPM/pacing speed, or music vibe) before we cut [test_1.mp4](file:///d:/AI%20Editor/raw/test_1.mp4) in this style.*
