# Arc Launcher — Marketing Site

Standalone landing site for **Arc Launcher**, a customizable Android home-screen
launcher (circular arc dock, gestures, app drawer, deep theming). Intended for the
subdomain **`arclauncher.imautotech.in`**. Mirrors the other Autotech product sites
(static, Tailwind, Netlify) — marketing-only.

## Stack
- Plain static HTML + [Tailwind CDN](https://cdn.tailwindcss.com) — **no build step**.
- Dark / neon-cyan theme to match the app's brand.
- **Android-only** product → Play Store only, no iOS, no beta form.

## Files
```
index.html             Landing (hero, features, Pro, download)
privacy-policy.html    Privacy Policy → use as the Play Store privacy URL
terms-of-service.html  Terms (incl. Google Play Billing / Pro)
contact.html           Contact page
images/arc-logo.jpg    Brand logo (neon-cyan A) — logo / favicon / OG
favicon.ico, favicon-32.png, apple-touch-icon.png
netlify.toml           Static publish config
```

## Local preview
```bash
cd arclauncher-web && python3 -m http.server 8080   # http://localhost:8080
```

## Deploy (Netlify) + subdomain
1. New Netlify site from this repo, publish dir `.`.
2. Add custom domain **`arclauncher.imautotech.in`**; at DNS add a **CNAME** `arclauncher` → `<site>.netlify.app`.
3. Set the Play Store **Privacy URL** to `https://arclauncher.imautotech.in/privacy-policy.html`.

## ⚠️ Before go-live
- **Play Store** — confirm `com.autotech.arclauncher` listing is live (used in hero + download).
- **Screenshots** — none were in the app repo, so there's no gallery yet. Drop the Play Store
  screenshots in `images/screenshots/` and I can add a gallery (like the Rentle site).
- **imautotech card** — point the Arc Launcher product card's `custom_page_path` at the subdomain
  once live (same flow as wx-gamepad / rentle).
