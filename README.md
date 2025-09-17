# MERN Auth API (Signup, Login, Forgot Password with Reset Link)

This project is a MERN stack application with user authentication features including Signup, Login with JWT, and Forgot Password flow via email reset link.

---

## 🚀 Features
- User Signup with unique email.
- JWT token-based login.
- Get user details API.
- Forgot password with secure reset password link (valid for 5 minutes).
- Password hashing (no plain text).
- Nodemailer integration for sending reset links.
- Clean code with MVC structure.

---

## 📌 API Endpoints

### 1. Signup
**POST** `/api/auth/signup`  
Body:
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john@example.com",
  "password": "123456"
}
2. Login
POST /api/auth/login
Body:

json
Copy code
{
  "email": "john@example.com",
  "password": "123456"
}
Response:

json
Copy code
{
  "token": "your_jwt_token"
}
3. Get User Details (Protected)
GET /api/auth/me
Headers:

makefile
Copy code
Authorization: Bearer <token>
4. Forgot Password
POST /api/auth/forgot-password
Body:

json
Copy code
{
  "email": "john@example.com"
}
Sends reset password link via email.

5. Reset Password
POST /api/auth/reset-password/:token
Body:

json
Copy code
{
  "newPassword": "new123",
  "confirmPassword": "new123"
}
