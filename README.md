# Zerolabs status

The page behind [status.zerolabs.gg](https://status.zerolabs.gg).

- `services.json` lists what is checked.
- `.github/workflows/check.yml` checks every service every five minutes from GitHub, off the server it watches, and writes `data/`. One run loops for close to six hours and then starts the next one itself; GitHub's own schedule is only the safety net.
- A service that stays down after two retries, two rounds in a row, opens an issue labelled `outage`. The issue closes by itself when the service is back.
- `site/` is the page. It reads `data/` live from this repository, so only a change to `site/` deploys.
- A note on an incident (`title`, `note`) can be added by hand in `data/incidents.json`. The check only touches entries that have a `service` and no `end`.
- Outfit is carried inside `index.html` under the SIL Open Font License 1.1.
