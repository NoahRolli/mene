# Mene

Privacy-first cycle tracking application with hybrid zero-knowledge encryption.

## Overview

Mene is a self-hosted cycle tracking app built for a small group of trusted users.
It tracks menstrual cycles, basal body temperature, symptoms, and integrates with
Garmin wearables for automated health data collection.

The application is designed with strong privacy guarantees: intimate data
(cycle, temperature, symptoms, journal entries) is encrypted with a key derived
from the user's password. The server operator cannot access this data, even with
full root access to the machine.

## Status

🚧 Early development. Not production ready.

## Architecture

- **Backend:** FastAPI + SQLAlchemy + SQLCipher (encrypted SQLite)
- **Frontend:** React + TypeScript + Vite + Tailwind
- **Auth:** Argon2id password hashing, JWT sessions
- **Encryption:** Hybrid model
  - System DB: Account metadata only (usernames, password hashes)
  - Per-user "public" DB: Functional data (calendar, sport, weather), server-side encrypted
  - Per-user "private" DB: Intimate data (cycle, journal, symptoms), zero-knowledge encrypted

See `docs/ARCHITECTURE.md` for technical details and `docs/PRIVACY.md` for the
privacy model in plain language.

## Privacy Model

- Account creation is invite-only. Admin generates invite tokens manually.
- Each user has isolated databases. No user can see another user's data.
- The admin **cannot** access user private data. Password recovery is impossible
  by design — losing your password means losing your private data.
- All data stays on the server. No third-party analytics, no cloud AI.

## Modules

**Implemented:**
- (none yet — early scaffolding)

**Planned:**
- Authentication & user management
- Journal with mood tracking
- Calendar
- Cycle tracker (phase prediction, fertility window)
- Temperature tracker (BBT, manual + Garmin)
- Symptoms tracker
- Sport tracker
- Garmin integration
- Weather & moon phase

## Development

Requirements: Python 3.11+, Node.js 20+, Docker (for deployment).

Setup instructions will be added once the auth foundation is in place.

## License

Private project. All rights reserved.
