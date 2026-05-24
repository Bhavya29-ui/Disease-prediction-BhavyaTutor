# 🧠 Disease Prediction System

![Python](https://img.shields.io/badge/Python-3.9-blue)
![Flask](https://img.shields.io/badge/Flask-WebApp-green)
![License](https://img.shields.io/badge/License-MIT-yellow)
![Contributions Welcome](https://img.shields.io/badge/Contributions-Welcome-brightgreen)

An **ML-powered educational web application** that demonstrates how **Machine Learning, Bayesian Probability, and AI** can be used to estimate disease likelihood based on symptoms and diagnostic test results.

This project is designed to make **diagnostic reasoning transparent, interactive, and beginner-friendly** for students, researchers, and developers exploring medical AI concepts.

---

# ⚠️ Disclaimer

> **Educational Use Only**

This project is intended strictly for **learning, research, and demonstration purposes**.  
It is **not a medical tool** and must **not** be used for real-world diagnosis or treatment decisions.

Always consult a qualified healthcare professional for medical advice.

---

# ✨ Core Highlights

- 🔬 Combines **Machine Learning + Bayesian Inference**
- 📊 Visual comparison of **Prior vs Posterior Probabilities**
- 🤖 AI-powered explanations & next-step recommendations
- 🌐 Multi-language support (English, Hindi, Gujarati, Tamil)
- 🌙 Dark mode for accessibility
- 📘 Beginner-friendly educational explanations

---

# 📑 Table of Contents

- [Quick Start Guide](#-quick-start-guide)
- [Key Features](#-key-features)
- [Project Structure](#-project-structure)
- [Getting Started](#️-getting-started-detailed)
- [Using AI-Powered Recommendations](#-using-ai-powered-recommendations)
- [Bayes’ Theorem Explained](#-bayes-theorem-explained)
- [Troubleshooting](#-troubleshooting)
- [Privacy & Data Handling](#-privacy--data-handling)
- [Dataset & Model](#-dataset--model)
- [Contributing](#-contributing)
- [License](#-license)

---

# 🚀 Quick Start Guide

## 🌐 View Online (Instant)

Open in your browser:

👉 https://disease-prediction-nwnu.onrender.com

---

## 💻 Run Locally

```bash
git clone https://github.com/aliviahossain/Disease-prediction.git

cd Disease-prediction

pip install -r requirements.txt

python run.py
```

Open in your browser:

👉 http://127.0.0.1:5001/

That’s it 🎉

---

# 📌 Key Features

## 📘 Educational Features

- Clear explanations of Prior, Likelihood, and Posterior Probability
- Step-by-step visualization of Bayes’ Theorem
- Interactive probability sliders for experimentation
- Built-in glossary and help section

---

## 🤖 ML Features

- Symptom-based disease prediction
- Disease selection with predefined symptom sets
- ML-generated probability scores
- Risk categorization (Low / Medium / High)

---

## 🧠 AI Features

- AI-powered interpretation of probability results
- Suggested next steps (consultation, testing, lifestyle review)

### 🌐 Supported Languages

- 🇬🇧 English
- 🇮🇳 Hindi
- 🇮🇳 Gujarati
- 🇮🇳 Tamil

Powered by Google Gemini API.

---

# 🗂️ Project Structure

```bash
Disease-prediction/
├── run.py
├── dashboard.py
├── requirements.txt
├── hospital_data.csv
├── backend/
│   ├── routes/
│   ├── models/
│   ├── utils/
│   ├── static/
│   └── templates/
├── README.md
├── LICENSE
└── Scalability_report.txt
```

---

# 🛠️ Getting Started (Detailed)

## 1️⃣ Create a Virtual Environment

```bash
python -m venv venv
```

### Activate Environment

#### Windows

```bash
venv\Scripts\activate
```

#### macOS/Linux

```bash
source venv/bin/activate
```

---

## 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 3️⃣ Run the Application

```bash
python run.py
```

---

# 🤖 Using AI-Powered Recommendations

Enable Gemini AI (Optional but Recommended).

## Step 1: Get an API Key

Get your free API key from Google AI Studio.

---

## Step 2: Configure the API Key

### Using `.env` file (Recommended)

```env
GEMINI_API_KEY=your_api_key_here
```

### Or via environment variable

```bash
export GEMINI_API_KEY=your_api_key_here
```

---

# 🧮 Bayes’ Theorem Explained

Bayes’ Theorem updates the probability of a condition after observing new evidence such as a diagnostic test result.

## Formula

```java
P(A|B) = [P(B|A) × P(A)] / [P(B|A) × P(A) + P(B|¬A) × P(¬A)]
```

### Where

- **P(A)** → Prior probability
- **P(B|A)** → Sensitivity
- **P(B|¬A)** → False positive rate
- **P(A|B)** → Posterior probability

This project visualizes this probability shift using interactive explanations and charts.

---

# 🔧 Troubleshooting

## AI Not Working?

- Ensure `GEMINI_API_KEY` is configured
- Restart the application
- Check internet connectivity
- Verify API quota availability

---

## App Not Starting?

- Confirm Python ≥ 3.9
- Reinstall dependencies
- Activate the virtual environment

---

# 🔒 Privacy & Data Handling

- All image processing and probability calculations are performed locally
- No personal data is stored or transmitted
- AI requests only include probability values (no personal identity information)

---

# 📊 Dataset & Model

## Eye Disease Dataset

Dataset Source:
https://www.kaggle.com/datasets/gunavenkatdoddi/eye-diseases-classification

Includes:

- Normal Eyes
- Glaucoma
- Diabetic Retinopathy
- Cataract

---

## Skin Disease Dataset

Dataset Source:
https://www.kaggle.com/datasets/ismailpromus/skin-diseases-image-dataset

Includes:

- Atopic Dermatitis
- Basal Cell Carcinoma
- Eczema
- Melanoma
- Psoriasis
- Viral/Fungal Skin Infections

---

## Model Architecture

- CNN-based architecture inspired by ResNet
- Based on:
  *He et al., 2016 — Deep Residual Learning for Image Recognition*

---

# 🤝 Contributing

Contributions are welcome!

To contribute:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push the branch
5. Open a Pull Request

Please ensure your changes are clear, well-documented, and aligned with the project goals.

---

# 📜 License

This project is licensed under the MIT License.

See the LICENSE file for details.

---

# 🙌 Acknowledgements

Created and maintained by Alivia Hossain.

⭐ If you find this project useful, consider giving it a star!
