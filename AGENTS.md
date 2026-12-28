# Project: Explainable Visual Inspection Pipeline (XAI + YOLO26)

## Architecture & Goal
- Detect 6 PCB defect classes using Ultralytics YOLO26 (yolo26s.pt).
- Generate XAI saliency overlays (Eigen-CAM / Grad-CAM) to explain model predictions.
- Export trained weights to ONNX and benchmark PyTorch vs. ONNX inference speed.
- Serve an interactive Streamlit inspection dashboard (src/app.py).

## Agent Boundaries & Rules
1. Always propose a plan before editing multiple files.
2. Keep training and data exploration inside notebooks/ (designed for Google Colab T4 GPU).
3. Keep inference (src/inference.py), explainability (src/xai.py), and UI (src/app.py) strictly decoupled.
4. Never hardcode API keys, absolute Windows paths, or commit datasets/weights.
5. Write clean, beginner-friendly, well-commented Python 3.10+ code.
