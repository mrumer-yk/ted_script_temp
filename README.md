# Automated TED Talk Filtering Pipeline (Docs Preview)

This repository intentionally omits source code for interview sharing.
See ARCHITECTURE.md for a high-level design, data flow, and trade-offs.

Key capabilities:
- Automated download from TED channel (@TED) with dedupe and Shorts exclusion.
- Two-stage filtering: speech-first clipping (VAD) then single-speaker verification (YOLO/HOG).
- Parallel processing for throughput and resilience.

Outputs: curated 30s clips with one speaker, suitable for speech datasets.

Sample outputs: [Filtered Samples](https://drive.google.com/drive/folders/1z20ds0_tdv1kHI5o3MmsR9vfpp9cC8Pu?usp=drive_link)

For a private code walkthrough, contact the author.
