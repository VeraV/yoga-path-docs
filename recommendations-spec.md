# Yoga Recommendations

## Why

Users need personalized yoga session plans based on their profile preferences and goals. The recommendation engine allocates practice time across components (asana, pranayama, meditation, relaxation, mantra) and matches suitable yoga styles.

## What

A recommendation generation and history feature. The server generates recommendations based on profile preferences, time availability, and goals. Recommendations become outdated when the profile is updated, prompting regeneration.

**User actions:**
- **Generate recommendation** based on current profile -> new recommendation created and displayed
- **Regenerate recommendation** when profile has been updated (outdated) -> replaces current with fresh recommendation
- **View recommendation** with session breakdown, matched styles, and goal notes
- **View recommendation history** showing all previously generated recommendations
- **View health considerations** via limitations modal

### API Endpoints

All require authentication.

| Method | Endpoint | Request | Response | Status |
|--------|----------|---------|----------|--------|
| POST | `/api/recommendations/generate/{profileId}` | -- | `YogaRecommendationResponse` | 201 |
| GET | `/api/recommendations/profile/{profileId}/latest` | -- | `YogaRecommendationResponse` | 200 |
| GET | `/api/recommendations/profile/{profileId}` | -- | `YogaRecommendationResponse[]` | 200 |

**YogaRecommendationResponse:**
- `id`, `profileId`
- `asanaMinutes`, `pranayamaMinutes`, `meditationMinutes`, `relaxationMinutes`, `mantraMinutes`
- `totalMinutesPerSession`
- `styles`: YogaStyle[] (matched styles)
- `isOutdated`: boolean
- `createdAt`: string

### Generation Algorithm

**Phase 1 -- Time Allocation:**

Session time = `weeklyMinutesAvailable / sessionsPerWeek`

Base minimums (preferred / fallback):

| Component | Preferred | Fallback |
|-----------|-----------|----------|
| Asana | 15 | 10 |
| Pranayama | 5 | 3 |
| Relaxation | 5 | 3 |
| Meditation | 0 | 0 |
| Mantra | 0 | 0 |

Goal-based adjustments:
- Stress Relief OR Mental Focus -> pranayama += 5
- Stress Relief OR Better Sleep -> relaxation += 5
- Mental Focus OR Interested in Philosophy -> meditation = 5
- Interested in Philosophy -> mantra = 5

Scaling: if remaining time <= 5, add to asana. If > 5, scale all components proportionally. Rounding remainder goes to asana to ensure exact total.

If even fallback minimums exceed session time, use as-is (client shows warning).

**Phase 2 -- Style Matching:**

Filters all yoga styles by profile preferences:
- `STRUCTURED` -> only structured=true styles
- `CREATIVE` -> only creative=true styles
- `DYNAMIC` -> only dynamic=true styles
- `STATIC` -> only static=true styles
- `NOT_OPEN` -> excludes styles with requiresPhilosophyOpenness=true
- `NO_PREFERENCE` -> all styles pass that filter

Matched styles returned in sort_order ASC.

### Outdated Detection

A recommendation is outdated when `profile.updatedAt > recommendation.createdAt`. The client shows a warning and a regenerate button.

### Database Schema

**Table: `yoga_recommendations`**

| Column | Type | Constraints |
|--------|------|------------|
| id | BIGINT | PK, auto-increment |
| profile_id | BIGINT | FK to yoga_profiles, NOT NULL |
| asana_minutes | INTEGER | NOT NULL |
| pranayama_minutes | INTEGER | NOT NULL |
| meditation_minutes | INTEGER | NOT NULL |
| relaxation_minutes | INTEGER | NOT NULL |
| mantra_minutes | INTEGER | NOT NULL |
| created_at | TIMESTAMP | auto-generated |
| updated_at | TIMESTAMP | auto-updated |

**Join table: `recommendation_styles`** (recommendation_id, style_id)

Every generation creates a new record -- full history is preserved, no updates.

## Constraints

### Must

- **Server:** Spring Data JPA, new record per generation (append-only), style matching via stream filters on boolean flags
- **Time allocation:** Total must equal exactly `minutesPerSession` after scaling
- **Outdated detection:** Compare profile.updatedAt vs recommendation.createdAt
- **Client:** Parallel fetch of profile, latest recommendation, and history on page load
- **Client display:** Session breakdown, matched styles with notes, goal notes ("Beyond the Mat" section), history (skips current, shows from second item)
- **Client warnings:** Too-short session time warning, outdated profile warning

### Out of Scope

- No manual editing of generated recommendations
- No recommendation deletion
- No export or sharing of recommendations

## Tasks

### Server

**1. Recommendation Model & Repository**
**What:** YogaRecommendation entity with minute fields, ManyToOne to YogaProfile, ManyToMany to YogaStyles via join table, and repository with queries for latest and history by profileId.
**Files:**
- `server/src/main/java/com/yogapath/model/YogaRecommendation.java`
- `server/src/main/java/com/yogapath/repository/YogaRecommendationRepository.java`

**2. Recommendation DTO**
**What:** Response DTO with minute breakdown, matched styles, isOutdated flag, and timestamps.
**Files:**
- `server/src/main/java/com/yogapath/dto/YogaRecommendationResponse.java`

**3. Recommendation Service -- Time Allocation**
**What:** Allocates minutes across asana/pranayama/meditation/relaxation/mantra based on session time and goal-based adjustments, with preferred/fallback minimums and proportional scaling. Throws RuntimeException: "Profile not found with id: {id}".
**Files:**
- `server/src/main/java/com/yogapath/service/YogaRecommendationService.java`

**4. Recommendation Service -- Style Matching**
**What:** Filters yoga styles by profile preferences (structured/creative/dynamic/static/philosophy) using stream filters on boolean flags.
**Files:**
- `server/src/main/java/com/yogapath/service/YogaRecommendationService.java`

**5. Recommendation Service -- Outdated Detection**
**What:** Compares profile.updatedAt with recommendation.createdAt to determine if recommendation needs regeneration. Throws RuntimeException: "No recommendations found for profile: {id}".
**Files:**
- `server/src/main/java/com/yogapath/service/YogaRecommendationService.java`

**6. Recommendation Controller**
**What:** Three endpoints -- POST generate (201), GET latest, GET history (ordered by createdAt DESC).
**Files:**
- `server/src/main/java/com/yogapath/controller/YogaRecommendationController.java`

### Client

**7. Recommendation Types**
**What:** TypeScript interface for YogaRecommendationResponse with minute fields, styles array, isOutdated flag.
**Files:**
- `client/src/types/recommendation.types.ts`

**8. Recommendation API**
**What:** Axios calls for generating, fetching latest, and fetching history.
**Files:**
- `client/src/api/recommendationApi.ts`

**9. Recommendations Page**
**What:** Displays session breakdown, matched styles with notes, goal notes section, recommendation history, too-short-session warning, outdated warning, and generate/regenerate button. Try/catch with generic error messages "Failed to load recommendations" and "Failed to generate recommendations". Uses `.catch(() => null)` for optional data.
**Files:**
- `client/src/pages/Recommendations.tsx`

## Current State

Fully implemented on both client and server.

**Existing tests:**
- `server/` -- YogaRecommendationServiceTest (time allocation, style matching, outdated detection)
