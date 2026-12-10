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

## Proposed Methodology

The basic idea is to build a system that can take an image or video as input and determine whether it contains manipulated or AI-generated content. We plan to approach this in stages, starting with existing deepfake detection models and gradually improving the system based on the results.

### 1. Input Processing
The system will accept images and short videos uploaded by the user. OpenCV can be used to load images and extract frames from videos. The inputs will then be resized and processed into a format suitable for the detection models.

### 2. Face Detection and Frame Extraction
Since most deepfake manipulations involve faces, the next step will be to identify and extract faces from the input.
- For videos, we will sample frames at regular intervals instead of processing every frame.
- Face detection can be done using tools such as MediaPipe or MTCNN.
- The detected faces will be cropped and resized before being passed to the classification model.
- In cases where multiple faces are present, each face will be analysed separately.

### 3. Deepfake Detection
For the actual classification, we plan to experiment with pre-trained deep learning models available through PyTorch and Hugging Face.
- We will start by exploring existing CNN-based models and Vision Transformers (ViT) that have been trained for deepfake detection.
- The models will be used to classify the extracted faces as real or fake.
- We will initially focus on getting a working baseline using an existing model. Depending on its performance, we can look into fine-tuning it or trying other models.

### 4. Combining Predictions
For images, the prediction for each detected face will be used to generate the result.

For videos, predictions from the sampled frames will be combined to arrive at an overall result. We can initially experiment with averaging the confidence scores across frames and see how well that works. Keeping the individual frame predictions will also help us identify which parts of a video are more likely to have been manipulated.

### 5. Testing and Evaluation
We will need to test the system on datasets containing both real and manipulated media. FaceForensics++ and Celeb-DF are two datasets that can be explored for this purpose.

We will compare the model's predictions with the actual labels and evaluate its performance using accuracy, precision, recall and F1-score. We will also look at false positives and false negatives to understand where the detector is going wrong.

### 6. User Interface
Once the basic detection pipeline is working, we plan to build a simple interface using Streamlit or Gradio. Users should be able to upload an image or video and view the result without having to interact with the underlying code. Along with the final prediction, we can also display confidence scores and frame-level results for videos.

### 7. Possible Improvements
After getting the initial version working, we can explore a few improvements:
- Comparing different detection models to find which performs better.
- Fine-tuning a pre-trained model if the initial results are not satisfactory.
- Exploring temporal information across video frames instead of relying only on individual frame predictions.
- Testing how well the detector works on compressed, low-resolution and otherwise altered media.

This is an initial plan, and the exact models and techniques will be decided as we explore the available options and evaluate their performance.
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
