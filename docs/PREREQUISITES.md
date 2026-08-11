# Manual Prerequisites

Steps the operator performs by hand. **None of this is agent work — the ralph
loop must never act on this file.** The loop's tasks live in `PLAN.md`.

Legend: **[before-loop]** needed before running the coding loop.
**[before-hardware]** needed before on-device validation, after the loop has
produced the code. Order within each group matters only where noted.

> **Single point of configuration:** copy `bootstrap.example.yaml` →
> `bootstrap.yaml` (untracked) now, and fill it in incrementally as you
> complete the steps below — printer keys, camera URLs, Telegram token, DB
> credentials, archive path all live there. The loop never needs these
> values (it builds and tests against mocks), so nothing here forces a
> pause: provision whenever convenient, and once the loop delivers the
> service, `sentinel bootstrap` generates `config.yaml`, `.env`, and
> `deploy/homelab/.env` from that one file in a single step.

## A. Development machine (runs the ralph loop)

1. **[before-loop]** Python ≥3.11 and [`uv`](https://docs.astral.sh/uv/)
   installed and on `PATH` (`uv --version`).
2. **[before-loop]** Docker running (integration tests use testcontainers for
   Postgres; they self-skip if Docker is absent, but coverage of the
   repository layer then drops).
3. **[before-loop]** Internet access for the loop (package installs, model
   research/fetch in Task 15).
4. **[before-loop]** Git remote configured for the public GitHub repo;
   confirm `git push` works. Double-check no untracked local `.env` or
   `config.yaml` ever gets staged (the loop is also instructed to guard this).

## B. Raspberry Pi bring-up

5. **[before-hardware]** Flash Raspberry Pi OS **Trixie 64-bit (Lite)**
   (current release; Hailo AI Kit is fully supported on it since the
   late-2025 software updates — Bookworm also works if a device is already
   on it) to NVMe/SD, boot the Pi 5, create the service user, enable SSH,
   then `sudo apt update && sudo apt full-upgrade`.
6. **[before-hardware]** Install kernel headers first
   (`sudo apt install linux-headers-rpi-2712` — the Hailo PCIe driver
   builds via DKMS and silently skips the build without them), then the
   Hailo stack: `sudo apt install hailo-all`; enable PCIe Gen 3
   (`sudo raspi-config` → Advanced → PCIe Speed, or
   `dtparam=pciex1_gen=3` in `/boot/firmware/config.txt`), reboot.
   **Validate:** `hailortcli fw-control identify` reports a Hailo-8L device.
   This validates the AI Kit end-to-end before any code lands on the
   device. If `identify` prints nothing at all, see the Troubleshooting
   section in the [README](../README.md).
7. **[before-hardware]** Install Python ≥3.11 + `uv` on the Pi; clone the
   repo.

## C. Printers and cameras

8. **[before-hardware]** Enable PrusaLink on each printer (printer menu →
   Network → PrusaLink) and record per printer in `bootstrap.yaml`: LAN
   address + API key.
   **Validate** from the Pi:
   `curl -H "X-Api-Key: <key>" http://<printer-address>/api/v1/status`
   returns JSON.
9. **[before-hardware]** For each ESP32-CAM: confirm it is powered, on the
   LAN, and pushing to Prusa Connect as today. Open the camera firmware's
   local web UI and identify the **snapshot URL** (the endpoint serving the
   most recent JPEG — name it exactly as the firmware exposes it; if unsure,
   watch the browser dev-tools network tab while the UI refreshes the
   preview). Record one URL per camera in `bootstrap.yaml`
   (`cameras[].snapshot_url`). **Validate:** `curl -o /tmp/f.jpg <url>`
   produces a valid JPEG twice in a row.
10. **[before-hardware]** Set each camera's capture interval (firmware
    setting) at or faster than the cadence you want the service to consume.

## D. Homelab services

11. **[before-hardware]** Start Postgres from `deploy/homelab/docker-compose.yml`
    on a homelab server (after Task 18 produces it; `sentinel bootstrap`
    renders its `.env` from `bootstrap.yaml`'s `homelab:` section). Record
    the DSN in `bootstrap.yaml` (`database.url`). Provisioning the DB
    earlier by hand also works — any reachable Postgres 15+ with a
    database/user for the service is fine.
12. **[before-hardware]** Export an NFS or SMB share from the file-storage
    box for frame archives; mount it on the Pi via `/etc/fstab` (with
    `nofail` and network-online dependency so boot never hangs on it).
    The mount point becomes `ARCHIVE_ROOT` in the Pi's `.env`.
    **Validate:** write+delete a file from the Pi as the service user.

## E. Telegram

13. **[before-hardware]** Create a bot with @BotFather → token. Send the bot
    a message, then get your chat id (e.g. from
    `https://api.telegram.org/bot<TOKEN>/getUpdates`). Both go into
    `bootstrap.yaml` (`telegram.bot_token`, `telegram.chat_id`).

## F. Model artifacts

14. **[before-hardware]** After Task 15 lands: run the model fetch script
    (`make fetch-models`) on the Pi (downloads the `.onnx` and, when
    available, a prebuilt `.hef`; verifies checksums; records licenses).
15. **[before-hardware, only if no prebuilt `.hef` exists]** Compile the
    `.hef` on any x86-64 Linux box using Hailo's Dataflow Compiler
    (x86-only toolchain; free Hailo developer-zone account required).
    Follow `scripts/hef-compile.md` (produced by Task 15) — it pins the
    container image and exact commands. Copy the resulting `.hef` into
    `models/` on the Pi. Skip entirely if you start with the `onnx` backend.

## G. Service install on the Pi

16. **[before-hardware]** Copy your filled `bootstrap.yaml` to the Pi and
    run `sentinel bootstrap` — it generates `config.yaml`, `.env`, and
    `deploy/homelab/.env` in one step (`--check` first to preview).
    Alternatively, copy the `*.example` files and fill them by hand. All
    of these are untracked — never commit them.
17. **[before-hardware]** Run `deploy/pi/install.sh` (installs the systemd
    unit and the single-command sudoers entry for the shutdown stub).
18. **[before-hardware]** Run `sentinel migrate` once against the homelab DB,
    then `sentinel doctor` and fix anything it flags (it checks: Hailo
    device, each camera, each PrusaLink credential, DB, share writability,
    Telegram dry-run). Then `sudo systemctl enable --now sentinel`.

## H. Optional external power watcher (out of repo scope)

19. A homelab job may cut the Pi's power via relay/smart plug after pings
    stop for X seconds, and restore power when a print job is submitted.
    The daemon's side of the contract (already built): `POST /system/shutdown`
    for a clean poweroff, optional `power.idle_shutdown_minutes` for
    self-initiated shutdown, clean start on power-on, crash-tolerant spools.
    Implement the watcher with whatever your homelab already uses; nothing
    in this repo depends on it.
