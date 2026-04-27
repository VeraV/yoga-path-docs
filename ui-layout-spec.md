# UI Layout

## Why

Users need consistent navigation, loading feedback, and a central dashboard to access all features. The layout shell provides the app structure that all pages render within.

## What

The app shell: routing setup, layout wrapper with header, public landing page, authenticated dashboard, and loading indicator. The header adapts its navigation based on auth state.

**User actions:**
- **View landing page** with feature overview and CTAs to register/login
- **Navigate** between features via header links (auth-aware)
- **View dashboard** with aggregated summary of profile, recommendations, and recent practice logs
- **Toggle mobile menu** for responsive navigation
- **Logout** via header button

### Routing (App.tsx)

Public routes:
- `/` -> Home
- `/login` -> Login
- `/register` -> Register

Protected routes (wrapped in PrivateRoute):
- `/dashboard` -> Dashboard
- `/profile` -> Profile
- `/recommendations` -> Recommendations
- `/practice-log` -> PracticeLog

All routes wrapped in Layout component.

### Dashboard

Fetches data from three APIs on mount:
1. Profile via `profileApi.getByUserId`
2. Latest recommendation via `recommendationApi.getLatest`
3. Practice logs via `practiceLogApi.getByUserId` (limited to 5 most recent)

Displays three cards:
- **Profile card** -- weekly minutes, sessions per week, goals list. Links to `/profile`
- **Recommendations card** -- minutes per session, matched styles, outdated warning. Links to `/recommendations`
- **Practice Log card** -- session count, total minutes, last practice date. Links to `/practice-log`

Calculated stats: `totalMinutesThisWeek` (sum of recent logs), `sessionsThisWeek` (count of recent logs).

### Header

Auth-aware navigation:
- **Authenticated:** Dashboard, Profile, Recommendations, Practice Log links + greeting ("Hello, {name}") + logout button
- **Not authenticated:** Login, Register links
- **Logo:** Links to `/dashboard` if authenticated, `/` if not
- **Mobile:** Hamburger toggle, overlay, mobile greeting

### Home

Static landing page with:
- Hero section: logo, tagline "Your Personalized Practice Planner", two CTAs (Get Started -> /register, Login -> /login)
- Features section: three items (Personalized Recommendations, Balanced Practice, Track Your Progress)

### Loading

Simple component accepting optional `message` prop (default: "Loading..."). Used across pages during data fetching.

## Constraints

### Must

- **Routing:** react-router-dom v7 with Layout as parent route, PrivateRoute guard for authenticated routes
- **Header:** Responsive with mobile hamburger menu, auth-aware navigation, logout via AuthContext
- **Dashboard:** Parallel API fetches with `.catch()` fallbacks, graceful handling of missing profile/recommendations
- **Loading:** Reusable across all pages

### Out of Scope

- No breadcrumbs or secondary navigation
- No theme switching or dark mode
- No footer component
- Dashboard stats are approximations (recent logs, not true weekly calculation)

## Tasks

### Client

**1. App Routing**
**What:** Route configuration with Layout wrapper, public routes, and PrivateRoute-protected authenticated routes.
**Files:**
- `client/src/App.tsx`

**Verify:** No tests cover this task yet.

**2. Layout**
**What:** Wrapper component rendering Header and Outlet for nested routes.
**Files:**
- `client/src/components/layout/Layout.tsx`

**Verify:** No tests cover this task yet.

**3. Header**
**What:** Auth-aware navigation with conditional links, mobile hamburger menu with overlay, greeting display, and logout button.
**Files:**
- `client/src/components/layout/Header.tsx`

**Verify:** `(cd client && npx jest src/components/layout/__tests__/Header.spec.tsx)`

**4. Home Page**
**What:** Static landing page with hero section (logo, tagline, CTAs) and features section (three value propositions).
**Files:**
- `client/src/pages/Home.tsx`

**Verify:** `(cd client && npx jest src/pages/__tests__/Home.spec.tsx)`

**5. Dashboard Page**
**What:** Aggregation hub fetching profile, latest recommendation, and recent practice logs, displaying three summary cards with stats and links to detail pages.
**Files:**
- `client/src/pages/Dashboard.tsx`

**Verify:** `(cd client && npx jest src/pages/__tests__/Dashboard.spec.tsx)`

**6. Loading Component**
**What:** Reusable loading indicator accepting optional message prop.
**Files:**
- `client/src/components/common/Loading.tsx`

**Verify:** No tests cover this task yet.

## Validation

End-to-end verification that the app shell, navigation, and dashboard aggregation work after all tasks are complete.

### Automated checks

- **Client full suite:** `(cd client && npm test)`
- **Client UI-layout-specific:**
  - `npx jest src/components/layout/__tests__/Header.spec.tsx` — auth-aware link rendering, logo target, mobile menu toggle, greeting, logout.
  - `npx jest src/pages/__tests__/Home.spec.tsx` — hero CTAs route to `/register` and `/login`, features section renders three items.
  - `npx jest src/pages/__tests__/Dashboard.spec.tsx` — parallel fetches, three cards (profile / recommendations / practice log), graceful handling when profile or recommendation is missing, week-stats calculation, navigation links to detail pages.
  - `npx jest src/components/guards/__tests__/PrivateRoute.spec.tsx` — also referenced here because the route shell depends on it (primarily owned by `jwt-auth-spec.md`).
- **Server:** No server changes required for this spec.

### Manual checks (UI)

1. **Public landing:** Open `/` in an incognito tab → Home renders, header shows Login + Register links only, logo links to `/`.
2. **Hero CTAs:** Click "Get Started" → `/register`. Click "Login" → `/login`.
3. **Authenticated header:** Log in → header swaps to Dashboard / Profile / Recommendations / Practice Log links, greeting shows `Hello, {name}`, logout button visible, logo now links to `/dashboard`.
4. **Mobile responsiveness:** Resize the viewport below the breakpoint → hamburger appears. Tap hamburger → overlay opens with the same nav links + mobile greeting. Tap outside or a link → overlay closes.
5. **Logout:** Click logout → AuthContext clears state, header returns to Login + Register, redirected to `/`.
6. **Dashboard happy path:** With profile, recommendation, and ≥1 practice log present → all three cards render with their summaries; "weekly minutes" and "sessions this week" reflect recent logs.
7. **Dashboard partial state — no profile:** Brand-new user (no profile yet) → Profile card shows an empty/CTA state; Recommendations card shows the empty state; Practice Log card still works.
8. **Dashboard partial state — no recommendation:** Profile exists but no recommendation generated → Recommendations card shows an empty/CTA state; no `<ErrorMessage />` (silent failure per `error-handling-spec.md`).
9. **Card links:** Click each card → navigates to `/profile`, `/recommendations`, `/practice-log` respectively.
10. **PrivateRoute guard:** Open `/dashboard` in a fresh incognito tab → redirected to `/login` without flashing the dashboard.
11. **Loading states:** Throttle network → each page shows the `<Loading />` component during initial fetches.
12. **Outdated banner on Dashboard recommendations card:** With an outdated recommendation (profile.updatedAt > recommendation.createdAt), the Dashboard card surfaces the warning consistent with `recommendations-spec.md`.

### Cross-feature dependencies

- `PrivateRoute.spec.tsx` is owned by `jwt-auth-spec.md` (Task 13) and referenced here because every protected route in this spec depends on it.
- Dashboard reads from `profileApi` (profile-spec), `recommendationApi` (recommendations-spec), and `practiceLogApi` (practice-log-spec). Failures in those layers manifest here as missing card data, not error toasts (silent failure per the error-handling spec's Out of Scope).

## Current State

Fully implemented. No existing tests for any UI layout components.
