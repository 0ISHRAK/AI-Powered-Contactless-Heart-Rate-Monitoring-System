# AI-Powered Contactless Heart Rate Monitoring System

A real-time, camera-based heart rate monitoring system using **Remote Photoplethysmography (rPPG)**. The system detects subtle heartbeat-driven skin-colour changes from facial video captured by a standard RGB webcam — no physical sensors required.

## Features

- **Contactless HR Measurement** — estimates heart rate from live webcam video using rPPG
- **Multi-ROI Tracking** — adaptive forehead + bilateral cheek regions via MediaPipe Face Mesh (468 landmarks)
- **Dual Algorithm Pipeline** — CHROM and POS signal decomposition for robust pulse extraction
- **HRV & Stress Monitoring** — RMSSD-based heart rate variability analysis
- **Real-Time GUI** — live camera feed, HR readout, waveform plot, and stress indicator
- **No GPU Required** — runs at ≥30 fps on standard laptop/desktop hardware

## System Architecture

```
Webcam → Face Detection → Multi-ROI Extraction → Spatial Pooling
    → Temporal Normalisation → CHROM/POS Decomposition
    → Band-Pass Filter (0.7–4 Hz) → FFT → Heart Rate (bpm)
                                    → Peak Detection → IBI → HRV/Stress
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Language | Python 3.x |
| Video Capture | OpenCV |
| Face Detection | MediaPipe Face Mesh |
| Signal Processing | NumPy, SciPy |
| GUI | PyQt5, pyqtgraph |

## Target Performance

| Metric | Target |
|--------|--------|
| MAE | ≤ 5 bpm |
| RMSE | ≤ 8 bpm |
| Frame Rate | ≥ 30 fps |
| Latency | < 500 ms |

## Project Structure

```
├── 00_Memory/          # Session logs, context files, chat backups
├── 01_Paperwork/       # LaTeX thesis (Chapters 1–3 complete)
│   ├── main.tex
│   ├── chapters/
│   └── figures/
├── 02_Project/         # Implementation
│   ├── src/            # Source code
│   ├── data/           # Datasets
│   ├── notebooks/      # Jupyter experiments
│   └── results/        # Validation outputs
└── README.md
```

## Thesis

This project is part of a BSc thesis at **Bangladesh University of Business and Technology (BUBT)**, Department of Computer Science and Engineering.

**Title:** AI-Powered Contactless Multi-Parameter Health and Fitness Monitoring System Using Computer Vision

## Author

**MD Raduan Abdullah Ishrak**

## License

This project is for academic purposes. All rights reserved.
