
# Week 8 — Multimodal LLMs (Speech · Conversational Viz · Router)

This repo contains three tracks:
- **Track A**: Voice → LLM → Voice (local Whisper STT + LLM stub + gTTS TTS)
- **Track B**: Conversational Visualization (NL → minimal plot spec → matplotlib)
- **Track C**: Keyword Router (route to Track A or B)

All notebooks are **single-cell friendly**: each major step has a single drop-in cell.

---

## Quickstart

```bash
# 0) (once) Create/activate the course venv
source ~/venvs/core-rag/bin/activate

# 1) Clone or enter the project
cd /home/manny-buff/projects/capstone/week8-hw

# 2) (optional) Install minimal deps (torch assumed already installed)
pip install --no-cache-dir openai-whisper==20231117 torchaudio==2.3.1 gTTS>=2.5,<2.6 SpeechRecognition>=3.10,<3.11 pandas>=2.2,<2.3 matplotlib>=3.8,<3.10

# 3) Launch Jupyter
jupyter lab  # or jupyter notebook
```

**System deps:** `ffmpeg` must be available in PATH (used for Whisper + media probing).

---

## Repo Layout

```
week8-hw/
├─ notebooks/                # Your working notebooks (probes + Week8-*.ipynb)
├─ src/                      # (optional) helper modules, not required for grading
├─ data/
│  ├─ transcripts/           # Offloaded transcripts (.txt/.json)
│  └─ transcript_summary.csv # Built by Week8-B prep cell
├─ audio_inputs/             # Raw audio to transcribe (mp3/wav)
├─ audio_outputs/            # gTTS replies
├─ visual_outputs/           # Saved .png charts
├─ artifacts/
│  ├─ ablation_results_week8.csv  # run logs from A/B
│  ├─ plots_week8.csv             # clean plot log (from transcript JSONs)
│  └─ router_runs.csv             # router run log
├─ configs/
│  └─ week8_run_config.json  # snapshot updated by each successful run
├─ reports/
│  └─ Report.md              # auto-built/updated from A/B/C cells
├─ .gitignore
├─ requirements.txt
└─ README.md
```

---

## Track A — Speech → LLM → Speech

Open **`Week8-A.ipynb`** and run cells in order.

**Single-file E2E (edit the path in the cell):**
- MP3/WAV → Whisper `base` (CUDA if available) → LLM stub → gTTS reply
- Saves reply to `audio_outputs/reply_*.mp3`
- Offloads transcript to `data/transcripts/` as `.txt` and `.json`
- Appends a row to `artifacts/ablation_results_week8.csv` and updates `configs/week8_run_config.json`

**Batch mode:**
- Preview cell lists which files in `audio_inputs/` will be processed (≤ 600 s default)
- Batch cell processes each eligible file and logs/exports as above

**Notes:**
- Adjust STT cap by passing `max_seconds` in the E2E or batch cell (e.g., 180 or 600).
- Whisper requires `ffmpeg` and Torch.

---

## Track B — Conversational Visualization

Open **`Week8-B.ipynb`**.

1) **Utilities Cell** — sets paths and enforces matplotlib-only, single-figure, default style.
2) **Transcript Summary Prep** — scans `data/transcripts/*.txt|*.json`, builds `data/transcript_summary.csv` with `word_count`, `avg_word_len`, `duration_s`, `wpm`, `top_terms`, etc.
3) **Config Cell** — set:
   ```python
   DATA_FILE = DATA_DIR / "transcript_summary.csv"
   PROMPT = "histogram of wpm bins 20"
   ```
4) **Render Cell (v2.1)** — parses the prompt, coerces numeric-like columns, renders exactly one matplotlib figure, saves to `visual_outputs/`, and logs.
5) **Grader Quick Analyses** — produces three canonical plots without using NL:
   - Histogram of WPM (or `word_count` fallback)
   - Scatter `duration_s` vs `word_count`
   - Bar mean STT time by `whisper_model` (or fallback) — uses transcript JSONs to avoid legacy CSV headers

---

## Track C — Router

Open **`Week8-C.ipynb`** and use the single **Router Cell**.

**Examples:**
```python
INPUT = "plot: bar count by language"
INPUT = "plot: scatter duration_s vs word_count"
INPUT = "voice: audio_inputs/<your_file>.mp3"
```

- `plot:` → uses `data/transcript_summary.csv` and renders a single matplotlib figure
- `voice:` → runs Whisper + LLM stub + gTTS; offloads transcript and logs
- Anything else → quick echo with guidance

All router runs append to `artifacts/router_runs.csv` and update `configs/week8_run_config.json`.

---

## Report Generation

Each notebook (A, B, C) includes a **single Report cell** that appends/updates `reports/Report.md` between section markers. Re-run the Report cell after your final results to consolidate the write-up for submission.

---

## Acceptance Checks

- **A**: Given a short MP3/WAV, notebook produces transcript text, a reply MP3, offloaded transcript files, and logs to artifacts + config.
- **B**: Given `data/transcript_summary.csv`, NL→plot renders exactly one matplotlib figure using default style; quick analyses produce 3 charts.
- **C**: Router executes both a `plot:` and a `voice:` example and logs to `artifacts/router_runs.csv`.

---

## Submission

Commit the repo (including `reports/Report.md`, selected figures in `visual_outputs/`, and relevant notebooks) and push to GitHub. See the end of each notebook’s Report cell for a short “What to commit” list.
