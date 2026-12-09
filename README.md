# Deepfake Detector

A web app that takes an image or a short video and says whether it is likely manipulated, with a confidence score and the reason.

> **Status:** initial proposal. The methodology may change as results come in.

## The problem

"Deepfake" covers several different kinds of fake, and each leaves different traces. One classifier is unlikely to catch them all, so this project uses a separate detector for each kind.

| Detector | Catches | Input |
| --- | --- | --- |
| Face swap | Swapped or re-enacted faces | Images and videos with a face |
| AI-generated image | Pictures made entirely by AI | Images |
| Lip-sync | Lips changed to match different speech | Videos with a speaking face |
| AI-generated video | Clips made entirely by AI | Videos |

## How it works

1. **Prepare:** check the file, sample frames, and find, track and crop every face.
2. **Detect:** run the detectors that apply to this file.
3. **Decide:** combine their scores into one verdict: *Likely manipulated*, *No manipulation found* or *Unsure*.

## Proposed methods

| Part | Starting point |
| --- | --- |
| Face detection | SCRFD |
| Face swap | [TwinD](https://arxiv.org/abs/2611.25935) |
| AI-generated image | [DDA](https://arxiv.org/abs/2505.14359) |
| Lip-sync | [LipDA](https://arxiv.org/abs/2610.08417) |
| AI-generated video | [CaDet](https://arxiv.org/abs/2611.21114) |

Each detector starts from a published method. The goal is to test it on low-quality, compressed media, like videos forwarded on WhatsApp, and improve it where it fails.

## Roadmap

| Step | Goal |
| --- | --- |
| 1 | Media preparation: frames and face crops from any upload |
| 2 | Face swap detector |
| 3 | AI-generated image detector |
| 4 | Lip-sync detector |
| 5 | AI-generated video detector |
| 6 | Web app on Hugging Face Spaces, accuracy report and demo video |

## Evaluation

- AUROC, accuracy, confusion matrix and false-alarm rate
- Fakes from generators not seen in training
- Clean files and compressed copies
- Examples of where the detector fails

## Stack

Python, PyTorch, OpenCV, Hugging Face and Gradio. Models are trained on Kaggle. Model weights and datasets are not stored in this repository.
