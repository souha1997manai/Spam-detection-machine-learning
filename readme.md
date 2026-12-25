# Email & SMS Spam Classifier API

An end-to-end **AI-powered Cybersecurity** project that detects spam and phishing messages in real time using **NLP (TF-IDF)**, **Multinomial Naive Bayes**, **FastAPI**, and a lightweight web interface.

[Python]3.12
[FastAPI]
[Scikit-learn] ML pipeline

---

## Overview

Spam and phishing messages rely on social engineering to steal sensitive data or distribute malicious links. Static rules quickly fall behind continuously evolving spam tactics. This project provides a modular, machine-learning-based first line of defense:

* **Text Vectorization:** `TfidfVectorizer` (lowercasing + English stop-word removal)
* **Classifier:** `MultinomialNB` (fast, probabilistic supervised learning ML model)
* **Deployment:** Serialized `joblib` pipeline served via **FastAPI** & **Uvicorn**
* **Validation:** Request/response schemas enforced with **Pydantic** + interactive **Swagger UI**
* **Frontend:** CORS-enabled **HTML / CSS / JavaScript** web app

---

##  Model Performance

Trained on the `mail_data.csv` dataset inside a reproducible Scikit-learn `Pipeline` (`artifacts/spam_pipeline.joblib`):

| Metric | Score | Meaning |
| :--- | :---: | :--- |
| **Accuracy** | **96.95%** | Overall proportion of correctly classified messages |
| **Spam Precision** | **1.00** | Zero legitimate (`HAM`) messages falsely blocked (0 false positives) |
| **Spam Recall** | **~0.77** | ~77% of actual spam messages detected |

> **Why high precision?** Blocking an important legitimate email by mistake (*false positive*) is more costly than letting a borderline promotional message through (*false negative*).

### Evaluation Matrix
![Confusion Matrix](assets/confusion_matrix.png)

---

## 🖥️ Live Demo & Screenshots
<img width="917" height="592" alt="Capture d’écran 2026-12-25 051747" src="https://github.com/user-attachments/assets/c25342c3-2212-4cd4-afb5-2f62ef4ffd67" />


### Swagger UI (`POST /predict`)
![Swagger UI](assets/swagger_ui.png)

<img width="1865" height="955" alt="Capture d’écran 2026-12-25 044805" src="https://github.com/user-attachments/assets/15a5d705-90f0-4dc6-894c-1924a60ad725" />

<img width="1102" height="897" alt="Capture d’écran 2026-12-25 045623" src="https://github.com/user-attachments/assets/6332531b-d269-46d0-89c6-a15409dde372" />


### Web Interface (`index.html`)
![Web UI](assets/web_ui_spam.png)

<img width="1461" height="1072" alt="image" src="https://github.com/user-attachments/assets/ee9b85fb-f494-4804-8008-f89e70c0fd5c" />


### Sample Test Results
| Message | Prediction | Spam Prob. | Notes |
| :--- | :---: | :---: | :--- |
| *"FREE entry in a WHEEL to win Festival tickets 21st Sept. Text FRee to 87121..."* | **SPAM** | 68.82% | Classic SMS spam keywords |
| *"URGENT! You won a free iPhone 15. Click here to claim now!"* | **SPAM** | 64.58% | High-weight urgency terms |
| *"you won the lottery !! 1 send 11111 to confirm"* | **HAM** | 12.00% | False negative (short / unseen shortcode) |
| *"hey we want to talk about our new online education offers that go to 40% off..."* | **HAM** | 4.51% | False negative (polite marketing tone) |

---

## 🚀 Getting Started

### 1. Clone the repository
```bash
git clone [https://github.com/YOUR_USERNAME/email-sms-spam-classifier.git](https://github.com/YOUR_USERNAME/email-sms-spam-classifier.git)
cd email-sms-spam-classifier
2. Install dependenciesBashpip install -r requirements.txt
3. Run the FastAPI backendBashuvicorn app.main:app --reload
The API will be live at http://127.0.0.1:8000 and Swagger UI at http://127.0.0.1:8000/docs.4. Launch the web interfaceDouble-click index.html to open it in your browser, paste any email or SMS message, and click Analyze Message.🔌 API UsageEndpoint: POST /predictRequest:{
  "text": "URGENT! You won a free iPhone 15. Click here to claim now!"
}
Response (200 OK):{
  "label": "SPAM",
  "is_spam": true,
  "spam_probability": 64.58
}
🔮 Future ImprovementsAdd N-grams (ngram_range=(1, 2)) to capture phrases like "40% off" and "claim now".Merge SMS data with modern email spam datasets for better generalization on marketing emails.Explore deep learning / Transformer models (e.g., BERT / DistilBERT) for stronger context awareness.Containerize the application with Docker and deploy to the cloud.
