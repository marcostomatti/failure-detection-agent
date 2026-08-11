# Print Failure Detection Service — Implementation Plan

> **Runtime:** this plan is executed by a ralph loop (`ralph.sh`). Each
> iteration is a fresh agent session given exactly one unchecked task line
> from the checklist below, plus this whole file and `PROMPT.md`. Work ONLY
> the scoped task; read its matching `### Task N` section for full detail.
> The loop marks tasks done — do not edit the checklist.

**Goal:** A Python asyncio daemon for Raspberry Pi 5 + Hailo-8L that watches
Prusa print jobs via PrusaLink, detects failures (spaghetti model +
heuristics) on ESP32-CAM snapshots, notifies via Telegram, archives frames
for future training, and exposes a status/control API.

**Source of truth:** `docs/specs/2026-08-10-print-failure-detection-design.md`.
Read it before implementing. On any conflict between this plan and the spec,
the spec wins; note the conflict in `progress.txt`.

**Architecture:** modular monolith, every component behind a small interface
(spec §4–§5). Homelab sidecar = Postgres compose + mounted share only.

**Tech stack:** Python ≥3.11, uv, pyproject, httpx, pydantic v2, FastAPI +
uvicorn, asyncpg, onnxruntime, numpy, Pillow, psutil, pytest +
pytest-asyncio + testcontainers, ruff, mypy (strict on `src/`).

## Global Constraints

- TDD for every task: failing test first, then minimal implementation.
- `make check` (ruff + mypy + pytest) must pass before every commit.
- Coverage target ≥80% on `src/` (enforced from Task 20; keep it in mind
  from Task 1).
- Conventional commits (`feat:`/`fix:`/`docs:`/`chore:`); NO AI attribution.
- Files <800 lines; prefer many small modules (spec §11 layout is binding).
- No hardware at build time: everything must run with `fake`/`onnx`
  backends and mock servers. Never import `hailort` outside
  `src/sentinel/inference/hailo.py`, and that module must import lazily.
- Secrets: never committed, never logged, never returned by any endpoint
  except redacted (`***`). Examples use RFC 5737 addresses (192.0.2.x).
- Async everywhere in the daemon; blocking work (inference, image ops)
  wrapped in `asyncio.to_thread`.
- Immutability: frozen dataclasses / pydantic models for domain types.

## Task Checklist

- [ ] Task 1: Scaffold project tooling and package skeleton
- [ ] Task 2: Add core domain types
- [ ] Task 3: Add config loading with env interpolation and redaction
- [ ] Task 4: Add printer protocol clients and job watcher
- [ ] Task 5: Add camera snapshot source with health tracking
- [ ] Task 6: Add inference engine interface with onnx and fake backends
- [ ] Task 7: Add stall and early-layer heuristics
- [ ] Task 8: Add per-printer detection pipeline state machine
- [ ] Task 9: Add telegram notifier with auto-pause
- [ ] Task 10: Add filesystem storage backend and frame archiver
- [ ] Task 11: Add local spooling for events and frames
- [ ] Task 12: Add postgres event repository and migrations
- [ ] Task 13: Add status api with system stats and shutdown stub
- [ ] Task 14: Wire daemon orchestration and run command
- [ ] Task 15: Add model fetch scripts and hef compile docs
- [ ] Task 16: Add e2e failure simulation harness
- [ ] Task 17: Add doctor diagnostics command
- [ ] Task 18: Add pi and homelab deploy artifacts
- [ ] Task 19: Add single-file bootstrap generator
- [ ] Task 20: Add readme, architecture and runbook docs, final hygiene sweep

---

### Task 1: Scaffold project tooling and package skeleton

**Files:** create `pyproject.toml`, `Makefile`, `src/sentinel/__init__.py`
(`__version__ = "0.1.0"`), `src/sentinel/cli.py`, `tests/unit/test_cli.py`,
`tests/conftest.py` (empty for now); extend `.gitignore`.

**Produces:** installable package `sentinel` with console script
`sentinel = "sentinel.cli:main"`; `make` targets used by every later task:
`install` (uv sync --all-extras), `lint` (ruff check + ruff format --check),
`type` (mypy src), `test` (pytest -q), `check` (lint+type+test),
`coverage` (pytest --cov=src/sentinel --cov-fail-under=80).

Steps:
1. Failing test `test_cli_version_flag`: run `main(["--version"])` (argparse-
   based, returns int exit code, prints version) → capsys shows `0.1.0`,
   returns 0. Also `test_cli_unknown_command_exits_nonzero`.
2. Write `pyproject.toml`: project metadata, `requires-python = ">=3.11"`,
   runtime deps (httpx, pydantic>=2, fastapi, uvicorn, asyncpg, numpy,
   Pillow, psutil, PyYAML, onnxruntime), extras `dev` (pytest,
   pytest-asyncio, pytest-cov, testcontainers[postgres], ruff, mypy,
   types-PyYAML, aiohttp) and `hailo` (empty marker list + comment: hailort
   ships via apt on the Pi, extra exists to gate imports). Configure ruff
   (line-length 100, lint+format), mypy strict for `src`, pytest
   (`asyncio_mode = "auto"`, markers: `integration`). `cli.py`: argparse
   with subparser scaffold and `--version`.
3. `make check` green; ensure `.gitignore` covers: `.env`, `config.yaml`,
   `bootstrap.yaml`, `models/*.onnx`, `models/*.hef`, `*.sqlite`,
   `spool/`, `.venv/`, `__pycache__/`, `.coverage` (most already present —
   verify, don't duplicate; `.env.example` must stay un-ignored).
4. Commit: `chore: scaffold project tooling and package skeleton`.

### Task 2: Add core domain types

**Files:** create `src/sentinel/core/types.py`, `src/sentinel/core/__init__.py`,
`tests/unit/test_types.py`.

**Produces (exact, all frozen dataclasses / StrEnum — later tasks import these
names verbatim from `sentinel.core.types`):**
- `DetectionKind(StrEnum)`: `SPAGHETTI="spaghetti"`, `STALLED="stalled"`,
  `ADHESION_SUSPECT="adhesion_suspect"`, `SMOKE="smoke"`.
- `BBox(x: float, y: float, w: float, h: float)` — normalized 0..1.
- `Detection(kind: DetectionKind, confidence: float, bbox: BBox | None)`.
- `Frame(printer: str, camera: str, ts: datetime, jpeg: bytes, width: int,
  height: int)`.
- `JobState(StrEnum)`: `IDLE`, `PRINTING`, `PAUSED`, `FINISHED`, `CANCELED`,
  `UNKNOWN`.
- `JobInfo(printer: str, job_id: str | None, name: str | None,
  progress_pct: float | None, started_at: datetime | None, state: JobState)`.
- `JobEventKind(StrEnum)`: `STARTED`, `PROGRESS`, `FINISHED`, `CANCELED`,
  `UNREACHABLE`, `RECOVERED`.
- `JobEvent(kind: JobEventKind, job: JobInfo)`.
- `ModelInfo(name: str, version: str, backend: str)`.
- `FailureEvent(printer: str, camera: str, kind: DetectionKind,
  confidence: float, ts: datetime, job: JobInfo, frame_ref: str | None)`.

Steps: failing tests (immutability raises `FrozenInstanceError`; enum string
values match spec §7 kinds; `Detection` rejects nothing — plain data), minimal
implementation, `make check`, commit
`feat: add core domain types`.

### Task 3: Add config loading with env interpolation and redaction

**Files:** create `src/sentinel/config/loader.py`,
`src/sentinel/config/schema.py`, `config.example.yaml`, `.env.example`,
`tests/unit/test_config.py`.

**Consumes:** nothing. **Produces:**
- Pydantic models mirroring spec §6 exactly: `AppConfig` with `printers:
  list[PrinterConfig]`, `cameras: list[CameraConfig]`, `inference:
  InferenceConfig`, `detection: DetectionConfig`, `archive: ArchiveConfig`,
  `power: PowerConfig`, `api: ApiConfig`. `PrinterConfig`: `name`,
  `protocol: Literal["prusalink", "klipper"] = "prusalink"`, `host`,
  `api_key: SecretStr | None` (validated required when
  `protocol == "prusalink"`), `on_detection`. Secret-bearing fields typed
  `pydantic.SecretStr`.
- `load_config(path: Path, env: Mapping[str, str]) -> AppConfig` — reads
  YAML, interpolates `${VAR}` from `env` anywhere in string values via
  regex `\$\{([A-Z0-9_]+)\}`, raises `ConfigError` naming the variable and
  YAML path when missing; validates cross-references (every
  `camera.printer` names an existing printer; unique names).
- `redact(config: AppConfig) -> dict` — model dump with every `SecretStr`
  replaced by `"***"` (used later by `GET /config`).

Tests (write first): loads `config.example.yaml` given stub env; missing env
var raises with variable name in message; unknown printer reference raises;
`redact()` output contains `"***"` and never any stub secret value;
defaults applied (`detection.consecutive_frames == 3`,
`detection.cooldown_minutes == 15`, `archive.sample_interval_s == 30`,
`power.idle_shutdown_minutes is None`, `printer.protocol == "prusalink"`);
prusalink printer without api_key raises. `config.example.yaml` mirrors
spec §6 sketch with 192.0.2.x hosts; `.env.example` documents every
variable with a comment line each: `PRINTER_<NAME>_API_KEY`,
`TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `DATABASE_URL`, `ARCHIVE_ROOT`.
Commit: `feat: add config loading with env interpolation and redaction`.

### Task 4: Add printer protocol clients and job watcher

**Files:** create `src/sentinel/printers/base.py`,
`src/sentinel/printers/prusalink.py`, `src/sentinel/printers/klipper.py`,
`src/sentinel/jobs/watcher.py`, `tests/unit/test_printer_clients.py`,
`tests/unit/test_job_watcher.py`, `tests/fixtures/prusalink/*.json`
(status/job payload samples for: idle, printing, paused, finished).

**Consumes:** `JobInfo/JobState/JobEvent/JobEventKind` (Task 2), printer
config (Task 3). **Produces:**
- `PrinterClient(Protocol)` in `printers/base.py` — the ONLY surface the
  rest of the service may touch for printer communication: `async def
  get_status(self) -> JobInfo`, `async def pause_job(self, job_id: str) ->
  None`, `protocol: str` property. Plus `PrinterError(Exception)` and
  `ProtocolNotSupported(PrinterError)`.
- `create_printer_client(cfg: PrinterConfig, http: httpx.AsyncClient) ->
  PrinterClient` factory in `printers/base.py`, dispatching on
  `cfg.protocol` — the single place new firmwares get registered.
- `PrusaLinkClient(base_url: str, api_key: str, http: httpx.AsyncClient)`
  in `printers/prusalink.py` — raises `PrinterError` on non-2xx/network
  errors. Sends `X-Api-Key` header. Maps PrusaLink `printer.state` strings
  (`PRINTING→PRINTING`, `PAUSED→PAUSED`, `FINISHED→FINISHED`,
  `STOPPED→CANCELED`, anything else→`IDLE`; missing/err→`UNKNOWN`).
  Verify pause verb/path against the bundled PrusaLink OpenAPI docs online
  during implementation and pin it in a comment with the doc URL.
- `KlipperClient(base_url: str, http: httpx.AsyncClient)` in
  `printers/klipper.py` — STUB: constructible, `protocol == "klipper"`,
  both methods raise `ProtocolNotSupported("klipper support is a stub")`;
  docstring sketches the Moonraker endpoints
  (`/printer/objects/query`, `/printer/print/pause`) a future
  implementation uses. Do not implement further.
- `JobWatcher(clients: dict[str, PrinterClient], on_event:
  Callable[[JobEvent], Awaitable[None]], idle_interval_s: float = 10,
  active_interval_s: float = 5, grace_s: float = 120)` with `start()` /
  `async stop()`. Emits `STARTED` on IDLE→PRINTING, `PROGRESS` on progress
  change while printing, `FINISHED`/`CANCELED` on those transitions,
  `UNREACHABLE` after `grace_s` of consecutive failures during an active
  job (not instantly), `RECOVERED` on next success.

Tests: PrusaLink client against `httpx.MockTransport` fixtures (state
mapping table test, auth header, error raise); factory dispatch
(`prusalink`→PrusaLinkClient, `klipper`→KlipperClient, unknown value →
`ProtocolNotSupported`); Klipper stub methods raise; watcher with a
scripted fake client and an injected `sleep` capturing emitted event
sequences for: normal lifecycle, mid-job
unreachable→grace→UNREACHABLE→RECOVERED, cancel. No real sleeping in
tests. Commit: `feat: add printer protocol clients and job watcher`.

### Task 5: Add camera snapshot source with health tracking

**Files:** create `src/sentinel/cameras/source.py`,
`tests/unit/test_camera_source.py`.

**Consumes:** `Frame` (Task 2), `CameraConfig` (Task 3). **Produces:**
- `CameraSource(cfg: CameraConfig, printer: str, http: httpx.AsyncClient,
  on_frame: Callable[[Frame], Awaitable[None]], on_health:
  Callable[[CameraHealth], Awaitable[None]])` with `start()` /
  `async stop()`, polling `cfg.snapshot_url` every `cfg.interval_s` only
  between start/stop. Decodes JPEG dimensions via Pillow (in
  `asyncio.to_thread`); skips non-JPEG/empty responses (counted as failure).
- `CameraHealth(camera: str, healthy: bool, consecutive_failures: int,
  last_frame_ts: datetime | None)` frozen dataclass in the same module.
  Degraded after `FAILURE_THRESHOLD = 5` consecutive failures → one
  `on_health(healthy=False)` call; first success after that → one
  `on_health(healthy=True)`. No repeat spam either way.

Tests: aiohttp test server (or httpx MockTransport) serving a tiny valid
JPEG (generate with Pillow in-fixture); assert frames delivered with
correct metadata; failure streak → single degraded callback; recovery →
single healthy callback; stop() cancels cleanly (no pending tasks warning).
Commit: `feat: add camera snapshot source with health tracking`.

### Task 6: Add inference engine interface with onnx and fake backends

**Files:** create `src/sentinel/inference/base.py`,
`src/sentinel/inference/onnx.py`, `src/sentinel/inference/fake.py`,
`src/sentinel/inference/hailo.py` (stub), `src/sentinel/inference/yolo.py`,
`tests/unit/test_yolo_postprocess.py`, `tests/unit/test_fake_inference.py`.

**Consumes:** `Frame/Detection/BBox/DetectionKind/ModelInfo` (Task 2).
**Produces:**
- `InferenceEngine(Protocol)`: `def detect(self, frame: Frame) ->
  list[Detection]` (sync; callers thread-wrap) and `model_info: ModelInfo`.
- `create_engine(cfg: InferenceConfig) -> InferenceEngine` factory switching
  on `cfg.backend` (`hailo|onnx|fake`); `hailo` branch imports
  `sentinel.inference.hailo` lazily and raises `InferenceUnavailable` with
  an actionable message if `hailort` is missing.
- `yolo.py` pure functions (unit of ML correctness, fully testable without
  a model): `letterbox(img: np.ndarray, size: int) -> tuple[np.ndarray,
  float, tuple[int, int]]` (scale + padding offsets),
  `decode_yolov8(raw: np.ndarray, min_confidence: float) ->
  list[tuple[float, BBox]]` (expects the (1, C, N) YOLOv8 layout;
  normalizes boxes back through letterbox params),
  `nms(dets: list[tuple[float, BBox]], iou_threshold: float = 0.45) ->
  list[tuple[float, BBox]]`.
- `OnnxInference(model_path: Path, min_confidence: float, class_map:
  dict[int, DetectionKind])` composing those functions with an
  onnxruntime session; raises `InferenceUnavailable` if the file is absent.
- `FakeInference(script: Sequence[list[Detection]] = ())` — pops the next
  scripted result per call, then returns `[]`; records received frames in
  `.calls`.
- `hailo.py`: same class shape as onnx around HailoRT
  (`VDevice`/infer pipeline), guarded by the lazy import; body written but
  excluded from coverage (`# pragma: no cover — requires hardware`), with a
  docstring pointing to the Hailo RPi5 examples repo pattern it follows.

Tests: `nms` suppresses overlapping lower-confidence boxes (hand-built
arrays); `decode_yolov8` maps a crafted tensor to expected normalized
BBoxes; `letterbox` round-trips coordinates; factory returns Fake for
`fake`; factory raises `InferenceUnavailable` for `onnx` with missing file
and for `hailo` without hailort.
Commit: `feat: add inference engine interface with onnx and fake backends`.

### Task 7: Add stall and early-layer heuristics

**Files:** create `src/sentinel/detection/heuristics.py`,
`tests/unit/test_heuristics.py`, `tests/fixtures/frames.py` (synthetic frame
generator helpers using Pillow: `moving_blob_sequence(n)`,
`static_sequence(n)` returning JPEG bytes lists).

**Consumes:** `Frame/Detection/DetectionKind/BBox` (Task 2),
`DetectionConfig` (Task 3). **Produces:**
- `StallDetector(stall_frames: int, diff_threshold: float = 2.0)` with
  `def observe(self, frame: Frame) -> Detection | None` — grayscale
  mean-absolute-pixel-diff vs previous frame (numpy, downscaled to 160px
  wide first); returns `Detection(STALLED, confidence=1.0, bbox=None)` once
  `stall_frames` consecutive diffs fall below `diff_threshold`, then resets;
  `reset()` clears state (called on disarm).
- `classify_adhesion(det: Detection, progress_pct: float | None,
  early_layer_pct: float) -> Detection` — if `det.kind is SPAGHETTI`,
  progress is known and `< early_layer_pct`, and `det.bbox` sits in the
  lower image third (`bbox.y + bbox.h > 0.66`), returns a copy with
  `kind=ADHESION_SUSPECT`; otherwise returns `det` unchanged.

Tests: static sequence triggers stall exactly at frame `stall_frames`, not
before; moving sequence never triggers; reset clears the streak; adhesion
reclassifies only when all three conditions hold (parametrized truth table).
Commit: `feat: add stall and early-layer heuristics`.

### Task 8: Add per-printer detection pipeline state machine

**Files:** create `src/sentinel/detection/pipeline.py`,
`tests/unit/test_pipeline.py`.

**Consumes:** Tasks 2, 6, 7 types; `DetectionConfig` (Task 3). **Produces:**
- `PipelineState(StrEnum)`: `DISARMED`, `ARMED`, `SUSPECT`,
  `FAILURE_NOTIFIED`.
- `PipelineSinks` (frozen dataclass of callbacks, all
  `Callable[..., Awaitable[None]]`): `on_failure(event: FailureEvent,
  frame: Frame)`, `on_suspect(frame: Frame, dets: list[Detection])`,
  `on_sample(frame: Frame, dets: list[Detection])`,
  `on_inference_health(printer: str, healthy: bool)`.
- `DetectionPipeline(printer: str, engine: InferenceEngine, cfg:
  DetectionConfig, sinks: PipelineSinks, clock: Callable[[], float] =
  time.monotonic)`:
  - `def arm(self, job: JobInfo)` / `def disarm(self)` (resets all state
    incl. StallDetector and per-camera streaks).
  - `def update_job(self, job: JobInfo)` (progress for adhesion logic).
  - `async def handle_frame(self, frame: Frame)`: no-op when DISARMED;
    runs `engine.detect` via `asyncio.to_thread`; feeds StallDetector;
    applies `classify_adhesion`; maintains **per-camera** consecutive
    counters of positives (`confidence >= cfg.min_confidence`); emits
    `on_suspect` on first positive; confirmed failure when one camera
    reaches `cfg.consecutive_frames` → build `FailureEvent` (confidence =
    max over streak, `frame_ref=None` — archiver fills it) → `on_failure`
    → state `FAILURE_NOTIFIED` + cooldown timestamp; during cooldown
    (`cfg.cooldown_minutes`) further confirmations are suppressed; after
    cooldown a re-confirmation emits again (escalation text is the
    notifier's concern, pipeline just re-emits). A clean frame resets that
    camera's streak. `ADHESION_SUSPECT` and `STALLED` detections follow
    the same streak rules; every processed frame is offered to `on_sample`
    (archiver decides sampling).

Tests (the core of the PoC — be thorough; fake engine scripts, fake clock):
K−1 positives then clean frame → no failure; K consecutive → exactly one
`on_failure` with max confidence; interleaved cameras don't share streaks;
cooldown suppresses then re-emits after expiry; disarm mid-streak resets;
DISARMED drops frames without engine calls; stall detection surfaces as
STALLED failure via same K logic (stall detector already debounces, use
`consecutive_frames=1` path: STALLED bypasses K with a single confirmed
detection — implement as `kind==STALLED → immediate confirm` and test it);
`on_suspect` fires once per streak start, not per frame. Engine exceptions
(spec §8): caught per frame, logged, counted; after
`INFERENCE_ERROR_STREAK = 10` consecutive errors emit
`on_inference_health(printer, False)` once; next success emits
`(printer, True)` once and resets — tested both ways.
Commit: `feat: add per-printer detection pipeline state machine`.

### Task 9: Add telegram notifier with auto-pause

**Files:** create `src/sentinel/notify/base.py`,
`src/sentinel/notify/telegram.py`, `src/sentinel/notify/autopause.py`,
`tests/unit/test_telegram.py`, `tests/unit/test_autopause.py`.

**Consumes:** `FailureEvent` (Task 2), `PrinterClient.pause_job` (Task 4),
printer config (Task 3). **Produces:**
- `Notifier(Protocol)`: `async def notify_failure(self, event: FailureEvent,
  image_jpeg: bytes) -> None`, `async def notify_text(self, text: str,
  level: Literal["warning", "recovery", "system"]) -> None`.
- `TelegramNotifier(token: SecretStr, chat_id: str, http:
  httpx.AsyncClient, max_retries: int = 5)` — `sendPhoto` multipart with
  caption `"[printer] kind confidence% — job name (ts)"`, `sendMessage` for
  text; exponential backoff (0.5s base, jitter, injectable sleep) on
  network/5xx/429 honoring `retry_after`; raises `NotifyError` only after
  retries exhausted (caller logs, event already persisted). Token never
  appears in logs or exception messages (assert in test).
- `AutoPauser(clients: dict[str, PrinterClient], cfg_by_printer:
  dict[str, OnDetectionConfig], notifier: Notifier)` —
  `async def maybe_pause(self, event: FailureEvent) -> None`: when the
  printer's `auto_pause` is true, kind is not `ADHESION_SUSPECT`, and
  `event.confidence >= auto_pause_min_confidence`, calls `pause_job` and
  sends a follow-up `notify_text` reporting pause success or failure
  (`ProtocolNotSupported` reported as failure, never raised upward).

Tests: MockTransport asserting URL/token placement, multipart photo field,
caption content; 429-with-retry_after then success; retries exhausted →
`NotifyError` whose message excludes the token; autopause truth table
(flag off / below threshold / adhesion kind → no pause; eligible → pause +
follow-up; pause API error → follow-up reports failure, no raise).
Commit: `feat: add telegram notifier with auto-pause`.

### Task 10: Add filesystem storage backend and frame archiver

**Files:** create `src/sentinel/storage/base.py`,
`src/sentinel/storage/filesystem.py`, `src/sentinel/storage/archiver.py`,
`tests/unit/test_filesystem_storage.py`, `tests/unit/test_archiver.py`.

**Consumes:** Tasks 2–3 types. **Produces:**
- `StorageBackend(Protocol)`: `def save(self, relpath: str, data: bytes) ->
  str` (returns opaque ref), `def save_json(self, relpath: str, obj:
  Mapping) -> str`, `def free_bytes(self) -> int | None`. Sync (thread-
  wrapped by callers).
- `FilesystemStorageBackend(root: Path)` — write-to-temp-then-`os.rename`
  in the destination directory (crash tolerance, spec §8); creates parent
  dirs; ref = path relative to root.
- `FrameArchiver(storage: StorageBackend, cfg: ArchiveConfig, model:
  ModelInfo, clock=time.monotonic)` implementing spec §5.6 exactly:
  `async def on_sample(self, frame, dets)` — writes at most one frame per
  camera per `cfg.sample_interval_s` to
  `{printer}/{YYYY-MM-DD}/{job_id}/frames/{camera}_{ts}.jpg` + sidecar;
  `async def on_trigger(self, frame, dets) -> str` — always writes under
  `triggers/`, returns the ref (pipeline's `FailureEvent.frame_ref`);
  `def start_job(self, job: JobInfo)` / `async def end_job(self, job:
  JobInfo, end_state: str)` — the latter writes `job.json` summary
  (printer, job_id, name, started_at, ended_at, end_state, model, counts
  of samples/triggers written). Sidecar dict matches spec §5.6 schema
  verbatim with `schema_version: 1`.

Tests: tmp_path backend round-trip + rename atomicity (no partial file on
simulated failure between temp write and rename — patch `os.rename` to
raise, assert no destination file); sampling throttle honors interval via
fake clock; trigger frames always written; sidecar contains every spec
field; job.json counts correct.
Commit: `feat: add filesystem storage backend and frame archiver`.

### Task 11: Add local spooling for events and frames

**Files:** create `src/sentinel/storage/spool.py`,
`tests/unit/test_spool.py`.

**Consumes:** `StorageBackend` (Task 10). **Produces:**
- `FrameSpool(dir: Path, cap_mb: int)` — used when the archive backend
  raises: `def put(self, relpath: str, data: bytes, kind:
  Literal["sample", "trigger"]) -> None` stores under
  `dir/{kind}/{flattened relpath}`; when over cap, evicts oldest samples
  first, triggers only when no samples remain (spec §8);
  `def drain(self, storage: StorageBackend) -> int` replays spooled files
  into the backend (returns count), removing them on success, stopping at
  first failure.
- `SpoolingStorage(primary: StorageBackend, spool: FrameSpool)` — a
  `StorageBackend` that falls back to spooling on primary failure and
  exposes `def degraded(self) -> bool` plus `def drain(self) -> int`.
- `EventSpool(path: Path)` — SQLite (stdlib `sqlite3`, WAL mode) queue of
  JSON payloads: `put(kind: str, payload: dict)`, `drain(handler:
  Callable[[str, dict], None]) -> int` (delete-on-success, stop on first
  handler exception). Used by Task 12's repository wrapper.

Tests: eviction order (fill with samples+triggers over cap → samples gone
oldest-first, triggers retained); drain replays then empties; SpoolingStorage
flips degraded on failure and back after successful drain; EventSpool
survives reopen (data persisted), drains in insertion order.
Commit: `feat: add local spooling for events and frames`.

### Task 12: Add postgres event repository and migrations

**Files:** create `src/sentinel/storage/repository.py`,
`src/sentinel/storage/migrations/0001_initial.sql`,
`src/sentinel/storage/migrate.py`, `tests/integration/test_repository.py`;
modify `src/sentinel/cli.py` (add `migrate` subcommand calling
`migrate.run(database_url)`).

**Consumes:** Tasks 2, 11. **Produces:**
- `0001_initial.sql`: spec §7 schema verbatim (`jobs`, `detections`,
  `events` + indexes on `jobs(printer, started_at)`,
  `detections(job_id, ts)`, `events(ts)`), plus `schema_migrations(version
  int primary key, applied_at timestamptz)`.
- `migrate.run(database_url: str) -> list[int]` — applies pending
  `NNNN_*.sql` files in order inside transactions; idempotent.
- `EventRepository(Protocol)`: `async def record_job_start(self, job:
  JobInfo, model: ModelInfo) -> int`; `async def record_job_end(self,
  job_row_id: int, end_state: str) -> None`; `async def record_detection(
  self, job_row_id: int, event: FailureEvent, consecutive: int, notified:
  bool) -> None`; `async def record_event(self, level: str, kind: str,
  printer: str | None, payload: dict, job_row_id: int | None = None) ->
  None`.
- `PostgresEventRepository(pool: asyncpg.Pool)` implementing it, and
  `SpooledEventRepository(inner: PostgresEventRepository | None, spool:
  EventSpool)` — on any asyncpg/connection error, spools the call
  (kind = method name, payload = JSON-serialized args) and sets
  `degraded=True`; `async def drain(self) -> int` replays through the
  inner repo. Job-row-id linkage across a spooled gap is best-effort:
  spooled detections/events carry the printer+job_id instead and the drain
  resolves the row id by lookup, inserting a placeholder job row if absent.

Tests: `@pytest.mark.integration` with testcontainers Postgres (module-
scoped fixture; `pytest.skip` cleanly when Docker unavailable): migrate
twice → second run applies nothing; full record/read-back of each method
(read via plain asyncpg queries); spooled repo with a dead DSN spools, then
drains into a live container and rows appear. Unit-testable parts (SQL file
ordering, arg serialization) covered without Docker in the same file.
Commit: `feat: add postgres event repository and migrations`.

### Task 13: Add status api with system stats and shutdown stub

**Files:** create `src/sentinel/system/stats.py`, `src/sentinel/api/app.py`,
`tests/unit/test_system_stats.py`, `tests/unit/test_api.py`.

**Consumes:** Tasks 2–3; consumes a `StatusProvider` it defines. **Produces:**
- `SystemStatsSnapshot` (frozen): `cpu_percent: float`, `load_avg:
  tuple[float, float, float]`, `mem_total_mb: int`, `mem_available_mb:
  int`, `process_rss_mb: int`, `spool_used_mb: float`, `archive_free_gb:
  float | None`, `soc_temp_c: float | None`, `hailo_temp_c: float | None`,
  `throttled: bool | None`.
- `SystemStats(spool_dir: Path, archive_root: Path | None, cache_s: float
  = 5.0)` with `def snapshot(self) -> SystemStatsSnapshot` — psutil for
  cpu/mem/rss/load; spool dir walk for usage; `shutil.disk_usage` on
  archive root; `/sys/class/thermal/thermal_zone0/temp` and `vcgencmd
  get_throttled` and HailoRT temperature each wrapped in try/except →
  `None` when unavailable; result cached `cache_s` seconds via
  monotonic clock. (All probe call points injectable for tests.)
- `StatusProvider(Protocol)` (defined in `api/app.py`): `def status(self)
  -> dict`, `def effective_config(self) -> dict` (pre-redacted),
  `async def arm(self, printer: str) -> bool`, `async def disarm(self,
  printer: str) -> bool`, `async def shutdown(self) -> None`.
- `create_app(provider: StatusProvider, stats: SystemStats) -> FastAPI`
  with routes exactly: `GET /health` → `{"status": "ok"}`; `GET /status`
  → `{"service": ..., "system": <snapshot asdict>, "printers": [...]}`
  (service/printers come from `provider.status()`); `GET /config` →
  `provider.effective_config()`; `POST /control/arm/{printer}` and
  `/control/disarm/{printer}` → 404 when provider returns False;
  `POST /system/shutdown` → 202 `{"status": "shutting-down"}` then invokes
  `provider.shutdown()` as a background task.

Tests: stats snapshot with faked probes incl. all-None Pi-specifics;
caching (two calls within window hit probes once — count invocations);
FastAPI TestClient per route; `/config` body never contains a known stub
secret string; unknown printer → 404; shutdown returns 202 and provider
spy was awaited. Commit:
`feat: add status api with system stats and shutdown stub`.

### Task 14: Wire daemon orchestration and run command

**Files:** create `src/sentinel/daemon.py`, `src/sentinel/wiring.py`;
modify `src/sentinel/cli.py` (add `run --config PATH` subcommand);
create `tests/integration/test_daemon_lifecycle.py`.

**Consumes:** every prior task. **Produces:**
- `wiring.build(cfg: AppConfig, *, overrides: Overrides | None) -> Daemon`
  — pure construction: printer clients (via `create_printer_client`),
  engines, per-printer pipelines, watcher, cameras,
  notifier, archiver (wrapped in `SpoolingStorage`), repository (wrapped
  in `SpooledEventRepository`), stats, API app. `Overrides` (frozen
  dataclass, all optional) lets tests/simulator inject fake engine,
  notifier transport, repositories, clock — the daemon itself has no
  test-only branches.
- `Daemon` with `async def run(self) -> None` (starts watcher + uvicorn
  server + drain loops; runs until `request_shutdown()` — SIGTERM/SIGINT
  handlers installed) and the glue: on `STARTED` → `repo.record_job_start`,
  `archiver.start_job`, `pipeline.arm`, start that printer's cameras; on
  `PROGRESS` → `pipeline.update_job(job)`; on frame →
  `pipeline.handle_frame`; pipeline sinks → archiver sample/trigger
  (`on_failure` glue calls `archiver.on_trigger` first, then
  `dataclasses.replace(event, frame_ref=ref)` before
  `repo.record_detection`, `notifier.notify_failure`,
  `autopauser.maybe_pause`); `on_inference_health` →
  `notifier.notify_text` + `repo.record_event`; on `FINISHED/CANCELED` →
  disarm, stop cameras,
  `archiver.end_job`, `repo.record_job_end`; camera/watcher health events
  → `notifier.notify_text` + `repo.record_event` (warning/recovery, one
  each per episode); spool drains retried every 60s while degraded; idle
  auto-shutdown: when `power.idle_shutdown_minutes` is set and no printer
  armed for that long (injectable clock) → same graceful path as
  `provider.shutdown()`: stop components, best-effort `drain()` with 10s
  deadline, then invoke the configured shutdown command (default
  `["sudo", "-n", "/sbin/shutdown", "-h", "now"]`, injectable; NOT invoked
  when running via `sentinel run --no-poweroff`, the dev default is
  poweroff enabled only under systemd — flag plumbed from cli).
- `cli.py run`: loads `.env` (only if present) into env, `load_config`,
  `wiring.build`, `asyncio.run(daemon.run())`.

Integration test (the big one, no Docker needed): spin mock PrusaLink +
mock camera aiohttp servers on ephemeral ports, tmp archive root, in-memory
repos (SpooledEventRepository over EventSpool with inner=None), FakeInference
scripted to return a spaghetti detection K times, mock Telegram transport;
drive: job start → frames → assert exactly one failure notification, a
trigger file with sidecar exists, detection recorded in spool, disarm on
finish; then a second scenario: archive root made read-only → frames land
in the frame spool and `/status` (via TestClient against the built app)
shows the degraded flag. Commit:
`feat: wire daemon orchestration and run command`.

### Task 15: Add model fetch scripts and hef compile docs

**Files:** create `models/README.md`, `scripts/fetch_models.py`,
`scripts/hef-compile.md`; modify `Makefile` (`fetch-models` target),
`config.example.yaml` (real default `model_path`), create
`tests/unit/test_fetch_models.py`.

**Consumes:** network research. **Produces:** a pinned, license-verified
spaghetti model the `onnx` backend can load, and the path to a `.hef`.

Steps:
1. Research (web) open spaghetti-detection models in this priority order:
   a) an existing community model already compiled/compilable for Hailo-8L;
   b) a YOLOv8-family model with published weights and a clear license
   (check Roboflow Universe / HuggingFace / GitHub); c) Obico's server
   model (AGPL — acceptable to *fetch*, incompatible weights are never
   committed). Record in `models/README.md`: chosen model, source URL,
   license, class list, input size, and the mapping into
   `class_map: dict[int, DetectionKind]` for Task 6's factory. While
   researching, note (README only, no implementation) whether an open
   YOLO smoke model exists that would drop into the same pipeline —
   spec §5.4 marks smoke strictly optional and it must not grow this task.
2. `scripts/fetch_models.py` (stdlib only): downloads pinned URL(s) to
   `models/`, verifies pinned SHA-256, `--check` mode exits 0/1 without
   downloading. Unit tests mock urllib: checksum mismatch deletes file and
   exits 1; existing valid file skips download.
3. `scripts/hef-compile.md`: exact, copy-pasteable x86 steps — pinned
   `hailo_ai_sw_suite` Docker image tag, ONNX→HAR→HEF commands for
   Hailo-8L with the model's input size, and where to place the output
   (`models/<name>.hef`). If research found a prebuilt `.hef`, document
   both the download and the compile path.
4. If (and only if) the chosen `.onnx` is small and license-permitted for
   CI-style use, wire an optional pytest fixture that loads it when present
   (`tests/unit/test_onnx_smoke.py`, skipped when file absent) asserting
   `OnnxInference.detect` returns a list on a synthetic frame.
5. `make check`; commit: `feat: add model fetch scripts and hef compile docs`.

### Task 16: Add e2e failure simulation harness

**Files:** create `src/sentinel/simulate.py`, `tests/fixtures/sim/` (frame
sequence generator, reusing Task 7's synthetic generators to build a
"printing then spaghetti" JPEG sequence), `tests/e2e/test_simulate.py`;
modify `src/sentinel/cli.py` (add `simulate` subcommand), `Makefile`
(`simulate` target).

**Consumes:** Tasks 6, 14, 15. **Produces:**
- `simulate.run(config_path: Path | None, frames_dir: Path, backend:
  str = "auto") -> SimReport` — builds a Daemon via `wiring.build` with
  Overrides: scripted PrusaLink fake (one job lifecycle), camera source
  replaced by a replayer feeding `frames_dir` JPEGs in filename order at
  full speed, Telegram transport captured in-memory, temp archive root.
  `backend="auto"`: use `onnx` if `models/*.onnx` present else `fake` with
  a scripted detection on the frames whose filenames contain `_fail`
  (naming contract of the fixture generator). `SimReport` (frozen):
  `frames_processed: int`, `failures_notified: int`, `trigger_refs:
  list[str]`, `backend_used: str`, `wall_time_s: float`.
- CLI `sentinel simulate --frames DIR [--backend auto|onnx|fake]` printing
  the report as JSON, exit 1 when `failures_notified == 0`.

Test: run the simulator on the generated fixture sequence with `fake`
backend → report shows ≥1 failure, ≥1 trigger ref, exit contract honored;
`make simulate` wraps the CLI on the bundled fixture dir. This target is
the no-hardware regression gate — it must stay green from here on.
Commit: `feat: add e2e failure simulation harness`.

### Task 17: Add doctor diagnostics command

**Files:** create `src/sentinel/doctor.py`, `tests/unit/test_doctor.py`;
modify `src/sentinel/cli.py` (add `doctor --config PATH`).

**Consumes:** Tasks 3–6, 9, 10, 12. **Produces:**
- `doctor.run(cfg: AppConfig, env: Mapping[str, str], probes: Probes) ->
  list[CheckResult]` where `CheckResult(name: str, ok: bool, detail: str)`
  and `Probes` (frozen dataclass of injectable async callables with real
  defaults): hailo device present (via lazy hailort, "skipped" detail when
  backend≠hailo), each camera snapshot fetch, each printer status probe
  via its `PrinterClient` (stub protocols like klipper report "skipped"
  with the not-implemented detail, not failed),
  DB connect+select 1, archive root writable (temp file), Telegram
  `getMe` dry-run. CLI prints a ✓/✗ table, exit 1 if any failed (skipped
  ≠ failed).

Tests: fake probes produce mixed results → correct table, exit code, and
"skipped" handling; secrets absent from all `detail` strings.
Commit: `feat: add doctor diagnostics command`.

### Task 18: Add pi and homelab deploy artifacts

**Files:** create `deploy/pi/sentinel.service`, `deploy/pi/install.sh`,
`deploy/pi/sudoers-sentinel`, `deploy/pi/README.md`,
`deploy/homelab/docker-compose.yml`, `deploy/homelab/.env.example`,
`deploy/homelab/README.md`, `tests/unit/test_deploy_artifacts.py`.

**Consumes:** Tasks 12, 14. **Produces:**
- `sentinel.service`: systemd unit — `ExecStart=<uv-run sentinel run
  --config /etc/sentinel/config.yaml>`, `EnvironmentFile=/etc/sentinel/.env`,
  `Restart=on-failure`, `After=network-online.target`, hardening basics
  (`NoNewPrivileges=no` documented why: sudo shutdown; `ProtectSystem=full`,
  writable spool path listed in `ReadWritePaths`).
- `install.sh` (idempotent, `set -euo pipefail`): creates service user,
  `/etc/sentinel/`, copies unit + sudoers (`visudo -cf` validated),
  `systemctl daemon-reload`. No hostnames/IPs anywhere.
- `sudoers-sentinel`: exactly one line permitting the service user
  `NOPASSWD: /sbin/shutdown`.
- `docker-compose.yml`: postgres:16 with env-file credentials, named
  volume, healthcheck, LAN-only port binding via `${BIND_ADDR}` variable
  defaulting to 127.0.0.1 in the example env.
- Tests: shell scripts pass `bash -n`; unit file parses (assert required
  keys present by simple INI read); compose parses via `yaml.safe_load`
  and contains no non-placeholder addresses (regex guard).
Commit: `feat: add pi and homelab deploy artifacts`.

### Task 19: Add single-file bootstrap generator

**Files:** create `src/sentinel/bootstrap.py`, `tests/unit/test_bootstrap.py`;
modify `src/sentinel/cli.py` (add `bootstrap` subcommand), `Makefile`
(`bootstrap` target).

**Consumes:** config schema + `load_config` (Task 3). **Produces:** the
clone-and-run onboarding path: one filled file → all runtime files.

- `bootstrap.example.yaml` (repo root, already committed) is the authoring
  contract — treat it as the format spec; extend only backward-compatibly.
- `load_bootstrap(path: Path) -> BootstrapConfig` — pydantic model
  mirroring the example; unknown top-level keys rejected with an error
  naming the key; extra config sections (e.g. `detection`) accepted as
  passthrough `dict` fields.
- `render(cfg: BootstrapConfig) -> RenderedFiles` (frozen dataclass:
  `config_yaml: str`, `dotenv: str`, `homelab_env: str | None`). Mapping:
  each printer's `api_key` becomes `${PRINTER_<NAME-UPPERCASED>_API_KEY}`
  in config_yaml with the value in dotenv (printers without an api_key,
  e.g. klipper, emit no env ref); each printer's `protocol` passes through; `telegram.*` →
  `TELEGRAM_BOT_TOKEN`/`TELEGRAM_CHAT_ID`; `database.url` →
  `DATABASE_URL`; `archive.root` → `${ARCHIVE_ROOT}` + `ARCHIVE_ROOT`;
  `homelab.*` → `POSTGRES_PASSWORD`/`BIND_ADDR` in homelab_env;
  passthrough sections emitted verbatim into config_yaml.
- CLI `sentinel bootstrap [--file bootstrap.yaml] [--check] [--force]`:
  writes `config.yaml`, `.env`, `deploy/homelab/.env`; refuses to
  overwrite existing files without `--force` (lists which ones);
  `--check` validates and lists what WOULD be written, without writing
  and without ever printing a secret value.
- Round-trip is the correctness bar (test it): rendered `config_yaml` +
  env parsed from `dotenv` must pass Task 3's `load_config` validation.

Tests: golden render from `bootstrap.example.yaml` (round-trips through
`load_config`; env var names match the mapping above); unknown top-level
key raises naming it; refuse-overwrite without `--force`; `--check` and
error output never contain any secret value present in the input file.
If a real `bootstrap.yaml` exists in the worktree, additionally run
`sentinel bootstrap --check --file bootstrap.yaml` via subprocess at the
end and note pass/fail (never its contents) in `progress.txt`.
Commit: `feat: add single-file bootstrap generator`.

### Task 20: Add readme, architecture and runbook docs, final hygiene sweep

**Files:** modify `README.md` (a seed version already exists — EXTEND it,
never discard its "How to install" and "Troubleshooting" sections), create
`docs/architecture.md`, `docs/runbook.md`, `scripts/check_no_secrets.py`;
modify `Makefile` (`secrets-check` target, included in `check`),
`pyproject.toml` (coverage `fail_under = 80` made blocking in `make check`
via the `coverage` target).

**Consumes:** everything. Steps:
1. `scripts/check_no_secrets.py` (+ unit test): scans tracked files for
   real-looking secrets: telegram token shape (`\d{8,10}:[A-Za-z0-9_-]{30,}`),
   `postgres://` URLs with non-placeholder passwords, RFC-1918 addresses
   outside `docs/PREREQUISITES.md`, `PRINTER_.*=[^\s]` with non-empty
   value in tracked env files. Exit 1 with file:line on hit. Wire into
   `make check`.
2. `README.md`: extend the seed with what/why (PoC framing + success
   criteria from spec §1), quickstart (dev machine: uv sync → make check
   → make simulate), a complete "Running the service" how-to-run section
   (replace the seed's *(planned)* markers: every CLI subcommand with real
   usage and flags — including `sentinel bootstrap` as the recommended
   first-run step — systemd start/stop/logs, where `/status` lives),
   config/env reference table, generic-Linux note (`onnx` backend, no Pi
   required), honest status section (what detection is proven vs
   best-effort). Keep the existing install + troubleshooting content
   intact, updating it only where implementation made it stale.
3. `docs/architecture.md`: spec §4 diagram + component table with file
   paths; `docs/runbook.md`: operate/observe (status fields incl. system
   stats and what "throttled" means), degraded-mode meanings + recovery,
   spool locations, log locations, how to safely stop mid-print.
4. Sweep: run `make coverage` — add tests until ≥80% on `src/sentinel`
   (exclude `inference/hailo.py` via pragma, already done in Task 6);
   `ruff`/`mypy` zero findings; grep the repo for `TODO|FIXME|XXX` and
   resolve or convert to tracked notes in README's status section; verify
   every spec §1 success criterion maps to a working command and list that
   mapping at the bottom of README.
5. Commit: `docs: add readme, architecture and runbook docs; enforce
   coverage and secret checks`.
