# ACSRS Accessories Dashboard (A.M. Motors)

A single-file website: `index.html` holds the whole dashboard and its data (up to 16 Dec 2026).

## Put it on GitHub Pages
1. On GitHub, create a new repository, e.g. `acsrs-dashboard`. **Keep it Private** (the file contains sales data).
2. Upload `index.html`, `.nojekyll` and this `README.md` (Add file > Upload files > Commit).
3. Go to Settings > Pages. Under "Build and deployment" choose **Deploy from a branch**, branch `main`, folder `/ (root)`, then Save.
4. After about a minute the site is live at `https://<your-user>.github.io/acsrs-dashboard/`.

Note: GitHub Pages from a private repository needs a paid GitHub plan (Pro, Team or Enterprise). On a free plan the repository must be public, and then anyone with the link can see the data.

## Updating the data
- Easiest: ask Claude to "update". You get a new `index.html`; upload it over the old one in the repo.
- Or open the site, go to **Data update**, drop the new Excel files, then use **Download updated offline file** and upload that file to the repo as `index.html`.
- The "Check Drive" button only works inside Claude, not on GitHub Pages.
