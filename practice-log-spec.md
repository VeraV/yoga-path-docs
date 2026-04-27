# Practice Log

## Why

Users need to track their yoga practice sessions to monitor consistency and progress over time. Practice logs record what was done and when, providing a personal practice history.

## What

A CRUD feature for logging yoga practice sessions. Each log records the date, duration, and optional notes. Users can create, view, and delete their logs.

**User actions:**
- **Create a practice log** with date, duration, and optional notes -> log saved, prepended to history
- **View practice history** as a list ordered by newest first
- **Delete a practice log** with confirmation dialog -> log removed from history

### API Endpoints

All require authentication.

| Method | Endpoint | Request | Response | Status |
|--------|----------|---------|----------|--------|
| POST | `/api/practice-logs` | `PracticeLogRequest` | `PracticeLogResponse` | 201 |
| GET | `/api/practice-logs/{id}` | -- | `PracticeLogResponse` | 200 |
| GET | `/api/practice-logs/user/{userId}` | -- | `PracticeLogResponse[]` | 200 |
| GET | `/api/practice-logs/user/{userId}/range` | query: `startDate`, `endDate` | `PracticeLogResponse[]` | 200 |
| PUT | `/api/practice-logs/{id}` | `PracticeLogRequest` | `PracticeLogResponse` | 200 |
| DELETE | `/api/practice-logs/{id}` | -- | -- | 204 |

**PracticeLogRequest:**
- `userId`: required (Long)
- `practiceDate`: required (LocalDate / ISO string)
- `minutesPracticed`: required, 1-480
- `notes`: optional, max 1000 characters

**PracticeLogResponse:**
- `id`, `userId`, `practiceDate`, `minutesPracticed`, `notes`, `createdAt`

### Database Schema

**Table: `practice_logs`**

| Column | Type | Constraints |
|--------|------|------------|
| id | BIGINT | PK, auto-increment |
| user_id | BIGINT | FK to users, NOT NULL |
| practice_date | DATE | NOT NULL |
| minutes_practiced | INTEGER | NOT NULL |
| notes | TEXT | |
| created_at | TIMESTAMP | auto-generated, immutable |

Relation: ManyToOne to User (cascade delete from User side).

## Constraints

### Must

- **Server:** Spring Data JPA, `@Valid` on controller inputs, ManyToOne to User (LAZY fetch), ordered by practiceDate DESC
- **Server validation:** minutesPracticed 1-480, notes max 1000 chars
- **Client:** react-hook-form with validation (minutesPracticed 1-300, practiceDate required), form defaults to today's date and 30 minutes
- **Client display:** List view ordered newest first, each entry shows date, duration, notes, and delete button
- **Delete:** Confirmation dialog before deletion

### Out of Scope

- No edit UI on client (server PUT endpoint exists but client doesn't expose it)
- No date range filtering UI on client (server endpoint exists but client doesn't use it)
- No practice statistics or summaries
- Client max (300) differs from server max (480) for minutesPracticed

## Tasks

### Server

**1. PracticeLog Model & Repository**
**What:** PracticeLog entity with ManyToOne to User, date/minutes/notes fields, and repository with queries for by-user (ordered DESC) and by-date-range.
**Files:**
- `server/src/main/java/com/yogapath/model/PracticeLog.java`
- `server/src/main/java/com/yogapath/repository/PracticeLogRepository.java`

**Verify:** No dedicated test; indirectly covered by `(cd server && ./mvnw test -Dtest=PracticeLogServiceTest)`.

**2. PracticeLog DTOs**
**What:** Request DTO with Jakarta validation (min/max on minutes, size on notes) and response DTO with all fields including createdAt.
**Files:**
- `server/src/main/java/com/yogapath/dto/PracticeLogRequest.java`
- `server/src/main/java/com/yogapath/dto/PracticeLogResponse.java`

**Verify:** No tests cover this task yet.

**3. PracticeLog Service**
**What:** Full CRUD -- create (validates user exists), get by id, get by userId, get by date range, update (preserves userId/createdAt), delete (validates exists). Throws RuntimeException: "User not found with id: {id}", "Practice log not found with id: {id}".
**Files:**
- `server/src/main/java/com/yogapath/service/PracticeLogService.java`

**Verify:** `(cd server && ./mvnw test -Dtest=PracticeLogServiceTest)`

**4. PracticeLog Controller**
**What:** Six endpoints -- POST (201), GET by id, GET by userId, GET by date range (query params), PUT, DELETE (204).
**Files:**
- `server/src/main/java/com/yogapath/controller/PracticeLogController.java`

**Verify:** No tests cover this task yet.

### Client

**5. PracticeLog Types**
**What:** TypeScript interfaces for PracticeLogRequest and PracticeLogResponse.
**Files:**
- `client/src/types/practiceLog.types.ts`

**Verify:** No tests — type-only, intentionally not covered.

**6. PracticeLog API**
**What:** Axios calls for CRUD operations and date range query.
**Files:**
- `client/src/api/practiceLogApi.ts`

**Verify:** `(cd client && npx jest src/api/__tests__/practiceLogApi.spec.ts)`

**7. PracticeLog Page**
**What:** Two-column layout -- left: form with date/minutes/notes inputs; right: practice history list with delete buttons and confirmation dialogs. Try/catch with generic error messages "Failed to load practice logs", "Failed to add practice log", "Failed to delete practice log".
**Files:**
- `client/src/pages/PracticeLog.tsx`

**Verify:** `(cd client && npx jest src/pages/__tests__/PracticeLog.spec.tsx)`

## Validation

End-to-end verification that practice-log CRUD works after all tasks are complete.

### Automated checks

- **Server full suite:** `(cd server && ./mvnw test)`
- **Server practice-log-specific:** `(cd server && ./mvnw test -Dtest=PracticeLogServiceTest)` — covers create (with user-existence check), find by id, find by userId (DESC order), find by date range, update (preserves userId / createdAt), delete (existence check), and the two RuntimeException paths.
- **Client full suite:** `(cd client && npm test)`
- **Client practice-log-specific:**
  - `npx jest src/api/__tests__/practiceLogApi.spec.ts` — request shapes for POST / GET-by-user / GET-range / PUT / DELETE.
  - `npx jest src/pages/__tests__/PracticeLog.spec.tsx` — form validation (required date, minutes 1–300), success path (log appears at top of history), failure paths render `<ErrorMessage />`, delete confirmation flow, empty-state rendering.

### Manual checks (UI)

1. **Add log:** From an authenticated session, open `/practice-log`. Confirm the form pre-fills today's date and 30 minutes. Submit → entry appears at top of the history list.
2. **Validation (client):** Try submitting with minutes = 0 or > 300 → react-hook-form error inline; no API call made.
3. **Validation (server):** Bypass client validation in DevTools and POST minutes = 500 → server rejects with 400; UI shows "Failed to add practice log".
4. **Notes optional:** Submit a log without notes → succeeds; the entry shows date / minutes only.
5. **Notes max length:** Paste 1100 characters into notes → server rejects with 400; UI shows "Failed to add practice log".
6. **Delete:** Click delete on an entry → confirmation dialog. Cancel → entry stays. Confirm → entry removed; on failure, "Failed to delete practice log" rendered.
7. **History order:** Add three logs with different dates → list shows newest practice date first, regardless of creation order.
8. **Auth required:** Log out and visit `/practice-log` directly → redirected to `/login` (PrivateRoute).

### Known scope gaps (per spec — Out of Scope)

- No edit UI (server PUT exists but is unused by the client).
- No date-range filter UI (server GET-by-range exists but is unused).
- Client max (300) intentionally lower than server max (480).

## Current State

Fully implemented on both client and server. No existing tests for this feature.
