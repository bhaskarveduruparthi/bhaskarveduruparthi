<h1 align="center">Hi, I'm Sai Bhaskar Veduruparthi 👋</h1>

<p align="center">
  <b>SAP Technical Consultant · Full-stack Developer · Building with Generative AI</b><br>
  Hyderabad, India
</p>

<p align="center">
  <img alt="SAP" src="https://img.shields.io/badge/SAP-Fiori%20%7C%20UI5%20%7C%20BTP-0FAAFF?logo=sap&logoColor=white">
  <img alt="Angular" src="https://img.shields.io/badge/Angular-DD0031?logo=angular&logoColor=white">
  <img alt="Flask" src="https://img.shields.io/badge/Flask-000000?logo=flask&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
  <img alt="GenAI" src="https://img.shields.io/badge/GenAI-RAG%20%7C%20Gemini%20%7C%20Ollama-8A2BE2">
</p>

---

## About me

- 💼 **SAP Technical Consultant at YASH Technologies** with ~3 years of experience delivering enterprise applications
- 🧩 Work across **SAP Fiori / UI5, ABAP, File Lifecycle Management (FLM), SAP BTP and Integration Suite**
- 🛠️ Build **full-stack web apps** end to end with **Angular + PrimeNG** on the front and **Flask + MySQL** on the back
- 🤖 Bring **Generative AI** into business apps: RAG over company knowledge, LLM-written job descriptions, AI-scored candidates and AI-generated exam questions
- 🏆 **YASH Star Achiever Award (2024)** for delivering production-grade enterprise applications
- 🌱 Currently growing toward a **Generative AI Engineer** role

## Tech stack

| Area | Tools |
|---|---|
| **SAP** | Fiori, SAPUI5, ABAP, BTP, Integration Suite (CPI), FLM, RFC / PyRFC |
| **Frontend** | Angular, TypeScript, PrimeNG, Tailwind CSS, Chart.js |
| **Backend** | Python, Flask, SQLAlchemy, REST APIs, JWT auth, APScheduler |
| **Data** | MySQL, ChromaDB (vector store) |
| **AI / LLM** | RAG, Sentence-Transformers, Ollama (Llama 3.2), Google Gemini API, prompt design with structured JSON output |
| **Tools** | Git, GitHub, VS Code, Vercel |

## Featured projects

> These are production applications I built for real business teams, so the source code is private. I'm happy to walk through the architecture or do a live demo.

### 🧠 Knowledge Repository with an AI assistant
A searchable library of reusable SAP solutions with a submit → review → approve workflow, secure downloads and analytics.
The built-in **RAG assistant** embeds every solution into **ChromaDB**, retrieves the closest matches for a question and answers with a local **Llama 3.2** model through **Ollama**, using only the retrieved context. It can also turn a plain-English question like *"top 5 modules last quarter"* into a SQL report with Excel export.
`Angular 20` `PrimeNG` `Flask` `MySQL` `ChromaDB` `Ollama` `RAG`

### 📝 Secure online interview exam platform
Timed multiple-choice exams for candidate screening. The server keeps the clock, auto-submits when time runs out and scores with negative marking.
Anti-cheating controls include **office-network-only access, forced fullscreen, blocked copy/paste and single-session sign-in**, all with an audit log. Admin **AI tools** draft questions, flag ambiguous or duplicate ones, and summarise each candidate's strengths, using **Gemini or a local Ollama model**. Item analytics (discrimination index) flag weak questions.
`Angular 21` `Flask 3` `MySQL` `Gemini` `Ollama`

### 👥 Recruitment & talent acquisition tracker
Tracks hiring from **resource requisition** through business-unit approval, recruiter assignment, candidate pipeline and offer, with email notifications at every step and **20+ reports** (SLA, TAT, closures, vendor performance) exportable to Excel and PDF.
Uses the **Google Gemini API** to write job descriptions and to **score candidate profiles against a requisition**. Candidate contact details are never sent to the model.
`Angular 14` `PrimeNG` `Flask` `MySQL` `Google Gemini`

### 🏭 Supplier self-service portal on SAP ERP
Suppliers log in to see their purchase orders, delivery schedules, invoices, payment advice and statement of account.
The backend reads live data from **SAP ERP over RFC (PyRFC)** using custom function modules, and a scheduled job keeps a MySQL cache in sync.
`Angular 20` `Flask` `SAP RFC / PyRFC` `APScheduler` `MySQL`

### 📊 Resource utilization tracker
Weekly timesheets, project allocations and team utilization dashboards, with historical report import and **scheduled email reports and reminders**.
`Angular 20` `Tailwind CSS` `Flask` `MySQL` `Flask-Mail` `APScheduler`

### 🎓 SAP Fiori & UI5 sandbox
A learning playground for SAPUI5: XML views, controllers and dynamic `sap.m` controls, run with UI5 Tooling.
`SAPUI5` `JavaScript`

## What I enjoy

Connecting SAP systems to modern web apps, and adding AI where it saves people real time: finding the right past solution, writing the first draft, and flagging what needs a human look.

---

<p align="center"><i>Open to conversations about SAP BTP, full-stack development and Generative AI.</i></p>
