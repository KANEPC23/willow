SOLVED-wfcs1-Willowfd-Coming-Soon-Cloudflare-Workers
Date: 2026-12-14   Tech: Bill (with Claude Code)   Client/System: Willowfield Construction Services / willowfd.com on Cloudflare Workers

PROBLEM
willowfd.com was a dead 2016 WordPress staging site. After the zone moved to
Cloudflare, the apex A record (192.124.249.7, proxied) still pointed at the old
host and the site returned:
"Bad gateway — Error code 502 — willowfd.com Host Error".
Willowfield needed a branded holding page on their own domain before the pitch,
without exposing the demo site (index.html) or the portal demo (app.html) that
live in the same repo (KANEPC23/willow, which GitHub Pages serves as wf.kanepc.com).

Traps hit along the way:
- Pointing willowfd.com at wf.kanepc.com does not work. A GitHub Pages repo
  serves only one custom domain (CNAME = wf.kanepc.com), so GitHub returns a 404.
  It would also have shown the demo site, with its placeholder data, rather than
  a holding page.
- Connecting the repo to Workers from Git would deploy the WHOLE repo root,
  including the portal demo with sample jobs and A/R data, to the client's domain.
- The first Workers Build warned: "Because 'workers_dev' is not in your
  wrangler.jsonc, it will be enabled for this deployment by default". That means
  every Git deploy switches the workers.dev URL back on, undoing the dashboard toggle.
- Setting preview_urls:false made the PR-branch build fail. Non-production
  builds run `npx wrangler preview`, which aborts when no preview URL is active.
- Build settings showed "Configured API token unavailable — This token may have
  been deleted or revoked". The next deploy would have failed silently.
- The contact email on the page, hello@willowfd.com, does not exist.

FIX
Root cause: the domain still routed to the dead origin, and the repo had no rule
limiting what could ship to the client domain.

1. Coming-soon page: coming-soon/index.html. One file, no JavaScript, no forms,
   in the Willowfield forest/brass design system. Security headers are in
   coming-soon/_headers (CSP, HSTS, X-Frame-Options DENY, nosniff,
   Referrer-Policy, Permissions-Policy, COOP); Workers static assets apply this
   file automatically.
2. Pin what ships. wrangler.jsonc at the repo root:
       {
         "name": "willowfd-coming-soon",
         "compatibility_date": "2026-12-01",
         "workers_dev": false,
         "preview_urls": false,
         "assets": { "directory": "./coming-soon" }
       }
   A good build log says: "Read 2 files from the assets directory .../coming-soon".
   If the count is anything else, stop: more of the repo is shipping.
3. Create the Worker in Cloudflare: Workers & Pages → Create application → From
   Git repository → KANEPC23/willow.
   - Project name must equal the `name` in wrangler.jsonc (willowfd-coming-soon).
   - Build command: empty. Deploy command: `npx wrangler deploy`. Root: `/`.
   - Use a dedicated API token per client (WillowFDAPITOKENbuild). Do not reuse
     another client's token.
4. Cut DNS over:
   - Delete the apex A record (192.124.249.7) and the `www CNAME willowfd.com`.
   - In the Worker, go to Settings → Domains & Routes → Add Custom domain:
     willowfd.com, then www.willowfd.com.
   - Leave the M365 mail records untouched: MX, SPF, MS= verification,
     autodiscover, enterprise*, SRV.
5. Turn branch builds off: Worker → Settings → Builds → Previews Base tab →
   "Builds for Preview branches" off. Its token showing "unavailable" is then harmless.
6. Contact email: removed from the page because hello@willowfd.com does not exist.
7. Hero photo: a stock Unsplash image behind a forest gradient, loaded from
   images.unsplash.com. CSP img-src allows that host only.

Do NOT point the client domain at wf.kanepc.com, or redirect it there. The
address bar would show kanepc.com and visitors would see the demo build.

HAND-OFF
- Live: https://willowfd.com and www, served by the Worker
  `willowfd-coming-soon`. Every merge to `main` redeploys it automatically.
  The same page is also at wf.kanepc.com/coming-soon/ via GitHub Pages.
- Verify: `curl -sI https://willowfd.com` must show content-security-policy,
  strict-transport-security and `x-frame-options: DENY`. Check the build log
  for "Read 2 files".
- Placeholders still to replace:
  - The hero photo is stock (handoff R5). When Willowfield supplies a real
    project photo, host it in coming-soon/ and remove images.unsplash.com from
    the CSP.
  - The contact email is pending. Add a "Start a project" column back when
    Willowfield names a real, monitored inbox.
- Email authentication, in progress on the same Cloudflare zone:
  - Set lyncdiscover, sip and msoid to DNS only (Microsoft records must not be
    proxied); delete msoid (retired).
  - Add a DMARC record at p=none with reporting, then tighten it once the
    reports are clean.
  - Enable M365 DKIM: copy the selector1/selector2 CNAMEs from Defender →
    Email authentication settings → DKIM, add them as DNS only, then toggle
    signing on.
- Regression risks:
  - Removing workers_dev or preview_urls from wrangler.jsonc re-enables the
    workers.dev URL on the next deploy.
  - Renaming the Worker without renaming it in wrangler.jsonc breaks the build.
  - Re-enabling preview-branch builds turns every PR check red unless
    preview_urls is also turned on.
- Runbook: COMING-SOON-DEPLOY.md at the repo root.
