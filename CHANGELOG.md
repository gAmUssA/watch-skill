# Changelog

All notable changes to `/watch` are documented here.

## [0.4.2] — 2026-12-22 (gAmUssA/watch-skill fork)

### Fixed
- Uniform frame sampling labelled each frame half a sampling period too early. ffmpeg's `fps` filter defaults to `round=near`, which emits the source frame from just under (k+0.5)/fps for output frame k, while the label said k/fps: on a 9-minute video sampled every 13.5 s, every label ran about 6.7 s early. Extraction now uses `round=up`, so frame k shows the video at k/fps. This covers the hook microscope's 2 fps frames too; scene-change frames were already exact.

## [0.4.1] — 2026-10-22 (gAmUssA/watch-skill fork)

### Fixed
- Scene-change sampling no longer leaves long gaps. The range is split into equal time buckets; each takes the cut inside it nearest its centre, and a bucket with no cut gets a frame at its centre. Before, empty buckets borrowed cuts from the nearest dense cluster: on a 15-minute screencast, 8 of 40 frames landed in 6 seconds and a 4-minute demo got none.
- Sampling now covers the stretch after the last detected cut, up to the end of the range, and fills gaps when there are fewer cuts than the frame budget.
- Pacing metrics ignore fill frames.

## [0.4.0] — 2026-10-04 (gAmUssA/watch-skill fork)

### Changed
- Transcription is local by default: a new whisper.cpp backend (`scripts/whisper_local.py`) handles both the caption-less fallback and the hook microscope's word timestamps. It needs no API key and sends nothing off the machine.
- Groq and OpenAI Whisper are opt-in: `--whisper groq|openai`, or `WATCH_ALLOW_API=1` to allow a cloud fallback when local Whisper is missing. A key in `.env` alone no longer sends audio anywhere; previously the hook microscope uploaded the first 10 seconds on every run that had a key.
- `setup.py` installs `whisper-cpp` on macOS and downloads `ggml-large-v3-turbo-q5_0` (~550 MB) to `~/.cache/watch/models/`; `--check` is ready without any key. New `--download-model [name]`.
- The SessionStart hook checks for local Whisper and stops asking for API keys.

### Added
- `## Full summary` report section: a sectioned narrative of the whole video that the agent writes in-session, following rules adapted from steipete/summarize (length preset by duration, `###` headings, 1-2 short italic excerpts, sponsor reads omitted, nothing beyond the source).
- `## Frame timeline` report section: each frame (up to 24, evenly spaced) with the transcript said while it's on screen, using Summarize's window rules (from the frame to the next one, 90-180 s cap, word-boundary truncation). Renders as image cards on sites that show the report.

## [0.3.1] — 2026-09-23 (gAmUssA/watch-skill fork)

First release of the maintained fork. Integrates open upstream PRs; see [FORK.md](FORK.md).

### Fixed
- Scene-change extraction on ffmpeg 7+/9: `-vsync` → `-fps_mode` (upstream #11; issues #13, #17).
- `--no-whisper` no longer uploads the 0-10s hook audio (upstream #20).
- Whisper honours `--start`/`--end` and fails with an actionable message over the 25 MB limit (upstream #4).
- Windows: UTF-8 stdio, no false permission warning, platform-correct install hints (upstream #20).
- Report frontmatter scalars are JSON-quoted so a video title can't break the YAML (upstream #20).
- TikTok `eng-US` caption track recognised (adapted from upstream #18).

### Security
- SKILL.md passes the source single-quoted (a `$(...)` in a "URL" could execute), stops collecting API keys in chat, and never `rm -rf`s a user-supplied `--out-dir` or a pre-existing vault directory (upstream #20, #21).
- yt-dlp downloads are bounded: no live streams, 2 GB max, 30 min timeout (upstream #20).

### Added
- Unit tests for VTT parsing (upstream #7) and the audit regressions (upstream #20).

## [0.3.0] — 2026-06-25

A reliability + cost pass driven by a head-to-head review of `/watch` against a
plain transcript-only approach on three real videos (two German talking heads,
one English screencast). The review surfaced four concrete issues; all are
fixed here. **No new dependencies** — still pure ffmpeg + yt-dlp + stdlib.

### Fixed
- **Non-English videos got no transcript.** `download.py` hardcoded
  `--sub-langs en,en-US,en-GB,en-orig`, so a German (or any non-English) video
  fell through to "no captions" even though YouTube had native auto-captions.
  It now probes the video's native language (`yt-dlp --dump-json`) and requests
  the native track first, reducing the regional tag (`de-DE`) to the actually
  downloadable base/`-orig` tracks (`de`, `de-orig`), with English as fallback.
  Override with `$WATCH_SUB_LANGS`. The model reads any language and answers in
  the user's — no machine translation in the pipeline.
- **Fast-cut intros starved the rest of the video.** Scene extraction capped
  with `-frames:v max_frames` in a single pass, so a montage intro with 100+
  cuts in the first 20s consumed the whole budget and the remaining minutes
  were never sampled. Now two-pass: detect *all* cuts, then sample for even
  coverage *in time* (bucketed), snapping each pick to a real scene boundary.
- **Pacing median collapsed to ~0.04s.** Timestamp parsing (`metadata=print`)
  mis-aligned with written frames and padded gaps with `0.0`, creating phantom
  zero-length shots. Switched to `showinfo` parsing, plus `compute_pacing` now
  dedups non-increasing timestamps and excludes sub-frame slivers from the
  mean/median.
- **Hook-microscope frames were extracted but never surfaced.** The 0-10s
  frames were written to disk but never listed in `report.md` or the stdout
  stream, so they couldn't be Read. They're now emitted in both.

### Added
- **Auto-classification (`scripts/classify.py`).** Decides whether a video is
  worth a full frame pass or is better served transcript-first. The signal is
  *visual information density*, not motion: `edge_peak / (motion_median + ε)` —
  high for slides/diagrams/UI/code (frames carry info the transcript doesn't),
  low for a talking head (the transcript already has the content). A
  talking-head video drops to a thin confirmation set (~12 frames), saving
  ~14k image tokens per video; a dense screencast keeps the full budget.
- **`--mode auto|transcript|balanced|frames`** in `watch.py` (default `auto`).
  The chosen mode and a one-line rationale are printed to the report so the
  reader knows whether to lean on the frames or the transcript.
- 16 new unit tests (`test_classify.py`, `test_subtitle_langs.py`,
  `test_sampling.py`) covering classification, native-language resolution,
  even-coverage sampling, and pacing robustness. 23 tests total, all stdlib.

## [0.2.0] — 2026-05-25

Based on [bradautomates/claude-video](https://github.com/bradautomates/claude-video) v0.1.3 by Bradley Bonanno (MIT). Its pipeline (yt-dlp + ffmpeg + Whisper) is preserved; everything below is additive.

### Added
- Scene-change frame extraction in `scripts/frames.py` — `extract_scene_change()` + `select_hero_frames()` using ffmpeg's `select=gt(scene,...)` filter. One frame per detected shot instead of uniform every-N-seconds sampling. Keeps token cost flat on long videos. Uniform sampling still available as a fallback for static/screen-recorded sources.
- 0-10s hook microscope in `scripts/hook.py` — 2 fps frames + word-level Whisper transcript on the opening 10 seconds, so the report can tell you what's on screen *as each word lands*.
- Editorial pacing metrics in `scripts/pacing.py` — shot count, cuts/min, mean + median shot length.
- Structured `report.md` emitter in `scripts/report.py` — fixed-schema ingest-ready report with `<!-- pending Claude fill: ... -->` markers for narrative sections (TL;DR, key moments, hook breakdown, editorial profile, quotable moments, entities, concepts).
- Word-level timestamps in `scripts/whisper.py` (Groq + OpenAI backends extended).
- New CLI flags in `scripts/watch.py`: `--intent`, `--no-scene-change`, `--no-hook-microscope`.
- Step 4.4 (stage to Obsidian vault) + Step 4.5 (ingest gate) in `SKILL.md` — optional auto-save to your Obsidian vault. Path resolved via `$WATCH_VAULT_DIR` or auto-detected from `~/Second brain/`, `~/Documents/Obsidian/`, `~/Obsidian/`. Skips cleanly when no vault is detected.
- 7 unit tests under `scripts/tests/` (stdlib `unittest`, no pytest dependency).

### Changed
- `SKILL.md` is now a v2 contract — describes the structured report, the marker-fill step, and the vault config. Backwards-compatible with /watch invocations that don't care about ingest.
- README documents the added features and the `$WATCH_VAULT_DIR` configuration.

## [0.1.3] — 2026-05-09

### Fixed
- Windows: `video.info.json` is read as UTF-8 (#4). Previously `Path.read_text()` defaulted to cp1252 on Windows and crashed on yt-dlp's UTF-8 output, silently dropping Title/Uploader from the report. Same fix applied to `.env` reads/writes in `whisper.py` and `setup.py`.
- `download.py` now logs info.json parse failures to stderr instead of swallowing them.

### Security
- Hardened subprocess argv against option injection (#2): inserted `--` before the URL in the yt-dlp argv, and tightened `is_url` to reject `-`-prefixed sources and require a non-empty netloc. Resolved video/audio paths to absolute via `Path.resolve()` before passing to `ffmpeg`/`ffprobe`, so a relative path starting with `-` can't be misinterpreted as a flag.

## [0.1.2] — 2026-04-24

### Fixed
- Windows console crash: removed the emoji from the long-video warning in `watch.py`; cp1252 consoles couldn't encode it.
- `setup.py` now prints `winget` / `pip` install commands on Windows instead of "unsupported platform" — matches what the README already promised.

### Changed
- `SKILL.md` notes that on Windows the scripts must be invoked with `python`, not `python3` (the latter is the Microsoft Store stub on Windows).

## [0.1.1] — 2026-04-24

### Fixed
- Added `commands/watch.md` shim so `/watch` is callable when installed as a Claude Code plugin. Without it, the plugin loaded but the skill wasn't exposed as a slash command.
- `scripts/build-skill.sh` now strips `commands/` from the claude.ai `.skill` bundle alongside `hooks/` and `.claude-plugin/`.

## [0.1.0] — 2026-04-24

Initial marketplace release.

### Added
- `/watch <url-or-path> [question]` slash command.
- yt-dlp download with native caption extraction (manual + auto-subs).
- ffmpeg frame extraction with auto-scaled fps (≤2 fps, ≤100 frames, duration-aware budget).
- `--start` / `--end` focused mode with denser frame budget and transcript range filtering.
- Whisper fallback (Groq preferred, OpenAI secondary) for videos without captions.
- `setup.py` preflight: silent `--check`, structured `--json`, and installer that auto-runs `brew install` on macOS.
- Session-start hook that prints a one-line status on first run / partial config.
- `.skill` bundle packaging for claude.ai upload via `scripts/build-skill.sh`.
