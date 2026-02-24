# User CRUD API – Production Ready

A fully functional RESTful REST API built using Express, MongoDB, and Mongoose.
Includes centralized error handling and Swagger documentation.
Deployed for production using Render.

---

## 🚀 Live Deployment

Live API Base URL:
https://api-7llw.onrender.com

Swagger Documentation:
https://api-7llw.onrender.com/api-docs

---

## 📌 Features

- Full CRUD Operations (Create, Read, Update, Delete)
- Centralized Global Error Handling
- Swagger (OpenAPI 3.0) Documentation
- Environment Variable Configuration
- Production Deployment

---

## 🔐 Required Environment Variables

Create a `.env` file and add:

PORT=5000  
MONGO_URI=your_mongodb_connection_string  

⚠️ Do not commit your `.env` file.

---

## 🛠️ Local Setup Instructions

1. Clone the repository:

git clone https://github.com/cherukuriyogini/API.git

2. Install dependencies:

npm install

3. Add environment variables in `.env`

4. Start the server:

npm run dev

Server runs locally at:
http://localhost:5000

Swagger docs locally:
http://localhost:5000/api-docs

---

## 📬 API Endpoints

| Method | Endpoint | Description |
|--------|----------|------------|
| POST   | /api/users | Create a user |
| GET    | /api/users | Get all users |
| GET    | /api/users/:id | Get user by ID |
| PUT    | /api/users/:id | Update user |
| DELETE | /api/users/:id | Delete user |

---

## 👩‍💻 Author

Cherukuri Yogini  
Backend Engineering Certification Project