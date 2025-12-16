# Email Dashboard (React + Flask)

Full-stack email dashboard that pairs a React SPA with a Flask API. It connects to Gmail via a Workspace service account, offers mailbox management (read, compose, attachments), and ships an analytics view with export options. The Flask backend can serve the compiled React build for a single deployable service.

## Project Folder Structure
- `client/` – React app (Create React App) with dashboard, email, analytics, and auth views.
- `server/` – Flask API, Gmail/Notion helpers, and static serving for the built SPA.
- `requirements.txt` – Python backend dependencies.
- `.venv/` – Local virtual environment (ignored).

Example tree:
```
React-Email-Dashboard/
├─ client/
│  ├─ public/
│  ├─ src/
│  └─ package.json
├─ server/
│  ├─ app.py
│  ├─ config.py
│  └─ analytics_sample.json
└─ requirements.txt
```

## Tech Stack
- Frontend: React 19 (CRA), CSS.
- Backend: Flask, Flask-CORS, Google API Python Client, requests, optional Notion integration, Gunicorn for production.
- Build/Tooling: Node.js + npm, Python + pip/venv.

## Features
- Admin login with light/dark theme toggle.
- Mailbox selection backed by Gmail API (inbox/sent/drafts/starred/spam/trash/archive views).
- Read threads, download attachments, and compose/send emails (with CC/BCC and attachments).
- Analytics dashboard with date presets, sample data fallback, and CSV/PDF export.
- Single-service deploy: Flask can serve the built React app from `server/static`.

## Requirements
- Node.js 18+ and npm.
- Python 3.10+ (tested with 3.12) and virtualenv.
- Google Workspace service account credentials with Gmail API + domain-wide delegation.
- Notion API secret and database (only if using Notion sync for analytics).
- App secrets: admin username/password and Flask `SECRET_KEY` (see `server/config.py`).

## How to Download & Run
1) Clone  
```bash
git clone https://github.com/nemesisAb19/Email-Dashboard-React.git
cd Email-Dashboard-React
```

2) Backend setup (Python)  
```bash
python -m venv .venv
.\.venv\Scripts\activate          # Windows
# source .venv/bin/activate       # macOS/Linux
pip install -r requirements.txt
```
- Create `server/config.py` (or export env vars) with `ADMIN_USERNAME`, `ADMIN_PASSWORD`, `SECRET_KEY`, `NOTION_API_SECRET`, `NOTION_DATABASE_ID`, and the analytics schema keys referenced in `server/app.py`.
- Place your Workspace service account JSON at `server/workspace_service_account.json` and grant Gmail scopes to the mailboxes you will manage.

3) Frontend setup (React)  
```bash
cd client
npm install
```

4) Run in development  
- Backend: `python server/app.py` (from repo root; serves API at `http://localhost:5001`).  
- Frontend: from `client/`, run `npm start` (CRA dev server at `http://localhost:3000`, CORS already enabled in Flask).

5) Build and serve with Flask (single service)  
```bash
cd client
npm run build
cd ..
rm -rf server/static && mkdir server/static
cp -R client/build/* server/static/   # use xcopy/robocopy on Windows
python server/app.py                  # or gunicorn server.app:app -b 0.0.0.0:5001
```

## License
License not specified yet. Add a LICENSE file (e.g., MIT/Apache-2.0) before distributing.
