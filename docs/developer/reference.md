# CampusEats

**Version:** 1.0 (MVP)

**Contributors:** Mahika Bagri

---

## Table of Contents

<ul>
  <li><a href="#Layout">Layout</a>
  <li><a href="#Tech-Stack"> Tech Stack</a>
  <li><a href="#System-Architecture"> System Architecture</a>
  <li><a href="#API Overview">API Overview</a>
  <li><a href="#Integrations">Integrations</a>
  <li><a href="#Glossary">Glossary</a>
  <li><a href="#Contact">Contact</a>
</ul>

---

## Layout 

File structure for the source code
(A.K.A. where each file lives)

```
CampusEats/
├── backend/
│   ├── app/
│   │   ├── auth/           # Login, register, JWT middleware
│   │   ├── meals/          # Logging, recommendation engine, bioavailability
│   │   ├── profile/        # User preferences
│   │   ├── calendar/       # Google OAuth + event sync
│   │   ├── admin/          # Menu CRUD (admin only)
│   │   ├── chronos/        # Eating window + gap detection engine
│   │   ├── nutripath/      # Nutrient scoring, filters, deficit calculation
│   │   ├── db/             # SQLAlchemy models + session
│   │   ├── config.py
│   │   └── main.py
│   ├── migrations/         # Alembic migration versions
│   ├── seed_admin.py
│   ├── seed_menu.py
│   ├── seed_venue_hours.py
│   ├── backfill_nutrients.py
│   ├── requirements.txt
│   └── render.yaml
└── mobile/
    ├── app/                # Expo Router screens (file-based routes)
    │   ├── index.tsx       # Entry / splash
    │   ├── login.tsx
    │   ├── register.tsx
    │   ├── dashboard.tsx
    │   ├── log.tsx
    │   ├── profile.tsx
    │   ├── menu/[venue].tsx
    │   └── admin/menu.tsx
    └── src/
        ├── api/            # Axios client
        ├── components/     # HeroCard, DayTimeline, NutrientPulse, QuickLogPrompt
        ├── hooks/          # useCalendar, useFoodSearch
        ├── screens/        # Screen logic components
        ├── store/          # Zustand auth store
        ├── types/          # Shared TypeScript types
        └── utils/          # dashboardState, mealWindows, recommendVenue, nearestVenue
```

---

## Tech Stack 

**Frontend**
- [React Native](https://reactnative.dev/) + [Expo](https://expo.dev/) (SDK 54)
- [Expo Router](https://expo.github.io/router/) - file-based navigation
- [Zustand](https://zustand-demo.pmnd.rs/) - auth hydration/state
- [react-native-svg](https://github.com/software-mansion/react-native-svg) - nutrient rings (UI)
- [axios](https://axios-http.com/) - API client
- [Vercel](vercel.com) - production host 

**Backend**
- [FastAPI](https://fastapi.tiangolo.com/) - async Python API
- [SQLAlchemy](https://www.sqlalchemy.org/) (async) + [Alembic](https://alembic.sqlalchemy.org/) - ORM + migrations
- [slowapi](https://github.com/laurentS/slowapi) - rate limiting
- [python-jose](https://github.com/mpdavis/python-jose) + [bcrypt](https://github.com/pyca/bcrypt/) - JWT auth
- [zxcvbn](https://github.com/dwolfhub/zxcvbn-python) - password strength
- [render](https://render.com/) - production host 

**Database**
- [SQLite](https://www.sqlite.org/) - local
- [PostgreSQL 15](https://www.postgresql.org/download/) - production
- [Supabase](supabase.com) - production host

**Authentication**
- [Redis](https://redis.io/) - storage
- [JWT](https://www.jwt.io/) - bearer tokens 
- [Bcrypt](https://pypi.org/project/bcrypt/) - password hashing 

---

## System Architecture 

### Navigation

**Unauthorized** 
App pages that don't require login/authorization
- /(index.tsx) 0- Entry / splash screen
- /login (login.tsx) - User login
- /register (register.tsx) - Account creation

**Authorized**
App pages that require login/authorization
- /dashboard (dashboard.tsx) - Main daily flow (Next window Hero Card, timeline, nutrient pulse rings)
- /log (log.tsx) - Manual meal log form (accessed via the Log Meal in top navbar)
- /profile (profile.tsx) - User preferences, dietary filters, and goals (accessed via the Profile in top navbar)
- /menu/[venue] (menu/[venue].tsx) - Dynamic route for viewing the next meal location's full menu for the day

**Admin**
- /admin/menu (admin/menu.tsx) - Admin-only screen for CRUD operations on dining venue menus (accessed via the top navbar in place of Log Meal)

### Logic

- **Chronos** - Calendar Gap Detection + Meal Scheduler (optimizes for 3 meals and 2 snacks, but can fall back onto snacks during high density days) 
- **NurtiPath** - Nutrition Tracker + Smart Goal Setter (tracks your nutrients based on logged meals, and provides feedback)
- **NotificationScheduler** - Schedules all Alerts (meals, goals, geolocation based suggestions)
- **TransitLocator** - Spacial ROuting Engine (calculates wether a meal location is reachable within given time frame) 
  
---

## API Overview 

**POST**
| Path | Credentials | Description | Category |
| --- | --- | --- | --- |
| `/auth/register` | - | Register new user | Auth |
| `/auth/login` | - | Login, returns JWT | Auth |
| `/auth/logout` | JWT | Logout and revoke JWT (jti) | Auth |
| `/profile/preferences` | JWT | Get user preferences | Profile |
| `/notifications/token` | JWT | Register FCM device token for push alerts | Profile |
| `/calendar/sync` | JWT | Sync calendar | Chronos Engine |
| `/windows/skip` | JWT | Trigger Smart Snooze / skip window | Chronos Engine |
| `/meals/log` | JWT | Log a meal (manual or contextual auto-log) | Meals & NutriPath |
| `/admin/menu/items` | Admin | Add menu item | Admin |

**GET**
| Path | Credentials | Description | Category |
| --- | --- | --- | --- |
| `/calendar/status` | JWT | Calendar connection status | Chronos Engine |
| `/calendar/connect-init` | JWT | Start Google OAuth flow | Chronos Engine |
| `/calendar/events` | JWT | Get synced events | Chronos Engine |
| `/windows` | JWT | Get computed eating windows (`detect_gaps`) | Chronos Engine |
| `/meals/search` | JWT | Search dining DB and USDA fallback | Meals & NutriPath |
| `/meals/frequent` | JWT | Get user's top 3 frequent meals ("The Usual") | Meals & NutriPath |
| `/meals/recommendation` | JWT | Nutrient-aware meal recommendation | Meals & NutriPath |
| `/meals/today` | JWT | Today's nutrient totals | Meals & NutriPath |
| `/admin/menu/items` | Admin | List menu items | Admin |

**Other**
Method | Path | Credentials | Description | Category |
| --- | --- | --- | --- | --- |
| DELETE | `/meals/log/:log_id` | JWT | Undo meal log (5-second grace period) | Meals & NutriPath |
| PATCH | `/admin/venues/:venue` | Admin | Toggle venue open/closed (override schedule) | Admin |
| PUT | `/profile/preferences` | JWT | Update preferences | Profile |

---

## Integrations 

External API's

| Service | What It Is | System Role |
| --- | --- | --- |
| **Google Maps** | Geospatial & routing API | Used by the `Transit_Locator` to calculate accurate walking times, distances, and detour minutes between the student's current/next class building and dining locations. Used by students to find meal/dining locations. |
| **Google Calendar** | External calendar provider | Connects via OAuth (`/calendar/connect-init`). The `Chronos_Engine` fetches the student's daily events to calculate free time and detect `GOLDEN` and `MICRO` eating windows. |
| **USDA Food Database** | National nutrition & composition database | Acts as the fallback data source for meal logging. Used to auto-estimate missing nutrient values and detect bioavailability inhibitors (caffeine/calcium) and enhancers (Vitamin C) based on food items. |
| **Manual Data Entry (Current) / UW Dining API (Future)** | Dining menu data source | Currently, dining halls, menus, and nutritional info are populated manually via the `/admin` endpoints. In the future, this will be automated by integrating the UW Dining Menu API. |

---

## Glossary
- **Chronos Engine** - backend scheduling module (backend/app/chronos/) that parses synced Google Calendar events to detect GOLDEN and MICRO eating windows and handle schedule recalculations.
- **NutriPath** - scoring and filtering module (backend/app/nutripath/) that calculates daily deficits, applies dietary filters, and evaluates bioavailability enhancers or inhibitors.
- **TransitLocator** - spatial routing logic that interfaces with Google Maps to calculate detour minutes and verify a venue is reachable within the active time window.
- **NotificationScheduler** - service responsible for queuing Firebase Cloud Messaging (FCM) push alerts for 30-minute pre-flight briefings, window closures, and evening catch-ups.
- **Golden Window** - a time gap detected by Chronos that is long enough for a seated meal, optimized for up to 3 occurrences a day.
- **Micro Window** - a shorter time gap detected by Chronos, optimized for grabbing a snack on the way to the next class block.

---

## Contact

### Socials

* [LinkedIn](www.linkedin.com/in/mahika-bagri)
* [Email](mahika13.3@gmail.com)
* [Discord](https://discord.com/users/697914065418321961)

### Acknowledgements

- [USDA FoodData Central](https://fdc.nal.usda.gov/) - nutrient database
- [UW Dining](https://hfs.uw.edu/Eat/Dining-Locations) - menu and venue information
- [Google Calendar API](https://developers.google.com/calendar) - schedule integration
- [Kiro](https://kiro.dev/) - AI IDE
