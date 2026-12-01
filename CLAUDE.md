# CLAUDE.md

Guidance for Claude Code when working in this repository. The user's global CLAUDE.md rules (signed commits, no pushes to `main` unless explicitly told, and so on) still apply here.

## What this is

A single-file static site (`index.html`) served by GitHub Pages at https://israphel.github.io/thai-gl-atlas/. It draws an interactive map of Thai GL series, actresses, ships, networks and years with d3. There is no build step, no package manager and no tests.

## Deploy

Pages serves `main` from the repo root, so whatever is on `main` is the live site. Treat a push to `main` as a publish and wait for the user to ask for it.

## Code layout

Everything is in `index.html`: tokens and styles at the top, markup, then one script.

- `S` is the data array. Each row is `[mdlId, title, year, networks[], episodes, score, leads[[name, mdlPersonId]], pairs?]`.
  - `pairs` is optional. By default a series with exactly two leads gets one ship, `[[0,1]]`. Use `[]` for no ships, or index pairs such as `[[0,2]]` when more than two leads are listed.
  - Use `mdlId` 0 when the MyDramaList id is unknown. The title is then used as the key.
- `SHIP_NAMES` maps a sorted `"idA-idB"` pair of person ids to a fandom ship name. Any pair not in it is named by joining the two first names.
- `state` holds the filters and selection, and `render()` redraws the active view and the side panel.
- Colors are CSS tokens on `:root`, with light and dark values. Style through tokens, never literal colors.

## Updating the data

- MyDramaList returns 403 to scripted requests. Read it through the user's browser session (Claude in Chrome): the list page for titles, each title's `/cast` page for leads, and the title page for year, network, episodes and score.
- If a source is blocked, say so and ask the user. Do not get around bot protection with spoofed headers or similar.
- Only leads tagged "Main Role" go in. MyDramaList has no production company field, so networks and platforms stand in for it.
- Check a new title against the existing rows so a person keeps the same id and display name everywhere. Two people can share a nickname, for example Mim (Panthita) and Mim (Rattanawadee).
- Keep the data notes in `README.md` only (the page itself has no data footer). Update them when the source list or fetch date changes.

## Images

Actress photos and series posters are not used. They are copyrighted, and bulk-downloading them from MyDramaList was not approved. Ask before adding any.

## Conventions

- Dates are DD/MM/YYYY and time is 24h.
- Do not use the long dash symbol in copy or comments.
- Files must have no trailing whitespace and end with a newline.
