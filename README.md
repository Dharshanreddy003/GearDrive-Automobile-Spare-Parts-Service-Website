# GearDrive — Automobile Spare Parts & Service Platform

[![CI](https://github.com/Dharshanreddy003/GearDrive-Automobile-Spare-Parts-Service-Website/actions/workflows/ci.yml/badge.svg)](https://github.com/Dharshanreddy003/GearDrive-Automobile-Spare-Parts-Service-Website/actions/workflows/ci.yml)

Full-stack web application for browsing automobile spare parts and managing vehicle service workflows, powered by a **React** frontend and a **Flask + MySQL** backend.

---

## Architecture

```mermaid
flowchart LR
    A[React 18 Frontend] -->|HTTP / JSON| B[Flask 3 API - main.py]
    B -->|SQLAlchemy / PyMySQL| C[(MySQL - schema.sql)]
```

---

## Tech Stack

- **Frontend:** React 18, React Router 6
- **Backend:** Python, Flask 3, SQLAlchemy, PyMySQL
- **Database:** MySQL (`schema.sql`)

---

## Project Structure

```text
GearDrive-Automobile-Spare-Parts-Service-Website/
├── public/            # Static assets
├── src/               # React frontend application
├── main.py            # Flask API server & SQLAlchemy models
├── schema.sql         # MySQL database schema
├── package.json       # Frontend dependencies & scripts
└── requirements.txt   # Python backend dependencies
```

---

## Getting Started

### 1. Clone Repository

```bash
git clone https://github.com/Dharshanreddy003/GearDrive-Automobile-Spare-Parts-Service-Website.git
cd GearDrive-Automobile-Spare-Parts-Service-Website
```

### 2. Database & Backend Setup

Import `schema.sql` into your MySQL instance, install Python dependencies, and start the Flask server:

```bash
pip install -r requirements.txt
python main.py
```

### 3. Frontend Setup

In a separate terminal:

```bash
npm install
npm start
```
