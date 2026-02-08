# 🤖 Agentic AI LinkedIn Job Hunting Automation

An intelligent **Agentic AI workflow** that automates LinkedIn job hunting based on a user’s **CV, skills, and preferences**, generates **AI-based cover letters**, calculates **job match scores**, and delivers results directly to **Telegram**.

---

## 📌 Project Overview

This project uses **Agentic AI + Automation** to help users find relevant LinkedIn jobs automatically.

### What the system does:

- User provides **CV (PDF)** and personal skills
- System extracts **skills & summary** from CV
- Searches LinkedIn for matching jobs
- Generates **AI-based cover letters**
- Calculates **job relevance score**
- Sends selected jobs + cover letter to **Telegram**
- Stores extracted data in **Google Sheets**

---

## 🧠 Key Features

- 📄 CV parsing and skill extraction
- 🔍 Automated LinkedIn job search
- ✍️ AI-generated personalized cover letters
- 📊 Job relevance scoring using LLM
- 📬 Telegram bot notifications
- 📁 Google Sheets data storage
- 🔁 Retry & wait mechanism for LinkedIn requests

---

## 🛠️ Tech Stack

- **n8n** – Workflow Automation
- **Google Gemini (LLM)** – Cover letter & scoring
- **Telegram Bot API** – Job notifications
- **Google Sheets** – Structured data storage
- **LinkedIn (Web Scraping / Requests)**
- **Webhook API** – User input handling

---

## 🔄 Complete Workflow (As Per PPT)

### Step-by-Step Flow

1. **Webhook Node**

   - Receives user input (CV, skills, preferences)

2. **Extract CV Data (PDF)**

   - Reads and parses CV content

3. **Extract Summary & Skills**

   - AI extracts professional summary & skills

4. **Update Google Sheets**

   - Saves extracted summary & skills

5. **Generate LinkedIn Search URL**

6. **Request LinkedIn URL**

7. **Extract Job URLs from HTML**

8. **Check URLs**

   - If no jobs found → send “Sorry, no jobs found” to Telegram

9. **Split Job Links**

10. **Loop Through Job URLs**

11. **Wait Node**

    - Avoids LinkedIn rate limiting

12. **Request Individual Job Page**

13. **Extract Job Data**

    - Title, company, description, requirements

14. **Edit & Normalize Variables**

15. **Generate Cover Letter (LLM – Gemini)**

16. **Extract Match Score & Message**

    - AI evaluates job relevance

17. **Score Validation**

    - If score > 50 → job is valid

18. **Send Telegram Message**
    - Job details + cover letter + score

---

## 📬 Telegram Message Format

Each successful job sends:

- 🏢 Company Name
- 💼 Job Title
- 🔗 Apply Link
- 📊 Match Score
- ✉️ AI-Generated Cover Letter

---

## 📁 Data Storage

All extracted and generated data is stored in:

- **Google Sheets**
  - CV summary
  - Skills
  - Job links
  - Match scores

---

## 🎯 Use Case

This system is ideal for:

- Job seekers
- Freelancers
- Recruitment automation
- AI-powered job matching platforms

---

## 👥 Team Members

- **M. Umar Alam** – 23-NTU-CS-1197
- **M. Talha Khalid** – 23-NTU-CS-1196
- **Hanain Iftikhar** – 23-NTU-CS-1220

---

## 🚀 Future Enhancements

- Resume ranking improvement
- Multi-platform job search (Indeed, Glassdoor)
- User dashboard
- Email notifications
- Advanced filtering (salary, remote, company size)

---

## ❓ Questions

For any queries or improvements, feel free to reach out.

---

**📌 Agentic AI makes job hunting smarter, faster, and automated.**
