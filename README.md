# Automated-resume-parser
# ResumeIQ: Automated Resume Parser

ResumeIQ extracts and categorizes information from resumes (PDF, DOCX, TXT) and stores it in a searchable candidate database. It ships as a single `index.html` that runs in the browser, with a reference Flask + spaCy + PostgreSQL backend for production use.

## Features
- Drag-and-drop upload of PDF, DOCX and TXT resumes
- Automatic extraction of name, email, phone, education, skills, years of experience and LinkedIn/GitHub links
- Skill taxonomy with about 80 skills in 6 categories (Languages, Frameworks, Data & ML, Databases, Cloud & DevOps, Tools)
- Review and edit form before saving, with email validation and duplicate detection
- Manual student/candidate entry
- Searchable database (comma-separated AND search, e.g. `python, flask`)
- Dashboard with candidate stats and a top-skills chart
- CSV export
- Responsive, professional UI with light and dark themes

## Tech Stack
| Layer | Demo (`index.html`) | Production reference |
|---|---|---|
| Frontend | HTML, CSS, JavaScript | Same |
| PDF/DOCX parsing | pdf.js, mammoth.js | PDFPlumber, python-docx |
| NLP | Regex + skill taxonomy | spaCy (`en_core_web_sm`) |
| Backend | None (client-side) | Flask |
| Database | IndexedDB | PostgreSQL |

## Run Locally
```bash
git clone https://github.com/<your-username>/resumeiq.git
cd resumeiq
# Open index.html in your browser, or serve it:
python -m http.server 8000
```
No build step or installation is needed.

## Database Schema (PostgreSQL)
```sql
CREATE TABLE candidates (
  id SERIAL PRIMARY KEY,
  name TEXT NOT NULL,
  email TEXT UNIQUE,
  phone TEXT,
  education TEXT,
  skills TEXT[],
  experience_years INT DEFAULT 0,
  links TEXT,
  created_at TIMESTAMP DEFAULT now()
);
CREATE INDEX idx_skills ON candidates USING GIN(skills);
```

## Backend API (Flask reference)
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/parse` | Upload a resume, extract details, store them |
| GET | `/api/search?skill=python` | Search candidates by skill |

## Architecture
```
Upload -> Text Extraction -> NLP / Rules -> Review Form -> Database -> Search & Analytics
```

## Limitations
- Scanned (image-only) PDFs need OCR, which is not included
- Name detection is heuristic and may need manual correction
- In the demo, data is stored per browser (IndexedDB)

## Future Improvements
- OCR support (Tesseract)
- spaCy NER for names, organizations and dates
- Resume-to-job-description match scoring
- User authentication and multi-recruiter support

## License
MIT 
