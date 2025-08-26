# AI Resume Analyzer

AI Resume Analyzer is a web application that evaluates resumes against job descriptions using AI-powered scoring and analysis. It helps job seekers improve their resumes by providing insights such as ATS (Applicant Tracking System) compatibility, keyword matching, and overall resume quality.

---

## 🚀 Features

- 📂 Upload resumes in PDF format  
- 🔍 Extracts and analyzes resume content  
- 🤖 AI-powered scoring for ATS optimization  
- 📊 Visual feedback via scorecards, gauges, and summaries  
- 📝 Suggestions for improvement  
- 🌐 Modern UI built with *React + TypeScript + Vite*

---

## 📂 Project Structure

- *app/* → Core frontend logic (components, routes, styles, utilities)  
- *components/* → UI building blocks (Uploader, ScoreCard, Navbar, etc.)  
- *routes/* → Pages (auth, home, resume analysis, upload, etc.)  
- *lib/* → Helper functions (PDF processing, utilities, Puter.js integration)  
- *constants/* → Reusable constants across the app  
- *Dockerfile* → Containerization support  
- *vite.config.ts* → Vite configuration  
- *react-router.config.ts* → Router setup  

---

## 🛠 Setup & Installation

### 1️⃣ Clone the Repository
\\\`bash
git clone https://github.com/yourusername/AI-Resume-Analyzer.git
cd AI-Resume-Analyzer/AI\ RESUME\ ANALYZER
\\\`

### 2️⃣ Install Dependencies
\\\`bash
npm install
\\\`

### 3️⃣ Start Development Server
\\\`bash
npm run dev
\\\`
Then open *http://localhost:5173* in your browser.

### 4️⃣ Build for Production
\\\`bash
npm run build
npm run preview
\\\`