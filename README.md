# Secure Auth System

A secure authentication backend built with **Node.js**, **Express.js**, and **MongoDB**. This project implements modern authentication and authorization mechanisms including JWT-based authentication, refresh token rotation, OTP verification, session management, and Google OAuth integration.

---

## Features

### Authentication
- User Registration
- User Login
- Protected Routes
- User Identification from Requests

### JWT Security
- Access Token Generation
- Refresh Token Generation
- Token Verification
- Refresh Token Rotation

### Session Management
- Multiple Active Sessions
- Logout Current Device
- Logout From All Devices

### OTP Authentication
- OTP Generation
- Email OTP Verification
- Secure OTP Validation

### OAuth Integration
- Google Sign-In Authentication

### Database
- MongoDB Integration
- Mongoose ODM

---

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose
- JSON Web Tokens (JWT)
- Google OAuth 2.0
- Nodemailer
- dotenv

---

## Project Structure

```text
secure-auth-system
│
├── src
│   ├── config
│   │   ├── config.js
│   │   └── database.js
│   │
│   ├── controllers
│   │   └── auth.controller.js
│   │
│   ├── models
│   ├── routes
│   ├── services
│   │   └── email.service.js
│   │
│   └── utils
│       └── utils.js
│
├── .gitignore
├── package.json
├── package-lock.json
├── server.js
└── README.md
```

---

## Authentication Workflow

### User Registration
1. User submits registration details.
2. Data is validated and stored in MongoDB.
3. Account is successfully created.

### User Login
1. User provides credentials.
2. Credentials are verified.
3. Access Token and Refresh Token are generated.
4. Session is created and stored.

### Access Protected Routes
1. User sends Access Token.
2. Token is verified.
3. Requested resource is returned.

### Refresh Token Flow
1. Access Token expires.
2. Refresh Token is verified.
3. New Access Token is issued.
4. Refresh Token is rotated for enhanced security.

### Logout
1. Current session is invalidated.
2. User is logged out from the current device.

### Logout From All Devices
1. All active sessions are removed.
2. User is logged out everywhere.

### OTP Verification
1. OTP is generated and emailed.
2. User submits OTP.
3. OTP is verified successfully.

---

## Environment Variables

Create a `.env` file in the project root and add:

```env
PORT=5000

MONGO_URI=your_mongodb_connection_string

JWT_SECRET=your_jwt_secret

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
GOOGLE_REFRESH_TOKEN=your_google_refresh_token

GOOGLE_USER=your_email
```

> Never commit your `.env` file to GitHub.

---

## Installation

### Clone Repository

```bash
git clone https://github.com/your-username/secure-auth-system.git
```

### Navigate to Project

```bash
cd secure-auth-system
```

### Install Dependencies

```bash
npm install
```

### Start Server

```bash
npm start
```

### Development Mode

```bash
npm run dev
```

---

## API Endpoints

| Method | Endpoint | Description |
|----------|----------|-------------|
| POST | /register | Register a new user |
| POST | /login | Login user |
| POST | /refresh-token | Generate new access token |
| POST | /logout | Logout current device |
| POST | /logout-all | Logout from all devices |
| POST | /send-otp | Send OTP |
| POST | /verify-otp | Verify OTP |
| GET | /profile | Protected route |

> Endpoints may vary depending on implementation.

---

## Security Features

- JWT Authentication
- Refresh Token Rotation
- Session-Based Security
- Secure Logout Mechanism
- OTP Verification
- Password Hashing
- Environment Variable Protection
- Authentication Middleware

---

## Future Improvements

- Password Reset via Email
- Two-Factor Authentication (2FA)
- Role-Based Access Control (RBAC)
- API Documentation using Swagger
- Rate Limiting
- Account Lockout Protection

---

## Author

**Monalisha Rakshit**

Backend authentication system demonstrating secure authentication practices using Node.js, Express.js, MongoDB, JWT, OTP Verification, Session Management, and Google OAuth.
