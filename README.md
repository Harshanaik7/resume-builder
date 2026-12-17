# resume-builder
# ResumeStudio: Online Resume Builder & Portfolio

A web app where you fill in a form, see your resume update live, pick a template, and download it as a PDF. Your resume also becomes a public-style portfolio page.

This project is a **DevOps Mini Project** (5th Semester, SNPSU). It focuses on version control, testing, containerization, CI/CD, and deployment.

**Live demo:** [add your Vercel URL here after deployment]

---

## Features

- Live preview that updates as you type
- Three templates: Modern, Classic, and Minimal
- Custom accent color
- Auto-save in the browser (no login, no database)
- Import and export your resume as JSON
- Download as PDF using the browser's print dialog
- Portfolio page at `/portfolio`
- Health check endpoint at `/health`

## Tech Stack

| Area | Tools |
|---|---|
| Backend | Python, Flask, Gunicorn |
| Frontend | HTML, CSS, JavaScript |
| Testing | pytest, flake8 |
| Version control | Git, GitHub |
| Deployment | Vercel |
| Planned | Docker, GitHub Actions |

## Project Structure

```
resume-builder/
├── app.py                  # Flask routes
├── requirements.txt        # Runtime packages
├── requirements-dev.txt    # Runtime + testing packages
├── pytest.ini
├── .flake8
├── templates/
│   ├── base.html           # Shared layout
│   ├── index.html          # Resume builder page
│   └── portfolio.html      # Portfolio page
├── static/
│   ├── css/style.css       # Styles, templates, print rules
│   └── js/
│       ├── common.js       # Shared helpers (storage, escaping, validation)
│       ├── builder.js      # Form, live preview, import/export
│       └── portfolio.js    # Builds the portfolio page
└── tests/
    └── test_app.py         # Route tests
```

## How It Works

Flask only serves the pages. All resume logic runs in the browser, and the data is saved in `localStorage`. Because there is no database, each browser keeps its own resume. Use **Export JSON** to move your data to another device.

## Run Locally

**Requirements:** Python 3.11 or 3.12, and Git.

```bash
# 1. Clone the repository
git clone https://github.com/Harshanaik7/resume-builder.git
cd resume-builder

# 2. Create and activate a virtual environment
python -m venv venv
# Windows (PowerShell)
.\venv\Scripts\Activate.ps1
# Mac / Linux
source venv/bin/activate

# 3. Install packages
pip install -r requirements-dev.txt

# 4. Run the app
python app.py
```

Open http://127.0.0.1:8000 in your browser.

## Run Tests and Style Check

```bash
python -m pytest -v
python -m flake8 .
```

## Endpoints

| Route | Purpose |
|---|---|
| `/` | Resume builder |
| `/portfolio` | Portfolio page built from the saved resume |
| `/health` | Returns `{"status": "ok"}` for monitoring |

## DevOps Workflow

1. **Git and GitHub:** Work on feature branches, open pull requests, and use clear commit messages (`feat:`, `fix:`, `docs:`).
2. **Testing:** `pytest` checks the routes, and `flake8` checks the code style.
3. **Deployment:** The app is deployed to Vercel from the GitHub repository.
4. **Planned:** A Dockerfile to run the app in a container, and a GitHub Actions workflow to run the tests and deploy on every push to `main`.

## Team

| Name | Role |
|---|---|
| HARSHA NAIK| Repository and Git lead |
| HARSHA VARDHANA H | Backend developer |
| HARSHA HN| Frontend developer |
| HARDIK V ADAGOORU | CI/CD engineer |
| DJ RAMA | Docker and deployment engineer |

## Academic Note

Submitted as part of the DevOps Mini Project, 5th Semester, SNPSU.
