# Healthcare Management System

A premium, full-stack Healthcare Management System built with a focus on modern UI/UX, security, and scalability.

## 🏗️ Architecture

The system follows a modern **Client-Server Architecture**:

*   **Frontend (Client)**: A React Single Page Application (SPA) that interacts with users.
*   **Backend (Server)**: A FastAPI REST service that handles business logic and data processing.
*   **Database**: MongoDB for storing persistent data (Users, Appointments).
*   **Authentication**: Clerk for Identity Management (AuthN) + Custom Role-Based Access Control (RBAC).

```mermaid
graph TD
    User[End User] -->|HTTPS| Frontend[React Frontend]
    Frontend -->|REST API + JWT| Backend[FastAPI Backend]
    Backend -->|Async Driver| DB[(MongoDB)]
    Frontend -->|Auth SDK| Clerk[Clerk Auth]
    Backend -->|Verify Token| Clerk
```

## 📂 Project Structure

```bash
/
├── backend/                 # Python/FastAPI Server
│   ├── app/
│   │   ├── api/             # Route Controllers
│   │   │   ├── endpoints/   # Users, Appointments
│   │   │   └── api.py       # Main Router
│   │   ├── core/            # Config & Security
│   │   ├── db/              # Database Connection (Motor)
│   │   ├── models/          # Pydantic/MongoDB Models
│   │   └── main.py          # App Entry Point
│   ├── .env                 # Backend Secrets
│   └── requirements.txt     # Python Dependencies
│
├── frontend/                # React/Vite Client
│   ├── src/
│   │   ├── components/
│   │   │   └── ui/          # Reusable UI (GlassCard, Buttons)
│   │   ├── layouts/         # Root & Auth Layouts
│   │   ├── pages/           # Views (Landing, Dashboard, Auth)
│   │   │   ├── Auth/        # Sign In/Up
│   │   │   └── Dashboard/   # Patient & Doctor Dashboards
│   │   ├── services/        # API Axios Instance
│   │   └── App.jsx          # Routing & Animation Logic
│   ├── .env.local           # Frontend Secrets
│   └── tailwind.config.js   # Styling Config
│
└── README.md                # Project Documentation
```

## 🚀 Tech Stack

### Frontend
*   **Framework**: React (Vite)
*   **Styling**: Tailwind CSS + Glassmorphism
*   **Animation**: Framer Motion (3D Tilt, Page Transitions)
*   **Icons**: Lucide React

### Backend
*   **Framework**: FastAPI (Python)
*   **Database**: MongoDB (Motor Async Driver)
*   **Validation**: Pydantic v2
*   **Auth**: PyJWT (Token Verification)

## 🛠️ Setup & Run

### 1. Backend
```powershell
cd backend
python -m venv venv
.\venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload
```

### 2. Frontend
```powershella
cd frontend
npm install
npm run dev
```

Visit `http://localhost:5173` to start.
