# Reference Data (Yoga Styles & Limitations)

## Why

The recommendation engine needs yoga style metadata (boolean flags for structured/creative/dynamic/static/philosophy) to match styles to user preferences. Limitations provide health safety information users should review before practicing.

## What

Read-only reference data seeded on server startup. Yoga styles are used server-side for recommendation matching and displayed to users in recommendations. Limitations are displayed in an informational modal.

**User actions:**
- **View yoga styles** as part of generated recommendations
- **View limitations** in a modal (informational, not linked to profile or recommendations)

### API Endpoints

All public, no auth required.

| Method | Endpoint | Response | Status |
|--------|----------|----------|--------|
| GET | `/api/yoga-styles` | `YogaStyle[]` | 200 |
| GET | `/api/limitations` | `Limitation[]` (sorted by name) | 200 |

### Database Schema

**Table: `yoga_styles`**

| Column | Type | Constraints |
|--------|------|------------|
| id | BIGINT | PK, auto-increment |
| name | VARCHAR | UNIQUE, NOT NULL |
| description | VARCHAR | |
| notes | TEXT | |
| is_structured | BOOLEAN | |
| is_creative | BOOLEAN | |
| is_dynamic | BOOLEAN | |
| is_static | BOOLEAN | |
| requires_philosophy_openness | BOOLEAN | |
| sort_order | INT | |

**Table: `limitations`**

| Column | Type | Constraints |
|--------|------|------------|
| id | BIGINT | PK, auto-increment |
| name | VARCHAR | UNIQUE, NOT NULL |
| description | VARCHAR | |
| notes | TEXT | |

### Seed Data (DataLoader)

**Yoga Styles (7):**

| Sort | Name | Structured | Creative | Dynamic | Static | Philosophy |
|------|------|-----------|----------|---------|--------|------------|
| 1 | Ashtanga | yes | no | yes | no | no |
| 2 | Sivananda | yes | no | yes | yes | no |
| 3 | Kundalini | yes | no | yes | no | yes |
| 4 | Iyengar | yes | no | no | yes | no |
| 5 | Vinyasa | no | yes | yes | no | no |
| 6 | Yin | yes | yes | no | yes | no |
| 7 | Any Hatha | no | yes | no | yes | no |

**Limitations (16):** Asthma, Cancer, Chronic Lower Back Pain, Diabetes, Glaucoma or Recent Eye Surgery, Heart Disease, High Blood Pressure, Joint Conditions, Neck & Shoulder Injury, Osteoporosis, Pregnancy, Recent Surgery, Scoliosis, Spinal Hernias, Varicose Veins, Vertigo / Balance Disorders -- each with description and practice notes.

## Constraints

### Must

- **Server:** Spring Data JPA, seeded by DataLoader on startup if tables are empty
- **Sorting:** Yoga styles by `sort_order` ASC (repository method exists: `findAllByOrderBySortOrderAsc`), limitations by `name` ASC
- **Client:** YogaStyle type is simplified (id, name, description, notes only) -- boolean flags are server-side only for recommendation matching
- **Limitations modal:** Table display (name, description, notes), keyboard escape to close, click-outside to close

### Out of Scope

- No CRUD for reference data -- read-only, managed via DataLoader
- Limitations are informational only -- not linked to user profile or recommendations
- No admin interface for managing reference data

## Tasks

### Server

**1. YogaStyle Model & Repository**
**What:** YogaStyle entity with boolean matching flags (structured, creative, dynamic, static, philosophy), sort_order, and repository with ordered query.
**Files:**
- `server/src/main/java/com/yogapath/model/YogaStyle.java`
- `server/src/main/java/com/yogapath/repository/YogaStyleRepository.java`

**Verify:** No dedicated test; indirectly covered by `(cd server && ./mvnw test -Dtest=YogaStyleServiceTest)`.

**2. Limitation Model & Repository**
**What:** Limitation entity with name/description/notes and repository with alphabetical ordering query.
**Files:**
- `server/src/main/java/com/yogapath/model/Limitation.java`
- `server/src/main/java/com/yogapath/repository/LimitationRepository.java`

**Verify:** No dedicated test; indirectly covered by `(cd server && ./mvnw test -Dtest=LimitationServiceTest)`.

**3. Data Seeder**
**What:** CommandLineRunner that seeds yoga styles (7 with boolean flags) and limitations (16 with descriptions and practice notes) on startup if tables are empty.
**Files:**
- `server/src/main/java/com/yogapath/config/DataLoader.java`

**Verify:** No tests cover this task yet.

**4. YogaStyle Controller & Service**
**What:** Public GET endpoint returning all yoga styles.
**Files:**
- `server/src/main/java/com/yogapath/controller/YogaStyleController.java`
- `server/src/main/java/com/yogapath/service/YogaStyleService.java`

**Verify:** `(cd server && ./mvnw test -Dtest=YogaStyleServiceTest,YogaStyleControllerTest)`

**5. Limitation Controller & Service**
**What:** Public GET endpoint returning all limitations sorted by name.
**Files:**
- `server/src/main/java/com/yogapath/controller/LimitationController.java`
- `server/src/main/java/com/yogapath/service/LimitationService.java`

**Verify:** `(cd server && ./mvnw test -Dtest=LimitationServiceTest,LimitationControllerTest)`

### Client

**6. Reference Types**
**What:** TypeScript interfaces for YogaStyle (simplified, no boolean flags) and Limitation.
**Files:**
- `client/src/types/reference.types.ts`

**Verify:** No tests — type-only, intentionally not covered.

**7. Reference API**
**What:** Axios calls for fetching yoga styles and limitations.
**Files:**
- `client/src/api/referenceApi.ts`

**Verify:** `(cd client && npx jest src/api/__tests__/referenceApi.spec.ts)`

**8. Limitations Modal**
**What:** Modal displaying all limitations in a table (name, description, notes) with loading/error states, escape key and click-outside to close.
**Files:**
- `client/src/components/common/LimitationsModal.tsx`

**Verify:** `(cd client && npx jest src/components/common/__tests__/LimitationsModal.spec.tsx)`

## Validation

End-to-end verification that yoga-style and limitation reference data is served, sorted, and rendered correctly after all tasks are complete.

### Automated checks

- **Server full suite:** `(cd server && ./mvnw test)`
- **Server reference-specific:**
  - `(cd server && ./mvnw test -Dtest=YogaStyleServiceTest,YogaStyleControllerTest)` — listing yoga styles, ordering.
  - `(cd server && ./mvnw test -Dtest=LimitationServiceTest,LimitationControllerTest)` — listing limitations, alphabetical sort.
- **Client full suite:** `(cd client && npm test)`
- **Client reference-specific:**
  - `npx jest src/api/__tests__/referenceApi.spec.ts` — yoga-styles and limitations fetch shapes.
  - `npx jest src/components/common/__tests__/LimitationsModal.spec.tsx` — open / close (Esc + click-outside), table rendering, loading and error states.

### Manual checks (UI)

1. **Limitations modal opens:** From a page that exposes the modal, click the trigger → modal opens, fetches `/api/limitations`, renders 16 rows alphabetically (Asthma → Vertigo).
2. **Each row shows three columns:** name, description, practice notes.
3. **Close on Esc:** With modal open, press Escape → modal closes; underlying page returns focus.
4. **Close on backdrop click:** Click outside the modal panel → modal closes.
5. **Loading state:** Throttle the network in DevTools → loading indicator shows before the table renders.
6. **Error state:** Stop the backend, open the modal → error message renders inside the modal (not the global `<ErrorMessage />`).
7. **Yoga styles seed:** With empty `yoga_styles`, restart the server → DataLoader inserts the 7 styles per the seed table; `GET /api/yoga-styles` returns them.
8. **Limitations seed:** With empty `limitations`, restart the server → DataLoader inserts the 16 limitations.
9. **Public endpoints (no auth):** From an incognito session, `curl http://localhost:8080/api/yoga-styles` and `/api/limitations` succeed without an Authorization header.

### Known gap (per spec — Current State)

- `YogaStyleService` calls `findAll()` instead of `findAllByOrderBySortOrderAsc()`, so style ordering may not be deterministic. The repository method exists; the service hasn't been updated. Manual check #7 may surface this — styles arriving in an unexpected order is a real bug, not a test artifact.

### Cross-feature dependencies

- Yoga styles seed feeds the matching algorithm in `recommendations-spec.md`.
- `referenceApi.spec.ts` is shared with `profile-spec.md` (goals fetch lives in the same client API file).

## Current State

Fully implemented on both client and server. No existing tests for this feature.

Note: YogaStyle service uses `findAll()` instead of `findAllByOrderBySortOrderAsc()` -- styles may not be consistently sorted.
