# tpmloop-site

The public website for TPMLoop at [tpmloop.com](https://tpmloop.com), served by GitHub Pages. The app's code lives in a separate private repo.

| Page | URL | Used by |
|---|---|---|
| Home | https://tpmloop.com/ | App Store marketing URL |
| Privacy policy | https://tpmloop.com/privacy/ | App Store Connect, Settings in the app |
| Support | https://tpmloop.com/support/ | App Store Connect |

Plain HTML and CSS, no build step. `.nojekyll` turns off Jekyll, so a `.well-known/` folder (for universal links later) is served as is. `CNAME` holds the custom domain.

Keep the privacy and support URLs stable: they are in App Store Connect and in the app binary.

When you change `assets/site.css`, bump the `?v=` number in the stylesheet link on every page, so browsers fetch the new file instead of a cached one (GitHub Pages lets them cache it for 10 minutes).

## Search and AI discovery

- `robots.txt` lets every crawler in, including AI assistants, and points to `sitemap.xml`.
- `llms.txt` is a plain-text summary for AI agents. Keep its facts in step with the home page.
- The home page carries `MobileApplication` and `FAQPage` structured data (JSON-LD in `<head>`). The FAQ answers in the JSON-LD must match the visible FAQ section word for word.
- `assets/og.jpg` (1200 × 630) is the image shown when the site is shared.
- Bump `lastmod` in `sitemap.xml` when a page's content changes.

## On App Store launch day (done 2026-12-28, app id 6851380680)

1. Replace both "Coming soon to the App Store" badges with Apple's official "Download on the App Store" badge, linking to `https://apps.apple.com/app/id<APP_ID>`.
2. Add `<meta name="apple-itunes-app" content="app-id=<APP_ID>">` to every page, so Safari on iPhone shows the install banner.
3. Add `"installUrl"` and `"downloadUrl"` (the App Store link) to the `MobileApplication` JSON-LD, and the same link to `llms.txt`.
