# CalmHer – Legal (GitHub Pages)

This folder contains the web versions of CalmHer's **Privacy Policy** and **Terms of Use** for app store requirements and in-app linking.

## How to publish with GitHub Pages

1. **Create a new GitHub repo** (e.g. `calmher-legal` or `calmher-app-legal`).
   - Do **not** initialize with a README (this folder is your content).

2. **Push this folder's contents to the repo.**
   - From your CalmHer project root:
   ```bash
   cd legal-pages
   git init
   git add index.html privacy.html terms.html README.md
   git commit -m "Add Privacy Policy and Terms of Use"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git push -u origin main
   ```
   - Or: create the repo on GitHub first, then clone it, copy `index.html`, `privacy.html`, and `terms.html` into the clone, and push.

3. **Turn on GitHub Pages.**
   - Repo → **Settings** → **Pages**.
   - Under **Source**, choose **Deploy from a branch**.
   - Branch: **main**, folder: **/ (root)**.
   - Save.

4. **Get your URLs.**
   - After a minute or two they will be:
   - **Site (home):** `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`
   - **Privacy Policy:** `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/privacy.html`
   - **Terms of Use:** `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/terms.html`

5. **Use in App Store Connect and in the app.**
   - In App Store Connect, set **Privacy Policy URL** to your `privacy.html` link.
   - Optionally add a "View online" link in the app that opens the same URLs.

## Updating the policy or terms

Edit `privacy.html` or `terms.html` here, then commit and push to the same repo. GitHub Pages will update automatically. Remember to update the "Last updated" date in both the app and these files when you make changes.
