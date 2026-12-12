# Deepfake Detector

## Installation

Clone the repository:

```bash
git clone https://github.com/priyanshi-717/Deepfake-Detector-TL.git
cd Deepfake-Detector-TL
```

Install dependencies:

```bash
pip install -r requirements.txt
```



### 📖 Detailed Description

AI-generated faces and deepfake videos are everywhere today. In this project, you will build a **Deepfake Detection Web App** that takes an image or short video, extracts faces frame-by-frame, and predicts whether the media is **Real or AI-Manipulated**, highlighting suspicious confidence scores.

**1st-Year Friendly Approach:** You do **not** need to train massive Vision Transformers from scratch! You will start by learning how face detection and pre-trained deep learning models work (using HuggingFace / PyTorch), build an end-to-end **Streamlit or Gradio web app**, and then optionally fine-tune or compare two models in Week 3.

### 🎯 Pre-requisites & What You’ll Learn

- **Pre-requisites:** Basic Python. Curiosity about AI & Computer Vision—all ML/PyTorch basics are covered in Week 1!
- **What You’ll Learn:** Video/image processing with OpenCV, face cropping (MediaPipe/MTCNN), using pre-trained CNN/ViT deepfake classifiers from HuggingFace, evaluating accuracy/false positives, and deploying an interactive AI demo.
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

### 📚 Learning & Implementation Resources

- **Deep Learning Basics (Beginner-Friendly):** 3Blue1Brown — Neural Networks · PyTorch 60-Minute Blitz
- **Pre-Trained Models & Hosting:** HuggingFace Transformers Docs · Streamlit Quickstart
- **Face Extraction:** MediaPipe Face Detector (Python)
- **Datasets (Small Samples):** Kaggle Deepfake Detection Datasets

---

### 📦 Deliverables

- [ ]  End-to-end face-extraction + Real/Fake classification pipeline (image + short video)
- [ ]  Deployed Streamlit / HuggingFace Spaces web app
- [ ]  GitHub repo with accuracy notes + 2-minute demo video
## Proposed Methodology

### 1. Project Overview

The objective of this project is to develop a Deepfake Detection System capable of identifying manipulated facial images and videos. The system will analyze facial features and visual patterns using deep learning techniques to classify the input media as Real or Fake.

### 2. Proposed Approach

The implementation will follow a modular pipeline:

**A. Input Processing**
- Accept image and short video uploads from users.
- Validate the uploaded file format.
- Extract frames from videos using OpenCV.

**B. Face Detection and Preprocessing**
- Detect faces in images and extracted video frames using a suitable face detection method such as MediaPipe or MTCNN.
- Crop and resize detected faces to match the input requirements of the classification model.
- Apply the necessary normalization and preprocessing.

**C. Deepfake Classification**
- Explore pretrained deepfake detection models available through Hugging Face and PyTorch.
- Use a suitable pretrained CNN or Vision Transformer-based classifier.
- Generate prediction scores for each processed face or frame.
- Evaluate model performance before finalizing the model selection.

**D. Video-Level Prediction**
- Analyze multiple sampled frames from the uploaded video.
- Aggregate individual frame-level prediction scores to obtain an overall video-level prediction.
- Examine variations in predictions across frames to identify potentially manipulated content.

**E. Result Visualization**
- Display the predicted class (Real or Fake).
- Show the corresponding confidence score.
- Present frame-level results for video inputs wherever applicable.

### 3. Technology Stack

- **Programming Language:** Python
- **Deep Learning:** PyTorch, Hugging Face Transformers
- **Computer Vision:** OpenCV, MediaPipe / MTCNN
- **Web Application:** Streamlit
- **Development Environment:** VS Code / Google Colab

### 4. Model Evaluation

The model will be evaluated using publicly available deepfake datasets or permitted benchmark samples.

Evaluation metrics will include:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

Special attention will be given to false positives and false negatives to understand the model's limitations.

### 5. Expected Outcome

The expected outcome is an interactive web application that accepts facial images and short videos, processes the input through a deepfake detection pipeline, and displays Real/Fake predictions with confidence scores.

The final implementation and model selection will be refined based on experimental results and performance evaluation.