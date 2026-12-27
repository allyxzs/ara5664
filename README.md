# Water Safety Curator · ARA 5664

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5664/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5664/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Water Safety Curator logo">

**water safety curator with annotated selection, criteria, personal rankings and local recommendations.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

water safety curator with annotated selection, criteria, personal rankings and local recommendations. The demo is offline and deterministic: same input, same output, every time.

- Rank by the home you actually have: your rooms, routines and notes on this device beat any generic checklist, and health details stay private.
- Water safety starts before anyone gets wet: a named watcher, barriers that close on their own, and swimming lessons treated as life skills, not extras.
- Progress is information, not pressure: a slower safety week is data for the plan, and rehearsing calmly comes before speed to the deadline. In an emergency, call your local emergency number first.
- Everything stays on this device: export a local JSON backup you control; nothing about your home, routines, health or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:56640> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Entries to rank (water safety lessons)** = `34.0`
- **Already ranked** = `8.5`
- **Ranked per week** = `2.0`
- **Weeks of curation** = `8.0`

Outputs:

- **Still to rank**: `25.5`
- **Needed per week**: `3.19`
- **Projected ranked**: `24.5`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5664 demo
Water Safety Curator
{"agent": "ara5664", "name": "Water Safety Curator", "inputs": [34.0, 8.5, 2.0, 8.0], "result": [25.5, 3.19, 24.5, 25.0]}
$ ./bin/ara5664 calculate 34.0 8.5 2.0 8.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5664","port":56640}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your home, routines and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device. It teaches prevention and preparedness only and does not replace emergency services or qualified professionals. In an emergency, call your local emergency number first. Water safety starts before anyone gets wet: a named watcher, barriers that close on their own, and swimming lessons treated as life skills, not extras.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (56xx · Safety & First Aid, educational).
