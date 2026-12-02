# radio.gennn.live

Static landing page (HTML/CSS) for the **Gennn Radio** iOS app — "AI news in 1 minute". Live at https://radio.gennn.live.

## Contents
- `index.html`, `style.css`: the page (no dependencies, no build step).
- `assets/`: app icon and screenshots (resized).
- The "Download on the App Store" badge is Apple's official badge, served by Apple (toolbox.marketingtools.apple.com).

## When the app is live
The App Store links already point to `https://apps.apple.com/app/id6842057633`. Uncomment the `apple-itunes-app` meta tag in `<head>` to enable the Safari smart banner on iOS.

## Local preview
```bash
python3 -m http.server 8787
```

## Deployment
Vercel project `gennn-radio-site` (no framework, repo root), connected to this repo: every push to `main` deploys to production. Domain `radio.gennn.live` (CNAME at Gandi).
