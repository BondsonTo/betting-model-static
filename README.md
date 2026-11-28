# betting-model-static

Static landing pages for Google OAuth consent screen branding and compliance review.

## Purpose

These pages satisfy [Google Cloud Console](https://console.cloud.google.com/) requirements for OAuth 2.0 app configuration — providing a live App Domain, Privacy Policy, Terms of Service, and supporting documentation for your consent screen verification.

## Live URLs

| Resource | URL |
|----------|-----|
| **App Domain (Homepage)** | <https://bondsonto.github.io/betting-model-static/> |
| **Privacy Policy** | <https://bondsonto.github.io/betting-model-static/privacy.html> |
| **Terms of Service** | <https://bondsonto.github.io/betting-model-static/terms.html> |
| **App Icon (SVG)** | [Download](https://raw.githubusercontent.com/BondsonTo/betting-model-static/main/app-icon.svg) |

## Google Cloud Console Setup

### Step 1: Update App Settings in Console

In **APIs & Services → OAuth consent screen**, configure:

1. **App name** — Change from "Bondson Google Auth" to a distinctive brand name (see recommendation below)
2. **User type** — Set to "External" if targeting multiple users, or "Internal" for single-organization use
3. **Support email** — Add your contact email address
4. **Developer email** — Already set; confirm it's correct
5. **App Domain** — `bondsonto.github.io/betting-model-static`
6. **Privacy Policy URL** — Copy the Privacy Policy link above
7. **Terms of Service URL** — Copy the ToS link above
8. **App Icon** — Download the SVG from the link above and upload it

### Recommended App Name

Change "Bondson Google Auth" to something distinctive like:
- **SportPredict Analytics** (matches the current homepage title)
- **Bondson Sports Predict**
- Any name that clearly identifies your unique brand/product identity, not just a generic "Google Auth" descriptor.

After making these changes in the console, you will need to re-submit for branding review. The review typically takes 1–3 business days.

### Step 2: Submit for Review

Once all fields are complete, click **Submit for Review** to publish your consent screen from Testing mode (which has a 7-day refresh token limit) to production (permanent tokens).

## File Structure

| File | Description |
|------|-------------|
| `index.html` | Main landing page / app domain — describes SportPredict Analytics purpose, features, and data policy |
| `privacy.html` | Comprehensive Privacy Policy covering data collection, storage, usage, user rights, third-party services |
| `terms.html` | Terms of Service covering disclaimers, limitations of liability, Google API compliance |
| `app-icon.svg` | Application logo for branding upload (2-tone gradient, "BM" monogram) |

## Maintenance

To update any page:

```bash
git pull origin main
# Edit the HTML file(s)
git add -A && git commit -m "Update content" && git push origin main
```

GitHub Pages serves updates automatically on push — typically within minutes.
