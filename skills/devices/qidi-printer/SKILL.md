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
webcam snapshot at `/webcam/?action=snapshot` (port 80). Backed by `scripts/qidi` — a standalone
Python 3 stdlib CLI talking to Moonraker HTTP directly (no MCP server, no node, no dependencies).
Device access is a skill + standalone CLI, never an MCP server — user's standing preference for
appliance integrations. A second copy of `scripts/qidi` lives on host coreyai at
`~/.config/opencode/skills/qidi-printer/` (host agent uses it via `~/.local/bin/qidi`); sync any
CLI change to both copies or the host agent runs stale code.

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
| `qidi light on\|off` | Chamber light |
| `qidi pause` / `qidi resume` | Pause / resume the running print |
| `qidi cancel <filename>` | Cancel; must name the running file exactly (refused otherwise) |
| `qidi temp <nozzle\|bed\|chamber> <deg>` | Set heater target (refused beyond caps) |
| `qidi box status` | Box temp/humidity, dry state, slots with filament |
| `qidi box dry <box> <temp> <hours>` / `box stop <box>` | Start/stop box drying (temp capped) |
| `qidi box load <slot>` / `box unload <slot>` | Box load/unload — refused while printing/paused |
| `qidi upload <path> [--overwrite]` | Upload a G-code file to the printer |
| `qidi start <file> --plate-empty` | Start a print (fresh snapshot required, see rules) |
| `qidi estop` | Emergency stop (M112) — needs `qidi restart` afterwards |
| `qidi restart` | Firmware restart (needed after estop) |
| `qidi gcode <script>` | Raw G-code (control tier; last resort) |
| `qidi raw <GET-path>` | Raw Moonraker GET, e.g. `/printer/objects/list` (read-only escape hatch) |

## Read-first behaviour

Before answering "how is the print going", run `qidi status`. Quote state, file, progress,
layer and time from it; never estimate. Use `qidi snapshot` when the question is about the print
bed or whether a print is physically OK (use `--light` when the chamber is dark — smart energy
saving switches the light off in standby, so a dark chamber is normal).
`box slot: slot16` in status means the EXTERNAL spool holder, not a QIDI Box slot — never
describe slot16 as a Box slot.

## Control rules

- **Pause/resume** are safe default interventions.
- **Cancel** only when the user asked to cancel or the print is clearly unrecoverable; pass the
  filename from `qidi status` verbatim.
- **Start print** (`qidi start`) needs a snapshot taken after the previous job ended and
  within 15 minutes, plus `--plate-empty`. Take a fresh `qidi snapshot --light`, look at the
  image, show it to the user, and only then start — never claim the plate is clear from a stale
  snapshot. A snapshot is good for one start. After starting, check `qidi status` again after
  ~4 minutes (heating + probing) before reporting that the print is running.
- **Temperatures**: stay within the nozzle/bed/chamber caps (300/110/65 °C default); do not set
  targets beyond what the user asked.
- **Box drying**: the limit follows the lowest filament type in the box (55 °C PLA/TPU/PVA, 65 °C
  PETG/ABS/ASA/PC/PA, 50 °C unknown); the CLI also hard-caps at `QIDI_MAX_BOX_DRY_TEMP`.
- **Box load/unload** is refused while printing or paused — check status first.
- **Emergency stop** only on explicit user request; tell them the printer then needs
  `qidi restart` (firmware restart).
- **Upload** never replaces the file being printed; overwrite of an existing file needs
  `--overwrite`.

## Configuration

Printer settings live in `~/.config/qidi-printer.env` (host file bind-mounted read-only):
`QIDI_MOONRAKER_URL=http://192.168.0.146:7125`, `QIDI_ENABLE_CONTROL=true`,
`QIDI_ENABLE_PRINT_START=true`, `QIDI_AUDIT_LOG=/home/coreyai/.local/state/qidi-mcp/audit.jsonl`
(readable from the container — read its last lines to verify another host agent ran the CLI
successfully),
`QIDI_SNAPSHOT_URL` (optional override), and the temperature caps (300/110/65 °C default).
The CLI is pure Python 3 stdlib — no node, no MCP install needed.
It reads the env file from both `~` and `/opt/data` (container HOME drifts between the two).
Edit the host env file to change the printer address if DHCP changes.

Moonraker on the Plus5 trusts LAN clients and has no authentication. Do not expose the printer
or this wrapper to untrusted networks.
