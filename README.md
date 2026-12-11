# Deepfake Detector: My Plan
 
**Name:** Aashit Kumar Singh  ·  **GitHub:** aashit-base
 
*This is my starting plan. Some details may change as I build.*
 
## What I'm building
A simple website where you upload a photo or a short video and it tells you if the face looks **Real** or **Fake (AI-made)**, with a score from 0 to 100%.
 
## How it works
1. **Upload** a photo, or a video under 30 seconds.
2. **Pick frames:** for a video, take about 1 frame per second instead of every frame, so it stays fast.
3. **Find faces:** cut out each face from the frame using MediaPipe.
4. **Check each face:** a ready-made (pre-trained) deepfake model from HuggingFace gives a fake score for every face.
5. **Show the result:** Real or Fake, plus how sure the model is.
 
## My twist (what makes it different)
1. **"Where is it fake?" timeline.** For videos, the app shows a simple chart of the fake score second by second, so you can see *which part* of the video looks edited, not just one final answer.
2. **WhatsApp test.** Most fake videos people see have been forwarded and compressed many times. I'll squash test images and videos the way WhatsApp does and check if the model still catches the fakes. This shows how well it would work in real life.
 
## Tools
Python, OpenCV (video frames), MediaPipe (face finding), HuggingFace (pre-trained model), Streamlit (website), Google Colab (free GPU for testing).
 
## Weekly plan (about 6 hours a week)
| Week | What I'll do | Done when |
|---|---|---|
| 1 | Learn the basics, set up, cut faces out of a video | Faces from a sample video are saved as images |
| 2 | Add the pre-trained model and a Streamlit page | Uploading a photo gives a Real/Fake score |
| 3 | Add videos, the timeline chart and the WhatsApp test | Video works, plus a small accuracy report |
| 4 | Clean up, put it online, record the demo | Live link on HuggingFace Spaces + 2-minute video |
 
## How I'll check if it works
- Test on about 50 real and 50 fake samples from public datasets (Celeb-DF / FaceForensics++ samples on Kaggle).
- Report accuracy and a confusion matrix (how many real/fake it got right and wrong).
- Run the same test again after WhatsApp-style compression and compare.
 
## Known limits
- Pre-trained models can miss fakes made with newer tools they never saw.
- Blurry faces, side faces and dark videos may give wrong answers. I'll write down where it fails.
