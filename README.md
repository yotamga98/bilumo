# Bilumo support and legal site

A small static website for the game: a support/FAQ page, the Privacy Policy and the Terms of Use, in English and Hebrew. Plain HTML and one CSS file: no build step, no JavaScript, no external fonts, CDNs, analytics, cookies or trackers. All links are relative (except in `404.html`), so it works from disk (`file://`) and under `https://yotamga98.github.io/bilumo/`.

The pages describe the **free launch** build (`VITE_PROFILE=free`: no ads, no purchases, no analytics). If a future build adds ads, purchases or analytics, the legal texts must be updated **before** that build ships; the commercial drafts are in `../docs/legal/commercial/` (see `../docs/legal/README.md`).

## Files

| File | What it is |
|---|---|
| `index.html`, `he/index.html` | English / Hebrew landing and support page (about, screenshots, how to play, FAQ, contact). **Hand-written.** |
| `privacy.html`, `he/privacy.html` | Privacy Policy, **generated** from `../docs/legal/PRIVACY_POLICY.{en,he}.md` |
| `terms.html`, `he/terms.html` | Terms of Use, **generated** from `../docs/legal/TERMS_OF_USE.{en,he}.md` |
| `404.html` | Not-found page for GitHub Pages (absolute `/bilumo/` links, since it is served at any path) |
| `style.css` | the only stylesheet (light and dark mode, RTL-aware) |
| `img/icon-512.png`, `img/icon-96.png`, `img/apple-touch-icon.png` (180 px), `img/favicon-32.png` | app icon, from `ios/App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png` |
| `img/screenshot-en-1.png` … `img/screenshot-en-4.png`, `img/screenshot-he-1.png` … `img/screenshot-he-4.png` | gameplay screenshots, 600 px wide. Replace them with screenshots of the free build **using the same file names** (1 = chain reaction, 2 = flip, 3 = Daily Challenge, 4 = level map) |
| `.nojekyll` | tells GitHub Pages to serve the files as they are |

**Do not edit the generated pages by hand.** Change the Markdown in `../docs/legal/`, then run `node scripts/legal-site.mjs` from the repository root. The generator leaves out the Markdown's drafting notes (internal review notes), so they never appear on the site.

## Checks before publishing

From the `site/` folder:

```sh
# every relative href/src resolves to a file
node -e 'const fs=require("fs"),p=require("path");let bad=0;for(const f of ["index.html","privacy.html","terms.html","he/index.html","he/privacy.html","he/terms.html"]){const h=fs.readFileSync(f,"utf8").replace(/<!--[\s\S]*?-->/g,"");for(const [,u] of h.matchAll(/(?:href|src)="([^"]+)"/g)){if(/^(https?:|mailto:|#)/.test(u))continue;const t=p.join(p.dirname(f),u.split("#")[0]);if(!fs.existsSync(t)){bad++;console.log(f,"->",u)}}}console.log(bad?bad+" broken":"all links OK")'
# no leftover placeholders or draft markers
grep -rnE "\[[A-Za-z][A-Za-z -]*\]|DRAFT|טיוטה|noindex" --include="*.html" . | grep -v 404.html
```

## Publish on GitHub Pages (repository `yotamga98/bilumo`)

Use the founder's **personal** GitHub account only.

1. `gh auth status` must show `yotamga98`.
2. Create the public repository `yotamga98/bilumo` (once), and push the **contents** of this `site/` folder to the root of its `main` branch, so that `index.html` and `.nojekyll` are at the top level. For example, from a separate clone of `yotamga98/bilumo`: copy `site/` over it (`rsync -a --delete --exclude .git --exclude README.md <repo>/site/ .`), commit and push.
3. In the repository, open **Settings › Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save. Make sure **Enforce HTTPS** is on.
4. The site is served at `https://yotamga98.github.io/bilumo/`:
   - Privacy Policy URL (App Store Connect and `VITE_PRIVACY_POLICY_URL`): `https://yotamga98.github.io/bilumo/privacy.html`
   - Support URL (App Store Connect): `https://yotamga98.github.io/bilumo/`
   - Hebrew: `https://yotamga98.github.io/bilumo/he/`
5. After the App Store listing is live, uncomment the App Store link in `index.html` and `he/index.html` and replace `APPLEID` with the real numeric ID (use Apple's official badge only under Apple's guidelines).

GitHub Pages logs visitors' IP addresses for security; the Privacy Policy §7 says so. If the pages move, update `VITE_PRIVACY_POLICY_URL` and App Store Connect, and rebuild the app (the release preflight checks the URL is embedded).
