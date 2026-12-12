# Backlog

## Release 1 (frozen)
Single-page decision-first dashboard with fictional sample data.

## Release 2

| # | Item | Status | Notes |
|---|------|--------|-------|
| 1 | Live weather from Open-Meteo: temperature, humidity, wind, gusts | Done | No API key. Free tier is for non-commercial use; verify terms if this is ever sold. Attribution shown on the page. Falls back to sample data when the API is unreachable (e.g. inside the Claude artifact). |
| 2 | Database (Supabase, free tier) with logins | Planned | Postgres, auth and row-level security. Free projects pause when idle; verify current limits. |
| 3 | Persistent decision log with outcomes | Planned | Store each decision, the data behind it and what happened. This is the core of decision intelligence. |
| 4 | Fast field data entry | Planned | One tap to change panel status on a phone; CSV import of the supplier's panel schedule. |
| 5 | Cost-weighted decision ranking | Idea | Needs real rates: truck detention $/h, crane $/day, crew $/day. |
| 6 | AI site assistant through MCP | Idea | Reads weather and site data, drafts decisions. After the database exists. |

## Open questions
- Single project or many?
- Who logs in, and with which permissions (PM, superintendent, crane operator, inspectors)?
- Must it work offline on site?
- Portfolio demo, or a tool used on a real project?
