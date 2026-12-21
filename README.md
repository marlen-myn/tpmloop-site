# tpmloop-site

The public website for TPMLoop at [tpmloop.com](https://tpmloop.com), served by GitHub Pages. The app's code lives in a separate private repo.

| Page | URL | Used by |
|---|---|---|
| Home | https://tpmloop.com/ | App Store marketing URL |
| Privacy policy | https://tpmloop.com/privacy/ | App Store Connect, Settings in the app |
| Support | https://tpmloop.com/support/ | App Store Connect |

Plain HTML and CSS, no build step. `.nojekyll` turns off Jekyll, so a `.well-known/` folder (for universal links later) is served as is. `CNAME` holds the custom domain.

Keep the privacy and support URLs stable: they are in App Store Connect and in the app binary.
