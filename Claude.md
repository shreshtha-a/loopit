# CLAUDE.md — LoopIt

## Project Overview
LoopIt ("You Lost, We Found") is a lost & found platform. Users report lost or found items with photo, description, and location. A matching engine ranks likely matches using description similarity, location proximity, and time decay. Claimants verify ownership via challenge questions before unlocking chat with the finder.

This is a **resume/portfolio project**. Priorities in order: (1) a genuinely well-designed matching + verification system, (2) clean, explainable code, (3) a working deployed demo. Do not over-engineer with production-scale concerns (no need for Kubernetes, microservices, etc.) — this is a single small app, built well.

## Tech Stack
- **Frontend:** React (JavaScript, not TypeScript), React-Leaflet for maps
- **Backend:** Node.js + Express
- **Database:** MongoDB + Mongoose
- **Auth:** JWT + bcrypt
- **Realtime chat:** Socket.io (simple, no E2E encryption for v1)
- **Deployment target:** Render/Railway (backend), Vercel (frontend)

Do not introduce React Native, TypeScript, GraphQL, or additional backend languages (e.g. Python microservices) unless explicitly asked. Keep the stack exactly as above.

## Folder Structure (server/)
```
server/
├── server.js
├── .env
├── config/db.js
├── models/
├── routes/
├── controllers/
└── middleware/
```
Follow this exact structure. New models go in `models/`, new endpoints get a route file in `routes/` and logic in a matching controller file in `controllers/` — don't inline logic directly in route files.

## Core Data Models
- **User**: name, email, password (hashed), createdAt
- **Item**: type (lost/found), description, photoUrl, location {lat, lng}, status (open/matched/claimed/verified/closed), reportedBy (ref User), createdAt
- **Match**: itemA ref, itemB ref, score, breakdown (similarity/distance/time components), createdAt
- **Claim**: item ref, claimant ref, challengeAnswers, attemptsUsed (max 3), status
- **ChallengeQuestion**: item ref, question text, correct answer (hidden from public API responses)

Do not change these schemas without flagging it first — the app is built incrementally and schema changes ripple through multiple files.

## Working Style (important)
- **One feature at a time.** Do not build multiple unrelated routes/models in a single response. Ask before expanding scope beyond what was requested.
- **Explain before implementing** on anything non-trivial (especially the matching algorithm, scoring formulas, and the claim verification flow). Give a short plan first; wait for confirmation before writing code.
- **Comment tricky logic inline**, especially scoring/weighting code — this project's owner needs to be able to explain every part of it in interviews.
- **Don't add new npm packages** without saying which one and why first.
- **Match existing patterns** in the codebase rather than introducing a new style or structure.

## The Matching Engine (core feature — treat carefully)
Approach: combine (a) text similarity between item descriptions (via embeddings/cosine similarity), (b) geographic distance (haversine formula), and (c) time decay (recency weighting) into a single weighted score. Keep this logic in an isolated, unit-testable module (e.g. `utils/matching.js`), not buried inside a route handler. Document chosen weights and reasoning in code comments and in `DECISIONS.md`.

## Claim Verification
Finder submits 2-3 details not shown in the public listing. Claimant must answer correctly within 3 attempts to unlock chat. Keep correct answers out of any API response the claimant's client can see before/during verification.

## Documentation to Maintain
- `DECISIONS.md` — log every non-trivial technical decision and why it was made (schema choices, matching weights, tradeoffs). Update this as features are built, not retroactively.
- Keep README up to date with setup instructions as routes/features are added.

## What NOT to build (out of scope for v1)
- React Native / mobile app
- Custom ML model training (use existing embedding APIs instead)
- Gamification, trust badges, leaderboard features
- End-to-end encrypted chat (note as future work only)
- Multi-tenant / institutional admin dashboards