# Beacon — Local Emergency Resource Finder

Beacon helps someone in an urgent situation instantly find the nearest **hospitals, police
stations, fire stations, pharmacies, and shelters** on a map, get quick guidance from an **AI
safety assistant**, and (if signed in) **save locations** for later.

This is a full working app, built and verified end-to-end. You just need to drop in your own
API keys (all free tiers work) to bring it fully online.

## Tech stack (as requested)

| Layer          | Choice                                                            |
|----------------|--------------------------------------------------------------------|
| Frontend       | React 18 (Vite) + Tailwind CSS                                    |
| Map & location | Leaflet.js + OpenStreetMap tiles, browser Geolocation API          |
| Backend        | Node.js + Express                                                  |
| Database       | MongoDB (Mongoose)                                                 |
| Places data    | Overpass API (OpenStreetMap) — free, no API key required           |
| AI chatbot     | OpenAI API **or** Google Gemini API — switch with one env variable |
| Auth           | Firebase Authentication (Google sign-in + email/password)          |

## Folder structure

```
beacon/
├── backend/
│   ├── config/        # MongoDB + Firebase Admin setup
│   ├── middleware/     # Firebase ID-token auth guard
│   ├── models/         # Mongoose schemas (SavedResource, ChatLog)
│   ├── routes/          # /resources, /chat, /favorites
│   ├── services/         # Overpass API client, AI (OpenAI/Gemini) client
│   ├── server.js
│   └── .env.example
└── frontend/
    ├── src/
    │   ├── components/    # MapView, ResourceList, ResourceCard, Chatbot, Header, AuthModal, CategoryFilter
    │   ├── pages/Home.jsx
    │   ├── context/AuthContext.jsx
    │   ├── hooks/useGeolocation.js
    │   ├── services/api.js
    │   └── firebase.js
    └── .env.example
```

## 1. Prerequisites

- Node.js 18+
- A MongoDB instance — easiest is a free [MongoDB Atlas](https://www.mongodb.com/atlas) cluster, or `mongodb://localhost:27017` if you run MongoDB locally
- A [Firebase project](https://console.firebase.google.com/) (free) with **Authentication** enabled (Google + Email/Password providers)
- An API key from **either** [OpenAI](https://platform.openai.com/api-keys) or [Google AI Studio](https://aistudio.google.com/app/apikey) (Gemini)

You do **not** need a Google Maps or Google Places API key — this build uses Leaflet + OpenStreetMap tiles and the free Overpass API instead, so there's no billing setup required to get maps and places data working.

## 2. Backend setup

```bash
cd backend
npm install
cp .env.example .env
```

Fill in `.env`:

- `MONGO_URI` — your MongoDB connection string
- `FIREBASE_PROJECT_ID`, `FIREBASE_CLIENT_EMAIL`, `FIREBASE_PRIVATE_KEY` — from Firebase Console →
  Project Settings → **Service Accounts** → "Generate new private key". Open the downloaded JSON
  and copy `project_id`, `client_email`, and `private_key` (keep the `\n` characters literal, in quotes).
- `AI_PROVIDER` — `openai` or `gemini`
- `OPENAI_API_KEY` (if using OpenAI) or `GEMINI_API_KEY` (if using Gemini)

Run it:

```bash
npm run dev
```

The API starts on `http://localhost:5000`. It's designed to **degrade gracefully**: if Mongo or
Firebase aren't configured yet, the server still starts — only the favorites/auth endpoints will
return an error until you finish configuring them. Places search and the map work immediately with
no keys at all.

Check it's alive:

```bash
curl http://localhost:5000/api/health
curl "http://localhost:5000/api/resources/nearby?lat=28.6139&lon=77.2090&radius=3000"
```

## 3. Frontend setup

```bash
cd frontend
npm install
cp .env.example .env
```

Fill in `.env`:

- `VITE_API_URL` — leave as `http://localhost:5000/api` for local dev
- `VITE_FIREBASE_*` — from Firebase Console → Project Settings → General → **Your apps** → Web app
  (the `firebaseConfig` object). This is safe to expose in frontend code — Firebase web config is
  public by design; your actual security lives in Firebase Auth + your backend's token verification.

Run it:

```bash
npm run dev
```

Open `http://localhost:5173`. Your browser will ask for location permission — allow it to see
resources near you.

## 4. How it works

- **Map tab**: shows your location (pulsing beacon marker) and nearby resources as color-coded
  pins (teal = medical, blue = police, orange = fire, violet = shelter, green = pharmacy). Filter by
  category and radius; the side list stays in sync with the map.
- **Assistant tab**: a chat panel backed by your chosen AI provider. The system prompt instructs it
  to lead with "call your local emergency number" for anything that sounds like an active emergency,
  and to keep answers short and actionable. Rate-limited server-side (15 messages/minute/IP) since
  each call costs money.
- **Saved tab**: sign in (Google or email/password via Firebase) to star locations from the list;
  they're stored in MongoDB against your Firebase UID and available from any device.

## 5. API reference

| Method | Endpoint                                   | Auth | Description |
|--------|---------------------------------------------|------|--------------|
| GET    | `/api/health`                               | none | Liveness check |
| GET    | `/api/resources/nearby?lat=&lon=&radius=&categories=` | none | Nearby resources from Overpass |
| GET    | `/api/resources/categories`                 | none | List of supported categories |
| POST   | `/api/chat`                                  | optional | `{ sessionId, messages: [{role, content}] }` → `{ reply }` |
| GET    | `/api/favorites`                             | required | List signed-in user's saved resources |
| POST   | `/api/favorites`                             | required | Save/update a resource |
| DELETE | `/api/favorites/:osmId`                     | required | Remove a saved resource |

Auth-required routes expect `Authorization: Bearer <Firebase ID token>`, which the frontend already
attaches automatically once a user is signed in.

## 6. Notes on the data source

Overpass API queries live OpenStreetMap data for `amenity=hospital|clinic|doctors|pharmacy|police|fire_station`
and shelter/assembly-point tags within the chosen radius, tagged with distance from the user and
sorted nearest-first. Coverage quality depends on how well-mapped the area is in OSM — dense cities
are usually excellent; rural areas may have gaps. If you'd rather use Google Places API for richer
coverage, swap the implementation in `backend/services/overpassService.js` — the route layer
(`routes/resources.js`) doesn't need to change since it just calls `findNearbyResources(...)`.

## 7. Production notes

- Set `CLIENT_ORIGIN` in the backend `.env` to your deployed frontend URL, and `VITE_API_URL` in the
  frontend to your deployed backend URL.
- Add your production domain to Firebase Console → Authentication → Settings → **Authorized domains**.
- Consider caching Overpass responses (e.g. by rounded lat/lon + radius) if you expect heavy traffic,
  since the public Overpass instance has fair-use rate limits.
