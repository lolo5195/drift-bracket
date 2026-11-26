# Drift Bracket: results & TOP32 bracket for drift competitions

A desktop/browser app for drift event organizers: enter qualification runs, get the standings, seed a **TOP32 knockout bracket**, and export everything as **transparent PNG graphics ready for a live stream overlay** (e.g. OBS).

Built for a real drift event organizer, based on their requirements and graphic template.

> 🚧 **Status: work in progress.** The engine, the console version and the PNG export are complete and tested. The interactive bracket tab in the GUI is under development.

![Bracket exported as a stream overlay](assets/samples/preview_stream_bracket.jpg)

## Features

- **Qualification entry**: a table that grows as you type, scores validated as integers 0–100
- **Standings** sorted by best run, then second run; ties keep the entry order
- **Places 1–32 and 33+**: the top 32 go to the bracket, drivers with no score go to a separate table
- **TOP32 bracket** with standard seeding (1 vs 32, 16 vs 17, …), walkovers for empty slots, final, 3rd-place play-off and a podium
- **Result corrections**: changing a match winner clears only the results that depended on it
- **PNG export** with a transparent background, rendered programmatically (not a screenshot), in light and dark palettes, up to 3840 px wide

| Standings | Bracket |
|---|---|
| ![Standings](assets/samples/standings_demo.png) | ![Bracket](assets/samples/bracket_demo_final.png) |

## Tech stack

`Python 3.12+` · `NiceGUI` (UI, runs in the browser or as a desktop window) · `Pillow` (PNG rendering) · `pytest` (131 tests)

## Architecture

```
models.py        dataclasses: Driver, QualificationResult, Match, TournamentBracket
logic/           pure Python engine: sorting, standings split, bracket seeding & results
rendering/       Pillow: standings and bracket drawn to transparent PNGs
ui/              NiceGUI views + AppState, the single source of truth for the GUI
cli_demo.py      console version: play a whole competition in the terminal
demo_png.py      renders the sample graphics in assets/samples/
```

The key rule: **`logic/` and `rendering/` never import from `ui/`**. The engine and the image export are tested without starting the GUI (a test enforces it), and the bracket geometry is computed separately from painting, so it can be unit-tested without comparing pixels.

## Getting started

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate   macOS/Linux: source .venv/bin/activate
pip install -r requirements-dev.txt

python main.py        # GUI at http://localhost:8080
python cli_demo.py    # console version
python demo_png.py    # render sample PNGs (--scale 2 for 3840 px)
pytest                # run the test suite
```

## Roadmap

- [x] Data model, qualification sorting and standings split
- [x] Bracket seeding, match resolution, corrections, podium
- [x] Console prototype
- [x] GUI: qualification entry and results tabs
- [x] PNG export of standings and bracket
- [ ] GUI: interactive bracket tab
- [ ] Export buttons in the GUI
- [ ] Autosave / load of competition state
- [ ] Standalone Windows / macOS builds
