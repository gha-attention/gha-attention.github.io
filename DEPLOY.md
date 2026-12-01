# Deploying gha-attention.github.io

The site is plain static files; `.github/workflows/deploy.yml` publishes the repo root to
GitHub Pages on every push to `main` (or manually via Actions -> "Deploy to GitHub Pages" -> Run workflow).

## One-time setup
1. Create the public repo `gha-attention/gha-attention.github.io` under the `gha-attention` organization
   (the repo name must be exactly `<org>.github.io` to be served at https://gha-attention.github.io).
2. Repo Settings -> Pages -> Build and deployment -> Source: **GitHub Actions**.
3. Point the local clone at the org repo:

       git remote set-url origin https://github.com/gha-attention/gha-attention.github.io.git

## Deploy
    git add -A && git commit -m "Update site" && git push origin main

The Actions tab shows progress; the site is live about a minute after the run turns green.

## URLs
- Project page: https://gha-attention.github.io/
