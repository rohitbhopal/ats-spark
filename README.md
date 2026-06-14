# ATS Spark

AI-powered resume scanner and ATS optimizer.

## Description
ATS Spark is a web application that uses AI (Google Gemini) to analyze a resume PDF against a job description. It provides:
- Match score (0-100)
- Category scores (skills, experience, education, formatting)
- Matched and missing skills
- Strengths, gaps, and actionable suggestions
- ATS formatting feedback (flags complex layouts, tables, images, etc. that break ATS parsers)

Built to help job seekers optimize their resumes for ATS systems and improve their chances in IT Support and Cybersecurity roles.

## Features
- Drag & drop PDF resume upload
- Job description input
- AI analysis with structured output
- Visual results dashboard with score circle, category bars, skill badges (matched/missing), and lists
- ATS compatibility check
- Modern responsive UI with dark/light theme toggle
- Real-time scanning animation

## Tech Stack
- Backend: Python, Flask
- PDF parsing: PyPDF2
- AI: Google Generative AI (Gemini API)
- Frontend: HTML, CSS, JavaScript (vanilla)

## How to Run Locally

1. Clone this repo
2. Create a `.env` file in the root with your Google API key:
   GOOGLE_API_KEY=your_actual_key_here

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
4. Run the app:

python app.py
5. Open http://localhost:5000 in your browser.

Requirements
• Python 3.8+
• Flask
• PyPDF2
• google-generativeai
• python-dotenv

Why I Built This
While actively job hunting for IT Support and Cybersecurity roles in the Greater Toronto Area, I kept running into ATS parsing issues and vague feedback on my resumes. I built this tool to automatically analyze my own resumes against real job descriptions, identify exact gaps, and get specific improvement suggestions.

Screenshots

Upload Screen <img width="2538" height="1496" alt="Upload Screen" src="https://github.com/user-attachments/assets/d3d1a498-9fcf-4c85-9625-3c46f0bed27e" />


Results Dashboard <img width="1796" height="1216" alt="Results Dashboard" src="https://github.com/user-attachments/assets/6046f96a-04c4-4dc9-bc4e-71e3ed0c1c87" />


Analysis Details <img width="908" height="870" alt="Analysis Details" src="https://github.com/user-attachments/assets/21b6ec94-036b-49e2-bd0f-590a66977141" />


Another View <img width="856" height="588" alt="Another View" src="https://github.com/user-attachments/assets/201a0489-9ff3-4a98-a9bc-839e4849ae64" />


Future Improvements
• Deploy to a free platform (Render/Railway) for a live demo link
• Support more file formats
• Batch analysis
• Export reports

License
MIT
