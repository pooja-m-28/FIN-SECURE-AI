# 🛡️ FinSecure AI
### End-to-End AI-Powered Financial Fraud Detection & Secure Transaction Monitoring System

<p align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi)
![XGBoost](https://img.shields.io/badge/XGBoost-ML-orange?style=for-the-badge)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-success?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-red?style=for-the-badge)

</p>

---

# 01 Project Overview

FinSecure AI is an intelligent Financial Fraud Detection System that leverages Machine Learning and Explainable AI to identify fraudulent financial transactions in real time. The system integrates advanced feature engineering, an XGBoost prediction model, REST APIs, and interactive dashboards to assist analysts in monitoring suspicious activities efficiently.

The project has been designed as a scalable and production-ready solution capable of processing transaction data, detecting anomalies, and providing AI-generated explanations for every prediction.

---

# 02 System Architecture

```text
                                        FinSecure AI

 ┌─────────────────────────────────────────────────────────────────────────────────────┐
 │                                                                                     │
 │                         Financial Transaction Dataset                               │
 │                                                                                     │
 └─────────────────────────────────────────────────────────────────────────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │      Data Preprocessing         │
                      │ Remove Null Values              │
                      │ Encode Transaction Types        │
                      │ Clean Dataset                   │
                      └─────────────────────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │      Feature Engineering        │
                      │ Behaviour Features             │
                      │ Balance Features               │
                      │ Time Features                  │
                      └─────────────────────────────────┘
                                       │
                                       ▼
                      ┌─────────────────────────────────┐
                      │       XGBoost Model             │
                      │ Fraud Prediction                │
                      │ Probability Score               │
                      └─────────────────────────────────┘
                                       │
                  ┌────────────────────┴────────────────────┐
                  ▼                                         ▼
       ┌─────────────────────┐                  ┌──────────────────────┐
       │ Explainable AI      │                  │ FastAPI REST API     │
       │ LLM Explanations    │                  │ Prediction Endpoints │
       └─────────────────────┘                  └──────────────────────┘
                  │                                         │
                  └────────────────────┬────────────────────┘
                                       ▼
                        ┌────────────────────────────┐
                        │ Interactive Web Dashboard  │
                        │ Analyst Monitoring         │
                        │ Real-Time Scanner          │
                        └────────────────────────────┘
```

---

# 03 Key Features

- 💳 AI-powered Fraud Detection
- 🤖 XGBoost Machine Learning Model
- 📊 Interactive Web Dashboard
- ⚡ Real-Time Transaction Monitoring
- 🔍 Explainable AI (XAI)
- 🌐 FastAPI REST APIs
- 📈 Feature Engineering Pipeline
- 📉 Fraud Probability Prediction
- 📂 Batch & Single Transaction Prediction
- 🧪 Automated Test Cases
- 🔄 Real-Time Scanner
- 📑 Model Metadata & Statistics

---

# 04 Tech Stack

## Programming Language

- Python

## 05 Machine Learning

- XGBoost
- Scikit-Learn
- NumPy
- Pandas

## 06 Backend

- FastAPI

## 07 Frontend

- HTML5
- CSS3
- JavaScript

## 08 Development Tools

- Git
- GitHub
- VS Code

---

# 📂 Project Structure

```text
FINSECURE-AI/

│
├── api/
│   ├── main.py
│   ├── predictor.py
│   ├── realtime_scanner.py
│   ├── schemas.py
│   └── xai_engine.py
│
├── frontend/
│   ├── index.html
│   └── realtime.html
│
├── src/
│   ├── preprocess.py
│   ├── feature_engineering.py
│   ├── train_model.py
│   └── evaluate_model.py
│
├── tests/
│   ├── test_api.py
│   ├── test_features.py
│   └── test_integration.py
│
├── requirements.txt
├── .env.example
└── README.md
```

---

# ⚙️ Workflow

```
Transaction Dataset

        │

        ▼

Data Cleaning

        │

        ▼

Feature Engineering

        │

        ▼

Model Training

        │

        ▼

Fraud Prediction

        │

        ▼

Explainable AI

        │

        ▼

REST API

        │

        ▼

Interactive Dashboard
```

---

# 🚀 Installation

```bash
git clone https://github.com/YOUR_USERNAME/FINSECURE-AI.git

cd FINSECURE-AI

pip install -r requirements.txt
```

Run

```bash
python src/preprocess.py
```

Train

```bash
python src/train_model.py
```

Start API

```bash
uvicorn api.main:app --reload
```

---

# 📡 API Endpoints

| Method | Endpoint | Description |
|----------|-------------|----------------|
| POST | /predict | Predict Fraud |
| POST | /predict/batch | Batch Prediction |
| GET | /health | Health Check |
| GET | /model/info | Model Details |
| GET | /stats/summary | Statistics |
| WS | /ws/scan | Live Scanner |
| WS | /ws/stats | Live Statistics |

---

# 📊 Machine Learning Pipeline

```
Dataset
    │
    ▼
Cleaning
    │
    ▼
Feature Engineering
    │
    ▼
Train/Test Split
    │
    ▼
XGBoost Training
    │
    ▼
Evaluation
    │
    ▼
Prediction API
```

---

# 📈 Highlights

✔ Production Ready

✔ FastAPI Backend

✔ Explainable AI

✔ Real-Time Monitoring

✔ Fraud Analytics Dashboard

✔ Modular Architecture

✔ REST APIs

✔ WebSocket Integration

---

# 🎯 Future Enhancements

- Cloud Deployment
- Docker Support
- Kubernetes Scaling
- Kafka Streaming
- Multi-Model Ensemble
- Deep Learning Integration
- User Authentication
- CI/CD Pipeline

---

# 👨‍💻 Team

Developed as a Final Year Engineering Project.

---

# 📄 License

This project is intended for educational and academic purposes.

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a Star ⭐

Build with ❤️ by  FinsecureAI Team, "FINSECURE-AI"

</div>
