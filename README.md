# 🌐 Solace Auth – Authentication System (React + Node.js + MySQL)

Solace Auth is a simple and secure authentication system built using:

- **React (Frontend)**
- **Node.js + Express (Backend)**
- **MySQL (Database)**
- **bcryptjs (Password hashing)**
- **JWT (Token-based authentication)**

This project includes:

✔ User Registration  
✔ User Login  
✔ Password Hashing  
✔ MySQL Database Integration  
✔ JWT Token Generation  
✔ React UI with Solace Logo  
✔ Error Handling (Frontend + Backend)

---

## 🚀 Tech Stack

### **Frontend**
- React
- Axios
- CSS (Custom)

### **Backend**
- Node.js
- Express.js
- bcryptjs
- JSON Web Token (JWT)
- MySQL2

### **Database**
- MySQL  
- Users table contains:
  - `id`
  - `username`
  - `email`
  - `password`
  - `created_at`

---

## 📁 Project Structure
solace-auth/
│
├── backend/
│ ├── server.js
│ ├── db.js
│ ├── routes/
│ │ └── auth.js
│ ├── .env
│
└── frontend/
├── src/
│ ├── Login.js
│ ├── Register.js
│ ├── App.css
│ └── assets/
│ └── solace-logo.png



---

## 🔧 Installation & Setup

### **Backend Setup**
```bash
cd backend
npm install



Create a .env file:

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=solace_crm
JWT_SECRET=supersecretkey
PORT=5000


Start backend:

node server.js
Frontend Setup
cd frontend
npm install
npm start


API Endpoints
Register User
POST /api/auth/register

Body:

{
  "username": "deepak",
  "email": "deepak@example.com",
  "password": "123456",
  "confirmPassword": "123456"
}
Login User
POST /api/auth/login

Body:

{
  "email": "deepak@example.com",
  "password": "123456"
}

Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

📄 License

This project is open-source and free to use.

💙 Author

Created by Deepak (Deadpool1827)
GitHub: https://github.com/Deadpool1827
