# AGENTS.md: kendibah-web

The public website for Kendibah, at https://kendibah.com. Static HTML with no build step.
`CLAUDE.md` is a symlink to this file. The app's code is in the private repo `../kendibah-app`.

## What changes here

Everything people read or fetch on the website: the marketing and support page, the FAQ, the
privacy policy, the terms, and the universal-links file. The app repo keeps only the links to them.

| File | Rule |
|---|---|
| `public/index.html` | App Store support and marketing URL. It must always link to a contact address. |
| `public/privacy.html`, `public/terms.html` | The app and App Store metadata link here. Never rename or move them. Update "Last updated" with every change of substance. |
| `public/faq.html` | What Kendibah can do on Roku and Samsung TVs, and the TV settings it needs. |
| `public/404.html` | Shown for any unknown address. Its links start with `/`, because it appears at any depth. |
| `public/images/` | Screenshots, the app icon and `og.png`; see below. |
| `public/.well-known/apple-app-site-association` | Universal links. JSON, no file extension, served without a redirect. |
| `public/_headers` | Serves the universal-links file as JSON, and sets two security headers on every page. |
| `wrangler.jsonc` | Cloudflare settings. Only `public/` is published. |

## Publishing

- **Merging to `main` publishes the site, so every merge needs the owner's OK.** Work on a branch
  and open a PR; Cloudflare adds a preview link to it.
- The Worker `kendibah-web` serves kendibah.com and www.kendibah.com. Both are set in Cloudflare, not here.
- This repo is public. Keep secrets, private plans and unreleased details out of files, commits
  and PRs.
- Check a change locally with `npx wrangler dev`.
- The app's links change host only through `scripts/update-legal-urls.sh` in kendibah-app.

## Page rules

- The home page advertises Roku and Samsung only. The other brands appear in the FAQ and in the
  footer's trademark line.
- Don't add `apple-itunes-app` (Smart App Banner) or `theme-color` tags to the home page: with
  them, swiping back to it in Safari on iPhone scrolled it to the top (tested 2026-11-16).
- The App Store badge loads from Apple's marketing tools (`toolbox.marketingtools.apple.com`).

## Images

Web copies of the approved App Store screenshots: the framed captures, trimmed and saved as WebP.
The iPhone shots come from the large-display set, 720 wide. The Apple Watch shots are framed with
frames-cli as `Watch Ultra 2024` in `Natural + Titanium Milanese Loop`, like the App Store's. The
app icon is rendered from the app repo's `KendibahApp/AppIcon.icon` with Icon Composer's `ictool`.
`og.png` is for link previews.

## Universal links

The file starts with no links. When the app gains some, add an entry to `details`, then add
`applinks:kendibah.com` to the app's associated domains:

```json
{ "appIDs": ["3UH727U953.uno.xolo.kendibah"], "components": [{ "/": "/example/*" }] }
```

Each path also needs a page here, for people who don't have the app. Links already printed or
shared can't be changed, so never drop a path that has been used.
