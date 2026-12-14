# Campus Eats

**Version:** 1.0 (MVP)

**Contributors:** Mahika Bagri

---

## Table of Contents
<ul>
  <li><a href="#What-is-Campus-Eats">What is Campus Eats</a>
  <li><a href="#Why-use-Campus-Eats"> Why use Campus Eats</a>
  <li><a href="#The-Brain">The Brain</a>
  <li><a href="#User-Scenarios">User Scenarios</a>
</ul>

---

## What is Campus Eats 

### Motivation

University students are busy. Between back-to-back lectures and everything else, eating well is often the first thing to slip. Skipping meals has more drastic impacts than freshmen realize. For me, it was a dramatic nosebleed, a blood test, and the diagnosis of anemia. Anemia isn’t just a medical term; it’s the random headaches, breathlessness climbing Odegaard’s stairs, and the sudden realisation I haven’t eaten since morning. It’s watching your GPA thrive while your health suffers because eating feels like one task too many. `CampusEats` is more than an app; it’s the safety net I wish I’d had.

### How it Works

Born (and currently available only) at the University of Washington, `CampusEats` is a mobile app designed to eliminate the decision fatigue of college dining. It is the first intelligent dining companion built to sync with the chaotic rhythm of student life, weaving together student schedules, nutrition goals, and campus geography. Campus Eats connects your Google Calendar, finds the gaps in your day, and schedules each meal. It recommends the closest campus dining venue, suggesting the specific meal that best matches your preferences and nutrient deficits. 

---

## Why use Campus Eats

### Features

Our baseline features that enable better student dining. 
- **Dashboard** - hero card showing your next meal, specific recommendation, one-tap directions, and one-tap menu filtered by time of day (in case you don't like what it suggested)
- **Timeline** - horizontal scroll of your meal times (in red) and other activities (in grey) for the day
- **Nutrient Pulse** - animated rings tracking your daily nutrients (select from iron, protein, vitamin D, calcium, B12, and fiber)
- **Meal Logging** - USDA-powered food logging for mood and nutrition tracking 
- **Profile** - set preferences (dietary restrictions, likes/dislikes, nutrients to focus on, dining plan, walking speed, academic intensity - eg. test weeks vs. early weeks)

---

## The Brain 

### Meals 

- **Safety First** - Allergens and hard restrictions (vegan, halal, kosher, etc.) will never be present in a suggested meal.
- **Absorption** - When it comes to macro and micro nutrients, some are best absorbed when paired with others (eg. iron w/vitamin c). So if you are low on a nutrient towards the end of the day, the app will prioritize combination meals.
- **Reality Checks** - The app will only suggest dining halls you can reach, get your food from, and eat within the given time-frame. CampusEats doesn't yet account for online ordering (future feature).
- **Preference** - Preferences will always be taken into account. There is no way to turn it off, but you can always change it. 
 
### Times 
- **One Time Connect** - You only have to connect your Google Calendar once. Keep in mind this means there are no re-connect options if you connect the wrong account
- **Calendar Magic** - The app will automatically find gaps in your daily schedule every day (also re-calibrating if your calendar changes during the day)
- **Buffers** - A 20 minute gap does not mean 20 minutes of walking, neither does it mean 20 minutes of eating. The app will optimize for locations on the way (on the path), and if you need to come back then locations closest to you (eg. a place 5 minutes away)

---

## User Scenarios

### Scenario 1: The Back-to-Back Lecture Crunch
1. Maya finishes a lecture in Kane Hall at 11:30 AM and has a lab in Bagley Hall at 11:40 PM. She has 4 back to back classes between 10:30 and 3:30 in her schedule today. In her Timeline, Campus Eats automatically flags this 10-minute gap in red between her grey calendar blocks.
2. Ten minutes is not enough time to walk to a dining hall, wait in line, and sit down. CampusEats factors in her walking speed and buffer time, filtering out anything off-route and focusing strictly on quick grab-and-go options directly on her path from Kane to Bagley.
3. Maya opens her Dashboard. The hero card suggests a pre-made sushi box from By George Cafe, literally steps from Kane Hall. So she can still have lunch and keep herself fueled through the rest of her afternoon block.
4. She taps the one-tap Directions button, grabs her food on the way to Bagley without being late for lab.

### Scenario 2: The Finals Week Nutrient Deficit
1. Dhruv's Profile is set to vegetarian, with iron and protein selected as focus nutrients and his academic intensity switched to Test Week.
2. At 6:30 PM, Dhruv is exhausted and has no mental energy left to decide on dinner. He opens CampusEats and glances at Nutrient Pulse. His protein ring is almost closed, but his iron ring is still under halfway.
3. Because it is late in the day, the app prioritizes nutrient absorption while strictly filtering out non-vegetarian items. His Dashboard suggests a black bean rice bowl topped with pico de gallo paired with a side of orange juice (iron + vitamin C) from Local Point.
4. Dhruv is not in the mood for a rice bowl tonight. From the same hero card, he taps the time-filtered menu to see other vegetarian dinner options currently open at Local Point, picks a tofu and broccoli stir-fry instead, and logs it to watch his rings update.

---
