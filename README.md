# Deepfake Detector

### 📅 4-Week Roadmap (Learn + Build)

- **Week 1 — Python CV & ML Foundations (Learn)**
    - Set up Python, Google Colab (free GPU!), OpenCV, and PyTorch/HuggingFace `transformers`.
    - Learn how images are represented as tensors and how CNNs / Vision Transformers classify images.
    - *Milestone:* Load a sample video, extract frames, and crop faces automatically using OpenCV/MediaPipe.
- **Week 2 — Pre-Trained Detector MVP (Core MVP)**
    - Run an open-source pre-trained deepfake image/face classifier (from HuggingFace) on cropped faces.
    - Build a simple **Streamlit** app where a user uploads an image and gets a Real vs. Fake confidence score.
    - *Milestone:* Working image deepfake detector web app.
- **Week 3 — Video Analysis & Model Comparison (Tinker Twist)**
    - Extend the pipeline to short videos: sample N frames, run face detection + classification on each, and aggregate scores across time.
    - Test on a small public benchmark subset (e.g., FaceForensics++ samples or Celeb-DF) and visualize where the model succeeds or fails.
    - *Milestone:* Video-ready detector + accuracy/confusion matrix report.
- **Week 4 — Polish, Deploy & Demo**
    - Deploy your app to **HuggingFace Spaces** or **Streamlit Cloud** (free!).
    - Write a clear README explaining the pipeline and record your 2-minute demo video.

---
## My Proposed Approach

**Goal:** Build a web app that classifies an image or short video as Real or AI-Manipulated, with a confidence score.

**Pipeline:**
1. Face extraction using MediaPipe Face Detector (OpenCV for video frame sampling)
2. Classification of cropped faces using a pre-trained HuggingFace deepfake classifier
3. For videos: sample N frames, classify each face, aggregate scores across time
4. Streamlit web app for upload and results

**Tech Stack:** Python, OpenCV, MediaPipe, PyTorch, HuggingFace Transformers, Streamlit

**Evaluation Plan:** Test on a small Kaggle / FaceForensics++ subset and report accuracy, false positive rate, and a confusion matrix. Document failure cases.

