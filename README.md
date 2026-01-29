# Monolithic Fest Application (FastAPI)
This project demonstrates a monolithic web application using FastAPI, simulating a college fest system with features like registration, login, events, and checkout.

## The goal is to:
- Observe how failures affect the entire system in a monolithic architecture.
- Fix intentional bugs.
- Optimize routes using basic performance improvements.
- Perform load testing using Locust.

## Tech Stack: 
- Python
- FastAPI
- SQLite
- Uvicorn
- Locust

## ⚙️ Setup Instructions

### 1. Create and activate virtual environment
```bash
python -m venv .venv
source .venv/bin/activate      # Mac/Linux
.\.venv\Scripts\activate      # Windows
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Initialize database
```bash
python insert_events.py
```

### 4. Run the server
```bash
uvicorn main:app --reload
```
If uvicorn is not recognized:
```bash
python -m uvicorn main:app --reload
```

## Learning Objectives
- Understand monolithic architecture  
- Observe single point of failure  
- Perform load testing  
- Optimize backend routes  
- Analyze performance bottlenecks  
