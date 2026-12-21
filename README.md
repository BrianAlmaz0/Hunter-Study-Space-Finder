# Hunter Study Space Finder

A website that helps Hunter College students find an empty classroom to study in. It knows when every Hunter class meets, so it can show which rooms are free at a given time. Students can also check in to a room, plan when they'll be there, and post short notices about it ("locked", "tutoring here at 3").

---

## How the app works

### Accounts

Everything past the home page needs an account. Students sign up with a CUNY email (`@hunter.cuny.edu`, `@myhunter.cuny.edu` or `@login.cuny.edu`), enter the 6-digit code that is emailed to them, and are logged in. A login lasts one day. **Forgot password** on the login page emails a code for setting a new password.

### Finding a free room

On **Find a Space** (`/spaces`), the student picks a building, a day and a time, and optionally a floor. The results show which rooms are free, how long they stay free, and how many students are checked in right now.

### A room's page

- **Schedule**: the classes that meet in the room that day.
- **Check in**: "I'm studying here now," for up to 3 hours. It ends before the next class or at 11 PM, whichever comes first.
- **Plan for later**: "I'll be here at this time," up to a week ahead. Plans don't reserve the room; they only show how busy it is likely to be.
- **Room updates**: short notices that students can post, like and report. Authors are shown as "First L."

Rooms can also be added to **Saved spaces** (`/favorites`).

### Administration

Administrators get an **Administration** area (`/admin`) with:
- a dashboard,
- a queue of reported posts,
- user management (suspend accounts, grant admin access),
- usage analytics,
- a schedule-data health check,
- an audit log of every admin action.

### Where the schedule comes from

A scraper reads Hunter's class schedule from CUNY Global Search every week. The schedule shows when rooms are booked, not what is actually happening in them: holidays, cancellations and locked doors aren't included. Room updates and check-ins fill that gap. Between semesters, no classes are scheduled, so every room shows as free.

---

## How it is built

| Folder | What it is | Built with |
|---|---|---|
| [`web-scraper/`](web-scraper/) | Scrapes the schedule, and holds the **availability engine** that works out which rooms are free | Node.js, Playwright, Cheerio |
| [`backend/`](backend/) | The API | Node.js, Express 5, MongoDB Atlas |
| [`frontend/`](frontend/) | The website | React 19, TypeScript, Vite |

```
CUNY Global Search
   │  scraper (weekly GitHub Action, delivered as a pull request)
   ▼
web-scraper/data/*.json  ──► availability engine (loaded by the backend at startup)
   │  seed scripts
   ▼
MongoDB Atlas            accounts, check-ins, plans, room updates, rooms, sections
   ▼
backend API (Render)  ──►  frontend (Vercel)
```

The backend computes availability from the JSON files in `web-scraper/data/`, not from the database, so a schedule change goes live when the backend is redeployed.

### Running it locally

You need **Node.js 22.13+** (not 23 or 25) and a MongoDB Atlas connection string from the team.

1. Create `backend/.env`:

   ```
   MONGODB_URI=mongodb+srv://<user>:<password>@<cluster>/<database-name>
   JWT_SECRET=<a long random string>
   ```

2. Start both parts:

   ```
   cd backend && npm install && npm run seed:rooms && npm run seed:sections && npm run dev
   cd frontend && npm install && npm run dev      # in a second terminal
   ```

   The API runs at `http://localhost:3001`, and Vite forwards `/api` requests to it. Without email settings, verification codes are printed in the backend terminal.

3. To make yourself an admin, sign up and verify, then run `npm run admin:grant -- you@myhunter.cuny.edu` in `backend/`.

To send real emails, add `EMAIL_PROVIDER=gmail`, `EMAIL_USER` (the Gmail address) and `EMAIL_PASS` (a [Google App Password](https://myaccount.google.com/apppasswords)) to `.env`.

### Backend

- **Routes** (`backend/routes/`): `auth`, `users`, `rooms`, `availability`, `checkins`, `plans`, `discussions` (room updates) and `admin`, all under `/api`.
- **Logins** use a JWT that lasts one day, sent as `Authorization: Bearer <token>`. Each request checks that the account still exists and isn't suspended. Admin rights are always read from the database.
- **Signup**: the password is set when the email is verified, so only the inbox owner can choose it.
- **Deleted accounts** have their posts, plans and check-in history anonymized rather than removed.
- **Rate limits** (`middleware/rateLimit.js`) protect login, signup and the email-code routes, plus student actions. They are kept in memory.

### Frontend

- `src/pages/` and `src/admin/` hold the screens.
- `src/api/` holds one module per backend feature, all calling `apiRequest` in `request.ts`.
- `src/state/` holds login, check-in and search state. The login token is kept in `localStorage`.
- `StudentGuard` and `AdminGuard` decide which screens show. The backend enforces the permissions.

### Schedule refresh

- **`refresh-schedule.yml`** scrapes every Sunday and opens a pull request if the schedule changed. A safety check blocks it if a term is incomplete, sections drop by more than 30%, or rooms disappear.
- **`seed-schedule.yml`** loads the data into MongoDB after that pull request is merged. It needs the `MONGODB_URI` repository secret.

To scrape by hand: `cd web-scraper && npm install && npx playwright install chromium && npm run scrape`.

### Deployment

- **Frontend (Vercel):** set `VITE_API_URL` to the backend's URL.
- **Backend (Render):** set these variables:

| Variable | Value |
|---|---|
| `MONGODB_URI`, `JWT_SECRET` | As in `.env` above |
| `EMAIL_PROVIDER`, `EMAIL_USER`, `EMAIL_PASS` | Gmail settings, so students receive codes |
| `NODE_ENV` | `production`, which keeps codes out of the server log |
| `ALLOWED_ORIGINS` | The Vercel site's address, for CORS |
| `TRUST_PROXY` | `1`, so rate limits see each student's real IP |

### Tests

| Command | Runs |
|---|---|
| `cd backend && npm run test:unit` | Backend unit tests (no database needed) |
| `cd backend && npm test` | Unit tests plus an end-to-end suite that **writes to the database in `.env`**. Back it up first with `npm run db:backup` |
| `cd frontend && npm test` | Frontend tests (Vitest) |
| `cd web-scraper && npm test` | Scraper and availability engine tests |

---

## Known limitations

- Saved spaces aren't stored yet, so they're lost when the page is refreshed.
- Holidays and cancelled classes aren't in the schedule.
- Rate-limit counts reset when the server restarts.

More detail on room updates and moderation: [docs/room-updates.md](docs/room-updates.md).
