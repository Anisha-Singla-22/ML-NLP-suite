<!-- ████████████████████████████████  HEADER  ████████████████████████████████ -->

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=11,19,27&height=260&section=header&text=ML%20%26%20NLP%20Suite&fontSize=66&fontColor=ffffff&fontAlignY=40&desc=7%20Mini-Projects%20%E2%80%A2%20Classification%20%E2%80%A2%20NLP%20%E2%80%A2%20Recommenders%20%E2%80%A2%20Computer%20Vision&descAlignY=62&descSize=18&animation=fadeIn&stroke=F472B6&strokeWidth=1" width="100%"/>

<!-- ████████████████████████████████  TYPING  ████████████████████████████████ -->

<div align="center">

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=800&color=F472B6&center=true&vCenter=true&multiline=false&repeat=true&width=760&height=50&lines=7+Self-Contained+Projects+%C2%B7+1+Repository+%F0%9F%93%9A;TF-IDF+%2B+SGD+%E2%86%92+85%25+%C2%B7+LDA+%C2%B7+CRF+%C2%B7+GRU+%C2%B7+OpenCV+%E2%9A%A1;Text+Classification+%C2%B7+Topic+Modelling+%C2%B7+NER+%C2%B7+Recommenders+%F0%9F%A7%A0;Summarization+%C2%B7+Image+Segmentation+%C2%B7+Real-Time+Video+%F0%9F%8E%AC)](https://git.io/typing-svg)

</div>

<br/>

<!-- ████████████████████████████████  BADGES  ████████████████████████████████ -->

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.9+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![sklearn](https://img.shields.io/badge/scikit--learn-ML_Pipeline-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![Gensim](https://img.shields.io/badge/Gensim-LDA_Word2Vec-F472B6?style=for-the-badge)](https://radimrehurek.com/gensim/)
[![OpenCV](https://img.shields.io/badge/OpenCV-Computer_Vision-5C3317?style=for-the-badge&logo=opencv&logoColor=white)](https://opencv.org)
[![spaCy](https://img.shields.io/badge/spaCy-NLP-09A3D5?style=for-the-badge)](https://spacy.io)
[![Projects](https://img.shields.io/badge/Projects-7_Notebooks-22C55E?style=for-the-badge)](.)

</div>

<br/>

---

<!-- ████████████████████████████████  ABOUT  ████████████████████████████████ -->

## 🧠 What This Suite Covers

```python
class MLNLPSuite:
    def __init__(self):
        self.author  = "Anisha Singla"
        self.purpose = "Portfolio + reference — core ML, NLP, and CV concepts end-to-end"

    @property
    def projects(self):
        return {
            "01_text_classification"  : "TF-IDF + SGD → 85% accuracy · 20-Newsgroups",
            "02_topic_modelling"      : "LDA · 20 topics · coherence + pyLDAvis",
            "03_prescription_parser"  : "CRF sequence labelling · medical NER",
            "04_movie_recommender"    : "Content + Collaborative + Hybrid · MovieLens",
            "05_summarization"        : "TextRank · LexRank · Luhn · LSA + ROUGE",
            "06_image_segmentation"   : "Otsu · Adaptive · Riddler-Calvard thresholding",
            "07_cartoonify"           : "Haar cascade + bitwise compositing · real-time video",
        }

    def philosophy(self):
        return "Every notebook is independent and runnable on its own."
```

---

<!-- ████████████████████████████████  PROJECT OVERVIEW  ████████████████████████████████ -->

## 📦 Project Overview

<div align="center">

| # | Project | Dataset | Best Result | Key Tech |
|:---:|:---|:---|:---:|:---|
| 01 | Text Classification | 20-Newsgroups (857 train) | **85% acc** | TF-IDF · SGDClassifier · Word2Vec |
| 02 | News Topic Modelling | 20-Newsgroups JSON (~11k) | 20 topics | LDA · Gensim · pyLDAvis |
| 03 | Prescription Parser | Custom hand-labelled NER | F1 reported | CRF · sklearn-crfsuite · POS tags |
| 04 | Movie Recommender | MovieLens ml-100k | RMSE reported | SVD · MF-SGD · TuriCreate · Surprise |
| 05 | Text Summarization | Wikipedia (live URL) | ROUGE scored | TextRank · LexRank · Luhn · LSA |
| 06 | Image Segmentation | `ballon.jpg` · `flower.jpg` | Visual masks | Otsu · Adaptive · Riddler-Calvard |
| 07 | Cartoonify | Live webcam + `mickey.jpeg` | Real-time video | Haar cascade · bitwise compositing |

</div>

---

<!-- ████████████████████████████████  PROJECTS  ████████████████████████████████ -->

## 🔍 Project 1 — Text Classification

**Dataset:** `alt.atheism` + `talk.religion.misc` — 857 train / 570 test (20-Newsgroups)

**3 representations × 5 classifiers = 15 model comparisons:**

<div align="center">

| Representation | Best Classifier | Accuracy |
|:---|:---|:---:|
| TF-IDF | SGDClassifier | **~85%** |
| TF-IDF | Linear SVC | ~83% |
| Word2Vec (300-dim avg) | Logistic Regression | Lower |
| CountVectorizer | Various | Lower |

</div>

> TF-IDF clearly wins over averaged Word2Vec for this task — bag-of-words captures the discriminative vocabulary better than dense embeddings.

---

## 📰 Project 2 — News Topic Modelling

**Dataset:** 20-Newsgroups JSON · ~11k posts · loaded via pandas

**Pipeline:** Clean → Bigrams → Lemmatise (spaCy) → LDA (`num_topics=20`, `alpha='auto'`) → Evaluate with perplexity + coherence (`c_v`) → Visualise with pyLDAvis

> Twenty interpretable topics with top keywords + interactive HTML visualisation.

---

## 💊 Project 3 — Prescription Parser

**Task:** Tag tokens in phrases like *"take 2 tablets for 5 days"* → `Method` · `Qty` · `Form` · `Duration` · `DurationUnit`

**Model:** Conditional Random Field (`lbfgs`, `max_iterations=100`, `all_possible_transitions=True`)

**Features per token:** lowercase / uppercase / digit flags · suffixes + prefixes · POS of current + prev + next · sentence boundary markers

---

## 🎬 Project 4 — Movie Recommender

**Dataset:** MovieLens ml-100k · `ua.base` / `ua.test` split

<div align="center">

| Approach | Method |
|:---|:---|
| **Content-based** | TF-IDF metadata → TruncatedSVD → cosine similarity |
| **Collaborative (custom)** | Matrix factorisation class `MF` trained with SGD |
| **Collaborative (library)** | `surprise.SVD` — reports RMSE |
| **Popularity** | TuriCreate `popularity_recommender` |
| **Item similarity** | TuriCreate `item_similarity_recommender` |
| **Hybrid** | Blend content + collaborative scores → top-K per user |

</div>

---

## 📝 Project 5 — Text Summarization

**Dataset:** Wikipedia article on *Automatic Summarization* — fetched live via `sumy.parsers.html.HtmlParser`

**4 algorithms · 5 sentences each · evaluated with ROUGE:**

<div align="center">

| Algorithm | Approach |
|:---|:---|
| **TextRank** | PageRank over sentence similarity graph |
| **LexRank** | Graph-based · cosine TF-IDF between sentences |
| **Luhn** | Frequency heuristic on significant words |
| **LSA** | Latent Semantic Analysis via SVD on term-sentence matrix |

</div>

---

## 🖼️ Project 6 — Image Segmentation

**Dataset:** `ballon.jpg` · `flower.jpg`

**5 thresholding strategies compared:**

<div align="center">

| Method | Type |
|:---|:---|
| `cv2.threshold` THRESH_BINARY | Global fixed |
| `cv2.adaptiveThreshold` mean | Local adaptive |
| `cv2.adaptiveThreshold` Gaussian | Local adaptive |
| `mahotas.thresholding.otsu` | Automatic global |
| `mahotas.thresholding.rc` | Riddler-Calvard iterative |

</div>

Binary masks → `cv2.bitwise_and` → foreground-only extracted image.

---

## 🎭 Project 7 — Cartoonify (Real-Time Video)

**Goal:** Detect faces via webcam → overlay Mickey Mouse sprite → save as `Cartoonify_Demo.mp4`

```
Load Haar cascades (face + eyes)
    ↓
Prepare Mickey sprite → grayscale → threshold → binary mask
    ↓
Webcam loop: flip + resize each frame
    ↓
detectMultiScale(scaleFactor=1.1, minNeighbors=5)
    ↓
For each face: resize Mickey → mask background → paste foreground → cv2.add
    ↓
Display live + write to .mp4 via cv2.VideoWriter
```

---

<!-- ████████████████████████████████  PIPELINE  ████████████████████████████████ -->

## 🔁 Architecture Map

```mermaid
flowchart LR
    subgraph NLP [📝 NLP Projects]
        P1[01 Text Classification\nTF-IDF · Word2Vec · 5 classifiers]
        P2[02 Topic Modelling\nLDA · bigrams · pyLDAvis]
        P3[03 Prescription Parser\nCRF · POS · feature engineering]
        P5[05 Summarization\nTextRank · LexRank · ROUGE]
    end

    subgraph RECSYS [🎬 Recommenders]
        P4[04 Movie Recommender\nContent · CF · SVD · Hybrid]
    end

    subgraph CV [🖼️ Computer Vision]
        P6[06 Image Segmentation\nOtsu · Adaptive · Bitwise masking]
        P7[07 Cartoonify\nHaar cascade · real-time video]
    end

    style NLP fill:#1a1a2a,stroke:#F472B6,color:#ffffff
    style RECSYS fill:#1a2a1a,stroke:#22C55E,color:#ffffff
    style CV fill:#2a1a1a,stroke:#F59E0B,color:#ffffff
```

---

<!-- ████████████████████████████████  TECH  ████████████████████████████████ -->

## 🛠️ Tech Stack

<div align="center">

[![Tech](https://skillicons.dev/icons?i=python,opencv)](.)

| Category | Libraries |
|:---|:---|
| **Numerical / Data** | NumPy · pandas · SciPy · Matplotlib |
| **Classical ML** | scikit-learn — vectorisers · classifiers · TruncatedSVD · metrics |
| **NLP** | NLTK · Gensim · spaCy `en_core_web_sm` · sklearn-crfsuite · Sumy · BeautifulSoup |
| **Topic Visualisation** | pyLDAvis |
| **Recommenders** | scikit-surprise · TuriCreate |
| **Computer Vision** | OpenCV (`cv2`) · mahotas · MediaPipe |
| **Evaluation** | rouge · rouge-score |

</div>

---

<!-- ████████████████████████████████  STRUCTURE  ████████████████████████████████ -->

## 🗂️ Repository Structure

```
ML_NLP_Suite/
├── Text_Classification.ipynb
├── News_Modeling.ipynb
├── Prescription_Parser.ipynb
├── Movie_Recommender.ipynb
├── Summarization.ipynb
├── Segment_Objects_from_Background.ipynb
├── Cartoonify.ipynb
├── Cartoonify_Demo.mp4          ← demo output
└── README.md
```

---

<!-- ████████████████████████████████  GETTING STARTED  ████████████████████████████████ -->

## 🚀 Getting Started

### 1️⃣ Install Dependencies

```bash
pip install numpy pandas scipy matplotlib scikit-learn gensim nltk spacy \
            sklearn-crfsuite sumy rouge rouge-score pyLDAvis \
            opencv-python mahotas mediapipe beautifulsoup4 \
            scikit-surprise
# turicreate  ← optional, large download — only needed for Movie_Recommender
```

### 2️⃣ One-Time Downloads

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
nltk.download('averaged_perceptron_tagger')
```

```bash
python -m spacy download en_core_web_sm
```

> **Word2Vec (Project 1):** Download `GoogleNews-vectors-negative300.bin` from the official Google release and place it in the project folder.
> **MovieLens (Project 4):** Download `ml-100k` and place in the project folder.

### 3️⃣ Run

```bash
jupyter notebook   # or jupyter lab
```

Open any notebook and run top to bottom. All notebooks are **independent** — no shared state, any order works.

> For Project 7 — allow webcam access and press `q` in the preview window to stop recording.

---

<!-- ████████████████████████████████  CONCEPTS  ████████████████████████████████ -->

## 💡 Concepts Covered

<div align="center">

| Domain | Concepts |
|:---|:---|
| **Text Preprocessing** | Tokenisation · stopword removal · lemmatisation · n-grams |
| **Vector Representations** | Bag-of-words · TF-IDF · Word2Vec (averaged) |
| **Classification** | Multi-model benchmarking · accuracy · precision · recall · F1 · confusion matrix |
| **Topic Modelling** | LDA · document-term matrix · perplexity · topic coherence |
| **Sequence Labelling** | CRF · POS tagging · hand-crafted features · structured prediction |
| **Recommender Systems** | Content-based · collaborative filtering · matrix factorisation · hybrid |
| **Summarisation** | Graph-based ranking · LSA · ROUGE evaluation |
| **Computer Vision** | Colour-space conversion · Gaussian filtering · Otsu · adaptive thresholding |
| **Real-Time Video** | Haar cascade detection · bitwise compositing · VideoWriter |

</div>

---

<!-- ████████████████████████████████  FOOTER  ████████████████████████████████ -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=11,19,27&height=120&section=footer" width="100%"/>

**Anisha Singla** · ML & NLP Suite · George Brown College

[![sklearn](https://img.shields.io/badge/scikit--learn-ML-F7931E?style=flat-square&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![OpenCV](https://img.shields.io/badge/OpenCV-CV-5C3317?style=flat-square&logo=opencv&logoColor=white)](https://opencv.org)
[![Gensim](https://img.shields.io/badge/Gensim-NLP-F472B6?style=flat-square)](https://radimrehurek.com/gensim/)

> *"Seven projects. One repo. Every concept that matters."*

⭐ Star this repo if it was useful!

</div>
