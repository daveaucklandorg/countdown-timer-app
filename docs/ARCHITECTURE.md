# Architecture

## Overview

The stopwatch app is a single-page web application contained entirely in `index.html`. It requires no build tools, frameworks, or external dependencies — just a browser.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The complete app: markup, styles, and logic |
| `docs/ARCHITECTURE.md` | This document |
| `README.md` | User-facing description and usage |

## How It Works

### Display

Elapsed time is shown in `MM:SS.ms` format (minutes, seconds, centiseconds). The display updates every 10 ms via `setInterval`.

### Timing

The timer uses `Date.now()` for accuracy. A reference `startTime` is captured when the timer starts, and elapsed time is calculated as `Date.now() - startTime` on each tick. When paused, the accumulated `elapsed` value is preserved so the timer resumes correctly.

### Controls

- **Start / Stop** — toggles the timer on and off. The button changes label and colour to indicate the current state.
- **Lap** — records the current elapsed time and adds it to a list (newest first). Only enabled while the timer is running.
- **Reset** — stops the timer, clears elapsed time to zero, and removes all recorded laps.

### Styling

All CSS is inline in the `<style>` block. The UI uses a dark colour scheme with a monospace font for the time display to keep digits aligned.
