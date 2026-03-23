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

**2. Layout**
**What:** Wrapper component rendering Header and Outlet for nested routes.
**Files:**
- `client/src/components/layout/Layout.tsx`

**3. Header**
**What:** Auth-aware navigation with conditional links, mobile hamburger menu with overlay, greeting display, and logout button.
**Files:**
- `client/src/components/layout/Header.tsx`

**4. Home Page**
**What:** Static landing page with hero section (logo, tagline, CTAs) and features section (three value propositions).
**Files:**
- `client/src/pages/Home.tsx`

**5. Dashboard Page**
**What:** Aggregation hub fetching profile, latest recommendation, and recent practice logs, displaying three summary cards with stats and links to detail pages.
**Files:**
- `client/src/pages/Dashboard.tsx`

**6. Loading Component**
**What:** Reusable loading indicator accepting optional message prop.
**Files:**
- `client/src/components/common/Loading.tsx`

## Current State

Fully implemented. No existing tests for any UI layout components.
