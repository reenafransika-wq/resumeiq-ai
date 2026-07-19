 ResumeIQ AI – Intelligent Resume Analyzer & Job Matcher

Overview

ResumeIQ AI is an AI-powered Resume Analyzer and Job Matcher developed using Python, Streamlit, and Natural Language Processing (NLP). The application helps students and job seekers evaluate how well their resumes match a job description by analyzing resume content, calculating an ATS compatibility score, identifying missing skills, and providing personalized improvement suggestions.

This project was built as part of my learning journey in Artificial Intelligence and Machine Learning to gain hands-on experience in developing real-world AI applications.



 Features

 Upload resumes in PDF or DOCX format
 Paste or upload a job description
 Extract resume text automatically
 Calculate ATS (Applicant Tracking System) compatibility score
 Compare resume with job description
 Identify matched and missing skills
 Provide resume improvement suggestions
 Display resume statistics and analysis
  Generate a downloadable PDF report
 Store resume analysis history

Technologies Used
 Programming Language
   Python

 Frontend
   Streamlit

 Machine Learning & NLP
  spaCy
   Scikit-learn
   TF-IDF Vectorization
   Cosine Similarity

 Python Libraries
  Pandas
  NumPy
  Plotly
  pdfplumber
  python-docx
  ReportLab
  SQLite3

Tools
 Visual Studio Code
 Git
 GitHub
 Project Structure

text
resumeiq-ai/
│
├── app.py
├── requirements.txt
├── assets/
├── data/
├── database/
├── modules/
├── pages/
├── reports/
├── uploads/
└── README.md
 How It Works

1. Upload your resume in PDF or DOCX format.
2. Paste or upload a job description.
3. The application extracts and processes the resume text.
4. Skills are identified using NLP techniques.
5. The resume is compared with the job description.
6. An ATS compatibility score is calculated.
7. Missing skills and improvement suggestions are generated.
8. Users can download a detailed analysis report.

 Installation

Clone the repository:

`bash
git clone https://github.com/YOUR_USERNAME/ResumeIQ-AI.git

Navigate to the project folder:

bash
cd ResumeIQ-AI


Create a virtual environment:

bash
python -m venv .venv


Activate the virtual environment:

Windows:

bash
.venv\Scripts\activate


Install the required packages:

bash
pip install -r requirements.txt


Download the spaCy English language model:

bash
python -m spacy download en_core_web_sm


Run the application:

bash
streamlit run app.py




Future Enhancements

- AI-generated resume summary
- LinkedIn profile analysis
- Personalized career recommendations
- Interview preparation assistant
- Resume ranking for multiple candidates
- Multi-language resume support
- Cloud deployment
- User authentication


 Learning Outcomes

This project helped me improve my understanding of:

- Python Programming
- Natural Language Processing (NLP)
- Machine Learning Fundamentals
- Resume Parsing
- ATS Scoring
- Streamlit Web Application Development
- Git and GitHub
- Software Project Organization

---

## Author

**Reena Fransika**

Second-Year B.E Artificial Intelligence & Machine Learning Student

This project is part of my AI and Machine Learning learning journey, where I build practical applications to strengthen my programming and problem-solving skills.
