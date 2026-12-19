# Owner Guide: serve-eazy-home

Day-to-day care of the ServeEazy marketing site. No coding tools required beyond a browser and GitHub.

## What Lives Where

| Thing | Location |
|---|---|
| Site files | This repo, `main` branch, root folder |
| Hosting | GitHub Pages (Settings > Pages > Deploy from branch: main / root) |
| Live URL | `https://www.serve-eazy.com` (after DNS step below) and `https://ydar996.github.io/serve-eazy-home/` |
| The actual product | `serve-eazy.com` (Vercel). This site links to it; it never serves it |
| DNS | BlueHost zone editor for serve-eazy.com |

## One-Time DNS Step (Owner Does This In BlueHost)

GitHub cannot reach your BlueHost account. To make `www.serve-eazy.com` serve this site:

1. Log in to BlueHost > Domains > serve-eazy.com > DNS / Zone Editor.
2. Find the `www` record (currently a CNAME to a `vercel-dns...` address).
3. Change it to a CNAME pointing at `ydar996.github.io`.
4. Save. Propagation takes minutes to a few hours.
5. In this repo: Settings > Pages > Custom domain should show `www.serve-eazy.com`; tick "Enforce HTTPS" once the certificate issues.

Do not touch the apex/@ record: that is what keeps serve-eazy.com itself (the app) running.

## Routine Tasks

### Edit a page

1. Open the file on github.com > pencil icon, or clone and edit locally.
2. Keep the shared header and footer block identical to the other pages (copy from `index.html` if unsure).
3. Keep one `<h1>` per page and a unique title/description.
4. Commit to `main`. GitHub Pages republishes in under a minute.

### Add a page

1. Duplicate an existing page file, rename, rewrite title/description/h1/body.
2. Add it to the nav and footer on every page.
3. Add its URL to `sitemap.xml`.

### Add or remove a collaborator

Repo Settings > Collaborators. Designers and contractors get access to this repo only, never the app repo, servers, or BlueHost.

## Things That Must Not Break

- `CNAME` file: deleting it unlinks `www.serve-eazy.com`.
- The app links (Sign In, Get Started, Marketplace, Pricing, Help) on every page.
- `sitemap.xml` accuracy: every public page listed, nothing stale.
- `dev-handoff-7k2p.html` and `readme-7k2p.html` stay noindexed and unlinked.
- No em dashes or en dashes in page copy; labels and headings in Title Case.

## If The Site Goes Down

- Check repo Settings > Pages is still enabled on `main` / root.
- Check the `www` CNAME in BlueHost still points to `ydar996.github.io`.
- Check the `CNAME` file still exists at repo root.
- The app at serve-eazy.com is independent and unaffected by anything here.
