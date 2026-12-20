# Rohit Kumar — Full-Stack MERN Portfolio

A full-stack **MERN portfolio** for **Rohit Kumar — Full Stack + AI/ML Developer**.

Built with a **React + Vite frontend**, a **Node.js + Express + Mongoose backend**, and **MongoDB**. All content is loaded from the database through a REST API and managed from a private admin panel.

🔗 **Live Demo:** [rohit-portfolio-qv9p.onrender.com](https://rohit-portfolio-qv9p.onrender.com/)

> Hosted on a free plan. If the site was idle, the first load can take up to a minute.

---

## ✨ Features

- **Multi-page app** — Home, About, Skills, Projects, Project Details, Experience, Education, Achievements, Blog, Resume, Contact
- **Dark / Light mode** — one-click theme toggle
- **AI chat assistant** — floating widget that answers questions about my projects, skills and education
- **Project detail pages** — overview, problem, implementation, results and future work
- **Working contact form** — saves messages to the database
- **Private admin panel** — login-protected, to update site content without changing code
- **Responsive** — works on mobile, tablet and laptop

---

## 🧱 Tech Stack

| Layer    | Tech                                               |
| -------- | -------------------------------------------------- |
| Frontend | React 18, Vite, React Router 6, Axios, React Icons |
| Backend  | Node.js, Express, Mongoose                         |
| Database | MongoDB (Atlas)                                    |
| Auth     | JWT, bcryptjs                                      |
| Security | Helmet, CORS, express-rate-limit                   |
| Hosting  | Render, MongoDB Atlas                              |

---

## 📁 Project Structure

```
rohit_portfolio/
├── client/        # React + Vite frontend
│   └── src/
│       ├── pages/        # public pages and admin pages
│       ├── components/   # layout, home, chat, admin, ui
│       ├── api/          # Axios API client
│       └── data/         # fallback content
└── server/        # Express + MongoDB backend
    ├── routes/       # API routes
    ├── controllers/  # request logic
    ├── models/       # Mongoose schemas
    ├── middleware/   # auth, validation, errors
    └── server.js     # app entry
```

---

## 🚀 Getting Started (Local)

### Prerequisites

- [Node.js](https://nodejs.org/) v20+
- [MongoDB](https://www.mongodb.com/) — local, or a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster

### 1. Install dependencies

```bash
npm run install-all
```

### 2. Configure the backend

```bash
cp server/.env.example server/.env
```

Set at least `MONGO_URI` and `JWT_SECRET` in `server/.env`.

### 3. Run in development

```bash
npm run dev
```

- Frontend: http://localhost:5173
- Backend API: http://localhost:5000/api

---

## 👤 Author

**Rohit Kumar** — B.Tech CSE (AI), Supaul College of Engineering, Bihar

[LinkedIn](https://www.linkedin.com/in/rohit1004rk) · [GitHub](https://github.com/rohit1004rk) · [LeetCode](https://leetcode.com/u/rohit1004rk/)

---

## 📄 License

MIT — see [LICENSE](LICENSE).
