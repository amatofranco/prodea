# Prodea

**English** | [Español](README.es.md)

A mobile-first PWA for running a *prode*, a football prediction game played among friends, for the 2026 World Cup.
Players guess the score of every match, climb a live leaderboard, and get a teasing nickname each matchday on a shareable, sticker-style card.

**Live demo: [prodea.app](https://prodea.app)**

![Four player cards: The MVP, The Sniper, The Jinx and The Sleeper](docs/cards-en.png)

<p align="center">
  <img src="frontend/public/screens/prediccion.png" alt="Score prediction screen" height="420">
  &nbsp;&nbsp;
  <img src="frontend/public/screens/tabla.png" alt="Tournament leaderboard" height="420">
</p>

<p align="center"><em>The app is available in English and Spanish. Sample data shown.</em></p>

## Stack

| Layer | Technology |
|-------|------------|
| Backend | .NET 9, ASP.NET Core Web API, SignalR, EF Core |
| Database | PostgreSQL |
| Frontend | React 19, Vite, Tailwind CSS 4, Zustand, Framer Motion, i18next |
| PWA | Custom Workbox service worker, Web Push (VAPID) |
| Auth | JWT, BCrypt, Google sign-in |
| Hosting | Render (API and database, Docker), Vercel (frontend) |

## Architecture decisions

- **Two score sources.** A background service reads live scores from ESPN and falls back to football-data.org for any match ESPN doesn't return. It polls every minute around kickoff and during play, and every 10 minutes otherwise.
- **Real-time updates over SignalR.** Score changes are pushed to connected clients. Because SignalR groups are tied to a connection, the client rejoins its tournaments after every reconnect.
- **One prediction per match, shared by all tournaments.** A unique `(UserId, MatchId)` index means players predict once, however many groups they belong to.
- **The server enforces the deadline.** The API rejects predictions from 15 minutes before kickoff, regardless of what the client shows.
- **One path for finished matches.** [`MatchFinalizationService`](backend/src/Prodea.Api/Services/MatchFinalizationService.cs) handles scoring, nicknames, knockout bracket updates and card notifications in one place.
- **Cards are drawn in the browser.** [`figurineCardGenerator.js`](frontend/src/utils/figurineCardGenerator.js) renders each PNG with the Canvas API, so the server does no image processing.
- **The database sets itself up.** On startup the API applies pending migrations and loads the fixture, using a bundled copy if football-data.org is unavailable.

## Run it locally

You need the .NET 9 SDK, Node.js 20+ and PostgreSQL.

**1. API.** Set your PostgreSQL connection in `backend/src/Prodea.Api/appsettings.Development.json`, then:

```bash
cd backend/src/Prodea.Api
dotnet run --urls http://localhost:5000
```

The first run creates the schema and loads all 104 matches. No API keys are needed to start. Google sign-in, email and push notifications need their own credentials.

**2. Frontend.** In a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open http://localhost:5173. Vite proxies API and SignalR traffic to port 5000.

## Tests

There is no automated test suite yet. The frontend has a lint script: `npm run lint`.
