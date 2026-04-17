<div align="center">
  <h1>🦷 AI Dental Appointment Booking Agent 🏥</h1>
  <p><i>A full-stack, production-grade conversational AI agent that books real dental appointments via natural language.</i></p>
  
  <p>
    <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/PydanticAI-E53935?style=for-the-badge&logo=python&logoColor=white" alt="PydanticAI" />
    <img src="https://img.shields.io/badge/Google_Calendar-4285F4?style=for-the-badge&logo=google-calendar&logoColor=white" alt="Google Calendar" />
    <img src="https://img.shields.io/badge/Pinecone-000000?style=for-the-badge&logo=pinecone&logoColor=white" alt="Pinecone" />
    <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  </p>
</div>

---

## ⚡ Overview

Welcome to the **Conversational Dental Appointment System**. Powered by **PydanticAI**, **FastAPI**, **Google Calendar**, and **Pinecone**, this assistant bridges the gap between conversational AI and real-world scheduling. Users chat with the agent via a sleek React UI, while the system handles validation, scheduling, personalized memory, and data retrieval seamlessly!

## ✨ Core Features

| Feature | Description |
| ------- | ----------- |
| 🗣️ **Conversational AI** | Book appointments fluidly using natural language processing. |
| ✅ **Smart Validation** | Automatic validation for dates, times, phone numbers, and emails. |
| 📅 **Google Calendar Sync** | Real-time availability checking and direct slot booking. |
| 🧠 **Intelligent Memory** | Remembers user preferences, history, and contact details. |
| 📚 **RAG Powered** | Integrated **Pinecone** retrieval for custom Clinic policies and General Dental knowledge. |
| 🔒 **Security First** | Built-in rate limiting and strict constraints on sensitive data. |

---

## 🏗️ Architecture

```mermaid
graph LR
    User([User]) --> UI[React UI]
    UI --> API[FastAPI Backend]
    API --> Agent[PydanticAI LLM]
    Agent --> GC[Google Calendar]
    Agent --> PC[(Pinecone DB)]
```

> **Project Structure**
> - `/backend` - FastAPI application, LLM agents, vector DB clients, and RAG ingestion.
> - `/frontend` - React application providing the chat interface.

---

## 🚀 Getting Started

### 1. Environment Setup
Create a `.env` file in the `backend/` directory:
```env
OPENROUTER_API_KEY=your_openrouter_key
PINECONE_API_KEY=your_pinecone_key
PINECONE_INDEX_NAME=dental-appointments
GOOGLE_CALENDAR_ID=primary
```

### 2. Google Calendar Integration 🗓️
1. Create a Google Cloud OAuth client.
2. Download `credentials.json` and place it inside the `backend/` directory.
3. Run `python quickstart.py` to generate `token.json`.

### 3. Pinecone Database Setup 🌲
Create an index from your Pinecone dashboard:
- **Name:** `dental-appointments`
- **Dimension:** `64`
- **Metric:** `cosine`

### 4. RAG Knowledge Bases 🧠
Initialize the two distinct knowledge spaces (Clinic Knowledge and General Dental Knowledge):
```bash
python backend/app/create_rag_indexes.py
```
*(Remember to execute ingestion scripts whenever your source documents change!)*

---

## 💻 Running the Application

### ⚙️ Backend (FastAPI)
```bash
cd backend
uv run uvicorn main:app --reload --port 8000
```
*API will run on [http://localhost:8000](http://localhost:8000)*

### 🎨 Frontend (React)
```bash
cd frontend
npm install
npm install react-markdown remark-gfm
npm start
```
*UI will run on [http://localhost:3000](http://localhost:3000)*

---

## 📡 API Reference

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/chat` | Chat directly with the AI Agent. |
| `POST` | `/book` | Confirm and create an appointment. |
| `POST` | `/check_slot` | Validate if a time slot is open. |
| `GET` | `/appointments?user_id=email` | Query a user's appointment history. |

---

## 🛡️ User Memory & Privacy

We take privacy seriously. The AI's memory is specifically scoped.

✅ **What is Stored:** Name, Email, Phone, User Preferences, Appointment History.  
❌ **What is NEVER Stored:** Medical diagnoses, Payment data, Sensitive personal attributes.

*Rate limiting is enforced at **10 requests per minute per IP** to prevent abuse.*

---

## 🛠️ Troubleshooting & Testing

**Testing:** 
Simply type *"I want to book a dental appointment"*, provide the requested details, and confirm!

**Common Issues:**
- **Google OAuth Errors:** Ensure you have added yourself as a "Test User" in the Google Cloud Console OAuth consent screen.
- **Pinecone Errors:** Double-check your dimension size (`64`) and ensure your API key is correctly loaded in the `.env` file.
