# Print Failure Detection Service — Design Spec

Status: approved design, pre-implementation
Date: 2026-08-10

## 1. Purpose

A self-hosted service that watches active 3D print jobs through cheap network
cameras, runs open-source failure-detection models on a local AI accelerator,
and notifies the user immediately when a print is failing. No third-party
detection services; everything runs on the local network.

This is a PoC/MVP. Its primary question: **can freely available models running
on a Raspberry Pi 5 + Hailo-8L (13 TOPS) detect real print failures reliably
enough to be useful?**

### Success criteria

1. A spaghetti failure in a live (or replayed) print triggers a Telegram
   notification with the offending snapshot within ~30 s of becoming visible.
2. A full 2–4 h print with no failure produces zero false-positive
   notifications under default thresholds.
3. The daemon survives a full job with camera dropouts, DB outages, or share
   outages without crashing, and reports those conditions on `/status`.
4. Frames + metadata archived during jobs are sufficient input for a future
   training pipeline (see companion spec) with no on-device changes.
5. Resource stats confirm the Pi handles the load (no thermal throttling, no
   unbounded memory growth) across a multi-hour job.

## 2. Scope

### In scope

- Python asyncio daemon on the Pi: job watching, frame capture, inference,
  detection state machine, notification, archiving, status/control API.
- Homelab sidecar: Postgres (Docker Compose) + an existing NFS/SMB share
  mounted on the Pi. No other custom homelab services.
- Telegram notifications (direct from the daemon, behind an interface).
- Optional auto-pause of the printer on high-confidence detection (per-printer
  flag, default off).
- Config file + `.env` parametrization; tracked `*.example` templates.
- Remote shutdown stub + optional idle auto-shutdown (power orchestration
  contract documented, external implementation out of scope).
- Test suite runnable with zero hardware (fake/CPU inference backends).

### Out of scope (documented, deferred)

- Web UI — separate project, see `2026-08-10-web-ui-companion-spec.md`.
- Model training pipeline — separate project, see
  `2026-08-10-ml-training-pipeline-spec.md`.
- The homelab power watcher (ping monitor + smart plug/relay control).
- MQTT event bus, MinIO storage backend, `RemoteInference` HTTP backend —
  designed-for seams, not built now (§12).
- Prusa Connect cloud integration. PrusaLink (local) is the source of truth.

## 3. Context and constraints

- **Compute node:** Raspberry Pi 5 8 GB + AI Kit (M.2 HAT+ with Hailo-8L,
  13 TOPS, shared host memory). HailoRT has Python/C++ bindings only — the
  inference process is Python.
- **Printers:** 2 Prusa printers (up to 4 later), each exposing the official
  PrusaLink REST API on the LAN (per-printer API key). Jobs average 2–4 h,
  occasionally 6–8 h; usually one printer active at a time.
- **Cameras:** ESP32-CAM modules running
  [Prusa-Firmware-ESP32-Cam](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam),
  reachable over LAN HTTP; snapshots polled directly from the cameras
  (~1 fps nominal, tunable per camera). One or more cameras per printer.
- **Network:** dedicated isolated LAN with internet egress (needed for
  Telegram API calls); devices unreachable from outside.
- **Homelab:** Docker-capable servers + file storage; provides Postgres and
  the archive share. Access control (if ever needed) is fronted by existing
  infra, not built here.
- **Privacy:** public GitHub repo. No hostnames, IPs, network details, or
  secrets committed — everything environment-specific lives in `.env` /
  `config.yaml` (untracked; `*.example` tracked).

## 4. Architecture

Modular monolith on the Pi (chosen over an MQTT event-bus fan-out and over
multi-process designs for PoC operability; the seams for both are kept — §12).

```
┌─────────────────────────── Raspberry Pi 5 ───────────────────────────┐
│  sentinel daemon (asyncio, one process, systemd unit)                │
│                                                                      │
│  JobWatcher ──arm/disarm──▶ DetectionPipeline (per printer)          │
│   │ polls PrusaLink              │  ▲ frames                         │
│   ▼                              ▼  │                                │
│  printers                InferenceEngine   CameraSource(s)           │
│                          (hailo|onnx|fake)  polls ESP32-CAMs         │
│                                  │                                   │
│         ┌───────────┬────────────┼──────────────┐                    │
│         ▼           ▼            ▼              ▼                    │
│     Notifier   FrameArchiver  EventRepository  StatusAPI (FastAPI)   │
│     (Telegram)  (share+spool)  (Postgres+spool) /health /status      │
│                                                 /control /system     │
└──────────────────────────────────────────────────────────────────────┘
        │                │                 │
        ▼                ▼                 ▼
   Telegram API     NFS/SMB share     Postgres (homelab Docker)
```

Data flow: PrusaLink reports a job printing → printer armed → its cameras
poll frames → pipeline scores frames (model + heuristics) → sampled frames
archived with metadata sidecars → K consecutive positives confirm a failure →
event persisted + Telegram alert with trigger frame (+ optional auto-pause) →
cooldown → job ends → disarm, cameras idle, daemon quiescent.

## 5. Components

Each component sits behind a small interface, is independently unit-testable,
and hides its internals from consumers.

### 5.1 PrinterClient (interface) and JobWatcher

Printer-firmware communication sits behind a `PrinterClient` interface —
the actions the service needs, nothing else: `get_status() -> JobInfo` and
`pause_job(job_id)`. Everything protocol-specific (endpoints, auth, state
mapping) lives inside the implementation module. Selected per printer via
`printers[].protocol`:

- **PrusaLinkClient** (`protocol: prusalink`, the PoC implementation) —
  PrusaLink `GET /api/v1/status` + `GET /api/v1/job`, per-printer API key;
  pause endpoint verified against the PrusaLink OpenAPI spec during
  implementation.
- **KlipperClient** (`protocol: klipper`, stub) — Moonraker-API shaped;
  constructible and config-valid, but its methods raise a clear
  "protocol not implemented" error. Exists so config, wiring, and docs are
  already protocol-plural; filling it in later touches only its module.
- Other firmwares (OctoPrint, Marlin serial, …) are future implementations
  of the same interface.

`JobWatcher` consumes `PrinterClient`s (never a concrete type): polls each
printer (default cadence: 10 s idle, 5 s printing), emits typed lifecycle
events (`job_started`, `job_progress`, `job_finished`, `job_canceled`,
`printer_unreachable`, `printer_recovered`), and drives arming/disarming of
the printer's `DetectionPipeline`. Auto-pause calls `pause_job` through the
same interface.

### 5.2 CameraSource

- One instance per configured camera; N cameras map to 1 printer.
- Polls the camera's snapshot URL over HTTP at a per-camera cadence
  (default 1 fps); only while its printer is armed.
- Health tracking: consecutive-failure counter → `degraded` flag → single
  warning notification → automatic recovery detection.
- Snapshot-URL polling only for the PoC (matches the ESP32 firmware's model);
  MJPEG stream support is a possible later extension.

### 5.3 InferenceEngine (interface)

`detect(frame) -> list[Detection]` where `Detection = (kind, confidence,
bbox)`. Implementations:

- **HailoInference** — loads a compiled `.hef`, runs on the Hailo-8L via
  HailoRT. Only available with the `[hailo]` optional dependency group;
  Pi-only.
- **OnnxInference** — same model exported to `.onnx`, run with onnxruntime
  (CPU by default; GPU execution providers are a config detail, not a new
  backend). Used for dev machines, CI, the e2e simulator, and generic-Linux
  deployments.
- **FakeInference** — canned/scriptable detections for unit and integration
  tests.

Backend selected via `inference.backend: hailo | onnx | fake`. The daemon
stamps every detection and archived frame with `{model name, version,
backend}`.

**Model:** an open-source YOLO-family spaghetti-detection model, converted to
both `.onnx` and `.hef`. Sourcing order: (1) existing community model already
compiled for Hailo; (2) open YOLOv8-based spaghetti model compiled via Hailo
Dataflow Compiler (x86-only toolchain, see prerequisites); (3) Obico's
open model converted via ONNX. License compatibility is verified before any
weights are referenced; weights are fetched by script with checksums, never
committed to the repo.

### 5.4 DetectionPipeline (per printer)

State machine: `DISARMED → ARMED → SUSPECT → FAILURE_NOTIFIED → (cooldown) →
ARMED`, disarmed on job end.

Detectors, in order of trust:

1. **Spaghetti (primary, ML):** model detections above
   `detection.min_confidence`. `SUSPECT` after 1 positive frame; confirmed
   failure after `detection.consecutive_frames` (default 3) consecutive
   positives on the same camera.
2. **Stalled toolhead (heuristic):** near-zero inter-frame difference across
   `detection.stall_frames` consecutive frames while PrusaLink still reports
   the job as printing. Cheap grayscale frame-diff, no ML.
3. **Early-layer adhesion (best-effort flag):** spaghetti-class detections in
   the lower image region during the first `detection.early_layer_pct` of the
   job are labeled `adhesion_suspect` (reported at lower severity — flags,
   not confirmed failures, unless they escalate to rule 1).
4. **Smoke (optional):** if a generic open YOLO smoke model drops into the
   same pipeline without extra work, it runs behind a config flag; otherwise
   skipped. Never blocks the PoC.

Multi-camera: each camera scores independently; any camera confirming a
failure triggers the printer-level event (first camera wins; others feed
context into the event payload). Confirmed failure → notify once → cooldown
`detection.cooldown_minutes` (default 15) suppresses repeats; re-detection
after cooldown escalates ("still failing").

### 5.5 Notifier (interface)

- **TelegramNotifier** — Bot API `sendPhoto` with the trigger frame +
  caption (printer, job, detection kind, confidence, timestamp) and
  `sendMessage` for warnings/system events. Exponential-backoff retries.
- **Auto-pause:** per-printer `on_detection.auto_pause` (default `false`) +
  `on_detection.auto_pause_min_confidence`. When enabled and exceeded, calls
  `JobWatcher.pause_job()` after the notification is dispatched. Pause
  outcome (success/failure) is appended as a follow-up notification.
- Interface seam for future backends (Slack, homelab relay, MQTT).

### 5.6 FrameArchiver

- While armed: samples one frame per `archive.sample_interval_s` (default 30)
  per camera, plus **every** trigger/suspect frame.
- Layout on the mounted share:

```
<archive_root>/<printer>/<YYYY-MM-DD>/<job_id>/
  frames/<camera>_<ts>.jpg + .json      # sampled
  triggers/<camera>_<ts>.jpg + .json    # suspect/trigger frames
  job.json                              # job summary, written at job end
```

- Sidecar JSON schema (versioned): `{schema_version, printer, camera, job_id,
  ts, source: sample|trigger, detections: [{kind, confidence, bbox}], model:
  {name, version, backend}, image: {w, h}}`. This is the training-data
  contract consumed by the ML pipeline project.

### 5.7 EventRepository / StorageBackend (interfaces)

- **PostgresEventRepository** — asyncpg; schema §7; plain SQL migration files
  applied by `sentinel migrate` (idempotent, `schema_migrations` table).
- **FilesystemStorageBackend** — the mounted share; the seam is shaped so an
  S3/MinIO backend can be added without touching callers (path/URL handles
  are opaque strings produced by the backend).

### 5.8 StatusAPI (embedded FastAPI)

- `GET /health` — minimal liveness: `200 {"status": "ok"}`.
- `GET /status` — full document:
  - `service`: version, uptime, inference backend, model name/version.
  - `system`: CPU %, load average, total/available memory, process RSS,
    spool usage vs cap, archive free space, SoC temperature, throttled flags,
    Hailo temperature — the Pi-specific readings are best-effort and omitted
    on other hosts. Sampled via `psutil` + `/sys/class/thermal` +
    `vcgencmd`/HailoRT where available; cached ~5 s.
  - `printers[]`: state, armed, current job (name, progress, started), per
    camera health + last frame ts + effective fps, last detection, degraded
    flags.
- `GET /config` — the effective configuration with all secret values
  redacted (supports debugging and the future UI's read-only config view).
- `POST /control/arm/{printer}` / `POST /control/disarm/{printer}` — manual
  override (e.g., testing, or a job type detection shouldn't watch).
- `POST /system/shutdown` — graceful stop (flush what's flushable, best-effort
  spool drain with a short deadline) then OS poweroff via a constrained
  sudoers entry. This is the remote-shutdown stub for the external power
  watcher.
- LAN-only service; no authentication in the PoC (see §3 network + §9).

### 5.9 Power behavior

- **Service standby:** daemon always runs; near-idle when no printer is
  armed (job polling only, no camera traffic, no inference).
- **Idle auto-shutdown (optional):** `power.idle_shutdown_minutes`
  (default: disabled). When set, after that many minutes with no active job
  and no manual arm, the daemon performs the same graceful shutdown as
  `POST /system/shutdown`. Local spools persist on disk and drain on next
  boot.
- **External contract (documented, not implemented here):** a homelab watcher
  may cut the Pi's power via relay/smart plug once pings stop for X seconds,
  and restore power when a job is submitted (or a future UI is opened). The
  daemon's obligations: shut down cleanly when told to (or when idle), start
  cleanly on power-on (systemd), and tolerate a hard power cut without data
  loss beyond the current frame.

## 6. Configuration and secrets

Two files; changing printers/cameras/thresholds never touches code.

**`config.yaml`** (untracked; `config.example.yaml` tracked) — structure
sketch, refined during implementation:

```yaml
printers:
  - name: mk4
    protocol: prusalink          # prusalink | klipper (stub)
    host: 192.0.2.10             # RFC 5737 placeholder in the example file
    api_key: ${PRINTER_MK4_API_KEY}   # required for prusalink
    on_detection:
      auto_pause: false
      auto_pause_min_confidence: 0.85
cameras:
  - name: mk4-front
    printer: mk4
    snapshot_url: http://192.0.2.20/saved-photo   # verified per camera
    interval_s: 1.0
inference:
  backend: hailo                  # hailo | onnx | fake
  model_path: models/spaghetti.hef
detection:
  min_confidence: 0.6
  consecutive_frames: 3
  cooldown_minutes: 15
  stall_frames: 30
  early_layer_pct: 5
archive:
  root: ${ARCHIVE_ROOT}
  sample_interval_s: 30
  spool_dir: /var/lib/sentinel/spool
  spool_cap_mb: 512
power:
  idle_shutdown_minutes: null
api:
  port: 8080
```

`${ENV_VAR}` values are interpolated from the environment at load; the loader
fails fast with a clear message when a referenced variable is missing.
Schema-validated (pydantic) with actionable errors.

**`.env`** (untracked; `.env.example` tracked with per-variable guidance):
per-printer API keys (`PRINTER_<NAME>_API_KEY`), `TELEGRAM_BOT_TOKEN`,
`TELEGRAM_CHAT_ID`, `DATABASE_URL`, `ARCHIVE_ROOT`.

**Write-only secret semantics:** secrets are read into the process at startup
and used outbound only. They are actively excluded from `/status`, logs,
persisted events, and error messages (a redaction test enforces this). The
service never exposes an API that returns a secret.

## 7. Data model (Postgres)

```sql
jobs        (id, printer, job_name, source_job_id, started_at, ended_at,
             end_state, model_name, model_version)
detections  (id, job_id, camera, ts, kind, confidence, bbox,
             consecutive_count, frame_ref, notified)
events      (id, ts, level, kind, printer, job_id, payload jsonb, notified)
```

- `kind` (detections): `spaghetti | stalled | adhesion_suspect | smoke`.
- `kind` (events): `failure | warning | recovery | system`.
- `frame_ref` is the opaque storage handle from the StorageBackend.
- The DB stores job/detection/event records and trigger-frame refs only;
  bulk frame metadata lives in the sidecar files (the share is the source of
  truth for training data).

## 8. Error handling and degraded modes

Degrade, never die, mid-print. Every degraded condition is a `/status` flag
plus at most one warning notification (and one recovery notice).

| Failure | Behavior |
|---|---|
| Postgres unreachable | Events spool to local SQLite; background drain on recovery. Detection + notification unaffected. |
| Share unmounted/full | Frames spool to a bounded local dir (`spool_cap_mb`, oldest-first eviction, triggers kept over samples); background sync on recovery. |
| Camera down | Retry budget → degraded flag → one warning; sibling cameras keep covering; auto recovery. |
| PrusaLink down mid-job | Stay armed on last-known state for a grace period (frames still analyzed); warn when grace lapses; disarm only on confirmed job end or extended silence. |
| Telegram down | Backoff retries; events persisted regardless — alerts delayed, never lost. |
| Inference errors | Per-frame failures logged + counted; sustained streak → degraded flag + one warning. |
| Unclean power cut | Spools and archive layout are crash-tolerant (write-then-rename); worst case loses the in-flight frame. |

## 9. Security and privacy

- All device/network specifics live in untracked files; tracked examples use
  RFC 5737/placeholder values. A pre-commit-style check (agent task) greps
  staged files for `.env`-named variables' values and obvious secret shapes.
- No inbound exposure: LAN-only API, no auth in PoC; if remote access is ever
  wanted it is fronted by existing homelab auth infra (out of scope).
- Model weights are fetched by script (URL + checksum), not committed —
  avoids both repo bloat and license-redistribution issues; licenses recorded
  in `models/README.md`.
- The shutdown endpoint's sudoers entry is constrained to exactly one command.

## 10. Testing strategy

TDD, AAA structure, ≥80 % coverage on `src/`. Zero hardware required for the
full suite.

- **Unit:** state-machine transitions (K-consecutive, cooldown, escalation),
  heuristics against fixture image sequences (real spaghetti/clean frames in
  `tests/fixtures/`), config parsing + interpolation + validation errors,
  secret redaction, spool/evict/drain logic, repositories against fakes,
  system-stats module with faked psutil/sysfs.
- **Integration:** aiohttp-based mock PrusaLink + mock camera servers driving
  the real daemon with `FakeInference`; Postgres via testcontainers; full
  lifecycle: arm → frames → confirmed failure → Telegram (mock API) →
  cooldown → disarm. Degraded-mode drills: kill the mock DB/camera mid-run.
- **E2E simulation:** `make simulate` replays a recorded failing-print frame
  sequence through the real pipeline with `OnnxInference` (CPU), asserting a
  notification fires and an archive is produced. Primary no-hardware
  regression gate.
- **On-hardware:** `sentinel doctor` — checks Hailo device, each camera, each
  printer connection (via its `PrinterClient`), DB, share writability,
  Telegram (dry-run message).
  Used during manual bring-up; not part of CI.

## 11. Repository layout and tooling

```
failure-detection-agent/
├── src/sentinel/          # api/ cameras/ config/ detection/ inference/
│                          # jobs/ notify/ storage/ system/ cli.py daemon.py
├── tests/                 # unit/ integration/ fixtures/
├── models/                # fetch scripts + checksums + licenses (no weights)
├── scripts/               # model conversion helpers, hef compile notes (x86)
├── deploy/
│   ├── homelab/           # docker-compose.yml (postgres), migration notes
│   └── pi/                # systemd unit, install.sh, sudoers snippet, mount notes
├── docs/                  # architecture.md setup-pi.md runbook.md specs/
├── config.example.yaml  .env.example  Makefile  pyproject.toml
```

- Python ≥3.11, `uv`-managed, `pyproject.toml` with `[hailo]` and `[dev]`
  extras. `ruff` (lint + format), `mypy` strict on `src/`, `pytest` +
  `pytest-asyncio` + coverage gate.
- Package/CLI working name `sentinel` (cosmetic; rename freely).
- CLI: `sentinel run` (foreground daemon), `sentinel migrate`,
  `sentinel doctor`, `sentinel simulate` (wraps the e2e sim).
- Files stay focused (<800 lines hard cap per repo rules); conventional
  commits (`feat:`/`fix:`/`docs:`/…), no AI attribution lines.

## 12. Evolution seams (designed, not built)

- **Printer protocols:** `PrinterClient` is the seam; the Klipper stub
  ships as a compilable placeholder, and OctoPrint/Marlin land as new
  implementations plus one `protocol` enum value — no daemon changes.
- **MQTT event bus:** `Notifier` + `EventRepository` are the seams; a future
  `MqttPublisher` moves persistence/notification to homelab workers.
- **RemoteInference:** a fourth `InferenceEngine` posting frames to any HTTP
  inference server (Triton, Roboflow, Obico ml_api, VLM experiments).
- **MinIO/S3:** alternate `StorageBackend`; handles are already opaque.
- **Generic Linux deployment:** already works via the `onnx` backend — only
  docs + a config change; no Pi/Hailo dependency outside the `[hailo]` extra.
- **Web UI** and **ML training pipeline:** companion specs in this directory.
