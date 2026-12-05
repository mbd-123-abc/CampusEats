# Campus Eats

**Version:** 1.0 (MVP)

**Contributors:** Mahika Bagri

---

## Table of Contents
<ul>
  <li><a href="#Core-Features">Core Features</a>
  <li><a href="#Tabs-and-Buttons">Tabs and Buttons</a>
  <li><a href="#Privacy-and-Permissions">Privacy and Permissions</a>
  <li><a href="#Contact">Contact</a>
</ul>

---

## Core Features 

- **Calendar Gap Detection** - automatically syncs with Google Calendar to find free time blocks between classes and schedules three meals and two snacks.
- **Context-Aware Recommendations** - suggests the nearest dining venue on your path and a specific menu item that fits within your walking timeframe and nutritional deficits.
- **Dynamic Nutrient Tracking** - tracks daily progress for iron, protein, vitamin D, calcium, B12, and fiber while adjusting for nutrient bioavailability.
- **Dietary Safeguards** - automatically filters out hard restrictions (vegan, halal, kosher) and allergens from all recommendations.
- **Smart Snooze** - allows you to skip a recommended eating window and immediately recalculates the next available time block.
- **Manual & Contextual Logging** - fallback to the USDA database for manual meal logging, complete with a 5-second undo grace period.
- **Proactive Alerts** - sends push notifications for 30-minute pre-flight briefings, window closing warnings, and evening nutrient catch-up reminders.

---

## Tabs and Buttons

- **Profile Icon** - opens the profile screen to configure dietary restrictions, preferred nutrients, dining plan, academic intensity, and walking speed.
- **Log Meal Button** - opens the manual log screen to search and log food items outside of automated recommendations.
- **Hero Card** - the primary dashboard display showing your next scheduled meal window, recommended venue, and specific food item.
- **One-Tap Directions** - launches Google Maps with the walking route to the recommended dining venue.
- **One-Tap Menu** - navigates to browse the location's full menu filtered by the current time of day.
- **Day Timeline** - horizontal scroll of your class blocks and meal gaps for the day.
- **Nutrient Pulse** - animated rings tracking your daily progress on nutrients chosen.

---

## Privacy and Permissions

- **Google Calendar Access** - requires a one-time OAuth connection to read your schedule, used strictly locally by the Chronos Engine to detect free gaps.
- **Location Services** - requires location permissions to calculate walking times and spatial routing to ensure suggested dining venues are reachable.
- **Push Notifications** - requires device token registration to send time-sensitive alerts for meal windows and nutrition reminders.
- **Health and Dietary Data** - preferences, restrictions, and logs are stored securely, encrypted, and never shared publicly.

---

## Contact

### Socials

* [LinkedIn](www.linkedin.com/in/mahika-bagri)
* [Email](mahika13.3@gmail.com)
* [Discord](https://discord.com/users/697914065418321961)

### Acknowledgements

- [USDA FoodData Central](https://fdc.nal.usda.gov/)
- [UW Dining](https://hfs.uw.edu/Eat/Dining-Locations)
- [Google Calendar API](https://developers.google.com/calendar)
- [Kiro](https://kiro.dev/)
