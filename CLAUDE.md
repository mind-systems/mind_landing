# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a placeholder landing page ("under construction") for the Mind project. While the real site is being built, users are entertained with a playable Snake game.

## Structure

Single-file project: everything lives in `index.html` — HTML, CSS, and JavaScript inline with no build step, no dependencies, no package manager.

## Serving Locally

```
open index.html
# or
python3 -m http.server 8080
```

## Architecture

The Snake game uses a `setInterval`-based game loop (120ms tick). Key globals:
- `snake` — array of `{x, y}` grid positions, head first
- `velocity` — current direction `{x, y}`
- `food` — single `{x, y}` target
- `tileCount` — grid dimensions derived from canvas size

`resizeCanvas()` recalculates canvas size on load and window resize (90% viewport width or 60% viewport height, whichever is smaller). Controls: arrow keys on desktop, swipe gestures on mobile (`touchstart`/`touchmove`).

## Intent

This is a temporary placeholder. The real landing page content for Mind will replace or extend this file. Keep the snake game or remove it when real content is ready.
