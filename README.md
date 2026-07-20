# CareerTrack — Complete Job Tracker + Resume Analyzer

## Features completed

- JWT signup/login
- Job application CRUD
- Status dashboard: Applications, In Review, Interviews, Offers
- Working sidebar sections:
  - Dashboard
  - Job Applications
  - Resume Analyzer
  - Saved Resumes
  - Cover Letters
  - Interview Calendar
  - Statistics
- Python resume analyzer API
- Real-time resume analysis on upload
- Resume strengths and improvement areas
- Saved resume analysis history in browser localStorage
- Charts using Chart.js
- Light/dark mode toggle

## 1. Run Backend

```bash
cd backend
npm install
copy .env.example .env
npm run dev
```

Your `backend/.env` must include:

```env
PORT=5000
MONGO_URI=mongodb://127.0.0.1:27017/job_tracker
JWT_SECRET=my_super_secret_key_12345
CLIENT_URL=http://127.0.0.1:5500
```

## 2. Run Python Resume Analyzer

Open a new terminal:

```bash
cd python-resume-analyzer
pip install -r requirements.txt
python app.py
```

It runs on:

```txt
http://127.0.0.1:8000
```

## 3. Run Frontend

Open `frontend/index.html` with VS Code Live Server.

Expected frontend URL:

```txt
http://127.0.0.1:5500
```

## Important

For resume analyzer to work, both must be running:

- Node backend: `http://127.0.0.1:5000`
- Python analyzer: `http://127.0.0.1:8000`
