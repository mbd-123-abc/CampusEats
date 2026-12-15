# CampusEats

**Version:** 1.0 (MVP)

**Contributors:** Mahika Bagri

---

## Table of Contents

<ul>
  <li><a href="#What-is-CampusEats"">What is CapusEats</a>
  <li><a href="#System-Architecture"">System Architecture</a>
  <li><a href="#Core-Features">Core Features</a>
  <li><a href="#Where-to-Start"">Where to Start</a>
</ul>

---

## What is CampusEats
Campus Eats is a full-stack mobile application built for University of Washington students to eliminate dining decision fatigue. Instead of treating nutrition tracking, campus maps, and calendar management as separate tools, the app connects them into a single automated loop: it reads a student's daily schedule to find realistic eating gaps, recommends a safe meal they can physically reach in time, and recalculates future suggestions as they log food throughout the day.

---

## System Architecture
- **Mobile Client (React Native & Expo Router):** Handles presentation, user interaction, and local navigation across the Dashboard, Timeline, Nutrient Pulse, and Profile screens. Because it uses Expo Router, the file structure inside mobile/app/ maps directly to the app's screens and tabs.
- **Backend API (FastAPI):** Owns all scheduling math, meal ranking, and external integrations (Google Calendar OAuth, USDA FoodData Central, and Firebase Cloud Messaging). Keeping this logic on the server allows recommendation rules and dining menus to be updated without forcing a mobile app release.
- **Data Layer (Supabase/PostgreSQL & Redis):** PostgreSQL stores persistent records such as user profiles, dietary restrictions, venue menus, and meal logs. Redis acts as a fast caching layer for frequently accessed schedule windows and menu data so the Dashboard loads quickly.

---

## Core Features 
- **Calendar Sync & Gap Detection** - Before Campus Eats can suggest a meal, it needs to know when a student is actually free. The user connects their Google Calendar once through an OAuth flow initialized at GET /calendar/connect-init, followed by POST /calendar/sync to fetch their daily events. From there, the Chronos Engine strips out busy blocks, computes realistic eating gaps, and exposes those open windows to the client at GET /windows.
- **Context-Aware Meal Recommendations** - To turn an open schedule gap into an actionable meal, the app triggers GET /meals/recommendation. During this step, NutriPath evaluates the student's remaining daily nutrient deficits while TransitLocator verifies campus walking times against the length of the gap, ensuring the suggested venue and menu item are both nutritionally relevant and physically reachable in time.
- **Dynamic Nutrient Tracking** - Every logged meal updates the system's understanding of what the student still needs for the day. The backend aggregates daily macros and micros via GET /meals/today to render the Nutrient Pulse UI rings, and those live totals feed directly back into future NutriPath scoring to prioritize bioavailability pairings (such as iron with vitamin C) later in the day.
- **Meal Logging & Grace Reversal** - Students can record both recommended and manual food entries via POST /meals/log. To prevent accidental taps from skewing daily nutrition totals, the flow includes a built-in 5-second undo window that calls DELETE /meals/log/:log_id if the user chooses to reverse the entry.
- **Automated Push Notifications** - To nudge students before a tight schedule gap slips away, mobile devices register for alerts via POST /notifications/token. The NotificationScheduler then monitors upcoming Chronos window start and end times and dispatches FCM alerts at the right moment.
- **Admin Venue & Menu Management** - Because campus dining hours and daily menus change frequently, restricted admin endpoints (GET/POST /admin/menu/items and PATCH /admin/venues/:venue) handle CRUD menu operations and manual open/closed schedule overrides. This keeps the underlying data accurate so the recommendation engine never points a student to a closed venue.
- **Dietary Safeguards** - Safety is enforced strictly before any recommendation scoring begins. NutriPath filters out user-defined hard dietary restrictions and allergens directly from the meals/search results, guaranteeing that unsafe items are never ranked or surfaced to the user.

---

## Where to Start

- **Working on UI, screens, or navigation?** Start in mobile/app/. Screens stay thin and pull pre-computed data from the FastAPI endpoints.
- **Working on schedule gaps or buffer math?** Start in the backend's Chronos module and the /calendar and /windows routes.
- **Working on meal scoring, allergens, or USDA logging?** Start in NutriPath, TransitLocator, and the /meals routes.
