# Authentication

## Why

Users need secure access to personal yoga practice data (profiles, recommendations, practice logs). Authentication ensures only authorized users can view and modify their own data.

## What

A stateless JWT-based authentication system. The server issues a token on login/register, the client stores it in localStorage and sends it with every API request via `Authorization: Bearer <token>` header.

**User actions:**
- **Register** with name, email, and password -> receives JWT token -> auto-redirected to dashboard
- **Login** with email and password -> receives JWT token -> auto-redirected to dashboard

**Token lifetime:** 24 hours (86400000ms), configured via `jwt.expiration`. After expiration, the user must log in again.

**Protected routes without valid token:** Return HTTP 401. Client-side axios interceptor catches 401, clears localStorage, and redirects to `/login`. The `PrivateRoute` component redirects unauthenticated users to `/login` before any API call is made.

### API Endpoints

| Method | Endpoint | Auth | Request Body | Response | Status |
|--------|----------|------|-------------|----------|--------|
| POST | `/api/auth/register` | No | `{ name, email, password }` | `{ token, userId, email, name }` | 201 |
| POST | `/api/auth/login` | No | `{ email, password }` | `{ token, userId, email, name }` | 200 |
| GET | `/api/auth/verify` | Yes | -- | `{ id, name, email, enabled, createdAt }` | 200 |

**Validation:**
- `name`: required, 2-100 characters (register only)
- `email`: required, valid email format
- `password`: required, 6-100 characters (register), required (login)

**Server-side error messages:** "Email already exists", "Invalid email or password" (generic for not-found and wrong password), "Account is disabled"

**Client-side error messages:** "Invalid email or password" (login), "Registration failed. Email may already exist." (register)

### Database Schema

**Table: `users`**

| Column | Type | Constraints |
|--------|------|------------|
| id | BIGINT | PK, auto-increment |
| name | VARCHAR | NOT NULL |
| email | VARCHAR | UNIQUE, NOT NULL |
| password_hash | VARCHAR | NOT NULL |
| enabled | BOOLEAN | default true |
| created_at | TIMESTAMP | auto-generated, immutable |
| updated_at | TIMESTAMP | auto-updated |

Relations: One-to-One with YogaProfile (cascade delete), One-to-Many with PracticeLog (cascade delete)

## Constraints

### Must

- **Server:** Spring Boot 3.2.2, Spring Security 6.x, stateless session policy, CSRF disabled
- **JWT:** HMAC-SHA256 via JJWT 0.12.3, secret min 32 chars, claims: `sub` (email), `userId`, `iat`, `exp`
- **Password:** BCryptPasswordEncoder
- **Client:** React 19, react-router-dom v7, react-hook-form for validation, axios interceptors for token injection and 401 handling
- **Auth state:** React Context (`AuthContext`) with token verification on app load
- **Route protection:** `PrivateRoute` component using `<Outlet />` pattern
- **CORS:** Allowed origins configurable via `allowed.origins` property (dev: `localhost:3000`, `localhost:5173`)
- **Token storage:** localStorage (key: `token`), user data in React state only

### Out of Scope

- No refresh token mechanism -- user must re-login after 24h
- No password restoration/reset flow
- No rate limiting on auth endpoints
- No account lockout / brute force protection
- No email verification after registration
- Password minimum is only 6 characters
- No user update endpoint (name, email, password changes)
- No user deletion endpoint
- No user listing/search endpoint
- No role-based access control (authorities are empty)

## Tasks

### Server

**1. User Model & Repository**
**What:** User entity with JPA mappings (id, name, email, passwordHash, enabled, timestamps) and Spring Data repository with `findByEmail` and `existsByEmail` queries.
**Files:**
- `server/src/main/java/com/yogapath/model/User.java`
- `server/src/main/java/com/yogapath/repository/UserRepository.java`

**2. Auth DTOs**
**What:** Request/response objects for login, registration, and user data with Jakarta validation annotations.
**Files:**
- `server/src/main/java/com/yogapath/dto/LoginRequest.java`
- `server/src/main/java/com/yogapath/dto/LoginResponse.java`
- `server/src/main/java/com/yogapath/dto/UserRequest.java`
- `server/src/main/java/com/yogapath/dto/UserResponse.java`

**3. JWT Utility**
**What:** Token generation (email + userId claims, HS256) and validation (signature, expiration), with configurable secret and expiration.
**Files:**
- `server/src/main/java/com/yogapath/security/JwtUtil.java`
- `server/src/main/java/com/yogapath/security/TokenService.java`

**4. Auth Service**
**What:** Registration (email uniqueness check, BCrypt hashing, auto-login) and login (credential verification, enabled check) business logic. Throws RuntimeException: "Email already exists", "Invalid email or password", "Account is disabled", "User not found".
**Files:**
- `server/src/main/java/com/yogapath/service/AuthService.java`

**5. Auth Controller**
**What:** REST endpoints -- POST `/register` (201), POST `/login` (200), GET `/verify` (200, authenticated).
**Files:**
- `server/src/main/java/com/yogapath/controller/AuthController.java`

**6. JWT Authentication Filter**
**What:** Extracts Bearer token from request header, validates it, and sets authentication in SecurityContext for every request.
**Files:**
- `server/src/main/java/com/yogapath/security/JwtAuthenticationFilter.java`

**7. Security Configuration**
**What:** Stateless session policy, CSRF disabled, public/protected endpoint rules, JWT filter registration, CORS setup, BCrypt bean.
**Files:**
- `server/src/main/java/com/yogapath/config/SecurityConfig.java`

### Client

**8. Auth API Layer**
**What:** Axios instance with base URL config, request interceptor (attaches Bearer token), response interceptor (401 -> clear auth, redirect to login).
**Files:**
- `client/src/api/axios.ts`
- `client/src/api/authApi.ts`

**9. Auth Types**
**What:** TypeScript interfaces for LoginRequest, LoginResponse, RegisterRequest, UserResponse, AuthState.
**Files:**
- `client/src/types/auth.types.ts`

**10. Auth State Management**
**What:** React Context providing user state, isAuthenticated, isLoading, login/register/logout methods, and token verification on app load.
**Files:**
- `client/src/context/AuthContext.tsx`

**11. Login Page**
**What:** Login form with email/password validation (react-hook-form), try/catch with generic error message "Invalid email or password", redirect to dashboard on success.
**Files:**
- `client/src/pages/Login.tsx`

**12. Register Page**
**What:** Registration form with name/email/password validation (react-hook-form), try/catch with generic error message "Registration failed. Email may already exist.", redirect to dashboard on success.
**Files:**
- `client/src/pages/Register.tsx`

**13. Route Protection**
**What:** PrivateRoute guard -- shows loading spinner during auth check, renders child routes if authenticated, redirects to `/login` if not.
**Files:**
- `client/src/components/guards/PrivateRoute.tsx`

## Current State

Fully implemented on both client and server.

**Existing tests:**
- `server/` -- AuthServiceTest (registration, login, duplicate email, disabled account, token generation), JwtUtilTest (generation, extraction, validation, expiration)
