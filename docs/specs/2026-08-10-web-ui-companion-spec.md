# Web UI — Companion Spec (future project)

Status: deferred — separate small project, not part of the detection-service
build. This spec exists so the detection service exposes everything the UI
will need, and nothing has to be retrofitted.

## Purpose

A small read-mostly web interface for setup visibility, monitoring, and
detection history. It runs anywhere in the homelab (not on the Pi), reads
persisted data from Postgres and media from the archive share, and reads live
state from the daemon's `/status` endpoint.

## Data contracts it consumes (already provided by the detection service)

- `GET /status` on the Pi — live per-printer state, camera health, system
  resource stats (CPU, memory, temperatures, throttling).
- `GET /config` on the Pi — effective daemon config, secrets already redacted
  server-side.
- Postgres — `jobs`, `detections`, `events` tables.
- Archive share — trigger/sample frames + JSON sidecars, addressed by the
  `frame_ref` handles stored in Postgres.
- `POST /control/arm|disarm`, `POST /system/shutdown` — the only write
  actions the UI may expose.

## Features (MVP)

1. **Dashboard:** printer cards (state, job, progress, armed, camera
   thumbnails from last archived frame), service health + resource sparklines.
2. **Job history:** list + detail (timeline of detections/events, archived
   frame gallery, trigger frames highlighted).
3. **Event feed:** failures/warnings/recoveries with acknowledgment (ack state
   stored UI-side or in `events.payload`).
4. **Config viewer:** read-only render of `GET /config` (secrets are redacted
   by the daemon; the UI never sees them).
5. **Manual controls:** arm/disarm per printer; graceful shutdown button.

## Non-goals

- No config editing in MVP (config stays file-based on the Pi).
- No user management/auth — access restriction, if wanted, is fronted by
  existing homelab auth infra (e.g., a forward-auth proxy).
- No media upload/processing; the UI only reads what the daemon produced.

## Stack notes

- Free choice at build time; a small TypeScript app reusing existing shared
  tsconfig/eslint conventions is the likely fit, since it lives in the
  homelab where that pipeline already exists. A Python (FastAPI + templates)
  variant is equally viable if keeping one language matters more.
- Wake-the-Pi UX: loading the UI while the Pi is powered off is the signal
  the external power watcher may use to restore power — the UI should render
  gracefully with the Pi offline (DB-backed views still work, live views show
  "waking…").
