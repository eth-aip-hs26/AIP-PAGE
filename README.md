# AIP-PAGE

The website of AI-Project (AIP), HS 2026: https://eth-aip-hs26.github.io/AIP-PAGE/

| Path | What | Who sees it |
|------|------|-------------|
| `hub/` → `/` | the public hub: the four projects; a project's card links straight to its report once it is out (`hub/reports/`) | everyone |
| `team/` → `/team/` | the TA team's meeting place, built with [meeting-engine](https://github.com/ElisejOrsini/meeting-engine/blob/v0.10.0/docs/private-course.md) | signed-in team members only |

This repository is public. It holds the public hub and the meeting place's
settings (`team/course.yml`), **never meeting content**: meetings, the team
list and survey answers live in the database. Don't add notes, transcripts or
anything internal here.

## Rule for the public hub

The hub and the team's meeting place share one web address, and the meeting
place keeps the team's sign-in in the browser for that address. So the hub
must **never load anything from other websites**: no analytics, trackers,
fonts or scripts from a CDN, and no embeds. A script from elsewhere could read
the team's sign-in. Libraries are fine when they are copied into this
repository and served from here. Keep the page's Content-Security-Policy
(in `hub/index.html`) strict.

## Project reports

A project's public report is a copy of the PDF from that project's private
repository, e.g. `hub/reports/openclaw-report.pdf` from
`aip-pa-project/reports/oc-report/oc-report.pdf`. Only the PDF is public, never
the private repository. The project's card on the home page links to it, with
the report's date. To update it: copy the new PDF over the old one, change the
date in the card (`hub/index.html`), and push.

## Deploying

Every push to `main` publishes the site (`.github/workflows/deploy.yml`).
After changing `hub/hub.css`, also change the date in `hub.css?v=…` in
`hub/index.html`, so browsers load the new styles instead of an old copy.
Updating the meeting place: change the engine version (`@v0.10.0`) there.
