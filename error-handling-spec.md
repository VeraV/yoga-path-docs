# Error Handling Infrastructure

## Why

Every feature needs a consistent way to catch, format, and display errors. Shared infrastructure should be set up early so features can plug into it.

## What

Three shared pieces that all features depend on:
1. **Server:** A global exception handler that catches all exceptions and returns structured JSON responses
2. **Client:** An axios interceptor that handles 401 (unauthorized) globally
3. **Client:** A reusable ErrorMessage component for displaying errors in pages

Feature-specific error handling (service error messages, page-level try/catch) is documented in each feature's spec.

### Server -- GlobalExceptionHandler

Three tiers of exception handling:

**1. Validation errors** (MethodArgumentNotValidException) -> 400:
```json
{ "timestamp", "status": 400, "error": "Validation Failed", "errors": { "fieldName": "message" } }
```

**2. RuntimeExceptions** (all service-layer errors) -> 400:
```json
{ "timestamp", "status": 400, "error": "Bad Request", "message": "descriptive message" }
```

**3. All other exceptions** -> 500:
```json
{ "timestamp", "status": 500, "error": "Internal Server Error", "message": "An unexpected error occurred" }
```

### Client -- Axios Interceptor

On 401 response:
1. Clears localStorage (token, userId, email, name)
2. Redirects to `/login` (with loop prevention -- skips if already on /login)

All other errors bubble to the calling page.

### Client -- ErrorMessage Component

Simple presentational component. Accepts `message: string` prop, renders a `<div className="error-message"><p>{message}</p></div>`.

### Client -- Page Error Pattern

All pages follow the same convention:
- Local `error` state (string)
- `setError("")` before each action
- try/catch around API calls with generic hardcoded messages
- `{error && <ErrorMessage message={error} />}` in JSX

## Constraints

### Must

- **Server:** `@RestControllerAdvice` with `@ExceptionHandler` for three exception tiers
- **Server:** All service errors thrown as RuntimeException (no custom exception classes)
- **Client:** Axios response interceptor for global 401 handling
- **Client:** Per-page try/catch with local error state
- **Client:** ErrorMessage component for consistent error display

### Out of Scope

- Server error messages are not propagated to client UI (generic messages used instead)
- No custom exception classes on server
- No error logging strategy (server or client)
- No retry mechanisms
- No toast/notification system -- errors shown inline
- Dashboard silently swallows errors (console.error only)

## Tasks

### Server

**1. Global Exception Handler**
**What:** Centralized handler for validation errors (400 with field-level messages), runtime exceptions (400 with message), and unexpected errors (500 with generic message).
**Files:**
- `server/src/main/java/com/yogapath/exception/GlobalExceptionHandler.java`

### Client

**2. Axios Error Interceptor**
**What:** Response interceptor that catches 401, clears auth data from localStorage, and redirects to login with loop prevention.
**Files:**
- `client/src/api/axios.ts`

**3. ErrorMessage Component**
**What:** Presentational component that displays an error message string in a styled div.
**Files:**
- `client/src/components/common/ErrorMessage.tsx`

## Current State

Fully implemented on both client and server. No existing tests for error handling infrastructure.
