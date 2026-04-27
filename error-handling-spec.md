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

**Verify:** No tests cover this task yet.

### Client

**2. Axios Error Interceptor**
**What:** Response interceptor that catches 401, clears auth data from localStorage, and redirects to login with loop prevention.
**Files:**
- `client/src/api/axios.ts`

**Verify:** `npx jest src/api/__tests__/axios.spec.ts`

**3. ErrorMessage Component**
**What:** Presentational component that displays an error message string in a styled div.
**Files:**
- `client/src/components/common/ErrorMessage.tsx`

**Verify:** No tests — presentational only, intentionally not covered.

## Validation

End-to-end verification that the error-handling infrastructure works after all tasks are complete.

### Automated checks

- **Server:** `./mvnw test` — runs the backend suite. No dedicated `GlobalExceptionHandlerTest` exists; the error envelope is exercised indirectly via service-layer tests that throw RuntimeException paths (e.g., `AuthServiceTest`, `YogaProfileServiceTest`).
- **Client interceptor:** `npx jest src/api/__tests__/axios.spec.ts` — 4 tests pin: 401 redirect to `/login`, loop prevention when already on `/login`, non-401 errors bubbling, network errors (no `response`) bubbling.
- **Page-level error pattern:** indirectly covered by feature page tests (`Login.spec.tsx`, `Profile.spec.tsx`, `PracticeLog.spec.tsx`, `Recommendations.spec.tsx`, `Register.spec.tsx`), each asserting that failure paths render the message inside `<ErrorMessage />`.
- **Full client suite:** `npm test` from `client/`.

### Manual checks (UI)

1. **401 redirect flow:** Log in, then in DevTools delete the `token` key from localStorage (or let it expire). Trigger any authenticated request (e.g., navigate to `/profile`) → confirm `token`, `userId`, `email`, `name` are cleared and the URL changes to `/login`.
2. **Loop prevention:** Manually navigate to `/login` with a stale token still present, then trigger a 401 (e.g., via DevTools console hitting an authenticated endpoint). Confirm the page does **not** reload in a loop.
3. **Validation errors (400 with `errors` map):** On the Register page, submit an obviously invalid email. Server returns a field-level error → form shows it inline (per-feature, not the global `<ErrorMessage />`).
4. **Generic runtime errors (400 with `message`):** Submit registration with an existing email. Page catches the error and renders the hardcoded `"Registration failed. Email may already exist."` via `<ErrorMessage />`.
5. **Network errors (no response):** Stop the backend and submit a login. Page renders its hardcoded fallback message; no redirect occurs.
6. **Dashboard silent failure:** With recommendations endpoint failing, the Dashboard should **not** render an `<ErrorMessage />` — only a `console.error` is emitted (per spec's Out of Scope).

### Notes for future test work

- The interceptor is registered at module load. Tests that mock `../axios` (e.g., `authApi.spec.ts`) **bypass** the interceptor — those suites do not exercise 401 handling.
- jsdom's `Location` is non-configurable per WHATWG; `axios.spec.ts` patches the internal `LocationImpl.prototype` `href` setter to capture redirect calls. The technique is documented inline in the test file.

## Current State

Fully implemented on both client and server. No existing tests for error handling infrastructure.
