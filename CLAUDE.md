# Mass Timber: project context

Decision-first, single-page site management dashboard for a fictional 10-storey mass timber building (Cedar Row, CLT on glulam, concrete core, Canada, metric). Personal portfolio project, not for sale.

## People and credits (keep this wording)
- Strategy, concept, product and implementation: Claudia Katagi (https://www.linkedin.com/in/claudiayurikatagi/)
- Mass timber and construction expertise: Niall Clarke (https://www.linkedin.com/in/niall-clarke-17153496/)
- Built with Claude Code and GitHub. Personal project.
- Do not show Claudia's company role anywhere public.

## Where it lives
- Live site (GitHub Pages, deploys on every push to `main`): https://claudiakatagi.github.io/masstimber/
- Claude artifact copy: https://claude.ai/artifact/VuD9NX1GwZLwj5zJokgf6o (slug `ea0a0af0-2e1e-4f90-bd3d-dc202167ddf0`). Republish `index.html` there after changes. The artifact blocks outside requests, so it shows sample weather.
- Repo is public on purpose (the code is visible in the browser anyway). Split into a private product repo once there is real data, a backend or secrets.

## Structure
- `index.html`: the whole app (HTML, CSS, JS). No build step, no dependencies besides Google Fonts (Archivo).
- `docs/BACKLOG.md`: release 2 backlog and open questions.

## Design decisions
- Top of page: "Decisions needed now", showing the 3 most urgent cards ranked by deadline; resolving one brings the next. Undo and a decision log.
- Then "Project status": finding line, Level and All-timber progress bars, KPI row, animated building elevation with crane.
- Every section: plain title, one-line finding (red when there is a problem), short note.
- Palette: near-white ground, forest decision band, wood brown = installed, ochre = on site and crane, sage = shipped, stone = fabricated, terracotta reserved for urgency.
- Keep it compact: the user dislikes sections that take too much screen.
- CSS class names must be unique per component (a shared `.now` class once broke the decision cards).

## Data
- All site data is fictional sample data and resets on reload.
- Weather is live from Open-Meteo (no key; free for non-commercial use; attribution shown) with a sample fallback. Today's hourly gusts drive the crane plan and wind-hold decisions.

## Working agreements
- Release 1 is frozen; current work is release 2 (see `docs/BACKLOG.md`).
- Before pushing: check the page in Playwright at 1280 px (light and dark) and 400 px, with no console errors.
- Communication: direct and brief; challenge ideas; flag uncertainty and unverified numbers.
