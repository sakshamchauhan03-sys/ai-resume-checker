# Resume Checker

An automated tool that analyzes resumes against job descriptions to evaluate compatibility, identify missing keywords, and provide actionable formatting and content feedback.

## Features

- **ATS Compatibility Score:** Evaluates how well a resume parses through Applicant Tracking Systems.
- **Keyword & Skill Matching:** Compares resume content against a target job description to highlight missing hard and soft skills.
- **Section & Formatting Audit:** Checks for essential sections (Summary, Experience, Education, Skills) and flags layout issues such as tables, headers/footers, or unsupported fonts.
- **Actionable Feedback:** Provides line-by-line suggestions to strengthen bullet points with measurable metrics and strong action verbs.

## Tech Stack

- **Frontend:** React / Next.js, Tailwind CSS
- **Backend:** Python (FastAPI / Flask) or Node.js
- **Parsing & NLP:** `pdfplumber` / `python-docx`, spaCy / OpenAI API

## Getting Started

### Prerequisites

- Node.js (v18+) or Python (v3.10+)
- API Key (if using an LLM-based analyzer)

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/username/resume-checker.git](https://github.com/username/resume-checker.git)
   cd resume-checker

