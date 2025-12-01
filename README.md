# Xiaomi Auth Dashboard — Full Stack Web Application

A scalable, secure, and modern full-stack web application built for the Frontend Developer Intern assignment.  
This project includes **user authentication**, **protected dashboard**, and **task CRUD operations**, with full integration of **MongoDB Atlas** and **Postman API testing**.

---

## 🚀 Tech Stack

### **Frontend**
- **Next.js (React Framework)**
- **TailwindCSS** for fast, responsive UI
- **Axios** for API communication
- **JWT-based authentication** handled via frontend token storage
- Clean folder structure with reusable components

### **Backend**
- **Node.js + Express.js**
- **MongoDB Atlas** (Cloud Database)
- **Mongoose** for ORM
- **JWT Authentication**
- **bcrypt** for secure password hashing
- Proper MVC folder structure (routes, controllers, middleware, models)

### **Tools Used**
- **Postman** → API testing (Signup, Login, Protected Routes, CRUD)
- **MongoDB Atlas** → Cloud database used to store users & tasks
- **VS Code** → Development environment
- **npm** → Dependency management

---

## 📁 Project Structure

Xiaomi/
│
├── backend/
│ ├── controllers/
│ ├── middleware/
│ ├── models/
│ ├── routes/
│ ├── server.js
│ ├── config/
│ └── .env
│
└── frontend/
├── pages/
├── components/
├── lib/
├── utils/
├── styles/
├── public/
└── .env.local


- **Backend** handles authentication, JWT verification, and CRUD APIs.
- **Frontend** consumes APIs, displays data, and maintains protected routes.

---

## 🔐 Core Features

### ✔ **User Authentication (JWT)**
- Signup & Login with encrypted passwords  
- Token-based authentication  
- Protected routes using middleware  

### ✔ **User Dashboard**
- Displays logged-in user profile
- Fully protected route (only accessible after login)

### ✔ **Task Management (CRUD)**
- Create, Read, Update, Delete tasks  
- Search & filter support  
- User-specific tasks

### ✔ **Security**
- Password hashing with bcrypt  
- JWT token verification  
- Form validation (client + server)

---

## 🗄️ Database — **MongoDB Atlas (Cloud)**

This project uses **MongoDB Atlas**, not local MongoDB.

### Collections:
- `users` → Stores user profiles with hashed passwords  
- `tasks` → Stores tasks linked with user ID  

Database is connected using environment variable:



MONGO_URI=<your Atlas connection string>


---

## 🧪 API Testing — **Postman**

All backend endpoints were tested and verified using Postman:

### Endpoints Tested:
- `POST /auth/signup`
- `POST /auth/login`
- `GET /auth/me` (Protected)
- `POST /tasks`
- `GET /tasks`
- `PUT /tasks/:id`
- `DELETE /tasks/:id`

Postman was used to:
- Validate authentication flow  
- Verify JWT protection  
- Test CRUD operations  
- Ensure MongoDB Atlas stores correct data  

---

## ⚙️ Setup & Installation

### 1️⃣ Clone the Repository
```bash
git clone <repo-url>
cd Xiaomi

2️⃣ Setup Backend
cd backend
npm install


Create .env:

MONGO_URI=your_mongodb_atlas_url
JWT_SECRET=your_secret_key
PORT=5000


Run backend:

npm run dev

3️⃣ Setup Frontend
cd ../frontend
npm install


Create .env.local:

NEXT_PUBLIC_API_URL=http://localhost:5000/api


Run frontend:

npm run dev

and open http://localhost:3000..