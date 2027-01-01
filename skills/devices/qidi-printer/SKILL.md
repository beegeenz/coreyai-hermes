---
name: qidi-printer
description: "Check/control the QIDI Plus 5 3D printer via Moonraker."
version: 0.1.0
author: Brian Groen
license: MIT
metadata:
  hermes:
    tags: [3d-printing, qidi, moonraker, hardware]
    related_skills: []
---

# QIDI Plus 5 (X-Plus5) printer

QIDI X-Plus5 ("Plus5") in the third garage: CoreXY 320×320×300 mm, 65 °C chamber, paired with a
QIDI Box filament box. Klipper + Moonraker at `http://192.168.0.146:7125` (hostname `qidi-plus5`);
webcam snapshot at `/webcam/?action=snapshot`. Backed by `borgels/mcp-server-qidi` behind the
`qidi` CLI (`/opt/data/.local/bin/qidi` → `scripts/qidi` in this skill) — one stdio MCP call per
invocation, so there is **no resident MCP server** and nothing is in the prompt until this skill
is loaded.

Read and control are both enabled (`QIDI_ENABLE_CONTROL=true`, `QIDI_ENABLE_PRINT_START=true`).
Treat control actions as physical actions on a machine that may be printing.

## When to Use

- Asked how the print is going, what the printer is doing, or to check the print bed.
- Asked to pause, resume, cancel, light, set a temperature, load/unload/dry filament, upload
  a G-code file, or start a print on the QIDI Plus 5.

## Commands

Call `qidi` (on PATH; absolute path `/opt/data/.local/bin/qidi`):

| Command | What it does |
|---|---|
| `qidi status` | Readable summary: state, file, %, layer, elapsed/remaining, nozzle/bed/chamber, light, Box slot |
| `qidi snapshot [-o FILE] [--light]` | Save the chamber webcam JPEG (default `/tmp/opencode/qidi-snapshot.jpg`; pass `-o /opt/data/cache/scratch/qidi-snapshot.jpg` to keep it in the Hermes scratch dir) and print the path; `--light` switches the chamber light on first (needs control tier) |
| `qidi watch [--interval N] [--for M]` | Print the status line every N s (default 10) for M minutes (background it for monitoring) |
| `qidi console [N]` | Last N printer console lines — read this when a start failed |
| `qidi tools` | List every tool the server exposes now (names + one-line descriptions) |
| `qidi describe <tool>` | One tool's input schema |
| `qidi call <tool> [JSON\|@file]` | Call any tool, e.g. `qidi call qidi_printer_status '{}'` |
| `qidi light on\|off` | Chamber light |
| `qidi pause` / `qidi resume` | Pause / resume the running print |
| `qidi cancel <filename>` | Cancel; must name the running file exactly (refused otherwise) |
| `qidi estop` | Emergency stop (M112) — needs `qidi_firmware_restart` afterwards |

Discover tools with `qidi tools` rather than assuming the list; the server's set can change.
The snapshot JPEG can be viewed directly from its saved path.

## Read-first behaviour

Before answering "how is the print going", run `qidi status`. Quote state, file, progress,
layer and time from it; never estimate. Use `qidi snapshot` when the question is about the print
bed or whether a print is physically OK (use `--light` when the chamber is dark).

## Control rules

- **Pause/resume** are safe default interventions.
- **Cancel** only when the user asked to cancel or the print is clearly unrecoverable; pass the
  filename from `qidi status` verbatim.
- **Start print** (`qidi_start_print`) needs a snapshot taken after the previous job ended and
  within 15 minutes, plus `plateIsEmpty: true`. Take a fresh `qidi snapshot --light`, look at the
  image, show it to the user, and only then start — never claim the plate is clear from a stale
  snapshot. A snapshot is good for one start. After starting, check `qidi status` again after
  ~4 minutes (heating + probing) before reporting that the print is running.
- **Temperatures**: stay within the nozzle/bed/chamber caps (300/110/65 °C default); do not set
  targets beyond what the user asked.
- **Box drying**: the limit follows the lowest filament type in the box (55 °C PLA/TPU/PVA, 65 °C
  PETG/ABS/ASA/PC/PA, 50 °C unknown); fix wrong slot setup with `qidi_box_set_slot` first.
- **Box load/unload** is refused while printing or paused — check status first.
- **Emergency stop** only on explicit user request; tell them the printer then needs
  `qidi_firmware_restart`.
- **Upload** (`qidi_upload_file`) never replaces the printing file; overwrite needs
  `overwrite=true`.

## Configuration

Printer settings live in `~/.config/qidi-printer.env` (container `HOME=/opt/data`; the host file
is bind-mounted read-only): `QIDI_MOONRAKER_URL=http://192.168.0.146:7125`,
`QIDI_ENABLE_CONTROL=true`, `QIDI_ENABLE_PRINT_START=true`, the audit log
(`/home/coreyai/.local/state/qidi-mcp/audit.jsonl`, shared with the host agent), and the
temperature caps (300/110/65 °C default). The MCP server code is the host install at
`~/.local/share/qidi-mcp`, bind-mounted read-only at `/opt/data/.local/share/qidi-mcp`. Edit the
host env file to change the printer address if DHCP changes.

Moonraker on the Plus5 trusts LAN clients and has no authentication. Do not expose the printer
or this wrapper to untrusted networks.
