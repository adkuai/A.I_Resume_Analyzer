<div align="center">
  <img src="App/Logo/RESUM.png" alt="AI Resume Analyzer Logo" width="220" />

  <h1>AI Resume Analyzer</h1>

  <p>
    <strong>Parse, score, and optimize resumes with NLP-powered career recommendations and an interactive admin analytics dashboard.</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
    <img src="https://img.shields.io/badge/Streamlit-1.12.2-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit" />
    <img src="https://img.shields.io/badge/spaCy-2.3.5-09A3D5?style=for-the-badge&logo=spacy&logoColor=white" alt="spaCy" />
    <img src="https://img.shields.io/badge/MySQL-Database-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL" />
    <img src="https://img.shields.io/badge/Plotly-5.10.0-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly" />
  </p>
</div>

---

## Overview

**AI Resume Analyzer** is a Streamlit web application that extracts structured insights from uploaded PDF resumes using Natural Language Processing (`spaCy` + `pyresparser` + `pdfminer3`). It identifies candidate skills and experience level, predicts a target career domain, computes a resume quality score, recommends relevant skills, courses, and preparation videos, and logs analytics to MySQL for admin review.

---

## Key Features

### User Mode
- **PDF Upload & Preview** — Upload a resume in PDF format and preview it inline directly in the browser.
- **Automated Resume Parsing** — Extracts candidate name, email, contact number, degree, page count, and skills.
- **Experience Level Detection** — Classifies candidates as *Fresher*, *Intermediate* (internships detected), or *Experienced*.
- **Career Field Prediction** — Matches extracted skills against five domains:
  - Data Science
  - Web Development
  - Android Development
  - iOS Development
  - UI/UX Development
- **Smart Recommendations** — Suggests missing industry skills, curated courses & certificates (adjustable count), resume writing videos, and interview prep videos.
- **Resume Quality Score (0–100)** — Evaluates essential resume sections with actionable `[+]` / `[-]` feedback and a live progress bar.

### Feedback Mode
- **Rating & Comments Form** — Collects user ratings (1–5) and written feedback stored in MySQL (`user_feedback`).
- **Live Feedback Analytics** — Displays a Plotly pie chart of rating distribution alongside past user comments.

### Admin Dashboard
- **Environment-Secured Login** — Authenticates against `ADMIN_USER` and `ADMIN_PASSWORD` loaded from environment variables or `.env` (using constant-time comparison).
- **Candidate Data Explorer & CSV Export** — Inspects all records from `user_data` and provides one-click CSV report download (`User_Data.csv`).
- **Interactive Plotly Visualizations** — Charts for user ratings, predicted career fields, experience levels, resume scores, IP usage, city, state, and country distributions.

---

## Resume Scoring Breakdown

| Resume Section | Points |
| :--- | :---: |
| Projects | 19 |
| Experience | 16 |
| Achievements | 13 |
| Education | 12 |
| Certifications | 12 |
| Skills | 7 |
| Objective / Summary | 6 |
| Internships | 6 |
| Interests | 5 |
| Hobbies | 4 |
| **Total** | **100** |

---

## Tech Stack

| Category | Technologies |
| :--- | :--- |
| **Frontend / App Framework** | Streamlit, `streamlit-tags`, Pillow |
| **NLP & Parsing** | spaCy (`en_core_web_sm`), `pyresparser`, NLTK, `pdfminer3` |
| **Data & Visualization** | Pandas, Plotly |
| **Database** | MySQL, PyMySQL |
| **Geolocation & Metadata** | `geocoder`, `geopy` (Nominatim) |

---

## Project Structure

```text
A.I_Resume_Analyzer/
├── App/
│   ├── Logo/
│   │   ├── RESUM.png
│   │   └── recommend.png
│   ├── Uploaded_Resumes/     # Stores uploaded PDF resumes at runtime
│   ├── App.py                # Main Streamlit application
│   ├── Courses.py            # Curated course & video recommendation lists
│   └── requirements.txt      # Python dependencies
├── pyresparser/
│   └── resume_parser.py      # Custom patched parser file for pyresparser
├── .env.example              # Template for database & admin credentials
├── .gitignore
└── README.md
```

---

## Prerequisites

- **[Python](https://www.python.org/downloads/)** (Python 3.9 recommended for compatibility with the pinned dependency versions)
- **[MySQL Server](https://www.mysql.com/downloads/)** (running locally or accessible remotely)
- **[Visual Studio Code](https://code.visualstudio.com/Download)** *(recommended editor)*
- **[Visual Studio Build Tools for C++](https://aka.ms/vs/17/release/vs_BuildTools.exe)** *(Windows — required when building native dependencies such as spaCy)*

---

## Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/adkuai/A.I_Resume_Analyzer.git
cd A.I_Resume_Analyzer
```

### 2. Create and Activate a Virtual Environment

**Windows (Command Prompt):**
```cmd
python -m venv venvapp
venvapp\Scripts\activate
```

**Windows (PowerShell):**
```powershell
python -m venv venvapp
.\venvapp\Scripts\Activate.ps1
```

**macOS / Linux:**
```bash
python3 -m venv venvapp
source venvapp/bin/activate
```

### 3. Install Dependencies & spaCy Model

```bash
cd App
pip install -r requirements.txt
python -m spacy download en_core_web_sm
cd ..
```

### 4. Replace `resume_parser.py` in `pyresparser`

Copy the provided patched file from `pyresparser/resume_parser.py` into your virtual environment's installed `pyresparser` package:

**Windows:**
```cmd
copy /Y pyresparser\resume_parser.py venvapp\Lib\site-packages\pyresparser\resume_parser.py
```

**macOS / Linux:**
```bash
cp pyresparser/resume_parser.py venvapp/lib/python*/site-packages/pyresparser/resume_parser.py
```

### 5. Create the MySQL Database

Log in to MySQL and create the database (default name: `cv`):

```sql
CREATE DATABASE IF NOT EXISTS cv;
```

The `user_data` and `user_feedback` tables are created automatically when the app starts.

### 6. Configure Environment Variables

Copy `.env.example` to `.env` in the repository root (or inside `App/`) and fill in your credentials. The app loads `.env` automatically and ignores it in Git.

```bash
cp .env.example .env
```

*(On Windows Command Prompt: `copy .env.example .env`)*

| Variable | Description | Default |
| :--- | :--- | :--- |
| `DB_HOST` | MySQL server hostname | `localhost` |
| `DB_USER` | MySQL username | `admin` |
| `DB_PASSWORD` | MySQL password *(required)* | — |
| `DB_NAME` | Target MySQL database name | `cv` |
| `ADMIN_USER` | Admin dashboard login username | — |
| `ADMIN_PASSWORD` | Admin dashboard login password | — |

> **Security Note:** Never commit `.env` or hardcode passwords in `App.py`. Both `.env` and `venvapp/` are already excluded via `.gitignore`.

---

## Running the Application

With your virtual environment activated, run Streamlit from inside the `App` folder:

```bash
cd App
streamlit run App.py
```

Open the local URL displayed in your terminal (typically `http://localhost:8501`).

> **Note:** On first launch, NLTK automatically downloads the `stopwords` corpus, so an active internet connection is required for the initial run.

---

## Troubleshooting

- **`Missing DB_PASSWORD environment variable`** — Ensure `.env` exists in the repo root or `App/` and defines `DB_PASSWORD`, or export it in your shell before running Streamlit.
- **`Admin credentials are not configured`** — Set both `ADMIN_USER` and `ADMIN_PASSWORD` in `.env` or your environment.
- **spaCy / build errors on Windows** — Install [Visual Studio Build Tools for C++](https://aka.ms/vs/17/release/vs_BuildTools.exe) and retry `pip install -r requirements.txt` inside a Python 3.9 virtual environment.
- **Parser errors with `pyresparser`** — Double-check that Step 4 replaced `resume_parser.py` inside the active virtual environment's `site-packages/pyresparser/` folder.

---

## Author

Built with 🤍 by **Aditya Upadhyay** — [GitHub](https://github.com/adkuai)
