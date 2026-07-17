# Chat Backup — 2026-07-17

> Paste this file into a new chat to restore full context if history is lost.

---

## Who You Are
- **Name:** MD Raduan Abdullah Ishrak
- **University:** Bangladesh University of Business and Technology (BUBT)
- **Program:** BSc in Computer Science and Engineering, 8th semester (9-semester program)
- **Student ID:** 22235103233
- **Team Members:** Ashik Iqbal Sojol (22235103170), Sumona Khatun (22235103026), Sayma Akter (22235103175), Shakila Nishat Shoily (22235103366)
- **Supervisor:** Sadah Anjum Shanto (Assistant Professor, CSE, BUBT)
- **Course Teacher:** Md. Masudul Islam (Assistant Professor, CSE, BUBT)
- **Submission Target:** May 2026

---

## Project Title
**AI-Powered Contactless Multi-Parameter Health and Fitness Monitoring System Using Computer Vision**

---

## What the System Does
Uses a standard RGB webcam to detect minute heartbeat-driven skin-colour changes via Remote Photoplethysmography (rPPG) and estimates heart rate in real-time without any physical contact.

---

## Technical Pipeline (end-to-end)
1. **Video capture** — OpenCV, 30fps, 640×480
2. **Face detection** — MediaPipe Face Mesh (468 3D landmarks)
3. **Multi-ROI extraction** — forehead, left cheek, right cheek via polygon masking + 3px morphological erosion
4. **Skin filtering** — YCbCr colour space (Cb∈[77,127], Cr∈[133,173])
5. **Spatial pooling** — mean R, G, B per ROI per frame
6. **Temporal normalisation** — divide by temporal mean over window
7. **Detrending** — smoothing-based removal of slow illumination drift
8. **Signal decomposition** — CHROM algorithm + POS algorithm
9. **Band-pass filter** — 2nd-order zero-phase Butterworth, 0.7–4.0 Hz
10. **HR estimation** — FFT over rolling 10s (300-frame) window → dominant frequency → bpm
11. **HRV/Stress** — peak detection → inter-beat intervals → RMSSD computation
12. **GUI** — PyQt5 dashboard: live camera feed, HR readout, waveform plot, HR trend, stress gauge

### CHROM Equations
```
Xs = 3R̃ - 2G̃
Ys = 1.5R̃ + G̃ - 1.5B̃
S_CHROM = Xs - α·Ys,  where α = σ(Xs)/σ(Ys)
```

### POS Equations
```
P = [[0, 1, -1], [-2, 1, 1]]
H(t) = P · C_n(t)
S_POS = H1 + (σ(H1)/σ(H2))·H2
```

---

## Target Performance
| Metric | Target |
|--------|--------|
| MAE | ≤ 5 bpm |
| RMSE | ≤ 8 bpm |
| Frame rate | ≥ 30 fps |
| Latency | < 500 ms per window |
| Hardware | Standard laptop/desktop, no GPU |

---

## Tech Stack
- Python 3.x
- OpenCV (video capture, frame processing)
- MediaPipe (face detection, landmarks)
- NumPy (array operations)
- SciPy (filtering, FFT, peak detection)
- PyQt5 + pyqtgraph (GUI)

---

## Directory Structure
```
Capston/
├── 00_Memory/
│   ├── CONTEXT.md          ← quick-reference context file
│   ├── Prompt.md           ← scratch prompts
│   ├── session-logs/       ← per-session logs (YYYY-MM-DD.md)
│   ├── chat-backups/       ← THIS FILE lives here
│   ├── literature/         ← (empty, for storing papers)
│   └── materials/          ← (empty, for misc resources)
├── 01_Paperwork/
│   ├── main.tex            ← master LaTeX file
│   ├── chapters/
│   │   ├── 02_preamble.tex
│   │   ├── 03_frontmatter.tex  (title, declaration, approval, abstract, TOC)
│   │   ├── 04_chapter1_introduction.tex
│   │   ├── 05_chapter2_background.tex
│   │   ├── 06_chapter3_methodology.tex
│   │   ├── 07_references.tex   (15 references, manual \bibitem)
│   │   └── 08_appendix_supplementary.tex
│   └── figures/
│       ├── BUBT-Logo.png
│       ├── DD.png              (module diagram)
│       └── Diagram1.png       (system architecture)
├── 02_Project/
│   ├── src/                ← CODE GOES HERE (currently empty)
│   ├── data/               ← datasets/recordings
│   ├── notebooks/          ← Jupyter experiments
│   └── results/            ← validation outputs
└── .claude/
    └── settings.local.json
```

---

## Paper Status
| Chapter | Status |
|---------|--------|
| Ch1 — Introduction | ✅ Complete |
| Ch2 — Background Study | ✅ Complete |
| Ch3 — Methodology | ✅ Complete |
| Ch4 — Results | ❌ Not written (needs working code first) |
| Ch5 — Discussion | ❌ Not written |
| Ch6 — Conclusion | ❌ Not written |

### Known Paper Issues
- Citation mismatch (some refs may not align perfectly)
- Scope inconsistencies between chapters
- Student ID discrepancy (needs verification)

---

## Implementation Status
- **Code:** Not started. `02_Project/` directories exist but are empty.
- **Starter script:** A webcam rPPG starter was delivered in a prior session (using MediaPipe FaceLandmarker Tasks API) but hasn't been placed into the repo yet.
- **Plan:** Following a Week 1 day-by-day implementation plan (details in prior chat, lost).

---

## Research Gaps This Project Addresses
1. Real-time multi-ROI pipeline on commodity hardware (no existing open-source prototype)
2. Systematic comparison of GREEN vs CHROM vs POS under same conditions
3. Integrated HRV + stress monitoring (not just HR)
4. Clinical-grade validation against reference pulse oximeter
5. Accessible GUI for non-expert users (telemedicine/home use)

---

## References (12 key papers)
1. Debnath & Kim 2025 — comprehensive rPPG + deep learning review
2. Gudi et al. 2020 — real-time webcam HR+HRV, CleanerPPG dataset
3. Odinaev et al. 2023 — WaveHRV (wavelet scattering for HRV)
4. van Esch et al. 2025 — camera HR monitoring in ICU (699 hours)
5. Tsvetanov 2024 — AI in remote patient monitoring
6. Chen et al. 2024 — deep learning + rPPG advances review
7. Kasno et al. 2026 — drone-mounted rPPG feasibility
8. Rahman et al. 2025 — contactless seismocardiography via video
9. Lan et al. 2026 — two-stage DNN for HR+HRV
10. Pirzada et al. 2023 — rPPG state-of-the-art review
11. Lee et al. 2024 — remote HR via PPG review
12. Hassanpour & Yang 2025 — contactless multi-modal vital signs

---

## How to Use This Backup
1. Start a new Claude chat
2. Paste this entire file as your first message
3. Say: "This is my project context. I want to continue working on [specific task]."
4. Claude will have full context to pick up where you left off.
