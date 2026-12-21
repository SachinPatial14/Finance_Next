# SachinPatial14/Finance_Next

## 1. Project Overview

### Project Introduction & Background
Finance_Next is a modern full-stack web application designed to help users track personal finances, monitor spending habits, and secure financial accounts through robust authentication mechanisms.

### Purpose & Objectives
- Provide a streamlined financial dashboard overview.
- Implement secure passwordless authentication via Email OTP.
- Ensure strict route protection and secure session handling using HTTP-only cookies and JWT.

### Problem Statement & Proposed Solution
Traditional financial applications often suffer from complex onboarding or insecure session management. Finance_Next solves this by combining passwordless OTP authentication, MongoDB data persistence, and edge middleware route protection in a lightning-fast Next.js architecture.

### Application Scope
- **In-Scope**: User sign up, email OTP verification, login, JWT session management, dashboard overview, and profile modals.
- **Out-of-Scope**: Automated bank API transaction syncing, multi-currency conversion engines, and native mobile applications.

### Key Features & Functionalities
- Secure Email OTP Verification (Nodemailer).
- MongoDB Persistence with Mongoose.
- Edge Middleware JWT Authentication Guards.
- Responsive Dashboard with User Profile Modals.

---

## 2. System Requirements & Technology Stack

### Functional & Non-Functional Requirements
- **Functional**: Users must verify email ownership via OTP before accessing the dashboard; tokens must expire after 7 days.
- **Non-Functional**: High availability through serverless API routes, cryptographic security via jose, and responsive UI scaling.

### Hardware & Software Requirements
- Node.js >= 20.x
- npm, yarn, pnpm, or bun
- MongoDB instance (Atlas or local)
- Gmail account with App Password configured

### Programming Languages & Frameworks
- **TypeScript / JavaScript**
- **Next.js 16 (App Router)**
- **React 19**
- **Tailwind CSS v4**

### Database Technologies
- **MongoDB** with **Mongoose v9** ODM.

### Third-Party Tools, Libraries & APIs
- `nodemailer` for SMTP email dispatch.
- `jose` for Edge-compatible JWT signing and verification.
- `bcryptjs` for cryptographic utilities.
- `zod` for schema validation.

---

## 3. System Architecture & Design

### Overall System Architecture & Module-Wise Architecture
The application follows a layered architecture separating client UI components, Edge routing middleware, Next.js API handlers, and MongoDB data models.

### 🔄 Project Workflow
Project workflow is a step-by-step process of planning, organizing, executing, and completing a project to achieve its goals efficiently.
1. **Initialization**: The application bootstraps with Next.js and loads environment variables.
2. **Authentication Request**: Users request an OTP via signup or login endpoints.
3. **Email Dispatch**: Nodemailer sends the 6-digit verification code.
4. **Verification & Upsert**: The user verifies the OTP, creating or updating the user document in MongoDB.
5. **JWT Issuance**: A secure HTTP-only cookie is issued containing the signed JWT.
6. **Middleware Enforcement**: Middleware intercepts requests to secure paths, verifying session validity.

### Database Design & Schema / ER Overview
The `User` schema stores `email`, `dob`, `age`, `gender`, `city`, `pincode`, `isVerified`, and `createdAt` timestamps with unique constraints on email.

### Data Flow & UI/UX Design Overview
Client actions trigger fetch requests to API routes, updating local React state and transitioning views seamlessly using Tailwind CSS utility classes.

---

## 4. Modules & Functional Implementation

### Explanation of Each Implemented Module
- **Authentication Module**: Handles email sign-up, login, OTP dispatch, and verification.
- **Dashboard Module**: Displays financial statistics summary cards and user profile details.
- **Database Module**: Establishes singleton Mongoose connections.

### User Roles & Permissions / Auth Guards
Authentication guards are enforced via Next.js middleware protecting `/dashboard/*` routes against unauthenticated requests.

### Core Business Logic
- Age calculation based on date of birth input during registration.
- In-memory temporary OTP storage with 10-minute expiration.

### API Endpoints & Integrations
| Method | Path | Auth Required | Description |
| :--- | :--- | :--- | :--- |
| POST | `/api/auth/signup` | No | Initiates signup by generating and emailing an OTP. |
| POST | `/api/auth/login` | No | Initiates login by sending an OTP to registered emails. |
| POST | `/api/auth/verify` | No | Validates OTP, persists user, and sets JWT cookie. |

### Important Source Files & Responsibilities
- `middleware.ts`: Edge JWT verification and route redirection.
- `models/User.ts`: Mongoose User schema definition.
- `app/api/auth/verify/route.ts`: Token issuance and database upsert logic.

---

## 5. Testing & Validation

### Testing Methodology
No automated unit or integration test suite is currently configured in `package.json` scripts.

### Validation Mechanisms
- Zod schema validation libraries available in dependencies.
- Runtime checks for required email and OTP parameters in API route handlers.

### Known Issues & Limitations
- In-memory `otpStore` Map resets upon serverless function cold starts; Redis is recommended for production scale.

---

## 6. Deployment, Maintenance & Future Scope

### Installation & Setup Instructions
```bash
git clone https://github.com/SachinPatial14/Finance_Next.git
cd Finance_Next
npm install
npm run dev
```

### Environment & Configuration Setup
Create a `.env.local` file with the following variables:
```env
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
EMAIL_USER=your_gmail_address
EMAIL_PASS=your_gmail_app_password
```

### Deployment Process
Deploy effortlessly on Vercel by importing the repository and configuring environment variables.

### Maintenance, Troubleshooting & Future Enhancements
Monitor server logs for Nodemailer and Mongoose connection errors. Future enhancements include full bank transaction syncing and advanced budgeting graphs.