# ChamaPro

**Live App:** [https://chamapro-zu87.onrender.com/](https://chamapro-zu87.onrender.com/)

ChamaPro is a Django platform for managing chama (investment group) contributions, loans, and members with M-Pesa integration.

## Tech Stack
- **Backend:** Python, Django
- **Database:** PostgreSQL (Neon)
- **Deployment:** Render (Blueprint via `render.yaml`)
- **Static Files:** WhiteNoise

## Features
- User auth via django-allauth
- Role-based dashboards
- M-Pesa STK push integration
- SEO-ready public pages

## Local Setup
1. Clone repo: `git clone https://github.com/Asundah/chama-pro.git`
2. Create venv: `python -m venv venv && source venv/bin/activate` (or `venv\Scripts\activate` on Windows)
3. Install deps: `pip install -r requirements.txt`
4. Setup `.env` (copy from `.env.example`)
5. Run: `python manage.py migrate && python manage.py runserver`

## Deployment
Deploys automatically on Render via `render.yaml`. Ensure `DATABASE_URL` (Neon pooled connection string), `ALLOWED_HOSTS`, and `CSRF_TRUSTED_ORIGINS` are set in the Render dashboard.