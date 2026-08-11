# Print Failure Detection Service

A self-hosted 3D-print failure watchdog: a Raspberry Pi 5 with a Hailo AI
accelerator watches your Prusa printers through ESP32 cameras, runs
open-source detection models locally (spaghetti failures + heuristics), and
pings you on Telegram the moment a print goes wrong. No cloud detection
services involved.

Full design: [docs/specs/2026-08-10-print-failure-detection-design.md](docs/specs/2026-08-10-print-failure-detection-design.md).

> **Status:** PoC under active construction — the service is being built
> task-by-task from [PLAN.md](PLAN.md). Sections below marked *(planned)*
> land with those tasks.

## Hardware

- Raspberry Pi 5 (8 GB) + AI Kit (M.2 HAT+ with Hailo-8L, 13 TOPS)
- Prusa printers with PrusaLink enabled (LAN API). Printer communication
  sits behind a per-printer `protocol` setting — Klipper/Moonraker ships
  as a stub interface, other firmwares are pluggable the same way.
- ESP32-CAM modules running
  [Prusa-Firmware-ESP32-Cam](https://github.com/prusa3d/Prusa-Firmware-ESP32-Cam)
- A Docker-capable box for Postgres + a NFS/SMB share for frame archives

A generic Linux box works too (no Pi/Hailo needed) using the `onnx`
CPU inference backend — same code, different config.

## How to install

The complete operator checklist lives in
[docs/PREREQUISITES.md](docs/PREREQUISITES.md).

**Single-file setup:** copy `bootstrap.example.yaml` → `bootstrap.yaml`
(untracked) and fill it in as you provision — printers, cameras, Telegram,
database, archive share, all in one place. Then `sentinel bootstrap`
*(planned)* generates every runtime file (`config.yaml`, `.env`,
`deploy/homelab/.env`) from it in one step.

The Pi bring-up condensed:

1. Flash **Raspberry Pi OS Trixie 64-bit (Lite)**, boot, SSH in, then
   `sudo apt update && sudo apt full-upgrade`.
2. Install kernel headers **before** the Hailo stack — the Hailo PCIe
   driver builds via DKMS and silently skips the build without them:

   ```bash
   sudo apt install -y linux-headers-rpi-2712
   ```

3. Install the Hailo stack and enable PCIe Gen 3:

   ```bash
   sudo apt install -y hailo-all
   sudo raspi-config   # Advanced Options → PCIe Speed → Gen 3
   sudo reboot
   ```

4. Validate the accelerator end-to-end:

   ```bash
   hailortcli fw-control identify
   ```

   You should see board name, serial, and firmware version. If you see
   *nothing*, jump to [Troubleshooting](#troubleshooting) below.

5. Continue with printers, cameras, Telegram, Postgres, and the archive
   share — steps C through G in
   [docs/PREREQUISITES.md](docs/PREREQUISITES.md).

## Running the service *(planned)*

Delivered by the implementation plan; the CLI surface is:

- `sentinel run --config config.yaml` — foreground daemon (systemd unit in
  `deploy/pi/` for production).
- `sentinel doctor` — validates the whole environment: Hailo device,
  cameras, printer connections, DB, share, Telegram.
- `sentinel migrate` — applies database migrations.
- `sentinel simulate` — replays a failing-print sequence through the real
  pipeline with no hardware; the regression gate.

## Troubleshooting

### `hailortcli fw-control identify` prints nothing (exit 0, no error)

A silent, instant exit means HailoRT found **no device** — the failure is
below the CLI. Walk the chain PCIe → driver → device node:

```bash
lspci -nn | grep -i hailo; ls -l /dev/hailo* 2>/dev/null; lsmod | grep -i hailo; sudo dkms status | grep -i hailo
```

- **No `lspci` line** → the board isn't enumerating: reseat the M.2 HAT+
  FPC ribbon cable (both ends, correct orientation — the classic AI Kit
  gotcha), check the power supply, ensure `dtparam=pciex1` /
  `dtparam=pciex1_gen=3` in `/boot/firmware/config.txt`, reboot.
- **`lspci` shows Hailo but no `/dev/hailo0` and `dkms status` has no
  hailo entry** → the driver module was never built, almost always because
  kernel headers were missing when `hailort-pcie-driver` installed:

  ```bash
  sudo apt install -y linux-headers-rpi-2712 && sudo apt install --reinstall hailort-pcie-driver
  ```

  Watch the output for the DKMS build, then
  `sudo modprobe hailo_pci && hailortcli fw-control identify`. Reboot if
  the identify still comes up empty so firmware loads through the normal
  boot path.
- **`lspci` label says "Hailo-8" on an AI Kit** → normal; PCI ID
  `1e60:2864` is shared across the family. `identify` reports the real
  variant (Hailo-8L).
- **It worked before a kernel upgrade** → DKMS needs headers for the new
  kernel to rebuild; rerun the two commands above and reboot.
