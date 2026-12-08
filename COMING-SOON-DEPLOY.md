# willowfd.com — Coming Soon page (Cloudflare Pages)

**What:** `coming-soon/` is a holding page for `willowfd.com`, made from the same design system as `index.html` (the full site at wf.kanepc.com). It's one HTML file with no JavaScript, no forms and no hotlinked photos. Security headers are in `coming-soon/_headers`, which Cloudflare Pages applies automatically.

**Preview:** once this is merged to the branch GitHub Pages serves, it's at `https://wf.kanepc.com/coming-soon/`.

## Before it goes live
- [ ] **Confirm the email.** `hello@willowfd.com` is a placeholder (handoff R1). Make sure that inbox exists and someone reads it, or change it in `coming-soon/index.html`.
- [ ] **Confirm who controls `willowfd.com`** (handoff R2): the registrar login and which Cloudflare account the zone is in.
- [ ] **Check the zone's mail records first.** Before you touch DNS, write down the existing MX / SPF / DKIM / DMARC records and leave them alone. The Pages custom domain only replaces the apex and `www` web records.
- [ ] **Confirm the legal name in the footer** (handoff R4): "Willowfield Development LLC".

## Deploy (Cloudflare dashboard, about 5 minutes)
1. **Workers & Pages → Create → Pages → Upload assets.** Name the project `willowfd-coming-soon`.
2. Upload **the contents of the `coming-soon/` folder**: `index.html` and `_headers`.
3. **Project → Custom domains → Set up a custom domain:** add `willowfd.com`, then add `www.willowfd.com`. Because the zone is on Cloudflare, it creates the DNS records and the SSL certificate. If the old WordPress host has A or CNAME records for the apex or `www`, remove them when you're prompted.
4. *(Optional)* **Rules → Redirect Rules:** send `www.willowfd.com/*` to `https://willowfd.com/$1` with a 301.
5. **SSL/TLS:** set the mode to **Full (strict)** and turn on **Always Use HTTPS**.

CLI alternative:

```bash
npx wrangler pages deploy coming-soon --project-name willowfd-coming-soon
```

## Verify
```bash
curl -sI https://willowfd.com | grep -iE 'content-security|strict-transport|x-frame'
```
The response should show the CSP, HSTS and X-Frame-Options headers. Then load the page on a phone.

## When the real site launches
Point the same Pages project at the production build, or move the custom domain to the production project. Make sure the old WordPress `noindex` staging site and the `dev1.kanepc.com` references stay gone.
