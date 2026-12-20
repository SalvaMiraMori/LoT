# LoT

**Follow the biggest *League of Legends* esports leagues live.** An Android app and a serverless AWS backend that track LCK, LEC, LCS, Worlds, MSI and First Stand matches and send a push notification for every in-game event: first blood, dragons, towers, barons, inhibitors and the final result.

<p align="center">
  <img src="docs/img/demo.gif" width="260" alt="Live matches, match detail with gold chart and map, the visual timeline (opening an event shows the stats and gold chart at that moment) and a finished Worlds game">
</p>

<p align="center"><b>▶ <a href="docs/img/demo.mp4">Watch the demo (1 min)</a></b> · <a href="docs/img/demo-full.mp4">Full tour of the earlier version (5 min)</a></p>

| Live | Match detail | Players & map | Timeline | Timeline event |
|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/img/live.png" width="160" alt="Live matches"> | <img src="docs/img/match-live.png" width="160" alt="Live match detail with gold chart"> | <img src="docs/img/match-map.png" width="160" alt="Player stats and live map"> | <img src="docs/img/match-timeline.png" width="160" alt="Visual timeline: blue side events on the left, red side on the right"> | <img src="docs/img/match-timeline-event.png" width="160" alt="An event of the timeline opened, with the gold chart and stats at that moment"> |

| Calendar | Bracket | Team stats | Team page | Following | Alerts |
|:---:|:---:|:---:|:---:|:---:|:---:|
| <img src="docs/img/calendar-month.png" width="160" alt="Monthly calendar"> | <img src="docs/img/competition-bracket.png" width="160" alt="Competition bracket"> | <img src="docs/img/competition-teams.png" width="160" alt="Team stats of a competition"> | <img src="docs/img/team.png" width="160" alt="Team page with roster"> | <img src="docs/img/following.png" width="160" alt="Followed competitions, teams and matches"> | <img src="docs/img/alerts.png" width="160" alt="Choice of notifications"> |

**Website:** [lot-esports.web.app](https://lot-esports.web.app) · **Download:** coming soon to Google Play.

> This repository presents the project. The source code is private (all rights reserved, see [`LICENSE`](LICENSE)).

## Features

**Matches**
- Upcoming, Live and Results, filtered by one or several leagues, with an optional monthly, weekly or daily calendar.
- Head-to-head record before each match, and a spoiler-free mode that hides scores until you tap the eye.
- Pull to refresh and an offline cache.

**Live games**
- Game selector for every game of the series, with score, game clock and active Baron and Elder buffs.
- Gold chart and team stats: kills, towers, plates, dragons and soul, voidgrubs, Baron and inhibitors.
- Draft with bans, and the players side by side: level, K/D/A, gold, CS, items and vision.
- Live map and a visual timeline: blue side events on one side of a time axis, red side on the other. Opening an event shows the gold chart and stats at that moment.

**Notifications**
- Follow a match, a team or a whole competition.
- First blood, multikills, towers, dragons and soul, Baron (and the gold it earned), inhibitors, pauses and results.
- Choose results only, key moments, everything or per category; notifications are grouped per match.

**Competitions and teams**
- Swiss stages, groups and playoff brackets, with team and player stats for each competition.
- A page for every team: roster, record, most played champions and match history.

**Everywhere**
- Home screen widgets for upcoming and live matches.
- Works without an account; sign in with Google to sync what you follow.
- Catalan, Spanish and English.

## Tech stack

| | |
|---|---|
| **Android app** | Kotlin, Jetpack Compose (100% Compose, Material 3), Navigation Compose, ViewModel + StateFlow, Coil, Jetpack Glance and WorkManager (widgets) |
| **Firebase** | Authentication (Google sign-in with Credential Manager), Cloud Firestore (real-time listeners, offline cache), Cloud Messaging (push notifications by topic), Hosting (website) |
| **Backend** | Python 3.12 on AWS Lambda, scheduled with Amazon EventBridge and deployed with AWS SAM; `firebase-admin`, `requests`, `boto3`; tested with pytest |
| **Data** | GRID esports API (Riot Games Open Access, GraphQL) |

## Architecture

```mermaid
flowchart LR
    API[GRID Open Access]
    subgraph AWS[AWS Lambda + EventBridge]
        A[GetScheduledMatches<br/>every 6 h] --> B[MatchIsLiveScheduler]
        B --> C[MatchIsLive<br/>every minute]
        C --> D[UpdateMatchState]
        D --> E[GameIsLive<br/>every minute]
        E --> F[UpdateGameState<br/>every minute]
        F --> D
    end
    API --> AWS
    AWS --> FS[(Firestore)]
    AWS --> FCM[Firebase Cloud Messaging]
    FS --> APP[Android app]
    FCM --> APP
```

Six Lambdas schedule each other with EventBridge rules, so they only run while a match is live. They read each game from GRID, turn it into events, store them in Firestore and send them through Firebase Cloud Messaging.

## Author

Salva Mira Mori. Started as my Bachelor's thesis (University of Barcelona, 2023) and rebuilt in 2026.

<sub>LoT was created under Riot Games' "Legal Jibber Jabber" policy using assets owned by Riot Games. Riot Games does not endorse or sponsor this project.</sub>
