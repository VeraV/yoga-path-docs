# Yoga Profile

## Why

After authentication, users need to describe their yoga preferences and goals so the system can generate personalized recommendations. The profile is required before any recommendations can be generated.

## What

A CRUD feature for managing a user's yoga profile. Each user has exactly one profile containing availability, practice preferences, and selected goals. Reference data (goals) is seeded on server startup.

**User actions:**
- **Create profile** with weekly availability, practice preferences, and selected goals -> profile saved, success message shown
- **Update profile** by modifying any field -> profile updated, success message shown

### API Endpoints

**Profile:**

| Method | Endpoint | Auth | Request Body | Response | Status |
|--------|----------|------|-------------|----------|--------|
| POST | `/api/profiles` | Yes | `YogaProfileRequest` | `YogaProfileResponse` | 201 |
| GET | `/api/profiles/user/{userId}` | Yes | -- | `YogaProfileResponse` | 200 |
| GET | `/api/profiles/{id}` | Yes | -- | `YogaProfileResponse` | 200 |
| PUT | `/api/profiles/{id}` | Yes | `YogaProfileRequest` | `YogaProfileResponse` | 200 |

**Reference data (public, no auth):**

| Method | Endpoint | Response | Status |
|--------|----------|----------|--------|
| GET | `/api/goals` | `Goal[]` | 200 |

**YogaProfileRequest:**
- `userId`: required (Long)
- `weeklyMinutesAvailable`: required, 15-1200
- `sessionsPerWeek`: required, 1-7
- `dynamicPreference`: required (DYNAMIC | STATIC | NO_PREFERENCE)
- `structurePreference`: required (STRUCTURED | CREATIVE | NO_PREFERENCE)
- `philosophyOpenness`: required (OPEN | NOT_OPEN | NO_PREFERENCE)
- `goalIds`: optional (Set of goal IDs)

**YogaProfileResponse:**
- All request fields + `id`, `goals` (full Goal objects), `createdAt`, `updatedAt`

**Server-side error messages:** "User not found with id: {id}", "Profile already exists for user: {id}", "Profile not found with id: {id}", "Profile not found for user: {id}"

### Database Schema

**Table: `yoga_profiles`**

| Column | Type | Constraints |
|--------|------|------------|
| id | BIGINT | PK, auto-increment |
| user_id | BIGINT | FK to users, UNIQUE, NOT NULL |
| weekly_minutes_available | INTEGER | NOT NULL |
| sessions_per_week | INTEGER | NOT NULL |
| dynamic_preference | ENUM | NOT NULL, default NO_PREFERENCE |
| structure_preference | ENUM | NOT NULL, default NO_PREFERENCE |
| philosophy_openness | ENUM | NOT NULL, default NO_PREFERENCE |
| created_at | TIMESTAMP | auto-generated |
| updated_at | TIMESTAMP | auto-updated |

**Join table: `profile_goals`** (profile_id, goal_id)

**Table: `goals`**

| Column | Type | Constraints |
|--------|------|------------|
| id | BIGINT | PK |
| name | VARCHAR | UNIQUE, NOT NULL |
| description | VARCHAR | |
| notes | TEXT | |

### Seed Data (DataLoader)

**Goals (6):** Physical Fitness, Stress Relief, Better Sleep, Mental Focus, Flexibility, Interested in Philosophy

## Constraints

### Must

- **Server:** Spring Data JPA, `@Valid` on all controller inputs, OneToOne user-profile relationship, ManyToMany profile-goals via join table
- **Enums:** DynamicPreference, StructurePreference, PhilosophyOpenness (each with 3 values)
- **Reference data:** Seeded by DataLoader on startup if tables are empty
- **Client:** react-hook-form with validation (minutes 15-600, sessions 1-7), goals as checkbox grid with tooltips
- **Profile uniqueness:** One profile per user, enforced by unique constraint on user_id

### Out of Scope

- No profile deletion endpoint

## Tasks

### Server

**1. Preference Enums**
**What:** Three enums defining user practice preferences, each with 3 values including NO_PREFERENCE default.
**Files:**
- `server/src/main/java/com/yogapath/model/enums/DynamicPreference.java`
- `server/src/main/java/com/yogapath/model/enums/StructurePreference.java`
- `server/src/main/java/com/yogapath/model/enums/PhilosophyOpenness.java`

**2. Goal Model & Repository**
**What:** Goal entity with unique name constraint and JPA repository.
**Files:**
- `server/src/main/java/com/yogapath/model/Goal.java`
- `server/src/main/java/com/yogapath/repository/GoalRepository.java`

**3. Data Seeder**
**What:** CommandLineRunner that seeds goals (6) on startup if table is empty.
**Files:**
- `server/src/main/java/com/yogapath/config/DataLoader.java`

**4. Goal Controller & Service**
**What:** Public GET endpoint returning all goals.
**Files:**
- `server/src/main/java/com/yogapath/controller/GoalController.java`
- `server/src/main/java/com/yogapath/service/GoalService.java`

**5. YogaProfile Model & Repository**
**What:** YogaProfile entity with OneToOne to User, ManyToMany to Goals via join table, preference enums, and timestamps.
**Files:**
- `server/src/main/java/com/yogapath/model/YogaProfile.java`
- `server/src/main/java/com/yogapath/repository/YogaProfileRepository.java`

**6. Profile DTOs**
**What:** Request DTO with Jakarta validation (min/max on numeric fields, @NotNull on enums) and response DTO with full Goal objects.
**Files:**
- `server/src/main/java/com/yogapath/dto/YogaProfileRequest.java`
- `server/src/main/java/com/yogapath/dto/YogaProfileResponse.java`

**7. Profile Service**
**What:** Create (with user existence and uniqueness checks), get by userId, and update (replaces entire goal set) business logic. Throws RuntimeException: "User not found with id: {id}", "Profile already exists for user: {id}", "Profile not found with id: {id}", "Profile not found for user: {id}".
**Files:**
- `server/src/main/java/com/yogapath/service/YogaProfileService.java`

**8. Profile Controller**
**What:** CRUD endpoints -- POST (201), GET by id, GET by userId, PUT for update.
**Files:**
- `server/src/main/java/com/yogapath/controller/YogaProfileController.java`

### Client

**9. Profile & Goal Types**
**What:** TypeScript interfaces for YogaProfileRequest/Response, Goal, and preference type aliases.
**Files:**
- `client/src/types/profile.types.ts`

**10. Profile & Reference API**
**What:** Axios calls for profile CRUD (get by userId, create, update) and goals fetching.
**Files:**
- `client/src/api/profileApi.ts`
- `client/src/api/referenceApi.ts`

**11. Profile Page**
**What:** Form with react-hook-form for availability and preferences, checkbox grid for goals with tooltips, supports create and update flows. Try/catch with generic error message "Failed to save profile", success message on save.
**Files:**
- `client/src/pages/Profile.tsx`

## Current State

Fully implemented on both client and server. No existing tests for this feature.
