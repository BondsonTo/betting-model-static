# betting-model-static

Static landing pages for Google OAuth consent screen review.

## Purpose

These pages satisfy [Google Cloud Console](https://console.cloud.google.com/) requirements for OAuth 2.0 app configuration:

- **App Domain** — <https://bondsonto.github.io/betting-model-static/> (main landing page)
- **Privacy Policy** (`privacy.html`) — Discloses how user data is handled during OAuth authentication
- **Terms of Service** (`terms.html`) — Defines the scope and limitations of the application

## Live URLs

| Resource | URL |
|----------|-----|
| App Domain (Landing Page) | <https://bondsonto.github.io/betting-model-static/> |
| Privacy Policy | <https://bondsonto.github.io/betting-model-static/privacy.html> |
| Terms of Service | <https://bondsonto.github.io/betting-model-static/terms.html> |

## OAuth Consent Screen Setup

Paste these into Google Cloud Console (**APIs & Services → OAuth consent screen**):

1. **App Domain**: `bondsonto.github.io/betting-model-static`
2. **Privacy Policy URL**: the Privacy Policy link above
3. **Terms of Service URL**: the ToS link above
4. **Support email**: your preferred contact email (optional)

After filling in these fields, publish the consent screen to switch from "Testing" mode (7-day token expiry) to production (permanent tokens).

## App Icon

An SVG app icon is provided at:  
`https://raw.githubusercontent.com/BondsonTo/betting-model-static/main/app-icon.svg`

Download it and upload it as your **app logo** in the OAuth consent screen settings.

## Maintenance

To update any page:

```bash
git pull origin main
# Edit the HTML file
git add -A && git commit -m "Update content" && git push origin main
```

GitHub Pages serves updates automatically on push.
