# Architecture Overview

Components:
- batch_ted_clipper.py: Orchestrates discovery, clipping, and dispatch.
- tool.py: VAD ranking and clip selection; runs YOLO/HOG single-person checks.
- process_single_speaker.py: Per-speaker stage-2 filter runner (parallel).
- ted_video_filter.py: HOG-based single-person confirmation and thresholds.
- filter_config.py: Paths and tunables.

Data flow:
1. Discover recent videos via yt-dlp --flat-playlist.
2. Skip Shorts (< 180s), titles with subtitles/captions, and already-processed speakers.
3. Extract candidate 30s windows ranked by speech (WebRTC VAD or energy fallback).
4. Enforce single-person presence per window (YOLO if available; fallback HOG).
5. Produce up to 5 non-overlapping clips per talk.
6. Stage 2 validates clips again and promotes the best to filtered_videos_2/.

Concurrency:
- Stage 2 runs up to 4 processes in parallel to increase throughput.

Operational notes:
- Requires ffmpeg, OpenCV, yt-dlp; no heavyweight models required.
- Designed for continuous operation until a target count is reached.
