# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

**UniBridge / Grab Comfort** — a hackathon project: an accessibility feature for a ride-hailing app. Users with disabilities can book rides by voice (Vietnamese) and are matched with drivers who have relevant certifications (sign language, wheelchair assist, visual assist, first aid).

## Commands

```bash
npm install          # install dependencies
npm run dev          # start with nodemon (hot-reload)
node src/index.js    # start without hot-reload
```

No test runner is configured yet (`npm test` exits with error).

## Planned Architecture

The backend is a plain **Express 5** server — no framework beyond that. The intended structure (from `plan/initial.md`):

```
src/
├── index.js                  # Express app, CORS, mounts all routers, port 3001
├── routes/
│   ├── voice.js              # POST /api/voice/process, POST /api/voice/confirm
│   ├── booking.js            # POST /api/booking/match, GET/PUT /api/booking/:id/*
│   ├── driver.js             # GET /api/driver/queue, PUT /api/driver/availability
│   └── rider.js              # GET /api/rider/:id/profile, PUT /api/rider/:id/preferences
├── services/
│   ├── voiceService.js       # Calls Anthropic claude-sonnet-4-6 to parse Vietnamese addresses
│   ├── matchingService.js    # Haversine distance + weighted scoring to match rider→driver
│   └── placesService.js      # Mock Google Places — hardcoded HCMC landmarks
└── data/
    ├── drivers.json           # 5 drivers with certifications[], vehicle, location, is_available
    ├── riders.json            # 1 sample rider with disability_type and preferences[]
    └── certifications.json    # 4 cert types: first_aid, sign_language, wheelchair_assist, visual_assist
```

## Key Design Decisions

**Matching algorithm** (`matchingService.js`): weighted score 0–100 across four factors:
- Distance: 40% (Haversine, capped at 10 km)
- Certification match: 35% (% of rider's needs covered by driver certs)
- Rating: 15%
- Experience (comfort_trips): 10%

Fallback: if no driver passes filters, return the nearest available driver with `is_fallback: true`.

**Voice processing** (`voiceService.js`): uses `@anthropic-ai/sdk` with `claude-sonnet-4-6`. Returns `{ raw, candidates[], confidence, needs_clarification, clarification_question }`. If `confidence < 0.85`, set `needs_clarification = true`.

**In-memory state**: booking status, driver availability, and rider preferences are mutated in memory (no database). On restart, state resets to the JSON files.

**Response format**: all routes return `{ success: boolean, data: any, error?: string }`.

## Environment

Copy `.env.example` → `.env` and fill in:
```
ANTHROPIC_API_KEY=
PORT=3001
```
