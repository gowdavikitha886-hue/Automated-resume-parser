*◎*ResumeIQ

## Parse a resume

Upload a PDF, DOCX or TXT file. Details are extracted automatically; review them before saving.

**Drop resumes here or click to browse**

PDF · DOCX · TXT — processed locally in your browser

## Candidate database

Search by name, skill, education, or combine terms with commas (e.g. python, flask).

| Candidate | Contact | Skills | Education | Exp |  |
| --- | --- | --- | --- | --- | --- |

### Pipeline

Upload → Text extraction (pdf.js / mammoth) → NLP rules (regex + skill taxonomy) → Review form → Database → Search & analytics.

**Design system (Figma tokens):** Indigo #4F46E5 primary, Teal #0D9488 accent, 14px card radius, Inter 15/24, 8-pt spacing, light and dark themes.

**This demo** runs fully in the browser with IndexedDB as the datastore. A single HTML file can't host Flask or PostgreSQL, so the production equivalents are shown alongside.

### PostgreSQL schema

```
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

### Flask + spaCy + pdfplumber backend

```
import pdfplumber, spacy, re, psycopg2
from flask import Flask, request, jsonify
app = Flask(__name__); nlp = spacy.load("en_core_web_sm")

@app.post("/api/parse")
def parse():
    with pdfplumber.open(request.files["resume"]) as pdf:
        text = "\n".join(p.extract_text() or "" for p in pdf.pages)
    doc = nlp(text)
    name = next((e.text for e in doc.ents if e.label_ == "PERSON"), "")
    email = re.search(r"[\w.+-]+@[\w-]+\.[\w.]+", text)
    skills = [s for s in SKILLS if s.lower() in text.lower()]
    cur = conn.cursor()
    cur.execute("INSERT INTO candidates(name,email,skills) VALUES(%s,%s,%s)",
                (name, email and email.group(), skills))
    conn.commit()
    return jsonify(name=name, email=email and email.group(), skills=skills)

@app.get("/api/search")
def search():
    skill = request.args["skill"]
    cur.execute("SELECT * FROM candidates WHERE %s = ANY(skills)", (skill,))
    return jsonify(cur.fetchall())
```