# Helios Retail Partnership Pilot

60-day pre-sales support program submission form and dashboard.

---

## If you get a 404 on GitHub Pages

### Option A: Fix root deploy

1. Open your repo on GitHub → **Settings** → **Pages** (left sidebar).
2. Under **Build and deployment** → **Source**, choose **Deploy from a branch**.
3. Under **Branch**: pick **main** (or **master** if that’s your default).
4. Under **Folder**: pick **/ (root)**.
5. Click **Save**. Wait 1–2 minutes.
6. Open: `https://YOUR-USERNAME.github.io/REPO-NAME/` — use the **exact** repo name (e.g. `Helios-Pilot` with capitals).
7. Try a hard refresh (Cmd+Shift+R) or another browser.

### Option B: Use the `docs` folder (often fixes 404)

1. In this project there is a **docs** folder with `index.html` inside.
2. On GitHub, open your repo → **Add file** → **Upload files**.
3. Drag the **docs** folder (or open it and drag the `index.html` that’s inside) into the upload area. Commit.
4. Go to **Settings** → **Pages**.
5. **Source**: Deploy from a branch. **Branch**: main. **Folder**: **/docs** (not root). Save.
6. After 1–2 minutes, open: `https://YOUR-USERNAME.github.io/Helios-Pilot/`

---

## Deploy from scratch

1. Create a new repo at [github.com/new](https://github.com/new).
2. Upload `index.html` (and optionally this README), or upload the whole `docs` folder and set Pages to **/docs**.
3. **Settings** → **Pages** → **Source**: **Deploy from a branch** → branch **main** → folder **/ (root)** or **/docs** → **Save**.
4. Site URL: `https://YOUR-USERNAME.github.io/REPO-NAME/` (match the repo name exactly, including capitals).

Data is stored in the browser (localStorage) only.
