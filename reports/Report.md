

<!-- TRACK_A_START -->
## Track A — Speech → LLM → Speech

- Env: torch=? | cuda=?
- Sample output: `None`
- Recent runs (tail of artifacts/ablation_results_week8.csv):
  - 1760904905,B,/home/manny-buff/projects/capstone/week8-hw/data/transcript_summary.csv,12,8,scatter,duration_s,word_count,,,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/scatter_dur_vs_words_1760904905.png,Grader Quick Analyses: scatter
  - 1760905354,B,/home/manny-buff/projects/capstone/week8-hw/data/transcript_summary.csv,12,8,hist,wpm,,,20,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/hist_wpm_1760905354.png,Grader Quick Analyses: histogram
  - 1760905354,B,/home/manny-buff/projects/capstone/week8-hw/data/transcript_summary.csv,12,8,scatter,duration_s,word_count,,,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/scatter_dur_vs_words_1760905354.png,Grader Quick Analyses: scatter
  - 1760905369,B,/home/manny-buff/projects/capstone/week8-hw/data/transcript_summary.csv,12,8,hist,wpm,,,20,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/hist_wpm_1760905369.png,Grader Quick Analyses: histogram
  - 1760905369,B,/home/manny-buff/projects/capstone/week8-hw/data/transcript_summary.csv,12,8,scatter,duration_s,word_count,,,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/scatter_dur_vs_words_1760905369.png,Grader Quick Analyses: scatter

**What to commit (Track A):**
- `Week8-A.ipynb`, `audio_outputs/reply_*.mp3` (1–2 examples),
- `data/transcripts/*.txt|*.json` (subset),
- `artifacts/ablation_results_week8.csv`, `configs/week8_run_config.json`.
<!-- TRACK_A_END -->


<!-- TRACK_B_START -->
## Track B — Conversational Visualization

- Rules enforced: matplotlib-only, single figure per plot, default style.
- Recent images: ['scatter_dur_vs_words_1760904905.png', 'scatter_dur_vs_words_1760905354.png', 'scatter_dur_vs_words_1760905369.png']
- Plot log tail (artifacts/plots_week8.csv):
  - 1760905350,B,transcripts_json,6,6,bar,whisper_model,transcribe_seconds,mean,,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/bar_mean_stt_by_model_1760905350.png,Bar mean STT time by model (from transcript JSON)
  - 1760905424,B,transcripts_json,6,6,bar,whisper_model,transcribe_seconds,mean,,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/bar_mean_stt_by_model_1760905424.png,Bar mean STT time by model (from transcript JSON)

**What to commit (Track B):**
- `Week8-B.ipynb`, 2–3 images from `visual_outputs/`,
- `data/transcript_summary.csv`, `artifacts/plots_week8.csv`.
<!-- TRACK_B_END -->


<!-- TRACK_C_START -->
## Track C — Router

- Supported prefixes: `voice:` and `plot:`; otherwise fallback.
- Log file: `artifacts/router_runs.csv` (tail):
  - 1760905875,plot,/home/manny-buff/projects/capstone/week8-hw/data/transcript_summary.csv,bar,source,,count,,/home/manny-buff/projects/capstone/week8-hw/visual_outputs/bar_1760905875.png
  - 1760906317,voice,"/home/manny-buff/projects/capstone/week8-hw/audio_inputs/Jim Tucker - Pt1, Children Who Remember Past Lives.mp3",833.155,cuda,base,8.125,en,11897,/home/manny-buff/projects/capstone/week8-hw/audio_outputs/reply_router_jim_tucker_-_pt1_children_who_remember_past_lives_1760906317.mp3

**What to commit (Track C):**
- `Week8-C.ipynb`, `artifacts/router_runs.csv`, and 1–2 example outputs (reply MP3 or plot).
<!-- TRACK_C_END -->
