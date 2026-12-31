# Lorb Campus Rush & Game Centre

Static deployment repository for **Lorb** browser games, published via GitHub Pages (`.nojekyll`). Each route serves a self-contained single-file HTML bundle.

## Included Games & Pages

| Route | Title | Description |
| --- | --- | --- |
| `/` (`index.html`) | **Campus Rush · Lorb** | 3D flying browser game (source in `lorb-campus-rush`) |
| `/centre/` (`centre/index.html`) | **Lorb Game Centre** | Hub page linking to all Lorb games and tracking local best scores |
| `/books/` (`books/index.html`) | **Book Stack · Lorb** | Self-contained browser game |
| `/lab/` (`lab/index.html`) | **Bubble Lab · Lorb** | Self-contained browser game |
| `/vice/` (`vice/index.html`) | **Vice Signal · Lorb** | Self-contained browser game with steering controls |

## Project Structure

```text
.
├── .nojekyll
├── index.html          # Campus Rush
├── books/index.html    # Book Stack
├── centre/index.html   # Lorb Game Centre hub
├── lab/index.html      # Bubble Lab
└── vice/index.html     # Vice Signal
```

## Tech Stack

- Pre-bundled static HTML, inline JavaScript (ES modules), CSS, and embedded web fonts
- GitHub Pages static hosting (`.nojekyll`)

## Local Preview

Serve the repository root with any static HTTP server, for example:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000/` for Campus Rush or `http://localhost:8000/centre/` for the Game Centre hub.

## Current Status

Active static deployment. The most recent commit (`3340fc9`, 2026-12-15) published **Vice Signal** and added it to the Lorb Game Centre.

## Notes

- This repository stores built static bundles only; game source code is maintained separately (for example, `Campus Rush` lives in the private `lorb-campus-rush` repository).
- High scores shown in the Game Centre are read from browser `localStorage`.
- Linked brand site: [lorb.in](https://lorb.in).
