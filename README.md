# bracket

[![Hub](https://img.shields.io/badge/listed%20on-Hub-5b6cff)](https://tdouillard.github.io/hub/)

<!-- hub: kind=game icon=trophy en="NBA 2025 playoff bracket" fr="Tableau des playoffs NBA 2025" de="NBA-Playoff-Bracket 2025" -->

An NBA 2025 playoff bracket you fill in for a bracket contest. It's a single static page, generated with Claude, for basketball fans who want to predict the playoffs.

## Screenshots

| Empty bracket | First round filled in |
|---|---|
| ![Empty bracket](screenshots/home.png) | ![First round filled in](screenshots/first-round.png) |

## Features

- A 16-team bracket with the Western Conference on the left, the Eastern Conference on the right and the Finals in the middle
- You enter the number of wins for each first-round series (0 to 4)
- The team that reaches 4 wins moves on to the Conference Semifinals automatically (later rounds have no score inputs yet)
- A series where both teams have 4 wins is rejected
- A **Reset Bracket** button clears every score and every round after the first
- A single `index.html` file with plain HTML, CSS and JavaScript: no build and no dependencies

## Getting started

### Prerequisites

- A web browser
- Node 22+ (optional, only needed to serve the page locally with `npx serve`)

### Setup

```sh
git clone https://github.com/tdouillard/bracket.git
cd bracket
```

### Run

```sh
npx serve .      # http://localhost:3000
```

You can also open `index.html` directly in a browser.

## Project structure

```
index.html     the whole app (markup, styles and script)
screenshots/   README screenshots
```

## Contributing

1. Branch from `dev` (the default branch): `feat/<topic>` or `fix/<topic>`.
2. Serve the page with `npx serve .` and check the bracket by hand: fill in a series, see the winner move on, then reset.
3. Commits follow Conventional Commits (`feat:`, `fix:`, `docs:`, `chore:`).
4. Open a PR against `dev` with a short description, and a screenshot for UI changes.

Details in [CONTRIBUTING.md](CONTRIBUTING.md). Coding agents: see [AGENTS.md](AGENTS.md).

## License

No license file: all rights reserved by default.
