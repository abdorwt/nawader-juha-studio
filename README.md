# Nawader Juha Studio — GitHub Pages Website

Static creator website for **Nawader Juha Studio** (`نوادر جحا ستوديو`), built specifically for **TikTok Developer Portal Production Review & Content Posting API (`Direct Post`) Audit**.

## Included Pages
- `index.html` — Official Studio overview, TikTok API scope transparency, and verified social channels.
- `studio.html` — TikTok Content Posting UX-compliant Creator Studio (OAuth button, Creator Info display, manual privacy dropdown with no pre-selected default, unchecked Comment/Duet/Stitch toggles, Commercial Content disclosure, Music Usage Confirmation, and 9:16 MP4 preview).
- `callback.html` — Live OAuth 2.0 Redirect URI handler (`?code=...&state=...`).
- `terms.html` — Reviewer-ready Terms of Service.
- `privacy.html` — Reviewer-ready Privacy Policy.
- `assets/` — Official Nawader Juha avatar, banner, and favicon.
- `.nojekyll` — Ensures GitHub Pages serves static files directly.

## 3-Minute GitHub Pages Deployment
1. Create a new **Public** repository on GitHub named **`nawader-juha-studio`**.
2. Push the contents of this folder (`site/juha-studio/`) to the `main` branch of that repository:
   ```powershell
   cd site/juha-studio
   git init
   git branch -M main
   git add .
   git commit -m "Launch Nawader Juha Studio website for TikTok API review"
   git remote add origin https://github.com/<YOUR_GITHUB_USERNAME>/nawader-juha-studio.git
   git push -u origin main
   ```
3. In GitHub: open **Settings → Pages → Source: Deploy from a branch → `main` / `/ (root)` → Save**.
4. Wait ~60 seconds for your live HTTPS URL:
   - **Web / Desktop URL:** `https://<YOUR_GITHUB_USERNAME>.github.io/nawader-juha-studio/`
   - **Terms of Service URL:** `https://<YOUR_GITHUB_USERNAME>.github.io/nawader-juha-studio/terms.html`
   - **Privacy Policy URL:** `https://<YOUR_GITHUB_USERNAME>.github.io/nawader-juha-studio/privacy.html`
   - **Login Kit Redirect URI:** `https://<YOUR_GITHUB_USERNAME>.github.io/nawader-juha-studio/callback.html`

## Domain / URL Prefix Verification (If Requested by TikTok)
When TikTok asks to verify your website URL prefix, either:
- Drop TikTok's `tiktok<token>.txt` file directly inside `site/juha-studio/` and push, **OR**
- Paste TikTok's `<meta name="tiktok-developers-site-verification" ...>` tag into `index.html` (marked with `TIKTOK_SITE_VERIFICATION`) and push.
