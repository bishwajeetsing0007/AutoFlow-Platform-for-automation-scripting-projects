# Automation & Scripting Platform
# AutoFlow Platform

AutoFlow Platform is an automation and scripting backend designed to reduce manual effort by orchestrating
background tasks, data processing pipelines, REST APIs, and lightweight ML inference services.

---

## Features
- Scheduled and event-driven automation
- REST APIs with authentication
- Background task orchestration
- Data processing and cleanup pipelines
- Lightweight ML inference (TensorFlow Lite)
- SQLite persistence with Firebase cloud sync
- Third-party API integrations

---

## Architecture
- Automation Services (Python)
- REST API Layer
- ML Inference Services
- SQLite + Firebase
- External API & webhook integrations

---

## Tech Stack
Python, REST APIs, SQLite, Firebase, TensorFlow Lite

---

## Run Locally
```bash
pip install -r services/api_service/requirements.txt
python services/api_service/app/main.py
