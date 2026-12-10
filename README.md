<!-- README crafted with an animated SVG kit: pure SVG + CSS, no JavaScript, so it renders on GitHub. -->
<div align="center">

<a href="https://manupoonia78.github.io/#Facial_Gesture_Recognition"><img src=".github/assets/banner.svg" width="100%" alt="Face & Smile: Real-time face, eye, smile and hand detection from a webcam."></a>

<br>

  <a href="#-quick-start"><img src=".github/assets/btn-start.svg" height="48" alt="Run it"></a>
  <a href="#-how-it-works"><img src=".github/assets/btn-how.svg" height="48" alt="How it works"></a>

<br><br>

<img src="https://img.shields.io/github/languages/top/manupoonia78/Facial_Gesture_Recognition?style=flat-square&color=F472B6&labelColor=0B1118" alt="Top language">
<img src="https://img.shields.io/github/last-commit/manupoonia78/Facial_Gesture_Recognition?style=flat-square&color=F472B6&labelColor=0B1118" alt="Last commit">
<img src="https://img.shields.io/github/stars/manupoonia78/Facial_Gesture_Recognition?style=flat-square&color=F472B6&labelColor=0B1118" alt="Stars">
<img src="https://img.shields.io/github/license/manupoonia78/Facial_Gesture_Recognition?style=flat-square&color=F472B6&labelColor=0B1118" alt="License">

</div>

<h3 align="center">Point a webcam at yourself. Faces, eyes, smiles and hands get boxed in real time.</h3>

## 🧭 How it works

```mermaid
%%{init: {'theme':'base','themeVariables':{'primaryColor':'#0B1118','primaryTextColor':'#F0F6FC','primaryBorderColor':'#F472B6','secondaryColor':'#111A24','tertiaryColor':'#0B1118','lineColor':'#22D3EE','textColor':'#8B949E','fontFamily':'ui-monospace,SFMono-Regular,Menlo,monospace','fontSize':'14px','clusterBkg':'#0B111800','clusterBorder':'#F472B6','edgeLabelBackground':'#0B1118'}}}%%
flowchart LR
  W["📷 Webcam frame"] --> G["Grayscale"]
  G --> F["Face cascade<br/>haarcascade_frontalface"]
  F --> ROI["Face region"]
  ROI --> E["Eye cascade"]
  ROI --> S["Smile detection"]
  G --> H["Hand cascade<br/>hand.xml"]
  E & S & H --> D["Draw boxes<br/>on the live frame"]
```

Classic **Viola–Jones Haar cascades**: no GPU, no training, runs in real time on a laptop CPU. Faces are found first, then eyes and smiles are searched only inside each face, which keeps it fast and cuts false positives.

## 🚀 Quick start

```bash
git clone https://github.com/manupoonia78/Facial_Gesture_Recognition.git && cd Facial_Gesture_Recognition
pip install opencv-python
python face_recognition_commented.py     # faces + eyes, every line explained
python hand_detection.py                 # hands
```

Press **q** to quit.

| Script | Detects |
|---|---|
| `face_recognition_commented.py` / `_nocomment.py` | Faces and eyes (annotated and clean versions) |
| `face_detection.py` | Faces and smiles |
| `hand_detection.py` | Hands, using `hand.xml` |

---

<div align="center">

<a href="https://manupoonia78.github.io/"><img src=".github/assets/btn-portfolio.svg" height="48" alt="Interactive portfolio"></a>
<a href="https://github.com/manupoonia78"><img src=".github/assets/btn-more.svg" height="48" alt="More projects"></a>

<sub>Made by <a href="https://github.com/manupoonia78">Manu</a>. Explore every project in the <a href="https://manupoonia78.github.io/">interactive portfolio</a>.</sub>

</div>
