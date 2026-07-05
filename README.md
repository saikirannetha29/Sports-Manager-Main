# 🏆 Sports Manager

A **production-ready Sports Event Management Platform** designed to manage sports events, categories, teams, matches, and standings with **role-based admin access**.  
The system is inspired by **IPL / Olympics-style tournament workflows** and built with scalability and clean architecture in mind.

---

## 🌐 Live & Demo

- **Live Demo (Admin Panel):**  
  https://sports-manager-p215sl85n-saikirannetha29s-projects.vercel.app/admin/events

- **Video Demo:**  
  https://drive.google.com/file/d/1ozUOE04B8rUIWpYAV0sdCO0P1I881Whu/view?usp=drive_link

---

## 🚀 Features

### 🎯 Public Module
- View all sports events
- Browse sports under each event
- View teams, matches, and points tables
- Read-only access for users

### 🔐 Admin Module
- Secure authentication using JWT
- Role-based access control
- Persistent login sessions
- Full CRUD operations for:
  - Events
  - Sports
  - Teams
  - Matches
  - Standings / Points Tables

### 👥 Admin Roles
- **Super Admin**
  - Can manage **all events**
  - 
- **Normal Admin**
  - Can register via UI
  - Can manage **only their own events**

---

## 🧠 Application Flow

```
Event
 └── Sports
      └── Teams
           └── Matches
                └── Results
                     └── Points Table
```

---

## 🛠️ Tech Stack

| Layer        | Technologies |
|--------------|--------------|
| Frontend     | Next.js 14, React 18, TypeScript |
| Styling      | Tailwind CSS, Framer Motion |
| Backend      | Node.js, Express.js |
| Auth         | JWT |
| Database     | PostgreSQL |
| Deployment   | Vercel |

---

## 📦 Environment Variables

### Backend (`backend/.env`)

```
DATABASE_URL=postgresql://username:password@host:port/dbname
JWT_SECRET=your_jwt_secret
JWT_EXPIRES_IN=1d
CORS_ORIGIN=http://localhost:3000
```

### Frontend (`frontend/.env.local`)

```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

---

## 💻 Local Setup

```bash
git 
cd sports-manager
```

```bash
cd backend
npm install
npm run dev
```

```bash
cd frontend
npm install
npm run dev
```

---


## 📌 Contact

**Sai Kiran Madasu**  
📧 madasusaikiran06@gmail.com
