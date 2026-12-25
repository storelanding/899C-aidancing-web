# AiDancing — website

Static landing site for **AiDancing** (Android app on Google Play, package
`com.dancing.ai.video.generator`). Plain HTML + CSS, no build step: deploy the
repository root as-is.

## Files

| File | Purpose |
|---|---|
| `index.html` | Landing page: hero, features, gallery, FAQ, contact |
| `policies.html` | Privacy Policy (store "Privacy Policy URL") |
| `terms.html` | Terms of Use |
| `404.html` | Not-found page |
| `app-ads.txt` | Ad network declaration (currently the placeholder comment line) |
| `robots.txt` | Allow all crawlers |
| `assets/style.css` | Single stylesheet (design tokens: Pulse Lime) |
| `assets/icon.svg` | Self-drawn app icon / favicon |
| `assets/img/*.webp` | Screen captures from the final design mockups |
| `site.json` | Metadata snapshot (names, email, third parties, images) for future updates |

## Deploy

**Vercel** (hosting of record): Add New → Project → import the repository.
Framework preset **Other**, build command empty, output directory `.`.
Add the domain in Settings → Domains.

**Cloudflare Pages** (alternative): Workers & Pages → Create → Pages → Connect
to Git → pick the repo. Framework preset **None**, build command empty, output
directory `/`. Add the domain under Custom domains.

## After deploying

- `app-ads.txt` must be reachable at `https://<domain>/app-ads.txt`, and that
  domain must match the developer website declared on the store.
- Privacy Policy URL for the store: `https://<domain>/policies.html`.
- Data deletion URL (Google Play → Data safety): `https://<domain>/policies.html#delete-data`.
- When the store link or the site URL exist, add `storeUrl` / `siteUrl` to
  `site.json` and regenerate: the download buttons already point at
  `https://play.google.com/store/apps/details?id=com.dancing.ai.video.generator`,
  and `robots.txt` gains a `Sitemap:` line once a domain exists.