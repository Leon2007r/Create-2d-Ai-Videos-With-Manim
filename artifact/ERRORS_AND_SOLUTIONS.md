# ERRORS AND SOLUTIONS — Run Logbook — Z.ai

**Project:** "The Bridge That Clapped" — Level-3, 2D animated short (MP4)
**Target output:** 1080x1920 (9:16 vertical), 30 fps, exactly 2100 frames = 70.0 s
**Purpose of this file:** single source of truth for every error hit in this project and the fix that worked.
**Rules for the NEXT RUN:**
1. Read this file end to end BEFORE pipeline step 1.
2. Append every new error you hit, using the entry template in section 7. Never delete old entries — mark them Resolved.
3. Keep the updated copy of this file in `download/` alongside the other deliverables.
4. This file is the error log; the plan and running notes live in AI-Notes. Update both.

**Created:** 2026-12-10 — after Run A (narration script docx, completed) and before Run B (video pipeline, not yet started).
**Related files:** AI-Notes (to be created), SCRIPT.md / STORYBOARD.md / SHOT_LIST.md / SOURCES.md (pipeline step 2), bridge-that-clapped-script.docx (narration source, already delivered).

---

## 0. How to use this file

| Marker | Meaning |
|---|---|
| E-XXX | Error that actually occurred in a previous run, with the fix that was applied |
| W-XXX | Warning that was judged by-design and accepted |
| F-XXX | Open fact/blocker still unresolved at handoff |
| A-XXX | Anticipated error for the video pipeline, with a pre-decided fix — preventive, NOT yet hit |

Entry lifecycle: Open -> Resolved (fix verified by a probe/command output) or Closed as by-design.

---

## 1. Hard project constants (never violate)

| Constant | Value | Why it matters |
|---|---|---|
| Frame count | exactly 2100 | 2100 / 30 = 70.0 s; user spec |
| Frame rate | 30 fps, CFR | user spec |
| Resolution | 1080x1920 | vertical 9:16 |
| Narration | 226 words, 11 beats | delivered in bridge-that-clapped-script.docx |
| Music engine | Sonic Pi spec: use_bpm 60 (1 beat = 1 s), all threads exactly 70 beats | user spec |
| Chords | :M7 / :m7 / :sus2 | user spec |
| Pad | :lpf with cutoff_slide, filter opening over 4 s | user spec |
| Texture thread | :elec_tick, high-pass + reverb | user spec |
| Melody | fading bell melody | user spec |
| Code comments | NO explanations (no `#[Explanation]`-style comments) — functional comments only | user hard rule |
| Notes file | AI-Notes holds the plan + all notes, updated every step | user hard rule |
| Asset sources | polyhaven.com, ambientcg.com, kenney.nl | user spec |

---

## 2. Pipeline (10 steps, from the user's plan)

1. Verify environment: Python, Manim, FFmpeg, Node/TTS SDK; install missing.
2. Story package: SCRIPT.md, STORYBOARD.md, SHOT_LIST.md, SOURCES.md, timeline.py (exact 2100 frames).
3. Project skeleton: project_config.py, manim.cfg, requirements.txt, folder structure.
4. Animation modules: characters, character_animation, environments, backgrounds, props, camera, effects, lighting, color_grading, scenes, main.
5. Pillow assets: sky gradients, vignette, ground texture.
6. Preview render + per-frame visual QA + iterate fixes.
7. Audio: TTS voiceover, Sonic Pi music (70-beat spec), SFX, mix, MIX_REPORT.
8. Final render 1080x1920 @ 30 fps, exactly 2100 frames, mux audio, ffprobe validation.
9. Re-QA of the exact 2100-frame output; fix newly found render mistakes.
10. QA_REPORT.md, VISUAL_REVIEW.md, contact sheet, README.md, Windows batch files (setup / render_preview / render_final), ZIP in download/.

---

## 3. Environment snapshot (verified at handoff)

| Tool | Status at handoff | Command to verify |
|---|---|---|
| Python 3 | present | `python3 --version` |
| Node | v24, docx library working | `node --version` |
| LibreOffice, pdftoppm, pdftotext, pdfinfo | present | — |
| Manim | UNVERIFIED — assume missing until probed | `manim --version` |
| FFmpeg | UNVERIFIED — assume missing until probed | `ffmpeg -version` |
| TTS SDK (z-ai-web-dev-sdk) | UNVERIFIED — probe with one utterance | small Node probe script |
| Sonic Pi | UNVERIFIED — likely absent in sandbox | `which sonic-pi` |

Rule: run every probe BEFORE writing any scene code (pipeline step 1). If a tool is missing and cannot be installed (command blocked by policy), take the documented fallback in section 5 and log the decision here + in AI-Notes.

---

## 4. Error log — previous runs (what actually happened)

### E-001 — Rendered page image could not be read in-session
- Phase: Run A, docx visual QA (postcheck)
- Date: 2026-12-10
- Severity: Error (workaround found and adopted)
- Symptom: rendered preview page (JPEG produced by pdftoppm) could not be read/displayed in-session; visual verification of the docx was blocked.
- Root cause: in-session image-reading limitation on rendered page files.
- Fix applied: verified via the text layer instead — `pdftotext -layout` for content, `pdfinfo` for page count and structure. Document verified programmatically and delivered.
- Verified by: pdftotext output showed title, meta, all 11 beats, notes, page structure; pdfinfo confirmed 2 pages.
- Prevention for the video run: do NOT plan QA around reading many full-size images in-session. Verify frames programmatically (Pillow: file exists, non-empty, non-blank ratio, luminance stats); build ONE contact sheet at the end for human review. Budget: at most ~20 image reads per task.
- Status: Resolved (workaround is now standard method).

### W-001 — Postcheck warning: mixed line spacing
- Phase: Run A, docx postcheck
- Date: 2026-12-10
- Severity: Warning (by design)
- Symptom: narration paragraphs at `line: 400` flagged against compact spacing in the beat-map table and production notes.
- Root cause: intentional — copywriting scene spec requires `line: 400` for narration; tables and notes use compact spacing.
- Resolution: accepted as by-design; 0 errors otherwise in postcheck.
- Prevention: when a warning is by design, document the intent inside the deliverable itself (production notes) instead of "fixing" it.
- Status: Closed (by design).

### F-001 — Toolchain unverified at handoff
- Phase: Run B handoff (video pipeline not yet started)
- Date: 2026-12-10
- Severity: Blocker until probed
- Symptom: Manim / FFmpeg / TTS SDK / Sonic Pi presence unknown; pipeline step 1 was never executed.
- Root cause: context ran out before the video run began.
- Fix required: first action of the next run = pre-flight checklist in section 6.
- Status: Open.

---

## 5. Anticipated errors + pre-written fixes (video pipeline)

Preventive entries — not errors that have occurred. They are the likeliest failure points per step, each with the fix already decided so the next run does not re-derive it.

### Step 1 — Environment

- **[A-101] Manim missing or fails to import pango/cairo**
  Symptom: `manim --version` fails, or import error mentioning libpango.
  Fix: `pip install manim` (manimpango ships as a binary wheel on Linux). If system libs are still missing: `apt-get install -y libpango-1.0-0 libpangoft2-1.0-0`. If installs are blocked: fallback pipeline = render every frame deterministically with Pillow and encode with FFmpeg — slower but fully controlled; log the fallback decision here and in AI-Notes.
- **[A-102] FFmpeg missing**
  Fix: `apt-get install -y ffmpeg`. Needed for encoding, concat, muxing, contact sheet, ffprobe validation.
- **[A-103] TTS SDK missing or silent failure**
  Fix: `npm i z-ai-web-dev-sdk` in the project dir; probe with ONE short utterance before batching all 11 beats. Synthesize per beat, save WAV, measure every clip with ffprobe.
- **[A-104] Sonic Pi absent (likely in this sandbox)**
  Fix: still author `music.rb` exactly to spec (use_bpm 60; all threads exactly 70 beats; :M7/:m7/:sus2; pad through :lpf with cutoff_slide opening over 4 s; :elec_tick texture thread with high-pass + reverb; fading bell melody). For the audio itself: if Sonic Pi cannot run headless, synthesize an equivalent 70.0 s track (numpy-based sampler or fluidsynth) following the same musical map, and record the substitution here + in AI-Notes. The musical structure is non-negotiable; the engine is substitutable.

### Step 2 — Story package / timeline

- **[A-201] Frame-math drift (2099 or 2101 frames)**
  Cause: float accumulation in run_time / seconds math.
  Fix: timeline.py is the single source of truth; all beat boundaries are integers in frames; seconds derived as frames / 30; an assertion must check `sum(beat_frames) == 2100` on import so a mismatch fails before rendering.
- **[A-202] Narration vs runtime mismatch**
  Facts: 226 words / 11 beats; at 3.7 w/s that is about 61 s, leaving ~9 s slack inside 70 s.
  Fix: do not pad narration. Distribute slack into visual holds (hook hold, snap aftermath, kicker hold). Derive per-beat narration duration from the actual TTS clip lengths (ffprobe), then allocate the remaining frames to holds in timeline.py.

### Step 3 — Skeleton / config

- **[A-301] Manim renders 1920x1080 at 15 fps**
  Cause: default quality flags.
  Fix: pin in manim.cfg — `pixel_width = 1080`, `pixel_height = 1920`, `frame_rate = 30`; verify by rendering one black frame and probing with ffprobe (must report 1080x1920, 30/1 fps).
- **[A-302] manim.cfg ignored**
  Fix: keep manim.cfg next to the scene files or pass it via `--config_file`; verify as in A-301.

### Step 4 — Animation modules

- **[A-401] run_time rounding gives off-by-one frame count**
  Fix: set run_time = frames / 30 exactly; the final output must pass `ffprobe -count_frames` == 2100; if off by 1-2, fix in post with `ffmpeg -frames:v 2100` (trim) or hold-last-frame padding — never re-render blindly.
- **[A-402] Black gaps between concatenated scene files**
  Fix: either one continuous Scene with a virtual camera, or concat with the FFmpeg concat demuxer + `-vsync cfr` + identical codec settings; inspect the first and last frame of every junction for black frames.
- **[A-403] User rule violation: explanatory comments in code**
  Rule: no `#[Explanation]`-style comments. Functional comments (section markers) only. Any comment that explains reasoning is a spec violation; put explanations in AI-Notes / README instead.
- **[A-404] "Level 3" looks flat**
  Fix checklist: gradient sky behind flat shapes; vignette overlay; rim-light stroke (lighter stroke on the lit side); soft shadow ellipse under characters; subtle camera push per beat. Verify per-frame contrast spread (min/max luminance).

### Step 5 — Pillow assets

- **[A-501] Banding in sky gradients** — add tiny noise dither, save PNG-24.
- **[A-502] Vignette too dark** — cap corner darkening around 25%; check corner pixel means.
- **[A-503] Texture downloads blocked or license unclear** — generate equivalents with Pillow and mark them self-made in SOURCES.md; only use polyhaven / ambientcg / kenney assets actually fetched, with license noted.

### Step 6 — Preview QA

- **[A-601] Full-res preview too slow** — preview at 540x960 (config override) for iteration; only the final render goes full res.
- **[A-602] In-session image reads may fail (see E-001)** — programmatic frame checks via Pillow (non-blank, non-white ratio, luminance histogram); build one contact sheet (ffmpeg tile) at the end for human review.
- **[A-603] Beat desync** (visual event lands before/after its narration beat) — compare each beat's first/last frame index against timeline.py; fix by shifting wait()s, never by re-cutting audio first.

### Step 7 — Audio

- **[A-701] TTS clip longer than its beat budget** — ffprobe each clip; if over, re-TTS that beat with pacing tweaks or move frame budget in timeline.py; log the decision.
- **[A-702] Music threads overshoot 70 beats** — every thread ends at an explicit beat number; assert total = 70 beats = 70.0 s.
- **[A-703] Loudness balance** — targets: narration peak ~ -3 dBFS; music bed ~ -18 dBFS RMS under narration; SFX ~ -12 dB; duck the bed under narration beats if needed.
- **[A-704] Sample-rate mismatch on mux** — resample every stem to 48 kHz stereo before mixing; final AAC 48 kHz stereo, 192 kbps.
- **[A-705] Click at t=0** — 2-10 ms fade-in on stems, or 2 frames of leading silence.

### Step 8 — Final render

- **[A-801] Mux changes frame count / duration drifts**
  Fix: `ffmpeg -i video.mp4 -i mix.wav -map 0:v -map 1:a -c:v copy -c:a aac -b:a 192k -shortest`, then `ffprobe -count_frames` == 2100 and duration == 70.0 s; if not, re-run with `-frames:v 2100` or `-t 70`.
- **[A-802] Variable frame rate** — encode final as CFR: `-vsync cfr -r 30 -pix_fmt yuv420p` (yuv420p for player compatibility).
- **[A-803] Thin-line shimmer at 1080 width** — strokes >= 3 px, round caps.
- **[A-804] Render timeout** — a 2100-frame render can exceed the default 2-minute command timeout: request a longer timeout (up to 10 minutes) for the render command, and/or render per beat then concat.

### Step 9 — Re-QA

- **[A-901] Black tail from padding** — check the last 30 frames' luminance; if a black tail exists, replace padding with a held final frame + fade — never black, and keep exactly 2100 frames.

### Step 10 — Docs / batch files / ZIP

- **[A-1001] Windows .bat files written with LF endings** — write with CRLF, ASCII-only content, use `%~dp0` for relative paths; three files: setup.bat, render_preview.bat, render_final.bat.
- **[A-1002] ZIP contains absolute paths** — build the archive from inside the project directory with relative paths only.
- **[A-1003] Contact sheet unreadable** — 5x6 tile of every 60th frame (35 frames), labeled per beat.
- **[A-1004] Missing deliverables** — before the final reply, download/ must contain: final MP4 (exactly 2100 frames), ZIP, README.md, QA_REPORT.md, VISUAL_REVIEW.md, contact sheet image, the three batch files, AI-Notes, and this file. Re-read the user's original message line by line and check each requirement against the real files (open them; do not rely on memory).

---

## 6. Pre-flight checklist (first action of the next run)

- [ ] Read this file and AI-Notes end to end
- [ ] `python3 --version`
- [ ] `manim --version` (else A-101; decide Manim vs Pillow fallback)
- [ ] `ffmpeg -version` (else A-102)
- [ ] `node --version` + one-utterance TTS probe (else A-103)
- [ ] `which sonic-pi` (likely absent -> plan per A-104)
- [ ] `df -h` — video renders need GBs of free disk
- [ ] Confirm command timeouts: long renders get an explicit longer timeout
- [ ] Create AI-Notes with this run's plan BEFORE writing any code

---

## 7. Entry template (append below; never delete old entries)

    ### E-XXX — <short title>
    - Phase: <pipeline step # / run>
    - Date: <YYYY-MM-DD HH:MM>
    - Severity: Blocker / Error / Warning
    - Symptom: <what was observed>
    - Root cause: <why it happened>
    - Fix applied: <exact command / patch / decision>
    - Verified by: <probe output / numbers>
    - Prevention: <how to avoid it next time>
    - Status: Resolved / Open / By-design

---

## 8. Appendix A — Story constants (from Run A; do not re-invent)

- Title: "The Bridge That Clapped"
- World: Copper Ford, a mill town on the Kettlebrook, 1897
- Cast: Big Sam (bass drum); the Copper Ford Volunteers, a 41-piece band with the first-place ribbon tied to the tuba
- Beat order: hook -> world -> cast -> ignition -> irony -> escalation -> snap -> luck/anti-luck ("Luckily knee deep, unluckily the mud is another knee deep") -> science (swing/push-timing analogy) -> rule ("NO MARCHING. NO DRUMS.") -> kicker (band crosses bridges like tourists, instruments held high, drum goes over last, in total silence)
- Real Broughton facts (1831, 60th Rifle Corps, 74 men four abreast, 16-18 ft drop, 20 injured, "break step" order) appear ONLY in the Source note of the script document — never inside the fiction.
- Narration source: bridge-that-clapped-script.docx in download/ (226 words, 11 beats, beat map with timings included).

## 9. Change log

| Date | Run | Change |
|---|---|---|
| 2026-12-10 | Run A (script docx) | completed; E-001 and W-001 logged |
| 2026-12-10 | File created | logbook established for Run B (video pipeline); F-001 open; A-101..A-1004 preventive entries written |
