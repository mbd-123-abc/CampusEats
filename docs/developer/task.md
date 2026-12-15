# CampusEats

**Version:** 1.0 (MVP)

**Contributors:** Mahika Bagri

---

## Table of Contents
<ul>
  <li><a href="#prerequisites">Prerequisites</a>
  <li><a href="#set-up">Set Up</a>
  <li><a href="#configuring-integrations">Configuring Integrations</a>
  <li><a href="#contributing">Contributing</a>
</ul>

---

## Prerequisites

Before setting up the project locally, make sure the following tools are installed on your machine:
- **Python 3.11+:** Required to run the FastAPI backend and database scripts.
- **Node.js 18+:** Required for the React Native and Expo mobile client.
- **npm or yarn:** Used to manage frontend JavaScript packages.
- **(Optional) Redis:** Used for API rate limiting in production environments.
- **(Optional) ngrok:** Required if you want to test Google Calendar OAuth on a physical mobile device, since Google requires a public HTTPS redirect URL.

---

## Set Up 

Campus Eats runs as two separate services: a Python backend API and an Expo mobile frontend.

### Backend

1. Open your terminal and navigate to the backend directory.
2. Create and activate a virtual environment.
3. Install all Python dependencies from requirements.txt.
4. Copy the example environment file to create your own .env file.
   
#### Python Installation

Create an isolated Python virtual environment so the project's dependencies do not conflict with other packages on your machine, then install the required libraries.

```bash
cd backend
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
```

#### Environment

Open the newly created backend/.env file in your editor and configure the required variables:

```env
DATABASE_URL=sqlite+aiosqlite:///./campus_eats.db
JWT_SECRET=<run: python3 -c "import secrets; print(secrets.token_hex(32))">
BCRYPT_ROUNDS=12
REDIS_URL=redis://localhost:6379
```

#### Database

Before starting the server, initialize the database schema and populate it with initial admin, menu, and venue data. Run the following commands from the backend directory in order:

```bash
alembic upgrade head
python3 seed_admin.py
python3 seed_menu.py
python3 seed_venue_hours.py
python3 backfill_nutrients.py   # fetches USDA nutrient data — requires internet
```
Run `python3 seed_menu.py` and `python3 backfill_nutrients.py` after any menu changes

#### Starting the Server

Launch the FastAPI development server using Uvicorn. Binding the host to 0.0.0.0 allows physical devices on your local Wi-Fi network to reach the API, and --reload automatically restarts the server whenever you save code changes.

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
```

### Frontend

Open a new terminal window, navigate into the mobile directory, and install the JavaScript dependencies required for the React Native and Expo client.

#### Expo Installation

```bash
cd mobile
npm install
```

#### Environment

Create a .env file inside the mobile directory so the app knows where to reach your local backend and how to query the USDA food database:

```env
EXPO_PUBLIC_API_URL=http://<your-local-ip>:8000
EXPO_PUBLIC_USDA_API_KEY=<free key from https://fdc.nal.usda.gov/api-key-signup>
```

#### Starting the Server

Once the server starts, a QR code will appear in your terminal. Scan it with the Expo Go app on your phone (make sure your phone and computer are on the same Wi-Fi network), or press i for the iOS Simulator / a for the Android Emulator.

```bash
npx expo start
```

---

## Configuring Integrations

#### Google Calendar OAuth 

To enable the Chronos Engine to read class schedules and detect eating gaps, you need to set up Google Calendar OAuth credentials and link them to your backend.

1. Create a project at [Google Cloud Console](https://console.cloud.google.com)
2. In the left sidebar, navigate to APIs & Services → Library, search for Google **Calendar API**, and click Enable.
3. Go to APIs & Services → Credentials, click Create Credentials > **OAuth client ID**, and select Web application as the application type.
4. Under Authorized redirect URIs, add the callback URL that matches your testing setup:
   - Local: `http://localhost:8000/calendar/callback`
   - With ngrok: `https://<your-ngrok-subdomain>.ngrok-free.app/calendar/callback`
5. Copy the generated Client ID and Client Secret, then add them to `backend/.env` along with your redirect URI and the mobile app's deep link (FRONTEND_URL) so Google redirects users back to the Dashboard after login:

```env
GOOGLE_CLIENT_ID=<your client id>
GOOGLE_CLIENT_SECRET=<your client secret>
GOOGLE_REDIRECT_URI=https://<your-ngrok-subdomain>.ngrok-free.app/calendar/callback
FRONTEND_URL=campuseats://dashboard
```

---

## Contributing

Contributions are welcome! 

Follow these steps to keep the codebase consistent and secure:
1. Fork the repo and create a feature branch: `git checkout -b feature/your-feature` or a personal branch: `git checkout -b name/your-name`
2. Follow existing code style  
3. Keep backend endpoints rate-limited and JWT-protected
4. Open a pull request with a clear description of what changed and why

---
