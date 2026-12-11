# Alliance: a community that keeps you safe

Status: 🚧 **In development (MVP built)** · iOS app (React Native + Expo) · Side project, designed and built solo

## The idea

Alliance is a mobile app for New York City. It connects people who feel unsafe with verified neighbors nearby. One press of **SOS** alerts helpers within a few blocks, shows the person how many are on the way, and keeps 911 one tap away. Every alert and report also feeds a **safety map**, colored green to red by place *and by hour of the day*.

> Alliance complements 911. It is not an emergency service.

## Screens

| Sign in | Hourly safety map | Helpers on the way |
|---|---|---|
| <img src="../assets/alliance/login.png" width="260" alt="Sign in"> | <img src="../assets/alliance/safety-map.png" width="260" alt="Safety map"> | <img src="../assets/alliance/helpers-on-the-way.png" width="260" alt="Helpers on the way"> |

| Helpers arrived | Help others: an incoming request | Walking to help |
|---|---|---|
| <img src="../assets/alliance/helpers-arrived.png" width="260" alt="Helpers arrived"> | <img src="../assets/alliance/help-others.png" width="260" alt="Help others"> | <img src="../assets/alliance/walking-to-help-helpers-view.png" width="260" alt="Walking to help"> |

> Screens use mock data for the East Village.

## MVP features

| Feature | What it does |
|---|---|
| **SOS alert** | Hold for 2 seconds and pick a reason (optional). Nearby helpers are alerted, and the search radius widens automatically if nobody responds. |
| **Many helpers, live** | Any number of neighbors can accept. The person sees who's coming, how far away they are, and who has arrived, in real time. |
| **Respond mode** | Helpers switch on "Available to help", get nearby alerts, accept, and walk to the person. |
| **Hour-aware safety map** | The city is split into small hexagonal cells, each scored for every hour of the week. The map opens at the current hour, with tabs to check the morning, evening or late night ahead. |
| **Safe routes** | Long-press a destination to compare the fastest walking route with the safest one. |
| **Report an unsafe spot** | Flag a place without calling for help. Nobody is notified, but the map updates for that hour. |
| **Helper heat map** | Shows where helpers are available, as blurred areas only, never exact positions. |
| **Phone sign-in** | Mobile number plus a 6-digit SMS code. |

## Design principles

**Privacy by design**
- The exact location of an alert is erased shortly after the alert ends.
- A helper's presence is stored as a single coarse area that expires within minutes, never as a location trail.
- Live positions during an alert are relayed between participants and never stored.
- Helpers see only an approximate area until they accept.
- Reports of unsafe spots aren't linked to the reporter's identity.

**Responsible safety scoring**
- Each cell's score blends recent alerts, community reports and public NYC complaint data. It weights them by credibility, recency, time of day and the risk of neighboring cells.
- A single report can't turn an area red. A live alert can, only while it lasts.
- Report categories describe *behavior*, not people. The app won't let users tag someone as homeless or mentally ill, and it points to 988 and 311 when someone needs crisis or shelter support.

## Architecture

```mermaid
flowchart LR
    APP[iOS app<br/>React Native + Expo] -->|REST + JWT| API[Node.js / Express API<br/>TypeScript]
    APP <-->|Socket.IO<br/>live alerts + locations| API
    API --> DB[(PostgreSQL + PostGIS)]
    API --> SMS[Twilio Verify<br/>SMS sign-in]
    API --> MAP[Mapbox<br/>walking directions]
    SEED[NYC Open Data] -.->|seed| DB
    JOBS[Privacy cleanup jobs] --> DB
```

- **Mobile:** React Native with Expo, TypeScript, native maps, live GPS, and a Socket.IO client for real-time alert updates
- **Server:** Node.js, Express, TypeScript, Socket.IO, Zod validation, and H3 hexagonal geo-indexing
- **Data:** PostgreSQL with PostGIS, plus scheduled jobs that enforce data expiry
- **Quality:** unit tests on the safety-scoring engine

## Tech stack

`React Native` `Expo` `TypeScript` `Node.js` `Express` `Socket.IO` `PostgreSQL` `PostGIS` `H3` `Zod` `Twilio Verify` `Mapbox` `Docker` `Vitest`

## Roadmap

- Push notifications and background location
- Trusted contacts who get an SMS with your live location
- Moderation dashboard
- Helper ratings after an alert

---

*The source code is private. Happy to walk through it in an interview.*
