# AI-POWERED MOCK INTERVIEW PLATFORM
A full-stack web application that simulates realistic technical interviews. It reads a candidate's resume to generate custom questions, conducts voice-based and coding interviews with an AI interviewer named Natalie, and provides instant, detailed scores and performance feedback.
---
## 🔥 Key Features
* **Resume Analysis:** Automatically reads uploaded PDF resumes to create personalized interview questions.
* **Voice Interviews:** The AI speaks questions out loud, and candidates can record and submit their verbal answers.
* **Live Coding Editor:** A built-in code editor (Monaco Editor) for writing and submitting answers to coding questions.
* **Detailed Feedback:** Scores performance across 5 categories and shows clear lists of strengths and areas to improve.
* **History Dashboard:** Tracks all past interview scores, average performance, and total practice sessions.
---
## 🏗️ Project Structure
```text
project/
├── server/    # Node.js + Express Backend
└── client/    # React + Vite Frontend
```
## 🛠️ Tech Stack
* **Frontend:** React, React Router, Monaco Code Editor, Axios
* **Backend:** Node.js, Express.js, Mongoose, Multer, PDFJS-dist
* **Database:** MongoDB Atlas
* **AI & Voice APIs:** Google Gemini AI, AssemblyAI, Murf AI
---
## ⚙️ Environment Setup
Create a file named `.env` inside the `server/` directory and add your API keys:
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
GEMINI_API_KEY=your_gemini_api_key
ASSEMBLYAI_API_KEY=your_assemblyai_api_key
MURF_API_KEY=your_murf_api_key
``
## 🚀 Installation & Local Run
### 1. Clone the Project
```bash
git clone [https://github.com/your-username/ai-mock-interview-platform.git](https://github.com/your-username/ai-mock-interview-platform.git)
cd ai-mock-interview-platform
```
### 2. Run the Backend Server
```bash
cd server
npm install
npm start
```
### 3. Run the Frontend Client
Open a new terminal window and run:
```bash
cd client
npm install
npm run dev
```
Open your browser to the local address displayed in your terminal (usually `http://localhost:5173`).
## 🛡️ License
This project is licensed under the MIT License.
