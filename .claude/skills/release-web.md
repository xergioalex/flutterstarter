---
name: release-web
description: Build and deploy the web bundle to Firebase Hosting, Netlify, Cloudflare Pages, or GitHub Pages
---

# Skill: `/release-web`

Build a production web bundle and deploy it to a static-hosting target. Flutter Web outputs a static `build/web/` directory that any host can serve.

## When to use

The user asks to "ship to the web", "build the web bundle", "deploy the web app", or "upload to Firebase / Netlify / Cloudflare Pages".

## Inputs to confirm with the user

- **Hosting target** — Firebase Hosting, Netlify, Cloudflare Pages, GitHub Pages, S3 + CloudFront, or self-hosted nginx
- **Base href** — root (`/`) or a sub-path (`/app/`)
- **Web renderer** — `auto` (default; HTML on mobile, CanvasKit on desktop), `canvaskit` (consistent rendering, larger bundle), or `html` (smallest bundle, missing some features)
- **Custom domain** — required at deploy time, not build time

## Procedure

### 1. Build the bundle

```bash
flutter build web --release
```

Output: `build/web/`. By default this uses `--web-renderer auto`. Override if needed:

```bash
flutter build web --release --web-renderer canvaskit         # Consistent across browsers, ~2 MB heavier
flutter build web --release --web-renderer html              # Lightest, missing some Skia features
```

### 2. Set the base href (sub-path deploys only)

If the app is served at `https://example.com/app/` (not the root), build with the matching base href:

```bash
flutter build web --release --base-href "/app/"
```

Otherwise links and asset paths break.

### 3. Inspect bundle size

```bash
flutter build web --release --analyze-size
```

The report flags large assets and lists Dart-side bundle weight. Common wins:

- Strip unused locales from `flutter_localizations` — they're bundled by default
- Use `--web-renderer html` if you don't need Skia features
- Replace bitmap assets (`.png`) with SVGs where feasible

### 4. Smoke-test locally

```bash
cd build/web
python3 -m http.server 8000
# In another shell:
open http://localhost:8000
```

Or use any static server. Confirm:

- The page loads (no blank screen)
- Routes work, assets resolve, fonts load
- Browser console has no errors
- Mobile viewport renders correctly

If you see `404` for assets, the base href is wrong — rebuild with the correct `--base-href`.

### 5. Deploy

#### Firebase Hosting

One-time setup:

```bash
npm install -g firebase-tools
firebase login
firebase init hosting
# When prompted: public directory = build/web, single-page app = yes (rewrites / to /index.html)
```

Deploy:

```bash
flutter build web --release
firebase deploy --only hosting
```

`firebase.json` should look approximately like:

```json
{
  "hosting": {
    "public": "build/web",
    "ignore": ["firebase.json", "**/.*", "**/node_modules/**"],
    "rewrites": [{ "source": "**", "destination": "/index.html" }]
  }
}
```

#### Netlify

Drop `build/web/` into Netlify's drag-and-drop UI, OR connect the repo with these build settings:

```
Build command:    flutter build web --release
Publish directory: build/web
```

Add a `_redirects` file in `web/` (gets copied into `build/web/`):

```
/*    /index.html    200
```

#### Cloudflare Pages

Connect the repo via the Cloudflare dashboard:

```
Build command:        flutter build web --release
Build output directory: build/web
```

For SPA routing, add a `_redirects` file in `web/` with the same content as Netlify above.

#### GitHub Pages

```bash
flutter build web --release --base-href "/<repo-name>/"

# Push build/web to the gh-pages branch
git subtree push --prefix build/web origin gh-pages
```

Or use the `gh-pages` npm package, or a GitHub Actions workflow that runs `flutter build web` and publishes via `peaceiris/actions-gh-pages`.

#### S3 + CloudFront

```bash
aws s3 sync build/web/ s3://<your-bucket>/ --delete
aws cloudfront create-invalidation --distribution-id <id> --paths "/*"
```

The CloudFront distribution's "Default Root Object" must be `index.html`. For SPA routing, configure a 404 → `/index.html` rewrite via a CloudFront Function or Lambda@Edge.

### 6. Configure SPA routing (any host)

Flutter Web is a single-page app — every URL must serve `index.html` so the Dart router can take over. The exact mechanism varies:

| Host | SPA fallback |
|---|---|
| Firebase | `rewrites` in `firebase.json` (above) |
| Netlify | `_redirects` file (above) |
| Cloudflare Pages | `_redirects` file (above) |
| GitHub Pages | Use HashLocationStrategy or a `404.html` fallback |
| nginx | `try_files $uri /index.html;` |
| Apache | `.htaccess` with `FallbackResource /index.html` |

Without this, refreshing on a sub-route returns 404.

### 7. Set caching headers

`build/web/main.dart.js` has a content-hashed name and can be cached forever. `build/web/index.html` must NOT be cached (or set `must-revalidate`) so users get the latest `main.dart.js` link.

For Firebase Hosting, add to `firebase.json`:

```json
"headers": [
  {
    "source": "**/*.@(js|css|woff2)",
    "headers": [{ "key": "Cache-Control", "value": "public, max-age=31536000, immutable" }]
  },
  {
    "source": "/index.html",
    "headers": [{ "key": "Cache-Control", "value": "no-cache" }]
  }
]
```

Other hosts have similar mechanisms.

### 8. Verify the live deploy

- Open the site in a private/incognito window — bypasses your local cache.
- Open DevTools → Network → confirm no 404s.
- Test SPA routing: navigate to a sub-route, refresh, confirm the page reloads correctly.
- Run a Lighthouse audit — it flags PWA, accessibility, and performance issues.

### 9. Tag the release

```bash
git tag -a v1.0.1-web -m "Web release 1.0.1"
git push --tags
```

## Don't

- Deploy without setting `--base-href` if the site lives in a sub-path
- Forget the SPA fallback (`*` → `/index.html`) — refreshing on a sub-route will 404
- Cache `index.html` indefinitely — users will be stuck on stale builds
- Ship `--web-renderer html` and then use a CanvasKit-only feature (e.g. some animations look different)
- Commit `build/web/` to the repo — it's a build output

## Do

- Use `flutter build web --release --analyze-size` periodically to keep the bundle lean
- Smoke-test locally with `python3 -m http.server` before deploying
- Set caching headers — long for hashed assets, short for `index.html`
- Run Lighthouse on the live deploy — accessibility and performance regressions show up here first
- Tag the deploy commit so you can reproduce a specific version
