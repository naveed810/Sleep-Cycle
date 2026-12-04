<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/84dc8246-54e1-42b4-85ee-9a4e3cd47cae" /># 🌙 Sleep Cycle – Sleep Tracking & Management Application

Sleep Cycle is a web-based application designed to help users monitor and manage their sleep habits. It provides a user-friendly interface with a backend API and database integration.

## 🌐 Live Project

- **Live Website:** https://naveed810.github.io/Sleep-Cycle/
- **Backend API:** https://sleep-cycle-backend-api.onrender.com
- **API Documentation:** https://sleep-cycle-backend-api.onrender.com/docs
- **Backend Health Check:** https://sleep-cycle-backend-api.onrender.com/health

## 📌 Project Overview

Sleep Cycle aims to help users understand and manage their sleeping habits through a digital platform.

The application uses a modern frontend, a Python-based backend, and a PostgreSQL database hosted on Supabase.

## ✨ Technologies Used

| Component | Technology |
|---|---|
| Frontend | React.js |
| Programming Language | TypeScript |
| Build Tool | Vite |
| Backend | Python |
| Backend Framework | FastAPI |
| Database | Supabase PostgreSQL |
| Frontend Hosting | GitHub Pages |
| Backend Hosting | Render |
| Version Control | Git & GitHub |

## 🏗️ Project Architecture

```text
                 USER
                   |
                   v
          REACT FRONTEND
           (GitHub Pages)
                   |
                   v
              FASTAPI
           (Render Server)
                   |
                   v
          SUPABASE DATABASE
           (PostgreSQL)
```

## 📂 Project Structure

```text
Sleep-Cycle/
│
├── backend/
│   ├── app/
│   ├── requirements.txt
│   └── ...
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── services/
│   │   └── ...
│   ├── public/
│   ├── package.json
│   └── vite.config.ts
│
├── .gitignore
└── README.md
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/naveed810/Sleep-Cycle.git
```

```bash
cd Sleep-Cycle
```

### 2. Frontend Setup

```bash
cd frontend
npm install
npm run dev
```

The frontend will run locally using the Vite development server.

### 3. Backend Setup

Open another terminal:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate it on Windows:

```bash
.venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the FastAPI server:

```bash
uvicorn app.main:app --reload
```

Backend documentation will be available at:

```text
http://127.0.0.1:8000/docs
```

## 🔌 API Documentation

The backend uses FastAPI to provide API endpoints.

Interactive API documentation:

https://sleep-cycle-backend-api.onrender.com/docs

You can use this page to explore available endpoints and test API requests.

## 🗄️ Database

The project uses Supabase PostgreSQL for database management.

Database connection settings should be configured using environment variables.

**Note:** Never upload database passwords, secret keys, or private credentials to GitHub.

## 🚀 Deployment

| Service | Platform |
|---|---|
| Frontend | GitHub Pages |
| Backend | Render |
| Database | Supabase |

## 🔒 Security

- Keep sensitive credentials in environment variables.
- Do not commit `.env` files.
- Never expose database passwords or secret keys.
- Configure backend CORS settings for permitted frontend origins.

## 👨‍💻 Developer

**Project Name:** Sleep Cycle

**GitHub:** https://github.com/naveed810

**Repository:** https://github.com/naveed810/Sleep-Cycle

## 📄 License

This project is developed for educational and academic purposes.
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ad312f6d-d613-436c-b8a4-e0cb97e11077" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/095900b3-16cf-4b14-9fd9-b8d45391aa7e" />
![Uploading image.png…]()

