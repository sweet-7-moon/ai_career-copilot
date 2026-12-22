# AI Career Copilot — Resume Analyzer

**Powered by Gemini AI**

AI Career Copilot is an AI-powered resume analysis application designed to help fresh graduates and internship seekers improve their resumes and prepare for career opportunities.

## 📃 Features

- **ATS Score Analysis** — Evaluates the resume and provides an ATS score.
- **AI Resume Summary** — Provides an overview of the candidate's resume.
- **Resume Structure Analysis** — Identifies available sections and suggests improvements.
- **Strengths Identification** — Highlights skills and qualifications demonstrated in the resume.
- **Missing Keywords** — Identifies relevant keywords from the job description that are missing from the resume.
- **Skill Gap Insights** — Highlights skills to improve with beginner-friendly recommendations.
- **Career Roadmap** — Provides actionable steps for career development.
- **PDF Resume Upload** — Upload a resume or paste its text.
- **Analysis History** — View and manage previous analyses.
- **PDF Export** — Print or save analysis results as a PDF.

## 🛠️ Technologies Used

- HTML
- CSS
- JavaScript
- Gemini API
- Vercel
- PDF.js

## 🚀 Run Locally

1. Clone this repository:

   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Navigate to the project folder:

   ```bash
   cd ai_career-copilot
   ```

3. Install the project dependencies:

   ```bash
   npm install
   ```

4. Create a `.env.local` file in the project root and add your Gemini API key:

   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

5. Start the local development server:

   ```bash
   npx vercel dev
   ```

6. Open `http://localhost:3000` in your browser.

## 🔐 API Key Security

The Gemini API key is stored as a server-side environment variable and is not exposed in the frontend code.

Never upload `.env.local` or share your API key publicly.

## 👩‍💻 Author

**V Sweetha**

APNOAI AI/ML Intern

*Built with curiosity and a passion for AI and technology.*

---

**AI Career Copilot — Helping fresh graduates take their next career step.**