# Smiley Bank — Public Docs

This folder contains the public-facing pages required by App Store Connect (Privacy Policy + Support page) plus a tiny landing page. It's structured to deploy as a standalone GitHub Pages site so the main `smileybank` repo can stay private.

## Contents

| File | Purpose |
|---|---|
| `index.md` | Landing page at the site root (`/`). Links to privacy + support. |
| `privacy.md` | Privacy Policy at `/privacy/`. URL-stable for App Store Connect's Privacy Policy URL field. |
| `support.md` | Support FAQ at `/support/`. URL-stable for App Store Connect's Support URL field. |
| `_config.yml` | Jekyll config: site title, theme (Cayman), plugins. GitHub Pages auto-renders. |
| `README.md` | You're reading it. Excluded from the rendered site via `_config.yml`. |

## Deploying to GitHub Pages (one-time setup)

Step-by-step. Takes ~5 minutes.

### 1. Create a new public repo

On github.com:
- Click **New** repo
- Name: `smileybank-pages` (or anything you prefer; the URL path will reflect it)
- Visibility: **Public** (required for free-tier GitHub Pages)
- Initialize: **leave unchecked** (we'll push from local)
- Click **Create repository**

### 2. Push this folder as the new repo's contents

From your terminal:

```bash
# From inside this Public_Docs folder:
cd /Users/rx/Desktop/SmileyBank/Public_Docs

# Initialize a fresh repo (independent of the main smileybank repo)
git init -b main
git add .
git commit -m "init: privacy + support pages"

# Point at your new GitHub repo (replace RX20 with your username)
git remote add origin https://github.com/RX20/smileybank-pages.git
git push -u origin main
```

### 3. Enable GitHub Pages

On the new repo's GitHub page:
- **Settings** → **Pages** (left sidebar)
- **Source**: Deploy from a branch
- **Branch**: `main`
- **Folder**: `/ (root)`
- Click **Save**

GitHub builds the site. Wait ~30–90 seconds. The page will display the live URL once ready.

### 4. Live URLs

Default URL pattern: `https://<your-username>.github.io/smileybank-pages/`

For RX20:
- Landing: `https://rx20.github.io/smileybank-pages/`
- Privacy Policy: `https://rx20.github.io/smileybank-pages/privacy/`
- Support: `https://rx20.github.io/smileybank-pages/support/`

### 5. Plug into App Store Connect

In App Store Connect → Smiley Bank → App Information:
- **Privacy Policy URL**: `https://rx20.github.io/smileybank-pages/privacy/`
- **Support URL**: `https://rx20.github.io/smileybank-pages/support/`

Test both URLs in an incognito browser window before submitting — Apple validates that they resolve.

## Updating the site later

To change copy:

```bash
cd ~/path/to/smileybank-pages
# Edit privacy.md or support.md
git add . && git commit -m "update support FAQ"
git push
```

GitHub re-builds automatically within ~60 seconds.

## Custom domain (optional, later)

If you ever buy `smileybank.app` (or similar):

1. Add a `CNAME` file at the repo root containing just `smileybank.app`.
2. In your domain registrar's DNS, add a CNAME record pointing `smileybank.app` to `<your-username>.github.io`.
3. In repo Settings → Pages → Custom domain, enter the domain.
4. Tick "Enforce HTTPS".

App Store Connect URLs become `https://smileybank.app/privacy/` etc. — much cleaner. Skip for v1.0.

## Why this is a separate repo

GitHub Pages on free accounts requires the source repo to be public. Your main `smileybank` repo contains app code, config, and Firebase keys you don't want public. Splitting the docs into a tiny public repo gives Apple the public URLs it needs without exposing anything sensitive.

The trade-off is two repos to maintain. In practice the docs change rarely, so this is minimal overhead.
