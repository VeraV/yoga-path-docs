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

**Verify:** No tests cover this task yet.

**2. Goal Model & Repository**
**What:** Goal entity with unique name constraint and JPA repository.
**Files:**
- `server/src/main/java/com/yogapath/model/Goal.java`
- `server/src/main/java/com/yogapath/repository/GoalRepository.java`

**Verify:** No dedicated test; indirectly covered by `(cd server && ./mvnw test -Dtest=GoalServiceTest)`.

**3. Data Seeder**
**What:** CommandLineRunner that seeds goals (6) on startup if table is empty.
**Files:**
- `server/src/main/java/com/yogapath/config/DataLoader.java`

**Verify:** No tests cover this task yet.

**4. Goal Controller & Service**
**What:** Public GET endpoint returning all goals.
**Files:**
- `server/src/main/java/com/yogapath/controller/GoalController.java`
- `server/src/main/java/com/yogapath/service/GoalService.java`

**Verify:** `(cd server && ./mvnw test -Dtest=GoalServiceTest,GoalControllerTest)`

**5. YogaProfile Model & Repository**
**What:** YogaProfile entity with OneToOne to User, ManyToMany to Goals via join table, preference enums, and timestamps.
**Files:**
- `server/src/main/java/com/yogapath/model/YogaProfile.java`
- `server/src/main/java/com/yogapath/repository/YogaProfileRepository.java`

**Verify:** No dedicated test; indirectly covered by `(cd server && ./mvnw test -Dtest=YogaProfileServiceTest)`.

**6. Profile DTOs**
**What:** Request DTO with Jakarta validation (min/max on numeric fields, @NotNull on enums) and response DTO with full Goal objects.
**Files:**
- `server/src/main/java/com/yogapath/dto/YogaProfileRequest.java`
- `server/src/main/java/com/yogapath/dto/YogaProfileResponse.java`

**Verify:** No tests cover this task yet.

**7. Profile Service**
**What:** Create (with user existence and uniqueness checks), get by userId, and update (replaces entire goal set) business logic. Throws RuntimeException: "User not found with id: {id}", "Profile already exists for user: {id}", "Profile not found with id: {id}", "Profile not found for user: {id}".
**Files:**
- `server/src/main/java/com/yogapath/service/YogaProfileService.java`

**Verify:** `(cd server && ./mvnw test -Dtest=YogaProfileServiceTest)`

**8. Profile Controller**
**What:** CRUD endpoints -- POST (201), GET by id, GET by userId, PUT for update.
**Files:**
- `server/src/main/java/com/yogapath/controller/YogaProfileController.java`

**Verify:** No tests cover this task yet.

### Client

**9. Profile & Goal Types**
**What:** TypeScript interfaces for YogaProfileRequest/Response, Goal, and preference type aliases.
**Files:**
- `client/src/types/profile.types.ts`

**Verify:** No tests — type-only, intentionally not covered.

**10. Profile & Reference API**
**What:** Axios calls for profile CRUD (get by userId, create, update) and goals fetching.
**Files:**
- `client/src/api/profileApi.ts`
- `client/src/api/referenceApi.ts`

**Verify:** `(cd client && npx jest src/api/__tests__/profileApi.spec.ts src/api/__tests__/referenceApi.spec.ts)`

**11. Profile Page**
**What:** Form with react-hook-form for availability and preferences, checkbox grid for goals with tooltips, supports create and update flows. Try/catch with generic error message "Failed to save profile", success message on save.
**Files:**
- `client/src/pages/Profile.tsx`

**Verify:** `(cd client && npx jest src/pages/__tests__/Profile.spec.tsx)`

## Validation

End-to-end verification that the profile feature (and its goals reference data) works after all tasks are complete.

### Automated checks

- **Server full suite:** `(cd server && ./mvnw test)`
- **Server profile-specific:**
  - `(cd server && ./mvnw test -Dtest=YogaProfileServiceTest)` — create (user-existence + uniqueness), get by userId, update (full goal-set replacement), the four RuntimeException paths.
  - `(cd server && ./mvnw test -Dtest=GoalServiceTest,GoalControllerTest)` — listing goals (public endpoint).
- **Client full suite:** `(cd client && npm test)`
- **Client profile-specific:**
  - `npx jest src/api/__tests__/profileApi.spec.ts` — POST / GET-by-userId / PUT request shapes.
  - `npx jest src/api/__tests__/referenceApi.spec.ts` — goals fetch (used by Profile and shared with reference-data spec).
  - `npx jest src/pages/__tests__/Profile.spec.tsx` — form validation, create vs update flow, goal checkbox interaction, save success message, save failure renders `<ErrorMessage />`.

### Manual checks (UI)

1. **First-time profile create:** Log in as a brand-new user → `/profile` shows an empty form. Fill in availability (≥15 weekly minutes, 1–7 sessions/week), pick preferences, check ≥1 goal, save → success message appears.
2. **Re-open existing profile:** Reload `/profile` → fields are pre-populated with the saved profile (`GET /profiles/user/{userId}`).
3. **Update flow:** Change a preference (e.g., switch dynamic from NO_PREFERENCE to DYNAMIC), save → success message; reload to confirm persistence.
4. **Goal replacement:** Uncheck a goal, save, reload → the unchecked goal is gone (full set replacement, not delta).
5. **Validation (client):** Submit with weekly minutes = 5 or sessions = 0 → react-hook-form error inline; no API call.
6. **Validation (server):** Submit with sessions = 10 (bypassing client) → server returns 400; UI shows "Failed to save profile".
7. **Duplicate profile:** Try to POST a profile when one already exists for the user (e.g., via DevTools) → server returns 400 with "Profile already exists for user: {id}"; UI shows "Failed to save profile".
8. **Goal tooltips:** Hover each goal checkbox → tooltip shows the goal's `notes` text.
9. **Auth required:** Log out and visit `/profile` directly → redirected to `/login`.
10. **Seed data:** With an empty `goals` table, restart the server → DataLoader seeds the 6 goals; `/profile` checkbox grid shows all six.

### Cross-feature dependencies

- Goals reference data is shared with `recommendations-spec.md` (the time-allocation algorithm reads `profile.goals`).
- `referenceApi.spec.ts` is also referenced by `reference-data-spec.md` (yoga styles and limitations live in the same client API file).

## Current State

Fully implemented on both client and server. No existing tests for this feature.
