# serve-eazy-home

Detached marketing/SEO site for ServeEazy. Plain HTML and CSS, no build step, hosted on GitHub Pages at **www.serve-eazy.com**.

The product, marketplace, and every vendor storefront live on the apex domain **serve-eazy.com** (Vercel, repo `ServeEazy`). This site only does marketing: vendor-facing pitch, feature descriptions, and links into the app.

## Site Structure

| File | Purpose |
|---|---|
| `index.html` | Home: value pitch, vendor types, feature checklist, CTAs |
| `features.html` | Full feature list by area (storefront, ordering, delivery, money, reports, team) |
| `pricing.html` | Meta-refresh redirect to `https://serve-eazy.com/pricing` (pricing lives in the app so it stays current) |
| `about.html` | Mission and positioning |
| `contact.html` | Self-serve routing: guides, sign in, register |
| `styles.css` | Shared styles, ServeEazy palette |
| `sitemap.xml` | Public page list; update on every page add/rename/remove |
| `robots.txt` | Allow all + sitemap pointer |
| `CNAME` | Custom domain: `www.serve-eazy.com`. DO NOT DELETE |
| `OWNER-GUIDE.md` | Day-to-day maintenance for the site owner |
| `dev-handoff-7k2p.html`, `readme-7k2p.html` | These docs rendered as noindexed pages; never link publicly |

## App Links Contract

These URLs are contracts. They must keep working on every page (nav and footer):

- Marketplace: `https://serve-eazy.com`
- Sign in: `https://serve-eazy.com/login`
- Create account: `https://serve-eazy.com/register`
- Pricing: `https://serve-eazy.com/pricing`
- For vendors: `https://serve-eazy.com/for-vendors`
- Help Center: `https://serve-eazy.com/help`, `/help/vendors`, `/help/customers`
- Work Chop credit: `https://www.eworkchop.com` + `serve-eazy@eworkchop.com` mailto + `workchop-logo.png` image, at the bottom of every page footer

If the app changes a route, update every page here in the same change.

## SEO Requirements Per Page

- Unique `<title>` and `<meta name="description">`
- `<link rel="canonical">` to the final `https://www.serve-eazy.com/...` URL
- Open Graph tags, exactly one `<h1>`, semantic headings after
- Keep the `SoftwareApplication` JSON-LD block on `index.html`; update it, never delete it
- Update `sitemap.xml` whenever a page is added or renamed

## DNS Notes

- DNS is hosted at **BlueHost** (ns1/ns2.bluehost.com); the site files are on GitHub Pages.
- `www.serve-eazy.com` CNAME -> `ydar996.github.io` (set in the BlueHost DNS zone editor).
- Apex `serve-eazy.com` stays pointed at Vercel and is not touched by this site.
- GitHub provisions HTTPS for the custom domain automatically once DNS resolves.

## Local Preview

Open `index.html` in a browser, or `python -m http.server` in this folder. Relative links work both locally and on the live domain.
