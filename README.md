# Deepfake Detection Pipeline (Image & Video)

An end-to-end computer vision and deep learning pipeline for detecting AI-manipulated faces in images and short videos. The system performs frame-level sampling, automated face localization and alignment, pre-trained CNN/ViT inference, and temporal score aggregation to classify media as **Real** or **AI-Manipulated** while surfacing suspicious frames and per-frame confidence scores.

---

## Overview

With the rapid improvement of generative models and face-swapping techniques, detecting synthetic media requires inspecting subtle spatial and boundary artifacts around facial regions. Rather than classifying raw full-resolution frames (which introduces background noise), this project isolates facial regions frame-by-frame and evaluates them using pre-trained deepfake detection backbones.

### Key Capabilities (Design Scope)
- **Dual Media Support:** Processes both static images and short video clips.
- **Face-First Preprocessing:** Extracts and pads facial bounding boxes to preserve blending boundaries (jawline, hairline, skin texture).
- **Pre-Trained Inference:** Leverages open-source CNN and Vision Transformer (ViT) classifiers via PyTorch and HuggingFace Transformers.
- **Temporal Aggregation:** Combines frame-level probabilities across sampled video frames to produce an overall verdict and highlight high-risk frames.
- **Benchmarking & Error Analysis:** Designed for side-by-side model comparison on public deepfake subsets (e.g., FaceForensics++, Celeb-DF).

---

## Approach & Methodology

Training large Vision Transformers from scratch demands extensive compute and large-scale labeled datasets. This project adopts a **transfer-learning and modular inference approach**:

1. **Spatial Isolation Before Classification**
   - Full frames contain irrelevant background pixels that dilute classifier attention.
   - Detecting and cropping faces with a **15–25% bounding-box margin** retains critical manipulation artifacts along face-swap seams and edges.
2. **Pre-Trained Feature Extraction & Classification**
   - Uses pre-trained deepfake face classifiers from the HuggingFace Hub (`AutoImageProcessor` + `AutoModelForImageClassification`), enabling fast experimentation across both convolutional (e.g., EfficientNet/ResNet-style) and transformer (ViT) architectures.
3. **Temporal Score Aggregation for Video**
   - Videos are sampled at fixed intervals (or evenly spaced *N* frames) to balance throughput and temporal coverage.
   - Frame-level `P(Fake)` scores are aggregated using configurable strategies (mean, median, or top-*k* pooling) so localized manipulations in a few frames are not masked by unaltered frames.

---

## System Architecture

```mermaid
flowchart LR
    A[Input: Image or Short Video] --> B{Media Type}
    B -->|Image| C[RGB Frame]
    B -->|Video| D[OpenCV Frame Sampler]
    D --> C
    C --> E[Face Detector: MediaPipe / MTCNN]
    E --> F[Margin-Padded Face Crop & Resize]
    F --> G[Pre-Trained Classifier: PyTorch / HuggingFace]
    G --> H[Per-Frame Real vs. Fake Probabilities]
    H --> I[Temporal Aggregator: Mean / Top-K / Threshold]
    I --> J[Verdict, Confidence Score & Flagged Frames]
```

### Pipeline Stages

| Stage | Component | Responsibility |
| :--- | :--- | :--- |
| **1. Ingestion & Sampling** | `OpenCV` | Decodes images/videos and extracts *N* evenly spaced frames from video streams to avoid redundant computation on consecutive frames. |
| **2. Face Localization** | `MediaPipe` / `MTCNN` | Detects face bounding boxes, selects primary/all faces, and applies margin padding to preserve edge artifacts. |
| **3. Preprocessing & Inference** | `PyTorch` + `Transformers` | Normalizes crops via `AutoImageProcessor` and runs `torch.no_grad()` forward passes to compute `softmax` class probabilities. |
| **4. Aggregation & Flagging** | Custom Aggregator | Combines per-frame scores into a clip-level prediction and flags frames exceeding a configurable confidence threshold (e.g., `P(Fake) >= 0.70`). |
| **5. Serving Layer (Planned)** | `Streamlit` / `Gradio` | Lightweight web interface for media upload, score breakdown, and visual inspection of flagged frames. |

---

## Tech Stack

- **Core:** Python 3.10+, NumPy, Pillow
- **Computer Vision & Face Detection:** OpenCV (`opencv-python`), MediaPipe / `facenet-pytorch` (MTCNN)
- **Deep Learning:** PyTorch, HuggingFace `transformers`
- **Evaluation & Visualization:** `scikit-learn`, `matplotlib`
- **App & Deployment (Planned):** Streamlit or Gradio, hosted on HuggingFace Spaces / Streamlit Community Cloud

---

## Evaluation & Benchmarking Strategy

To validate reliability beyond qualitative spot-checks, models are evaluated on balanced subsets from public benchmarks (**FaceForensics++**, **Celeb-DF**, or **Kaggle Deepfake Detection datasets**):

- **Metrics Tracked:** Accuracy, Precision, Recall, F1-Score, ROC-AUC, and Confusion Matrices.
- **False Positive Control:** Specifically monitors False Positive Rate (FPR) on authentic compressed media, as heavy social-media compression can mimic manipulation artifacts.
- **Model Comparison:** Evaluates at least two distinct backbones (e.g., ViT-based vs. CNN-based) across varying frame-sampling counts (*N*) and lighting/occlusion conditions to document failure modes.

---

## Planned Repository Structure

```text
.
├── app.py                   # Interactive web interface (Streamlit / Gradio)
├── requirements.txt         # Project dependencies
├── README.md                # Approach, architecture, and documentation
├── notebooks/
│   ├── face_extraction.ipynb
│   └── model_benchmark.ipynb
├── src/
│   ├── video_utils.py       # Frame extraction & uniform sampling
│   ├── face_detector.py     # Face detection & padded cropping
│   ├── classifier.py        # HuggingFace / PyTorch inference wrapper
│   └── aggregator.py        # Temporal pooling & suspicious-frame selection
└── assets/                  # Confusion matrices, benchmark plots, demo media
```

---

## Implementation Roadmap

- [ ] **Phase 1 — Media & Face Pipeline:** Implement OpenCV frame sampling and MediaPipe/MTCNN padded face cropping.
- [ ] **Phase 2 — Single-Image Inference:** Integrate pre-trained HuggingFace deepfake classifier and standardized output schema.
- [ ] **Phase 3 — Video Aggregation & Benchmarking:** Add multi-frame score aggregation, compare two model backbones, and generate confusion matrices / error analysis on benchmark subsets.
- [ ] **Phase 4 — Interface & Deployment:** Wrap pipeline in Streamlit/Gradio with model caching and deploy to HuggingFace Spaces / Streamlit Cloud.

---

## Limitations & Responsible Use

- **Probabilistic Output:** Confidence scores reflect learned statistical patterns, not forensic certainty. Video re-encoding, heavy compression, low resolution, and extreme lighting can degrade accuracy.
- **Domain Shift:** Classifiers trained on older GAN or face-swap datasets may exhibit lower recall on newer diffusion-based video generators without fine-tuning.
- **Responsible Deployment:** Predictions should be treated as decision-support signals rather than standalone proof of authenticity or manipulation.
