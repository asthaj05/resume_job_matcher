# 📄 Resume & Job Matcher - AI-Powered Fit Analyzer

## 🚀 Overview

Welcome to the **Resume & Job Matcher**! I built this application to solve a critical problem in the job search process: understanding exactly how well a candidate's resume aligns with a specific job description. 

This tool leverages Local Large Language Models (LLMs) via **Ollama** to analyze a resume against a job description. It is built entirely on a local tech stack, ensuring maximum privacy. It provides an objective **Fit Score**, highlights existing strengths, and offers actionable feedback to tailor the resume for the target role.

## 💡 Why I Built This
By utilizing local LLMs (specifically `llama3`), I ensured that sensitive personal data (resumes) never leaves the user's machine. This was a deliberate architectural choice to prioritize privacy and security over cloud-based API alternatives, showcasing an understanding of enterprise-grade security concerns.

## 🌍 Real-World Business Impact

While this tool is incredibly useful for individual job seekers, the underlying technology solves critical inefficiencies in enterprise recruitment and HR:
- **Reduces Time-to-Hire:** Automates the initial candidate screening process, allowing recruiters to instantly identify top candidates from massive pools of resumes.
- **Minimizes Unconscious Bias:** Evaluates candidates strictly on their skills and experience matching the job description, promoting fairer and more objective hiring practices.
- **Cost Efficiency:** Running localized models via REST APIs drastically reduces operational costs compared to paying for thousands of tokens on commercial cloud LLMs (like OpenAI).
- **Enhances Candidate Experience:** Can be scaled into career portals to provide instant, automated feedback to applicants.

## ✨ Key Features & Under The Hood

- **🔒 100% Local Processing:** All analysis is done locally using Ollama. No data is sent over the internet.
- **📄 Robust Document Parsing:** Built-in support for multiple formats. It seamlessly extracts text from complex PDF layouts using `PyMuPDF` (`fitz`) and handles standard `.txt` file decoding.
- **📊 Prompt Engineering:** The LLM is strictly guided via a custom prompt to act as an AI career assistant and output a structured Markdown response containing:
  - A definitive **Fit Score** (0-100%).
  - **Key Strengths** aligned with the job.
  - **Specific Recommendations** for resume improvement.
- **📥 State Management & Export:** Utilizes Streamlit's `session_state` to temporarily cache the model's output, allowing users to safely download their comprehensive match analysis as a `.md` file.

## 🛠️ Architecture & Tech Stack

- **Frontend/UI:** [Streamlit](https://streamlit.io/) for a rapid, responsive, and clean user interface.
- **Backend Logic:** Python handling document processing, state management, and HTTP API requests.
- **AI Engine:** [Ollama](https://ollama.com/) running the `llama3` model locally.
- **PDF Processing:** `PyMuPDF` (`fitz`) for highly accurate text extraction.

---

## ⚡ Setup & Installation

Follow these steps to run the application locally on your machine:

### 1. Clone the Repository
```bash
git clone https://github.com/asthaj05/resume_job_matcher.git
cd resume_job_matcher
```

### 2. Install Dependencies
Ensure you have Python installed, then install the required Python packages. You will primarily need `streamlit`, `requests`, and `PyMuPDF`:
```bash
pip install streamlit requests PyMuPDF
```
*(Or run `pip install -r requirements.txt` if available).*

### 3. Install & Start Ollama
This app requires Ollama to run the local LLM.
- Download and install Ollama from [ollama.ai](https://ollama.ai/)
- Pull and run the `llama3` model (this will start the local server on port `11434`):
```bash
ollama run llama3
```
*(Keep this terminal open or ensure the Ollama background service is running).*

### 4. Run the Application
In a new terminal window, start the Streamlit app:
```bash
streamlit run app.py
```

---

## 💻 How to Use

1. **Open the App:** Navigate to `http://localhost:8501` in your browser.
2. **Upload Resume:** Upload your current resume in PDF or TXT format.
3. **Upload Job Description:** Upload the target job description (PDF or TXT).
4. **Analyze:** Click the **"🔍 Match Resume with Job Description"** button.
5. **Review & Download:** Review your fit score and suggestions on the screen, and click **"💾 Download Match Report"** to save the insights directly to your machine.

## 🔮 Future Enhancements

- [ ] Add support for `.docx` file parsing.
- [ ] Implement a database (like SQLite) to track a history of past job analyses.
- [ ] Add a UI dropdown to dynamically select from different installed Ollama models (e.g., `mistral`, `phi3`).

---
*Created by a passionate developer exploring the intersections of AI, privacy, and user-centric design.*
