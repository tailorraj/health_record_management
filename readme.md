# 🏥 Migrant Health Record System — Hackathon Challenge

### Empowering migrant workers in Kerala with portable, secure, and accessible health records.

---

## 📖 Problem Background

Kerala is home to a large population of migrant workers who often lack consistent health documentation.  
As they move between districts or states, their medical history is lost — leading to repeated testing, delayed diagnoses, and higher public health risks.

The absence of a centralized, portable, and privacy-aware health record system makes it difficult for healthcare workers to track disease trends or ensure continuity of care.

---

## 🎯 Objective

Design and prototype a **digital solution** that allows:

1. **Registration of migrant workers** and storage of their basic health records.  
2. **Easy retrieval of data** across locations (even offline).  
3. **QR-based or ID-based portability**, allowing migrants to carry their health history.  
4. **Secure and consent-based data sharing** with health authorities.  
5. **(Optional)** Dashboards or reports for disease surveillance and analytics.

Your goal: **not just to make a database**, but to build a system that *actually solves a ground problem* — public health accessibility and trust.

---

## 🧩 Key Features to Implement

You can start with the following basic modules:

| Module | Description |
|--------|--------------|
| 👤 **Patient Registry** | Register migrant worker details and basic health info. |
| 🧾 **Health Record** | Add diagnosis, vaccination, or test results. |
| 🧠 **Health ID / QR Generator** | Generate portable health card or QR for each patient. |
| 🔍 **Record Retrieval** | Fetch or scan QR to view patient summary. |
| 📊 **(Optional) Dashboard** | Visualize disease trends or vaccination rates. |

---

## ⚙️ Recommended Tech Stack

You can use any technology you are comfortable with, but below are some suggestions:

| Layer | Recommended Tools |
|-------|-------------------|
| **Backend** | Python |
| **Database** | MySQL |
| **Frontend / UI** | Tkinter |
| **QR Generation** | Python `qrcode` library or JS QR libs |
| **Analytics (optional)** | Streamlit |

---

## 🪜 Step-by-Step Development Guide

### 🧠 Step 1: Understand the Problem
- Research migrant health issues in Kerala.
- Think about user personas: migrant, health worker, health officer.
- Decide what data needs to be stored (name, age, disease history, vaccinations, etc.).

---

### 🧱 Step 2: Design the Database Schema
- Create 3–4 tables:
  - `patients` (basic info)
  - `health_records` (visits, diagnoses)
  - `users` (if you want staff login)
- Write an SQL file `db_init.sql` to create these tables.

---

### 💾 Step 3: Connect Your Backend
- Use **mysql-connector-python** or SQLAlchemy to connect Python to MySQL.
- Create a small module `db.py` to handle DB connections.
- Implement CRUD (Create, Read, Update, Delete) operations for patients and health records.

---

### 💻 Step 4: Build the Core Application
- Use **Flask** or **FastAPI** to expose endpoints for:
  - `/register_patient`
  - `/add_record`
  - `/get_patient?id=...`
  - `/generate_qr`
- Or use **Tkinter/Streamlit** for a simple UI.

---

### 📱 Step 5: Generate Health ID or QR Code
- When a patient is created, generate a **unique Health ID**.
- Use Python’s `qrcode` package to generate a scannable QR linking to that record.
- Save or display this QR for future retrieval.

---

### 🌍 Step 6: Enable Data Retrieval
- When scanning or searching by QR/ID, display:
  - Patient basic details
  - Medical history
  - Vaccinations / test results

---

### 📊 Step 7: Add a Simple Analytics View (Optional)
- Show summary charts:
  - Number of patients per region
  - Common diseases recorded
  - Weekly trend (bar or line chart)
- You can use **Streamlit**, **Dash**, or simple **Matplotlib** plots.

---

### 🧭 Step 8: Ensure Privacy & Consent
- Store minimal personally identifiable data.
- Display data only with patient’s consent (even a simple “Access Key” system works).
- Encrypt sensitive info if possible.

---

### 🧪 Step 9: Testing Checklist
- Register a new patient and verify it stores in DB.
- Generate and scan the QR code to retrieve details.
- Add a record and verify it updates correctly.
- Try offline storage or caching if possible.

---

### 🚀 Step 10: Final Demo & Submission
Prepare the following deliverables for submission:

1. 🎥 **3–5 min demo video** — explain the problem and show your prototype.
2. 💻 **GitHub repository** or `.zip` of your code.
3. 🧾 **README file** (this one or updated with your project steps).
4. 🧩 **SQL script** and setup instructions.
5. (Optional) **Architecture diagram** showing flow of data.
