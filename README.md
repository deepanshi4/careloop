# CARELOOP: Your Health, Your Journey

A healthcare web app that connects local doctors with their patients. Patients keep medical records, fill a daily health check-in, see weekly and monthly analytics, message their doctor and request appointments. Doctors see a patient's data only after accepting that patient's access request.

**Live demo:** https://YOUR-USERNAME.github.io/careloop/
**Run the full-stack version:** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR-USERNAME/careloop/blob/main/CareLoop_FullStack_Colab.ipynb)

Demo accounts (password `demo1234`): patient `ravi@careloop.demo`, doctor `asha@careloop.demo`.

## Features
- Separate patient and doctor registration and login, password recovery
- Doctor-patient connection by mobile number: Pending, Accepted, Rejected, Revoked
- Medical records: PDF, JPG and PNG upload with preview and download
- My Health Tracker: 14-question daily check-in, calendar history, editable entries
- Analytics: sleep, mood, appetite, pain, medication adherence and weight (Recharts)
- CareConnect: private patient-doctor threads with attachments and unread badges
- Appointments: request, accept, reject or reschedule, plus WhatsApp click-to-chat
- Patient and doctor dashboards with notifications, search and filters

## Tech stack
| Part | Technology |
|---|---|
| Website (`frontend/`) | React 18, React Router 6, Recharts, Tabler icons |
| App (`backend/`) | Python, FastAPI, SQLite |
| Security | Server-side authorization on every record, salted PBKDF2 password hashes, private file storage |

## Project structure
```
index.html                      Standalone demo (runs in the browser, used by GitHub Pages)
frontend/index.html             Website for the full-stack version
backend/main.py                 FastAPI backend (serves the website and /api)
CareLoop_FullStack_Colab.ipynb  One-click run in Google Colab
requirements.txt
```

## Run locally
```bash
pip install -r requirements.txt
cd backend
uvicorn main:app --port 8000
```
Then open http://localhost:8000. API docs: http://localhost:8000/docs

## Note
Portfolio project. Use made-up data only. CareLoop records what patients report; it does not diagnose or give treatment advice.
