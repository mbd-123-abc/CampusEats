# Campus Eats

**Version:** 1.0 (MVP)

**Contributors:** Mahika Bagri

---

## Table of Contents
<ul>
  <li><a href="#Core-Features">Core Features</a>
  <li><a href="#Glossary">Glossary</a>
  <li><a href="#Contact">Contact</a>
</ul>

---

## Core Features 
- **Calendar Sync & Gap Detection** - OAuth flow initialized at GET /calendar/connect-init, followed by POST /calendar/sync to fetch events, allowing the Chronos Engine to compute schedule gaps exposed at GET /windows.
- **Context-Aware Meal Recommendations** - triggers GET /meals/recommendation where NutriPath evaluates current nutrient deficits and TransitLocator verifies walking times to suggest the optimal venue and item.
- **Dynamic Nutrient Tracking** - aggregates daily macros and micros via GET /meals/today, rendering the Nutrient Pulse UI and adjusting future NutriPath scoring for bioavailability pairings.
- **Meal Logging & Grace Reversal** - handles manual or contextual food entries via POST /meals/log with a built-in 5-second undo window utilizing DELETE /meals/log/:log_id.
- **Automated Push Notifications** - registers mobile devices via POST /notifications/token and utilizes the NotificationScheduler to dispatch FCM alerts based on upcoming Chronos window start/end times.
- **Admin Venue & Menu Management** - restricted endpoints (GET/POST /admin/menu/items and PATCH /admin/venues/:venue) for CRUD menu operations and manual open/closed schedule overrides.
- **Dietary Safeguards** - enforced before recommendation scoring, where NutriPath filters out user-defined hard restrictions and allergens from the meals/search results.

---

## Glossary
- **Chronos Engine** - backend scheduling module (backend/app/chronos/) that parses synced Google Calendar events to detect GOLDEN and MICRO eating windows and handle schedule recalculations.
- **NutriPath** - scoring and filtering module (backend/app/nutripath/) that calculates daily deficits, applies dietary filters, and evaluates bioavailability enhancers or inhibitors.
- **TransitLocator** - spatial routing logic that interfaces with Google Maps to calculate detour minutes and verify a venue is reachable within the active time window.
- **NotificationScheduler - service responsible for queuing Firebase Cloud Messaging (FCM) push alerts for 30-minute pre-flight briefings, window closures, and evening catch-ups.
- **Golden Window** - a time gap detected by Chronos that is long enough for a seated meal, optimized for up to 3 occurrences a day.
- **Micro Window** - a shorter time gap detected by Chronos, optimized for grabbing a snack on the way to the next class block.

---

## Contact

### Socials

* [LinkedIn](www.linkedin.com/in/mahika-bagri)
* [Email](mahika13.3@gmail.com)
* [Discord](https://discord.com/users/697914065418321961)

### Acknowledgements

- [USDA FoodData Central](https://fdc.nal.usda.gov/) — nutrient database
- [UW Dining](https://hfs.uw.edu/Eat/Dining-Locations) — menu and venue information
- [Google Calendar API](https://developers.google.com/calendar) — schedule integration
- [Kiro](https://kiro.dev/) - AI IDE
