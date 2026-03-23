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

**2. PracticeLog DTOs**
**What:** Request DTO with Jakarta validation (min/max on minutes, size on notes) and response DTO with all fields including createdAt.
**Files:**
- `server/src/main/java/com/yogapath/dto/PracticeLogRequest.java`
- `server/src/main/java/com/yogapath/dto/PracticeLogResponse.java`

**3. PracticeLog Service**
**What:** Full CRUD -- create (validates user exists), get by id, get by userId, get by date range, update (preserves userId/createdAt), delete (validates exists). Throws RuntimeException: "User not found with id: {id}", "Practice log not found with id: {id}".
**Files:**
- `server/src/main/java/com/yogapath/service/PracticeLogService.java`

**4. PracticeLog Controller**
**What:** Six endpoints -- POST (201), GET by id, GET by userId, GET by date range (query params), PUT, DELETE (204).
**Files:**
- `server/src/main/java/com/yogapath/controller/PracticeLogController.java`

### Client

**5. PracticeLog Types**
**What:** TypeScript interfaces for PracticeLogRequest and PracticeLogResponse.
**Files:**
- `client/src/types/practiceLog.types.ts`

**6. PracticeLog API**
**What:** Axios calls for CRUD operations and date range query.
**Files:**
- `client/src/api/practiceLogApi.ts`

**7. PracticeLog Page**
**What:** Two-column layout -- left: form with date/minutes/notes inputs; right: practice history list with delete buttons and confirmation dialogs. Try/catch with generic error messages "Failed to load practice logs", "Failed to add practice log", "Failed to delete practice log".
**Files:**
- `client/src/pages/PracticeLog.tsx`

## Current State

Fully implemented on both client and server. No existing tests for this feature.
