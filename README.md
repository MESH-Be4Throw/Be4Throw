# Be4Throw

Be4Throw helps people decide what to do with an item before they throw it away: reuse, repair, sell, donate or recycle. Users answer a short questionnaire about the item's condition and get a recommendation scored from 0 to 100, with plain-language reasons, practical next steps and an estimate of the waste diverted and CO₂e avoided.

Built by Team MESH in the Advanced Software Engineering Lab intern program at Telkom University, from a Software Requirements Specification.

## What's in this repository

| Folder | Contents |
|---|---|
| `Be4Throw_Fix/Frontend` | React app (Vite, React Router) for users and admins |
| `Be4Throw_Fix/be` | REST API (Node.js, Express, Prisma, PostgreSQL) with Jest + Supertest tests |
| `Be4Throw_Fix/README_INTEGRASI.md` | How to configure and run the front end and back end together |

## Features

- Questionnaire-based item analysis with a rule engine and scoring
- Safety check that flags hazardous items such as batteries and chemicals
- Environmental impact estimate based on stored impact factors
- Account registration, login, password reset and profile settings
- Analysis history for each user
- Admin panel to manage categories, items, questions, rules and impact factors, with an audit log of changes

## Running locally

1. Back end: in `Be4Throw_Fix/be`, copy `.env.example` to `.env`, run `npm install`, `npx prisma migrate dev`, `npx prisma db seed`, then `npm run dev` (port 3000).
2. Front end: in `Be4Throw_Fix/Frontend`, copy `.env.example` to `.env`, run `npm install`, then `npm run dev` (port 5173).

Full steps and a manual verification checklist are in [`Be4Throw_Fix/README_INTEGRASI.md`](Be4Throw_Fix/README_INTEGRASI.md).

## Team

Team MESH. Back end and front-end integration by [Raihan Wendra Baswara](https://github.com/Baswara06). The back-end history before integration is in [Baswara06/BE-ASE-Be4throw](https://github.com/Baswara06/BE-ASE-Be4throw).
