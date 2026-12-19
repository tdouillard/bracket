# Contributing

Thanks for your help! The app is a single static file, `index.html`, so you don't need to install anything.

## Workflow

1. Branch off `dev` with a name like `feat/<topic>` or `fix/<topic>`.
2. Make your change in `index.html`. Keep it plain HTML, CSS and JavaScript, with no build step and no dependencies unless the PR explains why one is needed.
3. Check it by hand:
   - Run `npx serve .` and open http://localhost:3000 (or open `index.html` directly).
   - Fill in a first-round series and check that the winner moves on to the next round.
   - Click **Reset Bracket** and check that every round after the first goes back to `TBD`.
   - Make sure the browser console shows no errors.
4. If the UI changed, update the PNGs in `screenshots/` (1280x800).
5. Write commits with [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:`, `chore:`). Keep one topic per PR.
6. Open a PR against `dev` with a short description, plus a screenshot for UI changes.

## README

Keep the Hub badge and the `<!-- hub: ... -->` comment in the README: they list the repo on the [Hub](https://tdouillard.github.io/hub/).
