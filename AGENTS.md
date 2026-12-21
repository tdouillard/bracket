# AGENTS.md

## Commands
- Install: nothing to install (no `package.json`, no dependencies)
- Run: `npx serve .` (port 3000), or open `index.html` in a browser
- Test: there are no automated tests; check by hand in the browser (see Verification)
- Lint / format: none configured

## Stack and layout
- One static page: `index.html` holds the markup, the CSS (`<style>`) and the vanilla JavaScript (`<script>`)
- Each matchup is a `.matchup` with an `id` (`west-1-8`, `west-semi-1`, `west-final`, `finals`, …). Each team is a `.team` with `data-team`, `data-seed` and `data-conf`
- `advanceTeam()` maps each matchup `id` to the next matchup and slot. `resetBracket()` clears every round after the first
- `screenshots/`: PNGs used by the README

## Conventions
- Default branch is `dev`: branch from `dev`, open PRs into `dev` (there is no `main`).
- Conventional Commits, one topic per PR.
- No new dependency without a reason in the PR. Keep it a single file with no build step.
- If you rename a matchup `id`, update both `advanceTeam()` and `resetBracket()`.

## Don't
- Don't remove the Hub badge from the README: it lists the repo on the Hub.
- Don't remove the `<!-- hub: ... -->` comment from the README.
- Don't commit secrets.

## Verification
- Serve with `npx serve .`, fill in a first-round series (4 wins for one team), check that the winner shows up in the Conf. Semis, then click **Reset Bracket**.
- Check the browser console for errors.
- After a UI change: refresh `screenshots/` (1280x800 PNGs).
