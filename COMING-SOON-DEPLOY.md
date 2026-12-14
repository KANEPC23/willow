# willowfd.com — Coming Soon page (Cloudflare Workers)

**What:** `coming-soon/` is a holding page for `willowfd.com`, made from the same design system as `index.html` (the full site at wf.kanepc.com). It's one HTML file with no JavaScript, no forms and no hotlinked photos. Security headers are in `coming-soon/_headers`, which Cloudflare Workers static assets apply automatically.

**Preview:** live now at `https://wf.kanepc.com/coming-soon/`.

## Before it goes live
- [ ] **Confirm the email.** `hello@willowfd.com` is a placeholder (handoff R1). Make sure that inbox exists and someone reads it, or change it in `coming-soon/index.html`.
- [ ] **Confirm who controls `willowfd.com`** (handoff R2): the registrar login and which Cloudflare account the zone is in.
- [ ] **Check the zone's mail records first.** Before you touch DNS, write down the existing MX / SPF / DKIM / DMARC records and leave them alone. The Worker custom domain only replaces the apex and `www` web records.
- [ ] **Confirm the legal name in the footer** (handoff R4): "Willowfield Development LLC".

## Deploy: Cloudflare Worker connected to this repo (recommended)
`wrangler.jsonc` at the repo root pins the assets directory to `./coming-soon`. That means only `index.html` and `_headers` deploy. The demo site (`index.html` at the root) and the portal demo (`app.html`) never reach willowfd.com. Every merge to `main` redeploys automatically.

1. **Workers & Pages → Create application → From Git repository → Continue with GitHub.** Pick `KANEPC23/willow`.
2. Set **Project name: `willowfd-coming-soon`**. It must match `name` in `wrangler.jsonc`, or the build fails.
3. Leave **Build command** empty. Set **Deploy command** to `npx wrangler deploy`, which is the default. Set **Production branch** to `main`.
4. Deploy. Check the page on its `*.workers.dev` preview URL before you touch the domain.
5. **Worker → Settings → Domains & Routes → Add → Custom domain:** add `willowfd.com`, then `www.willowfd.com`. If the old WordPress host still has an A or CNAME record on the apex or `www`, delete it first; Cloudflare refuses the domain while one exists. **Do not touch the MX, SPF, DKIM or DMARC records.**
6. Check **Workers Routes** on the willowfd.com zone. If an older route matches `willowfd.com/*`, it will intercept requests ahead of this Worker. Remove it.
7. **SSL/TLS:** set the mode to **Full (strict)** and turn on **Always Use HTTPS**. Optionally, add a redirect rule sending `www.willowfd.com/*` to `https://willowfd.com/${1}` with a 301.

One-off alternative with no Git connection: **Create application → Upload your static files**, then upload the two files in `coming-soon/`.

## Verify
```bash
curl -sI https://willowfd.com | grep -iE 'content-security|strict-transport|x-frame'
```
The response should show the CSP, HSTS and X-Frame-Options headers. Then load the page on a phone.

## When the real site launches
Point `assets.directory` at the production build output, or move the custom domains to the production Worker. Make sure the old WordPress `noindex` staging site and the `dev1.kanepc.com` references stay gone.
