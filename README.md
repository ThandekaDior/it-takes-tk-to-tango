# TK TANGO

A daily puzzle game inspired by LinkedIn’s Tango (which I play _daily_), rebuilt with sunflower and cloud icons.
Beat my score to earn a cookie 🍪.. or not.

---

## Features
- 🌻 **Sunflower** and ☁️ **Cloud** icons (instead of sun/moon).
- The rules are identical to LinkedIn's Tango:
  - Equal number of each icon per row/column.
  - No more than two identical icons consecutively.
  - "=" means same, "×" means opposite.
- A timer tracks completion time.
- Players enter their name before each game.
- 🍪 End message: cookie if you beat my best score, playful denial otherwise.
- Daily puzzle generation (unique per user/day).
- Optional Google Sheets integration to log puzzle #, name, score.

---

## Tech Stack
- **Frontend:** React + Vite
- **Backend:** FastAPI (Python)
- **Data collection:** Google Sheets via Apps Script webhook

---

## Project Structure
it-takes-tk-to-tango/ 
├── backend/ # FastAPI backend
│ ├── main.py # API endpoints
│ ├── requirements.txt # Dependencies
│ └── README.md # Backend notes
│ 
├── frontend/ # React frontend
│ ├── src/ # React components
│ ├── package.json # NPM dependencies
│ └── vite.config.js # Proxy config
│ 
└── README.md # Root guide

---

## Setup Instructions

### 1. Backend (FastAPI)
```bash
cd backend
python -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload

