# BAC & dose timer

Estimates blood alcohol over an evening and the earliest time the nightly dose is OK.
Single page, no build step, no backend. All data stays in the phone's browser storage.

**Estimate only (±30%). Not a breathalyser.**

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole app |
| `sw.js` | Makes it work offline after the first visit |
| `manifest.webmanifest` | Name and icon for Add to Home Screen |
| `icon.svg` | App icon |

## Put it online (no Git needed)

1. Sign in at github.com and click **+ → New repository**.
   Name it (e.g. `bac`), choose **Public**, tick **Add a README file**, then **Create repository**.
2. On the repo page, click **Add file → Upload files**.
3. Drag in all files from this folder (`index.html`, `sw.js`, `manifest.webmanifest`, `icon.svg`, and this `README.md`).
   Click **Commit changes**.
4. Go to **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**,
   **Branch: main**, folder **/ (root)**, then **Save**.
5. Wait 1–2 minutes and refresh the Pages settings. The link appears at the top:
   `https://<your-username>.github.io/bac/`

## Put it on your phone

1. Open the link on your phone.
   - iPhone: in **Safari**, tap **Share → Add to Home Screen**.
   - Android: in **Chrome**, tap **⋮ → Add to Home screen** (or **Install app**).
2. Open it once from the home screen while online. After that it works offline.
3. Go to **Profile** and fill in your details (height is required).

## Updating later

Upload the changed file again the same way (**Add file → Upload files**). It replaces the old one.
Pages republishes in a minute or two. Open the app once while online to pick up the new version.

## Self-test

On the Profile screen, tap **Run self-test**, or run `bacSelfTest()` in the browser console.
