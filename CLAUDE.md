# Willowfield (Willow FD) — Kane PC

Client: Willowfield Construction Services (Yonkers NY). This repo holds:
- `coming-soon/` — the live holding page on https://willowfd.com, deployed by the
  Cloudflare Worker `willowfd-coming-soon` from `main` (`wrangler.jsonc` pins the
  assets to this folder only). Runbook: `COMING-SOON-DEPLOY.md`.
- `index.html` — marketing-site demo, and `app.html` — operations-portal demo,
  both served by GitHub Pages at https://wf.kanepc.com (sample data only).
- SOLVED entries: `docs/solved/`.

## App Hub (DiamondMSP /apps)
- `docs/HANDOFF.json` is how this app shows up on staff.kanepc.com/apps. Keep it current as things happen, not only at wrap-up: every to-do Bill must do (the secret's NAME and WHERE it goes, never its value), every decision waiting on him, loose ends, dated ideas / pivots / directions, this chat's checklist, and the app's `links` (website, client login, admin login) and `logo` path. Spec: KANEPC23/diamondmsp `docs/handoff/HANDOFF_SPEC.md`.
- Answer open `kpc-handoff` issues first in every chat: verify Bill's "Done" before closing it; kick it back with a plain reason if it doesn't work.
- Merged to the default branch is what the hub reads. A change on a branch doesn't show.
