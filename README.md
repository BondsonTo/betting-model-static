# betting-model-static

Static landing pages for Google OAuth consent screen review.

## Purpose

These two pages satisfy [Google Cloud Console](https://console.cloud.google.com/) requirements for OAuth 2.0 app configuration:

- **Privacy Policy** (`privacy.html`) — Discloses how user data is handled during OAuth authentication
- **Terms of Service** (`terms.html`) — Defines the scope and limitations of the betting model application

## Live URLs

| Page | URL |
|------|-----|
| Privacy Policy | <https://bondsonto.github.io/betting-model-static/privacy.html> |
| Terms of Service | <https://bondsonto.github.io/betting-model-static/terms.html> |

## Usage

Use these URLs in your Google Cloud Console OAuth consent screen:

1. Navigate to **APIs & Services → OAuth consent screen**
2. Paste the Privacy Policy URL into the designated field
3. Paste the Terms of Service URL into the designated field
4. Submit for review and publish your app

## Maintenance

To update either page:

```bash
git pull origin main
# Edit privacy.html or terms.html
git add -A && git commit -m "Update policy content" && git push origin main
```

GitHub Pages serves updates automatically on push.
