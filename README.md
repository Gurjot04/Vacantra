# 🧑‍💼 Vacantra – Smart Job Portal Platform  
A full-stack job portal built using **Next.js 14**, **TypeScript**, **Prisma**, and **PostgreSQL**, enabling users to create accounts, manage job preferences, browse job listings, and receive personalized job alerts.

Vacantra aims to provide a **modern and efficient job-search experience** with secure authentication, clean UI, and scalable backend architecture.

---

## 🚀 Features

### 🔐 Authentication & Authorization
- Email + Password login system using **NextAuth Credentials Provider**
- Secure password hashing with **bcrypt**
- JWT-based sessions
- Protected routes (dashboard, preferences, job tracking)

### 💼 Job Management
- Browse available job listings  
- Filter jobs based on user preferences  
- View job details  
- Save jobs in user dashboard  

### 🎯 User Preferences
- Set job type preferences (IT, Finance, Education, etc.)
- Select experience level & salary expectation  
- Backend auto-matches jobs based on preferences  

### 🔔 Alerts & Notifications
- Personalized job recommendations  
- Real-time job alerts based on stored preferences  
- Smart backend filtering logic  

### 🗃️ Database & ORM
- PostgreSQL (Supabase) as primary database  
- Prisma as ORM  
- Optimized relational schema for users, jobs, preferences, alerts

---

## 🛠️ Tech Stack

### **Frontend**
- Next.js 14 (App Router)
- TypeScript
- TailwindCSS (optional UI work)

### **Backend**
- API Routes (Next.js)
- NextAuth.js (Credentials Provider)
- Prisma ORM

### **Database**
- PostgreSQL  
- Hosted on **Supabase**

### **Tools**
- VS Code  
- Git & GitHub  
- Vercel (deployment)  
- npm  

---

## 📂 Folder Structure

vacantra/
├── app/
│ ├── api/
│ │ ├── auth/
│ │ │ ├── register/route.ts
│ │ │ └── [...nextauth]/route.ts
│ ├── login/
│ ├── register/
│ └── dashboard/
├── prisma/
│ └── schema.prisma
├── lib/
│ └── prisma.ts
├── public/
├── .env
├── package.json
└── README.md


---

## 🔧 Getting Started

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Gurjot04/vacantra.git
cd vacantra

2️⃣ Install Dependencies
npm install

3️⃣ Configure Environment Variables
Create a .env file:
DATABASE_URL="your_supabase_postgres_url"
NEXTAUTH_SECRET="random_secret_here"

4️⃣ Run Database Migrations
npx prisma migrate dev

5️⃣ Start Development Server
npm run dev


🧩 Database Schema (Prisma)

Key models inside schema.prisma:

User

Job

Preference

JobAlert

Includes all relational logic for storing users + job preferences + alerts.
