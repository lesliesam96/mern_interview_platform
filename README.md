# 🚀 Full-Stack Interview & Coding Platform

A modern **full-stack web application** designed to simulate real-world technical interviews with **live coding**, **video calls**, **secure code execution**, and **automated feedback** — built with scalability, performance, and developer experience in mind.

---

## ✨ Highlights & Features

### 🧑‍💻 Developer Experience

* **VS Code–like in-browser Code Editor**
* Secure code execution in an **isolated sandboxed environment**
* **Auto-evaluation engine** (test cases → success / failure)
* 🎉 Confetti animation on success
* 🔔 Smart notifications on failure

### 🎥 Real-Time Interview Experience

* **1-on-1 video interview rooms**
* Live **microphone & camera controls**
* Screen sharing & recording
* Real-time chat messaging
* 🔒 Room locking (maximum 2 participants)

### 🧭 Dashboard & Practice

* Interactive dashboard with **live stats**
* Dedicated **Practice Problems page** (solo coding mode)

### 🔐 Authentication & Security

* Secure authentication via **Clerk**
* Environment-based configuration
* Role-based access patterns

### 🧠 Background Processing

* **Async background jobs** using Inngest
* Event-driven architecture for scalability

### 🧰 Engineering & Tooling

* RESTful API built with **Node.js & Express**
* Efficient data fetching & caching with **TanStack Query**
* Git & GitHub workflow (branches, PRs, reviews, merges)
* **CodeRabbit** for automated PR analysis & optimization

### 🚀 Deployment

* Production-ready deployment on **Sevalla** (free-tier friendly)
* Clean `.env`-based configuration
* Optimized for cloud environments

---

## 🏗️ Tech Stack

**Frontend**

* React
* TanStack Query
* Clerk Auth
* Stream API (video & chat)

**Backend**

* Node.js
* Express
* MongoDB
* Inngest (background jobs)

**DevOps & Tooling**

* Git & GitHub
* CodeRabbit
* Environment-based configs
* Cloud deployment

---

## 📁 Project Structure

```bash
.
├── backend/        # Node.js + Express API
├── frontend/       # React client
├── docs/           # Architecture & screenshots
├── .github/        # GitHub workflows
├── README.md
└── .env.example
```

---

## 🔐 Environment Variables

### Backend (`/backend/.env`)

```env
PORT=3000
NODE_ENV=development

DB_URL=your_mongodb_connection_url

INNGEST_EVENT_KEY=your_inngest_event_key
INNGEST_SIGNING_KEY=your_inngest_signing_key

STREAM_API_KEY=your_stream_api_key
STREAM_API_SECRET=your_stream_api_secret

CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key

CLIENT_URL=http://localhost:5173
```

---

### Frontend (`/frontend/.env`)

```env
VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
VITE_API_URL=http://localhost:3000/api
VITE_STREAM_API_KEY=your_stream_api_key
```

---

## ▶️ Running the Project Locally

### 🔧 Start the Backend

```bash
cd backend
npm install
npm run dev
```

### 🔧 Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Frontend will be available at:

```
http://localhost:5173
```

Backend API:

```
http://localhost:3000
```

---

## 🎯 Project Goals

This project was built to:

* Simulate **real technical interview conditions**
* Demonstrate **full-stack engineering skills**
* Showcase **real-time systems, async jobs, and secure execution**
* Follow **production-grade architecture & workflows**

---

## 📊 Repository Stats

* ⭐ **100+ stars**
* 🍴 **50+ forks**
* 🧑‍💻 Actively maintained

---

## 📌 Future Improvements

* CI/CD pipelines
* Unit & integration testing
* AI-assisted interview feedback
* Kubernetes deployment




