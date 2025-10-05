# SkillMatch – AI-Powered Resume–JD Matcher (MVP)

SkillMatch is an AI-powered FastAPI-based MVP that automates resume–job description comparison.  
It helps recruiters quickly evaluate resumes while guiding job seekers on how to improve their profiles.

## 🚀 Features
- Resume Parsing → Extracts candidate skills and summary  
- Job Description Parsing → Identifies required skills and keywords  
- Skill Matching → Calculates overlap and missing skills  
- ATS Check → Detects formatting or header issues  
- Recommendations → Suggests certifications and project ideas  

## ⚙️ Tech Stack
- FastAPI, Uvicorn, Pydantic, Regex, Python 3.10+  
- Future: spaCy / SBERT, PDF/DOCX parsing, Frontend UI  

## 🧠 Workflow
1. Resume Input → Extract skills & summary  
2. JD Input → Extract required skills & keywords  
3. Matching → Compare both and compute score  
4. ATS Check → Validate resume formatting  
5. Recommendations → Suggest certifications & projects  

## 🛠️ Setup
```bash
git clone https://github.com/<your-username>/SkillMatch.git
cd SkillMatch/backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
uvicorn app.main:app --reload --port 8000
