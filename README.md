# Arrow Flappy

A tiny one‑file JavaScript canvas game (Flappy‑style) controlled with the arrow keys.

**Play locally:** open `index.html` in your browser.

## Publish to GitHub Pages (two easy paths)

### A) Using the web UI (no command line)

1. Create a new repository on GitHub (suggested name: `arrow-flappy`). Make it **Public**.
2. Upload these files (from this folder): `index.html`, `README.md`, `LICENSE`, `.gitignore`.
3. Commit the changes.
4. Go to **Settings → Pages** and set **Build and deployment**:

   - **Source:** *Deploy from a branch*

   - **Branch:** `main` (or `master`) · **Folder:** `/ (root)`

5. Wait for the deployment. Your site will appear at `https://USERNAME.github.io/REPO/`.

### B) Using Git on your computer

```bash
# 1) Unzip, then from the folder run:
git init

# (only if you haven't configured Git globally on this machine)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 2) Commit files
git add .
git commit -m "Initial commit: Arrow Flappy"

# 3) Create the repo on GitHub (web) and copy its HTTPS URL, then:
git remote add origin https://github.com/USERNAME/REPO.git
git branch -M main
git push -u origin main

# 4) Enable GitHub Pages (Settings → Pages → Deploy from a branch → main / (root))
```

## Controls
- **↑ / Space**: flap (start + jump)

- **← / →**: nudge left/right

- **P**: pause / resume

- **R**: restart

## License
MIT — see `LICENSE`.
