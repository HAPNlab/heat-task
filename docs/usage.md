# Usage Guide

This guide covers how to run the ramp-and-hold thermal task and the `medoc` control CLI.

## Overview

On each **sequence**, the Medoc MMS thermode ramps from a baseline temperature up to a target,
holds there, then ramps back down to baseline. The participant keeps their eyes on a crosshair; the
word **READY** appears as the temperature ramps up, and during the ramp-down they rate pain
intensity on a 0 (No Pain) – 10 (Worst Pain) trackball slider. The task records the full
temperature stream and the inferred phase transitions.

The task does **not** read the program from MMS. It selects the program and sends `START`, then
*observes* the temperature stream, inferring each phase from the curve. The run file
(`conditions/*.toml`) must therefore mirror the MMS program — see
[MMS Program Parameters](mms-program-parameters.md).

## Launching the Task

The task runs from either a UV project environment (development) or an Anaconda / Miniconda
environment (production). Setting up either one is covered in the
[Development Guide](development.md#quick-start).

**UV:**

```bash
uv run heat-task
```

**Anaconda / Miniconda:**

```bash
conda activate heat-task
heat-task
```

`environment.yml` installs the package into the conda env, so the `heat-task` and `medoc` console
scripts are on `PATH` once the env is active. Commands in this guide are written for UV; in a
conda env, drop the `uv run` prefix (e.g. `medoc monitor 192.168.1.100 15`).

Options:

| Flag | Effect |
|------|--------|
| `--save-net-events` | Also write `net_events_*.csv` (status-poll failures) alongside the behavioral data, for network diagnostics |
| `--poll-interval SECONDS` | Gap between MMS status polls (default `0.01`, ~100 Hz). Raise it (e.g. `0.05` or `0.1`, the pacing of Medoc's own examples) to rule out poll load on MMS; recorded in the manifest |

## Setup Wizard

On launch a terminal wizard collects the session parameters. The MMS host/port, screen and run
file are remembered between runs (persisted to `data/.last_connection.json`).

| Prompt | Description | Default |
|--------|-------------|---------|
| **Subject ID** | Participant identifier; used in output filenames | `XXX000` |
| **MMS host/IP** | Address of the Medoc Main Station | last used, else `192.168.1.100` |
| **MMS port** | MMS external-control TCP port | last used, else `20121` |
| **Run file** | Pick a `*.toml` file in `conditions/` with the arrow keys. The highlighted file's sequence count, target temperatures and program word show below the list; a file that fails to load is greyed out with the reason | last used, else the first file |
| **Screen** | Display index for the PsychoPy window | last used |
| **Show instructions?** | Show the instruction pages before the run | yes |

## Arming MMS and Starting a Run

The task walks you through the MMS sequence on the terminal:

1. Before the window opens, the wizard prompts you to click **Go to Test** in MMS and confirm it
   is waiting for a test program. After this you don't click anything in MMS: the mouse is locked
   to the task window once it opens (see [Mouse lock](#mouse-lock)), so the task sends both
   `START`s for you.
2. The task **selects the program** in MMS (from `program_word` in the run file).
3. Instructions are shown (if enabled), then a crosshair waits on screen.
4. **Step 1 of 2, pretest:** press `P` in the PsychoPy window. The task sends the first `START`,
   which MMS runs as the pretest. The pretest is done once MMS reports the test running with the
   thermode at the run file's first baseline, which is immediate if it's already there. The
   start key is ignored until then.
5. **Step 2 of 2, start:** press the start key (`0`). The task sends the second `START`, so
   PsychoPy and the thermode begin together.

If MMS rejects the pretest, or it doesn't finish within `PRETEST_TIMEOUT_S` (20 s, after which
the task sends `ABORT`), the terminal says why and the run doesn't start; press Escape to quit.
Fixing MMS (e.g. a Self-Test after Safe Mode) needs the mouse, so quit first.

If the run is interrupted (quit key, Ctrl-C, or an error), the task sends `ABORT` to the thermode
during cleanup; a clean finish sends `STOP`. Quitting during the pretest also sends `ABORT`.

## Keyboard Controls

| Key | Action |
|-----|--------|
| `P` | Send the MMS pretest |
| `0` (or numpad `0`) | Start the run / dismiss the end screen |
| `1` (or numpad `1`) | Advance instructions |
| Trackball | Move the pain-rating slider during ramp-down |
| `Escape` | Quit at any time |

The pain slider snaps to 11 integer stops (0–10). The participant's last position is recorded
automatically when the rating window (`RATING_TIMEOUT_S`, 15 s) ends.

### Mouse lock

While the task window is open, the cursor is locked inside it. The trackball can't move the
cursor onto another screen, and clicks only reach the task window, which ignores them. The
slider reads the trackball's movement directly; set its speed with `SLIDER_GAIN` in
`config.py`. On Windows, the pointer-speed setting no longer applies, so tune this on the
stimulus PC.

- The lock applies to **every** mouse, so the experimenter's mouse is also stuck in the task
  window during a run. Use the keyboard (`Escape` quits).
- If another window takes focus (a pop-up, or Alt+Tab), the cursor is free until the task
  window is active again.
- The lock starts when the task window opens and ends when it closes. Outside that time the
  trackball is an ordinary mouse.

## Output Files

Each run creates a timestamped directory under `data/`:

```
data/
└── ABC123_example_20260626T143000/
    ├── manifest.json                         # run parameters + system/display info
    ├── behavioral_ABC123_example.csv         # one row per sequence
    ├── temperature_trace_ABC123_example.csv  # one row per status poll
    ├── net_events_ABC123_example.csv         # only with --save-net-events
    └── experiment.log
```

### behavioral CSV (one row per sequence)

| Column | Description |
|--------|-------------|
| `sequence_n` | Sequence number (1-indexed) |
| `baseline_temp` | Baseline temperature (°C) |
| `target_temp` | Target temperature (°C) |
| `ramp_up_onset_s` | Time the ramp-up phase began (s from START) |
| `hold_onset_s` | Time the hold phase began (s) |
| `ramp_down_onset_s` | Time the ramp-down phase began (s) |
| `baseline_return_s` | Time the temperature returned to baseline (s); blank if the next ramp began first |
| `rating` | Pain rating (0–10) |
| `rating_no_response` | 1 if no rating was entered before timeout |
| `sequence_end_s` | Time the sequence ended (s) |
| `sample_count` | Number of trace samples recorded in this sequence |

Onset columns hold a time in seconds, or a placeholder string if the phase was never detected.

### temperature_trace CSV (one row per status poll)

One row is written per status poll (~100 Hz), so the trace is the run sampled at the poll rate:
`sample_n`, `time_s`, `sequence_n`, `baseline_temp`, `target_temp`, `raw_temperature`,
`rolling_median_temperature`, `phase`, `phase_change_event`, `device_system_state`,
`device_test_state`, `device_return_code`, `device_clock_ms`, `poll_latency_ms`.

`device_return_code` is the MMS return code on that status reply (`ok` normally). A
`safety_warning`, `safety_error` or `device_comm_error` there means MMS reported a fault
during the run; a thermode that stays cold is often in Safe Mode (see the TSA 2 manual's
"Thermode does not heat" entry).

### net_events CSV (`--save-net-events` only)

One row per status-poll failure (timeout, decode error, reconnect failure), so otherwise
unexplained gaps in the trace can be attributed after the fact: `time_s`, `cause`, `detail`,
`since_last_sample_s`. See [MMS Networking](mms-networking.md).

## The `medoc` CLI

A standalone client for the MMS external-control protocol, useful for testing the connection and
running programs outside the PsychoPy task. Each command uses a fresh TCP connection because MMS
closes the socket after each command response.

### Monitor

Select a program and monitor MMS status without pretesting or starting:

```bash
uv run medoc monitor 192.168.1.100 15
```

If MMS shows the program as an 8-bit word, pass it directly:

```bash
uv run medoc monitor 192.168.1.100 --program-word 00001111
```

Omit the program ID to monitor without changing the currently selected test.

### Run

Run a configured MMS program and monitor status until it finishes:

```bash
uv run medoc run 192.168.1.100 15
```

`run` follows the Medoc example sequence: select program, send `START` once for pretest, wait
briefly, send `START` again to begin the test, then poll status.

| Flag | Effect |
|------|--------|
| `--port` | MMS TCP port (default 20121) |
| `--poll-interval` | Seconds between status requests (default 1.0) |
| `--connect-timeout` / `--recv-timeout` | Socket timeouts in seconds (default 5.0) |
| `--program-word` | Select by 8-bit word instead of numeric ID, e.g. `00001111` |
| `--select-delay` | Seconds to wait after selecting a program (default 0.5) |
| `--pretest-delay` | Seconds between the pretest `START` and the run `START` (default 1.0) |
| `--no-pretest` | Skip the initial pretest `START` |
| `--wait-for-pretest` | Poll until pretest returns to idle/ready before the run `START` |
| `--pretest-timeout` | Max seconds for `--wait-for-pretest` (default 120.0) |
| `--strict-responses` | Fail if select/pretest/start do not return an immediate response |
| `--count` (monitor) | Stop after this many status responses |

By default, if MMS changes state but a command does not immediately return a response, the CLI
continues; `--strict-responses` makes those missing responses fatal.

Full reference:

```bash
uv run medoc --help
uv run medoc run --help
```

## Quitting Early

Press **Escape** at any point to quit, or **Ctrl-C** in the terminal. The thermode is sent `ABORT`
and any output files written up to that point are saved.
