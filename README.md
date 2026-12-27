# Kids Animation Organizer · ARA 5056

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5056/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5056/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Kids Animation Organizer logo">

**kids animation organizer with cards, collections, records and shared responsibilities.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

kids animation organizer with cards, collections, records and shared responsibilities. The demo is offline and deterministic: same input, same output, every time.

- Everything in its folder: name pages, layers and references once, and setup stops eating the first half hour at the drawing desk.
- Kids animation respects its audience: clear silhouettes, gentle pacing, jokes that land without cruelty, and a grown-up preview before any child sees it.
- Progress is information, not pressure: a slower drawing week is data for the plan, and rest for hands, eyes and back comes before speed to the deadline.
- Everything stays on this device: export a local JSON backup you control; nothing about your pages, scenes, references or you is sent anywhere.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:50560> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Items to organize (kids' episodes)** = `18.0`
- **Already organized** = `4.5`
- **Organized per week** = `2.0`
- **Weeks available** = `7.0`

Outputs:

- **Still to organize**: `13.5`
- **Needed per week**: `1.93`
- **Projected organized**: `18.0`
- **Progress so far (%)**: `25.0`

```console
$ ./bin/ara5056 demo
Kids Animation Organizer
{"agent": "ara5056", "name": "Kids Animation Organizer", "inputs": [18.0, 4.5, 2.0, 7.0], "result": [13.5, 1.93, 18.0, 25.0]}
$ ./bin/ara5056 calculate 18.0 4.5 2.0 7.0 1
```

![Headline figure by pace](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara5056","port":50560}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your pages, scenes and notes never leave this machine; export and import are local JSON files you control.

## Honest limits

Educational, local-first tool: no accounts, no tracking, nothing leaves this device, and protected works only in short credited excerpts, without redistribution only. Respect copyright: protected works only in short credited excerpts, without redistribution; draw and publish your own work or work you are licensed for. Kids animation respects its audience: clear silhouettes, gentle pacing, jokes that land without cruelty, and a grown-up preview before any child sees it.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math with a hand-checked case, pace factor, validation, educational limits in the three languages, local export/import, trilingual page, accessibility example - skip link, visible focus, aria-live, reduced motion, alt text - linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (50xx · Animation, Comics & Illustration).
